# Splitting Cozystack into the platform and catalogs

- **Title:** `Splitting Cozystack into the platform and the virtualization and services catalogs`
- **Author(s):** `@myasnikovdaniil`
- **Supersedes:** [Out-of-tree app catalogs (community#43)](https://github.com/cozystack/community/pull/43) and [Cozystack as a distribution (community#46)](https://github.com/cozystack/community/pull/46). What this proposal takes from each is listed under [Scope and related proposals](#scope-and-related-proposals); both can be closed once it is accepted.

## Overview

Cozystack ships as one tree and one release: the core, the system packages, virtual machines and tenant Kubernetes, and every managed service. We propose to split it into the **platform** and **catalogs**, each with own version, CI and owners:

- The platform is always installed. It holds the core (operator, CRDs, `cozystack-api`, `cozystack-controller`), system packages, tenants and tenant modules, object storage.
- The virtualization catalog holds virtual machines and everything that exists for them, and tenant Kubernetes, because its workers are VMs.
- The services catalog holds managed services like databases, queues, caches, the registry and secrets, with the operators only they use.

Catalogs depend only on the platform, never on each other. Third-party catalogs use the same mechanism as ours.

The work is refactoring inside the monorepo. First the platform stops rendering and building catalog code, then the platform and each catalog ship as separate artifacts with separate CI. They stay in one tree, and a release manifest records the versions tested together. Separate repositories are a later decision.

## Terminology

| Term | Meaning |
|---|---|
| **platform** | What every installation runs. One per cluster. |
| **catalog** | A set of applications for tenants plus everything only they need: operators, CRDs, backup strategies. A catalog depends on the platform and has own version. `virtualization` and `services` are our catalogs, a third-party catalog is the same thing in another repository. |
| **release manifest** | List of the platform version and catalog versions tested together, with artifact digests. |

Retired term: **bundle** (system, iaas, paas, naas) becomes the platform and the catalogs. `Package`, `PackageSource`, its components and its variants keep their current meaning.

## Scope and related proposals

- [Out-of-tree app catalogs (community#43)](https://github.com/cozystack/community/pull/43), superseded. We keep its word "catalog" and its platform | catalog line, treat virtualization as a catalog too, and cover the coupling [#43](https://github.com/cozystack/community/pull/43) leaves out: backups, RBAC and monitoring.
- [Cozystack as a distribution (community#46)](https://github.com/cozystack/community/pull/46), superseded. We keep its release manifest, but the unit of versioning is the platform or a catalog instead of a single `PackageSource`.
- [Platform migrations (community#58)](https://github.com/cozystack/community/pull/58): the migration engine. This proposal adds no migrations, see [Upgrade](#upgrade-and-rollback-compatibility). Ledgers per part come when a part first needs a migration.
- [Fold extra into apps (community#39)](https://github.com/cozystack/community/pull/39): part of step 0, done as that proposal describes. Tenant modules become applications with declared capabilities, which removes computeplane from the tenant chart. Level B needs it.
- [Move the backup strategy drivers out of the tree (cozystack#5492)](https://github.com/cozystack/cozystack/pull/5492): the backup part of the split, in progress. The drivers live in [cozystack/backup-strategies](https://github.com/cozystack/backup-strategies), each strategy installs as its own package, and the default class is assembled from fragments each strategy ships.
- [Per-cluster etcd for tenant Kubernetes (community#25)](https://github.com/cozystack/community/pull/25): retires the shared etcd module and with it the Kamaji `DataStore` edge. Not a prerequisite.
- [Platform design principles (community#140)](https://github.com/cozystack/community/pull/140): platform code does not name applications. The coupling rule and the boundary lint below are that principle at the platform | catalog boundary.

Named here and written separately, none of them gates the split:

- contracts between the platform and catalogs, needed before a catalog releases outside a release manifest, see [Compatibility](#compatibility);
- environment settings instead of the seven hardcoded platform variants;
- versioning of `cozy-lib`;
- platform improvements that came up while planning the split: one controller for tenant values instead of the Secret and its three Helm writers, `cozystack-api` loading ADs at runtime with the core deriving `chartRef`, a console extension API (typed tabs and actions in the AD, sidebar sections), declarative option sources instead of option providers in Go.

## Decisions

## Context

How a package gets from the tree to a cluster today:

1. **One artifact.** The installer build runs `flux push artifact --path=packages` and publishes the whole `packages/` tree as single OCI artifact, `cozystack-packages`. On the cluster it is one Flux `OCIRepository` with that name in `cozy-system` (`packages/core/platform/templates/repository.yaml`).
2. **Sources.** 105 `PackageSource` objects in `packages/core/platform/sources/` point into that artifact by path. Each one lists its components (charts), variants, `dependsOn` and libraries like `cozy-lib`.
3. **Bundles and variants.** The platform chart (`packages/core/platform`) renders a `Package` for every source the chosen bundles need: `templates/bundles/{system,iaas,paas,naas}.yaml`. Platform variant (`bundles.system.variant`) picks which variant of each source gets installed, for example the network stack. The chart also writes the `cozystack-values` secret in `cozy-system`.
4. **Packages to releases.** The operator's `Package` reconciler (`internal/operator/package_reconciler.go`) turns each `Package` into Flux `HelmRelease`s, one per component, and Flux installs them.
5. **Applications.** Every application has a `*-rd` chart in `packages/system/` (31 of them) that installs its `ApplicationDefinition`. `cozystack-api` serves each kind under `apps.cozystack.io` from those definitions. When user creates an application, the API writes a `HelmRelease` for the application chart, with values from the `cozystack-values` secret of the tenant namespace (`pkg/registry/apps/application/rest.go`). The tenant chart writes that secret for each tenant.

Everything above ships at one version: the artifact, the platform chart, the operator, the API and every application. Because of that shared version the platform and applications rely on each other without writing anything down.

### The problem

**A small change becomes everyone's change.**

- 31 of 105 `PackageSource`s span several directories, and `cozy-lib` is copied into 34 charts.
- Any core change runs the full e2e: 26 suites on 32 CPU and 128 GB, up to 215 minutes.
- Which applications get tested depends on who wrote a suite, importance of the application plays no role.

**Releases are all or nothing.**

- The patch from 1.6.1 to 1.6.2 changed 73 of 207 artifacts and restarted 43 of 164 pods, measured on a test cluster in [community#46](https://github.com/cozystack/community/pull/46). 25 of those 73 artifacts moved only because one template was added to `cozy-lib`.
- A fix to one application waits for a platform release.

**The platform knows the applications.** Platform code names catalog applications in ten places, listed under [What the platform knows today](#what-the-platform-knows-today). Examples:
- The backup controller has a strategy per application kind.
- The tenant role lists every application kind.
- `cozystack-api` serves VM-specific dropdowns.
- The dashboard picks VM tabs by kind.

## Goals

- The platform installs without any catalog and nothing in it breaks.
- Each catalog has own owners, CI and version.
- A fix in a catalog ships as a release of that catalog. The release manifest records versions tested together.
- A core change is gated by platform tests only, and a catalog change by its own tests.
- Our catalogs and third-party catalogs ship through one mechanism.
- Users see no change on the move: same API group, kinds and names.

### Non-goals

- Separate repositories. Moving a catalog out is a later decision, see [Later](#later).
- A catalog that runs against several platform versions. Until a catalog releases outside a release manifest, the manifest is the compatibility rule, see [Compatibility](#compatibility).
- The proposals named under [Scope](#scope-and-related-proposals): contracts, environment settings, `cozy-lib` versioning, platform improvements.
- Splitting the core out of the platform. The core stays a boundary inside the platform, see [Rules](#rules).
- Changing the tenant model, licenses of the platform itself, or release cadence.
- Deciding which applications get e2e coverage. The problem lists it as context; this proposal does not change it.

## Design

### Platform and catalogs

| | Contents |
|---|---|
| **platform** | Core (operator, CRDs, `cozystack-api`, `cozystack-controller`, lineage webhook). System packages (network with multus as its option, storage, the host GPU stack, cert-manager, monitoring collectors and operators, Keycloak). Tenant and tenant modules. VirtualPrivateCloud as part of the network. Shared operators (`postgres-operator`, `etcd-operator`, `objectstorage-controller`). Object storage (the SeaweedFS tenant module, the COSI controller, the Bucket application). The backup framework as optional component. The dashboard |
| **virtualization** | VMInstance, VMDisk, tenant Kubernetes, kubernetes-nodes, computeplane. KubeVirt with its GPU device wiring, CDI, CAPI, Kamaji. gpu-operator and HAMi as addons inside tenant clusters. VM and worker images. The packages of the VM backup strategy and Velero, built in `cozystack/backup-strategies`. CSI for tenant clusters. Addon charts for tenant clusters, vendored and pinned |
| **services** | ClickHouse, FoundationDB, Harbor, Kafka, MariaDB, MongoDB, NATS, OpenBao, OpenSearch, Postgres, Qdrant, RabbitMQ, Redis, Valkey, plus `tcp-balancer` and `vpn`. Operators only they use. The packages of their backup strategies, built in `cozystack/backup-strategies` |

The data behind this cut:

- virtualization and services share no dependency edge in either direction
- in 12 months of history no commit changed them together without the platform
- 567 of 754 content commits already fit inside one of the three
- the platform without virtualization is already tested by the `e2e-isp-hosted` lane

**Where a new component goes.** If it exists for VMs or for what runs on VMs, it belongs to virtualization. If it is finished software a tenant consumes, it belongs to services. If everything needs it, it belongs to the platform. The network and storage stay in the platform, and VPC goes with the network: it is a feature of the network provider, and the cozyplane network may bring VPC to every workload. The host GPU stack prepares nodes and stays in the platform, while handing GPUs to VMs and GPU addons of tenant clusters belong to virtualization.

**Object storage stays in the platform.** Both catalogs consume buckets: virtualization through Velero, services through Harbor, ClickHouse, CNPG and PSMDB. Moving object storage to services would add a platform → services edge. Every cluster runs the COSI controller, and a SeaweedFS instance runs only in a tenant that enables it.

**Ownership.** Cozystack is a CNCF project, and the split divides code that is in its monorepo today. The platform and both catalogs stay in the `cozystack` organization, with the same maintainers and the same governance. Each gets own CODEOWNERS entries and CI path, so reviewers can be assigned per catalog.

### Rules

- **Vertical cut.** An operator used by one application ships with its catalog. An operator used by both catalogs or by the platform itself stays in the platform. So migrations of an application and of its operator stay in one ordered place.
- **The core is a boundary inside the platform.** It gets own directory, CODEOWNERS and CI path, but ships with the platform. We split it out when someone runs the core without our system packages, or when platform releases start holding core fixes.
- **Bundles go away.** system → platform, iaas → virtualization, paas and naas → services. Each catalog carries own list of `Package`s.

### The boundary

A boundary lint runs over the tree. It maps every file to a `PackageSource`, every `PackageSource` to the platform or a catalog, and reports edges between them: `dependsOn` entries, API groups whose CRDs another part ships, application kinds and plurals, source names, component paths, release names and namespaces, `lookup` calls and `cozy-lib` includes. Edges from a catalog to the platform are allowed. Edges from the platform to a catalog, and between catalogs, are forbidden.

On `bcda5c893` the lint finds 70 forbidden source pairs in 60 files. Without vendored upstream charts 65 pairs in 54 files remain. Pairs overstate the work, one RBAC list alone yields 21 pairs. The work groups into the ten places below.

We measure the boundary at two levels:

- **A.** The platform installs and passes its e2e with no catalog installed.
- **B.** A catalog ships on its own. None of its code is built into platform images or rendered by platform charts.

This proposal is done at A and B. An edge that breaks neither, like a new VM tab that needs a console change, stays on the exception list with an issue. While everything lives in one tree, such an edge costs one PR that touches two directories.

The lint lands in `hack/` of `cozystack/cozystack` in step 0 and runs in baseline mode: a checked-in file lists every forbidden edge that exists at landing time, one line per source pair and file with a reason, and CI fails on an edge missing from the file. An exception is a line in the same file with link to the issue where it was approved. The lint matches strings on purpose: in a tree of Go, shell, Helm templates and YAML it is the one check that sees every language. A false positive goes into the file with a reason, and an edge it misses is left to review, as today.

### What the platform knows today

Paths are relative to the root of `cozystack/cozystack` and checked on `main` at `aed7fa896` (2026-10-19). Console paths are under `packages/system/dashboard/images/console/apps/console/src/`.

| # | Where the platform knows a catalog | Files | Level | Fix |
|---|---|---|---|---|
| 1 | Backups: 11 strategies are methods of shared reconcilers with a switch on strategy kind, and all of them are built into one platform image. Deleting a `Backup` or a `RestoreJob` of an unknown kind runs Velero cleanup. One `BackupClass` lists every application | `internal/backupcontroller/backupjob_controller.go`, `restorejob_controller.go`, `cmd/backupstrategy-controller/main.go`, `packages/system/backupstrategy-controller/templates/backupclass-default.yaml` | B | [cozystack#5492](https://github.com/cozystack/cozystack/pull/5492) moves the drivers to `cozystack/backup-strategies`, one package per strategy, and splits the default class into fragments each strategy ships (step 0) |
| 2 | The tenant-admin role lists every catalog kind, and the platform grants rights and network policies for KubeVirt | `packages/system/cozystack-basics/templates/clusterroles.yaml`, `packages/system/cozystack-api/templates/rbac.yaml`, `packages/apps/tenant/templates/networkpolicy.yaml` | B | Each `*-rd` chart ships the role for its kind through the existing aggregation labels. Virtualization ships own roles and policies (step 0) |
| 3 | The tenant chart renders computeplane by name | `packages/apps/tenant/templates/computeplane.yaml` | B | computeplane becomes an application with module capabilities from [community#39](https://github.com/cozystack/community/pull/39) (step 0) |
| 4 | Option providers in core Go, 8 of 14 for virtualization | `pkg/registry/core/option/providers.go` | — | Exception. Today a provider whose API is not served returns an error; step 0 makes it return an empty list |
| 5 | Warnings about removed fields of Kubernetes, Postgres and MariaDB in `cozystack-api`, and fallback name limits for Kubernetes and Kafka | `pkg/registry/apps/application/rest.go` | — | Exception. The warnings go away with [community#73](https://github.com/cozystack/community/pull/73), the fallback once no supported upgrade starts from an AD without `x-cozystack-name` |
| 6 | WorkloadMonitor knows CDI `DataVolume` | `internal/controller/workloadmonitor_controller.go` | — | Exception until vm-disk declares readiness of its `DataVolume` in `release.healthCheckExprs` of its AD |
| 7 | VM import: the `forklift.cozystack.io` API group, a controller and a binary in the root Go module | `api/migration/v1alpha1/`, `internal/migrationcontroller/`, `cmd/migration-controller/` | B | Leaves the monorepo (step 0) |
| 8 | The dashboard picks VM tabs and power buttons by kind, always shows the Migration section, and keeps icons for about 30 kinds | `routes/detail/ApplicationDetailPage.tsx`, `routes/sidebar-sections.tsx`, `lib/sidebar-icons.tsx` | A for the Migration section | The Migration section leaves with VM import (step 0). VM tabs and icons are an exception |
| 9 | Monitoring dashboards for applications live in the platform | `packages/system/monitoring/dashboards.list` | — | Exception until each application ships its dashboards as `GrafanaDashboard` objects. Without catalogs these dashboards show nothing and break nothing |
| 10 | Tenant Kubernetes installs 19 platform charts into tenant clusters as addons, by artifact name | `packages/core/platform/sources/kubernetes-application.yaml` | B | Virtualization vendors these charts into its own artifact and pins them (step 1) |

Four more edges show up in the lint but need no separate design:

- The etcd tenant module renders a Kamaji `DataStore` with no check that Kamaji exists. Step 0 renders it only when the Kamaji API is served, until [community#25](https://github.com/cozystack/community/pull/25) retires the shared etcd module.
- `nvidia.com/gpu` and similar names in telemetry are Kubernetes extended resource names, they don't reference a catalog.
- RBAC inside vendored upstream charts (cluster-autoscaler, piraeus, Kube-OVN) is upstream content and stays as is.
- `api/apps/v1alpha1`, the Go types generated from application schemas, splits with the catalogs: the platform keeps tenant and bucket types, each catalog publishes types for its own applications.

### Compatibility

The platform and catalogs ship together in a release manifest, and a manifest is the set CI tested together. Users install a manifest, not versions one by one, so a catalog never meets a platform it was not tested with. A fix in services ships as a patch manifest where only services moved, and what did not change is not reinstalled.

Each catalog `PackageSource` declares `platformVersion`, the lowest platform version the catalog was tested with, and the operator refuses a catalog on an older platform with that version in a condition. It is a floor only: it stops a catalog newer than the platform, not a platform that has dropped something an older catalog uses.

Beyond that floor, a catalog installed outside a manifest, against a platform version it was not tested with, is not supported by this proposal. Making that safe needs written contracts: the application API, the tenant values, the backup API, and what virtualization needs from the network and storage. They are a separate proposal, needed before the first catalog release outside a manifest.

### Releases and versions

- A release keeps its `vX.Y.Z` tag and its rc promotion. The tag becomes the version of the release manifest. Signing the manifest is part of [community#46](https://github.com/cozystack/community/pull/46).
- The platform and each catalog have own SemVer, kept in a `VERSION` file in their directory. At the first release with separate artifacts every part starts at the release version, and they diverge from there.
- The artifact of a part is tagged with its version, and so are the images built for it.
- A release rebuilds only the parts that changed since the previous release of its line. For the others the manifest keeps the digest the previous release recorded. CI fails a release where a part changed and its `VERSION` did not.
- The manifest records the version and digest of every artifact the release installs, including ones built outside this repository, like the backup strategies. The release tooling (`hack/lib/image-refs.sh`, promotion, mirroring) learns every artifact the manifest names.
- The operator takes `platformVersion` from the platform's version instead of the release tag and compares a catalog's floor with it.

### Contribution policy for new applications

Enforced from step 0:

- The project maintains the platform, virtualization and services. A new application either joins one of our catalogs or stays in its author's own catalog.
- A new application starts as a design proposal, and the proposal decides whether it joins our catalogs and which one.
- An application joins our catalog when all of these hold: a maintainer or reviewer takes it in CODEOWNERS, licenses of the application and its operator are acceptable for a CNCF project, it has tests for what the chart adds on top of the upstream operator, its upstream operator is maintained, and users need it, as the proposal shows.
- Until catalogs move to own repositories they live in `cozystack/cozystack`, so an accepted application goes into its catalog directory there.
- Any other application is published by its author as a catalog from the author's own repository and installed through the marketplace. The project does not host such catalogs.
- New platform components are accepted at maintainers' discretion.
- There is no grace period. Once the policy is accepted it applies to open pull requests and issues too.
- Changes that couple applications tighter to the platform are rejected in review: platform code that names an application's kind, API group, namespace or release name, and core RBAC, backups, option providers, the dashboard or monitoring learning about a specific application. The boundary lint fails CI on a new forbidden edge and points to the policy.

The policy text goes into `CONTRIBUTING.md` of `cozystack/cozystack` after this proposal is accepted. `AGENTS.md` links to it instead of restating it.

The marketplace already lets a third party run `cozypkg init`, `validate` and `push` and connect the artifact with `cozypkg tap` or from the dashboard ([cozystack#3940](https://github.com/cozystack/cozystack/pull/3940), released in 1.7.0). Before `CONTRIBUTING.md` sends authors there, a package must not take over another package's `HelmRelease` ([cozystack#4975](https://github.com/cozystack/cozystack/issues/4975)), artifact names must not collide ([cozystack#4977](https://github.com/cozystack/cozystack/issues/4977)), and connecting a catalog must not install code without confirmation ([cozystack#4978](https://github.com/cozystack/cozystack/issues/4978)). This track is [cozystack#4981](https://github.com/cozystack/cozystack/issues/4981) and does not gate the split.

## User-facing changes

- No change to the API group `apps.cozystack.io`, kinds or names.
- Installers choose which catalogs to install. The platform alone is a working installation, just without VMs or managed services.
- The `bundles` values (`system`, `iaas`, `paas`, `naas`) are replaced by catalog selection. Existing values keep working, see [Upgrade](#upgrade-and-rollback-compatibility).
- A catalog that needs a newer platform is refused, and the condition names the version it needs.
- VM import is no longer part of Cozystack, see [Step 0](#step-0-now).

## Upgrade and rollback compatibility

- **No migrations.** `Package`, `PackageSource` and `HelmRelease` names do not change and artifact names do not depend on `sourceRef`, so no application is reinstalled. The platform chart reads the old `bundles.*.enabled` values when the catalog list is not set. Catalog `Package` objects change their Helm owner from the platform release to their catalog, and the release notes carry the manual step that hands them over.
- **Order of upgrades.** A release manifest upgrades the platform first, then catalogs.
- **Rollback** installs the previous manifest. Rollback of one catalog points its source at the previous artifact of the same manifest line.

## Security

- RBAC moves from one central list into the catalogs. Each catalog grants roles for its own kinds through aggregation, so the platform no longer grants rights for kinds it doesn't install.
- Applications the project does not take come from authors' catalogs through the marketplace. The defects that make this unsafe today are fixed in the marketplace track before the policy sends authors there.

## Failure and edge cases

- A catalog ships a broken `ApplicationDefinition` → other kinds keep working (step 0).
- A catalog needs a newer platform than the one installed → the operator refuses it and names the `platformVersion` it needs.
- Virtualization is not installed → VM dropdowns are empty, and backup classes for VMs are not offered.
- A tenant enables etcd on a cluster without virtualization → the module installs without the Kamaji `DataStore`.
- An addon chart changes in the platform → tenant clusters keep the version virtualization vendored until a virtualization release takes the new one.
- A tenant has no monitoring module but its parent has one → monitoring keys are absent instead of pointing at a namespace that does not serve them.

## Testing

- Boundary lint in CI on every PR, in baseline mode: existing edges are listed, a new edge fails.
- The platform e2e runs with no catalog installed (level A).
- Each catalog's CI installs it on the platform of the current release line and on `main`, and runs that catalog's e2e suites.
- A release runs the suites of every part on the manifest it records.

## Rollout

### Step 0: now

Every item here is useful whatever the final shape is and can start before this proposal is accepted:

- Contribution policy for new applications, and the boundary lint in baseline mode.
- Fold `packages/extra` into `packages/apps` ([community#39](https://github.com/cozystack/community/pull/39)). Tenant modules become applications with declared capabilities, and computeplane stops being a switch in the tenant chart.
- An error in one AD does not stop all of `cozystack-api` ([cozystack#4976](https://github.com/cozystack/cozystack/issues/4976)).
- Application roles come from `*-rd` charts instead of the list in `cozystack-basics`. KubeVirt network policies the tenant chart renders, and the KubeVirt rules in the `cozystack-api` RBAC, move to virtualization.
- VM import leaves the monorepo: the `forklift.cozystack.io` API, the migration controller, its binary and the console's Migration section.
- The etcd module renders the Kamaji `DataStore` only when the Kamaji API is served.
- Option providers return an empty list when the API they read is not served.
- Backup strategy drivers leave the tree ([cozystack#5492](https://github.com/cozystack/cozystack/pull/5492)). The core controller keeps a contract towards drivers and fails jobs no driver picks up, each strategy installs as its own package from `cozystack/backup-strategies`, and the default class is assembled from fragments each strategy ships.

Step 0 is tracked in [cozystack#4982](https://github.com/cozystack/cozystack/issues/4982).

### Step 1: addon charts for tenant clusters

After step 0 this is the one place left that blocks level B (place 10). Virtualization builds its artifact with the 19 addon charts pinned, instead of pointing its `PackageSource` at platform chart paths. Each addon gets a `values.schema.json`, and tenant Kubernetes sets the Cilium behaviour it depends on (`kubeProxyReplacement`, Gateway API, Talos settings) explicitly instead of inheriting platform defaults. Done when no virtualization source points at a platform chart path and CI fails on an unknown addon key.

### Step 2: one artifact for the platform and one per catalog

**Build.**
- The build pushes one OCI artifact for the platform and one per catalog instead of the single `cozystack-packages`. Each artifact holds its own charts and `PackageSource`s.
- Each `PackageSource` changes only its `sourceRef`, to the `OCIRepository` of the platform or its catalog. Artifact and release names do not depend on `sourceRef`, so nothing is reinstalled.
- Each catalog artifact has the layout `cozypkg` produces and the marketplace reads, so our catalogs and third-party catalogs are connected the same way.
- The platform chart stops rendering catalog `Package`s. Each catalog carries own list of `Package`s, its part of today's `bundles/iaas.yaml`, `bundles/paas.yaml` and `bundles/naas.yaml`. Which catalogs a cluster installs is a list in the platform values.
- The build copies `cozy-lib` into each catalog artifact, as the operator does today, and catalog `PackageSource`s drop `libraries`.
- Each catalog `PackageSource` carries `platformVersion`, and the operator refuses a catalog on an older platform (see [Compatibility](#compatibility)).
- Each part gets its `VERSION` file, and the build tags its artifact and images with it (see [Releases and versions](#releases-and-versions)).

**Moves.** Code that steps 0 and 1 decoupled moves into the directory of its catalog: application roles, the charts used only inside tenant clusters (`kubevirt-csi-node`, `proxmox-csi`, `vsnap-crd`, `coredns`), and the GPU device wiring of KubeVirt from `bundles/iaas.yaml` into the KubeVirt chart. Backup strategy packages, which the platform chart emits next to each application after [cozystack#5492](https://github.com/cozystack/cozystack/pull/5492), go into the package list of the catalog whose application they back up.

**Checks and release.**
- The boundary lint keeps running in baseline mode.
- e2e splits. A platform change runs the platform suites. A catalog change runs that catalog's suites.
- A release is the manifest: the platform version, the catalog versions tested together, and artifact digests.

**Done when:** the platform artifact installs and passes its e2e with no catalog installed (level A), and each catalog installs from its own artifact and passes its suites (level B).

### Later

Moving a catalog to its own repository is a separate decision. It needs the exception list empty, the contracts proposal implemented, the catalog's CI green against released platform versions for two minor releases, and no catalog images built from the root Go module. This is also when applications with non-free licenses can leave the core repository.

## Open questions

- Whether VM import is retired or lives on as a catalog in its own repository.

## Alternatives considered

### Shape

**Move code into separate repositories now, without the refactoring.** Every forbidden edge becomes a dependency across repositories: a backup change in an application needs a core release, a new application needs a platform release for tenant RBAC, a new VM tab needs a console release. We would pay the full cost of the split (CI, versions, release sync) and reach none of the goals. Rejected.

**Catalog only, as in [community#43](https://github.com/cozystack/community/pull/43).** Moves managed services out but keeps VMs and tenant Kubernetes in the platform, and leaves backups, RBAC and monitoring coupled. Our line matches [#43](https://github.com/cozystack/community/pull/43)'s for the platform and extends it to virtualization.

**Platform with virtualization | catalog.** Forces VMs on everyone who needs only managed services. Rejected.

**Seven parts** (core, base, tenancy, iaas, paas, naas, addons). base and tenancy always ship together. These boundaries serve no goal and each one needs a contract. Rejected.

### Names

**iaas and paas** describe how a provider sells a service, not what a catalog contains, and break at the edges: `vpn` and `tcp-balancer` are not PaaS, Harbor and OpenBao are closer to SaaS. **saas** is finished end-user software, and a managed Postgres is not that. **compute** pairs badly with services, since compute is a service too. **infra** also describes the network and storage of the platform, and **managed** also describes managed Kubernetes. **layer**, **module** and **bundle** are taken or imply a stack.
