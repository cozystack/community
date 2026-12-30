# Per-volume encryption with namespace-scoped keys in the CSI driver

- **Title:** `Per-volume encryption with namespace-scoped keys in the CSI driver`
- **Author(s):** `@kvaps`

<!-- Proposal status and dates come from the PR and Git history.
     See README.md#proposal-status-and-dates in the parent directory. -->

## Overview

A StorageClass marked as tenant-key encrypts every volume with LUKS2 in the CSI node plugin, using a key from a Secret in the PVC's own namespace. Storage, replication and diskless attach only ever carry ciphertext, and no storage component reads a key. A volume can only be put under the key of its own namespace, and deleting the key makes everything under it unreadable. The key is either kept in the Secret itself or unwrapped on every stage by the tenant's own KMS, which the tenant can revoke at any time. All checks live in the driver, so it works on plain Piraeus and can go upstream to linstor-csi.

Draft implementation: [cozystack/blockstor-csi#1](https://github.com/cozystack/blockstor-csi/pull/1) (driver) and [cozystack/cozystack#5525](https://github.com/cozystack/cozystack/pull/5525) (DataVolume webhook, Velero mapping).

## Scope and related proposals

- [Tenant encryption keys](../tenant-encryption-keys-ui/README.md) is the Cozystack side on top of this backend: who writes the key Secret, lock and destroy, status, disaster recovery.
- [Tenant-supplied secrets by reference](https://github.com/cozystack/community/pull/82) is the seam through which a tenant can deliver the key Secret or a KMS token from its own store.
- [User secrets API](../user-secrets-api/README.md) owns platform-generated credentials and has no write path for tenant secrets; this proposal adds none either.
- Out of scope: disk-level encryption by the operator, keys the platform never stores in any form, and drivers for backends other than LINSTOR and blockstor (sketched in Appendix C).

## Decisions

- [0001. Lock is the absence of the key Secret, and the driver does not know about it](./decisions/0001-lock-is-the-absence-of-the-key-secret.md)

## Context

- Encrypted classes today use one cluster master passphrase set by the operator. LUKS sits below DRBD, so replication and diskless attach carry plaintext, and nobody but the operator holds a key. Earlier requests (cozystack/cozystack#479, #844) were closed without a design.
- Tenants already pick a class: `VMDisk.storageClass` and a `storageClass` field in about fifteen other applications. StorageClasses belong to the administrator.
- A CSI StorageClass can name its node-stage Secret by template, `${pvc.namespace}`. kubelet reads that Secret through the node authorizer and passes it to `NodeStageVolume`. Trident, Longhorn and Portworx deliver keys the same way (Alternatives, Prior art).

### The problem

- A namespace that must keep its data under its own key cannot use Cozystack storage today.
- Destroying a namespace's data means trusting that every replica and snapshot was deleted; there is no key to destroy.
- Replication and diskless attach carry plaintext even in encrypted classes.

## Goals

- One StorageClass serves every namespace; the key always comes from the PVC's namespace.
- A volume can only be put under the key of its own namespace, whichever way the PVC comes in: an application, a tenant Kubernetes cluster, a clone, a restore.
- Replication, diskless attach and replicas on disk carry ciphertext only.
- One key per namespace opens its volumes, snapshots and same-key clones, and no header changes over a volume's life.
- Deleting the key, or destroying the KMS key, makes every volume, snapshot and ciphertext backup under it unreadable.
- The driver works without Cozystack, and its refusals carry stable reasons.

### Non-goals

- A Cozystack API for keys (the companion proposal).
- Hiding data from platform administrators while a local key exists.
- Encrypting an existing volume in place (Future work).
- Encryption fields in application APIs.

## Design

### How it works

```mermaid
flowchart LR
  pvc["PVC in tenant-acme"] --> prov["external-provisioner<br/>PV names tenant-acme/default.encryption-key"]
  prov --> st["LINSTOR or blockstor<br/>plain DRBD resource"]
  kubelet["kubelet on the attach node"] -- "node authorizer" --> sec[("Secret default.encryption-key<br/>in tenant-acme")]
  kubelet -- "NodeStageVolume + Secret" --> node["node plugin<br/>LUKS2 on /dev/drbdX"]
  node -- "ciphertext" --> st
```

**1. The operator creates a tenant-key class.** One class serves every namespace. The Secret namespace is the `${pvc.namespace}` template, so a class cannot name another namespace's key. The parameter is the driver's own because piraeus-operator's webhook parses `linstor.csi.linbit.com/encryption` as a boolean. The label lets UIs find these classes. The annotation names the raw-ciphertext class that backups of this class go through.

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: replicated-tenant-key
  labels:
    encryption.cozystack.io/mode: tenant-key
  annotations:
    encryption.cozystack.io/raw-ciphertext-class: replicated-raw-ciphertext
provisioner: linstor.csi.linbit.com
parameters:
  linstor.csi.linbit.com/storagePool: "data"
  linstor.csi.linbit.com/autoPlace: "3"
  linstor.csi.linbit.com/layerList: "drbd storage"          # no luks layer; "storage" alone works too
  linstor.csi.linbit.com/allowRemoteVolumeAccess: "true"
  blockstor.org/encryption: "tenant-key"
  csi.storage.k8s.io/node-stage-secret-name: default.encryption-key
  csi.storage.k8s.io/node-stage-secret-namespace: ${pvc.namespace}
  csi.storage.k8s.io/node-expand-secret-name: default.encryption-key
  csi.storage.k8s.io/node-expand-secret-namespace: ${pvc.namespace}
volumeBindingMode: Immediate
allowVolumeExpansion: true
```

**2. Someone writes the key Secret into the namespace.** This proposal does not care who: an operator, External Secrets Operator through #82, or the key controller in the `cozystack-encryption` package (the companion proposal). The local source holds the KEK itself, 32 random bytes that never change for the life of the key. The writer labels the Secret so namespace backups never carry it.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: default.encryption-key
  namespace: tenant-acme
  labels:
    velero.io/exclude-from-backup: "true"
data:
  kek-id: <opaque stable ID>
  kek: <base64 of 32 random bytes>
```

The KMS source keeps the KEK in the tenant's OpenBao or Vault, encrypted by a transit key. The Secret holds the wrapped KEK and a token allowed only to decrypt with that key:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: default.encryption-key
  namespace: tenant-acme
  labels:
    velero.io/exclude-from-backup: "true"
stringData:
  kek-id: acme-2026-12
  wrapped-kek: "vault:v1:..."              # as the transit API returned it
  kms-address: https://bao.example.org:8200
  kms-key: tenant-acme-volumes
  kms-token: <token with decrypt on that key only>
  # optional: kms-mount (default transit), kms-namespace, kms-ca (PEM)
```

Until the companion proposal and #82 land, the operator, or a provider's own layer, puts either Secret in place.

**3. At `CreateVolume` the driver records and checks.** It records the volume's encryption mode and key namespace under `Aux/tenant-key.blockstor.org/`, opaque to the storage (see [Volume properties](#volume-properties)), and adds 33 MiB to the backing size: the 32 MiB LUKS2 header and 1 MiB of slack, so the payload is at least the requested size whatever the storage rounds to. For a clone or restore it compares the source's record with the target and refuses any mismatch (a key into a plain class, a plain volume into a key, or another namespace's key), pointing at a pod-based copy. No key is involved; the controller never reads Secrets.

**4. At `NodeStageVolume` the node plugin opens LUKS.** kubelet reads the Secret through the node authorizer, which only allows Secrets named by volumes of pods on that node, and passes its data along. The node plugin gets the KEK (decodes `kek`, or asks the KMS), opens LUKS2 on the DRBD device with it as a key file, stages the mapper and discards the KEK. A new volume is formatted first: its own random LUKS2 volume key, one keyslot, pbkdf2 with minimum iterations since the KEK is high-entropy. DRBD below sees only ciphertext, so resync, diskless attach and node replacement need no key. A class without DRBD (`layerList: storage`) gets LUKS directly on the storage device.

**5. Lock and destroy are the Secret.** The driver knows nothing about either. Lock means the Secret is not there for kubelet: whoever writes the key withholds it or moves it aside. Kubelet then fails the mount with "secret not found" and never calls the node plugin, so nothing opens again; open volumes stay open until their pod stops. The writer reports the reason; in Cozystack that is the key controller of the companion proposal.

Destroy means the Secret is deleted. With the local source, etcd backups keep the key until they expire, so destruction is final only after the etcd backup retention period.

The node plugin records an Event on the PVC on every open and close (`TenantKeyVolumeOpened`, `TenantKeyVolumeClosed`) with the node and the `kek-id`, never key material. A stage refused with `KmsAccessDenied`, `KmsDecryptFailed` or `KmsAddressNotAllowed` also records a Warning Event with that reason on the PVC, since kubelet reports a failed stage only as `FailedMount` or `FailedMapVolume` on the pod. A node records the same refusal of the same volume at most once in ten minutes and forgets it once the volume opens; the message is fixed text with the node's name, with nothing from the KMS answer, the token or the Secret. The key controller of the companion proposal reads these Events.

### Key sources

| | Local source | KMS source |
|---|---|---|
| Secret data | `kek-id`, `kek` | `kek-id`, `wrapped-kek`, `kms-address`, `kms-key`, `kms-token`; optional `kms-mount`, `kms-namespace`, `kms-ca` |
| On stage | decode `kek` | one transit `decrypt` call to the tenant's KMS |
| In the LUKS2 header | nothing beyond the keyslot | LUKS2 token `blockstor-kek` with `kek-id` and `wrapped-kek`, so snapshots and ciphertext backups carry them |
| Lock | the Secret withheld | the Secret withheld, or the tenant revokes the token or disables the key |
| Destroy | Secret deleted; final after etcd backup retention | KMS key destroyed; final at once |
| Rotation | none; a new key means a copy into a new volume | a KMS key version or a rewrap of `wrapped-kek`; headers do not change |

`kek` selects the local source and `wrapped-kek` the KMS source. A Secret with both or neither, a `kek` that does not decode to 32 bytes, or an earlier draft's shape is refused at stage, and nothing is formatted.

### KMS key source

The driver speaks one protocol, the Vault and OpenBao transit `decrypt`, over HTTPS only:

```text
POST {kms-address}/v1/{kms-mount}/decrypt/{kms-key}
X-Vault-Token: {kms-token}
X-Vault-Namespace: {kms-namespace}        # only when set
{"ciphertext": "{wrapped-kek}"}
-> {"data": {"plaintext": "<base64 of the 32-byte KEK>"}}
```

- OpenBao and Vault work directly, and so does any service that exposes this endpoint. Cloud KMS comes later, through such an adapter or a gRPC provider plugin.
- The tenant encrypts the KEK with its transit key once, with its own tooling, and puts the result in `wrapped-kek`.
- The call times out after 10 seconds. A 403, or an error answer saying `permission denied`, is `KmsAccessDenied`, which is how a revoked token or a disabled key looks; any other failure is `KmsDecryptFailed`. Either way nothing is formatted, and the KEK is zeroed after use and never logged.
- On first format the node plugin writes the `blockstor-kek` token into the header. On a stage where no other node holds the volume, if the Secret's `wrapped-kek` differs from the token's, the node plugin updates the token, so a rewrap after a KMS key rotation reaches the headers. A live-migration target stages while the source is still open, so it leaves the token alone, as it leaves format alone.
- The token sits in the tenant's namespace and reaches the node plugin as part of the node-stage Secret, like the local key. No cluster-wide token creation and no cluster-wide Secret read is needed.
- Token renewal: until #82 delivers the token from the tenant's store, whoever wrote the Secret (the provider, on its own or for the tenant) renews the token before it expires. With an expired token a volume does not stage after a restart; volumes already open keep running.
- Network: every node needs egress to the tenant's KMS, and the provider opens that access. A KMS outage blocks stages of that tenant only; open volumes are not affected.
- The node plugin calls only addresses on an operator allowlist, its `--kms-allowed-addresses` flag: a comma-separated list of https base URLs, where an empty list allows no KMS at all. A Secret naming another address is refused at stage with `KmsAddressNotAllowed`. The allowlist is required before #82, when `kms-address` and `kms-ca` become tenant input: the node plugin is privileged on the host network, and without the allowlist a tenant could point it at internal endpoints. The client follows no redirects and never puts a response body into an Event or a log.
- KMS availability is the tenant's responsibility.

### Copies across keys

A copy into another key (a VM disk from a plain golden image, a clone from another namespace) is a CDI host-assisted copy. CDI mounts the source in one pod and the new target in another, kubelet stages each with its own key, and the target gets a fresh LUKS2 volume key. The target never shares a volume key with its source. Clones under the same key keep the fast block-level `csi-clone`.

On plain Piraeus one class annotation is enough, `cdi.kubevirt.io/clone-strategy: copy`. Cozystack sets `cloneStrategyOverride: csi-clone` globally, so a webhook in lineage-controller-webhook marks DataVolumes that cross a key boundary with `cdi.kubevirt.io/cloneType: copy`, which CDI honors before the global override (Appendix B). The webhook runs with `failurePolicy: Fail`, only for DataVolumes that involve a tenant-key class, in tenant namespaces (including `tenant-root`) and `cozy-public`. It lives there for now, as a known link (see Links to other parts).

The cost is a full copy over the network: a VM disk from a golden image costs its full size on every replica, where a plain clone was thin. dm-crypt runs with `allow_discards`, so `fstrim` in the guest gives free space back.

### Backups and clones

| Path | Result |
|---|---|
| Snapshot restore or clone, same key | works; block-level `csi-clone`, the copy opens with the same KEK |
| VM disk from a golden image in `cozy-public` | works; CDI copy under the namespace's key |
| Clone from namespace A into B | works with A's consent (CDI's `datavolumes/source` authorization) |
| Snapshot restore into another key | refused; restore in the source namespace, then clone |
| Velero backup | ciphertext; the VM backup side reads the class's `raw-ciphertext-class` annotation and maps the class to it in Velero's `backupPVC`, and that class stages without opening LUKS. The driver refuses to provision a data-mover PVC in a tenant-key class, so a missing mapping fails the backup instead of uploading plaintext. Filesystem volumes cannot be backed up this way |
| Velero restore, same cluster | works; opens with the namespace's key |
| Restore where the local key is gone | unreadable; with the KMS source it opens wherever the tenant's KMS is reachable |
| Application-level backups | plaintext, outside the key |
| Anything, once the key is destroyed | unreadable; backups follow their own retention |

CDI and Velero create some volumes in their own namespace and rebind them later, so `${pvc.namespace}` would name the wrong key. A small external-provisioner patch resolves the real target namespace from CDI and Velero objects and reads no Secrets (Appendix B).

### Refusal reasons

Each refusal message starts with a stable reason, so layers on top can translate it.

| Reason | Where it shows | When |
|---|---|---|
| `KeyBoundary` | PVC `ProvisioningFailed` event | a clone or restore whose source and target differ in mode or key namespace |
| `SourceEncryptionUnknown` | PVC event | the driver cannot tell whether the source is encrypted |
| `EncryptionNotEnabled` | PVC event | the class asks for a mode this driver does not run |
| `InvalidTenantKeyClass` | PVC event | an unknown `blockstor.org/encryption` value, no node-stage Secret, a fixed Secret namespace, or `luks` in the layer list |
| `UnsupportedAccessMode` | PVC event | a tenant-key ReadWriteMany filesystem volume, or a raw-ciphertext filesystem volume |
| `PVCNamespaceMissing` | PVC event | external-provisioner runs without `--extra-create-metadata` |
| `KeyMalformed` | pod event | both or neither of `kek` and `wrapped-kek`, a `kek` that is not 32 bytes, or an earlier draft's shape |
| `KeyMismatch` | pod event | the key does not open the volume's header |
| `KmsAccessDenied` | pod event, and a Warning Event on the PVC | the KMS answers 403 or `permission denied`: the token is revoked or the key disabled |
| `KmsDecryptFailed` | pod event, and a Warning Event on the PVC | any other KMS failure: unreachable, timeout, a bad answer |
| `KmsAddressNotAllowed` | pod event, and a Warning Event on the PVC | the Secret names a KMS address that is not in `--kms-allowed-addresses` |
| `DataMoverUnmapped` | PVC event | a Velero data-mover backup PVC, one owned by a DataUpload, in a tenant-key class: the class has no raw-ciphertext mapping. Restore PVCs, owned by a DataDownload, are not refused: they are provisioned in the raw-restore phase described below |
| `SnapshotRestoreAcrossKeys` | admission denial | a DataVolume restores a snapshot into another key |
| `TenantKeyToPlainClass` | admission denial | a clone from a tenant-key volume into a plain class |

### Contract

Other parts rely on these items. Each lives where its reader lives, so the driver carries no Cozystack names on its way upstream:

| Item | Written by | Read by | Contract lives in |
|---|---|---|---|
| Key Secret format, both sources, with `velero.io/exclude-from-backup` | the key controller (companion proposal), an operator, ESO after #82 | node plugin | blockstor-csi |
| Class parameters (`blockstor.org/encryption`, node-stage Secret template) | administrator | driver | blockstor-csi |
| Volume properties under `Aux/tenant-key.blockstor.org/` (below) | driver | driver; key controller (companion proposal) | blockstor-csi |
| Warning Events `KmsAccessDenied`, `KmsDecryptFailed`, `KmsAddressNotAllowed` on the PVC | node plugin | key controller | blockstor-csi |
| Class label `encryption.cozystack.io/mode` | administrator | key controller, console | cozystack |
| Class annotation `encryption.cozystack.io/raw-ciphertext-class` | administrator | VM backup side | cozystack |

A `kek-id` that starts with `g`, a number and a dash, such as `g2-`, is reserved for the key controller, which puts the key generation there. An operator or ESO writing an external key must use another form. The driver does not interpret the value.

The contract comes with fixtures: valid and broken Secrets, classes and volume property sets, kept in blockstor-csi and tagged with it. The driver's CI runs the Secrets and classes through its own checks and compares the property sets with what it writes. A repository on the other side keeps a copy taken from the tag of the driver it ships, records that tag, and its CI fails when the tag differs from the pinned driver's or when its own code reads or renders something that does not match. So a change in the driver fails the pull request that bumps the driver, not someone else's e2e.

#### Volume properties

The driver keeps a volume's encryption record in resource definition properties, which travel with clones and snapshots. A reader outside the driver, such as the key controller, reads these four and nothing else:

| Property | Values |
|---|---|
| `Aux/tenant-key.blockstor.org/mode` | `tenant-key` or `raw-ciphertext`; absent on a plain volume |
| `Aux/tenant-key.blockstor.org/owner-namespace` | the namespace whose key Secret opens the volume |
| `Aux/tenant-key.blockstor.org/kek-id` | the `kek-id` the header was formatted with, or `-` until the first format |
| `Aux/tenant-key.blockstor.org/phase` | `new`, `formatting`, `formatted`, `ready` or `raw-restore`; `-` on a `raw-ciphertext` volume |

`-` is the unset value: the driver always writes every key, because a clone inherits its source's properties and a key left out would carry the source's value. A reader treats `-` as absent. Phases: `new` is provisioned empty and formatted at the first stage; `formatting` means the format was about to run and is repeated on a device without a header; `formatted` has a header but maybe no filesystem yet; `ready` is in use, and a missing header is an error; `raw-restore` is a Velero restore writing ciphertext, header included, into the raw device, which is staged without LUKS until the header appears. The other keys under the prefix (`luks-uuid`, `mkfs-params`, `reserve-bytes`) are the driver's own and may change. The fixtures hold a property set for a plain volume and for each mode and phase.

`velero.io/exclude-from-backup` protects the key only if every writer sets it. The driver cannot check it: kubelet hands it only the Secret's data, and reading labels would need `get` on Secrets from every node. In Cozystack, a MutatingAdmissionPolicy in the `cozystack-encryption` package sets it instead: `velero.io/exclude-from-backup: "true"` on `default.encryption-key` and `default.disabled-encryption-key` on every create and update, whoever writes them. MutatingAdmissionPolicy is alpha in Kubernetes 1.32, beta and off by default in 1.34 and stable in 1.36; the package renders the policy only where the API server serves `admissionregistration.k8s.io/v1`, or `v1beta1`. Where it is not served, and on plain Piraeus, the label stays the writer's duty. The key controller always sets it, so only keys written by someone else can miss it.

### Links to other parts

Cozystack is moving towards parts that are released separately (#106). Three links in this design reach across parts. Each is written down here with what holds it and where it goes.

| Link | Why it exists | How it is held | Where it goes |
|---|---|---|---|
| DataVolume webhook in lineage-controller-webhook | Cozystack forces `csi-clone`, so copies across keys must be marked | only DataVolumes that involve a tenant-key class; it shares the binary with the generic webhook, so a bug there can block tenant admission | a VM-side component with its own proposal, which also takes the other VM-specific work |
| CDI and Velero namespace resolution in the driver | CDI and Velero provision through their own namespace (Appendix B) | tests pinned to the CDI and Velero versions Cozystack ships, so an upgrade that changes the flow fails CI, not a cluster | removed once KEP-3294 is GA and CDI uses it |
| Velero `backupPVC` mapping | the data mover must not open LUKS | the class annotation from the contract; the VM backup side writes the mapping; the driver refuses unmapped data-mover PVCs | stays, as a contract |

## User-facing changes

- Administrators create tenant-key classes with the label and the raw-ciphertext annotation as above; other backends in Appendix C.
- Writers of the key Secret use the format above; the companion proposal covers Cozystack.
- Refusals carry the stable reasons above.

| Component | Change |
|---|---|
| linstor package (`packages/system/linstor`, the chart for Cozystack block storage whichever backend is selected) | ships blockstor-csi and its patched external-provisioner instead of linstor-csi; a writable `/run/cryptsetup`; driver RBAC adds `get` on PVCs, StorageClasses, `volumeclonesources`, DataUploads and DataDownloads; the node plugin gets a token with `get` on PVs and `create` and `patch` on Events, and no Secret access |
| `cozystack-encryption` package | the MutatingAdmissionPolicy for the Velero label on key Secrets, next to the key controller of the companion proposal |
| lineage-controller-webhook | the DataVolume webhook |
| VM backup side (the Velero driver of backupstrategy-controller, or the VM-side component) | writes `backupPVC` from the class annotation |
| cozystack-controller, cozystack-api | no change |
| blockstor, LINSTOR, applications | no change |

## Upgrade and rollback compatibility

- Additive. Nothing changes until an administrator creates a tenant-key class; for other classes blockstor-csi behaves as linstor-csi v1.13.2.
- Rolling back to linstor-csi once a tenant-key volume exists is not supported: linstor-csi would publish the LUKS device as is. The release notes say so.
- No migration of existing volumes; a volume moves under a key by cloning it into a tenant-key class.
- Volumes made with the earlier drafts' key formats are test volumes and are recreated.

## Security

| Promise | Rests on |
|---|---|
| No storage component and no driver controller reads a key; no key travels in a storage request | only kubelet reads the Secret, through the node authorizer, on a node running a pod that uses the volume |
| A volume can only be put under its own namespace's key | administrators own StorageClasses; the class has no form naming another namespace; external-provisioner writes the PV; the driver's check at `CreateVolume` |
| A copy across keys never shares a volume key with its source | copies are CDI copies into an empty target |
| Replication, diskless attach and replicas on disk carry ciphertext only | LUKS above DRBD |
| A ciphertext backup never uploads plaintext | the driver refuses to provision a data-mover PVC in a tenant-key class |

What it does not promise:

- Local source: platform administrators, anyone with etcd access and anyone with an etcd backup can read the key while it exists in any of them. The operator guide requires a documented etcd backup retention period.
- KMS source: the KMS does not hide the key from a running platform. While the tenant grants access, the platform can unwrap. Revocation stops the platform from fetching the KEK again, every use shows in the tenant's audit log, and nothing at rest (etcd and its backups) decrypts data after revocation.
- KMS source: revocation does not help against a KEK already taken. The KEK passes through node plugin memory on every stage and never changes; a KMS key version or a rewrap changes only the wrapping. A KEK captured while the token was valid keeps working after revocation and after the KMS key is destroyed.
- KMS source: the tenant should narrow the token to `decrypt` on one key, with `token_bound_cidrs` set to the node IPs and a short TTL. A short TTL means someone renews it (see KMS key source).
- Root on a node that runs one tenant-key volume can fetch that key Secret with kubelet's credentials, and with it open every volume under that key. With the KMS source the same holds while the token is valid.
- No rotation in the local source, so nothing revokes a key that was read. Recovering from a compromise means a new key and a copy of every volume. Each volume records its `kek-id` in its properties, and snapshots carry it; the companion proposal's key controller reads it there to avoid minting a key over existing data.
- A lock or delete does not close open volumes.
- `allow_discards` lets the storage operator see which blocks are free.
- A copy across keys moves plaintext between CDI's pods, inside CDI's TLS connection.
- A class created without the parameter is a plain class. The driver refuses a class whose Secret namespace is not `${pvc.namespace}`.

## Failure and edge cases

| Case | Behaviour |
|---|---|
| Secret missing or withheld | the pod waits in `ContainerCreating` with a kubelet event; nothing is formatted; the next stage attempt proceeds once the Secret is there |
| Secret malformed | stage fails with `FailedPrecondition` before the device is touched |
| KMS access revoked | stage fails with `KmsAccessDenied`; this is the tenant's lock |
| First format interrupted | retried only while the device is still empty; a formatted volume whose header is gone is refused, never formatted again |
| Size | the driver adds 33 MiB, the 32 MiB header and 1 MiB of slack, to the backing size, so a volume exposes at least the requested size and a same-size copy fits |
| Key withheld during a drain | live-migration targets cannot stage, so the drain blocks on those VMs |
| Namespace deleted | the Secret goes with it, and everything under the key is unreadable at once |
| KMS unreachable | stages of that tenant fail with an event; open volumes are not affected |
| KMS token expired | the next stage fails with `KmsAccessDenied` until the token is renewed; open volumes are not affected |
| Velero backup without the class mapping | the data-mover PVC is not provisioned; the backup fails with `DataMoverUnmapped` instead of uploading plaintext |
| lineage-controller-webhook down | DataVolumes in its scope cannot be created; existing volumes are not affected |
| Tenant-key class deleted while in use | volumes keep opening; expansion and new clones stop, as for any deleted class |

## Testing

- Unit: the LUKS state machine against a fake cryptsetup and blkid, source selection, the transit call against a fake KMS (403, timeout, token refresh), class validation and every reason, the data-mover refusal, the allowlist, including an empty one, and redirect handling, the header token left alone while another node holds the volume, every CDI and Velero resolution mismatch, the webhook.
- Contract: the fixtures run through the driver, and each writer checks its output against them in its own CI.
- Version pins: CDI and Velero resolution tests against the versions Cozystack ships.
- helm-unittest: the linstor package, the webhook configuration, the Velero mapping; in the `cozystack-encryption` package, the label policy rendered only where its API is served.
- E2E on the blockstor lane: two namespaces with keys; ciphertext on DRBD and every replica; a class without DRBD; reboot, restart, resync and diskless attach without a key; a withheld Secret; same-key restore and clone; CDI copies from a golden image and across namespaces; a snapshot restore across keys rejected; Velero backup and restore with no key Secret in the backup; live migration; the KMS source against OpenBao, including a revoked token; a Velero backup without the mapping failing.
- Pending: a fio comparison against the plain class, and a stage storm on one node, both for the local and the KMS source. For the KMS source a storm is one transit call per volume, each with a 10-second timeout.

A first draft of the driver already passed most of these on a test stand, including live migration of a VM with LUKS open on both nodes. The KEK format is re-tested on the same lanes.

## Rollout

1. blockstor-csi with node-plugin LUKS, the local and KMS sources and the `CreateVolume` checks, shipped by the linstor package.
2. The contract and its fixtures; the DataVolume webhook in lineage-controller-webhook; CDI and Velero namespace resolution with version-pinned tests; the class annotation, with the VM backup side writing `backupPVC`.
3. The companion proposal's key management.
4. Administrator guide: the example class, the Secret format, the cost of copies, drains with withheld keys, the etcd retention rule.
5. Later: cloud KMS through an adapter, other backends on demand, the driver part offered upstream to piraeus linstor-csi.

### Future work

Online LUKS2 encryption in place (`cryptsetup reencrypt --encrypt`) would cover plain to key and golden images without a full copy. Constraints: a single attachment while it runs, resume after interruption, and snapshots taken before it completes are partly plaintext.

Once #82 lands and `kms-address` becomes tenant input, the node plugin could read `--kms-allowed-addresses` from a mounted file and reload it on change, so a new tenant KMS does not need a restart of every node plugin. Not designed yet: the file format, and whether a stage refused by an older list is retried at once.

## Open questions

1. Provisioner name: keep `linstor.csi.linbit.com` or register the fork under its own. Proposed: keep it in the first release, so existing PVs and classes move over unchanged.
2. Where the driver changes live. Proposed: `cozystack/blockstor-csi` now, changes kept in separate files, offered upstream to piraeus linstor-csi.
3. A second backend: is the cluster-wide Secret read of Ceph-CSI and Portworx acceptable? Proposed: yes for Ceph with a documented warning; Portworx waits for a user who needs it.
4. Ship an example tenant-key class in the linstor package values, off by default, or only document it. Proposed: document only.

## Alternatives considered

| Option | Why not |
|---|---|
| A wrap layer in the local Secret, a passphrase or raw key wrapping the KEK (the second draft) | whoever reads the Secret reads the wrap key too, so it protects nothing; the rotation it allowed revokes nothing |
| Keyslots derived from a passphrase, old versions kept until every volume moves (the first draft) | rotation rewrites headers only at the next stage; snapshots and backups keep old keyslots and become unreadable when versions are pruned |
| Tenant keyring inside blockstor, LUKS below DRBD (cozystack/blockstor#365) | tenants and Secrets in the storage core; plaintext on the wire; resync needs the key; storage reads every key (Appendix A) |
| A StorageClass per namespace | namespaces × classes cluster objects, plus a policy to keep namespaces off each other's classes |
| LINSTOR per-volume passphrases | wrapped under the master key, so no crypto-shred |
| A key named per PVC through annotations | the PVC creator writes annotations; external-provisioner cannot template a namespace from them |
| A provisioner secret, failing at PVC creation | puts the key into `CreateVolume`; the pod event already says what is missing |
| Copy across keys at provisioning, the provisioner reading keys | `get` on every namespace's key Secret, keys in `CreateVolume` |
| Hand the source key to the target, as ceph-csi does across KMS configurations | the target owns the source's key and shares its volume key; cluster-wide Secret and token access |
| KMS identity through CSI `tokenRequests` | kubelet passes those tokens only to `NodePublishVolume`, not `NodeStageVolume`, where LUKS opens |
| KMS identity through cluster-wide token creation (ceph-csi `vaulttenantsa`) | the node plugin could mint a token for any ServiceAccount in any namespace |
| Lock as a namespace label the node plugin checks on stage (the merged version of this proposal) | platform state in the driver, rules for a missing label, and no reach into `tenant-root`; see decision 0001 |
| A Warning Event from the node plugin for a key Secret without the Velero label | kubelet hands the driver only the Secret's data; reading labels would need `get` on Secrets from every node |
| The Velero label set by lineage-controller-webhook | it would work on every Kubernetes version, but puts storage-specific code into a generic core webhook |
| Secrets Store CSI Driver providers for KMS access | every provider is built around pod identity, which does not exist at `NodeStageVolume` (evidence below) |
| Helper pods copying at the target's first stage | a full copy inside `NodeStageVolume` hits kubelet's stage timeout |
| Header slot swap, then background reencrypt | the target shares the source's volume key until reencrypt finishes |

Secrets Store CSI Driver providers, checked at these releases: AWS 3.2.0 ignores `secrets` and needs a pod ServiceAccount token; Vault provider v1.8.0 ignores `secrets` and needs a JWT or creates a pod-bound token; Azure v1.8.2 accepts only a static service principal; GCP v1.22.0 accepts a key.json only with `ALLOW_NODE_PUBLISH_SECRET=true` on its DaemonSet.

### Prior art

| | Key per | Where the key comes from | Rotation |
|---|---|---|---|
| [Trident](https://docs.netapp.com/us-en/trident/trident-reco/security-luks.html) (ONTAP SAN) | volume | node-stage Secret by `${pvc.name}` and `${pvc.namespace}` | `previous-luks-passphrase` next to the current one |
| [Longhorn](https://longhorn.io/docs/1.13.0/advanced-resources/security/volume-encryption/) | volume | node-stage Secret by `${pvc.name}` and `${pvc.namespace}` | not stated |
| [Portworx](https://docs.portworx.com/portworx-enterprise/platform/secure/key-management/kubernetes-secrets/pvc-encryption-using-annotations) | PVC | Secret named by PVC annotations; also Vault Transit and cloud KMS | not stated |
| ceph-csi RBD | volume | a KMS per class: one passphrase, a per-volume DEK wrapped by a Secret in the PVC namespace, or Vault | `RotateEncryptionKey` changes the keyslot passphrase |

ceph-csi also refuses clones between encrypted and plain volumes, and its controller and node plugin get cluster-wide `get` on Secrets and ServiceAccounts and `create` on `serviceaccounts/token`. This proposal differs in keeping one key per namespace, copying into a fresh volume key instead of re-wrapping the source's, and keeping all key access in the tenant's namespace.

## Appendix A. Node plugin

Full behaviour is in blockstor-csi's [`docs/tenant-key-encryption.md`](https://github.com/cozystack/blockstor-csi/blob/feat/tenant-key-encryption/docs/tenant-key-encryption.md).

- `CreateVolume` needs `--extra-create-metadata` on external-provisioner, which piraeus-operator sets. Properties go under `Aux/tenant-key.blockstor.org/` because blockstor's REST API hides properties whose names contain "encrypt". A snapshot reports the size the user sees as its `restoreSize`.
- `NodeStageVolume` checks the header UUID against the recorded one and reuses an existing mapper only if it maps this device. It needs a writable `/run/cryptsetup` for cryptsetup's locks.
- A device is formatted only when the volume is recorded as new, or as a first format that never finished, and blkid finds nothing on it. A plain volume reaching a tenant-key class by mistake is refused, not wiped.
- Format runs only when no other node holds the volume; otherwise the volume is only opened, which is what a live-migration target needs.
- `NodeUnstageVolume` closes the mapper; expansion runs `cryptsetup resize` on the node.

Why above DRBD rather than below:

| | LUKS below DRBD, keyring in blockstor | LUKS above DRBD in the node plugin |
|---|---|---|
| Replication and diskless attach | plaintext on the wire | ciphertext |
| Resync, node replacement | new replica needs the key | no key needed |
| Replicas after a node reboot | down until the key is readable | up without a key |
| Who sees keys | blockstor reads Secrets through a Role per tenant | only kubelet |
| Ciphertext backups | need an export below LUKS | DRBD device is already ciphertext |
| Costs | Kubernetes concepts in the storage core | a driver fork until it goes upstream; full CDI copies across keys |

## Appendix B. CDI and Velero

The PV's node-stage Secret reference is fixed at provisioning. CDI and Velero create some volumes in their own namespace and rebind them to the tenant's PVC. Ceph-CSI, Longhorn and Trident share this hazard. Verified against CDI v1.66.1 and Velero v1.18.4:

| Flow | Created in | Tenant-key class |
|---|---|---|
| CDI import and upload, scratch space | target namespace | works |
| CDI PVC clone, `csi-clone` or `copy` | source namespace (`tmp-pvc-<uid>`), then rebound | needs resolution |
| CDI DataVolume from a snapshot | snapshot namespace | same key works; across keys refused |
| VolumeSnapshot restore, same namespace | tenant namespace | works |
| Velero data mover backup | `cozy-velero` | mapped to the raw class; refused with `DataMoverUnmapped` otherwise |
| Velero data mover restore | `cozy-velero`, then rebound | needs resolution; provisioned in the `raw-restore` phase |

- Resolution: for PVCs in the namespaces listed in `--encryption-platform-namespaces` (empty by default; the linstor package sets `cozy-public` and `cozy-velero`) and CDI's clone PVCs in any namespace, the driver finds the owner namespace. For CDI it follows the target PVC (UID equal to the clone's `OwnedByUID` label, `dataSourceRef` a `VolumeCloneSource` owned by a DataVolume in the target namespace); for Velero the owning DataUpload or DataDownload. Any mismatch fails `CreateVolume`, with no fallback. The patched external-provisioner writes the resolved namespace into the PV.
- A namespace hint in a PVC annotation is not safe: CDI and Velero copy the target PVC's annotations, which the tenant writes.
- Velero's `SecretNames` copy is not used: it would put every tenant's key into `cozy-velero`.
- These flows are tested against CDI v1.66.1 and Velero v1.18.4; a version bump that changes them fails CI.
- KEP-3294 (`CrossNamespaceVolumeDataSource`) would remove the need for CDI once GA and used by CDI.
- CDI code paths: the class profile sets the strategy without a global override (`clone/planner.go:330-344`); annotations are copied from the DataVolume to its PVC (`datavolume/controller-base.go:1149-1152`); `cloneType` is honored before the global override (`populators/clone-populator.go:348-350`, e2e in `tests/clone-populator_test.go:327-346`); `sourceRef` DataVolumes take the same path (`datavolume/controller-base.go:395-421`); a forced cross-key snapshot restore would first restore into the alphabetically first class of the driver (`clone/planner.go:843-861`).
- ceph-csi's cross-KMS re-wrap: `internal/rbd/encryption.go:181-267`; its RBAC: `deploy/rbd/kubernetes/csi-provisioner-rbac.yaml`, `csi-nodeplugin-rbac.yaml`.

## Appendix C. Other backends

Designed, not implemented. Each backend takes the KEK as its passphrase in its own Secret shape; untested cells are closed before a driver ships.

| | Ceph-CSI `metadata` KMS (also Rook) | Longhorn | Trident (`ontap-san`) | Portworx |
|---|---|---|---|---|
| Class option | `encrypted: "true"`, `encryptionKMSID` without `secretNamespace` | `encrypted: "true"`, Secrets in `${pvc.namespace}` | Secrets in `${pvc.namespace}`, backend with `luksEncryption` | `secure: "true"` plus PVC annotations from a webhook |
| Field | `encryptionPassphrase` | `CRYPTO_KEY_VALUE` | `luks-passphrase` | the key named by `px/secret-key` |
| Who reads the Secret | ceph-csi, all Secrets | kubelet; longhorn-manager | kubelet | Portworx, all namespaces |
| Crypto-shred on delete | yes | yes | yes | not documented |

Without a mutating webhook a Portworx `secure` class silently uses the cluster-wide key.

## Appendix D. References

- Implementation: [cozystack/cozystack#5525](https://github.com/cozystack/cozystack/pull/5525), [cozystack/blockstor-csi#1](https://github.com/cozystack/blockstor-csi/pull/1); not needed: [cozystack/blockstor#365](https://github.com/cozystack/blockstor/pull/365).
- Cozystack today: the master passphrase (`packages/system/linstor/values.yaml:113-119`); `VMDisk.storageClass` (`packages/apps/vm-disk/values.yaml:34-37`); tenants write only `apps.cozystack.io/*` (`packages/system/cozystack-basics/templates/clusterroles.yaml`); tenant Kubernetes clusters get remote-access classes under the same name (`packages/apps/kubernetes/templates/helmreleases/csi.yaml:65-72`).
- Kubernetes: [CSI secret templating](https://kubernetes-csi.github.io/docs/secrets-and-credentials-storage-class.html), [external-provisioner `--extra-create-metadata`](https://github.com/kubernetes-csi/external-provisioner#command-line-options), `VisitPVSecretNames` in [`pkg/api/v1/persistentvolume/util.go`](https://github.com/kubernetes/kubernetes/blob/master/pkg/api/v1/persistentvolume/util.go), KEP-3294.
- linstor-csi [v1.13.2](https://github.com/piraeusdatastore/linstor-csi/tree/v1.13.2); piraeus-operator v2.12.1 [`csi-controller-deployment.yaml`](https://github.com/piraeusdatastore/piraeus-operator/blob/v2.12.1/pkg/resources/cluster/csi-controller/csi-controller-deployment.yaml).
- CDI [v1.66.1](https://github.com/kubevirt/containerized-data-importer/tree/v1.66.1/pkg/controller); Velero [v1.18.4](https://github.com/vmware-tanzu/velero/tree/v1.18.4/pkg) (`exposer/csi_snapshot.go`, `exposer/generic_restore.go`, `types/node_agent.go`).
- Vault [transit decrypt API](https://developer.hashicorp.com/vault/api-docs/secret/transit#decrypt-data); Secrets Store CSI Driver providers for AWS 3.2.0, Vault v1.8.0, Azure v1.8.2, GCP v1.22.0.
- Other backends: [Ceph-CSI v3.18.2 KMS](https://github.com/ceph/ceph-csi/blob/v3.18.2/internal/kms/secretskms.go), [Rook encryption](https://github.com/rook/rook/blob/v1.21.3/Documentation/Storage-Configuration/Ceph-CSI/ceph-csi-drivers.md#enable-rbd-and-cephfs-encryption-support), [Longhorn](https://longhorn.io/docs/latest/advanced-resources/security/volume-encryption/), [Trident LUKS](https://github.com/NetAppDocs/trident/blob/main/trident-reco/security-luks.adoc), [Portworx](https://docs.portworx.com/portworx-enterprise/platform/secure/key-management/kubernetes-secrets/pvc-encryption-using-annotations).
