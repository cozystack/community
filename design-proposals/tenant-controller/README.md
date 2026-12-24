# Tenant controller, phase 2

- **Title:** `Tenant controller, phase 2: module logic in Go, tenant-root as a regular tenant, hierarchy out of namespace names`
- **Author(s):** `@kvaps`

<!-- Proposal status and dates come from the PR and Git history.
     See README.md#proposal-status-and-dates in the parent directory. -->

> This is a skeleton. It builds on [Tenants as claims and allocations](../tenant-claims/README.md) (phase 1) and does not stand without it. Sections marked TODO are not filled in yet.

## Overview

Phase 1 introduces TenantClaim and TenantAllocation and gives the controller the tenant namespace, `cozystack-values`, module releases and deletion. It leaves three things as they are: the logic inside the extra charts, the special handling of `tenant-root`, and the hierarchy encoded in namespace names. This proposal removes all three, and that makes it possible to move a tenant to another parent. It also adds a new primary kind, `tenants.core.cozystack.io`.

TODO: two paragraphs for a reader who stops here.

## Scope and related proposals

- [Tenants as claims and allocations](../tenant-claims/README.md) is phase 1 and has to land first.
- [Fold `extra` into `apps`](https://github.com/cozystack/community/pull/39) is a related proposal with a different approach to tenant modules.
- [Tenant quotas as reservation limits](../tenant-quota-reservation/README.md) builds quota pools from the tenant hierarchy. Section (d) changes where that hierarchy comes from.
- Open pull requests in cozystack/cozystack touch files listed in section (d): #5402, #5729, #5731, #5582, #5525, #5595, #5629. Not analysed yet. TODO: go through each one and note the overlap.

## Decisions

## Context

Everything below is the state after phase 1.

- The extra charts in `packages/extra/*` contain logic, not only rendering: `cutToShape`, `childValueShape` and key checks in monitoring, `lookup` calls (9 in seaweedfs, 2 in ingress), cleanup hooks in monitoring, seaweedfs, etcd and gateway.
- `tenant-root` is special. Its namespace and `cozystack-values` are rendered by `cozystack-basics`, and the modules root gets are set by the platform values `ingress.rootEnabled`, `seaweedfs.rootEnabled` and `monitoring.rootEnabled` in `packages/core/platform/values.yaml` (lines 872, 880, 897). They have to be kept in sync with `Tenant/root` by hand.
- The tenant hierarchy is encoded in the namespace name, and nine consumers split that name on dashes (section (d)).

### The problem

TODO: write it in the user's voice. Starting points:

- a module's logic cannot be changed in Go while it is spread across an extra chart template;
- root is the only tenant whose modules are not enabled on the Tenant;
- the namespace name grows with depth, and a tenant cannot move to another parent without renaming its namespace.

## Goals

- Module logic (values derivation, `lookup`, cleanup) runs in Go. Extra charts only render, up to the point where they can be dropped.
- `tenant-root` is a regular tenant: its modules are set only on `Tenant/root`.
- No consumer derives the hierarchy from a namespace name.
- New tenants get flat names `tenant-<hash>` of fixed length.
- **A tenant can be moved to another parent** without renaming its namespace.
- The primary Tenant kind is `tenants.core.cozystack.io`. `tenants.apps.cozystack.io` stays for compatibility.

### Non-goals

- Rendering of RBAC, NetworkPolicy, quotas and Keycloak groups stays in the `apps/tenant` chart.
- TODO.

## Design

### (a) Extra chart logic in Go

A module is a row in the controller's `Modules` table. Phase 2 adds three functions to the row: `Values` derives the values of the system release, and `lookup` calls move here since the controller can read the cluster itself and put the result into values; `Cleanup` replaces the cleanup hook with a finalizer on the module HelmRelease; `Children` lists the child releases cleanup waits for. Once a module has no logic left in its chart, the extra chart can go and the controller renders the system release directly.

For Monitoring this is built as a prototype, branch [`feat/tenant-allocation-phase2`](https://github.com/cozystack/cozystack/tree/feat/tenant-allocation-phase2) in cozystack/cozystack, head `6340f4e447`:

- values derivation for `monitoring-system` (`cutToShape`, checks of `inlineScrapeConfig`, `externalLabels` and `grafana.ini` keys) is in `internal/controller/tenantclaim/monitoring.go`. The API runs the same derivation when a Tenant is written, so a bad key is refused at once with the field name;
- the post-delete cleanup Job with its ServiceAccount, Role and RoleBinding is replaced by the finalizer `internal.cozystack.io/tenantmodule-cleanup` (`cleanup.go`);
- cleanup waits until `monitoring-system` is gone. Without that, cert-manager issued `grafana-ingress-tls` again right after deletion. The old hook had the same race.

Verified on a test cluster: the Go derivation produced the same values the template had rendered on the cluster for two tenants, a new tenant got `monitoring-system` with the requested sizes on its first revision, and disabling the module removed the VictoriaMetrics and VictoriaLogs volumes and the TLS secrets.

TODO: plan for the other modules (seaweedfs with its `lookup` calls is the heaviest) and the order.

### (b) What is left of the tenant chart logic

After phase 1 the `apps/tenant` chart keeps quotas, LimitRange, NetworkPolicy, RBAC and Keycloak groups. Rendering stays in the chart. Only what these templates compute from the namespace name or read from the cluster moves to Go, and that overlaps with section (d).

TODO: inventory of what is computed in `networkpolicy.yaml`, `tenant.yaml` and `quota.yaml`.

### (c) tenant-root as a regular tenant

- Root's modules are set only on `Tenant/root`. The platform values `monitoring.rootEnabled`, `ingress.rootEnabled` and `seaweedfs.rootEnabled` are removed from Platform by a migration that moves their values into `Tenant/root`.
- The `tenant-root` namespace and its `cozystack-values` are created by the controller, not by `cozystack-basics`.
- The controller also computes the `monitoring-external-services` redirects (today in `cozystack-basics`, see `packages/system/cozystack-basics/tests/monitoring-external-services_test.yaml`).
- Host, vGPU and the Gateway publishing namespace stay platform facts and come from `_cluster`.
- Root stays protected from deletion.

Open: install order. The controller has to create the `tenant-root` namespace before platform releases are installed into it.

TODO: before and after YAML for Platform and `Tenant/root`.

### (d) Hierarchy out of names, then flat `tenant-<hash>`

Today nine consumers split the namespace name on dashes:

| Where | What it does |
| --- | --- |
| `packages/apps/tenant/templates/_helpers.tpl:2` | `splitList "-" .Release.Name`, tenant name from the release name |
| `packages/apps/tenant/templates/_helpers.tpl:29`, `:98` | `splitList "-"`, the ancestor chain |
| `packages/apps/tenant/templates/namespace.yaml:24` | tenant host from the last name segment |
| `packages/apps/tenant/templates/networkpolicy.yaml:105` | `splitList "-" .Release.Namespace` |
| `packages/apps/tenant/templates/tenant.yaml:20` | `splitList "-" .Release.Namespace`, RBAC along the chain |
| `packages/library/cozy-lib/templates/_rbac.tpl:30` | `allParentTenantsAndThis`, used by `apps/postgres` |
| `internal/controller/tenantquota/pool.go:74` | `strings.Split(ns, "-")`, quota pools |
| `pkg/registry/apps/application/quota.go:300` | `strings.Split(ns, "-")`, quotas on write |
| `pkg/registry/apps/application/gpu_pools.go:547` | `strings.LastIndex(ns, "-")`, GPU pools |
| `packages/system/cozystack-basics/templates/tenant-namespace-delete-policy.yaml:26` | `lastIndexOf("-")`, tenant and parent in the policy message (phase 1 moves this policy into the cozystack-controller package) |

`fluxshardoperator`, the operator's `package_reconciler` and the console only check the `tenant-` prefix. A separate breakage is `tenantNamespace(name)` in the console (`packages/system/dashboard/images/console/apps/console/src/lib/constants.ts:11`), which builds the namespace as `tenant-<name>`.

Plan:

1. Add an `ancestors` list to `TenantAllocation.status.context`: the chain of ancestor namespaces from the parent up to root.
2. Move all nine consumers to `ancestors`. Charts get it as a value passed by the controller, Go code reads it from the allocation.
3. Then switch new tenants to flat `generateName: tenant-`. Existing tenants keep their names.

What we get: the namespace name length no longer depends on depth, and the hierarchy becomes data that can change. Risks: quota pools and RBAC chains are both built from the hierarchy, so a mistake in `ancestors` gives a tenant someone else's budget or someone else's permissions.

**Moving a tenant to another parent.** The user changes the tenant's parent. The controller recomputes `spec.parent` of the allocation, the context, `ancestors`, namespace labels, the quota pool, RBAC and NetworkPolicy. The namespace name stays the same.

```yaml
# TODO: before and after YAML, which field the user sets to name the new parent
```

The hard parts are listed in [Open questions](#open-questions).

### (e) Primary kind: `tenants.core.cozystack.io`

After phase 1 the tenant is no longer "an application like any other": it is backed by a TenantClaim instead of a HelmRelease, and has its own REST and its own logic. So the primary kind becomes `tenants.core.cozystack.io`, next to the existing `tenantnamespaces`, `tenantmodules` and `tenantsecrets` in `core.cozystack.io`. It is served by cozystack-api as a projection onto TenantClaim, with the same schema the apps Tenant has.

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

Both kinds write into the same TenantClaim, so there is no second source: these are two addresses of one object, like different versions of one resource. Docs, examples, e2e and repository files move to `tenants.core.cozystack.io`; `tenants.apps.cozystack.io` stays for compatibility. This is new API surface. A kind in `core.cozystack.io` is close to permanent, so its schema is fixed the same as in apps, with no extensions of its own. When `tenants.apps.cozystack.io` can be removed is a separate decision.

## User-facing changes

TODO. Starting points: `*.rootEnabled` disappears from Platform, new tenants get `tenant-<hash>` names, tenants can be moved, the primary kind is `tenants.core.cozystack.io` and docs show it.

## Upgrade and rollback compatibility

TODO. Starting points: migration of `*.rootEnabled` into `Tenant/root`; handing the `tenant-root` namespace over from `cozystack-basics` to the controller (the same keep vs adoption trap as in phase 1); existing tenants are not renamed.

## Security

TODO. Starting points: moving a tenant changes RBAC and the quota pool, so who is allowed to do it; `ancestors` becomes a source of permissions.

## Failure and edge cases

TODO.

## Testing

TODO. The Monitoring prototype from section (a) is already verified on a test cluster.

## Rollout

TODO. Tentative order: (a) one module at a time, then (d) steps 1 and 2, then (c), then (d) step 3, then moving tenants. (e) does not depend on the others.

## Open questions

1. **Who may move a tenant.** It needs permissions on both the source and the target parent. How to express that.
2. **Quota re-accounting on move.** The tenant takes its reservations into the new parent's pool. What happens if the budget there is not enough.
3. **Modules inherited from the old ancestor.** For example, monitoring was provided by the old parent. After the move the label switches to the new provider. What happens to the data collected by the old one.
4. **Tenants with legacy names.** A name like `tenant-acme-dev` encodes the old hierarchy. Can such a tenant move at all, or does it stay where it is.
5. **Install order for root** (section (c)).

## Alternatives considered

- *Keep Tenant only in `apps.cozystack.io`.* Less surface, but a kind that is no longer backed by a HelmRelease stays in the "application is a chart" group. Rejected: the primary kind moves to `core`, apps stays for compatibility.

TODO. Other candidates: move RBAC and NetworkPolicy rendering to Go too (rejected in phase 1); keep the hierarchy in names and forbid moving; deterministic `tenant-<hash(parent, name)>`.

---

<!--
Inspired by KubeVirt enhancement proposals
(https://github.com/kubevirt/enhancements) and Kubernetes Enhancement
Proposals (KEPs).
-->
