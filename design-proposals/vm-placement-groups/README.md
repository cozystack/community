# Placement groups for virtual machines

- **Title:** `Tenant-defined placement groups for VMInstance (affinity key)`
- **Author(s):** `@kvaps`

## Overview

A tenant can put several of its VMs into a named placement group and say how the group is placed: spread across nodes (anti-affinity) or kept together (affinity). The group is a single field in the VM spec, an affinity key. VMs in the same tenant with the same key form the group, and the chart turns the key into an ordinary pod label plus a pod affinity term on the VM. No new CRD, no controller.

This covers the common "two VMs of one service must not share a host" case without asking an administrator to create a dedicated SchedulingClass for every group.

## Scope and related proposals

- Builds on SchedulingClass and `allowedSchedulingClasses` ([cozystack/cozystack-scheduler](https://github.com/cozystack/cozystack-scheduler), `packages/apps/tenant/values.yaml`). Those stay the administrator's tool for node pools and cluster-wide rules; this proposal adds the tenant's tool for relations between its own VMs.
- Partially covers the epic [cozystack/cozystack#1949](https://github.com/cozystack/cozystack/issues/1949) (topology and affinity for applications), for `VMInstance` only. Other applications are deferred.
- Interacts with live migration (KubeVirt workload updates, node drain), see Failure and edge cases.

## Decisions

## Context

Placement today has two layers:

1. **SchedulingClass** (cluster-scoped, `cozystack.io`), created by the administrator. It carries `nodeSelector`, `nodeAffinity`, `podAffinity`, `podAntiAffinity` and `topologySpreadConstraints` (`packages/system/cozystack-scheduler/charts/cozystack-scheduler/crds/cozystack.io_schedulingclasses.yaml`). A pod gets the class through the `scheduler.cozystack.io/scheduling-class` annotation, set by the lineage webhook from the tenant's class or the application's own `schedulingClass` (`internal/lineagecontrollerwebhook/webhook.go`). An application may pick a class only from the tenant's `allowedSchedulingClasses` (`packages/apps/vm-instance/values.yaml`, `schedulingClass`).
2. **cozystack-scheduler** merges the class into the pod's own constraints. An affinity or spread term in the class with no label selector is filled from the pod's lineage labels: application group, kind and name (`pkg/merge/merger.go`, `cmd/cozystack-scheduler/main.go`).

So a class with an empty `podAntiAffinity` term spreads the replicas of one application, for example the pods of one Postgres. For VMs that does not help: every `VMInstance` is its own application, so the lineage selector matches only the pods of that same VM.

### The problem

A tenant migrating from vSphere runs services as several separate VMs: two domain controllers, three nodes of a database cluster, a pair of load balancers. In vSphere they put these VMs into a DRS VM-VM anti-affinity rule. In Cozystack today:

- the tenant cannot express it at all;
- the administrator can, but only by writing a SchedulingClass with an explicit label selector per service and allowing it for the tenant, and the VMs still need a label to select on, which `VMInstance` does not let a tenant set.

## Goals

- A tenant puts a VM into a group with one field in the `VMInstance` spec, from the dashboard or from YAML.
- VMs in one group can be spread across nodes, or across zones, or kept on one node.
- The rule is either hard (the VM does not start or migrate if it cannot be met) or soft (best effort). Soft is the default.
- A group never reaches outside the tenant's namespace.
- Changing the group of a running VM is applied without a restart where KubeVirt allows it, and otherwise reported as a restart requirement rather than silently ignored.

### Non-goals

- Groups that span tenants or namespaces.
- Node pools ("run on these hosts"). That stays in SchedulingClass, set by the administrator.
- Other applications (Kubernetes node groups, databases). The label and the helper are written so they can reuse it later.
- A DRS-style rebalancer that moves running VMs when a rule is violated. Kubernetes places a pod once; rules are checked at start and at every migration.

## Design

### API

One optional block in `VMInstance`:

```yaml
apiVersion: apps.cozystack.io/v1alpha1
kind: VMInstance
metadata:
  name: dc1
  namespace: tenant-acme
spec:
  placementGroup:
    name: domain-controllers   # the affinity key; VMs with the same name form a group
    policy: spread             # spread | together
    mode: preferred            # preferred | required
    topology: node             # node | zone
```

Only `name` is required; the rest default to `spread`, `preferred`, `node`.

### What the chart renders

The VM template gets a label and one affinity term. For the example above:

```yaml
spec:
  template:
    metadata:
      labels:
        scheduling.cozystack.io/placement-group: domain-controllers
    spec:
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            podAffinityTerm:
              topologyKey: kubernetes.io/hostname
              labelSelector:
                matchLabels:
                  scheduling.cozystack.io/placement-group: domain-controllers
```

- `policy: together` renders `podAffinity` instead of `podAntiAffinity`.
- `mode: required` renders `requiredDuringSchedulingIgnoredDuringExecution`.
- `topology: zone` uses `topology.kubernetes.io/zone`.
- No `namespaces` or `namespaceSelector` is rendered, so Kubernetes scopes the term to the pod's own namespace, which is the tenant.

The term merges with the existing affinity block of the chart (`virtual-machine.nodeAffinity` in `packages/apps/vm-instance/templates/_helpers.tpl`) and, at scheduling time, with the tenant's SchedulingClass. All of them apply together.

### Validation

The schema limits `name` to a label value (63 characters, DNS label) and the other fields to their enums. Nothing else is new: the tenant only gets to label and constrain its own pods.

## User-facing changes

- `VMInstance` gains `placementGroup`; the dashboard form shows it as an optional "Placement group" section.
- `kubectl get vminstance` could show the group in a printer column (open question).
- Docs: a page in Virtualization on placement, with the vSphere DRS mapping (VM-VM anti-affinity → `spread`, affinity → `together`, "should" → `preferred`, "must" → `required`; VM-Host rules → SchedulingClass).

## Upgrade and rollback compatibility

The field is optional and absent by default, so existing VMs render exactly as before. Rolling back the chart drops the label and the term; running VMs keep them until their next restart or migration, which is harmless.

## Security

No new RBAC, no new trust boundary. The affinity term is namespace-scoped, so a tenant cannot attract or repel pods of another tenant. A tenant can only make its own VMs harder to schedule.

## Failure and edge cases

- **`required` + `spread` with as many VMs in the group as there are eligible nodes.** Every VM starts, but none can live-migrate: KubeVirt places the migration target on another node (hard anti-affinity to the source node), and every other node already holds a group member. Workload updates (CPU, memory, NIC changes) and node drain then stall. This is why `preferred` is the default; the docs must say that `required` needs at least one spare node per group.
- **`required` + `together`.** The whole group is tied to one node; draining that node cannot move the VMs one by one. Same rule: soft by default, document the hard mode.
- **Group of one.** Valid, no effect.
- **Changing `placementGroup` on a running VM.** Affinity is in KubeVirt's live-updatable set (`syncRestartRequired`), so the change is applied with the next migration, which KubeVirt starts for the update. To be confirmed on a stand.
- **Rule cannot be met at start (`required`).** The launcher pod stays Pending with the scheduler's reason in events; the VM status shows it is not scheduled.

## Testing

- helm unittest for each combination of policy, mode and topology, and for the absent field.
- e2e on a three-node cluster: three VMs, `spread` + `required`, land on three nodes; a fourth VM stays Pending.
- Manual: live migration with `preferred`, and the stall with `required` when the group fills all nodes.

## Rollout

One release: schema, chart, dashboard, docs. No migration.

## Open questions

1. Should `mode: required` be allowed for tenants at all, or only through a SchedulingClass, given the migration stall?
2. Do we want a group to carry its rule (as here) or only the key, with the rule in a SchedulingClass? See Alternatives.
3. Name: `placementGroup` (AWS, OpenStack server groups) or `affinityGroup`?
4. Should several VMs disagreeing on the rule for the same group name be a warning?

## Alternatives considered

**Key only, rule in a SchedulingClass.** The VM carries just the label; cozystack-scheduler adds the group label to its default selector keys, so a class with an empty anti-affinity term spreads every group. Less API on the VM, but one class decides for all groups of a tenant, so "spread the DCs, keep the app and its cache together" needs two classes and the tenant still depends on the administrator. Kept as a possible extension: it needs no VM API change beyond the label.

**A `PlacementGroup` CRD (OpenStack server group style).** A first-class object with members and a policy. More discoverable, but it adds a CRD, a controller and an ordering problem (VM before group), for what is one label and one term.

**Raw `affinity` in the VM spec.** Most flexible, but it exposes the Kubernetes affinity API to tenants, lets them write namespace selectors, and gives the dashboard nothing to render.
