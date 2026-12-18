# RustFS as an optional S3 object storage application

- **Title:** `RustFS as an optional S3 object storage application`
- **Author(s):** `@themoriarti`

## Overview

Add RustFS (Apache-2.0, a distributed S3-compatible object store written in Rust) to Cozystack as a second object storage backend next to SeaweedFS. It ships as an opt-in tenant module, enabled per tenant by a `rustfs` flag on `Tenant`, shaped like the existing `seaweedfs` module. `Bucket` works on it through the upstream RustFS COSI driver (`rustfs.objectstorage.k8s.io` in [rustfs/operator](https://github.com/rustfs/operator), Apache-2.0), so Harbor and the platform backup bucket can use it too. It does not replace SeaweedFS.

This proposal answers the request in [cozystack/cozystack#2146](https://github.com/cozystack/cozystack/issues/2146) and the maintainer's ask there to start from a design proposal.

## Scope and related proposals

- Implementation: draft [cozystack/cozystack#5323](https://github.com/cozystack/cozystack/pull/5323). It will be updated to this revision of the design before it leaves draft.
- **In scope:** the tenant module, the `rustfs` tenant flag, the COSI driver package, `Bucket` / Harbor / backup bucket on RustFS, blocking non-S3 paths at the ingress, a Chainsaw e2e suite.
- **Deferred:** read-only `Bucket` users and object locking on RustFS (need driver support, see [Bucket on RustFS](#5-bucket-on-rustfs)), per-tenant console access, multi-pool expansion, KMS, TLS between nodes, per-tenant COSI drivers.

## Context

SeaweedFS is today the only object storage in the platform. It ships as three packages:

- `packages/system/seaweedfs`: the vendored upstream chart and platform-level patches;
- `packages/extra/seaweedfs`: the tenant module (a `HelmRelease` of the system chart, ingress, `WorkloadMonitor`s, a dashboard `Role`, COSI `BucketClass`es);
- `packages/system/seaweedfs-rd`: the `ApplicationDefinition`;

plus `cozystack.seaweedfs-application` as a `PackageSource` in the system bundle. The tenant chart creates the module as a singleton `HelmRelease` named `seaweedfs` when `Tenant.spec.seaweedfs` is true (`packages/apps/tenant/templates/seaweedfs.yaml`), and labels the namespace `namespace.cozystack.io/seaweedfs` so sub-tenants inherit it. Three consumers resolve their COSI class from that label: the `Bucket` app (`packages/apps/bucket/templates/bucketclaim.yaml`), Harbor (`packages/apps/harbor/templates/bucket.yaml`) and the platform backup bucket (`packages/system/backupstrategy-controller/templates/bucket.yaml`). `Bucket` is the only way those get storage.

SeaweedFS is a good fit for many small objects, but it is several moving parts (master, volume, filer, a PostgreSQL filer store, S3 gateway, COSI driver) and the platform carries a growing patch set on top of its chart. RustFS is one StatefulSet of identical nodes: each node serves S3 and stores erasure-coded data on its own volumes, with no separate metadata service or database. It is not a smaller footprint: upstream's minimum distributed cluster is 4 nodes with at least one drive each ([rustfs/rustfs#2560](https://github.com/rustfs/rustfs/issues/2560)), and there is no replication mode.

### The problem

- Users have asked for RustFS as an alternative ([#2146](https://github.com/cozystack/cozystack/issues/2146)).
- Operators who want a single-component S3 store with MinIO-like semantics and erasure coding, without a metadata database to operate, cannot get one from the catalog.

## Goals

- A tenant owner with `rustfs: true` on their `Tenant` gets a distributed, erasure-coded S3 endpoint at `s3.<tenant host>`, with TLS from the platform issuer.
- `Bucket` (and therefore Harbor and the backup bucket) can provision buckets and per-bucket keys on that RustFS through COSI. Tenants get keys only this way; the root key is never handed out.
- Only the S3 API is reachable from outside the cluster; the admin API, internode RPC and console paths are not.
- The package is opt-in: nothing is installed unless the operator enables `cozystack.rustfs-application`. Clusters that do not enable it see no change, and existing SeaweedFS `Bucket`s keep working unchanged.
- The module follows the conventions of `seaweedfs`: system chart + extra chart + RD + `PackageSource`, `WorkloadMonitor` and dashboard `Role`, resources from `resourcesPreset`.
- The node count cannot be changed after first deploy by a values edit (it fixes the erasure-coded drive layout); the chart rejects it instead of corrupting the layout.

### Non-goals

- Replacing or deprecating SeaweedFS.
- Exposing the RustFS web console outside the cluster.
- Migrating data between SeaweedFS and RustFS.
- RustFS on clusters with fewer than 4 schedulable nodes.

## Design

### 1. Packages

| Package | Content |
| --- | --- |
| `packages/system/rustfs` | Vendored upstream server chart (`rustfs/rustfs`, 1.0.7) under `charts/`; `make update` re-pulls it. |
| `packages/system/rustfs-cosi-driver` | The COSI driver and provisioner sidecar from `rustfs/operator` (see [COSI driver](#4-cosi-driver)), in namespace `cozy-rustfs`. |
| `packages/extra/rustfs` | Tenant module: root credentials Secret, `HelmRelease` of the system chart, Ingress, `NetworkPolicy`, `BucketClass`/`BucketAccessClass`, `WorkloadMonitor`, dashboard `Role`/`RoleBinding`. |
| `packages/system/rustfs-rd` | `ApplicationDefinition` (`kind: RustFS`, a tenant module in the Administration category). |
| `packages/core/platform/sources/rustfs-application.yaml` | `PackageSource` `cozystack.rustfs-application`, listed in the system bundle with `package.optional.default`; it pulls in `rustfs-cosi-driver`. |

### 2. Tenant flag and instance model

RustFS is a tenant module, like SeaweedFS: one instance per tenant, created by the tenant chart, not from the catalog.

- `packages/apps/tenant/values.yaml` gets `rustfs: false` ("Deploy own RustFS").
- `packages/apps/tenant/templates/rustfs.yaml` creates the `HelmRelease` named `rustfs`, with the same labels, `ExternalArtifact` chart ref and install/upgrade strategy as `seaweedfs.yaml`.
- `packages/apps/tenant/templates/namespace.yaml` sets `namespace.cozystack.io/rustfs` the same way as the SeaweedFS label: to the tenant's own namespace when the flag is set, otherwise inherited from the parent.

Because the instance name is always `rustfs`, the fixed resource names in the RD (`rustfs-credentials`, `rustfs-svc`, `rustfs`) are correct, and the dashboard lists the instance on the Modules page like SeaweedFS.

### 3. Module values

```yaml
host: ""            # defaults to s3.<tenant host>
replicas: 4         # >= 4, fixed after first deploy
size: 10Gi          # capacity of each node (one drive per node)
storageClass: ""    # empty = cluster default
resources: {}
resourcesPreset: small
```

The module maps these onto the upstream chart: `replicaCount`, `drivesPerNode: 1` (so `size` is per node and the chart's legacy 4-drives-for-4-nodes default does not silently multiply capacity), `storageclass.*`, `resources`. Erasure-coding parity is left to the server default (half the drives for 4–5 drives).

The schema sets `minimum: 4` on `replicas`, and the chart repeats the check at render time. The upstream chart renders a *required* pod anti-affinity on `kubernetes.io/hostname`, so the module needs at least `replicas` schedulable nodes; with fewer, pods stay Pending. The module docs state this.

### 4. COSI driver

The upstream driver ([rustfs/operator#219](https://github.com/rustfs/operator/pull/219), packaged in [#246](https://github.com/rustfs/operator/pull/246)) speaks `objectstorage.k8s.io/v1alpha1`, the same API as the platform `objectstorage-controller` and the SeaweedFS classes. Its `BucketClass` takes an S3 endpoint and a Secret with admin credentials; it creates the bucket, and for each `BucketAccess` a RustFS user with a generated policy limited to that bucket ([example](https://github.com/rustfs/operator/blob/main/examples/cosi-bucket-provisioning.yaml)).

Two upstream facts shape how it is deployed:

- The driver name is a constant (`rustfs.objectstorage.k8s.io`), so there can be only one driver per cluster, unlike SeaweedFS's per-tenant `<namespace>.seaweedfs.objectstorage.k8s.io`. `rustfs-cosi-driver` therefore runs one Deployment in `cozy-rustfs`, serving every tenant; the per-tenant classes point it at the right endpoint.
- The `rustfs-operator` chart has no switch to turn the operator itself off. `rustfs-cosi-driver` vendors only the `cosi-driver-*` templates of that chart (Deployment, ServiceAccount, ClusterRole, ClusterRoleBinding), with images pinned by digest. We will propose upstream an `operator.enabled` switch and a configurable driver name; once released, the package vendors the chart as is.

The tenant module creates two cluster-scoped classes named `<namespace>-rustfs`:

```yaml
apiVersion: objectstorage.k8s.io/v1alpha1
kind: BucketClass
metadata:
  name: tenant-foo-rustfs
driverName: rustfs.objectstorage.k8s.io
deletionPolicy: Delete
parameters:
  endpoint: http://rustfs-svc.tenant-foo.svc:9000
  objectStoreUserSecretName: rustfs-credentials
  objectStoreUserSecretNamespace: tenant-foo
---
apiVersion: objectstorage.k8s.io/v1alpha1
kind: BucketAccessClass
metadata:
  name: tenant-foo-rustfs
driverName: rustfs.objectstorage.k8s.io
authenticationType: Key
parameters: {}   # same endpoint and Secret parameters as the BucketClass
```

Tenants cannot create cluster-scoped classes, so a tenant cannot point the driver at another tenant's endpoint or Secret.

### 5. `Bucket` on RustFS

A new `cozy-lib.objectstorage.class` helper resolves the class name prefix from `_namespace`, and the three consumers (`bucket`, `harbor`, `backupstrategy-controller`) use it instead of reading `_namespace.seaweedfs` directly:

- only `namespace.cozystack.io/seaweedfs` set: SeaweedFS, exactly as today;
- only `namespace.cozystack.io/rustfs` set: RustFS;
- both set: SeaweedFS, unless `Bucket.backend: rustfs` is given. Existing `Bucket`s never move.

`Bucket` gets an optional `backend` value (`""`, `seaweedfs`, `rustfs`). The RustFS driver generates one policy, full S3 access to the bucket, so some `Bucket` features have no RustFS equivalent yet. On RustFS these fail at render time with a clear message instead of silently granting more:

- `users.<name>.readonly: true` (SeaweedFS uses a `-readonly` access class);
- `locking: true` (SeaweedFS uses a `-lock` bucket class);
- `storagePool`.

Read-only users are the first follow-up: either a read-only policy parameter in the upstream driver, or the driver's existing `policy` parameter pointing at a canned policy the module maintains.

The sidecar writes the credentials Secret as a single `BucketInfo` JSON key, which is what Harbor already reads (`packages/apps/harbor/templates/harbor.yaml`); the e2e suite checks the RustFS output parses the same way.

### 6. Endpoint and network exposure

RustFS serves S3, its admin API, internode RPC and the console redirect on the same port 9000. The S3 Ingress therefore routes `/` to port 9000 and sends these prefixes (from `rustfs/src/server/prefix.rs`) to a backend with no endpoints, so they return 503 from the outside:

`/rustfs/admin`, `/minio/admin`, `/rustfs/rpc`, `/rustfs/peer`, `/node_service.NodeService`, `/profile`, `/iceberg/v1`, `/_iceberg/v1`, `/console`, `/management/console`, `/health-dashboard`, `/version`, `/license`.

Longest-prefix matching gives this in both ingress-nginx and Gateway API `HTTPRoute`. The list is checked against `prefix.rs` on every chart bump, and the e2e suite asserts each prefix is blocked. Valid bucket names cannot contain `_` or upper case, so only buckets literally named `rustfs`, `minio`, `profile`, `iceberg`, `console`, `management`, `version` or `license` lose path-style access from outside; virtual-host-style is not affected.

- Ingress class and `cert-manager.io/cluster-issuer` come from the platform, the same lookup as SeaweedFS: `index .Values._cluster "issuer-name" | default "letsencrypt-prod"`, with `wildcard-secret-name` when set. Body size is unlimited and buffering off for large uploads.
- A `NetworkPolicy` admits port 9000 only from the ingress controller, `cozy-rustfs` (the COSI driver) and the RustFS pods themselves (internode traffic).

### 7. Credentials

- `rustfs-credentials` holds `RUSTFS_ACCESS_KEY`/`RUSTFS_SECRET_KEY`, generated with `randAlphaNum` and kept on later renders by a `lookup`, the same approach as the SeaweedFS admin credentials. The upstream chart refuses default credentials and is pointed at this Secret via `secret.existingSecret`. The COSI classes reference the same Secret.
- This is the RustFS **root** credential. It is not listed in the RD, so the dashboard does not show it; tenants get keys only through `Bucket`.

### 8. Opt-in

`bundles/system.yaml` gets one line using the existing optional helper, so the packages exist only when the operator enables `cozystack.rustfs-application`.

## User-facing changes

- `Tenant` gets a `rustfs` flag; the `RustFS` module then appears on the tenant's Modules page.
- `Bucket` gets an optional `backend` value; its default behaviour is unchanged.
- Nothing changes for existing SeaweedFS or `Bucket` users, or for clusters that do not enable the package.

## Upgrade and rollback compatibility

Purely additive and opt-in. Turning the flag off deletes the `HelmRelease`; per StatefulSet semantics the PVCs stay. `Bucket`s on RustFS must be deleted first; the tenant chart refuses to drop the flag while `BucketClaim`s reference the RustFS class. Changing `replicas` after deploy is rejected at render time. Upstream chart upgrades go through `make update`; the StatefulSet `volumeClaimTemplates` are immutable, so changes to `drivesPerNode` or `size` of an existing install need a manual recreate. This is documented upstream and goes into the module docs.

## Security

- **Root key.** `RUSTFS_ACCESS_KEY`/`RUSTFS_SECRET_KEY` is the RustFS root credential, and the RustFS admin API is served on the same port as S3 (`/rustfs/admin/v3/...`, see GHSA-f5cv-v44x-2xgf). Whoever holds it and can reach the admin API can manage IAM, replication targets and server configuration. Mitigations: admin and other non-S3 paths are blocked on the ingress ([§6](#6-endpoint-and-network-exposure)), in-cluster access to port 9000 is limited by `NetworkPolicy`, the key is not shown in the dashboard, and tenants get per-bucket keys through COSI. What remains: a tenant administrator who reads Secrets in their own namespace can read the root key, and with it reach all buckets of their own RustFS over S3. That is their own data; it gives no access to the admin API or to other tenants.
- **COSI driver privileges.** The upstream ClusterRole lets the driver get, create, update and delete Secrets in every namespace (it reads admin Secrets referenced by classes and writes credentials into the `BucketAccess` namespace). A compromise of the driver therefore exposes cluster-wide Secrets. It runs in its own namespace, images pinned by digest, with no ingress allowed except from the API server. A configurable driver name upstream would allow per-tenant drivers with namespaced RBAC, like SeaweedFS; that is deferred.
- **Images.** `rustfs/rustfs`, `rustfs/operator` and the COSI sidecar are mirrored to the Cozystack registry and pinned by digest, as for SeaweedFS.
- **Pod security.** The upstream pod runs non-root with a read-only root filesystem and dropped capabilities; the e2e suite runs it under the tenant namespace's Pod Security profile.

### Maturity gate and ownership

RustFS 1.0.0, its first non-prerelease, shipped on 2026-09-16; 1.0.7 is from 2026-11-26. The repository has published about 40 security advisories in the past year. The latest high-severity ones (2026-10-18: Object Lock COMPLIANCE bypass, alternate protocol listeners bypassing bucket policies, an upload URL reading any bucket) are fixed in 1.0.2 or earlier; the module ships 1.0.7 and never a version with a known unfixed high or critical advisory.

- **Owner:** `@themoriarti` tracks [RustFS security advisories](https://github.com/rustfs/rustfs/security/advisories) and the operator repository, and bumps the vendored charts. A high or critical advisory gets a patched release in Cozystack within 7 days of the fix upstream.
- **Experimental** until both hold: 90 days since GA of the shipped minor with no new high or critical advisory, and the Chainsaw suite green in CI for that period.
- **No owner, no package:** if the owner role is vacant and no one takes it, the package is dropped from the bundle in the next minor release, with a release note.

## Failure and edge cases

- `replicas < 4`: schema and render fail with a clear message.
- `replicas` changed after deploy: render fails, naming the current value.
- Fewer schedulable nodes than `replicas`: pods stay Pending on the required anti-affinity; the module docs say so.
- No tenant host and no `host` value: render fails through `cozy-lib.ns-host-required`.
- Re-render with an existing credentials Secret: keys are unchanged.
- Node loss, 4-node install with default parity (EC:2+2): one node lost, reads and writes continue; two lost, the cluster is read-only; three lost, unavailable until nodes return. Larger installs follow the RustFS EC table ([docs](https://docs.rustfs.com/en/installation/requirement/ec-configuration)).
- `Bucket` on RustFS with `readonly`, `locking` or `storagePool`: render fails, naming the unsupported field.
- `Bucket.backend: rustfs` in a namespace without RustFS: render fails.
- Flag turned off with RustFS `BucketClaim`s present: the tenant render fails until they are deleted.

## Testing

- **Unit:** helm-unittest for the module, tenant and `bucket` charts: default values, every failure case above, the issuer lookup, the blocked-prefix list, class resolution for each label combination.
- **E2E:** a Chainsaw suite `hack/e2e-chainsaw/rustfs/`, next to `hack/e2e-chainsaw/seaweedfs` and `hack/e2e-chainsaw/bucket`. It enables `cozystack.rustfs-application` in `bundles.enabledPackages` and drives everything through the platform, so it covers the `PackageSource` and bundle render, the Flux `ExternalArtifact` path, and the ingress:
  1. a test `Tenant` with `rustfs: true`; wait for the `rustfs` `HelmRelease`, the StatefulSet and a Ready certificate on `s3.<host>`;
  2. a `Bucket` with `backend: rustfs` and one user; wait for `BucketAccess` `accessGranted`, parse `BucketInfo`;
  3. put/get an object through the public endpoint with those keys; the same keys are denied on a second bucket;
  4. every blocked prefix returns 503 through the ingress; `mc admin info` with the root key through the ingress fails;
  5. `Bucket` with `readonly: true` on RustFS is rejected.
- **Manual:** node restart and one- and two-node loss on a 4-node install, checking the behaviour listed above.

## Rollout

1. Module, tenant flag, COSI driver package, `Bucket`/Harbor/backup resolution, Chainsaw suite, docs page in `cozystack/website`; shipped as experimental and opt-in ([cozystack/cozystack#5323](https://github.com/cozystack/cozystack/pull/5323)).
2. Upstream `rustfs/operator`: `operator.enabled` switch, configurable driver name, read-only grants. Then read-only `Bucket` users on RustFS.
3. Promotion out of experimental per the [maturity gate](#maturity-gate-and-ownership).

## Open questions

1. **Default or optional?** This proposal keeps RustFS opt-in. Should it ever become a default package, or stay opt-in with SeaweedFS as the default?
2. **Image policy.** Mirror upstream's images (proposed), or build from source like SeaweedFS?
3. **Capacity expansion.** Upstream supports append-only pools. Is that worth exposing later, given nodes cannot be rescaled in place?
4. **Both backends in one tenant.** This proposal allows it and defaults `Bucket` to SeaweedFS. Should the tenant chart instead make `seaweedfs` and `rustfs` mutually exclusive?

## Alternatives considered

- **Do nothing, use SeaweedFS only.** Simplest for the project, but ignores the request.
- **Run RustFS outside Cozystack and consume it as an external S3.** Works today, but is not managed, monitored or tenant-isolated by the platform, and gets no `Bucket` integration.
- **RustFS as a raw S3 endpoint without `Bucket`.** Rejected: one root key per tenant and no Harbor or backup support is close to the previous alternative.
- **The full `rustfs-operator` (`Tenant` CRD) instead of the server chart.** One more controller with cluster-wide rights, and the operator is pre-1.0 (0.0.9). The server chart plus the driver alone is enough; worth revisiting if the operator matures.
- **A Cozystack-side bucket controller instead of COSI.** Not needed: the upstream driver already creates per-bucket users.
- **MinIO.** Same architectural shape, but the `minio/minio` repository is archived and its README states it is no longer maintained, pointing to the commercial AIStor editions; the last release is from October 2025. The community code is AGPL-3.0 and unmaintained, so it is a poor new dependency for a platform.
- **Rook-Ceph RGW.** Mature S3, but requires a Ceph cluster, far heavier than the use case here.
- **Replace SeaweedFS with RustFS.** Out of scope: different workload profile and a breaking change for every existing `Bucket`.
