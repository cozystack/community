# Tenant encryption keys

- **Title:** `Tenant encryption keys: a per-tenant key the platform creates and the tenant controls, or the tenant's own KMS`
- **Author(s):** `@kvaps`

<!-- Proposal status and dates come from the PR and Git history.
     See README.md#proposal-status-and-dates in the parent directory. -->

## Overview

A tenant gets its own volume encryption key the first time it uses a tenant-key StorageClass, with nothing to type. The key is set to `Locked` or `Destroyed` with one field in the `Tenant` values, and destroy has a 7-day grace period. The `Tenant` status shows the key's state as conditions with stable reasons. A tenant that wants the key outside the platform brings its own key Secret instead, today through the operator and later through [tenant-supplied secrets by reference](https://github.com/cozystack/community/pull/82). No new API kinds are added.

## Scope and related proposals

- [Per-volume encryption with namespace-scoped keys](../tenant-volume-encryption/README.md) is the backend: the driver, the key Secret format with its local and KMS sources, copies, backups.
- [Tenant-supplied secrets by reference](https://github.com/cozystack/community/pull/82) is how a tenant will bring its own key Secret; see Compatibility with #82.
- [User secrets API](../user-secrets-api/README.md) owns platform-generated credentials and has no write path for tenant secrets. The platform key here is written by a controller, not taken from the tenant through an API.
- Out of scope: keys the platform never stores in any form, several keys per tenant.

## Decisions

None yet. Decision records go to `./decisions/` as implementation proceeds.

## Context

- The backend opens a tenant-key volume only when kubelet can read `default.encryption-key` in the PVC's namespace. Whoever writes that Secret owns the key's lifecycle.
- Tenants write `apps.cozystack.io/*` only and cannot read or write Secrets. Tenant settings live in `Tenant` values, which sit in the parent's namespace.
- An earlier draft added a write-only `encryptionkeys` API that took a passphrase from the tenant. Review rejected it (Alternatives).

### The problem

- A tenant needs encrypted volumes with a key of its own: separate from other tenants, and destroyable.
- Some tenants need that key outside the platform, revocable on their side and audited by them.

## Goals

- A tenant gets a key without typing anything, on its first tenant-key volume.
- Lock, unlock and destroy through one field in `Tenant` values, with a grace period on destroy.
- Key state visible as conditions that integrators can build on.
- A tenant can bring its own key Secret, and the platform never touches it.
- No new API kinds, and no cryptography in Cozystack beyond generating random bytes.

### Non-goals

- A passphrase layer: a passphrase that wraps a platform-generated key adds nothing a tenant can rely on.
- Moving between modes in place; a volume moves to another key by a CDI copy.

## Design

### How it works

**1. The operator creates a tenant-key class.** The full class is in the backend proposal; Cozystack finds tenant-key classes by their label.

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: replicated-tenant-key
  labels:
    encryption.cozystack.io/mode: tenant-key
```

**2. The tenant gets a key.** `platform` is the default mode. On the first PVC in a tenant-key class in a namespace without a key, cozystack-controller generates 32 random bytes and a `kek-id` and writes the Secret. The pod waits in `ContainerCreating` until then.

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

**4. Lock.** The owner sets `state: Locked`. The controller moves the Secret to `default.disabled-encryption-key`, so kubelet no longer finds it. Open volumes stay open until their pod stops; nothing opens again. `state: Active` moves it back.

```yaml
spec:
  encryption:
    state: Locked                 # condition reason KeyLocked
```

**5. Destroy.** The owner sets `state: Destroyed`. It acts as a lock at once: the Secret moves to `default.disabled-encryption-key`, stamped with `encryption.cozystack.io/deletion-at` 7 days ahead. Setting `Active` within that time cancels the destroy. After it, the controller deletes the Secret, but never while volumes under the key are open; it waits and reports `VolumesOpen`. Deleting earlier would report a destroy that has not happened, since open volumes still read data. Once deleted, every volume, snapshot and ciphertext backup under the key is unreadable, final when the etcd backup retention period has passed.

```yaml
spec:
  encryption:
    state: Destroyed              # DestroyPending for 7 days, then deleted
```

There is no rotation in the platform mode. A tenant that wants a new key copies its volumes into new ones under it.

### Who sets the state

The `Tenant` object lives in its parent's namespace, so its owner, the parent tenant or the provider, sets `encryption.state`. A tenant cannot lock or destroy its own platform key, and that is intended: lock and destroy are the provider's decisions, made on the tenant's request. A provider that exposes them to end users does it through its own layer that edits the `Tenant`. A tenant that wants control on its own side uses the external mode with its own KMS.

### Status and conditions

cozystack-controller reports in the `Tenant` status the mode, the `kek-id`, counts of volumes, open volumes, snapshots and ciphertext backups under the key, and one condition, `EncryptionKey`. Its reasons are stable, so integrators build on them instead of API refusal reasons:

| Reason | Status | Meaning |
|---|---|---|
| `KeyActive` | True | the platform key is in place |
| `External` | True | the Secret was written by someone else; the controller never touches it |
| `KeyLocked` | False | `state: Locked`; the Secret is moved aside |
| `DestroyPending` | False | `state: Destroyed` within the grace period; the message carries the deletion time |
| `VolumesOpen` | False | the grace period is over and the controller waits for open volumes to close |
| `KeyDestroyed` | False | the Secret is deleted |
| `KeyMissing` | False | no key yet: no tenant-key volume so far, or the external mode without a Secret |

`KeyActive`, `KeyDestroyed` and `KeyMissing` are added beyond the four named in review because a condition needs a reason in every state.

The backend records an Event on the PVC on every open and close, with the node and the `kek-id`. Events expire after the API server's event TTL, one hour by default, so a durable trail needs an event exporter.

### External mode

`mode: external` means someone other than the controller writes `default.encryption-key`, and the controller never touches it: it generates nothing, moves nothing, deletes nothing and does not read the data. It shows the Secret as `External`, and lock and destroy happen at the source.

Today, before #82, only the operator, or a provider's own layer, can put that Secret in place. Either backend source works. A KMS-source Secret written by the operator already gives the tenant a key that lives in its own OpenBao or Vault: the tenant locks by revoking the token, destroys by destroying the transit key, and sees every unwrap in its audit log.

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
    deletionPolicy: Delete            # required, or lock does not work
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
- A raw key sits in etcd while unlocked, like the platform key. Only the KMS source keeps it out.
- `deletionPolicy: Delete` is required for lock to work: with #82's default the Secret keeps the last value after the tenant removes it from the store.

### Compatibility with #82

When #82 lands, only an optional `encryption.keyRef` is added, shaped like #82's references, from which the tenant chart renders the `ExternalSecret` above. The mode, the state, the Secret name and its format do not change, and `default.encryption-key` joins #82's reserved Secret names. `keyRef` is deliberately not introduced now, so its shape follows #82 instead of fixing it in advance.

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

- `Tenant` values gain `encryption.mode` (`platform` or `external`) and `encryption.state`, set by the owner of the `Tenant`.
- The `Tenant` status gains the `EncryptionKey` condition and the counts.
- No application API changes. Tenants opt in by picking a tenant-key class; the console marks those classes by their label.
- Tenant guide: the two modes, that lock and destroy of a platform key are requested from the provider, the grace period, tenant deletion as an immediate crypto-shred, the etcd retention rule, the event TTL.
- Operator guide: locked keys block live migration during drains; a disk from a golden image costs its full size on every replica, and `fstrim` in the guest gives space back.

| Component | Change |
|---|---|
| cozystack-controller | creates, moves and deletes the platform key Secret; the grace period; the condition and counts; leaves other key Secrets alone |
| tenant chart | the `encryption` values |
| cozystack-api | no change |

## Upgrade and rollback compatibility

- Additive: nothing happens until a tenant-key class exists and a tenant uses it.
- The earlier draft's `encryptionkeys` API is not shipped; test Secrets made with it are recreated.
- Rolling back cozystack-controller leaves Secrets in place and volumes keep opening; new keys are not created and `state` changes are not applied, including a pending destroy.

## Security

- Platform mode: the platform generates and stores the key. Platform administrators, anyone with etcd access and anyone with an etcd backup can read it while it exists. Destroy is final once the etcd backup retention period has passed, and the operator guide requires that period to be documented.
- External mode with a raw key: the same exposure in etcd, and the controller does not read it.
- External mode with a KMS source: the platform can unwrap while the tenant grants access, but the tenant can revoke at any time, sees every use, and nothing at rest decrypts data after revocation. The backend proposal recommends how to narrow the token.
- Only the owner of the `Tenant`, the parent tenant or the provider, can change `encryption`, because the `Tenant` lives in the parent's namespace. A tenant cannot lock or destroy its own platform key; those are the provider's decisions on the tenant's request. A tenant that needs the control itself uses the external mode with its own KMS.
- The grace period guards against a mistaken destroy; it also means a destroy is not immediate. A provider that needs an immediate shred deletes the tenant or uses a KMS key.

## Failure and edge cases

| Case | Behaviour |
|---|---|
| cozystack-controller down when the first PVC appears | the pod waits until the Secret is written |
| Two PVCs at once in a namespace without a key | the Secret is created once (create, not update; the loser re-reads) |
| `Locked` or `DestroyPending` during a drain | live-migration targets cannot stage; the drain blocks on those VMs |
| Destroy due with volumes open | the controller waits; condition `VolumesOpen` |
| `Active` set during the grace period | the Secret moves back and the deletion time is dropped |
| `mode: external` with no Secret | nothing is generated; pods wait with a kubelet event; `KeyMissing` |
| A Secret at that name not written by the controller | left alone and shown as `External`, in either mode |
| External Secret with a revoked KMS token | stage fails with `KmsAccessDenied` from the backend |

## Testing

- Unit: Secret creation on the first PVC and only once; lock and unlock; destroy with the grace period, cancel, and the wait for open volumes; every condition reason; nothing written in `external` mode; a foreign Secret never read, moved or deleted.
- E2E: a tenant gets a key on its first tenant-key PVC; lock blocks a new pod and unlock lets it start; destroy cancelled within the grace period; destroy makes a restore unreadable; a namespace backup holds no key Secret; tenant deletion removes the key; an operator-written KMS-source Secret shows as `External` and opens volumes.

## Rollout

1. Platform mode, the grace period and the condition in cozystack-controller; the `Tenant` values.
2. External mode, which needs nothing beyond leaving the Secret alone.
3. Tenant and operator guides.
4. After #82: `encryption.keyRef`.

## Open questions

1. Platform restore without an etcd backup, for example a new cluster restored from Velero only. The key Secret is not in Velero backups, so platform keys are gone. Is that an accepted limit, or does someone hold an export, the operator or the tenant? If the tenant, it becomes part of platform DR, and that boundary has to be written down.
2. Whether the console shows the key state and counts beyond the `Tenant` status.

## Alternatives considered

| Option | Why not |
|---|---|
| A write-only `core.cozystack.io` API, `encryptionkeys` with `set`, `lock`, `unlock`, a passphrase wrapping a platform-generated KEK (the earlier draft) | the tenant's bytes never touch the data, so the passphrase only adds steps. #74 leaves tenant-supplied secrets to #82, and #82 rejects a write-only aggregated API. It adds API kinds and frozen reasons for one feature and puts Argon2id, AES-GCM and HKDF into cozystack-api. `lock` and `unlock` only move a Secret, which a controller does from a field. A Secret from #82 would stay outside its lock and destroy |
| A passphrase the tenant sets, stored by the platform | the platform stores what the tenant typed, so the tenant gains nothing it can rely on |
| A per-tenant KMS as the only mode | every tenant would need a KMS; the platform mode covers tenants that only need separation and crypto-shred |
| Lock and destroy through annotations on the Secret | tenants cannot write Secrets |
| A separate field for the destroy time or a confirmation | one `state` value with a fixed grace period covers mistakes without a second field |
| Introducing `encryption.keyRef` now | its shape would be fixed before #82 decides how references look |
