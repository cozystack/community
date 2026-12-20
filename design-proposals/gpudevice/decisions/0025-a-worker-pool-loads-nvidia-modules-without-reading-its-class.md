# 0025. A worker pool with a class entry loads the NVIDIA kernel modules and does not read the class

- **Number:** `0025`
- **Date:** `2026-12-16`
- **Status:** Accepted; partly superseded by [`0027`](./0027-a-gpuclaim-holds-a-count-of-a-class-not-a-place-on-a-node.md) (in step 2, drained workers that wait for a class of that name to exist again)
- **Deciders:** `@lexfrei`
- **Proposal:** [`../README.md`](../README.md)
- **Decided in:** [`cozystack/community#162`](https://github.com/cozystack/community/pull/162)
- **Implemented in:** [`cozystack/cozystack#5030`](https://github.com/cozystack/cozystack/pull/5030)

## Context

A Talos system extension shipped a kernel module but did not load it, so the `kubernetes-nodes` chart listed the modules its Talos workers load. It loaded the NVIDIA set for a pool with an `nvidia.com/` name entry and nothing for other pools, unless the pool listed its own `kernelModules`. For a class entry the implementation looked the class up at render to read its `vendor`, and failed when the class was gone. A pool was rendered again whenever its chart or the platform values changed, for example on a platform upgrade, so deleting a class failed every pool that named it at the next such change, with no write from the tenant. The proposal refused a class that did not exist or was being deleted only when a VMI was admitted, not when a VM or pool was written. Cozystack served GPUs of one vendor, NVIDIA: the host layer, its labeler and its device plugin were NVIDIA-specific. @kvaps pointed out in [review](https://github.com/cozystack/community/pull/162#pullrequestreview-6353418415) that the chart needed the vendor for one thing, whether to load the NVIDIA modules, and that with NVIDIA the only vendor a pool with a class entry could just load them, the same way it did for `nvidia.com/` names.

## Decision

The `kubernetes-nodes` chart loads the NVIDIA kernel modules on the Talos workers of every pool that takes GPUs of a class, through a class entry today, as it does for a pool with an `nvidia.com/` name entry, and reads no `GPUClass`, so a deleted class cannot break the render and nothing about the class is stored in the release. `vendor` stays a field of `GPUClass`, where it describes the offer to the tenant and to billing. The Cozystack API refuses a VM or pool write that adds or raises an entry of a class that does not exist or is being deleted, counting a pool's GPUs as `count` times `maxReplicas`, and lets an entry the write leaves alone or lowers pass; the check reads the class when the write is made, not at render. A class of a second vendor is not supported on a worker pool until kernel modules are chosen by vendor, which belongs to the worker's OS settings ([cozystack/community#148](https://github.com/cozystack/community/pull/148)).

## Why not the alternatives

- **Store the vendor of each class a pool names in the pool's release values at every write, and have the chart read it from there** ([review of #162](https://github.com/cozystack/community/pull/162#pullrequestreview-6353418415)). It kept the render working after a class was deleted, and it held a rollout of a pool whose class was missing or being deleted at `maxUnavailable: 0`, so the rollout stalled on its surge machine instead of draining a worker. It needed a reserved values key that users could neither set nor read, a lookup for releases written before the key existed, a refusal of writes of a pool whose class was gone without a stored vendor, and, for the rollout hold, a class lookup at render, which this record rules out; all of that answered a question that has one answer while NVIDIA is the only vendor. This record accepts the drain instead ([Consequences](#consequences)). This lost on cost, not on a hard fact: with a second vendor the modules have to follow the vendor again, and they are then chosen in the worker's OS settings, not from a copy in the release.

## Consequences

- A pool that takes GPUs of a class gets the NVIDIA modules whatever the class's `vendor` says. Nothing refuses a class of another vendor on a pool today, and such a pool would get the NVIDIA modules unless it lists its own `kernelModules`, which replace the chart's choice.
- A pool whose class was deleted keeps rendering, and its running workers keep running. Its new and replacement workers are refused at VMI admission, which resolves the class, so a rollout of such a pool, which a platform upgrade that changes the worker template can start with no write from the tenant, drains up to the pool's `maxUnavailable` workers, 1 by default for a GPU pool, and they are not replaced until a class of that name exists again. Scaling the pool down passes.
- [0009](./0009-gpuclass-mode-is-immutable-and-a-pool-names-its-class.md) is partly superseded. The chart no longer takes the mode from the class a pool names, and the worker template carries only the class entry, that is the class's name and a count, so nothing in it follows from what the class says. Two of 0009's consequences no longer hold: a pool's worker template does not follow from the mode of the class it names, and a pool has no worker image of its class to keep until it renders again. Admission on `KubernetesNodes` still takes the mode from the class and refuses a vGPU class on a Talos pool. 0009's conclusion that a hoster does not reuse a deleted class's name in the other mode stays, for another reason: a pool's new and replacement workers resolve the class by name at VMI admission, while a vGPU class on a Talos pool is refused only when the pool is written, so a reused name reaches the pool's next worker with no write. Section 3 of the proposal already asks the hoster not to reuse a deleted class's name for another offer; nothing in the platform enforces it.

## Revisit if

A second vendor ships.
