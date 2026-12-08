# Spec template, with a source

For a spec written from a source document: functional requirements (an sdlc feature document, a 12deg productkb feature), a bug report or a refactoring request. Start with the header line under the title, then use these sections, in this order. Section guidance is in the HTML comments; remove the comments in the final document.

**Link, don't restate.** The source holds the product side: intent, context, personas, outcomes, boundaries, rollout stages, acceptance criteria, visuals. The spec never copies them. It cites them by link, to the section or the item (e.g. `[AC-3](<source file>#ac-3-late-cancellation)`, `[Stage 2](<source file>#stage-2-invited-customers)`), and adds only what is technical.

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
  # Only when other related documents exist; mirror each one with a body link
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

## 1. Intent

<!--
One or two sentences: how the product will deliver the source, technically. Don't restate the source's intent: link it.
-->

## 2. Source

<!--
What this spec takes from its source, and what it leaves there.
- Taken as given: the source's sections the spec builds on, by link (personas, outcomes, boundaries, rollout,
  acceptance criteria), and the IDs of the requirements it delivers (e.g. a PRD's S<n>, R<n>), as IDs only.
- The source's technical notes, when it has some: each one Adopted (and where), Rejected (and why), or Left to an ADR.
- The source's open questions that block the spec: listed, with a link, not answered here. They go back to the
  source's owner; the spec waits for the answer or marks the part they block as an open question.
-->

- **Taken as given:** [<section>](<source file>#<anchor>), …; delivers <requirement IDs, or "No IDs">.
- **Technical notes:**

| Note | Decision | Where or why |
| ---- | -------- | ------------ |
| [<the point>](<source file>#technical-notes) | Adopted / Rejected / Left to an ADR | <section of this spec, reason, or "Strong technical choices"> |

- **Blocking open questions:** <links, or "None">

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
"No database migration", "Public API unchanged". The source's product limits are not repeated: section 5 links them.
Refactoring: "No behaviour change" and "No new feature", unless the user explicitly says otherwise, and how
equivalence is proven.
-->

- <constraint>

## 5. Requirements, technically

<!--
One row per item of the source, in the source's order (and stage, when it has several): what the system must do for it.
- Functional requirements: one row per acceptance criterion.
- Bug report: first the root cause, as found in the code and confirmed by the user, in a short paragraph above the
  table; then one row per expected behaviour, and the reproducing check.
- Refactoring request: one row per behaviour that must stay identical, with how equivalence is checked.
Every item appears once. An item that needs nothing new says "Covered by <existing behaviour>".
Verification: how a test will see it (the test level and what it observes), for the test plan.
-->

| Source item | Technical behaviour | Contracts and data touched | Verification |
| ----------- | ------------------- | -------------------------- | ------------ |
| [<AC-1: short name>](<source file>#<anchor>) | <what the system does> | <API, event, table, config> | <test level, what it observes> |

## 6. Interfaces and data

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

## 7. Technical edge cases

<!--
Only the failure modes the source can't describe, since people don't see them: concurrency, idempotency and retries,
partial failures, timeouts, volumes and limits, ordering, offline and sync, backwards compatibility.
The unusual situations people see are already the source's acceptance criteria (section 5): don't repeat them.
Every expected behaviour is verifiable.
-->

| Edge case | Expected behaviour | Source item, if any |
| --------- | ------------------ | ------------------- |
| <situation> | <what must happen> | <link, or "None"> |

## 8. Security, permissions and other qualities

<!--
Who may do what, from the source, linked, turned into roles and authorisation rules; then privacy, audit,
observability (logs, metrics, alerts), accessibility and internationalisation, for what is technical only.
Write "Nothing beyond the existing rules" for a quality the change doesn't touch.
-->

- **Permissions:** <rule> ([source](<source file>#<anchor>))
- **Privacy and audit:** <rule>
- **Observability:** <what is logged, measured, alerted on>

## 9. Delivery per stage

<!--
One sub-section per rollout stage of the source, linked, not restated (a single stage: no sub-sections).
For each: the technical delivery of that stage: feature flags, migration order, deploy order across sub-systems,
compatibility window, prerequisites (other specs, also listed in `links` as `depends-on`; infrastructure, access,
data, decisions) and the technical checks that say it is done. "None" for prerequisites only once the user confirms.
-->

### [Stage 1: <name>](<source file>#<anchor>)

- **Delivery:** <flags, migration and deploy order>
- **Prerequisites:** <prerequisite, or "None">
- **Done when:** <technical check>

## 10. Strong technical choices

<!--
The choices this spec leaves open that are costly to reverse, shape several sub-systems or their contracts, add a
technology or a dependency, or have lasting consequences on cost, security or operations: the input of the adr skill.
Each with why it matters. No decision here: link each ADR once it is written. Write "None" when there are none.
-->

- **<choice>:** <why it matters> <(ADR: [<title>](<path>), once written)>

## 11. Coverage

<!--
The check that nothing in the source is left out: every acceptance criterion (or expected behaviour, or behaviour that
must stay identical) has its row in section 5; every boundary is respected, with the technical scope it excludes;
every rollout stage has its sub-section in section 9; every requirement ID the source delivers is covered.
-->

- [ ] Every source item has its row in section 5.
- [ ] Every [boundary](<source file>#<anchor>) is respected: <technical scope it excludes, or "nothing to add">.
- [ ] Every rollout stage has its sub-section in section 9.
- [ ] Every requirement ID the source delivers is covered: <IDs → sections>.

## 12. Open technical questions

<!--
Technical questions only, each with what would settle it (who decides, what to find out). Product questions are not
answered here: they go back to the source's owner, and are listed in section 2. Write "None" when there are none.
-->

- **<question>?** <what would settle it>

<!-- Footnotes: one per cited source, label = sources[].id -->

[^short-id]: <source title>, <URL or path>
````
