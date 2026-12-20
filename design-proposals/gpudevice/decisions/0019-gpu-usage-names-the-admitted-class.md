# 0019. GPU usage carries the class a VM was admitted with, so classes may share a resource name

- **Number:** `0019`
- **Date:** `2026-11-10`
- **Status:** Accepted; partly superseded by [`0027`](./0027-a-gpuclaim-holds-a-count-of-a-class-not-a-place-on-a-node.md) (for launcher pods created from step 2 on, the launcher pod's `Workload` reporting the GPUs of class entries)
- **Deciders:** `@lexfrei, @lllamnyp`
- **Proposal:** [`../README.md`](../README.md)
- **Decided in:** [`cozystack/cozystack#4998`](https://github.com/cozystack/cozystack/pull/4998#pullrequestreview-5842083890)
- **Implemented in:** [`cozystack/cozystack#4998`](https://github.com/cozystack/cozystack/pull/4998) (classes sharing a resource name), [`cozystack/cozystack#5030`](https://github.com/cozystack/cozystack/pull/5030) (the snapshot, its policy and the class keys in `Workload` records)

## Context

Section 3 made a class one resource name, unique among classes, and section 7 let a billing system map a `Workload` record to a class through that name ([0014](./0014-step-1-names-a-class-and-holds-nothing.md)). Budgets did not need the uniqueness, since they count class entries. The mapping needed it, because the class name was lost before the record: the VMI webhook rewrote a class entry into KubeVirt `gpus` entries that carry only the resource name, and the `WorkloadMonitor` summed the virt-launcher pod's requests.

`resourceName` could change (section 3). @kvaps [found](https://github.com/cozystack/cozystack/pull/4998#pullrequestreview-5750199926) that a creation-time rule then hands a name to an older class edited onto it, and the class tenants already run on loses its offer. The implementation in cozystack/cozystack#4998 answered with `status.ownedResourceName`, which records the owner by object UID. @lllamnyp [asked](https://github.com/cozystack/cozystack/pull/4998#pullrequestreview-5842083890) for a record of that change and pointed at the StorageClass model: many StorageClasses share one provisioner, and use is counted under the class name the PVC carries.

## Decision

The usage record carries the class, so uniqueness is no longer needed. When a VMI is created, the VMI webhook writes a snapshot of each class entry: the class UID and name, the count, and the resource name the class had at that moment. The snapshot never changes for the life of the VMI, and an update that adds, edits or removes it is refused.

The virt-launcher pod webhook copies the snapshot to the pod only when the pod's owner is that VMI by UID, the pod was created by KubeVirt's controller, and its GPU devices and requests match the snapshot: for each GPU resource name the pod requests, its request equals the sum of the snapshot's counts for that name. A later edit of the pod's snapshot is refused too. The `WorkloadMonitor` then reports each class under `<class>.gpuclass.cozystack.io/devices` at its count in the snapshot, instead of under the resource name. Two passthrough classes on one name in one VM are therefore told apart by their snapshot counts. A pod whose requests do not match gets no snapshot and stays under the resource name. The generic `workload.cozystack.io/resources` annotation cannot set these keys.

The usage record also carries the class UID from the snapshot. Budgets and usage keys use the class name, so a class deleted and recreated under the same name keeps the budget reservations and the usage key of the old one. A billing system that has to tell the two apart compares the UID in the record with the UID of the class it rates.

Two classes may then share a resource name, and `ResourceNameConflict` and `status.ownedResourceName` go away. `resourceName` stays mutable: a change applies to VMs started after it, and a running VM keeps the name in its snapshot.

| Who | What they get | Enforced by |
| --- | --- | --- |
| Tenant writing a VM or VMI | picks a class through a class entry, cannot write or change the snapshot | VMI webhook on create, policy on update |
| Tenant creating a pod by hand | can request a raw resource name; copied labels, owner references or annotations are not a snapshot, so the use stays under the raw name | pod webhook on create, policy on update |
| KubeVirt's controller | gets the snapshot on a launcher pod only when the pod matches the VMI's UID, devices and requests | pod webhook on create |
| Hoster editing a class | a `resourceName` change reaches new VMs only; a class deleted and recreated under the same name keeps its budget and usage keys, and records of VMs started before carry the old UID | the snapshot, which keeps the resource name and class UID it was written with; nothing in the platform compares the UID, billing does |
| Cluster admin | can change admission and RBAC, so is outside what this protects | nothing |

Both webhooks match through `matchConditions` on "carries the `cozystack.io/gpu-reference` label or the snapshot annotation" and set no label `objectSelector`, since an object selector reads only labels and its result is ANDed with the conditions. KubeVirt copies a VMI's annotations to its launcher pod, so a VMI written directly without the label could otherwise bring a snapshot that no webhook saw. On create, a webhook removes any snapshot it did not derive itself: the VMI webhook keeps only the one it writes from the VMI's own class entries, and the pod webhook only the one it copies under the conditions above. The use of such an object then stays under the raw resource name.

The rule that a snapshot never changes after create is a `ValidatingAdmissionPolicy` on VMI and pod updates, not a webhook. It runs in the API server, so the update path gains no call to the controller and no new outage. The webhooks stay on create only. The chart sets the label only on VMs with class entries, and only the webhooks keep a snapshot, so their outage blocks the start of those VMs and of any object that carries the label or the snapshot annotation by hand, and of no other VM.

## Why not the alternatives

- **Keep the recorded owner**, as cozystack/cozystack#4998 does. It was chosen over a stateless rule like `internal/shared/appdefowner`, because a stateless rule orders by creation time and an older class edited onto a used name would take it from the class whose VMs already run; recording the owner was specific to GPU classes and is not a pattern for new code. A restore or re-create without status falls back to creation order and can pick a different class, and the platform cannot tell such a restore from a new collision; with the snapshot there is no ownership state to lose. Two classes that record one name fail closed, since a tie-break would leave usage records whose name maps to two classes and billing could charge the wrong offer, so a controller overlap could stop new starts of an offer that already has running VMs. It also still forbids two offers on one profile.
- **Freeze `resourceName`**, the other option in the [review](https://github.com/cozystack/cozystack/pull/4998#pullrequestreview-5842083890). Then only creates collide. Creation time is stored in whole seconds, so two classes created in the same second fall back to the name, and a later class with a lexically smaller name wins over one with running VMs. It also turns a device-plugin rename into a new class every tenant has to move to, which section 2 avoided.
- **Keep uniqueness with a stateless creation-time rule.** An edit onto a used name moves the offer, which is the case @kvaps found.

## Consequences

- A licensed class and a bring-your-own-license class can share one vGPU profile ([vgpu-vms](../../vgpu-vms/README.md)). Picking a class does not grant a license: the entitlement and the one-vGPU-class-per-VM rule keep their own checks, and no license copy is written into a namespace without the entitlement (section 6). Within an entitled namespace a tenant super-admin can mount the namespace's license copy into a VM ([vgpu-vms Security](../../vgpu-vms/README.md#security)).
- Two classes on one resource name are two budgets for the same cards, which the uniqueness rule of [0014](./0014-step-1-names-a-class-and-holds-nothing.md) ruled out. A hoster who does not want that publishes one class per name.
- Classes on one resource name describe the same cards. Their capacity and used-unit metrics are views, not additive, and physical totals are per resource name.
- A billing system reads the class from the record instead of mapping names through the catalog. Pods without a valid snapshot, pods whose requests do not match it, raw-name pods and pods created before the change stay under the resource name, and are never counted under both keys.
- A pod that requests no GPU, such as the one that binds `WaitForFirstConsumer` volumes, counts zero. Each launcher pod counts what it requests.
- Both webhooks gain a snapshot rule on create, a `ValidatingAdmissionPolicy` refuses snapshot changes on update, and the `WorkloadMonitor` gains a GPU path. Before this replaces the current implementation, tests cover shared names, a forged snapshot on a VMI without the label, a UID or request mismatch, a rename while running, a recreated class, raw-name fallback and double counting.

## Revisit if

KubeVirt passes a DRA device class through to the launcher pod, so Kubernetes itself records which class a device came from (section 10).
