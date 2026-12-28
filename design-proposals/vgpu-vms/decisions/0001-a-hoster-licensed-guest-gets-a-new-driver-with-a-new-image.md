# 0001. On a class with the hoster's license, a guest driver is updated by recreating the VM from the hoster's image

- **Number:** `0001`
- **Date:** `2026-12-28`
- **Status:** Accepted
- **Deciders:** `@lexfrei`
- **Proposal:** [`../README.md`](../README.md)
- **Decided in:** [`cozystack/community#190`](https://github.com/cozystack/community/pull/190)
- **Implemented in:** `not yet`. It is a rule for the hoster guide and needs no platform code.

## Context

The proposal accepted in [cozystack/community#100](https://github.com/cozystack/community/pull/100) said that an entitled tenant could update an incompatible driver inside its guest, on any class. It did not say where a tenant on the hoster's license would get that driver. The vGPU guest driver is proprietary, and a tenant that relies on the hoster's license need not have an NVIDIA entitlement of its own to download it with.

The hoster may not be free to hand the driver over either. NVIDIA's [Product-Specific Terms for vGPU Products](https://www.nvidia.com/content/dam/en-zz/Solutions/license-agreements/enterprise-software/Product-Specific-Terms-for-vGPU-Products-2024.06.05.pdf) of June 5, 2024 let a customer offer the software as a service, or distribute it, in Compatible Applications (1.1.2 and 1.1.3). What the customer provides to third parties must have material additional functionality beyond the software (1.7.1), under terms at least as protective as NVIDIA's (1.7.4). The [NVIDIA Software License Agreement](https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-software-license-agreement/), in the version dated December 4, 2026 at the end of its text, defines a Compatible Application as an application that includes the software. A bare driver installer looks short of that. This is a reading of the public texts, not legal advice. Terms specific to NVIDIA AI Enterprise, which licenses compute profiles, were not read, and a hoster's own agreement may differ.

The order of upgrades was not stated. NVIDIA's [release notes for vGPU 21 on generic Linux with KVM](https://docs.nvidia.com/vgpu/21.0/grid-vgpu-release-notes-generic-linux-kvm/release-notes.html) list a guest driver from a later branch than the host's vGPU Manager as incompatible, and one from the previous branch as compatible (1.2). They list different releases of one branch as compatible, but a [known limitation](https://docs.nvidia.com/vgpu/21.0/grid-vgpu-release-notes-generic-linux-kvm/known-product-limitations.html) (3.10) calls a guest driver from any later release incompatible.

## Decision

On a class with a `license`, the only supported way to a new guest driver is an updated image from the hoster, from which the tenant recreates the VM. Updating the driver inside the guest is left to tenants on classes without a `license`, who get the driver through their own NVIDIA entitlement. The hoster never offers a guest driver from a later vGPU release than the vGPU Manager of any host that serves the class, which follows the stricter of NVIDIA's two statements. A driver that needs the upgraded vGPU Manager is therefore offered only after all of those hosts are upgraded, and one that both the current and the upgraded vGPU Manager support can be offered before that. The hoster is responsible for how the driver reaches tenants under its own NVIDIA agreement. The project makes no statement about what that agreement allows.

## Why not the alternatives

- **The tenant updates the driver inside the guest on every class.** @lllamnyp [asked for it](https://github.com/cozystack/community/pull/100#pullrequestreview-5751742607) in the review of cozystack/community#100, as gentler than rebuilding VMs, and the proposal took it. It is gentler, and it stays for tenants with their own entitlement. On the hoster's license the tenant may have no source for the driver, and the hoster would have to hand it a bare installer.

## Consequences

- A tenant on a licensed class gets a new system disk with every driver update and sets up again what it had installed on the old one.
- A VM whose driver the upgraded host no longer supports has no working vGPU until it is recreated. The hoster checks the drivers in use before a host upgrade and, where one driver fits both the current and the upgraded vGPU Manager, lets tenants recreate their VMs in advance. Where no driver fits both, the new image comes only after the last host of the class is upgraded, and until then a VM on a host that is already upgraded has no working vGPU and no image to recreate it from.
- The hoster has to keep an image with a compatible driver for each guest OS it offers on such a class.
- The platform does not enforce this. A guest's administrator can still install any driver it has, and the hoster does not support the result on a licensed class.

## Revisit if

NVIDIA publishes the driver for anyone to download, or its public terms say plainly that a hoster may give its tenants the driver as a separate installer.
