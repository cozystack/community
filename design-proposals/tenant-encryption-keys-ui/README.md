# Tenant encryption keys

- **Title:** `Tenant encryption keys: a per-tenant key the platform creates and the tenant controls, or the tenant's own KMS`
- **Author(s):** `@kvaps`

<!-- Proposal status and dates come from the PR and Git history.
     See README.md#proposal-status-and-dates in the parent directory. -->

## Overview

[Per-volume encryption with namespace-scoped keys](../tenant-volume-encryption/README.md) encrypts every volume in a tenant-key StorageClass with a key from a Secret in the PVC's namespace, and does not say who writes that Secret. This proposal is the Cozystack side: how a tenant gets a key, how it locks and destroys it, and what it sees.

A tenant's `Tenant` values select one of two modes. In the platform mode, cozystack-controller generates a random key the first time a PVC in a tenant-key class appears in the tenant's namespace; there is no passphrase and nothing for the tenant to type. The owner of the `Tenant` object, the parent tenant or the provider, locks and destroys that key through fields in the `Tenant` values. In the external mode, the key Secret comes from outside, typically rendered from the tenant's own KMS through the #82 seam, and the tenant locks and destroys the key in its KMS; the controller only reports it.

No new Cozystack API kinds, subresources or frozen reasons are added.

## Scope and related proposals

- [Per-volume encryption with namespace-scoped keys](../tenant-volume-encryption/README.md) is the backend: the driver, the Secret format, the KMS key source, copies, backups.
- [Tenant-supplied secrets by reference](https://github.com/cozystack/community/pull/82) is the per-tenant seam for secrets a tenant brings. In the external mode the key Secret itself is rendered through it, so there is one path for tenant-supplied material.
- [User secrets API](../user-secrets-api/README.md) owns platform-generated credentials and has no write path for tenant secrets. This proposal keeps that boundary: the platform-generated key is written by a controller, not taken from the tenant through an API.
- Out of scope: hold-your-own-key without any stored form, several keys per tenant.

## Decisions

None yet. Decision records go to `./decisions/` as implementation proceeds.

## Context

- The backend opens a tenant-key volume only when kubelet can read `default.encryption-key` in the PVC's namespace. Whoever writes that Secret holds the key's lifecycle: creating it, withholding it (lock), deleting it (destroy).
- Tenants write `apps.cozystack.io/*` only, and no tenant role can read or write core `secrets`. Tenant settings already live in `Tenant` values, reconciled by Flux and cozystack-controller.
- An earlier draft of this design added a write-only `core.cozystack.io` API (`encryptionkeys` with `set`, `lock`, `unlock`) that took a passphrase from the tenant. Review found that the tenant's bytes never touched the data (the platform generated the KEK and stored everything), and that the API crossed the boundary #74 and #82 draw. That draft is kept below as a rejected alternative.

### The problem

- A tenant needs encrypted volumes with a key that is its own: separate from other tenants, destroyable, and with a lifecycle it controls.
- Some tenants also need the key outside the platform, revocable on their side and with their own log of every use.

## Goals

- A tenant gets a key without typing anything, the first time it uses a tenant-key class.
- The owner of the `Tenant` locks, unlocks and destroys a platform key through `Tenant` values, on the tenant's request.
- A tenant that wants control on its own side uses its own KMS, and the platform never holds the KMS key or reads the tenant's credential.
- A tenant sees the key's state and what it covers.
- No new API kinds in cozystack-api, and no cryptography beyond generating random bytes in Cozystack components.

### Non-goals

- A passphrase layer. A passphrase that only wraps a platform-generated key adds nothing a tenant can rely on.
- Migrating between modes in place; moving a volume to another key is a CDI copy.

## Design

### Platform mode

```yaml
# Tenant values
encryption:
  mode: platform      # platform | external
  state: Active       # Active | Locked | Destroyed
```

- cozystack-controller watches PVCs in tenant namespaces. On the first PVC in a tenant-key class (found by the `encryption.cozystack.io/mode: tenant-key` label) in a namespace without a key, it generates 32 random bytes and a `kek-id`, and writes `default.encryption-key` with exactly `kek-id` and `kek`, the backend's local format, labelled `velero.io/exclude-from-backup: "true"`. The pod waits in `ContainerCreating` until the Secret exists, then opens as usual.
- `state: Locked`: the controller moves the Secret to `default.disabled-encryption-key`, so kubelet no longer finds it. Open volumes stay open until their pod stops; nothing opens again. `state: Active` moves it back.
- `state: Destroyed`: the controller deletes the Secret. Every volume, snapshot and ciphertext backup under the key is unreadable from then on, final once the etcd backup retention period has passed.
- There is no rotation in the platform mode. A tenant that wants a new key copies its volumes into new ones under it.

### Who sets the state

The `Tenant` object lives in its parent's namespace, so its owner, the parent tenant or the provider, sets `encryption.state`. A tenant cannot lock or destroy its own platform key, and that is intended: lock and destroy of a platform key are the provider's decisions, made on the tenant's request. A provider that exposes them to end users does it through its own layer that edits the `Tenant`. A tenant that wants control on its own side uses the external mode with its own KMS.

### External mode with the tenant's KMS

```yaml
# Tenant values
encryption:
  mode: external      # the controller generates nothing and expects the key Secret from outside
```

- The tenant keeps a key in its own KMS (OpenBao or Vault transit, or a cloud KMS) and a credential allowed only to decrypt with it.
- The tenant encrypts the KEK with its KMS key once, with its own tooling, and keeps `kek-id` and the resulting `wrapped-kek` in its store.
- An `ExternalSecret` in the tenant's namespace, through the #82 seam, renders `default.encryption-key` itself, in the backend's KMS format, with an External Secrets Operator template. cozystack-controller does not assemble this Secret and does not read the credential; it treats the Secret like any it did not write and shows it as `External`.
- The node plugin calls the KMS on every stage and stores the wrapped KEK in a LUKS2 token in the header.
- Lock and destroy happen in the tenant's KMS: revoking the credential or disabling the key locks; destroying the key shreds at once, with no etcd retention wait.
- KMS availability is the tenant's responsibility.

```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: encryption-key
  namespace: tenant-acme
spec:
  secretStoreRef:
    kind: SecretStore
    name: tenant                      # the tenant's #82 store
  target:
    name: default.encryption-key
    template:
      metadata:
        labels:
          velero.io/exclude-from-backup: "true"
      data:                           # field names follow the backend's KMS format
        kek-id: "{{ .kekId }}"
        wrapped-kek: "{{ .wrappedKek }}"
        kms-address: https://openbao.example.org
        kms-key: tenant-acme-volumes
        kms-credential: "{{ .credential }}"
  data:
    - {secretKey: kekId, remoteRef: {key: volume-encryption, property: kek-id}}
    - {secretKey: wrappedKek, remoteRef: {key: volume-encryption, property: wrapped-kek}}
    - {secretKey: credential, remoteRef: {key: volume-encryption, property: credential}}
```

### What the tenant sees

cozystack-controller counts volumes, open volumes, snapshots and ciphertext backups under the key and reports them in the `Tenant` status with the key's mode, `kek-id` and state: `Active`, `Locked`, `Destroyed`, or `External` for a key Secret the controller did not write. An `External` key is locked and destroyed at its source, the tenant's KMS, the #82 store or the operator that wrote it; the controller never moves, deletes or reads it.

The backend records an Event on the PVC each time a volume opens or closes, with the node and the `kek-id`. Events expire after the API server's event TTL (one hour by default), so a durable trail needs an event exporter; with a KMS, the tenant's KMS audit log is the durable trail.

### Disaster recovery

A tenant's own restores already work through RestoreJob in the same namespace. Platform disaster recovery without a KMS is an etcd restore: the key Secret comes back with the etcd backup, and no export is needed. Moving a tenant into another cluster is a migration, not DR, and is out of scope for this version. Because the key lives in etcd and its backups, the tenant guide says that for an encrypted tenant the etcd backup retention period also sets when a destroy becomes final.

With a KMS, the wrapped KEK travels in the LUKS2 header, so a restore opens wherever the tenant's KMS is reachable.

### Tenant deletion

Deleting a tenant deletes its namespace and the key Secret with it, at once: every volume, snapshot and ciphertext backup under the key is unreadable from that moment, with no grace period and no confirmation beyond the tenant deletion itself. This is accepted and stated in the tenant guide. With a KMS, the key in the tenant's KMS is not touched.

## User-facing changes

- `Tenant` values gain `encryption.mode` (`platform` or `external`) and `encryption.state`, set by the owner of the `Tenant`.
- No application API changes. Tenants opt in by picking a tenant-key class; the console marks those classes by their label.
- Tenant guide: the two modes, that lock and destroy of a platform key are requested from the provider, what `Locked`, `Destroyed` and `External` mean, tenant deletion as an immediate crypto-shred, that the etcd backup retention period sets when a destroy becomes final, the event TTL, and what the platform can still read in the platform mode.
- Operator guide: locked keys block live migration during drains; a tenant-key VM disk from a golden image costs its full size on every replica, and `fstrim` in the guest gives space back.

| Component | Change |
|---|---|
| cozystack-controller | creates, moves and deletes the platform key Secret; reports any other key Secret as `External` without reading it; counts |
| tenant chart | the `encryption` values |
| cozystack-api | no change |

## Upgrade and rollback compatibility

- Additive: nothing happens until a tenant-key class exists and a tenant uses it.
- The earlier draft's `encryptionkeys` API (cozystack/cozystack#5525) is not shipped; test Secrets made with it are recreated.
- Rolling back cozystack-controller leaves Secrets in place and volumes keep opening; new keys are not created and `state` changes are not applied.

## Security

- Platform mode: the platform generates and stores the key. Platform administrators, anyone with etcd access and anyone with an etcd backup can read it while it exists. Destroy is final once the etcd backup retention period has passed, and the operator guide requires that period to be documented.
- External mode with a KMS: the platform never holds the KMS key, and no Cozystack component reads the credential; kubelet passes it to the node plugin like any node-stage Secret. The tenant can revoke it, and every use shows in the tenant's log. Root on a node can use the credential while it is valid.
- Only the owner of the `Tenant`, the parent tenant or the provider, can change `encryption`, because the `Tenant` object lives in the parent's namespace. A tenant cannot lock or destroy its own platform key; lock and destroy are the provider's decisions, made on the tenant's request. A tenant that needs that control itself uses the external mode with its own KMS. Whether `Destroyed` needs a separate confirmation is an open question.

## Failure and edge cases

- cozystack-controller down when the first PVC appears: the pod waits until the Secret is written.
- Two PVCs at once in a namespace without a key: the controller creates the Secret once (create, not update; the loser re-reads).
- `state: Locked` during a drain: live-migration targets cannot stage; the drain blocks on those VMs.
- External mode with the `ExternalSecret` not synced, the credential revoked or the KMS unreachable: stage fails with an event; nothing is formatted. The `Tenant` status shows no key, or `External`, as the Secret is there or not.
- `mode: external` with no Secret in the namespace: the controller generates nothing, and pods on tenant-key volumes wait with a kubelet event.
- A Secret at that name not written by the controller: the controller leaves it alone and the `Tenant` status shows `External`; lock and destroy happen where it came from. This is how an operator, or a tenant through #82, brings a key of its own.

## Testing

- Unit: Secret creation on the first PVC and only once, lock, unlock, destroy, no Secret created in `external` mode, a Secret not written by the controller reported as `External` and never read, moved or deleted, counts.
- E2E: a tenant gets a key on its first tenant-key PVC; lock blocks a new pod and unlock lets it start; destroy makes a restore unreadable; a namespace backup contains no key Secret; tenant deletion removes the key; in `external` mode an `ExternalSecret` template renders a key Secret the backend accepts.

## Rollout

1. Platform mode in cozystack-controller and the `Tenant` values.
2. External mode with a KMS, after the backend's KMS key source.
3. Tenant and operator guides.

## Open questions

1. Platform restore without an etcd backup, for example a new cluster restored from Velero only. The key Secret is not in Velero backups, so the keys are gone. Is that an accepted limit, or does someone hold an export, and is that the operator or the tenant? If the tenant holds it, the tenant becomes part of platform DR, and that has to be written down as a responsibility boundary.
2. Besides the `Tenant` status, whether the counts and state also show as a condition or in the console.
3. Whether `state: Destroyed` needs a confirmation or a grace period, and how values express it (a destroy-after time, a second field).
4. Who renders the tenant's `ExternalSecret` for the key. #82 gives tenants read access to `ExternalSecret` objects and no write; the tenant chart renders them. Does the tenant chart grow a template for the key, or does the provider render it?

## Alternatives considered

| Option | Why not |
|---|---|
| A write-only `core.cozystack.io` API: `encryptionkeys` with `set`, `lock`, `unlock`, a passphrase or raw key wrapping a platform-generated KEK (the earlier draft) | the tenant's bytes never touch the data: the platform generates the KEK and stores the wrapping too, so the passphrase only adds steps. #74 leaves tenant-supplied secrets to #82, and #82 rejects a write-only aggregated API as a secrets engine inside cozystack-api; this API took #74's shape without that boundary. It grows the core API with kinds, subresources and frozen reasons for one feature. `set` brings Argon2id, AES-GCM and HKDF into cozystack-api, with a wrap format that must match the driver byte for byte across two repositories. `lock`, `unlock` and delete take no value and only move or delete a Secret, which a controller can do from a field. And it makes two paths for a tenant key that do not compose: a Secret delivered through #82 would stay outside lock and destroy |
| A passphrase the tenant sets, stored by the platform | the platform stores what the tenant typed or something derived from it, so the tenant gains nothing it can rely on, and a lost passphrase changes nothing |
| A per-tenant external KMS as the only mode | every tenant would need a KMS; the platform mode covers tenants that only need separation and crypto-shred |
| Lock and destroy through annotations on the Secret | tenants cannot write Secrets |
