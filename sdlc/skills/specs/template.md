# Spec template

Start with the header line under the title, then use these sections, in this order. Section guidance is in the HTML comments; remove the comments in the final document.

````markdown
---
description: <one-line summary of the intent>
generated:
  at: <ISO 8601 datetime with UTC offset>
  by: <agent>/<version>
id: <type>-<slug> # <requirements-id>-spec when written from a requirements document
# Only when related specs exist; mirror each one with a body link
links:
  - note: <why they are related>
    rel: <depends-on | references | relates-to | supersedes>
    to: <target spec id>
  # When written from a requirements document; mirrored under the title
  - note: The requirements document this spec specifies.
    rel: specifies
    to: <requirements-id>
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

<!-- The document type, then the subject type: exactly one of Feature | Bug fix | Refactoring -->

**Technical specs** · **<Feature | Bug fix | Refactoring>**

<!--
For a spec written from a requirements document only: the document it specifies, mirroring the `specifies` link.
-->

Specifies [<requirements document title>](/<path to the requirements document>.md).

## 1. Intent and deliverables

<!--
First, one to three sentences: the purpose of this work and the outcome it delivers.
Then what the work produces, concretely, one row per deliverable: each package or app released, with the kind of
version bump (flag every breaking change); each new package or service; each data migration; each config or
infrastructure change; each feature flag; each documentation update. With several rollout phases, the phase that
ships it (section 9); otherwise "Single phase".
-->

<purpose and outcome>

| Deliverable | Kind | Where | Version | Phase |
| ----------- | ---- | ----- | ------- | ----- |
| <name, e.g. @scope/package release> | Release / New package / New service / Migration / Config / Infrastructure / Feature flag / Docs | <repository[/package path]> | <major / minor / patch, "breaking" when it is; or "—"> | <Phase 1: <name>, or "Single phase"> |

## 2. Context

<!--
Background a newcomer needs to understand why this matters.
- Feature: the pain points it resolves, how users cope today, links to similar features in other apps, screenshots, mockups.
- Bug fix: steps to reproduce (numbered), expected behaviour, actual behaviour, environment, frequency/severity, logs or screenshots, known workarounds.
- Refactoring: the code-quality pain, the affected modules, why now.
Related specs: one plain link per `links` entry, e.g. "Depends on [<title>](/<target-file>.md)."
-->

## 3. Personas

<!--
Everyone impacted, and how. Most impacts should be gains, but state losses honestly.
-->

| Persona | Impact | Gains | Losses |
| ------- | ------ | ----- | ------ |
| <name>  | Positive / Negative / Mixed | <concrete gain> | <concrete loss, or "None"> |

## 4. Constraints

<!--
Hard requirements that must be met; each one verifiable.
Examples: "No new feature", "Public API unchanged", "Response time ≤ 200 ms at p95", "Must work offline", "No database migration".
-->

- <constraint>

## 5. Technical choices

<!--
The technical choices this work involves, each one validated with the user.
Made: choices already settled. Basis, exactly one of:
- Requirement: a constraint (section 4) or a formal requirement imposes it; link it.
- Existing architecture: the code already does it this way; name the path, or the existing ADR.
- Easy decision: one obvious, reversible, local option; the reason in one line. A reason that needs more, or two
  credible options, makes the choice open.
- ADR: an open choice whose ADR is now accepted; link it.
Open: choices still to be made, the open technical questions. Each one requires an ADR, written with the adr skill:
"To write" until it exists, then its link. Nothing in this spec decides it; the sections it blocks say
"depends on <question>". When its ADR is accepted, the choice moves to Made, with the basis ADR.
List a choice when a reader could otherwise wonder: a technology, a contract shape, where something lives, an existing
pattern deliberately followed. Routine choices that just follow the code's existing patterns are not listed.
Bug fix: the fix approach is a choice; the root cause is not. Refactoring: the target structure is a choice.
Write "None" in a part that has nothing.
-->

### Made

| Choice | Basis | Reference |
| ------ | ----- | --------- |
| <what is decided> | Requirement / Existing architecture / Easy decision / ADR | <constraint or requirement; code path or ADR; one-line reason> |

### Open

| Question | Why it matters | Options known | Blocks | ADR |
| -------- | -------------- | ------------- | ------ | --- |
| <the choice to make, as a question> | <costly to reverse, shapes contracts, adds a dependency, lasting cost or security> | <A; B> | <sections, phases or stories that depend on it> | <link, or "To write"> |

## 6. Boundaries

<!--
What is explicitly not included / out of scope, including related ideas the user chose to defer.
-->

- <out-of-scope item>

## 7. Edge cases

<!--
Unusual, boundary and failure situations, and the expected behaviour for each: empty, missing or invalid input,
limits and volumes, concurrency, permissions, partial failures, timeouts, offline, backwards compatibility.
Every expected behaviour must be verifiable.
-->

| Edge case | Expected behaviour |
| --------- | ------------------ |
| <situation> | <what must happen> |

## 8. User stories

<!--
One story per need, written for a persona from section 3, each with acceptance criteria in Given / When / Then form.
Reference formal requirement IDs when the story derives from one.
- Feature: the stories the feature delivers.
- Bug fix: the story the bug breaks, with acceptance criteria describing the expected (fixed) behaviour.
- Refactoring: maintainer / developer stories; end-user behaviour stays unchanged.
-->

### US-1: <short name>

As a <persona>, I want <capability>, so that <benefit>.

**Acceptance criteria:**

- **Given** <context>, **when** <action>, **then** <outcome>.

## 9. Rollout

<!--
How the change reaches users or production. Single phase: describe it directly, without sub-sections.
Multiple phases: one sub-section per phase, in delivery order. For each phase: what it delivers, who gets it
(all users, a cohort, behind a feature flag, internal only), and the exit criteria to move on to the next phase.
-->

### Phase 1: <name>

- **Delivers:** <scope of this phase>
- **Audience:** <who gets it, and how it is switched on>
- **Exit criteria:** <verifiable condition to move to the next phase>

### Phase 2: <name>

- **Delivers:** <scope of this phase>
- **Audience:** <who gets it, and how it is switched on>
- **Exit criteria:** <verifiable condition to finish the rollout>

## 10. Prerequisites

<!--
What must be true or done before work on a phase can start: other specs delivered (also listed in `links` as
`depends-on`), infrastructure, access and credentials, data migrations, decisions, third-party agreements.
Single phase: a plain list. Multiple phases: one sub-section per phase, matching the Rollout phases.
Write "None" when nothing is required for a phase.
-->

### Phase 1: <name>

- <prerequisite, or "None">

### Phase 2: <name>

- <prerequisite, or "None">

## 11. User journey

<!--
Title this section "User journey" when a user is involved, "Workflow" otherwise.
Diagrams as much as words (Mermaid). Typical choices:
- Feature: the new journey as a flowchart or sequence diagram, including error and edge paths.
- Bug fix: the actual (broken) journey vs the expected journey.
- Refactoring: the workflow / component interactions before vs after (behaviour identical).
Add short notes only where the diagram needs explaining.
-->

```mermaid
flowchart TD
  A[Start] --> B{Decision}
  B -- yes --> C[Outcome]
  B -- no --> D[Alternative outcome]
```

## 12. Blast radius

<!--
For existing systems: the components likely to be impacted, and in what way.
Components: modules, packages, services, APIs, database tables, config, jobs, integrations, docs, tests.
Impact kinds: modified, extended, replaced, removed, behaviour change, contract change (API, schema, events), migration needed, retest only.
Name components as they appear in the code (paths, package names), and add a diagram when the dependencies are not obvious.
For a new system with nothing existing to impact, write "Not applicable: new system." instead of the table.
Codebase scope: one bullet per repository (with the app or package path in a monorepo), even for a new system;
"Not analysed: <reason>" instead of the branch and commit for a repository left out or not reachable.
-->

**Codebase scope:**

- <repository>[/<app or package path>] @ <branch> (<short commit>)

| Component | Impact | Details |
| --------- | ------ | ------- |
| <path or name> | <impact kind> | <what changes and why> |

<!-- Footnotes: one per cited source, label = sources[].id -->

[^short-id]: <source title>, <URL or path>
````
