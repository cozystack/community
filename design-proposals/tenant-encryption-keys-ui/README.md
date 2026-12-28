# Tenant encryption keys

- **Title:** `Tenant encryption keys: a per-tenant key controlled by the Tenant owner, or the tenant's own KMS`
- **Author(s):** `@kvaps`

<!-- Proposal status and dates come from the PR and Git history.
     See README.md#proposal-status-and-dates in the parent directory. -->

## Overview

A tenant gets its own volume encryption key the first time it uses a tenant-key StorageClass, with nothing to type. The owner of the `Tenant` locks or destroys the key with one field in the `Tenant` values, and destroy has a grace period. Core only renders that field into a ConfigMap in the tenant namespace; a small key controller in its own package, `cozystack-encryption`, writes the key, locks it by moving the Secret away, and reports status in a `VolumeEncryptionKey` object the tenant can read. A tenant that wants control on its own side brings its own key Secret, typically from its own KMS.

## Scope and related proposals

- [Per-volume encryption with namespace-scoped keys](../tenant-volume-encryption/README.md) (merged in #155, with follow-ups in #179) is the backend: the driver, the key Secret format with its local and KMS sources. The driver knows nothing about lock and destroy; it opens a volume when kubelet hands it a key, as [decision 0001](../tenant-volume-encryption/decisions/0001-lock-is-the-absence-of-the-key-secret.md) records.
- [Tenant-supplied secrets by reference](https://github.com/cozystack/community/pull/82) is how a tenant will bring its own key Secret; see Compatibility with #82.
- [User secrets API](../user-secrets-api/README.md) owns platform-generated credentials and has no write path for tenant secrets. The platform key here is written by a controller, not taken from the tenant through an API.
- Out of scope: keys the platform never stores in any form, several keys per tenant.

## Decisions

None yet. Decision records go to `./decisions/` as implementation proceeds.

## Context

- The backend opens a tenant-key volume only when kubelet can read `default.encryption-key` in the PVC's namespace. Without that Secret, kubelet fails the mount with "secret not found" and never calls the driver.
- Tenants write `apps.cozystack.io/*` only and cannot write Secrets or ConfigMaps. Tenant settings live in `Tenant` values, and the `Tenant` object sits in the parent's namespace, except for `tenant-root`, whose `Tenant` lives in `tenant-root` itself.
- Cozystack is moving towards parts released separately (#106): core does not know storage details, and links between parts are contracts.

### The problem

- A tenant needs encrypted volumes with a key of its own: separate from other tenants, and destroyable.
- Some tenants need that key outside the platform, revocable on their side and audited by them.

## Goals

- A tenant gets a key without typing anything, on its first tenant-key volume.
- Lock, unlock and destroy through one field in `Tenant` values, with a grace period on destroy.
- Key state visible to the tenant and to integrators as conditions with stable reasons.
- Nobody but the key controller can delete or replace a platform key.
- Core changes only by one rendered ConfigMap; no new API in cozystack-api, nothing about lock, destroy or tenants' settings in the driver, no cryptography in Cozystack beyond generating random bytes.

### Non-goals

- A passphrase layer: a passphrase that wraps a platform-generated key adds nothing a tenant can rely on.
- Moving between modes while a key exists; a volume moves to another key by a CDI copy.
- Lock and destroy in the external mode; there they happen in the tenant's own store or KMS.
- Counting ciphertext backups; that needs Velero objects, and the VM backup side can add it later.

## Design

### How it works

**1. The operator creates a tenant-key class.** The full class is in the backend proposal; the key controller finds tenant-key classes by their label.

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: replicated-tenant-key
  labels:
    encryption.cozystack.io/mode: tenant-key
```

**2. The tenant gets a key.** `platform` is the default mode. The tenant chart renders the `encryption` values into a ConfigMap `volume-encryption` in the tenant namespace, the same way for every tenant, `tenant-root` included. On the first PVC in a tenant-key class in a namespace without a key, the key controller generates 32 random bytes and a `kek-id` and creates the Secret. The pod waits in `ContainerCreating` until then.

```yaml
apiVersion: apps.cozystack.io/v1alpha1
kind: Tenant
metadata:
  name: acme
  namespace: tenant-root          # the parent's namespace
spec:
  encryption:
    mode: platform                # platform | external
    state: Active                 # Active | Locked | Destroyed
```

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: volume-encryption
  namespace: tenant-acme
data:
  mode: platform
  state: Active
  keyGeneration: "1"
---
apiVersion: v1
kind: Secret
metadata:
  name: default.encryption-key
  namespace: tenant-acme
  labels:
    velero.io/exclude-from-backup: "true"
    app.kubernetes.io/managed-by: cozystack-key-controller
data:
  kek-id: <g1-random>             # the controller puts the key generation into its kek-ids
  kek: <base64 of 32 random bytes>
```

**3. The tenant creates a VM disk.** Picking the class is the only opt-in. A disk from a golden image is a CDI copy under the tenant's key, so it costs its full size on every replica.

```yaml
apiVersion: apps.cozystack.io/v1alpha1
kind: VMDisk
metadata:
  name: system
  namespace: tenant-acme
spec:
  source:
    image:
      name: ubuntu
  storage: 20Gi
  storageClass: replicated-tenant-key
```

**4. Lock.** The owner sets `state: Locked`. The key controller moves `default.encryption-key` to `default.disabled-encryption-key`: it creates the target first, then deletes the source. Kubelet no longer finds the key, so nothing opens again; open volumes stay open until their pod stops. The pod shows "secret not found", and `VolumeEncryptionKey` says why (`KeyLocked`). `state: Active` moves the Secret back. A crash between the two steps leaves both Secrets, and the controller converges to the desired state on its next pass.

```yaml
spec:
  encryption:
    state: Locked                 # Secret moved aside; VolumeEncryptionKey reason KeyLocked
```

**5. Destroy.** The owner sets `state: Destroyed`. The controller moves the Secret aside at once, as for a lock, and records the deletion time, a grace period ahead, in the `VolumeEncryptionKey` status; the period is a setting of the `cozystack-encryption` package, 7 days by default. Setting `Active` within it cancels and moves the Secret back. After it, the controller deletes the Secret, but never while volumes under the key are open; it waits and lists them under `VolumesOpen`. Once deleted, every volume, snapshot and ciphertext backup under the key is unreadable, final when the etcd backup retention period has passed.

```yaml
spec:
  encryption:
    state: Destroyed              # DestroyPending during the grace period, then KeyDestroyed
```

Nothing deletes the PVCs, PVs and snapshots under a destroyed key: they keep taking storage and quota until the tenant or the provider deletes the applications that own them. `VolumeEncryptionKey` keeps counting them, so it is visible what is left.

**6. A new key.** The controller never mints a key while any volume or snapshot in the namespace records a `kek-id`, unless the owner asked for a new one by raising `encryption.keyGeneration`, and never while a restored claim or volume waits on the old key. Without that guard, a lost `VolumeEncryptionKey` or a namespace restored from Velero would give the next PVC a new KEK, and the existing volumes would fail with `KeyMismatch` as if the old key had come back.

```yaml
spec:
  encryption:
    state: Active
    keyGeneration: 2              # default 1; raise to ask for a new key after destroy
```

There is no rotation in the platform mode. A tenant that wants a new key without destroying the old one copies its volumes into another namespace.

### Who sets the state

The `Tenant` object lives in its parent's namespace, so its owner, the parent tenant or the provider, sets `encryption.state`. In the platform mode a tenant cannot lock or destroy its own key, and that is intended: lock and destroy are the provider's decisions, made on the tenant's request. A provider that exposes them to end users does it through its own layer that edits the `Tenant`. A tenant that wants control on its own side uses the external mode with its own KMS.

`tenant-root` works like any other tenant. Its `Tenant` lives in its own namespace, so its admins control their own key, which is fine: they are the platform admins.

Each tenant's state is its own. Locking a parent does not lock its children. Deleting a parent tenant deletes the namespaces of all descendants, which own-reference their parent's namespace, and with them every descendant's key at once.

### Key generations

The controller puts the key generation into the `kek-id`s it mints, for example `g2-` followed by random characters. Each volume records the `kek-id` it was formatted with, and snapshots carry it, in the volume records the driver keeps in LINSTOR. The controller reads those records through its backend driver, so it knows which keys still have data and of which generation, without relying on `VolumeEncryptionKey`. The Secret contract reserves the `g<N>-` prefix for the controller: a writer in the external mode must not use it, or the mode change guard would take its volumes for platform ones.

A volume restored by a data mover records no `kek-id` with the local source: the `kek-id` lives in the backend's records (the `Aux/tenant-key.blockstor.org/*` properties in LINSTOR), the data mover copies only block content, and the local source writes no `blockstor-kek` token into the LUKS2 header. Velero also creates the tenant's claim before the restore volume, so for a while the controller sees a claim and no volume record at all. Both cases block a new key, since the data that is coming belongs to the old one. A volume that no node has opened yet holds no data and does not block, so the first PVC of a new tenant still gets its key.

| Volumes or snapshots recording a `kek-id` | Requested `keyGeneration` | Controller |
|---|---|---|
| none, and no restored claim or volume with data from the rows below | any | creates a key of the requested generation, with a new random ID |
| some, all of lower generations | higher | creates a key; volumes under the old key stay unreadable, as destroyed |
| some, of the same or a higher generation | not higher | creates nothing; `NewKeyBlocked`, with the count of volumes and snapshots that hold the old `kek-id` |
| some, with a `kek-id` the controller did not mint | any | creates nothing; `ModeChangeBlocked` (the namespace had an external key) |
| a tenant-key claim restored by Velero (label `velero.io/restore-name`) whose volume records no `kek-id` | any | creates nothing; `NewKeyBlocked` until the old key is put back or the claim is deleted |
| volumes that may hold data but record no `kek-id`, such as a restore through the data mover | any | creates nothing; `NewKeyBlocked` until the old key is put back or the volumes are deleted |

Raising `keyGeneration` while a platform key exists, active or moved aside, does nothing. A new generation starts only after a destroy has completed. Once no volume or snapshot is left, the first row applies again, so even the same generation gets a key, with a new random ID. Ciphertext backups made under the old key are outside the cluster and are not counted; a restore of one then fails with `KeyMismatch`, which is what destroy promised.

### Mode changes

A mode change while a key exists is refused, because both directions break something. From `platform` to `external`, External Secrets Operator would adopt the existing unowned Secret and overwrite the KEK. From `external` to `platform`, a destroy would delete a Secret that its writer recreates at once. The controller keeps acting on the mode the key was created under and reports `ModeChangeBlocked` until the owner sets the mode back, or until the key is destroyed and no volume records it.

In the external mode the controller never touches the Secret, so `Locked` and `Destroyed` cannot work there. The controller reports `StateNotSupported` instead of accepting them silently; revocation happens in the tenant's store or KMS.

### The key controller

A small controller, as its own deployment, in its own package, `packages/system/cozystack-encryption`, together with the tenant-view ClusterRole and the admission policies. The `VolumeEncryptionKey` CRD ships in a chart of its own, `packages/system/cozystack-encryption-crd`, which the package depends on. It is not part of blockstor-csi, so the driver fork stays fit for upstream, and not part of cozystack-controller, so core does not know about storage keys. It is not part of the linstor package either, because nothing in the key lifecycle depends on LINSTOR; the next section separates the generic part from what a backend supplies. Like `packages/system/backup-controller` with `backups.cozystack.io`, it is an API group of its own with a controller outside core; it is not part of the aggregated cozystack-api. The CRD is split out the way `packages/system/application-definition-crd` is: both charts are components of one PackageSource, and the controller's component depends on the CRD's.

The platform enables the package only together with a backend that implements it, which today means blockstor-csi. If the backend's CRDs are not installed, the controller keeps running and retries. A count it cannot read is unknown, not zero, so it neither mints a key nor deletes one on it.

| | |
|---|---|
| Reads | the `volume-encryption` ConfigMap; PVCs and StorageClasses for tenant-key classes; PVs, VolumeAttachments and VolumeSnapshots for counts and open PVCs; the backend's volume records for `kek-id`s, in LINSTOR for blockstor-csi; Events with reason `KmsAccessDenied` that the driver records on the PVC |
| Secrets | `get` and `delete` limited by `resourceNames` to `default.encryption-key` and `default.disabled-encryption-key`; `create`, which RBAC cannot limit by name, narrowed by the admission policy below |
| Writes | the two key Secrets; the `VolumeEncryptionKey` status |

The controller can read the key, since moving a Secret means copying its data. That adds no new reader to the platform: the controller generates the key, and cozystack-controller can already get, list and watch every Secret in the cluster.

No ConfigMap in a namespace means the controller creates and changes nothing there.

### Generic part and backends

Most of this proposal names no storage backend: the `encryption` values and the `volume-encryption` ConfigMap, the lifecycle (a key on the first PVC, lock as a move, destroy with a grace period and the wait for open volumes, key generations, the mode change guard), `VolumeEncryptionKey` and its reasons, and the admission policies on the two Secret names. They live in the `cozystack-encryption` and `cozystack-encryption-crd` charts for that reason.

A backend supplies the rest through the driver interface the controller already uses, `pkg/encryptionkey/driver`: which StorageClasses are tenant-key classes and which class reads their ciphertext for backups, and how many volumes and snapshots record each `kek-id`, counted from the backend's own records. One part is not behind the interface yet. The fields of the key Secret, `kek-id`, `kek` and the KMS fields, are blockstor-csi's format and are fixed in `pkg/encryptionkey`, so a second backend would need its driver to supply its own format as well. Only blockstor-csi is implemented, and no extension point is added before a second backend has a user.

Trident and ceph-csi are possible later backends, as future work and not a promise. Both can take a key from the PVC's namespace, but neither reads our format:

| | Trident, LUKS on ONTAP SAN | ceph-csi, RBD and CephFS |
|---|---|---|
| Key Secret in the PVC namespace | the node-stage Secret, whose namespace a class can set to `${pvc.namespace}` ([kubernetes-csi docs](https://kubernetes-csi.github.io/docs/secrets-and-credentials-storage-class.html)) | the `metadata` KMS type reads a named Secret, by default in the PVC namespace ([`secretskms.go:243-262`](https://github.com/ceph/ceph-csi/blob/593fd88f75b72a9630318bee349f19ac518516b7/internal/kms/secretskms.go#L243-L262)); `vaulttokens` reads a Vault token Secret there ([`vault_tokens.go:37-57`](https://github.com/ceph/ceph-csi/blob/593fd88f75b72a9630318bee349f19ac518516b7/internal/kms/vault_tokens.go#L37-L57)) |
| Fields it reads | `luks-passphrase-name`, `luks-passphrase`, `previous-luks-passphrase-name`, `previous-luks-passphrase` ([`luks.go:70-75`](https://github.com/NetApp/trident/blob/74a9fce95d13f9893af1686301ca6fb4504a86ca/pkg/host/service/luks/luks.go#L70-L75)) | `encryptionPassphrase` for `metadata` ([`secretskms.go:268`](https://github.com/ceph/ceph-csi/blob/593fd88f75b72a9630318bee349f19ac518516b7/internal/kms/secretskms.go#L268)), `token` for `vaulttokens` |
| What a volume records | the passphrase names in use, `luksPassphraseNames` on the TridentVolume ([`volume.go:69`](https://github.com/NetApp/trident/blob/74a9fce95d13f9893af1686301ca6fb4504a86ca/storage/volume.go#L69)) | the KMS ID, encryption type and owner in the journal ([`voljournal.go:196-199`](https://github.com/ceph/ceph-csi/blob/593fd88f75b72a9630318bee349f19ac518516b7/internal/journal/voljournal.go#L196-L199)); the wrapped DEK in image metadata has no key ID ([`secretskms.go:165-172`](https://github.com/ceph/ceph-csi/blob/593fd88f75b72a9630318bee349f19ac518516b7/internal/kms/secretskms.go#L165-L172)) |
| Rotation | the passphrase itself, at node stage, from the current and previous pair in the Secret ([`utils.go:102-170`](https://github.com/NetApp/trident/blob/74a9fce95d13f9893af1686301ca6fb4504a86ca/core/node/utils.go#L102-L170)) | the per-volume DEK only, through csi-addons ([`encryption.go:529-620`](https://github.com/ceph/ceph-csi/blob/593fd88f75b72a9630318bee349f19ac518516b7/internal/rbd/encryption.go#L529-L620)); the passphrase that wraps it has no previous slot |

Three things would not carry over. The field names differ, so the controller would write a per-backend format. ceph-csi volumes record no key ID, so the two guards that read recorded `kek-id`s (no new key while old data exists, and the mode change guard) would have nothing to count there; Trident records names, and the controller could put the generation into the name it writes. Rotation means something different in each: this proposal has none, a new generation is a new key, while Trident rotates the passphrase and ceph-csi the per-volume DEK. A backend's own rotation would stay outside `VolumeEncryptionKey`.

### Admission policy

The package also ships ValidatingAdmissionPolicies. Three of them take the `volume-encryption` ConfigMap as a parameter: a binding's `paramRef` names the ConfigMap and leaves its namespace unset, so Kubernetes looks it up in the namespace of the request. An absent ConfigMap has to mean `Allow`. The API server resolves the parameter before it evaluates `matchConditions`, so `Deny` would refuse every Secret write by anyone in every namespace without the ConfigMap, `kube-system` included.

| Policy | Applies to | Rule | Without the ConfigMap |
|---|---|---|---|
| Controller names | the key controller's ServiceAccount, on any Secret | only the two key names, only in tenant namespaces | applies, no parameter |
| Controller scope | the key controller's ServiceAccount, on any Secret | only where the ConfigMap says `platform` | allowed |
| Platform key guard | anyone else, on the two key names | create, delete and any update that changes the Secret denied where the ConfigMap says `platform` | allowed |
| Managed Secret guard | any Secret labelled `app.kubernetes.io/managed-by: cozystack-key-controller` | only the key controller may create or delete it; nobody changes it | applies, no parameter |
| Velero label | anyone, on the two key names in tenant namespaces | create, and any update that changes the Secret, refused without `velero.io/exclude-from-backup: "true"` | applies, no parameter |

Every guard admits an update that changes nothing: `data`, `type`, labels, annotations, owner references and finalizers stay as they were. The last three count because each can get the key deleted, held or copied. Re-encrypting etcd under a new encryption-at-rest key rewrites every Secret unchanged, through `kubectl replace` or the storage version migrator's empty apply; refusing it would leave the key Secrets under the old etcd key, unreadable once that key is removed. A changed `kek` or a removed label is still refused.

The namespace controller, deleting a namespace, is exempt from the platform key guard and the managed Secret guard, both as `system:serviceaccount:kube-system:namespace-controller` and as `system:kube-controller-manager`, which it runs as without `--use-service-account-credentials`. The managed Secret guard reads the label from the existing object, so it still holds after the ConfigMap's mode was flipped to `external` while a platform key exists: ESO cannot adopt or overwrite the key, and a `kubectl delete secret` cannot shred a tenant past its grace period.

One gap remains. In a tenant namespace without the ConfigMap, the policies would let the key controller write the two key names; only its own code keeps it from doing so.

### Status: `VolumeEncryptionKey`

The controller publishes status in its own object, `VolumeEncryptionKey` (`volumeencryptionkeys.encryption.cozystack.io`) named `default` in the tenant namespace. It is not called a volume key because in LUKS that is the key that encrypts the data, and this object describes a KEK per namespace. It is status only, like the status of a VolumeSnapshot: no spec, no write path for anyone but the controller, nothing secret in it. It carries `velero.io/exclude-from-backup: "true"`, so a restore never brings back a stale status. The package ships a ClusterRole labelled `rbac.cozystack.io/aggregate-to-tenant-view`, as cozystack-scheduler, migration-controller and backup-controller do, so the tenant reads it in its own namespace. The `Tenant` status cannot serve here: cozystack-api computes it, and the tenant does not see the `Tenant` in its parent's namespace.

```yaml
apiVersion: encryption.cozystack.io/v1alpha1
kind: VolumeEncryptionKey
metadata:
  name: default
  namespace: tenant-acme
  labels:
    velero.io/exclude-from-backup: "true"
status:
  mode: platform
  kekId: <g1-random>
  keyGeneration: 1
  volumes: 4
  snapshots: 3
  openVolumes:                    # the PVCs a provider has to stop before a destroy completes
    - vm-disk-system
    - vm-disk-data
  conditions:
    - type: EncryptionKey
      status: "True"
      reason: KeyActive
```

The reasons are stable, so integrators build on them:

| Reason | Status | Meaning |
|---|---|---|
| `KeyActive` | True | the platform key is in place |
| `External` | True | the external mode; the controller does not touch the Secret |
| `KeyLocked` | False | `state: Locked`; the Secret is moved aside |
| `DestroyPending` | False | `state: Destroyed` within the grace period; `status.deletionAt` holds the time |
| `VolumesOpen` | False | the grace period is over; the controller waits for the PVCs in `openVolumes` to close |
| `KeyDestroyed` | False | the Secret is deleted |
| `NewKeyBlocked` | False | no key, and volumes or snapshots still record an old `kek-id`, or a restored claim or a volume with data records none, or a bound claim's volume has no driver record at all; a new key needs a higher `keyGeneration`, or in the second case the old key put back |
| `ModeChangeBlocked` | False | the mode differs from the mode the existing key was created under |
| `StateNotSupported` | False | `Locked` or `Destroyed` in the external mode |
| `KeyMissing` | False | no tenant-key volume yet in the platform mode, or nobody has written the Secret yet in the external mode |
| `KmsAccessDenied` | False | the external mode with a KMS source, and the driver records an Event with this reason on the PVC when stage finds the token revoked or the key disabled, so the provider sees that a revocation took effect |

The backend records an Event on the PVC on every open and close, with the node and the `kek-id`. Events expire after the API server's event TTL, one hour by default, so a durable trail needs an event exporter.

### Contract with the tenant chart

The `volume-encryption` ConfigMap is the one link between core and the `cozystack-encryption` package, so it is a written contract in cozystack: `mode` (`platform` or `external`), `state` (`Active`, `Locked` or `Destroyed`) and `keyGeneration` (an integer, default 1). The tenant chart checks what it renders against shared fixtures in helm-unittest, and the key controller checks that it reads the same fixtures in its unit tests. The driver is not part of it.

### Contract with the driver

The key controller depends on what blockstor-csi writes, so those items are part of the driver's [contract](../tenant-volume-encryption/README.md#contract), with fixtures kept in blockstor-csi: the volume properties `mode`, `owner-namespace`, `kek-id` and `phase` under `Aux/tenant-key.blockstor.org/`, the Event reason `KmsAccessDenied` on the PVC, and the `g<N>-` prefix of `kek-id`, reserved for the controller.

Cozystack keeps a copy of those fixtures, taken from the tag of the blockstor-csi image the linstor package pins, by the same kind of make target that already copies blockstor's CRDs. The copy records its tag. A unit test fails when that tag differs from the pinned image's, so a driver bump brings the new fixtures with it, and the controller's reader runs over every one of them. A property renamed in the driver then fails the pull request that bumps the driver.

The controller does not rely on the tests alone. The driver writes its record before a PV exists, so a bound tenant-key claim whose volume has no record means the two disagree. The controller then mints nothing and reports `NewKeyBlocked`.

### External mode

`mode: external` means someone other than the key controller writes `default.encryption-key`, and the controller never touches it: it creates nothing, moves nothing, deletes nothing. It only checks whether the Secret exists, reading its metadata, not its data, and reports `KeyMissing` until it does.

Whoever writes the Secret, a MutatingAdmissionPolicy in the `cozystack-encryption` package sets `velero.io/exclude-from-backup: "true"` on both key Secret names on every create and update, so a namespace backup does not carry an external key either. The driver cannot check the label, since kubelet hands it only the Secret's data. MutatingAdmissionPolicy is stable only from Kubernetes 1.36 (beta and off by default in 1.34), and the chart renders the policy only where the API server serves it. The Velero label policy above covers the rest: where nothing sets the label for the writer, a key Secret without it is refused, so the writer has to set it. Mutating policies run before validating ones, so where both are served the write passes with the label added. The platform key is not affected either way, since the key controller always sets the label itself.

Today, before #82, only the operator, or a provider's own layer, can put that Secret in place. Either backend source works. A KMS-source Secret written by the operator already gives the tenant a key that lives in its own OpenBao or Vault: the tenant locks by revoking the token, destroys by destroying the transit key, and sees every unwrap in its audit log. Whoever wrote the Secret renews the token.

After #82, a tenant will deliver the Secret from its own store. An example with a raw key, not part of this API:

```yaml
# after #82; rendered by the tenant chart, not written by the tenant
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: encryption-key
  namespace: tenant-acme
spec:
  secretStoreRef:
    kind: SecretStore
    name: tenant
  target:
    name: default.encryption-key
    deletionPolicy: Delete            # required, or removing the key from the store does nothing
    template:
      metadata:
        labels:
          velero.io/exclude-from-backup: "true"   # required where MutatingAdmissionPolicy is not served
  data:
    - {secretKey: kek-id, remoteRef: {key: volume-encryption, property: kek-id}}
    - {secretKey: kek, remoteRef: {key: volume-encryption, property: kek}}
```

Three caveats:

- It is real bring-your-own-key only when the `SecretStore` points at the tenant's own store. Pointed at the platform store, it is the platform mode with more steps.
- A raw key sits in etcd while it exists, like the platform key. Only the KMS source keeps it out.
- `deletionPolicy: Delete` is required for the tenant's own removal to work: with #82's default the Secret keeps the last value after the tenant removes it from the store.

### Compatibility with #82

When #82 lands, only an optional `encryption.keyRef` is added, shaped like #82's references, from which the tenant chart renders the `ExternalSecret` above. The mode, the state, the ConfigMap, the Secret names and the format do not change, and both key Secret names join #82's reserved Secret names. `keyRef` is deliberately not introduced now, so its shape follows #82 instead of fixing it in advance.

### Disaster recovery and tenant deletion

| Case | Result |
|---|---|
| Tenant restore through RestoreJob, same namespace | works |
| Platform DR from an etcd backup | the key Secret comes back with etcd, in whichever of the two names it had; no export needed |
| Platform restore from Velero only | platform keys are gone. With the local source the restored volumes record no `kek-id`; the controller sees the restored claims and reports `NewKeyBlocked` instead of minting a key, and the volumes open once the old key is put back. Open question 1 |
| KMS-source key, restore anywhere | the wrapped KEK travels in the `blockstor-kek` LUKS2 token, so it opens wherever the tenant's KMS is reachable |
| Moving a tenant to another cluster | a migration, out of scope |
| Tenant deleted | the namespace and the key Secret go at once, and so do those of all descendants; everything under those keys is unreadable, with no grace period. A key in the tenant's KMS is not touched |

#### Putting a lost key back

An operator may still hold a tenant's key Secret after losing it in the cluster, for example from an etcd snapshot taken before the tenant was deleted by mistake. In the platform mode the policies refuse that Secret to everyone but the key controller, cluster administrators included, and nothing in the controller imports a key. The operator therefore writes it as the controller, through impersonation, and lets the controller move it into place. The guards stay as they are for everyone else, and the audit log records the operator as the impersonating user.

1. Set `encryption.state: Locked` in the `Tenant` values, before any tenant-key PVC exists in the namespace, so the controller mints nothing while the key is on its way, and wait for `KeyLocked` in `VolumeEncryptionKey`.
2. Take the Secret from the snapshot with its `type`, `data` and both labels, drop `resourceVersion`, `uid`, `creationTimestamp` and `managedFields`, and name it `default.disabled-encryption-key`.
3. Create it as the controller: `kubectl create --filename secret.yaml --as=system:serviceaccount:cozy-system:cozystack-key-controller`. This needs `impersonate` on that ServiceAccount, which cluster-admin has.
4. Set `state: Active`. The controller moves the Secret to `default.encryption-key`; `VolumeEncryptionKey` shows `KeyActive` with the old `kek-id`.
5. Only then start the Velero restore. Its restore volume uses the tenant-key class, so kubelet needs the Secret to stage it.

If the restore ran first, the controller reports `NewKeyBlocked` on the restored claims and mints nothing; the same steps put the key back, and the volumes open on the next stage.

## User-facing changes

- `Tenant` values gain `encryption.mode`, `encryption.state` and `encryption.keyGeneration`, set by the owner of the `Tenant`.
- Tenants read `VolumeEncryptionKey` `default` in their namespace.
- New `cozystack-encryption-crd` and `cozystack-encryption` charts, enabled by the platform together with blockstor-csi; `cozystack-encryption` has a grace period setting, 7 days by default.
- No application API changes. Tenants opt in by picking a tenant-key class; the console marks those classes by their label.
- Tenant guide: the two modes; that lock and destroy of a platform key are requested from the provider, and that the external mode has neither; that a locked volume shows "secret not found" on the pod and the reason in `VolumeEncryptionKey`; the grace period; the explicit new key; that deleting a parent tenant destroys the keys of all descendants, and locking a parent does not lock its children; that PVCs, PVs and snapshots under a destroyed key stay until their applications are deleted; tenant deletion as an immediate crypto-shred; the etcd retention rule; the event TTL.
- Operator guide: a lock takes effect when `VolumeEncryptionKey` shows `KeyLocked`, not when the value is set; if it does not, check that `cozystack-key-controller` is running, because volumes keep opening until it is; putting a lost key back, as above; locked keys block live migration during drains; a disk from a golden image costs its full size on every replica, and `fstrim` in the guest gives space back.

| Component | Change |
|---|---|
| tenant chart | the `encryption` values and the `volume-encryption` ConfigMap |
| `cozystack-encryption-crd` chart (new) | the `VolumeEncryptionKey` CRD only |
| `cozystack-encryption` chart (new, depends on `cozystack-encryption-crd`; both in one new PackageSource) | the key controller, the tenant-view ClusterRole, the admission policies, the MutatingAdmissionPolicy for the Velero label, the grace period setting |
| platform | enables the PackageSource only where the blockstor-csi backend is selected |
| blockstor-csi | records `KmsAccessDenied` as a Warning Event on the PVC; its contract covers the volume properties and the reserved `kek-id` prefix, with fixtures |
| cozystack-api, cozystack-controller, linstor package | no change beyond shipping that driver |

## Upgrade and rollback compatibility

- Additive: nothing happens until a tenant-key class exists and a tenant uses it.
- Existing tenant namespaces get the ConfigMap when the tenant chart next reconciles; until then the controller does nothing there.
- The earlier draft's `encryptionkeys` API is not shipped; test Secrets made with it are recreated.
- Rolling back the key controller leaves both Secrets where they are, so a locked key stays locked and an active one keeps opening; new keys are not created and a pending destroy does not complete. Removing the admission policies with it reopens the out-of-band delete.

## Security

- Platform mode: the platform generates and stores the key. Platform administrators, anyone with etcd access and anyone with an etcd backup can read it while it exists. Destroy is final once the etcd backup retention period has passed, and the operator guide requires that period to be documented.
- The key controller can read the key: it moves the Secret by copying it. It is not the only platform component that can. cozystack-controller can get, list and watch every resource in the cluster, Secrets included, and it can create, update and delete Secrets anywhere (`packages/system/cozystack-controller/templates/rbac.yaml`). The admission policies protect a platform key from deletion and replacement, by cozystack-controller as by anyone else other than the key controller; they do not protect it from being read by core, by platform administrators or from etcd.
- The key controller can create and delete only the two key Secrets, only in tenant namespaces, and not where the ConfigMap says `external`. Where there is no ConfigMap, only its code keeps it out. Nobody else can create, change or delete them there, and nobody can change or delete a Secret the controller created, namespace deletion aside; an update that changes nothing passes, for etcd re-encryption. A key Secret without the Velero label is refused.
- Tenants cannot write the `volume-encryption` ConfigMap, so they cannot change their own mode or state; it comes from the `Tenant` owner through the chart.
- External mode with a raw key: the same exposure in etcd, and nothing in Cozystack reads it.
- External mode with a KMS source: the platform can unwrap while the tenant grants access. Revocation stops it from fetching the key again but does not help against a KEK already taken; the backend proposal lists this and how to narrow the token.
- Only the owner of the `Tenant`, the parent tenant or the provider, can change `encryption`. In the platform mode a tenant cannot lock or destroy its own key; those are the provider's decisions on the tenant's request. A tenant that needs the control itself uses the external mode with its own KMS.
- `VolumeEncryptionKey` carries no key material, only IDs, counts, PVC names and conditions, so tenant-view access to it is safe.
- The grace period guards against a mistaken destroy; it also means a destroy is not immediate. A provider that needs an immediate shred deletes the tenant or uses a KMS key.

## Failure and edge cases

| Case | Behaviour |
|---|---|
| Key controller down when the first PVC appears | the pod waits until the Secret is written |
| `Locked` or `Destroyed` set while the key controller is down | nothing is locked: the Secret stays in place and volumes keep opening until the controller is back and moves it. `VolumeEncryptionKey` keeps its old reason, so a lock counts only once it shows `KeyLocked`, or `DestroyPending` for a destroy |
| The driver's record is missing or under other names | a bound tenant-key claim without a record blocks a new key; `NewKeyBlocked` |
| Two PVCs at once in a namespace without a key | the Secret is created once; the loser gets `AlreadyExists` |
| Controller crash in the middle of a move | both Secrets exist for a moment; the next pass finishes the move in the direction of the desired state |
| `Locked` or `Destroyed` during a drain | live-migration targets cannot stage; the drain blocks on those VMs |
| The ConfigMap lags behind the values | lock takes effect when Flux reconciles the tenant chart; open volumes are not affected either way |
| Destroy due with volumes open | the controller waits; `VolumesOpen` with the PVC names |
| `Active` set during the grace period | the deletion time is dropped and the Secret is moved back |
| `Active` after `KeyDestroyed`, `keyGeneration` not raised | no new key and `NewKeyBlocked` while old volumes or snapshots exist; once none is left, a key of the same generation with a new random ID, and a ciphertext backup under the old key fails with `KeyMismatch` |
| `VolumeEncryptionKey` deleted, or the namespace restored from Velero without the Secret | the controller rebuilds `VolumeEncryptionKey` from the volume records and mints nothing while they hold a `kek-id`, or while a restored claim or volume records none; `NewKeyBlocked` |
| Mode changed while a key exists | nothing changes; `ModeChangeBlocked` |
| `Locked` or `Destroyed` in the external mode | nothing changes; `StateNotSupported` |
| `mode: external` with no Secret | nothing is created; pods wait with a kubelet event |
| No `volume-encryption` ConfigMap | the controller does nothing in that namespace; the platform key guard does not apply there |
| External KMS token revoked | stage fails with `KmsAccessDenied`; the driver records it as an Event on the PVC, and `VolumeEncryptionKey` shows it |

## Testing

- Unit, key controller: Secret creation on the first PVC and only once; lock, unlock and destroy as moves, including a crash between the two steps; the grace period from the setting, cancel, and the wait for open volumes; every row of the key generation table, including a restored claim seen before its volume and a volume no node has opened; mode changes blocked in both directions; `StateNotSupported` in the external mode; nothing done without the ConfigMap; the backend's CRDs absent, with no key minted or deleted on an unknown count; every condition reason.
- Unit, driver contract: the controller reads every fixture copied from blockstor-csi as the driver means it; the copy's tag matches the pinned image; a bound claim without a record blocks a new key; a lock set while the controller was down is applied on its first pass.
- Admission policies: the controller cannot touch another Secret, or a key Secret outside the platform mode; nobody else can create, change or delete a platform key; a managed Secret stays protected after the mode is flipped; an unchanged `kubectl replace` and an empty server-side apply pass every guard, while a changed `kek` or a removed label is refused; a key Secret without the Velero label is refused; namespace deletion still works under both namespace controller identities; an absent ConfigMap blocks nobody's Secret writes, in tenant namespaces or in `kube-system`.
- helm-unittest: the tenant chart renders the ConfigMap for every tenant, `tenant-root` included, and it matches the contract fixtures; `cozystack-encryption-crd` ships only the CRD; `cozystack-encryption` ships the controller, the policies and the aggregated ClusterRole and depends on it; the platform enables both only with blockstor-csi.
- E2E: a tenant gets a key on its first tenant-key PVC and reads its `VolumeEncryptionKey`; lock blocks a new pod and unlock lets it start; destroy cancelled within the grace period; destroy makes a restore unreadable; `Active` after destroy gives no key while old volumes exist, and a key of the same generation with a new ID once they are deleted; a deleted `VolumeEncryptionKey` does not lead to a new key; `kubectl delete` of the key Secret is denied; tenant deletion removes the key; a Velero restore into an empty namespace without the key gives `NewKeyBlocked` and no new key, and once the key is put back the volume opens; the same in `tenant-root`; an operator-written KMS-source Secret without the Velero label gets it where MutatingAdmissionPolicy is served and is refused where it is not, the labelled one opens volumes, and a revoked token shows as `KmsAccessDenied`.

## Rollout

1. The tenant chart ConfigMap; the `VolumeEncryptionKey` CRD in `cozystack-encryption-crd`; then `cozystack-encryption` with the key controller, the admission policies and the grace period setting.
2. External mode, which needs nothing beyond leaving the Secret alone.
3. Tenant and operator guides.
4. After #82: `encryption.keyRef`.

## Open questions

1. Platform restore without an etcd backup, for example a new cluster restored from Velero only. The key Secret is not in Velero backups, so platform keys are gone. Is that an accepted limit, or does someone hold an export, the operator or the tenant? If the tenant, it becomes part of platform DR, and that boundary has to be written down.
2. Whether the console shows `VolumeEncryptionKey`, and where.

## Alternatives considered

| Option | Why not |
|---|---|
| A write-only `core.cozystack.io` API, `encryptionkeys` with `set`, `lock`, `unlock`, a passphrase wrapping a platform-generated KEK (the earlier draft) | the tenant's bytes never touch the data, so the passphrase only adds steps. #74 leaves tenant-supplied secrets to #82, and #82 rejects a write-only aggregated API. It adds API kinds for one feature and puts Argon2id, AES-GCM and HKDF into cozystack-api |
| Lock as a namespace label that the node plugin checks on stage (an earlier version of this proposal) | it kept the controller from reading the key and gave a clear stage error instead of "secret not found". But it put platform state into the driver, needed rules for a missing label (when it means `Active` and when it means refuse), and did not reach `tenant-root`, whose namespace the tenant chart does not render |
| Key management in cozystack-controller, status in the `Tenant` | core would know storage keys, and the tenant does not see its `Tenant` in the parent's namespace |
| Keep it in the linstor package, where blockstor-csi runs | nothing in the lifecycle, the API, the status or the policies depends on LINSTOR. A storage-agnostic tenant API would ship from a storage chart, and a second backend would mean moving `VolumeEncryptionKey` and the policies under tenants that already have keys. Its own package costs one more PackageSource |
| The key controller inside cozystack-controller, with status still in `VolumeEncryptionKey` | the admission policies let one ServiceAccount delete keys, and cozystack-controller's is shared by many reconcilers, so every one of them could shred a tenant |
| Key controller inside blockstor-csi | the fork would carry Cozystack-specific code and drift from upstream linstor-csi |
| A new key on the first PVC after destroy while old volumes or snapshots remain | old volumes and backups fail with `KeyMismatch`, and it looks like the old key came back |
| The "no new key" guard kept in `VolumeEncryptionKey` | a deleted or restored `VolumeEncryptionKey` would let the next PVC mint a key; the volume records cannot be lost that way |
| Denying the key controller where the ConfigMap is absent (`parameterNotFoundAction: Deny`) | the API server resolves the parameter before `matchConditions`, so it would refuse every Secret write by anyone in every namespace without the ConfigMap |
| A passphrase the tenant sets, stored by the platform | the platform stores what the tenant typed, so the tenant gains nothing it can rely on |
| A per-tenant KMS as the only mode | every tenant would need a KMS; the platform mode covers tenants that only need separation and crypto-shred |
| The Velero label set by lineage-controller-webhook | it would work on every Kubernetes version, but puts storage-specific code into a generic core webhook |
| Introducing `encryption.keyRef` now | its shape would be fixed before #82 decides how references look |
