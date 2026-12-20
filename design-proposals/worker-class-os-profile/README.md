# WorkerClass is the only OS profile of a tenant worker pool

- **Title:** `Worker pools carry no OS settings; the OS profile lives only in WorkerClass`
- **Author(s):** `@lexfrei`

## Overview

I propose that `KubernetesNodes` stops carrying OS settings. They live only in a [WorkerClass](../kairos-tenant-worker-pools/), and a tenant who needs different settings uses a different class. A class names one bootstrap provider and one infrastructure provider, each with a free-form configuration in that provider's format, and each provider ships a ValidatingAdmissionPolicy that checks its configuration whenever a class is written. Classes are mutable and have plain names. Editing one rolls nothing, because a pool keeps its templates until it is rendered anew (Design item 8); the cost is that such a render also brings the current content of the class.

There is no controller and no admission webhook of this design's own. The `kubernetes-worker-classes` package renders the platform Talos class from its values, the installation default `kubernetesnodeses.workerClassName` names the class of a new pool, the pool chart checks a pool against its class at render and decides itself when to render anew, and a post-upgrade hook of the pool chart moves existing pools onto classes without a roll once the class-aware chart has rendered them. cozystack/cozystack#5500 at the bottom of the worker class stack implements the Talos part, and cozystack/cozystack#4911 on top of it adds the `kairos` bootstrap provider with one `kairos` class for every Kubernetes minor. Both are rewritten in place to this design (Rollout).

## Scope and related proposals

Amends [`application-defaults`](../application-defaults/) (worker example only) and [`kairos-tenant-worker-pools`](../kairos-tenant-worker-pools/) (tenant OS overrides withdrawn and the class model replaced; this is its "required later migration"); see the two sections below. [`kubernetes-nodes-split`](../kubernetes-nodes-split/) is amended in one passage: Phase 2, "What changes", "while preserving the classless Talos path for existing pools": existing pools move onto classes, and the classless path stays for the pools the migration does not move (Design items 5 and 6). Its [decision 0001](../kubernetes-nodes-split/decisions/0001-pool-labels-and-taints-are-chart-fields-for-every-os.md) stands for labels and taints, but its consequence "Further per-pool settings follow the same pattern: a typed chart field that each OS path renders" no longer covers OS settings such as registry mirrors or the image schematic, which live only in the class. [Decision 0001 of application-defaults](../application-defaults/decisions/0001-the-atomic-marker-is-for-alternatives-that-each-stand-complete.md) stands as a rule, but the pool `osImage` drops out of its list of atomic objects, and its example of a pool taking `talos.imageFactoryURL` from an installation default no longer applies. Registry mirrors inside Kairos guests are out of scope, and so is pinning Kairos disks by digest, which a later proposal can add, for example as a ConfigMap the disks package renders and a class points at. The ComputePlane module (`packages/extra/computeplane`) changes in one place: it passes a `templateRevision` on to its pools (Design items 6 and 8). "The stack" below is the unmerged worker class stack: cozystack/cozystack#5500 at its bottom, #4911 on top of it, and the pull requests above. Where the text means the stack before this design, it says so. Main has no WorkerClass and no class path in `kubernetes-nodes`.

## Decisions

## Context

### The problem

1. On the stack as it stood before this design, implementing the proposal approved in cozystack/community#115, a configured installation-defaults entry could fill absent `talos.*` fields before the validating webhook, which could not tell those values from tenant values. Explicit pool values were not overwritten. Injected Talos settings could cause a Kairos pool to be refused for fields the tenant never sent; on a custom Talos class they overrode the class, and settings that conflicted with a fixed builtin image or Proxmox template caused the pool to be refused.
2. On that stack, a pool on the built-in `talos` class took settings from chart policy defaults at render (`defaults.json` in `Resolve`, `files/worker-defaults.json` in `_workerclass.tpl`). Changing those defaults could roll pools that relied on them; an explicit pool override could preserve its value.

## Goals

- A platform upgrade, the migration and an edit of a class change neither the OS profile nor the bootstrap and infrastructure templates of a pool that existed before them. Design item 8 is the mechanism: the pool chart renders new templates for an existing pool only when a field of the pool that feeds them changes, other than an OS setting, when the pool changes its class, or when its writer asks for new templates. One exception follows from it: the chart sees a field the pool does not set at its chart default, so a release after the class-aware chart that changes that default, the default Kubernetes minor for example, renders anew every pool that does not set the field, and says so in its notes.
- The cost of that, accepted in review: a pool that is rendered anew for its own change, such as a new instance type, also gets the current content of its class, or, without a class, the chart defaults of the installed release for the OS keys it does not store, and in either case the installed chart's way of rendering the templates. Until then the difference shows as held templates (Design item 8).
- A classed pool's spec contains no OS setting.
- Air-gapped Talos settings are configured once, in the values of the `kubernetes-worker-classes` package. They reach new pools through the platform class. They do not reach pools rendered by another HelmRelease, such as ComputePlane pools (Design item 6), Proxmox workers unless the hoster puts them into a Proxmox class (Failure and edge cases), or a migrated pool on a `legacy-` class until its tenant moves it to the platform class.
- The pools the migration moves get a class with unchanged template names and no new Machines. A pool it does not move keeps its templates and stays without a class.

### Non-goals

Tenant OS overrides at any granularity. Classing pools rendered by another HelmRelease, such as ComputePlane pools (Design item 6). Hoster site objects for further substrates: Design item 2 fixes the rule they follow, not the objects. Pools that follow an edited class by themselves: a pool gets the new content of its class when it is rendered anew, and rendering pools anew because their class changed is later work, outside the pool chart.

Adding an OS family or a substrate without code. The CRD no longer changes for one, and a provider that lives outside this repository gets classes without a change to it, but the pool chart still needs a render path for it, and the provider ships its own admission policy. The pool fields whose rules depend on the family, `sshKeys` and `gpus`, get rules for it in the chart. The Kairos family needs a Cluster API bootstrap provider in its own package; bootstrap and machine template branches in the pool chart, including disk import, firmware and a reconcile Job; wiring in the tenant control plane chart; family rules in the pool chart; an admission policy for its configuration; a disk build; restore handling; and e2e coverage.

## Design

### 1. Pool fields

Removed from the schema and values: `talos.*` (`version`, `schematicID`, `imageFactoryURL`, `imageFactoryCA`, `installerRepository`, `registryMirrors`, `sysctls`), `kernelModules`, `osImage`, `proxmox.templateTags`. Everything else stays, and the pool has `workerClassName` and `templateRevision` (Design item 8). `sshKeys` stays as tenant access, with the stack's family rules: Talos refuses a nonempty list, Kairos accepts at most one key. `gpus` stays as hardware attachment. Its driver side is a class property: the stack's automatic NVIDIA module rule applies when the class leaves `kernelModules` unset, and the stack's Kairos implementation refuses `gpus` for now. Kairos GPU guests ([kairos-tenant-worker-pools §8](../kairos-tenant-worker-pools/README.md#8-kairos-gpu-guests)) are not implemented yet, and this design does not change that goal.

The schema's top level stays open and the application API stores keys the schema does not declare, so the rules below are a ValidatingAdmissionPolicy that the `kubernetes-worker-classes` package ships for `kubernetesnodeses` in `apps.cozystack.io`. Cozystack already enforces such policies on application resources, as `packages/system/cozystack-basics/templates/scheduling-class-policy.yaml` does. The policy sees a new pool after installation defaults are applied, because the application API applies them before it calls validating admission. A pool is unmigrated while its spec has no `workerClassName`. The four keys below are `talos`, `kernelModules`, `osImage` and `proxmox.templateTags`.

| Request through the application API | Outcome |
| --- | --- |
| CREATE | Must name a class, in the request or through the installation default (Design item 3), and must not name a `legacy-` class. The four keys are refused. |
| UPDATE of a pool with a class | The four keys are refused. The class cannot be removed or changed to a `legacy-` class, so an update that leaves it out is refused (open question 4). |
| UPDATE of an unmigrated pool | The four keys stay as stored, or every one of them the pool stores is removed in an update that names a class, which moves the pool; an update that names a class and keeps one of them is refused. Any other change to them is refused, and so is naming a `legacy-` class. A client that does not know the four keys therefore updates an unmigrated pool by naming a class. |

The policy cannot read a WorkerClass. Whether the named class exists, has a bootstrap provider the chart renders and serves the pool's `substrate` is checked by the pool chart at render, on every write path. A pool that does not fit its class is stored, its HelmRelease fails to render with a message that names the class and what does not fit, and its Machines stay as they are. That is a failed render, not an API refusal, and it is the same for a pool written through the application API and for one written to its HelmRelease directly. The chart also refuses the four keys on a pool with a class, covering direct HelmRelease writes, as the stack already does.

Naming a class on an unmigrated pool does not render the pool anew by itself (Design item 8); the tenant sends a new `templateRevision` with it to have the pool rendered from the class. A class named through the application API on a pool that another HelmRelease renders lasts until that parent writes the HelmRelease again (Design item 6).

### 2. WorkerClass

`WorkerClass` is cluster-scoped in `cozystack.io/v1alpha1`, with this spec:

| Field | Content |
| --- | --- |
| `bootstrapProvider` | Required. The provider that joins the worker to its tenant control plane, such as `talos` or `kairos`. A string; the CRD has no list of providers. |
| `bootstrapConfig` | A free-form object in the format of that provider, like `parameters` of a StorageClass. |
| `infrastructureProvider` | Required. The substrate the class serves, with the values a pool's `substrate` takes: `kubevirt` and `proxmox` today. |
| `infrastructureConfig` | A free-form object in the format of that substrate. |

The shape follows the `IPAddressClass` of address-controller (`packages/system/address-controller`), which names a `provisioner` and carries free-form `parameters`. A class serves one substrate, so a hoster that runs workers on KubeVirt and on Proxmox publishes two classes. A provider outside this repository gets classes without a change to the CRD, and a bootstrap provider and an infrastructure provider that share a name do not collide, since each has its own field.

```yaml
apiVersion: cozystack.io/v1alpha1
kind: WorkerClass
metadata:
  name: talos-proxmox
spec:
  bootstrapProvider: talos
  bootstrapConfig:
    version: v1.13.12
    schematicID: ce4c980550dd2ab1b17bbf2b08801c7eb59418eafe8f279833297925d67c7515
    imageFactoryURL: https://factory.talos.dev
    installerRepository: factory.talos.dev/installer
    registryMirrors:
      docker.io:
        endpoints: ["https://mirror.example.org"]
    kernelModules:
    - name: nbd
  infrastructureProvider: proxmox
  infrastructureConfig:
    templateTags: [talos-v1.13.12]
```

The Talos `bootstrapConfig` takes `version`, `schematicID`, `imageFactoryURL`, `imageFactoryCA`, `installerRepository`, `registryMirrors`, `sysctls` and `kernelModules`. The KubeVirt `infrastructureConfig` takes `osImage` with one of `factory` or `builtin`, the image sources that the typed `substrates.kubevirt` carries in the stack before this design; the Proxmox one takes `templateTags`, a nonempty list. Absent optional keys mean empty, never a chart default, because a chart default read at render would change a pool's settings on a chart upgrade. Absent `kernelModules` means the automatic NVIDIA rule, whose module list ships with the chart.

**Checks at write.** Each provider ships a ValidatingAdmissionPolicy for its configuration, matched by the provider name in `matchConditions`. It checks the fields the provider requires, the patterns of their values and unknown keys at every level, on create and on every edit. A policy evaluates the class as stored, so it reads keys the CRD schema does not declare, which CEL rules inside the CRD cannot do for data kept by `x-kubernetes-preserve-unknown-fields`. A chart that ships its own policy has precedent, as the address-controller chart does (`packages/system/address-controller/charts/address-controller/templates/admission-policy.yaml`), though that policy guards a field of `ipaddressclaims` and checks no class parameters; no Cozystack chart checks class parameters with a policy yet. The Talos, KubeVirt and Proxmox policies ship with the `kubernetes-worker-classes` package and carry the rules of the typed CRD of the stack before this design (`api/workers/v1alpha1/workerclass_types.go` in #5500): `version`, `schematicID`, `imageFactoryURL` and `installerRepository` present, where `imageFactoryURL` may be empty for an image that is not imported from a factory, as the resolver of that stack allows (`internal/kubernetesworker/config/resolve.go`); the patterns of `installerRepository`, of a builtin image's version and schematic, and of kernel module names and parameters; and the size limits of `registryMirrors` and `sysctls`, which also keep a policy within its CEL cost budget. An error while a policy is evaluated refuses the write. A class whose provider ships no policy is stored unchecked, and a pool on it fails its render if the chart cannot use it.

The pool chart reads only keys it knows, and checks again at render every value it passes to a shell or into a resource name, as the chart on main already checks `talos.installerRepository` at render, so a class stored while no policy was in place cannot reach the reconcile Job unchecked.

**Mutable, plain names.** A class can be edited, and an edit changes no running worker: a pool takes the content of its class only when its templates are rendered anew (Design item 8), and until then the difference shows as held. A class can be deleted, and nothing holds it back. A pool that names a missing class fails its render and keeps its Machines, and creating the class again under the same name restores it. Tenants choose classes by name (Design item 3), so a name says what the class is for and carries no hash. The names `talos` and `kairos` belong to the classes the package renders. The one reserved prefix is `legacy-`, for the classes the migration creates and names after a digest of their spec (Design item 5); tenants cannot name them (Design item 1). The prefixes `talos-` and `kairos-`, which the stack reserves for generated names, are free for hoster classes (Rollout).

**What a class holds.** Classes are written by the hoster and by the package that renders the platform classes, and `legacy-` classes are created by the migration (Design item 5); a tenant cannot write them. A tenant who needs a module or a sysctl, for gVisor for example, asks the hoster to publish a class. Any tenant can name any class except a `legacy-` one (Design item 5), as with StorageClass, so a class is a choice the tenant makes, not one the hoster imposes. The class stays an OS profile: `infrastructureConfig` holds only the image reference for its substrate, such as a factory or builtin disk, template tags, or a cloud image by name or tag, never by provider ID. Endpoints, credentials, networks and sizes never go into a WorkerClass or into a `secretRef` on a tenant resource. They go into a separate cluster-scoped hoster object per site, with its Secret in a platform namespace, and never reach the tenant cluster. A pool selects the site through its existing `substrate` field: `kubevirt` and `proxmox` stay built-in sites, and any other value names a site object, whose type is the `infrastructureProvider` of the classes that serve it. No pool field is added; choosing the site through the class would multiply classes by sites. The Proxmox settings already on tenant resources, `proxmox.{network,pool,storage,dnsServers}` on the pool and `proxmox.{ccm,csi}.credentialsSecretName` on `Kubernetes`, and the single capmox Secret per installation predate this rule, and moving them is separate work.

### 3. Platform classes and the default class

The `kubernetes-worker-classes` package renders the platform Talos class, named `talos`, from `platform.talos` in its values, with `infrastructureProvider: kubevirt`. The keys `platform.talos` leaves unset come from the package's copy of the worker defaults, which a test keeps byte-equal to the pool chart's `files/worker-defaults.json`, as `internal/kubernetesworker/config/defaults_copy_test.go` in #5500 does for the copy it embeds. The class is an ordinary rendered object: a package upgrade that changes the defaults, or an operator who changes `platform.talos`, edits it in place, and the pools on it get the new content when they are rendered anew (Design item 8). The package renders it with `helm.sh/resource-policy: keep`, so removing or rolling back the package does not delete a class that pools name. Once #4911 lands, the package renders the `kairos` class as well (Design item 4).

A new pool gets its class from the installation default `kubernetesnodeses.workerClassName` in `applicationDefaults` of the platform Package, which the application API copies into a pool at creation when the request carries no `workerClassName`. The platform chart ships no such entry; the operator sets it. When neither the request nor the entry names a class, the policy of Design item 1 refuses the CREATE with a message that names the key. The entry is one value for every substrate: in an installation with KubeVirt and Proxmox workers, a pool on the substrate the default class does not serve names its class in the request, or its render fails with the mismatch. A value an installation default supplies is stored in the pool, so changing the entry changes later creates and no existing pool.

The values of the package and the platform default, for an air-gapped installation:

```yaml
apiVersion: cozystack.io/v1alpha1
kind: Package
metadata:
  name: cozystack.kubernetes-worker-classes
spec:
  variant: default
  components:
    kubernetes-worker-classes:
      values:
        platform:
          talos:
            imageFactoryURL: https://factory.example.org
            installerRepository: registry.example.org/siderolabs/installer
            registryMirrors:
              docker.io:
                endpoints: ["https://mirror.example.org"]
---
apiVersion: cozystack.io/v1alpha1
kind: Package
metadata:
  name: cozystack.cozystack-platform
spec:
  variant: isp-full
  components:
    platform:
      values:
        applicationDefaults:
          kubernetesnodeses:
            workerClassName: talos
```

**The pool form.** `workerClassName` carries `@x-cozystack-options {source: workerclass}`, and the options provider registry (`pkg/registry/core/option/providers.go`) gains a `workerclass` source next to `storageclass` and `instancetype`. It lists the name of every WorkerClass except the `legacy-` ones, which a tenant cannot name. This is the only way a tenant sees classes: tenant roles read options in their namespace, but they are bound per namespace and cannot grant a read of a cluster-scoped kind, and no ClusterRoleBinding of this design grants a tenant anything on WorkerClass, unlike the read of GPUClass, which `packages/system/cozystack-basics/templates/clusterroles.yaml` binds to every authenticated user. A tenant therefore cannot read a WorkerClass with `kubectl`, although the review assumed tenants see class names there, and the content of a class stays with the hoster.

**Changing the class of a pool** is an update that names another class. The pool is rendered anew from it (Design item 8) and rolls if its templates differ. The chart refuses a change of bootstrap provider on an existing pool, which it tells from the bootstrap template the MachineDeployment references: a pool changes its family by being replaced with a new pool.

### 4. Kairos

One `kairos` class serves every Kubernetes minor that Kairos workers support. Its `bootstrapConfig` carries `imageRepository`, and the pool chart composes the worker disk image as `<imageRepository>:<tag>`, where the tag is the one the chart carries for the pool's Kubernetes minor, the way the chart composes the Talos installer image as `<installerRepository>/<schematicID>:<version>`. A tenant raises the minor of a Kairos pool with its `version` alone, after its parent cluster, and keeps the class. A hoster's own image, such as one with a GPU driver, is another class with another repository that carries the same tags.

```yaml
apiVersion: cozystack.io/v1alpha1
kind: WorkerClass
metadata:
  name: kairos
spec:
  bootstrapProvider: kairos
  bootstrapConfig:
    imageRepository: registry.example.org/kairos
  infrastructureProvider: kubevirt
```

The package renders the `kairos` class from `platform.kairos.imageRepository`, which defaults to the repository Cozystack publishes its disks to. #4911 publishes a repository per minor today, such as `ghcr.io/cozystack/cozystack/kairos-worker-v1.35`, with a build tag, and names the exact image by digest in `packages/apps/kubernetes-nodes/images/kairos-worker-v1.35.tag`. Under this design the build publishes every minor into one repository, with a tag per minor and build.

A tag names one build and is never pushed again: a rebuilt disk gets a new tag, the build refuses to push a tag that exists, and the chart moves to the new tag in a release. A worker added to a pool later therefore boots the same bytes as the workers already there, although the reference carries no digest. A repository that lacks the tag the chart composes fails when the first worker pulls the image, not at render. The Kairos rules of the stack stay and are checked at render: KubeVirt only, Kubernetes v1.35 or later, at most one SSH key, no `gpus`.

### 5. Migration

The migration moves an existing pool onto a class with one write to its HelmRelease. A post-upgrade hook of the pool chart runs it, so it runs for every classless pool in every variant right after the class-aware chart has rendered that pool, and nobody has to run anything. A pool can be moved only once the class-aware chart has rendered it: removing OS keys from a pool that an older chart still reads would make that chart render the pool from its defaults.

**The hook.** The chart renders the hook while `.Values.workerClassName` is empty and adds no `lookup` to decide it. Helm runs a post-upgrade hook after it has applied the release's manifests, so the Job finds the pool's MachineDeployment as the class-aware chart has just rendered it, with what that chart records there (Design item 8). The hook is a ServiceAccount, a Role, a RoleBinding, a ClusterRoleBinding and a Job, laid out like `packages/apps/kubernetes/templates/monitoring-agents-removal.yaml` on main:

- The Role grants `get` and `patch` on the pool's own HelmRelease and `get` on its own MachineDeployment, by `resourceNames`.
- Creating a `legacy-` class needs `create`, and reusing one needs `get`, on `workerclasses`, which are cluster-scoped, and a RoleBinding grants nothing on a cluster-scoped resource. The `kubernetes-worker-classes` package ships a ClusterRole with these two verbs on `workerclasses` and nothing else, and the pool chart renders a ClusterRoleBinding of it to the hook's ServiceAccount, named after the pool's namespace and release. The pool chart on main binds a ClusterRole to the ServiceAccount of its reconcile Job the same way (`packages/apps/kubernetes-nodes/templates/talos-reconcile-job.yaml`), and the application API names no service account on the HelmReleases it writes (`pkg/registry/apps/application/rest.go`), so helm-controller applies such a binding with its own identity. The tenant chart cannot render this binding instead: per tenant namespace it would have to name the ServiceAccounts of pools it does not know, or every ServiceAccount of the namespace, and it would carry one application in the platform's tenant code. Why the binding gives the tenant nothing is in Security.
- The Job's image and command come from files of the chart (`images/kubectl.tag` and a script under `files/`) and from no key of the values that a tenant can send.
- The ServiceAccount, the Role and both bindings carry `before-hook-creation,hook-succeeded`, as in `monitoring-agents-removal.yaml`, so Helm replaces one left from an earlier run and deletes them when the hook succeeds. It keeps the Job, so its output, which names the class it set or the reason it did not move the pool, can be read. The next run of the hook replaces it, and Helm deletes no hook object on uninstall, so the last Job of a pool stays in its namespace.

Which HelmReleases:

| A `kubernetes-nodes` HelmRelease | Outcome |
| --- | --- |
| is rendered by another HelmRelease, which shows in the Flux origin label `helm.toolkit.fluxcd.io/name` | Skipped before every check, whatever it stores (Design item 6). The chart does not look its HelmRelease up, so the hook runs and skips such a pool on every upgrade. |
| carries no `apps.cozystack.io/application.kind=KubernetesNodes` label | Skipped: the application API does not write it. A GitOps tool or another writer that applies the HelmRelease itself would put the four keys back and drop the class on its next sync, which runs the hook again, and the two would loop. Through the application API the pool policy refuses an update that drops the class (open question 4). |
| carries the `workerclasses.cozystack.io/migration-hold` annotation | Skipped: the restore tool moved the pool back before a rollback (Upgrade and rollback compatibility). |
| has a `workerClassName` | Skipped: it has a class. |
| any other | Moved when every condition below holds, skipped with the reason otherwise. |

| Condition | Why |
| --- | --- |
| The names of the templates the chart would render now, which it records on the MachineDeployment (Design item 8), are the ones the MachineDeployment references. | The pool runs what its values say. Otherwise a change is held, and a class taken from the values would not describe what the pool runs. |
| No OS key reaches the pool through `valuesFrom` (open question 3). | The migration removes OS keys from the inline values only. |
| The MachineDeployment carries the class spec the chart recorded (Design item 8). | The class comes from that spec (below). |

The Job does not wait for the HelmRelease to be Ready, which it is not while the action that runs the hook is in progress. Through the application API, the four keys it removes are the ones that render was made from: they cannot change on an unmigrated pool (Design item 1), and a class named in the meantime makes the Job skip the pool. A direct write of the four keys that lands during that action is removed with them.

**The class.** For a pool without a class, the class-aware chart records on the MachineDeployment the spec of the class that reproduces its render: the Talos `bootstrapConfig` and the `infrastructureConfig` resolved from the stored OS fields and the chart defaults, with `kernelModules` only if the pool set a list. The migration takes that spec as recorded and resolves nothing itself, so it needs neither the chart defaults of that release nor a resolver of its own:

| The recorded spec | Class |
| --- | --- |
| equals the spec of `talos` | `talos` |
| differs from it | `legacy-` followed by a digest of the spec. The Job gets the class of that name, reuses it when its spec is equal, creates it when it is missing, and skips the pool, with the reason, when the class has another spec. |

Pools with equal settings share one `legacy-` class, so a name carries no tenant or pool name. Since the name follows from the spec, finding the class takes a `get` and no `list`, and when the hooks of two pools with equal settings create it at the same moment, the one whose `create` finds it already there reuses it.

**The write.** The Job makes one write to `spec.values` of the HelmRelease, conditional on the `resourceVersion` it read: it sets `workerClassName` and removes the four keys. It writes nothing else, no `templateRevision`, `version` or `substrate`. On a conflict it writes nothing and exits, and the hook tries again on the next upgrade. It writes the HelmRelease and not the application, so the pool policy of Design item 1, which refuses a `legacy-` class, does not see the write.

The write changes the HelmRelease whose Helm action is running the hook. helm-controller finishes that action and then reconciles the new generation, which renders the pool with its class and without the four keys, as the chart requires of a pool with a class (Design item 1). That render keeps the pool's templates by Design item 8: the input digest leaves out the class and the four keys, and a class named on a pool whose MachineDeployment records none is not a trigger. Since the class equals the spec recorded on the MachineDeployment, the names of the templates the chart would render from it are the ones the MachineDeployment references, so the pool is not held either, and the class name reaches the MachineDeployment only as an annotation. A pool that stores no `version` keeps taking the chart default minor (Design item 8). Besides the pool's own writer, the migration and the restore tool before a rollback (Upgrade and rollback compatibility) are the only writers of a pool's spec in this design. The migration pins no value equal to a chart default; the restore tool writes back defaults too. Through the application API, a later update that leaves out the class written here is refused (open question 4).

**Skips and failures.** A skipped pool stays without a class and keeps its templates. Its hook runs again on each upgrade of its release while it has no class, and moves it once the reason is gone. The Job exits successfully whatever it finds, an API error included, and writes the reason to its output: a failing hook would fail the pool's own Helm action, for a move that can wait for the next upgrade. A class created by a run that ended before its write is reused by the next run, by its name and spec.

### 6. Pools rendered by another HelmRelease

The migration never touches a HelmRelease rendered by another HelmRelease, whatever it stores. Such a pool stays without a class and keeps the templates it has (Design item 8): a changed Talos default no longer rolls it, as it did before this design, while a changed default of another field that feeds a template still renders it anew. ComputePlane pools are of this kind: the module writes them without OS settings, and their HelmReleases carry the Flux origin label. An edit of a node group that changes a field feeding a template changes the stored values of that pool, which renders it anew (Design item 8), with the chart defaults of the installed release. The module also passes a `templateRevision` on to each pool: the one its writer set for the node group, joined with one set for the whole ComputePlane, and both empty give an empty revision, so a new release of the module asks for nothing. Changing one of them renders that pool, or every pool of the ComputePlane, anew without another edit. A ComputePlane pool gets no class: the module writes none, and a class named through the application API lasts until the module writes the HelmRelease again. Standing limit: the package's `platform.talos` does not reach these pools, as installation defaults do not reach HelmReleases a parent chart writes.

A pool that stores no OS settings and is not rendered by another HelmRelease is migrated like any other (Design item 5), onto the class of the chart defaults it renders: `talos` when the platform settings equal those defaults, otherwise a `legacy-` class, so platform mirrors or a CA do not change its render.

### 7. OS keys in installation defaults

The platform Talos profile is `platform.talos` in the values of the `cozystack.kubernetes-worker-classes` Package. The platform chart neither reads nor checks worker-class settings.

Installation defaults shipped in v1.8.0, and the example in its platform values is a `kubernetesnodeses.talos` block with a factory URL and registry mirrors, so installations that set OS keys there may exist. Under this design those keys are not in the KubernetesNodes schema. The application API validates the entry against the schema and refuses keys the schema does not declare, although it stores such keys in a pool's spec (Design item 1); on such an error it applies no installation default for the resource and creates the application with a warning (`pkg/registry/apps/application/rest.go`). While the entry sets an OS key, a CREATE that names no class therefore gets no `workerClassName` from the entry either, and the policy of Design item 1 refuses it; the message names the four keys, says that an entry setting one of them is skipped as a whole, and that Talos settings belong in the package's `platform.talos` and the others in a hoster class. A CREATE that names its class is created with the warning and without any default of the entry, neutral ones included; it takes its OS settings from its class. Nothing is converted automatically: the values of the Package belong to the operator.

Pools that exist are not affected, because installation defaults apply on CREATE only. A value an installation default copied into a pool at its creation is stored in that pool and migrates with it (Design item 5). Platform values are never rewritten; installation defaults code is unchanged.

### 8. Templates of an existing pool

The pool chart renders new bootstrap and machine templates for an existing pool only on the triggers in the table below: a changed field that feeds a template, a changed class, or a new revision. This is what meets the first goal, and it holds for every pool: with a class or without one, written through the application API, directly, or by another HelmRelease. No controller and no webhook takes part: the chart decides from what it reads.

For a pool with a class the chart of the stack already reads the live MachineDeployment, and for every pool it already emits again, from their live spec, the machine templates a MachineSet still references. It now reads the MachineDeployment of every pool through that `lookup`, and reads nothing else to decide:

| The pool | Templates |
| --- | --- |
| has no MachineDeployment | Rendered: from its class, or from the stored OS fields and the chart defaults when it has none. |
| has one that records neither a revision nor an input digest | Kept, and the chart records the pool's current revision and input digest. An earlier chart rendered this MachineDeployment, on a first upgrade or on one after a rollback. |
| has one that records a revision other than the pool's `templateRevision` | Rendered, as above. The pool's writer asked for new templates. |
| has one that records an input digest other than the one the chart computes now | Rendered, as above. A value a template is rendered from changed: the pool's own, or the chart default of one it does not set. |
| has one that records a class, while the pool names another | Rendered, as above. The pool moved to another class. A class named on a pool whose MachineDeployment records none does not count, since that is the migration's write or a tenant's move of an unmigrated pool (Design item 1), and neither does a class removed from a pool. |
| any other | Kept. The MachineDeployment keeps its bootstrap and infrastructure references and its Kubernetes version, the machine template it references is emitted again from its live spec, and the bootstrap template keeps its content apart from the run-time values below. |

The chart records the revision and the input digest in annotations on the MachineDeployment whenever it renders templates, and the class on every render, as #5500 already does in `workerclasses.cozystack.io/class`. A render that keeps the templates writes the recorded revision and digest again from the live MachineDeployment, because Helm removes an annotation that the new manifest leaves out. The input digest is a SHA-256 the chart computes at render from `.Values`, over the fields of the pool that feed a template. `.Values` holds the chart defaults merged under the pool's values, so a release that changes the default of such a field changes the digest of every pool that does not set it. The application API fills the schema defaults into the spec it returns and an update writes that spec back (`applySpecDefaults` in `pkg/registry/apps/application`), so a pool updated through the API stores such fields, and a changed default reaches the pools never updated that way and the pools a parent HelmRelease writes; the default Kubernetes minor is such a field, and a release that moves it says so in its notes. The platform configuration under `_cluster` and `_namespace` is not a field of the pool and stays out of the digest (below). A field feeds a template unless the chart renders it only elsewhere, such as replica bounds, the rollout strategy, health checks and autoscaler settings, which the chart renders from the values on every release, as before. The chart holds the list of the fields that feed no template, a field it does not know counts as feeding one, and a test pins the list against the templates. The digest leaves out `templateRevision`, `workerClassName`, which has its own row, and the four OS keys: removing them is the migration's write, the policy of Design item 1 keeps them from changing through the application API on a pool that still has them, and a direct writer's change to them shows as held until the pool is rendered anew.

`templateRevision` is a string field of the pool with no meaning beyond being equal or not. An absent value and an empty one are the same value.

| Writer | How it asks for new templates |
| --- | --- |
| The application API | Stores what the client sends. A change to a field that feeds a template other than the four OS keys, or to the class, asks by itself, since it changes the digest or the class the chart compares. A client sends a new `templateRevision` to have a pool rendered anew by the installed chart without another change, for example to apply an edit of its class or a class it named on an unmigrated pool. |
| The migration | Never: its write does not ask for new templates (Design item 5). |
| The ComputePlane module | Design item 6. |
| Another direct HelmRelease writer, such as a GitOps tool | As through the application API: a change to a field that feeds a template other than the four OS keys, or to the class, asks by itself, and a new revision asks without one. |

The bootstrap template also carries values that are not settings of the pool but facts the reconcile Job reads when it runs: the address of the control plane, the cluster's certificate authorities, tokens and secrets, and its DNS address. They are not part of the template's name, and the Job replaces the template under the same name when one of them changes, as on main. That stays so for a pool that keeps its templates: the Job takes the content of the live template and replaces in it every value it substitutes at run time, and nothing else. The content of a live template came from earlier values of the pool and is data to the Job: on its way back it passes through no shell expansion.

Values the pool chart takes from the platform configuration and renders into a template, such as the scheduling settings of worker VMs and the cluster domain, are kept like every other input. An operator who changes one applies it to an existing pool the way that pool's writer asks for new templates: with a new `templateRevision`, and for a ComputePlane pool through the revision of its node group. There is no installation-wide switch for it.

There is no roll epoch (open question 1): a release renders a pool anew only through a changed chart default the pool relies on. What a pool that keeps its templates does not get: an edit of its class, a changed Talos default, Talos release or NVIDIA module list, a changed way the chart renders a template, new Kubernetes patch releases, and a new Kubernetes minor it sets itself, until one of the rows above applies. A pool that stores no `version` stays on the minor it runs until it is rendered anew. That is the cost of the first goal, and it has to be visible. The chart records on every MachineDeployment the names of the templates it would render now for the Kubernetes release that MachineDeployment runs, so that a moved version map alone does not count as a difference, and the Kubernetes minor the pool's values ask for: the stored `version`, or the chart default for a pool that stores none. Where the names differ from the ones the MachineDeployment references, or that minor is not the one it runs, the pool's templates are held, and the chart writes that, with what differs, into an annotation on the MachineDeployment (open question 2). A pool that is behind only by a patch release of the version map is not reported: that shows in the version of its MachineDeployment alone. For a pool without a class the chart also records the class spec that reproduces its render, which the migration reads (Design item 5).

Known limits:

- A template name ends in the first six hex characters of a SHA-256 of the rendered template, as on main today. Equal names stand for equal templates with 24 bits, here and in the migration's check.
- The first render of a pool by this chart only records, on a first upgrade and on one after a rollback. A change admitted before it and not yet rendered by the previous chart is therefore not applied by it, and shows as held until the pool is rendered anew.
- A pool whose bootstrap or machine template was deleted while its MachineDeployment still references it cannot create Machines. The chart does not make the template up from other settings; the pool gets working templates when they are rendered anew.
- The chart reads the MachineDeployment through `lookup`. A render without a cluster, such as `helm template`, sees none and renders every pool as new.
- The annotations of an object are limited in total size by the API server. A pool whose recorded class spec does not fit, which a large `imageFactoryCA` can cause, records none, and the migration skips it.

## What this changes in application-defaults

The default class of a new pool is an entry of the installation defaults, `kubernetesnodeses.workerClassName` (Design item 3), so this design uses the mechanism for one key rather than leaving it.

Superseded passages:

- Configuration, the `kubernetesnodeses.talos` block; "Example: tenant Talos workers", all three paragraphs (settings move to `platform.talos` in the values of the `kubernetes-worker-classes` package).
- Merge rules, the worker-pool sentences "such as `osImage.builtin` and `osImage.factory` of a worker pool" and the one about a pool's map of registry mirrors, and merge cases 15 to 18 and 22, which keep their meaning for the merge mechanism but no longer describe the KubernetesNodes schema.
- Upgrade and rollback compatibility, "No migration rewrites existing HelmRelease values" (for `KubernetesNodes`); Testing, the KubernetesNodes render tests of stored factory URLs, installer repositories and mirrors.

## What this changes in kairos-tenant-worker-pools

Two compromises under which cozystack/community#115 was approved are withdrawn: tenant OS overrides in [decision 0001 of kairos-tenant-worker-pools](../kairos-tenant-worker-pools/decisions/0001-worker-pools-carry-no-os-settings.md), and the later migration stage. Decision 0001 is accepted. [Decision 0002 of kairos-tenant-worker-pools](../kairos-tenant-worker-pools/decisions/0002-existing-pools-move-onto-a-class-through-a-post-upgrade-hook-of-the-pool-chart.md) records how existing pools migrate.

This design replaces kairos-tenant-worker-pools on six points, wherever its text states them; everything else in it stands:

1. Tenant OS settings: the pool tier of the resolution order, OS overrides of any kind, and Talos fields kept on pools as inputs (Design item 1).
2. Migration: a post-upgrade hook of the pool chart moves existing pools onto classes once the class-aware chart has rendered them, instead of a later, separate stage with machinery of its own; the class-aware chart ships before Kairos; a client adds a class to an existing pool only as an explicit move (Design items 1 and 5).
3. Class objects and the default: there are no informational built-in objects; `talos` and `kairos` are complete classes the worker classes package renders and pools read like any other, and the default for new pools is the installation default `kubernetesnodeses.workerClassName` instead of a platform value delivered to the package (Design item 3).
4. Class model and admission: a class names a bootstrap provider and an infrastructure provider with free-form configurations, serves one substrate, is mutable and carries no finalizer; there is no controller and no admission webhook, and admission is a ValidatingAdmissionPolicy per provider and one for pools (Design items 1 and 2).
5. Kairos images: a Kairos class names an image repository, not a fixed image pinned by digest with its Kubernetes version; the chart composes the image from the repository and the tag it carries for the pool's minor, and tags are never pushed again (Design item 4).
6. Legacy render: the class-aware chart keeps the templates and Machines of every existing pool, but adds annotations to its MachineDeployment, including pools that never migrate (Design item 8).

The passages below are the ones found; where the list misses one, the six points decide.

Superseded passages:

- Point 1: Title, "and tenant OS settings"; Overview, third paragraph (tenant overrides); Goals, "Preserve supported tenant Talos choices"; §1, the factory source resolved "from supported pool overrides"; §2 table, "UPDATE selecting another class" row ("OS-specific overrides"); §3, pool overrides of `talos.*`, `kernelModules`, `osImage`, `proxmox.templateTags` in the resolution order and the pool-choice table, and "The existing Talos field names are retained as explicitly Talos-specific inputs during the first stage"; §4, the overriding Talos example and the tenant controls of a pool without a class; User-facing changes, "baseline plus the supported tenant overrides" and "Existing classless pools retain every current Talos field and their legacy render"; Upgrade, "preserve tenant overrides" and "not a ban on these field inputs"; Security, "Tenant overrides are limited to supported pool settings" and "A tenant-supplied CA for its disk import"; Testing, "Classified Talos baseline plus tenant overrides..." and "partial Talos overrides"; Rollout step 3, "classified Talos baselines/overrides", and step 4, "supported tenant configuration".
- Point 2: Overview, fourth paragraph ("remains a required subsequent stage"); Goals, "Deliver a later, separate migration"; Upgrade, Required later migration, "remains a required delivery stage" and the second paragraph, since the step ships with the class-aware chart and is designed here; Rollout step 4, "Deliver the mandatory existing-Talos migration as a separate stage".
- Point 3: §1, the built-ins paragraph; §2, "The initial platform default is `talos`, chosen by a platform value delivered to the package" and the table row "CREATE without a class"; §4, "Omitting `workerClassName` from a new API CREATE selects the platform default"; Upgrade, "Built-in informational class objects may be removed with their owning package and later recreated"; Failure and edge cases, "New CREATE omits class: platform default is persisted by MWC", since a CREATE without a class is refused; Rollout step 2, "platform default initially `talos`".
- Point 4: Overview, second paragraph, "including its CRD, controller and admission webhooks"; §1, "Its `spec` is immutable as a whole, enforced by CEL" and "A hoster publishes another class for another fixed image instead of editing an object used by several tenants"; §1, the package paragraph's "finalizer controller, MutatingWebhookConfiguration, ValidatingWebhookConfiguration, webhook Service, credentials"; §1, both WorkerClass examples and the paragraph after them on `bootstrap`, `image` and Talos sources per substrate, which take the shape of Design item 2; §1, "Class deletion" and the finalizer sentences of the paragraph after it; §2, the rows of the table that describe the mutating and validating webhooks and the paragraphs on the webhooks and their availability; Upgrade, "A custom class deleted after its finalizer controller is gone remains Terminating"; Failure and edge cases, "Deleting a referenced class: it stays Terminating"; Testing, the finalizer tests; Rollout step 2, "CRD/controller/MWC/VWC".
- Point 5: §1, "`image` describes a fixed Kairos container disk and its exact Kubernetes version"; §3, the Kairos row of the class table ("Select the class's fixed `image`, or the platform disk for the pool minor when `image` is absent") and "A pool on a fixed Kairos image must choose the image's minor"; §6, "A fixed custom class names a public disk by digest and its exact Kubernetes version", "A custom-image patch upgrade means selecting the class carrying the new image; a minor upgrade changes the pool minor and matching class together", and "such a rebuild rolls pools on platform Kairos images": a rebuilt disk gets a new tag, and existing pools keep their templates (Design items 4 and 8).
- Point 6: §4, "An upgrade that only adds this feature must leave the manifests and template hashes of such a pool unchanged"; Testing, "The class feature alone changes no legacy manifests or hashes" and "ComputePlane renders its existing legacy Talos shape".
- Alternatives, "Hoster owns every Talos choice" is now the design. Open question 2 ("built-ins are unaffected") and open question 4 ("a platform value chooses the default, initially `talos`") are answered by points 3 and 4. Open question 3 (tenant class discovery) is answered by the `workerclass` options source, which lists class names and no content (Design item 3). Open question 12 (generated classes after their source disappears) no longer applies: there are no generated classes, and a `legacy-` class carries no tenant binding. Open question 14 (rollback and re-upgrade) is answered by the rollback text in Upgrade and rollback compatibility. Open question 15 (removing stored copies without exposing an old chart) is answered by Design item 5, which touches a pool only after the class-aware chart has rendered it. Open question 16 (variants without the platform hook) is answered by Design item 5: the hook of the pool chart runs in every variant.

## Requirements this design changes

Four requirements from the sibling proposals change. No roll when an installation default changes (application-defaults) holds, because a pool stores installation defaults at its creation and its templates are rendered anew only on the triggers of Design item 8; a changed Talos default reaches new pools through the platform class and an existing pool when it is rendered anew. Precedence of pool over class over platform (kairos-tenant-worker-pools) gives up the pool tier deliberately, because the class is the whole OS profile. Legacy pools render unchanged (kairos-tenant-worker-pools) through identical template names at migration; pools rendered by another HelmRelease and pools the migration does not move stay on the classless path (Design items 5 and 6). Air-gapped Talos and Kairos pools without per-pool repetition (cozystack/cozystack#3950 and kairos-tenant-worker-pools) are served by the package's `platform.talos` and the `imageRepository` of a Kairos class; Kairos in-guest mirrors stay out of scope.

## User-facing changes

| Stage | What happens to a pool |
| --- | --- |
| Create | The pool names a class, or gets the one the installation default names; of OS settings it stores only `workerClassName`. A CREATE with neither is refused. A pool that does not fit its class is created and fails its render. |
| Platform upgrade | Existing pools keep their templates (Design item 8), unless a later release changes the chart default of a non-OS field that feeds a template, such as the default Kubernetes minor, and the pool does not set it. Changed platform settings or Talos defaults edit the `talos` class in place: new pools get them, existing ones when they are rendered anew. |
| Migration | Once the class-aware chart has rendered the pools, the hook of the pool chart moves existing pools onto `talos` or a `legacy-` class without a roll (Design item 5). A pool it skips keeps its templates and stays without a class. |
| Update | A change from one class to another or to a field that feeds a template renders the pool anew and rolls it if its templates differ; a new `templateRevision` does the same without another change (Design item 8). |
| Edit class | Nothing rolls. The pools on the class get the new content when they are rendered anew, and show as held until then. |
| Delete class | Nothing holds a class back. Pools that name it fail their render and keep their Machines until a class with that name exists again. |
| Roll back | Below the class-aware chart, the operator takes `workerClassName` out of the installation defaults entry and puts the OS keys back, removes Kairos pools, and the restore tool writes the settings of each classed pool, taken from its live templates, back into the old fields and holds the migration of that pool. |

A pool that names a hoster class, after an update that asked for new templates:

```yaml
apiVersion: apps.cozystack.io/v1alpha1
kind: KubernetesNodes
metadata:
  name: dev-md0
  namespace: tenant-example
spec:
  cluster: dev
  version: v1.35
  workerClassName: gvisor
  templateRevision: "2"
  minReplicas: 1
  maxReplicas: 3
```

A pool shows the class it was created with, whether the request named it or the installation default did. A client that edits pools sends back the stored class; sending another name moves the pool. A migrated pool on a `legacy-` class reaches the platform settings through an update that names `talos`, which renders it anew and rolls it if its templates differ. There is no pinning of the Kubernetes version: a pool that stores no `version` stays on the minor it runs until it is rendered anew, then takes the chart default. Raising the minor of a pool that stores one is an update with the new `version`. If the Talos release of the pool's class does not support that version, the render fails and names the class, the Talos release and the version, until the update also names a class that supports it.

## Upgrade and rollback compatibility

The release with the class-aware chart brings the CRD, the `kubernetes-worker-classes` package with the `talos` class and the admission policies, and the class-aware pool chart. Existing pools keep their templates: the first render of each by the new chart records and changes nothing (Design item 8). A new pool needs a class, so once the upgrade has finished and the application API serves the new schema, the operator sets `kubernetesnodeses.workerClassName` in installation defaults and moves any OS keys out of that entry into `platform.talos` or a hoster class (Design item 7); the previous schema does not declare `workerClassName`, and an entry with a key the schema does not declare is skipped as a whole. An unmigrated pool keeps rendering from its stored OS fields when it is rendered anew. A changed Talos default no longer rolls any existing pool, including a HelmRelease that a GitOps tool or an operator writes directly and a node group of a ComputePlane; a changed field of their own still renders them anew (Design item 8). Nothing pins the Kubernetes version: a pool that stores no `version` stays on the minor it runs until it is rendered anew, then takes the chart default.

The hook of Design item 5 moves pools once the class-aware chart has rendered them, and a pool it skips moves on a later upgrade of its release once the reason is gone; nobody runs a command. Pools it has moved need nothing on a rollback that stays on a release with the class-aware chart: that chart renders classed pools, and the classes stay.

Before a rollback below the class-aware chart, remove `workerClassName` from the `kubernetesnodeses` installation defaults entry and put back the OS keys that Design item 7 made the operator move out: the previous version reads them there, and its schema does not declare `workerClassName`, so an entry that kept it would be skipped as a whole (Design item 7). Then remove Kairos pools and run the stack's restore tool (`cmd/workerclass-restore`). It writes the settings of each classed pool back into the old fields, removes its `workerClassName` and sets `workerclasses.cozystack.io/migration-hold` on its HelmRelease, as it does in #5500: the class-aware chart renders the restored pool before the rollback reaches it, and without the hold its hook would move the pool back onto a class (Design item 5). Values equal to the previous chart's defaults are written too (Design item 5). It takes the settings from the pool's live templates and the image factory CA from the ConfigMap its machine template names, not from its class, because the class may have been edited since the pool was rendered; a module list read from a live template is written back only when the previous chart's automatic NVIDIA rule gives the pool another one, and before it writes it proves for each pool that the previous chart renders the same template names, as the tool already does. After the rollback, whoever writes a ComputePlane removes the `templateRevision` values set on it and on its node groups. The previous module ignores them, so removing them then changes nothing. Left in place, they reach the pools on the next upgrade, and a pool that the new chart renders before the module passes them on has by then recorded an empty revision and is rendered anew.

On a second upgrade after such a rollback, the class-aware chart records again and keeps the templates, and restored pools stay without a class while they carry the hold. The operator removes it.

The legacy path stays: pools rendered by another HelmRelease and pools the migration has not moved keep rendering without a class, and removing that path is not part of this design. A rollback and the removal of the worker package delete no class: the CRD carries `helm.sh/resource-policy: keep`, as in #5500, and so does the `talos` class.

## Security

This design adds no long-running component and no admission webhook. The controller of the stack before this design goes, and with it its cluster-wide `patch` on HelmReleases and its reads of every HelmRelease and of every Secret named `cozystack-values`, and so does the admission policy on its writes that the previous revision of this proposal required.

WorkerClass is cluster-scoped. Classes are written by the hoster and by the package that renders the platform classes, and `legacy-` classes are created by the migration hook (below); a tenant cannot write them. A class names image sources and OS settings, never credentials (Design item 2), so naming one gives a tenant nothing secret.

Admission is ValidatingAdmissionPolicy: one per provider on WorkerClass writes, and the pool policy of Design item 1 on the application API. They run in the API servers, so no pod of this design has to be up for a write to be checked. An error while a policy is evaluated refuses the write. A direct HelmRelease writer bypasses the pool policy; whoever can write a HelmRelease can already install any workload through Flux, and the chart checks the class at render on that path too.

Tenant inputs are `workerClassName` and `templateRevision`. A tenant can name any class except a `legacy-` one, which may carry another tenant's reachability settings, such as registry mirrors or a CA of its own; the pool policy refuses a new reference to one, and the options source does not list them. A tenant reads class names through that source and no class object (Design item 3). A `templateRevision` renders anew only the tenant's own pool.

The pool chart reads through `lookup` the WorkerClass a pool names and the pool's MachineDeployment, both of which the chart of the stack already reads. The free-form configuration reaches templates and the reconcile Job only through keys the chart knows, and the chart checks at render every value it passes to a shell or into a resource name (Design item 2). The content of a live template is data to the reconcile Job and passes through no shell expansion (Design item 8).

The migration hook (Design item 5) runs in the pool's namespace with rights a tenant does not hold: `get` and `patch` on the pool's own HelmRelease and `get` on its own MachineDeployment, through a Role by `resourceNames`, and `get` and `create` on `workerclasses`, through the ClusterRole the `kubernetes-worker-classes` package ships and a ClusterRoleBinding the pool chart renders to the hook's ServiceAccount. Helm deletes both bindings when the hook succeeds. Without `update`, `patch`, `delete` or `list` on classes, the Job can neither change nor remove a class, nor enumerate them. The binding gives the tenant nothing:

- The tenant cannot run code under that identity. The tenant roles (`packages/system/cozystack-basics/templates/clusterroles.yaml` and the ClusterRoles other packages aggregate into them, bound in each tenant namespace by `packages/apps/tenant/templates/tenant.yaml`) grant no `create` on pods, Jobs or other workloads, nothing on `pods/exec`, `pods/attach` or `pods/ephemeralcontainers`, and nothing on `serviceaccounts/token`, so a tenant can neither start a pod as the hook's ServiceAccount, nor reach into the running one, nor mint a token for it. That covers the Role's `patch` on the pool's HelmRelease as much as the ClusterRoleBinding.
- The Job's identity, image and command come from the chart the platform ships: the chart names the ServiceAccount, the Role and the bindings after the release and reads the image and the script from its own files and from no key a tenant can send (Design item 5). The application API stores keys the schema does not declare (Design item 1) and refuses only top-level keys that start with `_` (`validateNoInternalKeys` in `pkg/registry/apps/application/rest.go`), where the platform configuration lives. The binding always names the same ClusterRole and a hook's ServiceAccount.
- What the tenant controls is the class spec alone, and that is its own pool's spec as the chart recorded it, from the OS fields the pool already stores and renders. The Job handles that spec as data, through no shell expansion, as the reconcile Job handles the content of a live template (Design item 8). The provider policy checks the class when the Job creates it, as on any class write. The class is named `legacy-` followed by a digest of that spec, which a tenant cannot name through the application API and the options source does not list, and only a pool with the same spec reuses it, so that pool gets an equal class.

Resolving `valuesFrom` references would make the migration read Secrets that pools reference (open question 3).

## Failure and edge cases

- A pool that names a missing class, a class whose bootstrap provider the chart does not render, or one whose `infrastructureProvider` differs from the pool's `substrate`: the render fails with a message that names the class and the mismatch, and the pool keeps its Machines; the application API has stored the pool. The same holds for a configuration the chart cannot use, which only a class without a policy can carry, and for a class whose Talos release does not support the pool's Kubernetes version.
- A class deleted while pools name it: their next render fails and they keep their Machines. Creating the class again under the same name restores them.
- A class edited: nothing changes until each pool on it is rendered anew, and until then those pools show as held.
- A pool whose templates are held works and scales on the templates it has. A pending change is applied when the pool is rendered anew (Design item 8).
- An installation without `kubernetesnodeses.workerClassName`, or whose entry still sets an OS key: a CREATE that names no class is refused (Design items 3 and 7).
- A pool created without a class on a substrate the default class does not serve: it fails its render with the substrate mismatch, and its tenant names a class for its substrate.
- A `kubernetes-nodes` HelmRelease without the `apps.cozystack.io/application.kind=KubernetesNodes` label: the migration skips it. If it stores OS fields, it keeps rendering them when it is rendered anew; either way it keeps its templates.
- A pool the migration skips, because the templates the chart would render differ from the ones it references, OS keys reach it through `valuesFrom`, its MachineDeployment carries no recorded class spec, or a `legacy-` class of the name its spec gives has another spec: the Job's output gives the reason, and the pool stays without a class and keeps its templates. Its tenant moves it by naming a class, or a later upgrade of its release moves it once the reason is gone (Design item 5).
- A Job that ends after it has created a class and before its write: the next run of the hook finds that class by its name and reuses it.
- A hook Job that cannot run, for example because its image cannot be pulled or the namespace quota has no room for it: the pool's Helm action fails after the pool's manifests are applied, and helm-controller retries it, since the application API, like the ComputePlane module, sets `RetryOnFailure` on the HelmReleases it writes. A pool the hook never moves, such as a ComputePlane pool, runs the hook on every upgrade, so this can happen to it on any of them.
- Proxmox pools need a hoster class with `infrastructureProvider: proxmox` and `templateTags`. The platform class serves KubeVirt only, so platform registry mirrors and a platform CA reach Proxmox workers only if the hoster puts them into that class. A template is tied to the class's Talos release only when one of its tags has the `talos-vX.Y.Z` form, and only by that check; a template without such a tag is not tied at all, its schematic is not checked, and a missing template surfaces when capmox clones it. Building and tagging templates stays with the hoster, and this design adds no tooling for it.
- A Kairos repository without the tag the chart composes for a minor: the first worker of a pool on that minor fails to pull its disk. A hoster repository that pushes a tag again breaks the promise of Design item 4 for its own class: a worker added later boots other bytes than the workers already there.
- An upgrade window: a pool created through the application API with a class while the previous chart still renders it renders with that chart, which ignores `workerClassName`. The class-aware chart then keeps the templates the previous chart rendered, so the pool does not roll, and if its class describes other templates they show as held until the pool is rendered anew (Design item 8).

## Testing

- Admission policies, against a real API server: the Talos policy refuses a missing required field, a value outside each pattern, an unknown key at every level of `bootstrapConfig`, inside `registryMirrors` entries and `kernelModules` items included, and a map over its size limit, and admits a complete class, on create and on edit; the KubeVirt and Proxmox policies do the same for `infrastructureConfig`; a policy of one provider does not match a class of another. The pool policy: each row of the table in Design item 1 through the application API, after installation defaults, including a CREATE whose class comes only from the installation default and one refused because the entry still sets an OS key.
- The pool chart, for Design items 1, 2 and 8, which the implementation has to prove: the render fails for a missing class, an unknown bootstrap provider, a substrate mismatch, a change of bootstrap provider and an OS key on a classed pool, and for a value outside a pattern in a class stored without a policy. With a live MachineDeployment and no request, a changed Talos default, a changed NVIDIA module list, an edited class and a changed template body each leave the bootstrap and infrastructure references, the Kubernetes version and the emitted machine template as they were, and the reconcile Job changes nothing in the existing TalosConfigTemplate but a run-time value that changed. A new revision renders new templates; a changed field that feeds a template renders them, whether the pool changed it or a changed chart default changed it for a pool that does not set it, and a changed Talos default does not; a change of class renders them, and neither naming a class on a pool without one nor removing the class of a pool does; the migration's write renders nothing. A MachineDeployment without the annotations keeps its templates and gets them recorded, on a first upgrade and on one after a rollback. The names the chart would render, the minor the values ask for, the held annotation and the recorded class spec are written in every case; a moved version map alone does not make a pool held. A test pins the list of fields that feed no template against the templates. A missing MachineDeployment renders a new pool.
- The ComputePlane module: a node group's revision reaches that pool only, the revision of the whole ComputePlane reaches all its pools, and with neither set the pools get an empty one; an edit of a node group renders that pool anew; after a rollback with the revisions removed, a second upgrade keeps the templates whichever of the module and the pool is reconciled first.
- Render equivalence before and after migration across the legacy shapes, such as factory with v1.13.6 and v1.13.12 stored defaults, builtin, Proxmox, `kernelModules` set and absent, NVIDIA `gpus`, sysctls and values copied by installation defaults: identical TalosConfigTemplate, machine template and MachineDeployment template digests for a pool rendered without a class and on the class built from its recorded spec, with the harness of #5500 (`internal/kubernetesworker/rendertest`) moved to the new class shape.
- The migration hook, in the pool chart's tests: it is rendered only while `workerClassName` is empty; its Role names the pool's own HelmRelease and MachineDeployment; its ClusterRoleBinding names the package's ClusterRole and the hook's ServiceAccount; the Job's ServiceAccount, image and command stay the same whatever keys a tenant sends. The package's tests pin the ClusterRole to `get` and `create` on `workerclasses`. The Job, against a real API server: it skips a HelmRelease rendered by another HelmRelease, an unlabelled one, a held one and one with a class; it skips, with the reason, a pool whose would-render template names differ from the referenced ones, one with OS keys in `valuesFrom`, one without a recorded class spec and one whose `legacy-` name is taken by another spec; it picks `talos`, reuses a `legacy-` class with an equal spec and creates a missing one, and a recorded spec with shell metacharacters reaches the class unchanged; its write sets only `workerClassName` and removes only the four keys, conditional on `resourceVersion`, and on a conflict it writes nothing; it exits successfully in every case, an API error included; a second run changes nothing.
- The `workerclass` options source lists the classes and leaves out the `legacy-` ones.
- Kairos: the chart composes the image from the repository and the tag for each supported minor, a change of a pool's minor keeps its class, and the build refuses to push a tag that exists.
- The restore tool takes the settings from the live templates when the class was edited after the pool was rendered, proves them against the previous chart, sets the migration hold, and reports a pool the class-aware chart rendered anew.
- Upgrade and rollback e2e gate the merge of the implementation: the class-aware chart does not merge until the upgrade run and the rollback run pass in CI. The upgrade run installs v1.8.0 with pools of every legacy shape, upgrades to the candidate, whose pool chart moves the pools through its hook, and compares the bootstrap and infrastructure templates, by name and by content, and the Machines of each pool after every step and not only at the end. It runs twice: with the candidate's Talos defaults equal to the baseline's, and with one Talos default changed, where nothing may change either and the pool without stored settings ends without a class and with held templates. The first run also requires every pool to end with a class, so that a change in the chart's rendering cannot turn the migration into a silent no-op. cozystack/cozystack#5369 has a first run, for two pools against the released v1.8.0; it asserts the controller's generated `talos-<hash>` class, and it is rewritten to this design. The rollback run takes the upgraded cluster back with the restore tool and makes the same comparison, including that the hook does not move a restored pool back before the rollback; it does not exist yet.

## Rollout

One release carries the class-aware chart with the migration hook (Design item 5) and the worker classes package. It breaks pool creation for clients that name no class until the operator sets `kubernetesnodeses.workerClassName` in installation defaults (Design item 3). Its notes name that and every other request the previous release accepted that a row of the table in Design item 1 now refuses. One of them is every update from a client that writes a pool's whole spec without `workerClassName`, once the pool has a class, from the hook or from the installation default (open question 4). The pull requests are rewritten in place, on the same branches and under the same numbers, because other pull requests and this proposal link them; each body says that the design changed in this proposal's review and that older threads refer to the previous shape.

cozystack/cozystack#5500 becomes: the WorkerClass CRD with the free-form spec; the `kubernetes-worker-classes` package rendering the `talos` class from `platform.talos`, with the Talos, KubeVirt and Proxmox policies, the pool policy of Design item 1 and the ClusterRole of the migration hook; the pool chart's class path (`_workerclass.tpl`) reading the free-form configuration and failing the render on a misfit; Design item 8 and the migration hook in the pool chart; the `workerclass` options source; the ComputePlane module passing `templateRevision` on; the restore tool taking settings from live templates and keeping its migration hold; and the render-equivalence proof in the new class shape. It drops the controller and its image (`cmd/kubernetes-worker-controller`, `internal/kubernetesworker/{controller,admission,lifecycle,classname}`), the webhooks, generated names and the CEL rules on them, finalizer handling, the typed `TalosSettings` and `Substrates` in `api/workers/v1alpha1`, and the restore tool's repair.

cozystack/cozystack#4911 becomes, on top of the new #5500: the `kairos` bootstrap provider with its packaging and patches, the pool chart's Kairos templates and reconcile path, the `kairos` class with `imageRepository` rendered by the package, the image composed from the repository and the tag for the pool's minor, a disk build that publishes every minor into one repository with tags that are never pushed again, and the Kairos policy. It drops the `image` field with its digest-pinned reference and the refusal of the `kairos` name.

cozystack/cozystack#5192 adds `talos.registryConfig` to the pool. Under this design it is a key of the Talos `bootstrapConfig`, checked by the Talos policy: an inline CA can live in a class, a client key never can. This design lands first and #5192 moves onto the class; in the other order the migration cannot carry pools that store `registryConfig`. Where a client key lives instead is open question 5.

## Open questions

1. How does an edited class interact with Design item 8 without a roll epoch? Proposal: no epoch. An edited class reaches a pool only when that pool is rendered anew, for its own change, a changed chart default it relies on or a new `templateRevision`, and so do new Kubernetes patch releases from the version map, a changed NVIDIA module list and the chart's way of rendering templates; a pool without a class behaves the same against the chart defaults. The held annotation shows every pool that is behind, and a release that needs pools moved says so in its notes and leaves the request to their writers. The alternative is an epoch in the chart that a release raises to render every classed pool anew; with mutable classes, that also applies at once every class edit made since the pools were last rendered.
2. Where are held templates visible without a controller? Proposal: the chart writes the held state and what differs into an annotation on the pool's MachineDeployment, the object it renders on every release, where an operator sees it with `kubectl`. A tenant role cannot read MachineDeployments, so the dashboard shows it on the pool through the application API, which reads it from the MachineDeployment for the pool's status. A chart could render an Event, but an Event expires and Helm renders it again only on the next upgrade, so it cannot carry a lasting state, and a chart cannot write the status of its HelmRelease.
3. Does the migration resolve `valuesFrom` like the Flux resolver, or skip such pools? Proposal: it reads only the `cozystack-values` Secret that the application API references from every pool, which carries `_cluster` and `_namespace` and no OS key, and which the hook's Role then names with `get` by `resourceNames`; it skips a pool that has any other values reference, with the reason, until its writer moves those values inline. Resolving every reference the way Flux does would make the migration read any Secret or ConfigMap a pool names.
4. How does the application API treat an update that leaves out the stored `workerClassName`, which a client that writes a pool's whole spec without knowing the field sends? Resolved, no longer open: the update is refused. A client that writes a pool's whole spec has to send back the fields it did not set, `workerClassName` among them. Installation defaults apply on CREATE only, so nothing puts the class back, and the pool policy refuses an update that removes the class (Design item 1). A pool on a `legacy-` class, or on any other, keeps its class and its templates, nothing is rendered anew, and the writer gets an error on each update until it sends the field. A generic mechanism that an ApplicationDefinition declares, listing fields the application API keeps from the stored object when an update leaves them out, is not part of this design: it is new API surface and needs its own agreement.

5. Where does a registry client key live once `registryConfig` is a key of the Talos `bootstrapConfig`, given that a class cannot carry it?

## Alternatives considered

- The typed class this design replaces, which an earlier revision of this proposal described: `talos` and `substrates.<type>` as typed blocks with a strict CRD schema, immutable classes named by a hash of their content, `talos` and `kairos` as aliases a mutating webhook resolved to generated classes, and a controller that generated classes, migrated pools and held deleted classes back with a finalizer. Rejected in review: a provider outside this repository should get a class without a change to the CRD, and two typed blocks at the top of `spec` can collide when a bootstrap provider and an infrastructure provider share a name. The checks at write moved into a ValidatingAdmissionPolicy per provider, and since a pool keeps its templates until it asks, a class does not have to be immutable, which removes the aliases, the class lifecycle and hashed names for the classes tenants name.
- The worker package controller moving pools as they reach the new chart. It reached installations without platform migrations and could wait for each pool, at the cost of a long-running identity with cluster-wide `patch` on HelmReleases and an admission policy on its own writes. The review asked to drop it.
- A platform migration, which the review proposed first. It runs once and, out of the box, before the pools reach the class-aware chart, so it finds no pool to move, and it does not run in variants without platform migrations.
- A Job or CronJob of the `kubernetes-worker-classes` package that moves pools. A hook of the package runs only when the package itself is installed or upgraded and holds its release not Ready while pools upgrade, and the repeatable form, a CronJob, is a small controller with the cluster-wide `patch` on HelmReleases and the admission policy on its writes that the review asked to drop.
- The pool chart rendering the `legacy-` class in its own release, which would need no ClusterRoleBinding. The chart renders before the Job decides and reads no HelmRelease, so it would render classes for pools the Job skips, such as ComputePlane pools, and pools with equal settings would render one class from several releases, which Helm allows only by moving its ownership between them.
- No automatic transfer, with the step shipped as a command an operator runs. Pools move only where an operator runs it, and the others keep the second render path for good, where the hook moves pools on their upgrade without anyone acting.
- A mutating webhook that gives a pool a new `templateRevision` when an update changes a field that feeds a template. The chart's input digest (Design item 8) decides the same without a webhook.
- An input digest over the pool's stored values, read from its HelmRelease through a second `lookup`, in place of one over `.Values`. It would keep chart defaults out of the digest, so a changed default of a non-OS field, the default Kubernetes minor included, would not render pools anew. The cost is one more read on every render and a dependency on finding the HelmRelease by its Helm release name, which a HelmRelease may set to another value than its object name.
- Capturing what a pool rendered before the new chart reaches it, and pinning that into the pool. The platform hook runs before the new chart artifacts are served, the old defaults are only in the Helm release storage, which a writer would have to read across namespaces, and a parent HelmRelease writes the pin away. Keeping the templates needs none of that.
- Scoping the first goal down to pools that store their OS settings. The ordinary pool stores none, so the goal would not hold where it matters.
- Keep tenant overrides: every collision comes from that second source of OS settings. Variation can return as schema-declared class parameters.
- The webhook writes explicit empties for class-owned fields: keeps overrides, object-level precedence and render-time built-in defaults. Explicit nulls per key: the schema refuses null for several keys, and nulls collide with Helm's null-deletes-key behavior. Installation defaults record the keys they filled: reverses no-provenance and helps only pools created later.
- A pool value equal to the current default counts as unset: a changed default rolls pools.
- WorkerClass as an installation-defaults target: a CRD, not an application.
- Leaving every pool that stores no OS settings without a class until its tenant names one. A pool the installed chart still renders the same can get its class without a roll.
- A class that references Cluster API bootstrap and infrastructure templates, the way ClusterClass (in the prior art below) does. The hoster would maintain rendered templates per Kubernetes minor and pool shape, where here the pool chart renders them from a provider configuration.
- Prior art: [StorageClass](https://kubernetes.io/docs/concepts/storage/persistent-volumes/), [IPAddressClass of address-controller](https://github.com/cozystack/address-controller), [LimitRange](https://kubernetes.io/docs/concepts/policy/limit-range/), [ClusterClass](https://cluster-api.sigs.k8s.io/tasks/experimental-features/cluster-class/write-clusterclass), [Gardener](https://gardener.cloud/docs/gardener/api-reference/core/).
