# Per-volume disk QoS (IOPS and bandwidth limits)

- **Title:** `Per-volume disk QoS (IOPS and bandwidth limits)`
- **Author(s):** `@IvanHunters`

## Overview

- Cozystack cannot cap the IOPS or bandwidth of an individual volume. One tenant workload saturating the storage backend degrades every co-tenant on the same nodes. Proxmox operators expect a per-disk ceiling and find none.
- The enforcement machinery already ships upstream: `piraeusdatastore/linstor-csi` v1.13.2 reads QoS limits from `StorageClass` parameters and publishes them into `VolumeAttachment` metadata; the `nri-volume-qos` plugin applies them via cgroup v2 `io.max`. [cozystack/cozystack#5166](https://github.com/cozystack/cozystack/pull/5166) (merged 2026-11-13) pulled CSI to v1.13.2 and piraeus-operator to 2.12.1; the QoS code is upstream in that CSI version, not a Cozystack patch (Cozystack's CSI patches are unrelated: relocate and snapshot-node). #5166 adds neither the plugin nor the user-facing API.
- **Primary target: managed PostgreSQL (CloudNativePG).** The pilot ask is a disk ceiling for CNPG databases.
- **Scope choice to flag (see Scope).** [cozystack/cozystack#428](https://github.com/cozystack/cozystack/issues/428) asks for a limit per tenant and its maintainer comment starts with VM disks. This proposal gives a limit per volume and starts with CNPG, VMs deferred. That changes who the feature is for and is justified below. Proxmox-style VM disks and their live-migration are not covered before Phase 3.
- **Three upstream capabilities this depends on, surfaced by review and verified against source.** (1) The plugin enforces per container, not per volume: it writes `io.max` to each container's own cgroup and sets no pod-parent cap, so a CNPG pod with its barman-cloud backup sidecar on the same data PVC gets about 2x the configured limit. A volume-wide ceiling needs a pod-parent `io.max` or in-plugin aggregation, upstream in `nri-volume-qos`. (2) In-place re-limit needs the CSI `ControllerModifyVolume` RPC, which linstor-csi v1.13.2 does not implement (no `MODIFY_VOLUME` capability). (3) A fail-closed scheduling gate needs a node-labeler controller, not DaemonSet readiness alone. These are exit criteria, not assumptions, and are detailed below.
- **Buffered-write enforcement holds by code review, pending measurement.** CNPG writes data files buffered through the page cache. By the kernel source this is bounded: `blk_throtl_bio` runs for bio-based stacked devices including DRBD, and ext4 sets `SB_I_CGROUPWB` (cgroup writeback attribution) unless mounted `data=journal`. The one escape is jbd2 journal I/O, which a kernel thread charges to the root cgroup. So the earlier worry that `io.max` binds nothing on the database path does not hold; what remains is to measure the achieved rate and the jbd2 escape share (Phase 0).

## Scope and related proposals

- Builds on [cozystack/cozystack#5166](https://github.com/cozystack/cozystack/pull/5166) (CSI v1.13.2 upstream QoS, piraeus-operator 2.12.1). That PR states enforcement still needs the `nri-volume-qos` plugin, which it does not add.
- Implements [cozystack/cozystack#428](https://github.com/cozystack/cozystack/issues/428) ("IOPS limitation per tenant"); follows the integration sketch in [the maintainer comment](https://github.com/cozystack/cozystack/issues/428#issuecomment-4768582602).
- **Why per-volume and CNPG-first, against #428's per-tenant/VM-first framing:** a per-volume ceiling is the primitive the storage stack actually exposes (`StorageClass` parameters applied per PVC). Per-tenant rate control does NOT fall out of per-volume limits plus the community#48 quota: that quota bounds allocated bytes, not volume count or rate, so a tenant with 100 small volumes still gets 100x the per-volume ceiling. Per-tenant aggregate rate is a separate, unsolved knob (Open questions). CNPG is first because it is the pilot ask and because its buffered-write path is the one whose enforcement needed proving; VMs use direct I/O (qemu `cache=none`) and throttle trivially, but carry RWX/hotplug questions (see Failure and edge cases), so they are deferred, not because they are harder to throttle.
- Orthogonal to [community#48 (tenant quotas as reservation limits)](https://github.com/cozystack/community/pull/48): that bounds how much a tenant may allocate; this bounds how fast an allocated volume may go.
- Upstream: [`nri-volume-qos`](https://github.com/piraeusdatastore/nri-volume-qos) (v0.1.3), [`linstor-csi`](https://github.com/piraeusdatastore/linstor-csi) (v1.13.2), [Piraeus volume QoS how-to](https://piraeus.io/docs/stable/how-to/volume-qos/), [kernel cgroup v2 docs](https://docs.kernel.org/admin-guide/cgroup-v2.html).

## Context

### Current state

| Component | Status | Detail |
|---|---|---|
| CSI QoS parameters | Ready (upstream) | linstor-csi v1.13.2 reads the four `qos.linbit.com/*` keys in `ControllerPublishVolume` and publishes them plus the device into `VolumeAttachment` metadata on attach. Shipped via #5166. |
| NRI runtime hook | Available | Talos 1.14 stopped disabling NRI by default (Cozystack 1.7.x pins Talos 1.14.2, containerd 2.x). On Talos 1.13 (Cozystack 1.6.x) NRI is enabled through `machine.files` at `/etc/cri/conf.d/20-customization.part`, which Cozystack already writes. |
| `nri-volume-qos` plugin | Not shipped | No reference to the plugin or `qos.linbit.com` in the monorepo outside the CSI patch context. |
| Buffered-write enforcement | Holds by code, unmeasured | `blk_throtl` applies to DRBD; ext4 attributes cgroup writeback unless `data=journal`; jbd2 journal escapes to root. Measure in Phase 0. |
| User-facing limit field | Absent | No field on a database, VM disk, or generic volume; no managed `StorageClass` carrying a limit. |

### QoS contract (StorageClass parameters)

| Parameter | Controls | Units |
|---|---|---|
| `qos.linbit.com/rbps` | Read bandwidth | bytes/second |
| `qos.linbit.com/wbps` | Write bandwidth | bytes/second |
| `qos.linbit.com/riops` | Read IOPS | operations/second |
| `qos.linbit.com/wiops` | Write IOPS | operations/second |

- All optional; an omitted key leaves that dimension unlimited. Values are plain integers or Kubernetes quantities (`"40Mi"`, `"500k"`). No burst and no combined read+write limit: a Proxmox `iops=N` / `mbps_max` does not map 1:1 (see Problem).
- **`StorageClass` parameters are immutable in Kubernetes.** A limit change always means a new `StorageClass`, and affects only volumes provisioned afterwards.
- **Existing volumes** are re-limited out-of-band by setting the LINSTOR aux property, which only takes effect on the next attach (new `VolumeAttachment`); see Design §3, this is not an in-place change.

### Prerequisites (upstream)

| Requirement | Floor | Satisfied by Talos 1.14.2 |
|---|---|---|
| Kubernetes | 1.26+ | Yes |
| Linux kernel (cgroup v2 IO controller) | 5.14+ | Yes (6.x) |
| Container runtime with NRI | containerd 1.7+ or CRI-O 1.26+ | Yes (containerd 2.x) |
| Filesystem with cgroup-writeback (for buffered writes) | ext4/xfs/btrfs/f2fs, ext4 not `data=journal` | ext4, verified: cozystack `local`/`replicated` SCs set no `fsType`, and linstor-csi v1.13.2 defaults to ext4 (`data=ordered`, not `data=journal`) |

### Problem

- No lever bounds a tenant database's disk bandwidth; scheduling is coarse and does not cap throughput.
- A tenant migrating from Proxmox wants its per-disk MB/s and IOPS caps. Parity is approximate: `io.max` has no burst and no combined read+write limit, so a single Proxmox `iops` value becomes separate `riops`/`wiops` with no burst allowance.
- Pilot feedback: there is currently no way to set per-disk limits (MB/s and IOPS, as in Proxmox) for databases on Cozystack/Talos.

## Enforcement model and its limits

### What `io.max` bounds

| I/O path | Bounded? | Notes |
|---|---|---|
| Direct I/O (reads and writes) | Yes | Charged to the submitting container at submission. KubeVirt qemu `cache=none` is direct. |
| Reads from disk (cache miss, readahead) | Yes | Issue a bio, charged to the container. |
| Reads served from page cache | No | A page-cache hit issues no bio, so `io.max` cannot bound it. The read ceiling is a device-read ceiling, not a logical-read ceiling. |
| Buffered writes | Yes, with one escape | `blk_throtl` applies to DRBD; ext4 (non-`data=journal`) attributes writeback to the writing cgroup. The escape is jbd2 journal I/O, written by a kernel thread and charged to root, so metadata-journal traffic is not bounded. |

### Enforcement is a per-container-instance property, not a volume invariant

The `nri-volume-qos` plugin (v0.1.3) writes `io.max` at container start, and only then:

- **Only `CreateContainer`.** The plugin implements the `CreateContainer` NRI hook and no update hook, so a container already running when the plugin is installed never gets a limit until it restarts.
- **Every container of the pod, by pod UID, with no pod-parent cap.** The plugin resolves volumes by scanning the pod's kubelet directory (pod UID), not the container's own mounts, and `CreateContainer` fires per container, writing `io.max` to each container's leaf cgroup only. It sets no limit on the pod-parent cgroup. So every container in a pod gets an independent ceiling on every CSI volume of that pod. For CNPG this is concrete, not hypothetical: when backup is enabled the barman-cloud sidecar is injected into the instance pod and inherits every volumeMount of the postgres container (the same data PVC), so postgres and barman each get the full `io.max` on that volume, about 2x the configured limit in aggregate. The user-facing contract is a per-volume ceiling, so this gap must be closed (see Design: volume-wide enforcement), not merely documented.
- **A changed aux property reaches only a new attachment.** linstor-csi reads the aux property in `ControllerPublishVolume`, so the new value lands in a new `VolumeAttachment`. A pod restarted on the same node keeps the old limit.
- **Escape by placement.** A pod rescheduled to a node with NRI off runs unlimited; the scheduler does not consider NRI availability.

### Interference within one cgroup budget

`io.max` throttles a cgroup by direction only (`rbps`/`wbps`/`riops`/`wiops`); it does not prioritise within a direction. Two consequences for a database:

- **Checkpoint vs WAL.** A checkpoint's bulk fsync and the WAL fsync are both writes from the same cgroup and compete for one `wbps`/`wiops` budget, so a checkpoint can delay WAL commit I/O. `io.max` offers no way to prioritise WAL.
- **jbd2 priority inversion (specific to `io.max`/blk-throttle).** A throttled task that holds an ext4/jbd2 journal handle (`j_checkpoint_mutex`) can stall tasks outside the cgroup that wait on the same filesystem journal. This is a documented class (LKML 2018/2019/2024) and is specific to blk-throttle: iocost charges `REQ_META` to root and avoids it, `io.max` does not. A low ceiling on a database volume can therefore stall unrelated work on the same node.

### Phase 0 measurement

Before building the API, measure on a real CNPG buffered-write load (`pgbench`) on a DRBD ext4 volume. Throughput alone is not enough: a run can sit at or below the ceiling while commit tail-latency diverges under checkpoint. Capture:

- Unthrottled run EXCEEDS the ceiling; throttled run sustains at or below it, for both `wbps` and `wiops`. A `fio --direct=1` run is not evidence (it bypasses the buffered path).
- TPS and p99 commit latency, measured during a checkpoint, not just the average.
- The floor: the ceiling below which the database is unusable (commit latency or TPS past an agreed bound).
- The jbd2 journal escape share, and whether jbd2 priority inversion appears under load.

## Design

### 1. Ship `nri-volume-qos` as a system package

- Deploy the upstream Helm chart (`oci://ghcr.io/piraeusdatastore/nri-volume-qos`) as a system package, namespace `kube-system`. Pin chart and image by digest.
- Chart objects: `ServiceAccount`, `ClusterRole` (read on `volumeattachments`), `ClusterRoleBinding`, `DaemonSet`. The DaemonSet runs `privileged: true` with `priorityClassName: system-node-critical` by default.
- **Plugin maturity is a risk.** v0.1.3, no unit tests for the plugin logic (only metadata parsing is tested). Tenant disk isolation would rest on it. Treat a plugin bug as a tenant-isolation bug, not a cosmetic one. Maintenance owner: TBD (a named Cozystack owner is required before this becomes a trusted-computing-base dependency).
- **Volume-wide enforcement is a Phase 1 requirement, not an open question (upstream gap).** The plugin caps each container, not the volume, so the per-volume contract is not met for multi-container pods (CNPG with its barman sidecar). Closing it needs one of: a pod-parent `io.max` on the volume's device, or in-plugin aggregation so a volume's limit is split or shared across the pod's containers. Both are upstream changes in `nri-volume-qos`. Until one lands, the shipped behaviour is per-container and the contract is not honoured for shared-PVC pods; state that limitation explicitly rather than advertising a per-volume cap.
- **Pre-existing containers (upstream gap).** The plugin implements only `CreateContainer`, so a container already running when the plugin is installed stays unlimited until it restarts. NRI has a `Synchronize` hook that is called with already-running containers at plugin registration and can return `ContainerUpdate`; implementing it upstream would apply the *current* limit to running containers. It does not help re-limit (see Design §3).

### 2. NRI availability on Talos

- Talos 1.14+ (shipped): NRI on by default.
- Talos 1.13 (Cozystack 1.6.x): NRI enabled via `machine.files` at `/etc/cri/conf.d/20-customization.part`, already written by Cozystack. `CRICustomizationConfig` is a 1.14-only document and is not the 1.13 mechanism.
- Verify per node rather than assume, because a cluster can disable NRI. Without the NRI socket the plugin stub fails to connect and exits (CrashLoopBackOff), which is itself a usable not-ready signal (see Enforcement observability).

### 3. Changing a limit on a running database

This is the hardest part and has no clean answer today; it needs its own decision, not a footnote. The clean path would be the CSI `ControllerModifyVolume` RPC (behind Kubernetes `VolumeAttributesClass`), but linstor-csi v1.13.2 does not implement it and does not advertise `MODIFY_VOLUME`, so it is unavailable now and is the stated upstream exit criterion for in-place re-limit. A level-triggered plugin (NRI `Synchronize` plus a watch) does not substitute: the limit value lives in `VolumeAttachment.status.attachmentMetadata`, which linstor-csi writes only at `ControllerPublishVolume` and never rewrites for an attached volume, so re-reading it would see the old value. None of the mappings below gives an in-place re-limit:

- **Tiers:** the postgres app's `storageClass` field is `@immutable` (`self == oldSelf`), so a database cannot move to another tier through the app API at all. Changing tier means re-provisioning.
- **Generated per-app `StorageClass`:** `StorageClass` `parameters` are immutable, so a limit change mints a new `StorageClass`; the existing PV keeps the old one (new-volumes-only).
- **Aux-property:** setting the LINSTOR aux property reaches only the next `VolumeAttachment` (read in `ControllerPublishVolume`), so a pod restarted on the same node keeps the old limit; it applies on a reschedule or a detach/re-attach that creates a new attachment AND a new container. A hand-set invalid value fails the next attach with `invalid stored IO QoS limits`, so any documented command needs validation first.

For VM disks, [cozystack/cozystack#5521](https://github.com/cozystack/cozystack/issues/5521) (moving a VMDisk to another storage class) is the closest re-limit path for tiers.

### 4. User-facing API

- Limit set on the workload's own API (CNPG first), internally reaching the four `qos.linbit.com/*` parameters via one of the Design §3 mappings.

| Mapping | In-place re-limit | Main cost |
|---|---|---|
| Pre-created tiers | No (`storageClass` immutable on the app) | Operator-owned cluster-scoped SCs (clean boundary); no tier change via app API |
| Generated per-app | No (immutable SC params, new SC per change) | Cluster-scoped objects from namespaced input; GC hazard and DoS (see Security) |
| Aux-property controller | No (next attachment only) | Reconcile loop; detach/re-attach for effect; invalid value fails attach |

- Cross-cutting: a `StorageClass` is cluster-scoped, tenants namespaced. The generated option lets namespaced input drive cluster-scoped object creation. Choice left open; tiers is the safest default.

### 5. Multi-volume databases

- Cozystack CNPG currently provisions a single data PVC (no separate `walStorage`), so WAL shares the data volume and one limit covers both.
- If upstream CNPG `walStorage`/tablespace PVCs or ClickHouse multi-disk are enabled, a single data-volume limit leaves WAL (the hottest path) unbounded; the model must then limit per-PVC or distribute one limit across them.

## Enforcement observability (Phase 1, not deferred)

The goal "an unenforced limit must be visible" has a concrete basis in the plugin's own failure modes, so detection is built in Phase 1, not left open:

- **NRI off / plugin down:** the plugin crash-loops without the NRI socket, so a non-Running DaemonSet pod on a node is the not-ready signal.
- **Fail-open cases (plugin v0.1.3):** no device in the attachment metadata, a failed `stat`, or an unparsable value are each logged and skipped, leaving the volume unlimited. Surface these rather than trusting the log.
- **Pre-existing containers:** only `CreateContainer` is implemented, so containers started before the plugin was installed stay unlimited until restart.
- **Mechanism:** a reconciler comparing the declared limit against `io.max` for the volume's cgroups per node, or a plugin-exported per-limit metric, raising an operator-visible condition. Consumer: the operator.
- **Fail-closed option, and why it is not hermetic.** For an isolation feature, failing open is the wrong default. The plugin's `CreateContainer` can return an application error that blocks a container from starting when a limited volume cannot be enforced, so a fail-closed mode is mechanically possible. It is not watertight: a plugin transport error or timeout is treated as non-fatal and the container starts unlimited (fail-open), and it gates only new containers. A stronger gate is a node label (e.g. `volume-qos=ready`) with `nodeAffinity` on limited pods, but that label is not published by DaemonSet readiness on its own: it needs a small controller that watches plugin readiness per node and adds or removes the label (removing it on NotReady), or node-feature-discovery. The phrasing "driven by DaemonSet readiness" is not a built-in behaviour.

## User-facing changes

- Optional limit field (read/write IOPS and bandwidth) on CNPG app values first; later VM-disk and generic-volume. Absent means unlimited.
- **Admission validation:** reject a zero value, or define zero explicitly as unlimited in the API, so a declared `0` ceiling cannot silently mean unlimited. Keep the upper-bound and parameter-string safeguards.
- Dashboard/CRD surface (field shape, units, bounds): implementation design point.
- Operator-visible enforcement-status signal (see Enforcement observability).
- Docs: ceiling semantics, device-read vs cache-read, new-volumes-only, Proxmox-parity caveats.

## Upgrade and rollback compatibility

| Aspect | Behaviour |
|---|---|
| Existing clusters | Plugin install is additive, no runtime restart. NRI already on (Talos 1.14). |
| Existing volumes | Limits apply to newly provisioned volumes only; live volumes stay unlimited until migrated. |
| Rollback | Removing the package stops new limits, but does NOT clear `io.max` from already-running containers: an existing limit persists until the cgroup is reset or the container is replaced. Prior behaviour is restored only after those containers restart. No data-format change. |

## Security

- **Tenant-supplied limit value:** validate at admission (reject zero and negative, sane upper bound) so a tenant cannot inject arbitrary parameter strings or a provisioning-breaking value.
- **Plugin trust:** the DaemonSet is `privileged: true`, `system-node-critical`, v0.1.3, untested at the plugin layer. Tenant isolation rests on it; treat it as a trusted-computing-base addition with a named owner.
- **Cluster-scoped `StorageClass` from namespaced input:** the generated mapping lets a namespaced tenant drive cluster-scoped object creation. A generated SC still bound to a PV cannot be GC'd safely (expansion resolves `allowVolumeExpansion` by SC name; confirm during implementation), so repeated edits orphan objects (etcd-growth DoS) or break expansion. Tiers and aux-property avoid this.
- **Per-container, per-pod reality:** the limit is not per-volume; every container of a pod gets its own ceiling on every pod volume. Document so it is not mistaken for a per-volume or per-database cap.
- **Isolation needs universal coverage:** the ceiling bounds a tenant's logical rate on its DRBD device above the shared pool. The feature is opt-in and default-unlimited (tiers carry no default limit), so one unlimited volume still saturates the pool. DRBD resync after a node failure is also unbounded and loads the pool regardless of ceilings.
- **Backend load is the ceiling times the replica count.** The limit is per-node on the logical DRBD device. With Protocol C, each write is replicated synchronously to every replica, and the replica writes are issued by DRBD kernel workers outside the tenant cgroup, so they are not throttled. A ceiling of X therefore puts X on the primary's backing pool and X on each replica's, totalling X times the replica count across the shared pool(s). Capacity planning must use that multiplier.
- **Oversubscription model.** Because the quota (community#48) bounds bytes and not rate, and because each volume gets its own ceiling, the sum of ceilings on a node can exceed the pool's real throughput. Decide and document an oversubscription policy (sum of ceilings versus pool capacity), since co-tenant protection depends on it, not on the per-volume ceiling alone.

## Failure and edge cases

| Case | Behaviour | Handling |
|---|---|---|
| jbd2 journal writes | Charged to root cgroup, not bounded | Measure the share in Phase 0; document that metadata-journal traffic escapes. |
| Read served from page cache | Not bounded (no bio) | Document device-read semantics. |
| Container started before plugin install | Stays unlimited (only `CreateContainer`) | Surface via observability; restart to apply. |
| Shared-PVC pod (app + sidecar, e.g. CNPG + barman-cloud) | Each container gets the full ceiling on the shared volume; no pod-parent cap, so aggregate is about 2x | Phase 1 requirement: volume-wide enforcement upstream (pod-parent `io.max` or in-plugin aggregation). Until then the per-volume contract is not met for these pods. |
| NRI unavailable / plugin down | Volume unlimited; plugin crash-loops | Detect via non-Running DaemonSet pod (observability). |
| Pod rescheduled to NRI-off node | Runs unlimited after move | Detect, and gate placement with a node-labeler controller plus `nodeAffinity` (see Enforcement observability), not DaemonSet readiness alone. |
| Limit edited on a running workload | Aux-property: applies only on a NEW `VolumeAttachment` (reschedule or detach/re-attach), because the value is read at `ControllerPublishVolume` and the attachment metadata is not rewritten; a same-node restart keeps the old limit. `StorageClass`-backed: new volumes only | No in-place path on any mapping; see Design §3. |
| Write-limited CNPG replica | Falls behind on WAL replay; with synchronous commit this slows the primary too | Size the replica ceiling with this coupling in mind. |
| Backup under a low ceiling | `io.max` delays I/O, does not drop or error. Timing risk: WAL/`pg_basebackup` lag, replication lag, backup deadline | Characterise at a low ceiling AND verify the backup restores and passes an integrity check before any integrity claim. |
| VM hotplug disk (kubevirt-csi) | Attaches through an `hp-volume-*` pod; the limit likely lands on that pod, not qemu | Untested; changes what "VM disks" covers. Gates the VM phase. |
| RWX / live-migration volumes, DRBD replication | Upstream does not state coverage | Unverified; blocks the VM phase until tested. |

## Testing

| Layer | Assertion |
|---|---|
| Unit | Admission validation (reject zero and negative, non-quantity, over-cap). Correct mapping from app field to the four `qos.linbit.com/*` parameters. |
| Enforcement (gating, Phase 0) | CNPG `pgbench` buffered-write load on a DRBD ext4 volume: unthrottled run EXCEEDS the set ceiling; throttled run sustains at or below it; for both `wbps` and `wiops`. Not `fio --direct=1`. Also record TPS and p99 commit latency during a checkpoint, the usability floor, the jbd2 escape share, and whether jbd2 priority inversion appears. |
| Observability | On an NRI-off cluster and on each fail-open case, the unenforced state is surfaced, not silently dropped. |
| Upgrade e2e | Enable on an existing cluster: unlimited workloads undisturbed; no runtime restart on Talos 1.14. |
| Backup | CNPG backup against a volume at a low ceiling: measure lag and completion, AND restore the backup and run an integrity check. |

## Rollout

0. **Phase 0, measurement gate.** Prove buffered-write enforcement on CNPG on DRBD and quantify the jbd2 escape (Enforcement model). Phases 1+ are contingent on the result.
1. **Phase 1, enforcement path.** Ship the `nri-volume-qos` system package AND the enforcement-detection mechanism (observability is part of this phase, not later). Resolve volume-wide enforcement (the per-container gap) before advertising a per-volume cap; until the upstream fix lands, ship per-container with the limitation documented. No user API; limits set by an operator-crafted `StorageClass`.
2. **Phase 2, CNPG API.** Limit field on the managed PostgreSQL app, admission validation, the chosen mapping, and a decided answer to "changing a limit on a running database" (Design §3).
3. **Phase 3, other workloads.** VM disks (after RWX and hotplug are proven), generic PVCs, dashboard and docs.

## Open questions

- **Changing a limit on a running database (Design §3).** No mapping offers an in-place re-limit today; the supported interim path (re-provision for tiers, reschedule/detach-re-attach for aux-property) versus waiting on upstream `ControllerModifyVolume` as the exit criterion.
- **Volume-wide enforcement approach.** Pod-parent `io.max` on the device, or in-plugin aggregation across a pod's containers? Both are upstream `nri-volume-qos` changes; which one does Cozystack ask for.
- **Per-tenant aggregate rate.** Per-volume ceilings plus the community#48 byte quota do not bound a tenant's total disk rate; is a per-tenant aggregate wanted, and where would it live?
- **Buffered-write enforcement and jbd2 (Phase 0).** What rate, TPS and p99 commit latency are achieved on CNPG; how large is the journal escape; does priority inversion appear?
- **Oversubscription policy.** Sum of ceilings versus pool capacity (Security): what is the allowed ratio, and is there a default limit on tiers?
- **Enforcement observability mechanism.** Reconciler reading `io.max`, or a plugin metric, and who consumes it; and whether to run fail-closed with a node-labeler scheduling gate.
- **Clusters with NRI off.** Enable NRI from the platform (sequenced), or detect-and-report only.
- **VM/RWX/hotplug coverage.** Does the limit land on qemu or on the `hp-volume-*` pod; does it apply on dual-attached volumes?
- **blockstor contract.** blockstor is planned as the default backend in the ROADMAP; it would have to keep the `qos.linbit.com/*` parameter contract for this design to carry over.

## Alternatives considered

| Alternative | Why rejected / noted |
|---|---|
| Expose `StorageClass` directly to users | Leaks a storage primitive into tenant API; no validation; ties users to LINSTOR parameter strings. |
| Application-layer QoS (per-workload cgroup/Postgres tuning) | Does not cover VMs or generic volumes; duplicates the storage stack. Fallback for CNPG only if the Phase 0 gate fails. |
| `VolumeAttributesClass` (in-place re-limit) | Would be the clean in-place path, but linstor-csi has no `ControllerModifyVolume`, so it is not available today. |
| LINSTOR `sys/fs/blkio_throttle_*` | cgroup v1 only; Cozystack/Talos is cgroup v2. |
| KubeVirt iotune via a hook sidecar | The only way to iotune a VM disk, since KubeVirt has rejected a native field repeatedly. Relevant to the deferred VM phase. |
