# 0001. The upgrade and rollback runs come after the merge, and the run over every legacy shape is not a merge gate

- **Number:** `0001`
- **Date:** `2026-12-22`
- **Status:** Accepted
- **Deciders:** `@lexfrei`
- **Proposal:** [`../README.md`](../README.md)
- **Decided in:** [`cozystack/community#177`](https://github.com/cozystack/community/pull/177)
- **Implemented in:** not yet ([`cozystack/cozystack#5369`](https://github.com/cozystack/cozystack/pull/5369), open)

## Context

The [Testing](../README.md#testing) section made the upgrade and rollback e2e a merge gate for the implementation: the class-aware chart was not to merge until an upgrade run over pools of every legacy shape, once with equal and once with a changed Talos default, and a rollback run passed in CI. When cozystack/cozystack#5500 was ready, cozystack/cozystack#5369 still tested the earlier controller design, and no CI run of this design existed. The maintainer had asked for a run on a real environment before the merge, an upgrade of a cluster with existing pools and a rollback with `workerclass-restore` ([review 6431990199](https://github.com/cozystack/cozystack/pull/5500#pullrequestreview-6431990199)). The implementation was upgraded and rolled back on a test environment ([result of the last upgrade](https://github.com/cozystack/cozystack/pull/5500#issuecomment-7928997194)), and he approved merging #5500 before the CI runs, once the in-tree e2e passed ([review 6450586405](https://github.com/cozystack/cozystack/pull/5500#pullrequestreview-6450586405)). No run covered a changed Talos default: the defaults of v1.8.0 and of every candidate were equal.

## Decision

cozystack/cozystack#5500 merges without the CI upgrade and rollback runs. The runs as the Testing section describes them come with cozystack/cozystack#5369 after the merge, with two pools, one on the chart defaults and one with stored settings, and they do not wait for any other pool shape. The run over every legacy shape is tracked in [cozystack/cozystack#5803](https://github.com/cozystack/cozystack/issues/5803) and gates nothing.

## Why not the alternatives

- Hold #5500 until #5369 ran its two-pool upgrade and rollback runs in CI: #5369 first had to be rewritten from the controller design, and #5500 and the pull requests stacked on it would have waited for that rewrite, while the maintainer had approved the merge on the test-environment runs. A judgement call, not a hard limit.
- Hold #5500 until #5369 ran every legacy shape in CI: each shape needs a pool that v1.8.0 can create and a full upgrade and rollback, which adds CI time per shape, for a live check of each shape that the render-equivalence test gives only for its rendering ([#5803](https://github.com/cozystack/cozystack/issues/5803)). A judgement of cost against new coverage, not a hard limit.
- Put the full matrix into #5369 as its first version: the same CI time, paid on every pull request the lane selects ([#5803](https://github.com/cozystack/cozystack/issues/5803)). Also a judgement call.

## Consequences

#5500 and the pull requests stacked on it no longer wait for a CI lane. In exchange, main carries the class-aware chart with no CI upgrade or rollback run until #5369 merges, and no run so far has covered a changed Talos default. A defect that only a live upgrade of one particular legacy shape shows can reach a release; the render-equivalence test proves each shape renders as before, not that the hook moves it on a live cluster. #5369 adds the first e2e platform downgrade, which can fail for reasons unrelated to WorkerClass.

## Revisit if

The run over every legacy shape becomes cheap enough to run per pull request, or a legacy shape regresses in a live upgrade that the render-equivalence test did not catch.

---

<!--
Format follows Michael Nygard's architecture decision records
(https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)
and MADR (https://adr.github.io/madr/).

Once merged, the header block above is maintained (Status, Superseded by,
Implemented in must track reality) and the prose below it is frozen.
-->
