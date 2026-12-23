# Per-volume disk QoS (IOPS and bandwidth limits)

- **Title:** `Per-volume disk QoS (IOPS and bandwidth limits)`
- **Author(s):** `@IvanHunters`

## Overview

- Cozystack cannot cap the IOPS or bandwidth of an individual volume. One tenant workload saturating the storage backend degrades every co-tenant on the same nodes.
- The storage layer carries QoS parameters but nothing applies them: linstor-csi stores `qos.linbit.com/*` as resource-definition aux properties and publishes them into `VolumeAttachment` metadata; a cgroup `io.max` enforcer is missing (Cozystack ships neither candidate). Floor is linstor-csi v1.13.3 (the shipped v1.13.2 lets clones and restores inherit the source volume's limits); the bump targets v1.13.4 ([cozystack/cozystack#5825](https://github.com/cozystack/cozystack/pull/5825)).
- **Primary and only target for now: managed PostgreSQL (CloudNativePG).** The per-tenant lever (below) applies to CNPG volumes only, not a tenant's VMs, Kafka or Kubernetes clusters.
- **What this proposal asks to accept now:** the `tier` field, its PVC label and the catalogue (Design), the per-CNPG reservation keys (Per-tenant), and the Phase 0 measurement that picks the enforcement mechanism. The aux-writing controller belongs to candidate A and is decided at Phase 0, not accepted now; the mechanism is two-branched for the same reason.
- **It is an operator tool, not default isolation.** It caps the tiers an operator defines; it does not isolate every tenant by default, and the per-tenant bound waits on the reservation work below (community#159 and the #48 gate), with an interim check in the meantime.

## Scope and related proposals

- **Approximates** [cozystack/cozystack#428](https://github.com/cozystack/cozystack/issues/428): per-volume rate plus a per-CNPG reservation, not a tenant's aggregate cross-node rate (a non-goal).
- **Depends on** [community#48 (Accepted)](https://github.com/cozystack/community/pull/48) for the reservation model (`pkg/reservation`, on main, already covers storage, not just compute; it does not use the `tenant-quota` object #48 deletes) and on [community#159](https://github.com/cozystack/community/pull/159) for the per-class `reserve` shape the tier keys need (Per-tenant).
- CNPG is first. VM disks, guest-cluster (kubevirt-csi) PVCs and hotplug are Phase 3.
- **Owners (split agreed on cozystack/cozystack#428, 2026-12-22):** `@IvanHunters` takes the design and user-facing API: the `tier` field, the catalogue, the reservation keys, and Phase 0. `@themoriarti` takes the linstor-csi bump to v1.13.4 ([cozystack/cozystack#5825](https://github.com/cozystack/cozystack/pull/5825), which carries the clone/restore fix) and the Proxmox-substrate mapping (a follow-up section), both backend work that neither mechanism changes. The enforcement-side owner follows the Phase 0 choice: under A, `@themoriarti` owns the `nri-volume-qos` package (tolerations, readiness alert), enabling NRI on Talos, and the aux-writing controller; under B the node-agent owner is still open.
- Upstream: [`nri-volume-qos`](https://github.com/piraeusdatastore/nri-volume-qos), [`linstor-csi`](https://github.com/piraeusdatastore/linstor-csi), [kernel cgroup v2 docs](https://docs.kernel.org/admin-guide/cgroup-v2.html).

## Context

### Current state

| Component | Status | Detail |
| --- | --- | --- |
| CSI QoS parameters | Needs bump | Cozystack ships linstor-csi v1.13.2; bump to v1.13.4 (floor v1.13.3, the clone/restore inheritance fix). The aux-property read on publish is `driver.go:882-911`. |
| `io.max` enforcer | Not shipped | Neither candidate mechanism is in the monorepo. |
| Per-tenant reservation | Partly on main | `pkg/reservation` covers storage; the per-tier keys and the gate that counts them are new (Per-tenant). |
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
| NRI | Required; auto-on since Talos 1.14, and the default-validator is a per-node machine-config change on every Talos version (Observability). | None. |
| Fail-closed | Via the NRI default validator, with caveats (Observability). | None: a volume attached while the agent is down runs unlimited until the agent writes its line. |
| cgroup driver | n/a | Writes `io.max` on the pod's parent cgroup, which is `kubepods` on cgroupfs (Talos) but `kubepods.slice` on systemd (the `isp-full-generic` variant on kubeadm; k3s varies), with different nested paths. The agent must detect the driver per node, not assume Talos. |
| Backend reach | LINSTOR-specific (the controller writes LINSTOR aux properties). | Backend-independent: reads the PVC tier label and the catalogue, not the VA metadata. |
| Maturity | Ships upstream; v0.1.3, per-container logic untested. | Net-new, privileged, no prototype; device discovery, attach/detach reconcile and security unspecified. |

**Selection rule:** choose B if a prototype holds the device line across attach, detach, reboot and container restart on both cgroup drivers, and passes a security review of the privileged agent (its device discovery, its per-node cgroup-driver detection, and that it writes only `io.max`). B needs no separate first-attach test: it rewrites the line live and self-heals when the agent returns, where A does not. Otherwise ship A, with the default validator enabled and the per-container ~Nx documented as a known limitation, provided it passes a first-attach test: with the limit-writing controller scaled to zero, a new, a cloned and a restored tiered volume each come up with `io.max` already set on the first container (Design: Mapping covers how). If neither mechanism passes its test, the feature waits on the upstream change that closes the gap rather than shipping unlimited-by-default.

### Phase 0 measurement

On a real CNPG `pgbench` buffered-write load, on BOTH shipped classes: `replicated` (DRBD, replica multiplier > 1) and the default `local` (`layerList: storage`, no DRBD, multiplier 1, where `storageClass: ""` lands). `fio --direct=1` is not evidence.

- **Phase 0a (common, blocks Phase 1):** throttled run at/below ceiling for `wbps`/`wiops`; TPS and p99 commit latency under a checkpoint; the usability floor; the jbd2 leak share.
- **Phase 0b (node-agent prototype):** the selection-rule lifecycle test on both cgroup drivers, measured on the same load.

## Design

### The `tier` field

- A `tier` string field on the CNPG app (Phase 1; other apps in Phase 3). Optional; an empty value means the unlimited tier. It is mutable after creation (the cost of a change is in the Mechanism table), and is distinct from `storageClass`, which continues to choose replication. The chart always copies the tier onto the PVC as a label, with an explicit value for the unlimited tier, which is the limit source the controller and the node-agent read (below). The explicit value matters because CNPG's inherited labels are only added or updated, never removed, so a database moving from `gold` back to empty would otherwise keep the stale `gold` label and its limit. The unlimited tier is a reserved label value the catalogue may not redefine; on a downgrade to it the controller clears the aux property (A) or the agent clears the device line (B).
- **Tiers are an operator-defined catalogue, a single cluster `ConfigMap`** (one object, each tier a key), whose values are backend-independent: `riops`/`wiops`/`rbps`/`wbps`. Example:

  | tier | riops | wiops | rbps | wbps |
  | --- | --- | --- | --- | --- |
  | `gold` | 10000 | 10000 | 500Mi | 500Mi |
  | `silver` | 2000 | 2000 | 100Mi | 100Mi |

  A one-object `ConfigMap` is deliberate: a `ValidatingAdmissionPolicy` can take it as its single param and check `object.spec.tier == "" || object.spec.tier in params.data` (empty is the unlimited tier), which cozystack-api already runs over `apps.cozystack.io` kinds (`database-external-tls-policy.yaml`). One object per tier could not express "this tier exists" (a param selector ANDs over all matches), so it would need code in cozystack-api instead. The tenant supplies a name, never numbers.

### Mapping (a controller writes aux properties, no class per tier)

- **Under candidate A, a separate controller owns the limit** (its own component, not cozystack-api: cozystack-api is the tenant-facing API server and has no LINSTOR access, and giving it LINSTOR credentials and a reconcile loop for one app on one backend is the wrong place). It reconciles CNPG PVCs: reads the tier label, looks the values up in the catalogue, and writes them to the LINSTOR resource definition as `Aux/qos.linbit.com/*`. This keeps the tier orthogonal to replication (no class-per-tier that would multiply by replication and by the community#155 encryption classes), and `StorageClass` immutability does not force a rebuild because the limit lives on the resource definition. Candidate B does not need this controller; it reads the label and catalogue directly.
  - **Write before first attach is a race the controller alone does not close.** linstor-csi reads the aux properties only in `ControllerPublishVolume` (`driver.go:882-911`); nothing applies them earlier. The controller and the attach run independently once the PV exists, so if the controller is slow or down the attach goes first and the volume runs unlimited until a new `VolumeAttachment`, which nothing forces; the NRI validator does not catch it, because the plugin ran and found no metadata. A clone or restore has the same race (next bullet).
  - Closing this by construction is the Phase 0 condition for A (Selection rule). The option to try: set the qos aux inside `CreateVolume`, which already receives the PVC name and namespace (`driver.go:640-643`) and already does a PVC `Get` on one path, so Cozystack's own linstor-csi image (the one #5825 bumps; owner `@themoriarti`) could resolve the tier label against the catalogue and write the limit at provisioning. Open points: the consistency-group create path assembles its properties separately, later tier changes still need the controller, and the write must be re-checked against blockstor-csi (#155).
  - **Re-apply after clone/restore.** v1.13.3 deletes every `qos.linbit.com/*` property the new volume's class does not request (`client/linstor.go:652-663`); since no class requests any here, a clone or restore lands unlimited. The controller must re-write the tier's limits on the cloned/restored volume.
- **Candidate B reads the PVC tier label and the catalogue directly, not the VA metadata.** That is what makes B both live (the label changes with the tier) and backend-independent; reading the VA metadata would make B as LINSTOR-specific as A and could not change a limit live, since that metadata only changes at the next publish.
- **Changing a tier:** rewrite the aux property (A) or the device line (B). Under A it applies only on the volume's next NEW `VolumeAttachment`; a same-node pod restart reuses the old VA, and a `local` volume can only reattach on its own node, so a restart may not force it. Nothing in the stack forces a detach, so under A a tier change is not immediate and detection (below) shows the mismatch until a reschedule or manual detach/attach. Under B it is live. The proxmox-vm substrate has native per-disk throttling instead of cgroup `io.max`; `@themoriarti` will add that mapping as a follow-up section.

### Per-tenant ceiling (CNPG only)

- A tenant's CNPG tier budget is declared in `resourceQuotas`, following the accepted gpudevice pattern: per tier `<tier>.diskqos.cozystack.io/volumes: <count>` and over all tiers `diskqos.cozystack.io/volumes: <count>`, each CNPG volume of that tier counting as one; `unlimited.diskqos.cozystack.io/volumes` caps unlimited CNPG volumes. These are not pod resource requests, so they must not render into the namespace `ResourceQuota`. A tenant with no key is capped only by capacity. The budget counts volumes, not `storage` bytes.
- Setting `unlimited...` to 0 removes unlimited CNPG volumes only; it does not touch the tenant's VMs, Kafka or Kubernetes storage.
- **What this enforcement waits on, and the interim.** Three things are not on main: the per-class consumption-declaration shape (a declaration maps a fixed key to one expression, so a `<tier>.diskqos...` key is not expressible today; community#159 adds the `reserve` shape), the #48 reservation gate (#5397 for the gate plus #5401 for its controller, both open, off until #48 phase 4), and the tenant-chart filter (`packages/apps/tenant/templates/quota.yaml` drops only `gpuclass.cozystack.io` keys, so `diskqos` keys would otherwise render a spurious `tenant-quota` with inert keys and zero usage). The accepted GPU design handles the same gap with an interim check in cozystack-api (`gpu_budget.go`) plus the chart filter; this proposal does the same for the disk-tier keys, and drops the interim check once the #48 gate counts them. This is the reservation path, not a new quota object.

### Multi-volume databases

Cozystack CNPG provisions one data PVC, so one tier covers data and WAL. Different tiers per PVC (a separate `walStorage` or tablespace tier) are out of scope: CNPG propagates one inherited label set to every PVC of the cluster, so one tier applies database-wide. The limit is still per-volume underneath (aux property or device line), so a multi-PVC database gets the tier on each of its volumes, not a shared pool.

### Plugin packaging (candidate A)

Digest-pinned system package in `kube-system`; DaemonSet `privileged`, `system-node-critical`, with tolerations for tainted nodes. Owner is `@themoriarti` under the #428 split (Scope).

## Enforcement observability

Detection is Phase 1. For candidate A readiness is not enough: a container created while the plugin was down stays unlimited (it hooks only `CreateContainer`) and the plugin fails open (logged only at verbosity 4) when a `VolumeAttachment` is uncached or metadata is missing, so detection compares each running container's actual `io.max` against its tier. For candidate B, detection compares the device line and alerts if the agent is down (its own fail-open).

**Fail-closed (candidate A):** the NRI default validator rejects a container when a required plugin has not processed it. It is off by default (enable with `default_validator.enable = true`, a per-node `20-customization.part` change). Scope it with the pod annotation `required-plugins.noderesource.dev`, set by the CNPG chart on tiered pods, so the plugin is required only where a tier applies and static pods (and the plugin's own pod) are left alone. It does not cover a plugin that times out (recorded before the call) or the plugin's own skips.

## Security

- **Plugin trust (candidate A):** `privileged`, `system-node-critical`, v0.1.3, untested; a TCB addition.
- **Backend load is ceiling x replica count.** DRBD replicates each write from a receiver thread onto the backing device, outside the tenant cgroup and unthrottled. Multiplier 1 on `local`, > 1 on `replicated`.
- **Oversubscription.** The sum of ceilings on a node can exceed pool throughput; an oversubscription policy is an open question.
- **Coverage.** Default-unlimited, so one unlimited volume still saturates the pool, and DRBD resync is unbounded.
- **Who may set the tier label.** The PVC label is the limit source (B reads it; A's controller reads it), so relabelling a PVC directly would change the limit and the reservation count. The tenant surface is the `tier` field, which the chart renders into the label; Phase 1 must confirm tenant RBAC does not allow writing PVC metadata directly.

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
1. **Phase 1:** the chosen mechanism, the detection, the `tier` field on CNPG with its catalogue (and, under A, the aux mapping), and the per-CNPG reservation keys with the interim cozystack-api check until the #48 gate counts them.
2. **Phase 2:** dashboard, docs, operator UX for the catalogue.
3. **Phase 3:** VM disks (after RWX/hotplug), guest-cluster PVCs, other apps. These get their own reservation keys (not the `diskqos` CNPG keys), so a tenant's `unlimited.diskqos...` for databases keeps its meaning across the upgrade.

## Non-goals

- A true per-tenant aggregate cross-node disk-rate budget (no cgroup spans nodes).
- A guaranteed minimum (reserved) IOPS floor; this is a ceiling only.
- The lever for non-CNPG applications (VMs, Kafka, Kubernetes) before Phase 3.

## Open questions

- **Mechanism (Phase 0).** The node-agent (volume-wide, in-place, no NRI, but prototype + two cgroup drivers) versus the plugin with the validator.
- **blockstor-csi.** community#155 (merged 2026-12-22) replaces linstor-csi with blockstor-csi, specified to behave as linstor-csi v1.13.2 for ordinary classes. So under A blockstor-csi must both keep the `Aux/qos.linbit.com/*` properties and carry the v1.13.3 clone/restore fix (v1.13.2 is below the floor). Candidate B is unaffected (it reads the PVC label, not the backend).
- **Oversubscription policy.**

## Alternatives considered

| Alternative | Why rejected / noted |
| --- | --- |
| tier = a `StorageClass` the tenant selects | Classes would multiply tier x replication x encryption, and tenants would pick them by name through `storageClass`. Neither mechanism needs tier classes. |
| Re-home tenant limits on the `tenant-quota` ResourceQuota | #48 (Accepted) deletes that object; use its reservation model. |
| nri-volume-qos pod-annotation / live-update PRs (#28/#29) | Declined upstream (2026-12-11, issue #38); #29 also applied to every CSI volume and let any pod author change limits. |
| LINSTOR `sys/fs/blkio_throttle_*` | cgroup v1 only; Talos is cgroup v2. |
