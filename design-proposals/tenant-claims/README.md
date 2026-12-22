# Tenants as claims and allocations

- **Title:** `Tenants as claims and allocations: one place for tenant and module settings`
- **Author(s):** `@kvaps`

<!-- Proposal status and dates come from the PR and Git history.
     See README.md#proposal-status-and-dates in the parent directory. -->

## Overview

The tenant is split into two internal objects, the same way PVC and PV work. **TenantClaim** is the request: it lives in the parent namespace and holds everything the user set for the tenant, including the settings of its modules. **TenantAllocation** is the binding: a cluster-scoped object whose name is the tenant namespace. Like a PV with a provisioner, the allocation and the namespace are one thing: the controller creates the namespace for the allocation and deletes it together with the allocation. `apps.cozystack.io/Tenant` becomes a projection onto TenantClaim. The API writes only the claim, synchronously, and returns. Everything else is done asynchronously by cozystack-controller: it allocates the namespace and the `cozystack-values` Secret, computes inheritance down the subtree, creates the tenant release and the releases of all its modules, and on deletion takes the tenant apart in a strict order.

This closes two old problems. First, a tenant module is enabled by a flag on the Tenant but configured through a separate application that appears only after the flag is on: enable, wait, then configure, with two writers on one HelmRelease. After this change a module is enabled and configured in one write: `spec.monitoring: true` plus `spec.modules.monitoring`. Second, the hierarchy is encoded in the namespace name, so a tenant name cannot contain a dash and nesting eats the 63 character limit. After this change the namespace is allocated by the controller with a random suffix in a format compatible with how names are parsed today, and the request name can be anything.

The primary kind becomes `tenants.core.cozystack.io`, also a projection onto TenantClaim. `tenants.apps.cozystack.io` stays for compatibility. Tenant ValidatingAdmissionPolicies move from `cozystack-basics` into the cozystack-controller package.

This proposal covers phase 1: the claim/allocation model, with the controller owning the namespace, `cozystack-values`, module releases and deletion, while the `packages/extra/*` charts stay exactly as they are in main. Moving the extra chart and tenant chart logic into Go, tenant-root as a regular tenant, and taking the hierarchy out of namespace names are a separate follow-up ([Scope](#scope-and-related-proposals)).

The prototype is on the [`feat/tenant-allocation`](https://github.com/cozystack/cozystack/tree/feat/tenant-allocation) branch in cozystack/cozystack.

## Scope and related proposals

- [Fold `extra` into `apps`](https://github.com/cozystack/community/pull/39) (open) is a related proposal with a different approach to tenant modules.
- [Tenant Monitoring as system monitoring](https://github.com/cozystack/community/pull/143) (open) changes what the Monitoring stack consists of. It does not depend on where module settings live, and after this proposal it is configured through `spec.modules.monitoring`.
- [Installation defaults for applications](../application-defaults/README.md) (accepted, #116) applies `applicationDefaults` only on Create through the apps API. Modules created by the controller do not go through apps API Create, so the controller applies the defaults itself ([Design §6](#6-modules-releases-are-created-by-the-controller)).
- [Tenant module overrides](https://github.com/cozystack/community/pull/4) (closed) tried to turn the module boolean into an object and hit a schema incompatibility. Here the flag stays a boolean and the settings sit next to it.
- [Tenant quotas as reservation limits](../tenant-quota-reservation/README.md) (accepted, #48): the quota gate in cozystack-api stays on Tenant writes. Consumers that derived the namespace from the HelmRelease name move to a label and to `TenantAllocation.spec.claimRef` ([Design §8](#8-consumers-of-the-namespace-name)).
- **Follow-up: [Tenant controller, phase 2](https://github.com/cozystack/community/pull/182)** (`design-proposals/tenant-controller/`, draft) builds on this model. It covers moving the extra chart logic (values derivation, `lookup`, cleanup hooks) into Go, up to dropping the extra charts, which is already prototyped for Monitoring; what is left of the tenant chart logic; `tenant-root` as a regular tenant without `*.rootEnabled` in Platform; moving the hierarchy out of namespace names into `status.context.ancestors`, flat `tenant-<hash>` names, and moving a tenant to another parent.
- **Deferred:** re-pointing the `TenantModule` projection; merging `tenantlogrouting` into the new controller.

## Decisions

## Context

Today `apps.cozystack.io/Tenant` is the HelmRelease `tenant-<name>` in the parent namespace with the `packages/apps/tenant` chart. This chart renders everything at once:

- the tenant namespace and the `cozystack-values` Secret with the `_cluster` and `_namespace` blocks (`namespace.yaml`);
- quotas and LimitRange (`quota.yaml`), NetworkPolicy (`networkpolicy*.yaml`), RBAC (`tenant.yaml`), Keycloak groups (`keycloakgroups.yaml`);
- for every enabled module (`monitoring`, `etcd`, `ingress`, `info`, `seaweedfs`, `gateway`, `computeplane`) a HelmRelease named after the bare module in the tenant namespace (`monitoring.yaml` and its neighbours). These releases have no values of their own, only `valuesFrom: cozystack-values`. Gateway is the exception: `gatewayClass` and `tlsOptions` from the Tenant go into its release inline;
- the pre-delete Job that cleans up the tenant (`cleanup-job.yaml`).

Module ApplicationDefinitions have `release.prefix: ""`, so the `Monitoring/monitoring` application in the apps API is the same HelmRelease the tenant chart creates. Module settings are set today by editing that application: the apps API writes them into `spec.values` of the release, and the tenant chart neither renders nor overwrites `spec.values`.

The same flag drives inheritance. `namespace.yaml` puts `namespace.cozystack.io/<module>` labels on the namespace: the value comes from the parent's `_namespace.<module>` and is replaced with the tenant's own name if the tenant has the module enabled. Fluent Bit, vmagent, WorkloadMonitor, Postgres autoscaling, Kubernetes addons and egress policies find the module through these labels and through `_namespace`.

The tenant namespace is computed from the name. `tenant.name` in `packages/apps/tenant/templates/_helpers.tpl` requires the release name to be `tenant-<name>` with no other dashes, and joins the parent namespace with the name (`tenant-root` + `acme` gives `tenant-acme`, child `dev` gives `tenant-acme-dev`). cozystack-api checks that the result fits the label limit (`validateTenantNamespaceLength`, `pkg/registry/apps/application/rest.go:207`).

`tenant-root` is special: its namespace and `cozystack-values` are rendered by `cozystack-basics`.

### The problem

1. **A module cannot be ordered in the shape you need.** An admin sets `monitoring: true`, waits for `Monitoring/monitoring` to appear, and only then can set storage sizes. For the first minutes the stack runs on defaults. Automation that wants to give a tenant monitoring with given sizes has to wait and make a second write.
2. **Two writers.** Attempts to put module settings on the Tenant (cozystack/cozystack#5582, #5583) give a second source of the same values: part is written by the Tenant, part by the module application. Neither source can be removed: the Tenant flag is needed for inheritance, and the module application is the only place for settings.
3. **Tenant name limits.** No dashes (`dev-team` is not allowed), and every nesting level spends part of the 63 characters.
4. **Logic in templates that cannot wait or watch.** Label inheritance is computed while rendering each tenant along the chain. A change on the parent reaches children only when they are rendered again, and reaches Fluent Bit only through a forced upgrade from `tenantlogrouting`. The deletion order is held by a pre-delete Job.

## Goals

- A tenant and its modules are set in one `Tenant` write. A module comes up with the requested settings on its first Helm revision.
- Module settings have one writer.
- A Tenant write in the apps API does not wait for the namespace, HelmReleases or other derived objects.
- A tenant name may contain dashes. Name length does not depend on nesting depth beyond a fixed suffix.
- Tenant deletion runs in a strict order, and its progress is visible in status.
- Existing tenants move over without recreating namespaces, HelmReleases or PVCs, and without changing the effective module values.
- `tenant-root` works like any other tenant.

### Non-goals

- Does not change the set of modules or their system charts.
- Does not change the access model: whoever can write the Tenant configures its modules.
- Does not touch the `packages/extra/*` charts (their logic is the subject of the follow-up).
- Does not move rendering of quotas, NetworkPolicy, RBAC and Keycloak groups into Go.
- Does not make modules applications that are ordered on their own.

## Design

### 1. Two internal objects

```yaml
apiVersion: internal.cozystack.io/v1alpha1
kind: TenantClaim                       # namespaced, in the parent namespace
metadata:
  name: dev-team-2
  namespace: tenant-acme
  finalizers: [internal.cozystack.io/tenant-teardown]
spec:
  allocationName: tenant-acme-r628t     # set by the controller; CEL: only '' -> value
  values:                               # Tenant spec as is, schema is enforced by the apps API
    monitoring: true
    modules:
      monitoring: {...}
status:
  phase: Bound
  namespace: tenant-acme-r628t
  conditions: [Bound, Ready, Released]
---
apiVersion: internal.cozystack.io/v1alpha1
kind: TenantAllocation                  # cluster-scoped, name = tenant namespace
metadata:
  name: tenant-acme-r628t
spec:
  parent: tenant-acme                   # CEL: immutable
  claimRef: {namespace: tenant-acme, name: dev-team-2, uid: ...}
status:
  phase: Bound
  context:                              # computed by the controller, read by children
    host: dev-team-2.acme.example.org
    etcd: tenant-root
    ingress: tenant-root
    monitoring: tenant-acme-r628t
    seaweedfs: tenant-root
```

```
$ kubectl get tenantclaims -A
NAMESPACE     NAME         TENANTALLOCATION    PHASE
tenant-acme   dev-team-2   tenant-acme-r628t   Bound
```

The `TenantAllocation` column (from `.spec.allocationName`) replaces the earlier `Namespace` column, which under `-A` duplicated kubectl's own `NAMESPACE` header.

Types are in `api/internalapi/v1alpha1/tenantclaim_types.go` and `tenantallocation_types.go` in the prototype. `TenantClaim.spec.values` is opaque JSON: the Tenant schema lives in its ApplicationDefinition and is checked by the apps API, a second copy of the schema in the CRD would drift over time.

The relation is the same as PVC and PV: the request is namespaced, so etcd guarantees its name is unique within the parent; the binding is cluster-scoped and points at the request through `claimRef`. We already have an internal CRD driven by a controller: `TenantProjection` (`api/internalapi/v1alpha1/tenantprojection_types.go`).

### 2. Tenant in the apps API is a projection onto TenantClaim

Before and after, for the user:

```yaml
# Before: two writes, the second one only after the module appears
apiVersion: apps.cozystack.io/v1alpha1
kind: Tenant
metadata: {name: dev, namespace: tenant-acme}       # no dashes in the name
spec:
  monitoring: true
---
apiVersion: apps.cozystack.io/v1alpha1
kind: Monitoring
metadata: {name: monitoring, namespace: tenant-acme-dev}
spec:
  metricsStorages: [{name: shortterm, retentionPeriod: 3d, storage: 13Gi, deduplicationInterval: 15s}]
```

```yaml
# After: one write
apiVersion: apps.cozystack.io/v1alpha1
kind: Tenant
metadata: {name: dev-team-2, namespace: tenant-acme}
spec:
  monitoring: true                      # the boolean stays
  modules:
    monitoring:                         # same schema as the Monitoring application
      metricsStorages: [{name: shortterm, retentionPeriod: 3d, storage: 13Gi, deduplicationInterval: 15s}]
status:
  namespace: tenant-acme-r628t
```

Create, Update, Delete, Get, List and Watch for the Tenant kind are served by a separate REST in cozystack-api (`pkg/registry/apps/application/tenant_claim.go`). All existing checks stay: name, length, quotas, GPU budget, admission. Then `spec.modules.<module>` is filled with the module schema defaults and validated against it (`tenant_modules.go`), and the TenantClaim is written. The API does not create or wait for the namespace or HelmReleases.

A direct write to **any** module application (Monitoring, Etcd, Ingress, Info, SeaweedFS, Gateway, ComputePlane) is refused:

```
Forbidden: Monitoring is a tenant module and cannot be updated directly; configure it on
Tenant "acme" in namespace "tenant-root": spec.monitoring turns it on and
spec.modules.monitoring holds its settings
```

Reading module applications works as before. The prototype verifies the refusal for Monitoring; for the other modules it is planned, prototype in progress.

### 3. Binding and the namespace name

```mermaid
flowchart LR
  U[kubectl / console] -->|Create Tenant| API[cozystack-api]
  API -->|writes and returns| C[TenantClaim<br/>parent ns]
  C -.watch.-> R[cozystack-controller]
  R -->|generateName: parent-| A[TenantAllocation<br/>cluster-scoped]
  R -->|spec.allocationName| C
  R --> NS[Namespace<br/>+ Secret cozystack-values]
  R -->|status.context| A
  R --> HT[HelmRelease tenant-name<br/>chart apps/tenant<br/>quotas, NetworkPolicy, RBAC, Keycloak]
  R --> HM[module HelmReleases<br/>monitoring, etcd, ingress, info,<br/>seaweedfs, gateway, computeplane]
  HM --> HS[module system releases<br/>rendered by extra charts]
```

The controller (`internal/controller/tenantclaim/reconciler.go`) does this:

- if `spec.allocationName` is set (migration, root), it takes the allocation with that name or creates it;
- otherwise it looks for its allocation by labels and the claim UID, which is how it recovers from a crash between creating the allocation and writing the name into the claim;
- otherwise it creates an allocation with `generateName: <parent namespace>-` (under root, `tenant-`) and writes the resulting name into `claim.spec.allocationName`.

The suffix the apiserver generates for `generateName` is lowercase letters and digits with no dashes, so the new name looks like a child of the parent (`tenant-acme-r628t`), and everything that parses the hierarchy out of the namespace name keeps working. Length grows by a fixed suffix per level, not by the length of the tenant name.

The approach comes from etcd-operator: new members are created with `GenerateName: cluster.Name + "-"` (`controllers/etcdcluster_controller.go:409,439`), and the migration creates an `EtcdMember` under the old pod name (`internal/migrate/adopt.go:256-300`). Everything that makes an old member different is expressed in annotations, and the controller code has no branches for the old layout.

`AllocationReconciler` (`allocation.go`) removes an allocation whose claim is missing, has another UID or is being deleted: it marks it Released and deletes it with a UID precondition.

### 4. The controller owns the Namespace and `cozystack-values`

The allocation is the namespace. The controller creates the `Namespace` named after the allocation, sets the `namespace.cozystack.io/*` labels on it and writes the `cozystack-values` Secret into it: `_cluster` and `_namespace` from `TenantAllocation.status.context` (§5). The `apps/tenant` chart no longer renders `namespace.yaml`. *Planned, prototype in progress*: in the verified prototype the namespace and `cozystack-values` are still rendered by the chart from the context passed by the controller.

`tenant-root`: its namespace is still rendered by `cozystack-basics`. The controller only adopts it and never deletes it.

### 5. Inheritance and the tenant context

What `namespace.yaml` used to compute from the parent's `_namespace` is computed by the controller (`context.go`): which namespace provides etcd, ingress, gateway, monitoring and seaweedfs to the tenant, its host, scheduling class, allowed classes, and the vGPU right. The result goes into `TenantAllocation.status.context`. Children read the context from the parent allocation's status, and a change to the context wakes up the children's claims. So a host or module change on the parent goes down the chain without rendering the whole subtree again. The `tenant-root` context comes from `_namespace` in `tenant-root/cozystack-values`, written by `cozystack-basics`.

### 6. Modules: releases are created by the controller

A module is a row in the `Modules` table (`internal/controller/tenantclaim/modules.go`): key, kind, release name, chart, `dependsOn`. For each enabled module the controller creates a HelmRelease named after the bare module in the tenant namespace (ownerRef on the allocation), with inline values from `spec.modules.<module>` and `valuesFrom: cozystack-values` as today. The `apps/tenant` chart no longer renders module templates. When a module is disabled, only the HelmRelease labelled with its own allocation is deleted.

Module defaults:

- `applicationDefaults` for a module kind are merged into `spec.modules.<module>` by the controller when the module is first enabled. The semantics are the same as Create in cozystack-api: user values win, and later changes to the defaults leave existing modules alone.
- The Monitoring schema gets a default for `deduplicationInterval`: 15s for `shortterm` and 5m for `longterm`, so `spec.modules.monitoring` does not have to set it.
- `spec.modules.<module>` is filled with the module schema defaults, while the template also sees the chart `values.yaml` defaults. They match today because the schema is generated from `values.yaml`. A CI check verifies for each module that they still match.

The extra charts do not change: `cutToShape`, `childValueShape`, `lookup` and cleanup hooks stay in them. Moving them into Go is the subject of the follow-up.

| What | Today | After this proposal |
| --- | --- | --- |
| Namespace and `namespace.cozystack.io/*` labels | `apps/tenant/namespace.yaml` | controller |
| `cozystack-values` Secret (`_cluster`, `_namespace`) | `apps/tenant/namespace.yaml` | controller, from `status.context` |
| Inheritance of `_namespace`, host, scheduling, vGPU | template along the chain | controller, `context.go` |
| Module HelmReleases | `apps/tenant/<module>.yaml` | controller, for all seven modules |
| Tenant deletion order | `apps/tenant/cleanup-job.yaml` | finalizer on TenantClaim |
| Tenant ValidatingAdmissionPolicies | `cozystack-basics` | cozystack-controller package |
| Tenant and module status | Helm messages copied as is | aggregated in `TenantClaim` and `TenantAllocation` status |
| Quotas, LimitRange, NetworkPolicy, RBAC, Keycloak groups | `apps/tenant` | `apps/tenant` |
| Extra chart logic (`cutToShape`, `lookup`, cleanup hooks) | `extra/*` | `extra/*` (follow-up) |

### 7. Deletion: a finalizer on TenantClaim

Tenant deletion is driven by a finalizer on TenantClaim, in a strict order:

1. child claims, recursively, waiting until they are fully deleted;
2. module HelmReleases and the tenant HelmRelease, waiting for uninstall;
3. the Namespace, waiting for it to be gone;
4. the allocation is marked Released and deleted.

Progress and whatever blocks it are shown in the claim status. This replaces `apps/tenant/templates/cleanup-job.yaml`. As with PVC and PV, deletion now depends on the controller running: while it is down, the tenant stays in deletion.

*Planned, prototype in progress.* In the verified prototype tenant deletion removed the claim, the allocation and the namespace together with children, but the order was held by ownerReferences and the chart, not by a finalizer.

### 8. Consumers of the namespace name

The places that derived the tenant namespace from the HelmRelease name (quotas and GPU in cozystack-api, `fluxshardoperator`, `tenantquota`) read the `internal.cozystack.io/tenant-namespace` label from the tenant HelmRelease, and take the reverse mapping from namespace to tenant from `TenantAllocation.spec.claimRef`. For a child that is not bound yet (quota check on Create) a placeholder `<parent>-0pending` is used: it sits under the parent in the hierarchy and cannot match a real suffix.

### 9. What stays in the `apps/tenant` chart

The HelmRelease `tenant-<name>` in the parent namespace, owned by the claim, renders only the tenant's own resources inside the namespace that already exists: quotas and LimitRange, NetworkPolicy, RBAC (`tenant.yaml`) and Keycloak groups. Keycloak groups stay next to RBAC: the RoleBindings reference the same group names, Go controllers have no Keycloak logic today, and the template is a render gated by `_cluster.oidc-enabled` and `.Capabilities.APIVersions.Has "v1.edp.epam.com/v1"`, with no `lookup`. The chart gets the namespace through the reserved `_tenantNamespace` value.

### 10. tenant-root

`cozystack-basics` renders `TenantClaim root` (`allocationName: tenant-root`, `helm.sh/resource-policy: keep`) instead of the HelmRelease `tenant-root`, and keeps rendering the `tenant-root` namespace. The controller creates the `tenant-root` allocation if it is missing, adopts the namespace and takes the existing HelmRelease in place. Root's modules are enabled and configured through `Tenant/root` like any other tenant's.

### 11. ValidatingAdmissionPolicies move to cozystack-controller

The policies in `packages/system/cozystack-basics/templates/` (`tenant-namespace-delete-policy.yaml`, `scheduling-class-policy.yaml`, `ingress-hostname-policy.yaml`, `gateway-hostname-policy.yaml`, `route-hostname-policy.yaml`, `database-external-tls-policy.yaml`) move as templates into the cozystack-controller package, next to the controller that drives tenants. This is moving manifests, not a rewrite in Go.

The namespace delete policy changes in substance. Today it lets through only the `cozy-fluxcd` and `kube-system` service accounts, and derives the tenant and its parent from the namespace name (`lastIndexOf("-")`, `tenant-namespace-delete-policy.yaml:26` and below). After the change it has to:

- let through the cozystack-controller service account, which now deletes the namespace itself as the last finalizer step;
- take the tenant and parent from namespace labels or from the allocation, not from the name. A new tenant name like `tenant-acme-r628t` does not contain the tenant name, and a message saying "delete Tenant `r628t`" would be wrong.

*Planned, prototype in progress.*

### 12. Primary kind: `tenants.core.cozystack.io`

The tenant stops being "an application like any other": it is backed by a TenantClaim instead of a HelmRelease, and has its own REST and its own logic. So the primary kind becomes `tenants.core.cozystack.io`, next to the existing `tenantnamespaces`, `tenantmodules` and `tenantsecrets` in `core.cozystack.io`. It is also a projection onto TenantClaim, with the same schema the apps Tenant has today.

```yaml
# Before
apiVersion: apps.cozystack.io/v1alpha1
kind: Tenant
---
# After: primary kind
apiVersion: core.cozystack.io/v1alpha1
kind: Tenant
metadata: {name: dev-team-2, namespace: tenant-acme}
spec:
  monitoring: true
  modules: {monitoring: {...}}
# tenants.apps.cozystack.io keeps working: the same TenantClaim, a second path to it
```

Both kinds write into the same TenantClaim, so there is no second source: these are two addresses of one object, like different versions of one resource. Docs, examples, e2e and repository files move to `tenants.core.cozystack.io`; `tenants.apps.cozystack.io` stays for compatibility. This is new API surface. A kind in `core.cozystack.io` is close to permanent, so its schema is fixed the same as in apps, with no extensions of its own. When `tenants.apps.cozystack.io` can be removed is a separate decision. *Planned, prototype in progress.*

### 13. Aggregated Tenant and TenantModule status

Today the projection copies Helm messages as they are ("Helm upgrade succeeded for release ... tenant-dev-team-2.v7"), and `TenantModule` mirrors only the extra chart HelmRelease, not its system child. After this change status is aggregated in `TenantClaim.status` and `TenantAllocation.status` and served through the `Tenant` and `TenantModule` projections. A module is `Ready=True` only when the module release and all its child releases are ready.

## User-facing changes

- Modules are enabled and configured on the Tenant: `spec.<module>: true` and `spec.modules.<module>`. Direct create, update and delete of module applications return `Forbidden` and say where to configure them.
- Tenant names may contain dashes. A new tenant's namespace is `<parent namespace>-<suffix>` and is shown in `Tenant.status.namespace`. Existing tenants keep their namespaces.
- A direct `kubectl delete namespace` on a tenant namespace is still refused by the policy. The message names the tenant from labels, not from the namespace name.
- Tenant deletion shows in status which step it is on. Without a running cozystack-controller deletion does not finish.
- New primary kind `tenants.core.cozystack.io`. `tenants.apps.cozystack.io` works as before and points at the same object. Docs and examples show `core`.
- New kinds `tenantclaims` and `tenantallocations` in `internal.cozystack.io` are internal and are not granted to tenants.
- The UID of a Tenant object in the apps API is now the claim UID. For existing tenants it changes during migration; namespace and HelmRelease UIDs stay the same.
- A tenant admin can no longer write `seaweedfses`. All modules follow one model: settings go through the Tenant, which is written by the parent's admin. This narrows a permission that exists today.
- Tenant and module status shows aggregated conditions instead of raw Helm messages; a module is Ready only when its child releases are ready too.
- Console: tenant links and the tenant tree, if they build the namespace from the name, have to switch to `status.namespace` (not verified, see Testing).

## Upgrade and rollback compatibility

The transition is done by platform migration 72 (`packages/core/platform/images/migrations/migrations/72`, `targetVersion: 73`). It is idempotent:

1. applies the `tenantclaims` and `tenantallocations` CRDs;
2. for every tenant HelmRelease creates a TenantClaim (the release values without `_` keys, plus `modules.<module>` from the module release values) and a TenantAllocation under the **current** namespace name, statically bound;
3. puts the namespace label and `_tenantNamespace` on the tenant HelmRelease;
4. puts `helm.sh/resource-policy: keep` on **every** resource the tenant chart stops rendering: all module HelmReleases, the tenant Namespace and its `cozystack-values`, so the next upgrade of the tenant release does not delete them and the controller adopts them in place;
5. hands the `root` claim to the `cozystack-basics` release through Helm metadata.

**Step 4 is the riskiest part of the transition.** If even one resource is left without `keep`, Helm deletes it when the tenant release is upgraded, and deleting a Namespace takes all tenant services with their data. The opposite trap: `keep` prevents Helm from adopting a resource, so a resource with `keep` must be adopted by the controller, not by another Helm release. The migration has to fail closed: do not touch the tenant release until `keep` is on the whole list. In the verified prototype `keep` was put only on the `monitoring` HelmRelease; extending it to the other modules, the Namespace and `cozystack-values` is *planned, prototype in progress*.

The migration does not clear values in module HelmReleases. Otherwise, between the migration and the first controller pass, the stack would be rendered with default volume sizes. The controller then writes the same values again.

Compatibility lives in the migration. The code keeps two narrow fallbacks for the upgrade window: a tenant HelmRelease without the namespace label is read with the old formula, and an Update of a tenant that has no claim yet goes the old way. Both are removed in the next release.

Rollout window: while the new charts have arrived before the new controller, releases missing values from the controller stay `UpgradeFailed`. Helm applies nothing in that state and there are no failed revisions. On the test cluster the window was about two minutes.

Rollback was not tested on the test cluster; what follows is inferred from the design. Claims and allocations can be deleted, resources with `keep` stay. But the old tenant chart computes the namespace from the name and does not know the allocated suffix, so tenants created after the upgrade will not work with the old chart. Rollback is possible until the first tenant is created the new way, not after. Release notes have to say so.

## Security

- Only cozystack-api and cozystack-controller write the new `internal.cozystack.io` kinds. Tenants get no permissions on them (the prototype pins these grants with a test).
- cozystack-controller gets permissions to create and delete Namespaces and `cozystack-values` Secrets. Deleting a namespace is the most destructive action in a cluster, so the controller deletes only the namespace of its own allocation and never deletes `tenant-root`.
- The namespace delete policy starts letting through the cozystack-controller service account. This widens the set of callers who can delete a tenant namespace by exactly the component that now drives its deletion.
- Module settings are now written by whoever can write the Tenant, that is, the parent's admin. Today a tenant admin cannot write `monitorings`, `etcds` or `ingresses` either. A tenant admin can write `seaweedfses` today. That right is removed and not replaced with a separate one: all modules follow the same model, and their settings go through the Tenant.
- Users cannot set the reserved `_tenantNamespace` or other values passed by the controller: the apps API drops keys starting with `_`.

## Failure and edge cases

- **Crash between creating the allocation and writing its name into the claim**: the controller finds the allocation by labels and claim UID and binds it, no second one is created. Verified on the test cluster with the controller stopped.
- **Allocation without a claim**: marked Released and deleted. Verified.
- **Controller down during a Tenant write**: the write goes through, the claim waits for binding. Verified.
- **Controller down during tenant deletion**: the claim finalizer holds the deletion, the tenant stays in deletion until the controller is back.
- **A child tenant does not go away** (its module or namespace is stuck): parent deletion stops at step 1, the reason is shown in the parent claim status.
- **Tenant release upgraded before the migration put `keep` in place**: Helm would delete the modules, the Namespace and `cozystack-values`. The migration must not release the tenant release until `keep` is on the whole list.
- **A resource with `keep` that a Helm release tries to adopt**: no adoption happens. Only the controller adopts.
- **Bad key in `spec.modules.<module>`**: 422 on the Tenant write if the key does not pass the module schema. The checks the extra chart template does today (for example `externalLabels` names) still fire at Helm render time; moving them to the Tenant write is in the follow-up.
- **`generateName` collision**: the apiserver returns `AlreadyExists`, the controller retries on the next pass.
- **Parent has no context yet**: the child claim waits.
- **`_namespace` changes in root's `cozystack-values`**: picked up on the next pass of the `root` claim, not immediately, because the controller's Secret cache is limited by a selector. Not verified.
- **Migration runs twice**: idempotent. Verified on the test cluster; there is no bats test.

## Testing

The prototype is the [`feat/tenant-allocation`](https://github.com/cozystack/cozystack/tree/feat/tenant-allocation) branch in cozystack/cozystack. Unit tests, the `TestEnvtest_TenantClaim` envtest and helm unittest of the touched charts pass.

Verified on a three node test cluster (upgrade from 1.8.0 to nightly main plus the branch):

1. upgrade of existing tenants: namespace, HelmRelease, PVC and VMCluster/VLCluster UIDs did not change, the effective values of `monitoring` and `monitoring-system` matched; settings set through `Monitoring/monitoring` ended up in `Tenant.spec.modules.monitoring`; allocations were created under the existing names;
2. a new tenant with a dash in one write: the namespace was allocated within a second, `monitoring-system` came up with the requested sizes on its first Helm revision, a child inherited the monitoring label;
3. a direct write to `Monitoring` is refused, a write through the Tenant is applied;
4. a crash between the two writes and an allocation without a claim: recovery and garbage collection;
5. root: the module is enabled, configured and disabled through `Tenant/root`;
6. inheritance in the controller: a host change on the parent reached the child namespace in 16 seconds.

Planned, prototype in progress, not yet verified on the test cluster:

- the controller creates HelmReleases for all seven modules, and direct writes to every module kind are refused;
- the controller owns the Namespace and `cozystack-values` and adopts `tenant-root`;
- deletion through the claim finalizer in strict order, with progress in status;
- migration 72 puts `keep` on all modules, the Namespace and `cozystack-values`;
- `tenants.core.cozystack.io` and moving the ValidatingAdmissionPolicies into the cozystack-controller package.

Not verified, needed before acceptance:

- the console (whether it computes the namespace from the name);
- the e2e suite: it is hardwired to `tenant-test` and has to move to `status.namespace`;
- a bats test for migration 72, including failing closed when `keep` is missing;
- an upgrade from release to release (the test cluster ran nightly);
- quotas and GPU for tenants with random namespaces on a live cluster (covered by unit tests);
- WorkloadMonitor aggregation in the Tenant status (dropped out of the projection);
- who outside the platform relies on the Tenant object UID.

## Rollout

1. **Release N:** CRDs, the `tenants.core.cozystack.io` and `tenants.apps.cozystack.io` projections onto TenantClaim, the controller for binding, context, Namespace and `cozystack-values`, HelmReleases for all modules from `spec.modules`, refusal of direct writes to module kinds, module defaults (`applicationDefaults` on first enable, `deduplicationInterval`, the CI check), aggregated status, deletion through the claim finalizer, ValidatingAdmissionPolicies in the cozystack-controller package, migration 72. Extra charts do not change. Docs move to `core`.
2. **Release N+1:** the old format fallbacks are removed.
3. **Then the follow-up:** extra chart logic in Go, root as a regular tenant, the hierarchy out of namespace names.

## Open questions

None left. The earlier ones (aggregated status, module defaults, the schema vs `values.yaml` check, `applicationDefaults` for modules, the tenant admin's SeaweedFS right) are settled in [Design](#design) and [Security](#security).

## Alternatives considered

**Where module settings live**

- *Fields on the Tenant next to the module, as in cozystack/cozystack#5582 and #5583.* A second writer of the same values: the Tenant writes part of the settings into the `-system` release past the module application, the application writes the rest. Rejected: two places for one thing.
- *Settings only in the module application.* Enable, wait, configure stays: the application does not exist while the flag is off, and it cannot be created in advance because it would collide by name with the HelmRelease the tenant chart creates.
- *Keep both places and refuse module edits in paths owned by the Tenant, based on an annotation.* Server-side apply does not help here: the apps API does not store `managedFields` for applications (the field is empty on a cluster), field ownership is recorded only on the HelmRelease. The result would be a home-made lock, a new pattern, and still two places.
- *Everything on the Tenant, inline values through the tenant chart, no new objects.* Solves the two places, but keeps the logic in templates and the namespace in the tenant name.
- *`spec.monitoring: {enabled: true, ...}` instead of the flag and `spec.modules`* (precedent: `addons.<x>.enabled` in the Kubernetes application), and *`modules` at the top level of the object next to `spec`* (precedent: `data` in ConfigMap). The first breaks clients that send the boolean, the second changes the shared `Application` type. Deferred; the shape can be revisited separately, storage does not depend on it.

**How the tenant is stored**

- *A composite Tenant projection over N+1 HelmReleases* (the tenant release and the module releases). Storage does not change and no migration is needed, but the API has to be able to create a module HelmRelease before the chart does, build `resourceVersion` and watch from several objects, and survive a partial write. Rejected: the API starts orchestrating and waiting.
- *Tenant as a CRD with no projection.* Breaks the "every application is a write in the apps API" model; the projection keeps it for clients.

**Namespace name**

- *Deterministic `tenant-<hash(parent, name)>`.* etcd would guarantee uniqueness, but the name is not compatible with how names are parsed today. Rejected in favour of `generateName` with a compatible suffix: with a separate TenantClaim, etcd already guarantees the request name is unique. Flat names without hierarchy are in the follow-up, after consumers stop parsing the name.
- *Keep Tenant only in `apps.cozystack.io`.* Less surface, but a kind that is no longer backed by a HelmRelease stays in the "application is a chart" group. Rejected: the primary kind moves to `core`, apps stays for compatibility.

**Where the logic lives**

- *Keep the namespace and cleanup in the tenant chart, give the controller only the binding.* The claim/allocation model stays half done: the allocation does not own the namespace it is, and the deletion order is held by a pre-delete Job with no guarantee that children and modules are gone before the namespace. Rejected.
- *Move all rendering to Go, including RBAC, NetworkPolicy, quotas and Keycloak groups.* These templates have no computation and no `lookup`; moving them only adds volume and the risk of diverging from today's render. Rejected: rendering stays in charts, Go gets what a chart cannot do: waiting, inheritance, deletion order.
- *Move the `packages/extra` logic to Go right away.* Deferred to the follow-up: here the extra charts do not change, so phase 1 does not touch module rendering.
- *Modules as applications ordered on their own.* Labels and inheritance would have to be computed from the existence of the application, and a tenant would order a module as a separate object. Rejected: a module is what the parent gives, and its place is on the tenant.

---

<!--
Inspired by KubeVirt enhancement proposals
(https://github.com/kubevirt/enhancements) and Kubernetes Enhancement
Proposals (KEPs).
-->
