# 0001. Worker pools carry no OS settings; a different OS profile is a different WorkerClass

- **Number:** `0001`
- **Date:** `2026-11-29`
- **Status:** Accepted
- **Deciders:** `@lexfrei`
- **Proposal:** [`../README.md`](../README.md)
- **Decided in:** [`cozystack/community#148`](https://github.com/cozystack/community/pull/148)
- **Implemented in:** not yet ([`cozystack/cozystack#5500`](https://github.com/cozystack/cozystack/pull/5500), open)

## Context

This proposal let a Talos pool override its class with `talos.*`, `kernelModules`, `osImage` and `proxmox.templateTags`, and its approving [review](https://github.com/cozystack/community/pull/115#pullrequestreview-5798525375) preferred kernel modules and registry mirrors as OS-neutral pool fields that each bootstrap family implements. Installation defaults from [application-defaults](../../application-defaults/README.md) wrote into the same pool fields at create and were stored as pool values, indistinguishable from a tenant's choice. On the worker class stack as it stood before this decision, in earlier revisions of cozystack/cozystack#4911 that implemented this proposal, this refused Kairos pools for settings the tenant never sent, let platform values override a hoster class, and, when the installation defaults set an image or a Talos release other than the class's, made a class with a fixed image refuse every pool created through the API that did not set those fields itself.

## Decision

Worker pools carry no OS settings, OS-neutral ones included. A WorkerClass is the whole OS profile of a pool, and a tenant who needs other settings names another class; the [worker-class-os-profile](../../worker-class-os-profile/README.md) proposal specifies migration and admission.

## Why not the alternatives

- Keep tenant overrides and stamp explicit empties for class-owned fields at create ([alternatives of worker-class-os-profile](../../worker-class-os-profile/README.md#alternatives-considered)): keeps a second source of OS settings next to the class, with object-level precedence and render-time built-in defaults.
- Keep kernel modules and mirrors as OS-neutral pool fields, as `@lllamnyp` preferred in the [#115 review](https://github.com/cozystack/community/pull/115#pullrequestreview-5798525375) and as the consequence of [kubernetes-nodes-split decision 0001](../../kubernetes-nodes-split/decisions/0001-pool-labels-and-taints-are-chart-fields-for-every-os.md) for further per-pool settings implies: any mechanism that writes a pool, installation defaults first, becomes a second source of OS settings for exactly those fields.
- Record which keys installation defaults filled ([alternatives of worker-class-os-profile](../../worker-class-os-profile/README.md#alternatives-considered)): reverses the no-provenance decision of application-defaults and helps only pools created later.

## Consequences

Modules, sysctls, mirrors and image choices are published by the hoster as classes, and any tenant can name any of them, as with StorageClass. A tenant who needs one more module or a sysctl, for gVisor for example, waits for a class. The pools the migration moves get classes that carry their current settings instead of keeping those settings as overrides.

## Revisit if

Tenants need OS variation that hosters cannot reasonably publish as classes. It then returns as schema-declared class parameters, not as free pool fields.

---

<!--
Format follows Michael Nygard's architecture decision records
(https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)
and MADR (https://adr.github.io/madr/).

Once merged, the header block above is maintained (Status, Superseded by,
Implemented in must track reality) and the prose below it is frozen.
-->
