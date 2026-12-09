# 0025. A worker pool keeps its class's vendor from its last write

- **Number:** `0025`
- **Date:** `2026-12-09`
- **Status:** Accepted
- **Deciders:** `@lexfrei`
- **Proposal:** [`../README.md`](../README.md)
- **Decided in:** [`cozystack/community#162`](https://github.com/cozystack/community/pull/162)
- **Implemented in:** [`cozystack/cozystack#5030`](https://github.com/cozystack/cozystack/pull/5030)

## Context

The `kubernetes-nodes` chart needs a class's vendor to pick the kernel modules of its Talos workers. It read the vendor from the live `GPUClass` at every render and failed when the class was gone. A pool is rendered again whenever its chart or the platform values change, for example on a platform upgrade, so deleting a class failed every pool that named it at the next such change, with no write from the tenant. The Cozystack API refused every write of such a pool for the same reason, so the tenant could not even scale it down.

A VM does not have this problem. Its chart renders the class name only, and the VMI webhook reads the class when the VM starts (section 4).

## Decision

When it admits a `KubernetesNodes` write, the Cozystack API stores the vendor of each class the pool names in the release values, under a reserved key that a user can neither set nor read. The chart takes the vendor from there. It reads the live class only for a release written before the key existed. A pool whose class was deleted keeps rendering.

A pool write is checked the way a VM write is: it is refused when it names a class that does not exist or is being deleted and adds that class or raises its GPUs, which for a pool is `count` times `maxReplicas`. A write that leaves such an entry as it is, or lowers it, passes; when the class no longer exists, only as long as the stored release has its vendor.

## Why not the alternatives

- **Refuse every write of a pool whose class is missing.** That kept the API and the chart consistent, but the release still failed on the next upgrade, and the tenant could not change anything else in the pool.
- **A finalizer that keeps a class while pools name it.** It blocks the hoster from deleting a class, and step 1 has no claims to tell when a class is free.
- **Put the vendor into the tenant's values.** The tenant could then write a vendor that does not match the class, and the chart would load the wrong driver.

## Consequences

- A pool renders with the vendor its class had when the pool was last written. A class deleted and created again under the same name with another vendor reaches the pool only at its next write; [0009](./0009-gpuclass-mode-is-immutable-and-a-pool-names-its-class.md) already asks the hoster not to reuse a name that way.
- New workers of such a pool, from a rollout or a replacement, are still refused at VMI admission, since the class's resource name comes only from the class. Running workers keep running.
- While its class is missing or being deleted, the chart sets the pool's `maxUnavailable` to 0 from the pool's next render, overriding the pool's own value, so a rollout stalls on its surge machine and the old workers stay. A rollout already under way when the class is deleted keeps the pool's own value, 1 by default for a GPU pool, and can drain one worker that is not replaced until a class of that name exists again.
- Scaling a pool down works while its class is missing. Raising `maxReplicas` or a class entry's `count` is refused, naming the class; more workers within `maxReplicas` are refused at VMI admission.
- Class entries in worker pools are new with this proposal, so no released pool lacks the stored vendor. A pool written by an unreleased build gets it at its next write.

## Revisit if

The chart needs more from a class than its vendor, or the VMI webhook should start workers of a deleted class.
