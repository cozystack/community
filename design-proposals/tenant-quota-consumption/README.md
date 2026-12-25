# Tenant quota consumption: the declaration, the evaluator and its environment

- **Title:** `Tenant quota consumption: the declaration, the evaluator and its environment`
- **Author(s):** `@mattia-eleuteri`

## Overview

[Tenant quotas as reservation limits](../tenant-quota-reservation/README.md) (cozystack/community#48) makes what an application declares, not what its pods request, the measure of a tenant's quota. It fixed the evaluator's contract and left the shape of the declaration open. Phases 1 and 2 then built a shape on `main`: a CEL expression per quota key on each `ApplicationDefinition`, an evaluator in `pkg/reservation`, and declarations for four kinds. Review of the phase 3 pull requests (cozystack/cozystack#5397 and cozystack/cozystack#5401) found that shape wrong in four ways, and asked for this proposal before anything more is built on it.

This proposal fixes the shape. A declaration returns whole resource lists instead of one expression per hand-listed key, so every class an instance type carries, and every GPU class key, is reserved without the declaration naming it. A declaration states how big an application is and nothing else: the value rules a chart refuses move into the kind's schema, where the API server enforces the ones a kind lists, instead of being restated in CEL. A check in CI renders each chart and compares what it requests with what its declaration reserves, so the two cannot drift apart unnoticed. Presets move to one data file that the charts and the evaluator both read, and the Go copy of the preset table goes away. Pools are counted per resource, as `main` now does. The evaluator's interface is derived from the callers that will use it, which exist now as open pull requests.

## Scope and related proposals

- **Amends** [Tenant quotas as reservation limits](../tenant-quota-reservation/README.md): this proposal replaces its Appendix A sketch and the "Presets" part of its section 3, and settles what its section 2 left open. Its model (two limits, two owners; reservations as the accounting authority; the gate on every kind; retiring the namespace `ResourceQuota`) is unchanged. Where this text and #48 disagree, this text wins, and #48 gets a decision record pointing here once this is accepted.
- **Consumed by** [GPU classes and per-class budgets](../gpudevice/README.md), whose GPU keys (`<class>.gpuclass.cozystack.io/devices`) are ordinary keys of the gate (its section 5). The declaration shape here has to express them.
- **Blocks** cozystack/cozystack#5397 (admission gate) and cozystack/cozystack#5401 (controller). Both are rebased onto the implementation of this proposal, not merged before it.
- **Aligns with** cozystack/cozystack#5621 (per-resource pools, merged) and cozystack/cozystack#5402 (quota key spelling, open).
- **Deferred**: the per-kind overhead table of #48 section 2 stays as it is; only the mechanism that measures it is specified here.

## Decisions

No record under this proposal yet. It amends [Tenant quotas as reservation limits](../tenant-quota-reservation/README.md) (cozystack/community#48); the record that points from there to here is written under that proposal once this one is accepted.

## Context

### What `main` has today

- `ApplicationDefinition.spec.consumption` (`api/v1alpha1/applicationdefinitions_types.go`): `exempt`, ordered `let` bindings, and `resources`, a map from a fixed quota key to one CEL expression.
- `pkg/reservation`: `Compile` and `Evaluate`, environment functions `instanceType(name)`, `preset(name)`, `quantity(x)`, `fail(reason)`; `ClassifyInstancetype`, which resolves a `VirtualMachineClusterInstancetype` to class keys (`cpu`, `dedicated-cpu`, `memory`, `hugepages-<size>`, `overcommitted-memory`).
- Declarations for `vm-instance`, `vm-disk`, `kubernetes` and `kubernetes-nodes` (`packages/system/*-rd/cozyrds/*.yaml`).
- `hack/check-rd-consumption.sh` and `cmd/check-consumption`: render every `-rd` chart and evaluate each declaration on default values against the rendered instance types. It checks that a declaration compiles and evaluates, not that it is right.
- No caller of the evaluator. The admission gate (cozystack/cozystack#5397) and the controller (cozystack/cozystack#5401) are open and on hold.
- Tenant pools are per resource since cozystack/cozystack#5621 (`internal/controller/tenantquota/pool.go`, `pkg/registry/apps/application/quota.go`): a namespace draws each resource from its nearest ancestor that declares that resource.

### The problem

1. **Each declaration restates its chart, refusals included, and nothing keeps the two in step.** `vm-instance` is the clearest case. Its declaration rebuilds the chart's precedence between `instanceType` and a `resources` block, and copies three of the chart's refusals into CEL (`resourcesValid`, `partial`, the 1M memory floor) so that the gate refuses what the chart would refuse. A chart change that moves a refusal or a precedence rule leaves the declaration silently wrong. Nothing fails: `check-rd-consumption` evaluates defaults only, and the comparison against rendered pods that #48 section "Testing" asked for was never built.
2. **The class list is closed.** `ClassifyInstancetype` returns any `hugepages-<size>`, but a declaration names its keys one by one: `vm-instance` lists `hugepages-2Mi` and `hugepages-1Gi`. An instance type with 16Gi pages, or a class added later, classifies correctly and then reserves nothing, because no declaration names its key. The GPU proposal makes the same shape fail for a second reason: its keys carry a class name taken from the values (`<class>.gpuclass.cozystack.io/devices`), and a fixed key cannot.
3. **The evaluator's shape was fixed before it had a caller.** It merged with tests and no consumer. Its error contract, how a stored figure is trusted, and how pools sum it were settled later, inside the gate's own pull request, after many review rounds that a stated contract would have avoided.
4. **Presets exist twice.** cozystack/cozystack#5397 adds `pkg/reservation/presets.go`, a Go copy of cozy-lib's `_resourcepresets.tpl`. #48 section 3 wanted no copy, and suggested presets as environment objects to get there. The copy was a shortcut, and the only test that kept it in step lived in `pkg/reservation/shipped_test.go`, which `main` has since removed.

Two smaller problems sit next to these. The gate's pools are not per resource, so it would check a tenant against a different pool than `main`'s admission and controller do. And the gate reads `requests.memory` as `memory` on a Tenant's quota while cozystack/cozystack#5402 refuses such keys on write; one of the two has to give.

## Goals

- A declaration reserves every key an instance type, a preset or a GPU entry resolves to, without naming those keys.
- A declaration contains no refusal that the chart also makes. A value rule lives in one place, the kind's schema, and is enforced at admission.
- CI fails when a kind's rendered workloads request a figure, for a key the tenant is budgeted on, that its declaration does not reserve and the overhead table does not list.
- Presets have one source, a data file read by both the charts and the evaluator. `pkg/reservation/presets.go` does not exist.
- The gate, the controller and the GPU interim check use the evaluator through one interface, and agree on pools per resource and on quota key spelling.

### Non-goals

- Changing what is reserved for any kind, or the overhead table of #48.
- Declaring the remaining kinds. That is phase 4 of #48, done on the shape fixed here.
- Rendering charts at admission (rejected in #48, Alternatives).
- A transactional counter across API server replicas. Section 7 states what is done instead.

## Design

### 1. The callers, and the interface they need

The evaluator is built for these callers, not the other way round. Each one's needs are the interface.

| Caller | Evaluates | Needs |
|---|---|---|
| Admission gate (`pkg/registry/apps/application`) | the object written, the release it replaces, every member of the pool | a figure or a refusal reason for the written object; for a member, a figure, or a stored figure when the values no longer evaluate; a way to tell "the environment could not be read" from "these values are wrong" |
| Pool controller (`internal/controller/tenantquota`) | every application, per pool, per resource | the same figure the gate stored, computed the same way |
| GPU interim check (GPU proposal, section 5) | `vm-instance`, `kubernetes-nodes` | class keys named by values |
| Option sources and catalog | an instance type or a preset on its own | what one unit reserves, from the same code |

So the evaluator exposes:

```go
// Evaluate returns what one application reserves.
// err wraps ErrInvalid when the values or the declaration are at fault (refuse the write),
// ErrUnavailable when the environment could not be read (retry later).
func (e *Evaluator) Evaluate(values []byte, env Environment) (ResourceList, error)

// Unit returns what one instance type or one preset reserves, for option sources.
func Unit(env Environment, ref UnitRef) (ResourceList, error)
```

The stored figure (`reservation.cozystack.io/reserved`, `{valuesHash, resources}`) and the hash of the values move into `pkg/reservation` with this interface, so that the gate and the controller cannot compute them differently. Today each keeps a copy, and a drift test in cozystack/cozystack#5401 compares them.

The evaluator lands with its first caller, not before. The implementation pull request carries the evaluator change and the gate together, behind the existing flag.

### 2. The declaration returns resource lists

`resources`, a map from a fixed key to one expression, is replaced by `reserve`, a list of expressions that each return a resource list. The results are summed.

```yaml
# packages/system/vm-instance-rd/cozyrds/vm-instance.yaml, sketch
spec:
  consumption:
    let:
      - name: sized
        expression: has(values.resources.cpu) && has(values.resources.sockets) && has(values.resources.memory)
    reserve:
      # everything the instance type resolves to: cpu or dedicated-cpu, memory,
      # hugepages of any size, overcommitted-memory, and any class added later
      - "sized ? {} : instanceType(values.instanceType)"
      - "sized ? {'cpu': quantity(values.resources.cpu).mul(values.resources.sockets), 'memory': quantity(values.resources.memory)} : {}"
      - "values.external ? {'services.loadbalancers': quantity(1)} : {}"
      # GPU class keys, named by the values
      - "gpuDevices(values.gpus)"
```

- `instanceType(name)` and `preset(name)` return the whole resource list. A declaration adds it whole or scales it with `scale(list, n)`; it never picks keys out of it. A class an instance type gains later is reserved without a declaration change.
- `gpuDevices(entries)` returns, for each class entry, `<class>.gpuclass.cozystack.io/devices` and `gpuclass.cozystack.io/devices`, each counting the entry's `count`. Raw resource-name entries return nothing, as in the GPU proposal.
- A literal map (`{'storage': quantity(values.storage)}`) covers fixed keys, so nothing that the current shape expresses is lost.
- `let`, `exempt`, defaulting before evaluation, and type checking against the schema are unchanged. The schema rules of section 3 see the same defaulted values, so `has(values.resources.cpu)` here and `has(self.cpu)` there cannot disagree.

The CRD keeps `resources` readable for one release and refuses a definition that sets both. The four in-tree declarations move in the same pull request.

### 3. Refusals live in the schema

A declaration says how big a valid application is. It does not decide what is valid.

The value rules a chart enforces with `fail` today, when they depend on values alone, move into the kind's `values.schema.json` as `x-kubernetes-validations` (CEL with `self`). The aggregated API server starts enforcing them on create and update, with the same CEL library the Kubernetes API server uses for CRDs. It does not today: nothing under `pkg/registry` evaluates `x-kubernetes-validations`, and only `internal/apigate` reads them, to diff schemas. A kind's enforced rules then run once, at admission, before the evaluator sees the values.

**Only listed rules run.** The `ApplicationDefinition` gains a list of the rules the API server enforces for its kind, each entry naming the schema path and the message of one rule. A rule that is not listed stays what it is today, a marker for the UI. The list starts with the rules this proposal moves and nothing else. Seventeen app schemas carry rules now, nearly all `self == oldSelf`, and running those would refuse updates that pass today; enforcing them is cozystack/cozystack#2657, decided there and not here. CI fails when an entry matches no rule in the schema, so a reworded rule does not stop being enforced silently.

**Rules see the values the evaluator sees.** Type checking, defaulting against the schema and the handling of explicit nulls move out of `Evaluate` into one preparation step in `pkg/reservation`. The rules run on its result, and so does the declaration. For a transition rule, `oldSelf` is the stored values put through the same step. On raw values a rule guarded by `has()` would skip a field that defaulting then fills in, and the evaluator would size values no rule had checked.

An update that leaves the spec unchanged skips the rules, so a stored application that breaks one can still have its metadata edited and its finalizers removed.

For `vm-instance` this moves the three rules its declaration copies: whole cores and sockets, the 1M memory floor, and "`cpu`, `sockets` and `memory` together or none of them". The chart's `fail` for each is removed in the same change, so the rule exists in one place. The declaration loses `resourcesValid` and `partial` and keeps only the precedence that decides the size.

The same mechanism carries rules on updates. cozystack/cozystack#5397 refuses lowering a `vm-disk`'s `storage` in Go, because the chart only ever grows the volume; as a transition rule on `storage` (`quantity(self).compareTo(quantity(oldSelf)) >= 0`) it becomes data on the kind, like the rest, and is listed like the rest.

`fail(reason)` stays in the evaluator for what cannot be a schema rule, such as a value combination that only the evaluator can see after defaulting. A kind is expected not to need it.

### 4. A conformance check keeps the declaration and the chart in step

`hack/check-rd-consumption.sh` grows from "the declaration evaluates" to "the declaration reserves what the chart renders". For each kind, CI:

1. renders the chart for each case of a values corpus: the defaults, each file under the kind's `examples/`, and the cases in `packages/system/<kind>-rd/tests/consumption/*.yaml`, which the declaration's author adds for every branch of the declaration;
2. sums what the rendered objects ask for, per key the tenant is budgeted on: container limits for `cpu` and `memory` (the side that holds the declared size, before any allocation ratio), the guest size of each `VirtualMachine` and its instance type, PVC requests for `storage`, `LoadBalancer` Services for `services.loadbalancers`, GPU entries per class;
3. evaluates the declaration on the same values;
4. fails when the rendered figure exceeds the reserved one by more than the kind's entry in `packages/system/<kind>-rd/tests/consumption/overhead.yaml`.

The overhead file is #48's table, as numbers. A chart change that adds an unreserved sidecar, or moves a precedence rule, fails CI until the declaration or the overhead file changes with it, and the reviewer sees which.

The render has no cluster behind it, and the charts call `lookup`: `vm-instance` fails when its instance type is not found, and `kubernetes-nodes` reads its `WorkerClass`. So the check renders with a `lookup` that answers from fixtures: the instance types and preferences as their own package renders them, plus the objects a case lists next to its values. A case whose render fails is a failed check, never a skipped one. Presets need no fixture, because section 5 keeps them out of `lookup`.

The check renders charts in CI only. Admission never renders.

### 5. Presets are one data file

The presets, the legacy flat names included, move from the table in `_resourcepresets.tpl` to `packages/library/cozy-lib/presets.yaml`:

```yaml
u1.small: {cpu: "1", memory: 4Gi, ephemeral-storage: 2Gi}
# legacy flat names, at the figures they always had
medium: {cpu: "1", memory: 1Gi, ephemeral-storage: 2Gi}
```

- cozy-lib's preset helper reads the file as `(index $.Subcharts "cozy-lib").Files`, since a library template's plain `.Files` is that of the chart including it, and keeps failing the render on an unknown name. There is no `lookup`, so `helm template`, helm-unittest and the check of section 4 resolve presets exactly as a real install does.
- The evaluator embeds the same file with `go:embed`, from a small Go package next to it. There is no object to read, so a preset is never unavailable.
- An entry's figures never change: a changed preset is a new name, as #48 section 3 requires for instance types. A name goes away only with the change that drops it from every schema that lists it, as #48 plans for the legacy ones. CI compares the file with the base branch and refuses anything else. This also keeps an out-of-tree chart that vendors an older cozy-lib in agreement with the evaluator on every name it knows.

`pkg/reservation/presets.go` is not merged. The chart and the evaluator read the same file, so there is nothing to keep in step.

This replaces #48's suggestion of presets as cluster objects. The reasons are in [Alternatives considered](#alternatives-considered).

### 6. Pools per resource, one key spelling

The gate uses `main`'s pool model: for each key, the root is the nearest ancestor that declares that key (`poolRootOf`), and a sub-tenant's declared amount of a key is carved out of the pool its parent draws that key from. The gate's own `poolOf`, which takes a tenant declaring any key as the root for every key, is replaced by the shared function.

A write that grows several keys takes the lock of each key's root, in sorted order, so two writes never wait on each other in opposite orders.

Quota keys are spelled as `main` admits them. cozystack/cozystack#5402 refuses `requests.<key>` and `limits.<key>` on a Tenant write and keeps counting legacy stored ones. The gate reads budgets with the same function as `quota.go`, and its own `budgetKey` alias rule is removed. A test pins that the gate and the legacy check read the same budget from the same Tenant.

### 7. Writes across API server replicas

The per-pool lock covers one process. The API server runs two replicas, so two writes into one pool can still pass together on different replicas.

The gate takes a coordination `Lease` per pool root, with the check against a fresh read from the API server and the write inside the lease. An implementation exists from earlier tenant quota work: a 10s critical section in a 15s lease, expiry measured from when a replica first saw the current lease version so clock skew does not matter, a 429 after 30s of waiting and a 503 when the lease cannot be read. It is not a fence: a write near the end of the section can still commit after another replica takes the lease, and replicas of an older version bypass it during a rolling update. It is keyed cluster-wide today and is keyed per pool root here.

GPU keys are why this is needed now rather than later: no namespace `ResourceQuota` stands under them, so an overshoot does not correct itself.

Best effort is acceptable for them because the overshoot is bounded and visible. In normal operation it takes a write that commits after its lease has expired, and the excess is at most what the writes admitted in that overlap asked for. During a rolling update from a version without the `Lease`, it is what the old and new replicas admit side by side until the old ones are gone. The excess is GPUs the tenant may use beyond its budget, not GPUs that do not exist: the device plugin still decides what schedules. The controller reports the pool as `Overcommitted`, and the gate admits no further growth in it until it is back under budget.

### 8. One switch for the gate and the controller

`cozystack-api` and `cozystack-controller` read the reservation switch from one platform value. The controller stops managing `tenant-quota-allocated` only once the API server reports that it enforces reservations, not on its own flag: the API server publishes that state in a `Lease` it renews while the gate is on, and the controller acts on that, not on its own configuration. A rollout in either order, or a rollback, never leaves a window where neither side bounds a pool.

## User-facing changes

- `ApplicationDefinition.spec.consumption.reserve` replaces `resources`. Out-of-tree catalogs that adopted `resources` (cozystack/external-apps-example#6) move to `reserve`; `resources` is refused one release later.
- Applications whose values break a rule a chart used to enforce at render time are now refused at the API call, with the rule's message, instead of failing in Flux.
- No change to what any kind reserves.

## Upgrade and rollback compatibility

- The `reserve` field is additive; definitions with `resources` keep working for one release.
- Moving chart `fail`s into schema rules refuses at admission what the chart already refused at render, so no application that renders today becomes invalid. An application stored with values a chart now refuses was already failing to render. The one new refusal is lowering a `vm-disk`'s `storage`, which the chart ignores today.
- Rules already in the schemas and not listed for enforcement keep doing nothing, so an update that passes today keeps passing.
- Moving the presets to a file changes no figure and leaves nothing in the cluster, so there is nothing to order on upgrade or clean up on rollback.

## Security

- No new tenant input. `reserve`, the list of enforced rules and the preset file are platform-authored; tenants cannot write any of them.
- The API server enforcing schema rules is a new admission path, for the kinds that list rules. Its CEL runs under the same cost limits as the evaluator's.
- The `Lease` is written by the API server's own service account.
- The stored figure is not a tenant input. An annotation on an `Application` reaches the `HelmRelease` under the `apps.cozystack.io-` prefix, so a tenant cannot set `reservation.cozystack.io/reserved` through the API. The object being written is always evaluated, and its stored figure is never read to admit it.

## Failure and edge cases

- An instance type with a class no declaration knows (hugepages of a new size) → reserved under its class key; a budget that does not name the key grants none of it, as for any key.
- An instance type with a field the classification cannot read → the type fails to classify, and every application naming it is refused with the reason, rather than reserving part of it.
- A preset named in values that the file does not have → the evaluator returns `ErrInvalid` and the chart fails to render, with the same name in both messages.
- The instance types cannot be read → `ErrUnavailable`, 503.
- A preset added in a release, used while an API server of the previous release still runs → `ErrInvalid` until the rollout finishes.
- A schema rule and a declaration disagree after a chart change → the conformance check fails in the pull request that made the change.
- A write growing two keys whose roots differ → both locks, in sorted order.

## Testing

- Unit, evaluator: `reserve` sums lists; an instance type with an unlisted hugepage size reserves it; `gpuDevices` names class keys; `ErrInvalid` and `ErrUnavailable` are distinguishable.
- Unit, schema enforcement: each moved rule refuses at create and update with its message; values that render today pass; a rule in the schema that is not listed does not run; a rule and the declaration see the same values when a field is omitted, defaulted or null; an update that leaves the spec unchanged passes.
- CI, conformance: the corpus of section 4 for the four declared kinds; a deliberately unreserved sidecar in a test chart fails the check.
- Unit, pools: the gate and `main`'s admission compute the same pool, per key, for a child that declares only an unrelated key.
- Unit, stored figure: a write carrying a forged `reservation.cozystack.io/reserved` with a matching `valuesHash` is admitted, and stored, at the evaluated figure.
- Integration, presets: for every entry of the file, a chart render and an evaluation agree; changing an entry, or removing one a schema still lists, fails CI.
- e2e, cross-replica: two writes into one pool through the two replicas; one passes, one is refused.

## Rollout

1. This proposal.
2. One pull request in cozystack/cozystack: the evaluator interface and `reserve`, the four declarations moved, schema enforcement with `vm-instance`'s three rules moved out of its chart, the preset file and its two readers, the shared pool and key functions. cozystack/cozystack#5397 is rebased onto it.
3. The conformance check, required in CI.
4. The per-pool `Lease` and the single switch, with cozystack/cozystack#5401 rebased onto them.
5. Phase 4 of #48 on this shape.

## Open questions

- Does the conformance check compare limits, or requests with the allocation ratio undone? Limits hold the declared size for cozy-lib charts; a kind that sets no limits would need the second. This is settled in the implementation, before the check becomes required.

## Alternatives considered

**Enforce every `x-kubernetes-validations` rule at once.** Rejected here: the immutability rules already in the schemas would start refusing updates that pass today. That is a change of its own, tracked in cozystack/cozystack#2657.

**Presets as cluster objects**, a `ResourcePreset` kind read by the charts with `lookup` and by the evaluator with an informer, as an earlier version of this text proposed. Rejected: `lookup` returns nothing without a cluster, so the conformance check and the chart tests could not resolve a preset without mocks, and it adds to the `lookup` calls cozystack/cozystack#1942 wants gone. It also costs a kind, an informer and an immutability policy, and the only gain is presets that can be listed at runtime, which nothing needs.

**Keep `resources` and list every class key.** Rejected: the list is closed by construction. Each new hugepage size and each GPU class would need every declaration changed, and a forgotten key reserves nothing.

**Keep the refusals in the declaration.** Rejected: the refusal then lives in the chart and in the declaration, and only the chart's copy is tested by rendering.

**Generate declarations from charts.** Rejected: a chart's sizing is template code, and no general translation from templates to an expression exists.

**Render the chart at admission.** Rejected in #48 and still rejected: a chart fetch and a full render on the request path, and figures that include overhead.

**Keep `presets.go` with a parity test against the template.** Rejected in #48: a test that parses a Helm template is fragile, and two copies stay two copies.

**A single API server replica instead of a `Lease`.** Possible, but a default rolling update still overlaps two pods, so it also needs a `Recreate` strategy and a short outage on every API server rollout. The `Lease` keeps two replicas.
