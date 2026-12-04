# Per-tenant application availability

- **Title:** `Restrict which application kinds a tenant can create, and show it in the console`
- **Author(s):** `@ajaykumarmandapati`

## Overview

A service provider running Cozystack sells managed services per product: one customer buys Postgres and Redis, another also buys Kafka. Today every tenant can create every application kind, and the console offers every kind to every tenant.

This proposal adds a list of allowed application kinds to the Tenant, enforced by RBAC: in a restricted tenant, `create` is granted only for the kinds on the list. The default, `["*"]`, allows every kind, so existing tenants keep exactly the permissions they have today. A child tenant can only narrow its parent's list. The console asks Kubernetes, through `SelfSubjectAccessReview`, which kinds the user may create, and greys out or hides the others. A platform migration puts the new bindings in place before the old grants are removed, so no user loses `create` during the upgrade.

The platform names no application in any of this. Each application's chart ships the role that allows creating its kind, the tenant chart binds roles by the kinds in the list, and the console asks the API server.

Feature request: [cozystack/cozystack#5138](https://github.com/cozystack/cozystack/issues/5138).

## Scope and related proposals

- [Splitting Cozystack into the platform and catalogs (community#106)](https://github.com/cozystack/community/pull/106), draft. It moves tenant roles for application kinds out of the central list in `cozystack-basics` into each `*-rd` chart, through aggregation labels (item "Tenant roles for application kinds come from the `*-rd` charts" in [cozystack#4982](https://github.com/cozystack/cozystack/issues/4982)). This proposal builds on that move and adds one convention to it: the create rule for a kind ships as its own ClusterRole with a known name. It can land together with that item or after it.
- [Platform design principles (community#140)](https://github.com/cozystack/community/pull/140), draft. Principle 1, "the platform does not name applications", shapes this design: there is no list of always-allowed kinds anywhere in the platform.
- [Fold `extra` into `apps` (community#39)](https://github.com/cozystack/community/pull/39), draft. Its `visibility` field hides a kind for the whole cluster. This proposal is the per-tenant counterpart; both can coexist (a cluster-hidden kind is never shown, a kind not allowed in a tenant is greyed out or hidden for that tenant).
- [cozystack/cozystack#752](https://github.com/cozystack/cozystack/issues/752) (quotas per tenant) limits how much a tenant can use, not which products.

## Decisions

## Context

### Who can create applications today

Tenant permissions are aggregated ClusterRoles in `packages/system/cozystack-basics/templates/clusterroles.yaml`, bound in each tenant namespace by `packages/apps/tenant/templates/tenant.yaml`. Three of them grant `create` on application kinds:

| Role | Bound to | Grants on `apps.cozystack.io` |
| --- | --- | --- |
| `cozy:tenant:base` (into `cozy:tenant`) | the ServiceAccount of the tenant and of every ancestor tenant | `*` on `*` |
| `cozy:tenant:admin:base` (into `cozy:tenant:admin`) | `admin` and `super-admin` groups of the tenant and its ancestors | `create`, `update`, `patch`, `delete` on a fixed list of plurals (`postgreses`, `kafkas`, ...), not including `tenants` |
| `cozy:tenant:super-admin:base` (into `cozy:tenant:super-admin`) | `super-admin` groups of the tenant and its ancestors | `*` on `*` |

RBAC is additive and bound per namespace, so none of these can withhold one kind from one tenant. `cozystack-api` authorizes through the standard delegated authorizer, so these roles are what decides a request, and what `SelfSubjectAccessReview` and `kubectl auth can-i` report.

Tenant modules (`Info`, `Etcd`, `Ingress`, `Monitoring`, `SeaweedFS`) are not created by tenant users through the API. The tenant chart renders their HelmReleases from its own values (`packages/apps/tenant/templates/monitoring.yaml` and siblings), and Flux applies them. They are outside the reach of tenant RBAC, so a restriction on tenant RBAC does not affect them.

### What the console shows today

The console sidebar and the marketplace list every `ApplicationDefinition` in the cluster that is not a module (`useConsoleSidebarSections` in `packages/system/dashboard/images/console/apps/console/src/routes/sidebar-sections.tsx`, and `routes/MarketplaceList.tsx`), the same for every tenant. The Admin sidebar already gates areas on `SelfSubjectAccessReview` (`hooks/useClusterUsageAccess.ts`, `hooks/useBackupClassAdminAccess.ts`, through `useSelfSubjectAccessReview` in `packages/k8s-client`).

### Precedent for an inherited tenant list

`allowedSchedulingClasses` on the Tenant is a list the parent sets for a child, passed down through `_namespace` in `packages/apps/tenant/templates/namespace.yaml`, which a child cannot widen. This proposal follows the same shape.

### The problem

> We sell Postgres and Redis to customer A. Customer A logs in, sees Kafka, ClickHouse, Kubernetes and virtual machines in the sidebar, and can deploy all of them. We find out from the bill.

- A provider cannot keep a tenant to the products it bought.
- The customer sees products it cannot buy without talking to sales, with no hint that it would have to.
- Workarounds act at the wrong layer. We run a Kyverno policy that denies the HelmRelease `cozystack-api` writes for a kind that is not in a per-tenant ConfigMap. It enforces the restriction, but `kubectl auth can-i` and the console still say "allowed", the customer only learns at the failed deploy, and the policy has to carry its own list of tenant modules to exempt, because it sees every HelmRelease.

## Goals

- A provider can set, per tenant, which application kinds the tenant's users may create. The default allows every kind, today's behaviour.
- A child tenant can create only kinds its parent's list allows, whatever its own list says.
- A user of a restricted tenant gets `403 Forbidden` when creating a kind that is not allowed, from the API, `kubectl` and the console alike, and `kubectl auth can-i create <plural>.apps.cozystack.io` answers `no`.
- Applications that already exist keep running and can still be read, changed and deleted after their kind leaves the list.
- The console shows which kinds the user may create, using `SelfSubjectAccessReview` only, so it also reflects any other way a provider restricts RBAC.
- No platform component, chart or test names an application kind.
- Permissions in an unrestricted tenant are unchanged, during the upgrade as well as after it.

### Non-goals

- Quotas on how many applications of a kind a tenant may run ([cozystack#752](https://github.com/cozystack/cozystack/issues/752), [tenant quotas as reservation limits](../tenant-quota-reservation/README.md)).
- Hiding a kind for the whole cluster ([community#39](https://github.com/cozystack/community/pull/39)).
- Restricting options inside an application (versions, presets, storage classes).
- Billing, plans or a product catalogue. The list is the enforcement point a billing system writes to; how it is kept in sync is up to the provider.
- Restricting who can create sub-tenants. `Tenant` is the platform's own kind and not part of the list (see [Design §4](#4-sub-tenants)).
- Removing or stopping applications when their kind leaves the list.

## Design

### 1. Tenant field

The Tenant application gets a field next to `allowedSchedulingClasses` in `packages/apps/tenant/values.yaml`:

```yaml
## @param {[]string} allowedApplications - Application kinds users of this tenant may create, for example [Postgres, Redis]. ["*"] allows every kind; an empty list allows none. A child tenant is limited to the kinds its parent allows. Applications that exist keep running when their kind is removed.
allowedApplications: ["*"]
```

A restricted tenant sets the kinds it bought:

```yaml
allowedApplications: [Postgres, Redis]
```

- `["*"]` is the default and allows every kind. Existing Tenants get it from the chart default, and new ones from the schema default that `cozystack-api` applies, so the field is visible on every Tenant.
- `[]` allows no kind.
- Otherwise, entries are `ApplicationDefinition` kinds (`spec.application.kind`). A kind that is not installed is allowed in the list and grants nothing until it is installed, so a provider can prepare a list before a catalog is connected.
- A list that mixes `"*"` with kinds is rejected by the chart.

The default is `["*"]`, not an empty list meaning "every kind". The values schema generator defaults list parameters to `[]`, so an unset field cannot be told apart from an empty one, and the two existing tenant-facing lists already disagree on what empty means: `allowedSchedulingClasses: []` allows no class, Harbor's `managementWhitelist: []` allows every address. With `["*"]`, an empty list means what it says, `"*"` means "all" as it does in RBAC rules, and a sync bug that empties a tenant's list takes products away instead of granting all of them (see [Security](#security)).

The Tenant object of a tenant lives in its parent's namespace, so a tenant's own users cannot change their list. Who may set it is whoever may update Tenants in the parent namespace, as for every other Tenant field.

### 2. Inheritance

The tenant chart computes the effective list and publishes it to children through `_namespace`, as it does for `allowedSchedulingClasses`:

| Parent effective list | Child `allowedApplications` | Child effective list |
| --- | --- | --- |
| `["*"]` | `["*"]` | `["*"]` (every kind) |
| `["*"]` | `[A, B]` | `[A, B]` |
| `[A, B]` | `["*"]` | `[A, B]` |
| `[A, B]` | `[B, C]` | `[B]` |
| `[A, B]` | `[]` | `[]` |

The effective list is the intersection of the tenant's own list and its parent's, with `"*"` standing for every kind. The root tenant has no parent, so its own list is its effective list. Unlike `allowedSchedulingClasses`, which a parent passes down unchanged, a reseller tenant can narrow the list further for its own sub-tenants.

### 3. RBAC

Create is separated from the other verbs, so it can be bound per kind.

**Each kind ships its create role.** With the [cozystack#4982](https://github.com/cozystack/cozystack/issues/4982) item, each `*-rd` chart ships the tenant rules for its own kind. This proposal asks that the `create` rule ship as a ClusterRole of its own, named from the kind and rendered in the same template as the `ApplicationDefinition`, so the two cannot disagree:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: cozy:application:create:postgres   # lowercase of spec.application.kind
  labels:
    rbac.cozystack.io/aggregate-to-tenant-create: "true"
rules:
- apiGroups: ["apps.cozystack.io"]
  resources: ["postgreses"]
  verbs: ["create"]
```

The other verbs for the kind (`get`, `list`, `watch`, `update`, `patch`, `delete`) ship as planned in #4982, aggregated into the tenant roles, and are bound in every tenant as today. The name `cozy:application:create:<lowercase kind>` and the label become part of the RBAC contract between the platform and catalogs (#106), and the `cozypkg init` scaffold ships the role.

**The platform roles lose `create`.** In `cozystack-basics`:

- `cozy:tenant:admin:base` no longer grants `create` on application kinds (after #4982 it lists no kinds at all).
- `cozy:tenant:base` and `cozy:tenant:super-admin:base` grant every verb but `create` on `apps.cozystack.io` `*`, plus `create` on `tenants`.
- Two new ClusterRoles carry the create grants that are bound only in unrestricted tenants (effective list `["*"]`):
  - `cozy:tenant:create`: aggregates every role labelled `rbac.cozystack.io/aggregate-to-tenant-create`, that is, the per-kind create roles.
  - `cozy:tenant:create-any`: `create` on `apps.cozystack.io` `*`, what super-admins and the tenant ServiceAccounts have today.

**The tenant chart binds by the effective list.** In `packages/apps/tenant/templates/tenant.yaml`:

| Subjects | Unrestricted tenant (`["*"]`) | Restricted tenant |
| --- | --- | --- |
| `admin` level and above | `cozy:tenant:create` | `cozy:application:create:<kind>` for each kind in the effective list |
| `super-admin` level, tenant and ancestor ServiceAccounts | `cozy:tenant:create-any` | `cozy:application:create:<kind>` for each kind in the effective list |

Subjects come from the existing `cozy-lib.rbac.subjectsForTenantAndAccessLevel` helper. In an unrestricted tenant, the effective permissions are the same as today's: admins create the kinds whose charts ship a create role, super-admins and ServiceAccounts create anything. In a restricted tenant, nobody bound through the tenant chart can create a kind outside it. That includes the groups and ServiceAccounts of ancestor tenants, so the list holds for a reseller acting inside its customer's namespace as well. Cluster administrators are not bound through the tenant chart and are not affected.

A RoleBinding to a ClusterRole that does not exist is valid and grants nothing, so a kind in the list without an installed role stays not creatable until its catalog is connected, without errors.

### 4. Sub-tenants

`Tenant` is the platform's own kind, not a catalog application, and its create rule stays in the platform roles (`tenants` above). It is not affected by the list: a sub-tenant inherits the list and can only narrow it, so creating one never makes another kind available. Restricting who may create sub-tenants is a separate question (see [Non-goals](#non-goals)).

### 5. Console

For each entry in the console sidebar and the marketplace, the console runs a `SelfSubjectAccessReview` for `create` on `<plural>.apps.cozystack.io` in the current tenant namespace, with `useSelfSubjectAccessReview` as the Admin portal does. Results are cached per namespace for the session.

- An entry the user may not create is shown greyed out with a tooltip, and its Deploy button is disabled. Existing instances of that kind are listed and usable as before.
- A dashboard value chooses between `disabled` (greyed out, the default) and `hidden`. Greyed out lets a provider upsell.
- The tooltip text is a dashboard value next to the branding values, for example "Contact sales to add this product".
- While a review is pending or fails, the entry is shown as allowed: the API enforces the restriction regardless, and the sidebar must not flicker or lock a user out on a slow request. This is the opposite of the Admin portal hooks, which gate access to an area rather than a hint.

Because the console only asks Kubernetes, this part is useful on its own: it reflects any RBAC a provider writes, before or without the Tenant field.

## User-facing changes

- **Tenant:** a new optional `allowedApplications` field, shown in the Tenant form.
- **Console:** entries for kinds the user may not create are greyed out with a tooltip, or hidden, depending on a dashboard value. New dashboard values for the mode and the tooltip text.
- **API and kubectl:** creating a kind outside the effective list returns `403 Forbidden`; `kubectl auth can-i` reports it.
- **Catalog authors:** a kind ships `cozy:application:create:<lowercase kind>`; the `cozypkg init` scaffold generates it. Without it, the kind cannot be allowed in a restricted tenant, and tenant admins cannot create it in unrestricted ones, which is already the case today for kinds outside the list in `cozy:tenant:admin:base`.
- **Docs:** a section on per-tenant application availability in the tenant documentation.

## Upgrade and rollback compatibility

**Existing tenants** get `allowedApplications: ["*"]` from the chart default and are bound to `cozy:tenant:create` and `cozy:tenant:create-any`, so their effective permissions do not change. Tenant objects are not migrated.

**Ordering.** `cozystack-basics` removes `create` from the base roles, and the tenant charts add the bindings that grant it back. If `cozystack-basics` upgrades first, users lose `create` until their tenant reconciles. A split across two releases does not avoid that on its own, because a cluster can upgrade across several releases in one step, with the migrations of every release in between run in order. The release that removes `create` therefore ships a platform migration. The migration hook runs `pre-upgrade`, before any component chart changes version, and for every tenant namespace the migration:

1. creates the RoleBinding `cozy:tenant:create`, with the subjects of that namespace's existing `cozy:tenant:admin` binding;
2. creates the RoleBinding `cozy:tenant:create-any`, with the subjects of the existing `cozy:tenant:super-admin` and `cozy:tenant` bindings;
3. labels and annotates both with the Helm ownership metadata of the tenant's release (`app.kubernetes.io/managed-by: Helm`, `meta.helm.sh/release-name`, `meta.helm.sh/release-namespace`), so the tenant chart adopts them on its next upgrade instead of failing on an existing object, as earlier migrations have done for objects a chart takes over;
4. leaves a binding that already exists unchanged, so a second run is a no-op.

Copying subjects from the live bindings keeps the migration from restating the subject rules in `cozy-lib`: the new bindings have exactly the subjects that hold `create` today. The ClusterRoles they refer to, and the removal of `create` from the base roles, ship in the same `cozystack-basics` release, which Helm applies as one. A user therefore holds `create` throughout: before `cozystack-basics` upgrades through the old base roles, after it through the migrated bindings, whatever order the charts reconcile in and however many releases the cluster skips. At upgrade time every tenant is unrestricted, because the field does not exist yet, so the migration needs no per-kind bindings.

**Turning restrictions off** does not need a downgrade: setting a tenant's list back to `["*"]` binds it to the unrestricted roles again on its next reconcile.

**Downgrade.** Platform migrations only run forward (the hook runs when the stored version is lower than the target), and there is no migration that removes the bindings. What a downgrade does depends on which step it crosses (see [Rollout](#rollout)):

- Crossing only the Tenant field step lands on a platform that has the split roles and the migrated bindings, but no field. Tenants are bound as unrestricted, so restrictions stop applying, and nobody loses access.
- Crossing the role step as well restores `create` in the base roles. The bindings the migration left refer to ClusterRoles the older platform does not have and grant nothing.

In both cases a downgrade lifts every restriction, because older code cannot enforce a field it does not know. A provider that depends on the restriction should not downgrade across the field step, and should expect restricted tenants to regain `create` on every kind if it does. Shipping the field one release after the roles keeps the most likely rollback, of the newest release only, from touching permissions at all.

## Security

- **New tenant-supplied input:** `allowedApplications` is set on the Tenant object, which lives in the parent's namespace. A tenant cannot change its own list. A parent can only narrow what it was given, because the chart intersects with the parent's effective list.
- **New RBAC surface:** two platform ClusterRoles and one ClusterRole per kind, all of which grant only `create` on `apps.cozystack.io`. No component gains the right to write RBAC objects at runtime: the roles are shipped by charts that Flux applies, not generated by a controller, so no controller needs `escalate` or `bind`. The upgrade migration creates RoleBindings once, with the migration hook's existing `cluster-admin` binding, and only binds subjects that already hold the same `create` grant through the base roles.
- **Role names come from kinds:** a list entry becomes part of a RoleBinding's `roleRef` name. The chart lowercases the entry and validates it against the `ApplicationDefinition` kind format, so an entry cannot reference an unrelated ClusterRole. A catalog that names a role `cozy:application:create:<kind>` for a kind it does not own could grant `create` on other resources to restricted tenants that allow that kind; the role rules are only `create` on `apps.cozystack.io`, and connecting a catalog is a cluster-administrator action already trusted with more than this. Whether `cozystack-api` should refuse an `ApplicationDefinition` whose create role grants anything else is an [open question](#open-questions).
- **Empty list fails closed:** `[]` allows no kind and `["*"]` must be written explicitly, so an integration that clears a tenant's list by mistake removes products instead of granting every kind. With an empty list meaning "every kind", the same mistake would open the whole catalogue without any visible change on the Tenant.
- **No fail-open path at runtime:** the restriction is RBAC, evaluated by the authorizer on every request. Unlike an admission webhook, it has no failure policy that could let a create through while a component is down.

## Failure and edge cases

- **Kind removed from the list** while instances exist: they keep running; `get`, `update`, `patch` and `delete` still work; only new instances are refused.
- **Kind in the list but not installed:** the RoleBinding refers to a missing ClusterRole and grants nothing; the kind becomes creatable when its catalog is connected, without a tenant reconcile.
- **Catalog connected without a create role** for its kind: the kind cannot be created in restricted tenants, nor by admins in unrestricted ones (as today). Super-admins in unrestricted tenants can still create it through `cozy:tenant:create-any`.
- **Child lists a kind its parent does not allow:** the intersection drops it; the child's form shows its own list, and the effective list is visible in the child's namespace values.
- **Parent narrows its list** after a child was created: the child's effective list narrows when the child's tenant chart next renders with the new `_namespace` values, the same path by which `allowedSchedulingClasses` and the other inherited values reach a child today. Until then the child keeps the wider bindings.
- **Empty list** (`allowedApplications: []`): no kind can be created; existing applications keep running.
- **`"*"` mixed with kinds** (`["*", Postgres]`): the tenant chart fails to render with a message naming the field; the tenant keeps its previous bindings, and Flux reports the error on the tenant's HelmRelease.
- **Migration runs on a tenant whose release is not Ready:** the bindings are created anyway, since their subjects come from live bindings, and adopted when the release next upgrades.
- **Kind name with different case** (`postgres` vs `Postgres`): entries match `spec.application.kind` case-insensitively, since role names are lowercased anyway.
- **Console review pending or failed:** the entry is shown as allowed; a create the API refuses returns the usual 403 error.
- **Applications created by the platform** inside a tenant (tenant modules, applications rendered by another application's chart): created by Flux or a controller, not through tenant RBAC, so not affected.

## Testing

- **Tenant chart (helm-unittest, in `packages/apps/tenant`):** bindings for an unrestricted tenant, a restricted one, an empty list, a list inherited from the parent and one narrowed by the child; `"*"` mixed with kinds is rejected; an entry that is not a valid kind name is rejected; subjects per access level match the table in [Design §3](#3-rbac). The tests use fixture kinds, not in-tree applications.
- **Each `*-rd` chart (helm-unittest, in that chart):** renders `cozy:application:create:<kind>` whose kind and plural match its own `ApplicationDefinition`, from the same values. One test per chart, in the chart's own package.
- **Console (unit, with mocked `SelfSubjectAccessReview`):** an entry with a denied review is disabled or hidden according to the dashboard value; pending and failed reviews show as allowed; the tooltip text comes from configuration.
- **e2e:** a tenant restricted to one kind; creating another kind through `cozystack-api` returns 403 and creates no HelmRelease; `kubectl auth can-i` agrees; an existing instance of a removed kind can be updated and deleted; a child tenant's wider list is narrowed to the parent's.
- **Upgrade e2e:** install the previous release with a tenant and an admin in it, upgrade, and assert the admin can create an application of every kind it could before, and that the tenant chart adopted the migrated bindings (its next upgrade succeeds and they carry the release's ownership). Run the migration twice and assert nothing changes.

## Rollout

1. **Console:** `SelfSubjectAccessReview` per entry, with the `disabled`/`hidden` value and the tooltip text. No API change; useful with any RBAC a provider writes. Can ship before the rest.
2. **Roles:** per-kind create roles in every in-tree `*-rd` chart, `cozy:tenant:create` and `cozy:tenant:create-any`, `create` moved out of the base roles, the tenant chart binding the two new roles everywhere, and the upgrade migration that creates those bindings first. No behaviour change. Lands with, or after, the #4982 item that moves kind roles into the `*-rd` charts. The scaffold and the catalog contract in #106 gain the create role.
3. **Tenant field:** `allowedApplications` with the `["*"]` default, inheritance through `_namespace`, per-kind bindings, Tenant form, documentation. In a release after step 2, so that rolling back the newest release does not touch the role split (see [Upgrade and rollback compatibility](#upgrade-and-rollback-compatibility)).

## Open questions

- **Role contract check.** Should `cozystack-api` or the ApplicationDefinition reconciler report an `ApplicationDefinition` whose `cozy:application:create:<kind>` role is missing, or grants anything other than `create` on the kind's own plural? A status condition would make a catalog mistake visible without anyone reading RBAC.
- **One review per kind or one rules review.** `SelfSubjectRulesReview` answers for every kind in one request, but is documented as incomplete for non-RBAC authorizers. The proposal uses one cached `SelfSubjectAccessReview` per kind; reviewers may prefer the other.
- **Field name.** `allowedApplications` matches `allowedSchedulingClasses`; the feature request used `applications.allow`.

## Alternatives considered

**Enforcement point**

- **Admission check on a namespace annotation**, as `allowedSchedulingClasses` is enforced: the tenant chart writes the effective list to the namespace and `cozystack-api` refuses a create outside it. Simpler RBAC, and no per-kind roles. Rejected because `SelfSubjectAccessReview` and `kubectl auth can-i` would still answer "allowed", so the console would need a second, Cozystack-specific way to learn the list, and every other client would learn it only from the failed create.
- **Kyverno or another policy engine on the HelmRelease** that `cozystack-api` writes (what we run today). Works without platform changes, but has the same visibility problem, depends on an optional component with a failure policy, and has to carry its own list of kinds to exempt (tenant modules), which is exactly the application-specific exception the platform should not hold.
- **One create role per tenant, generated by a controller** from the list and the `ApplicationDefinitions`. Avoids the per-kind naming contract, but gives a controller the right to write RBAC with `escalate`, and makes a tenant's permissions depend on a reconcile that can lag.

**Shape of the field**

- **Empty list means every kind**, as Harbor's `managementWhitelist` does. Fits the schema generator's `[]` default without a sentinel, but leaves no way to say "no kind", and makes an emptied list grant everything (see [Security](#security)).
- **A nullable list, or a separate `restrictApplications` boolean**, to tell unset from empty. The nullable list does not survive the schema generator's `[]` default, and a boolean adds a second field that has to agree with the first. `["*"]` says the same in one field.

**Upgrade ordering**

- **Remove `create` from the base roles one release after adding the bindings.** Breaks on a cluster that upgrades across both releases in one step, which the migration runner supports.
- **Rely on reconcile order** (tenant charts before `cozystack-basics`). Tenants are many independent HelmReleases reconciled by Flux; there is no ordering to rely on, and a single failed tenant release would leave its users without `create`.

**Exceptions**

- **A fixed list of always-allowed kinds** (tenant modules and `Tenant`), as in the original feature request. Rejected: it names applications in the platform, and RBAC does not need it, since tenant modules are not created through tenant RBAC.
- **An `ApplicationDefinition` field marking a kind as exempt.** Not needed for the same reason; could be added later if a catalog kind ever has to be creatable in every tenant.

**Console**

- **Filtering `ApplicationDefinitions` per tenant on the server.** Requires the console or `cozystack-api` to know the list, and does not reflect other RBAC. `SelfSubjectAccessReview` keeps the console generic.
- **Hide only, no greyed-out mode.** Simpler, but removes the upsell path providers asked for. Both modes are kept, with greyed out as the default.

---

<!--
Grounded in cozystack main @ ef8e078 (2026-12-04): packages/system/cozystack-basics/templates/clusterroles.yaml,
packages/apps/tenant/templates/{tenant.yaml,namespace.yaml,monitoring.yaml}, packages/apps/tenant/values.yaml,
packages/library/cozy-lib/templates/_rbac.tpl, packages/system/*-rd/, packages/system/cozystack-controller/templates/rbac.yaml,
pkg/cmd/server/start.go, internal/lineagecontrollerwebhook/webhook.go,
packages/system/dashboard/images/console/apps/console/src/{routes/sidebar-sections.tsx,routes/MarketplaceList.tsx,hooks/useClusterUsageAccess.ts}.
-->
