# VM secondary networks on the cozyplane networking variant

- **Title:** `VM secondary networks on the cozyplane networking variant`
- **Author(s):** `@kvaps`

## Overview

A `VMInstance` on the cozyplane networking variant gets an interface in every VirtualPrivateCloud listed in `networks`. Each interface has its own address and MAC, and those survive restarts and live migration. The first network is the VM's primary interface, as today. Every further one becomes a secondary interface that Multus delegates to cozyplane. A public address can be attached to a chosen interface rather than always to the primary one.

Every public cloud supports multi-homed VMs: OCI secondary VNICs, AWS secondary ENIs, OpenStack ports. Users need them for network appliances, separate management or backup networks, and lift-and-shift of VMs that already have several NICs. The Kube-OVN variant has offered this for a long time; on cozyplane the `vm-instance` chart refuses a second network outright.

## Scope and related proposals

- [`ip-address-claims`](../ip-address-claims/README.md) and EndpointAttachment ([cozystack/community#45](https://github.com/cozystack/community/pull/45)): the public-address side. This proposal adds one field to EndpointAttachment (§4) and otherwise reuses them.
- cozyplane feature request: [lllamnyp/cozyplane#82](https://github.com/lllamnyp/cozyplane/issues/82); cozyplane implementation: [lllamnyp/cozyplane#83](https://github.com/lllamnyp/cozyplane/pull/83); Cozystack implementation: [cozystack/cozystack#5507](https://github.com/cozystack/cozystack/pull/5507). The CNI side lives in that repository; this proposal covers what Cozystack ships and the tenant-facing shape.
- External (provider) networks, an existing VLAN where a migrated VM keeps its address and its gateway, are the next step on the same mechanism and are sketched in §5. They are not part of the first change, because such an interface bypasses cozyplane's datapath entirely.
- Deferred: hot attach and detach of an interface on a running VM; several interfaces into one VPC; secondary private IPs on one interface; source/destination-check exemptions for routing appliances (cozyplane's authorized-forwarder work, lllamnyp/cozyplane#6).

## Decisions

## Context

On the cozyplane variant (`networkingVariant: cozyplane`), a VM joins a VPC through pod annotations that the `vm-instance` chart sets: `sdn.cozystack.io/vpc` and, since cozystack#5389, `sdn.cozystack.io/port-claim`. The `PortClaim` pins the VM's VPC address and MAC across launcher pods. The chart fails the render when `networks` has more than one entry (`packages/apps/vm-instance/templates/vm.yaml`), because a pod has exactly one cozyplane interface.

The Multus package is not installed on this variant (`packages/core/platform/templates/bundles/system.yaml`). Its daemon config named Cilium's conflist as the primary network, which cozyplane never writes, so it crash-looped.

A public address reaches a VM in a VPC through an `EndpointAttachment` (cozystack#4324). The controller resolves the backend pod's VPC address from the `sdn.cozystack.io/vpc-ip` annotation that cozyplane stamps, and renders a cozyplane `FloatingIP` targeting it (`internal/controller/endpointattachment/floatingip.go`). That annotation carries only the primary interface's address.

KubeVirt can describe a VM's second NIC only as a Multus network: `spec.template.spec.networks[].multus.networkName` references a `NetworkAttachmentDefinition`.

### The problem

- A user who builds a firewall VM with a WAN leg in a public VPC and a LAN leg in a private one cannot create it: the second network fails the release.
- A user migrating a VM with two NICs from another platform has to rebuild its guest network configuration around a single interface.
- A VM can hold at most one public address in practice, attached to its primary interface, while users of other clouds expect a public address per interface.

## Goals

- A `VMInstance` lists several VirtualPrivateCloud networks on the cozyplane variant, and the guest sees one NIC per network.
- Each secondary interface keeps its address and MAC across stop/start and live migration.
- A public address can be attached to a specific interface of a VM, and a VM can carry several.
- The tenant-facing shape is the same as on the Kube-OVN variant: a list of networks on the VM.
- A standalone cozyplane install keeps working without Multus.

### Non-goals

- Hot attach and detach of interfaces on a running VM. A change to `networks` takes effect when a new launcher pod starts.
- Two interfaces in the same VPC.
- Secondary private IPs on one interface.
- Routing exemptions (source/destination check) for appliance VMs.
- Native multi-attach in cozyplane without Multus. The API below does not change when it lands.

## Design

### 1. Multus on the cozyplane variant

Multus is installed on the cozyplane variant too. Its primary network becomes a chart value (`masterCNI`), set by the platform per variant: `05-cilium.conflist` for Kube-OVN/Cilium, `05-cozyplane.conflist` for cozyplane. Kubelet runs the lexically first conflist, so cozyplane's conflist moves from `00-` to `05-`, behind `00-multus.conf`. The cozyplane agent deletes a conflist it wrote under an older name; otherwise the stale `00-cozyplane.conflist` would keep kubelet calling cozyplane directly after an upgrade.

### 2. A VPC is attachable as a secondary network

The cozyplane `VirtualPrivateCloud` chart renders a `NetworkAttachmentDefinition` named after the VPC:

```yaml
apiVersion: k8s.cni.cncf.io/v1
kind: NetworkAttachmentDefinition
metadata:
  name: virtualprivatecloud-backend
spec:
  config: '{"cniVersion":"1.0.0","type":"cozyplane","vpc":"virtualprivatecloud-backend"}'
```

cozyplane treats any interface other than `eth0` as a secondary attachment and requires `vpc` in its config. Authorization does not come from the attachment definition: a `VPCBinding` in the pod's namespace must still name the VPC, exactly as for the primary interface. A tenant cannot create `NetworkAttachmentDefinition` objects, and if one could, it would gain nothing.

A secondary interface carries its VPC address and a route to that VPC's range. The fabric IP, the bridge and the default route stay on `eth0`, so kubelet probes, Services and node-originated traffic are unaffected.

### 3. VMInstance

Before and after, for a VM in two VPCs:

```yaml
# before: rejected on cozyplane
networks:
  - name: frontend
  - name: backend
```

```yaml
# after: same values, rendered as
template:
  metadata:
    annotations:
      sdn.cozystack.io/vpc: virtualprivatecloud-frontend
      sdn.cozystack.io/port-claim: vm-instance-fw
      sdn.cozystack.io/port-claims: vm-instance-fw.backend
  spec:
    domain:
      devices:
        interfaces:
          - {name: default, bridge: {}}
          - {name: backend, bridge: {}}
    networks:
      - {name: default, pod: {}}
      - name: backend
        multus: {networkName: tenant-a/virtualprivatecloud-backend}
```

Each secondary network gets a `PortClaim` named `<vm>.<network>`. The dot cannot occur in a VM's own claim name, so VM `a` on network `b` never collides with a VM named `a-b`. cozyplane binds a secondary interface to the claim, among those listed in `sdn.cozystack.io/port-claims`, whose VPC it joins. Matching is by VPC, not by interface name, because KubeVirt names secondary pod interfaces after a hash of the network name. A VPC listed twice fails the render.

The guest gets its secondary addresses over DHCP from virt-launcher, as with the primary interface. `netplanDhcp` already requests DHCP on every `en*`/`eth*` interface.

### 4. A public address per interface

`EndpointAttachment` gains an optional `spec.endpoint.network`, next to `serviceName`, naming one of the VM's networks. The controller then targets that interface's VPC address instead of the primary one. Empty means the primary interface, so existing attachments keep their meaning. Several attachments may target one VM, one per interface or several on one, and each renders its own `FloatingIP`.

To let the controller find a secondary address, cozyplane stamps it next to the primary one, as `sdn.cozystack.io/vpc-ips`: a JSON map from VPC to address. The controller reads that instead of guessing.

```yaml
apiVersion: local.sdn.cozystack.io/v1alpha1
kind: EndpointAttachment
spec:
  applicationRef: {kind: VMInstance, name: fw}
  endpoint:
    serviceName: vm-instance-fw
    network: frontend   # new, optional
  loadBalancer: {...}
```

### 5. Next step: external networks

A VM migrated from another platform often has to keep its address in an existing VLAN, with the gateway on the router that is already there. On the Kube-OVN variant this is a second interface through a VLAN `NetworkAttachmentDefinition`. On cozyplane, once Multus is installed (§1), the same is a NAD of type `vlan` or `bridge` on a node interface. The plumbing is almost there; what is missing is the API around it:

- Only an operator can declare an external network, since it names a node interface and a VLAN id. A tenant gets the right to use it, the way a `VPCBinding` grants use of a VPC.
- `networks` in `VMInstance` needs to say which kind of network an entry is, because today every entry on cozyplane is a VPC name.
- Such an interface is not a cozyplane Port. Security groups, anti-spoofing, floating IPs and per-VPC metering do not apply to it, and the documentation has to say so plainly.
- An external network can only be a secondary interface. The primary one stays the pod network, which kubelet probes, Services and the console rely on.

This needs new API surface (an operator-scoped network object and a tenant grant), so it gets its own proposal once this one is accepted.

## User-facing changes

- The `networks` field of `VMInstance` accepts several VirtualPrivateCloud names on the cozyplane variant. Its description changes accordingly; there is no new field.
- `EndpointAttachment.spec.endpoint.network` is new and optional.
- The dashboard needs no change for networks: it already renders `networks` as a list.

## Upgrade and rollback compatibility

- Existing VMs have one network and render exactly as before. Their `PortClaim` keeps its name.
- Moving cozyplane's conflist from `00-` to `05-` and installing Multus happens on upgrade. Until cozyplane's agent runs a version that deletes the old conflist, the stale `00-cozyplane.conflist` stays first. Pods then keep working through cozyplane directly, and secondary networks are unavailable. So the agent's image must land together with the rename.
- Rollback: a VM with secondary networks fails the older chart's render. Its HelmRelease stays failed until the extra networks are removed, while the running VM is untouched. Multus being removed again leaves the old conflist behaviour.

## Security

- The trust boundary for joining a VPC remains the `VPCBinding` in the consumer's namespace. The new attachment path checks it the same way as the primary path.
- Tenants still cannot create `NetworkAttachmentDefinition` objects; the VPC chart, rendered by the platform, does.
- A public address on a secondary interface goes through the same `EndpointAttachment` and address-claim checks as one on the primary interface.
- Revoking a secondary attachment (deleting its binding) severs that interface only.

## Failure and edge cases

- The VPC named in `networks` does not exist, or has no binding → the launcher pod's sandbox fails with the CNI's error in its events; the VM stays `Scheduling`, as it does today for a bad primary network.
- Two claims for one VPC on one pod → the CNI refuses the attachment.
- Multus not installed (standalone cozyplane) → only the primary path exists; the chart still renders one network per VPC listed. On Cozystack, Multus is always present on this variant.
- Live migration with secondary interfaces → each claimed Port is re-pointed by the PortClaim controller exactly like the primary one.

## Testing

- Unit tests in cozyplane: secondary claim selection by VPC, refusal of two claims for one VPC, interface labels on Ports, the claim controller rebinding a pod that names a secondary claim, removal of a renamed conflist.
- Helm unit tests: Multus primary conflist per variant, the VPC's attachment definition, `vm-instance` rendering for one, two and three networks, the duplicate-VPC refusal.
- On a stand: a VM in two VPCs reaches a peer in each, keeps both addresses across stop/start and a live migration, and carries a floating IP on its secondary interface.

## Rollout

1. cozyplane: secondary attachments and conflist cleanup.
2. Cozystack: Multus on the cozyplane variant, the VPC attachment definition, multi-network `vm-instance`, together with the cozyplane image from step 1.
3. `EndpointAttachment.spec.endpoint.network` and the `vpc-ips` annotation.

## Open questions

- Should `endpoint.network` also apply to non-VM applications that ever get secondary networks, or stay VM-only?
- Is a per-interface limit (OCI and AWS cap by instance size) worth enforcing, or is the namespace quota on `PortClaim` enough?

## Alternatives considered

- Native multi-attach in cozyplane, without Multus. This is cozyplane's own direction, and it stays one for standalone installs. KubeVirt, however, only describes a secondary NIC through Multus. Doing without Multus would mean reimplementing its annotation contract inside the CNI. Since Multus already ships with Cozystack, delegating is the smaller change, and the tenant shape is identical either way.
- Keep one interface and expose more through secondary IPs. Some appliances can work with this, but it does not give separate networks, and lift-and-shift VMs expect real interfaces.
- Bind a secondary claim by interface name. KubeVirt derives the pod interface name from a hash of the network name. Users never see it, and it would make claims fragile.
