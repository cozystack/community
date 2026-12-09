# Per-volume disk QoS (IOPS and bandwidth limits)

- **Title:** `Per-volume disk QoS (IOPS and bandwidth limits)`
- **Author(s):** `@IvanHunters`

## Overview

- Cozystack cannot cap the IOPS or bandwidth of an individual volume. One tenant workload saturating the storage backend degrades every co-tenant on the same nodes. Proxmox operators expect a per-disk ceiling and find none.
- The storage layer already carries the QoS parameters: `linstor-csi` reads `qos.linbit.com/{rbps,wbps,riops,wiops}` from the `StorageClass` and publishes them into `VolumeAttachment` metadata; the `nri-volume-qos` plugin applies them via cgroup v2 `io.max`. [cozystack/cozystack#5166](https://github.com/cozystack/cozystack/pull/5166) pulled CSI to v1.13.2. #5166 adds neither the plugin nor a user-facing API.
- **Floor is v1.13.3, not v1.13.2.** linstor-csi v1.13.3 (2026-11-26) fixes clones and snapshot restores inheriting the source volume's QoS limits. On the shipped v1.13.2 a clone of a golden image or a restore gets the wrong limit, so bump the floor.
- **Primary target: managed PostgreSQL (CloudNativePG).** The pilot ask is a disk ceiling for CNPG databases.
- **The contract is a per-volume ceiling. The default mechanism is the upstream `linstor-csi` + `nri-volume-qos` path; a node-agent is a possible improvement Phase 0 must prove before it is chosen.** The upstream path ships today but is per-container: a pod sharing a PVC (CNPG plus its barman sidecar, or two pods on one RWO PVC) gets about Nx the ceiling until an upstream pod-parent cap lands. The node-agent would write one `io.max` line per volume-device on the `kubepods` cgroup, which is volume-wide and in-place, but has no prototype and rests on an unproven precondition (Mechanism). Phase 0 decides.

## Scope and related proposals

- **Approximates** [cozystack/cozystack#428](https://github.com/cozystack/cozystack/issues/428) ("IOPS limitation per tenant"): it caps per-volume rate and bounds how many rated volumes a tenant holds, but does not cap a tenant's aggregate cross-node disk rate, because no cgroup spans nodes. A true per-tenant aggregate rate budget is not achievable this way and is out of scope.
- **Per-volume first, per-tenant approximated.** A per-volume ceiling is the primitive the storage stack exposes. Per-tenant control is then a named rate tier (a `StorageClass`) plus a standard `ResourceQuota` on that tier's PVC count and `requests.storage` (Design: Per-tenant). That bounds how many rated volumes a tenant creates (the "100 small volumes" gap), a coarse N x ceiling, not a single tenant rate budget; quota 0 on a tier forbids it.
- Orthogonal to [community#48 (tenant quotas as reservation limits)](https://github.com/cozystack/community/pull/48): that bounds allocated bytes; this bounds rate. The #48 byte quota does not bound disk rate, which is why the per-tier PVC-count quota is needed.
- CNPG is first because it is the pilot ask and its buffered-write path is the one whose enforcement needed proving. VM disks are Phase 3 (RWX/hotplug questions below); Proxmox-style VM live-migration is not covered before then.
- Upstream: [`nri-volume-qos`](https://github.com/piraeusdatastore/nri-volume-qos), [`linstor-csi`](https://github.com/piraeusdatastore/linstor-csi), [kernel cgroup v2 docs](https://docs.kernel.org/admin-guide/cgroup-v2.html).

## Context

### Current state

| Component | Status | Detail |
|---|---|---|
| CSI QoS parameters | Upstream ready; needs bump in Cozystack | linstor-csi reads the four `qos.linbit.com/*` keys at `ControllerPublishVolume` into `VolumeAttachment` metadata. Cozystack ships v1.13.2; bump to the v1.13.3 floor (clone/restore fix). |
| NRI runtime hook | Available | Talos 1.14 (Cozystack 1.7.x) does not disable NRI; Talos 1.13 enables it via `machine.files` at `/etc/cri/conf.d/20-customization.part`, which Cozystack writes. |
| `nri-volume-qos` plugin | Not shipped | Absent from the monorepo. v0.1.3, per-container only; PRs [#28](https://github.com/piraeusdatastore/nri-volume-qos/pull/28) (live updates) and [#29](https://github.com/piraeusdatastore/nri-volume-qos/pull/29) (limits from pod annotations) are open. |
| node-agent mechanism | Candidate, no prototype | Per-device `io.max` on `kubepods`; volume-wide and in-place, pending the Phase 0 DRBD gate. |
| User-facing API | Absent | No tier field on any app; no managed tier `StorageClass`. |

### QoS contract (StorageClass parameters)

| Parameter | Controls | Units |
|---|---|---|
| `qos.linbit.com/rbps` / `wbps` | Read / write bandwidth | bytes/second |
| `qos.linbit.com/riops` / `wiops` | Read / write IOPS | operations/second |

- All optional; omitting one leaves that dimension unlimited. `io.max` has no burst and no combined read+write limit, so a single Proxmox `iops`/`mbps_max` does not map 1:1.
- `StorageClass` `parameters` are immutable, and the app's `storageClass` field is `@immutable`: a tier is fixed for a volume's life. Changing a tier means re-provisioning (Design: Changing a limit).

### Prerequisites

| Requirement | Floor | Talos 1.14.2 |
|---|---|---|
| Kubernetes | 1.26+ | Yes |
| Kernel (cgroup v2 IO controller) | 5.14+ | Yes (6.18) |
| NRI runtime (for the plugin path) | containerd 1.7+ | Yes (containerd 2.x) |
| cgroup-writeback FS (for buffered writes) | ext4/xfs/btrfs/f2fs, ext4 not `data=journal` | ext4 verified: `local`/`replicated` SCs set no `fsType`, CSI defaults to ext4 (`data=ordered`) |

### Problem

- No lever bounds a tenant database's disk rate; scheduling is coarse and does not cap throughput.
- A tenant from Proxmox wants its per-disk MB/s and IOPS caps; parity is approximate (no burst, no combined r+w).

## Enforcement

### What `io.max` bounds

| I/O path | Bounded? | Notes |
|---|---|---|
| Direct I/O (reads and writes) | Yes | Charged to the submitter. qemu `cache=none` is direct. |
| Reads from disk (miss, readahead) | Yes | Issues a bio, charged to the container. |
| Reads served from page cache | No | No bio, so `io.max` cannot bound it. The read ceiling is a device-read ceiling. |
| Buffered writes | Yes, measure the leaks | `blk_throtl` applies to DRBD; ext4 (non-`data=journal`) attributes writeback to the writing cgroup. Known leaks to root: jbd2 journal I/O, writeback of inodes shared between cgroups, and DRBD's own replication I/O. jbd2 is per-filesystem (per-volume), so only users of that volume wait on it; on kernel >= 6.12 blk-throttle also lets `REQ_META` through as debt (commit `29390bb5661d`), so the metadata starvation of older kernels does not apply to Talos 6.18. Quantify the leak share in Phase 0 rather than modelling it. |

### Mechanism and Phase 0

The default is **candidate A** (upstream `linstor-csi` + `nri-volume-qos`): the plugin writes `io.max` per container at `CreateContainer`. It ships today, but is per-container, so a pod sharing a PVC gets ~Nx the ceiling (CNPG + barman, or two pods on one RWO PVC) until an upstream pod-parent cap lands, and running-container / in-place re-limit need upstream PRs #28/#29.

**Candidate B** (a node-agent writing one `io.max` line per volume-device on `kubepods.slice`) would be volume-wide, in-place, and cover qemu, because blk-throttle is hierarchical and kubelet does not manage the `io` controller on `kubepods` (if `io` is delegated into its `subtree_control`, a precondition). B is net-new, privileged, has no prototype, and its scheduling/security/reconcile design (device discovery, attach/detach, `daemon-reload` recovery) is not worked out here; it is a possible improvement, not a shipped plan.

**Phase 0 decides, with an operable rule:**

- **DRBD gate (hard):** does `io.max` on `kubepods` for the DRBD device `147:N` actually throttle a pod writing to it (does the bio keep its cgroup through DRBD worker threads)? Not confirmed from source. The `replicated` class is all DRBD, so if this fails, B is out and A is used.
- **Choice:** default to A unless B both passes the DRBD gate AND a prototype proves volume-wide enforcement that A's per-container gap materially needs for the target workloads; A's development cost is near zero, B's is a new agent.
- **If A is used, state the contract honestly:** on shared-PVC pods the ceiling is per-container until an upstream pod-parent cap exists. For CNPG with backup this means ~2x on the data volume. That upstream cap, or B, is the path to the true per-volume contract; do not advertise per-volume while A ships alone.

Measure on a real CNPG `pgbench` buffered-write load, on BOTH shipped classes: `replicated` (DRBD, replica multiplier > 1) and the default `local` (`layerList: storage`, no DRBD, multiplier 1, where `storageClass: ""` lands). `fio --direct=1` is not evidence for the buffered path. Capture: throttled run at/below ceiling for `wbps`/`wiops` (unthrottled exceeds); TPS and p99 commit latency under a checkpoint; the usability floor; the leak share (jbd2, shared-inode writeback).

## Design

### Tiers and the user-facing API

- The API is a named rate tier on the workload (CNPG first: a `storageClass`-like tier field). The platform does not expose backend keys; each backend maps the tier to its own parameters:

| Backend | Tier maps to | In-place re-limit |
|---|---|---|
| LINSTOR | `qos.linbit.com/*` on a `StorageClass` | No in CSI (see Changing a limit); yes via node-agent (candidate B) |
| proxmox-csi | `diskIOPS` / `diskMBps` | Yes: implements `ControllerModifyVolume` via `VolumeAttributesClass` (host-side qemu throttle) |
| blockstor | whatever it exposes | TBD; must keep the tier contract |

- **Tier semantics must be backend-independent**, because the three backends throttle at different layers (LINSTOR cgroup `io.max` has no burst; proxmox qemu `iops_rd/wr` has burst). Define a tier as a ceiling (sustained rate cap, no guaranteed floor) and document the per-backend differences, so a tier is a contract and not just a label.

### Per-tenant ceiling

- Tiers are `StorageClass`es with fixed limits, plus a standard `ResourceQuota` on `<class>.storageclass.storage.k8s.io/persistentvolumeclaims` (count) and `.../requests.storage` (bytes). The PVC count bounds the "many small volumes" case; quota 0 forbids a tier. This is a coarse per-tenant bound (volume count x tier ceiling) using existing primitives, not a true aggregate rate budget; a cross-node aggregate does not exist in cgroup.

### Changing a limit: rate versus tier

Two different operations, do not conflate them:

- **Changing the tier** (a tenant moving gold to silver) means a different `StorageClass`, and `storageClass` is `@immutable`. For a managed Postgres this is a full re-provision: a data migration with downtime, not a self-service change. This is a real UX cost and should be stated to the tenant; an in-place rate change (below) does not cover it, because the quota accounting is tied to the tier `StorageClass`. For VM disks, [cozystack/cozystack#5521](https://github.com/cozystack/cozystack/issues/5521) is the closest path.
- **Changing the rate in place** (an operator correcting a ceiling) is where the mechanism matters. The CSI `ControllerModifyVolume` RPC alone does NOT do it: linstor-csi does not implement it, and even with it the plugin reads `VolumeAttachment.status.attachmentMetadata`, written only at `ControllerPublishVolume`, which external-attacher does not re-publish for an already-attached volume. In-place re-limit therefore needs a live source on the node plus application to running containers: candidate B (rewrite the `kubepods` line), or `nri-volume-qos` PR #28 (live updates) plus #29 (limits from pod annotations). proxmox-csi already does in-place through `VolumeAttributesClass`.

### Multi-volume databases

Cozystack CNPG provisions one data PVC today (no separate `walStorage`), so one limit covers data and WAL. If `walStorage`/tablespaces or ClickHouse multi-disk are enabled, the model must limit per-PVC or split one limit across them.

### Plugin packaging (candidate A)

- Upstream Helm chart as a system package in `kube-system`, digest-pinned. DaemonSet runs `privileged: true`, `system-node-critical`; its `values.yaml` ships no tolerations, so add them for tainted nodes. v0.1.3 has no tests for the plugin logic. **Maintenance owner: TBD** (upstream CODEOWNERS is `@piraeusdatastore/linbit-devs`; a Cozystack owner who bumps and watches it is still required, and is a precondition for acceptance).

## Enforcement observability

An unenforced limit must be visible. Detection is part of Phase 1.

- **Plugin not applying:** a crash-looping plugin pod stays phase `Running`, and a node with a custom taint has no plugin pod at all, so "non-Running pod" misses both. Use plugin-container readiness, and compare nodes that run limited pods against nodes with a ready plugin.
- **Fail-open cases (plugin v0.1.3):** no device in metadata, a failed `stat`, or an unparsable value are logged and skipped, leaving the volume unlimited. Surface these.
- **Fail-closed is weak as a runtime gate.** `CreateContainer` can block a new container, but a plugin transport error/timeout starts it unlimited, and it gates only new containers. A node label + `nodeAffinity` gates scheduling, not execution: it does not evict an already-scheduled pod and does not gate a kubelet container restart after the plugin dies, so a restarted container can come up unlimited. Candidate B avoids this (the limit is on `kubepods`, independent of container lifecycle).

## Security

- **Tenant-supplied value:** validate at admission (reject zero and negative, sane upper bound).
- **Plugin trust (candidate A):** `privileged`, `system-node-critical`, v0.1.3, untested at the plugin layer; tenant isolation rests on it. Trusted-computing-base addition with a named owner.
- **Backend load is ceiling x replica count.** The limit is per-node on the logical device. With Protocol C each write is replicated to every replica by DRBD kernel workers outside the tenant cgroup, so replica writes are not throttled; a ceiling X puts X on each replica's pool. Multiplier is 1 on `local`, > 1 on `replicated`. Capacity planning uses it.
- **Oversubscription.** Each volume has its own ceiling and the quota bounds bytes not rate, so the sum of ceilings on a node can exceed pool throughput. Document an oversubscription policy; co-tenant protection depends on it.
- **Isolation needs coverage.** Opt-in, default-unlimited: one unlimited volume still saturates the pool, and DRBD resync after a node failure is unbounded regardless of ceilings.

## Failure and edge cases

| Case | Behaviour / handling |
|---|---|
| Buffered-write leaks (jbd2, shared-inode writeback, DRBD replication) | Charged to root, not bounded; measure the share in Phase 0. jbd2 metadata starvation does not apply on kernel 6.12+ (Talos 6.18). |
| Read from page cache | Not bounded (no bio); document device-read semantics. |
| Shared-PVC pod (CNPG + barman) or two pods sharing an RWO PVC on a node | Candidate A: each container/pod gets the full ceiling (~Nx). Candidate B: bounded (volume-wide). Decides A-vs-B. |
| Container restarted after the plugin dies (candidate A) | New container comes up unlimited; node-affinity does not gate a restart. Candidate B unaffected. |
| Changing the rate in place | No CSI path (linstor-csi has no `ControllerModifyVolume`; attachment metadata not re-published). Needs candidate B or nri PR #28/#29; proxmox-csi has it. |
| Write-limited CNPG replica | Falls behind on WAL flush, raising replication lag. With `synchronous_commit=on` the primary waits for the standby's WAL FLUSH (not replay); Cozystack sets `quorum.maxSyncReplicas: 0` by default, so there are no sync replicas and the primary is not blocked by default. |
| Backup under a low ceiling | `io.max` delays, does not drop; timing risk (WAL/`pg_basebackup` lag, deadline). Verify the backup restores and passes an integrity check. |
| VM hotplug disk (kubevirt-csi) | Attaches through an `hp-volume-*` pod; the limit likely lands there, not on qemu. Gates the VM phase. Candidate B (per-device on `kubepods`) would cover qemu. |

## Testing

| Layer | Assertion |
|---|---|
| Unit | Admission validation (reject zero/negative/non-quantity/over-cap); tier-to-backend mapping. |
| Phase 0 gate | CNPG `pgbench` on `replicated` (DRBD) and `local`: throttled sustains at/below ceiling for `wbps`/`wiops`; candidate B's `io.max`-on-`kubepods` actually throttles `147:N`; TPS + p99 commit latency under checkpoint; usability floor; leak share. Not `fio --direct=1`. |
| Observability | On a plugin-down node and each fail-open case, the unenforced state is surfaced. |
| Upgrade e2e | Existing clusters: unlimited workloads undisturbed; no runtime restart on Talos 1.14. |
| Backup | CNPG backup at a low ceiling restores and passes integrity. |

## Rollout

0. **Phase 0, mechanism gate.** Measure both candidates on `replicated` and `local` (above). The DRBD-throttle result picks A or B. Phases 1+ depend on it.
1. **Phase 1, enforcement + observability.** Ship the chosen mechanism and the detection. No tenant API; limits set by an operator `StorageClass`.
2. **Phase 2, tier API.** The tier field on CNPG, admission validation, per-backend mapping, per-tier `ResourceQuota`, and the rate-vs-tier change semantics above.
3. **Phase 3, other workloads.** VM disks (after RWX/hotplug), generic PVCs, dashboard, docs.

## Open questions

- **Mechanism (Phase 0).** Does `io.max` on `kubepods` throttle a stacked DRBD device? That picks candidate A or B.
- **Owners.** Who implements this ([themoriarti took #428](https://github.com/cozystack/cozystack/issues/428) on 2026-11-18: tolerations, the clone/restore fix, per-StorageClass quotas), and who owns the NRI plugin in Cozystack. Acceptance needs a named plugin owner.
- **Oversubscription policy.** Allowed ratio of summed ceilings to pool capacity; default limit on tiers (or not).
- **blockstor (blocker before the tier contract is called backend-independent).** It is the planned default backend, but whether it exposes rate-QoS at all is unknown, and the primitive today (`qos.linbit.com/*`) is LINSTOR-specific. If the default backend cannot carry a rate tier, the design's reach is narrow.
- **VM/RWX/hotplug.** Where the limit lands for a hotplug `hp-volume-*` pod; dual-attached (live-migration) volumes.

## Alternatives considered

| Alternative | Why rejected / noted |
|---|---|
| Expose `StorageClass` or backend keys to tenants | Leaks a storage primitive; no validation. The named tier replaces it. |
| Application-layer QoS (Postgres/cgroup tuning) | Does not cover VMs or generic volumes; duplicates the stack. |
| `VolumeAttributesClass` on LINSTOR | linstor-csi has no `ControllerModifyVolume`; available on proxmox-csi, not LINSTOR, today. |
| LINSTOR `sys/fs/blkio_throttle_*` | cgroup v1 only; Talos is cgroup v2. |
| KubeVirt native iotune field | Rejected upstream repeatedly; a hook sidecar is the only VM path, relevant to Phase 3. |
