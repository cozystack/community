# Tenant Kubernetes API without the tenant ingress

- **Title:** `Tenant Kubernetes API without the tenant ingress`
- **Author(s):** `@mattia-eleuteri`

## Overview

A tenant Kubernetes cluster always publishes its kube-apiserver through the tenant's ingress controller, with TLS passthrough, on a hostname under the tenant apex. The `Kubernetes` application has no value that turns this off, so a tenant whose users reach the cluster over a private path still has a control plane that answers on the ingress address.

This proposal adds one value that stops that publication, and settles the three things that follow from it: which names the apiserver certificate carries once the ingress no longer supplies one, which endpoint the kubeconfigs name, and who owns the certificate's name list. It adds no new way to publish the API. A dedicated address, public or private, comes from an `EndpointAttachment` on the apiserver Service.

## Scope and related proposals

- **Builds on** [endpoint-attachments](../endpoint-attachments/README.md) and [ip-address-claims](../ip-address-claims/README.md). The first names Kamaji's `kubernetes-<name>` API Service among the endpoints an attachment can publish, on an address drawn from an `IPAddressClass`. This proposal relies on that for every address the API gets outside the ingress, and adds none of its own.
- **Takes one half of** endpoint-attachments rollout item 5, the Kubernetes API certificate SANs for a dedicated address. It covers names the tenant declares before attaching. The write-back of an address minted at attach time stays its own design.
- **Beside** [community#144](https://github.com/cozystack/community/pull/144), the `gateway` member, which routes an endpoint by hostname through the tenant Gateway. *Open questions* asks how the chart's built-in publication relates to it.
- **Related:** [tenant-site-connectivity](../tenant-site-connectivity/README.md). A `site-gateway` lists the Services it exposes over a tunnel, and the apiserver Service can be one. Neither app is in the tree yet; nothing here waits for them.
- **Related:** cozystack/cozystack#5337 runs a whole tenant cluster inside a VPC and keeps the ingress passthrough. With this proposal a VPC cluster can drop it.
- **Replaces the design of** cozystack/cozystack#5441, a prototype opened before this proposal, for cozystack/cozystack#5440. *Alternatives considered* says what the prototype did differently and why that is withdrawn.

## Decisions

None yet.

## Context

`packages/apps/kubernetes/templates/cluster.yaml` renders the `KamajiControlPlane` with `network.serviceType: ClusterIP` and an unconditional `network.ingress` carrying `nginx.ingress.kubernetes.io/ssl-passthrough: "true"`, on `host` or `kubernetes-<name>.<tenant-host>`.

Nothing inside the platform uses that ingress:

- Workers dial `https://<release>.<namespace>.svc:6443`, pinned through `extraHostEntries` (`packages/apps/kubernetes-nodes/templates/_talosconfigtemplate.tpl`), and tenant Cilium uses the same name. The address behind it is resolved per substrate by each pool's `talos-reconcile` Job: the Service's ClusterIP on kubevirt; the Service's load-balancer address on proxmox, where the chart already makes the Service a `LoadBalancer` because a ClusterIP is unroutable from a Proxmox VM; and in a VPC (`network.name`), the VIP the VPC resolver gives the Service, which is also the control plane's advertise address. No worker uses the ingress hostname on any substrate.
- Cluster API, the addon HelmReleases, the KubeVirt cloud provider, the CSI driver and the chart's Jobs use the `super-admin.svc` kubeconfig, which names the Service.

Three things do depend on it:

- **The apiserver certificate.** The control-plane provider adds the ingress hostname to the certificate itself. The chart lists only the two in-cluster Service names.
- **The kubeconfigs the tenant receives.** Kamaji writes the ingress hostname as the server of `admin.conf` and `super-admin.conf`. Without an ingress or a gateway it writes the control plane's advertise address, else the Service's own address. The OIDC bootstrap hook writes `https://<ingress hostname>:443` into `<release>-oidc-kubeconfig`.
- **The control plane endpoint Cluster API records**, which the provider takes from the ingress hostname when there is one.

One more fact shapes the design. Each worker pool's `talos-reconcile` Job adds the Service's ClusterIP to the certificate with a JSON merge patch, which replaces the whole `network.certSANs` array with three entries. A name the control-plane chart puts in that list is gone after the next pool reconcile.

### The problem

- A tenant reaches its cluster only through a VPN gateway VM or a dedicated network in the tenant. Its security policy says the control plane must not answer on a public address. Today it cannot comply, even with every workload private.
- A tenant attaches a private address to the apiserver Service with an `EndpointAttachment`. The API is reachable there, and TLS verification fails, because the address is not in the certificate. The ingress publication is still in place beside it.
- A tenant runs a cluster in a VPC to isolate it, and its API is still published on the tenant ingress.

## Goals

- A tenant can create a cluster, or change a running one, so that no Ingress exists for its apiserver.
- Workers, addons and platform controllers behave identically with and without the ingress.
- A client that reaches the API through a name or address the tenant declared passes TLS verification, and keeps passing it after any worker pool reconciles.
- Every kubeconfig the chart writes names an endpoint known at render time.
- A cluster that sets nothing renders exactly as it does today.

### Non-goals

- **A new way to publish the API.** A dedicated address is an `EndpointAttachment`.
- **Choosing an address or a pool.** That is the address substrate's.
- **Certificate SAN write-back** for an address minted at attach time.
- **Who may connect.** `SecurityGroup` and the tenant's network policies own that. Dropping the ingress removes a publication, it is not an access rule.
- **Hostname routing through the tenant Gateway.** community#144.
- **The Proxmox substrate.** Its workers need the published Service.
- **Egress.** Nothing here changes what the cluster can reach.

## Design

### 1. The value

`controlPlane.exposeMethod`, an enum with two values:

| Value | Renders |
|---|---|
| `Proxied` (default) | today's `network.ingress`, unchanged |
| `None` | no `network.ingress`; the apiserver is reachable on its Service only |

```yaml
apiVersion: apps.cozystack.io/v1alpha1
kind: Kubernetes
metadata:
  name: prod
spec:
  controlPlane:
    exposeMethod: None
    apiServer:
      certSANs:
        - api.prod.example.org
        - 192.0.2.20
```

The name follows `addons.ingressNginx.exposeMethod` in the same chart, where `Proxied` already means "through the tenant's ingress controller". `serviceType` stays `ClusterIP`.

With `None` the tenant apex is not needed, so the render no longer refuses a tenant without one.

### 2. Certificate names

`controlPlane.apiServer.certSANs` is a list of DNS names and IP addresses added to the apiserver certificate. The render refuses an entry that carries a port, which the control-plane provider rejects.

`host` keeps its meaning with `Proxied`. With `None` it has no default; when set it is added to the certificate, and it is the endpoint the OIDC kubeconfig names.

This is what makes an attachment usable. The tenant reserves an `IPAddressClaim`, lists its address in `certSANs`, and attaches it:

```yaml
apiVersion: local.sdn.cozystack.io/v1alpha1
kind: EndpointAttachment
metadata:
  name: prod-api
spec:
  applicationRef:
    kind: Kubernetes
    name: prod
  endpoint:
    serviceName: kubernetes-prod
  loadBalancer:
    claimName: prod-api
```

A DNS name the tenant points at an attached address works the same way, and also covers a minted address.

### 3. One owner for the name list

The certificate's name list has two writers today, the control-plane release and each pool's `talos-reconcile` Job, and the Job's merge patch replaces the list. Declared names would not survive it.

The Job stops replacing. When the ClusterIP is missing it appends it, with a JSON patch `add` at the end of the list, so it never writes back entries it read. The control-plane release stays the owner of every other entry: an upgrade resets the list to what the values say, and the next pool reconcile adds the ClusterIP back, as it does today. A name the tenant removes therefore leaves on the next upgrade.

### 4. Kubeconfig endpoints

The OIDC kubeconfig is written by a one-shot hook, so it names the apiserver by an address known at render time:

| | `<release>-oidc-kubeconfig` server |
|---|---|
| `Proxied` | `https://<ingress hostname>:443` |
| `None`, `host` set | `https://<host>:6443` |
| `None`, no `host` | `https://<release>.<namespace>.svc:6443` |

The hook reads nothing back from the cluster. The prototype did, and review found three ways for the address it read to change after the hook had run.

`admin.conf` and `super-admin.conf` are Kamaji's. With `None` their server is the Service's ClusterIP, or the advertise address of a cluster in a VPC. *Open questions* asks whether that is acceptable.

### 5. Guards

Each substrate accepts the values under which the address behind the workers' name still exists:

| substrate | `Proxied` | `None` |
|---|---|---|
| kubevirt | yes | yes: workers dial the ClusterIP, which exists either way |
| VPC (`network.name`) | yes | yes: workers dial the VPC VIP; this is the fully private cluster, reachable from the VPC and the VPCs peered with it |
| proxmox | yes | refused |

- `substrate: proxmox` accepts only `Proxied`. Its workers never used the ingress, they dial the Service's load-balancer address, so `None` would not cut them off as such; but the control-plane provider takes the endpoint from the ingress hostname and refuses to change the endpoint of a `ProxmoxCluster` that already has one ("provisioned with a mismatching host"), so dropping the ingress on a running proxmox cluster leaves its `KamajiControlPlane` unreconciled. Lifting this needs the endpoint question settled for proxmox first.
- An unknown `exposeMethod` is refused by the schema.

### 6. Changing a running cluster

`Proxied` to `None` removes the Ingress and takes the hostname out of the certificate, and the provider recomputes the control plane endpoint from the Service address. Kamaji re-issues the certificate and the kubeconfigs. Workers and platform components keep the endpoint they already use. `None` to `Proxied` restores the Ingress, the hostname and the endpoint.

## User-facing changes

- Two new values on the `Kubernetes` application, `controlPlane.exposeMethod` and `controlPlane.apiServer.certSANs`, in the API, the dashboard form and the generated reference page.
- A reworded `host` description.
- With `None`, the kubeconfigs a tenant downloads name an in-cluster address. The user guide says how to reach the API: from inside the tenant, through an attachment, or through a site gateway.
- The Terraform provider models both fields (cozystack/terraform-provider-cozystack#89, to be re-scoped).

## Upgrade and rollback compatibility

Existing clusters are untouched: the default is `Proxied` and both fields are optional. No migration.

Rolling the platform back to a release without the field re-renders `None` clusters with the ingress, which publishes them again without the tenant asking. That is the one irreversible-looking effect, and it belongs in the release notes.

New API fields do not reach released lines, so this ships with a minor.

## Security

- **The change removes a publication and adds none.**
- **`certSANs` is a new tenant-supplied input.** The names go into a certificate signed by that tenant cluster's own CA, which only that cluster's clients trust. A tenant cannot obtain a certificate another tenant's clients would accept.
- **No tenant-set Service annotations.** The prototype passed them through to pick a load-balancer pool. That let a tenant name any backend pool, pin any address or share another tenant's IP (`allow-shared-ip`) wherever the address driver's admission policy is not installed. Where it is installed, that policy reserves the pool, address and sharing keys to the driver in every tenant namespace, and Kamaji's service account is not on its allowlist, so the same keys would make Kamaji's Service write fail and stall the control plane. With this proposal the chart sets no Service annotation from tenant input; `sdn.cozystack.io/vpc` stays owned by `network.name`.
- **`None` is not an access control.** Whatever can reach the Service inside the management cluster still can, subject to the tenant's network policies.
- No new RBAC, no new secrets.

## Failure and edge cases

- `None` on `substrate: proxmox` → the render fails with the reason.
- A `certSANs` entry with a port → the render fails.
- `None` with no `host` and no attachment → the cluster works and is reachable from inside the tenant only. This is the intended fully private cluster.
- An attachment whose address is not in `certSANs` → reachable, TLS verification fails. The user guide names the fix; nothing detects it.
- An attachment on the apiserver Service of a VPC cluster → the address is reachable from the VPC only when the VPC's gateway admits LoadBalancer traffic (`gateway.ingressLoadBalancer` on the VPC application). Whether cozyplane attaches a VIP to a Service that is also a `LoadBalancer` is not verified; the e2e run has to cover it before attachments on VPC clusters are documented.
- A pool reconcile between two control-plane upgrades → the list keeps the declared names and gains the ClusterIP.
- Two pools appending at once → the ClusterIP can appear twice, which does not change what the certificate covers; the next control-plane upgrade resets the list.
- The endpoint recorded on the Cluster API `Cluster` object → set when the cluster is created. Whether it follows the provider when the endpoint moves on a running cluster is not verified. Every platform consumer uses the `super-admin.svc` kubeconfig, so a stale value there would be cosmetic, and the e2e run has to confirm that.
- `Proxied` to `None` while a client holds `admin.conf` with the ingress hostname → that kubeconfig stops working. Expected, and documented.

## Testing

- **Unit (helm-unittest):** both values of the enum on the `KamajiControlPlane`; the Proxmox refusal; the render without a tenant apex; `certSANs` and `host` in the name list; the port refusal; the three OIDC endpoints. The prototype carries most of these.
- **Unit (bats, rendered Job against a fake kubectl):** the pool Job keeps declared names, appends the ClusterIP when it is missing, and writes nothing when it is there.
- **E2E (Chainsaw):** a cluster created with `None` has no Ingress, its workers join and its addons become ready; a running cluster switched from `Proxied` to `None` and back keeps its workers; with an attachment and its address in `certSANs`, `kubectl` through that address verifies the certificate.

Nothing in this proposal has run on a live cluster yet. The prototype was validated with unit tests only, and the switch of a running cluster is the path most in need of the e2e run.

## Rollout

1. The enum, `certSANs`, the pool Job's union write and the render-time OIDC endpoint, in one minor.
2. The user guide and the Terraform provider.
3. Later, each its own design: SAN write-back for minted addresses, and the relation to the `gateway` member.

## Open questions

1. **Shape of the value.** An enum with two values, or a boolean? The enum matches the sibling field and leaves room for another publication; a boolean says exactly what exists today.
2. **Is `certSANs` wanted, or is `host` enough?** One name covers a DNS record on an attached address. It does not cover a client that dials the address itself, or two names.
3. **What should the tenant's admin kubeconfig name with `None`?** Kamaji writes the ClusterIP, which no client outside the cluster can use. The options are to document the edit, or to have the chart publish a kubeconfig that names `host`, as it does for OIDC.
4. **Does the built-in ingress publication stay?** Once the `gateway` member exists, the hostname route could be an attachment the chart creates by default, and `exposeMethod` would then choose whether it does.

## Alternatives considered

**A `LoadBalancer` expose method with pass-through Service annotations.** This is what the prototype in cozystack/cozystack#5441 implemented. It duplicates `EndpointAttachment`. Its annotations are backend-specific pins that bypass the claim model. It needed its own entry in the tenant's reservation, where an attached address is already accounted for by the address substrate. And its OIDC kubeconfig had to name an address that is only allocated at run time and can be reallocated later, which a one-shot hook cannot follow. Withdrawn.

**An allowlist of source ranges on the existing ingress.** The endpoint stays published. With TLS passthrough the apiserver sees the ingress controller as the source unless PROXY protocol is in use, so an application-side rule cannot tell clients apart either.

**Relying on a VPC alone.** cozystack/cozystack#5337 isolates the cluster's network and keeps the ingress passthrough by design, so the API stays published.

**Moving the ClusterIP name into the control-plane chart** instead of changing the pool Job. The ClusterIP is not known at render time, so the chart would need its own post-install Job. The pool Job already has the value; making it add instead of replace is the smaller change.
