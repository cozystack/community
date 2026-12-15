# Per-volume encryption with namespace-scoped keys in the CSI driver

- **Title:** `Per-volume encryption with namespace-scoped keys in the CSI driver`
- **Author(s):** `@kvaps`

<!-- Proposal status and dates come from the PR and Git history.
     See README.md#proposal-status-and-dates in the parent directory. -->

## Overview

A StorageClass marked as tenant-key encrypts every volume with LUKS2 in the CSI node plugin, on top of DRBD or directly on the storage device. The key comes from a Secret in the PVC's own namespace, which kubelet hands to the node plugin through the standard `${pvc.namespace}` node-stage secret template. The storage only ever holds ciphertext and never sees a key, and a volume can only be put under the key of its own namespace.

This proposal is the backend only. It adds no Cozystack API objects and does not care who writes the key Secret: an operator, External Secrets Operator through [tenant-supplied secrets by reference](https://github.com/cozystack/community/pull/82), or a Cozystack controller. How a tenant gets and controls its key inside Cozystack is the companion proposal, [tenant encryption keys](../tenant-encryption-keys-ui/README.md).

Two key sources share one LUKS layout. The local source is a Secret that holds the KEK itself, 32 random bytes; deleting the Secret destroys the key, but etcd backups keep a copy until they expire. The KMS source, designed here and implemented later, keeps the wrapping key in the tenant's own KMS (OpenBao or Vault transit, or a cloud KMS): the node plugin asks the KMS to unwrap the KEK on every stage, the tenant revokes access on its side and sees every unwrap in its audit log, and destroying the KMS key shreds the data at once.

Copies that cross a key boundary (a VM disk from a plain golden image, a clone from another namespace) are CDI host-assisted copies, where kubelet opens each side with its own key. All safety checks live in the driver, so it works on plain Piraeus and can go upstream to linstor-csi.

Draft implementation: [cozystack/blockstor-csi#1](https://github.com/cozystack/blockstor-csi/pull/1) (driver, see its [`docs/tenant-key-encryption.md`](https://github.com/cozystack/blockstor-csi/blob/feat/tenant-key-encryption/docs/tenant-key-encryption.md)) and the DataVolume webhook and Velero mapping in [cozystack/cozystack#5525](https://github.com/cozystack/cozystack/pull/5525).

## Scope and related proposals

- [Tenant encryption keys](../tenant-encryption-keys-ui/README.md) is the Cozystack interface on top of this backend: who creates the key, how a tenant locks and destroys it, what it sees, and disaster recovery.
- [Tenant-supplied secrets by reference](https://github.com/cozystack/community/pull/82) is the per-tenant seam through which a tenant can deliver the key Secret or the KMS credential from its own store. [User secrets API](../user-secrets-api/README.md) owns platform-generated credentials and has no write path for tenant secrets; this proposal adds none either.
- Out of scope: disk-level encryption by the operator, keys the platform never stores in any form, and drivers for backends other than LINSTOR and blockstor, which are designed in Appendix C but not implemented.

## Decisions

None yet. Decision records go to `./decisions/` as implementation proceeds.

## Context

- Encrypted classes today use one cluster master passphrase set by the operator (`packages/system/linstor/values.yaml:113-119`). LUKS sits below DRBD, so replication and diskless attach carry plaintext, and nobody but the operator holds a key. Earlier requests (cozystack/cozystack#479, #844) were closed without a design.
- Applications already let the tenant pick a class: `VMDisk.storageClass` (`packages/apps/vm-disk/values.yaml:34-37`) and a free `storageClass` string in about fifteen other applications. StorageClasses belong to the administrator.
- A CSI StorageClass can name its node-stage Secret by template, `csi.storage.k8s.io/node-stage-secret-namespace: ${pvc.namespace}`. external-provisioner resolves it from the PVC and writes it into the PV; kubelet reads that Secret through the node authorizer and passes it to `NodeStageVolume`. Trident, Longhorn and Portworx deliver per-volume or per-namespace keys in similar ways (Prior art).

### The problem

- A namespace that must keep its data under its own key cannot use Cozystack storage today.
- Destroying a namespace's data means trusting that every replica and snapshot was deleted; there is no key to destroy.
- Replication and diskless attach carry plaintext even in encrypted classes.

## Goals

- One StorageClass serves every namespace; the key always comes from the PVC's namespace.
- A volume can only ever be put under the key of its own namespace, whichever way the PVC comes in (an application, a tenant Kubernetes cluster, a clone, a restore).
- Replication, diskless attach and replicas on disk carry ciphertext only, and no storage component reads a key.
- One key per namespace opens its volumes, snapshots and same-key clones, and no header changes over a volume's life.
- Deleting the key, or destroying the KMS key, makes every volume, snapshot and ciphertext backup under it unreadable.
- The driver works without Cozystack, and its refusals carry stable reasons.

### Non-goals

- A Cozystack API for keys (the companion proposal).
- Hiding data from platform administrators while a local key exists.
- Moving an existing volume under a key in place (see Future work).
- Fields in application APIs for encryption.

## Design

### Key sources and the Secret

The class names one node-stage (and node-expand) Secret, `default.encryption-key` in `${pvc.namespace}`. Its data decides the key source:

| | Local source | KMS source (designed now, implemented later) |
|---|---|---|
| `kek-id` | opaque stable ID of the KEK | same |
| `kek` | base64 of the 32 random bytes of the KEK | absent |
| `wrapped-kek` | absent | the KEK encrypted by the tenant's KMS key; also written into a LUKS2 token in the header |
| KMS fields | absent | KMS address, key name and a credential allowed only to decrypt with that key |
| Node plugin on stage | decodes `kek`; no cryptography besides LUKS | one KMS decrypt call |
| Rotation | none: a new key means a copy into a new volume | a KMS-side key version or a rewrap of `wrapped-kek`; headers do not change |

The KEK is 32 random bytes, generated by whoever writes the Secret, and never changes for the life of the key. Every volume has its own random LUKS2 volume key and exactly one keyslot, opened with the KEK as a key file; the KEK is high-entropy, so the keyslot uses pbkdf2 with minimum iterations and staging stays fast. Each volume records the `kek-id` it was formatted with.

The local source has no rotation. A namespace that wants a new key copies its volumes into new volumes under it. A Secret without `kek`, with a `kek` that does not decode to 32 bytes, or in the shape of an earlier draft is refused at stage, and nothing is formatted.

The writer labels the Secret `velero.io/exclude-from-backup: "true"`, so a namespace backup never holds key material next to the ciphertext. Lock means the Secret is not there for kubelet (the writer removes or moves it): open volumes stay open until their pod stops, nothing opens again. Destroy means the Secret is deleted; with the local source, etcd backups keep the key until they expire, so destruction is final only after the etcd backup retention period.

### How it works

```mermaid
flowchart LR
  writer["Secret writer<br/>operator, ESO or a controller"] --> sec[("Secret default.encryption-key<br/>kek-id, kek<br/>PVC namespace")]
  pvc["PVC in tenant-acme<br/>class replicated-tenant-key"] --> prov["external-provisioner<br/>PV names tenant-acme/default.encryption-key"]
  prov --> bs["LINSTOR or blockstor<br/>plain DRBD resource"]
  kubelet[kubelet on the attach node] -- "node authorizer" --> sec
  kubelet -- "NodeStageVolume + Secret" --> node["CSI node plugin<br/>LUKS2 on /dev/drbdX"]
  node --> drbd["/dev/drbdX"]
  drbd -- "ciphertext" --> r1[("replica")]
  drbd -- "ciphertext" --> r2[("replica")]
```

external-provisioner fills `${pvc.namespace}` from the PVC it provisions and writes the Secret reference into the PV, which tenants cannot edit. On attach, kubelet reads that Secret through the node authorizer, which only allows Secrets named by volumes of pods scheduled to that node, and passes its data to `NodeStageVolume`. The node plugin decodes the KEK, opens LUKS2 on the DRBD device and stages the mapper instead of `/dev/drbdX`, then discards the KEK. DRBD below it sees only ciphertext, so replication, resync, diskless attach and node replacement need no key. A class without DRBD (`layerList: storage`) gets LUKS directly on the storage device, with the same rules.

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: replicated-tenant-key
  labels:
    encryption.cozystack.io/mode: tenant-key
provisioner: linstor.csi.linbit.com
parameters:
  linstor.csi.linbit.com/storagePool: "data"
  linstor.csi.linbit.com/autoPlace: "3"
  linstor.csi.linbit.com/layerList: "drbd storage"          # no luks below DRBD; "storage" works too
  linstor.csi.linbit.com/allowRemoteVolumeAccess: "true"
  blockstor.cozystack.io/encryption: "tenant-key"           # LUKS in the node plugin
  csi.storage.k8s.io/node-stage-secret-name: default.encryption-key
  csi.storage.k8s.io/node-stage-secret-namespace: ${pvc.namespace}
  csi.storage.k8s.io/node-expand-secret-name: default.encryption-key
  csi.storage.k8s.io/node-expand-secret-namespace: ${pvc.namespace}
volumeBindingMode: Immediate
allowVolumeExpansion: true
```

The label lets UIs and integrators find tenant-key classes without parsing driver parameters; the driver still checks the parameters itself. The parameter is the driver's own, `blockstor.cozystack.io/encryption`, because piraeus-operator's StorageClass webhook parses `linstor.csi.linbit.com/encryption` as a boolean.

### The driver part

| | LINSTOR and blockstor | CSI driver (blockstor-csi, fork of linstor-csi v1.13.2) |
|---|---|---|
| Namespaces, Kubernetes Secrets | none | the node plugin gets the key Secret's data from kubelet; nothing else reads it |
| Encryption | unchanged; the master-key LUKS layer stays as today | LUKS2 in the node plugin, above DRBD or directly on the storage device |
| Volume state | plain resources in LINSTOR's layer order | encryption mode, key namespace, phase and LUKS UUID as properties under `Aux/tenant-key.cozystack.io/`, opaque to the storage |
| Safety checks | none | all of them (below) |

The check that keeps keys apart runs in `CreateVolume` whenever a volume has a content source. Each volume records its encryption mode and key namespace when it is created, and clones inherit them. If the source and the target disagree (a key into a plain class, a plain volume into a tenant-key class, or a key namespace other than the target's), `CreateVolume` refuses with a message that points at a pod-based copy: CDI, or a volume populator. The one exception is the raw class used for ciphertext backups, which never opens LUKS. A missing or withheld Secret is a kubelet event on the pod, by design: whoever owns the namespace owns the key.

The driver starts the message of a `CreateVolume` refusal with a stable reason, which external-provisioner copies into the PVC's `ProvisioningFailed` event:

| Reason | When |
|---|---|
| `KeyBoundary` | a block clone or restore whose source and target differ in encryption mode or key namespace |
| `SourceEncryptionUnknown` | the driver cannot tell whether the source is encrypted |
| `EncryptionNotEnabled` | the class asks for a mode this driver does not run |
| `InvalidTenantKeyClass` | no node-stage Secret, a fixed Secret namespace, or `luks` in the layer list |
| `UnsupportedAccessMode` | a tenant-key ReadWriteMany filesystem volume, or a raw-ciphertext filesystem volume |
| `PVCNamespaceMissing` | external-provisioner runs without `--extra-create-metadata` |

A `NodeStageVolume` refusal starts its message the same way, and kubelet shows it in the pod's events:

| Reason | When |
|---|---|
| `KeyMalformed` | the Secret has no `kek`, the `kek` does not decode to 32 bytes, or the Secret is in an earlier draft's shape |
| `KeyMismatch` | the key does not open the volume's header |
| `KmsDecryptFailed` | the KMS source cannot decrypt `wrapped-kek` (later, with the KMS source) |

The node plugin records a Kubernetes Event on the PVC each time it opens the volume (`TenantKeyVolumeOpened`, with the node and the `kek-id`, never key material) and each time it closes it (`TenantKeyVolumeClosed`). Events expire after the API server's event TTL (one hour by default), so a durable trail needs an event exporter.

Without Cozystack, on plain Piraeus:

| Case | Behaviour |
|---|---|
| Clone or restore from a tenant-key volume into a plain class | refused at `CreateVolume`; copy through a volume populator |
| Clone or restore from a plain volume into a tenant-key class | refused; copy through a volume populator |
| `dataSourceRef` in another namespace | refused; use a CDI copy. CDI provisions the copy target through a temporary PVC in the source namespace, so without the external-provisioner patch from Appendix B the target lands under the source namespace's key |
| No Secret in the namespace | kubelet event on the pod; nothing is formatted |

CDI on plain Piraeus needs one annotation on the encrypted class, `cdi.kubevirt.io/clone-strategy: copy`. Without a global override CDI takes the strategy from the target class profile (`planner.go:330-344`), so every clone into that class becomes a copy.

### Copies across keys in Cozystack

```mermaid
flowchart LR
  wh["DataVolume webhook<br/>sets cloneType: copy"] --> dv["DataVolume in tenant-b<br/>class replicated-tenant-key"]
  dv --> cdi[CDI]
  cdi --> src["source pod<br/>source volume staged<br/>with the source key"]
  cdi --> up["upload pod<br/>new empty target staged<br/>fresh LUKS2, target key"]
  src -- "plaintext inside TLS, snappy" --> up
```

Cozystack sets `cloneStrategyOverride: csi-clone` globally, so the class annotation is not enough. A webhook in lineage-controller-webhook sees DataVolumes on create. When a PVC-sourced clone crosses a key boundary (plain or golden image into a key, key A into key B), it sets `cdi.kubevirt.io/cloneType: copy`. CDI copies annotations from the DataVolume to its PVC (`controller-base.go:1149-1152`) and honors `cloneType` before the global override (`clone-populator.go:348-350`; upstream e2e in `tests/clone-populator_test.go:327-346`). A DataVolume with `sourceRef` to a DataSource takes the same path (`controller-base.go:395-421`). The webhook runs with `failurePolicy: Fail` and only for DataVolumes that involve a tenant-key class, in tenant namespaces (including `tenant-root`) and `cozy-public`. A request it cannot check is let through with an admission warning. A DataVolume restoring a snapshot that does not exist yet gets a condition and an event.

Its denials carry a stable reason in the admission status:

| Reason | When |
|---|---|
| `SnapshotRestoreAcrossKeys` | a DataVolume restores a snapshot into another key |
| `TenantKeyToPlainClass` | a clone from a tenant-key volume into a plain class that does not allow it |

CDI mounts the source in one pod and the new target in another; kubelet stages each with its own key. The target starts empty, so it gets a fresh LUKS2 volume key and shares nothing with the source. The cost is a full copy of the data over the network: a VM disk from a golden image costs its full size on every replica, where a plain clone was thin. dm-crypt runs with `allow_discards`, so `fstrim` in the guest gives free space back. Clones under the same key keep the fast block-level `csi-clone`.

### Backups and clones

| Path | Works | How |
|---|---|---|
| Snapshot restore or PVC clone under the same key | yes | block-level `csi-clone`; the copy carries the LUKS header and opens with the same KEK |
| VM disk from a golden image in `cozy-public` | yes | CDI copy into a new volume under the namespace's key |
| Clone from namespace A into namespace B | yes, with A's consent | CDI's clone authorization (`datavolumes/source` in A's namespace); CDI copies A's opened volume into B's |
| Snapshot restore across a key boundary | no, in one step | rejected with a message pointing at the two-step path (restore in the source namespace, then clone). Forcing a copy does not help: CDI would first restore into a temporary PVC of whichever class of that driver comes first alphabetically (`planner.go:843-861`) |
| Velero backup | yes, as ciphertext | cozystack-controller maps every tenant-key class to a raw-ciphertext class of the same driver in Velero's node-agent `backupPVC` configuration. That class stages without opening LUKS (`blockstor.cozystack.io/encryption: raw-ciphertext`), and the data mover mounts it read-only where it can; a writer on that class could destroy the ciphertext. The key Secret is excluded from backups, so a namespace backup holds ciphertext and no key. Filesystem volumes cannot be backed up this way |
| Velero restore, same cluster | yes | the restore volume is written raw, then opens with the namespace's key once it has a header |
| Restore where the local key Secret is gone | no key | with the KMS source the wrapped KEK travels in the header, so the restore opens wherever the tenant's KMS is reachable |
| Application-level backups | outside the key | they write plaintext through the application |
| Any of the above, once the key is destroyed | unreadable | nothing else is deleted; Velero backups follow their own retention |

CDI and Velero create some volumes through a PVC in another namespace and rebind them later, so `${pvc.namespace}` would name the wrong key. A small external-provisioner patch resolves the real target namespace from CDI and Velero objects; it reads no Secrets (Appendix B).

### KMS key source

Designed here so the LUKS layout and the Secret shape do not change when it lands; implemented later.

- The tenant keeps a key in its own KMS: OpenBao or Vault transit, or a cloud KMS. The KEK is encrypted by that key once, by whoever sets up the tenant (the tenant itself, or a controller with `encrypt` permission), and stored as `wrapped-kek`.
- On first format, the node plugin also writes `kek-id` and `wrapped-kek` into a LUKS2 token in the header, so snapshots and ciphertext backups carry the wrapped KEK with them.
- On every stage, the node plugin calls the KMS to decrypt `wrapped-kek`, opens the keyslot with the KEK and discards it.
- Node identity: the tenant puts a credential in its own namespace, for example an AppRole or a token whose policy allows only `decrypt` on that one transit key, and kubelet delivers it as part of the node-stage Secret, as for the local source. No cluster-wide token creation and no cluster-wide Secret read is needed. The credential is not the key: it is revocable, and every use shows in the tenant's audit log.
- CSI `tokenRequests` would be the natural way to give the node plugin a workload identity, but kubelet passes those tokens only to `NodePublishVolume`, not to `NodeStageVolume`, where LUKS is opened. ceph-csi's `vaulttenantsa` gets around this with cluster-wide `serviceaccounts/token create` (`deploy/rbd/kubernetes/csi-provisioner-rbac.yaml`), which this proposal rejects. A tenant-held credential delivered as a node-stage secret avoids both.
- Lock is the tenant revoking the credential or disabling the key: nothing opens again, open volumes stay open until their pod stops. Destroying the KMS key is an immediate crypto-shred: no copy of the plaintext KEK exists, so there is no etcd retention wait.
- KMS availability is the tenant's responsibility: while the KMS is down, volumes do not open on stage, restart or live migration.

### Prior art

| | Key per | Where the key comes from | What is in the LUKS header | Rotation |
|---|---|---|---|---|
| [Trident](https://docs.netapp.com/us-en/trident/trident-reco/security-luks.html) (LUKS for ONTAP SAN) | volume | node-stage Secret, `node-stage-secret-name: luks-${pvc.name}`, `node-stage-secret-namespace: ${pvc.namespace}` | the passphrase from the Secret | `previous-luks-passphrase` next to `luks-passphrase` |
| [Longhorn](https://longhorn.io/docs/1.13.0/advanced-resources/security/volume-encryption/) | volume | node-stage Secret by `${pvc.name}` and `${pvc.namespace}`, `CRYPTO_KEY_VALUE` | the passphrase from the Secret | not stated in the cited docs |
| [Portworx by Pure Storage](https://docs.portworx.com/portworx-enterprise/platform/secure/key-management/kubernetes-secrets/pvc-encryption-using-annotations) | PVC | Secret named by `px/secret-name` annotations, looked up in the PVC namespace by default; also Vault Transit, AWS KMS and IBM Key Protect backends | not stated in the cited docs | not stated in the cited docs |
| ceph-csi RBD | volume | a KMS per class: one passphrase for all volumes (`default`), a per-volume DEK wrapped by a passphrase from a Secret in the PVC namespace (`metadata`), Vault including per-tenant `vaulttenantsa` and `vaulttokens` | the per-volume DEK, used as the keyslot passphrase | `RotateEncryptionKey` changes the keyslot passphrase; clone across KMS re-wraps the same DEK into the target KMS |

ceph-csi also refuses clones between encrypted and unencrypted volumes, has no in-place encryption, and its controller and node plugin get cluster-wide `get` on Secrets and ServiceAccounts and `create` on `serviceaccounts/token` (`deploy/rbd/kubernetes/csi-provisioner-rbac.yaml`, `csi-nodeplugin-rbac.yaml`).

How this proposal differs: one key per namespace, not per volume or per class, opens the namespace's volumes, snapshots and same-key clones, and the local source has no rotation at all; a new key means a copy into a new volume. Rotation exists only in the KMS source, as a KMS-side key version or a rewrap of `wrapped-kek`, which leaves headers unchanged. A copy into another key is a pod-based copy with a fresh volume key, not a re-wrap of the source's key, so the target never shares the source's volume key. And the KMS source keeps all key access in the tenant's namespace, with no cluster-wide Secret or token permissions.

## User-facing changes

- Platform administrators create tenant-key classes with the driver's parameter and the `encryption.cozystack.io/mode` label (example above; other backends in Appendix C).
- Whoever writes the key Secret uses the format above; the companion proposal describes how Cozystack writes it for tenants.
- Refusals carry stable reasons, so API layers built on top can translate them.

| Component | Change |
|---|---|
| linstor package | ships blockstor-csi and its patched external-provisioner instead of linstor-csi; a writable `/run/cryptsetup` for the node plugin; driver RBAC adds `get` on PVCs, StorageClasses, `volumeclonesources`, DataUploads and DataDownloads, and `watch` on VolumeSnapshots; no CSI health-monitor sidecar |
| lineage-controller-webhook | the DataVolume webhook |
| cozystack-controller | the Velero `backupPVC` mapping for every tenant-key class |
| blockstor, LINSTOR, applications | no change |

## Upgrade and rollback compatibility

- Additive. Nothing changes until an administrator creates a tenant-key class, and blockstor-csi behaves as linstor-csi v1.13.2 for other classes.
- Rolling back to linstor-csi once a tenant-key volume exists is not supported, since linstor-csi would publish the LUKS device as is. This is the one irreversible step, and the release notes say so.
- No migration of existing volumes; a volume moves under a key by cloning it into a tenant-key class.
- The draft implementation first derived keyslots from a passphrase, then wrapped the KEK with a key derived from one. Neither format is supported; the only volumes made with it are test volumes, and they are recreated.

## Security

What it promises:

- No storage component and no driver controller reads a key Secret. Only kubelet reads it, through the node authorizer, on a node running a pod that uses the volume. No key travels in any request to the storage.
- A volume can only be put under the key of its own PVC's namespace, and a copy can only read another namespace's volume when that namespace allowed the clone through CDI. This rests on StorageClasses being writable only by platform administrators, on the class parameter having no form that names another namespace, on the PV being written by external-provisioner, and on the driver's check at `CreateVolume`.
- A copy across keys never shares a volume key with its source.
- Replication, diskless attach and replicas on disk carry ciphertext only.

What it does not promise:

- With the local source, platform administrators, anyone with etcd access and anyone with an etcd backup can read the key and therefore the data, until the Secret is gone from all of them, etcd backups included. The operator guide requires a documented etcd backup retention period.
- Root on a node that runs even one tenant-key volume can fetch the key Secret with kubelet's credentials, and so the KEK, which opens every volume, snapshot and ciphertext backup under that key on any replica. With the KMS source the same root can use the tenant's credential while it is valid; the tenant sees the calls in its audit log and can revoke it.
- The local source has no rotation, so nothing revokes a key that was read. Whoever once read the Secret or an etcd backup keeps a working key. Recovering from a key compromise means a new key and a copy of every volume under it; with one key per namespace that means destroying the key today. Each volume records its `kek-id`, which leaves room for a second key generation later. In the KMS source a KMS key version or a rewrap does not revoke a KEK already read either.
- A lock or a delete does not close volumes that are open.
- dm-crypt runs with `allow_discards`, so the storage operator can see which blocks are free. The data is protected, not the usage pattern.
- A copy across keys moves plaintext between CDI's pods, inside CDI's TLS connection.
- An administrator who creates a class without the parameter has created a plain class. The driver refuses a class whose Secret namespace is not `${pvc.namespace}`.

## Failure and edge cases

- Secret missing or withheld, pod mounts a tenant-key volume: the pod waits in `ContainerCreating` with a kubelet event; nothing is formatted. Once the Secret is there, the next stage attempt proceeds.
- Secret malformed, without `kek` in the local source, in an earlier draft's shape, or the KMS does not decrypt `wrapped-kek`: the stage fails with `FailedPrecondition` before the device is touched.
- First format interrupted: retried only while the device is still empty (blkid sees nothing). A volume recorded as formatted or ready whose header is gone is refused, never formatted again.
- Size: the driver adds the full LUKS2 header (32 MiB) to the backing size, so a volume exposes at least the requested size and a same-size CDI copy fits. A snapshot's `restoreSize` is the size the user sees.
- Key withheld during a node drain: a live-migration target cannot stage, so a drain with `LiveMigrate` eviction blocks on those VMs, and a VM evicted anyway does not start until the Secret is back. Operators check the keys involved before draining.
- Namespace deleted: the Secret goes with it, at once, and everything under the key is unreadable from that moment.
- KMS unreachable: stage fails with an event; open volumes are not affected.
- lineage-controller-webhook down: DataVolumes in its scope cannot be created; existing volumes are not affected.
- Tenant-key class deleted while volumes use it: volumes keep opening (the PV carries the Secret reference); expansion and new clones stop, as for any deleted class.

## Testing

- Unit: the LUKS state machine against a fake cryptsetup and blkid (format rules, mapper checks, the KEK decoded from `kek`, refusal of earlier Secret shapes, header size); class validation and every `CreateVolume` reason; every CDI and Velero resolution mismatch; the webhook (which clones it marks as copies, which it rejects and with which reason, warnings, `tenant-root`).
- helm-unittest: the linstor package, the webhook configuration, the Velero mapping.
- E2E on the blockstor lane: two namespaces with keys, each PV naming its own Secret, ciphertext on DRBD and every replica, a class without DRBD, a PVC created before the key, reboot and restart, resync and diskless attach without a key, a withheld Secret, same-namespace restore at the same size, a CDI copy from a golden image and across namespaces with and without CDI authorization, a same-key clone staying `csi-clone`, a snapshot restore across keys rejected by the webhook, a Velero backup and restore, a Velero namespace backup containing no key Secret, live migration.
- Pending on the stand: a fio comparison between `replicated` and `replicated-tenant-key` (4k random read and write IOPS and latency, sequential throughput), and a stage storm (many tenant-key volumes on one node reboot).

Validated on a test stand with the first draft of the driver: ciphertext on every replica and over diskless attach, node plugin and satellite restarts with open volumes, a new replica resyncing without a key, online expansion of filesystem and block volumes, same-key snapshots and clones, CDI copies through the webhook, and live migration of a VM with dual-primary DRBD and LUKS open on both nodes, with data intact. The stand also produced the driver's own class parameter, the property prefix, the 32 MiB header and the size rules, a writable `/run/cryptsetup`, `tenant-root` in the webhook and the Velero mapping. The KEK format is re-tested on the same lanes.

## Rollout

1. blockstor-csi with node-plugin LUKS, the local key source and the `CreateVolume` checks, shipped by the linstor package in place of linstor-csi.
2. The DataVolume webhook; CDI and Velero namespace resolution; the Velero mapping.
3. The companion proposal's key management on top.
4. Administrator guide on cozystack.io: the example class, the Secret format for writers outside Cozystack, capacity of copies, drains with withheld keys, the etcd retention rule.
5. Later: the KMS key source, other backend drivers when a user needs them, the driver part offered upstream to piraeus linstor-csi.

### Future work

Online LUKS2 encryption in place would cover plain to key and golden images without a full copy. The volume is created one header larger; at `NodeStageVolume` the node plugin runs `cryptsetup reencrypt --encrypt --init-only --reduce-device-size` and then encrypts in the background while the volume is in use. Constraints: a single attachment while encryption runs, the node plugin resumes an interrupted run, and snapshots taken before it completes are partly plaintext.

## Open questions

1. Provisioner name: keep `linstor.csi.linbit.com` or register the fork under its own name. Proposed: keep it in the first release, so existing PVs and classes move over unchanged.
2. Where the driver changes live. Proposed: the separate `cozystack/blockstor-csi` repository now, with changes kept in the node plugin and in separate files, and offered upstream to piraeus linstor-csi.
3. KMS source: the node plugin calls an address the namespace chose, from the node. Should the operator restrict KMS endpoints to an allowlist? Proposed: yes.
4. KMS source: when the tenant rotates its KMS key, headers keep the older ciphertext of the KEK in their token. Is it enough that transit and cloud KMS keep older key versions able to decrypt, or should the node plugin refresh the token from the Secret on stage? Proposed: refresh on stage.
5. A second backend driver: is the cluster-wide Secret read of Ceph-CSI and Portworx acceptable? Proposed: yes for Ceph with a documented warning; Portworx waits for a user who needs it.
6. Ship an example tenant-key class in the linstor package values, off by default, or only document it. Proposed: document only.

## Alternatives considered

| Option | Why not |
|---|---|
| A wrap layer in the local Secret: a wrap key derived from a passphrase or raw key, wrapping the KEK (the second draft) | whoever reads the Secret reads the wrap key too, so it protects nothing; it only made rotation possible, and a rotation that revokes nothing changes nothing a tenant can rely on. It also put Argon2id, HKDF and AES-GCM into the writer and the node plugin |
| Keyslot derived from a passphrase in the Secret, with retired versions kept until every volume moves (the first draft) | rotation rewrites each header at its next stage, which VMs rarely reach; a snapshot or ciphertext backup keeps the old keyslot and becomes unreadable once the old version is pruned; an etcd restore to before a rotation brings back a version no header holds |
| Tenant keyring inside blockstor, LUKS below DRBD (cozystack/blockstor#365, first form) | brings tenants and Secrets into the storage core; plaintext over replication and diskless attach; resync and node replacement need the key; storage needs read access to every key |
| A StorageClass per namespace | namespaces × classes cluster-scoped objects, an admission policy to keep namespaces off each other's classes |
| LINSTOR per-volume passphrases | no crypto-shred (wrapped under the master key), rotation rewrites every header |
| A key named per PVC through annotations | whoever creates the PVC writes annotations; external-provisioner cannot template a namespace from them |
| A provisioner secret, so a missing key fails at PVC creation | puts the key into `CreateVolume`; the kubelet event on the pod already says what is missing |
| Copy across keys at provisioning, with the external-provisioner reading the keys | the provisioner needs `get` on every namespace's key Secret, and keys travel in `CreateVolume` |
| Hand the source's passphrase to the target's key store at clone time, as ceph-csi RBD does across KMS configurations (`internal/rbd/encryption.go:181-267`) | the target owns the source's key and both volumes share a volume key; the controller and node plugin need cluster-wide access to Secrets, ServiceAccounts and token creation |
| KMS node identity through CSI `tokenRequests` | tokens reach only `NodePublishVolume`, not `NodeStageVolume` |
| KMS node identity through cluster-wide token creation (ceph-csi `vaulttenantsa`) | the node plugin could mint a token for any ServiceAccount in any namespace |
| blockstor clone with transient keys (cozystack/blockstor#365, second form) | the storage controller and satellite see keyslot keys, and blockstor grows an extension beyond LINSTOR |
| Helper pods that copy at the first stage of the target | a full copy inside `NodeStageVolume` runs into kubelet's stage timeout |
| Header slot swap with a platform key, then background online reencrypt | the target shares the source's volume key until the reencrypt finishes |

## Appendix A. Node plugin

Full behaviour is in blockstor-csi's [`docs/tenant-key-encryption.md`](https://github.com/cozystack/blockstor-csi/blob/feat/tenant-key-encryption/docs/tenant-key-encryption.md). The draft there still encrypts golden images in place at first attach and derives keyslots from the passphrase; this proposal replaces the first with CDI copies and the second with the KEK. The points a reviewer needs:

- `CreateVolume` refuses (`InvalidArgument`) a `blockstor.cozystack.io/encryption: tenant-key` class without a node-stage Secret, with a fixed Secret namespace, or with `luks` in the layer list. It needs `--extra-create-metadata` on external-provisioner, which piraeus-operator sets; without it, `FailedPrecondition`. It records the encryption mode and key namespace on the volume under `Aux/tenant-key.cozystack.io/` (blockstor's REST API hides properties whose names contain "encrypt") and adds the 32 MiB LUKS2 header to the backing size.
- `CreateVolume` with a content source compares the source's recorded mode and key namespace with the target and refuses any mismatch, with a message pointing at a pod-based copy (CDI or a volume populator). The raw class for ciphertext backups is the one exception. A snapshot reports the size the user sees as its `restoreSize`.
- `NodeStageVolume` decodes `kek` from the Secret (or asks the KMS to decrypt `wrapped-kek`), opens the device with it as a key file and checks the header UUID against the one recorded. An existing mapper is reused only if it maps this device. dm-crypt is opened with `allow_discards`. The node plugin needs a writable `/run/cryptsetup` for cryptsetup's locks.
- A device without a header is formatted (one keyslot, pbkdf2 with minimum iterations) only when the volume is recorded as new, or as a first format that never finished, and blkid finds nothing on it. A volume recorded as formatted or ready whose header is gone is always refused, never formatted again. A plain volume reaching a tenant-key class by mistake is refused, not wiped.
- Format runs only when no other node holds the volume; otherwise the volume is only opened, which is what a live-migration target needs.
- An Event on the PVC per open and per close, with the node and `kek-id`.
- `NodeUnstageVolume` closes the mapper; expansion runs `cryptsetup resize` on the node.

Why above DRBD rather than below it:

| | LUKS below DRBD, keyring in blockstor | LUKS above DRBD in the node plugin |
|---|---|---|
| Replication and diskless attach | plaintext on the wire | ciphertext |
| Resync, evacuation, node replacement | new replica needs the key | no key needed |
| Replicas after a node reboot | down until the key is readable | come up without a key |
| Who sees tenant keys | blockstor satellite and controller read Secrets through a Role per tenant, all the time | only kubelet, through the node authorizer |
| Ciphertext backups | need an export below LUKS in blockstor | DRBD device is already ciphertext |
| Storage changes | Kubernetes concepts in the core, deviates from LINSTOR | none |
| Costs | the storage core carries tenants and Secrets | a driver fork to maintain until it goes upstream; the key opens only where attached; volumes created in another namespace need the PV reference resolved; copies across keys are full CDI copies over the network |

## Appendix B. Volumes created in another namespace

The PV's node-stage Secret reference is fixed when the volume is provisioned and cannot change afterwards. CDI and Velero create volumes in their own namespace and rebind them to the tenant's PVC, so the reference would name the wrong Secret. Ceph-CSI, Longhorn and Trident share this hazard. Verified against CDI v1.66.1 and Velero v1.18.4, the versions Cozystack ships:

| Flow | Created in | Tenant-key class |
|---|---|---|
| CDI import and upload, scratch space | target namespace | works |
| CDI PVC clone, `csi-clone` or `copy` | source namespace (`tmp-pvc-<uid>`), then rebound | needs resolution when the namespaces differ |
| CDI DataVolume from a snapshot | snapshot namespace, block restore | same key works; across a key boundary refused |
| VolumeSnapshot restore, same namespace | tenant namespace | works |
| Velero data mover backup | `cozy-velero`, deleted after upload | mapped to the raw class |
| Velero data mover restore | `cozy-velero`, then rebound | needs resolution |

1. For PVCs in an allowlist of platform namespaces (`cozy-public`, `cozy-velero`) and for CDI's clone PVCs, the driver resolves the owner namespace: for CDI from the target PVC (UID equal to the clone's `OwnedByUID` label, `dataSourceRef` a `VolumeCloneSource`, matching `dataSourceNamespace` and class, the `VolumeCloneSource` owned by a DataVolume in the target namespace); for Velero from the owning DataUpload's source or DataDownload's target. Any mismatch fails `CreateVolume` with `FailedPrecondition`, with no fallback. The patched external-provisioner writes the resolved namespace into the PV; it reads no Secrets. A tenant can only be the target of its own clone, so the lookup can only lead back to the tenant that asked.
2. A namespace hint in a PVC annotation is not safe: CDI and Velero copy the target PVC's annotations, which the tenant writes.
3. Velero could copy the tenant's Secret into `cozy-velero` (`SecretNames`). Not used: it puts every tenant's key into the Velero namespace, and the restored PV would point at a copy that is deleted afterwards.

Kubernetes' `CrossNamespaceVolumeDataSource` (KEP-3294) would make the resolution unnecessary for CDI once it is GA and CDI uses it; today it is alpha and CDI still clones through the source namespace.

## Appendix C. Other backends

Designed, not implemented. Each backend takes the KEK itself as its passphrase, in its own Secret shape. A driver for each closes the "not documented" cells by testing before it ships.

| | Ceph-CSI `metadata` KMS (also Rook) | Longhorn | Trident (`ontap-san`) | Portworx |
|---|---|---|---|---|
| Class option | `encrypted: "true"`, `encryptionKMSID` naming a KMS entry with no `secretNamespace` | `encrypted: "true"`, node-stage/publish/expand Secret in `${pvc.namespace}` | node-stage/publish/expand Secret in `${pvc.namespace}`, backend with `luksEncryption` | `secure: "true"` plus PVC annotations stamped by a webhook |
| Projection | `encryptionPassphrase` | `CRYPTO_KEY_VALUE`, `CRYPTO_KEY_PROVIDER: secret` | `luks-passphrase(-name)` | the key named by `px/secret-key` |
| Who reads the Secret | ceph-csi, which reads all Secrets upstream | kubelet; longhorn-manager | kubelet | Portworx, all namespaces by default |
| Crypto-shred on delete | yes, per-volume DEK wrapped under the passphrase | the passphrase is the LUKS passphrase | same as Longhorn | not documented |

Portworx is the one backend where a class alone is not enough: without a mutating webhook (`failurePolicy: Fail`) a `secure` class silently uses the cluster-wide key. External KMS modes (Ceph-CSI `vaulttokens`, Portworx Vault and cloud KMS) fit the KMS key source described above.

## Appendix D. References

- Implementation: [cozystack/cozystack#5525](https://github.com/cozystack/cozystack/pull/5525), [cozystack/blockstor-csi#1](https://github.com/cozystack/blockstor-csi/pull/1); not needed: [cozystack/blockstor#365](https://github.com/cozystack/blockstor/pull/365).
- Related: [user secrets API](../user-secrets-api/README.md); [tenant-supplied secrets by reference](https://github.com/cozystack/community/pull/82); earlier requests cozystack/cozystack#479, #844.
- Cozystack today: encrypted classes use one master passphrase (`packages/system/linstor/values.yaml:113-119`); tenants write only `apps.cozystack.io/*` (`packages/system/cozystack-basics/templates/clusterroles.yaml`); tenant Kubernetes clusters get remote-access LINSTOR classes under the same name (`packages/apps/kubernetes/templates/helmreleases/csi.yaml:65-72`).
- Kubernetes: [CSI secret templating](https://kubernetes-csi.github.io/docs/secrets-and-credentials-storage-class.html), [external-provisioner `--extra-create-metadata`](https://github.com/kubernetes-csi/external-provisioner#command-line-options), `VisitPVSecretNames` in [`pkg/api/v1/persistentvolume/util.go`](https://github.com/kubernetes/kubernetes/blob/master/pkg/api/v1/persistentvolume/util.go), KEP-3294.
- linstor-csi [v1.13.2](https://github.com/piraeusdatastore/linstor-csi/tree/v1.13.2); piraeus-operator v2.12.1 [`csi-controller-deployment.yaml`](https://github.com/piraeusdatastore/piraeus-operator/blob/v2.12.1/pkg/resources/cluster/csi-controller/csi-controller-deployment.yaml).
- CDI [v1.66.1](https://github.com/kubevirt/containerized-data-importer/tree/v1.66.1/pkg/controller) (`clone/planner.go`, `populators/clone-populator.go`, `datavolume/controller-base.go`, `tests/clone-populator_test.go`, `clone/csi-clone.go`, `clone/host-clone.go`, `clone/rebind.go`, `upload-controller.go`, `datavolume/clone-controller-base.go`); Velero [v1.18.4](https://github.com/vmware-tanzu/velero/tree/v1.18.4/pkg) (`exposer/csi_snapshot.go`, `exposer/generic_restore.go`, `types/node_agent.go`).
- Other backends: [Ceph-CSI v3.18.2 KMS](https://github.com/ceph/ceph-csi/blob/v3.18.2/internal/kms/secretskms.go), [Rook encryption](https://github.com/rook/rook/blob/v1.21.3/Documentation/Storage-Configuration/Ceph-CSI/ceph-csi-drivers.md#enable-rbd-and-cephfs-encryption-support), [Longhorn volume encryption](https://longhorn.io/docs/latest/advanced-resources/security/volume-encryption/), [Trident LUKS](https://github.com/NetAppDocs/trident/blob/main/trident-reco/security-luks.adoc), [Portworx PVC encryption](https://docs.portworx.com/portworx-enterprise/platform/secure/key-management/kubernetes-secrets/pvc-encryption-using-annotations).
