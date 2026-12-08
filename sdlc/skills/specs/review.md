# Review a spec

`/sdlc:specs review <spec> [<source>]` critically reviews a technical spec against what it must deliver, and writes each gap into the spec, right after the content it refers to. It changes nothing else. The gaps are then gone through with the user by [resolve](resolve.md).

- **Against its source**, when the spec has one: the document it `specifies` (functional requirements, a 12deg productkb feature, a bug report, a refactoring request), and the material that source names as a requirement.
- **Against its own requirements**, when it has none: a spec written without a source holds its requirements itself (Intent, Personas, Constraints, Boundaries, Edge cases, User stories, Rollout), and its technical content (Deliverables, Technical choices, Prerequisites, User journey, Blast radius) is checked against them.

## Rules

1. **Write the gap notes into the spec, and nothing else.** Don't change the spec's own text or its frontmatter, and don't edit the source or any other file. Don't commit: the user decides what to do with the notes, usually with [resolve](resolve.md).
2. **Write gaps, not opinions.** A gap is a disagreement between the spec and a requirement, or a break of the spec's own rules (see [What to check](#what-to-check)), with a place in each. Don't write about style, or about a technical choice the user made, unless it breaks a requirement or a rule.
3. **Be critical.** Read the spec as its next readers will: the authors of the design, the test plan, the ADRs and the implementation plan, who can't ask anyone. Every requirement left uncovered, every statement no one can check, every choice made without a basis is a gap.
4. **Never assume.** When the source or a requirement can be read in two ways, write the gap as **Unclear**, and say both readings.
5. **Read what is given, as it is.** Don't widen the review to code beyond the spec's codebase scope, and don't fix anything.

## The inputs

### The spec

Read the spec in full. No `<spec>` given: ask for it, the one question before the review. A file that isn't a technical spec (another `type`, no recognisable spec sections): say so in one line, and stop.

### The source

Use the first that applies:

1. The `<source>` argument.
2. The document the spec names: its `specifies` link, then `sources` or a body link, by path, URL or `id`.
3. A requirements document in the spec's own folder, when the spec sits next to it (e.g. `<slug>.feature.md` next to `<slug>.techspec.md`, `feature-x.md` next to `feature-x-spec.md`).
4. None: the spec has no source. Review it against its own requirements, and say so in the summary's first lines. When the spec looks written from a source it doesn't name (it links a feature, or lacks Personas and User stories), ask the user for the source first.

Read the source in full. Its technical notes, when it has some (e.g. the Technical notes of a 12deg feature), are not requirements: write no gap against them, except that each must appear in the spec's Technical choices.

### The requirements the source names

Read each document the source cites as a requirement:

- the stories and requirements it delivers (e.g. a 12deg feature's `Delivers S<n>; R<n>`, against the PRD's functional area);
- the parent feature of a sub-feature;
- each source that an acceptance criterion, a boundary or an outcome cites, such as a page of a user manual, a policy or a regulation;
- each other document the source says the spec must follow.

Don't read as requirements: similar features in other apps, competitors, screenshots and mockups, which illustrate the intent. Follow a link from a requirement only when the requirement says to. A document you can't read (not found, behind a login, human-only such as a 12deg bundle's `raw/`) goes under _Not read_, with the reason.

### Freshness

Compare the version of the source the spec says it read (the `Specifies` line, or `generated.at`) with the source's current `generated.at` or last commit. When the source changed after the spec, say so in the summary's first lines: gaps can come from that change.

## What to check

Every gap has one **kind**:

| Kind | The spec… |
| --- | --- |
| **Missing** | has nothing for a requirement (an acceptance criterion, a persona, an outcome, a rollout stage, a boundary, a rule from a cited source), or lacks what its template requires (a deliverable's version bump, a made choice's basis, an open choice's ADR). |
| **Contradicts** | says something a requirement excludes, or two of its own statements disagree. |
| **Weaker** | covers a requirement only in part, or makes it optional, or less strict (a longer delay, fewer cases, fewer people). |
| **Beyond scope** | adds behaviour the source doesn't ask for, or that its boundaries exclude. |
| **Decided** | settles a question the source leaves open (its Open questions), or an open technical choice (one that requires an ADR) anywhere outside an accepted ADR. |
| **Restates** | copies the source instead of linking it (a spec with a source only). |
| **Unclear** | can't be checked, because the spec or the requirement is ambiguous or not testable. |

Check at least these pairs. A spec in another format is matched by what its sections hold.

**With a source** ([template-source.md](template-source.md)):

| The source (or a requirement it cites) | The spec |
| --- | --- |
| Intent | 1. Intent and deliverables |
| Deliverables, when it has some | 1. the deliverables table, each row linked to the one it serves |
| Personas, Outcomes | 6. Requirements, technically; 9. Security, permissions and other qualities |
| Boundaries | 11. Coverage, and every section, for **Beyond scope** |
| Rollout, its stages and who gets each | 1. each deliverable's stage; 10. Delivery per stage |
| Acceptance criteria, stage by stage (bug report: expected behaviours; refactoring request: behaviours that must stay identical) | 6. one row each; 8. Technical edge cases |
| Who may do what | 9. Permissions |
| Open questions | every section, for **Decided**; 2. Source, which lists the blocking ones |
| Technical notes | 5. Technical choices: each one made or open |
| Every product statement | every section, for **Restates** |

**Without a source** ([template.md](template.md)):

| The spec's requirements | The spec's technical content |
| --- | --- |
| Intent, User stories | 1. the deliverables: everything the stories need ships somewhere |
| Constraints | 5. Technical choices with the basis Requirement; every section, for **Contradicts** |
| User stories and their acceptance criteria | 7. Edge cases, 11. User journey (each story and criterion visible), 12. Blast radius |
| Rollout phases | 1. each deliverable's phase; 10. Prerequisites, one per phase |
| Boundaries | every section, for **Beyond scope** |

**In both:**

- **Deliverables:** each has its kind, where it lives, its version bump with breaking changes flagged, and its stage or phase; every stage or phase ships at least one; every component the blast radius changes in a way users get is delivered by one.
- **Technical choices:** every made choice has one basis and its reference; an easy decision fits in one line; every open choice has why it matters, the options known, what it blocks and its ADR or "To write"; no open choice is decided elsewhere in the spec (**Decided**); a section that rests on an open choice says "depends on <question>".
- **Checkable:** every constraint, edge case, acceptance criterion and done check can be verified by a test or a reviewer.
- **Coverage**, when the spec has the section: each box it ticks is true.

One gap for each requirement and each place. Two requirements broken by one statement are two gaps.

## The gap notes

**Write each gap into the spec, right after the content it refers to**, as a blockquote of its own:

```markdown
| [AC-4: Late cancellation](booking-calendar.feature.md#ac-4-late-cancellation) | Cancelling is refused less than 1 hour before the slot. | `DELETE /bookings/:id` | API test |

> **Gap 2 · Contradicts** (review of 2026-12-07): the spec refuses cancelling less than 1 hour before the slot. [AC-4](booking-calendar.feature.md#ac-4-late-cancellation) says 24 hours.
```

- **The note's first words are fixed**: `> **Gap <n> · <kind>** (review of <YYYY-MM-DD>):`. A later review, and [resolve](resolve.md), find the notes by them.
- **One number for each gap, through the whole spec**: 1, 2, 3…, in the order the notes appear, never restarting in a section. The user refers to a gap by its number.
- **Right after its content**: after the paragraph, the list item, the table or the diagram it is about, never inside a table or a diagram. After a list item, indent the note to the item's level, so that the list continues.
- **A missing requirement** goes where the spec should hold it: after the last content of the section it belongs in, or after the item it should join. A gap that fits no section goes at the end of the body, before the footnote definitions.
- **Each note in one or two sentences**: what the spec says, what the requirement or the rule says, and a link to it (a source section or acceptance criterion, a cited requirement, a section of this spec). No proposed fix, unless the requirement states it word for word. Links relative to the spec, or absolute URLs.
- **A section with no gap gets no note.**
- **A later review starts clean.** Before writing, remove every earlier gap note from the spec, and only them: each blockquote that starts `> **Gap <n> · `. Then number the new gaps from 1. A gap that was fixed is gone, and one that remains gets its new number.
- **A spec you can't write** (a URL, a file you have no access to): write nothing, and give the notes in the conversation instead, section by section, in the order of the spec.

## The summary

When the notes are written, give a short summary in the conversation:

```markdown
**Reviewed [<spec title>](<spec path>) against [<source title>](<source path>)**, <YYYY-MM-DD>

Read: the source, <each requirement it cites, linked>.
Not read: <document, and why>. <Or leave this line out.>
<The source changed after the spec: source <date>, spec read <date>. Or leave this line out.>
<No source: reviewed against the spec's own requirements. Or leave this line out.>

**5 gaps**, written into the spec after the content each refers to: 3 Missing, 1 Contradicts, 1 Decided.

- 1. Intent and deliverables: 1
- 6. Requirements, technically: 2, 3, 4
- 11. Coverage: 5
```

- One line for each section that has a gap, in the order of the spec, with the gap numbers in it.
- No gaps at all: say so in one line under the _Read_ line, and write nothing into the spec, apart from removing the earlier notes.
- Then give the next step: going through the gaps with [resolve](resolve.md) (e.g. `/sdlc:specs resolve <path to the spec>` in Claude Code). Don't fix them here.
