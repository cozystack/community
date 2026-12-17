# 0024. A class budget is a cap, like every other quota key

- **Number:** `0024`
- **Date:** `2026-12-15`
- **Status:** Accepted
- **Deciders:** `@kvaps`
- **Proposal:** [`../README.md`](../README.md)
- **Decided in:** [`cozystack/community#161`](https://github.com/cozystack/community/pull/161#pullrequestreview-6353285799)
- **Implemented in:** [`cozystack/cozystack#5008`](https://github.com/cozystack/cozystack/pull/5008)

## Context

Section 5 declared a tenant's GPU budget per class and over every class, and said that a write also reserved its units under the key without a class prefix. It did not say how a tenant's class budgets related to its own total. Two readings fit the text. A class budget could be a separate cap next to the total, or a share set aside inside the total. They differed when the class budgets added up to more than the total: as caps that was a valid declaration, as reservations it was not.

@kvaps pointed out in [review](https://github.com/cozystack/community/pull/161#pullrequestreview-6353285799) that a reservation conflicted with the rest of section 5, which promised that GPU keys followed the same pool rules as every other key and that the switch to #48's gate changed no verdict: a reservation tied the class key to the total key, while the gate, as [cozystack/community#159](https://github.com/cozystack/community/pull/159) (section 6) proposed it, counted each key on its own, with a pool root per key, so either the interim check would have stayed for good, or the common gate would have had to learn arithmetic that only GPU keys needed. The gate's own pool function then rooted every key at a tenant that declared any key, and #159 proposed replacing it with the pool rules of cozystack/cozystack, which rooted a key at the nearest tenant that declared that key.

## Decision

A class budget is a cap, and so is the total. A write counts its units under the key of its class and under the key without a class prefix, and it is refused when either key would go over its limit in that key's pool, by the pool rules every other key follows. A key's pool is rooted at the nearest tenant that declares that key, the writing tenant included, so the class key and the total key of one write can have different roots. Neither key sets anything aside for the other. Class budgets may add up to more than the total, and the total still caps the sum over every class. A class key that neither the tenant nor a tenant above it declares has no pool, so the class counts only against the total.

## Why not the alternatives

- **A class budget as a reservation inside the total** ([cozystack/community#161](https://github.com/cozystack/community/pull/161#pullrequestreview-6353285799)). It gives a tenant a share of a model that another class cannot use up. It also needs a check over the whole tenant tree in place of a sum per key, a state for a total lowered below the class budgets, and rules of its own that #48's gate does not have. A quota in Kubernetes is a cap and promises nothing, and a budget holds no GPU either.

## Consequences

- A class can run dry because another class used the tenant's total. The budget is the tenant's own, so that is the tenant's choice. Between sub-tenants the parent already carves the shares: for a sub-tenant's writes of a given class not to depend on its siblings, the parent gives the sub-tenant its own value of every key of such a write that an ancestor declares, the total key and the class key alike, which secures budget, not GPUs. While an ancestor still carries a raw GPU key on the class's resource name, that key also limits the sub-tenant's VMs of the class when their launcher pods are created (section 8).
- Lowering a budget below what is already declared under it is accepted, as for every other key: nothing is evicted, and no new write into its pool fits until the declared units fall under the limit.
- An ancestor whose limit is lowered below what its sub-tenants declare refuses no write into their pools: a sub-tenant enters the ancestor's pool with its declaration, not with its usage, as for any other key.
- GPU keys need nothing from #48's gate that other keys do not, so the interim check can be deleted by the rule of [0022](./0022-gpu-budget-writes-take-the-reservation-gate-pool-lock.md) that section 5 follows: in the first release in which the gate's flag is gone and the gate counts GPU keys.
- GPU budget keys are new with this proposal, so no stored declaration changes meaning.

## Revisit if

No foreseeable trigger.
