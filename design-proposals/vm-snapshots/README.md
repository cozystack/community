# Disk and VM snapshots through the backup API

- **Title:** `Disk and VM snapshots through the backup API`
- **Author(s):** `@kvaps`

## Overview

Tenants can take an instant, point-in-time snapshot of a `VMDisk` or of a whole `VMInstance`, keep it next to the volume in the same storage, and roll the disk or the VM back to it, or restore it into a new disk. Snapshots are a new strategy of the existing backup API (`backups.cozystack.io`): a `BackupJob` against a snapshot class produces a `Backup` that points at a CSI `VolumeSnapshot` or a KubeVirt `VirtualMachineSnapshot`, and a `RestoreJob` rolls back from it. Nothing is copied out of the storage system, so a snapshot takes seconds whatever the disk size. It is also not a backup: it disappears with the storage it lives on, and the API and documentation say so.

## Scope and related proposals

- Builds on the backup API (`api/backups/v1alpha1/DESIGN.md`) and on the out-of-tree driver contract from [cozystack/cozystack#5492](https://github.com/cozystack/cozystack/pull/5492): the snapshot driver is a strategy package of its own, not a new case in the in-tree controller.
- Reuses the in-place restore mechanics that the Velero strategy already has for `VMInstance` and `VMDisk` (suspend the release, halt the VM, swap the PVC, let CDI adopt it).
- Related: configurable retention ([cozystack/community#77](https://github.com/cozystack/community/pull/77)) and backup storage quota ([cozystack/community#50](https://github.com/cozystack/community/pull/50)). Snapshots consume pool capacity and should be counted by the same mechanism.
- Deferred: snapshots of managed-service volumes (Postgres and the like have engine-native backups); cross-namespace restore; restoring a whole VM under a new name.

## Decisions

## Context

The backup API has `BackupClass`, `Plan`, `BackupJob`, `Backup` and `RestoreJob`. Strategies are CRDs in `strategy.backups.cozystack.io`, matched to an application kind by the class. A `VMInstance` or `VMDisk` is backed up today by the `Velero` strategy (`packages/system/backupstrategy-controller/templates/strategy-velero-vminstance-default.yaml`). Velero takes a CSI snapshot, the data mover copies it to the S3 bucket, and the snapshot is released. Restore is in-place (the VM is halted and the old PVC is kept as `<name>-orig-<hash>`) or a copy.

The platform already ships everything a snapshot needs underneath:

- snapshot-controller;
- the default `VolumeSnapshotClass` `linstor-snapshots`, which covers every LINSTOR storage class including ZFS and ZFS-thin pools;
- `linstor-group-snapshots`;
- KubeVirt v1.9.0, where the `Snapshot` feature gate is Beta and on by default.

Nothing in the tree creates a `VolumeSnapshot` or a `VirtualMachineSnapshot`, though, and tenants have no rights on either API.

### The problem

- A user about to upgrade a guest OS wants to "save the disk as it is now and go back if it breaks". Today the only tool is a full backup to S3. It takes as long as copying the disk, and its restore takes as long again.
- Users coming from VMware, OpenNebula or OpenStack expect disk snapshots and VM snapshots as a basic VM feature, with revert.
- An operator building a portal on top of Cozystack has no platform object to map "snapshot" and "revert" onto.

## Goals

- A tenant takes a snapshot of a `VMDisk` or of a `VMInstance`, on demand or on a `Plan` schedule, with the backup objects they already use.
- A snapshot of a running VM is crash-consistent at least, and filesystem-consistent when the guest agent is present.
- A tenant reverts a disk or a VM to a snapshot in place, and can restore a disk snapshot into a new `VMDisk`.
- Deleting the `Backup` deletes the snapshot.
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

The strategy lives in its own package, `cozystack.backup-strategy-snapshot`, under the #5492 contract. It ships its CRD, its controller, and a `BackupClass` fragment that binds `VMInstance` and `VMDisk` to it.

```yaml
apiVersion: strategy.backups.cozystack.io/v1alpha1
kind: Snapshot
metadata:
  name: cozy-default-snapshot
spec:
  # Empty: the default VolumeSnapshotClass of each volume's CSI driver.
  volumeSnapshotClassName: ""
  # VMInstance only: how long the guest may stay frozen before the snapshot fails.
  failureDeadline: 5m
---
apiVersion: backups.cozystack.io/v1alpha1
kind: BackupClass
metadata:
  name: snapshot
  labels:
    backups.cozystack.io/class: snapshot
spec:
  strategies:
    - application: {apiGroup: apps.cozystack.io, kind: VMDisk}
      strategyRef: {apiGroup: strategy.backups.cozystack.io, kind: Snapshot, name: cozy-default-snapshot}
    - application: {apiGroup: apps.cozystack.io, kind: VMInstance}
      strategyRef: {apiGroup: strategy.backups.cozystack.io, kind: Snapshot, name: cozy-default-snapshot}
```

The class is called `snapshot`, not `default`, and its documentation says plainly that it is not a backup.

### 2. Taking a snapshot

- `VMDisk` → one `VolumeSnapshot` of the disk's PVC. It is crash-consistent; a running VM is not frozen. A user who wants consistency snapshots the `VMInstance`.
- `VMInstance` → one KubeVirt `VirtualMachineSnapshot`. KubeVirt freezes the guest filesystems through the guest agent when one runs, snapshots every disk, thaws, and records the VM spec in `VirtualMachineSnapshotContent`. Without an agent the snapshot is crash-consistent, and the `Backup` says which one it got.

The driver writes a `Backup` with `driverMetadata` naming the snapshot object, `status.underlyingResources` listing the disks it covers, and no `artifact` URI, since nothing left the cluster. The snapshot objects live in the tenant's namespace, are owned by the `Backup`, and are not writable by the tenant.

### 3. Restoring

`RestoreJob.spec.options` for this strategy:

| Option | Applies to | Meaning |
|---|---|---|
| (none) | `VMDisk`, `VMInstance` | Revert in place. |
| `targetApplicationRef` to a new `VMDisk` name | `VMDisk` | Restore into a new disk; the source is untouched. |
| `keepOriginalPVC` (default `true`) | in place | Keep the replaced PVC as `<name>-orig-<hash>`, as the Velero strategy does. |

- Revert a disk in place: refused while a running VM uses the disk, with a message to stop it or to revert the `VMInstance` instead, as the Velero strategy does. Otherwise suspend the `VMDisk` release, replace the PVC with one whose `dataSource` is the snapshot, let CDI adopt it, resume the release and have it upgrade once, so it recreates the DataVolume the preparation removed. This is the Velero strategy's in-place path with the data mover swapped for `dataSource`.
- Revert a VM in place: suspend the release, halt the VM (`VirtualMachineRestore` requires it), apply a `VirtualMachineRestore` targeting the same VM, wait for it to complete, then resume and start the VM. The restore rewrites only volumes. The VM keeps its name, and its address and MAC are kept wherever the platform keeps them across a restart, which on cozyplane means a VM in a VPC with its `PortClaim`; on the default network a restarted VM gets a new address and MAC, revert or not.
- Restore a disk into a new `VMDisk`: create a PVC from the snapshot and a `VMDisk` that adopts it, the same handoff the VM import controller uses.

### 4. Scheduling and retention

A `Plan` with the `snapshot` class takes snapshots on a schedule, like any other plan. Retention follows the backup API's retention rules once community#77 lands; until then, old `Backup` objects are deleted by the user or by the plan's existing cleanup, and their snapshots with them.

### 5. Tenant surface

Tenants keep using `BackupJob`, `Backup`, `RestoreJob` and `Plan`, with no new tenant-writable kind. The dashboard's Backups section shows snapshots as backups of class `snapshot`. A separate "Snapshots" view filtered by class is a UI follow-up.

## User-facing changes

- A new backup class `snapshot`, shipped by the strategy package when it is enabled.
- In the dashboard, snapshot backups and restores appear in the existing Backups section.
- Documentation: a page on snapshots versus backups, and on what consistency each kind gives.

## Upgrade and rollback compatibility

- Additive: a new package, a new CRD and a new class. Existing classes and backups are unchanged.
- Removing the package: existing `Backup` objects of class `snapshot` lose their driver. Their `VolumeSnapshot` objects stay until the `Backup` is deleted, and restores fail with `DriverNotInstalled`, per the #5492 contract.

## Security

- No new tenant-writable objects. The driver's service account creates `VolumeSnapshot`, `VirtualMachineSnapshot` and `VirtualMachineRestore` in tenant namespaces, scoped to objects owned by the application named in the job.
- A restore into a new disk stays in the source namespace.
- Snapshots count against the tenant's storage in the backing pool. Until community#50 lands, an operator bounds them with `VolumeSnapshot` object-count quotas.

## Failure and edge cases

- The storage class's CSI driver has no `VolumeSnapshotClass` → the job fails with a message naming the driver; nothing is half-created.
- The guest agent does not respond within `failureDeadline` → KubeVirt fails the snapshot and unfreezes, and the job fails. The VM keeps running.
- A VM is reverted while another restore of it runs → refused, as concurrent Velero restores are (cozystack#4754).
- The snapshot's PVC was resized after the snapshot → the restored disk has the snapshot's size; growing it again is the user's call.
- The `VMDisk` is deleted → its snapshots go with their `Backup` objects. A LINSTOR snapshot keeps its source resource alive until then, so the deletion completes only after the backups are gone.

## Testing

- Unit: the strategy's job and restore state machines, against fake clients.
- e2e: snapshot a running VM with a guest agent; write a marker file; revert; check the marker is gone and the VM keeps its address. Snapshot a `VMDisk` and restore it into a new disk.
- Manual on LINSTOR over ZFS-thin and LVM-thin pools, and on one non-LINSTOR CSI driver.

## Rollout

1. The strategy package and the `snapshot` class, opt-in.
2. Dashboard: a Snapshots view filtered by class.
3. Default-on once it has run for a release.

## Open questions

- Should the snapshot class be enabled by default, or remain opt-in because snapshots silently consume pool space?
- Is a separate tenant-facing name ("Snapshot" objects as aliases over `BackupJob`) worth its maintenance, or is the class name enough?

## Alternatives considered

- A separate `snapshots.cozystack.io` API. Clearer naming, but it would duplicate `Plan`, job lifecycles, RBAC and the dashboard section, all of which the backup API already has. The difference between a snapshot and a backup is where the data lives, and that is a strategy property.
- Expose `VolumeSnapshot` and `VirtualMachineSnapshot` to tenants directly. It needs no driver, but tenants would get rights on raw storage objects, there would be no in-place revert workflow and no scheduling, and the dashboard would need a third model.
- Velero with the data mover turned off. Velero can keep native snapshots, but its restore path still goes through Velero's resource restore and namespace mapping, which a quick in-place revert does not need. It also ties snapshots to Velero being installed.
- Memory-inclusive VM snapshots. Not available in KubeVirt; see Non-goals.
