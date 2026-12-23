# VM secondary networks on the cozyplane networking variant

- **Title:** `VM secondary networks on the cozyplane networking variant`
- **Author(s):** `@kvaps`

## Overview

A `VMInstance` on the cozyplane networking variant names the VirtualPrivateCloud of its pod interface in `primaryNetwork` and gets one more interface for every VPC listed in `networks`. Each interface keeps its address and MAC across restarts, live migration and backup restore. An interface can also carry further addresses from its VPC, so one VM can hold several public addresses.

The cozyplane CNI attaches the secondary interfaces itself. There is no Multus and no `NetworkAttachmentDefinition`: cozyplane reads the network names KubeVirt already writes on the launcher pod as VPC references.

Every public cloud supports multi-homed VMs: OCI secondary VNICs, AWS secondary ENIs, OpenStack ports. Users need them for network appliances, separate management or backup networks, and lift-and-shift of VMs that already have several NICs. The Kube-OVN variant has offered this for a long time; on cozyplane the `vm-instance` chart refused a second network outright.

## Scope and related proposals

- [`ip-address-claims`](../ip-address-claims/README.md) and [`endpoint-attachments`](../endpoint-attachments/README.md): the public-address side, reused unchanged. An attachment selects one of a VM's addresses by naming its `PortClaim` in `spec.endpoint.portClaimRef`, which the endpoint-attachments proposal defines and reasons about in its decision 0001 ([cozystack/community#180](https://github.com/cozystack/community/pull/180)). This proposal supplies the claims (§3, §4) and adds no field to `EndpointAttachment`.
- cozyplane feature request: [lllamnyp/cozyplane#82](https://github.com/lllamnyp/cozyplane/issues/82).
- Implementation:
  - cozyplane: secondary interfaces in further VPCs [lllamnyp/cozyplane#98](https://github.com/lllamnyp/cozyplane/pull/98); further addresses on an interface as child PortClaims [lllamnyp/cozyplane#99](https://github.com/lllamnyp/cozyplane/pull/99); delivery to default-network VMs that name their own MAC [lllamnyp/cozyplane#103](https://github.com/lllamnyp/cozyplane/pull/103).
  - Cozystack: `primaryNetwork` and secondary interfaces [cozystack/cozystack#5747](https://github.com/cozystack/cozystack/pull/5747); further addresses [cozystack/cozystack#5750](https://github.com/cozystack/cozystack/pull/5750); the PortClaim reference of `EndpointAttachment` [cozystack/cozystack#5818](https://github.com/cozystack/cozystack/pull/5818).
- Superseded: the Multus-based approach of [cozystack/cozystack#5507](https://github.com/cozystack/cozystack/pull/5507) and [lllamnyp/cozyplane#83](https://github.com/lllamnyp/cozyplane/pull/83), which an earlier revision of this proposal described.
- A public address on a secondary interface is not arranged or validated by this proposal, and nothing refuses it either; §4 says what it depends on. The `endpoint.network` field of [cozystack/cozystack#5533](https://github.com/cozystack/cozystack/pull/5533) and the `endpoint.address` field an earlier revision of this proposal described are replaced by the PortClaim reference.
- External (provider) networks, an existing VLAN where a migrated VM keeps its address and its gateway, are sketched in §6 and get their own proposal.
- Deferred: several interfaces into one VPC; source/destination-check exemptions for routing appliances (cozyplane's authorized-forwarder work, lllamnyp/cozyplane#6).

## Decisions

## Context

On the cozyplane variant (`networkingVariant: cozyplane`), a VM joins a VPC through pod annotations that the `vm-instance` chart sets: `sdn.cozystack.io/vpc` and `sdn.cozystack.io/port-claim`. Since v1.8.0 the VPC is the first entry of `networks`, and the VM's `PortClaim` pins its VPC address and MAC across launcher pods. The chart fails the render when `networks` has more than one entry (`packages/apps/vm-instance/templates/vm.yaml`), because a pod had exactly one cozyplane interface.

The Multus package is not installed on this variant (`packages/core/platform/templates/bundles/system.yaml`).

A public address reaches a VM in a VPC through an `EndpointAttachment`. The controller resolves the backend pod's VPC address and renders a cozyplane `FloatingIP` targeting it (`internal/controller/endpointattachment/floatingip.go`). A `FloatingIP` binds one VPC address, and a VM had one address per interface, so a VM in a VPC could wear one public address.

KubeVirt describes a VM's second NIC only as a `multus` network, `spec.template.spec.networks[].multus.networkName`, and copies those names into the launcher pod's `k8s.v1.cni.cncf.io/networks` annotation. By default it also looks each name up as a `NetworkAttachmentDefinition` and refuses the pod when there is none. The `ExternalNetResourceInjection` feature gate turns that lookup off.

### The problem

- A user who builds a firewall VM with a WAN leg in a public VPC and a LAN leg in a private one cannot create it: the second network fails the release.
- A user migrating a VM with two NICs from another platform has to rebuild its guest network configuration around a single interface.
- A VM can hold at most one public address, while users of other clouds expect several.

## Goals

- A `VMInstance` on the cozyplane variant joins several VirtualPrivateCloud networks, and the guest sees one NIC per network.
- Each interface keeps its address and MAC across stop/start, live migration and backup restore.
- An interface can carry further addresses from its VPC, and a public address can be attached to each of them.
- Which VPC the pod interface is in is stated explicitly, not inferred from the order of a list.
- A standalone cozyplane install works without Multus.

### Non-goals

- Two interfaces in the same VPC.
- Making a public address on a secondary interface answer: its routing is left to the VPC's default RouteTable and to the guest (§4).
- Routing exemptions (source/destination check) for appliance VMs.
- Migrating existing VMs to the new values shape (see Upgrade).

## Design

### 1. A VPC is attached without Multus

cozyplane's CNI attaches every further VPC of a pod inside its one ADD (cozyplane#98). The contract is the annotation KubeVirt already writes:

```yaml
metadata:
  annotations:
    sdn.cozystack.io/vpc: virtualprivatecloud-frontend        # eth0, unchanged
    k8s.v1.cni.cncf.io/networks: tenant-a/virtualprivatecloud-backend
    sdn.cozystack.io/port-claim: vm-instance-fw
    sdn.cozystack.io/port-claims: vm-instance-fw-<hash>        # pins the secondary interface
```

Each element's namespace and name are read as a VPC reference. Authorization still comes from a `VPCBinding` in the pod's namespace, exactly as for the primary interface. The CNI refuses the pod before attaching anything when a listed VPC has no binding, when two of the pod's interfaces are in one VPC, when two of its VPCs overlap, or when the annotation carries a field it does not serve.

A secondary interface gets one address from its VPC and a route to the VPC's range. It gets no default route and no fabric IP, so kubelet probes, Services and `status.podIP` stay on `eth0`.

On the cozyplane variant the platform turns `ExternalNetResourceInjection` on in KubeVirt, so the launcher pod is created without a `NetworkAttachmentDefinition`. A `disabledFeatureGates` value naming the gate is refused at render there. The Kube-OVN variant is unchanged.

### 2. VMInstance: `primaryNetwork` and `networks`

`primaryNetwork` names the VPC of the pod interface, the one with the default route. Empty keeps the pod interface on the default network. `networks` lists additional interfaces only, on both variants. Before and after, for a VM in two VPCs:

```yaml
# before (v1.8.0): the first entry is the pod interface's VPC; a second entry is rejected
networks:
  - name: frontend
```

```yaml
# after
primaryNetwork:
  name: frontend
networks:
  - name: backend
```

rendered as:

```yaml
template:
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

Both fields take the same `Network` type: `name`, an optional `ip`, and `extraAddresses` (§4). `primaryNetwork` cannot change after the VM is created. `routeTable` routes the pod interface, so it needs a VPC in `primaryNetwork`.

There is no fallback that reads `networks[0]` as the pod interface's VPC. A list whose meaning depends on the number of entries is the ambiguity this field removes, and guessing would move an existing VM to another network without anyone asking for it. The chart refuses the render instead when the shape is clearly the old one (see Upgrade).

The guest configures secondary interfaces over DHCP from virt-launcher, as with the primary one. `netplanDhcp` requests DHCP on every `en*`/`eth*` interface. At most 16 networks per VM; a VPC listed twice, or both in `primaryNetwork` and `networks`, is refused at render.

### 3. PortClaims: naming and lookup

Every interface has a `PortClaim` that pins its address and MAC. Every claim the chart renders carries the three lineage labels of its VM (`apps.cozystack.io/application.group`, `.kind` and `.name`): the lineage webhook does not label this kind, and an `EndpointAttachment` binds a claim only to the application those labels name. The pod interface's claim keeps the VM's name. A secondary interface's claim is named `<vm>-<sha256("<vm>/<network>")[:10]>`. A fixed-length hash cannot collide with another VM's name the way `<vm>-<network>` could (VM `a` on network `b-c` against VM `a-b` on network `c`), and it stays within name limits.

The chart does not find existing claims by name. It looks them up by `spec.vpcRef` and the `app.kubernetes.io/instance` label of the release, skipping the pod interface's claim and claims that have a parent. A claim that already exists keeps its name, so claims created under an earlier naming are adopted, and an address once allocated is rendered back into the claim.

cozyplane binds a secondary interface to the claim, among those in `sdn.cozystack.io/port-claims`, whose VPC it joins. Matching is by VPC, not by interface name, because KubeVirt names secondary pod interfaces after a hash of the network name.

### 4. Further addresses and public addresses

cozyplane#99 adds `spec.parentRef` to `PortClaim`. A claim with a parent is a further address on the interface its parent pins; the CNI binds it when the sandbox is created. At most 8 per interface, and the address cannot move between interfaces.

```yaml
primaryNetwork:
  name: frontend
  extraAddresses:
    - name: web
    - name: mail
      ip: 10.0.0.7
```

Each entry renders a child `PortClaim` with `parentRef` on the interface's claim, the label `vm-instance.cozystack.io/address: <name>`, and `ip` when one is requested. Its name is `<vm>-<sha256("<vm>/<network>/<address>")[:10]>`.

A public address is attached to one address of the VM by naming that address's claim. `EndpointAttachment.spec.endpoint.portClaimRef` is defined in the [endpoint-attachments proposal](../endpoint-attachments/README.md); what this proposal adds is the set of claims a VM has to name. The pod interface's claim is named after the VM. A secondary interface's claim is the one whose `spec.vpcRef` names its VPC, and the claim of a further address is found by its label:

```console
$ kubectl get portclaims --namespace tenant-a --selector app.kubernetes.io/instance=vm-instance-fw,vm-instance.cozystack.io/address=web
```

```yaml
apiVersion: local.sdn.cozystack.io/v1alpha1
kind: EndpointAttachment
spec:
  applicationRef: {kind: VMInstance, name: fw}
  endpoint:
    portClaimRef:
      name: vm-instance-fw-<hash>   # the claim of address "web", as the lookup above prints it
  loadBalancer: {method: WholeIP}
```

Several attachments may target one VM, one claim each, and each renders its own `FloatingIP`. An attachment that names the VM's Service in `endpoint.serviceName` keeps its meaning: the pod interface's own address.

**A public address on a secondary interface.** A secondary interface's claim can be named like any other, and cozyplane does not refuse the `FloatingIP`: it matches its target by VPC and address alone, so the FloatingIP becomes `Ready` and the attachment reports `Attached`. Whether the address then answers depends on two things nothing checks and no test covers ([lllamnyp/cozyplane#109](https://github.com/lllamnyp/cozyplane/pull/109)). The VPC's default RouteTable must route to `internet`, because `routeTable` applies to the pod interface only and a floating address translates replies only under an `internet` route. And the guest must route replies out of the secondary interface by source address, because its default route is on the pod interface and cozyplane drops a packet that leaves one interface with another's address. A further address on the pod interface needs neither: it uses the pod interface's table and default route.

KubeVirt's DHCP offers one address per interface, so the guest configures the further ones itself. With `netplanDhcp` the chart adds them to the interface in cloud-init network-data, matched by the interface's MAC. cozyplane allocates a further address when the VM starts, after the chart has rendered, so the address appears in the guest after the VM is restarted, a new VM included.

### 5. Changing networks on a running VM

What happens depends on whether the cluster live-updates VMs (`vmRolloutStrategy: LiveUpdate`). Observed on a test cluster:

- Removing a network. The VM keeps the interface until it restarts. The chart keeps rendering the interface's claim while the running VMI still uses that VPC, and drops it after the restart. Before this, the claim was deleted at once: the interface lost its Port, and a live migration of the VM failed because the claim it named no longer existed.
- Adding a network with live updates on. KubeVirt hot-plugs the interface through a migration. The pod annotations are not live-updated, so cozyplane attaches the interface without its claim, with an address from the VPC's pool. The address requested in `networks` takes effect at the VM's next restart.
- Adding a network without live updates. The interface appears at the next restart, with its claim.
- Adding or removing a further address. An added one reaches the VM at its next restart; a removed one is released at once.

### 6. Next step: external networks

A VM migrated from another platform often has to keep its address in an existing VLAN, with the gateway on the router that is already there. On the Kube-OVN variant this is a second interface through a VLAN `NetworkAttachmentDefinition`. On cozyplane every entry of `networks` is a VPC, and with `ExternalNetResourceInjection` on, KubeVirt no longer resolves `NetworkAttachmentDefinition` objects. An external network therefore needs its own attach path, either in cozyplane or through a delegating plugin, and API around it:

- Only an operator can declare an external network, since it names a node interface and a VLAN id. A tenant gets the right to use it, the way a `VPCBinding` grants use of a VPC.
- `networks` needs to say which kind of network an entry is.
- Such an interface is not a cozyplane Port. Security groups, anti-spoofing, floating IPs and per-VPC metering do not apply to it, and the documentation has to say so plainly.
- An external network can only be a secondary interface. The pod interface stays on the default network or a VPC, which kubelet probes, Services and the console rely on.

This needs new API surface (an operator-scoped network object and a tenant grant), so it gets its own proposal.

## User-facing changes

- `VMInstance` gains `primaryNetwork`. `networks` now means additional interfaces only, and accepts several VirtualPrivateCloud names on the cozyplane variant. Both take `extraAddresses`.
- A public address is attached to a chosen address of the VM by naming its `PortClaim` in `EndpointAttachment.spec.endpoint.portClaimRef` (endpoint-attachments proposal). The chart's PortClaims carry the VM's lineage labels.
- Anything that writes `VMInstance` values must put the pod interface's VPC into `primaryNetwork`.

## Upgrade and rollback compatibility

- A VM on the default network, or with no `networks`, renders as before.
- A VM created on v1.8.0 or later with `networks: [x]` has a pod-interface claim pinned to VPC `x`. A platform migration (number 72, in cozystack#5747) moves the first entry of `networks` into `primaryNetwork` for every `VMInstance` whose `primaryNetwork` is empty, on clusters that serve the cozyplane VPC API. The claim is named after the VM, so it keeps its name, VPC, address and MAC. The migration runs before the charts switch, so it suspends each release it changes and resumes it once the new chart is there; otherwise the old chart would render the moved values and put the VM on the default network.
- Values written in the old shape after the migration, against an existing claim, are refused at render with "move network x from networks to primaryNetwork". The running VM is untouched; only its HelmRelease stays failed until the values are moved.
- New values written in the old shape, with no claim to detect it from, render as written: the pod interface on the default network and `x` as a secondary interface.
- Secondary interface claims created under the earlier `<vm>-<network>` naming are adopted by the lookup in §3.
- Rollback: the older chart does not know `primaryNetwork` and refuses a second network. A VM that uses either needs its values moved back before its release renders again; the running VM is untouched.
- The chart needs cozyplane v0.1.7, the release that carries cozyplane#98, #99 and #103; its agent's ClusterRole gains `list` on `portclaims` (cozyplane#99). Cozystack ships v0.1.6 until the bump in *Rollout*.

## Security

- The trust boundary for joining a VPC remains the `VPCBinding` in the consumer's namespace. The secondary attachment path checks it the same way as the primary one, and revoking a binding severs only that interface.
- Tenants cannot create `NetworkAttachmentDefinition` objects and no longer need any.
- A further address is a claim in the interface's own VPC; cozyplane refuses a child claim in another VPC, with a MAC of its own, or on the default network.
- A public address on any of a VM's claims goes through the same `EndpointAttachment` and address-claim checks, and the claim must carry the lineage labels of the attachment's `applicationRef`. That check keeps an attachment consistent with its application; it is not a boundary against a tenant who may write PortClaims directly (endpoint-attachments, decision 0001).

## Failure and edge cases

- The VPC named in `networks` does not exist, or has no binding: the launcher pod's sandbox fails with the CNI's error in its events, and the VM stays `Scheduling`.
- Two of a VM's VPCs overlap: cozyplane refuses the pod and the VM does not start. The chart cannot see VPC ranges, so this is not caught at render.
- A requested address outside the VPC's first range, or taken: the VM does not start.
- Live migration with secondary interfaces and further addresses: each claimed Port is re-pointed on the guest's announcement, as for the primary one.
- A VM that names its own `macAddress` on the default network: delivery from other nodes needs cozyplane#103.
- Backup restore recreates the interface claims, but not yet the child claims of further addresses.

## Testing

- cozyplane unit and e2e tests: annotation parsing and refusals, claim matching by VPC, secondary Port labels and rebind, child claim resolution and admission (cozyplane#98, #99).
- Helm unit tests in vm-instance: `primaryNetwork` and `networks` rendering for one, two and three networks, hashed names, adoption of existing claims, keeping a claim while the VMI uses it, the migration hint, refusals (duplicate VPC, routeTable without `primaryNetwork`, address changes); the KubeVirt feature gate per variant.
- Controller tests for the PortClaim reference are listed in the endpoint-attachments proposal (cozystack#5818). The chart test there asserts the lineage labels on the pod interface's claim; the claims of secondary interfaces and further addresses need the same assert.
- On a test cluster: a VM in two VPCs reaches a peer in each across nodes, keeps both addresses and MACs across stop/start, a live migration and a backup restore; network removal and addition on a running VM as in §5.

## Rollout

1. cozyplane: secondary interfaces (#98), further addresses (#99), delivery fix (#103).
2. Cozystack: the cozyplane v0.1.7 image.
3. Cozystack: the KubeVirt feature gate, `primaryNetwork`, secondary interfaces and migration 72 (#5747).
4. Cozystack: further addresses (#5750).
5. Cozystack: the PortClaim reference of `EndpointAttachment` (#5818), after cozystack/community#180. It does not depend on steps 3 and 4, but until they land a VM has one claim, so the reference selects the address the VM's Service already reaches.
6. Consumers that write `VMInstance` values write the pod interface's VPC into `primaryNetwork` from step 3 on.

## Open questions

- Hot-plug: should a network added to a running VM come up with its claim, or should the chart keep such a change for the next restart? Today it comes up with a pool address and changes address at the restart, which a guest with a static configuration does not expect.
- Claim names. A secondary interface's claim and a further address's claim are named after a hash, which was fine while the name was internal. An attachment now names the claim, so a user has to look it up by label first. Should these claims get a readable name, with the collision the hash avoids (§3) handled another way?
- Should cozyplane allocate a further address when its claim is created, not when the CNI first binds it? The guest would then get it at the first restart instead of the second.
- Is a per-interface or per-VM limit (OCI and AWS cap by instance size) worth enforcing beyond 16 networks and 8 addresses, or is the namespace quota on `PortClaim` enough?

## Alternatives considered

- Multus delegating to cozyplane through a `NetworkAttachmentDefinition` per VPC. This was the earlier revision of this proposal (cozystack#5507, cozyplane#83). It needed Multus on the variant, a conflist rename on every node with an ordered upgrade of the agent, and a NAD per VPC. Reading KubeVirt's annotation directly needs none of that, works on a standalone cozyplane, and the tenant shape is the same.
- Keep `networks[0]` as the pod interface's VPC. It needs no migration, but the meaning of an entry depends on its position, and a VM in one VPC with nothing on the default network cannot be told apart from a VM that wants the default network plus one secondary interface.
- Name claims `<vm>-<network>` and find them by name. Names collide across VMs, and the lookup breaks whenever the naming changes; finding them by VPC and label does not.
- A public address per interface through a `vpc-ips` map annotation stamped by cozyplane (lllamnyp/cozyplane#86). Claims give each address its own name and object, so an `EndpointAttachment` points at one directly, and the same mechanism carries several addresses on one interface.
- Selecting the address with `endpoint.network` and `endpoint.address` fields on the attachment. See decision 0001 of the endpoint-attachments proposal.
- Keep one interface and expose more through further addresses only. Some appliances can work with this, but it does not give separate networks, and lift-and-shift VMs expect real interfaces.
