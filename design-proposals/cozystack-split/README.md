# Contracts between Cozystack parts, and the split into platform and catalogs

- **Title:** `Contracts between Cozystack parts, and the split into the platform and catalogs built on them`
- **Author(s):** `@myasnikovdaniil`
- **Supersedes:** [Out-of-tree app catalogs (community#43)](https://github.com/cozystack/community/pull/43) and [Cozystack as a distribution (community#46)](https://github.com/cozystack/community/pull/46).

## Overview

Parts of Cozystack depend on each other through object names, values keys, labels and chart internals. None of it is written down. It holds because everything ships as one tree at one version, and the only proof that a change is compatible is building the whole platform and running the full e2e.

This proposal writes these dependencies down as contracts, routes the code through them, and then splits Cozystack into the platform and the virtualization and services catalogs.

A contract is an API spec or a conformance test between the part that gives it and the part that uses it. A part that depends on a contract works against the contract and never against the code behind it.

## Scope and related proposals

- [community#43](https://github.com/cozystack/community/pull/43) and [community#46](https://github.com/cozystack/community/pull/46) are superseded. The word "catalog" comes from the first, the release manifest from the second.
- [Fold extra into apps (community#39)](https://github.com/cozystack/community/pull/39) is part of the work: tenant modules become applications, and computeplane leaves the tenant chart through it.
- [Per-cluster etcd (community#25)](https://github.com/cozystack/community/pull/25) removes the shared etcd tenant module.
- [Platform design principles (community#140)](https://github.com/cozystack/community/pull/140): platform code does not name applications. Contracts are how the platform gets what it needs from an application without naming it.
- [User secrets API](https://github.com/cozystack/community/tree/main/design-proposals/user-secrets-api) is already one of the contracts, and it is implemented.
- [cozystack#5492](https://github.com/cozystack/cozystack/pull/5492) builds the platform side of the backup contract. Drivers stay with their applications, see Alternatives considered.
- [Platform migrations (community#58)](https://github.com/cozystack/community/pull/58): this proposal adds no migrations.

## Decisions

## Context

### Separate development in a small team

The rest of this text talks about parts developed separately and about someone else's code, which may sound odd for a project with a small team. The team is small partly because it is hard to grow. Starting on any part of Cozystack means first learning most of it, and giving someone ownership of one application or feature means working around repository permissions and contributor status. In practice the same people may work on several parts. The rules stay the same: when you change one part, you keep less in your head, you are responsible for less, and you understand better what your change affects.

### The problem

- Nothing between parts is written down. A change to one Postgres field ([cozystack#5472](https://github.com/cozystack/cozystack/pull/5472)) touched the chart's values and templates and the CNPG backup driver, which lives in platform code and keeps its own hand-written copy of the Postgres fields it reads. The platform names catalog applications in ten places: a central list of application roles, backup strategies built into one image, VM tabs in the console and more.
- Parts have their own unit and chart tests, but whether they still fit together can only be checked by installing everything and testing it live. So we depend heavily on the full e2e: 26 suites on 32 CPU and 128 GB, up to 215 minutes, and any core change runs all of it.
- Any change, even the smallest, ships only as a release of the whole monorepo. v1.7.5 carried one fix, tenant quotas, in six files of two core Go packages. The release around it changed 46 more files in 42 package directories, and 23 images got a new digest.
- Every adopter then upgrades all of it for that one fix, and the components behind those 23 images restart on every cluster. With the split the same fix would be a platform patch: the platform upgrades, and applications are not touched.

## Goals

- Every dependency between parts developed separately is a contract, an API spec or a conformance test, checked in CI.
- A part can change anything behind its contracts. As long as the contracts stay the same, the parts that use it change nothing and don't need to know about the change.
- A change is checked against the contracts it touches, without building the whole platform. The full e2e stops being a gate: it runs on the assembled release to catch dependencies no contract covers yet, and each catch becomes a new contract.
- The platform installs without catalogs, and each catalog ships on its own.
- Changes users see are deliberate: each one is announced in the release notes of the release that makes it, and anything removed goes through a deprecation window first. We are not rewriting Cozystack beyond recognition, but we do not promise that nothing changes.

### Non-goals

- Separate repositories. They are not possible until the code is decoupled and split along the contracts, and they are the next stage after this proposal.
- Deciding which applications get e2e coverage, or the release cadence.
- Designing a new tenant model. If the work on contracts needs a change to it, we make that change.

## Design

### What a contract gives

If you depend on a contract, you rely on it and use it. When the contract changes, you know you have to change something on your side. When something behind it changes and the contract stays the same, nothing changed for you, and you don't need to know what did.

So nobody works with code that depends on someone else's code. You work with code that exposes a contract, or with code that consumes one, and you don't need to know what is behind it. Each side is developed and tested on its own, with less context to keep for a change.

A contract has one of two forms:

- **API.** The side that gives it publishes a spec, and the side that uses it is checked against the spec: a CRD schema, a JSON Schema of values, a list of names.
- **Conformance test.** The side that sets a requirement writes a test, and the side that meets it runs the test. Green means the contract holds. CSI sanity tests and the Gateway API conformance suite work this way.

Both forms come from the same side, the one others depend on: it publishes the spec, and it writes the conformance test for what it expects back. Data can flow both ways, as between the backup framework and a driver, but one side defines the whole contract. If each side defines what the other must do, they depend on each other: they are one part, or one side has to own the contract.

Many contracts are fine. All a part has to do is keep its contracts current or meet the ones it uses, and both are automated, so their number adds nothing to what people have to keep in mind. More contracts will appear as we find more places where parts depend on each other.

We don't write contracts for their own sake: each one closes a dependency or a task. A contract inside one part can stay too when it is cheap, named like the others, since it may be useful later.

### Parts developed separately

Contracts run between these parts. The core and the platform packages ship together as the platform but are developed separately, so contracts run between them too. Each part is developed on its own, even when the same people work on several.

| Part | What it holds |
|---|---|
| core | operator, `cozystack-api`, CRDs of `cozystack.io`, controllers, application driver over Flux, credentials API |
| platform packages | everything always installed that is not the core: network, storage, GPU, ingress, object storage, monitoring, the backup framework, tenant modules |
| console | UI, developed separately; today it holds a lot of platform logic and knows VM kinds |
| virtualization, services | applications with their operators and backup drivers |
| third-party catalogs | anything, from other people and repositories |

### Contracts

| Contract | Given by | Form | Status |
|---|---|---|---|
| [Package API](./contracts.md#package-api) | core | API | in place |
| [Application API](./contracts.md#application-api) | core | API | needs work |
| [Core requirements for packages](./contracts.md#core-requirements-for-packages) | core | test | needs work |
| [Tenant values](./contracts.md#tenant-values) | core | API | needs work |
| [Client API](./contracts.md#client-api) | core | API | in place |
| [Credentials](./contracts.md#credentials) | core | API | in place |
| [Network API](./contracts.md#network-api) | platform packages | API and test | needs work |
| [Provider outputs](./contracts.md#provider-outputs) | platform packages | API | needs work |
| [Backup API](./contracts.md#backup-api) | platform packages | API | needs work, in progress in cozystack#5492 |
| [Backup driver conformance](./contracts.md#backup-driver-conformance) | platform packages | test | needs work |

Some dependencies are known but stay as they are for now, like the console showing VM tabs by kind. They are listed in [Deferred](./contracts.md#deferred). What we checked and found to need no contract is in [Not contracts](./contracts.md#not-contracts).

An arrow points from the part that gives contracts to the part that uses them.

```mermaid
flowchart TB
  clients[Clients<br/>console, terraform, external]
  core[Core]
  pkgs[Platform packages<br/>network, storage, backup framework, tenant modules]
  cats[Catalogs<br/>virtualization, services, third-party]
  core --> clients
  core --> pkgs
  core --> cats
  pkgs --> cats
```

| From → to | Contracts |
|---|---|
| core → clients | client API |
| core → platform packages | Package API, core requirements |
| core → catalogs | Package API, Application API, core requirements, tenant values, credentials |
| platform packages → catalogs | network API, provider outputs, Backup API, driver conformance |

### The split

Once a part reaches the others only through contracts, it can ship on its own. The platform becomes one artifact, each catalog becomes its own artifact with its own version, and a release manifest records the versions tested together. The work happens inside the monorepo. Details are in [split.md](./split.md#platform-and-catalogs).

## User-facing changes

- Release settings of an ApplicationDefinition move from `release.cozystack.io/*` annotations to fields of `spec.release`.
- Installers choose which catalogs to install instead of setting `bundles`. The platform alone is a working installation.
- VM import is no longer part of Cozystack.
- One VPC application replaces the two that exist today.
- Roles for application kinds come from the packages that ship those kinds.

## Upgrade and rollback compatibility

This proposal adds no migrations. Package, source and release names do not change, so no application is reinstalled, and old `bundles` values keep working. Catalog `Package` objects move from the platform's Helm release to their catalog's, and the release notes carry the manual step that hands them over. Rollback installs the previous release manifest.

## Security

Each package brings the roles for its own kinds, so the core no longer grants rights for kinds it does not install. Catalogs from other authors come through the marketplace and run under the same contracts as ours.

## Failure and edge cases

- A package breaks a contract it uses: its own CI fails, before anything is released.
- A part changes a contract it gives without deprecation: the checks of every part that uses it fail.
- A catalog needs a newer platform than the one installed: the operator refuses it and names the version it needs.

## Testing

Contract checks and conformance tests run on every pull request of the part that gives or uses the contract, and they need no full platform. A conformance test lives in the platform tree next to the code of the side that gives the contract and is released with it. A catalog's CI takes the code of the platform release it targets and runs its conformance tests against the catalog. The full e2e stops being a gate: it runs on the assembled release to catch dependencies no contract covers yet, and each catch becomes a new contract.

## Rollout

1. Contracts that are in place get their checks in CI.
2. Each contract that needs work lands together with the refactor that routes the code through it, and each removes a place where the platform names a catalog application.
3. The split itself: separate artifacts, versions and the release manifest.

The steps with their items are in [split.md](./split.md#steps).

## Open questions

- Whether VM import is retired or lives on in its own repository.
- Who owns the spec of `sdn.cozystack.io`, since today two different servers serve that group.

## Alternatives considered

- **Split without contracts.** The previous revision of this proposal did this: I tried to simplify the approach and dropped the contracts, and that was a mistake. A split without contracts moves the unwritten coupling across a boundary where nobody sees it any more. Rejected.
- **Separate repositories now.** Every unwritten dependency becomes a dependency across repositories. Rejected.
- **Backup drivers in their own repository**, as in cozystack#5492. A driver changes together with its application's chart in 13 of 26 PRs for CNPG and 5 of 10 for ClickHouse, so the driver ships with its application. The platform part of cozystack#5492 (class resolution, the dispatcher, class fragments) stays.
