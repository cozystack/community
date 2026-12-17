# Per-volume disk QoS (IOPS and bandwidth limits)

- **Title:** `Per-volume disk QoS (IOPS and bandwidth limits)`
- **Author(s):** `@IvanHunters`

## Overview

- Cozystack cannot cap the IOPS or bandwidth of an individual volume. One tenant workload saturating the storage backend degrades every co-tenant on the same nodes.
- The storage layer carries QoS parameters but nothing applies them: linstor-csi reads `qos.linbit.com/*` into `VolumeAttachment` metadata; a cgroup `io.max` enforcer is missing. Floor is linstor-csi v1.13.3, because the shipped v1.13.2 lets clones and restores inherit the source volume's limits.
- **Primary target: managed PostgreSQL (CloudNativePG).**
- **What this proposal asks to accept now:** the `tier` contract (Design) and the Phase 0 measurement. Phases 1-3 are revised from Phase 0's result. Everything about the enforcement mechanism below is deliberately two-branched because the choice is a Phase 0 output.
- **It is an operator tool, not default isolation.** It is opt-in; the options API offers every class unfiltered, so a tenant can run unlimited unless the operator also gives unlimited usage a reservation (Per-tenant). That lever is tenant-wide (VMs, Kafka, Kubernetes, not just databases) and its enforcement is blocked on community#48 phases 3-5, so until those merge the problem in the first bullet is not yet solved.

## Scope and related proposals

- **Approximates** [cozystack/cozystack#428](https://github.com/cozystack/cozystack/issues/428): it caps per-volume rate and bounds how many rated volumes a tenant holds, but not a tenant's aggregate cross-node disk rate (a non-goal; no cgroup spans nodes).
- **Depends on** [community#48 (Accepted)](https://github.com/cozystack/community/pull/48): the per-tenant part uses its reservation model, and #48 deletes the chart-rendered `tenant-quota` object. #48 phases 1-2 (the reservation evaluator, `pkg/reservation`, compute only) are on main; phases 3-5 (enforcement) are not.
- CNPG is first (the pilot ask; its buffered-write path is proven in Phase 0a). VM disks, guest-cluster (kubevirt-csi) PVCs and hotplug are Phase 3.
- Owners: implementer `@IvanHunters` (to be coordinated with themoriarti, who took #428 on 2026-11-18); NRI-plugin owner in Cozystack `@IvanHunters` (bumps and watches it as part of the trusted computing base).
- Upstream: [`nri-volume-qos`](https://github.com/piraeusdatastore/nri-volume-qos), [`linstor-csi`](https://github.com/piraeusdatastore/linstor-csi), [kernel cgroup v2 docs](https://docs.kernel.org/admin-guide/cgroup-v2.html).

## Context

### Current state

| Component | Status | Detail |
| --- | --- | --- |
| CSI QoS parameters | Needs bump | Cozystack ships linstor-csi v1.13.2; bump to v1.13.3 (clone/restore inheritance fix). |
| `io.max` enforcer | Not shipped | Neither candidate mechanism (below) is in the monorepo. |
| Per-tenant reservation | Blocked on #48 | `pkg/reservation` (compute) is on main; enforcement phases are not. |
| `tier` API | Absent | No `tier` field on any app. |

### The `io.max` contract

- `io.max` is a sustained-rate cap with no configurable burst (the kernel allows temporary bursts above it) and no combined read+write limit, so a single Proxmox `iops`/`mbps_max` (what a migrating operator expects) does not map 1:1.
- It bounds direct I/O and disk reads (charged to the submitter; qemu `cache=none` is direct). It does NOT bound page-cache read hits (no bio). Buffered writes are bounded when ext4 is not `data=journal` (verified: CSI default ext4, `data=ordered`); the one real leak to root is jbd2 journal I/O (measure its share in Phase 0a). On kernel 6.12+ blk-throttle passes `REQ_META` as debt, so Talos 6.18 has no metadata-starvation class.
- **DRBD is throttled.** In Linux 6.18 `blk_throtl_bio` runs in `submit_bio_noacct` (`block/blk-core.c:877`) before the bio reaches the driver, in the submitter's (or writeback) cgroup; DRBD worker threads only touch the unthrottled backing device. So `io.max` on the DRBD `major:minor` bounds the tenant's writes regardless of DRBD threading.

### Prerequisites

| Requirement | Floor | Talos (Cozystack 1.7.x pins 1.14.2) |
| --- | --- | --- |
| Kubernetes | 1.26+ | Yes |
| Kernel (cgroup v2 IO + writeback) | 5.14+ | Yes (6.18) |
| NRI (plugin path only) | containerd 1.7+ | On since Talos 1.14. On Talos 1.13 Cozystack does NOT enable NRI (it writes only `device_ownership_from_security_context`), so the plugin path there is a per-node machine-config change. The node-agent path needs no NRI. |
| cgroup-writeback FS | ext4/xfs/btrfs/f2fs | ext4 verified |

## Mechanism (Phase 0 chooses)

The target contract is a per-volume ceiling. Two mechanisms can enforce it; they differ by structure, known now, so Phase 0 confirms a prototype rather than discovering the difference:

| | A. `nri-volume-qos` plugin | B. node-agent on `kubepods` |
| --- | --- | --- |
| Granularity | Per container (`CreateContainer`); a pod sharing a PVC gets ~Nx the ceiling (CNPG + barman ~2x; two pods on one RWO PVC 2x). Walks every CSI volume of the pod, so a VM `compute` container is limited but hotplug/kubevirt-csi volumes are not. | Per volume-device, volume-wide (blk-throttle is hierarchical), covers qemu. |
| Running containers / in-place | Needs the live-update PRs #28/#29, declined upstream 2026-12-11 (moved to issue #38); unscheduled. | Rewrites the device line in place. |
| NRI | Required (so a Talos 1.13 machine-config change). | None. |
| Fail-closed | Via the NRI default validator, with caveats (Observability). | n/a (limit is not per-container). |
| Maturity | Ships upstream; v0.1.3, per-container logic untested. | Net-new, privileged, no prototype; device discovery, attach/detach reconcile and security unspecified. Talos runs kubelet with the cgroupfs driver, so the parent is `kubepods`, not `kubepods.slice`. |
| Backend reach | LINSTOR-specific (reads `qos.linbit.com` from the VA); matters for the blockstor open question. | Device-level, backend-agnostic. |

**Selection rule (operable):** choose B if a prototype holds the `kubepods` device line across attach, detach, reboot and container restart, and its privileged node-agent passes security review; otherwise ship A, with the default validator enabled and the per-container ~Nx documented as a known limitation until an upstream pod-parent cap lands.

### Phase 0 measurement

On a real CNPG `pgbench` buffered-write load, on BOTH shipped classes: `replicated` (DRBD, replica multiplier > 1) and the default `local` (`layerList: storage`, no DRBD, multiplier 1, where `storageClass: ""` lands). `fio --direct=1` is not evidence.

- **Phase 0a (common to both, blocks Phase 1):** throttled run at/below ceiling for `wbps`/`wiops`; TPS and p99 commit latency under a checkpoint; the usability floor (ceiling below which the DB is unusable); the jbd2 leak share.
- **Phase 0b (the node-agent prototype):** the selection-rule lifecycle test above, measured on the same load so A and B are compared like-for-like.

## Design

### The `tier` field

- The API is a `tier` field on the workload, separate from `storageClass`. Each backend maps the tier itself: LINSTOR to `qos.linbit.com/*`, proxmox-csi to `diskIOPS`/`diskMBps`, blockstor to whatever it exposes (open question). The tenant supplies a tier name, not numbers; validation is that the tier exists.
- Under candidate A a tier is realised as one `StorageClass` per tier (its `parameters` carry the LINSTOR keys); the `tier` field only hides the class name. Because `StorageClass` `parameters` are immutable, changing a tier is a re-provision (for Postgres, a database rebuild with downtime) unless candidate B is chosen, which rewrites the limit in place. This is why the tier is a field and not a raw `StorageClass` the tenant edits.

### Per-tenant ceiling

- A per-tenant reservation (community#48, declared on each `ApplicationDefinition`) bounds how many rated volumes a tenant holds; unlimited is itself a tier whose reservation an operator can set to 0 to forbid it. This is a coarse bound (volume count x tier ceiling), not an aggregate rate budget, and its enforcement waits on #48 phases 3-5. Do not re-home tenant limits onto the `tenant-quota` object #48 removes.

### Multi-volume databases

Cozystack CNPG provisions one data PVC, so one tier covers data and WAL. If `walStorage`/tablespaces or ClickHouse multi-disk are enabled, each PVC needs its own tier, which a per-pod limit source cannot express.

### Plugin packaging (candidate A)

Digest-pinned system package in `kube-system`; DaemonSet `privileged`, `system-node-critical`, add tolerations for tainted nodes. A trusted-computing-base addition, owned by `@IvanHunters`.

## Enforcement observability

An unenforced limit must be visible; detection is Phase 1. For candidate A, readiness is not enough: a container created while the plugin was down stays unlimited (it hooks only `CreateContainer`), and the plugin fails open (logged only at verbosity 4) when a `VolumeAttachment` is not yet cached or metadata is missing. Detection must compare each running container's actual `io.max` against its tier, not trust readiness or logs. For candidate B, detection compares the device line on `kubepods` and alerts if the agent is down.

**Fail-closed (candidate A):** the NRI default validator (NRI v0.12.0, Talos 1.14) rejects a container when a required plugin has not processed it. It is off by default (enable with `default_validator.enable = true`), takes `required_plugins` or the pod annotation `required-plugins.noderesource.dev`, and the plugin registers as `qos.linbit.com`. It covers a kubelet restart after the plugin dies and a node without the plugin; it does NOT cover a plugin that times out (recorded before the call) or the plugin's own skips. `required_plugins` is global, so static pods (and any pod on a node before the plugin starts) need `tolerate_missing_plugins_annotation` or they will not start, which is a fail-closed blast-radius question to settle.

## Security

- **Plugin trust (candidate A):** `privileged`, `system-node-critical`, v0.1.3, untested; a TCB addition owned by `@IvanHunters`.
- **Backend load is ceiling x replica count.** DRBD replicates each write to every replica from a receiver thread onto the backing device, outside the tenant cgroup and unthrottled. Multiplier 1 on `local`, > 1 on `replicated`; capacity planning uses it.
- **Oversubscription.** The sum of ceilings on a node can exceed pool throughput; an oversubscription policy is an open question.
- **Coverage.** Default-unlimited, so one unlimited volume still saturates the pool, and DRBD resync after a node failure is unbounded regardless of ceilings.

## Upgrade and rollback

- **Candidate A:** existing volumes are not limited retroactively (applying a tier is a re-provision); rollback removes the package but leaves `io.max` on running containers until they restart. On Talos 1.13 enabling NRI is a per-node machine-config change, and the existing `20-customization.part` is written `op: create`, so the NRI stanza must merge into it.
- **Candidate B:** the agent re-limits running containers in place; rollback removes the agent and must also clear the `kubepods` device lines it wrote.

## Failure and edge cases

| Case | Behaviour / handling |
| --- | --- |
| Buffered-write leak | jbd2 to root (measure in Phase 0a); shared-inode writeback is misattributed between cgroups, not lost to root; DRBD replication is the bounded multiplier. |
| Shared-PVC pod (CNPG + barman) or two pods on one RWO PVC | A: each gets the full ceiling (~Nx). B: bounded. |
| VM pod | A: `compute` is limited, hotplug/kubevirt-csi volumes are not. B: covers qemu. |
| Write-limited CNPG replica | Falls behind on WAL flush, raising lag. `synchronous_commit=on` waits for the standby's WAL FLUSH (not replay); Cozystack sets `quorum.maxSyncReplicas: 0`, so no sync replicas and no primary impact by default. |
| Backup under a low ceiling | `io.max` delays, does not drop; timing risk. Verify the backup restores and passes integrity. |

## Testing

| Layer | Assertion |
| --- | --- |
| Unit | Admission: the tier exists; tier-to-backend mapping. |
| Phase 0 | As in Phase 0 measurement, both candidates on `replicated` and `local`. |
| Observability | A container (A) or device line (B) whose actual `io.max` does not match its tier is surfaced. |
| Backup | CNPG backup at a low ceiling restores and passes integrity. |

## Rollout

0. **Phase 0 (blocks Phase 1):** Phase 0a (common) and 0b (node-agent prototype) above; apply the selection rule.
1. **Phase 1:** ship the chosen mechanism and the detection; operator-created tiers only. Per-tenant enforcement lands with #48 phases 3-5.
2. **Phase 2:** the `tier` field, its per-backend mapping, and the tier-change semantics (re-provision under A, in-place under B).
3. **Phase 3:** VM disks (after RWX/hotplug), guest-cluster PVCs, dashboard, docs.

## Non-goals

- A true per-tenant aggregate cross-node disk-rate budget (no cgroup spans nodes).
- A guaranteed minimum (reserved) IOPS floor; this is a ceiling only.
- VM disks, guest-cluster PVCs and live-migration before Phase 3.

## Open questions

- **Mechanism (Phase 0).** The selection rule above: does the node-agent prototype hold and pass security, or do we ship the plugin with the validator and documented ~Nx?
- **Coordination with themoriarti (#428).** Implementer and plugin owner are both `@IvanHunters` (stated above); the split of work against themoriarti's #428 is still to be agreed.
- **Tier catalogue.** Where tiers are defined (CRD / ConfigMap / values), who owns the set, and the admission check that a tier exists (not yet designed). Needs at least two example tiers with numbers.
- **Per-tenant coverage.** Define tiers for every application, or state which tenants the lever is for.
- **blockstor.** The planned default backend: does it expose rate-QoS? If not, candidate A (LINSTOR-specific) narrows the design.
- **Oversubscription policy** and whether a class carries a default tier.

## Alternatives considered

| Alternative | Why rejected / noted |
| --- | --- |
| tier = a `StorageClass` the tenant selects | Changing the tier would rebuild the volume (for Postgres the database), and the contract becomes a list of class names x replication. A `tier` field with per-backend mapping avoids this. |
| Re-home tenant limits on the `tenant-quota` ResourceQuota | #48 (Accepted) deletes that object; use its reservation model. |
| `VolumeAttributesClass` for in-place change | linstor-csi has no `ControllerModifyVolume`; proxmox-csi has it upstream but it is unwired in Cozystack and guest-only. |
| nri-volume-qos pod-annotation / live-update PRs (#28/#29) | Declined upstream in their current form (2026-12-11, issue #38); #29 also applied to every CSI volume and let any pod author change limits. |
| LINSTOR `sys/fs/blkio_throttle_*` | cgroup v1 only; Talos is cgroup v2. |
