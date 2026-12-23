# 0002. Existing pools move onto a class through a post-upgrade hook of the pool chart

- **Number:** `0002`
- **Date:** `2026-12-19`
- **Status:** Accepted
- **Deciders:** `@kvaps`
- **Proposal:** [`../README.md`](../README.md)
- **Decided in:** [`cozystack/community#148`, comment 7869155294](https://github.com/cozystack/community/pull/148#issuecomment-7869155294)
- **Implemented in:** [`cozystack/cozystack#5500`](https://github.com/cozystack/cozystack/pull/5500) (merged 2026-12-22)

## Context

This proposal left the migration of existing pools to a later stage. The [worker-class-os-profile](../../worker-class-os-profile/README.md) proposal first moved existing pools with the worker package controller, and its review asked to drop that controller and to let a platform migration create the `legacy-` classes ([comment 7777060418](https://github.com/cozystack/community/pull/148#issuecomment-7777060418)). A pool can move only after the class-aware pool chart has rendered it, and a platform migration runs once and, out of the box, before the pools reach that chart, so the proposal left open what runs the move ([open question 5 at 04f7342eaa6c](https://github.com/cozystack/community/blob/04f7342eaa6ce2ac1deab85cb7737f4b2656cd03/design-proposals/worker-class-os-profile/README.md#open-questions)).

## Decision

Existing pools move onto a class through a post-upgrade hook of the `kubernetes-nodes` chart, rendered only while the pool has no `workerClassName`. Its Job, with a Role on the pool's own HelmRelease by `resourceNames`, takes the class spec that the class-aware chart recorded on the MachineDeployment, names the class with that spec, `talos` or a `legacy-` class that it reuses or creates, and in one conditional write sets the class and removes the stored OS keys. For a pool it skips, the hook runs again on the pool's next upgrade. [Design item 5 of worker-class-os-profile](../../worker-class-os-profile/README.md#5-migration) specifies the hook.

## Why not the alternatives

- The worker package controller moving pools as they reach the new chart: a long-running identity with the cluster-wide `patch` on HelmReleases and an admission policy on its own writes, which the review asked to drop ([comment 7777060418](https://github.com/cozystack/community/pull/148#issuecomment-7777060418)).
- A platform migration, as the same comment proposed: it runs once and, out of the box, before the pools reach the class-aware chart, so it finds no pool to move ([open question 5 at 04f7342eaa6c](https://github.com/cozystack/community/blob/04f7342eaa6ce2ac1deab85cb7737f4b2656cd03/design-proposals/worker-class-os-profile/README.md#open-questions)).
- A CronJob of the worker classes package that moves pools: a small controller without a resident process, with the cluster-wide `patch` on HelmReleases that the dropped controller had (same source).
- The pool chart moving its pool itself on its first render: rendering its own HelmRelease would fight the application API, which writes that object, so the stored OS keys would stay (same source).
- No automatic move, with a command an operator runs: pools move only where an operator runs it. The decision chose the hook so that nobody has to run a command by hand ([comment 7869155294](https://github.com/cozystack/community/pull/148#issuecomment-7869155294)).

## Consequences

The pool chart carries the hook while pools without a class exist, and the hook runs on every upgrade of such a pool, including pools rendered by another HelmRelease, which it skips. A pool the hook skips stays classless until a later upgrade of its release. The worker-class-os-profile proposal adds its own conditions to the hook in [Design item 5](../../worker-class-os-profile/README.md#5-migration): `get` and `create` on WorkerClasses through a ClusterRole of the worker classes package that the pool chart binds, no `lookup` to decide the render, only HelmReleases written through the application API, a write conditional on `resourceVersion`, and the restore tool's migration hold before a rollback.

## Revisit if

Many pools stay without a class because nothing upgrades their release after a skip.

---

<!--
Format follows Michael Nygard's architecture decision records
(https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)
and MADR (https://adr.github.io/madr/).

Once merged, the header block above is maintained (Status, Superseded by,
Implemented in must track reality) and the prose below it is frozen.
-->
