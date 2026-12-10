# Audit templates

One template per page of the audit folder. Section guidance is in the HTML comments; remove the comments in the final pages.

The frontmatter below is for a knowledge base without a frontmatter convention of its own: each page is then an [AI-XF 0.5](https://github.com/DavidROliverBA/ai-xf-format/blob/main/SPEC.md) concept, following the [AI-XF format section of the specs skill](../specs/SKILL.md#ai-xf-format), with:

- `type: Audit` on every page;
- `id: audit-<YYYY-MM-DD-HHmm>` for the index page, and `audit-<YYYY-MM-DD-HHmm>-<page>` for the others (e.g. `audit-2026-12-10-1130-findings-security`);
- a `part-of` link from every other page to the index page, mirrored by the body link back to it.

When the knowledge base has its own conventions (frontmatter, file names, link style, index file name), follow them instead, and keep the sections.

## README.md: the audit's index page

````markdown
---
description: Independent audit of <project> at <commit>, <YYYY-MM-DD>
generated:
  at: <ISO 8601 datetime with UTC offset>
  by: <agent>/<version>
id: audit-<YYYY-MM-DD-HHmm>
status: draft
tags:
  - audit
title: Audit of <YYYY-MM-DD HH:mm>
type: Audit
---

# Audit of <YYYY-MM-DD HH:mm>

**Audit** · <repository>, branch `<branch>`, commit `<short hash>`<, scope `<app or path>`>

## Verdict

<!--
Two to four sentences, in plain language, for a non-technical reader: is the codebase fit for what the product does
today, and what is the main thing standing in the way?
-->

## Top risks

<!--
The five most important risks, most important first, each in one line with its finding linked.
-->

1. <risk, in plain words> ([SEC-1](findings/security.md#sec-1-<slug>))

## Scorecard

| Area | Rating | Why |
| --- | --- | --- |
| Security | Good / Fair / Poor | <one line> |
| AI and LLM integration | <rating, or "Not applicable"> | <one line> |
| Architecture and fitness for purpose | | |
| Code quality and maintainability | | |
| Testing | | |
| Performance and scalability | | |
| Data layer | | |
| Dependencies | | |
| Error handling, logging and observability | | |
| Infrastructure, deployment and configuration | | |
| Documentation and developer experience | | |

## Pages

- [Project profile](project-profile.md)
- [Architecture](architecture.md)
- [Strengths](strengths.md)
- [Areas to improve](areas-to-improve.md)
- Findings: [Security](findings/security.md), <one link per findings page>
- [Action plan](action-plan.md)
- [Coverage and limitations](coverage-and-limitations.md)
- [Open questions](open-questions.md)
````

## The other pages

Every other page opens the same way, with its own `id`, `title` and `description`:

````markdown
---
description: <what the page holds, in one line>
generated:
  at: <ISO 8601 datetime with UTC offset>
  by: <agent>/<version>
id: audit-<YYYY-MM-DD-HHmm>-<page>
links:
  - note: The audit this page belongs to
    rel: part-of
    to: audit-<YYYY-MM-DD-HHmm>
status: draft
tags:
  - audit
title: <Page title>
type: Audit
---

# <Page title>

Part of the [audit of <YYYY-MM-DD HH:mm>](README.md).
````

### project-profile.md

````markdown
| Item | Value | Confidence |
| --- | --- | --- |
| What the app does, and for whom | | High / Medium / Low |
| Shape | Monorepo / single app | |
| Data stores, queues, caches, file storage | | |
| External services and APIs | | |
| Build, deploy and hosting | | |
| Security baselines | <e.g. OWASP Top 10, OWASP API Security Top 10, OWASP MASVS> | |

## Components

| Component | Path | Languages and frameworks (versions) | Files | Lines |
| --- | --- | --- | --- | --- |

## History

<!-- Age, recent activity, contributors, hot spots (the files that change most often). -->

## Knowledge base

<!-- Where it is, the audits folder, the conventions this audit follows. -->
````

### architecture.md

````markdown
<!-- A short description, then the diagram: main components, data stores, external services, trust boundaries. -->

```mermaid
flowchart LR
  user([User]) --> web[Web app]
  web --> api[API]
  api --> db[(Database)]
```

<!-- At most three bullets: what the diagram can't show (trust boundaries, tenant isolation, the riskiest paths). -->
````

### strengths.md

````markdown
- **<Strength>:** <what the project gets right, and why it matters>. `<path>:<lines>`
````

### areas-to-improve.md

````markdown
## 1. <Area>

- **What's wrong:** <overall, in two or three sentences>
- **Why it matters here:** <for this product, its users and its stage>
- **Findings:** [SEC-1](findings/security.md#sec-1-<slug>), [SEC-4](findings/security.md#sec-4-<slug>)
- **What good looks like:** <the target state, concretely, for this codebase>
````

### findings/\<area\>.md

````markdown
| ID | Title | Severity | Effort |
| --- | --- | --- | --- |
| [SEC-1](#sec-1-<slug>) | <title> | Critical | S |

## SEC-1: <title>

**Critical** · Effort **S** · **Confirmed** <or **Suspected**: what would confirm it>

**Where:** `<path>:<start>-<end>`

```<language>
<the minimal snippet or config that proves it, with any secret redacted as <REDACTED>>
```

**Why it matters:** <the concrete consequence for this product>

**Recommendation:** <what to change, in this codebase>
````

### action-plan.md

````markdown
## Now: Critical and High

- [ ] [SEC-1](findings/security.md#sec-1-<slug>): <title> · Effort S · **Quick win**

## Next: Medium

## Later: Low
````

### coverage-and-limitations.md

````markdown
## Reviewed in depth

## Sampled

## Skipped

<!-- Each with the reason. -->

## Tools run

| Command | Result |
| --- | --- |

## Tools not run

<!-- Each with the reason: not configured, needs a live service, needs an install the user declined. -->

## Assumptions
````

### open-questions.md

````markdown
1. <question for the team> — would change [SEC-2](findings/security.md#sec-2-<slug>): <how>
````
