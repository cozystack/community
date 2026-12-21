# Per-volume disk QoS (IOPS and bandwidth limits)

- **Title:** `Per-volume disk QoS (IOPS and bandwidth limits)`
- **Author(s):** `@IvanHunters`

## Overview

- Cozystack cannot cap the IOPS or bandwidth of an individual volume. One tenant workload saturating the storage backend degrades every co-tenant on the same nodes.
- The storage layer carries QoS parameters but nothing applies them: linstor-csi stores `qos.linbit.com/*` as resource-definition aux properties and publishes them into `VolumeAttachment` metadata; a cgroup `io.max` enforcer is missing (Cozystack ships neither candidate). Floor is linstor-csi v1.13.3, because the shipped v1.13.2 lets clones and restores inherit the source volume's limits.
- **Primary and only target for now: managed PostgreSQL (CloudNativePG).** The per-tenant lever (below) applies to CNPG volumes only, not a tenant's VMs, Kafka or Kubernetes clusters.
- **What this proposal asks to accept now:** the `tier` field and its mapping (Design), the per-CNPG reservation keys (Per-tenant), and the Phase 0 measurement that picks the enforcement mechanism. The mechanism is two-branched because the choice is a Phase 0 output.
- **It is an operator tool, not default isolation.** A tier's rate applies as soon as the tier is set (the controller writes the limit); only the per-tenant bound waits on the reservation work below (community#159 and the #48 gate), with an interim check in the meantime.

## Scope and related proposals

- **Approximates** [cozystack/cozystack#428](https://github.com/cozystack/cozystack/issues/428): per-volume rate plus a per-CNPG reservation, not a tenant's aggregate cross-node rate (a non-goal).
- **Depends on** [community#48 (Accepted)](https://github.com/cozystack/community/pull/48): the per-tenant part uses its reservation model (`pkg/reservation`, on main, which already covers storage, not just compute). It does not use the `tenant-quota` object #48 deletes.
- CNPG is first. VM disks, guest-cluster (kubevirt-csi) PVCs and hotplug are Phase 3.
- **Owners:** implementer is `@IvanHunters`. The plugin-packaging owner depends on the work split proposed on cozystack/cozystack#428 (which offers the packaging to themoriarti); it is not yet agreed, and the agreed split, including who owns the plugin, will be recorded here (open; acceptance needs it).
- Upstream: [`nri-volume-qos`](https://github.com/piraeusdatastore/nri-volume-qos), [`linstor-csi`](https://github.com/piraeusdatastore/linstor-csi), [kernel cgroup v2 docs](https://docs.kernel.org/admin-guide/cgroup-v2.html).

## Context

### Current state

| Component | Status | Detail |
| --- | --- | --- |
| CSI QoS parameters | Needs bump | Cozystack ships linstor-csi v1.13.2; bump to v1.13.3 (clone/restore inheritance fix). The aux-property read on publish (`driver.go:645-653`, `882-894`) exists in both. |
| `io.max` enforcer | Not shipped | Neither candidate mechanism is in the monorepo. |
| Per-tenant reservation | On main | `pkg/reservation` covers storage; the per-tier keys below are new. |
| `tier` API | Absent | No `tier` field on any app. |

### The `io.max` contract

- `io.max` is a sustained-rate cap with no configurable burst (the kernel allows temporary bursts above it) and no combined read+write limit, so a single Proxmox `iops`/`mbps_max` does not map 1:1.
- It bounds direct I/O and disk reads (charged to the submitter), not page-cache read hits. Buffered writes are bounded when ext4 is not `data=journal` (verified: CSI default ext4, `data=ordered`); the one real leak to root is jbd2 journal I/O (shared-inode writeback is misattributed between cgroups, not lost; DRBD replication is the bounded multiplier). On kernel 6.12+ blk-throttle passes `REQ_META` as debt, so Talos 6.18 has no metadata-starvation class.
- **DRBD is throttled.** In Linux 6.18 `blk_throtl_bio` runs in `submit_bio_noacct` (`block/blk-core.c:877`) before the driver, in the submitter/writeback cgroup; DRBD worker threads only touch the unthrottled backing device. So `io.max` on the DRBD `major:minor` bounds the tenant's writes.

### Prerequisites

| Requirement | Floor | Notes |
| --- | --- | --- |
| Kubernetes | 1.26+ | |
| Kernel (cgroup v2 IO + writeback) | 5.14+ | Talos 6.18. |
| NRI (plugin path only) | containerd 1.7+ | On since Talos 1.14. On Talos 1.13 Cozystack does not enable NRI, and the NRI default validator (below) is also a per-node `20-customization.part` stanza, on 1.14 too. The node-agent path needs no NRI. |
| cgroup-writeback FS | ext4/xfs/btrfs/f2fs | ext4 verified. |

## Mechanism (Phase 0 chooses)

The target contract is a per-volume ceiling. Two mechanisms can enforce it; the differences are structural and known now, so Phase 0 confirms a prototype rather than discovering them:

| | A. `nri-volume-qos` plugin | B. node-agent on the pod cgroup |
| --- | --- | --- |
| Granularity | Per container; a pod sharing a PVC gets ~Nx (CNPG + barman ~2x). Walks every CSI volume of the pod, so a VM `compute` container is limited but hotplug/kubevirt-csi volumes are not. | Per volume-device, volume-wide, covers qemu. |
| In-place re-limit | Rewrite the aux property, then detach/attach and restart the pod (a new `VolumeAttachment` + new container; a same-node restart keeps the old limit). | Rewrites the device line live. |
| NRI | Required (Talos 1.13 machine-config change). | None. |
| Fail-closed | Via the NRI default validator, with caveats (Observability). | None: a volume attached while the agent is down runs unlimited until the agent writes its line. |
| cgroup driver | n/a | Writes `io.max` on the pod's parent cgroup, which is `kubepods` on cgroupfs (Talos) but `kubepods.slice` on systemd (the `isp-full-generic` variant on kubeadm; k3s varies), with different nested paths. The agent must detect the driver per node, not assume Talos. |
| Backend reach | LINSTOR-specific (the controller writes LINSTOR aux properties). | Backend-independent: reads the PVC tier label and the catalogue, not the VA metadata. |
| Maturity | Ships upstream; v0.1.3, per-container logic untested. | Net-new, privileged, no prototype; device discovery, attach/detach reconcile and security unspecified. |

**Selection rule:** choose B if a prototype holds the device line across attach, detach, reboot and container restart on both cgroup drivers and passes security review; otherwise ship A, with the default validator enabled and the per-container ~Nx documented as a known limitation.

### Phase 0 measurement

On a real CNPG `pgbench` buffered-write load, on BOTH shipped classes: `replicated` (DRBD, replica multiplier > 1) and the default `local` (`layerList: storage`, no DRBD, multiplier 1, where `storageClass: ""` lands). `fio --direct=1` is not evidence.

- **Phase 0a (common, blocks Phase 1):** throttled run at/below ceiling for `wbps`/`wiops`; TPS and p99 commit latency under a checkpoint; the usability floor; the jbd2 leak share.
- **Phase 0b (node-agent prototype):** the selection-rule lifecycle test on both cgroup drivers, measured on the same load.

## Design

### The `tier` field

- A `tier` string field on the CNPG app (Phase 1; other apps in Phase 3). Optional; an empty value means the unlimited tier. It is mutable after creation (the cost of a change is in the Mechanism table), and is distinct from `storageClass`, which continues to choose replication. The chart copies the tier onto the PVC as a label, which is the limit source the controller and the node-agent read (below).
- **Tiers are an operator-defined catalogue, a single cluster `ConfigMap`** (one object, each tier a key), whose values are backend-independent: `riops`/`wiops`/`rbps`/`wbps`. Example:

  | tier | riops | wiops | rbps | wbps |
  | --- | --- | --- | --- | --- |
  | `gold` | 10000 | 10000 | 500Mi | 500Mi |
  | `silver` | 2000 | 2000 | 100Mi | 100Mi |

  A one-object `ConfigMap` is deliberate: a `ValidatingAdmissionPolicy` can take it as its single param and check `object.spec.tier in params.data`, which cozystack-api already runs over `apps.cozystack.io` kinds (`database-external-tls-policy.yaml`). One object per tier could not express "this tier exists" (a param selector ANDs over all matches), so it would need code in cozystack-api instead. The tenant supplies a name, never numbers.

### Mapping (a controller writes aux properties, no class per tier)

- **A new controller (in cozystack-api or a sidecar to it) owns the limit.** It reconciles CNPG PVCs: it reads the tier label, looks the values up in the catalogue, and writes them to the volume's LINSTOR resource definition as `Aux/qos.linbit.com/*`. This keeps the tier orthogonal to replication (no class-per-tier that would multiply by replication and by the community#155 encryption classes), and `StorageClass` immutability does not force a rebuild because the limit lives on the resource definition. The controller is necessary, not optional, because of two timing gaps verified in linstor-csi v1.13.3:
  - **Write before first attach.** linstor-csi reads the aux properties only in `ControllerPublishVolume` (`driver.go:882-911`); nothing applies them earlier. A volume attached before the write is published without limits, and external-attacher does not re-publish an attached volume, so under A it stays unlimited until a new `VolumeAttachment`. With `WaitForFirstConsumer` (the `local` default) the attach follows the new PV immediately, so the controller must write the property in that window.
  - **Re-apply after clone/restore.** v1.13.3 deletes every `qos.linbit.com/*` property the new volume's class does not request (`client/linstor.go:652-663`); since no class requests any here, a clone or restore lands unlimited. The controller must re-write the tier's limits on the cloned/restored volume.
- **Candidate B reads the PVC tier label and the catalogue directly, not the VA metadata.** That is what makes B both live (the label changes with the tier) and backend-independent; reading the VA metadata would make B as LINSTOR-specific as A and could not change a limit live, since that metadata only changes at the next publish.
- **Changing a tier:** rewrite the aux property (A) or the device line (B). Under A it applies only on the volume's next NEW `VolumeAttachment`; a same-node pod restart reuses the old VA, and a `local` volume can only reattach on its own node, so a restart may not force it. Nothing in the stack forces a detach, so under A a tier change is not immediate and detection (below) shows the mismatch until a reschedule or manual detach/attach. Under B it is live. For proxmox-csi the tier maps to a `VolumeAttributesClass` (upstream in-place, unwired in Cozystack today).

### Per-tenant ceiling (CNPG only)

- A tenant's CNPG tier budget is declared in `resourceQuotas`, following the accepted gpudevice pattern: per tier `<tier>.diskqos.cozystack.io/volumes: <count>` and over all tiers `diskqos.cozystack.io/volumes: <count>`, each CNPG volume of that tier counting as one; `unlimited.diskqos.cozystack.io/volumes` caps unlimited CNPG volumes. These are not pod resource requests, so they must not render into the namespace `ResourceQuota`. A tenant with no key is capped only by capacity. Counting volumes (not `storage` bytes) is deliberate, since `storage` is bytes.
- Setting `unlimited...` to 0 removes unlimited CNPG volumes only; it does not touch the tenant's VMs, Kafka or Kubernetes storage.
- **What this enforcement waits on, and the interim.** Three things are not on main: the per-class consumption-declaration shape (a declaration maps a fixed key to one expression, so a `<tier>.diskqos...` key is not expressible today; community#159 adds the `reserve` shape), the #48 reservation gate (#5397 for the gate plus #5401 for its controller, both open, off until #48 phase 4), and the tenant-chart filter (`packages/apps/tenant/templates/quota.yaml` drops only `gpuclass.cozystack.io` keys, so `diskqos` keys would otherwise render a spurious `tenant-quota` with inert keys and zero usage). The accepted GPU design handles the same gap with an interim check in cozystack-api (`gpu_budget.go`) plus the chart filter; this proposal does the same for the disk-tier keys, and drops the interim check once the #48 gate counts them. This is the reservation path, not a new quota object.

### Multi-volume databases

Cozystack CNPG provisions one data PVC, so one tier covers data and WAL. If `walStorage`/tablespaces or ClickHouse multi-disk are enabled, each PVC takes a tier; the aux-property mapping is per-volume, so this is expressible (a per-pod annotation source would not be).

### Plugin packaging (candidate A)

Digest-pinned system package in `kube-system`; DaemonSet `privileged`, `system-node-critical`, add tolerations for tainted nodes. v0.1.3, per-container logic untested; a TCB addition whose owner is set by the #428 split (above).

## Enforcement observability

Detection is Phase 1. For candidate A readiness is not enough: a container created while the plugin was down stays unlimited (it hooks only `CreateContainer`) and the plugin fails open (logged only at verbosity 4) when a `VolumeAttachment` is uncached or metadata is missing, so detection compares each running container's actual `io.max` against its tier. For candidate B, detection compares the device line and alerts if the agent is down (its own fail-open).

**Fail-closed (candidate A):** the NRI default validator rejects a container when a required plugin has not processed it. It is off by default (enable with `default_validator.enable = true`, a per-node `20-customization.part` change). Scope it with the pod annotation `required-plugins.noderesource.dev`, set by the CNPG chart on tiered pods, so the plugin is required only where a tier applies and static pods (and the plugin's own pod) are left alone. It does not cover a plugin that times out (recorded before the call) or the plugin's own skips.

## Security

- **Plugin trust (candidate A):** `privileged`, `system-node-critical`, v0.1.3, untested; a TCB addition.
- **Backend load is ceiling x replica count.** DRBD replicates each write from a receiver thread onto the backing device, outside the tenant cgroup and unthrottled. Multiplier 1 on `local`, > 1 on `replicated`.
- **Oversubscription.** The sum of ceilings on a node can exceed pool throughput; an oversubscription policy is an open question.
- **Coverage.** Default-unlimited, so one unlimited volume still saturates the pool, and DRBD resync is unbounded.

## Upgrade and rollback

- **Candidate A:** existing volumes are not limited until their pod restarts with the plugin present; rollback removes the package but leaves `io.max` on running containers until they restart. On Talos 1.13 enabling NRI (and the validator) is a per-node machine-config change merged into the existing `20-customization.part`.
- **Candidate B:** the agent re-limits running containers in place; rollback removes the agent and clears the device lines it wrote.

## Failure and edge cases

| Case | Behaviour / handling |
| --- | --- |
| Buffered-write leak | jbd2 to root (measure in Phase 0a); shared-inode writeback misattributed, not lost; DRBD replication is the bounded multiplier. |
| Shared-PVC pod (CNPG + barman) | A: each container gets the full ceiling (~Nx). B: bounded. |
| Tier change on a running DB | A: aux rewrite + detach/attach + pod restart. B: live. Not a rebuild. |
| Write-limited CNPG replica | Falls behind on WAL flush, raising lag. `synchronous_commit=on` waits for the standby's WAL FLUSH (not replay); Cozystack sets `quorum.maxSyncReplicas: 0`, so no sync replicas and no primary impact by default. |
| Backup under a low ceiling | `io.max` delays, does not drop; verify the backup restores and passes integrity. |

## Testing

| Layer | Assertion |
| --- | --- |
| Unit | Admission: the tier is in the catalogue; tier-to-aux mapping; the reservation keys. |
| Phase 0 | As above, both candidates on `replicated` and `local`. |
| Observability | A container (A) or device line (B) whose actual `io.max` does not match its tier is surfaced. |
| Backup | CNPG backup at a low ceiling restores and passes integrity. |

## Rollout

0. **Phase 0 (blocks Phase 1):** Phase 0a and 0b above; apply the selection rule.
1. **Phase 1:** the chosen mechanism, the detection, the `tier` field on CNPG with its catalogue and aux-mapping, and the per-CNPG reservation keys. Per-tenant enforcement rides on #48's evaluator.
2. **Phase 2:** dashboard, docs, operator UX for the catalogue.
3. **Phase 3:** VM disks (after RWX/hotplug), guest-cluster PVCs, other apps. These get their own reservation keys (not the `diskqos` CNPG keys), so a tenant's `unlimited.diskqos...` for databases keeps its meaning across the upgrade.

## Non-goals

- A true per-tenant aggregate cross-node disk-rate budget (no cgroup spans nodes).
- A guaranteed minimum (reserved) IOPS floor; this is a ceiling only.
- The lever for non-CNPG applications (VMs, Kafka, Kubernetes) before Phase 3.

## Open questions

- **Mechanism (Phase 0).** The node-agent (volume-wide, in-place, no NRI, but prototype + two cgroup drivers) versus the plugin with the validator.
- **themoriarti coordination (#428).** The work split, to be agreed there and recorded above.
- **blockstor.** On main it runs behind the same linstor-csi build (`values.yaml` `backend`), so candidate A works if blockstor keeps the aux properties; community#155 replaces linstor-csi with blockstor-csi, which must then publish the same `qos.linbit.com/*` keys.
- **Oversubscription policy.**

## Alternatives considered

| Alternative | Why rejected / noted |
| --- | --- |
| tier = a `StorageClass` the tenant selects | Classes would multiply tier x replication x encryption, and tenants would pick them by name through `storageClass`. The aux-property mapping needs no tier classes. |
| Re-home tenant limits on the `tenant-quota` ResourceQuota | #48 (Accepted) deletes that object; use its reservation model. |
| nri-volume-qos pod-annotation / live-update PRs (#28/#29) | Declined upstream (2026-12-11, issue #38); #29 also applied to every CSI volume and let any pod author change limits. |
| LINSTOR `sys/fs/blkio_throttle_*` | cgroup v1 only; Talos is cgroup v2. |
