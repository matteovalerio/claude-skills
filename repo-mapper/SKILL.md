---
name: repo-mapper
description: "Map a backend, frontend or fullstack repository into a verified, agent-oriented knowledge base of .md files: an AGENTS.md router plus overview/, architecture/, flows/, data/, gotchas/ and operations/. Every statement is backed by a file:line citation and checked by an adversarial verifier before it is written. Use when asked to document, map or onboard onto a repo, to write docs for agents that will work on it, or to refresh an existing knowledge base after new commits. Works with Claude Code, Codex and Gemini CLI."
---

# Purpose

Build a knowledge base (KB) that agents working on this repo will read before touching it.
Explore, analyze, verify and document. Do not write code, fix bugs or refactor anything,
even when a fix looks trivial: record the problem in `gotchas/` instead.

A KB that contains a wrong statement is worse than one with a gap: readers trust it and stop
checking. So every statement is either **verified** (cited, and checked by an agent other than
the one that found it) or explicitly marked **UNVERIFIED**.

# Workflow

This skill explicitly asks for subagents. The main session is the **coordinator**; it delegates
exploration and checking to other agents, on cheaper models where possible, and is the only
one that writes the KB.

The skill is provider-agnostic. It names model **tiers** (`fast`, `standard`, `strong`) and
agent **capabilities** (read-only explorer, general agent told it is read-only), never a
specific model or tool. `references/providers.md` maps them onto Claude Code, Codex and
Gemini CLI: read it in Phase 0.

## Execution modes

| Mode | When | How |
|---|---|---|
| **A** | The tool has subagents and can set a model per subagent | Spawn subagents, each on the tier the tables below give |
| **B** | Subagents, but one model for all | Spawn subagents on one model; ignore the tiers |
| **C** | No subagents, or the user prefers to run them by hand | **Manual sessions through task files** (below) |

In every mode, a verifier is a **fresh agent** that has never seen the finding's reasoning.
Never verify findings in the same context that produced them: that is a re-read, not an
adversarial check.

### Mode C: task files

Wherever the workflow says "spawn", the coordinator instead writes a task file and the user
runs it in a new session (any tool, any model; a different provider is a plus for
verification). The coordination happens through files in `<kb-path>/_work/`:

```
_work/
  explore/<NN>-<area>.md        explore/results/<NN>-<area>.yaml
  verify/<NN>-<area>.md         verify/results/<NN>-<area>.yaml
  cold-read/01-questions.md     cold-read/results/01-answers.md
```

Each task file is self-contained, since the new session knows nothing else:
- a header: the tier to use, **read-only**, the repo path (or for the cold-read test: the KB
  path and "do not open the repo"), the exact result file to write;
- the full prompt the subagent would have received (explorer prompt, verifier prompt with
  the batch of `id`, `claim`, `evidence` only, or the cold-read questions);
- the required output format.

The coordinator writes all task files of a phase at once, gives the user the list with one
line to paste in each new session (`Run the task in <path>; write only the result file it
names.`), and continues when the results are there. To keep the number of sessions low, make
batches larger than in modes A/B: one task per area, not one per batch of 10–20 claims.
`_work/` is not part of the KB: no router links to it, but keep it, since the refuted claims
are useful in update mode.

## Phase 0: setup (ask the user)

Ask, in one round:
0. **Which tool** they use (Claude Code, Codex, Gemini CLI) and, from
   `references/providers.md`, propose the **execution mode** (A, B or C). If custom agent
   files are needed for read-only agents or per-agent models, ask before creating them, and
   only at user level.
1. **Where** to create the KB. Suggest a folder outside the repo (e.g. `~/progetti/docs/<repo>/`),
   loaded into the repo through a **pointer** that is not committed to the team repo (per tool:
   see `references/providers.md`; for Codex, the pointer must not hide the team's `AGENTS.md`).
2. **Which environments** they can query (DB dev/staging/prod, AWS account, log groups) and
   which are sensitive (e.g. "staging is the client's live environment"). For a frontend:
   the deployed URLs per environment, which backend each one points to, and which test
   accounts/roles they can log in with.
3. **Who owns what**: people to ask before changing given areas, consumers of the outputs.
4. **Related repos**: the backend a frontend calls (and vice versa), and whether a KB already
   exists for it, so the two can link to each other instead of duplicating.
5. **Local runs**: whether the agent may install dependencies and run build, tests and the
   dev server locally to check claims (never against shared environments).

If a KB already exists at that path, switch to **update mode** (see the end of this file).

Record the commit the KB is built against: `git rev-parse --short HEAD` and the branch.

## Phase 1: recon (coordinator, no subagents)

Read on your own: README, manifests (`package.json`, `pyproject.toml`, `go.mod`…), infra
folder (CDK, CloudFormation, Terraform, serverless), CI config, existing docs and agent
instruction files (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`), `git log --oneline -n 100`, the
directory tree to depth 3. For a frontend also: framework config (`next.config.*`, `vite.config.*`, `angular.json`, `nuxt.config.*`), the routing folder
(`app/`, `pages/`, router files), `.env.example`, the hosting config (Amplify, S3+CloudFront,
Vercel, nginx).

**Classify the repo**: `backend`, `frontend`, or `fullstack` (monorepo, or a framework with
both UI and API routes, e.g. Next.js with route handlers). The type decides which items of
each section below apply: sections marked **[BE]** are for backend, **[FE]** for frontend,
unmarked ones for both; a fullstack repo gets both. Write the type in `AGENTS.md`.

Produce the **area plan**: the list of areas to explore and, for each, the agent that takes
it. Backend: one area per main flow or pipeline stage, plus infra, config, data model.
Frontend: one area per user journey or section of the app (e.g. login, list → detail → edit,
admin), plus routing/guards, state and data fetching, API client, build and hosting.

Estimate the size of the mechanical inventory (handlers, env vars, tables, cron jobs, routes,
pages, API calls…) and **ask the user the verification scope**:
- **all findings**, inventory included: recommended when the inventory is contained
  (roughly under 150 items), since it is cheap to check in batches;
- **judgment findings only** (gotchas, states, flows, data semantics) plus a random sample
  of about 20% of the inventory: for large repos.

## Phase 2: explore (parallel subagents, read-only)

| Task | Agent | Tier |
|---|---|---|
| Stack inventory: language and runtime version in every place it is pinned (`.nvmrc`, `.node-version`, `engines`, `.python-version`, `requires-python`, `go` directive, Dockerfile `FROM`, Lambda `runtime` in the IaC, CI setup steps, `tsconfig` `target`); package manager and its version (`packageManager`, lockfile type); framework and main libraries, both the range declared in the manifest and the version resolved in the lockfile | read-only explorer | `fast` |
| [BE] Mechanical inventory: file tree, env vars read and where, handlers/lambdas, cron expressions, API routes, tables and columns from migrations, git log summary | read-only explorer | `fast` |
| [FE] Mechanical inventory: pages/routes and their files, route guards and required roles, every API call (method, path, caller file), env vars (build-time vs runtime), stores/contexts, browser storage keys (localStorage, sessionStorage, cookies), feature flags, i18n namespaces, git log summary | read-only explorer | `fast` |
| [BE] Understanding a flow: one agent per flow or pipeline stage; inputs, outputs, state transitions, side effects, error handling, traps | general agent, told it is read-only | `standard` |
| [FE] Understanding a journey: one agent per journey; screens and components involved, data loaded and when, user actions → API calls, client-side validation and calculations, loading/error/empty states, who can see what, traps | general agent, told it is read-only | `standard` |
| [FE] API contract check, when the backend repo is available: for each API call, does the endpoint exist, do request and response shapes match the backend | general agent, told it is read-only | `standard` |

Every explorer prompt states: the area, the files to start from, that the task is read-only,
and that the output is **a list of findings in the format below, nothing else**. A finding
without a citation is discarded by the coordinator. **One claim, one checkable fact**: a
finding that bundles several facts tends to come back `PARTIAL` and costs a manual review;
split it.

### Finding format

```yaml
- id: F-023                     # assigned by the coordinator when collecting
  area: flows/closer
  kind: fact | bug | trap | assumption
  claim: "The closer marks an ad as closed after N consecutive list crawls without it"
  evidence:
    - src/closer.js:88-102      # path:line, relative to the repo root
  snippet: |                    # the few lines that prove it, copied verbatim
    if (missedCount >= cfg.closeAfter) { ... }
  needs_data: false             # true if the claim also depends on prod data/config
  found_by: standard/flow-closer # <tier>/<role>; in mode B or C add the model used
```

## Phase 3: verify (adversarial subagents)

Group the findings in **batches of 10–20 claims from the same area** (mode C: one task per
area) and give each batch to a fresh verifier. A verifier is never the agent that produced
the finding, and never the coordinator's own context.

| Findings | Tier |
|---|---|
| Inventory (`fact` from the `fast` tier) | `fast` or `standard` |
| `bug`, `trap`, states, flow semantics | `standard` |
| Anything the coordinator would rate P1 or P2 (see `problems-report.md`) | `strong` |

The verifier receives **only** `id`, `claim`, `evidence`: not the snippet, not the explorer's
reasoning, so it has to read the code itself. Its prompt:

> Your goal is to prove each claim FALSE. For each one, read the cited code and then look for
> anything that could contradict it: callers and call order, config or env overrides, default
> values, migrations that changed the schema, feature flags, tests, later commits
> (`git log -L` on the cited lines). For frontend code also: the parent that passes the
> props, conditional rendering, route guards and middleware, CSS that hides an element,
> build-time env replacement, interceptors in the API client, the backend actually
> returning the field the UI reads. Do not trust the claim's wording. Return, per claim:
> `CONFIRMED` (with the line that proves it), `REFUTED` (with counter-evidence path:line),
> `PARTIAL` (what is true, what is not, with evidence) or `NEEDS-DATA` (true in the code,
> but the outcome depends on data, config or runtime behavior you cannot see, such as what a
> deployed page shows or what an endpoint returns: say which check would settle it).
> If a cited line is off, give the correct `path:line`.

Routing of verdicts:
- `CONFIRMED` → goes into the KB, with the `path:line` as corrected by the verifier (explorers
  are often a few lines off).
- `REFUTED` → dropped; keep a line in the coordinator's working notes so it is not
  rediscovered.
- `PARTIAL` or explorer/verifier disagreement → the coordinator reads the code itself and
  decides; if it still cannot, the claim goes to `gotchas/open-questions.md`.
- `NEEDS-DATA` → written as UNVERIFIED in the KB, added to `gotchas/open-questions.md`, and
  an operation is prepared for the user (Phase 4).

Severity is often clear only after verification, or while writing `problems-report.md`. A
finding that ends up P1 or P2 and was verified below the `strong` tier gets a second,
`strong` verifier before it is written with that severity.

## Phase 4: operations for the user

The agent never runs anything against shared environments. It writes the operation, the user
runs it and saves the result where the operation says.

Rules:
- **Read-only only.** SQL wrapped in `BEGIN READ ONLY; … ROLLBACK;`; AWS CLI only
  `describe-*`, `list-*`, `get-*`; CloudWatch Logs Insights queries with an explicit time range;
  HTTP calls `GET` only; browser checks only navigate and read (never save, submit, approve or
  delete on a shared environment).
- **Browser checks** ([FE]) are written as steps: URL, role to log in with, what to click,
  what to look at (screen, network tab request and response, console). The result is a
  screenshot or a short text answer.
- **Local runs** (`npm run build`, unit tests, the dev server against mocks or a dev backend)
  can be done by the agent itself when the user agrees in Phase 0: they do not touch shared
  environments.
- Heavy queries (full scans on large tables) are flagged and grouped last, with a note on when
  to run them (e.g. outside the client's working hours).
- The **agent assigns the id and the result file name before asking** (see `operations/`
  below). Never let the user choose names: they drift.
- Before saving a result in the KB, check it for credentials, tokens and personal data; if a
  result must contain them, it stays on the user's machine and the KB keeps only the counts.
  HAR files and copied network requests always contain cookies and `Authorization` headers:
  ask for the single request/response body instead, or strip them before saving.

When results come back: read them, update the claims (UNVERIFIED → verified, or corrected),
update `operations/log.md`.

## Phase 5: write the KB

The coordinator writes the files described below from the verified findings only.

Writing rules:
- Facts with `path:line`, short sentences, tables where possible. No narrative.
- **One source of truth per fact**: state it once, link to it elsewhere.
- Mark anything not verified with **UNVERIFIED** inline and list it in `open-questions.md`.
- Omit folders and files that do not apply to this repo (a library has no `flows/`); the
  `AGENTS.md` router lists only what exists.
- Every `index.md` is a router table:

  | File | Read it when you need… |
  |---|---|

## Phase 6: cold-read test

Spawn a fresh `standard`-tier agent (mode C: a task file for a new session) with access to
the KB only (not the repo). Ask it 10 questions the coordinator picks to cover each folder (any repo: "which Node/Python version runs in
production, and where is it set?"; backend: "which lambda moves a record from
state 3 to 4?", "where is the S3 bucket configured?"; frontend: "which endpoint does the Save
button on the detail page call?", "which role can open /admin/users, and where is that
enforced?", "where is the price on the list page computed?"). Check each answer against the
code. A wrong or
missing answer is a gap in the KB: fix it and re-test those questions.

Report to the user: the KB path, the commit, the execution mode, number of findings
confirmed / refuted / open, the cold-read score, and the operations still waiting for them.

# Structure of the KB

```
AGENTS.md
overview/
architecture/
flows/
data/
gotchas/
operations/
  sql/   cloudwatch/   aws-cli/   http/   browser/   …   (one subfolder per operation domain)
    <op files>
    results/
_work/          (mode C task files and results; not routed)
```

Each folder has an `index.md` router.

## AGENTS.md

Entry point. Contains:
- repo path, remote, branch, repo type (backend / frontend / fullstack), one-paragraph purpose;
- the stack in one line, e.g. "TypeScript 5.4 on Node 20 (Lambda), AWS CDK 2.140, PostgreSQL
  15" or "Next.js 14.2 (app router), React 18.3, TypeScript 5.4, Node 20"; details in
  `architecture/stack.md`;
- related repos and the path of their KB, if any;
- **"Verified against commit `<sha>` on `<date>`"**;
- the routing table "You need… → Go to";
- team rules that the code cannot tell (who to ask before changing what);
- the KB conventions (relative paths, UTC unless stated, UNVERIFIED marker);
- the execution mode and tools used to build it (e.g. "mode A, Claude Code"), so update mode
  can reuse them.

## overview/

- `purpose.md`: what the project does and for whom, from a high level.
- `glossary.md`: meaning of the names used in the repo (domain terms, abbreviations, table
  and state names).
- `repo-layout.md`: how the repo is structured; the map for finding the relevant file.
- `timeline.md`: relevant changes from git history (date, commit/PR, what changed, why it
  matters).
- `stakeholders.md`: who consumes the outputs, who owns which part, what not to change
  without asking whom.

## architecture/

`stack.md` is mandatory for every repo. One table per layer (language/runtime, framework,
main libraries, build tools, test tools, package manager) with: name, version **actually
used** (resolved in the lockfile, or the runtime set in the IaC/Dockerfile for what runs in
production), declared range, where it is pinned (`path:line`), and support status (LTS,
maintained, end of life, with the date it was checked and the source). Separate what runs in
production from what runs only in local/CI. When two places disagree (e.g. `.nvmrc` says 18,
the Lambda runtime is `nodejs20.x`, CI uses 22), say which one wins where, and add the
mismatch to `gotchas/`. A runtime or framework past end of life is a P3, or P1 if it has known
security fixes that the project lacks.

Then one file per architectural concern found in the project, for example:
- cloud infrastructure (CDK, CloudFormation, Terraform, Azure, GCP…): resources and names;
- [BE] compute and scheduling (lambdas, containers, cron/EventBridge rules, queues);
- code patterns and conventions in use;
- config/env loading: where each setting comes from and in which order it wins; [FE] which
  variables are inlined at build time (`NEXT_PUBLIC_*`, `VITE_*`) and so need a rebuild to
  change, and which are read at runtime;
- HTTP clients, proxies, external APIs and their limits;
- [FE] rendering model: SSR / SSG / CSR per route, server vs client components, what runs
  where (a secret in a client bundle is public);
- [FE] routing and access: route map, guards/middleware, how roles gate pages and buttons,
  and whether the same check exists in the backend (UI-only gating is not security);
- [FE] state and data fetching: stores/contexts, query/cache library and its invalidation,
  what survives a reload;
- [FE] API client layer: base URL per environment, auth token storage and refresh, error
  and 401 handling, interceptors, proxy routes;
- [FE] UI system: component library, design tokens, styling approach, forms and validation
  library, i18n;
- [FE] build and hosting: build command, output, where it is deployed, cache/CDN rules,
  how a new version reaches users.

## flows/

One file per main flow, numbered in execution order (`01-…`, `02-…`).

- [BE] For a backend without a pipeline, follow the lifecycle of the main resources: created,
  updated, read, listed, deleted, archived. Each file: trigger, inputs, steps with
  `path:line`, outputs, states touched, failure behavior, related gotchas.
- [FE] One file per user journey, in the order a user meets them (login → list → detail →
  edit → approve…). Each file: route(s) and entry component, roles that can reach it, data
  loaded on entry (endpoint, when, cached or not), user actions and the API call each one
  makes, calculations done in the client (formulas with `path:line`: they are a frequent
  source of mismatches with the backend), validation rules, loading/error/empty states,
  related gotchas.

## data/

Only what applies:
- [BE] `schema.md`: tables/collections, key columns, relations, indexes that matter.
- [BE] `migrations.md`: how the schema evolves and is applied; drift between repo and DB if found.
- `states.md`: the states of each main resource, with their ids and meaning ([FE]: as the UI
  shows them: labels, colors, which actions each state enables).
- `state-machine.md`: who moves each resource from state A to B (`path:line`; [FE]: which
  screen and button triggers each transition).
- `<name>-json.md`: for each unstructured field (JSON columns, payloads): purpose, main fields,
  all the variants found, who writes and who reads it.
- `configuration.md`: config files/tables/parameters, structure and meaning of each field.
- [BE] `storage.md`: object storage (S3…): purpose, path layout, who writes, who reads.
- [BE] `snapshot.md`: from data operations: DB timezone, row counts per table and per state,
  duplication ratios, date of the snapshot and operation ids it comes from.
- [FE] `api-contract.md`: every endpoint the client calls: method, path, request and response
  types (with the file that defines them), caller file, and, when the backend is available,
  whether it exists and matches. Calls to missing endpoints and fields the UI reads but the
  backend does not send go to `gotchas/`.
- [FE] `client-models.md`: the client-side types/schemas (TypeScript, zod…) of the main
  resources, and where they differ from the backend ones.
- [FE] `browser-storage.md`: every localStorage/sessionStorage/cookie/IndexedDB key: what it
  holds, who writes and reads it, when it is cleared (logout!), whether it holds tokens or
  personal data.
- [FE] `formats.md`: dates, time zones, numbers, currency, units as shown in the UI vs as
  sent to the API.

## gotchas/

- `known-issues.md`: verified traps and bugs. Each says how it was verified:
  **code-verified** (the citation is enough) or **data-verified** (operation id + result file).
- `open-questions.md`: claims that could not be verified from the code and are not known by
  the user, each with the operation that would settle it.
- `problems-report.md`: every problem from `known-issues.md` in one table, with:
  - severity, defined as
    - **P1**: wrong or lost data reaching consumers (for a frontend: a wrong value shown to the
      user or sent to the backend), or security exposure (secrets in the bundle, access
      enforced only in the UI, tokens left after logout);
    - **P2**: a flow fails or silently skips work, with no wrong data reaching consumers (a
      button that errors, a page a role cannot reach, a call to a missing endpoint);
    - **P3**: performance (including bundle size and render loops), cost, operability,
      missing alerts, accessibility;
    - **P4**: hygiene, dead code, conventions;
  - state: open · in progress · done (with the fixing commit/PR) · won't fix (with the reason);
  - links to every file and result that proves it, and the direction of the fix.

## operations/

Two kinds of content:

1. **Runbooks** at the top level, one file per topic that applies: `run-locally.md` ([FE]:
   which backend or mocks it points to, test users), `testing.md` ([FE]: unit, component and
   e2e suites, how to run each), `build.md`, `deploy.md`, `monitoring-alerts.md` ([FE]: error
   tracking such as Sentry, analytics), `recipes.md` (investigation patterns).
2. **Operations asked to the user**, one subfolder per domain (`sql/`, `cloudwatch/`,
   `aws-cli/`, `http/`, `browser/`…), each with its own `results/`.

Naming:
- Operation file: `<NN>-<topic>.<ext>`, e.g. `sql/03-row-counts.sql`,
  `browser/02-approval-roles.md`. Inside, each query or check has an id:
  `-- Q03.2 – rows per state`, `### B02.1 – analyst opens /admin/users`.
- Result file: `results/<env>_<NN>-<topic>[_<k>].<ext>`, where `env` is `local`, `dev`, `stg`
  or `prod` and `k` is the query number when one file holds several, e.g.
  `sql/results/prod_03-row-counts_2.csv`.
- Every operation file starts with a header: environment, **read-only**, the exact result file
  names to save, sensitivity of the data, suggested order (light catalog queries first,
  heavy scans last).

`log.md` records every operation run:

| Id | What (file + query id) | Who | When (UTC) | Where (env) | Result |
|---|---|---|---|---|---|

# Update mode

When the KB already exists:
1. Read `AGENTS.md` for the recorded commit (a KB built by an older version of this skill
   has `CLAUDE.md` instead: rename it to `AGENTS.md`, update the pointer in the repo, and
   tell the user); run `git log --oneline <sha>..HEAD` and `git diff --stat <sha>..HEAD`.
2. Map the changed files to KB areas; re-run Phases 2–3 only on those areas. If a manifest,
   lockfile, Dockerfile, version file or runtime setting changed, re-run the stack inventory
   and update `architecture/stack.md` (upgrades also go in `overview/timeline.md`).
3. Re-verify every existing claim whose `path:line` falls in a changed file (line numbers
   shift: re-locate them).
4. Add the new commits to `overview/timeline.md`, update the states in `problems-report.md`
   (fixes merged → done with the commit), update the commit stamp in `AGENTS.md`.
5. Re-run the cold-read test on the touched areas.
