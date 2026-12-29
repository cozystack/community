# The split

How Cozystack splits into the platform and catalogs once its parts depend on each other only through contracts. The work happens inside the monorepo; separate repositories are a later decision.

## Platform and catalogs

| | Contents |
|---|---|
| **platform** | Core (operator, CRDs, `cozystack-api`, `cozystack-controller`, lineage webhook). System packages: network with multus as its option and VPC, storage, the host GPU stack, cert-manager, monitoring collectors and operators, Keycloak. Tenant and tenant modules `ingress`, `gateway`, `seaweedfs`, `monitoring`. Shared operators (`postgres-operator`, `etcd-operator`, `objectstorage-controller`). Object storage (COSI controller, Bucket application). The backup framework as an optional component. The console |
| **virtualization** | VMInstance, VMDisk, tenant Kubernetes, kubernetes-nodes, computeplane. VM substrates: KubeVirt with CDI and its GPU device wiring, Proxmox with the PVE network. CAPI, Kamaji, the `etcd` tenant module until community#25 removes it. gpu-operator and HAMi as addons of tenant clusters. VM and worker images. Backup drivers of VMs, and Velero. CSI for tenant clusters. Addon charts for tenant clusters, vendored and pinned |
| **services** | ClickHouse, FoundationDB, Harbor, Kafka, MariaDB, MongoDB, NATS, OpenBao, OpenSearch, Postgres, Qdrant, RabbitMQ, Redis, Valkey, plus `tcp-balancer` and `vpn`. Operators only they use. Their backup drivers |

The data behind this cut:

- virtualization and services share no dependency edge in either direction
- in 12 months no commit changed them together without the platform
- 567 of 754 content commits already fit inside one of the three
- the platform without virtualization is already tested by the `e2e-isp-hosted` lane

**Where a new component goes.** If it exists for VMs or for what runs on VMs, it belongs to virtualization. If it is finished software a tenant consumes, it belongs to services. If everything needs it, it belongs to the platform.

**Object storage stays in the platform.** Both catalogs consume buckets: virtualization through Velero, services through Harbor, ClickHouse and the Postgres operator. Moving it to services would add a platform → services edge.

**etcd is not a platform entity.** etcd-operator stays a shared operator, since `cozyplane-apiserver` keeps its storage in an `EtcdCluster`. The `etcd` tenant module, the shared `DataStore` of Kamaji, goes with virtualization. A managed etcd for users would be an application in services.

**Ownership.** The platform and both catalogs stay in the `cozystack` organization with the same maintainers and governance. Each gets its own CODEOWNERS entries and CI path.

## Rules

- **Vertical cut.** An operator used by one application ships with its catalog, and so does the application's backup driver. An operator used by both catalogs or by the platform itself stays in the platform.
- **Bundles go away.** system → platform, iaas → virtualization, paas and naas → services. Each catalog carries its own list of `Package`s.
- **The core is a part of its own inside the platform.** It has its own directory, CODEOWNERS and CI path, and contracts toward the platform packages. It ships with the platform.
- **Catalogs never depend on each other.** A catalog depends only on contracts the core and the platform packages give.

## The boundary

A boundary lint runs over the tree. It maps every file to a `PackageSource`, every `PackageSource` to the platform or a catalog, and reports edges between them: `dependsOn` entries, API groups whose CRDs another part ships, application kinds, source names, component paths, release names and namespaces, `lookup` calls and `cozy-lib` includes. Edges from a catalog to the platform are allowed. Edges from the platform to a catalog, and between catalogs, are forbidden.

The lint shows that an edge exists. A contract says what the edge must look like. Each forbidden edge is either removed or replaced by a contract.

The lint runs in baseline mode: a checked-in file lists every forbidden edge that exists when it lands, one line per edge with a reason, and CI fails on an edge missing from the file.

We measure the boundary at two levels:

- **A.** The platform installs and passes its e2e with no catalog installed.
- **B.** A catalog ships on its own. None of its code is built into platform images or rendered by platform charts.

The split is done at A and B.

## What the platform knows today

| # | Where the platform knows a catalog | Files | Level | What removes it |
|---|---|---|---|---|
| 1 | Backups: 11 strategies are methods of shared reconcilers with a switch on strategy kind, all built into one platform image; one default class lists every application | `internal/backupcontroller/`, `cmd/backupstrategy-controller/main.go`, `packages/system/backupstrategy-controller/templates/backupclass-default.yaml` | B | Backup API and driver conformance; drivers move into the catalogs of their applications |
| 2 | The tenant-admin role lists every catalog kind; the platform grants rights and network policies for KubeVirt | `packages/system/cozystack-basics/templates/clusterroles.yaml`, `packages/system/cozystack-api/templates/rbac.yaml`, `packages/apps/tenant/templates/networkpolicy.yaml` | B | Core requirements for packages: each package ships roles for its kinds |
| 3 | The tenant chart renders computeplane by name | `packages/apps/tenant/templates/computeplane.yaml` | B | community#39: computeplane becomes an application |
| 4 | Option providers in core Go, 8 of 14 for virtualization | `pkg/registry/core/option/providers.go` | — | Deferred. A provider whose API is not served returns an empty list instead of an error |
| 5 | Warnings about removed fields of Kubernetes, Postgres and MariaDB, fallback name limits for Kubernetes and Kafka | `pkg/registry/apps/application/rest.go` | — | Exception until community#73 |
| 6 | WorkloadMonitor knows CDI `DataVolume` | `internal/controller/workloadmonitor_controller.go` | — | Core requirements for packages: readiness comes from the package's own objects |
| 7 | VM import: `forklift.cozystack.io`, its controller and binary | `api/migration/v1alpha1/`, `internal/migrationcontroller/`, `cmd/migration-controller/` | B | Leaves the monorepo |
| 8 | The console picks VM tabs by kind and keeps icons for about 30 kinds | console sources | — | Deferred: the console as a framework |
| 9 | Monitoring dashboards for applications live in the platform | `packages/system/monitoring/dashboards.list` | — | Deferred: dashboards shipped by packages |
| 10 | Tenant Kubernetes installs 19 platform charts into tenant clusters | `packages/core/platform/sources/kubernetes-application.yaml` | B | Virtualization vendors and pins its own copies |

## Releases and versions

- A release keeps its `vX.Y.Z` tag and its rc promotion. The tag becomes the version of the release manifest.
- The platform and each catalog have their own SemVer in a `VERSION` file in their directory. At the first release with separate artifacts every part starts at the release version.
- The artifact of a part is tagged with its version, and so are the images built for it.
- A release rebuilds only the parts that changed since the previous release of its line. For the others the manifest keeps the digest the previous release recorded. CI fails a release where a part changed and its `VERSION` did not.
- The manifest records the version and digest of every artifact the release installs. The release tooling (`hack/lib/image-refs.sh`, promotion, mirroring) learns every artifact the manifest names.
- Each catalog `PackageSource` declares `platformVersion`, the lowest platform version it was tested with, and the operator refuses it on an older platform.

## Contribution policy for new applications

- The project maintains the platform, virtualization and services. A new application either joins one of our catalogs or lives in its author's own catalog.
- A new application starts as a design proposal, which decides whether it joins our catalogs and which one. It joins when a maintainer takes it in CODEOWNERS, its license and its operator's are acceptable for a CNCF project, it has tests for what the chart adds, its upstream operator is maintained, and users need it.
- Any other application is published by its author from their own repository and installed through the marketplace.
- Changes that couple applications tighter to the platform are rejected in review, and the boundary lint fails CI on a new forbidden edge.

## Steps

### Step 0: now

- Contracts in place get CI checks: `cozypkg validate` on our own packages, the client API, credentials.
- The boundary lint lands in baseline mode, and the contribution policy goes into `CONTRIBUTING.md`.
- One malformed ApplicationDefinition no longer stops `cozystack-api` ([cozystack#4976](https://github.com/cozystack/cozystack/issues/4976)).
- Option providers return an empty list when the API they read is not served.
- The `etcd` module renders the Kamaji `DataStore` only when the Kamaji API is served.
- VM import leaves the monorepo.

### Step 1: contracts that need work

Each contract lands together with the refactor that routes the code through it.

- **Tenant values.** A schema from Go types, every writer checked against it, charts read keys directly, and the `cozy-lib` accessors go away.
- **Core requirements for packages.** The conformance test is published; application roles come from `-rd` charts instead of the list in `cozystack-basics`; readiness comes from the package's own objects.
- **Application API.** Release settings become fields of `spec.release`, and `openAPISchema` is validated.
- **Backup API and driver conformance.** The platform part of cozystack#5492, reasons in the CRD schema, the conformance test; drivers move into the catalogs of their applications.
- **Network API.** The spec of `sdn.cozystack.io`; the Cilium projection leaves `cozystack-api` for the network package; Kube-OVN, cozyplane and the PVE network run the conformance test; a VM refers to an Address; one VPC application.
- **Provider outputs.** Providers publish their outputs, and consumers stop building names by rules.
- **community#39.** Tenant modules become applications, and computeplane leaves the tenant chart.
- **`cozy-lib`.** Platform policy moves into the core, and helpers with one or two consumers move into those charts.
- **Addons.** Virtualization vendors and pins its addon charts.

### Step 2: one artifact for the platform and one per catalog

- The build pushes one OCI artifact for the platform and one per catalog instead of the single `cozystack-packages`. Each `PackageSource` changes only its `sourceRef`, and artifact and release names stay.
- The platform chart stops rendering catalog `Package`s. Each catalog carries its own list, and the platform values list the catalogs to install.
- Each part gets its `VERSION`, and releases follow Releases and versions above.
- e2e splits: a pull request runs the contract checks and the suites of its own part. The full e2e runs on the assembled release to catch dependencies no contract covers yet.

**Done when** the platform installs and passes its e2e with no catalog installed (level A), and each catalog installs from its own artifact and passes its suites (level B).

### Next stage

Separate repositories are the next stage. They become possible once a catalog reaches the platform only through contracts, its contracts held for two minor releases, and no catalog image is built from the root Go module.
