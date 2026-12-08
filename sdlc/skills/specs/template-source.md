# Spec template, with a source

For a spec written from a source document: functional requirements (an sdlc feature document, a 12deg productkb feature), a bug report or a refactoring request. Start with the header line under the title, then use these sections, in this order. Section guidance is in the HTML comments; remove the comments in the final document.

**Link, don't restate.** The source holds the product side: intent, context, personas, outcomes, boundaries, rollout stages, acceptance criteria, visuals. The spec never copies them. It cites them by link, to the section or the item (e.g. `[AC-3](<source file>#ac-3-late-cancellation)`, `[Stage 2](<source file>#stage-2-invited-customers)`), and adds only what is technical: what the work delivers, the technical choices, made and open, and how each requirement is met.

````markdown
---
description: <one-line summary: how the product will deliver the source, technically>
generated:
  at: <ISO 8601 datetime with UTC offset>
  by: <agent>/<version>
id: <requirements-id>-spec # or the bundle's own id rule
links:
  # Always; mirrored under the title
  - note: The source document this spec specifies.
    rel: specifies
    to: <source id>
  # Only when other related documents exist (e.g. an accepted ADR); mirror each one with a body link
  - note: <why they are related>
    rel: <depends-on | references | relates-to | supersedes>
    to: <target id>
sources:
  - id: <short-id>
    resource: <URL or path>
    title: <source title>
status: draft
tags:
  - <feature | bug-fix | refactoring> # the subject type, as on the line under the title
  - <tag>
title: <Title>
type: Technical specs
# Added on merge by okf-approve, never by hand:
# verified:
#   - at: <ISO 8601 datetime with UTC offset>
#     by: human:<GitHub login>
---

# <Title>

<!-- The document type, then the subject type: Feature for functional requirements, Bug fix for a bug report, Refactoring for a refactoring request -->

**Technical specs** · **<Feature | Bug fix | Refactoring>**

Specifies [<source title>](<path to the source>) (read at <the source's generated.at, or its commit>).

## 1. Intent and deliverables

<!--
First, one or two sentences: how the product will deliver the source, technically. Don't restate the source's
intent: link it.
Then what the work produces, concretely, one row per deliverable: each package or app released, with the kind of
version bump (flag every breaking change); each new package or service; each data migration; each config or
infrastructure change; each feature flag; each documentation update.
- Stage: with several rollout stages, the stage that ships it, linked to the source's stage; otherwise "Single stage".
- When the source has its own deliverables (e.g. the Deliverables section of an sdlc feature document), link the one
  each row serves, rather than restating it.
Section 10 says how and in which order they ship; this table says what ships.
-->

<how the product will deliver the source, technically>

| Deliverable | Kind | Where | Version | Stage |
| ----------- | ---- | ----- | ------- | ----- |
| <name, e.g. @scope/package release> | Release / New package / New service / Migration / Config / Infrastructure / Feature flag / Docs | <repository[/package path]> | <major / minor / patch, "breaking" when it is; or "—"> | <[Stage 1: <name>](<source file>#<anchor>), or "Single stage"> |

## 2. Source

<!--
What this spec takes from its source.
- Taken as given: the source's sections the spec builds on, by link (personas, outcomes, boundaries, rollout,
  acceptance criteria), and the IDs of the requirements it delivers (e.g. a PRD's S<n>, R<n>), as IDs only.
- Product open questions: the source's open questions, gaps or contradictions that block the spec, by link, not
  answered here. They go back to the source's owner; the part of the spec they block says so.
The source's technical notes, when it has some, are not listed here: each one is a technical choice, in section 5.
-->

- **Taken as given:** [<section>](<source file>#<anchor>), …; delivers <requirement IDs, or "No IDs">.
- **Product open questions:** <links, or "None">

## 3. Codebase scope and blast radius

<!--
Codebase scope: one bullet per repository (with the app or package path in a monorepo), even for a new system;
"Not analysed: <reason>" instead of the branch and commit for a repository left out or not reachable.
The components likely to be impacted, and in what way. Impact kinds: modified, extended, replaced, removed,
behaviour change, contract change (API, schema, events), migration needed, retest only.
Name components as they appear in the code. For a new system with nothing to impact: "Not applicable: new system."
-->

**Codebase scope:**

- <repository>[/<app or package path>] @ <branch> (<short commit>)

| Component | Impact | Details |
| --------- | ------ | ------- |
| <path or name> | <impact kind> | <what changes and why> |

## 4. Technical constraints

<!--
Hard, verifiable, technical requirements: compatibility, performance budgets, security, platform limits,
"No database migration", "Public API unchanged". The source's product limits are not repeated: section 6 links them.
Refactoring: "No behaviour change" and "No new feature", unless the user explicitly says otherwise, and how
equivalence is proven.
-->

- <constraint>

## 5. Technical choices

<!--
The technical choices this work involves, each one validated with the user.
Made: choices already settled. Basis, exactly one of:
- Requirement: a constraint (section 4) or a source item imposes it; link it.
- Existing architecture: the code already does it this way; name the path, or the existing ADR.
- Easy decision: one obvious, reversible, local option; the reason in one line. A reason that needs more, or two
  credible options, makes the choice open.
- ADR: an open choice whose ADR is now accepted; link it.
Open: choices still to be made, the open technical questions. Each one requires an ADR, written with the adr skill:
"To write" until it exists, then its link. Nothing in this spec decides it; the sections it blocks say
"depends on <question>". When its ADR is accepted, the choice moves to Made, with the basis ADR.
List a choice when a reader could otherwise wonder: a technology, a contract shape, where something lives, an existing
pattern deliberately followed. Routine choices that just follow the code's existing patterns are not listed.
The source's technical notes each end up here: adopted (Made, the note linked in Reference), still undecided (Open),
or rejected (Made, with the option chosen instead).
Bug fix: the fix approach is a choice; the root cause is not (section 6). Refactoring: the target structure is a choice.
Write "None" in a part that has nothing.
-->

### Made

| Choice | Basis | Reference |
| ------ | ----- | --------- |
| <what is decided> | Requirement / Existing architecture / Easy decision / ADR | <constraint or source item; code path or ADR; one-line reason> |

### Open

| Question | Why it matters | Options known | Blocks | ADR |
| -------- | -------------- | ------------- | ------ | --- |
| <the choice to make, as a question> | <costly to reverse, shapes contracts, adds a dependency, lasting cost or security> | <A; B> | <sections, stages or items that depend on it> | <link, or "To write"> |

## 6. Requirements, technically

<!--
One row per item of the source, in the source's order (and stage, when it has several): what the system must do for it.
- Functional requirements: one row per acceptance criterion.
- Bug report: first the root cause, as found in the code and confirmed by the user, in a short paragraph above the
  table; then one row per expected behaviour, and the reproducing check.
- Refactoring request: one row per behaviour that must stay identical, with how equivalence is checked.
Every item appears once. An item that needs nothing new says "Covered by <existing behaviour>". A row that rests on an
open choice says "depends on <question>".
Verification: how a test will see it (the test level and what it observes), for the test plan.
-->

| Source item | Technical behaviour | Contracts and data touched | Verification |
| ----------- | ------------------- | -------------------------- | ------------ |
| [<AC-1: short name>](<source file>#<anchor>) | <what the system does> | <API, event, table, config> | <test level, what it observes> |

## 7. Interfaces and data

<!--
Contracts: APIs, events, messages, config, feature flags, each new, changed or removed, with its compatibility
(who consumes it, how long the old one stays).
Data: entities and fields added or changed, migrations and backfills, retention, privacy class.
Write "No change" for either when nothing changes.
-->

### Contracts

| Contract | Change | Consumers | Compatibility |
| -------- | ------ | --------- | ------------- |
| <name as in the code> | New / Changed / Removed | <who uses it> | <how old and new coexist> |

### Data

| Entity or field | Change | Migration | Retention and privacy |
| --------------- | ------ | --------- | --------------------- |
| <name as in the code> | <added, changed, removed> | <none, migration, backfill> | <how long, privacy class> |

## 8. Technical edge cases

<!--
Only the failure modes the source can't describe, since people don't see them: concurrency, idempotency and retries,
partial failures, timeouts, volumes and limits, ordering, offline and sync, backwards compatibility.
The unusual situations people see are already the source's acceptance criteria (section 6): don't repeat them.
Every expected behaviour is verifiable.
-->

| Edge case | Expected behaviour | Source item, if any |
| --------- | ------------------ | ------------------- |
| <situation> | <what must happen> | <link, or "None"> |

## 9. Security, permissions and other qualities

<!--
Who may do what, from the source, linked, turned into roles and authorisation rules; then privacy, audit,
observability (logs, metrics, alerts), accessibility and internationalisation, for what is technical only.
Write "Nothing beyond the existing rules" for a quality the change doesn't touch.
-->

- **Permissions:** <rule> ([source](<source file>#<anchor>))
- **Privacy and audit:** <rule>
- **Observability:** <what is logged, measured, alerted on>

## 10. Delivery per stage

<!--
How the deliverables of section 1 ship: one sub-section per rollout stage of the source, linked, not restated
(a single stage: no sub-sections). For each: the order in which its deliverables ship across repositories, feature
flags, migration order, compatibility window, prerequisites (other specs, also listed in `links` as `depends-on`;
infrastructure, access, data, decisions, open choices) and the technical checks that say it is done.
Name the deliverables as in section 1. "None" for prerequisites only once the user confirms.
-->

### [Stage 1: <name>](<source file>#<anchor>)

- **Order:** <deliverable> then <deliverable>
- **Prerequisites:** <prerequisite, or "None">
- **Done when:** <technical check>

## 11. Coverage

<!--
The check that nothing is left out.
-->

- [ ] Every source item has its row in section 6.
- [ ] Every [boundary](<source file>#<anchor>) is respected: <technical scope it excludes, or "nothing to add">.
- [ ] Every rollout stage ships at least one deliverable (section 1) and has its sub-section in section 10.
- [ ] Every requirement ID the source delivers is covered: <IDs → sections>.
- [ ] Every technical note of the source is a made or an open choice in section 5.
- [ ] Every open choice has its ADR, or "To write".

<!-- Footnotes: one per cited source, label = sources[].id -->

[^short-id]: <source title>, <URL or path>
````
