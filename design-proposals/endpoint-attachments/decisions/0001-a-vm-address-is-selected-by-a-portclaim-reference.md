# 0001. An attachment selects one address of a VM by referencing its PortClaim, not by network and address fields

- **Number:** `0001`
- **Date:** `2026-12-22`
- **Status:** Accepted
- **Deciders:** `@lllamnyp`
- **Proposal:** [`../README.md`](../README.md)
- **Decided in:** [`cozystack/community#180`](https://github.com/cozystack/community/pull/180)
- **Implemented in:** [`cozystack/cozystack#5818`](https://github.com/cozystack/cozystack/pull/5818), not yet merged

## Context

The proposal attaches a public address to a VM in a cozyplane VPC through the VM's Service: the controller reads the launcher pod's `sdn.cozystack.io/vpc-ip` annotation and binds a `FloatingIP` to that address. The annotation carries the first address of the pod's primary interface. cozyplane v0.1.7 lets a VM have further interfaces and further addresses on one interface, and the Service path cannot say which of them a public address goes to.

The first shape proposed for this added `spec.endpoint.network` and `spec.endpoint.address` to the attachment ([cozystack/cozystack#5533](https://github.com/cozystack/cozystack/pull/5533), [cozystack/cozystack#5750](https://github.com/cozystack/cozystack/pull/5750), and the EndpointAttachment section of [cozystack/community#149](https://github.com/cozystack/community/pull/149)): the tenant names one of the VM's networks and optionally one of its addresses, and the controller finds the matching claim through labels the VM chart puts on it.

## Decision

`spec.endpoint` gains a second member, `portClaimRef`, naming a cozyplane `PortClaim` in the attachment's namespace. Exactly one of `serviceName` and `portClaimRef` is set. The controller takes the VPC and the address from the claim and binds a `FloatingIP` to it; the claim must carry the lineage labels of `applicationRef`, which the VM chart sets. On a networking variant that does not serve `PortClaim` such an attachment reports `EndpointNotFound`, and `serviceName` keeps working everywhere.

## Why not the alternatives

- **`endpoint.network` and `endpoint.address`.** An attachment serves every application kind, and these fields mean something for a VM only. They also make the controller reconstruct, from one chart's labelling scheme, an object that already has a name the tenant can give. A PortClaim reference adds no VM vocabulary to the attachment, and a new way of giving a VM an address needs no new attachment field as long as it yields a claim.
- **Keeping the attachment free of cozyplane kinds.** `EndpointAttachment` lives in `local.sdn.cozystack.io` beside the address resources and already owns a cozyplane `FloatingIP` on the VPC path. Referencing a second cozyplane kind, read only where the cluster serves it, adds no dependency the path did not have.
- **A cozyplane `FloatingIP` that targets a PortClaim itself.** It would move the address lookup into cozyplane and is the cleaner end state, but it needs a cozyplane API change first. The attachment's field does not change if cozyplane gains it later.

## Consequences

- A VM's addresses are attached one claim at a time, so several attachments on one VM each bind a different address without contending.
- Once a VM has started for the first time, the binding no longer waits for a launcher pod: cozyplane pins a claim's address at its first bind, and the claim holds it without a pod from then on.
- A claim the VM chart did not label cannot be attached. Charts that render PortClaims for secondary interfaces or further addresses must set the lineage labels on them.
- The lineage-label check is a consistency check. Where tenants may write PortClaims they may also label them, so what a tenant may attach is bounded by what the tenant may claim.
- A public address on a secondary interface still needs cozyplane to route that interface to the internet and the guest to route replies out of it. The attachment does not arrange either.
