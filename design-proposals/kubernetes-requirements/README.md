# Declare what Cozystack requires from Kubernetes

- **Title:** `Declare what Cozystack requires from Kubernetes, and make Talos one of the ways to meet it instead of the default path`
- **Author(s):** `@myasnikovdaniil`

## Overview

Cozystack has not required Talos Linux since v1.0. That release added the `isp-full-generic` bundle and a `generic` installer variant for k3s, kubeadm and RKE2, [ansible-cozystack](https://github.com/cozystack/ansible-cozystack) installs the platform on Ubuntu and Debian hosts, and the [v1.0 announcement](https://cozystack.io/blog/2026/03/cozystack-1-0-release/) said so publicly. The other half was never done. Cozystack still does not say what it needs from the cluster underneath it, and Talos is still the default everywhere: the installer variant, the bundles, LINSTOR's `talos.enabled`, a log collector that exists only for Talos, and the Talos images and PXE server the repository builds and publishes itself. Every other distribution runs through `-generic` copies of the bundles and networking variants.

I propose finishing the move. Cozystack declares what it requires from Kubernetes: a range of versions and a list of cluster and node requirements, each traced to the component that needs it. Which distribution meets them is not its concern. Where a chart has to behave differently on different hosts, it takes a parameter named after the property of the host it depends on, never after a distribution. The repository stops building Talos images; anyone who wants one gets it from Sidero's Image Factory, which runs the same imager on the same extensions. Talos stays in the documentation as the first ready-made way to build a cluster that meets the requirements, and other ways can be added next to it without touching the charts.

Which Talos versions work follows from the Kubernetes range and Talos's own support matrix, so Cozystack does not list them. The same goes for talm, boot-to-talos and any other tool: the versions they support are their own business.

## Scope and related proposals

- This proposal covers the management cluster only. Tenant Kubernetes (`packages/apps/kubernetes`, `packages/apps/kubernetes-nodes`, the Cluster API Talos bootstrap provider, the worker images) is unchanged; making tenant workers OS-neutral is the subject of [`kairos-tenant-worker-pools`](../kairos-tenant-worker-pools/).
- The move from variants to host parameters (Design §2) needs a blocking migration that writes values. If [`platform-migrations`](../platform-migrations/) has landed by then, it uses that engine; otherwise the current numbered migrations.
- Removing the `-generic` names depends on a separate fix in cozystack, filed as its own issue. Today the operator builds ExternalArtifact names as `<source>-<variant>-<component>` (`internal/operator/package_reconciler.go`), so renaming a variant points every HelmRelease of that package at a new chartRef. The `networking.acknowledgeVariantChange` guard compares variant names rather than what the variants install, so a rename that changes nothing reads as a CNI switch. The fix drops the variant from artifact names and makes the guard compare installed components. Until it lands, the `-generic` names stay as deprecated aliases.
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

- **Installer.** `packages/core/installer/values.yaml` sets `cozystackOperator.variant: talos`. The `talos` and `generic` variants differ in one thing: where the operator and the namespace labeler reach the API server before any CNI runs. `talos` hardcodes KubePrism at `localhost:7445`; `generic` requires `cozystack.apiServerHost` and `apiServerPort`. `hosted` means the cluster already has a CNI and says nothing about the OS.
- **Platform bundles.** `isp-full` and `isp-slim` assume Talos; `isp-full-generic` and `isp-slim-generic` are their copies for every other host. In `packages/core/platform/templates/bundles/system.yaml` the Talos branch passes Cilium `k8sServiceHost: localhost`, `k8sServicePort: 7445` and `cgroup.autoMount.enabled: false`. The generic branch passes `networking.apiServerHost`/`apiServerPort`, which already exist in the platform values, plus `values-apparmor.yaml`, and passes `talos.enabled: false` to LINSTOR. `packages/core/platform/sources/networking.yaml` carries a `-generic` twin of every networking variant (`cilium-generic`, `kubeovn-cilium-generic`, `cozyplane-generic`) that differs only in the values files it loads.
- **LINSTOR.** `talos.enabled` in `packages/system/linstor` gates `satellites-talos.yaml`. That file deletes the `drbd-module-loader` and `drbd-shutdown-guard` init containers and the `run-systemd-system`, `systemd-bus-socket`, `lib-modules` and `usr-src` volumes, and moves the LVM backup and archive directories to `/var/etc/lvm`. `drbd.enabled: false` is refused unless `talos.enabled` is true, which [cozystack#4092](https://github.com/cozystack/cozystack/issues/4092) tracks.
- **Logs.** `packages/system/talos-log-collector` is a Vector DaemonSet that receives Talos `machine.logging` on the node loopback and forwards it to VictoriaLogs. Nothing collects OS and kernel logs on other hosts.
- **Talos images.** `packages/core/talos` runs the Sidero imager on generated profiles (`installer-base` plus nine official extensions: drbd, zfs, CPU microcode, GPU and NIC firmware). It publishes `ghcr.io/cozystack/cozystack/talos`, release assets (ISO, `metal` and `nocloud` raw disks, kernel, initramfs) and a matchbox image for `packages/extra/bootbox`, a PXE server. The build runs in the pull-request, nightly and release workflows, and `e2e-tag.yaml` and `promote-rc.yaml` require the nocloud disk in every release.
- **Node requirements** are written down three times, and the lists disagree. The talm `cozystack` preset loads openvswitch, drbd, drbd_transport_tcp, zfs, spl, vfio_pci and vfio_iommu_type1, sets neighbour-table, TCP keepalive and netdev sysctls, and runs `maxPods: 512`. The website's generic Kubernetes guide asks for br_netfilter, inotify, forwarding and swappiness sysctls, nfs-common, open-iscsi and multipath-tools, "kernel 5.x+" and `max-pods=220`. ansible-cozystack has a third list.
- **Kubernetes version.** The only stated bound is `kubeVersion: ">=1.33.0-0"` in `capi-providers-core` and `capi-providers-bootstrap`. There is no upper bound and no record of how either bound would be decided.
- **Documentation.** The install guide starts with Talos. The generic guide is a separate page that calls Talos the recommended platform.

Everything else in the charts that mentions Talos is a comment explaining a value (the userspace OOM handler, the read-only `/etc`, the CNI plugins Talos ships). Those comments stay.

### The problem

- "What does my cluster need to run Cozystack?" has three answers, and none of them is complete. An adopter with an existing kubeadm or RKE2 cluster reconciles them by trial and error.
- Talos is a special case built into the charts, and `generic` means "everything else" with one fixed set of assumptions. The two cannot be mixed: `drbd.enabled: false` works only together with `talos.enabled: true`, so a substrate without DRBD has to be Talos ([cozystack#4092](https://github.com/cozystack/cozystack/issues/4092)).
- Talos versions are tied to Cozystack releases. When Sidero shipped a security fix for the 1.13 line while `main` built 1.14, there was no Cozystack artifact to point 1.13 users at. Our build adds nothing to what Image Factory makes from the same inputs, yet every Talos bump costs a regenerated profile, a privileged build on two architectures and several gigabytes of release assets.
- The supported Kubernetes range is not known, so neither is the set of Talos, k3s or RKE2 versions that can carry Cozystack.

## Goals

- The documentation has one requirements page for the management cluster: the Kubernetes version range, cluster settings and node requirements, every entry naming the component that needs it. The talm preset, ansible-cozystack and the per-distribution guides link to it instead of restating it.
- No chart installed on the management cluster branches on whether the host runs Talos. Each difference the charts need between Talos and other hosts is a parameter named after the property it describes.
- There is one bundle per profile (`isp-full`, `isp-slim`) and one networking variant per CNI choice. The `-generic` names are removed once the artifact naming fix in Scope has landed; until then they are aliases that render the same.
- An existing cluster has a documented upgrade path.
- Each release states its supported Kubernetes range, with a written record of how both bounds were determined.
- The repository builds and publishes no Talos artifacts. The documentation explains how to get any Talos version with the extensions Cozystack needs from Image Factory.
- Talos remains a documented and complete path to a cluster that meets the requirements.

### Non-goals

- Dropping Talos support.
- Tenant Kubernetes and its worker OS.
- Listing supported versions of Talos or of any other OS.
- Changes to talm, boot-to-talos or ansible-cozystack beyond pointing them at the requirements page.
- Running e2e on a second distribution. It can follow; nothing here depends on it.
- A runtime preflight check.
- Auditing the charts for assumptions about other distributions or environments, such as hosted clusters. Only the Talos-specific branches are in scope.

## Design

### 1. The requirements

A page in the Cozystack documentation lists what the cluster under Cozystack must provide (where it lives is open question 3). It names no distribution and no tool; talm, ansible-cozystack and the per-distribution guides implement it and link to it. It has four parts.

1. **Kubernetes.** The supported version range (§4). No CNI, kube-proxy, ingress controller or storage provisioner installed by the distribution. The cluster domain equal to `networking.clusterDomain` in the platform values. On `isp-full`, pod and service CIDRs equal to `networking.podCIDR` and `serviceCIDR`; on `isp-slim`, node pod CIDR allocation enabled.
2. **API server endpoint.** An address that host-network pods can reach before any CNI runs: a node-local proxy (KubePrism on Talos), a load balancer or a virtual IP. It is set as `networking.apiServerHost`/`apiServerPort` (§2).
3. **Kernel.** A minimum version and cgroup v2. The minimum is the highest of those declared by Cilium, Open vSwitch (Kube-OVN), DRBD 9, ZFS and KubeVirt. It is worked out in Phase 1 and recorded with its sources.
4. **Node.** Kernel modules that must be loadable, each with its consumer: `openvswitch` (Kube-OVN), `drbd` and `drbd_transport_tcp` (LINSTOR replication), `zfs` and `spl` (ZFS storage pools), `vfio_pci` and `vfio_iommu_type1` (device passthrough), `br_netfilter`. Sysctls, each with its consumer. Host packages and services only where a named feature needs them. The generic guide's open-iscsi and multipath-tools have no counterpart on Talos, which runs the whole platform without them, so either a feature claims them in Phase 1 or they are dropped.
### 2. Host parameters instead of variants

The API server endpoint already has parameters: `networking.apiServerHost` and `apiServerPort` in the platform values, `cozystack.apiServerHost` and `apiServerPort` in the installer. On Talos they are set to `localhost` and `7445`, and the `talos` variant stops being the way to say so.

The other differences go into a new `host` block of the platform values, which the bundle passes to the components that need it:

```yaml
host:
  # The host already mounts cgroup2 here, so Cilium does not mount its own.
  # Empty: Cilium mounts it (today's generic behaviour).
  cgroupRoot: /sys/fs/cgroup
  # containerd applies an AppArmor profile to containers (Ubuntu, Debian).
  # true: Cilium's nsenter containers run unconfined.
  appArmor: false
  # systemd runs on the host. false: LINSTOR drops the systemd mounts and
  # drbd-shutdown-guard.
  systemd: false
  # Where the DRBD module comes from. host: the OS provides it.
  # satellite: piraeus builds or loads it (drbd-module-loader).
  drbdModule: host
  # Writable directory for LVM metadata backups.
  lvmDir: /var/etc/lvm
```

These are the Talos values. A kubeadm cluster on Ubuntu sets `cgroupRoot` empty, `appArmor: true`, `systemd: true`, `drbdModule: satellite` and `lvmDir: /etc/lvm`. The names are a starting point for review; the rule behind them is not. A parameter describes something about the host that an administrator can check, and none of them asks which distribution the host runs.

Each parameter either has a default that is right for a mainstream systemd distribution or is required. None defaults to Talos. The API server endpoint stays required, as it is on the generic variant today.

Changes in the charts:

- The installer drops the `talos` and `generic` values of `cozystackOperator.variant` and takes `cozystack.apiServerHost`/`apiServerPort` on every cluster that has no CNI yet. `hosted` stays, because it describes a cluster that already has a CNI and reaches the API server through its Service.
- `isp-full` and `isp-slim` read `host` and the endpoint. `isp-full-generic` and `isp-slim-generic` become deprecated aliases that render the same as them, and are removed after the artifact naming fix (Scope).
- The `-generic` networking variants load the same values files as their main counterparts, with the differences arriving as values from the bundle, and are removed after the same fix.
- `values-talos.yaml` in Cilium, cozyplane and cozyplane-kpr is removed; the endpoint and cgroup settings come from the platform values.
- LINSTOR replaces `talos.enabled` with `host.systemd`, `host.drbdModule` and `host.lvmDir`, each removing only its own part of today's `satellites-talos.yaml`. `talos.gracefulShutdown` becomes `gracefulShutdown`. `drbd.enabled: false` then needs `drbdModule: host` rather than Talos, which resolves cozystack#4092.

Code may still detect a distribution to collect diagnostics: `hack/cozyreport.sh` reads Talos nodes through `talosctl` and can keep doing so. It may not choose configuration by it.

### 3. Talos-only components

- **Log collector.** `talos-log-collector` becomes a node log collector with a `source` parameter: the Talos push over loopback, or journald, which also carries kernel messages on systemd hosts. It should be an existing collector with stock configuration rather than code of ours. Candidates:
  - Vector, which the package already runs, with a socket source and a journald source.
  - Fluent Bit, which `monitoring-agents` already runs, with systemd and kmsg inputs. A loopback receiver needs host networking, which its vendored chart does not offer.
  - The OpenTelemetry Collector, with journald and TCP receivers.

  The choice is made during implementation and recorded as a decision. One collector per node is preferred over two.
- **bootbox.** PXE provisioning installs an operating system, which is part of building a cluster rather than of Cozystack. It leaves the repository through the procedure in `docs/deprecating-applications.md`. Image Factory serves iPXE scripts, kernels and initramfs images for any schematic, so the Talos guide can describe PXE booting without a server image of ours.
- **`packages/system/gpu-operator/examples/values-native-talos.yaml`** and its companion examples move to the Talos guide on the website.

### 4. The Kubernetes version range

The range is decided by analysis, not by testing every version.

- **Lower bound:** the highest of three versions. The first is the highest `kubeVersion` constraint in our charts and the vendored ones (1.33 today, from the Cluster API charts). The second is the first release that serves every API group and version that Cozystack's manifests and Go code create or watch. The third is the first release where every feature we depend on is on by default.
- **Upper bound:** the newest Kubernetes minor that has removed none of those APIs or features. It is checked against the upstream deprecated API migration guide and with a removed-API scanner over the rendered manifests of every package.
- Upstream components' own support statements (KubeVirt, Cilium, Cluster API and others) are recorded next to the result. Whether they can narrow the range is an open question.

The audit is done when a new Kubernetes minor is released and when a component bump changes the APIs in use. What tools do well is scripted under `hack/`: rendering every package, running the removed-API scanner over the result, collecting the `kubeVersion` constraints. Go code, feature dependencies and upstream statements are reviewed by hand against a checklist. If the whole audit can be scripted cleanly, it becomes a script, but that is not a requirement. The result and how it was reached are recorded next to the requirements page. Within the range we promise that the APIs exist; which version to run is the administrator's choice.

The installer's `Chart.yaml` carries the lower bound as `kubeVersion`, so Helm refuses an older cluster.

### 5. Talos images

The repository publishes nothing for Talos. The Talos guide gives the schematic with the nine extensions the current build uses and its Image Factory ID, `be66fdc8a38c2f517f33cba0a6daa7ab97ff87d51e8ca7d2160e45911ba09cf5`. A schematic ID does not depend on the Talos version. The same ID gives the installer, ISO, disk images and PXE assets for any Talos release, and Image Factory picks the extension builds that match it. A user who needs a fix that exists only on an older Talos line changes the version tag and nothing else.

Removed along with the build:

- `packages/core/talos`;
- in `pull-requests.yaml`, the `build-talos` job, together with `hack/build-talos-needed.sh` and its tests;
- the `build-disk` job in `nightly.yaml`;
- the Talos steps and `make assets` in `tags.yaml`;
- the nocloud checks in `e2e-tag.yaml` and `promote-rc.yaml`;
- the Talos exception in `hack/overlay-main-images.sh`.

### 6. Documentation

The install section is rebuilt around the requirements:

1. **Requirements:** the page from §1.
2. **Prepare a cluster.** "I already have one", with a checklist per distribution (k3s, kubeadm, RKE2) and the `host` values each needs. "Build one on Talos", with Image Factory, talm, boot-to-talos, ISO and PXE. Later Kairos or anything else, next to them.
3. **Install Cozystack:** one page for every path, which takes the `host` values from step 2.

Provider pages (Hetzner, Oracle Cloud, servers.com) become examples of step 2. Talos-only how-tos such as KubeSpan move under the Talos guide.

## User-facing changes

- Platform values gain the `host` block. `cozystackOperator.variant: talos|generic`, the `-generic` bundles and LINSTOR's `talos.*` values are deprecated and later removed.
- `ghcr.io/cozystack/cozystack/talos` and `cozystack-nocloud` get no new tags; existing tags stay. Releases no longer carry ISO, disk, kernel or initramfs assets. The documentation points at Image Factory instead.
- bootbox leaves the catalogue.
- `talos-log-collector` is replaced by the node log collector, under a new package name.
- The install documentation is reorganised as described in §6.
- Administrators take part in the switch. They replace `variant: talos` or `generic` in the installer values, check the `host` values the migration wrote (or set them, if the fallback script is used), and point the Talos installer image at Image Factory at their next Talos upgrade. Once the `-generic` names are removed, GitOps repositories that name them change too.

## Upgrade and rollback compatibility

- A blocking migration writes `host` and endpoint values from what the cluster runs today. A Talos bundle gets the Talos values from §2. A `-generic` bundle keeps its configured endpoint and gets the generic values. The migration renames nothing. Values the administrator set explicitly win, and the migration is idempotent.
- Components whose rendered values change roll out on upgrade; the release notes list them.
- The installer's values belong to the administrator's Helm release, which a platform migration does not touch. For one minor release the installer translates `variant: talos` into `apiServerHost: localhost` and `apiServerPort: 7445`, and `generic` into the values it already requires, and warns. After that it refuses them, which gives GitOps repositories a release to catch up.
- The `-generic` bundle and networking variant names keep working as aliases until the artifact naming fix has landed. Once artifact names no longer depend on the variant, renaming them changes no chartRef, and a migration can rename them.
- If designing the migration holds up review of the rest, it moves to a follow-up, and existing clusters get a one-off script under `hack/` that writes the same values.
- Talos clusters move to Image Factory at their next Talos upgrade by changing the installer image. The extensions are the same; `talosctl get extensions` additionally lists a `schematic` entry.
- Rolling back to the previous release: bundle names do not change, so only the `host` block matters. Whether the older charts' schemas accept it is checked during implementation; if they do not, the rollback procedure removes it.
- The bootbox removal and the log collector rename follow `docs/deprecating-applications.md`, so existing instances are not left without an artifact.

## Security

No new trust boundary, tenant input or RBAC. The API server endpoint is supplied by the administrator at install time, as on the generic variant today.

Talos images are built by Image Factory instead of our CI. Both run the Sidero imager on Sidero's official extension images, so the content is trusted for the same reasons as before; only the party that runs the build changes. Anyone who needs to run it themselves can host Image Factory, which is open source, or run the imager.

## Failure and edge cases

- API server endpoint missing on a fresh install: the installer refuses to render and names the parameter.
- `drbdModule: host` on a host without the module: the satellite never becomes ready. The parameter description and the requirements page say how to check (`modinfo drbd`).
- `appArmor: false` on a host whose containerd applies the AppArmor profile: Cilium's init containers crash on a ptrace denial, as they do today when a Talos bundle is installed on Ubuntu. The requirements page names the symptom.
- An administrator overrode Cilium's `k8sServiceHost` in component values: the override still wins; the migration does not touch component values.
- Kubernetes older than the lower bound: Helm refuses the installer chart.
- Kubernetes newer than the upper bound: see open questions.
- The migration runs twice: the second run is a no-op.

## Testing

- helm-unittest for each chart that takes the new values (installer, platform bundles, Cilium, cozyplane, cozyplane-kpr, LINSTOR), covering both the Talos and the generic values.
- A migration test over both kinds of cluster that checks the values it writes and that a second run is a no-op.
- e2e keeps its Talos container substrate, with the Talos values now set explicitly instead of inherited from a default.
- If the removed-API check is scripted, it runs in the existing unit-test lane and fails when a rendered manifest uses an API missing at either bound.
- Before the release that restructures the documentation, one Talos and one kubeadm installation are done by following the new pages and nothing else.

## Rollout

0. **Now, no code.** A documentation page on getting Talos from Image Factory with the schematic above. It works immediately, both for new installs and for upgrades of existing clusters.
1. **Requirements.** The requirements page, the kernel minimum, and the Kubernetes range with the audit behind it. The first version is written from the three lists that exist today (the talm preset, the generic Kubernetes guide, ansible-cozystack): each entry is attributed to the component that needs it or dropped. Then those three are changed to follow the page and link to it.
2. **Parameters.** The `host` block and the migration that writes it. The installer's old variant values are translated with a warning, and the `-generic` names keep working as aliases.
3. **Removal.** The Talos build and its CI, bootbox, the log collector replacement, the documentation restructure. By then Talos users have had the Phase 0 page for at least one release.
4. **Next minor.** The installer's old variant values are refused. The `-generic` names are removed once the artifact naming fix (Scope) has landed.

Phases 0 and 1 do not depend on the rest.

## Open questions

1. Should upstream components' declared Kubernetes support narrow the range, or only be recorded?
2. Above the upper bound: refuse to install, or warn?
3. Where do the requirements live: a versioned page on the website, or a file in the cozystack repository that the website renders and that a future preflight or the talm preset can read?
4. bootbox: retire it, or move it to a repository of its own for those who want a PXE server image?
5. Host logs on every OS (§3): add a journald source to the Vector DaemonSet that `talos-log-collector` already runs, or move host logs into the Fluent Bit of `monitoring-agents` so that a node runs one collector?
6. Which `host` parameters get a default on a fresh install, and which are required?

## Alternatives considered

**Keep our Talos build and publish one per supported Talos minor.** This would solve the "fix only on 1.13" case. The price is a multiplied build, more CI time and more release assets, all to produce what Image Factory already serves from the same imager and extensions.

**Keep `talos` and `generic` as they are.** A new distribution would most likely fit `generic`, so this costs nothing when one is added. It does keep Talos as a special case in every chart that branches on it, and it keeps the host properties tied into two fixed sets that cannot be mixed, as cozystack#4092 shows. Parameters remove both, and there are only a few of them, all already known.

**Detect the host OS and configure automatically.** Reading `node.status.nodeInfo.osImage` would put the distribution's name back into the charts and would guess wrong on derivatives. It is also not available at render time without a `lookup` against a cluster that may have no nodes yet. Explicit values can be tested.

**Determine the Kubernetes range with an e2e matrix.** Running the suite on several Kubernetes versions and distributions costs a multiple of today's e2e time and still covers only what the suite exercises. API analysis covers every manifest and is cheap to repeat; e2e on one substrate stays as it is.

**Tell users to use Image Factory without publishing a schematic.** Every adopter would reconstruct the extension list alone. Publishing the schematic and its ID costs nothing.
