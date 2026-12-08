---
name: specs
description: Write a single high-quality technical spec document (AI-XF 0.6.2 markdown, a superset of OKF 0.3) for exactly one feature, bug fix, or refactoring. Starts by asking the kind (feature, bug report, refactoring request) and the source document, if any. With a source (e.g. functional requirements from the feature skill or a 12deg productkb feature, a bug report, a refactoring request), the spec links it and adds only the technical aspects, without repeating it; without one, it interviews the user to turn a messy, ambiguous request into a self-contained spec. Also reviews a spec critically against its source (or its own requirements without one), writing each gap into the spec (review), and goes through those gaps with the user one by one (resolve). Use when the user asks to write, draft, create, refine, review or check a spec, technical spec, specification, or requirements for a change, to resolve or go through a spec's gaps, or invokes the specs skill directly (e.g. /sdlc:specs, /sdlc:specs review, /sdlc:specs resolve in Claude Code).
---

# Specs

Produce one technical spec document, in markdown conforming to AI-XF 0.6.2 (see [AI-XF format](#ai-xf-format)), that makes the next SDLC steps (design, test plan, implementation plan, implementation) easy and reliable. The spec:

- states what the work delivers, concretely, up front: the releases, new packages or services, migrations, configuration, feature flags and documentation it produces (see [Deliverables](#deliverables));
- clarifies the technical choices, made and open, so the next steps don't decide them again (see [Technical choices](#technical-choices)).

The user's input will be messy, unclear, ambiguous and full of holes. Your first job is to **ask questions and clarify intent**, not to write. Never assume: every fact, choice and inference that ends up in the spec must be validated by the user.

## Usage

```
/sdlc:specs [<request>]                      # write a spec: starts with the kind and the source
/sdlc:specs review <spec> [<source>]         # review a spec, writing each gap into it
/sdlc:specs resolve <spec> [<gap numbers>]   # go through the gaps with the user, one by one
```

- **review:** critically reviews the spec against its source, or against its own requirements when it has none, and writes each gap into the spec as a numbered note, right after the content it refers to. It changes nothing else. See [review.md](review.md).
- **resolve:** goes through the gap notes one at a time with the user, and settles each one: a fix to the spec, a question sent back to the source, a new open choice for an ADR, not a gap, or later. See [resolve.md](resolve.md).

The rest of this file is about writing a spec; review and resolve follow their own files, with this file's rules on what a spec must hold.

## Kind and source

Run with no information about the subject (e.g. `/sdlc:specs` alone), start with two questions, before anything else; skip either one the prompt already answers:

1. **Kind:** a feature, a bug report, or a refactoring request. It gives the spec's subject type: Feature, Bug fix or Refactoring.
2. **Source:** the path (or URL) of the document the spec is written from, such as functional requirements written by the [feature skill](../feature/SKILL.md) or a 12deg productkb feature (`<feature>.feature.md`), a bug report written by the [bug skill](../bug/SKILL.md) or a 12deg `.bugreport.md`, or a 12deg refactoring request (`.refactoringrequest.md`).

Then:

- **With a source,** read it in full, with the documents it names as requirements (e.g. the PRD stories and requirements a 12deg feature delivers, the parent of a sub-feature), and write a [spec with a source](#spec-with-a-source), using [template-source.md](template-source.md). Check that the source's kind matches the kind given; when it doesn't, ask.
- **Without a source,** interview the user as described in [Process](#process), and write a self-contained spec, using [template.md](template.md).

## Spec with a source

The source holds the product side; the spec adds the technical side.

- **Link, don't restate.** Never copy the source's intent, context, personas, outcomes, boundaries, rollout stages, acceptance criteria or visuals. Cite them by link, to the section or the item, and write only what is technical next to the link. A reader needs both documents, and neither repeats the other.
- **Every source item is covered.** Each acceptance criterion (for a bug report, each expected behaviour; for a refactoring request, each behaviour that must stay identical) gets one row in Requirements, technically, and each rollout stage gets its sub-section in Delivery per stage. The Coverage section is the check.
- **No product decision.** A product question the spec needs answered, a gap or a contradiction in the source, is not settled in the spec: list it under Source, tell the user, and point them to the source's owner and the skill that wrote the source (e.g. `/sdlc:feature`, or `/12deg:feature review` for a 12deg feature). The part of the spec it blocks stays an open question until the source changes.
- **The source's technical notes are not decisions.** Each one becomes a [technical choice](#technical-choices), made or open, as the user decides.
- **Only technical questions in the interview.** Ask about what the source can't say: the code as it is, contracts, data, failure modes, permissions as rules, observability, delivery order. Never ask the user again what the source already answers.
- **No diagrams.** The workflows are drawn with the [design skill](../design/SKILL.md).

## Rules

- **One subject per spec.** A spec covers exactly one feature, one bug fix, or one refactoring.
- **One type per spec.** A spec is `feature`, `bug fix`, or `refactoring` — never a mix. If the work blends types (e.g. "refactor X and add Y"), the main focus gets this spec; the rest is split off.
- **Pick the focus of the conversation.** Choose the subject and type that appear to be the main focus. If it isn't clear, ask — don't guess.
- **Side issues never leak in.** Other features, bug fixes or refactorings — mentioned by the user or discovered by you while exploring the code — are not added to the spec. For each one, ask the user whether to:
  1. split it into its own spec document (written after this one, in a separate pass), or
  2. park it for a later discussion.
- **Validate, don't assume.** When you infer something (from the code, the conversation, or common practice), present it as a proposal and get a yes/no before writing it down.
- **Watch out for unjustified couplings.** When the request, the code you explore, or the spec itself makes one component depend on another — or know about its internals — without a clear reason, flag it to the user. Typical signs: a generic or shared package that knows about a specific app or consumer, a component reaching into another's internals instead of its public API, a new circular dependency, two components that must change or ship together, or a feature that only works with one particular implementation of a dependency. Ask why the coupling is needed: if the user justifies it, record the reason in the spec (Constraints or Blast radius); if not, agree with the user on a decoupled outcome to specify instead.
- **What, and the technical choices, not the plan.** The spec states the problem, the expected outcome and its limits, what the work delivers, and the [technical choices](#technical-choices), made and open; with a source, it also states the technical behaviour, contracts and data that deliver it. It does not contain an implementation plan, task breakdown, or code — those are later steps.

## Deliverables

The first section, with the intent: what the work produces, one row per deliverable, so a reader sees at once what will ship. Each package or app released, with the kind of version bump, and every breaking change flagged; each new package or service; each data migration; each configuration or infrastructure change; each feature flag; each documentation update. With several rollout phases or stages, each deliverable names the one that ships it, and each phase or stage ships at least one. When the source has deliverables of its own (e.g. the Deliverables section of a feature document), each row links the one it serves rather than restating it. Rollout, or Delivery per stage, then says how and in which order they ship.

## Technical choices

The spec clarifies the technical choices the work involves, in one section with two parts (see [template.md](template.md) and [template-source.md](template-source.md)):

- **Made:** choices already settled, each with its basis:
  - **Requirement:** a constraint or a requirement (a source item) imposes it;
  - **Existing architecture:** the code already does it this way (name the path, or the existing ADR);
  - **Easy decision:** one obvious, reversible, local option, with the reason in one line. A reason that needs more, or two credible options, makes the choice open;
  - **ADR:** an open choice whose ADR has since been accepted.
- **Open:** choices still to be made, the open technical questions. **Each one requires an ADR**, written with the [adr skill](../adr/SKILL.md): the spec lists the question, why it matters, the options known and what it blocks, and decides nothing. The sections it blocks say "depends on <question>". When its ADR is accepted, the choice moves to Made, with the basis ADR.

List a choice when a reader could otherwise wonder: a technology, a contract shape, where something lives, an existing pattern deliberately followed. Routine choices that just follow the code's existing patterns are not listed. Every choice, and whether it is made or open, is validated with the user.

## Codebase scope

Before exploring any code, settle what the analysis covers. Propose a scope, inferred from the request, the linked material and the working directory, and confirm it with the user:

| Scope | Typical signs | What it covers |
| --- | --- | --- |
| Single repository | The working directory is in a git repository that isn't a monorepo. | The repository. |
| App or package in a monorepo | Workspace configuration at the repository root: `pnpm-workspace.yaml`, `workspaces` in `package.json`, `turbo.json`, `nx.json`, `lerna.json`, `go.work`, a Cargo `[workspace]`. | The app or package, the workspace packages it depends on and those that depend on it, and the shared root configuration. |
| Several repositories | The subject spans repositories: the working directory holds sibling repositories (e.g. all the repositories of a product family), or the request names components that live in other repositories. | Each repository the user includes, listed by name. |

- **Never widen the scope silently.** A component found outside the scope (e.g. a consumer in another repository) is raised with the user, who decides whether to add it to the scope.
- **Record the scope** in the document: each repository, with the app or package path for a monorepo, and the branch and commit analysed, so a reader knows what the analysis is based on. List anything in scope that wasn't analysed, and why.
- **Local working copies are preferred, not required.** A local working copy is fast to search, gives the current state of the code, and is the only way to use a code index such as CodeGraph, when you have one (with CodeGraph, pass each repository's path as `projectPath` when it has a `.codegraph/` directory). Look for each repository next to the current one, or ask the user for its path. When a repository has no local working copy, ask the user to choose:
  1. give its path, or clone it to a location they choose;
  2. read it remotely (e.g. `gh api`, `gh search code`): slower and partial, without a code index, so findings from it are marked as lower confidence;
  3. leave it out: it is listed as not analysed, and its components in the blast radius are marked unverified.
- **Don't change a working copy.** No pull, checkout, stash or clone without the user's go-ahead. Check each working copy's branch and uncommitted changes, and tell the user when it isn't on the branch the work is about, or looks out of date.

## Spec location

Right after the codebase scope (or first, outside a codebase), settle the folder the specs live in: it is the AI-XF bundle, and the existing specs in it are needed to spot related specs, prerequisites and contradictions, and to keep `id`s unique.

1. Infer candidates, in this order:
   - an AI-XF bundle already in or around the scope: a folder with a `manifest.ai-xf.yaml`;
   - a folder that already holds specs: markdown files with spec frontmatter (`type: Technical specs`, or, in older bundles, `Feature`, `Bug fix` or `Refactoring`), in the current folder or a sub-folder (`specs/`, `docs/specs/`, or any other);
   - a spec folder convention stated in the project (agent instructions such as `AGENTS.md`, `CLAUDE.md` or `GEMINI.md`, `README.md`, contributing guide);
   - for a scope with several repositories, the same signs in the folder that holds them (e.g. a `specs/` folder next to the repositories), since the specs then span repositories.
2. Always confirm with the user: propose the best candidate, and mention the others when there are several.
3. If you find no suitable candidate, ask the user where the specs should live; don't pick a default.

The spec file goes in the agreed folder as `<type>-<slug>.md`, where `<type>` is `feature`, `bugfix` or `refactoring`, unless the folder already follows another naming convention. A spec written from a source document is named after it instead, next to it, so the two files never share a name and the spec's name shows which document it specifies:

- a source from this plugin (functional requirements written by the [feature skill](../feature/SKILL.md), a bug report written by the [bug skill](../bug/SKILL.md)): `<requirements-id>-spec.md` (e.g. `features/feature-csv-export-spec.md` for `features/feature-csv-export.md`, `bugfixes/bug-menu-gone-spec.md` for `bugfixes/bug-menu-gone.md`);
- a 12deg productkb source: in the source's own folder, as `<slug>.techspec.md` (e.g. `booking-calendar/booking-calendar.techspec.md` next to `booking-calendar/booking-calendar.feature.md`), with the `id` and the other conventions of that bundle's `AGENTS.md` (its AI-XF version, the `id` derived from the path, the breadcrumb).

With a source, the spec location is the source's folder: confirm it with the user rather than looking for a spec folder.

## AI-XF format

The spec is an [AI-XF 0.6.2](https://github.com/DavidROliverBA/ai-xf-format/blob/v0.6.2/SPEC.md) concept, conforming at **Level 2 (AI-XF Full)**. AI-XF is a strict superset of [OKF 0.3](https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md), so the spec is also a valid OKF concept: a UTF-8 markdown file with a YAML frontmatter block (opened and closed by `---`), followed by the body. The spec folder is the AI-XF bundle; when it declares a later AI-XF version or has an `AGENTS.md` with its own conventions, follow them. When it targets an earlier version (`ai-xf` older than `"0.6.2"` in `manifest.ai-xf.yaml`, or `okf_version` older than `"0.3"` or missing in the root `index.md`), propose bringing it up to AI-XF 0.6.2, and do it only on the user's go-ahead, in the same pull request: first rewrite each path in the bundle's links, `sources` and `media` that resolves only from the bundle root as a `/`-prefixed path (OKF 0.3 drops the bundle-root fallback), then set `okf_version: "0.3"` and the bundle metadata in the root `index.md`, then `ai-xf: "0.6.2"` in the manifest, with a `log.md` entry for this bundle-wide change. If the user declines, keep the bundle's version and its rules. See [template.md](template.md), or [template-source.md](template-source.md) for a spec with a source, for the exact layout.

Frontmatter (keys in alphabetical order):

| Key | Required | Value |
| --- | --- | --- |
| `description` | Recommended | One-line summary of the intent. |
| `generated` | Yes (trust field, satisfies Level 2) | `by: <agent>/<version>`, the agent writing the spec and its version (e.g. `claude-code/2.1.314` from `claude --version`), `at: <ISO 8601 datetime>`, always present: without it no verification counts. Move `at` on every change in meaning, never for a format, whitespace or link-repair edit. |
| `id` | Yes (Level 1) | Lowercase, words separated by `-`, no `/`, unique in the bundle; same as the filename stem (`<type>-<slug>`, or `<requirements-id>-spec` for a spec written from a source document), unless the bundle has its own `id` rule. Never change it once assigned, even if the file is renamed or moved. |
| `links` | When related documents exist | Typed edges `{rel, to, note}`; `to` is the target's `id`. Typical `rel`: `depends-on`, `references`, `relates-to` (e.g. a side issue split into its own spec), `specifies`, `supersedes`. A spec written from a source document always has a `specifies` link to it, mirrored under the title (see [template-source.md](template-source.md)): the spec says how that document's requirements are built. |
| `sources` | When there are sources | List of `{id, resource, title}`; `resource` is required (absolute URL, `/`-prefixed bundle path, or relative path). Use for functional requirements, issues, similar features in other apps, screenshots, logs. |
| `status` | Yes | `draft` until its pull request is merged (see [Publishing](#publishing)); `stable` after; `deprecated` for a tombstone. |
| `superseded_by` | Only on a tombstone with a successor | The successor's path (`/`-prefixed from the bundle root), naming the same spec as its `superseded-by` or `merged-into` link: OKF readers follow this field. |
| `tags` | Yes | The subject type first (`feature`, `bug-fix` or `refactoring`, as on the line under the title), then short strings: area, module, product. |
| `title` | Recommended | The spec title, identical to the H1. |
| `type` | **Required** (Level 0) | Always `Technical specs`. The line under the title shows it with the subject type: `**Technical specs** · **Feature**`, `**Bug fix**` or `**Refactoring**`. |
| `verified` | Added on merge, never by you | One entry per reviewer who approved the pull request, or for the person who merged it when nobody did: `- at: <ISO 8601 datetime>`, `by: human:<GitHub login>`. Only entries at or after `generated.at` count; earlier ones stay as history. |

Rules to respect:

- The frontmatter is YAML 1.2: never write a key twice, and quote values that would read as numbers or booleans. A key of your own, when none of the above fits, is named `x-<producer>-<name>`.
- All timestamps include an explicit UTC offset (e.g. `2026-10-29T14:05:00+01:00`); get them from `date -Iseconds`.
- Actors: `<producer>/<version>` for tools, `human:<id>` for people. Only the pull request's approval or merge is attested with `human:`, never the author's go-ahead to publish.
- Every footnote in the body (`[^id]`) matches a `sources[].id`, and every source cited in the body has an `id`.
- Every `links` entry targets a spec that exists in the bundle, and is mirrored by at least one plain markdown link to the same spec in the body (usually in Context); `[[wikilinks]]` are not links. Body links to other specs use `/`-prefixed paths from the bundle root; other links use absolute URLs or relative paths. A path not starting with `/` resolves from the folder of the file it is in, never from the bundle root, and a space or other reserved character in it is percent-encoded (`my%20file.md`).
- The file must never be named `index.md` or `log.md` (reserved).
- Tombstones: never delete a spec. A replaced or retired spec gets `status: deprecated`, a `superseded-by` or `merged-into` link to its successor if any (mirrored in the body) together with `superseded_by`, and a `Deprecation` or `Merge` entry in `log.md`.

Bundle files at the spec folder root:

- `manifest.ai-xf.yaml` (required for Level 1): `ai-xf: "0.6.2"`, `name: <bundle-name>`, `conformance: 2`. If it is missing, propose creating it and confirm the name with the user. Keep its other keys; a `description` there repeats the root `index.md`'s.
- `index.md`: headed sections of list entries linking to each spec with its description. The root `index.md` carries the bundle metadata as frontmatter and nothing else: `okf_version: "0.3"` (it also says how paths resolve), `title`, `description` (the one sentence an agent reads to choose this bundle), and `license` when the bundle has one; keep any existing values. An `index.md` in a sub-folder has no frontmatter.
- `log.md`: no frontmatter; `## YYYY-MM-DD` headings, newest first; prose entries starting with one of the bold leading words `Initialization`, `Creation`, `Update`, `Merge`, `Split`, `Deprecation`, `Contradiction`, `Resolution`, `Gap`. Read existing entries and add to them; never regenerate the log. Log lifecycle events only, so the log stays short:
  - add an entry for a spec's creation (with its status), its approval on merge (`draft` → `stable`, written by okf-approve, not by you), a split, a merge, a deprecation, a contradiction or resolution between stable specs, a gap, or a bundle-wide change (e.g. a folder reorganization);
  - never log edits to a `draft` spec: git history covers them;
  - use `Update` only for a change to a `stable` spec;
  - write one entry per spec per event, combining the changes made in the same session;
  - if the log still grows too long, split it by folder (each folder gets its own `log.md`, the root one keeps the bundle-wide events) rather than archiving it: an archive `.md` file isn't a reserved file, so it would be read as a concept, or warned about when it has no `type`.
- If `index.md` or `log.md` don't exist, ask the user whether to create them.

Validation: if the user has the AI-XF validator (`tools/ai-xf-validate.py` from the AI-XF repo, Python 3.9+), ask for its path, check with `python3 <path>/ai-xf-validate.py --version` that it checks AI-XF 0.6.2 or later (an older one doesn't know the OKF 0.3 path rules: tell the user and don't trust its link findings), and run `python3 <path>/ai-xf-validate.py <bundle-dir> --level 2`; exit code 0 means pass. Don't download and run it without the user's go-ahead.

## Process

### 1. Frame the subject

1. Settle the [kind and source](#kind-and-source). With a source, the steps below that ask the user about the subject (7 to 9) are answered by the source: confirm the title and the side issues only.
2. Read the user's prompt and any linked material (issues, screenshots, files).
3. If the context refers to formal functional requirements (a requirements document, FR IDs, acceptance criteria, user stories), read them and use them as inputs: they are the starting point for the spec, and the spec must stay consistent with them. Reference requirement IDs where relevant, and raise any gap or contradiction with the user rather than resolving it silently.
4. If working in a codebase, settle the [codebase scope](#codebase-scope).
5. Settle the [spec location](#spec-location), and read the existing specs there (their `index.md` first when there is one) to spot related specs.
6. If working in a codebase, explore the relevant code within the scope to ground your questions (what exists today, where the pain is). Treat findings as hypotheses to confirm, not facts.
7. List every distinct subject you see in the input. For each, note its likely type.
8. Propose to the user:
   - a title for the spec;
   - the main subject and its type, and a one-sentence draft of the intent;
   - the side issues you identified, asking for each: separate spec or later discussion.
9. Do not continue until the user confirms the subject and type. The title is a working title: propose a better one whenever the discussion sharpens the subject, and confirm the final title before writing the file.

### 2. Interview

Work through the sections in order (see [template.md](template.md), or [template-source.md](template-source.md) with a source), filling the gaps with questions. With a source, follow [Spec with a source](#spec-with-a-source): only technical questions, and the items below that the source already answers (personas, user stories, rollout stages, the type-specific questions) are skipped.

- Ask one question at a time by preference, and never more than 3 at a time; this applies to every step, including framing and review. Use your structured question tool (e.g. `AskUserQuestion` in Claude Code) when the answer is a choice between concrete options; use plain questions for open-ended context.
- Offer your proposed answer where you have one, so the user can just confirm or correct it.
- Probe for what's missing: edge cases, error states, permissions, empty states, data volumes, platforms, backwards compatibility, migration, performance, accessibility, security.
- Hunt down vague words ("fast", "simple", "better", "some users", "etc.") and replace them with concrete, verifiable statements.
- When an answer reveals a new subject, treat it as a side issue (see Rules) — don't widen the spec.
- Edge cases: propose the edge cases you can think of one at a time (or in small groups) with a suggested expected behaviour, and ask the user to confirm, correct or add to them.
- User stories: derive them from the personas and the intent (and from formal requirements, when available), propose them for validation, and agree on acceptance criteria in Given / When / Then form that a test can check.
- Rollout: ask whether the change ships in one go or in phases. For phases, agree on their order, what each delivers, who gets it, and its exit criteria. Phases split the delivery of this one subject; they never smuggle in another feature, bug fix or refactoring.
- Prerequisites: for each phase, ask what must be in place before work on it starts (other specs, infrastructure, access, data, decisions). Record "None" only once the user confirms nothing is needed. A prerequisite that is another spec in the bundle also gets a `depends-on` link.
- Blast radius (existing systems): explore the code to find the components likely to be impacted (callers, dependants, shared contracts, data, config, tests; use a code index's impact analysis, such as CodeGraph's blast-radius summary, when you have one and the repo is indexed), across every repository in the codebase scope. Present them to the user as hypotheses, together with the kind of impact, and ask what you missed — the user often knows about consumers outside the scope.
- Deliverables: from the subject and the blast radius, propose what the work produces (releases and their version bump, new packages or services, migrations, configuration, feature flags, documentation), and which phase or stage ships each; the user confirms.
- [Technical choices](#technical-choices): propose the choices found in the code, the requirements and, with a source, its technical notes, each as made (with its basis) or open; the user confirms each one, and whether it is made or open. Never settle an open choice in the interview: it goes to an ADR.
- Keep a running list of open questions. The interview is done when every section can be written without an assumption.

Type-specific questions to cover:

- **Feature:** who asked for it and why now; the pain point it resolves; how users cope today; similar features in other apps (links); what "done" looks like for the user.
- **Bug fix:** the fix approach is a technical choice, the root cause is not; exact steps to reproduce; expected vs actual behaviour; environment (version, browser/OS, config, data); frequency and severity; when it started (regression? which change?); logs, errors, screenshots; known workarounds.
- **Refactoring:** the target structure is a technical choice; the code-quality pain (duplication, coupling, testability, performance, readability); which modules are in scope; what must stay strictly identical (public API, behaviour, outputs, performance budget); how equivalence will be proven.

### 3. Draft

1. Write the spec following [template.md](template.md), or [template-source.md](template-source.md) with a source, exactly: same frontmatter, same sections, same order. Set `status: draft`.
2. Without a source, prefer diagrams to prose in the workflow / user journey section (Mermaid: `flowchart`, `sequenceDiagram`, `stateDiagram-v2`), with short text only where the diagram needs explaining.
3. Every statement must be specific and testable. If a statement can't be verified by a test or a reviewer, rewrite it or ask.
4. If the user explicitly chooses to defer a question, mark it inline as `> **Open question:** …` — never fill it with a guess.

### 4. Review with the user

1. Before writing the file, confirm its filename with the user, in the agreed [spec location](#spec-location).
2. Write the file, then walk the user through it section by section and ask for corrections.
3. Iterate until the user says the draft is ready for review. The spec stays `status: draft`: approving its content is the reviewers' job, in the pull request.
4. Update the bundle's `index.md` and `log.md` if they exist (or were created at the user's request), and run the validator if available.
5. [Publish](#publishing) the draft as a pull request.
6. In your final reply, give the pull request's URL, and list:
   - any open questions left in the spec;
   - the open technical choices, each to be settled in an ADR, with the next step: the adr skill (e.g. `/sdlc:adr <path to the spec>` in Claude Code);
   - the side issues and what the user decided for each (separate spec / later discussion), so nothing is lost;
   - the next step: a critical review against the source with `/sdlc:specs review <path to the spec>`, then its gaps resolved with `/sdlc:specs resolve`.

## Publishing

A spec is published as a draft in a pull request, and it is approved by the pull request's review and merge, not in this conversation. The user only gives the go-ahead to publish: never call that go-ahead an approval, and never record it in `verified`.

Approval is recorded by the [okf-approve](https://github.com/dzangolab/okf-actions/tree/main/approve) GitHub Action, in the repository that contains the spec folder. On merge, following the rules configured for the repository, it sets the documents the pull request changed to `status: stable` and records in `verified` who vouched for them (the approving reviewers, the author, the person who merged, or the folder's owners), with an entry in `log.md`. GitHub never lets the author of a pull request approve it; whether the author's own merge counts is the repository's choice, in its okf-approve rules.

1. **Prepare.** In the repository that holds the spec location:
   - work on a new branch from the default branch, named after the spec (e.g. `docs/<spec-id>`), unless the user names another one; never commit to the default branch;
   - stage only the spec and the bundle files it changed (`index.md`, `log.md`, `manifest.ai-xf.yaml`), never the user's other changes;
   - follow the repository's conventions for branch names, commit messages (e.g. Conventional Commits, `docs(specs): add <spec-id>`) and pull request templates;
   - check that the repository runs the okf-approve action (a workflow in `.github/workflows/` that uses `dzangolab/okf-actions/approve`, or its earlier name `dzangolab/okf-approve`). If it doesn't, tell the user that the spec will stay `draft` after the merge, and point them to [its setup](https://github.com/dzangolab/okf-actions/tree/main/approve#usage); don't add it yourself unless they ask.
2. **Ask for the go-ahead once,** showing the branch, the files, the commit message and the pull request's title and reviewers (from `CODEOWNERS` when there is one, otherwise ask). The go-ahead covers the commit, the push and the pull request.
3. **Publish:** commit, push the branch, and open the pull request (e.g. `gh pr create`). Its description gives the spec's intent, a link to the file, the open questions and the side issues. Don't merge it.
4. **Changes requested in review** are made on the same branch: the spec stays `draft`, and edits to a draft aren't logged.
5. **Stop at the pull request.** Never approve, merge, or set `stable` and `verified` yourself: the review, the merge and okf-approve do.

To change a `stable` spec, set it back to `status: draft` in the pull request that changes it, keeping its `verified` entries: okf-approve marks it `stable` again on merge and adds the new verifications.

Without a git repository or a remote to push to, write the files and ask the user how the spec will be reviewed; leave it `draft` until then.

## Quality checklist

Before presenting the draft, check that:

- [ ] Exactly one subject and one type.
- [ ] Deliverables: one row per deliverable, each with its kind, where it lives, its version bump (breaking changes flagged) and the phase or stage that ships it; every phase or stage ships at least one.
- [ ] Technical choices: every made choice has one basis (requirement, existing architecture, easy decision, ADR) and its reference; every easy decision fits in one line; every open choice has why it matters, the options known, what it blocks, and its ADR or "To write"; no open choice is decided anywhere in the spec.
- [ ] With a source: nothing the source says is restated, only linked; every source item has its row in Requirements, technically, and every rollout stage its sub-section in Delivery per stage; Coverage is all checked; no product question is answered in the spec; each technical note of the source is a made or open technical choice; the sections below that the source covers (personas, user stories, workflow) don't apply.
- [ ] The intent fits in one to three sentences and a newcomer understands it.
- [ ] Every persona has at least one concrete gain or loss; negative impacts are stated, not hidden.
- [ ] Constraints are hard, verifiable requirements; boundaries list what is explicitly out of scope.
- [ ] For a bug fix: reproduction steps, expected and actual behaviour are present.
- [ ] For a refactoring: constraints include "no new feature" and "no behaviour change" (unless the user explicitly says otherwise), and how equivalence is checked.
- [ ] Every edge case has a verifiable expected behaviour.
- [ ] Every user story names a persona from section 3 and has Given / When / Then acceptance criteria.
- [ ] Rollout: one sub-section per phase when there are several, each with verifiable exit criteria.
- [ ] Prerequisites: one sub-section per Rollout phase when there are several; "None" where nothing is required, confirmed by the user.
- [ ] The workflow / user journey has at least one diagram.
- [ ] Blast radius: for an existing system, every impacted component is named as in the code, with its kind of impact, and validated by the user; for a new system, it says "Not applicable: new system."
- [ ] The spec is in the spec location the user confirmed.
- [ ] The spec is `status: draft`, with no new `verified` entry: only the merge of its pull request makes it `stable`.
- [ ] The codebase scope is confirmed by the user and recorded in Blast radius, with the branch and commit analysed per repository, and anything in scope that wasn't analysed.
- [ ] No unjustified coupling between components: every dependency the spec introduces or relies on has a reason the user validated.
- [ ] No implementation plan, task list or code.
- [ ] Nothing in the spec is an unvalidated assumption.
- [ ] AI-XF Level 2: frontmatter is parseable YAML, with no key written twice, with `type: Technical specs` and a unique, well-formed `id`; the line under the title gives the document type and the subject type, the latter also the first tag; a spec written from a requirements document has a `specifies` link to it, mirrored under the title; `generated` is present; every `links` entry has `rel` and a resolvable `to`, mirrored by a body link; timestamps have a UTC offset; footnotes match `sources[].id`; the filename isn't `index.md` or `log.md`; the bundle has `manifest.ai-xf.yaml`, and its root `index.md`, if any, declares `okf_version: "0.3"`.
