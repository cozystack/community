# 0024. A class budget is a reservation inside its tenant's total

- **Number:** `0024`
- **Date:** `2026-12-08`
- **Status:** Accepted
- **Deciders:** `@lexfrei`
- **Proposal:** [`../README.md`](../README.md)
- **Decided in:** [`cozystack/community#161`](https://github.com/cozystack/community/pull/161)
- **Implemented in:** [`cozystack/cozystack#5008`](https://github.com/cozystack/cozystack/pull/5008)

## Context

Section 5 declares a tenant's GPU budget per class and over every class, and says that a write also reserves its units under the key without a class prefix. It does not say how a tenant's class budgets relate to its own total. Two readings fit the text. A class budget can be a separate cap next to the total, or a share set aside inside the total. They differ when the class budgets add up to more than the total: as caps that is a valid declaration, as reservations it is not.

The check in [cozystack/cozystack#5008](https://github.com/cozystack/cozystack/pull/5008) implements the second reading. A class budget is a fixed reservation inside the same tenant's total and inside each ancestor's budgets. A tenant that sets a first total below its own class budgets is refused, while lowering an existing total below them is accepted. The gap showed up when a test fixture for that stack was written with the first reading in mind.

## Decision

A class budget is a guaranteed reservation inside its tenant's total, and units of a class without a budget of its own come from what the total has left after the reservations. A write that sets a first total below the tenant's own class budgets, or adds or raises a class budget so that they exceed the total after the write, is refused. Any other write is not refused for that excess, including one that lowers an existing total below them. A sub-tenant's budgets are reservations inside each ancestor's budgets, as section 5 already says for the pool. This settles what section 5 means by a budget "per class" and "over every class", and by a write that "also reserves the sum under the key without a class prefix".

## Why not the alternatives

- **Class budgets as caps beside the total.** A class budget would promise nothing. With a total of 2 and two class budgets of 2, the first class can run dry because the second one used the total. A reservation is what makes a class budget useful to a tenant that must be able to get a given model.
- **Leave it to the implementation.** Hosters and tenants size budgets from the proposal, and the two readings refuse different declarations, so the text has to say which one holds.

## Consequences

- A Tenant write that sets a first total below its own class budgets, or adds or raises a class budget so that they exceed the total after the write, is refused, naming the total, its limit and what the class budgets reserve. Any other write is not refused for that excess, and one that lowers an existing total below them leaves the pool over its total.
- A class budget takes its share of the total even while no VM uses the class, so a tenant sizes class budgets to what it must be able to get, not to what it might use.
- GPU budget keys are new with this proposal, so no stored declaration changes meaning.

## Revisit if

Tenants need a per-class cap that reserves nothing. That would be a key of its own, not a new meaning for this one.
