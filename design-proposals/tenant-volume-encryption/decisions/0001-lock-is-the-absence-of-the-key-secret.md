# 0001. Lock is the absence of the key Secret, and the driver does not know about it

- **Number:** `0001`
- **Date:** `2026-12-22`
- **Status:** Accepted
- **Deciders:** `@kvaps`
- **Proposal:** [`../README.md`](../README.md)
- **Decided in:** `cozystack/community#164`
- **Implemented in:** `not yet`

## Context

The merged proposal locked a key with a namespace label, `namespace.cozystack.io/encryption-state`. The tenant chart projected it from the `Tenant` values, and the node plugin checked it on stage behind an optional flag, refusing with `KeyLocked` or `KeyDestroyed`. This came from @myasnikovdaniil's review ([#155, point 5](https://github.com/cozystack/community/pull/155#pullrequestreview-6410630048)): moving the Secret aside to lock it means reading it, and with the label the key writer only needed `create` and `delete`.

Review of the companion proposal showed what the label cost. @mattia-eleuteri asked what a missing label means ([#164](https://github.com/cozystack/community/pull/164#issuecomment-7906718728)). It had to mean `Active` until the key controller had seen the namespace and refuse after that, so the node plugin needed a marker in the Secret to tell the two apart. The tenant chart renders no namespace for `tenant-root`, so the label never reached it. And the driver, meant to go upstream, carried a Cozystack lock state and its rules.

## Decision

Lock is the key Secret being absent. The driver has no lock flag, no `get` on namespaces and no lock reasons; it opens a volume when kubelet hands it a key, and kubelet fails the mount with "secret not found" when there is none. Whoever writes the key withholds it to lock: in Cozystack the key controller moves `default.encryption-key` to `default.disabled-encryption-key` and back, and reports the reason in its own status object.

## Why not the alternatives

- The namespace label check, as merged. It kept the key writer from reading the key and gave a clear stage error. It lost on the missing-label rules, on `tenant-root`, and on putting platform state into the driver ([#164 review](https://github.com/cozystack/community/pull/164#issuecomment-7906718728), [#155 approval, point 1](https://github.com/cozystack/community/pull/155#pullrequestreview-6436468577)). The trade-off was a judgement call made by @kvaps, not a hard constraint.

## Consequences

- The key controller can read the key, since moving a Secret means copying it. It generates the key anyway, so no new reader appears.
- A locked volume shows "secret not found" on the pod instead of a driver reason; the reason lives in the companion proposal's `VolumeEncryptionKey`.
- `tenant-root` is handled like any other tenant, through a ConfigMap the tenant chart renders in every tenant namespace.
- The driver is simpler and closer to upstream: one less flag, one less RBAC rule, two fewer reasons.

## Revisit if

Kubernetes gains a way to rename or hide a Secret without reading it, or a CSI driver gets a standard hook to refuse stage on platform state.
