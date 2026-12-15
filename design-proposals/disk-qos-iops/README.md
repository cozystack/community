# Per-volume disk QoS (IOPS and bandwidth limits)

- **Title:** `Per-volume disk QoS (IOPS and bandwidth limits)`
- **Author(s):** `@IvanHunters`

## Overview

- Cozystack cannot cap the IOPS or bandwidth of an individual volume. One tenant workload saturating the storage backend degrades every co-tenant on the same nodes.
- The storage layer carries the QoS parameters but nothing applies them. linstor-csi reads `qos.linbit.com/{rbps,wbps,riops,wiops}` from the `StorageClass` into `VolumeAttachment` metadata; the `nri-volume-qos` plugin would apply them via cgroup v2 `io.max`, but Cozystack does not ship that plugin. There is no user-facing API either.
- **Primary target: managed PostgreSQL (CloudNativePG).** There is no new tenant field: a tenant selects a tier through the existing `storageClass` field, so once an operator creates a tier `StorageClass` it is selectable immediately. The default enforcement path caps per container, so the shipped contract is per-container-per-volume until an upstream pod-parent cap lands (Enforcement); the title's "per-volume" is the target, not the Phase 1 guarantee.
- **This is an operator isolation tool, not default isolation.** It is opt-in: a tenant picks a tier `StorageClass`, and the options API offers every class unfiltered, so a tenant can still pick an unlimited one. Co-tenant protection holds only when the operator also sets a per-tier `ResourceQuota` (Design: Per-tenant), including quota 0 on unlimited classes.
- **Mechanism is decided by Phase 0, not assumed.** The default is the upstream per-container `nri-volume-qos` path; a node-agent writing `io.max` per volume-device on the `kubepods` cgroup is a possible follow-up, gated on a prototype and a throttling test. Both depend on one unproven fact: that `io.max` throttles a stacked DRBD device at all (below).

## Scope and related proposals

- **Approximates** [cozystack/cozystack#428](https://github.com/cozystack/cozystack/issues/428) ("IOPS limitation per tenant"). It caps per-volume rate and bounds how many rated volumes a tenant holds, but does not cap a tenant's aggregate cross-node disk rate (no cgroup spans nodes). A true per-tenant rate budget is a non-goal. [themoriarti took #428](https://github.com/cozystack/cozystack/issues/428) on 2026-11-18 (tolerations, the clone/restore fix, per-StorageClass quotas); this proposal aims to align with that work, to be confirmed with its owner.
- Orthogonal to [community#48](https://github.com/cozystack/community/pull/48): #48 bounds allocated bytes, this bounds rate; neither bounds the other.
- CNPG is first (the pilot ask, and its buffered-write path needed proving). VM disks are Phase 3; tenant Kubernetes PVCs go through kubevirt-csi/hotplug and also land in Phase 3, so the noisy-neighbour case for guest clusters is not covered before then.
- Upstream: [`nri-volume-qos`](https://github.com/piraeusdatastore/nri-volume-qos), [`linstor-csi`](https://github.com/piraeusdatastore/linstor-csi), [kernel cgroup v2 docs](https://docs.kernel.org/admin-guide/cgroup-v2.html).

## Context

### Current state

| Component | Status | Detail |
|---|---|---|
| CSI QoS parameters | Upstream ready; needs bump | linstor-csi writes the four `qos.linbit.com/*` keys into `VolumeAttachment` metadata. Cozystack ships v1.13.2; bump to v1.13.3 (clones/restores otherwise inherit the source's limits). |
| `nri-volume-qos` plugin | Not shipped | Absent from the monorepo; metadata alone enforces nothing. v0.1.3, per-container; PRs [#28](https://github.com/piraeusdatastore/nri-volume-qos/pull/28)/[#29](https://github.com/piraeusdatastore/nri-volume-qos/pull/29) add live/annotation updates. |
| Per-tier ResourceQuota | Needs a `cozy-lib` fix | The quota mechanism exists and counts managed-DB PVCs, but per-StorageClass keys render broken today (below). |
| node-agent mechanism | Candidate, no prototype | Volume-wide `io.max` on `kubepods`; gated on the DRBD test. |
| User-facing API | Uses the existing field | No new tier field is added; the `storageClass` field exists already. What is missing is a managed set of tier classes and the per-tier quota. |

### QoS contract and tier immutability

- Parameters `qos.linbit.com/{rbps,wbps}` (bytes/s) and `{riops,wiops}` (ops/s); all optional. `io.max` sets a sustained rate (temporary bursts above it are allowed) and has no combined read+write limit, so a single Proxmox `iops`/`mbps_max` does not map 1:1.
- A tier is a `StorageClass`, and the app's `storageClass` field is `@immutable` (`self == oldSelf`), so a volume's tier is fixed for its life. Changing a tier means re-provisioning (Design: Changing a limit).

### Prerequisites

| Requirement | Floor | Talos 1.14.2 |
|---|---|---|
| Kubernetes | 1.26+ | Yes |
| Kernel (cgroup v2 IO controller) | 5.14+ | Yes (6.18) |
| NRI runtime (plugin path) | containerd 1.7+ | Yes (containerd 2.x); NRI on since Talos 1.14, via `machine.files` on 1.13 |
| cgroup-writeback FS (buffered writes) | ext4/xfs/btrfs/f2fs, ext4 not `data=journal` | ext4 verified (CSI default, `data=ordered`) |

## Enforcement

### What `io.max` bounds

| I/O path | Bounded? | Notes |
|---|---|---|
| Direct I/O; disk reads (miss, readahead) | Yes | Charged to the submitter. qemu `cache=none` is direct. |
| Reads served from page cache | No | No bio; the read ceiling is a device-read ceiling. |
| Buffered writes | Expected; Phase 0 measures | `blk_throtl` reaches DRBD and ext4 (non-`data=journal`) attributes writeback to the cgroup. Leaks to root: jbd2 journal, shared-inode writeback, DRBD replication I/O. jbd2 is per-volume, and on kernel >= 6.12 blk-throttle lets `REQ_META` through as debt (commit `29390bb5661d`), so the old metadata-starvation class does not apply to Talos 6.18. Measure the leak share rather than model it. |

### Mechanism and Phase 0

The default mechanism is **the upstream `linstor-csi` + `nri-volume-qos` path**, added as a system package. It writes `io.max` per container at `CreateContainer`. It ships upstream today, but is per-container: it sets no pod-parent cap, so a pod sharing a PVC gets about Nx the ceiling (CNPG plus its barman sidecar is ~2x; two pods on one RWO PVC on a node, which Kubernetes allows, is 2x). Running-container and in-place updates need upstream PRs #28/#29. **So with this path the shipped contract is per-container-per-volume until an upstream pod-parent cap exists**; do not advertise a strict per-volume cap while only this path ships.

A **node-agent** writing one `io.max` line per volume-device on `kubepods.slice` would be volume-wide (blk-throttle is hierarchical, and kubelet does not manage the `io` controller there), apply to running containers, and cover qemu. It is net-new, privileged, has no prototype, and its device-discovery, attach/detach reconcile, `daemon-reload` recovery, security and owner are not worked out here. It is a possible follow-up, not a plan.

**One fact gates both paths:** does `io.max` actually throttle a stacked DRBD device (`147:N` over a backing dm/zvol), i.e. does the bio keep its cgroup association through DRBD's worker threads? This is not confirmed from source. The `replicated` class is all DRBD, so if the answer is no, neither path works there and the feature is `local`-only until fixed upstream. This is the hard gate.

Phase 0 is two parts:
- **0a (blocks Phase 1):** validate the default path. Does `io.max` throttle buffered writes on `replicated` (DRBD) and on the default `local` (`layerList: storage`, no DRBD, where `storageClass: ""` lands)? Measure on a real CNPG `pgbench` load (not `fio --direct=1`): throttled run at or below the ceiling for `wbps`/`wiops`; TPS and p99 commit latency under a checkpoint; the usability floor; the leak share.
- **0b (timeboxed, does not block):** prototype the node-agent and test `io.max` on `kubepods` for `147:N`. Adopt it only if the per-container gap materially hurts the target workloads and the prototype holds; otherwise ship the default path and close the per-container gap upstream.

## Design

### Tiers and the user-facing API

- A tier is a named `StorageClass` the tenant selects through the existing `storageClass` field. The operator creates the tier classes (tenants cannot create `StorageClass`es; they are cluster-scoped); one LINSTOR `StorageClass` carries both the replication `layerList` and the `qos.linbit.com/*` parameters, which do not conflict. The tenant supplies no numbers, so there is no free-form limit value to validate; validation is that the chosen class exists.
- Tiers multiply with replication: a `gold` rate on `local` and on `replicated` are two classes. Keep the set small and name it explicitly.
- **Tier semantics are backend-independent** and must be defined as a ceiling (a sustained rate cap, no guaranteed floor), because backends throttle differently:

| Backend | Tier maps to | Status |
|---|---|---|
| LINSTOR | `qos.linbit.com/*` on the `StorageClass` | The target. Enforcement needs the plugin or node-agent (above). |
| proxmox-csi | `diskIOPS`/`diskMBps`, in-place via `VolumeAttributesClass` | Upstream supports it, but Cozystack does not wire the parameters and ships it only for guest clusters on `substrate: proxmox`, not managed DBs. A future option, not current. |
| blockstor | unknown | Open question: whether it exposes rate-QoS at all (below). |

### Per-tenant ceiling

- Per-volume ceilings plus a per-tier `ResourceQuota` on `<class>.storageclass.storage.k8s.io/persistentvolumeclaims` (count) and `.../requests.storage`. The PVC count bounds the "many small volumes" case; quota 0 forbids a tier. This is a coarse per-tenant bound (volume count x tier ceiling), not a single aggregate rate budget.
- **This needs a `cozy-lib` fix to work.** Managed-DB PVCs live in the tenant's management-cluster namespace and a `ResourceQuota` there counts them (the workload monitor already does). But `cozy-lib.resources.flattenResource` prefixes every non-raw key with `requests.`/`limits.`, turning `<class>.storageclass.storage.k8s.io/requests.storage` into a key for a non-existent class `requests.<class>`, which bounds nothing. Treat the flatten fix and its quota-controller path as implementation work this proposal depends on, not an existing primitive.

### Changing a limit: tier versus rate

- **Changing the tier** (gold to silver) is a different `StorageClass`, and `storageClass` is `@immutable`: for a managed Postgres this is a full re-provision, a data migration with downtime, not self-service. State this cost to the tenant. For VM disks, [cozystack/cozystack#5521](https://github.com/cozystack/cozystack/issues/5521) is the closest path.
- **Changing the rate in place** (an operator correcting a ceiling without moving tier) has no CSI path: `StorageClass` `parameters` are immutable, linstor-csi has no `ControllerModifyVolume`, and even with it external-attacher does not re-publish an attached volume's metadata. The source of truth would be the LINSTOR aux property (applied on the next attach, not a same-node restart), the `kubepods` line (node-agent), or pod annotations (nri PR #29; note the annotation applies to every CSI volume of the pod, which fits the single-PVC CNPG layout but not a per-PVC limit for multi-volume pods). Until one of these ships, in-place rate change is out of scope and the answer is re-provision.

### Multi-volume databases

Cozystack CNPG provisions one data PVC (no separate `walStorage`), so one tier covers data and WAL. If `walStorage`/tablespaces or ClickHouse multi-disk are enabled, each PVC takes a tier (the same one, or a separate class for WAL); a tier is per-volume, so there is no single limit to split.

### Plugin packaging (default path)

Add `nri-volume-qos` as a digest-pinned system package in `kube-system`. Its DaemonSet runs `privileged: true`, `system-node-critical`, and ships no tolerations (add them for tainted nodes). v0.1.3 has no tests for the plugin logic; tenant isolation rests on it, so it is a trusted-computing-base addition. **Maintenance owner: TBD** (upstream CODEOWNERS is `@piraeusdatastore/linbit-devs`; a Cozystack owner who bumps and watches it is required for acceptance).

## Enforcement observability

An unenforced limit must be visible; detection is part of Phase 1.

- **Plugin not applying:** a crash-looping plugin pod stays phase `Running`, and a tainted node without a plugin pod has none, so "non-Running pod" misses both. Use plugin-container readiness, and compare nodes running limited pods against nodes with a ready plugin.
- **Fail-open cases (plugin v0.1.3):** no device in metadata, a failed `stat`, or an unparsable value are logged and skipped. Surface them.
- **Containers that stayed unlimited after a plugin outage:** the plugin only acts at `CreateContainer`, so a container started while the plugin was down keeps no limit after the plugin recovers (readiness alone does not catch this). Detection must reconcile the declared limit against the actual `io.max` of the volume's cgroups, not just check that a plugin is ready now.
- **Fail-closed is weak as a runtime gate.** `CreateContainer` can block a new container, but a plugin transport error/timeout starts it unlimited and it gates only new containers. A node label + `nodeAffinity` gates scheduling, not execution: it does not evict a running pod and does not gate a kubelet container restart after the plugin dies, so a restarted container can come up unlimited. A node-agent would avoid this, if it holds, since its limit sits on `kubepods` independent of container lifecycle.

## Security

- **Plugin trust (default path):** `privileged`, `system-node-critical`, v0.1.3, untested at the plugin layer; a trusted-computing-base addition with a named owner.
- **Backend load is ceiling x replica count.** The limit is per-node on the logical device; DRBD kernel workers replicate each write outside the tenant cgroup, so replica writes are not throttled. Multiplier is 1 on `local`, > 1 on `replicated`. Capacity planning uses it.
- **Oversubscription.** The sum of ceilings on a node can exceed pool throughput; document an oversubscription policy, since co-tenant protection depends on it, not on the per-volume ceiling alone.
- **Coverage.** Opt-in and default-unlimited (see Overview): one unlimited volume still saturates the pool, and DRBD resync after a node failure is unbounded regardless of ceilings.

## Upgrade and rollback

- **Existing volumes are not limited retroactively.** `storageClass` is immutable, so databases provisioned before a tier exists keep their class; applying a limit to them is a re-provision. State this for the pilot's existing databases.
- **Enabling the path** is additive: add the plugin package (and the `cozy-lib` quota fix). No runtime restart on Talos 1.14; on 1.13 NRI is already enabled via `machine.files`. Non-Talos installs must enable NRI themselves.
- **Rollback.** Removing the package stops new limits but does not clear `io.max` from running containers until they restart. No data-format change.

## Failure and edge cases

| Case | Behaviour / handling |
|---|---|
| Buffered-write leaks (jbd2, shared-inode writeback, DRBD replication) | Charged to root; measure the share in Phase 0. No jbd2 metadata starvation on kernel 6.12+. |
| Shared-PVC pod (CNPG + barman) or two pods on one RWO PVC | Default path: each gets the full ceiling (~Nx). Node-agent: bounded. |
| Container restarted after the plugin dies | Default path: comes up unlimited; node-affinity does not gate a restart. |
| Write-limited CNPG replica | Falls behind on WAL flush, raising replication lag. `synchronous_commit=on` waits for the standby's WAL FLUSH (not replay); Cozystack sets `quorum.maxSyncReplicas: 0`, so no sync replicas and the primary is not blocked by default. |
| Backup under a low ceiling | `io.max` delays, does not drop; timing risk (WAL/`pg_basebackup` lag, deadline). Verify the backup restores and passes integrity. |
| VM hotplug disk (kubevirt-csi) | Attaches through an `hp-volume-*` pod; the limit likely lands there, not on qemu. Phase 3. |

## Testing

| Layer | Assertion |
|---|---|
| Unit | Admission: the chosen tier class exists. Per-tier `ResourceQuota` keys render correctly (the `cozy-lib` fix) and the apiserver accepts them. |
| Phase 0a | CNPG `pgbench` on `replicated` and `local`: throttled at/below ceiling for `wbps`/`wiops`; TPS + p99 commit latency under checkpoint; usability floor; leak share. Not `fio --direct=1`. |
| Phase 0b | node-agent `io.max` on `kubepods` throttles `147:N`. |
| Observability | On a plugin-down node and each fail-open case, the unenforced state is surfaced. |
| Backup | CNPG backup at a low ceiling restores and passes integrity. |

## Rollout

0. **Phase 0a (blocks Phase 1):** validate the default path on `replicated` and `local`, including the DRBD gate. **Phase 0b (timeboxed, parallel):** prototype the node-agent.
1. **Phase 1:** ship the `nri-volume-qos` package, the `cozy-lib` quota fix, the per-tier `ResourceQuota`, operator-created tier `StorageClass`es, and the detection. The quota ships here, not later, because a tier class is tenant-selectable through `storageClass` the moment it exists, so the isolation lever must land with it.
2. **Phase 2:** CNPG documentation of the tier set and the tier-change (re-provision) semantics, the per-backend mapping, and a dashboard. No new API field.
3. **Phase 3:** VM disks (after RWX/hotplug), generic PVCs, dashboard, docs.

## Non-goals

- A true per-tenant aggregate cross-node disk-rate budget (no cgroup spans nodes).
- A guaranteed minimum (reserved) IOPS floor; this is a ceiling only.
- In-place tier change without re-provision; in-place rate change before an upstream path exists.
- VM disks and Proxmox-style live-migration before Phase 3.

## Open questions

- **DRBD gate (Phase 0a).** Does `io.max` throttle a stacked DRBD device? If not, the feature is `local`-only until fixed upstream.
- **Owners.** Who owns the NRI plugin in Cozystack (acceptance needs this); coordination with themoriarti's #428 work.
- **`cozy-lib` quota fix.** Make per-StorageClass quota keys render unprefixed, and confirm the quota controller and admission accept them.
- **Oversubscription policy**, and whether a class carries a default tier or volumes default to unlimited.
- **blockstor.** The planned default backend: does it expose rate-QoS at all? If not, the design is LINSTOR-only.

## Alternatives considered

| Alternative | Why rejected / noted |
|---|---|
| Free-form numeric limit field per volume | Rejected: a named tier is the contract and needs no tenant-supplied numbers to validate. |
| Application-layer QoS (Postgres/cgroup tuning) | Does not cover VMs or generic volumes; duplicates the stack. |
| `VolumeAttributesClass` for in-place change | linstor-csi has no `ControllerModifyVolume`; proxmox-csi has it upstream but it is unwired in Cozystack and guest-only. |
| LINSTOR `sys/fs/blkio_throttle_*` | cgroup v1 only; Talos is cgroup v2. |
| KubeVirt native iotune field | Rejected upstream repeatedly; a hook sidecar is the only VM path (Phase 3). |
