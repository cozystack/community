# 0004. A Kairos pool on Proxmox clones a VM template that its class's tags and its Kubernetes minor select

- **Number:** `0004`
- **Date:** `2026-12-28`
- **Status:** Accepted
- **Deciders:** `@themoriarti`
- **Proposal:** [`../README.md`](../README.md)
- **Decided in:** [`cozystack/community#189`](https://github.com/cozystack/community/pull/189)
- **Implemented in:** not yet ([`cozystack/cozystack#5760`](https://github.com/cozystack/cozystack/pull/5760), draft, to be rewritten to this record)

## Context

This proposal left Kairos on Proxmox out of the initial release, since it needed a suitable template and bootstrap integration, and [worker-class-os-profile](../../worker-class-os-profile/README.md) item 4 kept Kairos on KubeVirt only. The pool chart of [cozystack/cozystack#4911](https://github.com/cozystack/cozystack/pull/4911) refused a Kairos class on `substrate: proxmox`.

Meanwhile a tenant cluster with two Kairos workers ran on Proxmox VE for 20 days, on an earlier revision of #4911 with about 80 more chart lines ([report](https://github.com/cozystack/cozystack/pull/4911#issuecomment-6956388917)). Conformance for v1.35.6 passed 440 of 441 tests; the one failure came from a Kamaji apiserver setting that Talos tenants share. Workers joined in about 2.5 minutes, MachineHealthCheck replaced a failed one, and CSI volumes survived a host reboot.

On KubeVirt the chart composes the worker disk from the class's `imageRepository` and the tag it carries for the pool's minor. On Proxmox, capmox clones an existing VM template that it finds by tags and pulls no image, so that composition had nowhere to go.

## Decision

A Kairos pool runs on Proxmox when it names a class with `bootstrapProvider: kairos` and `infrastructureProvider: proxmox`. The hoster publishes that class; the platform `kairos` class stays on KubeVirt. The pool chart selects the template by the class's `templateTags` plus one tag it composes itself, `kairos-worker-<tag>`, where `<tag>` is the disk tag the chart carries for the pool's minor. One class therefore serves every minor, as on KubeVirt.

```yaml
apiVersion: cozystack.io/v1alpha1
kind: WorkerClass
metadata:
  name: kairos-proxmox
spec:
  bootstrapProvider: kairos
  bootstrapConfig:
    imageRepository: ghcr.io/cozystack/cozystack/kairos-worker
  infrastructureProvider: proxmox
  infrastructureConfig:
    templateTags: [cozystack, kairos]
```

With the disk `kairos-worker:v1.35.12-0aae47318e20`, a v1.35 pool on this class clones the template tagged `cozystack`, `kairos` and `kairos-worker-v1.35.12-0aae47318e20`. The hoster builds that template from the disk `<imageRepository>:<tag>`. `imageRepository` stays required and names the source of the template; nothing pulls it when a worker is created.

The bootstrap config differs from the KubeVirt one in three places, because the worker is a VM outside the management cluster:

- the apiserver name maps to the LoadBalancer address of its Service, as on Talos Proxmox pools, not to the ClusterIP;
- the resolver uses the pool's `proxmox.dnsServers`, not the management CoreDNS;
- the kubelet gets `--node-ip` from the default route before every start. It runs with an external cloud provider and the image has no guest agent, so without the flag the Node has no InternalIP and `kubectl logs` and `exec` fail.

The other Kairos rules stand: Kubernetes v1.35 or later and at most one SSH key. `gpus` stays refused, as on every Proxmox pool.

## Why not the alternatives

- **The full tag list in the class, minor included**, the first shape of [#5760](https://github.com/cozystack/cozystack/pull/5760). It needs a class per minor, so a minor upgrade needs a class change, which [0003](./0003-a-kairos-gpu-worker-boots-a-hoster-disk-with-the-nvidia-driver.md) rejected for GPU classes. It also lets a class name a template of another Kubernetes release than the one the chart writes into the bootstrap config.
- **A typed Proxmox field on Kairos classes**, also from #5760. The class model accepted in [#148](https://github.com/cozystack/community/pull/148) already has `infrastructureConfig`, and the merged policies already admit the class above, so no API change is needed.
- **Keep Kairos on KubeVirt only.** An installation whose workers run on Proxmox would then have no second worker OS, while the difference is three places in the bootstrap config and the template selection.

## Consequences

- The change is in the pool chart: it accepts `templateTags` on a Kairos class for Proxmox, composes the extra tag and renders the three differences, also when it refreshes a template the pool keeps. KubeVirt pools render as before.
- The hoster builds one template per minor and disk tag, before a pool is rendered anew with that tag. A missing template surfaces when capmox clones it, not at render, and the rollout stops there. capmox matches the tag set exactly by default, so an extra tag on the template hides it too.
- Workers need DHCP on their bridge. Kairos ignores the NoCloud `network-config` that capmox writes, so the address capmox takes from its IPAM pool is not the one the node uses, and the Machine status shows the wrong one.
- Nothing checks a template against its tags. A wrong template gives workers of another build.
- Not verified yet: the composed tag, the class wiring on a live cluster, and the first boot of the current platform disk on Proxmox. The pilot used its own disk build with the state and persistent partitions created in advance, because most first boots failed without them. The platform disk has since gained its own handling of that failure. These runs come before #5760 leaves draft.

## Revisit if

Kairos applies the NoCloud `network-config`, capmox can import a disk image by reference, or Proxmox settings move from the pool to a site object, as worker-class-os-profile item 2 foresees.

---

<!--
Format follows Michael Nygard's architecture decision records
(https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)
and MADR (https://adr.github.io/madr/).

Once merged, the header block above is maintained (Status, Superseded by,
Implemented in must track reality) and the prose below it is frozen.
-->
