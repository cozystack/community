# Tenant-supplied volume encryption keys

- **Title:** `Tenant-supplied volume encryption keys: one write-only API, opt-in by StorageClass, encryption in the CSI driver`
- **Author(s):** `@kvaps`

<!-- Proposal status and dates come from the PR and Git history.
     See README.md#proposal-status-and-dates in the parent directory. -->

## Overview

A tenant admin sets a passphrase once through the Cozystack API. Every volume the tenant then creates in a tenant-key StorageClass is encrypted with it, in any application that lets the tenant pick a storage class. Volumes open by themselves when a pod starts, as long as the key exists. Deleting the key makes every volume and snapshot under it unreadable for good, and setting the same passphrase again does not bring them back. Nobody can read the passphrase back through the API, including the admin who set it.

Encryption happens in the CSI node plugin, LUKS on top of DRBD, so the storage only ever replicates ciphertext and never sees a tenant key. The driver part stands on its own: the key comes from the PVC's namespace through standard `${pvc.namespace}` node-stage secret templating, and every safety check lives in the driver, so it works on plain Piraeus and can go upstream to linstor-csi. blockstor and LINSTOR do not change. What Cozystack adds on top (the write-only key API, a DataVolume webhook, lock and destroy) is convenience. Copies that cross a key boundary (a VM disk from a plain golden image, a clone from another tenant) are CDI host-assisted copies, where kubelet opens each side with its own key.

Draft implementation: [cozystack/cozystack#5525](https://github.com/cozystack/cozystack/pull/5525) (API, RBAC, controller) and [cozystack/blockstor-csi#1](https://github.com/cozystack/blockstor-csi/pull/1) (driver, see its [`docs/tenant-key-encryption.md`](https://github.com/cozystack/blockstor-csi/blob/feat/tenant-key-encryption/docs/tenant-key-encryption.md)).

## Scope and related proposals

- [User secrets API](../user-secrets-api/README.md) sets the shape this API copies: an aggregated `core.cozystack.io` view with no plaintext, a TokenRequest-style subresource for the write, `preconditions.resourceVersion` for races. That API generates values; this one takes a value from the tenant, so it is a new `set` subresource rather than an extension of `mint`.
- [Tenant-supplied secrets by reference](https://github.com/cozystack/community/pull/82) is the route for tenants that want to bring a key from their own secret store. Keys held in an external KMS are a later extension of this API (Appendix E).
- Out of scope: disk-level encryption by the operator, hold-your-own-key (a passphrase the platform never stores), and drivers for backends other than LINSTOR and blockstor, which are designed in Appendix E but not implemented.

## Decisions

None yet. Decision records go to `./decisions/` as implementation proceeds.

## Context

- Encrypted classes today use one cluster master passphrase set by the operator (`packages/system/linstor/values.yaml:113-119`). LUKS sits below DRBD, so replication and diskless attach carry plaintext. A tenant can pick an encrypted class but holds no key of its own, cannot rotate it and cannot destroy data by destroying a key. Earlier requests (cozystack/cozystack#479, #844) were closed without a design.
- Tenants write `apps.cozystack.io/*` only, and no tenant role can read or write core `secrets` (`packages/system/cozystack-basics/templates/clusterroles.yaml`). A passphrase cannot go into application values: everyone with `get` on the application would read it, and it would land in the HelmRelease and in Helm history.
- Applications already let the tenant pick a class: `VMDisk.storageClass` (`packages/apps/vm-disk/values.yaml:34-37`) and a free `storageClass` string in about fifteen other applications. StorageClasses belong to the administrator, who creates `replicated` at install.
- A CSI StorageClass can name its node-stage Secret by template, `csi.storage.k8s.io/node-stage-secret-namespace: ${pvc.namespace}`. external-provisioner resolves it from the PVC and writes it into the PV; kubelet reads that Secret through the node authorizer and passes it to `NodeStageVolume`. Longhorn and Trident deliver their LUKS passphrase this way.

### The problem

- A tenant that must hold its own key for data at rest cannot use Cozystack storage today.
- A tenant that leaves cannot prove its data is gone short of trusting that every replica and snapshot was deleted.
- Each backend people run besides LINSTOR (Ceph through Rook, Longhorn, Trident, Portworx) takes a tenant's passphrase in its own incompatible way, so an API built around one of them would have to be replaced to support another.

## Goals

- A tenant admin sets, replaces and deletes the tenant's key through the Cozystack API. Nobody reads it back through the API.
- A tenant viewer sees whether a key exists, who set it and when, how many volumes it encrypts and which earlier versions are still kept.
- Every application that takes a storage class gets tenant keys without an API change: the tenant picks a tenant-key class.
- A volume can only ever be put under the key of its own namespace, whichever way the PVC comes in (an application, a tenant Kubernetes cluster, a clone, a restore).
- Deleting the key crypto-shreds every volume and snapshot under it, and the API says so before it deletes.
- Tenant-key classes are ordinary StorageClasses shared by all tenants.
- No storage component reads a tenant Secret.

### Non-goals

- Hiding data from platform administrators or from etcd while the key exists.
- Keys the platform never stores (hold-your-own-key).
- Moving an existing volume under a tenant key in place (see Future work).
- Several keys per tenant, or a platform-generated key.
- Fields in application APIs for encryption.

## Design

### User experience

The platform administrator creates a tenant-key class once, next to `replicated`. One class serves every tenant: the key always comes from the namespace of the PVC.

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: replicated-tenant-key
provisioner: linstor.csi.linbit.com
parameters:
  linstor.csi.linbit.com/storagePool: "data"
  linstor.csi.linbit.com/autoPlace: "3"
  linstor.csi.linbit.com/layerList: "drbd storage"          # no luks below DRBD
  linstor.csi.linbit.com/allowRemoteVolumeAccess: "true"
  linstor.csi.linbit.com/encryption: "tenant-key"           # new: LUKS above DRBD in the node plugin
  csi.storage.k8s.io/node-stage-secret-name: default.encryption-key
  csi.storage.k8s.io/node-stage-secret-namespace: ${pvc.namespace}
  csi.storage.k8s.io/node-expand-secret-name: default.encryption-key
  csi.storage.k8s.io/node-expand-secret-namespace: ${pvc.namespace}
volumeBindingMode: Immediate
allowVolumeExpansion: true
```

The tenant admin sets the key, then picks the class in any application. No application API changes.

```yaml
# POST /apis/core.cozystack.io/v1alpha1/namespaces/tenant-acme/encryptionkeys/default/set
apiVersion: core.cozystack.io/v1alpha1
kind: EncryptionKeyRequest
spec:
  passphrase: "correct horse battery staple"   # 12 to 1024 bytes
  preconditions:
    resourceVersion: "18234"                     # optional
---
apiVersion: apps.cozystack.io/v1alpha1
kind: VMDisk
metadata: {name: data, namespace: tenant-acme}
spec:
  storageClass: replicated-tenant-key
  storage: 50Gi
```

Anyone in the tenant with `get` sees the record, never the passphrase:

```yaml
apiVersion: core.cozystack.io/v1alpha1
kind: EncryptionKey
metadata: {name: default, namespace: tenant-acme, resourceVersion: "18240"}
status:
  keyID: 7c41d0e2a9b35f18           # opaque random ID of the current version
  setAt: "2026-12-01T10:00:00Z"
  setBy: jane@example.org
  retiredKeyIDs: [0e93b1c45a7f2d60] # earlier versions kept until no volume needs them
  volumes: 3
```

| Tenant does | Result |
|---|---|
| sets the key again with a new passphrase | volumes move to the new version the next time they are attached; the old one is dropped once nothing needs it |
| `kubectl delete encryptionkey default` while volumes exist | 409 with the number of volumes that would become unreadable |
| same delete with `preconditions.resourceVersion` | key and salt are gone; open volumes keep working until detached, then never open again |
| creates a PVC before setting a key | the volume is created, the pod waits in `ContainerCreating` with a kubelet event until the key is set; nothing is formatted without the key |
| restarts a pod, reboots a node | volume opens again without anyone typing anything |
| creates a VM disk from a golden image | CDI copies the image into a new volume under the tenant's key; the DataVolume shows copy progress and the VM starts on a ready volume |
| clones a disk from another tenant | allowed when the other tenant grants the usual CDI clone permission (`datavolumes/source` in its namespace); CDI copies the data, and it lands under the cloning tenant's key |
| restores a snapshot from another tenant directly | refused by a webhook with a message: restore it in the source namespace first, then clone the volume |

A child tenant has its own namespace and its own key. A tenant Kubernetes cluster creates its volumes as PVCs in the tenant namespace, so they are under the tenant's key, and the class reaches the nested cluster through the existing class propagation.

### How it works

```mermaid
flowchart LR
  admin[Tenant admin] -- "encryptionkeys/default/set" --> api[cozystack-api]
  api -- "writes, never reads back" --> sec[("Secret default.encryption-key<br/>passphrase, salt, key-id<br/>tenant namespace")]
  pvc["PVC in tenant-acme<br/>class replicated-tenant-key"] --> prov["external-provisioner<br/>PV names tenant-acme/default.encryption-key"]
  prov --> bs["LINSTOR or blockstor<br/>plain DRBD resource"]
  kubelet[kubelet on the attach node] -- "node authorizer" --> sec
  kubelet -- "NodeStageVolume + Secret" --> node["CSI node plugin<br/>LUKS2 on /dev/drbdX"]
  node --> drbd["/dev/drbdX"]
  drbd -- "ciphertext" --> r1[("replica")]
  drbd -- "ciphertext" --> r2[("replica")]
```

external-provisioner fills `${pvc.namespace}` from the PVC it provisions and writes the Secret reference into the PV, which tenants cannot edit. On attach, kubelet reads that Secret through the node authorizer, which only allows Secrets named by volumes of pods scheduled to that node, and passes it to `NodeStageVolume`. The node plugin derives the keyslot key, opens LUKS2 on the DRBD device and stages the mapper instead of `/dev/drbdX`. DRBD below it sees only ciphertext, so replication, resync, diskless attach and node replacement need no key. This is the same split Ceph-CSI uses (dm-crypt above krbd in the node plugin), and Longhorn and Trident deliver their LUKS passphrase the same way.

A copy into another key is a regular CDI host-assisted copy:

```mermaid
flowchart LR
  wh["cozystack-controller webhook<br/>sets cloneType: copy"] --> dv["DataVolume in tenant-b<br/>class replicated-tenant-key"]
  dv --> cdi[CDI]
  cdi --> src["source pod<br/>source volume staged<br/>with the source key"]
  cdi --> up["upload pod<br/>new empty target staged<br/>fresh LUKS2, target key"]
  src -- "plaintext inside TLS, snappy" --> up
```

A webhook in cozystack-controller sees DataVolumes on create. When a PVC-sourced clone crosses a key boundary (plain or golden image into a tenant key, key A into key B, a key into a plain class that allows it), it sets the annotation `cdi.kubevirt.io/cloneType: copy`. CDI copies annotations from the DataVolume to its PVC when it creates it (`controller-base.go:1149-1152`) and honors `cloneType` before Cozystack's global `cloneStrategyOverride: csi-clone` (`clone-populator.go:348-350`; upstream e2e in `tests/clone-populator_test.go:327-346`). A DataVolume with `sourceRef` to a DataSource takes the same path (`controller-base.go:395-421`). The webhook runs with `failurePolicy: Fail`, scoped to tenant namespaces and `cozy-public` and to DataVolumes that involve a tenant-key class, so other DataVolumes do not depend on it.

CDI mounts the source in one pod and the new target in another; kubelet stages each with its own key, as for any pod. The target starts empty, so the node plugin formats it with a fresh LUKS2 volume key and it shares nothing with the source. No key travels in any request, and nothing but kubelet reads a key Secret. The cost is a full copy of the data through CDI's pods over the network, the price of the encryption. Clones under the same key keep the fast block-level `csi-clone`.

### Key model

| | How it works |
|---|---|
| Storage | one Secret `default.encryption-key` per tenant namespace, written only by cozystack-api; data `passphrase`, `passphrase.<keyID>` for retired versions, `salt`, `key-id` |
| Version | `keyID` is an opaque random ID made at `set`; nothing derived from the passphrase is visible. `key-id` is also in the Secret data because kubelet passes only data to the node, not annotations |
| Salt | 32 random bytes made on the first `set`, never returned, never changed while the key exists |
| Keyslot key | HKDF-SHA256(passphrase, salt, `cozystack.io/tenant-key/v1`); LUKS2 runs Argon2id on top. Each volume has its own random volume key; the passphrase never reaches a header |
| Rotation | `set` moves the old passphrase to `passphrase.<old keyID>`; each volume gets a new keyslot and loses the old one at its next stage; the retired version is pruned once every volume reports only the current one. At most 3 retired versions at once |
| Copies | a clone or snapshot restore under the same key is block-level and carries the header. A copy into another key is a pod-based copy: kubelet opens the source with its key (a plain source needs none), and the target gets a fresh LUKS2 header and volume key under the target key |
| Lock | the Secret is not available to kubelet; open volumes stay open, nothing opens again. No separate verb |
| Destroy | deleting the Secret deletes the salt; even the right passphrase cannot derive the keyslot key again, so every volume and snapshot under it is closed for good |

### The driver part

| | LINSTOR and blockstor | CSI driver (blockstor-csi, fork of linstor-csi v1.13.2) |
|---|---|---|
| Tenants, namespaces, Kubernetes Secrets | none | the node plugin gets the volume's key from kubelet; nothing else reads it |
| Encryption | unchanged; the master-key LUKS layer stays as today | LUKS2 above DRBD in the node plugin for `encryption: tenant-key` classes |
| Volume state | plain DRBD resources in LINSTOR's layer order | encryption mode, key namespace, phase, LUKS UUID and key versions as properties on the resource definition, opaque to the storage |
| Safety checks | none | all of them (below) |

Nothing in blockstor or LINSTOR changes, and cozystack/blockstor#365, in either of its forms (a tenant keyring in the core, then a clone with transient keys), is not needed. The driver needs only a block device below LUKS and the standard secret templating, so it is a candidate for upstream piraeus linstor-csi as is. Appendix C has the node plugin details and the comparison with LUKS below DRBD.

The check that keeps keys apart runs in `CreateVolume` whenever a volume has a content source. Each volume records its encryption mode and key namespace when it is created, and clones inherit them. If the source and the target disagree (a tenant key into a plain class, a plain volume into a tenant-key class, or a key namespace other than the target's), `CreateVolume` refuses with a message that points at a pod-based copy: CDI, or a volume populator. The one exception is the raw class used for ciphertext backups, which never opens LUKS. A missing Secret is a kubelet event on the pod, by design: whoever owns the namespace owns the key.

Without Cozystack, on plain Piraeus:

| Case | Behaviour |
|---|---|
| Clone or restore from a tenant-key volume into a plain class | refused at `CreateVolume`; copy through a volume populator |
| Clone or restore from a plain volume into a tenant-key class | refused; copy through a volume populator |
| `dataSourceRef` in another namespace | refused; use a CDI copy. CDI provisions the copy target through a temporary PVC in the source namespace, so without the external-provisioner patch from Appendix D the target lands under the source namespace's key |
| No Secret in the namespace | kubelet event on the pod; nothing is formatted |

CDI on plain Piraeus needs one annotation on the encrypted class, `cdi.kubevirt.io/clone-strategy: copy`. Without a global override CDI takes the strategy from the target class profile (`planner.go:330-344`), so every clone into that class becomes a copy.

### Backups and clones

| Path | Works | How |
|---|---|---|
| Snapshot restore or PVC clone under the same key | yes | block-level `csi-clone`; the copy carries the LUKS header and opens with the same key |
| VM disk from a golden image in `cozy-public` | yes | CDI copy from the plain image into a new volume under the tenant's key |
| Clone from tenant A into tenant B | yes, with A's consent | consent is CDI's clone authorization: B needs `datavolumes/source` in A's namespace; CDI copies A's opened volume into B's |
| Clone from a tenant-key volume into a plain class | only if the target class allows it | refused by the webhook by default, since it removes the encryption; with an explicit option on the target class it becomes a CDI copy |
| Snapshot restore across a key boundary | no, in one step | the webhook rejects it with a message pointing at the two-step path (restore in the source namespace, then clone). Forcing a copy does not help here: CDI would first restore the snapshot into a temporary PVC of whichever class of that driver comes first alphabetically (`planner.go:843-861`). The driver refuses it anyway |
| Velero backup | yes, as ciphertext | the tenant-key class is mapped to a class of the same driver that stages without opening LUKS (`encryption: raw-ciphertext`); the backup is useless without the tenant's passphrase and salt. Filesystem volumes cannot be backed up this way |
| Velero restore, same cluster | yes | the restore volume is written raw, then opens with the tenant's key once it has a header |
| Restore into another cluster | only if the tenant's Secret, salt included, is there | the API never returns the salt; open question 1 |
| Application-level backups (CNPG and other operators) | outside the key | they write plaintext through the application |
| Any of the above, once the key is deleted | unreadable | snapshots and ciphertext backups are shredded with the key |

There is no webhook on plain PVCs with a `dataSource`: tenants write only `apps.cozystack.io/*` and get disks through applications and DataVolumes, and a platform-created PVC that restores a snapshot across a key boundary is refused by the driver and stays Pending with an event.

CDI and Velero create some volumes through a PVC in another namespace (the source namespace for CDI clones, `cozy-velero` for Velero) and rebind them to the tenant's PVC later, so `${pvc.namespace}` would name the wrong key. A small external-provisioner patch resolves the real target namespace for those PVCs from CDI and Velero objects. It reads no Secrets. Appendix D has the details.

## User-facing changes

- New `core.cozystack.io/v1alpha1` resources `encryptionkeys` (get, list, delete) and `encryptionkeys/set` (create), kinds `EncryptionKey`, `EncryptionKeyList`, `EncryptionKeyRequest` (Appendix A).
- No application API changes. Tenants opt in by picking a tenant-key class; the console's StorageClass picker marks those classes and tells a tenant without a key to set one first.
- Platform administrators create tenant-key classes with the driver's option (example above; other backends in Appendix E).

| Component | Change |
|---|---|
| cozystack-api | new resources; writes the canonical Secret; the StorageClass picker marks tenant-key classes |
| cozystack-controller | drivers, StorageClass watch, projections where needed, counts, pruning, the DataVolume webhook; watches Secret metadata only |
| cozystack-basics | tenant ClusterRoles gain the verbs in Appendix A |
| linstor package | ships blockstor-csi and its patched external-provisioner instead of linstor-csi; driver RBAC adds `get` on PVCs, StorageClasses, `volumeclonesources`, DataUploads and DataDownloads |
| blockstor, LINSTOR, applications | no change |

## Upgrade and rollback compatibility

- Additive. Nothing changes until an administrator creates a tenant-key class and a tenant sets a key, and blockstor-csi behaves as linstor-csi v1.13.2 for other classes.
- Rolling back to linstor-csi once a tenant-key volume exists is not supported, since linstor-csi would publish the LUKS device as is. This is the one irreversible step, and the release notes say so.
- Rolling back cozystack-api and cozystack-controller leaves Secrets and classes in place, and volumes keep opening; new keys cannot be set and old versions are not pruned.
- No migration of existing volumes; a volume moves under a tenant key by cloning it into a tenant-key class.

## Security

What the platform promises:

- The passphrase enters once, in a `create` on a subresource. The audit policy records it at Metadata level only. It is never returned, logged, or put into an Event, condition or error, and neither is the salt.
- No tenant role and no storage component can read the Secret. Only kubelet reads it, through the node authorizer, on a node running a pod that uses the volume. No key travels in any API request.
- A volume can only be put under the key of its own PVC's namespace, and a copy can only read another tenant's volume when that tenant allowed the clone through CDI. This rests on StorageClasses being writable only by platform administrators, on the class option having no form that names another namespace, on the PV being written by external-provisioner, and on the driver's check at `CreateVolume`.
- A copy across keys never shares a volume key with its source.
- Replication, diskless attach and the replicas on disk carry ciphertext only.
- Deleting the key is final.

What it does not promise, and the user guide says so:

- While the key exists, platform administrators, anyone with etcd access and anyone with an etcd backup can read the passphrase and salt, and therefore the data. Crypto-shredding holds once the Secret is gone from all of them, etcd backups included.
- Root on a node with an open volume can read it; the volume key is in that node's kernel while the volume is staged.
- A copy across keys moves plaintext between CDI's pods, inside CDI's TLS connection, not as ciphertext.
- Ciphertext backups are shredded with the key; application-level backups are not covered at all.
- An administrator who creates a class without the option has created a plain class. The driver refuses a class whose Secret namespace is not `${pvc.namespace}`.

## Failure and edge cases

- Key not set, pod mounts a tenant-key volume: the pod waits in `ContainerCreating` with a kubelet event; nothing is formatted. Setting the key lets the next stage attempt proceed.
- Secret present but malformed: the stage fails with `FailedPrecondition` before the device is touched.
- First format interrupted: retried only while the device is still empty (blkid sees nothing). A volume recorded as formatted or ready whose header is gone is refused, never formatted again.
- Block clone or snapshot restore across a key boundary: `CreateVolume` refuses it with a message pointing at a pod-based copy; a platform-created PVC stays Pending with an event.
- cozystack-controller down: DataVolumes in scope of the webhook cannot be created; projections and pruning stop; existing volumes are not affected.
- Key deleted while volumes are open: they keep working until unstaged, then never open again. Setting the same passphrase again creates a new salt, and old volumes stay closed.
- Tenant-key class deleted while volumes use it: volumes keep opening (the PV carries the Secret reference); expansion and new clones stop, as for any deleted class.
- Rotation on a tenant with volumes on a backend that cannot rotate: `set` is refused with the backend and the volume count.

## Testing

- Unit: the registry (set, replace keeping the salt, retired cap, preconditions, dry run, delete guard, salt never in an answer); the driver layer with a fake backend; the LUKS state machine against a fake cryptsetup and blkid (format rules, mapper checks, keyslot derivation, rotation); class validation and the `CreateVolume` refusals across a key boundary; every CDI and Velero resolution mismatch; the webhook (which clones it marks as copies, which it rejects).
- helm-unittest: tenant RBAC, the linstor package, the webhook configuration.
- E2E on the blockstor lane: two tenants with keys, each PV naming its own Secret, ciphertext on DRBD and every replica, a PVC created before the key, reboot and restart, resync and diskless attach without a key, rotation and pruning, same-namespace restore, a CDI copy from a golden image and across tenants with and without CDI authorization, a same-key clone staying `csi-clone`, a snapshot restore across keys rejected by the webhook, delete then same passphrase not reopening, a Velero backup and restore, live migration.

## Rollout

1. Stand checks (open question 4).
2. blockstor-csi with node-plugin LUKS and the `CreateVolume` checks, shipped by the linstor package in place of linstor-csi.
3. cozystack-api resources and the picker, cozystack-controller drivers, tenant RBAC. Inert until an administrator creates a tenant-key class.
4. The DataVolume webhook; CDI and Velero namespace resolution. Both before tenant-key classes are offered for VM disks with golden images and backups.
5. User guide on cozystack.io, including what the platform can still read, and an administrator page with the example class.
6. Later: console form for `set`, other backend drivers when a user needs them, the driver part offered upstream to piraeus linstor-csi.

### Future work

Online LUKS2 encryption in place would cover plain to tenant key and golden images without a full copy. The volume is created one header larger; at `NodeStageVolume` the node plugin runs `cryptsetup reencrypt --encrypt --init-only --reduce-device-size` and then encrypts in the background while the volume is in use. Constraints: a single attachment while encryption runs, the node plugin resumes an interrupted run, and snapshots taken before it completes are partly plaintext.

## Open questions

1. Backups: ciphertext through the raw class (shredded with the key; restore into another cluster needs a way to carry the salt), or plaintext with the key handed to Velero (works anywhere, not shredded, every tenant's key passes through `cozy-velero`). Proposed: ciphertext, and a separate decision on whether the API may export the salt for disaster recovery.
2. Provisioner name: keep `linstor.csi.linbit.com` or register the fork under its own name. Proposed: keep it in the first release, so existing PVs and classes move over unchanged.
3. Where the driver changes live. Proposed: the separate `cozystack/blockstor-csi` repository now, with changes kept in the node plugin and in separate files, and offered upstream to piraeus linstor-csi.
4. Stand checks still open; the design changes if one fails: LUKS above DRBD through format, I/O, resize and reboot; DRBD auto-promote when dm-crypt opens a Secondary; live migration with dual-primary DRBD and LUKS open on both nodes; whether kubelet passes a fresh Secret on `requiresRepublish` calls, so attached volumes can rotate without a restart. Proposed: run them before step 2 of the rollout.
5. A second backend driver: is the cluster-wide Secret read of Ceph-CSI and Portworx acceptable? Proposed: yes for Ceph with a documented warning; Portworx waits for a user who needs it, since it also needs a webhook.
6. Ship an example tenant-key class in the linstor package values, off by default, or only document it. Proposed: document only.

## Alternatives considered

| Option | Why not |
|---|---|
| Tenant keyring inside blockstor, LUKS below DRBD (cozystack/blockstor#365, first form) | brings tenants and Secrets into the storage core; plaintext over replication and diskless attach; resync and node replacement need the key; replicas without it must be held down by hand; storage needs read access to every tenant's key |
| A field in each application (`VMDisk.encryption.tenantKey`) | every application API grows the same field and every chart the same mapping and checks; applications without the field stay out |
| A StorageClass per tenant | tenants × classes cluster-scoped objects, an admission policy to keep tenants off each other's classes, and the class list shows which tenants set a key |
| Tenant-key classes derived by a controller from labelled base classes | more machinery for no gain; the administrator already writes classes by hand |
| Tenants write the Secret themselves, as upstream docs assume | tenant roles have no Secret write and must not get one; the Secret could be read back; no record, no length check, no guarded delete, no rotation |
| One API per backend | applications and users would depend on the backend |
| LINSTOR per-volume passphrases for tenants | no crypto-shred (wrapped under the master key), rotation rewrites every header, the human passphrase sits in every header |
| A key named per PVC through annotations | whoever creates the PVC writes annotations; external-provisioner cannot template a namespace from them |
| Tenant-key disks only from HTTP or upload sources | golden images are how tenants create VM disks |
| A provisioner secret, so a missing key fails at PVC creation | puts the key into `CreateVolume`; the kubelet event on the pod already says what is missing |
| Copy across keys at provisioning, with the external-provisioner reading the keys | the provisioner needs `get` on every tenant's key Secret cluster-wide, and keys travel in `CreateVolume` |
| Hand the source's passphrase to the target's key store at clone time, as ceph-csi RBD does across KMS configurations (`internal/rbd/encryption.go:181-267`; e2e clones and restores from `vault` to `vaulttenantsa`) | the controller decrypts the source's LUKS passphrase through the source KMS and stores the same passphrase in the target KMS, so the target owns the source's key and both volumes share a volume key; the controller and node plugin need cluster-wide `get` on Secrets and ServiceAccounts and `create` on `serviceaccounts/token` (`deploy/rbd/kubernetes/csi-provisioner-rbac.yaml`). ceph-csi also refuses clones between encrypted and unencrypted volumes and has no in-place encryption |
| blockstor clone with transient keys (cozystack/blockstor#365, second form) | the storage controller and satellite see keyslot keys, and blockstor grows an extension beyond LINSTOR |
| Keys sealed to the satellite, or a key broker | a new component and trust anchor to run and audit, for a copy CDI already does with keys from kubelet |
| Helper pods that copy at the first stage of the target | a full copy inside `NodeStageVolume` runs into kubelet's stage timeout |
| Header slot swap with a platform key, then background online reencrypt | the target shares the source's volume key until the reencrypt finishes, so physical or node access in that window reads both |
| A platform-generated key | needs a way to hand it to the tenant; the tenant can choose a random passphrase anyway |
| Hold-your-own-key now | every pod restart would lock volumes until a person enters the passphrase; can be a later mode of the same API |
| Per-tenant external KMS as the only mechanism | each tenant would need a KMS, and only some backends support it; stays an extension (Appendix E) |

## Appendix A. API and RBAC

All objects are namespaced in `core.cozystack.io/v1alpha1`, served by cozystack-api: `encryptionkeys` (get, list, delete), `encryptionkeys/set` (create), kinds `EncryptionKey`, `EncryptionKeyList`, `EncryptionKeyRequest`. The shape copies the [user secrets API](../user-secrets-api/README.md): no plaintext in the view, a TokenRequest-style subresource for the write, `preconditions.resourceVersion` for races. Code: `pkg/apis/core/v1alpha1/encryptionkey_types.go`, `pkg/registry/core/encryptionkey/` in #5525.

`set` rules:

- The name must be `default`, and the passphrase 12 to 1024 bytes; otherwise 400.
- The first `set` creates the key. A later one replaces the passphrase only if every backend holding volumes under the key can rotate; otherwise 409 naming the backend and the volume count.
- A `set` while the maximum number of retired versions is still in use is a 409.
- Setting the current passphrase again is a no-op. `dryRun` validates without writing.
- With no tenant-key driver enabled on the platform the answer is 405. A tenant can set its key before any tenant-key class exists.

`delete` removes the Secret and its projections. While the record counts any volume, or cannot count them, it requires `preconditions.resourceVersion`, so a plain `kubectl delete` never destroys data by accident.

| Tier | get, list | set | delete |
|---|---|---|---|
| view, use | yes | no | no |
| admin, super-admin | yes | yes | yes |
| tenant ServiceAccount | yes | yes | yes |

No tenant tier gains any verb on core `secrets` or StorageClasses, and the key Secret is never exposed through `tenantsecrets`. The console's StorageClass picker lists tenant-key classes like any other, marked as encrypted with the tenant's key, and tells a tenant without a key to set one first. It asks the same driver code the controller uses, so classes need no extra label.

## Appendix B. Canonical Secret and drivers

The Secret is `default.encryption-key`, type `cozystack.io/encryption-key`, label `encryption.cozystack.io/key: "true"`. Data keys are in the key model table. Annotations carry the record: `encryption.cozystack.io/key-id`, `retired-key-ids`, `set-at`, `set-by`, `volumes`.

- A later `set` is one JSON patch conditional on the resourceVersion read, which moves `passphrase` to `passphrase.<old keyID>` and writes the new value and `key-id`. cozystack-api never reads a passphrase back.
- A Secret at that name not written by the API (no label, wrong type) is never touched: `set` answers 409 and the controller ignores it.
- A node without `key-id` in the Secret records the volume's version as `unknown`, which keeps every retired version in use.
- A backend that needs another Secret shape gets a projection `default.encryption-key.<driver>`, owned by the canonical Secret so garbage collection removes it with the key. blockstor-csi reads the canonical shape, so on a blockstor cluster there are no projections and cozystack-controller never reads passphrase data.

cozystack-controller has one driver per backend (`pkg/encryptionkey/driver/` in #5525). A driver states its capabilities (rotation, maximum retired versions, whether it reports versions in use), says whether a StorageClass carries its tenant-key option (`ClaimsClass`), writes projections where needed and counts volumes under a key. The API and controller decide from capabilities and never branch on backend names. A driver is in use while it claims a class or still counts volumes; only drivers in use write projections. A class that carries an option only partly gets a Warning Event and is not claimed. A retired version is pruned when every driver has a complete count and none lists it; a driver that cannot report versions keeps them all while it holds any volume.

The blockstor-csi driver: rotation yes, 3 retired versions, reports versions in use.

## Appendix C. Node plugin

Full behaviour is in blockstor-csi's [`docs/tenant-key-encryption.md`](https://github.com/cozystack/blockstor-csi/blob/feat/tenant-key-encryption/docs/tenant-key-encryption.md). The draft there still encrypts golden images in place at first attach; this proposal replaces that with CDI copies and leaves in-place encryption to future work. The points a reviewer needs:

- `CreateVolume` refuses (`InvalidArgument`) an `encryption: tenant-key` class without a node-stage Secret, with a fixed Secret namespace, or with `luks` in the layer list. It needs `--extra-create-metadata` on external-provisioner, which piraeus-operator sets; without it, `FailedPrecondition`. It records the encryption mode and key namespace on the volume.
- `CreateVolume` with a content source compares the source's recorded mode and key namespace with the target and refuses any mismatch, with a message pointing at a pod-based copy (CDI or a volume populator). The raw class for ciphertext backups is the one exception.
- `NodeStageVolume` opens `/dev/drbdX` with the current version, else a retired one, and checks the header UUID against the one recorded. An existing mapper is reused only if it maps this DRBD device.
- A device without a header is formatted only when the volume is recorded as new, or as a first format that never finished, and blkid finds nothing on it. A volume recorded as formatted or ready whose header is gone is always refused, never formatted again. A plain volume reaching a tenant-key class by mistake is refused, not wiped.
- Format and rotation run only when no other node holds the volume; otherwise the volume is only opened, which is what a live-migration target needs.
- Rotation adds a keyslot for the current version, removes the retired one and records the versions the header holds. The header is on the DRBD device, so the change replicates.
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

## Appendix D. Volumes created in another namespace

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
3. Velero could copy the tenant's Secret into `cozy-velero` (`SecretNames`). Not used: it puts every tenant's passphrase and salt into the Velero namespace, and the restored PV would point at a copy that is deleted afterwards.

Kubernetes' `CrossNamespaceVolumeDataSource` (KEP-3294) would make the resolution unnecessary for CDI once it is GA and CDI uses it; today it is alpha and CDI still clones through the source namespace.

## Appendix E. Other backends

Designed, not implemented. A driver for each closes the "not documented" cells by testing before it ships.

| | Ceph-CSI `metadata` KMS (also Rook) | Longhorn | Trident (`ontap-san`) | Portworx |
|---|---|---|---|---|
| Class option | `encrypted: "true"`, `encryptionKMSID` naming a KMS entry with no `secretNamespace` | `encrypted: "true"`, node-stage/publish/expand Secret in `${pvc.namespace}` | node-stage/publish/expand Secret in `${pvc.namespace}`, backend with `luksEncryption` | `secure: "true"` plus PVC annotations stamped by a webhook |
| Projection | `encryptionPassphrase` | `CRYPTO_KEY_VALUE`, `CRYPTO_KEY_PROVIDER: secret` | `luks-passphrase(-name)`, `previous-luks-passphrase(-name)` | the key named by `px/secret-key` |
| Who reads the Secret | ceph-csi, which reads all Secrets upstream | kubelet; longhorn-manager | kubelet | Portworx, all namespaces by default |
| Rotation | no | no | yes, at next stage, 1 retired | not documented |
| Crypto-shred on delete | yes, per-volume DEK wrapped under the passphrase | the passphrase is the LUKS passphrase | same as Longhorn | not documented |

Portworx is the one backend where a class alone is not enough: without a mutating webhook (`failurePolicy: Fail`) a `secure` class silently uses the cluster-wide key. External KMS modes (Ceph-CSI `vaulttokens`, Portworx Vault and cloud KMS) fit the same API as another kind of `set` body and are a separate proposal.

## Appendix F. References

- Implementation: [cozystack/cozystack#5525](https://github.com/cozystack/cozystack/pull/5525), [cozystack/blockstor-csi#1](https://github.com/cozystack/blockstor-csi/pull/1); not needed: [cozystack/blockstor#365](https://github.com/cozystack/blockstor/pull/365).
- Related: [user secrets API](../user-secrets-api/README.md); [tenant-supplied secrets by reference](https://github.com/cozystack/community/pull/82); earlier requests cozystack/cozystack#479, #844.
- Cozystack today: encrypted classes use one master passphrase (`packages/system/linstor/values.yaml:113-119`); tenants write only `apps.cozystack.io/*` (`packages/system/cozystack-basics/templates/clusterroles.yaml`); tenant Kubernetes clusters get remote-access LINSTOR classes under the same name (`packages/apps/kubernetes/templates/helmreleases/csi.yaml:65-72`).
- Kubernetes: [CSI secret templating](https://kubernetes-csi.github.io/docs/secrets-and-credentials-storage-class.html), [external-provisioner `--extra-create-metadata`](https://github.com/kubernetes-csi/external-provisioner#command-line-options), `VisitPVSecretNames` in [`pkg/api/v1/persistentvolume/util.go`](https://github.com/kubernetes/kubernetes/blob/master/pkg/api/v1/persistentvolume/util.go), KEP-3294.
- linstor-csi [v1.13.2](https://github.com/piraeusdatastore/linstor-csi/tree/v1.13.2); piraeus-operator v2.12.1 [`csi-controller-deployment.yaml`](https://github.com/piraeusdatastore/piraeus-operator/blob/v2.12.1/pkg/resources/cluster/csi-controller/csi-controller-deployment.yaml).
- CDI [v1.66.1](https://github.com/kubevirt/containerized-data-importer/tree/v1.66.1/pkg/controller) (`clone/planner.go`, `populators/clone-populator.go`, `datavolume/controller-base.go`, `tests/clone-populator_test.go`, `clone/csi-clone.go`, `clone/host-clone.go`, `clone/rebind.go`, `upload-controller.go`, `datavolume/clone-controller-base.go`); Velero [v1.18.4](https://github.com/vmware-tanzu/velero/tree/v1.18.4/pkg) (`exposer/csi_snapshot.go`, `exposer/generic_restore.go`, `types/node_agent.go`).
- Other backends: [Ceph-CSI v3.18.2 KMS](https://github.com/ceph/ceph-csi/blob/v3.18.2/internal/kms/secretskms.go), [Rook encryption](https://github.com/rook/rook/blob/v1.21.3/Documentation/Storage-Configuration/Ceph-CSI/ceph-csi-drivers.md#enable-rbd-and-cephfs-encryption-support), [Longhorn volume encryption](https://longhorn.io/docs/latest/advanced-resources/security/volume-encryption/), [Trident LUKS](https://github.com/NetAppDocs/trident/blob/main/trident-reco/security-luks.adoc), [Portworx PVC encryption](https://docs.portworx.com/portworx-enterprise/platform/secure/key-management/kubernetes-secrets/pvc-encryption-using-annotations).
