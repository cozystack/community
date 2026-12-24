# Migrate every tenant Kubernetes cluster to its own etcd

- **Title:** `Migrate every tenant Kubernetes cluster to its own etcd and remove the shared etcd path`
- **Author(s):** `@myasnikovdaniil`

<!-- Proposal status and dates come from the PR and Git history.
     See README.md#proposal-status-and-dates in the parent directory. -->

## Overview

Since [cozystack/cozystack#4817](https://github.com/cozystack/cozystack/pull/4817) a new `Kubernetes` application renders its own `EtcdCluster` and Kamaji `DataStore`. A cluster created before that still runs on its tenant's shared etcd, and nothing moves it, so the platform carries two etcd paths with no end date.

This proposal moves every remaining cluster to its own etcd and then removes the shared path. In release N the platform migrates each cluster one by one, using Kamaji's live datastore switch, with no action from the operator. The per-cluster etcd starts at a revision above the shared one, so clients of the cluster API relist on their own and nothing in the cluster has to be restarted. Release N+1 refuses to upgrade while any cluster is left on a shared etcd, and removes the shared branch of `apps/kubernetes`, `Tenant.spec.etcd` and the `_namespace.etcd` wiring.

The migration is not optional. There is no opt-in, no opt-out and no supported way to keep a cluster on a shared etcd after N+1.

## Scope and related proposals

- [community#25](https://github.com/cozystack/community/pull/25), `design-proposals/etcd-per-cluster/`: the per-cluster etcd design that #4817 implemented. Its Phases 3 and 4 and its operator runbook are replaced by this proposal.
- [`platform-migrations`](../platform-migrations/): the N+1 gate is a blocking migration. It works with today's numbered runner and with the `pre-apply` tier that proposal introduces.
- [cozystack/etcd-operator](https://github.com/cozystack/etcd-operator): gains one bootstrap option (Design §1). It is the only change outside this repository's charts.
- Out of scope: the standalone `Etcd` application, the etcd chart and etcd-operator itself stay.

## Decisions

## Context

The shared path today, on `cozystack/cozystack` `main`:

- `apps/kubernetes` keeps a cluster on the `DataStore` its live `KamajiControlPlane` names (`kubernetes.etcd.sharedDataStore` in `packages/apps/kubernetes/templates/_helpers.tpl`). That branch forks `cluster.yaml`, `etcd.yaml`, `delete.yaml` and `NOTES.txt`, and picks between two control-plane pod labels, `policy.cozystack.io/allow-to-etcd` and `policy.cozystack.io/allow-to-etcd-cluster`.
- The tenant side: `Tenant.spec.etcd` renders a tenant etcd `HelmRelease` (`packages/apps/tenant/templates/etcd.yaml`), `_namespace.etcd` propagates down the tenant tree from a hardcoded `tenant-root` (`packages/system/cozystack-basics/templates/cozystack-values-secret.yaml`), the `namespace.cozystack.io/etcd` label feeds `<tenant>-ingress-etcd` and the etcd egress rule (`packages/apps/tenant/templates/networkpolicy.yaml`), and `cozy-lib.ns-etcd` reads it.
- Migration 63 lists, on upgrade, every `KamajiControlPlane` whose `DataStore` its own release did not render. It changes nothing.

Kamaji's live datastore switch, read from Kamaji `26.9.4-edge` and the CAPI provider `v0.19.0` that cozystack builds:

- The provider copies `KamajiControlPlane.spec.dataStoreName` onto `TenantControlPlane.spec.dataStore` on every reconcile, and merges the KCP's annotations into the TCP ([`kamajicontrolplane_controller_tcp.go:46-59,105-107`](https://github.com/clastix/cluster-api-control-plane-provider-kamaji/blob/v0.19.0/controllers/kamajicontrolplane_controller_tcp.go#L46-L107)).
- When the TCP's desired datastore differs from the current one, Kamaji installs a `kamaji-freeze` ValidatingWebhookConfiguration in the guest that refuses every write except node lease updates, sets the TCP to `Migrating`, and runs Job `migrate-<TCP UID>` in its own namespace. The Job reads every key under the cluster's prefix and writes each one to the target with a plain `Put` ([`internal/datastore/etcd.go:190-208`](https://github.com/clastix/kamaji/blob/26.9.4-edge/internal/datastore/etcd.go#L190-L208)). It takes `kamaji.clastix.io/migration-timeout` (default 5m) and `kamaji.clastix.io/cleanup-prior-migration` from the TCP's annotations ([`datastore_migrate.go:139-142`](https://github.com/clastix/kamaji/blob/26.9.4-edge/internal/resources/datastore/datastore_migrate.go#L139-L142)).
- After the Job completes the API server rolls onto the target. The freeze is removed only by Kamaji's in-guest controller and only when the TCP is `Ready` ([`controllers/soot/controllers/migrate.go:62-66`](https://github.com/clastix/kamaji/blob/26.9.4-edge/controllers/soot/controllers/migrate.go#L62-L66)). On timeout nothing rolls back: the TCP stays `Migrating` and frozen.
- A Job left over with identical arguments is taken as a finished copy. Kamaji does not touch the source datastore afterwards; its prefix, role and user stay.

[SerjioTT's run](https://github.com/cozystack/community/pull/25#issuecomment-5521452050) on a cluster with Talos workers measured about 20s of copy and 43s from the patch to `Ready`, with reads uninterrupted. Afterwards the kubelets kept running existing pods but did not start new ones until the workers were rebooted.

### The problem

- Two etcd paths cost every change to the Kubernetes chart and the tenant chart. The tenant etcd wiring still needs fixes ([cozystack/cozystack#5442](https://github.com/cozystack/cozystack/pull/5442)), no CI lane runs a cluster on a shared etcd, and the shared branch has a known hole: a cluster whose `KamajiControlPlane` is missing at render time gets a new empty `DataStore`.
- Nothing ends the shared path. The current plan waits for the migration report to show zero shared clusters, but no cluster leaves a shared etcd unless someone recreates it or runs a manual runbook on it.
- The manual runbook restarts kubelets, which is not enough. The `Put`-per-key copy leaves the target etcd at a revision close to the number of keys copied, far below the shared etcd's revision, while every client of the cluster API holds resourceVersions from the shared etcd. A watch resumed at such a resourceVersion is accepted and receives only events newer than it ([`cache_watcher.go:535-539`](https://github.com/kubernetes/apiserver/blob/v0.35.0/pkg/storage/cacher/cache_watcher.go#L535-L539)), so the client silently misses everything until the target's revision catches up. That is what the kubelets in SerjioTT's run did, and the same applies to every long-running client: controllers in the guest, `kccm`, `kcsi-controller` and the cluster autoscaler on the management cluster, and the Cluster API cluster cache. This is read from the code and still has to be confirmed by the e2e in Testing.

## Goals

- In release N every `Kubernetes` application on a shared etcd is moved to its own etcd by the platform, without per-cluster action from the operator.
- After the switch, clients of the cluster API recover by themselves. No worker reboot, kubelet restart or pod restart is part of the migration.
- A tenant sees one write freeze per cluster for the duration of the copy, and rolling restarts of the control-plane pods.
- Release N+1 does not upgrade while any cluster is still on a shared `DataStore`, and removes the shared path and the tenant etcd wiring.

### Non-goals

- No opt-in, no per-cluster opt-out, no keeping a cluster on a shared etcd.
- Not changing Kamaji or the CAPI provider.
- Not removing the standalone `Etcd` application, the etcd chart or etcd-operator.
- No supported migration back to a shared etcd.

## Design

### 1. The target etcd starts above the source revision

etcd-operator gains `spec.bootstrap.revisionBump`, an integer that, like the rest of `spec.bootstrap`, is read only at first bootstrap and is immutable. With it set, the operator initializes each member from an empty snapshot restored with `etcdutl snapshot restore --bump-revision <n> --mark-compacted`. etcd `3.6.11`, the version the platform runs, has both flags and refuses `--bump-revision` without `--mark-compacted` ([`snapshot_command.go:83-84,131`](https://github.com/etcd-io/etcd/blob/v3.6.11/etcdutl/etcdutl/snapshot_command.go#L83-L131)). The operator already restores members from a snapshot for `spec.bootstrap.restore`, so this is one more input to the same init path.

For a cluster being migrated the chart sets `revisionBump: 1099511627776` (2^40). Kamaji's copy then writes every key above that revision. A tenant etcd would need 10,000 writes per second for three and a half years to reach it, so the value does not need to be read from the source at render time.

After the switch the API server pods roll onto the target. Their watch cache starts at the new revision, so a client that resumes from a resourceVersion of the shared etcd gets `410 Gone` and relists, which is the normal client-go path. A request served from etcd directly hits the compacted revision and gets the same answer.

The chart renders `revisionBump` again on every render after the first, reading it back from the live `EtcdCluster` the way it already does for the immutable `storageClassName`, so later releases do not try to remove it.

### 2. Release N prepares every shared cluster

For a cluster whose live `KamajiControlPlane` names a shared `DataStore`, the chart in release N renders its own etcd next to the shared one: the `EtcdCluster` with `revisionBump`, its PKI, the `DataStore`, the `CiliumNetworkPolicy` and the monitoring objects, the same as for a new cluster. `dataStoreName` stays on the shared `DataStore`.

The control-plane pods carry both labels, `allow-to-etcd: "true"` for the shared etcd they still use and `allow-to-etcd-cluster: <etcd name>` for the one they move to. Adding the label rolls the control-plane pods once, without a freeze. The pre-delete hook of such a cluster also deletes the PKI of its own etcd (Step 8), but does not release Kamaji's finalizer (Step 4a), because the TCP still lives on the shared etcd.

The switch goes through the chart as well. When the live `KamajiControlPlane` carries `kubernetes.cozystack.io/etcd-migration: switch`, the chart renders `dataStoreName: <namespace>.<release>` and the annotations `kamaji.clastix.io/migration-timeout: 10m` and `kamaji.clastix.io/cleanup-prior-migration: "true"`, which the provider copies to the TCP. The labels and the datastore change in one render, so the new API server pods can reach the target the moment they start. Once the TCP runs on its own `DataStore`, the chart takes the ordinary own-etcd branch, and the annotation no longer changes anything.

### 3. Release N migrates the clusters one at a time

The platform chart in release N ships a Job, `kubernetes-etcd-migration`, in `cozy-system`. It is an ordinary resource, not a Helm hook, so the platform upgrade does not wait for it. For each `KamajiControlPlane` whose `DataStore` its own release did not render, one at a time across the platform, it:

1. Checks that the cluster's own `EtcdCluster` is `Available`, its `DataStore` exists, the TCP is `Ready`, the control-plane pods carry `allow-to-etcd-cluster`, and the TCP has no write limits. Kamaji computes `WriteLimited` before `Ready`, so it would never remove the freeze from such a cluster ([`k8s_deployment_resource.go:91-92`](https://github.com/clastix/kamaji/blob/26.9.4-edge/internal/resources/k8s_deployment_resource.go#L91-L92)). Cozystack sets no write limits itself. A cluster that fails a check is skipped and reported.
2. Deletes a leftover `migrate-<TCP UID>` Job in Kamaji's namespace, so Kamaji cannot take an old Job for a finished copy.
3. Sets `kubernetes.cozystack.io/etcd-migration: switch` on the `KamajiControlPlane` and asks Flux to reconcile the cluster's `HelmRelease`.
4. Waits, up to 15 minutes, until the TCP reports its own `DataStore` in `status.storage.dataStoreName` and is `Ready`.
5. With the cluster's admin kubeconfig, writes and deletes a ConfigMap through the guest API, and checks that `kamaji-freeze` is gone. If the TCP is `Ready` on its own `DataStore` and the webhook is still there, it deletes it. The tenant's `<tenant>-ingress` policy admits namespaces labelled `cozystack.io/system`, and `cozy-system` carries that label, so the Job reaches the cluster's API Service.
6. Deletes the migrate Job and removes the annotation.

If any step after 3 fails, the Job stops the whole run and reports the cluster and the step. A cluster in the middle of a switch needs a decision from a person, and Kamaji has no rollback to fall back on (Failure and edge cases). The Job retries with backoff and is idempotent: a migrated cluster no longer matches the selection in the first place.

### 4. Release N+1 gates the upgrade and removes the shared path

Release N+1 adds a blocking migration that fails while any `KamajiControlPlane` names a `DataStore` its own release did not render, using the same check as migration 63, and prints each cluster with the reason the release N Job reported for it. It runs in the pre-upgrade hook, before the platform chart applies, so the platform stays on release N until every cluster is migrated. There is no override.

The same release removes:

- in `apps/kubernetes`: `kubernetes.etcd.sharedDataStore` and every branch on it, the `allow-to-etcd` label, and the preparation and switch logic of §2;
- in the tenant chart: the `etcd` value and `templates/etcd.yaml`, the `_namespace.etcd` propagation, the `namespace.cozystack.io/etcd` label, `<tenant>-ingress-etcd` and the etcd egress rule;
- the hardcoded `etcd: tenant-root`, `cozy-lib.ns-etcd` and its tests, and the migration 63 report.

Removing `templates/etcd.yaml` deletes each tenant etcd `HelmRelease`, and with it the `EtcdCluster`, its PVCs and the tenant's `DataStore`. By then no control plane uses them, and they hold only the prefixes Kamaji left behind. The gate's message and the release notes tell operators to snapshot a tenant etcd through the `Etcd` backup strategy before the upgrade if they want to keep that data.

## User-facing changes

- **Tenants:** during the release N rollout each existing cluster gets its own etcd, which counts against the tenant's quota (three members at 1000m CPU and 512Mi memory limits to start with, 4Gi each). Each cluster has one write freeze while its keys are copied, about 20 seconds in the measured run. Reads continue, and running pods are not touched. The control-plane pods roll three times: for the new label, for the switch, and when the chart drops the shared label.
- **Platform operators:** nothing to do unless the release N Job reports a cluster. Release N+1 does not upgrade until every cluster is migrated. `Tenant.spec.etcd` is ignored from release N+1 and tenant etcds are deleted.
- **Docs:** the Kubernetes and tenant docs on the website drop the shared etcd and the advice to set `etcd: true`, including the `relocate-etcd` page.

## Upgrade and rollback compatibility

- **Release N, before a switch:** nothing has moved. A platform rollback to N-1 removes the cluster's own etcd objects, which hold no data yet.
- **Release N, after a switch:** a downgrade to N-1 keeps the cluster on its own etcd, since N-1 already follows the live `KamajiControlPlane`. The cluster's `HelmRelease` fails there, because N-1 renders the `EtcdCluster` without `spec.bootstrap`, which is immutable. The cluster keeps running.
- **Back to a shared etcd:** not supported. Moving a cluster back would put its revision below what clients hold again, the case §1 exists to avoid. In release N the source prefix still exists, so a person can do it with Kamaji and then restart every client of that cluster.
- **Release N+1:** irreversible. Tenant etcds are deleted, and no release after it can render a shared `DataStore`.

## Security

- The release N Job runs in `cozy-system` with a ServiceAccount that can: read and annotate `KamajiControlPlane` objects, read `TenantControlPlane` and `EtcdCluster` objects and the clusters' admin kubeconfig Secrets, annotate `HelmRelease` objects, and delete Jobs in Kamaji's namespace. With an admin kubeconfig it writes to a guest cluster and deletes `kamaji-freeze` there. It takes no tenant input.
- During release N a migrated cluster's data exists in its own etcd and as an old prefix in the shared one, until release N+1 deletes the tenant etcd.
- The revision bump does not change who can reach an etcd or with which credentials.

## Failure and edge cases

- **The tenant quota cannot fit the new etcd:** its members stay Pending, the Job skips the cluster, and the N+1 gate names it until the operator raises the quota.
- **The copy outlives the timeout:** the TCP stays `Migrating` and frozen, the Job stops. The operator either raises `kamaji.clastix.io/migration-timeout` on the `KamajiControlPlane`, after which Kamaji recreates its Job and, with `cleanup-prior-migration`, clears the target prefix first; or points `dataStoreName` back at the shared `DataStore`. In the second case Kamaji's desired and current datastore match again, the API server never left the source, the TCP returns to `Ready`, and the freeze is removed. This reading of Kamaji's code has to be confirmed by the e2e.
- **A freeze left behind after `Ready`:** step 5 finds it and deletes it.
- **A suspended `HelmRelease` or a paused `KamajiControlPlane`:** the switch cannot render, so the Job skips the cluster and reports it.
- **A cluster deleted before its switch:** the hook deletes its own etcd PKI, Helm deletes the rest, and Kamaji cleans the shared etcd as before.
- **A cluster deleted during its switch:** Kamaji's finalizer cleans only the datastore the TCP names, so the old prefix stays in the shared etcd until release N+1 deletes it.
- **Many clusters:** they move one at a time, so release N finishes migrating minutes per cluster after the upgrade. The upgrade itself does not wait.
- **ComputePlane and Proxmox clusters:** the same path. Proxmox workers sit outside the management cluster, which does not matter here because nothing restarts them.

## Testing

- **etcd-operator, in its repository:** a cluster bootstrapped with `revisionBump` reports a revision and a compact revision of at least the bump, with one and three members, with and without `bootstrap.restore`.
- **Chart, helm-unittest:**
  - a shared cluster in release N renders its own etcd with `revisionBump`, both labels, Step 8 and no Step 4a, and keeps the shared `dataStoreName`;
  - with the switch annotation it renders its own `dataStoreName` and the two Kamaji annotations;
  - `revisionBump` is read back from the live `EtcdCluster`;
  - a new cluster renders as today.
- **Job, bats with a stub `kubectl`:** the selection, each skip condition, one cluster at a time, stopping after a failed switch, an idempotent rerun, leftover Job deletion and freeze cleanup.
- **Gate, bats:** it fails and lists clusters when one is on a shared `DataStore`, and passes when none is.
- **e2e upgrade lane:** install release N-1 with tenant-root's etcd on and a cluster with workers, write data and start a long-lived watch in the guest. Upgrade to N and wait for the Job. Then, without restarting anything, assert:
  - the cluster runs on `<namespace>.<release>`;
  - the data written before is there and a write succeeds;
  - `kamaji-freeze` is gone;
  - a new pod starts on every worker;
  - the guest watch received an event created after the switch;
  - a `LoadBalancer` Service and a PVC created after the switch are reconciled, which exercises `kccm` and `kcsi-controller`.

  The same lane with `revisionBump` unset is the control: the new pods must stay unstarted, or the test does not detect the problem it exists for.

## Rollout

1. **cozystack/etcd-operator** releases `spec.bootstrap.revisionBump`, and the platform pins that version.
2. **Release N**, the first minor after step 1:
   - shared clusters are prepared and switched through the chart;
   - the `kubernetes-etcd-migration` Job runs;
   - `Tenant.spec.etcd` is marked deprecated for removal in N+1;
   - the docs change.
3. **Release N+1:** the gate and the removal of the shared path and the tenant etcd wiring.

## Open questions

- Whether the Job should leave a pause between clusters, or wait for a maintenance window, or start right after the upgrade as written.
- Whether to tell tenants before their cluster's switch, for example with an Event on the `Kubernetes` application.

## Alternatives considered

- **Opt-in, operator-run migration** (the runbook in `etcd-per-cluster`): every cluster needs a person, and the shared path lasts as long as one cluster is left. Rejected.
- **Restart kubelets after the switch** (Kamaji's guide), or reboot workers with an `os:operator` Talos certificate from the cluster's `talos-ca` Issuer: it fixes the kubelets but not the other watchers, which would all need restarts, including the management-side satellites and the Cluster API cache. It also makes the platform reboot tenant workers. Kept only for the manual reverse case.
- **Raise the target's revision with dummy writes before the switch:** it takes as many writes as the shared etcd's revision, and the history fills the 4Gi quota before compaction can run. Rejected.
- **Restore the target from a snapshot of the shared etcd with `--bump-revision`:** it copies every other cluster's data into this cluster's etcd. Rejected.
- **Migrate in release N+1's pre-upgrade hook:** the platform upgrade would wait minutes per cluster, and one failed cluster would block the whole platform. Rejected for a background Job in N and a gate in N+1.
- **Switch from the chart alone once the new etcd is `Available`:** every cluster would switch at the same moment after the upgrade, with nothing checking writes or the freeze. Rejected.

---

<!--
Inspired by KubeVirt enhancement proposals
(https://github.com/kubevirt/enhancements) and Kubernetes Enhancement
Proposals (KEPs).
-->
