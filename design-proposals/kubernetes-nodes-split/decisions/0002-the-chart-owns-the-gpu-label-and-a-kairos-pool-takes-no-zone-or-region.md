# 0002. The chart owns the `gpu` label on every pool, and a Kairos pool takes no zone or region label

- **Number:** `0002`
- **Date:** `2026-12-22`
- **Status:** Accepted
- **Deciders:** `@lexfrei`
- **Proposal:** [`../README.md`](../README.md)
- **Decided in:** [`cozystack/cozystack#4927`](https://github.com/cozystack/cozystack/pull/4927)
- **Implemented in:** not yet ([`cozystack/cozystack#4927`](https://github.com/cozystack/cozystack/pull/4927), open)

## Context

Decision record [0001](./0001-pool-labels-and-taints-are-chart-fields-for-every-os.md) gave `kubernetes-nodes` the fields `labels` and `taints` for every worker OS. Its Consequences said three things the implementation had to change: a pool without labels or taints renders exactly as before, the chart refuses a `gpu` label on a pool with `gpus`, and one set of per-key label rules applies to both OSes.

HAMi's device plugin selected nodes by the label `gpu=on`. The chart set it on the nodes of a Talos GPU pool. The nodes of a Kairos GPU pool got no such label before `cozystack/cozystack#4927`. A Kairos worker's kubelet ran with an external cloud provider, so the KubeVirt cloud controller manager initialized its Node. A Talos worker on KubeVirt had no external cloud provider.

## Decision

The `gpu` key belongs to the chart, which sets `gpu=on` on the nodes of every GPU pool, Talos or Kairos. It refuses the key in `labels` on every pool, with or without `gpus`, and announces its own `gpu=on` to cluster-autoscaler in the capacity labels annotation of a GPU pool's MachineDeployment. A Kairos pool also refuses `topology.kubernetes.io/zone` and `topology.kubernetes.io/region`. A Talos pool on KubeVirt accepts both.

## Why not the alternatives

All of them were settled in [`cozystack/cozystack#4927`](https://github.com/cozystack/cozystack/pull/4927).

- **Render a GPU pool without labels exactly as before, as 0001 had it.** When cluster-autoscaler has not seen a Node of the pool since it started, as with a new pool at zero, it learns the `gpu` label only from the annotation. Without it, a pod that selects `gpu=on` does not scale that pool up.
- **Refuse `gpu` only on a pool with `gpus`, as 0001 had it.** A tenant could then set `gpu=on` on a pool without GPUs and bring HAMi's device plugin to nodes that have none.
- **Keep one rule for zone and region on both OSes.** On Kairos the cloud controller manager replaces the tenant's value with the infrastructure node's, where that node has one. Refusing them on Talos takes away labels that work there.

## Consequences

- 0001 is partly superseded in the three statements above. Its Decision holds: two typed fields for every worker OS, and the same split between Cluster API and the bootstrap config.
- The MachineDeployment of an existing GPU pool gains the annotation at the upgrade. No Machine is replaced.
- An existing Kairos GPU pool keeps its templates, so its nodes get the label itself once the pool gets new ones, for example through a new `templateRevision`. Until then the pool already announces `gpu=on`. If cluster-autoscaler has seen no Node of the pool since it started, a pod that selects the label can scale the pool up and still not fit.
- A tenant that wants a `gpu` label of its own has to pick another key. A Proxmox pool takes no `gpus`, so the chart gives its nodes no `gpu=on` and `labels` cannot add it, even when the VM template passes a GPU through.
- The same `labels` map can be valid on a Talos pool and refused on a Kairos one.

## Revisit if

HAMi's device plugin stops selecting nodes by `gpu=on`, or Talos workers on KubeVirt start to run with an external cloud provider.
