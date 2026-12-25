# Cross-tenant reachability of LoadBalancer public IPs

- **Title:** `Cross-tenant reachability of LoadBalancer public IPs`
- **Author(s):** `@mattia-eleuteri`

## Overview

A pod of one tenant cannot reach the public IP of another tenant's
`LoadBalancer` Service, although anyone on the Internet can. With kube-proxy
replacement, Cilium translates the LoadBalancer IP to a backend pod **before**
the tenant egress policy is evaluated, so the verdict is taken against another
tenant's pod and the connection is dropped.

Each published Service carries one generic label, and a reconciler in
cozystack-controller renders one Cilium policy per labelled `LoadBalancer`
Service. The policy lets every tenant reach the backends of that Service, on
the backend ports its EndpointSlices list. The reconciler reads only
cozystack's own labels and the Service's EndpointSlices: it names no
application and no provider, and there is no new datapath.

The same reconciler covers the applications published with `external`, the
ingress controllers, endpoint attachments, and the Services of tenant
Kubernetes clusters, which have no selector. Earlier versions of this proposal
gave that last group a separate datapath in cozy-proxy; a lab check showed it
is not needed (Lab check, Alternatives). RabbitMQ is the one in-tree
application without a verified route for the label, and stays as today until
one is verified.

## Scope and related proposals

- **Interacts with:** cozystack/community#87 (`external-source-ranges`, open).
  A Service whose `loadBalancerSourceRanges` is set gets no policy (Design,
  Security).
- **Interacts with:** `design-proposals/endpoint-attachments` (on `main`
  since 2026-11-30). Its controller renders one `LoadBalancer` Service per
  attachment and copies no label from the endpoint, and `external` is
  documented there as legacy. The attachment controller sets the label itself
  (Endpoint attachments).
- **Follows:** the platform design principles (cozystack/community#140),
  principle 1: the platform names no application. The reconciler matches only
  `networking.cozystack.io/*` labels; the Kubernetes application sets them on
  its own objects.
- **Related:** `design-proposals/external-database-exposure` — databases move
  towards Gateway API TLS-passthrough. This proposal covers the per-release
  `LoadBalancer` Services that remain, and the Services tenants create inside
  their own clusters, which the Gateway does not serve.
- **Supersedes:** cozystack/cozy-proxy#25, the prototype of the separate
  datapath (Alternatives).
- **Out of scope:** VMs (fixed, below).

All repository paths below refer to `cozystack/cozystack` unless stated
otherwise.

## Decisions

## Context

### The tenant egress policy

`packages/apps/tenant/templates/networkpolicy.yaml` renders, per tenant, a
`CiliumClusterwideNetworkPolicy` `<tenant>-egress`. It allows the tenant's own
namespaces and, in every ancestor namespace, the `vminsert`, `etcd` and
`cozystack.io/service: ingress` pods. The ingress rule came with `4dfdbfeb6`
(`fix(tenant): allow egress to parent ingress pods`) so that a nested cluster in
`Proxied` mode reaches its own domains through its parent's ingress. A
namespaced `CiliumNetworkPolicy` adds `world` and the tenant's own ingress pods.

The ancestors are derived from the prefixes of the release namespace. A direct
child of `tenant-root` gets `tenant-root`; a deeper tenant does not, because
the children of `tenant-root` are named `tenant-<name>`, not
`tenant-root-<name>`. Rendered with `helm template`:

| Tenant | Ancestor ingress allowed |
|---|---|
| `tenant-foo` (in `tenant-root`) | `tenant-root` |
| `tenant-foo-bar` | `tenant-foo` |
| `tenant-foo-bar-baz` | `tenant-foo`, `tenant-foo-bar` |

So from depth 2 on, a tenant does not reach the host ingress. That is a
separate fix to the existing rule and is not designed here.

### Why the verdict is wrong

With kube-proxy replacement, Cilium resolves the frontend in the client pod's
datapath (socket LB, then tc): a packet to a LoadBalancer IP is translated to a
backend pod IP and port, and the egress policy is evaluated on the translated
destination. Unless a rule above admits the backend, it is dropped. From the
Internet, the same IP works.

### VMs are fixed

`026b1c781` (`[virtual-machine] Exclude external VM services from Cilium BPF
LB`, in v1.3.0) puts `service.kubernetes.io/service-proxy-name` on external VM
Services. Cilium ignores them, cozy-proxy's VM mode serves them, and the packet
leaves the client pod towards the public IP, matches `world`, and comes back
through the normal ingress path. The VM mode is a stateless 1:1 NAT (one
backend, no port translation, `v1.Endpoints`), so it cannot serve the Services
below.

### Tenant Kubernetes clusters, `Proxied` and `LoadBalancer`

`addons.ingressNginx.exposeMethod` defaults to `Proxied`. In that mode
`packages/apps/kubernetes/templates/ingress.yaml` renders an `Ingress` on the
parent's controller with one `ssl-passthrough` rule per entry of
`addons.ingressNginx.hosts`; with no hosts, nothing is routed. Every domain must
therefore be declared on the Kubernetes application beforehand, and only HTTP
and HTTPS reach the cluster through that addon.

Operators who let tenants publish their own domains or TCP services use
`exposeMethod: LoadBalancer`. More generally, `exposeMethod` only concerns the
ingress-nginx addon: **every** `LoadBalancer` Service a tenant creates inside
its cluster (its own ingress controller, a TCP service) is realized by the
kubevirt CCM as a selectorless Service in the tenant namespace, whatever the
addon's mode. Its endpoints are the virt-launcher pods of the cluster's nodes,
written by `kubevirt-eps-controller`, and its target ports are NodePorts.

### The problem

What is broken on `main`, for a client pod in tenant A:

1. The ingress controller of a tenant B that is not an ancestor of A
   (including the host ingress, from depth 2, see above).
2. An application of tenant B that publishes a `LoadBalancer` Service: postgres,
   mariadb, mongodb, redis, valkey, kafka, nats, rabbitmq, opensearch, qdrant,
   openbao and tcp-balancer when `external` is set, and vpn when `externalIPs`
   is empty. Some of these Services come from an operator or a nested chart
   rather than from the application's own templates (Design).
3. Any `LoadBalancer` Service of a Kubernetes cluster of tenant B: the addon
   in `LoadBalancer` mode, and every Service the tenant creates itself.

Cases 1 and 2 have a selector; case 3 does not. VMs are not in the list: they
are fixed (above). In each case, a tenant that
exposes a service publicly expects it to be reachable from another tenant's
project, as it is from the Internet and as it already is for a VM.

## Goals

- A pod of any tenant reaches the public IP of an opted-in `LoadBalancer`
  Service on its declared ports, whatever its `externalTrafficPolicy`.
- Every Service of cases 1, 2 and 3 is opted in, except RabbitMQ's, and so is
  every Service rendered for an endpoint attachment without `method`. What
  remains broken is listed, not implied.
- No tenant gains access to another tenant's pods beyond the backends of an
  opted-in Service, on the backend ports its EndpointSlices list. Those ports
  are reachable by whatever address leads to them (public IP, ClusterIP or pod
  IP); a policy on the translated destination cannot tell these apart
  (Security).
- Opt-in is set by the platform only: one platform-wide switch, two budget
  values, and a label set by the platform's charts and controllers.
- A Service that carries `loadBalancerSourceRanges` is not opened by this
  change.
- The VM mode is unchanged.

### Non-goals

- Limiting the grant to the public IP. Reaching an opted-in backend by
  ClusterIP or pod IP on its backend ports is accepted, as it already is for
  the ancestor ingress rule.
- Cross-tenant access through ClusterIPs or service names to anything that
  is not an opted-in backend.
- Carrying a tenant cluster Service's `loadBalancerSourceRanges` to the host,
  which the CCM does not do today (Security).
- Fixing the ancestor derivation of the existing rule (Context).

## Design

### A policy per published Service

The per-application part lives in the application; the platform part names no
kind. Each published Service carries one generic label,
`networking.cozystack.io/cross-tenant: "true"`, set by the application's own
chart or CR, or by the controller that renders it. Its backend ports are the
ones its EndpointSlices carry, resolved to numbers and protocols, named ports
included. Nothing outside the application restates them.

A reconciler in cozystack-controller watches Services carrying the label and
their EndpointSlices. A Service qualifies when all of these hold:

- its `spec.type` is `LoadBalancer`. Several charts keep one Service and only
  switch its type when `external` is set (mariadb, nats, qdrant, openbao),
  while the label is always rendered; without this check an unpublished
  database would be opened to every tenant through its ClusterIP Service;
- it has no `loadBalancerSourceRanges`;
- it does not carry `service.kubernetes.io/service-proxy-name`: the VM mode
  serves such a Service, and VMs are fixed;
- it has a selector, or it is a Service of a tenant cluster (below).

For each qualifying Service it renders one `CiliumClusterwideNetworkPolicy`:

```yaml
apiVersion: cilium.io/v2
kind: CiliumClusterwideNetworkPolicy
metadata:
  name: cross-tenant-<hash of namespace/name>
  labels:
    networking.cozystack.io/cross-tenant-namespace: <namespace>
    networking.cozystack.io/cross-tenant-service: <name>
spec:
  endpointSelector: {}
  enableDefaultDeny:
    egress: false
    ingress: false
  egress:
  - toServices:
    - k8sService:
        serviceName: <name>
        namespace: <namespace>
    toPorts:
    - ports:            # from the EndpointSlices, deduplicated
      - port: "5432"
        protocol: TCP
```

- `toServices` on one named Service: Cilium turns the Service's own selector
  into an endpoint selector scoped to its namespace
  (`newEndpointSelectorForServiceSelector` in `pkg/policy/k8s/service.go`), so
  the grant is "the backends of this Service". No selector is copied.
- The ports are the **backend** ports, which is what the post-translation
  verdict needs: tcp-balancer publishes 80 and 443 on container ports 8080 and
  8443, and its EndpointSlices say 8080 and 8443. A port the application adds
  or renames reaches the policy with its next EndpointSlice.
- `endpointSelector: {}` with `enableDefaultDeny` off for both directions adds
  an allow to every endpoint and puts none of them in default-deny, so pods
  that had no egress policy keep none. Tenant pods, which the
  `<tenant>-egress` CCNP already puts in default-deny, gain this one grant.
- A cluster-scoped object cannot be owned by a namespaced one. The reconciler
  finds its policies by the two labels, deletes a policy whose Service is gone
  or no longer qualifies, and sweeps the leftovers on startup.

What the backend sees: the client pod's IP and identity, not `world`. Tenant
ingress policies admit `cluster` already, so nothing else changes on that side.

A third-party kind opts in by setting the label on the Services it publishes,
with no change to the platform.

### Services of tenant Kubernetes clusters

The kubevirt CCM realizes a tenant cluster's `LoadBalancer` Service as a
selectorless Service, so `toServices` does not fit: Cilium would turn it into
a CIDR selector on the EndpointSlice addresses, and a CIDR selector matches
pods only with `policy-cidr-match-mode=pods` (Alternatives). Everything the
policy needs is on the objects, though:

- **Ports.** The CCM sets each `targetPort` of the infra Service to the tenant
  cluster's NodePort (`createLoadBalancerServicePorts`), and
  kubevirt-eps-controller copies those ports into the EndpointSlices
  (`reconcileByAddressType`; both in kubevirt/cloud-provider-kubevirt at the
  pinned `a0acf33`).
- **Backends.** The cluster's workers. The reconciler finds them by a pair of
  cozystack labels, not by the labels of the CCM or of Cluster API, which only
  this application has and which would change with its providers.

The Kubernetes application sets the pair itself, with the release name as
value:

- on the infra Service, through the CCM's `infraLabels` in
  `packages/apps/kubernetes/templates/cloud-config.yaml`:
  `networking.cozystack.io/cross-tenant: "true"` and
  `networking.cozystack.io/cross-tenant-backends: <release>`;
- on the worker pods, through
  `virtualMachineTemplate.spec.template.metadata.labels` in the
  `KubevirtMachineTemplate` of `packages/apps/kubernetes-nodes`:
  `networking.cozystack.io/cross-tenant-backends: <release>`. KubeVirt puts the
  labels of that template on the virt-launcher pod; Cluster API adds its own
  labels to the template rather than replacing it, which the application's
  e2e checks.

For a selectorless Service that carries both labels, the reconciler renders
the same policy with `toEndpoints` in place of `toServices`:

```yaml
  egress:
  - toEndpoints:
    - matchLabels:
        k8s:io.kubernetes.pod.namespace: <namespace>
        k8s:networking.cozystack.io/cross-tenant-backends: <the Service's value>
    toPorts:
    - ports:            # NodePorts, from the EndpointSlices
      - port: "32655"
        protocol: TCP
```

The reconciler knows nothing about Cluster API, the CCM or KubeVirt: a
selectorless Service names its backends by that label, in its own namespace.
Any other selectorless Service is skipped. Another application that publishes
selectorless Services can use the same pair.

The grant covers all workers of that cluster rather than only the addresses in
the EndpointSlices. A NodePort belongs to one Service in the whole tenant
cluster, so on every worker that port is this Service; and the policy does not
change when the backends move to another worker. NodePorts of Services that are
not `LoadBalancer` stay closed. Only workers carry the label, so the grant
never reaches another pod of the tenant namespace.

The CCM copies a tenant Service's annotations onto the infra Service but not
its labels, so a tenant can neither set nor forge the pair. Tenants cannot set
pod labels in their namespace either.

#### Getting the labels onto existing objects

Two things are not labelled by the chart change alone.

**Existing worker pools are not rolled.** Since cozystack/cozystack#5500, an
existing pool keeps the machine template it runs on: the chart renders new
templates only when a value they are rendered from changes, when the pool
moves to another class, or when its `templateRevision` changes
(`kubernetes-nodes.templateState` in
`packages/apps/kubernetes-nodes/templates/_helpers.tpl`). A change of the
chart's own template text, such as this label, does not count, and neither
does a new Talos default. So the label reaches:

- every pool created after the upgrade, at once;
- an existing pool the next time its templates are rendered for one of the
  reasons above;
- sooner, when the tenant sets a new `templateRevision` on the pool, which
  rolls it with its own strategy (`maxSurge: 1`, `maxUnavailable` 0 by
  default, 1 for GPU pools, or the tenant's value). With 0, the roll needs room
  for one extra VM, and a tenant at its quota stalls with the new Machine
  Pending until room is made.

The platform does not force the roll. Until a pool carries the label, its
workers do not match the grant, so a tenant cluster that exists today stays
unreachable from other tenants, as it is now. The tenant is told why: when the
addresses of a Service's EndpointSlices include workers that do not carry the
backends label, the reconciler puts a Warning Event on the infra Service,
which tenants can read in their namespace, naming the pools to refresh with a
new `templateRevision`. The upgrade notes say the same.

**Infra Services created before the CCM reloads its config.** The CCM reads
`infraLabels` only at startup (`kubevirtCloudProviderFactory` in
`pkg/provider/cloud.go` at `a0acf33`) and writes labels only when it creates an
infra Service. The Kubernetes chart closes the window in two steps, both in
the application:

1. `packages/apps/kubernetes/templates/kccm/manager.yaml` gets a
   `checksum/cloud-config` annotation on its pod template, so a change of the
   cloud-config restarts the CCM in the same upgrade. It has none today, so a
   change of the ConfigMap alone does not restart it.
2. A post-install and post-upgrade hook Job of the Kubernetes chart, like the
   existing `oidc-rbac-job.yaml`, waits until no CCM pod of the previous
   revision is left, then labels every infra Service of the cluster that lacks
   the pair. From then on the running CCM sets the labels itself. The Job runs
   on every upgrade, so it is idempotent and also repairs a Service labelled
   by hand.

No platform migration is involved: each Kubernetes application labels its own
Services when it is upgraded, after its own CCM has restarted.

#### Lab check

Run on 2026-12-17 on a cluster with Cilium 1.20.2, kube-ovn and MetalLB in L2
mode (three nodes). A one-replica HTTP server in a tenant cluster was published
by two `LoadBalancer` Services, eTP `Local` and eTP `Cluster`, and by a third
Service of type `NodePort` as a control. Clients were one pod per node in
another namespace, whose egress policy allowed `world` and its own namespace,
as a tenant's does. The policies were written by hand, with `endpointSelector`
narrowed to the client namespace. Their `toEndpoints` selected the workers by
the Cluster API labels the pods already carried, since the backends label does
not exist yet; it selects the same pods.

| Destination, from each of the three nodes | Without the policies | With them |
|---|---|---|
| public IP, eTP `Local` | dropped | connects |
| public IP, eTP `Cluster` | dropped | connects |
| a worker's IP, on the control Service's NodePort | dropped | dropped |
| a worker's IP, on 10250 (kubelet) | not run | dropped |

Two of the clients were then given a public IP through cozy-proxy's VM mode,
one on the backend's node and one on another node. All clients made 30
connections to each public IP, 180 in total, and all succeeded. The backend saw
the client's pod IP in every case. Not covered: UDP, IPv6, MetalLB in BGP mode,
and a backend moving between workers.

### Where the label is set

Where the in-tree applications set the label. Paths are under
`packages/apps/`; "chart" means the application's own template, the other rows
go through an operator's CR or a nested chart's values, so the label reaching
the Service is each application's to test. Inventory read on `main` at
`f203a47af`; the external Services match the table of cozystack/community#87,
§4.

| Application | Published Service(s) | Where the label is set |
|---|---|---|
| postgres | `<r>-external-write` | chart, `postgres/templates/external-svc.yaml` |
| mariadb, `replicas == 1` | `<r>` | `MariaDB` CR, `spec.service.metadata.labels` (`mariadb/templates/mariadb.yaml`) |
| mariadb, `replicas > 1` | `<r>-primary` | `MariaDB` CR, `spec.primaryService.metadata.labels` |
| mongodb, sharded | `<r>-external` (mongos) | chart, `mongodb/templates/external-svc.yaml` |
| mongodb, replicaset | one per pod | `PerconaServerMongoDB` CR, `replsets[].expose.labels`, the Service labels since `serviceLabels` was deprecated (`mongodb/templates/mongodb.yaml`) |
| redis | `<r>-external-lb` | chart, `redis/templates/service.yaml` |
| valkey | `<r>-external-lb` | chart, `valkey/templates/service.yaml` |
| kafka | external bootstrap, and one per broker | Strimzi `Kafka` CR, `spec.kafka.template.externalBootstrapService.metadata.labels` and `spec.kafka.template.perPodService.metadata.labels` (`kafka/templates/kafka.yaml`) |
| nats | `<r>` | nested chart values, `service.merge.metadata.labels` (`nats/templates/nats.yaml`) |
| opensearch | `<r>-external`, and `<r>-dashboards-external` with `dashboards.enabled` | chart, `opensearch/templates/external-svc.yaml`, both Services |
| qdrant | `<r>` | nested chart values, `service.additionalLabels` (`qdrant/templates/qdrant.yaml`) |
| openbao | `<r>`; `<r>-active` and `<r>-standby` when `replicas > 1`; `<r>-ui` with `ui` (default on) | nested chart values: `server.service.extraLabels`, and in HA `server.service.active.extraLabels` and `server.service.standby.extraLabels`, which the chart reads separately and which inherit `server.service.type`; `ui.extraLabels` (`openbao/templates/openbao.yaml`) |
| tcp-balancer | `<r>-haproxy` | chart, `tcp-balancer/templates/service.yaml` |
| vpn | `<r>-vpn`, when `externalIPs` is empty | chart, `vpn/templates/service.yaml`, `LoadBalancer` branch only |
| ingress | the controller's Service | `packages/extra/ingress/templates/nginx-ingress.yaml`, `controller.service.labels` |
| kubernetes | every `LoadBalancer` Service of the tenant cluster | `infraLabels` in `kubernetes/templates/cloud-config.yaml`, and the backends label on the workers in `kubernetes-nodes`, see above |
| **rabbitmq** | `<r>` | **none verified**, see below |

**rabbitmq stays broken for now.** `RabbitmqCluster.spec.service` takes
annotations only; a label needs `spec.override.service.metadata.labels`, and
`rabbitmq/templates/rabbitmq.yaml` deliberately renders no `override.service`:
the override is a strategic merge against ports the operator regenerates, and
re-adding a port on a LoadBalancer drives a NodePort reallocation loop. A
metadata-only override adds no port, so it may avoid both, but that has to be
shown on a lab against the shipped operator before the chart uses it. Until
then a rabbitmq published with `external` is reachable from the Internet and
not from other tenants, as today.

The label is rendered from the start, whether or not the platform switch is
on: without the reconciler it grants nothing.

### Endpoint attachments

`design-proposals/endpoint-attachments` adds `EndpointAttachment`, and its
controller renders one additive `LoadBalancer` Service per attachment that
mirrors the endpoint's selector and ports and "copies no labels or annotations
from the endpoint". `external` is documented there as legacy, to be removed
once an address-preserving migration exists, so the chart routes above cover
less over time.

The attachment controller already serves every kind, so it sets the label
itself, on every Service it renders for an attachment without `method`. The
label is the controller's own, not copied from the endpoint, so that
proposal's rule stands. An attachment with `method` is delegated to the VM
mode (`service-proxy-name`), which is fixed already. The rendered Service has a
selector and the mirrored ports, so the reconciler grants its backends with no
chart involved.

An attachment without `method` therefore always means cross-tenant access, and
there is no opt-out. A tenant creates one to give an endpoint an address
outside the cluster, and the attachment has no field that restricts who may
use that address; leaving the platform's other tenants as the only clients
that cannot is the defect this proposal fixes, not a protection. If
attachments gain source ranges, their Service will carry
`loadBalancerSourceRanges` and the reconciler will skip it. The same holds for
a `LoadBalancer` Service in a tenant cluster.

### Switch

One value of the `cozystack.cozystack-platform` Package, set by the platform
administrator:

| Platform value | Type, default | Carried as | Effect |
|---|---|---|---|
| `networking.crossTenantLoadBalancer.enabled` | bool, `false` | `cozystackController.crossTenantLoadBalancer.enabled` on the cozystack-controller component, from `packages/core/platform/templates/bundles/system.yaml` | runs the reconciler |
| `networking.crossTenantLoadBalancer.maxEntries` | int, `4096` | `cozystackController.crossTenantLoadBalancer.maxEntries` | global budget (Security) |
| `networking.crossTenantLoadBalancer.maxEntriesPerTenant` | int, `512` | `cozystackController.crossTenantLoadBalancer.maxEntriesPerTenant` | budget per top-level tenant (Security) |

No application reads them, and no tenant can set them. With the switch off, the
controller does not render policies, but at startup it still deletes every
policy that carries the two labels. Changing the value restarts the
controller, so turning the feature off withdraws every grant.

## User-facing changes

- Tenants: the public IP of an opted-in Service becomes reachable from every
  tenant. The backend sees the client pod's IP, not a public one.
- Admins: one switch and two budget values. No new CRD or API.
- Tenants with a Kubernetes cluster: a cluster that exists before the upgrade
  becomes reachable from other tenants pool by pool, as each pool gets new
  templates; a new `templateRevision` does it at once, with a roll (Getting
  the labels onto existing objects). A Warning Event on the infra Service says
  which pools lack the label.
- Application authors, third-party catalogs included: set
  `networking.cozystack.io/cross-tenant: "true"` on the Services an
  application publishes. Nothing else declares ports.
- Docs: which client address a backend sees, for tenants writing allowlists.

## Upgrade and rollback compatibility

- Default behavior unchanged until the switch is turned on. The labels,
  including those the Kubernetes chart's hook adds to existing infra Services,
  grant nothing on their own.
- The upgrade rolls no worker. Existing pools get the worker label with their
  next templates, or when the tenant sets a new `templateRevision`; until
  then their clusters stay unreachable from other tenants, as today.
- Turning the switch on renders one policy per qualifying Service; turning it
  off deletes them at the controller's restart. Removing the label from one
  Service withdraws its grant alone.
- Removing cozystack-controller altogether leaves the policies in place, since
  nothing else deletes them. The removal runbook deletes them by label:
  `kubectl delete ciliumclusterwidenetworkpolicies --selector
  networking.cozystack.io/cross-tenant-service`.
- No Service changes identity, address or datapath, so turning the switch on
  leaves established connections alone. Turning it off cuts the cross-tenant
  ones.

## Security

- The grant is the backends of labelled `LoadBalancer` Services on the ports
  their EndpointSlices list. A tenant can also reach them by pod IP or
  ClusterIP on those ports: the same exposure the ancestor ingress rule
  already accepts, on ports that are published anyway.
- For a tenant cluster, the grant is the NodePorts of its `LoadBalancer`
  Services, on its own workers. The tenant chooses those ports, as today, and
  can only open its own cluster. Its other NodePorts, kubelet and the Talos API
  stay closed.
- The label is set by platform charts, CRs and controllers only. Tenant roles
  grant no `create`, `update` or `patch` on Services
  (`packages/system/cozystack-basics/templates/clusterroles.yaml`), and the CCM
  does not copy a tenant Service's labels.
- A Service with `loadBalancerSourceRanges` gets no policy, whoever set the
  label (#87). The policy has no notion of the ranges, so it would open the
  backends past the owner's restriction.
- **Source ranges of tenant cluster Services are not visible at the host.** At
  `a0acf33` the CCM does not copy `loadBalancerSourceRanges` to the infra
  Service, and Cilium reads only that field, so the host enforces none of them
  today, from the Internet either. The reconciler cannot see them and grants
  the Service, which adds the platform's other tenants to clients the host
  already lets through. Once the CCM carries the field, Cilium enforces it and
  the reconciler skips the Service, with no change here.
- Each policy selects every endpoint with `enableDefaultDeny` off, so it only
  adds an allow; it never puts a pod into default-deny that had none.
- **Policy map size is bounded by the platform, not by tenants.** Every policy
  selects every endpoint, so each tenant pod's policy map gains one entry per
  backend identity and port of every granted Service. Each worker of a tenant
  cluster has its own identity (its `kubevirt.io/vm` label differs), and the
  tenant picks both the number of workers and the number of `LoadBalancer`
  ports, with no `services.loadbalancers` quota by default. A cluster of 6
  workers publishing its whole NodePort range (2768 ports) would need 16608
  entries, more than the 16384 a map holds by default (`bpf-policy-map-max`).
  Past that, Cilium stops adding entries to the endpoint, or locks it down if
  `enable-endpoint-lockdown-on-policy-overflow` is set (`pkg/endpoint/bpf.go`
  at v1.20.2). So the reconciler keeps a budget, in two platform values a
  tenant cannot set (Switch):

  | Bound | Default |
  |---|---|
  | entries per top-level tenant, its sub-tenants included (`maxEntriesPerTenant`) | 512 |
  | entries in all (`maxEntries`) | 4096 |
  | entries a tenant pod has without this proposal, measured on the lab | about 70 |
  | largest total from these policies | 4096, plus what appears between two reconciles |
  | policy map size (`bpf-policy-map-max`) | 16384 |

  **What is counted.** Cilium adds one entry per identity and port, and an
  identity outlives its pod: the operator deletes an unused one only after the
  heartbeat timeout (30 minutes) and its next GC run (`operator/identitygc` at
  v1.20.2), and it stays in every map that selects it until then. A worker
  gets a new identity at each boot, since KubeVirt puts the VMI UID on the pod
  as `kubevirt.io/created-by` (checked on the lab), and tenants can restart
  their VMs. Counting pods would miss those. The reconciler therefore counts,
  for each Service, the `CiliumIdentity` objects that match its policy's
  selector (the platform runs Cilium with `identity-allocation-mode=crd`, so
  these objects are what the maps hold), times the ports of its
  EndpointSlices. It watches `CiliumIdentity`, so a new identity is counted
  within one reconcile.

  **Admission and growth.** A grant reserves twice its count when it is
  admitted. The other half is the room an ordinary pool roll needs: with
  `maxSurge: 1` every worker is replaced once, and the old identities stay
  counted until they are collected, which doubles the count for up to the GC
  window. The budget applies only to new grants and to growth:

  - A new grant is admitted when its reservation fits what the top-level
    tenant and the platform have left. Otherwise it gets no policy and a
    Warning Event naming the limit, and is tried again when room frees up.
  - A grant whose count grows past its reservation takes more of what is left,
    up to twice the new count. If nothing is left, that grant is withdrawn and
    its Service gets a Warning Event; it comes back as a new grant once its
    identities are collected.
  - An existing grant is never withdrawn because another one grew, so a
    Service never loses its open connections to another Service's growth.

  So a tenant that restarts its workers in a loop can only withdraw its own
  grant. Between the moment an identity appears and the reconcile that
  withdraws the grant, the maps hold that identity's entries too; one
  reconcile is seconds, against minutes for a VM boot.

  **Per top-level tenant.** The share is counted per top-level tenant, its
  sub-tenants included, read from the `tenant.cozystack.io/tenant-<name>`
  ancestor labels that every tenant namespace carries. A tenant cannot raise
  its share by creating sub-tenants. A grant does not expire, so a tenant can
  keep its share as long as it publishes those Services; the global value
  bounds what all of them hold together. Before raising the defaults, an
  operator checks the fullest maps with `cilium_bpf_map_pressure`.
- New RBAC for cozystack-controller: manage
  `ciliumclusterwidenetworkpolicies`, whatever the switch, since it also
  deletes them when the switch is off; read Services, EndpointSlices,
  Namespaces and `ciliumidentities`; create Events.

## Failure and edge cases

- A Service without endpoints → its EndpointSlices list no port; the
  reconciler renders no policy until they do.
- Service deleted, unlabelled, unpublished (type back to `ClusterIP`) or given
  source ranges → its policy is deleted on the next reconcile; a controller
  restart sweeps leftovers.
- cozystack-controller down → existing grants keep working; a new Service is
  not reachable across tenants until it is back.
- Budget reached by a new grant → the Service gets no policy and a Warning
  Event; it stays reachable from the Internet and not from other tenants, as
  today, and is admitted when room frees up.
- A grant outgrows its reservation with nothing left (workers restarted in a
  loop, a roll larger than one surge) → that grant alone is withdrawn, with a
  Warning Event, and comes back once its old identities are collected.
- Existing pool without the worker label → its workers are not granted; a
  Warning Event on the infra Service names the pool (Getting the labels onto
  existing objects).
- cozyplane networking variant → Cilium policies are applied but not enforced
  there, so the policies change nothing, as for every other Cilium policy of
  the platform.

## Testing

- Reconciler: unit tests with fake clients, on Services and EndpointSlices
  built in the test, naming no application.
  - One policy with the EndpointSlice ports, named ports resolved and
    protocols kept, for a labelled `LoadBalancer` Service with a selector, and
    for a selectorless one that carries the backends label.
  - No policy for a labelled `ClusterIP` Service, a selectorless Service
    without the backends label, a VM mode Service, or one with source ranges.
  - The policy is deleted when its Service goes or stops qualifying, a type
    change to `ClusterIP` included, and leftovers are swept on startup.
  - With the switch off, startup deletes every labelled policy and renders
    none.
  - Budget, on `CiliumIdentity` objects built in the test: the count is
    matching identities times ports, stale identities included; a new grant
    reserves twice its count and is refused past the tenant or global limit;
    a grant that outgrows its reservation with nothing left is withdrawn,
    and no other grant is; sub-tenants share their top-level tenant's limit.
  - A Warning Event when an EndpointSlice address belongs to a worker pod
    without the backends label.
- Endpoint attachments: a unit test of the attachment controller that the
  rendered Service carries the label without `method` and not with it.
- In each application's own e2e, where it lives: published, every published
  Service carries the label, and a connection from another tenant to the
  public IP succeeds on each declared port. For the rows that go through an
  operator or a nested chart (mariadb in both modes, mongodb replicaset, kafka
  bootstrap and brokers, nats, qdrant, openbao with and without HA) the label
  assertion is the only check that it reaches the Service, which is what
  failed for rabbitmq.
- In the Kubernetes application's e2e: a cross-tenant connection to a
  `LoadBalancer` Service created inside the tenant cluster, with eTP `Local`
  and `Cluster`, and a refused one to a `NodePort` Service of the same cluster.
  It also checks that the worker pods carry the backends label next to the
  Cluster API ones, and that a Service created while the CCM restarts on a
  cloud-config change ends up labelled after the hook.
- One platform e2e on a generic Deployment behind a labelled `LoadBalancer`
  Service, and behind an endpoint attachment: the cross-tenant connection
  succeeds, and one to a non-labelled pod of the same tenant is refused.
- rabbitmq, before its row is filled: a metadata-only `override.service` on a
  published `RabbitmqCluster`, checked for NodePort churn over several operator
  reconciles.

## Rollout

1. The reconciler, with the switch off.
2. The labels, application by application, each with its e2e. For tenant
   clusters: `infraLabels`, the CCM checksum and the labelling hook, and the
   worker label; the upgrade notes say that existing pools need new templates
   (a new `templateRevision`) to be reachable from other tenants.
3. The switch, per environment. rabbitmq follows once its route is verified.

## Open questions

1. **Gateway public IPs.** Once databases and HTTP move behind a Cilium Gateway,
   is the Gateway's public IP reachable across tenants? The Gateway's own
   Service could carry the label, but its backends are the Gateway's proxies,
   not the applications, so the grant would differ in kind.

## Alternatives considered

- **An L4 mode in cozy-proxy** (cozystack/cozy-proxy#25). First proposed for
  every Service, then for tenant cluster Services only: cozy-proxy takes the
  public IP over from Cilium, so that the client's traffic is seen as `world`.
  It was kept because a static rule could not carry per-Service NodePorts. A
  reconciler that reads them from the EndpointSlices can, and the Lab check
  shows the policy is enough. The L4 mode limits the grant to the public IP,
  which the policy does not, but that is accepted for every other Service. In
  exchange it adds a stateful nftables datapath with its own conntrack
  handling, depends on MetalLB, does not serve eTP `Cluster`, and hides the
  client's address from the backend. Rejected.
- **`toServices` on tenant cluster Services, with
  `policy-cidr-match-mode=pods`.** The shipped Cilium 1.20.2 accepts the mode,
  but it is agent-wide and changes what every CIDR rule matches. Tenants write
  SecurityGroups whose `toCIDR` becomes a Cilium CIDR rule
  (`pkg/registry/sdn/securitygroup/cilium.go`), so a `toCIDR` covering the pod
  CIDR would let a tenant grant itself reach into another one. Rejected; the
  `toEndpoints` form above does not need it.
- **One static rule for tenant clusters, on virt-launcher pods.** It has to
  list the whole NodePort range, and opens it on every tenant cluster.
  Rejected.
- **Allow `cluster` in the tenant egress policy.** Removes tenant isolation;
  rejected.
- **One rule per kind in the tenant egress policy, with a kind-to-ports map in
  the tenant chart.** It makes kind names an API and restates every
  application's backend ports outside its package, against principle 1 of
  cozystack/community#140; a third-party kind could not opt in without editing
  the platform. Rejected.
- **One static `toServices` rule on the generic label, without `toPorts`.**
  No controller, but it grants every port of the backends, metrics and
  replication ports included. Rejected.
- **Every `LoadBalancer` Service, no label.** Needs no chart change and covers
  rabbitmq, but it also opens every `LoadBalancer` Service of the platform's
  own namespaces, and any a future chart publishes for a narrower audience.
  Rejected; the label makes the choice explicit where the Service is rendered.
- **`exposeMethod: Proxied` everywhere.** Requires every domain to be declared
  on the Kubernetes application beforehand, carries only HTTP and HTTPS, and
  does not cover the `LoadBalancer` Services tenants create themselves.
- **Wait for the Gateway.** The Gateway serves the platform's HTTP and database
  exposure; it does not realize the `LoadBalancer` Services a tenant creates in
  its own cluster.
