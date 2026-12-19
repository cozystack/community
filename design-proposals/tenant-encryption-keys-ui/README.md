# Tenant encryption keys

- **Title:** `Tenant encryption keys: a per-tenant key controlled by the Tenant owner, or the tenant's own KMS`
- **Author(s):** `@kvaps`

<!-- Proposal status and dates come from the PR and Git history.
     See README.md#proposal-status-and-dates in the parent directory. -->

## Overview

A tenant gets its own volume encryption key the first time it uses a tenant-key StorageClass, with nothing to type. The owner of the `Tenant` locks or destroys the key with one field in the `Tenant` values, and destroy has a 7-day grace period. Core only projects that field into a namespace label; a small key controller in the linstor package writes the key and reports status in a `VolumeKey` object the tenant can read. A tenant that wants control on its own side brings its own key Secret, typically from its own KMS.

## Scope and related proposals

- [Per-volume encryption with namespace-scoped keys](../tenant-volume-encryption/README.md) is the backend: the driver, the key Secret format with its local and KMS sources, the lock label check, the contract between parts.
- [Tenant-supplied secrets by reference](https://github.com/cozystack/community/pull/82) is how a tenant will bring its own key Secret; see Compatibility with #82.
- [User secrets API](../user-secrets-api/README.md) owns platform-generated credentials and has no write path for tenant secrets. The platform key here is written by a controller, not taken from the tenant through an API.
- Out of scope: keys the platform never stores in any form, several keys per tenant.

## Decisions

None yet. Decision records go to `./decisions/` as implementation proceeds.

## Context

- The backend opens a tenant-key volume only when kubelet can read `default.encryption-key` in the PVC's namespace and, with the lock check on, the namespace label says `Active`.
- Tenants write `apps.cozystack.io/*` only and cannot read or write Secrets. Tenant settings live in `Tenant` values, and the `Tenant` object sits in the parent's namespace.
- The tenant chart already projects settings into namespace labels: `namespace.cozystack.io/ingress`, `etcd`, `monitoring` and others.
- Cozystack is moving towards parts released separately (#106): core does not know storage details, and links between parts are contracts.

### The problem

- A tenant needs encrypted volumes with a key of its own: separate from other tenants, and destroyable.
- Some tenants need that key outside the platform, revocable on their side and audited by them.

## Goals

- A tenant gets a key without typing anything, on its first tenant-key volume.
- Lock, unlock and destroy through one field in `Tenant` values, with a grace period on destroy.
- Key state visible to the tenant and to integrators as conditions with stable reasons.
- No component reads the key to lock or destroy it.
- Core changes only by one projected label; no new API in cozystack-api, no cryptography in Cozystack beyond generating random bytes.

### Non-goals

- A passphrase layer: a passphrase that wraps a platform-generated key adds nothing a tenant can rely on.
- Moving between modes in place; a volume moves to another key by a CDI copy.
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
data:
  kek-id: <generated>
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

**4. Lock.** The owner sets `state: Locked`, and the chart sets the namespace label. The node plugin refuses to stage with `KeyLocked`. Open volumes stay open until their pod stops; nothing opens again. The Secret stays where it is, and nobody reads it. `state: Active` unlocks.

```yaml
spec:
  encryption:
    state: Locked                 # namespace label Locked; VolumeKey reason KeyLocked
```

**5. Destroy.** The owner sets `state: Destroyed`. It acts as a lock at once: the node plugin refuses with `KeyDestroyed`. The key controller records the deletion time 7 days ahead in the `VolumeKey` status. Setting `Active` within that time cancels. After it, the controller deletes the Secret, but never while volumes under the key are open; it waits and reports `VolumesOpen`. Deleting earlier would report a destroy that has not happened, since open volumes still read data. Once deleted, every volume, snapshot and ciphertext backup under the key is unreadable, final when the etcd backup retention period has passed.

```yaml
spec:
  encryption:
    state: Destroyed              # DestroyPending for 7 days, then KeyDestroyed
```

**6. A new key after destroy.** Setting `Active` after `KeyDestroyed` does not mint a new key by itself. Otherwise the next PVC would get a new KEK, and old volumes and backups would fail with `KeyMismatch` as if the old key had come back. A new key is an explicit request: the owner raises `encryption.keyGeneration`, which the chart projects as `namespace.cozystack.io/encryption-key-generation`, and the controller creates a key only when it is higher than the generation that was destroyed.

```yaml
spec:
  encryption:
    state: Active
    keyGeneration: 2              # default 1; raise to ask for a new key after destroy
```

There is no rotation in the platform mode. A tenant that wants a new key without destroying the old one copies its volumes into another namespace.

### Who sets the state

The `Tenant` object lives in its parent's namespace, so its owner, the parent tenant or the provider, sets `encryption.state`. In the platform mode a tenant cannot lock or destroy its own key, and that is intended: lock and destroy are the provider's decisions, made on the tenant's request. A provider that exposes them to end users does it through its own layer that edits the `Tenant`. A tenant that wants control on its own side uses the external mode with its own KMS.

### The key controller

A small controller in the linstor package, as its own deployment. It is not part of blockstor-csi, so the driver fork stays fit for upstream, and not part of cozystack-controller, so core does not know about storage keys.

| | |
|---|---|
| Watches | PVCs and StorageClasses for tenant-key classes; tenant namespace labels; PVs, VolumeAttachments and VolumeSnapshots for counts; node plugin Events for `KmsAccessDenied` |
| Writes | the key Secret (`create` and `delete` only, never `get`); the `VolumeKey` status |
| Never | reads a key Secret, moves it, or touches a Secret in the external mode |

It learns whether a key exists from its own `VolumeKey` record and from `AlreadyExists` on create, not by reading the Secret.

### Status: `VolumeKey`

The controller publishes status in its own object, `VolumeKey` named `default` in the tenant namespace. It is status only, like the status of a VolumeSnapshot: no spec, no write path for anyone but the controller, nothing secret in it. The package ships a ClusterRole labelled `rbac.cozystack.io/aggregate-to-tenant-view`, as cozystack-scheduler and migration-controller do, so the tenant reads it in its own namespace. The `Tenant` status cannot serve here: cozystack-api computes it, and the tenant does not see the `Tenant` in its parent's namespace.

```yaml
apiVersion: encryption.cozystack.io/v1alpha1
kind: VolumeKey
metadata:
  name: default
  namespace: tenant-acme
status:
  mode: platform
  kekId: <generated>
  keyGeneration: 1
  volumes: 4
  openVolumes: 2
  snapshots: 3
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
| `VolumesOpen` | False | the grace period is over and the controller waits for open volumes to close |
| `KeyDestroyed` | False | the Secret is deleted; a new key needs a higher `keyGeneration` |
| `KeyMissing` | False | no tenant-key volume yet in the platform mode |
| `KmsAccessDenied` | False | the external mode with a KMS source, and the node plugin reports the token revoked or the key disabled, so the provider sees that a revocation took effect |

The backend records an Event on the PVC on every open and close, with the node and the `kek-id`. Events expire after the API server's event TTL, one hour by default, so a durable trail needs an event exporter.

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
| Platform restore from Velero only | platform keys are gone; open question 1 |
| KMS-source key, restore anywhere | the wrapped KEK travels in the LUKS2 header, so it opens wherever the tenant's KMS is reachable |
| Moving a tenant to another cluster | a migration, out of scope |
| Tenant deleted | the namespace and the key Secret go at once; everything under the key is unreadable, with no grace period. A key in the tenant's KMS is not touched |

## User-facing changes

- `Tenant` values gain `encryption.mode`, `encryption.state` and `encryption.keyGeneration`, set by the owner of the `Tenant`.
- Tenants read `VolumeKey` `default` in their namespace.
- No application API changes. Tenants opt in by picking a tenant-key class; the console marks those classes by their label.
- Tenant guide: the two modes, that lock and destroy of a platform key are requested from the provider, the grace period, the explicit new key after destroy, tenant deletion as an immediate crypto-shred, the etcd retention rule, the event TTL.
- Operator guide: locked keys block live migration during drains; a disk from a golden image costs its full size on every replica, and `fstrim` in the guest gives space back.

| Component | Change |
|---|---|
| tenant chart | the `encryption` values and their namespace labels |
| linstor package | the key controller, the `VolumeKey` CRD, the tenant-view ClusterRole; the lock check in the node plugin (backend proposal) |
| cozystack-api, cozystack-controller | no change |

## Upgrade and rollback compatibility

- Additive: nothing happens until a tenant-key class exists and a tenant uses it.
- The earlier draft's `encryptionkeys` API and its moved `default.disabled-encryption-key` Secrets are not shipped; test Secrets made with them are recreated.
- Rolling back the key controller leaves Secrets in place and volumes keep opening; lock still works through the label; new keys are not created and a pending destroy does not complete.

## Security

- Platform mode: the platform generates and stores the key. Platform administrators, anyone with etcd access and anyone with an etcd backup can read it while it exists. Destroy is final once the etcd backup retention period has passed, and the operator guide requires that period to be documented.
- The key controller can create and delete the key Secret and cannot read it. Lock and destroy need no read of the key anywhere.
- External mode with a raw key: the same exposure in etcd, and nothing in Cozystack reads it.
- External mode with a KMS source: the platform can unwrap while the tenant grants access. Revocation stops it from fetching the key again but does not help against a KEK already taken; the backend proposal lists this and how to narrow the token.
- Only the owner of the `Tenant`, the parent tenant or the provider, can change `encryption`, because the `Tenant` lives in the parent's namespace. In the platform mode a tenant cannot lock or destroy its own key; those are the provider's decisions on the tenant's request. A tenant that needs the control itself uses the external mode with its own KMS.
- `VolumeKey` carries no key material, only IDs, counts and conditions, so tenant-view access to it is safe.
- The grace period guards against a mistaken destroy; it also means a destroy is not immediate. A provider that needs an immediate shred deletes the tenant or uses a KMS key.

## Failure and edge cases

| Case | Behaviour |
|---|---|
| Key controller down when the first PVC appears | the pod waits until the Secret is written |
| Two PVCs at once in a namespace without a key | the Secret is created once; the loser gets `AlreadyExists` |
| `Locked` or `Destroyed` during a drain | live-migration targets cannot stage; the drain blocks on those VMs |
| The label lags behind the values | lock takes effect when Flux reconciles the tenant chart; open volumes are not affected either way |
| Destroy due with volumes open | the controller waits; `VolumesOpen` |
| `Active` set during the grace period | the deletion time is dropped; nothing was moved, so volumes open again at once |
| `Active` set after `KeyDestroyed` | no new key; pods wait; `KeyDestroyed` until `keyGeneration` is raised |
| `mode: external` with no Secret | nothing is created; pods wait with a kubelet event |
| A Secret at that name in the platform mode, not written by the controller | the create fails with `AlreadyExists` and the controller uses it as is, without reading it; the operator guide says not to do this and to use the external mode |
| External KMS token revoked | stage fails with `KmsAccessDenied`; `VolumeKey` shows it |

## Testing

- Unit, key controller: Secret creation on the first PVC and only once; no `get` on Secrets in its RBAC; destroy with the grace period, cancel, and the wait for open volumes; no new key after destroy without a higher generation; every condition reason; nothing written in `external` mode.
- helm-unittest: the tenant chart projects the labels; the linstor package ships the controller, the CRD and the aggregated ClusterRole.
- Contract: the labels and the Secret the controller writes match the backend's fixtures in this side's CI.
- E2E: a tenant gets a key on its first tenant-key PVC and reads its `VolumeKey`; lock blocks a new pod and unlock lets it start; destroy cancelled within the grace period; destroy makes a restore unreadable; `Active` after destroy gives no key until the generation is raised; tenant deletion removes the key; an operator-written KMS-source Secret opens volumes, and a revoked token shows as `KmsAccessDenied`.

## Rollout

1. The tenant chart labels; the key controller with `VolumeKey` in the linstor package; the lock check on in the node plugin.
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
| A passphrase the tenant sets, stored by the platform | the platform stores what the tenant typed, so the tenant gains nothing it can rely on |
| A per-tenant KMS as the only mode | every tenant would need a KMS; the platform mode covers tenants that only need separation and crypto-shred |
| Introducing `encryption.keyRef` now | its shape would be fixed before #82 decides how references look |
