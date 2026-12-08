# Resolve the gaps of a spec

`/sdlc:specs resolve <spec> [<gap numbers>]` goes through the gap notes that [review](review.md) wrote into a spec, one gap at a time, with the user, and settles each one. Without gap numbers, it takes every gap, in the order of their numbers.

## Rules

1. **One gap at a time,** in the order of their numbers (or the order the user gives). Never batch fixes the user hasn't seen.
2. **The user decides.** Propose a resolution with your reasons; nothing changes in the spec until the user says yes.
3. **The spec only.** Edit the spec, never the source or any other document. A gap that needs the source to change goes back to the source's owner (see [Resolutions](#resolutions)).
4. **The spec's rules still hold.** A fix follows the [specs skill](SKILL.md) and the spec's template: link the source rather than restate it, give every made choice its basis, decide no open choice (it goes to an ADR), keep statements checkable.
5. **No product decision.** A gap whose fix is a product decision (what people do or see, who may do what, a boundary, a rollout stage) is never settled in the spec: it goes back to the source.

## Before the first gap

1. Read the spec in full, and its source, found as [review](review.md#the-source) finds it.
2. List the gap notes: each blockquote that starts `> **Gap <n> · <kind>** (review of <date>):`. None: say so in one line, and offer [review](review.md) instead.
3. When the source changed after the review date, say so: some gaps may be stale, and a new review may be worth running first. The user decides.
4. Say how many gaps there are, by kind, and start with the first.

## For each gap

1. **Show it:** its number and kind, the note, the spec's content it follows, and the requirement or rule it cites (quote the source's lines, with the link).
2. **Propose a resolution** (see below), with the exact new text when it is a fix to the spec. Use your structured question tool (e.g. `AskUserQuestion` in Claude Code) for the choice, with your proposal first.
3. **Apply it** as soon as the user decides: edit the spec, then remove the gap's note. Read the spec again before each edit, in case the user changed it.
4. **Tell the user in one line** what changed, then move to the next gap.

Gap numbers aren't renumbered while resolving: the user refers to them by the numbers the review gave.

## Resolutions

| Resolution | When | What changes |
| --- | --- | --- |
| **Fix the spec** | The spec is wrong or incomplete: a missing row, a weaker or contradicting statement, a restated passage, a choice without a basis, something no one can check. | The spec, as agreed; the note is removed. |
| **Change the source** | The spec is right and the source is wrong, incomplete or ambiguous; or the fix is a product decision; or the spec goes beyond the source and the user wants to keep it. | The spec doesn't settle it. The question is listed as a product open question (under Source in a spec with a source, or as `> **Open question:** …` in a spec without one), linked to the source item; the parts it blocks say so; the note is removed. Tell the user which skill owns the source (e.g. `/sdlc:feature`, `/sdlc:bug`, `/12deg:feature review`). |
| **Open choice** | The gap is a technical choice the spec settled without a basis, or that two credible options could settle (**Decided** on a technical point, a made choice failing its basis). | The choice moves to the Open part of Technical choices, with why it matters, the options known, what it blocks and "To write" for its ADR; the statements that decided it say "depends on <question>"; the note is removed. |
| **Not a gap** | The review misread the spec or the requirement, and the user confirms it. | The note is removed. When the misreading came from ambiguous wording in the spec, fix the wording too. |
| **Later** | The user wants to come back to it. | Nothing: the note stays, and a later resolve or review finds it. |

An **Unclear** gap is first made clear: ask which reading holds, then resolve it as one of the above.

## At the end

1. Summarise in the conversation: the gaps resolved, by resolution; the product open questions sent back to the source, with the skill that owns it; the new open choices, each requiring an ADR (`/sdlc:adr <path to the spec>`); the gaps left for later.
2. The spec stays `status: draft`, or goes back to it (keeping its `verified` entries) if it was `stable`: changes are approved in a pull request, as described in [Publishing](SKILL.md#publishing). Offer to commit the changes on the spec's pull request branch, or to open one, with the user's go-ahead.
3. When gaps were sent back to the source, the next step is to update the source, then run [review](review.md) again.
