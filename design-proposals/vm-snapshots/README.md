# Disk and VM snapshots through the backup API

- **Title:** `Disk and VM snapshots through the backup API`
- **Author(s):** `@kvaps`

## Overview

Tenants can take an instant, point-in-time snapshot of a `VMDisk` or of a whole `VMInstance`, keep it next to the volume in the same storage, and roll the disk or the VM back to it, or restore it into a new disk. Snapshots are a new strategy of the existing backup API (`backups.cozystack.io`): a `BackupJob` against a snapshot class produces a `Backup` that points at a CSI `VolumeSnapshot` or a KubeVirt `VirtualMachineSnapshot`, and a `RestoreJob` rolls back from it. Nothing is copied out of the storage system, so a snapshot takes seconds whatever the disk size. It is also not a backup: it disappears with the storage it lives on, and the API and documentation say so.

## Scope and related proposals

- Builds on the backup API (`api/backups/v1alpha1/DESIGN.md`). The driver is one more strategy of the in-tree backupstrategy-controller, next to the existing ones ([cozystack/cozystack#5703](https://github.com/cozystack/cozystack/pull/5703)), and ships in its chart.
- Reuses the in-place restore mechanics that the Velero strategy already has for `VMInstance` and `VMDisk` (suspend the release, halt the VM, swap the PVC, let CDI adopt it).
- Related: configurable retention ([cozystack/community#77](https://github.com/cozystack/community/pull/77)) and backup storage quota ([cozystack/community#50](https://github.com/cozystack/community/pull/50)). Snapshots consume pool capacity and should be counted by the same mechanism; until then the strategy has a limit of its own (see Scheduling and retention).
- Deferred: snapshots of managed-service volumes (Postgres and the like have engine-native backups); cross-namespace restore; restoring a whole VM under a new name.

## Decisions

## Context

The backup API has `BackupClass`, `Plan`, `BackupJob`, `Backup` and `RestoreJob`. Strategies are CRDs in `strategy.backups.cozystack.io`, matched to an application kind by the class. A `VMInstance` or `VMDisk` is backed up today by the `Velero` strategy (`packages/system/backupstrategy-controller/templates/strategy-velero-vminstance-default.yaml`). Velero takes a CSI snapshot, the data mover copies it to the S3 bucket, and the snapshot is released. Restore is in-place (the VM is halted and the old PVC is kept as `<name>-orig-<hash>`) or a copy.

The platform already ships everything a snapshot needs underneath:

- snapshot-controller;
- the default `VolumeSnapshotClass` `linstor-snapshots`, which covers every LINSTOR storage class. The pool behind the class has to be LVM-thin or ZFS: LINSTOR cannot snapshot a volume on thick LVM;
- `linstor-group-snapshots`;
- KubeVirt v1.9.0, where the `Snapshot` feature gate is Beta and on by default.

Nothing in the tree takes a `VolumeSnapshot` or a `VirtualMachineSnapshot` that outlives a job, though, and tenant users have no rights on either API. (Velero's CSI plugin creates short-lived `VolumeSnapshot` objects during a backup, and the CSI driver of a tenant Kubernetes cluster may create them in the tenant namespace through its own service account.)

### The problem

- A user about to upgrade a guest OS wants to "save the disk as it is now and go back if it breaks". Today the only tool is a full backup to S3. It takes as long as copying the disk, and its restore takes as long again.
- Users coming from VMware, OpenNebula or OpenStack expect disk snapshots and VM snapshots as a basic VM feature, with revert.
- An operator building a portal on top of Cozystack has no platform object to map "snapshot" and "revert" onto.

## Goals

- A tenant takes a snapshot of a `VMDisk` or of a `VMInstance`, on demand or on a `Plan` schedule, with the backup objects they already use.
- A snapshot of a running VM is crash-consistent at least, and filesystem-consistent when the guest agent is present.
- A tenant reverts a disk or a VM to a snapshot in place, and can restore a disk snapshot into a new `VMDisk`.
- Deleting the `Backup` deletes the snapshot. In this version only an administrator can delete one, as with every other `Backup`; tenants get the right in the next step of the rollout.
- Works with any CSI driver that implements snapshots, not only LINSTOR.

### Non-goals

- Snapshots including guest memory. KubeVirt has no way to capture and restore memory and device state:
  - `VirtualMachineSnapshot` holds volumes and the VM spec only;
  - a memory dump (`virtctl memory-dump`) is for forensics, and the [KubeVirt user guide](https://kubevirt.io/user-guide/compute/memory_dump/) states it "is not used for saving VM state and resuming it later";
  - there is no save/restore of a running VMI;
  - a KubeVirt maintainer put it as "we do not do memory snapshot" ([kubevirt/kubevirt#10609](https://github.com/kubevirt/kubevirt/issues/10609)), and the [enhancement for online snapshots through QEMU external snapshots](https://github.com/kubevirt/enhancements/blob/main/veps/sig-storage/321-online-vmsnapshot-qemu-external-snapshots/vep.md) lists memory capture as a non-goal.

  Platforms that offer memory snapshots get them from qcow2 internal snapshots ([OpenNebula's KVM driver](https://docs.opennebula.io/7.0/product/operation_references/hypervisor_configuration/kvm_driver/) requires every disk to be qcow2), which a raw block volume on LINSTOR, Ceph RBD or a SAN does not have. If KubeVirt grows the capability ([kubevirt/kubevirt#18054](https://github.com/kubevirt/kubevirt/issues/18054) tracks the discussion), the strategy can expose it as an option without changing this API.
- Off-site durability. That is what the Velero strategy is for, and a snapshot class does not replace it.
- Snapshots of volumes that no `VMDisk` owns.

## Design

### 1. A `Snapshot` strategy

The driver runs in the backupstrategy-controller. Its chart ships the CRD always, and the default strategy and a `BackupClass` that binds `VMInstance` and `VMDisk` to it only when an administrator sets `snapshot.enabled`, which is `false` by default. On the platform it is set through the `cozystack.cozystack-platform` Package, as `spec.components.platform.values.backupSnapshot: {enabled: true}`.

```yaml
apiVersion: strategy.backups.cozystack.io/v1alpha1
kind: Snapshot
metadata:
  name: cozy-default-snapshot
spec:
  # How long a snapshot may take to become ready before the job fails and the
  # snapshot is deleted. For a VMInstance also how long the guest may stay frozen.
  failureDeadline: 5m
---
apiVersion: backups.cozystack.io/v1alpha1
kind: BackupClass
metadata:
  name: snapshot
spec:
  strategies:
    - application: {apiGroup: apps.cozystack.io, kind: VMDisk}
      strategyRef: {apiGroup: strategy.backups.cozystack.io, kind: Snapshot, name: cozy-default-snapshot}
    - application: {apiGroup: apps.cozystack.io, kind: VMInstance}
      strategyRef: {apiGroup: strategy.backups.cozystack.io, kind: Snapshot, name: cozy-default-snapshot}
```

The class is called `snapshot`, not `default`, and its documentation says plainly that it is not a backup. It stays a class of its own: `cozy-default` never routes to it, so no kind is bound to two strategies in one class.

The strategy does not name a `VolumeSnapshotClass`. A `VMDisk` snapshot uses the class of the volume's CSI driver that is marked default, or the driver's only class, and KubeVirt picks one per volume for a `VMInstance` with no way to pass another, so a field would have worked for one kind of the two. When a driver has several classes and not exactly one of them is marked default, the job fails and says which annotation marks one.

### 2. Taking a snapshot

- `VMDisk` → one `VolumeSnapshot` of the disk's PVC. It is crash-consistent; a running VM is not frozen. A user who wants consistency snapshots the `VMInstance`.
- `VMInstance` → one KubeVirt `VirtualMachineSnapshot`. KubeVirt freezes the guest filesystems through the guest agent when one runs, snapshots every disk, thaws, and records the VM spec in `VirtualMachineSnapshotContent`. Without an agent the snapshot is crash-consistent, and the `Backup` says which one it got.

The driver writes a `Backup` with `driverMetadata` naming the snapshot object and its UID, `status.underlyingResources` listing the disks it covers, and no `artifact` URI, since nothing left the cluster. The snapshot objects live in the tenant's namespace and are not writable by the tenant. While a snapshot is being taken the `BackupJob` owns it, so deleting the job deletes it; once it is ready the `Backup` does.

The disks recorded are the ones the `VMInstance` lists. If the VM does not have the same disks yet, because its release has not caught up with an edit, the job fails rather than record a list the snapshot does not hold.

### 3. Restoring

What a `RestoreJob` can ask of this strategy:

| Field | Applies to | Meaning |
|---|---|---|
| (none) | `VMDisk`, `VMInstance` | Revert in place. |
| `spec.targetApplicationRef` to a new `VMDisk` name | `VMDisk` | Restore into a new disk; the source is untouched. Naming the `Backup`'s own disk is a revert in place, the same as leaving the field out. |
| `spec.options.keepOriginalPVC` | in place | Unset: the replaced claims are kept as `<name>-orig-<hash>` until the revert has succeeded, and deleted then. `true`: they are kept after it too. `false`: they are never kept. |

`spec.options` is decoded strictly: an unknown key fails the job. `targetNamespace` is refused, since a snapshot is restored only in its own namespace; the other options of the Velero strategy are accepted and change nothing. A job whose spec is edited after it started fails.

**A disk in place.** Refused while a pod uses the disk, with a message to stop the VM or to revert the `VMInstance` instead, as the Velero strategy does. Otherwise the driver suspends the `VMDisk` release, moves the claim aside, creates one with the same name whose `dataSource` is the snapshot, resumes the release and forces one upgrade, which recreates the DataVolume the preparation removed. This is the Velero strategy's in-place path with the data mover swapped for `dataSource`. The new claim carries `cdi.kubevirt.io/storage.populatedFor: <DataVolume name>`, which the backed-up claim brings along on the Velero path and a claim made from `dataSource` does not have; without it CDI refuses the DataVolume.

The use of the disk is checked on every pass until the claim has been moved. A tenant can still start a VM between the last check and the move. The old data is then not lost, unless `keepOriginalPVC: false` asked for that: its volume is bound to the `-orig-` claim, and the job fails on the next pass and names it.

**A VM in place.**

1. Compare the disks. The snapshot holds the disks the VM had when it was taken. If the `VMInstance` lists others now, the revert is refused with the disks to attach or detach: KubeVirt would roll back or bring back a detached disk and drop a new one from the VM. The revert is also refused while a pod other than the VM's own uses one of the disks.
2. Suspend the `VMInstance` release and the release of every disk, keep the VM's spec in an annotation on the VM, halt it, and move the claims aside.
3. Create a `VirtualMachineRestore` with `volumeRestorePolicy: InPlace` for the same VM and wait for it. `InPlace` restores each claim under the name the `VMDisk` release renders; the default policy would leave the VM on `restore-<uid>-<volume>` claims no `VMDisk` owns.
4. Resume and upgrade the disks' releases, then write the VM's spec back, then resume and upgrade its own release. KubeVirt copies the snapshot's whole VM spec onto the VM, so this step is what makes a revert restore disk data and not the CPU, memory or networks of that time. The run strategy comes back with the spec, so a VM its owner had halted stays halted.
5. Wait for the releases and the disks, and only then drop the kept claims.

The VM keeps its name. It keeps its address and MAC wherever the platform keeps them across a restart: with kube-ovn on the default network, and with a `PortClaim` in a VPC. On the default network of cozyplane a restarted VM gets a new address, revert or not.

**A disk into a new `VMDisk`.** The driver creates a PVC from the snapshot and a `VMDisk` that adopts it, the same handoff the VM import controller uses. Both are made with `Create` only: a `VMDisk` or a claim that already has the name and does not carry the job's UID fails the job. A failed restore removes what it created, and so does deleting the `RestoreJob` before it has finished.

**When a revert does not finish.** Each wait has its own deadline of half an hour: for a running `BackupJob`, for the preparation, for KubeVirt's restore, and for the releases and the disks to come up on the restored claims. A revert that is slow at every stage can therefore take about two hours to fail. A release whose upgrade fails does not end the job at once: helm-controller retries the upgrade, so the revert waits for it within the last of those deadlines, and fails immediately only when helm-controller reports the release `Stalled`. A release that cannot be resumed, or cannot be asked to upgrade, counts against the same deadline.

A failed revert keeps the old claims and names them, the suspended releases and the annotation with the VM's spec in its message; its `VirtualMachineRestore` is deleted, since KubeVirt starts no other for the VM next to it. Deleting an unfinished `RestoreJob` deletes its `VirtualMachineRestore` too. It puts the VM and its releases back if no disk was touched yet, and otherwise leaves the same list in a Warning event. A new `RestoreJob` from the same `Backup` then completes the revert, and the claims the first job kept stay until an administrator deletes them.

On a storage class that binds on first use, the restored claim holds no data until a VM uses it. The revert of a disk succeeds without waiting for that, and so does the revert of a VM that does not start by itself; a VM that starts by itself is waited for. Unless `keepOriginalPVC: false` was set, the claims from before such a revert are kept and named in the job's message. Tenants cannot delete a claim, so an administrator removes them.

### 4. Scheduling and retention

A `Plan` with the `snapshot` class takes snapshots on a schedule, like any other plan. Nothing in the backup API deletes old `Backup` objects today: a `Plan` never does, and tenants cannot.

So the strategy bounds them itself. `snapshot.maxPerApplication` in the controller's chart, `backupSnapshot.maxPerApplication` in the platform values (10 by default, 0 for no limit), is the most snapshots kept of one `VMInstance` or one `VMDisk`, whoever took them. It applies to every `Snapshot` strategy, an administrator's own included, whether or not the default class is enabled. The limit is per application, not per volume: a disk attached to a VM can be held by ten snapshots of its own and ten of the VM.

A job over the limit fails, says so, and deletes nothing: rotation would let a schedule delete the one snapshot a user took on purpose before an upgrade. A schedule that needs rotation waits for community#77. Until then a `Plan` on this class takes snapshots up to the limit and fails every run after that, and a tenant who has reached the limit cannot take another snapshot until an administrator deletes a `Backup`.

The limit counts snapshots, not bytes. A thin snapshot can grow to the size of its disk as the disk is rewritten, and the driver does not look at the free space of the pool. That is why the class is off by default.

### 5. Tenant surface

Tenants keep using `BackupJob`, `Backup`, `RestoreJob` and `Plan`, with no new tenant-writable kind. The dashboard's Backups section shows snapshots as backups of class `snapshot`. A separate "Snapshots" view filtered by class is a UI follow-up.

## User-facing changes

- A new backup class `snapshot`, once an administrator enables it.
- In the dashboard, snapshot backups and restores appear in the existing Backups section.
- Documentation: a page on snapshots versus backups, and on what consistency each kind gives. It is not written yet; until it is, the description of the `Snapshot` kind is the only place that says a snapshot is not a backup.

## Upgrade and rollback compatibility

- Additive: a new CRD, and a new strategy and class when enabled. Existing classes and backups are unchanged.
- Turning `snapshot.enabled` off again removes the class and the strategy, so no new snapshot can be taken. The driver stays, and existing `Backup` objects can still be restored and deleted.
- Rolling the platform back to a release without the driver leaves the `Backup` objects and their snapshots in place, and restores of them fail. Deleting such a `Backup` still deletes its snapshot, through the owner reference.

## Security

- No new tenant-writable objects and no new tenant rights in this version. A tenant cannot delete a snapshot `Backup` yet; see Rollout.
- The controller's service account gets, cluster-wide: get, list, create, update and delete on `volumesnapshots` and `virtualmachinesnapshots`; get, create and delete on `virtualmachinerestores`; read access to the snapshot and storage classes; create and delete on `vmdisks`; update and patch on `persistentvolumeclaims`. Moving claims, suspending releases and halting VMs use the rights the Velero strategy already has.
- RBAC cannot limit those to one application, so the isolation between applications is the driver's checks, each with a unit test:
  - the application is a `VMDisk` or a `VMInstance`. For a `BackupJob` the API group comes from the class route, which only an administrator writes, and the default class routes `apps.cozystack.io`; the driver checks the kind. A `targetApplicationRef` has to be of the same kind and, when it names a group, of `apps.cozystack.io`;
  - an in-place revert only ever targets the `Backup`'s own `applicationRef`, in the job's namespace, and that application must still exist;
  - the snapshot named in `driverMetadata` is looked up in that namespace and must have the recorded UID, so an object re-created under the same name is neither restored nor deleted;
  - a claim, a `VMDisk` or a `VirtualMachineRestore` is reused or deleted only when it carries the job's UID.
- State a revert needs later is kept on objects tenants cannot write, the VM and its releases, not on the `RestoreJob`, which they can edit.
- A `VolumeSnapshotClass` whose `deletionPolicy` is not `Delete` is refused, since the data would outlive the `Backup` and the namespace. KubeVirt picks the class of a `VMInstance` disk itself, and a StorageProfile can point it at another class than the driver's default one the check covers.
- A restore into a new disk stays in the source namespace.
- Snapshots take space in a pool tenants share, and no quota counts it until community#50 lands. `maxPerApplication` bounds the number per application, not the space, and a tenant can create more applications. The tenant chart cannot express an object-count quota today (`resourceQuotas` prefixes unknown keys with `requests.` and `limits.`), so the proposal does not rely on one.

## Failure and edge cases

- The storage class's CSI driver has no `VolumeSnapshotClass` → the job fails with a message naming the driver; nothing is half-created.
- A `VolumeSnapshot` does not become `readyToUse` within `failureDeadline` → the job fails with the snapshot's `status.error` in the message, and the `VolumeSnapshot` is deleted.
- The pool cannot take snapshots, as LINSTOR on thick LVM cannot → the `VolumeSnapshot` never becomes ready, and the job fails as above with the driver's error.
- The application already has `maxPerApplication` snapshots → the job fails and names the limit; nothing is created or deleted.
- The guest agent does not respond within `failureDeadline` → KubeVirt fails the snapshot and unfreezes, and the job fails. The VM keeps running.
- A VM is reverted while another restore of it runs → refused, as concurrent Velero restores are (cozystack#4754). The same goes for a revert of a `VMDisk` and a restore of the `VMInstance` it is attached to, since both replace the same claim.
- A snapshot restore starts while a started `BackupJob` of any class runs for the application → it waits, for up to half an hour. A `BackupJob` that has not started already waits for a restore into its application.
- A release the revert needs was suspended by an administrator → refused, since the revert would have to resume it.
- The disk was resized after the snapshot → the revert brings it back at the snapshot's size, and the release upgrade after the revert grows it again to the `VMDisk`'s `storage` value.
- The `VMInstance` or `VMDisk` was deleted → in this version its `Backup` objects and snapshots stay; step 3 of the rollout changes that. A revert in place is refused; a disk snapshot can be restored into a new `VMDisk`. A LINSTOR snapshot keeps its source resource alive, so the space is freed only when an administrator deletes the `Backup` objects.

## Testing

Done with cozystack#5703:

- Unit: the strategy's job and restore state machines, against fake clients, and chart tests for the switch and the limit.
- By hand, on a three-node cluster with LINSTOR on a ZFS thin pool, KubeVirt v1.9.0 and kube-ovn: a snapshot and a revert of a running VM with three disks and a guest agent, with the release applied server-side and client-side; a disk reverted in place and restored into a new disk; the refusals; the limit; a `RestoreJob` deleted before and after the claims were moved; a `Backup` deleted.

Not done yet:

- e2e in CI: snapshot a running VM with a guest agent; write a marker file; revert; check the marker is gone and, on a network that keeps addresses across a restart, that the VM has the same address and MAC. Snapshot a `VMDisk` and restore it into a new disk.
- A storage class that binds on first consumer. The driver's handling of it has only unit tests.
- A guest without an agent, and a VM in a VPC.
- A cluster that was upgraded from an older Flux, where releases are still applied client-side. The client-side run above was switched by hand.
- The half-hour deadlines.
- LVM-thin pools, and a CSI driver other than LINSTOR.
- Deleting a `VMDisk` that has snapshots.

## Rollout

1. The driver and the `snapshot` class, off by default and enabled by an administrator. Shipped in cozystack#5703.
2. Tenants delete their own snapshot `Backup` objects. "Snapshot, upgrade the guest, check, delete the snapshot" needs it, a tenant at the limit has no other way to take another snapshot, and a snapshot protects nothing from whoever can overwrite the disk. The tenant admin role of the backup controller gets `delete` on `backups`, without `deletecollection`. RBAC cannot select by field, so a ValidatingAdmissionPolicy shipped with the backup controller refuses a tenant's delete unless `spec.strategyRef` is a `Snapshot` strategy. The driver holds the deletion of a `Backup` while an unfinished `RestoreJob` reads it. e2e: a tenant deletes a snapshot `Backup`, and is refused deleting a Velero one.
3. Snapshots go with their application: deleting a `VMDisk` or a `VMInstance` deletes its snapshot `Backup` objects. Bringing back a deleted disk is what a backup is for. A snapshot left behind holds the space of a disk the tenant's quota no longer counts, so only with this step does the limit per application bound a tenant's snapshots by its storage quota.
4. Dashboard: a Snapshots view filtered by class, with a delete action.
5. On by default, not before steps 2 and 3 have shipped, the space snapshots take is counted (community#50) and the e2e test runs in CI. `snapshot` stays a class of its own then too.

## Open questions

- Is a separate tenant-facing name ("Snapshot" objects as aliases over `BackupJob`) worth its maintenance, or is the class name enough?

## Alternatives considered

- A separate `snapshots.cozystack.io` API. Clearer naming, but it would duplicate `Plan`, job lifecycles, RBAC and the dashboard section, all of which the backup API already has. The difference between a snapshot and a backup is where the data lives, and that is a strategy property. The price is that a snapshot inherits the rules of a `Backup`, which were made for off-site copies: tenants cannot delete one, and nothing rotates them. The open questions come from that.
- Expose `VolumeSnapshot` and `VirtualMachineSnapshot` to tenants directly. It needs no driver, but tenants would get rights on raw storage objects, there would be no in-place revert workflow and no scheduling, and the dashboard would need a third model.
- Velero with the data mover turned off. Velero can keep native snapshots, but its restore path still goes through Velero's resource restore and namespace mapping, which a quick in-place revert does not need. It also ties snapshots to Velero being installed.
- Memory-inclusive VM snapshots. Not available in KubeVirt; see Non-goals.
