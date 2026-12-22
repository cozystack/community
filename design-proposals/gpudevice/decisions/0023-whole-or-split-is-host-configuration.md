# 0023. Whether a GPU is given whole or split into VFs is host configuration, and the layout names profiles

- **Number:** `0023`
- **Date:** `2026-12-08`
- **Status:** Accepted
- **Deciders:** `@lexfrei`
- **Proposal:** [`../README.md`](../README.md)
- **Decided in:** [`cozystack/community#160`](https://github.com/cozystack/community/pull/160)
- **Implemented in:** [`cozystack/cozystack#5627`](https://github.com/cozystack/cozystack/pull/5627) (one device plugin serving a node's whole GPUs and its VFs), [`cozystack/cozystack#5628`](https://github.com/cozystack/cozystack/pull/5628) (profiles written only into VFs, GPUs without VFs left alone), [`cozystack/cozystack#5632`](https://github.com/cozystack/cozystack/pull/5632) (the workload label from the profiles a node is given), [`cozystack/cozystack#5637`](https://github.com/cozystack/cozystack/pull/5637) (a layout that names only profiles and turns off the GPU Operator's per-node operands); the per-GPU `vfio-pci` binding on the host: not yet ([`cozystack/ansible-cozystack#95`](https://github.com/cozystack/ansible-cozystack/pull/95), open)

## Context

Section 2 gave each node one mode. For each node selector the layout named a mode, passthrough or vGPU, and for vGPU the profile of each GPU model, so every GPU of a model on one node was either whole or split. A hoster selling both formats needed separate servers for each.

The device plugin of section 2 had no such limit. It advertised a GPU bound to `vfio-pci` under the passthrough name of its model and a VF on the vendor-specific VFIO framework under the name of its profile, so one node could advertise `nvidia.com/AD102GL_L40S` for one L40S and `nvidia.com/NVIDIA_L40S-24C` for the VFs of another. Device IDs were PCI addresses and did not collide. KubeVirt v1.9 accepted two `pciHostDevices` entries with the same `pciVendorSelector` and different resource names when both had an external provider: virt-handler started no plugin of its own for them, and the check at launcher render looked the resource name up, not the selector.

What decided the mode of a GPU was its driver binding: a GPU given whole was bound to `vfio-pci`, and a GPU split into VFs stayed on the host driver, which created the VFs. In the `vgpu` variant the GPU Operator did both for whole nodes only. Its vGPU manager enabled the VFs of every GPU of a node, and its VFIO manager bound every GPU of a passthrough node. A host with the driver installed on it created VFs per GPU, through the host role of cozystack/ansible-cozystack, and the node agent had no right to change drivers.

## Decision

The mode is chosen per GPU, by host configuration. With a layout the vGPU host driver is installed on the host of every node the layout gives a profile, and the GPU Operator's vGPU manager, vGPU device manager, VFIO manager and sandbox device plugin do not run on any node. The host binds the GPUs given whole to `vfio-pci` and creates VFs on the others. The host role, which already creates VFs for GPUs listed by PCI address in a node's host variables, is to bind the GPUs given whole from the same variables, and writes no profiles on a layout node. The layout in platform values names only the vGPU profile of each model per node selector. The node agent is the only writer of profiles there: it writes the profile into the VFs of the GPUs that have them and leaves GPUs bound to `vfio-pci` alone, so a profile is declared in the cluster and follows a layout change without a run of the role. A node with at least one profile gets the `vm-vgpu` workload label, and its plugin serves both its whole GPUs and its VFs.

## Why not the alternatives

These were weighed in [cozystack/community#160](https://github.com/cozystack/community/pull/160).

- **Keep one mode per node.** It works, but a hoster has to split whole-GPU and vGPU offers across servers, while the plugin and KubeVirt already support both on one node.
- **Name per-GPU modes in the layout and have the node agent bind drivers.** The agent would need to unbind the host driver from a GPU and bind `vfio-pci`, a right that reaches every PCI device of the node. It would also split the GPU's configuration between the cluster and the host, since VF creation needs the host's `sriov-manage`.
- **Name a count per model in the layout, "N GPUs of this model whole", with the GPUs picked in address order.** The binding still happens on the host, so the count would have to be repeated in host configuration, and the hoster loses the choice of which GPUs, for NUMA placement for one, are given whole.

## Consequences

- A layout needs the vGPU host driver on the host. Installing the driver through the GPU Operator is not supported together with a layout.
- Adopting a layout starts with the host role binding the GPUs of passthrough nodes and a drain of every GPU node. Then the layout is set, the driver of vGPU nodes moves to the host, and passthrough nodes are rebooted, since the VFIO manager's stop hook may have unbound their GPUs.
- Rolling the layout back takes the host driver and the host's `vfio-pci` bindings off first, then deletes the host layer's package, and only then removes the layout, before the variant's operands return.
- GPUs on the mdev path rely on the GPU Operator's driver and `vgpu-device-manager`, so a cluster that has them does not set a layout.
- Moving a GPU between whole and split is host maintenance: drain the node, since the GPU carries VMs in either mode, change the host configuration, and restart the node, or at least the device plugin, which finds devices only when it starts. The `cozystack.io/gpu-layout-pending` label covers profile changes only.
- The layout cannot force a mode. A model the layout gives a profile but whose GPUs on a node are all bound to `vfio-pci` gets no vGPU there, and a node meant for whole GPUs that has VFs gets the profile the layout gives its model there. Removing a profile from split GPUs takes a drain and a reboot of the node, since the node agent clears a profile only to write another one; until the reboot the labeler keeps the node labelled `cozystack.io/gpu-layout-pending`.
- The model label `cozystack.io/gpu-<vendor>-<device>` carries the profile for the GPUs of that model that are split, or `passthrough`; whether the node also has whole GPUs of that model shows in its allocatable, not in a label.
- The host role gains a per-GPU `vfio-pci` binding next to its VF creation, applied at every boot before the host vGPU daemons and the kubelet start, which takes the GPU back from the host driver if that driver claimed it first.
- Rolling back leaves each node one kind, since the variant's operands act on every GPU of a node, and VMs of the other kind on a mixed node lose their GPUs.
- Observed on L40S with SR-IOV vGPU after the decision: one GPU of a node bound to `vfio-pci` and three split into VFs, the plugin advertising both names, KubeVirt accepting both entries on one selector, and a VM on each kind running at the same time with the devices visible in the guests. Both kinds survived a reboot once the `vfio-pci` binding ran before the host vGPU daemons started and took the GPU from the host driver; a udev rule that only set the override lost the GPU to the host driver, which loads after the initramfs and claimed it first. Licensing and CUDA were not exercised.

## Revisit if

The node agent gets the right to change the driver binding of a GPU, the GPU Operator can create VFs and bind `vfio-pci` per GPU, the host driver cannot serve VFs while another GPU of the node is bound to `vfio-pci`, or a cluster needs both mdev GPUs and a layout.
