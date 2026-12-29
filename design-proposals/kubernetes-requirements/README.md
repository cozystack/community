# Declare what Cozystack requires from Kubernetes

- **Title:** `Declare what Cozystack requires from Kubernetes, and make Talos one of the ways to meet it instead of the default path`
- **Author(s):** `@myasnikovdaniil`

## Overview

Cozystack has not required Talos Linux since v1.0. That release added the `isp-full-generic` bundle and a `generic` installer variant for k3s, kubeadm and RKE2, [ansible-cozystack](https://github.com/cozystack/ansible-cozystack) installs the platform on Ubuntu and Debian hosts, and the [v1.0 announcement](https://cozystack.io/blog/2026/03/cozystack-1-0-release/) said so publicly. The other half was never done. Cozystack still does not say what it needs from the cluster underneath it, and Talos is still the default everywhere: the installer variant, the bundles, LINSTOR's `talos.enabled`, and the Talos images and PXE server the repository builds and publishes itself. Every other distribution runs through `-generic` copies of the bundles and networking variants.

Cozystack declares what it requires from Kubernetes: a range of versions and a list of cluster and node requirements, each traced to the component that needs it. Which distribution meets them is not its concern. Where a chart has to behave differently on different hosts, it takes a parameter named after the host requirement or component behaviour it controls, never after a distribution. The repository stops building Talos images; anyone who wants one gets it from Sidero's Image Factory, which runs the same imager on the same extensions. Talos stays in the documentation as the first ready-made way to build a cluster that meets the requirements, and other ways can be added next to it without touching the charts.

Which Talos versions work follows from the Kubernetes range and Talos's own support matrix, so Cozystack does not list them. The same goes for talm, boot-to-talos and any other tool: the versions they support are their own business.

## Scope and related proposals

- This proposal covers the management cluster only. Tenant Kubernetes (`packages/apps/kubernetes`, `packages/apps/kubernetes-nodes`, the Cluster API Talos bootstrap provider, the worker images) is unchanged; making tenant workers OS-neutral is the subject of [`kairos-tenant-worker-pools`](../kairos-tenant-worker-pools/).
- There is no value migration (see Upgrade), so nothing here depends on [`platform-migrations`](../platform-migrations/).
- The operator builds ExternalArtifact names as `<source>-<variant>-<component>` (`internal/operator/packagesource_reconciler.go`), and the `networking.acknowledgeVariantChange` guard compares variant names rather than what the variants install. Both stay as they are: removing the `-generic` names goes through the existing guard (see Upgrade). Changing them is a separate cleanup.
- talm, boot-to-talos and ansible-cozystack live in their own repositories. They implement the requirements for their OS; their own version support is out of scope.
- `packages/apps/tcp-balancer` has an undocumented `kubernetesAndTalos` section that forwards ports 6443 and 50000. It belongs to a tenant application and is left to a change of its own.
- Deferred: a preflight that checks the requirements on a live cluster before installation. The requirements are written so that such a check can be built on them later.

## Decisions

## Context

### What has been done

Running Cozystack on something other than Talos has been possible since v1.0:

- [47e69e58a](https://github.com/cozystack/cozystack/commit/47e69e58a) added the `isp-full-generic` bundle, [b7028aaa2](https://github.com/cozystack/cozystack/commit/b7028aaa2) the `-generic` networking variants and [7ca6e5ce9](https://github.com/cozystack/cozystack/commit/7ca6e5ce9) the `generic` installer variant, all in v1.0.0. `isp-slim-generic` came with [506dc7a4a](https://github.com/cozystack/cozystack/commit/506dc7a4a).
- [ansible-cozystack](https://github.com/cozystack/ansible-cozystack), first released as v1.1.0 in March 2026, prepares Ubuntu and Debian hosts and installs the platform on them.
- The [v1.0 announcement](https://cozystack.io/blog/2026/03/cozystack-1-0-release/) said: "While Talos Linux remains our recommended distribution, Cozystack now officially supports various Kubernetes distributions such as K3s, Kubeadm, and RKE."

That work put a second path next to the Talos one and left the Talos one as the default.

### What is left

On `main`, the management cluster still depends on Talos in these places:

- **Installer.** `cozystackOperator.variant` defaults to `talos` and points the operator and the `cozy-system-labeler` Job at KubePrism (`localhost:7445`). `generic` requires `cozystack.apiServerHost` and defaults the port to 6443. `hosted` leaves the Kubernetes Service address in place and skips host networking and bootstrap tolerations for the Job. The operator uses `hostNetwork: true` in all three cases.
- **Platform bundles.** `isp-full` and `isp-slim` assume Talos; `isp-full-generic` and `isp-slim-generic` are their copies for every other host. In `packages/core/platform/templates/bundles/system.yaml` the Talos branch passes Cilium `k8sServiceHost: localhost`, `k8sServicePort: 7445` and `cgroup.autoMount.enabled: false`. The generic branch passes `networking.apiServerHost`/`apiServerPort`, which already exist in the platform values, plus `values-apparmor.yaml`, and passes `talos.enabled: false` to LINSTOR. `packages/core/platform/sources/networking.yaml` carries three variants that select different values files for generic hosts (`cilium-generic`, `kubeovn-cilium-generic`, `cozyplane-generic`). The separately managed `cilium-kilo` variant also loads `values-talos.yaml` and has no generic counterpart.
- **LINSTOR.** `talos.enabled` in `packages/system/linstor` gates `satellites-talos.yaml`. That file deletes the `drbd-module-loader` and `drbd-shutdown-guard` init containers and the `run-systemd-system`, `run-drbd-shutdown-guard`, `systemd-bus-socket`, `lib-modules` and `usr-src` volumes, and moves the LVM backup and archive directories to `/var/etc/lvm`. `drbd.enabled: false` is refused unless `talos.enabled` is true, which [cozystack#4092](https://github.com/cozystack/cozystack/issues/4092) tracks.
- **Logs.** `packages/system/talos-log-collector` is an optional Vector DaemonSet that receives Talos `machine.logging` on the node loopback and forwards it to VictoriaLogs.
- **Talos images.** `packages/core/talos` runs the Sidero imager on generated profiles (`installer-base` plus nine official extensions: drbd, zfs, CPU microcode, GPU and NIC firmware). It publishes `ghcr.io/cozystack/cozystack/talos`, release assets (ISO, `metal` and `nocloud` raw disks, kernel, initramfs) and a matchbox image for `packages/extra/bootbox`, a PXE server. The build runs in the pull-request, nightly and release workflows, and `e2e-tag.yaml` and `promote-rc.yaml` require the nocloud disk in every release.
- **Node requirements** are written down three times, and the lists disagree. The talm `cozystack` preset loads openvswitch, drbd, drbd_transport_tcp, zfs, spl, vfio_pci and vfio_iommu_type1, sets neighbour-table, TCP keepalive and netdev sysctls, and runs `maxPods: 512`. The website's generic Kubernetes guide asks for br_netfilter, inotify, forwarding and swappiness sysctls, nfs-common, open-iscsi and multipath-tools, "kernel 5.x+" and `max-pods=220`. ansible-cozystack has a third list.
- **Kubernetes version.** Individual charts already set lower bounds. For example, `capi-providers-core` and `capi-providers-bootstrap` declare `kubeVersion: ">=1.33.0-0"`. Cozystack has no published range for the platform or record of how either bound was chosen.
- **Documentation.** The install guide starts with Talos. The generic guide is a separate page that calls Talos the recommended platform.

Everything else in the charts that mentions Talos is a comment explaining a value (the userspace OOM handler, the read-only `/etc`, the CNI plugins Talos ships). Those comments stay.

### The problem

- "What does my cluster need to run Cozystack?" has three answers, and none of them is complete. An adopter with an existing kubeadm or RKE2 cluster reconciles them by trial and error.
- Talos is a special case built into the charts, and `generic` means "everything else" with one fixed set of assumptions. The two cannot be mixed: `drbd.enabled: false` works only together with `talos.enabled: true`, so a substrate without DRBD has to be Talos ([cozystack#4092](https://github.com/cozystack/cozystack/issues/4092)).
- Talos versions are tied to Cozystack releases. When Sidero shipped a security fix for the 1.13 line while `main` built 1.14, there was no Cozystack artifact to point 1.13 users at. Our build adds nothing to what Image Factory makes from the same inputs, yet every Talos bump costs a regenerated profile, a privileged build on two architectures and several gigabytes of release assets.
- The supported Kubernetes range is not known, so neither is the set of Talos, k3s or RKE2 versions that can carry Cozystack.

## Goals

- The documentation has one requirements page for the management cluster: the Kubernetes version range, cluster settings and node requirements, every entry naming the component that needs it. The talm preset, ansible-cozystack and the per-distribution guides link to it instead of restating it.
- No chart installed on the management cluster branches on whether the host runs Talos. Each difference the charts need between Talos and other hosts is a parameter named after the requirement or behaviour it describes.
- There is one bundle per profile (`isp-full`, `isp-slim`) and one networking variant per CNI choice. The `-generic` names are removed.
- Each documented installation has a matching installer values file and a single manifest for the platform and all required component settings.
- An existing cluster has a documented upgrade path.
- Each Cozystack minor release has one supported Kubernetes version range, with a written record of how both bounds were determined.
- The repository builds and publishes no Talos artifacts. The documentation explains how to get any Talos version with the extensions Cozystack needs from Image Factory.
- Talos remains a documented and complete path to a cluster that meets the requirements.

### Non-goals

- Dropping Talos support.
- Mixing Talos and non-Talos nodes in the same management cluster. Each component gets one set of host settings for the cluster.
- Tenant Kubernetes and its worker OS.
- Listing supported versions of Talos or of any other OS.
- Changes to talm, boot-to-talos or ansible-cozystack beyond pointing them at the requirements page.
- Running e2e on a second distribution. It can follow; nothing here depends on it.
- A runtime preflight check.
- Providing PXE infrastructure or hosting boot assets for air-gapped networks.
- Changing the contents of the `isp-hosted` and `isp-hosted-slim` platform bundles or auditing other distribution-specific assumptions outside the installer and the Talos-specific chart branches.

## Design

### 1. The requirements

Maintainers edit the requirements in one place, a file in the Cozystack repository. For each Cozystack minor release, the website automatically publishes the contents of that file in the corresponding version of the documentation, just as it does for application READMEs.

A single list of kernel modules for the whole cluster would make `isp-slim` depend on Open vSwitch even though it runs without Kube-OVN. The requirements page therefore starts with what every installation needs. The rest of the page names the component that needs each setting and the nodes where it applies. The distribution guides link to this page and show how to meet the requirements.

1. **Kubernetes.** The Kubernetes version falls within the supported range (§4) and the cluster domain matches `networking.clusterDomain`. Where Cozystack installs the CNI, kube-proxy replacement, ingress controller or storage provisioner, the distribution leaves that part out. The `isp-hosted` and `isp-hosted-slim` bundles assume a working CNI. On `isp-full`, the pod and service CIDRs match `networking.podCIDR` and `networking.serviceCIDR`. The `kubeovn-cilium` variant reserves the last `/21` of the IPv4 pod network for Cilium, so `networking.podCIDR` must have a prefix length of 20 or less. This restriction does not apply to cozyplane or to `isp-slim`, where Kubernetes allocates pod CIDRs to nodes.
2. **API server endpoint.** When Cozystack installs the CNI, host-network pods need a way to reach the API server before the CNI starts. A node-local proxy such as KubePrism, a load balancer or a virtual IP can provide that address (§2). The operator needs permission to use the host network in `cozy-system`. The Helm hook needs the same permission in `kube-system` unless the administrator prepares the namespace separately (§2).
3. **Scheduling during installation.** At least one node must be available to schedule the operator and, when enabled, the labeler Job. Where Cozystack installs the CNI, this must hold before the pod network is ready. The Talos setup allows scheduling on control plane nodes. Hosted and self-managed clusters can use a worker or a control plane node that accepts these pods. Neither pod tolerates `node-role.kubernetes.io/control-plane:NoSchedule`.
4. **Kernel.** The minimum kernel version on a node is the highest minimum among the components that run there. Phase 1 establishes those versions and records the sources for each. Nodes running Cilium also need cgroup v2 mounted at `/sys/fs/cgroup` (§2).
5. **Node.** Kube-OVN needs `openvswitch`, replication with LINSTOR or Blockstor needs `drbd` and `drbd_transport_tcp`, ZFS pools need `zfs` and `spl`, and device passthrough needs `vfio_pci` and `vfio_iommu_type1`. Blockstor requires DRBD even when `drbd.enabled: false` disables it in Piraeus. In that case the host must load the module before `blockstor-satellite` starts. Sysctls, host packages and services are listed by consumer too. The generic guide lists `br_netfilter`, open-iscsi and multipath-tools. They stay on the page only if the Phase 1 audit finds which component needs them.
6. **OIDC.** Where `authentication.oidc.enabled` is true, the management cluster's API server must trust the issuer used by Cozystack. Both examples in §2 assume the API server is already configured for `https://keycloak.example.org/realms/cozy`, derived from `publishing.host: example.org` and the default realm. The installation guide can link to the OIDC setup instructions for each distribution.

### 2. Parameters instead of variants

The installer needs API access before the platform Package exists. The platform later supplies the endpoint to the selected CNI. The remaining host settings belong to the components that use them. LINSTOR needs three new values. Cilium already accepts pod annotations.

#### New component values

Today the platform chart creates the `cozystack.networking` and `cozystack.linstor` Packages. An administrator who wants to change a component value directly has to edit a Package managed by Helm or take over the whole Package. For example, [our container e2e setup](https://github.com/cozystack/cozystack/blob/6e216ed224762000a1ac0159968d979034bdcd54/hack/e2e-platform-packages.sh#L137-L150) excludes LINSTOR from the bundle and supplies its own Package just to set `drbd.enabled: false`.

With [PackageValues](https://github.com/cozystack/community/pull/187), the platform chart keeps ownership of both Packages. The operator merges the administrator's settings into each component's values when it builds the HelmRelease. The loader and guard live alongside `drbd.enabled` in the LINSTOR chart. Neither chart needs a new platform key.

| Component | New key under `values` | Behaviour |
| --- | --- | --- |
| `linstor` | `drbd.moduleLoader` | `true` runs `drbd-module-loader`. With `false` the host loads the module. |
| `linstor` | `drbd.shutdownGuard` | `true` runs `drbd-shutdown-guard` with access to the host's systemd sockets. |
| `linstor` | `lvmDir` | The satellite uses the `backup` and `archive` subdirectories of this path, independently of DRBD. |

LINSTOR requires `lvmDir` for the satellite and both flags when DRBD is enabled. A missing required value fails the render with an error naming the key. An explicit `false` is a valid setting.

#### Existing values

| Chart | Current key | What changes |
| --- | --- | --- |
| Installer | `cozystack.apiServerHost`, `cozystack.apiServerPort` | An explicit host overrides the Kubernetes Service address. The port defaults to 6443 for an explicit host. |
| Platform | `networking.apiServerHost`, `networking.apiServerPort` | `isp-full` and `isp-slim` use these keys instead of assuming KubePrism. The fallback to `publishing.apiServerEndpoint` stays. |
| Cilium | `cilium.podAnnotations` | Hosts that need the AppArmor exceptions supply them through PackageValues. Other hosts omit them. |
| LINSTOR | `drbd.enabled` | `false` disables DRBD in the Piraeus satellite on any host. Blockstor still needs DRBD. The default stays `true`. |
| LINSTOR | `talos.gracefulShutdown.enabled` | Renamed to `gracefulShutdown.enabled`. The default stays `false`. |
| LINSTOR | `talos.enabled` | Removed. The three new storage values control the parts of the satellite configuration that used to change together. |

#### Removed variants

| Where | Removed | Replacement |
| --- | --- | --- |
| Installer `cozystackOperator.variant` | The key and all three values (`talos`, `generic`, `hosted`) | Only the API endpoint can be overridden. The platform Package still selects the bundle, including `isp-hosted` and `isp-hosted-slim`. |
| Platform Package `spec.variant` | `isp-full-generic` | `isp-full` |
| Platform Package `spec.variant` | `isp-slim-generic` | `isp-slim` |
| Networking Package `spec.variant` | `cilium-generic` | `cilium` |
| Networking Package `spec.variant` | `kubeovn-cilium-generic` | `kubeovn-cilium` |
| Networking Package `spec.variant` | `cozyplane-generic` | `cozyplane` |

The administrator selects the platform variant. The bundle selects the networking variant. The order of the switch on an existing cluster matters (see [Upgrade and rollback compatibility](#upgrade-and-rollback-compatibility)).

#### Installer networking

Helm creates `cozy-system` with `--create-namespace` before the operator runs. The [labeler Job](https://github.com/cozystack/cozystack/blob/main/packages/core/installer/templates/cozy-system-labels.yaml) runs in `kube-system` before installation and upgrade so it can label `cozy-system` before Pod Security Admission checks the operator pod.

The operator keeps its current host network and tolerations. The labeler uses the same settings on every cluster, including clusters that already have a CNI. Both pods can therefore start before the pod network is available. The installer no longer needs a variant or a flag for CNI availability.

When `cozystack.apiServerHost` is set, both pods use that host and `cozystack.apiServerPort` for `KUBERNETES_SERVICE_HOST` and `KUBERNETES_SERVICE_PORT`. Otherwise the installer leaves both environment variables to Kubernetes. This works only if the Kubernetes Service is already reachable from the host network. A working CNI alone does not guarantee that reachability.

#### Clusters that restrict access to kube-system

Some clusters allow the operator to use the host network in `cozy-system` but prohibit the labeler in `kube-system`. An administrator can create `cozy-system` before installing the chart, or apply the same three labels to an existing namespace.

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: cozy-system
  labels:
    cozystack.io/system: "true"
    platform.cozystack.io/no-delete: "true"
    pod-security.kubernetes.io/enforce: privileged
```

With those labels in place, the administrator can pass `--no-hooks` to [Helm install](https://helm.sh/docs/helm/helm_install/) and every subsequent [Helm upgrade](https://helm.sh/docs/helm/helm_upgrade/) of the installer release. The flag skips all hooks for that release. Today the labeler and its service account and RBAC resources are the only ones. On this path the administrator maintains the labels across upgrades. The operator still requires host networking in `cozy-system`.

#### Installing from release manifests

The release currently ships `cozystack-operator-talos.yaml`, `cozystack-operator-generic.yaml` and `cozystack-operator-hosted.yaml`. When the installer variants go away, `make manifests` and `hack/upload-assets.sh` switch to a single `cozystack-operator.yaml`. The separate `cozystack-crds.yaml` stays. The operator manifest already includes the labelled namespace, so this path needs no Helm hook.

The new manifest uses the Kubernetes Service by default. Where the Service is unreachable during installation, the administrator sets `KUBERNETES_SERVICE_HOST` and `KUBERNETES_SERVICE_PORT` in the operator container's `env` before applying the manifest, preserving any other entries. For example, a local Kustomize patch for KubePrism would look like this.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: cozystack-operator
  namespace: cozy-system
spec:
  template:
    spec:
      containers:
        - name: cozystack-operator
          env:
            - name: KUBERNETES_SERVICE_HOST
              value: localhost
            - name: KUBERNETES_SERVICE_PORT
              value: "7445"
```

#### First installation

Removing the Talos preset would leave administrators assembling settings from several charts. Each Helm installation guide therefore provides two files for the selected setup. The first supplies the installer values, including an API endpoint where the Kubernetes Service is unavailable. The second is one multi-document manifest containing all required PackageValues followed by the platform Package.

Both examples below use `isp-full` with Kube-OVN, Cilium and LINSTOR. They describe the proposed installation flow. The addresses and domain names are examples. The cluster domain and network ranges must match the prepared cluster.

**Talos with KubePrism.** [Installer values](examples/talos/installer.yaml) and [platform manifest](examples/talos/platform.yaml) use `localhost:7445`. The Talos extension loads DRBD, the satellite uses `/var/etc/lvm` and there is no systemd shutdown guard. Cilium needs no override, so the manifest contains only the LINSTOR settings and the platform Package.

**Ubuntu with kubeadm.** [Installer values](examples/kubeadm/installer.yaml) and [platform manifest](examples/kubeadm/platform.yaml) use the control plane address `192.0.2.20:6443`, reachable from every node before the CNI starts. Here the satellite loads DRBD, uses the systemd guard and stores LVM backups under `/etc/lvm`. This example assumes a containerd profile that blocks `nsenter`, so the manifest also includes Cilium annotations.

In either case the administrator passes `-f installer.yaml` to the usual Helm install command. Once the operator has established the Package and PackageValues CRDs, one command submits the rest of the configuration from the same directory.

```sh
kubectl apply -f platform.yaml
```

Placing the platform Package last lets the operator read the overrides before creating the first component HelmReleases. The apply is not atomic. If an earlier document fails, the platform Package may still be created. The first-install guarantee in [PackageValues](https://github.com/cozystack/community/pull/187) applies to overrides already stored by the API server.

#### Control plane labels and cluster networks

Today the generic bundle assumes the control plane label has the value `"true"`. The [Kube-OVN chart](https://github.com/cozystack/cozystack/blob/main/packages/system/kubeovn/charts/kube-ovn/templates/_helpers.tpl) already supports a bare `node-role.kubernetes.io/control-plane` key for discovery and scheduling. That default matches both empty and `"true"` values. The [cozystack-api Deployment](https://github.com/cozystack/cozystack/blob/main/packages/system/cozystack-api/templates/deployment.yaml) already prefers nodes with that key using `Exists` and ignores the bundle's `cozystackAPI.nodeSelector`. Both generic overrides can go away.

The generic bundle also lets the `cozy-system/cozystack` ConfigMap override cluster network settings. With a single bundle, the platform Package supplies `networking.podCIDR`, `podGateway`, `serviceCIDR` and `joinCIDR` on every distribution, with chart defaults for omitted fields. The bundle no longer consults the ConfigMap for those four values. An upgrade must preserve the ranges already in use.

#### Cilium and the API server endpoint

The bundle passes the endpoint to Cilium, cozyplane and cozyplane-kpr, so their `values-talos.yaml` files go away. An explicit `networking.apiServerHost` uses `networking.apiServerPort` or port 6443. Otherwise the host and port come from `publishing.apiServerEndpoint`, with 6443 as the fallback port. An explicit `networking.apiServerPort` takes precedence in either case. The bundle stops reading `api-server-endpoint` from the `cozy-system/cozystack` ConfigMap.

The bundle does not create `cilium-kilo`. Administrators who manage that networking Package themselves supply `cilium.k8sServiceHost` and `cilium.k8sServicePort` under `spec.components.cilium.values` before upgrading. Existing KubePrism installations use `localhost` and `7445`.

Today Cilium on Talos uses the host's cgroup v2 mount (`cgroup.autoMount.enabled: false`, `cgroup.hostRoot: /sys/fs/cgroup`). The generic bundle lets the `mount-cgroup` init container mount a second copy at `/run/cilium/cgroupv2`. The Cozystack Cilium chart moves both cgroup settings into its common `values.yaml` so every variant, including `cilium-kilo`, uses the host mount required by §1. The `mount-cgroup` init container and its own AppArmor annotation then go away.

The other three annotations in `values-apparmor.yaml` apply to `cilium-agent`, `clean-cilium-state` and `apply-sysctl-overwrites`. These containers still use `nsenter`, which the default containerd profile can block. The installation manifest for affected hosts supplies those three annotations directly under `spec.components.cilium.values.cilium.podAnnotations` in `cozystack.networking` PackageValues. This replaces the variant's `values-apparmor.yaml` file and leaves the vendored chart and the host's AppArmor configuration unchanged.

#### Satellite configuration with LINSTOR and Blockstor

Piraeus creates `linstor-satellite` DaemonSets even with `backend: blockstor`. The three new storage values configure those satellites in both cases.

A host can load DRBD itself and still use the satellite's systemd shutdown guard. Today `talos.enabled` turns off both the loader and the guard. With separate flags that host can set `moduleLoader: false` and `shutdownGuard: true`.

The LINSTOR chart checks `drbd.enabled` after applying component overrides. Missing flags stay unset until that check.

- With `drbd.enabled: true`, LINSTOR requires both flags. Disabling the loader removes `drbd-module-loader`, `lib-modules` and `usr-src`. Disabling the guard removes `drbd-shutdown-guard`, `run-systemd-system`, `run-drbd-shutdown-guard` and `systemd-bus-socket`.
- With `drbd.enabled: false`, neither flag has any effect. The Piraeus satellite patch removes both init containers, their volumes and `drbd-logger` from the generated DaemonSet. The satellite has no DRBD pre-stop hook. A host without DRBD can then run the satellite even if it uses systemd ([cozystack#4092](https://github.com/cozystack/cozystack/issues/4092)).

With `backend: blockstor`, a second DaemonSet, `blockstor-satellite`, manages the DRBD resources. It expects the kernel module to be loaded already. On Talos the DRBD extension provides it. On generic Linux the node can rely on `drbd-module-loader` in the Piraeus pod, but Kubernetes gives no guarantee that this init container runs before the Blockstor pod starts. Setting `drbd.enabled: false` removes that loader and leaves Blockstor dependent on the host for DRBD.

The Piraeus shutdown guard and the satellite's `gracefulShutdown` pre-stop hook are separate mechanisms. The hook remains unavailable with Blockstor because stopping a Piraeus pod could take down resources owned by `blockstor-satellite`.

### 3. Talos-only components

- **Log collector.** `talos-log-collector` stays unchanged. Its removal can be considered separately if a collector that also supports other hosts becomes available.
- **bootbox.** Our Matchbox image bundles the kernel and initramfs from our Talos build. Image Factory already serves both files and an iPXE script for the selected schematic, Talos version and machine architecture. We can retire bootbox along with the build. The Talos guide will cover two ways to keep booting machines over the network:
  - An existing PXE setup can point iPXE at the [Image Factory boot script](https://docs.siderolabs.com/talos/v1.12/platform-specific-installations/bare-metal-platforms/pxe) in place of bootbox's `/boot.ipxe`.
  - Administrators who need different boot profiles for different machines can run [upstream Matchbox](https://matchbox.psdn.io/matchbox/). Each profile can reference the Image Factory URLs for the kernel and initramfs in its `kernel` and `initrd` fields. The booting machine needs access to those URLs.
- **`packages/system/gpu-operator/examples/values-native-talos.yaml`** and its companion examples move to the Talos guide on the website.

### 4. The Kubernetes version range

One supported Kubernetes range applies to all patch releases of a Cozystack minor and to all standard bundles. For example, `isp-full` includes the Cluster API providers through IaaS. Their Kubernetes requirement counts towards the lower bound even though `isp-slim` runs without them. Disabling packages does not extend the supported range. Optional features can have tighter requirements of their own.

If a cluster meets the documented requirements for the enabled components and fails because of its Kubernetes version within that range, we treat it as a Cozystack bug.

When preparing a new Cozystack minor, maintainers start with the previous minor's range and review what changed in the platform and its dependencies. A chart may have raised its `kubeVersion` constraint, or a controller may now depend on an API or feature unavailable on the oldest supported Kubernetes minor. At the upper end, a newer Kubernetes release may have removed an API a component still uses. Upstream support statements help with both decisions. A gap in an upstream test matrix alone does not establish an incompatibility.

The upper bound is the newest Kubernetes minor covered by that review for which maintainers found no incompatibility across the supported range. Administrators who want a version covered by the review can stay within the published range. They can also try a newer minor when there is no known incompatibility, at their own risk. The review does not imply that every version in the range ran through e2e.

The requirements page records the range and the reasons for both bounds. For the first such review, the charts and the versions of the components shipped in the standard bundles provide the starting point.

Existing tools can help with parts of the review. For example, `yq` can list chart constraints, and `helm template --kube-version` with Kubeconform can check rendered manifests against schemas for a particular Kubernetes version. Those checks miss API calls made by controllers at runtime. The review is part of release preparation and adds no CI jobs or e2e runs. If some steps prove worth automating, the scripts could live in `release-tools`.

The installer chart sets only the lower bound in `kubeVersion`, so Helm refuses to install on older clusters. Above the upper bound, the installer warns that Cozystack does not support that Kubernetes version and continues the installation.

### 5. Talos images

The [Talos Image Factory guide](https://cozystack.io/docs/v1.8/install/talos/image-factory/) already includes a schematic with the nine extensions our build uses. Image Factory selects the extension builds for the requested Talos version. The same schematic works across Talos releases, so users can get a patch for an older Talos line without waiting for a Cozystack release.

Once the guide has been available for at least one release, Cozystack stops building and publishing Talos images. Before that happens, the release maintainers check scripts, workflows and installation instructions for dependencies on Talos assets from Cozystack GitHub releases, GHCR and local builds. Consumers that need an image switch to Image Factory. Checks that only verify publication of a Cozystack asset go away.

For example, the local QEMU path (`make prepare-env`) currently copies `_out/assets/nocloud-amd64.raw.xz` into the test environment. After the switch, the preparation step will download the NoCloud disk from Image Factory for the selected Talos version and management cluster schematic before `packages/core/testing/Makefile` copies it. The container tests need no disk. The Proxmox template script already uses Image Factory with its own schematic.

The current [Multus check](https://github.com/cozystack/cozystack/blob/main/hack/cni-plugins-staging-contract.bats) compares the CNI plugin version marker with the Talos build profile. Once that profile goes away, the check loses its reference. Multus keeps its existing behaviour of installing the bundled plugins into `/opt/cni/bin` on each pod recreation, replacing files with matching names. Installations where the host manages those binaries can set the existing platform value `networking.stageCniPlugins: false`. In that case the host must provide the plugins required by its networks.

Removed along with the build:

- `packages/core/talos`;
- in `pull-requests.yaml`, the `build-talos` job, together with `hack/build-talos-needed.sh` and its tests;
- the `build-disk` job in `nightly.yaml`;
- the Talos image and Matchbox build steps in `tags.yaml` and the Talos calls in the root `build` and `build-parallel` targets;
- the `assets-talos` target and its dependency in `assets`. The workflow keeps `make assets` for the `cozypkg` binaries, their checksums and the OpenAPI document;
- the Talos disks, ISO, kernel and initramfs entries in the release upload and signing list in `hack/upload-assets.sh`;
- the nocloud checks in `e2e-tag.yaml` and `promote-rc.yaml`;
- the dependency on the deleted Talos profile in the Multus test and the corresponding version marker;
- the Talos exception in `hack/overlay-main-images.sh`.

### 6. Documentation

The install section is rebuilt around the requirements:

1. **Requirements:** the page from §1.
2. **Prepare a cluster.** "I already have one", with a checklist per distribution (k3s, kubeadm, RKE2) and the values from §2 each needs. "Build one on Talos", with Image Factory, talm, boot-to-talos, ISO and PXE. Later Kairos or anything else, next to them.
3. **Install Cozystack:** one page for every path, which takes the values from step 2.

Provider pages (Hetzner, Oracle Cloud, servers.com) become examples of step 2. Talos-only how-tos such as KubeSpan move under the Talos guide.

## User-facing changes

- Administrators supply host settings through `PackageValues` for the components they install (§2). The installer key `cozystackOperator.variant`, the `-generic` bundles and networking variants, and LINSTOR's `talos.*` values are removed.
- `ghcr.io/cozystack/cozystack/talos` and `cozystack-nocloud` get no new tags; existing tags stay. Releases no longer carry ISO, disk, kernel or initramfs assets. The documentation points at Image Factory instead.
- bootbox leaves the catalogue.
- The install documentation is reorganised as described in §6.
- The upgrade drops the installer variant. Clusters where Cozystack manages the CNI also need the platform settings in §2. For `-generic` installations the order matters because the old release still treats `isp-full` and `isp-slim` as Talos bundles.

## Upgrade and rollback compatibility

There is no value migration. Platform migrations run as a pre-upgrade hook of the platform chart, and Helm renders the release before it runs hooks, so values a migration writes into the Package reach the platform only at the next reconcile. The upgrade that ships this change would already have rendered the bundles without them.

On generic clusters, switching variants too early would point Cilium at `localhost:7445` even on hosts without KubePrism. This can happen if GitOps applies the new `spec.variant` and the acknowledgement while the old chart still treats `isp-full` and `isp-slim` as Talos bundles. The release that introduces the new parameters also removes the `-generic` names, so the order of the two changes matters.

Installations that consume the operator YAML from a release switch to `cozystack-operator.yaml` and preserve their API endpoint as described in §2. The old release manifests remain available for rollback.

Clusters already on `isp-full` or `isp-slim` keep their variant. They can supply the platform API endpoint before the installer upgrade.

Before switching a generic bundle, the administrator compares the platform values with the effective network settings. Nonempty `ipv4-pod-cidr`, `ipv4-pod-gateway`, `ipv4-svc-cidr` and `ipv4-join-cidr` entries in the `cozy-system/cozystack` ConfigMap take precedence today. The corresponding platform fields in §2 must carry those values into the new bundle.

The same ConfigMap can supply `api-server-endpoint` when `networking.apiServerHost` is unset. If dropping that entry would change the address used by the CNI, the administrator copies the effective host and port into `networking.apiServerHost` and `networking.apiServerPort` before switching. The public endpoint used by tenant kubeconfigs stays unchanged.

On a generic cluster the administrator upgrades the installer first, with the new endpoint settings. The Package keeps its old `spec.variant` until the target platform ExternalArtifact comes from the new release. The new operator can report `VariantNotFound` in the meantime. The artifact name and its Ready condition alone cannot tell us when to switch, since the old release already provides an artifact under the same name.

The administrator then changes `spec.variant` to `isp-full` or `isp-slim` in the same Package edit that supplies the platform values and sets `networking.acknowledgeVariantChange` to `kubeovn-cilium`, `cilium` or `cozyplane`. The acknowledgement can come out once the switch completes.

On both paths the operator needs the new PackageValues before the first render of the new component charts. If the upgrade itself introduces the CRD, the interval between CRD installation and component reconciliation is too short to rely on manual timing. Rollback also needs to restore the previous PackageValues or remove the entries added for this upgrade.

One question remains for both upgrade and rollback. The platform chart updates the networking PackageSource and Package separately. Can a networking or storage HelmRelease pick up the new chart with the old values, or the other way around? If so, one option is to suspend the affected HelmReleases until their chart references, artifact revisions and values agree. The upgrade guide depends on verifying both directions on a stand.

- Both full bundles already emit `cozystack.backupstrategy-controller` through `cozystack.platform.package.full`. No extra opt-in is needed.
- Components whose rendered values change roll out on upgrade; the release notes list them.
- An installer upgrade that still supplies `cozystackOperator.variant` fails at render time and points to the upgrade guide. Former `talos` installations using KubePrism supply `localhost` and port `7445`. Former `generic` installations keep their endpoint. Former `hosted` installations can keep using the Kubernetes Service and retain their platform bundle. If the new host-networked labeler cannot run in `kube-system`, the administrator checks the namespace labels and uses `--no-hooks` from that upgrade onward.
- Talos clusters move to Image Factory at their next Talos upgrade by changing the installer image. The extensions are the same; `talosctl get extensions` additionally lists a `schematic` entry.
- Rollback uses the installer values and Package spec saved before the upgrade. On generic clusters the old chart would again assume Talos if it saw the unsuffixed variant. Once the live network variant has changed, restoring the saved spec alone also fails the guard. The reverse switch needs a temporary acknowledgement naming the old `-generic` network variant.
- The bootbox removal follows `docs/deprecating-applications.md`, so existing instances are not left without an artifact.

## Security

The API server endpoint and host settings are administrator inputs. Only trusted administrators and their deployment identities should have write access to `PackageValues`. Anyone who can override the networking Package can change how Cilium runs on the host.

Talos images are built by Image Factory instead of our CI. Both run the Sidero imager on Sidero's official extension images, so the content is trusted for the same reasons as before; only the party that runs the build changes. Anyone who needs to run it themselves can host Image Factory, which is open source, or run the imager.

## Failure and edge cases

- If the Kubernetes Service is unreachable and the installer has no explicit API host, Helm can still render the chart. The labeler cannot reach the API and the hook fails or times out. With hooks disabled the operator encounters the same connectivity problem.
- When the DRBD module loader is disabled, the host loads DRBD for any satellite that needs it. With `backend: blockstor`, the same requirement applies when `drbd.enabled: false` disables the Piraeus loader regardless of the `moduleLoader` setting. Without the module, `blockstor-satellite` cannot manage DRBD resources. The guide shows how to verify that the module is loaded.
- If the Cilium annotations are missing on a host where containerd applies the AppArmor profile, Cilium's init containers crash on a ptrace denial, as they do today when a Talos bundle is installed on Ubuntu. The requirements page names the symptom.
- An administrator overrode Cilium's `k8sServiceHost` in component values: the override still wins.
- Kubernetes older than the lower bound: Helm refuses the installer chart.
- On Kubernetes versions above the supported range, the installer warns the administrator and continues the installation.
- A required parameter is missing on upgrade: the render fails and names it; that chart applies no changes. Other HelmReleases reconcile independently.
- `spec.variant` switched from a `-generic` name without `networking.acknowledgeVariantChange`: the existing guard refuses the render and says what to set.

## Testing

- Installer rendering covers an explicit endpoint, the default port and the Kubernetes Service path. The endpoint changes only the API environment variables. The Job and operator retain host networking and the same tolerations in every case. With `--no-hooks`, the installer renders the operator and its RBAC without any labeler resources.
- helm-unittest for each chart that takes the new values (installer, platform bundles, Cilium, cozyplane, cozyplane-kpr, LINSTOR), covering both the Talos and the generic values, and a failing render without each required parameter.
- Bundle tests cover control plane labels with both empty and `"true"` values. A generic upgrade with different ConfigMap and chart values must preserve the effective CIDRs, pod gateway and CNI endpoint. The Ubuntu example renders three AppArmor annotations on the Cilium agent pod, with none for `mount-cgroup`. The Talos example renders no AppArmor exceptions.
- LINSTOR tests cover all four combinations of loader and guard with DRBD enabled. With `drbd.enabled: false` on a systemd host without DRBD, the Piraeus satellite should reach Ready both with the flags omitted and with both set to `true`. The check covers the resulting DaemonSet after all patches, including the LVM paths.
- A Blockstor test covers a generic Linux node where Piraeus loads DRBD after a reboot. The test checks that Blockstor brings the DRBD resources back up even if its pod starts before the Piraeus loader finishes.
- When `PackageValues` precedes its Package, the first HelmRelease must contain explicit `false` values unchanged. An installation without Cilium or LINSTOR needs no settings for the absent component.
- Upgrade and rollback tests on existing Talos and generic clusters give the controllers time to reconcile between steps, including a run where the new artifact is delayed. The API endpoint, CNI connectivity and satellite readiness are checked at each step. The generic cluster also covers the cgroup root change (§2). Before release, both paths are repeated using only the upgrade guide.
- e2e keeps its Talos container substrate, with the Talos values now set explicitly instead of inherited from a default.
- Before removing the variants, one Talos and one kubeadm installation follow the guides using only the two supplied files for each setup. Neither installation should require a separate command per component.

## Rollout

0. **Completed.** The Cozystack v1.8 documentation covers both new installations and upgrades of existing Talos clusters using Image Factory (§5).
1. **Requirements.** The requirements page, per-component kernel requirements, and the Kubernetes range with the audit behind it. The first version is written from the three lists that exist today (the talm preset, the generic Kubernetes guide, ansible-cozystack): each entry is attributed to the component that needs it or dropped. Then those three are changed to follow the page and link to it.
2. **Parameters.** The component settings in §2, the upgrade guide and the removal of the `-generic` names and the entire `cozystackOperator.variant` key ship together. Removing the variants requires operator and installer support for `PackageValues` and ready-to-use configuration files for every documented installation path (§2).
3. **Removal.** The Talos build and its CI, bootbox and the documentation restructure. By then Talos users have had the Phase 0 page for at least one release.

Phases 0 and 1 do not depend on the rest.

## Alternatives considered

**Expose component settings in the platform chart.** This would work with the existing operator, but the platform would need to forward each new setting. The DRBD settings would be split between `storage.drbd` in the platform and `drbd.enabled` in LINSTOR. With PackageValues the installation guide can supply them together in the same manifest as the platform Package.

**Keep our Talos build and publish one per supported Talos minor.** This would solve the "fix only on 1.13" case. The price is a multiplied build, more CI time and more release assets, all to produce what Image Factory already serves from the same imager and extensions.

**Keep `talos` and `generic` as they are.** A new distribution would most likely fit `generic`, so this costs nothing when one is added. It does keep Talos as a special case in every chart that branches on it, and it keeps the host properties tied into two fixed sets that cannot be mixed, as [cozystack#4092](https://github.com/cozystack/cozystack/issues/4092) shows. The component values in §2 let administrators choose these settings independently.

**Keep distribution presets in PackageSources.** Selecting values files by variant would preserve existing installations and avoid the upgrade ordering problem. It would also keep a separate variant for each supported combination of distribution and networking stack. The files in §2 let administrators apply the settings together on a fresh install and adapt them to their hosts. Existing clusters still need the upgrade procedure above.

**Migrate the values with a platform migration.** Migrations run as a pre-upgrade hook of the platform chart, after Helm has rendered the release, so the values would reach the platform only at the next reconcile. The upgrade itself would render without them, falling back to defaults meant for another host or failing before the migration runs.

**Keep the `-generic` names as aliases.** Permanent aliases keep duplicate entries in the operator and networking PackageSource. Temporary aliases give administrators a release where both names work, but they still have to update the same Package. Anyone skipping that release needs a direct upgrade procedure or a mandatory intermediate upgrade.

**Detect the host OS and configure automatically.** Reading `node.status.nodeInfo.osImage` would put the distribution's name back into the charts and would guess wrong on derivatives. It is also not available at render time without a `lookup` against a cluster that may have no nodes yet. Explicit values can be tested.

**Determine the Kubernetes range with an e2e matrix.** Running the suite on several Kubernetes versions and distributions would multiply the cost of e2e and still cover only the configurations exercised by the suite. The existing e2e job stays as it is.

**Tell users to use Image Factory without publishing a schematic.** Every adopter would reconstruct the extension list alone. Publishing the schematic and its ID costs nothing.
