# 0022. GPU budget writes take the pool lock of the reservation gate and get no lock of their own

- **Number:** `0022`
- **Date:** `2026-12-08`
- **Status:** Accepted; partly superseded by [`0027`](./0027-a-gpuclaim-holds-a-count-of-a-class-not-a-place-on-a-node.md) (in step 2, class entries as what a GPU budget counts)
- **Deciders:** `@lexfrei`
- **Proposal:** [`../README.md`](../README.md)
- **Decided in:** [`cozystack/community#158`](https://github.com/cozystack/community/pull/158)
- **Implemented in:** not yet

## Context

GPU budgets are counted from declarations only, not from resources a pod requests, so no `ResourceQuota` enforces them at run time (section 5). Until #48's gate counts GPU keys, the interim check is the only thing that counts class entries against a GPU key, and it is a read-check-write without a transaction. Two writes into one pool at the same moment can both pass, and the excess stays, since nothing evicts it. Section 5 already says so.

The tenant quota gate of [#48](https://github.com/cozystack/community/pull/48), implemented in [cozystack/cozystack#5397](https://github.com/cozystack/cozystack/pull/5397), serialises the writes into one tenant pool and reads the pool from the API server under its lock. When this was written, #5397 was open and its gate was off by default. Its serialisation is per API server process, so two writes on two replicas at the same instant can still both pass. A single replica, or a cross-replica lock such as a per-pool `Lease`, was left there as a maintainer decision, and a shared `Lease` for the gate was offered in that thread.

The declaration check after [cozystack/cozystack#5621](https://github.com/cozystack/cozystack/pull/5621) reads a pool's usage from `ResourceQuota`, which holds no GPU keys. As section 5 describes, the interim check therefore also runs on Tenant writes and supplies the pool's class entries as the usage of its GPU keys.

## Decision

GPU budget writes take the same per-pool lock as the reservation gate of #48, by the gate's rule of which writes take it, and are checked under it on a fresh read of the pool. That covers application writes with class entries and Tenant writes that declare a GPU key alike. There is no lock of their own. That lock is per API server process in #5397, so it orders GPU budget writes within one replica only: across replicas they keep racing, and whether that ever closes depends on how the gate's own cross-replica question is settled. The `cozystack-api` chart runs two replicas by default, so the race stays on a default install. [cozystack/community#159](https://github.com/cozystack/community/pull/159) proposes a per-pool `Lease` for the gate to narrow it. The interim check does not take that lock, so until the gate is switched on and counts GPU keys, GPU budget writes stay unordered, as section 5 states. The implementation carries a skipped test of two concurrent creates under a budget that fits one, and expects exactly one to pass. It calls the create handler of the API server in one process, not the interim check, so it outlives that check and is enabled once the gate counts GPU keys. The interim check, on application and Tenant writes alike, stands aside only while the gate is switched on and counts GPU keys, not as soon as the gate is switched on, since GPU budgets would otherwise go unchecked in between. It is deleted in the first release in which the gate's flag is gone and the gate counts GPU keys, not in the one that turns the gate on by default: until the flag is gone the gate can be switched off, and GPU budgets would then go unchecked. Both points replace what [0014](./0014-step-1-names-a-class-and-holds-nothing.md) said about when the interim check stands aside and when it is deleted.

## Why not the alternatives

- **A lock only for GPU budget writes.** One tenant tree would have two locks that fail in different ways, and the GPU lock would still have to follow whatever the gate decides for replicas. The gate's lock is already where a pool's writes meet, and the [offer in #5397](https://github.com/cozystack/cozystack/pull/5397#issuecomment-7498280841) is to give the gate one cross-replica lock rather than build a second.
- **Leave the race.** A pod quota has the `ResourceQuota` behind it at run time; a GPU budget has nothing, so an overshoot admitted once stays ([section 5](../README.md#5-budgets), and the [#5397 thread](https://github.com/cozystack/cozystack/pull/5397#issuecomment-7498280841)).
- **One API server replica.** It orders writes only with a rollout that never runs two replicas, as the [#5397 description](https://github.com/cozystack/cozystack/pull/5397) notes, and it is a deployment choice for every tenant write, not a GPU one.

## Consequences

- Concurrent writes can take a GPU budget over its limit until GPU writes take the gate's lock, and after that still across replicas, where the gate's lock does not reach. A shared `Lease` for the gate is [offered in #5397](https://github.com/cozystack/cozystack/pull/5397#issuecomment-7498280841); by its own description it is not a fence. [cozystack/community#159](https://github.com/cozystack/community/pull/159), a draft when this was written, proposes a per-pool `Lease` for the gate, and #5397 is on hold until that proposal is accepted.
- A growing GPU write pays what the gate pays: a few uncached lists under the lock. Which writes take the lock is the gate's rule, and GPU writes follow it.
- GPU budgets follow whatever the gate decides for replicas, with no second mechanism to keep in step.

## Revisit if

The gate of #48 is dropped, so GPU budget writes would never come under its lock, or it is not going to be on by default, so they would come under it only where an operator turns it on. GPU budgets would then need ordering of their own. The same holds if the gate settles on per-process ordering with several replicas, since the cross-replica race would then stay for good.
