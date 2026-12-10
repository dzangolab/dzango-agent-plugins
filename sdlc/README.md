---
description: Agent skills for the software development life cycle (functional requirements, bug reports, technical specs, ADRs, designs, test plans, implementation plans, codebase audits), for Claude Code and other agents.
generated:
  at: 2026-11-01T12:24:42Z
  by: claude-code/2.1.316
id: sdlc-plugin
links:
  - note: A plugin served from the dzango-agent-plugins marketplace
    rel: part-of
    to: ../README.md
sources:
  - id: adr
    resource: sdlc/skills/adr/SKILL.md
    title: adr skill
  - id: agent-skills
    resource: https://agentskills.io
    title: Agent Skills specification
  - id: audit
    resource: sdlc/skills/audit/SKILL.md
    title: audit skill
  - id: bug
    resource: sdlc/skills/bug/SKILL.md
    title: bug skill
  - id: design
    resource: sdlc/skills/design/SKILL.md
    title: design skill
  - id: feature
    resource: sdlc/skills/feature/SKILL.md
    title: feature skill
  - id: plan
    resource: sdlc/skills/plan/SKILL.md
    title: plan skill
  - id: plugin
    resource: sdlc/.claude-plugin/plugin.json
    title: sdlc plugin manifest
  - id: skills-cli
    resource: https://github.com/vercel-labs/skills
    title: skills CLI
  - id: specs
    resource: sdlc/skills/specs/SKILL.md
    title: specs skill
  - id: tests
    resource: sdlc/skills/tests/SKILL.md
    title: tests skill
status: stable
tags:
  - agent-skills
  - claude-code
  - plugin
  - sdlc
title: sdlc plugin
type: Plugin
---

# sdlc plugin

Part of the [dzango-agent-plugins](../README.md) marketplace.

Agent skills for the software development life cycle (functional requirements, bug reports, technical specs, ADRs, designs, test plans, implementation plans, codebase audits), for Claude Code and other agents.[^plugin]

## Skills

Listed in the order they're used:

- `feature`: interviews the user to turn a vague feature request into a single feature document: the product requirements for exactly one feature.[^feature]
  - The document is AI-XF 0.5 markdown, a superset of OKF 0.2, of type `Functional requirements`, shown under its title: intent, context, personas, outcomes, boundaries, rollout stages, deliverables, acceptance criteria (grouped by stage), the user's screenshots, mockups and prototypes, and the open questions no single section can answer.
  - The document is drafted as the interview goes: it is created once the feature is framed and updated after each confirmed answer, so the user can follow it in a markdown preview.
  - It is written as by a non-technical product manager, with no technical assumption, and it adds nothing the user didn't confirm.
  - It is checked against the similar or related features the app already has, to avoid unintended redundancy and to match their patterns, and it asks for examples of similar features in other apps, with their screenshots, screen captures and links.
  - A feature can be split into sub-features, each delivering a stage of its rollout and linked to it as `part-of`: the feature is done when all its sub-features are done. Anything outside the feature is offered a separate feature document. Bug fixes get their own document, a bug report, written with `bug`; refactorings are left to `specs`.
- `bug`: interviews the user to turn a vague bug report into a single bug report document: what goes wrong for exactly one bug, from the point of view of the people who use the product.[^bug]
  - The document is AI-XF 0.5 markdown, a superset of OKF 0.2, of type `Bug report`, shown under its title: intent, context, personas affected, steps to reproduce, expected and actual behaviour, where it happens, frequency and impact, screenshots and recordings, and open questions.
  - Like `feature`, it is drafted live, written as by a non-technical product manager, and names no suspected cause: finding the cause is the spec's job.
- `specs`: writes a single technical spec for exactly one feature, bug fix or refactoring.[^specs]
  - Run without details, it first asks the kind (feature, bug report, refactoring request) and the source document, if any.
  - With a source (functional requirements from `feature` or a 12deg productkb feature, a bug report, a refactoring request), the spec links it and adds only the technical side: the technical behaviour for each acceptance criterion, constraints, interfaces and data, technical edge cases, permissions and other qualities, delivery per stage, the technical choices, and a coverage check. It never restates the source.
  - Without a source, it interviews the user to turn a messy request into a self-contained spec.
  - `/sdlc:specs review` critically reviews a spec against its source (or, without one, against its own requirements) and writes each gap into the spec as a numbered note; `/sdlc:specs resolve` goes through those gaps with the user, one by one, fixing the spec, sending product questions back to the source, or turning a choice into an open one for an ADR.
  - Every spec opens with what the work delivers (releases and their version bump, new packages or services, migrations, configuration, feature flags, documentation), and clarifies the technical choices: those already made, each with its basis (a requirement, the existing architecture, an easy decision, an accepted ADR), and those still open, each of which requires an ADR, written with `adr`.
  - The spec is AI-XF 0.5 markdown, a superset of OKF 0.2, of type `Technical specs`. The line under its title shows the document type and the subject type: `**Technical specs** · **Feature**`, `**Bug fix**` or `**Refactoring**`. The design, the test plan and the implementation plan show theirs the same way.
  - The skill first settles the codebase scope (a single repo, an app in a monorepo, or several repos) and the folder the specs live in.
  - A spec written from a requirements document is named after it, as `<feature-id>-spec.md`, so that the two files never share a name, and links to it as `specifies`, in its frontmatter and its body.
- `adr`: turns a given spec into the ADRs (architecture decision records) for its open technical choices, one per choice.[^adr]
  - Each ADR has at least two workable options with their trade-offs, a recommendation, and the user's decision.
  - It follows the project's ADR convention when there is one, and the design and plan build on its decisions.
- `design`: proposes a design for a given spec, as an architecture document made mainly of C4 diagrams in Mermaid.[^design]
  - It identifies all the sub-systems involved, in a System context and a Container diagram, with Component and Deployment diagrams where needed.
  - Each user story gets a dynamic diagram of the workflow between the sub-systems.
  - Words only clarify the diagrams.
  - A spec that's ambiguous, confused or otherwise unusable is offered a pass through `specs`, whose output is taken as good enough to proceed.
- `tests`: turns a given spec (a single markdown file, e.g. from `specs`) into a test plan, without code.[^tests]
  - The tests are grouped by level, from Gherkin acceptance tests down to unit tests.
  - Each test is traced to a spec item.
  - The plan covers the same codebase scope as the spec.
- `plan`: turns a given spec into an implementation plan of phases and steps, without code.[^plan]
  - The spec's hard technical problems come first: feasibility is settled before anything is built on it.
  - It builds on the spec's ADRs; each new strong technical choice gets at least two proposed solutions and, where appropriate, an ADR of its own.
  - The plan evaluates how independently the sub-systems can be worked on, so that several developers can proceed at the same time, and it avoids unnecessary coupling, especially cycles.
  - The spec's phases are honoured, and the plan can add its own phases and sub-phases, each with a significant outcome.
  - Each step produces a testable deliverable, depends only on previous steps, and ideally touches no more than one or two sub-systems.
  - When a test plan exists for the spec, the constraint is that its tests pass: each test is assigned to a step, and they all pass after the last one.
  - A spec that isn't suitable is sent back to `specs`, on the user's go-ahead.

Apart from the life cycle above, `audit` takes stock of a whole codebase:[^audit]

- `audit`: runs an independent, read-only audit of a codebase, or of an app in a monorepo, and records it in the project's knowledge base as a new folder of pages named after the date and time of the audit.[^audit]
  - It covers security (with the OWASP baselines that fit the stack), AI and LLM integration, architecture and fitness for purpose, code quality, testing, performance, the data layer, dependencies, observability, infrastructure and documentation.
  - Every finding has an ID, a severity, an effort, and evidence: a file and line range with the snippet that proves it; anything not fully verified is marked `Suspected`. Secrets are reported by location and type, never by value.
  - The pages follow the knowledge base's own conventions: a verdict and scorecard, the project profile, an architecture diagram, strengths, the areas to improve, one findings page per area, an action plan, coverage and limitations, and open questions.
  - It ignores earlier audits, and changes no existing file apart from the knowledge base's index or navigation; where the knowledge base disagrees with the code, the code wins and the mismatch is a finding.

All eight skills publish their document as a draft in a pull request, and stop there. The pull request's review and merge approve it: on merge, the [okf-approve](https://github.com/dzangolab/okf-actions/tree/main/approve) GitHub Action, run by the repository that contains the documents, marks them `stable` and records who vouched for them, following the repository's rules.[^specs]

## Usage

`feature` activates when you ask your agent to write a feature document, a PRD or the product requirements for a feature.[^feature] In Claude Code, invoke it directly with `/sdlc:feature <your request>`.

`bug` activates when you ask your agent to write a bug report.[^bug] In Claude Code, invoke it directly with `/sdlc:bug <your report>`.

Once the skills are installed, `specs` activates whenever you ask your agent to write, draft, refine or review a spec for a change.[^specs] In Claude Code, invoke it directly with `/sdlc:specs <your request>`, `/sdlc:specs review <path to the spec>` or `/sdlc:specs resolve <path to the spec>`.

`adr` activates when you ask for ADRs or the architecture decisions of a spec.[^adr] In Claude Code, invoke it directly with `/sdlc:adr <path to the spec>`.

`design` activates when you ask for a design or an architecture for a spec.[^design] In Claude Code, invoke it directly with `/sdlc:design <path to the spec>`.

`tests` activates when you ask for a test plan for a spec.[^tests] In Claude Code, invoke it directly with `/sdlc:tests <path to the spec>`.

`plan` activates when you ask for an implementation plan for a spec.[^plan] In Claude Code, invoke it directly with `/sdlc:plan <path to the spec>`.

`audit` activates when you ask your agent to audit or health-check a codebase.[^audit] In Claude Code, invoke it directly with `/sdlc:audit`, or `/sdlc:audit <app or path>` for one app in a monorepo.

## Install in Claude Code

This plugin is served from the [dzango-agent-plugins](../README.md) marketplace:

```
/plugin marketplace add dzangolab/dzango-agent-plugins
/plugin install sdlc@dzango
```

For quick local iteration without installing, launch Claude Code with the plugin loaded directly:

```
claude --plugin-dir /path/to/plugins/sdlc
```

## Install in other agents

The skills are plain [Agent Skills](https://agentskills.io) (a folder with a `SKILL.md`), so other agents that read that format, such as Codex, Gemini CLI, GitHub Copilot or Cursor, can use them too.[^agent-skills] Install them with the [`skills` CLI](https://github.com/vercel-labs/skills), which copies them to each agent's skills folder:[^skills-cli]

```
npx skills add dzangolab/dzango-agent-plugins --skill adr
npx skills add dzangolab/dzango-agent-plugins --skill audit
npx skills add dzangolab/dzango-agent-plugins --skill bug
npx skills add dzangolab/dzango-agent-plugins --skill design
npx skills add dzangolab/dzango-agent-plugins --skill feature
npx skills add dzangolab/dzango-agent-plugins --skill plan
npx skills add dzangolab/dzango-agent-plugins --skill specs
npx skills add dzangolab/dzango-agent-plugins --skill tests
```

[^adr]: adr skill, `sdlc/skills/adr/SKILL.md`
[^agent-skills]: Agent Skills specification, https://agentskills.io
[^audit]: audit skill, `sdlc/skills/audit/SKILL.md`
[^bug]: bug skill, `sdlc/skills/bug/SKILL.md`
[^design]: design skill, `sdlc/skills/design/SKILL.md`
[^feature]: feature skill, `sdlc/skills/feature/SKILL.md`
[^plan]: plan skill, `sdlc/skills/plan/SKILL.md`
[^plugin]: sdlc plugin manifest, `sdlc/.claude-plugin/plugin.json`
[^skills-cli]: skills CLI, https://github.com/vercel-labs/skills
[^specs]: specs skill, `sdlc/skills/specs/SKILL.md`
[^tests]: tests skill, `sdlc/skills/tests/SKILL.md`
