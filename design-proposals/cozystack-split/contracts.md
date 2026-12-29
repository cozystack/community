# Contracts

Each contract below has the same parts: who gives it and who uses it, its form, what it looks like, what is inside, and its status today. Status is one of: **in place** (the spec and its check exist or need only to be wired into CI), **needs work** (the spec, the check or the mechanism is missing).

## Package API

- **Given by** the core. **Used by** every package: the platform's own, catalogs, third-party.
- **Form:** API.
- **What it looks like.** CRDs `PackageSource` and `Package` in `cozystack.io`. `cozypkg validate` decodes a repository's `PackageSource` and `ApplicationDefinition` objects strictly against the Go types and checks `dependsOn` and artifact names.
- **What is inside.** Sources, components, variants, `dependsOn`, artifact layout.
- **Status: in place.** The marketplace index runs `cozypkg validate` for listed third-party repositories. Our own packages are not run through it in CI yet.

## Application API

- **Given by** the core. **Used by** packages that define applications.
- **Form:** API.
- **What it looks like.** CRD `ApplicationDefinition`. The AD that an `-rd` chart ships is checked against it.
- **What is inside.** AD fields, release settings, schema extensions `x-cozystack-*`, the CEL environment for `healthCheckExprs`, the release name rule, versions of the platform CRDs that charts render (`WorkloadMonitor`, `TenantProjection`).
- **Status: needs work.** `openAPISchema` is a string the CRD does not validate. Release settings are four `release.cozystack.io/*` annotations parsed when `cozystack-api` starts, and one invalid value stops the whole API ([cozystack#4976](https://github.com/cozystack/cozystack/issues/4976)). They become fields of `spec.release` validated by the CRD.

## Core requirements for packages

- **Given by** the core. **Run by** every package.
- **Form:** conformance test.
- **What it looks like.** A test that lives next to the core's code and is released with it. Each package's CI takes it from the platform release it targets and runs it. Labels and roles are checked on `helm template` output without a cluster, readiness on an install.
- **What is inside.** Attribution labels on everything the driver creates. For each kind of the package, a ClusterRole with the aggregation labels `rbac.cozystack.io/aggregate-to-tenant-*` for view, use and admin, so the core needs no list of other packages' kinds. Readiness reported by the package's own objects. Label names are constants of the test.
- **Status: needs work.** The labels exist: `apps.cozystack.io/application.*`, and system packages already ship roles with the aggregation labels. Application roles are still listed in one place in `cozystack-basics`, and the test does not exist.

## Tenant values

- **Given by** the core (the tenant). **Used by** every chart.
- **Form:** API.
- **What it looks like.** JSON Schema generated from Go types. Core CI renders every writer and validates the output against it, and `cozypkg validate` checks the keys a chart reads. Charts read keys directly, and a key a chart cannot work without is `required` in the schema.
- **What is inside.** Keys under `_cluster` and `_namespace`, namespace labels, tenant subjects, the Gateway and IngressClass names.
- **Status: needs work.** There is no schema. Three charts write the values (the platform chart for `cozy-system`, `cozystack-basics` for `tenant-root`, the tenant chart for child tenants), and they already drifted ([cozystack#4783](https://github.com/cozystack/cozystack/issues/4783)). Charts reach the keys through `cozy-lib` helpers instead of a schema.

## Client API

- **Given by** the core. **Used by** the console, the terraform provider, external clients.
- **Form:** API.
- **What it looks like.** `openapi.json` the build generates for the Cozystack API.
- **What is inside.** Resources, fields, versions.
- **Status: in place.**

## Credentials

- **Given by** the core. **Used by** application charts.
- **Form:** API.
- **What it looks like.** A chart renders a `CredentialTemplate` (`cozystack.io/v1alpha1`) per account, named `<release>.<user>`. The platform creates the Secret `<template>.account` with the keys `username` and `password`, and the chart wires that Secret into its operator.
- **What is inside.** Account, password format, Secret name and keys, labels the operator needs.
- **Status: in place.** The API with `mint` and `revoke` is merged ([cozystack#4921](https://github.com/cozystack/cozystack/pull/4921)). Postgres, MariaDB, MongoDB, ClickHouse, RabbitMQ, Redis with Valkey and Bucket are converted.

## Network API

- **Given by** the platform packages. **Implemented by** network providers. **Used by** applications.
- **Form:** API and conformance test.
- **What it looks like.** The spec of `sdn.cozystack.io` (VPC, Address, Endpoint) lives in the platform, outside the core. Kube-OVN, cozyplane and the PVE network are its implementations, and each runs the conformance test that lives next to the spec and is released with the platform. The PVE network serves only VMs on Proxmox and lives next to Proxmox in virtualization. An application, a VM included, refers to an Address and never reads the CRDs of a particular network.
- **What is inside.** VPC, an address with an owner, publishing an endpoint.
- **Status: needs work.** `sdn.cozystack.io` has one name and two different servers, see Known problems below. The VM chart reads the Kube-OVN `IP` object through `lookup` to keep a VM's address.

## Provider outputs

- **Given by** providers among the platform packages. **Used by** applications in catalogs.
- **Form:** API.
- **What it looks like.** Cluster-wide providers publish keys under `_cluster`. A tenant that enables a module (`ingress`, `gateway`, `seaweedfs`, `monitoring`) becomes the provider for itself and its descendants, and its outputs go under `_namespace`, inherited from the nearest ancestor that has the module. A provider publishes its output, and a consumer never builds a name by a rule. With [community#39](https://github.com/cozystack/community/pull/39) these become slots and outputs of applications.
- **What is inside.** Bucket class, IngressClass, monitoring endpoint.
- **Status: needs work.** `_namespace.<module>` holds the name of the tenant, not the output. Harbor uses `_namespace.seaweedfs` as its bucket class name, which works only because the class is named after the tenant.

## Backup API

- **Given by** the backup framework, one of the platform packages. **Used by** backup drivers in catalogs.
- **Form:** API.
- **What it looks like.** CRDs of `backups.cozystack.io` and `strategy.backups.cozystack.io`. The allowed conditions and reasons are a CEL rule in the CRD schema, so the API server refuses an unknown reason while `metav1.Condition` and `kubectl wait` keep working.
- **What is inside.** Classes and class fragments, `strategyRef`, the reasons of `Accepted`, the system bucket.
- **Status: needs work, in progress.** The CRDs exist, and reasons are free strings today. [cozystack#5492](https://github.com/cozystack/cozystack/pull/5492) adds class resolution over fragments and a dispatcher that fails jobs no driver picks up.

## Backup driver conformance

- **Given by** the backup framework. **Run by** each driver.
- **Form:** conformance test.
- **What it looks like.** A test next to the framework's code, released with the platform; a catalog's CI takes it from the platform release it targets. Two parts. The protocol runs on envtest without a cluster: the driver takes only jobs of its own kind, sets `Accepted` with the right reason, keeps the status and leaves other groups alone. The data part backs up and restores a fixture of the driver's application in a kind cluster of the catalog, with that application and its operator and nothing else of the platform.
- **What is inside.** Protocol, backup, restore, status.
- **Status: needs work.** No such test exists. Backup round-trips run inside the full e2e today.

## Deferred

Parts developed separately where the dependency is known and stays as it is for now. Each needs a contract once a catalog has to change it without a platform release.

| Dependency | Today |
|---|---|
| Console as a framework with auth, where each package brings its tabs, actions, sections and icons | the console knows VM kinds and holds platform logic |
| Option sources: values of dropdowns declared in the AD | 14 option providers written in Go in the core, 8 of them for VMs |
| Application dashboards shipped by each package as `GrafanaDashboard` | the list of dashboards lives in the platform |

## Known problems

| Problem | Today |
|---|---|
| Split ownership of `sdn.cozystack.io` | with Kube-OVN the group is served by `cozystack-api`, the core, and holds only `SecurityGroup` projected over `CiliumNetworkPolicy`; with cozyplane it is served by `cozyplane-apiserver` with 11 kinds. One name, two different APIs, and the core keeps the Cilium implementation |
| Network APIs in the core | `EndpointAttachment` (`localsdn.cozystack.io`) is a CRD and a controller in `cozystack-controller`. It gets addresses through `local.sdn.cozystack.io`, whose CRDs the cozyplane chart installs |
| Two VPC applications | `vpc` renders Kube-OVN `Vpc` and `Subnet`, `vpc-cozyplane` renders `sdn.cozystack.io` `VPC`, `VPCBinding` and `VPCPeering`; a tenant picks the application by the network underneath |

## Not contracts

| Candidate | Why not |
|---|---|
| An application's API for its users (Services, Secrets a person sees) | the application's own API, versioned with the application ([community#6](https://github.com/cozystack/community/pull/6)) |
| A separate monitoring contract | its labels and endpoints are already in tenant values and the attribution labels; the rest are versions of upstream CRDs |
| An application and its backup driver | developed together inside a catalog: the driver changes together with the chart in 13 of 26 PRs for CNPG and 5 of 10 for ClickHouse |
| The backup SDK (`pkg/backups`) | drivers live in the same repository and Go module as the framework |
| KubeVirt and Proxmox | two implementations of one VM API (`VMInstance`, `VMDisk`) inside virtualization, developed together; what they share is the VM application's own API, and a cluster or tenant setting picks one |
| Values of tenant Kubernetes addons | virtualization stops using 19 platform charts (Cilium, CoreDNS, CSI and others) and vendors pinned copies, preferably of the upstream charts. The addons are then developed together with tenant Kubernetes, and their `values.schema.json` is an internal check. Today one chart serves both the host and tenant clusters, and a key renamed for the host silently disappears in tenant clusters |
| `cozy-lib` as a library every chart must use | it stood in for missing contracts. Of 61 helpers, 41 are used, by 34 charts. Accessors to tenant values (`ns-host-required` and others) are replaced by the tenant values schema. Platform policy run inside every chart (overcommit ratios in the resource helpers, the registry rewrite in `image`, tenant RBAC subjects) moves into the core. Helpers with one or two consumers (`etcd.*`, `barman`) move into those charts. What remains are Helm utilities like `yaml.toYaml`, which application authors may keep as their own choice |

The rows about the backup driver and the backup SDK change if drivers move to a repository of their own: both then need contracts.
