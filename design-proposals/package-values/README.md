# PackageValues

- **Title:** Administrator overrides for Cozystack package components
- **Author(s):** @myasnikovdaniil

## Overview

Administrators choose a Cozystack bundle so they can rely on Cozystack to configure its components together and keep them up to date. The platform chart manages the Packages in that bundle. When an administrator edits a value in one of those Packages, the next platform upgrade can overwrite it. Taking over the entire Package preserves the edit but leaves the administrator responsible for tracking every other change to that Package across releases.

With `PackageValues`, administrators can declare just the settings that differ for their installation. Cozystack continues to manage the rest of the Package. Component charts can expose new settings to administrators without requiring platform maintainers to add a corresponding field to the platform API.

## Scope and related proposals

This takes the component override mechanism from [GitOps Configuration Surfaces](https://github.com/cozystack/community/pull/16). How an installation delivers manifests from Git and how tenants manage their own applications are separate questions. An administrator can apply a PackageValues directly to the Kubernetes API.

[Management cluster requirements](https://github.com/cozystack/community/pull/168) uses this mechanism for host settings specific to Cilium and LINSTOR. PackageValues can ship independently of those chart changes.

## Decisions

## Context

The [platform chart](https://github.com/cozystack/cozystack/blob/main/packages/core/platform/templates/bundles/system.yaml) creates Packages for the selected bundle. A PackageSource describes the available variants and components. The [Package reconciler](https://github.com/cozystack/cozystack/blob/main/internal/operator/package_reconciler.go) builds a HelmRelease for each selected component and copies the component's values into its spec.

### The problem

The Package already has a place for component values, but the platform chart writes to that same field. If the bundle and the administrator set the same key, Helm can restore the bundle's value when it reapplies the chart. An edit to the HelmRelease is even shorter lived. The next time the operator reconciles the Package, it rebuilds the inline values from the Package and loses the edit.

Today, administrators who want to manage those values independently can exclude the Package from the bundle and maintain their own copy. At each upgrade they have to compare that copy with the new bundle to find changes they still want. We could expose each requested setting in the platform chart instead. That makes a local change depend on a platform release and gives maintainers a public setting to support even if only one installation needs it.

## Goals

- Administrators can use any value the component chart accepts without changing the platform chart or taking over a generated Package.
- An override can take effect on the first install, including for the CNI itself.
- Changes to the bundle still reach every field the administrator has left out, subject to the merge rules below.

### Non-goals

PackageValues cannot select a variant, add a component, change dependencies or select a different chart version. It supplies Helm values only. A chart may itself expose an image version or an enable flag. Chart validation and any restrictions the component imposes still apply.

## Design

### One object per Package

`PackageValues` is a cluster-scoped resource in `cozystack.io/v1alpha1`. Its name matches the Package name. Keys under `spec.components` are release names, as in the Package. Each entry contains only `values`, a JSON object with arbitrary keys. The operator looks up components in the selected variant, including components for which the Package supplies no values.

### Examples

#### Updating a component image

Suppose a cluster runs Metrics Server v0.9.1 and the administrator needs the security updates in [upstream v0.9.2](https://github.com/kubernetes-sigs/metrics-server/releases/tag/v0.9.2) before the next Cozystack release. If the new image is compatible with the installed chart, the administrator can change just the image tag.

```yaml
apiVersion: cozystack.io/v1alpha1
kind: PackageValues
metadata:
  name: cozystack.metrics-server
spec:
  components:
    metrics-server:
      values:
        metrics-server:
          image:
            tag: v0.9.2
```

Under `spec.components`, `metrics-server` is the component name from the [PackageSource](https://github.com/cozystack/cozystack/blob/main/packages/core/platform/sources/metrics-server.yaml). Under `values`, `metrics-server` is the subchart key in the [Cozystack chart](https://github.com/cozystack/cozystack/blob/main/packages/system/metrics-server/values.yaml). The [subchart's values.yaml](https://github.com/cozystack/cozystack/blob/main/packages/system/metrics-server/charts/metrics-server/values.yaml) defines `image.tag`.

The chart uses its default repository, so the Deployment runs `registry.k8s.io/metrics-server/metrics-server:v0.9.2`. The override pins that version across Cozystack upgrades. Once the bundle includes the fix, removing the tag override restores the bundled image and lets future upgrades update it again.

#### Applying a temporary security mitigation

Suppose an advisory recommends disabling snippet annotations on ingress-nginx while a fix is pending. On a cluster using [this package](https://github.com/cozystack/cozystack/blob/main/packages/system/ingress-nginx/values.yaml), the administrator can disable them across that controller's ingresses. Ingresses that rely on snippets may change behaviour.

```yaml
apiVersion: cozystack.io/v1alpha1
kind: PackageValues
metadata:
  name: cozystack.ingress-nginx
spec:
  components:
    ingress-nginx:
      values:
        ingress-nginx:
          controller:
            allowSnippetAnnotations: false
```

The first `ingress-nginx` names the component. The second is the subchart key in its values. Administrators still need the component's values reference, but they no longer need to trace which platform template generates the Package.

#### Installing LINSTOR without DRBD

[Our container test setup](https://github.com/cozystack/cozystack/blob/main/hack/e2e-platform-packages.sh) excludes LINSTOR from the bundle and supplies its own Package to disable DRBD on its Talos nodes. With PackageValues it could keep LINSTOR in the bundle and supply just the setting that differs.

```yaml
apiVersion: cozystack.io/v1alpha1
kind: PackageValues
metadata:
  name: cozystack.linstor
spec:
  components:
    linstor:
      values:
        drbd:
          enabled: false
```

The current LINSTOR chart accepts this only with `talos.enabled: true`. Removing that restriction belongs to the [host requirements proposal](https://github.com/cozystack/community/pull/168). Blockstor still requires DRBD.

### Where the values meet

The operator starts with the current Package on every reconciliation. It combines each component's values with the matching PackageValues entry in memory and writes the result to `HelmRelease.spec.values`. It never writes the result back to the Package or uses the previous HelmRelease as input.

For ordinary values, precedence runs from chart defaults through the shared `cozystack-values` Secret (where enabled), then Package, then PackageValues. The operator combines only the last two. Flux and Helm continue to process `valuesFrom` and chart defaults.

### Merge rules

As in [ApplicationDefaults](../application-defaults/README.md#merge-rules), the presence of a key determines whether the administrator supplied a value. The operator treats `false`, `0`, `""` and `[]` as supplied values. Lists are complete replacements. A nested empty object stops inheritance at that key. At the root, `values: {}` supplies no overrides.

ApplicationDefaults uses the application's OpenAPI schema to distinguish structured objects from dictionaries and atomic objects. [Package component values](https://github.com/cozystack/cozystack/blob/main/api/v1alpha1/package_types.go) have no such schema. Treating every free-form object as a replacement would drop Cilium's API endpoint when an administrator changed just one gateway setting. Here a nonempty object merges recursively whenever the corresponding Package value is also an object. This includes dictionaries such as `nodeSelector`. All other supplied values replace the Package value.

An explicit `null` passes through to Helm. Removing the key from PackageValues restores inheritance. An empty object clears the corresponding Package entries at this step. Helm can still supply chart defaults beneath it.

### First install and subsequent changes

The installer deploys cozystack-operator and the PackageSource, Package and PackageValues CRDs before the platform core. Administrators can submit PackageValues as soon as the CRDs are established, before creating the platform Package. This ordering works for Cilium even when the cluster has no network for a GitOps controller.

The Package reconciler watches both resources by name, including deletions. Before writing the first HelmRelease it needs a current read of PackageValues. A delayed watch event must not cause an initial install without an override that already exists. An API read failure retries reconciliation. Only a confirmed absence permits the ordinary path without overrides.

An override submitted after its Package may trigger a second rollout. Deleting a Package leaves its independently managed PackageValues in place. Recreating the same Package picks it up again.

## User-facing changes

`kubectl get packagevalues <name> -o yaml` shows the administrator's inputs and a single `Applied` condition with `observedGeneration`. The condition becomes true when the operator has written all requested overrides to the corresponding HelmReleases. Flux reports installation and readiness separately. The Package shows the bundle inputs and each HelmRelease shows the resulting inline values. Status carries no copy of either.

## Upgrade and rollback compatibility

Existing installations without PackageValues keep their current behaviour. On upgrade, the administrator remains responsible for compatibility with the new chart, including any pinned image. A chart that drops a key may silently ignore it.

An older operator can overwrite the merged values at its next reconciliation. Before a downgrade, any settings the installation still requires need another source. Keeping the PackageValues objects alone will not preserve their effect.

## Security

Write access to PackageValues can change the image of a privileged controller or how the CNI runs on every node. It belongs to trusted installation administrators and their deployment identities. Tenants receive no access. Values are readable through the resource and HelmRelease. Credentials belong in Secrets referenced through chart settings where supported.

## Failure and edge cases

- A missing Package leaves `Applied=False` with reason `WaitingForPackage`. Creating the Package triggers reconciliation.
- A component absent from the selected variant leaves `Applied=False` with reason `UnknownComponent` and the missing name. Matching components still reconcile. A variant change can make the entry applicable again.
- A failed HelmRelease write leaves `Applied=False` and the operator retries. Updates across components are independent.
- A chart can reject the resulting values even with `Applied=True`. The HelmRelease reports the error. A platform check that reads only the Package cannot see overrides applied later.

## Testing

Unit tests cover the merge rules, including the distinction between omitted keys and explicit empty values. Reconciler tests cover both creation orders, a delayed watch, failed reads, a missing component and deletion of either object. An upgrade case changes a Package value under an override, then removes the override and checks that the new Package value appears. The first-install case inspects the first HelmRelease write, since checking only the final state would miss an initial rollout with the wrong values.

## Rollout

The installer ships the CRD and operator permissions alongside the reconciler change. The installation guide shows where to apply PackageValues before the platform Package and how to inspect a component's inline values. Bundles can then rely on this mechanism for required settings.

## Alternatives considered

### Apply overrides to the Package with server-side apply

[Writing to the Package without force](https://github.com/cozystack/community/pull/16#pullrequestreview-4647542773) would make the combined inputs visible in one place. A conflict would also alert administrators when the platform takes responsibility for a field they customised.

Consider a bundle that sets `cilium.gatewayAPI.enableAlpn: true`. An administrator wants `false`. If Helm owns that field, a second manager applying the different value without force gets a conflict. Forcing ownership would leave two writers trying to set different values. The same issue can arise on upgrade when a bundle starts setting a field that previously came only from chart defaults. Merging at HelmRelease creation gives the administrator precedence in both cases. The trade-off is that inspecting the Package alone no longer shows every input.

### Forward settings through the platform chart

A dedicated platform value makes sense for a setting shared by several consumers. Forwarding arbitrary overrides through a single platform value would couple every package to that chart and require access to the platform Package even for a change to one component.
