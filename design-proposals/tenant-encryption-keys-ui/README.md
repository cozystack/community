# Tenant encryption keys

- **Title:** `Tenant encryption keys: a per-tenant key controlled by the Tenant owner, or the tenant's own KMS`
- **Author(s):** `@kvaps`

<!-- Proposal status and dates come from the PR and Git history.
     See README.md#proposal-status-and-dates in the parent directory. -->

## Overview

A tenant gets its own volume encryption key the first time it uses a tenant-key StorageClass, with nothing to type. The owner of the `Tenant` locks or destroys the key with one field in the `Tenant` values, and destroy has a grace period. Core only projects that field into namespace labels; a small key controller in the linstor package writes the key and reports status in a `VolumeKey` object the tenant can read. A tenant that wants control on its own side brings its own key Secret, typically from its own KMS.

## Scope and related proposals

- [Per-volume encryption with namespace-scoped keys](../tenant-volume-encryption/README.md) (merged) is the backend: the driver, the key Secret format with its local and KMS sources, the lock label check.
- [Tenant-supplied secrets by reference](https://github.com/cozystack/community/pull/82) is how a tenant will bring its own key Secret; see Compatibility with #82.
- [User secrets API](../user-secrets-api/README.md) owns platform-generated credentials and has no write path for tenant secrets. The platform key here is written by a controller, not taken from the tenant through an API.
- Out of scope: keys the platform never stores in any form, several keys per tenant, tenant-key volumes in `tenant-root`.

## Decisions

None yet. Decision records go to `./decisions/` as implementation proceeds.

## Context

- The backend opens a tenant-key volume only when kubelet can read `default.encryption-key` in the PVC's namespace and, with the lock check on, the namespace label allows it.
- Tenants write `apps.cozystack.io/*` only and cannot read or write Secrets. Tenant settings live in `Tenant` values, and the `Tenant` object sits in the parent's namespace.
- The tenant chart already projects settings into namespace labels: `namespace.cozystack.io/ingress`, `etcd`, `monitoring` and others. It renders no namespace for `tenant-root`, which `cozystack-basics` creates with its own labels, and the `tenant-root` `Tenant` lives in `tenant-root` itself.
- Cozystack is moving towards parts released separately (#106): core does not know storage details, and links between parts are contracts.

### The problem

- A tenant needs encrypted volumes with a key of its own: separate from other tenants, and destroyable.
- Some tenants need that key outside the platform, revocable on their side and audited by them.

## Goals

- A tenant gets a key without typing anything, on its first tenant-key volume.
- Lock, unlock and destroy through one field in `Tenant` values, with a grace period on destroy.
- Key state visible to the tenant and to integrators as conditions with stable reasons.
- No component reads the key to lock or destroy it, and nobody but the key controller can delete a platform key.
- Core changes only by projected labels; no new API in cozystack-api, no cryptography in Cozystack beyond generating random bytes.

### Non-goals

- A passphrase layer: a passphrase that wraps a platform-generated key adds nothing a tenant can rely on.
- Moving between modes while a key exists; a volume moves to another key by a CDI copy.
- Counting ciphertext backups; that needs Velero objects, and the VM backup side can add it later.

## Design

### How it works

**1. The operator creates a tenant-key class.** The full class is in the backend proposal; the key controller finds tenant-key classes by their label. Tenant-key classes are not offered to `tenant-root` for now. The key controller acts only in namespaces that carry the `encryption-mode` label, and `tenant-root` has none.

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: replicated-tenant-key
  labels:
    encryption.cozystack.io/mode: tenant-key
```

**2. The tenant gets a key.** `platform` is the default mode. The tenant chart projects `encryption` into namespace labels. On the first PVC in a tenant-key class in a namespace without a key, the key controller generates 32 random bytes and a `kek-id` and creates the Secret. The pod waits in `ContainerCreating` until then.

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
kind: Namespace
metadata:
  name: tenant-acme
  labels:
    namespace.cozystack.io/encryption-mode: platform
    namespace.cozystack.io/encryption-state: Active
    namespace.cozystack.io/encryption-key-generation: "1"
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
  lock-label: <base64 of "required">
```

`lock-label: required` tells the node plugin that this key is managed: from now on a missing `encryption-state` label means refuse, not `Active` (see Missing labels).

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

**4. Lock.** The owner sets `state: Locked`, and the chart sets the namespace label. The node plugin refuses to stage with `KeyLocked`. Open volumes stay open until their pod stops; nothing opens again. The Secret stays where it is, and nobody reads it. `state: Active` unlocks.

```yaml
spec:
  encryption:
    state: Locked                 # namespace label Locked; VolumeKey reason KeyLocked
```

**5. Destroy.** The owner sets `state: Destroyed`. It acts as a lock at once: the node plugin refuses with `KeyDestroyPending`, since the key still exists and the destroy can be cancelled. The key controller records the deletion time, a grace period ahead, in the `VolumeKey` status; the period is a linstor package setting, 7 days by default. Setting `Active` within it cancels. After it, the controller deletes the Secret, but never while volumes under the key are open; it waits and lists them under `VolumesOpen`. Once deleted, every volume, snapshot and ciphertext backup under the key is unreadable, final when the etcd backup retention period has passed.

```yaml
spec:
  encryption:
    state: Destroyed              # DestroyPending during the grace period, then KeyDestroyed
```

Nothing deletes the PVCs, PVs and snapshots under a destroyed key: they keep taking storage and quota until the tenant or the provider deletes the applications that own them. `VolumeKey` keeps counting them, so it is visible what is left.

**6. A new key.** The controller never mints a key while any volume or snapshot in the namespace records a `kek-id`, unless the owner asked for a new one by raising `encryption.keyGeneration`. Without that guard, a lost `VolumeKey` or a namespace restored from Velero would give the next PVC a new KEK, and the existing volumes would fail with `KeyMismatch` as if the old key had come back. The rule does not rest on `VolumeKey` at all; see Key generations.

```yaml
spec:
  encryption:
    state: Active
    keyGeneration: 2              # default 1; raise to ask for a new key after destroy
```

There is no rotation in the platform mode. A tenant that wants a new key without destroying the old one copies its volumes into another namespace.

### Who sets the state

The `Tenant` object lives in its parent's namespace, so its owner, the parent tenant or the provider, sets `encryption.state`. In the platform mode a tenant cannot lock or destroy its own key, and that is intended: lock and destroy are the provider's decisions, made on the tenant's request. A provider that exposes them to end users does it through its own layer that edits the `Tenant`. A tenant that wants control on its own side uses the external mode with its own KMS.

`tenant-root` is the exception, since its `Tenant` lives in its own namespace and the chart sets no labels there. That is why tenant-key volumes stay out of `tenant-root` for now.

Each tenant's state is its own. Locking a parent does not lock its children, unlike `ingress` or `etcd`, which children inherit. Deleting a parent tenant deletes the namespaces of all descendants, which own-reference their parent's namespace, and with them every descendant's key at once.

### Missing labels

The node plugin has to tell a namespace the key controller has not dealt with yet from one whose label was removed. The label cannot say it, since it is the thing that is missing. The key can: the controller writes `lock-label: required` into every Secret it creates, and the node plugin receives it with the key on every stage.

| Secret says `lock-label: required` | `encryption-state` label | Node plugin |
|---|---|---|
| no | missing | opens; nobody manages the lock here, as on plain Piraeus or for an operator-written key |
| no or yes | `Active` | opens |
| no or yes | `Locked` | refuses, `KeyLocked` |
| no or yes | `Destroyed` | refuses, `KeyDestroyPending` |
| yes | missing, or the lock check is off | refuses, `LockStateMissing` |

Once the Secret is deleted, kubelet cannot fetch it and never calls the node plugin, so `KeyDestroyed` is a `VolumeKey` reason, not a stage reason. An external writer may set `lock-label: required` too, to get the same fail-closed behaviour.

### Key generations

The controller puts the key generation into the `kek-id`s it mints, for example `g2-` followed by random characters. Each volume records the `kek-id` it was formatted with, and snapshots carry it, in the volume records the driver keeps in LINSTOR. The controller reads those records, so it knows which keys still have data and of which generation, without `VolumeKey` and without the Secret.

| Volumes or snapshots recording a `kek-id` | Requested `keyGeneration` | Controller |
|---|---|---|
| none | any | creates a key of the requested generation |
| some, all of lower generations | higher | creates a key; volumes under the old key stay unreadable, as destroyed |
| some, of the same or a higher generation | not higher | creates nothing; `NewKeyBlocked`, with the count of volumes and snapshots that hold the old `kek-id` |
| some, with a `kek-id` the controller did not mint | any | creates nothing; `ModeChangeBlocked` (the namespace had an external key) |

Raising `keyGeneration` while a platform key exists does nothing: the Secret is there, so the create gets `AlreadyExists`. A new generation starts only after a destroy has completed.

### Mode changes

A mode change while a key exists is refused, because both directions break something. From `platform` to `external`, External Secrets Operator would adopt the existing unowned Secret and overwrite the KEK. From `external` to `platform`, a destroy would delete a Secret that its writer recreates at once.

The controller keeps acting on the mode the key was created under and reports `ModeChangeBlocked` until the owner sets the mode back, or until the key is destroyed and no volume records it. The admission policy below also stops anyone, ESO included, from updating a Secret the controller created.

`Destroyed` in the external mode is a lock only: the node plugin refuses, and the controller deletes nothing and reports `DestroyedAsLock`. Destruction happens in the tenant's store or KMS.

### The key controller

A small controller in the linstor package, as its own deployment. It is not part of blockstor-csi, so the driver fork stays fit for upstream, and not part of cozystack-controller, so core does not know about storage keys.

| | |
|---|---|
| Watches | PVCs and StorageClasses for tenant-key classes; tenant namespace labels; PVs, VolumeAttachments and VolumeSnapshots for counts and open PVCs; the volume records in LINSTOR for `kek-id`s; node plugin Events for `KmsAccessDenied` |
| Writes | the key Secret (`create` and `delete` only, never `get`); the `VolumeKey` status |
| Never | reads a key Secret, updates it, or touches a Secret in the external mode |

`create` and `delete` on Secrets cannot be limited by name in RBAC, so a ValidatingAdmissionPolicy in the linstor package narrows them:

- The key controller's ServiceAccount may create and delete only Secrets named `default.encryption-key`, only in tenant namespaces other than `tenant-root`.
- In a namespace labelled `encryption-mode: platform`, nobody else may create `default.encryption-key`.
- A Secret labelled `app.kubernetes.io/managed-by: cozystack-key-controller` may be deleted only by the key controller, and updated by nobody. The namespace controller deleting a namespace is the one exception.

Without the second and third rule, a `kubectl delete secret` would shred a tenant at once, with no grace period, while `VolumeKey` still said `KeyActive`.

### Status: `VolumeKey`

The controller publishes status in its own object, `VolumeKey` named `default` in the tenant namespace. It is status only, like the status of a VolumeSnapshot: no spec, no write path for anyone but the controller, nothing secret in it. It carries `velero.io/exclude-from-backup: "true"`, so a restore never brings back a stale status. The package ships a ClusterRole labelled `rbac.cozystack.io/aggregate-to-tenant-view`, as cozystack-scheduler, migration-controller and backup-controller do, so the tenant reads it in its own namespace. The `Tenant` status cannot serve here: cozystack-api computes it, and the tenant does not see the `Tenant` in its parent's namespace.

```yaml
apiVersion: encryption.cozystack.io/v1alpha1
kind: VolumeKey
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
| `KeyLocked` | False | `state: Locked` |
| `DestroyPending` | False | `state: Destroyed` within the grace period; `status.deletionAt` holds the time |
| `VolumesOpen` | False | the grace period is over; the controller waits for the PVCs in `openVolumes` to close |
| `KeyDestroyed` | False | the Secret is deleted |
| `DestroyedAsLock` | False | `state: Destroyed` in the external mode; a lock only, destruction happens in the tenant's store |
| `NewKeyBlocked` | False | no key, and volumes or snapshots still record an old `kek-id`; a new key needs a higher `keyGeneration` |
| `ModeChangeBlocked` | False | the mode label differs from the mode the existing key was created under |
| `KeyMissing` | False | no tenant-key volume yet in the platform mode |
| `KmsAccessDenied` | False | the external mode with a KMS source, and the node plugin reports the token revoked or the key disabled, so the provider sees that a revocation took effect |

The backend records an Event on the PVC on every open and close, with the node and the `kek-id`. Events expire after the API server's event TTL, one hour by default, so a durable trail needs an event exporter.

### Contract with the tenant chart

The labels are a contract between the tenant chart in core and the key controller in the linstor package, and they live in cozystack, not in the driver. The driver only knows the state label, whose key it gets as a flag, and the Secret format, which the backend's contract covers.

| Item | Written by | Read by |
|---|---|---|
| `namespace.cozystack.io/encryption-state` | tenant chart | node plugin (key from a flag), key controller |
| `namespace.cozystack.io/encryption-mode` | tenant chart | key controller, admission policy |
| `namespace.cozystack.io/encryption-key-generation` | tenant chart | key controller |
| `lock-label: required` in the key Secret | key controller, optionally an external writer | node plugin |

Each side checks the contract in its own CI against shared fixtures: helm-unittest in the tenant chart, unit tests in the key controller.

### External mode

`mode: external` means someone other than the key controller writes `default.encryption-key`, and the controller never touches it: it creates nothing, deletes nothing and reads nothing. The namespace label still works, so the owner can lock an external key too.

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
          velero.io/exclude-from-backup: "true"
  data:
    - {secretKey: kek-id, remoteRef: {key: volume-encryption, property: kek-id}}
    - {secretKey: kek, remoteRef: {key: volume-encryption, property: kek}}
```

Three caveats:

- It is real bring-your-own-key only when the `SecretStore` points at the tenant's own store. Pointed at the platform store, it is the platform mode with more steps.
- A raw key sits in etcd while it exists, like the platform key. Only the KMS source keeps it out.
- `deletionPolicy: Delete` is required for the tenant's own removal to work: with #82's default the Secret keeps the last value after the tenant removes it from the store.

### Compatibility with #82

When #82 lands, only an optional `encryption.keyRef` is added, shaped like #82's references, from which the tenant chart renders the `ExternalSecret` above. The mode, the state, the labels, the Secret name and its format do not change, and `default.encryption-key` joins #82's reserved Secret names. `keyRef` is deliberately not introduced now, so its shape follows #82 instead of fixing it in advance.

### Disaster recovery and tenant deletion

| Case | Result |
|---|---|
| Tenant restore through RestoreJob, same namespace | works |
| Platform DR from an etcd backup | the key Secret comes back with etcd; no export needed |
| Platform restore from Velero only | platform keys are gone; the restored volumes keep their `kek-id`, so the controller reports `NewKeyBlocked` instead of minting a key; open question 1 |
| KMS-source key, restore anywhere | the wrapped KEK travels in the LUKS2 header, so it opens wherever the tenant's KMS is reachable |
| Moving a tenant to another cluster | a migration, out of scope |
| Tenant deleted | the namespace and the key Secret go at once, and so do those of all descendants; everything under those keys is unreadable, with no grace period. A key in the tenant's KMS is not touched |

## User-facing changes

- `Tenant` values gain `encryption.mode`, `encryption.state` and `encryption.keyGeneration`, set by the owner of the `Tenant`.
- Tenants read `VolumeKey` `default` in their namespace.
- The linstor package gains a grace period setting, 7 days by default.
- No application API changes. Tenants opt in by picking a tenant-key class; the console marks those classes by their label.
- Tenant guide: the two modes; that lock and destroy of a platform key are requested from the provider; the grace period; the explicit new key; that deleting a parent tenant destroys the keys of all descendants, and locking a parent does not lock its children; that PVCs, PVs and snapshots under a destroyed key stay until their applications are deleted; tenant deletion as an immediate crypto-shred; the etcd retention rule; the event TTL.
- Operator guide: no tenant-key classes for `tenant-root`; locked keys block live migration during drains; a disk from a golden image costs its full size on every replica, and `fstrim` in the guest gives space back.

| Component | Change |
|---|---|
| tenant chart | the `encryption` values and their namespace labels |
| linstor package | the key controller, the `VolumeKey` CRD, the tenant-view ClusterRole, the admission policy, the grace period setting; the lock check in the node plugin (backend proposal) |
| cozystack-api, cozystack-controller | no change |

## Upgrade and rollback compatibility

- Additive: nothing happens until a tenant-key class exists and a tenant uses it.
- Existing tenant namespaces get the labels when the tenant chart next reconciles. The key controller creates no key before the labels are there, so no managed key ever meets a namespace without them.
- The earlier draft's `encryptionkeys` API and its moved `default.disabled-encryption-key` Secrets are not shipped; test Secrets made with them are recreated.
- Rolling back the key controller leaves Secrets in place and volumes keep opening; lock still works through the label; new keys are not created and a pending destroy does not complete. Removing the admission policy with it reopens the out-of-band delete.

## Security

- Platform mode: the platform generates and stores the key. Platform administrators, anyone with etcd access and anyone with an etcd backup can read it while it exists. Destroy is final once the etcd backup retention period has passed, and the operator guide requires that period to be documented.
- The key controller can create and delete only `default.encryption-key` in tenant namespaces, and cannot read it. Nobody else can create a platform key, delete it or update it, namespace deletion aside. Lock and destroy need no read of the key anywhere.
- A removed state label does not unlock a managed key: the node plugin fails closed once the Secret says `lock-label: required`.
- External mode with a raw key: the same exposure in etcd, and nothing in Cozystack reads it.
- External mode with a KMS source: the platform can unwrap while the tenant grants access. Revocation stops it from fetching the key again but does not help against a KEK already taken; the backend proposal lists this and how to narrow the token.
- Only the owner of the `Tenant`, the parent tenant or the provider, can change `encryption`, because the `Tenant` lives in the parent's namespace. In the platform mode a tenant cannot lock or destroy its own key; those are the provider's decisions on the tenant's request. A tenant that needs the control itself uses the external mode with its own KMS.
- `VolumeKey` carries no key material, only IDs, counts, PVC names and conditions, so tenant-view access to it is safe.
- The grace period guards against a mistaken destroy; it also means a destroy is not immediate. A provider that needs an immediate shred deletes the tenant or uses a KMS key.

## Failure and edge cases

| Case | Behaviour |
|---|---|
| Key controller down when the first PVC appears | the pod waits until the Secret is written |
| Two PVCs at once in a namespace without a key | the Secret is created once; the loser gets `AlreadyExists` |
| `Locked` or `Destroyed` during a drain | live-migration targets cannot stage; the drain blocks on those VMs |
| The label lags behind the values | lock takes effect when Flux reconciles the tenant chart; open volumes are not affected either way |
| The state label removed by hand | the node plugin refuses with `LockStateMissing` for a managed key; the chart puts the label back on its next reconcile |
| Destroy due with volumes open | the controller waits; `VolumesOpen` with the PVC names |
| `Active` set during the grace period | the deletion time is dropped; nothing was moved, so volumes open again at once |
| `Active` after `KeyDestroyed`, `keyGeneration` not raised | no new key; pods wait; `NewKeyBlocked` while old volumes or snapshots exist |
| `VolumeKey` deleted, or the namespace restored from Velero without the Secret | the controller rebuilds `VolumeKey` from the volume records and mints nothing while they hold a `kek-id`; `NewKeyBlocked` |
| Mode changed while a key exists | nothing changes; `ModeChangeBlocked` |
| `mode: external` with no Secret | nothing is created; pods wait with a kubelet event |
| A tenant-key PVC in `tenant-root`, or in a namespace not yet labelled | no key is created; pods wait with a kubelet event |
| External KMS token revoked | stage fails with `KmsAccessDenied`; `VolumeKey` shows it |

## Testing

- Unit, key controller: Secret creation on the first PVC and only once, with `lock-label: required`; no `get` on Secrets in its RBAC; destroy with the grace period from the setting, cancel, and the wait for open volumes; every row of the key generation table; mode changes blocked in both directions; nothing written in `external` mode, in `tenant-root` or in a namespace without the labels; every condition reason.
- Admission policy: the controller cannot create or delete another Secret; nobody else can create, update or delete a platform key; namespace deletion still works.
- helm-unittest: the tenant chart projects the labels; the linstor package ships the controller, the CRD, the policy and the aggregated ClusterRole.
- Contract: the labels and the Secret the controller writes match the shared fixtures, on each side.
- E2E: a tenant gets a key on its first tenant-key PVC and reads its `VolumeKey`; lock blocks a new pod and unlock lets it start; destroy cancelled within the grace period; destroy makes a restore unreadable; `Active` after destroy gives no key until the generation is raised; a deleted `VolumeKey` does not lead to a new key; `kubectl delete` of the key Secret is denied; a removed label fails closed; tenant deletion removes the key; an operator-written KMS-source Secret opens volumes, and a revoked token shows as `KmsAccessDenied`.

## Rollout

1. The tenant chart labels; the key controller with `VolumeKey`, the admission policy and the grace period setting in the linstor package; the lock check on in the node plugin, with the backend follow-ups for `lock-label` and `KeyDestroyPending`.
2. External mode, which needs nothing beyond leaving the Secret alone.
3. Tenant and operator guides.
4. After #82: `encryption.keyRef`.

## Open questions

1. Platform restore without an etcd backup, for example a new cluster restored from Velero only. The key Secret is not in Velero backups, so platform keys are gone. Is that an accepted limit, or does someone hold an export, the operator or the tenant? If the tenant, it becomes part of platform DR, and that boundary has to be written down.
2. Whether the console shows `VolumeKey`, and where.

## Alternatives considered

| Option | Why not |
|---|---|
| A write-only `core.cozystack.io` API, `encryptionkeys` with `set`, `lock`, `unlock`, a passphrase wrapping a platform-generated KEK (the earlier draft) | the tenant's bytes never touch the data, so the passphrase only adds steps. #74 leaves tenant-supplied secrets to #82, and #82 rejects a write-only aggregated API. It adds API kinds for one feature and puts Argon2id, AES-GCM and HKDF into cozystack-api |
| Key management in cozystack-controller, status in the `Tenant` | core would know storage keys, and the tenant does not see its `Tenant` in the parent's namespace |
| Key controller inside blockstor-csi | the fork would carry Cozystack-specific code and drift from upstream linstor-csi |
| Lock by moving the Secret to `default.disabled-encryption-key` | Kubernetes cannot rename, so whoever moves the Secret reads the key |
| A new key on the first PVC after destroy | old volumes and backups fail with `KeyMismatch`, and it looks like the old key came back |
| The "no new key" guard kept in `VolumeKey` | a deleted or restored `VolumeKey` would let the next PVC mint a key; the volume records cannot be lost that way |
| The controller marking namespaces it has seen | it would write a core object owned by the tenant chart; the marker in the Secret travels with the key to the node plugin |
| A missing label always meaning refuse | every namespace on plain Piraeus and every operator-written key would stop opening |
| A passphrase the tenant sets, stored by the platform | the platform stores what the tenant typed, so the tenant gains nothing it can rely on |
| A per-tenant KMS as the only mode | every tenant would need a KMS; the platform mode covers tenants that only need separation and crypto-shred |
| Introducing `encryption.keyRef` now | its shape would be fixed before #82 decides how references look |
