# VM secondary networks on the cozyplane networking variant

- **Title:** `VM secondary networks on the cozyplane networking variant`
- **Author(s):** `@kvaps, @lllamnyp`

## Overview

A `VMInstance` on the cozyplane networking variant names the VirtualPrivateCloud of its pod interface in `primaryInterface.vpc` and gets one more interface for every entry of `additionalInterfaces`. Each interface keeps its address and MAC across restarts and live migration; a backup restore does not recreate the claims that hold them yet ([cozystack/cozystack#5704](https://github.com/cozystack/cozystack/pull/5704), open). An interface can also carry further addresses from its VPC, so one VM can hold several public addresses, and each interface can be attached to cozyplane SecurityGroups.

The cozyplane CNI attaches the secondary interfaces itself. There is no Multus and no `NetworkAttachmentDefinition`: cozyplane reads the network names KubeVirt already writes on the launcher pod as VPC references.

Every public cloud supports multi-homed VMs: OCI secondary VNICs, AWS secondary ENIs, OpenStack ports. Users need them for network appliances, separate management or backup networks, and lift-and-shift of VMs that already have several NICs. The Kube-OVN variant has offered this for a long time; on cozyplane the `vm-instance` chart refused a second network outright.

## Scope and related proposals

- [`ip-address-claims`](../ip-address-claims/README.md) and [`endpoint-attachments`](../endpoint-attachments/README.md): the public-address side, reused unchanged. An attachment selects one of a VM's addresses by naming its `PortClaim` in `spec.endpoint.portClaimRef`, which the endpoint-attachments proposal defines and reasons about in its decision 0001 ([cozystack/community#180](https://github.com/cozystack/community/pull/180)). This proposal supplies the claims (§3, §4) and adds no field to `EndpointAttachment`.
- cozyplane feature request: [lllamnyp/cozyplane#82](https://github.com/lllamnyp/cozyplane/issues/82).
- Implementation:
  - cozyplane: secondary interfaces in further VPCs [lllamnyp/cozyplane#98](https://github.com/lllamnyp/cozyplane/pull/98); further addresses on an interface as child PortClaims [lllamnyp/cozyplane#99](https://github.com/lllamnyp/cozyplane/pull/99); delivery to default-network VMs that name their own MAC [lllamnyp/cozyplane#103](https://github.com/lllamnyp/cozyplane/pull/103); security groups named on a PortClaim [lllamnyp/cozyplane#108](https://github.com/lllamnyp/cozyplane/pull/108).
  - Cozystack: a requested address in a VPC [cozystack/cozystack#5576](https://github.com/cozystack/cozystack/pull/5576); the pod interface's VPC as its own value, under the name `primaryNetwork`, and secondary interfaces [cozystack/cozystack#5747](https://github.com/cozystack/cozystack/pull/5747); further addresses [cozystack/cozystack#5750](https://github.com/cozystack/cozystack/pull/5750); the PortClaim reference of `EndpointAttachment` [cozystack/cozystack#5818](https://github.com/cozystack/cozystack/pull/5818); cozyplane v0.2.0 [cozystack/cozystack#5870](https://github.com/cozystack/cozystack/pull/5870); security groups on a VM's networks [cozystack/cozystack#5892](https://github.com/cozystack/cozystack/pull/5892); the value names of decision 0001, not opened yet.
- Superseded: the Multus-based approach of [cozystack/cozystack#5507](https://github.com/cozystack/cozystack/pull/5507) and [lllamnyp/cozyplane#83](https://github.com/lllamnyp/cozyplane/pull/83), which an earlier revision of this proposal described.
- A public address on a secondary interface is not arranged or validated by this proposal, and nothing refuses it either; §4 says what it depends on. The `endpoint.network` field of [cozystack/cozystack#5533](https://github.com/cozystack/cozystack/pull/5533) and the `endpoint.address` field an earlier revision of this proposal described are replaced by the PortClaim reference.
- External (provider) networks, an existing VLAN where a migrated VM keeps its address and its gateway, are sketched in §6 and get their own proposal.
- Deferred: several interfaces into one VPC; source/destination-check exemptions for routing appliances (cozyplane's authorized-forwarder work, lllamnyp/cozyplane#6).

## Decisions

- [0002. A managed service names its route table in `vpc.routeTable`](./decisions/0002-a-managed-service-names-its-route-table-in-vpc-routetable.md)
- [0001. A VM's values name its interfaces, and every application joins a VPC through one `vpc` object](./decisions/0001-a-vm-names-its-interfaces-and-every-application-joins-a-vpc-through-one-vpc-object.md), partly superseded by [0002](./decisions/0002-a-managed-service-names-its-route-table-in-vpc-routetable.md)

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
    sdn.cozystack.io/port-claims: vm-instance-fw.backend       # pins the secondary interface
```

Each element's namespace and name are read as a VPC reference. Authorization still comes from a `VPCBinding` in the pod's namespace, exactly as for the primary interface. The CNI refuses the pod before attaching anything when a listed VPC has no binding, when two of the pod's interfaces are in one VPC, when two of its VPCs overlap, or when the annotation carries a field it does not serve.

A secondary interface gets one address from its VPC and a route to the VPC's range. It gets no default route and no fabric IP, so kubelet probes, Services and `status.podIP` stay on `eth0`.

On the cozyplane variant the platform turns `ExternalNetResourceInjection` on in KubeVirt, so the launcher pod is created without a `NetworkAttachmentDefinition`. A `disabledFeatureGates` value naming the gate is refused at render there. The Kube-OVN variant is unchanged.

### 2. VMInstance: `primaryInterface` and `additionalInterfaces`

`primaryInterface` describes the pod interface, the one with the default route. It always exists; `primaryInterface.vpc.name` names its VPC, and empty keeps it on the default network. `additionalInterfaces` lists the other interfaces, on both variants. The names are those of [decision 0001](./decisions/0001-a-vm-names-its-interfaces-and-every-application-joins-a-vpc-through-one-vpc-object.md), which replaced `primaryNetwork` and `networks`. Before and after, for a VM in two VPCs:

```yaml
# before (v1.8.0): the first entry is the pod interface's VPC; a second entry is rejected
networks:
  - name: frontend
```

```yaml
# after
primaryInterface:
  vpc:
    name: frontend
additionalInterfaces:
  - vpc:
      name: backend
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

An interface has a `vpc` object, an optional `ip` and `extraAddresses` (§4). `vpc` holds what belongs to the VPC: its `name`, `securityGroups` and, on `primaryInterface` only, `routeTable`. `Kubernetes`, `KubernetesNodes` and managed services join a VPC through a top-level `vpc` of the same type (decision 0001). A managed service takes `routeTable` there too (decision 0002). `vpc.name` is the name of a VirtualPrivateCloud in the VM's namespace. `vpc.securityGroups` names up to 16 cozyplane SecurityGroups of that VPC; the chart writes them to the interface's PortClaim (cozyplane#108), and they are the one part of a claim that can change afterwards. An interface attached to a group passes only what its groups admit, and a name that no SecurityGroup of the VPC has closes the interface until one exists. `primaryInterface.vpc.name` cannot change after the VM is created, and neither can the `ip` of an interface while the VM is in its VPC. `vpc.routeTable` routes the pod interface, so it needs `primaryInterface.vpc.name` and is refused on an additional interface.

`vpc` is served on the cozyplane variant only. On Kube-OVN the pod interface cannot be in a VPC, and an additional interface names a `NetworkAttachmentDefinition` of the VM's namespace in `networkAttachment`. An entry of `additionalInterfaces` sets exactly one of `vpc.name` and `networkAttachment`:

```yaml
additionalInterfaces:
  - networkAttachment: subnet-84dbec17
```

The chart does not read the old keys: `networks`, `subnets`, `primaryNetwork` and the top-level `routeTable`. In particular nothing reads `networks[0]` as the pod interface's VPC. A list whose meaning depends on the number of entries is the ambiguity `primaryInterface` removes, and guessing would move an existing VM to another network without anyone asking for it. The chart refuses the render when one of the old keys is not empty (see Upgrade).

The guest configures secondary interfaces over DHCP from virt-launcher, as with the primary one. `netplanDhcp` requests DHCP on every `en*`/`eth*` interface. At most 16 additional interfaces per VM; a VPC named twice, whether by two entries or by `primaryInterface` and an entry, is refused at render.

### 3. PortClaims: naming and lookup

Every interface has a `PortClaim` that pins its address and MAC. Every claim the chart renders carries the three lineage labels of its VM (`apps.cozystack.io/application.group`, `.kind` and `.name`): the lineage webhook does not label this kind, and an `EndpointAttachment` binds a claim only to the application those labels name. The pod interface's claim keeps the VM's name. A secondary interface's claim is named `<vm>.<network>` after the VM's full name, such as `vm-instance-fw.backend`. An `EndpointAttachment` names a claim, so the name is one a person can write. A VM's name cannot contain a dot, so the name cannot equal another VM's own claim the way `<vm>-<network>` could (VM `a` on network `b-c` against VM `a-b` on network `c`). cozyplane copies a claim's name into a label on its Port, which holds 63 characters: a longer name falls back to the VM's name, cut to 52 characters, and the first 10 characters of the SHA-256 of the full name.

The chart does not find existing claims by name. It looks them up by `spec.vpcRef` and the `app.kubernetes.io/instance` label of the release, skipping the pod interface's claim and claims that have a parent. A claim that already exists keeps its name, so claims created under an earlier naming are adopted. cozyplane does not let a claim's spec change, apart from its security groups, so the chart renders an existing claim's address and MAC back as they are, and refuses a changed `ip` at render.

A new claim of an interface asks for a MAC the chart computes: `02:` followed by the first five bytes of `sha256("<namespace>/<vm>/<network>")`. cozyplane would otherwise pick the MAC when a pod first binds the claim, after the chart has rendered, and the guest's network configuration matches the interface by MAC (§4). A claim that exists keeps the MAC it has. The pod interface of a VM that predates PortClaims asks for none: cozyplane binds its Port to the new claim, and a requested MAC would replace the one the running guest has.

cozyplane binds a secondary interface to the claim, among those in `sdn.cozystack.io/port-claims`, whose VPC it joins. Matching is by VPC, not by interface name, because KubeVirt names secondary pod interfaces after a hash of the network name.

### 4. Further addresses and public addresses

cozyplane#99 adds `spec.parentRef` to `PortClaim`. A claim with a parent is a further address on the interface its parent pins; the CNI binds it when the sandbox is created. At most 8 per interface, and the address cannot move between interfaces.

```yaml
primaryInterface:
  vpc:
    name: frontend
  extraAddresses:
    - name: web
      ip: 10.0.0.6
    - name: mail
      ip: 10.0.0.7
```

Each entry renders a child `PortClaim` with `parentRef` on the interface's claim, the label `vm-instance.cozystack.io/address: <name>`, and its `ip`. Both `name` and `ip` are required: the guest's network configuration is rendered with the VM, before cozyplane could allocate an address, and the `ip` cannot change while the address exists. The claim is named `<vm>.<network>.<address>`, with the fallback of §3.

A public address is attached to one address of the VM by naming that address's claim. `EndpointAttachment.spec.endpoint.portClaimRef` is defined in the [endpoint-attachments proposal](../endpoint-attachments/README.md); what this proposal adds is the set of claims a VM has to name. The pod interface's claim is named after the VM, a secondary interface's `<vm>.<network>`, and a further address's `<vm>.<network>.<address>`. A claim that fell back to a hashed name, or was created under an earlier naming, is found by its labels:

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
      name: vm-instance-fw.frontend.web   # the claim of address "web"
  loadBalancer: {method: WholeIP}
```

Several attachments may target one VM, one claim each, and each renders its own `FloatingIP`. An attachment that names the VM's Service in `endpoint.serviceName` keeps its meaning: the pod interface's own address.

**A public address on a secondary interface.** A secondary interface's claim can be named like any other, and cozyplane does not refuse the `FloatingIP`: it matches its target by VPC and address alone, so the FloatingIP becomes `Ready` and the attachment reports `Attached`. Whether the address then answers depends on two things nothing checks and no test covers ([lllamnyp/cozyplane#109](https://github.com/lllamnyp/cozyplane/pull/109)). The VPC's default RouteTable must route to `internet`, because `vpc.routeTable` applies to the pod interface only and a floating address translates replies only under an `internet` route. And the guest must route replies out of the secondary interface by source address, because its default route is on the pod interface and cozyplane drops a packet that leaves one interface with another's address. A further address on the pod interface needs neither: it uses the pod interface's table and default route.

KubeVirt's DHCP offers one address per interface, so the guest configures the further ones itself. With `netplanDhcp` the chart adds them to the interface in cloud-init network-data, matched by the interface's MAC. The MAC (§3) and the addresses are both known at the VM's first render, so a new VM has its further addresses from its first boot. cloud-init applies network-data on a first boot only. The user-data the chart renders for `sshKeys` asks for it on every boot, so that an address added later reaches the guest at the next restart; a VM with its own `cloudInit` needs `updates: {network: {when: [boot]}}` in it for that.

### 5. Changing networks on a running VM

What happens depends on whether the cluster live-updates VMs (`vmRolloutStrategy: LiveUpdate`). Observed on a test cluster:

- Removing a network. The VM keeps the interface until it restarts. The chart keeps rendering the interface's claim while the running VMI still uses that VPC, with its security groups and owned by that VMI, so the claim is collected when the VM restarts. Before this, the claim was deleted at once: the interface lost its Port, and a live migration of the VM failed because the claim it named no longer existed.
- Adding a network with live updates on. KubeVirt hot-plugs the interface through a migration, and builds the target pod from the running instance, whose annotations do not list the new claim. The chart therefore records the claim of every secondary VPC in the annotation `networking.cozystack.io/port-claims` on the `VirtualMachine`, and the lineage webhook adds to each launcher pod the claims of the networks that pod has. The interface comes up with its claim and the address requested in its `additionalInterfaces` entry.
- Adding a network without live updates. The interface appears at the next restart, with its claim.
- Adding or removing a further address. An added one reaches the VM at its next restart; a removed one is released at once.
- Changing `vpc.securityGroups`. It takes effect on the running VM, without a restart.

### 6. Next step: external networks

A VM migrated from another platform often has to keep its address in an existing VLAN, with the gateway on the router that is already there. On the Kube-OVN variant this is a second interface through a VLAN `NetworkAttachmentDefinition`. On cozyplane every entry of `additionalInterfaces` names a VPC, and with `ExternalNetResourceInjection` on, KubeVirt no longer resolves `NetworkAttachmentDefinition` objects. An external network therefore needs its own attach path, either in cozyplane or through a delegating plugin, and API around it:

- Only an operator can declare an external network, since it names a node interface and a VLAN id. A tenant gets the right to use it, the way a `VPCBinding` grants use of a VPC.
- An entry of `additionalInterfaces` already says which kind of network it joins, by setting `vpc` or `networkAttachment` (decision 0001). An external network is a third member beside them.
- Such an interface is not a cozyplane Port. Security groups, anti-spoofing, floating IPs and per-VPC metering do not apply to it, and the documentation has to say so plainly.
- An external network can only be an additional interface. The pod interface stays on the default network or a VPC, which kubelet probes, Services and the console rely on.

This needs new API surface (an operator-scoped network object and a tenant grant), so it gets its own proposal.

## User-facing changes

- `VMInstance` gains `primaryInterface` and `additionalInterfaces`, which replace `networks`, `subnets` and the top-level `routeTable`. `additionalInterfaces` accepts several VirtualPrivateCloud names on the cozyplane variant. Every interface takes `vpc.securityGroups` and `extraAddresses`.
- `Kubernetes` and `KubernetesNodes` name their VPC in `vpc.name`, which replaces `network.name`, and `KubernetesNodes` its route table in `vpc.routeTable` (decision 0001).
- A public address is attached to a chosen address of the VM by naming its `PortClaim` in `EndpointAttachment.spec.endpoint.portClaimRef` (endpoint-attachments proposal). The chart's PortClaims carry the VM's lineage labels and are named `<vm>`, `<vm>.<network>` and `<vm>.<network>.<address>`.
- Anything that writes these values must write the new keys: the pod interface's VPC goes into `primaryInterface.vpc.name`, and every other interface into `additionalInterfaces`. A release with a non-empty old key fails at render.

## Upgrade and rollback compatibility

- A VM that sets none of `networks`, `subnets` and `routeTable` renders as before.
- The new chart refuses a release whose values carry a non-empty old key and changes nothing; the VM keeps running as it is. The old keys and what they become:

  | Old key | Released in | New key |
  |---|---|---|
  | `networks[0].name` on cozyplane, the pod interface's VPC | v1.8.0 | `primaryInterface.vpc.name` |
  | `networks[].name` on Kube-OVN, a `NetworkAttachmentDefinition` | v1.3.0 | `additionalInterfaces[].networkAttachment` |
  | `subnets[]`, deprecated alias of `networks` | v0.38.0 | as `networks` |
  | `routeTable` | v1.8.0 | `primaryInterface.vpc.routeTable` |
  | `primaryNetwork`, and `networks[]` as additional VPC interfaces | no release, `main` since cozystack#5747 | `primaryInterface`, `additionalInterfaces[]` |

- A platform migration rewrites the stored values of every earlier shape, the `primaryNetwork` one of `main` builds included, for `VMInstance` and, as decision 0001 lists, for `Kubernetes` and `KubernetesNodes`. The migration hook runs before the charts switch, and the old chart would put a VM with rewritten values on the default network. The migration therefore rewrites a release only once the new chart has refused it: the refusal is the proof that the new chart renders the release, and nothing is suspended. On cozyplane a VM created on v1.8.0 or later with `networks: [x]` has a pod-interface claim pinned to VPC `x`; the claim is named after the VM, so it keeps its name, VPC, address and MAC when `x` moves to `primaryInterface.vpc.name`. The migration reads that claim rather than the position in the list: the first entry of `networks` becomes `primaryInterface` only when the VM's own claim pins that VPC, and an additional interface otherwise. A release that sets an old key next to a new one is left to its owner.
- Migration 72 of cozystack#5747 moved `networks[0]` into `primaryNetwork` in the same way. It shipped in no release; it becomes a no-op, and the new migration removes the Job it left on clusters that ran it.
- Values written in the old shape after the migration are refused at render. The running VM is untouched; only its HelmRelease stays failed until the values are rewritten.
- Secondary interface claims created under an earlier naming (`<vm>-<network>`, or the hashed names of an earlier revision) are adopted by the lookup in §3.
- Rollback: the older chart does not know the new keys and does not refuse them. It renders a VM with rewritten values on the default network and deletes its claim, and with it the VM's address. The values therefore have to be written back in the old shape before the platform is rolled back, which the migration script does in its `revert` mode. The older chart refuses a second network on cozyplane, so a VM with one has to give it up first.
- The chart needs cozyplane v0.2.0, which Cozystack ships since cozystack#5870. v0.1.7 carries cozyplane#98, #99 and #103, and its agent's ClusterRole gains `list` on `portclaims` (cozyplane#99); v0.2.0 adds the security groups of a PortClaim (cozyplane#108). No Cozystack release shipped v0.1.7.

## Security

- The trust boundary for joining a VPC remains the `VPCBinding` in the consumer's namespace. The secondary attachment path checks it the same way as the primary one, and revoking a binding severs only that interface.
- Tenants cannot create `NetworkAttachmentDefinition` objects and no longer need any.
- A further address is a claim in the interface's own VPC; cozyplane refuses a child claim in another VPC, with a MAC or security groups of its own, or on the default network. It takes the security groups of its parent.
- A public address on any of a VM's claims goes through the same `EndpointAttachment` and address-claim checks, and the claim must carry the lineage labels of the attachment's `applicationRef`. That check keeps an attachment consistent with its application; it is not a boundary against a tenant who may write PortClaims directly (endpoint-attachments, decision 0001).

## Failure and edge cases

- The VPC named in an `additionalInterfaces` entry does not exist, or has no binding: the launcher pod's sandbox fails with the CNI's error in its events, and the VM stays `Scheduling`.
- Two of a VM's VPCs overlap: cozyplane refuses the pod and the VM does not start. The chart cannot see VPC ranges, so this is not caught at render.
- A requested address outside the VPC's first range, or taken: the VM does not start.
- Live migration with secondary interfaces and further addresses: each claimed Port is re-pointed on the guest's announcement, as for the primary one.
- A VM that names its own `macAddress` on the default network: delivery from other nodes needs cozyplane#103.
- Backup restore. A VM backup does not include PortClaims and the restore does not recreate them, so a VM restored after its claims were deleted gets new claims from the chart. An address named in the values is requested again; an address cozyplane allocated is not kept, and neither is a MAC cozyplane picked. cozystack/cozystack#5704 (open) records and restores them.

## Testing

- cozyplane unit and e2e tests: annotation parsing and refusals, claim matching by VPC, secondary Port labels and rebind, child claim resolution and admission (cozyplane#98, #99).
- Helm unit tests in vm-instance: `primaryInterface` and `additionalInterfaces` rendering for one, two and three VPCs, claim names and their fallback, computed MACs, adoption of existing claims, keeping a claim while the VMI uses it, refusals (an old key, duplicate VPC, `vpc.routeTable` without `vpc.name` or on an additional interface, `vpc` and `networkAttachment` in one entry, address changes); the KubeVirt feature gate per variant.
- Controller tests for the PortClaim reference are listed in the endpoint-attachments proposal (cozystack#5818). The chart tests assert the lineage labels on the pod interface's claim, on a secondary interface's and on a further address's.
- On a test cluster: a VM in two VPCs reaches a peer in each across nodes, keeps both addresses and MACs across stop/start, a live migration and a backup restore; network removal and addition on a running VM as in §5.

## Rollout

Steps 1 to 7 are merged. None is in a Cozystack release yet, so the first release that has one has all of them. Step 9 has to be in that release too, so that no release carries `primaryNetwork`.

1. cozyplane v0.1.7: secondary interfaces (#98), further addresses (#99), delivery fix (#103). cozyplane v0.2.0: security groups named on a PortClaim (#108).
2. Cozystack: a requested address in a VPC (#5576).
3. Cozystack: the KubeVirt feature gate, the pod interface's VPC as `primaryNetwork`, secondary interfaces and migration 72 (#5747).
4. Cozystack: further addresses (#5750).
5. Cozystack: the PortClaim reference of `EndpointAttachment` (#5818), after cozystack/community#180. It does not depend on steps 3 and 4, but until they land a VM has one claim, so the reference selects the address the VM's Service already reaches.
6. Cozystack: the cozyplane v0.2.0 image (#5870).
7. Cozystack: `securityGroups` on a VM's networks (#5892).
8. Cozystack: backup restore of a VM's claims (#5704, open).
9. Cozystack: the value names of decision 0001 and their migration ([cozystack/cozystack#5989](https://github.com/cozystack/cozystack/pull/5989)).
10. Consumers that write `VMInstance`, `Kubernetes` or `KubernetesNodes` values write the new keys from step 9 on.

## Open questions

- Is a per-interface or per-VM limit (OCI and AWS cap by instance size) worth enforcing beyond 16 additional interfaces and 8 addresses, or is the namespace quota on `PortClaim` enough?

## Alternatives considered

- Multus delegating to cozyplane through a `NetworkAttachmentDefinition` per VPC. This was the earlier revision of this proposal (cozystack#5507, cozyplane#83). It needed Multus on the variant, a conflist rename on every node with an ordered upgrade of the agent, and a NAD per VPC. Reading KubeVirt's annotation directly needs none of that, works on a standalone cozyplane, and the tenant shape is the same.
- Keep `networks[0]` as the pod interface's VPC. It needs no migration, but the meaning of an entry depends on its position, and a VM in one VPC with nothing on the default network cannot be told apart from a VM that wants the default network plus one secondary interface.
- Other value names: one `interfaces` list with a primary flag or a significant first entry, `vpc` as a string, naming a subnet. See [decision 0001](./decisions/0001-a-vm-names-its-interfaces-and-every-application-joins-a-vpc-through-one-vpc-object.md).
- Name claims `<vm>-<network>` and find them by name. Names collide across VMs, and the lookup breaks whenever the naming changes; finding them by VPC and label does not.
- Name claims after a hash, `<vm>-<sha256("<vm>/<network>")[:10]>`. An earlier revision did. The name cannot collide, but an `EndpointAttachment` names the claim, and a user had to look it up by label first. A dot gives the same guarantee with a name a person can write.
- Let cozyplane pick an interface's MAC and allocate a further address, at first bind. Both are then unknown when the chart renders the guest's network configuration, so a further address reached the guest only at the VM's second start. A computed MAC and a required `ip` make both known at the first render.
- Hot-plug a network without its claim and apply the claim at the next restart. The interface came up with a pool address and changed address at the restart, which a guest with a static configuration does not expect.
- Move the values in the migration hook and suspend each release until the new chart arrives. An earlier revision did. Waiting for the new chart's refusal needs no suspension, and the refusal is the proof that the new chart is the one rendering the release.
- A public address per interface through a `vpc-ips` map annotation stamped by cozyplane (lllamnyp/cozyplane#86). Claims give each address its own name and object, so an `EndpointAttachment` points at one directly, and the same mechanism carries several addresses on one interface.
- Selecting the address with `endpoint.network` and `endpoint.address` fields on the attachment. See decision 0001 of the endpoint-attachments proposal.
- Keep one interface and expose more through further addresses only. Some appliances can work with this, but it does not give separate networks, and lift-and-shift VMs expect real interfaces.
