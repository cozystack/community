# 0022. GPU budget writes are ordered by the pool lock of the reservation gate, not by a lock of their own

- **Number:** `0022`
- **Date:** `2026-12-08`
- **Status:** Accepted
- **Deciders:** `@lexfrei`
- **Proposal:** [`../README.md`](../README.md)
- **Decided in:** [`cozystack/community#158`](https://github.com/cozystack/community/pull/158)
- **Implemented in:** not yet

## Context

GPU budgets are reservations, not resources a pod requests, so no `ResourceQuota` enforces them at run time (section 5). Until #48's gate counts GPU keys, the interim check is the only thing that refuses a write over a GPU key, and it is a read-check-write without a transaction. Two writes into one pool at the same moment can both pass, and the excess stays, since nothing evicts it. Section 5 already says so.

The tenant quota gate of [#48](https://github.com/cozystack/community/pull/48), implemented in [cozystack/cozystack#5397](https://github.com/cozystack/cozystack/pull/5397), serialises the writes into one tenant pool and reads the pool from the API server under its lock. When this was written, #5397 was open and its gate was off by default. Its serialisation is per API server process, so two writes on two replicas at the same instant can still both pass. A single replica, or a cross-replica lock such as a per-pool `Lease`, was left there as a maintainer decision, and a shared `Lease` for the gate was offered in that thread.

The declaration check after [cozystack/cozystack#5621](https://github.com/cozystack/cozystack/pull/5621) reads a pool's usage from `ResourceQuota`, which holds no GPU keys. As section 5 describes, the interim check therefore also runs on Tenant writes and supplies the pool's class entries as the usage of its GPU keys.

## Decision

GPU budget writes take the same per-pool lock as the reservation gate of #48 and are checked under it on a fresh read of the pool. That covers application writes with class entries and Tenant writes that declare a GPU key alike. There is no lock of their own. The interim check does not take that lock, so until the gate counts GPU keys, GPU budget writes stay unordered, as section 5 states. The implementation carries a skipped test of two concurrent creates under one budget. It drives the API write itself, not the interim check, so it outlives that check and is enabled once the gate counts GPU keys. The interim check, on application and Tenant writes alike, stands aside only while the gate counts GPU keys, not as soon as the gate is switched on, since GPU budgets would otherwise go unchecked in between; this replaces what [0014](./0014-step-1-names-a-class-and-holds-nothing.md) said about when it stands aside. It goes in the release where the gate is on by default and counts GPU keys.

## Why not the alternatives

- **A lock only for GPU budget writes.** One tenant tree would have two locks that fail in different ways, and the GPU lock would still have to follow whatever the gate decides for replicas. The gate's lock is already where a pool's writes meet, and the [offer in #5397](https://github.com/cozystack/cozystack/pull/5397#issuecomment-7498280841) is to give the gate one cross-replica lock rather than build a second.
- **Leave the race.** A pod quota has the `ResourceQuota` behind it at run time; a GPU budget has nothing, so an overshoot admitted once stays ([section 5](../README.md#5-budgets)).
- **One API server replica.** It orders writes only with a rollout that never runs two replicas, as the [#5397 description](https://github.com/cozystack/cozystack/pull/5397) notes, and it is a deployment choice for every tenant write, not a GPU one.

## Consequences

- Concurrent writes can take a GPU budget over its limit until GPU writes take the gate's lock, and across replicas until the gate's own cross-replica question is settled. A shared `Lease` for the gate is [offered in #5397](https://github.com/cozystack/cozystack/pull/5397#issuecomment-7498280841).
- A growing GPU write pays what the gate pays: a few uncached lists under the lock. Shrinking and no-op edits take no lock.
- GPU budgets follow whatever the gate decides for replicas, with no second mechanism to keep in step.

## Revisit if

The gate of #48 is dropped, or is not going to be on by default, so GPU budget writes would never come under its lock. GPU budgets would then need ordering of their own.
