# 0002. Existing pools migrate through the worker package controller, shipped before Kairos

- **Number:** `0002`
- **Date:** `2026-11-29`
- **Status:** Accepted
- **Deciders:** `@lexfrei`
- **Proposal:** [`../README.md`](../README.md)
- **Decided in:** [`cozystack/community#148`](https://github.com/cozystack/community/pull/148)
- **Implemented in:** not yet ([`cozystack/cozystack#5500`](https://github.com/cozystack/cozystack/pull/5500), open)

## Context

This proposal was approved once Kairos no longer waited on migrating existing pools. A [review](https://github.com/cozystack/community/pull/115#pullrequestreview-5752291907) had objected that the migration hook ran only in the `values-isp-*` variants, so no Kairos pool could ship until every variant ran migrations, and that the migration had grown its own machinery: generated per-namespace classes bound by a UID label, a transition rule, a restore script and open questions 12 and 14 to 16. It proposed a frozen legacy path, with existing pools moving later.

## Decision

Existing pools are moved onto classes by the worker package controller, wherever the package is installed, and that controller ships in the pull request below Kairos. A pool the controller has not moved keeps rendering on the legacy path, so Kairos waits for that code and not for every pool to migrate. The [worker-class-os-profile](../../worker-class-os-profile/README.md) proposal specifies the migration.

## Why not the alternatives

- A frozen legacy path with existing pools moving in a later stage, as the [#115 review](https://github.com/cozystack/community/pull/115#pullrequestreview-5752291907) proposed: every existing pool would stay classless with editable OS fields until that stage. Here the controller moves pools at upgrade, and admission freezes the OS fields of a pool it has not moved, so the second source of OS settings that [decision 0001](0001-worker-pools-carry-no-os-settings.md) removes cannot grow through the application API in the meantime.
- The platform migration hook: it runs only in the ISP variants, as the same review noted, and before the new pool charts and the CRD exist ([Design item 5 of worker-class-os-profile](../../worker-class-os-profile/README.md#5-migration)).

## Consequences

Kairos depends on cozystack/cozystack#5500. A restore tool and `legacy-` classes return, as cluster-scoped classes named by the hash of their content instead of per-namespace classes bound by a UID label. A later release stops rendering stored OS fields and refuses to upgrade while a pool stores them.

## Revisit if

A significant number of pools that store OS fields cannot be moved without operator work, so that they keep blocking the release that stops rendering stored OS fields.

---

<!--
Format follows Michael Nygard's architecture decision records
(https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)
and MADR (https://adr.github.io/madr/).

Once merged, the header block above is maintained (Status, Superseded by,
Implemented in must track reality) and the prose below it is frozen.
-->
