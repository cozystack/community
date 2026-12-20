# 0026. The host layer's labeler holds the node-label right, not the GPU controller

- **Number:** `0026`
- **Date:** `2026-12-15`
- **Status:** Accepted; partly superseded by [`0027`](./0027-a-gpuclaim-holds-a-count-of-a-class-not-a-place-on-a-node.md) (the VMI deletion right shipping with step 2)
- **Deciders:** `@lexfrei`
- **Proposal:** [`../README.md`](../README.md)
- **Decided in:** [`cozystack/community#160`](https://github.com/cozystack/community/pull/160)
- **Implemented in:** [`cozystack/cozystack#5632`](https://github.com/cozystack/cozystack/pull/5632) (the labeler, its service account and the label policy)

## Context

Decision record [0008](./0008-the-controller-gets-its-host-layer-rights-with-the-host-layer.md) gave the GPU controller the right to patch node labels, restricted by a policy to the GPU workload label and `cozystack.io/gpu-*`, and shipped that right with the host layer. The GPU controller was the `GPUClass` status controller of Rollout item 2: it computed class status, copied license Secrets into entitled namespaces and held a cluster-wide write on Secrets. The host layer, Rollout item 1, needed no tenant API and could land before it. The labeler of its implementation, [cozystack/cozystack#5632](https://github.com/cozystack/cozystack/pull/5632), set the workload label, the model labels and the pending label as a Deployment of the layer, and also read pods in every namespace to see whether a node ran GPU VMs before a profile change.

## Decision

The host layer's labeler, a Deployment of the layer with a service account of its own, holds the node-label right, under the policy that restricts it to the GPU workload label and `cozystack.io/gpu-*`. The GPU controller gets no write right on nodes. The timing 0008 decided holds: the right ships with the host layer, together with the code that uses it.

## Why not the alternatives

- **Keep the right with the GPU controller, as 0008 had it.** The host layer would wait for the GPU controller of Rollout item 2 before it could label a node, although it needs no tenant API, and the controller, which already writes Secrets in every namespace, would also write nodes.

## Consequences

- 0008 is partly superseded: the labeler holds the node-label right. Its other decisions hold: the device plugin restart is the node agent's, and the VMI deletion right ships with step 2.
- The labeler reads pods in every namespace, which the Security section lists with its other rights.
- The labeler writes only the GPU label keys on nodes and reads no Secret; the GPU controller writes no node.

## Revisit if

The host layer and the GPU controller become one component, or the labeler needs a write on nodes beyond these labels.
