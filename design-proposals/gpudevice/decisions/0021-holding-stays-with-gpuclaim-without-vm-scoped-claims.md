# 0021. Holding a GPU for a stopped VM stays with `GPUClaim`, since KubeVirt VEP 344 was closed as not planned

- **Number:** `0021`
- **Date:** `2026-12-02`
- **Status:** Accepted; partly superseded by [`0027`](./0027-a-gpuclaim-holds-a-count-of-a-class-not-a-place-on-a-node.md) (the binder, moves, `Lost` and the gather in the Consequences item on the hold mechanism for device-plugin classes)
- **Deciders:** `@lexfrei`
- **Proposal:** [`../README.md`](../README.md)
- **Decided in:** [`cozystack/community#152`](https://github.com/cozystack/community/pull/152)
- **Implemented in:** not yet

## Context

[0016](./0016-holding-is-step-2-and-stays-gpu-specific.md) made holding step 2 and kept it GPU-specific, and named its trigger for a change: KubeVirt [VEP 344](https://github.com/kubevirt/enhancements/issues/344), VM-scoped persistent ResourceClaims, implemented, and a DRA driver handing out vGPU VFs, after which holding would move to DRA.

VEP 344 has since been closed. Its author closed it as not planned on 2026-11-17, after the issue was marked stale. Its implementation, [kubevirt/kubevirt#17957](https://github.com/kubevirt/kubevirt/pull/17957), had been closed unmerged on 2026-11-10.

No released NVIDIA DRA driver served vGPU either. The vGPU feature request, [kubernetes-sigs/dra-driver-nvidia-gpu#1402](https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/issues/1402), was open on milestone v0.6.0. The open pull request [kubernetes-sigs/dra-driver-nvidia-gpu#1591](https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1591) advertised vGPU devices and created them at prepare time, behind the driver's alpha `VGPUSupport` gate.

The device plugin path narrowed as well. On 2026-12-01 a maintainer of NVIDIA/kubevirt-gpu-device-plugin closed NVIDIA/kubevirt-gpu-device-plugin#193, wrote that the team was adding new features primarily to DRA, and [recommended](https://github.com/NVIDIA/kubevirt-gpu-device-plugin/pull/193#issuecomment-7322964918) gpu-operator and DRA primitives.

## Decision

Holding stays with `GPUClaim` for every source, and step 2 does not wait for a KubeVirt mechanism that holds a claim for a stopped VM. Everything else in 0016 stands: holding is step 2, none of its kinds, fields or phases enter the API before it, and it stays GPU-specific rather than a generic reservation. For a `dra` class a `GPUClaim` maps one to one onto a `ResourceClaim` that the GPU controller keeps allocated through its own `reservedFor` entry, as section 10 describes; that path never needed VEP 344. vGPU offers stay on the patched device plugin of section 2 until a released DRA driver serves vGPU VFs and its deployment in Cozystack is resolved.

## Why not the alternatives

- **Keep the trigger of [0016](./0016-holding-is-step-2-and-stays-gpu-specific.md) and wait for VEP 344.** Its author closed it as not planned, and its implementation is closed unmerged, so the trigger has no open path.
- **Hold through DRA persistent claims alone, without `GPUClaim`**, as @lllamnyp proposed in [review](https://github.com/cozystack/community/pull/99#issuecomment-6445311702). With VEP 344 closed, the claim of a stopped VM needs an owner outside KubeVirt, and `GPUClaim` already is that owner. vGPU, the offer hosters sell first, has no released DRA driver either.

## Consequences

- Cozystack carries the downstream device-plugin patch and maintains the GPU-specific hold mechanism itself. The maintainer comment above gives DRA priority for new features; it does not announce an end to device-plugin support. There is no timetable or resolved migration path that removes this maintenance cost.
- A released DRA driver with vGPU support does not by itself remove the patch. The operator deploys DRA through `GPUCluster`, which cannot coexist with the `ClusterPolicy` used by the current Cozystack variants (section 10). Deployment in Cozystack remains unresolved.
- The binder, moves, `Lost`, the gather and the launcher pod gate stay the hold mechanism for device-plugin classes, with no upstream replacement in view.
- A `dra` class depends on the GPU controller's `reservedFor` entry staying in place, which the resourceclaim controller does for an entry that is not a pod.
- The tenant API does not change; `GPUClaim` was always the tenant object, whatever the source.

## Revisit if

KubeVirt accepts a mechanism that keeps a `ResourceClaim` allocated for a stopped VM, or a released NVIDIA DRA driver serves vGPU VFs to KubeVirt and its deployment in Cozystack is resolved.
