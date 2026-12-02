# Contribution rules

- **Title:** `Contribution rules: file layout, navigation, and adding missing rules`
- **Author(s):** `@myasnikovdaniil`

## Overview

The rules for contributing to Cozystack (how code is laid out, how it is tested, what a commit, a pull request and a review look like) are written mostly under `docs/agents/`, a directory named for AI agents. The root `CONTRIBUTING.md`, which people open first, holds two of them, and both are restated in `AGENTS.md` and `docs/agents/contributing.md`. Several rules are restated in four places that already disagree, and a rule with no obvious home either lands in whatever file its author picked or is not written.

The proposal moves the rules into `docs/contributing/`, which people and agents both read. The directory is split by the project's concepts and has an index of tasks that leads to any rule in two links. `AGENTS.md` and `docs/agents/` keep only what an agent alone needs: how it acts on a person's behalf, known model mistakes, and routes into the rules. A new process covers a missing rule: what shows that it is missing, where the gap is recorded, which path it takes by weight, and where the text lands.

## Scope and related proposals

- [Platform design principles (community#140)](https://github.com/cozystack/community/pull/140) decides *what* the design principles are. This proposal decides *where* they and every other contribution rule live. community#140 already gives each principle a separate document; under this proposal only the paths change: principle 1 goes to `platform.md`, principles 2 to 4 to `testing.md`, principle 5 to `api.md` and principle 6 to `reviewing.md`, all under `docs/contributing/`, and the index lists the six in one row. Neither proposal blocks the other: whichever merges second adapts its table.
- [Decision records](../decision-records/README.md) leaves open where a design principle lives. community#140 answers that for principles. This proposal answers it for any rule, and keeps the split that proposal already makes: reasoning and history live in this repository, normative text lives next to the code.
- [Splitting Cozystack into the platform and catalogs (community#106)](https://github.com/cozystack/community/pull/106) decides which applications the project takes. Where that rule is written afterwards is decided here.
- Pull requests in `cozystack/cozystack` that each add one rule, merged ([#5253](https://github.com/cozystack/cozystack/pull/5253), [#5437](https://github.com/cozystack/cozystack/pull/5437), [#5465](https://github.com/cozystack/cozystack/pull/5465)) and open ([#5193](https://github.com/cozystack/cozystack/pull/5193), [#5194](https://github.com/cozystack/cozystack/pull/5194), [#5417](https://github.com/cozystack/cozystack/pull/5417), [#4932](https://github.com/cozystack/cozystack/pull/4932), [#3423](https://github.com/cozystack/cozystack/pull/3423)). Their content is not in question here. [Testing](#testing) uses them to check that the layout gives each one exactly one home.

## Decisions

## Context

Where contribution text lives in `cozystack/cozystack` today:

| File | Size | Written for | Holds |
| --- | --- | --- | --- |
| `CONTRIBUTING.md` | 632 words | people | where to file, how to raise an issue, patches to other projects' code, an implementation waits for its design |
| `AGENTS.md` | 2,336 words | agents | routes, working principles, a short project overview, a "what not to do" list, prose formatting |
| `docs/agents/contributing.md` | 5,258 words | agents | commits, trailers, what counts as breaking, PR body, labels, downstream map, review expectations |
| `docs/agents/overview.md` | 3,997 words | agents | code layout, build and test, Helm and Go conventions, where a document goes |
| `docs/agents/e2e-testing.md` | 18,473 words | agents | E2E conventions and the CI lanes that run them |
| `docs/agents/image-refs.md`, `changelog.md`, `releasing.md` | 11,068 words | agents | image references, the changelog playbook, a pointer to the release docs |
| `docs/release.md`, `docs/release/` | about 20,500 words | maintainers | release, backport and CI machinery, with an index |
| `CONTRIBUTOR_LADDER.md`, `GOVERNANCE.md` | 2,864 words | people | roles and decision making |

Outside that repository, `cozystack/community` has `contributors/README.md` (onboarding), and the website has a Developer Guide (`content/en/docs/next/development.md`).

### The problem

**Rules for everyone are filed as agent instructions.** Nearly everything a contributor is held to in review sits under `docs/agents/`. [#5417](https://github.com/cozystack/cozystack/pull/5417) adds a sentence to `CONTRIBUTING.md` saying that the full conventions are "written for AI agents and equally valid for people". `CONTRIBUTOR_LADDER.md` makes "following the reviewing guide" a duty of every Reviewer and Maintainer, and no reviewing guide exists. The closest text is a five-item "Review Expectations" list in `docs/agents/contributing.md`.

**The same rules are copied into several files, and the copies differ.**

- Commit types and scopes are listed in `docs/agents/contributing.md`, `.github/PULL_REQUEST_TEMPLATE.md`, `.gemini/styleguide.md` and `community/contributors/README.md`. The onboarding copy lacks the `security` type, and the PR template lacks the `agents` scope.
- The package layout is described in `AGENTS.md`, `docs/agents/overview.md`, `.gemini/styleguide.md` and the website's Developer Guide.
- The list of files never to edit by hand is in `AGENTS.md`, `docs/agents/overview.md` and `.gemini/styleguide.md`.
- `community/contributors/README.md` links `docs/agents/contributing.md#fetching-unresolved-review-comments`, a heading that no longer exists. [community#125](https://github.com/cozystack/community/issues/125) and [community#139](https://github.com/cozystack/community/issues/139) are open only to copy two changes into that file.
- Each new rule repeats the pattern. [#5465](https://github.com/cozystack/cozystack/pull/5465) put its rule into `CONTRIBUTING.md`, `docs/agents/contributing.md` and `AGENTS.md`, and [#5437](https://github.com/cozystack/cozystack/pull/5437) put its rule into those three and the PR template; both are on `main` now. [#5417](https://github.com/cozystack/cozystack/pull/5417), still open, does the same. Review on [community#140](https://github.com/cozystack/community/pull/140) already found its principle 4 overlapping #5417.

**Nothing says how a missing rule gets written.** Of 170 open pull requests, 30 touch `AGENTS.md`, `CONTRIBUTING.md`, `GOVERNANCE.md`, the PR template, or a file under `docs/agents/` or `docs/release/`, and nine of them change nothing but rules. Each author picked a file by analogy, because nothing says where a rule goes or who decides whether it should exist. The gaps we already know about show the same thing. `GENERAL_TECHNICAL_REVIEW.md` says no API stability and deprecation policy is published, and [community#112](https://github.com/cozystack/community/issues/112) records the same CNCF recommendation, yet neither the review nor the issue names who writes it, where, or through which process. Until such a rule is written, reviewers enforce it from memory and agents copy the nearest precedent.

## Goals

- Every rule a contributor is held to has exactly one normative home, in a file written for people, and an agent reaches the same file from `AGENTS.md`.
- An agent reaches the rules at least as well as it does today. For every route in the current `AGENTS.md`, an agent given a task in that route's scope reads, before its first edit, every rule it reads today and no more text than today. `AGENTS.md`, which `CLAUDE.md` imports into every session, gets shorter, not longer.
- A person who starts at `CONTRIBUTING.md` reaches any rule in two links, without opening `AGENTS.md`, and no rule a task needs is reachable only through another document.
- `AGENTS.md` and `docs/agents/` hold only text a person contributing by hand would have no use for.
- For any new rule, the index tells its author which file it goes into, and two maintainers asked separately pick the same one.
- A missing rule has a written path to existence: a signal, a place to record the gap, a path by weight, a home.
- A copy of a rule that has to exist, such as a PR template hint or a bot's configuration, is listed in the index with its source.

### Non-goals

- Changing what any rule says. Text moves; the wording changes only where two copies disagree, and then the home's wording wins.
- Rewriting the release documentation. `docs/release/` already has an index and a reader, and it stays as it is.
- Product documentation. It stays on the website, under the rules `docs/agents/overview.md` already gives for it.
- Governance. Roles, voting and maintainership stay in `GOVERNANCE.md` and `CONTRIBUTOR_LADDER.md`.
- Shrinking `e2e-testing.md` in this change. Sixty-nine files cite it by section number, and splitting it is separate work (see [Open questions](#open-questions)).

## Design

### 1. Classifying contribution text

| Kind | Test | Home |
| --- | --- | --- |
| A rule for contributors | It binds what lands in the repository or how people work on it: code, tests, commits, pull requests, reviews, documents, design. A person contributing by hand must follow it too. | `docs/contributing/` |
| Agent behaviour | A person contributing by hand would be wrong to follow it, or would have no way to: routing an agent into the rules, acting on a person's behalf, model failure modes, harness setup. | `AGENTS.md` |
| An agent playbook | A workflow hands the file to an agent as its instructions. | `docs/agents/` |

Everything else keeps its current home. Release, backport and CI machinery stays in `docs/release/`, indexed by `docs/release.md`. Governance stays in the root files. Anything about one package goes in that package's README, and product documentation goes on the website. The reasoning behind a design principle goes in a community proposal, and its normative text goes in the document of the concept it governs.

When one change carries both kinds, it splits along this line. [#5437](https://github.com/cozystack/cozystack/pull/5437) already does: the rule that a downstream patch links its upstream counterpart is for everyone, and the sentence that an agent does not open the upstream pull request on its own is agent behaviour.

### 2. File layout

Documents are split by the project's concepts, one concept per document. Tasks are rows of the index, and each row lists the sections its task needs (§3).

```text
CONTRIBUTING.md            entry point for people: where to file, how to start, the index link
AGENTS.md                  entry point for agents: agent behaviour and the task routes
CLAUDE.md                  imports AGENTS.md (unchanged)
docs/contributing/
  README.md                the index: the task table, the design principles row,
                           listed copies, how a missing rule gets written
  project.md   platform.md   packages.md   applications.md   api.md
  testing.md   e2e-testing.md   images.md
  pull-requests.md   downstream.md   reviewing.md   documentation.md
  retiring-applications.md
docs/agents/changelog.md   the playbook changelog-generate.yaml hands to an agent
docs/release.md, docs/release/   unchanged
```

| Document | Governs | Built from today's text | Words today |
| --- | --- | --- | --- |
| `project.md` | What the repository is and how it builds: the layout, the line between platform, packages and catalogs, the table of generated files, building and running, working against a cluster | `overview.md`: About, Code Layout, Package Structure, Build and Development Commands, Never Edit These, Version Control, Core Components; `contributing.md`: Regenerate Artifacts, Verify Before Considering Done; `AGENTS.md`: name the cluster; the layout part of #5193 | about 1,300 |
| `platform.md` | Platform code: what it may know about applications, Go and controllers | `overview.md`: Go Code; principle 1 of community#140; the coupling rules of #5193 | about 30, grows with those pull requests |
| `packages.md` | Every package: what it is made of (upstream, our patches, values), patches linking upstream, cozy-lib, facts about the cluster only through values, CRD upgrades | `overview.md`: Helm Charts, PackageSource CRD upgrade policy; `CONTRIBUTING.md`: Patches to other projects' code; #5194 | about 690 |
| `applications.md` | A tenant-facing application: values and schema as the tenant API, schema markers, `ApplicationDefinition`, the dashboard, what makes an application a catalog application | `overview.md`: Values schema generation; the admission criteria of #5193, as community#106 settles them | about 810 |
| `api.md` | What counts as an API change and a breaking change, for platform CRDs and application values alike; API review; embedded languages | `contributing.md`: What counts as breaking; principle 5 of community#140 | about 210 |
| `testing.md` | Test first, what a test may depend on, new checks, linters | `overview.md`: Testing, Test first, Linters; #5417; principles 2 to 4 of community#140 | about 610 |
| `e2e-testing.md` | E2E conventions, as today | `docs/agents/e2e-testing.md` | 18,473 |
| `images.md` | Image references, tags and registries, `Containerfile` | `docs/agents/image-refs.md`; `overview.md`: Container images; #3423 | about 3,150 |
| `pull-requests.md` | Commits, trailers, DCO, the PR body, labels and triage, design before implementation | `contributing.md` without its review, regeneration, breaking-change and downstream sections; the triage route of `AGENTS.md`; the design-first paragraph of `CONTRIBUTING.md`; #4932 | about 2,400 |
| `downstream.md` | Whether a change reaches another repository, and what to do there | `contributing.md`: Downstream Repositories | about 2,260 |
| `reviewing.md` | What a review checks, what an approval vouches for, answering a review | `contributing.md`: Review Expectations, Collecting Review Feedback; `AGENTS.md`: a causal claim needs a mechanism; principle 6 of community#140 | about 300 |
| `documentation.md` | Where a text goes and how to write it, prose format, long flag names in any command, illustrative values | `overview.md`: Documentation, Examples and fixtures; the rule part of Prose Formatting and long flag names from `AGENTS.md` | about 1,000 |
| `retiring-applications.md` | The procedure for retiring an application | `docs/deprecating-applications.md` | 1,556 |

The file list is a first cut. The index is normative: splitting or merging a file is an ordinary documentation change that updates the index in the same pull request.

`project.md` carries one table of generated files, with a row per generator: the source, the generator, the output, the command that runs it, and the check that shows the output is current. Today that knowledge is split between Regenerate Artifacts and Verify Before Considering Done in `docs/agents/contributing.md`, the build commands in `docs/agents/overview.md`, and the never-edit lists in `AGENTS.md`, `docs/agents/overview.md` and `.gemini/styleguide.md`. The table replaces all of them: a generated file is never edited by hand, its source is.

The rest of today's text:

| Today | Goes to |
| --- | --- |
| `CONTRIBUTING.md`: Patches to other projects' code; the paragraph on an implementation waiting for its design | `packages.md`; `pull-requests.md`. `CONTRIBUTING.md` keeps Ways to contribute, Ask for Help, Where do I file and Raising Issues |
| `docs/agents/overview.md`: Git Operations (git config, destructive operations, force push) | `AGENTS.md` |
| `AGENTS.md` Working Principles: respect the reader's time; public text | `pull-requests.md`; the part about publishing on someone's behalf stays in `AGENTS.md` |
| `AGENTS.md` Working Principles: verify, do not recall | stays in `AGENTS.md` |
| `AGENTS.md` Project Overview, Quick Reference, What NOT to Do | removed; the task routes and `project.md` cover them |
| `AGENTS.md` Prose Formatting | the rule goes to `documentation.md`; why models break it and the hook that catches it stay in `AGENTS.md` |
| `AGENTS.md` routes that summarise their target in a paragraph | one task row each; the text is already in the target |
| `docs/agents/overview.md`: Domain references, Git Commits | removed; both only point elsewhere |
| `docs/agents/releasing.md` | removed; the route points at `docs/release.md` |

`AGENTS.md` keeps:

- Activation: match the task to a route, and read the sections it lists before starting.
- Acting for a person: nothing is published on their behalf without approval, including upstream pull requests. Disclose assistance in the commit trailer; the trailer rule itself lives in `pull-requests.md`. A draft written for a person goes out only after they have read it.
- Known model failure modes: versions and flags recalled from training data, a third variation instead of research, hardwrapped prose.
- Harness setup: `.claude/settings.json`, the hooks, `CLAUDE.local.md`.
- The task routes: the rows of the index's task table, plus routes into `docs/release/` and `docs/agents/`.

### 3. Navigation and copies

Each rule is written in one document, its home. A one-line summary may stand where the reader acts before following a link: a comment in the PR template, the failure message of a check. The summary is not normative, and when it disagrees with the home, the home wins and the summary is corrected.

The index is the only place that links documents together:

- A person goes from `CONTRIBUTING.md` to a row of the index and from there to a section. An agent goes from a route in `AGENTS.md`, which it has already loaded, to a section.
- A row of the index is a task, not a file. It lists every section the task needs, by anchor, in reading order.
- Documents do not send the reader on. A link inside a document cites a source: an issue, a proposal, a decision record. When applying a section needs text from another document, either that text belongs in this section, or every task row that lists this section lists the other one too. A link that says "read that next" is a defect, because from the index it is a third hop.

The task table starts as:

| Task | Sections, in reading order |
| --- | --- |
| Add or change an application | `project.md` (layout, generated files), `packages.md`, `applications.md`, `api.md`, `testing.md`, `pull-requests.md`, `downstream.md` |
| Change platform code or a CRD | `project.md`, `platform.md`, `api.md`, `testing.md`, `pull-requests.md`, `downstream.md` |
| Change a system component | `project.md`, `packages.md`, `testing.md`, `pull-requests.md`, `downstream.md` |
| Write or fix an E2E test | `testing.md`, `e2e-testing.md` |
| Add or change an image | `images.md`, `project.md` (generated files) |
| Open a pull request, answer a review, review one | `pull-requests.md`, `reviewing.md` |
| Retire an application | `retiring-applications.md`, `downstream.md` |
| Write documentation | `documentation.md` |
| Design principles | the six principle sections in `platform.md`, `testing.md`, `api.md` and `reviewing.md` |
| No rule answers the question | "How a missing rule gets written" in the index |

Some copies have to exist. The task routes in `AGENTS.md` are one: an agent should not open the index before every task. A bot reviewer's configuration file is another, because the bot cannot follow a link. The index lists every such copy next to its source, and a pull request that changes the source updates the listed copies. A copy the index does not list is a defect.

`community/contributors/README.md` keeps the onboarding story (choosing work, the environment, the fork, what happens after a PR opens) and links to the index instead of restating rules. The website's Developer Guide keeps the platform internals and links to `packages.md` instead of restating it.

### 4. Adding a missing rule

Signals that a rule is missing:

- a review asks for a change and cannot link the rule it rests on;
- the same question is argued in a second pull request;
- an author or an agent copies precedent from the tree, and a maintainer rejects it;
- a check fails someone else's change, and no text says what it protects;
- a document requires a guide or a policy that does not exist.

What happens next:

1. **Record it.** Whoever notices opens an issue in `cozystack/cozystack` with `kind/documentation` and `area/contributing`. The issue states the question, links the change where it came up, and says what the reviewer expected. These issues are the backlog of missing rules, triaged like any other issue.
2. **Write it no later than the first review that enforces it.** A reviewer may still ask for the change. They link the gap issue, and the rule lands before that pull request merges, either in the same pull request or in a separate documentation one, or else the request is dropped. This extends principle 4 of community#140 from checks to reviews: a check needs its rule written before it merges, and so does a review.
3. **Pick the path by weight.**
   - A convention inside an area, such as a format, a check, or how to write a kind of test: a pull request to the home file. The usual review under `CODEOWNERS` is enough.
   - A rule that changes what the project accepts, or that binds design across components, such as a design principle, what makes an application a catalog application, an API stability policy, or what a review must check: a design proposal here first, then the normative text in `docs/contributing/` once the proposal is accepted.
   - Roles, votes and maintainership: `GOVERNANCE.md` and `CONTRIBUTOR_LADDER.md`, through the process they define.
4. **Land it in its home.** The document whose concept the rule governs is its home. If no document fits, the pull request adds one. Every task row that needs the rule lists its section, in the index and in `AGENTS.md`.
5. **Enforce it after it is written.** A check comes with the text or after it, and its failure message links the text. This is the "New checks" section from #5417, applied to every check.

An issue closed without a rule states the reason.

### 5. Document requirements

- Each document opens with one paragraph saying whom it is for and when to read it.
- The rule comes first and the reason after it. The incident that prompted a rule goes into the pull request or a decision record, not the document.
- A page should take about ten minutes to read, roughly 2,500 words. Above that, split it by concept, and update the index in the same change.
- A document describes the rule in force now, with no "this PR", no phases and no history. `docs/agents/overview.md` already says this for product documentation, and here it applies to rules too.
- A document is organised by the project's concepts (packages, applications, APIs, tenants). Tool-specific instructions go under the project rule they serve, as examples of how to follow it.
- Imperative capitals ("CRITICAL", "MUST") appear only in `AGENTS.md`.

### 6. Website rendering (optional)

The website already imports package READMEs from this repository with `hack/update_apps.sh`. A sibling target would copy `docs/contributing/` from `main` into one section of the site that is not versioned, because the rules in force are the ones on `main`, which a pull request is written against. That section would get the site's navigation and search. Each page names its source file and says that edits go to `cozystack/cozystack`. Links inside `docs/contributing/` stay relative, and the import rewrites links to code paths into GitHub URLs.

## User-facing changes

None for operators or tenants. Contributors get one entry point, `CONTRIBUTING.md`, and an index of tasks, and rules enforced in review are written down. Agents read the same rules through `AGENTS.md`, which gets shorter.

## Upgrade and rollback compatibility

Nothing is deployed. The move does have a cost in the repository itself:

- 89 files outside `docs/agents/` reference a path in it, 69 of them `e2e-testing.md`, mostly in comments. The move rewrites them in the same pull request.
- Four tests read the documents that move as data: `hack/downstream-trigger-map.bats` and `hack/label-workflows-contract.bats` read `contributing.md`, `hack/bats-runner-contract.bats` greps `overview.md` for two commands, and `hack/cozyreport.bats` greps `e2e-testing.md`. They take the new paths in the same pull request and fail loudly if one is missed. When a later pull request splits a file, the path in such a test follows the text it greps for: the trigger map test follows the map to `downstream.md`. `hack/check-commit-trailers.sh` names `contributing.md` in its error message, and that is updated too.
- Open pull requests that edit a moved file rebase through git's rename detection, as long as the move pull request renames files without changing their content and leaves nothing behind at the old path.

Rollback is a revert.

## Security

There is no new trust boundary. `docs/contributing/` inherits the `/docs/` owners from `CODEOWNERS`, the same owners `docs/agents/` has today. The playbook in `docs/agents/changelog.md` stays where `changelog-generate.yaml` reads it, so the move does not touch what that workflow runs.

## Failure and edge cases

- **A rule fits two homes.** The classification in §1 and the concepts in §2 decide. If it is still ambiguous, the rule goes where a reader is when they need it, and every task row that needs it lists that section.
- **A task row grows long.** Changing an application lists seven documents today. The row is a reading list, and an agent reads the listed sections rather than whole files. A row that keeps growing is a sign that a task should be split into two rows.
- **A stub left at an old path.** A stub breaks rename detection, because git then sees a heavily modified file and a separate new one, and every open pull request on that file conflicts. The rename pull request leaves no stubs. Known external links are fixed in paired pull requests to `cozystack/community` and the website, and any other external link to an old path returns 404.
- **A summary drifts from its home.** The home wins. A reviewer who notices fixes the summary or files a gap issue.
- **Gap issues pile up.** They are triaged like any issue. One closed without a rule says why, which still answers the question.
- **A reviewer keeps enforcing a rule they will not write down.** Step 2 of §4 makes that request droppable. `reviewing.md` says that blocking a change requires citing a rule or a defect.
- **A rule changes meaning while it is being moved.** A move does not change wording: the first pull request renames, and each later one moves the sections of one concept and changes no wording, except where two copies disagree, and then it says so in the pull request.

## Testing

**Placement.** Applied to the rule changes of the last two months, it places each rule in exactly one document:

| Change | Home |
| --- | --- |
| [#5193](https://github.com/cozystack/cozystack/pull/5193) where new code goes; no new coupling; which applications the project takes | `project.md`; `platform.md`; `applications.md`, with the criteria settled by community#106 |
| [#5194](https://github.com/cozystack/cozystack/pull/5194) what cozy-lib takes | `packages.md` |
| [#5253](https://github.com/cozystack/cozystack/pull/5253) what counts as a breaking change | `api.md` |
| [#5417](https://github.com/cozystack/cozystack/pull/5417) a new test is seen to fail; a new check names what it protects | `testing.md` |
| [#5437](https://github.com/cozystack/cozystack/pull/5437) downstream patches link upstream | `packages.md`; the agent line in `AGENTS.md` |
| [#5465](https://github.com/cozystack/cozystack/pull/5465) an implementation waits for its design | `pull-requests.md` |
| [#4932](https://github.com/cozystack/cozystack/pull/4932) DCO sign-off and required checks | `pull-requests.md` |
| [#3423](https://github.com/cozystack/cozystack/pull/3423) the OCIR and GHCR split | `images.md` |
| [#4005](https://github.com/cozystack/cozystack/pull/4005) E2E on approval | `e2e-testing.md`, with its workflow |
| [#5251](https://github.com/cozystack/cozystack/pull/5251) backport rules for CRD changes | `docs/release/backports.md` (unchanged) |
| [#5033](https://github.com/cozystack/cozystack/pull/5033) the changelog optional-repos check | `docs/agents/changelog.md` (unchanged) |
| [#5225](https://github.com/cozystack/cozystack/pull/5225) repository rulesets | `docs/release/`, next to the CI it gates |
| [community#140](https://github.com/cozystack/community/pull/140) design principles | principle 1 in `platform.md`, 2 to 4 in `testing.md`, 5 in `api.md`, 6 in `reviewing.md`; reasoning in community |
| `feat` versus `fix` by what a change does ([#5491](https://github.com/cozystack/cozystack/pull/5491)) | `pull-requests.md` |
| what an approval vouches for | `reviewing.md` |

If two reviewers of this proposal would place a row differently, the classification is wrong, and it gets fixed before the proposal is accepted.

**Agent replay.** One task per route in today's `AGENTS.md` (add a field to a CRD, add an application, write an E2E suite, open a pull request, and the rest) is given to a fresh agent that sees only `AGENTS.md`, and the record shows which files it opened and how much text it read before its first edit. The replay runs twice on the same tasks: on `main` before a step of the move, and on that step's branch. A task where the agent no longer reaches a rule it reached on `main`, or reads markedly more text to get there, blocks the merge of that step. The same replay works for the case behind community#140: give a fresh agent the task of cozystack#5349 and check whether it writes the platform test over application packages again.

**Human path.** Every section a task needs is two links from `CONTRIBUTING.md`: the index, then the section.

**Structure test.** A bats contract test in the style of `hack/downstream-trigger-map.bats` asserts that:

- every section the index and the `AGENTS.md` routes list exists as a file and a heading;
- each task lists the same sections in the index and in `AGENTS.md`;
- a link from one document under `docs/contributing/` to another appears only when some task row lists both;
- every copy the index lists names an existing source.

## Rollout

1. This proposal. community#140's placement table points into the documents named in [Scope](#scope-and-related-proposals).
2. **Rename (cozystack).** `docs/agents/overview.md` becomes `docs/contributing/project.md`, `docs/agents/contributing.md` becomes `pull-requests.md`, `e2e-testing.md` and `image-refs.md` move as `e2e-testing.md` and `images.md`, and `docs/deprecating-applications.md` becomes `retiring-applications.md`, all with their content unchanged. References and contract-test paths are updated, the index is added with the task table, the `AGENTS.md` routes are retargeted, and `docs/agents/releasing.md` is removed. The review is `git diff --find-renames` plus the index. The structure test from [Testing](#testing) lands here too.
3. **Split by concept (cozystack), one pull request each.** `project.md` gives `platform.md`, `packages.md`, `applications.md`, `testing.md` and `documentation.md` their sections. `pull-requests.md` gives `reviewing.md`, `downstream.md` and `project.md` theirs. The Working Principles move out of `AGENTS.md`. Each pull request updates the task rows in the index and in `AGENTS.md` to the sections' new places, and changes no wording.
4. **Entry points.** `CONTRIBUTING.md` links the index and says how a missing rule gets written. The `area/contributing` label and its scope mapping in `pr-labeler.yaml` are added. `community/contributors/README.md` replaces restated rules with links, which closes community#125 and community#139.
5. **Rule pull requests retarget.** Open pull requests that add a rule move their text into its home per the table in [Testing](#testing). Copies in the PR template and `.gemini/styleguide.md` are reduced to summaries with links, or are listed in the index.
6. **Optional: the website** imports `docs/contributing/` into a section that is not versioned, and its Developer Guide links `packages.md` instead of restating it.

## Open questions

- **Directory name.** `docs/contributing/` matches `CONTRIBUTING.md`. `docs/development/` matches the website's Developer Guide.
- **One onboarding or two.** Should the onboarding steps in `community/contributors/README.md` move into `CONTRIBUTING.md`, so that whoever lands on the code repository reads one file? This proposal keeps both and removes only the restated rules.
- **Generated routes.** Should the `AGENTS.md` routes be generated from the index's task table by `make generate`, rather than kept by hand and checked against it?
- **Bot reviewers.** Which of the configured reviewers can read `docs/contributing/` directly, and which need a listed copy? `.gemini/styleguide.md` restates the architecture, the never-edit list and the commit types today.
- **Gap label.** Are `kind/documentation` and `area/contributing` enough to find the missing-rule backlog, or does it need a label of its own?
- **`e2e-testing.md`.** At 18,473 words it is seven times the page budget. Its CI-lane sections (§10, the container lane, the Proxmox lane) read as machinery for `docs/release/`. Splitting it means rewriting the section citations in 69 files, and it is left for its own proposal or pull request.
- **Page budget.** Is a soft target of about 2,500 words useful, or does it only invite arguments?

## Alternatives considered

- **Keep `docs/agents/` and declare it for everyone.** This is the cheapest option, but the name tells a person the directory is not for them. #5417 has to say so in a sentence, and review on community#140 asked for the normative text to move out of `docs/agents/` for the same reason.
- **Grow `CONTRIBUTING.md` to hold everything.** One file of about 40,000 words is not read by people. An agent would have to load all of it for every task, against the "match scope, then read first" rule in `AGENTS.md`.
- **Documents that link to each other instead of task rows.** Each document would end with "see also" links to what its reader needs next. The path to a rule would then depend on how each author linked, and a rule behind a link from a document is three hops from the index. With task rows every path is two links long and is listed in one file that the structure test reads.
- **Put the rulebook in `cozystack/community`, as Kubernetes keeps its contributor guide in `kubernetes/community`.** Rules here change together with the code they govern: #5251 and #4005 change their documents in the same pull request as their code, and contract tests read the documents as data. An agent working in `cozystack/cozystack` would not see the rules. Reasoning stays in community, as with community#140.
- **Make the website the source.** This has the same problem as community, and the site is versioned by release while the rules that apply are the ones on `main`.
- **One file per rule.** The index becomes the document, and reading one topic means opening thirty files. Decision records already keep the history of why a rule exists.
