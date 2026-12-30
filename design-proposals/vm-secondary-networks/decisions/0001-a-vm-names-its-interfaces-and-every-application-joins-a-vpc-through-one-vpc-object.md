# 0001. A VM's values name its interfaces, and every application joins a VPC through one `vpc` object

- **Number:** `0001`
- **Date:** `2026-12-29`
- **Status:** Accepted; partly superseded by [`0002`](./0002-a-managed-service-names-its-route-table-in-vpc-routetable.md) (a managed service has `name` and `securityGroups` only)
- **Deciders:** `@lllamnyp`
- **Proposal:** [`../README.md`](../README.md)
- **Decided in:** [`cozystack/community#191`](https://github.com/cozystack/community/pull/191)
- **Implemented in:** [cozystack/cozystack#5989](https://github.com/cozystack/cozystack/pull/5989)

## Context

Cozystack and cozyplane called the object a VPC: the `VirtualPrivateCloud` application, the cozyplane `VPC` kind, the `sdn.cozystack.io/vpc` annotation. The `VMInstance` values this proposal fixed in [cozystack/community#149](https://github.com/cozystack/community/pull/149) called it a network: `primaryNetwork` for the pod interface, `networks` for the others, and a top-level `routeTable`. `Kubernetes` and `KubernetesNodes` used a third name, `network.name`.

Three open pull requests were copying `primaryNetwork` into managed services ([cozystack/cozystack#5783](https://github.com/cozystack/cozystack/pull/5783), [#5784](https://github.com/cozystack/cozystack/pull/5784), [#5785](https://github.com/cozystack/cozystack/pull/5785)). A managed service has one interface, so "primary" distinguished nothing there.

`primaryNetwork` existed only on `main`, since [cozystack/cozystack#5747](https://github.com/cozystack/cozystack/pull/5747). The latest release was v1.8.1. It carried `networks`, the deprecated `subnets` and the top-level `routeTable` of a VM, `network.name` of `Kubernetes` and `KubernetesNodes`, and the top-level `routeTable` of `KubernetesNodes`. Those needed a migration whatever the new names were; `primaryNetwork` could still change without one.

## Decision

A `VMInstance` has `primaryInterface`, an object that always exists, and `additionalInterfaces`, a list of at most 16. An application joins a VPC through one object type, `vpc: {name, securityGroups, routeTable}`, where `name` is the name of a `VirtualPrivateCloud` in the namespace: `primaryInterface.vpc` and `additionalInterfaces[].vpc` on a VM, a top-level `vpc` on `Kubernetes`, `KubernetesNodes` and managed services. A kind declares the members it serves: `Kubernetes` has no `routeTable`, a managed service has `name` and `securityGroups`, and `routeTable` is refused on an additional interface. What belongs to the VPC (security groups, the route table) goes inside `vpc`; what belongs to the interface (`ip`, `extraAddresses`) sits beside it. The top-level `routeTable` moves into `vpc`. `vpc` is served on the cozyplane networking variant only; on Kube-OVN an additional interface names a `NetworkAttachmentDefinition` in `networkAttachment`, and an entry sets exactly one of `vpc.name` and `networkAttachment`. That member also answers the proposal's point in §6 that the list has to say which kind of network an entry is. The charts do not read the old keys as a fallback: a release that carries a non-empty one is refused at render, and a platform migration rewrites the stored values of the released keys.

| Kind | Old key | Released in | New key |
|---|---|---|---|
| VMInstance | `primaryNetwork.name`, `.securityGroups` | no release | `primaryInterface.vpc.name`, `.securityGroups` |
| VMInstance | `primaryNetwork.ip`, `.extraAddresses` | no release | `primaryInterface.ip`, `.extraAddresses` |
| VMInstance | `routeTable` | v1.8.0 | `primaryInterface.vpc.routeTable` |
| VMInstance, cozyplane | `networks[0].name`, the pod interface's VPC | v1.8.0 | `primaryInterface.vpc.name` |
| VMInstance, cozyplane | `networks[]` as `{name, ip, extraAddresses, securityGroups}` | no release | `additionalInterfaces[]` as `{vpc: {name, securityGroups}, ip, extraAddresses}` |
| VMInstance, Kube-OVN | `networks[].name` | v1.3.0 | `additionalInterfaces[].networkAttachment` |
| VMInstance | `subnets[]`, deprecated alias of `networks` | v0.38.0 | removed, mapped as `networks` |
| Kubernetes, KubernetesNodes | `network.name` | v1.8.0 | `vpc.name` |
| Kubernetes, KubernetesNodes | `network.securityGroups` | no release | `vpc.securityGroups` |
| KubernetesNodes | `routeTable` | v1.8.0 | `vpc.routeTable` |

## Why not the alternatives

The alternatives were weighed when the names were chosen and are recorded here for the first time; the pull request in `Decided in` is where they can be checked.

- **One `interfaces` list with a `primary: true` flag.** A VM has a pod interface even when the list is empty. That interface differs in kind from the others: it cannot be removed or moved, it carries the default route and the route table, and on Kube-OVN it cannot be in a VPC. A flag also lets a user write two primaries, or none.
- **One list whose first entry is the pod interface.** The meaning of an entry depends on its position, which this proposal already rejected for `networks[0]` (Alternatives considered). A VM on the default network with one more interface would need an empty first entry.
- **`vpc` as a string.** The managed-service pull requests started with the name only. Adding security groups to them would have turned the string into an object, a breaking change. A top-level `securityGroups` beside it would not say whether it names cozyplane SecurityGroups of the VPC or Cozystack's own `SecurityGroup` application.
- **Naming a subnet, as AWS (`SubnetId`) and Azure (a delegated subnet) do.** cozyplane has no subnets; the VPC is the unit of placement, as with `privateNetwork` of GCP Cloud SQL. A `vpc.subnet` member can be added later without breaking the shape.
- **Reading the old keys as a fallback.** The proposal refused to guess for `networks[0]` (§2), because a guess can move a VM to another network unasked. The same holds for every key in the table, and two spellings of one value would have to be kept for good.

## Consequences

- One name and one type for a VPC attachment across the catalog. A kind that gains security groups or a route table gains a member of `vpc`, not a new top-level key.
- Everything that writes these values has to write the new keys: the Terraform provider, any controller or script that writes `VMInstance`, `Kubernetes` or `KubernetesNodes` values, and the documentation. Values written in the old shape after the migration fail the release at render until they are rewritten.
- The migration covers released keys on both networking variants, including Kube-OVN VMs whose `networks` has had its meaning since v1.3.0. This is wider than the migration of cozystack#5747, which moved one entry on cozyplane clusters.
- A cluster that ran a build of `main` with `primaryNetwork` has values in a shape no release carried. The charts refuse them like any other old key, and the migration rewrites them with the released ones.
- The managed-service pull requests take `vpc: {name, securityGroups}` in place of `primaryNetwork`.
- Unchanged: cozyplane kinds and the `sdn.cozystack.io/vpc`, `/port-claim`, `/port-claims`, `/route-table` and `/security-groups` annotations; PortClaim names (`<vm>`, `<vm>.<vpc name>`, `<vm>.<vpc name>.<address name>`); the `virtualprivatecloud-` prefix the charts put before `vpc.name`; KubeVirt interface names (`default`, otherwise the VPC or attachment name); `EndpointAttachment.spec.endpoint.portClaimRef`; the values of the `VirtualPrivateCloud` application.

## Revisit if

cozyplane gains subnets, which adds `vpc.subnet`, or an interface kind that is neither a VPC nor a `NetworkAttachmentDefinition`, such as the external networks of §6, which adds a member beside `vpc` and `networkAttachment`. Neither changes the names decided here. After the first release that carries them, a rename needs another migration.
