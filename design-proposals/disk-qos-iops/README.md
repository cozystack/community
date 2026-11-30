# Per-volume disk QoS (IOPS and bandwidth limits)

- **Title:** `Per-volume disk QoS (IOPS and bandwidth limits)`
- **Author(s):** `@IvanHunters`

## Overview

- Cozystack cannot cap the IOPS or bandwidth of an individual volume. One tenant workload saturating the storage backend degrades every co-tenant on the same nodes. Proxmox operators expect a per-disk ceiling and find none.
- The enforcement machinery already ships upstream: `piraeusdatastore/linstor-csi` v1.13.2 reads QoS limits from `StorageClass` parameters and publishes them into `VolumeAttachment` metadata; the `nri-volume-qos` plugin applies them via cgroup v2 `io.max`. [cozystack/cozystack#5166](https://github.com/cozystack/cozystack/pull/5166) (merged 2026-11-13) pulled CSI to v1.13.2 and piraeus-operator to 2.12.1; the QoS code is upstream in that CSI version, not a Cozystack patch (Cozystack's CSI patches are unrelated: relocate and snapshot-node). #5166 adds neither the plugin nor the user-facing API.
- **Primary target: managed PostgreSQL (CloudNativePG).** The pilot ask is a disk ceiling for CNPG databases.
- **Scope choice to flag (see Scope).** [cozystack/cozystack#428](https://github.com/cozystack/cozystack/issues/428) asks for a limit per tenant and its maintainer comment starts with VM disks. This proposal gives a limit per volume and starts with CNPG, VMs deferred. That changes who the feature is for and is justified below.
- **Buffered-write enforcement holds by code review, pending measurement.** CNPG writes data files buffered through the page cache. By the kernel source this is bounded: `blk_throtl_bio` runs for bio-based stacked devices including DRBD, and ext4 sets `SB_I_CGROUPWB` (cgroup writeback attribution) unless mounted `data=journal`. The one escape is jbd2 journal I/O, which a kernel thread charges to the root cgroup. So the earlier worry that `io.max` binds nothing on the database path does not hold; what remains is to measure the achieved rate and the jbd2 escape share (Phase 0).

## Scope and related proposals

- Builds on [cozystack/cozystack#5166](https://github.com/cozystack/cozystack/pull/5166) (CSI v1.13.2 upstream QoS, piraeus-operator 2.12.1). That PR states enforcement still needs the `nri-volume-qos` plugin, which it does not add.
- Implements [cozystack/cozystack#428](https://github.com/cozystack/cozystack/issues/428) ("IOPS limitation per tenant"); follows the integration sketch in [the maintainer comment](https://github.com/cozystack/cozystack/issues/428#issuecomment-4768582602).
- **Why per-volume and CNPG-first, against #428's per-tenant/VM-first framing:** a per-volume ceiling is the primitive the storage stack actually exposes (`StorageClass` parameters applied per PVC); per-tenant control composes from per-volume limits plus quota, but is not a separate knob. CNPG is first because it is the pilot ask and because its buffered-write path is the one whose enforcement needed proving; VMs use direct I/O (qemu `cache=none`) and throttle trivially, but carry RWX/hotplug questions (see Failure and edge cases), so they are deferred, not because they are harder to throttle.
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
| Filesystem with cgroup-writeback (for buffered writes) | ext4/xfs/btrfs/f2fs, ext4 not `data=journal` | Confirm LINSTOR `fsType` (CSI default ext4) |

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
- **Every container of the pod, by pod UID.** The plugin resolves volumes by scanning the pod's kubelet directory (pod UID), not the container's own mounts, and `CreateContainer` fires per container. So every container in a pod gets an independent `io.max` for every CSI volume of that pod. A pod with an app container and a sidecar sharing one PVC yields two independent ceilings on that volume, not a shared one.
- **A changed aux property reaches only a new attachment.** linstor-csi reads the aux property in `ControllerPublishVolume`, so the new value lands in a new `VolumeAttachment`. A pod restarted on the same node keeps the old limit.
- **Escape by placement.** A pod rescheduled to a node with NRI off runs unlimited; the scheduler does not consider NRI availability.

### Phase 0 measurement

Before building the API, measure on a real CNPG buffered-write load (`pgbench`) on a DRBD ext4 volume: the unthrottled run must exceed the ceiling, the throttled run must sustain at or below it, for both `wbps` and `wiops`. Quantify the jbd2 journal escape share. A `fio --direct=1` run is not evidence for this gate (it bypasses the buffered path).

## Design

### 1. Ship `nri-volume-qos` as a system package

- Deploy the upstream Helm chart (`oci://ghcr.io/piraeusdatastore/nri-volume-qos`) as a system package, namespace `kube-system`. Pin chart and image by digest.
- Chart objects: `ServiceAccount`, `ClusterRole` (read on `volumeattachments`), `ClusterRoleBinding`, `DaemonSet`. The DaemonSet runs `privileged: true` with `priorityClassName: system-node-critical` by default.
- **Plugin maturity is a risk.** v0.1.3, no unit tests for the plugin logic (only metadata parsing is tested). Tenant disk isolation would rest on it. Name the maintenance owner if upstream stalls, and treat a plugin bug as a tenant-isolation bug, not a cosmetic one.

### 2. NRI availability on Talos

- Talos 1.14+ (shipped): NRI on by default.
- Talos 1.13 (Cozystack 1.6.x): NRI enabled via `machine.files` at `/etc/cri/conf.d/20-customization.part`, already written by Cozystack. `CRICustomizationConfig` is a 1.14-only document and is not the 1.13 mechanism.
- Verify per node rather than assume, because a cluster can disable NRI. Without the NRI socket the plugin stub fails to connect and exits (CrashLoopBackOff), which is itself a usable not-ready signal (see Enforcement observability).

### 3. Changing a limit on a running database

This is the hardest part and has no clean answer today; it needs its own decision, not a footnote. None of the mappings gives an in-place re-limit:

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
- **Isolation needs universal coverage:** the ceiling bounds a tenant's logical rate on its DRBD device above the shared pool. Opt-in and default-unlimited, so one unlimited volume still saturates the pool. DRBD resync after a node failure is also unbounded and loads the pool regardless of ceilings.

## Failure and edge cases

| Case | Behaviour | Handling |
|---|---|---|
| jbd2 journal writes | Charged to root cgroup, not bounded | Measure the share in Phase 0; document that metadata-journal traffic escapes. |
| Read served from page cache | Not bounded (no bio) | Document device-read semantics. |
| Container started before plugin install | Stays unlimited (only `CreateContainer`) | Surface via observability; restart to apply. |
| Shared-PVC pod (app + sidecar) | Each container gets an independent ceiling on the volume | Document; open question whether to enforce an aggregate or support one-container-per-volume only. |
| NRI unavailable / plugin down | Volume unlimited; plugin crash-loops | Detect via non-Running DaemonSet pod (observability). |
| Pod rescheduled to NRI-off node | Runs unlimited after move | Same detection; consider NRI-availability as a scheduling signal. |
| Limit edited on a running workload | Aux-property: next container start. `StorageClass`-backed: new volumes only; a restart does not re-limit an existing volume | Documented per mapping. |
| Write-limited CNPG replica | Falls behind on WAL replay; with synchronous commit this slows the primary too | Size the replica ceiling with this coupling in mind. |
| Backup under a low ceiling | `io.max` delays I/O, does not drop or error. Timing risk: WAL/`pg_basebackup` lag, replication lag, backup deadline | Characterise at a low ceiling AND verify the backup restores and passes an integrity check before any integrity claim. |
| VM hotplug disk (kubevirt-csi) | Attaches through an `hp-volume-*` pod; the limit likely lands on that pod, not qemu | Untested; changes what "VM disks" covers. Gates the VM phase. |
| RWX / live-migration volumes, DRBD replication | Upstream does not state coverage | Unverified; blocks the VM phase until tested. |

## Testing

| Layer | Assertion |
|---|---|
| Unit | Admission validation (reject zero and negative, non-quantity, over-cap). Correct mapping from app field to the four `qos.linbit.com/*` parameters. |
| Enforcement (gating, Phase 0) | CNPG `pgbench` buffered-write load on a DRBD ext4 volume: unthrottled run EXCEEDS the set ceiling; throttled run sustains at or below it; for both `wbps` and `wiops`. Not `fio --direct=1`. Report the jbd2 escape share. |
| Observability | On an NRI-off cluster and on each fail-open case, the unenforced state is surfaced, not silently dropped. |
| Upgrade e2e | Enable on an existing cluster: unlimited workloads undisturbed; no runtime restart on Talos 1.14. |
| Backup | CNPG backup against a volume at a low ceiling: measure lag and completion, AND restore the backup and run an integrity check. |

## Rollout

0. **Phase 0, measurement gate.** Prove buffered-write enforcement on CNPG on DRBD and quantify the jbd2 escape (Enforcement model). Phases 1+ are contingent on the result.
1. **Phase 1, enforcement path.** Ship the `nri-volume-qos` system package AND the enforcement-detection mechanism (observability is part of this phase, not later). No user API; limits set by an operator-crafted `StorageClass`.
2. **Phase 2, CNPG API.** Limit field on the managed PostgreSQL app, admission validation, the chosen mapping, and a decided answer to "changing a limit on a running database" (Design §3).
3. **Phase 3, other workloads.** VM disks (after RWX and hotplug are proven), generic PVCs, dashboard and docs.

## Open questions

- **Changing a limit on a running database (Design §3).** No mapping offers an in-place re-limit today; which path (re-provision, aux-property + reschedule, or a future `ControllerModifyVolume`) is the supported one?
- **Buffered-write enforcement and jbd2 escape (Phase 0).** What rate is achieved on CNPG, and how large is the journal escape?
- **Shared-PVC pods.** Enforce an aggregate across a pod's containers, or support only one container per volume?
- **Enforcement observability mechanism.** Reconciler reading `io.max`, or a plugin metric, and who consumes it.
- **Clusters with NRI off.** Enable NRI from the platform (sequenced), or detect-and-report only.
- **VM/RWX/hotplug coverage.** Does the limit land on qemu or on the `hp-volume-*` pod; does it apply on dual-attached volumes?
- **Composition with tenant quotas and defaults.** How a ceiling sits alongside community#48; default limit or opt-in.

## Alternatives considered

| Alternative | Why rejected / noted |
|---|---|
| Expose `StorageClass` directly to users | Leaks a storage primitive into tenant API; no validation; ties users to LINSTOR parameter strings. |
| Application-layer QoS (per-workload cgroup/Postgres tuning) | Does not cover VMs or generic volumes; duplicates the storage stack. Fallback for CNPG only if the Phase 0 gate fails. |
| `VolumeAttributesClass` (in-place re-limit) | Would be the clean in-place path, but linstor-csi has no `ControllerModifyVolume`, so it is not available today. |
| LINSTOR `sys/fs/blkio_throttle_*` | cgroup v1 only; Cozystack/Talos is cgroup v2. |
| KubeVirt iotune via a hook sidecar | The only way to iotune a VM disk, since KubeVirt has rejected a native field repeatedly. Relevant to the deferred VM phase. |

Note: blockstor is planned as the default backend in the ROADMAP, so it would have to keep the `qos.linbit.com/*` parameter contract for this design to carry over.
