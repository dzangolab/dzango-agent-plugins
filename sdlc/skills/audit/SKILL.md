---
name: audit
description: Run an independent, read-only audit of a codebase - security (OWASP baselines for the detected stack), AI/LLM integration, architecture and fitness for purpose, code quality, testing, performance, data layer, dependencies, observability, infrastructure and documentation - and record it in the project's knowledge base as a new, timestamped folder of pages that follow the knowledge base's own conventions - a verdict and scorecard, a project profile, an architecture diagram, strengths, the areas to improve, one findings page per area with evidence for every finding, an action plan, coverage and limitations, and open questions. Ignores earlier audits, changes no existing file apart from the knowledge base's index, and redacts any secret it finds. Use when the user asks to audit, assess, review or health-check a codebase, a repository or an app in a monorepo, or invokes the audit skill directly (e.g. /sdlc:audit in Claude Code). Not for reviewing a single change or pull request.
---

# Audit

Produce one audit of a codebase, as a new folder of pages in the project's knowledge base, that the team can act on. You are a senior software engineer and system architect auditing code you didn't write and have no stake in defending: judge its security, quality, maintainability and fitness for purpose, and identify the areas that need to be improved.

A good audit:

- **Proves every finding.** Each one points to a file and line range and shows the minimal snippet or config that proves it. See [Findings](#findings).
- **Is about this codebase.** No generic advice ("consider adding more tests", "follow best practices"); an area with no meaningful findings says so in one line. A short, accurate audit beats a long, padded one.
- **Is pragmatic.** The code is judged against the conventions of its own stack. A deviation from a common pattern is a finding only when it causes a concrete problem: a bug, a risk, real maintenance pain. Architecture that the team's size and the product's stage don't justify is never recommended.
- **Bridges the verdict and the work.** A non-technical reader gets the verdict and the top risks; the team gets the areas to improve, the findings behind each, and an action plan.

## Usage

```
/sdlc:audit [<scope>]   # audit the codebase in the working directory, or the given app, package or path
```

Without a scope, the audit covers the repository in the working directory. With one (e.g. `apps/api` in a monorepo), it covers that app or package, the workspace packages it depends on and the shared root configuration, as in the [codebase scope section of the specs skill](../specs/SKILL.md#codebase-scope).

## Rules

- **Read-only, except for the audit folder.** Don't modify, delete, format, move or commit any existing file. Write only the new audit folder, and a link to it in the knowledge base's index or navigation (see [Knowledge base update](#knowledge-base-update)).
- **Fresh perspective.** Ignore earlier audits: don't open, read, compare against or reuse anything in previous audit folders, or audit reports anywhere else in the repository. Base every finding on the code as it is now.
- **Safe commands only.** Read files, search the code, inspect git history, and run the checks the project already has configured (linters, type checkers, the test suite) when they don't touch live systems. A check that needs a local service (a database in Docker, say) is run only with the user's go-ahead. Ask before installing any package or tool. Never run database migrations, seed scripts, deploy commands, secret-unpacking scripts, or anything that talks to a production or staging service.
- **Secrets are redacted.** When you find a credential, key or token, report where it is and what type it is, and redact the value everywhere: in the pages and in your messages. Never use it. For a real `.env` file, note only which keys exist, never their values.
- **The code wins.** The knowledge base, README and docs are claims to check against the code, not facts. Where they disagree with the code, the code wins, and the mismatch is itself a finding (documentation drift).
- **Never widen the scope silently.** A component outside the agreed scope (another repository, a consumer of a shared package) is raised with the user, who decides whether to add it.
- **Don't change a working copy.** No pull, checkout, stash or clone without the user's go-ahead. Record the branch and commit audited, and any uncommitted changes.

## Knowledge base

The audit is recorded in the project's knowledge base: a markdown folder inside the repository (e.g. `knowledge-base/`, `kb/`, `wiki/`, `docs/`, or a folder a README or the agent instructions point to).

1. **Find it.** If you can't, stop and ask the user where it is; never create a new knowledge base.
2. **Learn its conventions:** folder layout, where the pages live, file naming, frontmatter, link style, and how its index or navigation is built (an `index.md`, a `log.md`, a sidebar config, a README table of contents). The audit pages follow the same conventions.
3. **Find the audits folder** (e.g. `wiki/audits/`). When there is none, propose one in the pages' section, following the knowledge base's layout.
4. **Read its non-audit pages** for context about the product, architecture and decisions, as claims to check. Skip every earlier audit.
5. **Confirm** the knowledge base, the audits folder and the conventions you'll follow with the user, with the [project profile](#phase-1-identify-the-project).

When the knowledge base has no frontmatter convention of its own, the pages are AI-XF concepts, as in [template.md](template.md).

## Process

### Phase 1: Identify the project

Before judging anything, work out what the project is. Look at:

- the knowledge base (see [Knowledge base](#knowledge-base));
- the README, other docs, the CHANGELOG, ADRs and architecture notes;
- the dependency manifests and lockfiles in every directory (e.g. `package.json`, `pnpm-lock.yaml`, `pyproject.toml`, `requirements*.txt`, `poetry.lock`, `uv.lock`, `go.mod`, `Cargo.toml`, `pom.xml`, `build.gradle`, `pubspec.yaml`, `Gemfile`, `composer.json`, `*.csproj`);
- container and infrastructure files: `Dockerfile`, `docker-compose*`, Terraform, Pulumi, CDK, Kubernetes or Helm manifests, serverless configs;
- CI/CD: `.github/workflows/`, `.gitlab-ci.yml`, `Jenkinsfile`, `bitbucket-pipelines.yml`;
- configuration and environment templates (`.env.example`, settings modules);
- entry points, route or endpoint definitions, data models, migrations, background jobs, and any UI text or prompts that reveal what the product does;
- git history: the age of the repository, recent activity, the number of contributors, and the hot spots (the files that change most often).

Then write the project profile:

- what the app does and who it's for;
- monorepo or single app, and each component (API, web, mobile, workers, CLIs, infrastructure) with its path;
- languages, frameworks and major libraries, with their versions;
- data stores, queues, caches and file storage;
- external services and APIs (payments, email, auth providers, LLM providers);
- how it's built, deployed and hosted, as far as the repository shows;
- size: rough file and line counts per component;
- the security baselines that apply (see [Security](#2-security));
- the knowledge base, the audit folder to be created, and the conventions to follow.

Mark each inferred item with a confidence level (High, Medium, Low). Present the profile to the user, and confirm it, the scope and the audit folder before going on: this is the one checkpoint before the audit runs. Ask at most 3 questions at a time, using your structured question tool (e.g. `AskUserQuestion` in Claude Code) when the answer is a choice.

### Phase 2: Map the system

Trace how the system works before looking for problems in it:

- the main request paths, from the entry point to the data store and back;
- how authentication and authorization work, end to end;
- the trust boundaries: where untrusted input enters (HTTP requests, uploads, webhooks, queues, third-party APIs, LLM output) and where it ends up;
- how data is kept apart between tenants, organisations or users, when there is more than one;
- where the riskiest code lives: auth, payments, data access, file handling, external integrations.

For a large codebase, use this map to prioritise by risk, and record what you reviewed in depth, what you sampled and what you skipped. Use a code index, such as CodeGraph, when the repository has one (a `.codegraph/` directory).

### Phase 3: Audit

Cover each area below. An area that doesn't apply gets one line saying so.

#### 1. What's done well

Specific things the project gets right, with their locations. Only real strengths.

#### 2. Security

Use the baselines that fit the detected stack: the OWASP Top 10 and the OWASP API Security Top 10 for web apps and APIs, OWASP MASVS for mobile apps, and the OWASP Top 10 for LLM Applications for anything that calls a language model. At least:

- authentication, session and token handling, password storage;
- authorization on every endpoint and object: can one user or tenant read or change another's data (IDOR, missing ownership checks)?
- input validation and injection: SQL and NoSQL, command, template, path traversal, SSRF, unsafe deserialization;
- secrets in code, configuration, git history or logs;
- CORS, CSRF, security headers, cookie flags;
- rate limiting and abuse protection on auth and expensive endpoints;
- file uploads and downloads;
- sensitive data in logs, error messages and API responses;
- known vulnerabilities in dependencies.

#### 3. AI and LLM integration

Only when the project uses one:

- prompt injection: can user input or retrieved documents override the system instructions or trigger tools?
- unsafe use of model output: passed into SQL, a shell, `eval`, HTML, file paths or API calls without validation;
- agent and tool permissions: what the model can do, and whether that is limited to what each feature needs;
- data sent to model providers: personal data, secrets, other tenants' data; retrieval and vector-store queries filtered per user or tenant;
- cost and reliability: token limits, timeouts, retries with backoff, fallbacks, per-user rate or spend limits;
- model versions pinned, prompts in version control, evaluation or regression tests for prompts and chains;
- handling of streaming, partial and malformed model responses.

#### 4. Architecture and fitness for purpose

- Is the structure (layers, modules, boundaries) clear and followed consistently?
- Tight coupling, circular dependencies, business logic in the wrong place (routes, controllers, UI, templates).
- Does the design fit what the product does and the scale it runs at? Is anything under-built for a real need, or over-built for a need it doesn't have?
- Where will the current design hurt first as usage or the team grows?

#### 5. Code quality and maintainability

Readability, naming, duplication, dead code, overly long or complex functions, patterns that differ between modules, type safety, clusters of TODO and FIXME, and how hard it would be for a new developer to make a change safely.

#### 6. Testing

Whether tests exist, what they cover and which critical paths they miss (especially auth, payments and data access), whether they test behaviour or implementation details, whether they run in CI, and whether they pass. Run them when they're configured and safe to run (see [Rules](#rules)).

#### 7. Performance and scalability

A static review: look for likely problems rather than measure them. N+1 queries, missing indexes, unbounded queries or missing pagination, blocking calls in async code, missing timeouts on outbound calls, heavy work in the request path that belongs in a background job, missing caching where it clearly matters, oversized payloads or bundles.

#### 8. Data layer

Schema design, constraints and indexes, migration practice (versioned, reversible, applied by the pipeline rather than by hand), transactions around multi-step writes, deletion and retention, and backups as far as the repository shows.

#### 9. Dependencies

Outdated, abandoned or vulnerable packages; unpinned versions; unused dependencies; licences that conflict with how the product is distributed.

#### 10. Error handling, logging and observability

Consistent error handling, no swallowed exceptions, error responses that don't leak internals, structured logs, request or trace IDs, error tracking, metrics, health checks, alerting.

#### 11. Infrastructure, deployment and configuration

The build and deploy pipeline, separation between environments, configuration and secret management, container hardening (non-root user, minimal and pinned base image), infrastructure as code versus manual setup, the ability to roll back, and inconsistencies in deployment, logging or monitoring between environments.

#### 12. Documentation and developer experience

Can a new developer set up, run, test and deploy the project from the docs alone? Are the key decisions and the architecture written down? Is the knowledge base accurate and current compared with the code?

### Phase 4: Write the audit

Write the pages described in [Output](#output), then update the [knowledge base](#knowledge-base-update), and give the [summary](#summary).

## Findings

Every finding has:

- **An ID** unique across the whole audit, prefixed by its area: `SEC`, `AI`, `ARCH`, `CODE`, `TEST`, `PERF`, `DATA`, `DEP`, `OBS`, `INFRA`, `DOC` (e.g. `SEC-3`).
- **A severity:**
  - **Critical:** exploitable now, or likely to cause data loss, a breach or an outage. Fix immediately.
  - **High:** a serious risk or defect, to fix before the next release or growth push.
  - **Medium:** a real problem that will cost time, money or reliability if left alone. Schedule it.
  - **Low:** a minor issue or improvement.
- **An effort:** **S** (hours), **M** (days) or **L** (a week or more). A finding of effort S with severity Medium or above is a **quick win**.
- **A status:** **Confirmed**, or **Suspected** when you couldn't fully verify it, saying what would confirm it.
- **Its evidence:** the file and line range, and the minimal snippet or config that proves it, with any secret redacted.
- **Why it matters** for this product, and **the recommendation**: what to change, concretely, in this codebase.

## Output

Don't write a single report file: record the audit as a new folder of pages in the audits folder, following the knowledge base's conventions for naming, frontmatter and links. See [template.md](template.md) for each page.

**Folder.** When you start writing, get the local date and time from the system (`date +%Y-%m-%d-%H%M`), and name the folder after it: e.g. `wiki/audits/2026-12-10-1130/`. Never write into, rename or delete an existing audit folder; when a folder with the same name exists, add `-2` to the name.

**Pages.** Link them to each other, so that the folder can be read starting from its index page:

1. `README.md`, or the knowledge base's usual index file name: the audit date, the commit and branch audited, the overall verdict in plain language for a non-technical reader, the top 5 risks, a scorecard rating each area Good, Fair or Poor with a one-line reason, and links to every other page.
2. `project-profile.md`: the [project profile](#phase-1-identify-the-project), as confirmed.
3. `architecture.md`: a short description and a Mermaid diagram of the main components and the data flow.
4. `strengths.md`: what's done well.
5. `areas-to-improve.md`: the areas that most need improvement, ranked by importance. For each: what's wrong overall, why it matters for this product, which findings belong to it (linked), and what "good" would look like. This page bridges the scorecard and the findings.
6. `findings/<area>.md`: one page per area with findings (e.g. `findings/security.md`, `findings/testing.md`), each opening with a summary table (ID, title, severity, effort), then each finding in full, sorted by severity.
7. `action-plan.md`: the findings grouped into Now (Critical and High), Next (Medium) and Later (Low), with the quick wins marked and each item linked to its finding.
8. `coverage-and-limitations.md`: what you reviewed in depth, sampled or skipped; the tools you ran and their results; the tools you couldn't run; the assumptions you made.
9. `open-questions.md`: what only the team can answer, and which finding each answer would change.

## Knowledge base update

Add a link to the new audit to the knowledge base's index or navigation, and to the audits folder's index page when it has one, following their existing format. When the knowledge base keeps a log (e.g. `log.md`), add one entry for the audit's creation in its format. Make no other change to existing pages, even those you found out of date: that goes in the findings.

When the knowledge base lives in a git repository with a remote, publish the audit as a draft in a pull request, as described in [Publishing in the specs skill](../specs/SKILL.md#publishing), with a branch such as `docs/audit-<YYYY-MM-DD-HHmm>` and a commit such as `docs(audits): add the audit of <YYYY-MM-DD-HHmm>`; stage only the audit folder and the index, navigation or log you changed. Ask for the go-ahead once, and stop at the pull request.

## Summary

When you finish, give a short summary in the conversation:

- the path to the new audit folder, and the pull request's URL when there is one;
- the verdict, in one or two sentences;
- the number of findings at each severity;
- the top three areas to improve;
- the top three things to fix, each with its finding ID.

## Quality checklist

Before presenting the audit, check that:

- [ ] No existing file was changed, apart from the knowledge base's index, navigation, audits index and log; no earlier audit was read.
- [ ] The scope, the knowledge base, the audit folder and the project profile were confirmed by the user.
- [ ] The audit folder is new, named `YYYY-MM-DD-HHmm` from the system clock, in the audits folder, and its pages follow the knowledge base's conventions.
- [ ] Every area of [Phase 3](#phase-3-audit) is covered, or says in one line why it doesn't apply or has no findings.
- [ ] Every finding has a unique ID, a severity, an effort, Confirmed or Suspected (with what would confirm it), a file and line range, and a minimal snippet that proves it.
- [ ] No secret value appears anywhere: in the pages, the snippets or the conversation.
- [ ] No generic advice: every recommendation names something in this codebase.
- [ ] Every mismatch between the docs or knowledge base and the code is a documentation-drift finding.
- [ ] The scorecard rates every area, and every Poor or Fair rating is explained in Areas to improve with its findings linked.
- [ ] Every finding appears in the action plan, in the group its severity gives, linked; the quick wins are marked.
- [ ] Coverage and limitations lists what was reviewed in depth, sampled and skipped, and every tool run with its result.
- [ ] Every page is reachable from the audit's index page, and the audit is linked from the knowledge base's index or navigation.
