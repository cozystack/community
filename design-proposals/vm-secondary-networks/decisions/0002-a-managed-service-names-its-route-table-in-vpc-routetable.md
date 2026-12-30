# 0002. A managed service names its route table in `vpc.routeTable`

- **Number:** `0002`
- **Date:** `2026-12-30`
- **Status:** Accepted
- **Deciders:** `@lllamnyp`
- **Proposal:** [`../README.md`](../README.md)
- **Decided in:** [`cozystack/community#192`](https://github.com/cozystack/community/pull/192)
- **Implemented in:** [cozystack/cozystack#6007](https://github.com/cozystack/cozystack/pull/6007) (open)

## Context

[Decision 0001](./0001-a-vm-names-its-interfaces-and-every-application-joins-a-vpc-through-one-vpc-object.md) gave every application one `vpc` object and let each kind declare the members it serves: a `VMInstance` and a `KubernetesNodes` pool took `routeTable`, and a managed service took `name` and `securityGroups` only. The charts of PostgreSQL, Kafka, MongoDB, RabbitMQ and MariaDB shipped that way ([cozystack/cozystack#5987](https://github.com/cozystack/cozystack/pull/5987), [#5988](https://github.com/cozystack/cozystack/pull/5988), [#5783](https://github.com/cozystack/cozystack/pull/5783), [#5785](https://github.com/cozystack/cozystack/pull/5785), [#5784](https://github.com/cozystack/cozystack/pull/5784)).

cozyplane routes what a pod sends out of its VPC by the RouteTable the pod names in the `sdn.cozystack.io/route-table` annotation, and by the VPC's default table when it names none ([`docs/vpc-egress.md` §2.4](https://github.com/lllamnyp/cozyplane/blob/7781c988de532045df2ad1ae937b27f045cca4e3/docs/vpc-egress.md)). A VPC has one default table. A managed service could therefore leave its VPC only by the default table. Where the route to a NAT gateway was in another table, the service had no way out: its backups did not reach an S3 endpoint outside the VPC, and PostgreSQL, which archives its WAL from the same pods, kept the segments on its data volume. A VM in the same VPC could name that table. @kvaps's side asked for the same on managed services.

cozyplane reads the annotation when it sets up a pod's network and at no other time, and it reports nothing for a pod that names a table the VPC does not have: the pod gets no table and so no route out of the VPC (`portTableOf` in [`cmd/agent/egress.go`](https://github.com/lllamnyp/cozyplane/blob/7781c988de532045df2ad1ae937b27f045cca4e3/cmd/agent/egress.go)). The VM chart does not check that the table exists either.

## Decision

The `vpc` object of a managed service gains the optional member `routeTable`, with the name, type and meaning it has on a `VMInstance`: the name of a cozyplane RouteTable of the VPC named in `vpc.name`, empty for the VPC's default table. It needs `vpc.name`, and the chart writes it to the pods as `sdn.cozystack.io/route-table` and not to the Services. The chart does not check that the table exists, as the VM chart does not. Unlike `vpc.name`, it can be set, changed and removed on a running service; a pod takes the new table when it is next created, and each chart's documentation says whether its operator recreates the pods for the change. A service that sets no `routeTable` renders as before. This supersedes one clause of 0001, "a managed service has `name` and `securityGroups`"; the rest of 0001 stands, and `Kubernetes` still has no `routeTable`.

## Why not the alternatives

The alternatives were weighed when the member was added and are recorded here for the first time; the pull request in `Decided in` is where they can be checked.

- **Put the route in the VPC's default table.** The default table routes every pod and VM of the VPC that names none. A user who keeps the NAT route in a table of its own does so to keep the others off it.
- **Refuse, at render, a table the VPC does not have.** The check would run only when the release is rendered, so a table deleted later would go unnoticed until an unrelated change to the service failed on it. It would also make the same member behave differently on a service and on a VM. A judgement call: the cost is that a wrong name is visible only as traffic that does not leave.
- **Fix `routeTable` at creation, like `vpc.name`.** A pod keeps its VPC for life because moving it would change its addresses. A table changes no address, and cozyplane takes the new one at the pod's next start, so there is nothing to protect.
- **A member name of its own for services.** One type for a VPC attachment across the catalog is what 0001 decided; a second name for the same annotation would undo it.

## Consequences

- A managed service in a VPC can use any table of that VPC, as a VM can.
- When the change reaches the pods depends on the operator. Those that rebuild the pod template restart the pods one at a time; CloudNativePG copies the annotation onto the running pods and does not restart them, so a PostgreSQL user restarts the instances to apply a change.
- An operator that never drops an annotation it once wrote keeps the old table after `routeTable` is emptied. For those the chart writes the annotation empty once the live object carries it, which is the one place a chart reads cluster state for this member.
- A table that does not exist, or belongs to another VPC, is reported nowhere in Cozystack, for a service as for a VM. Something that knows both objects, such as a portal's admission, has to refuse it.
- Charts that gain `vpc` later (ClickHouse, Redis, Valkey) take `routeTable` with it.

## Revisit if

cozyplane reports a Port whose table does not resolve, which gives the charts or the dashboard something to show; or cozyplane applies a changed annotation to a running pod, which removes the restart.
