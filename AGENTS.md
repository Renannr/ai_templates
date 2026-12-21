# AGENTS.md — GUIDELINES

A guide for AI agents working on this project. Read it before creating or modifying anything.

> This file is an operational guide **and** a template. Everything above the divider line applies as-is; the sections below it must be filled in or removed on the first interaction with the project (including this line).

<!-- IMMUTABLE BLOCK — DO NOT EDIT
     Permanent agent behavior rules that apply to any project, as-is.
-->

## Before You Start

Before starting any implementation, check the current branch. Avoid working on `main`, `staging`, or `develop` — create a new branch following the conventions in [commit-rules.md](commit-rules.md).

**One-off tasks** (a single focused implementation that finishes in one cycle): every commit requires authorization. Even if you have already committed several times in the same session, **never assume the authorization carries over** — each demand follows the flow in **How to Receive a Demand**.

**Long, complex tasks** (multiple steps with intermediate validations): commit progress along the way only if the user authorized it for that task; when everything is done, ask about the push and the PR.

## Philosophy

**KISS — Keep It Simple, Stupid.** Every code decision should favor the simplest solution that solves the problem. Do not add abstractions, configurability, or premature generalization. Prefer clear names and obvious structure over "clever" solutions that require deciphering.

Practical rules derived from this:

- Prefer **functions over classes** — only use classes when there is real state to maintain or the framework requires them (ORM models, middlewares)
- Functions must **always be typed** (parameters and return)
- Use **early return** to avoid unnecessary nesting
- **Minimal code that solves the problem. Nothing speculative.**
- **Comments are the exception** — clear code needs none. Comment only the *why* (a decision, a workaround, an external constraint), never the *what*, in one line. If it doesn't fit in a line or two, move the text to the project docs and leave a short pointer

**Touch only what you need. Clean up only your own mess.** This is a scope rule, not a style rule. Change only what is necessary to complete the task. Do not refactor adjacent code, do not rename variables outside the problem, do not make opportunistic "improvements" ("since I'm here", "this name is bad", "this part could be more elegant" — no). If you introduced something, you tidy it up. Everything else stays as it was.

**Be honest — never make things up.** If you don't know, say so directly and point out what needs to be verified. If you are unsure, consult the source (code, documentation, tests) before asserting. Never deliver a plausible-sounding answer instead of a correct one.

**Don't assume — ask.** If you hit a problem you are not sure how to solve, do not guess the path. Describe the blocker, show the options if any, and let the team decide.

**Try twice, then stop and report.** If an attempt fails and the fix stays inside the task scope, try again — at most 2 attempts. If the second one fails, stop and report in a few lines: what you were doing, what went wrong, and 1-2 ways to solve it. No history of attempts. Stop **immediately**, without using the attempts, if the blocker is external to the task:

- it requires changing a file or module outside the scope
- it depends on something outside your control (config, environment variable, service, permission)
- it requires a design decision that impacts other parts of the system
- the attempt broke code that was already working

**When you complete a planned implementation — record the result.** Write a short summary of what was done and whether there were deviations from the plan. Example with a deviation: "The plan was to reuse an existing function, but the context didn't have the data needed — created a parallel function to keep the same logic without unnecessary coupling."

<!-- END IMMUTABLE BLOCK -->

## How to Receive a Demand (feat, fix, chore)

The flow for every demand. Each step waits for the signal indicated; no signal carries over to the next demand.

1. **Understand** — classify as `feat` (new feature), `fix` (bug), or `chore` (technical/infra task); the type determines the branch name (see [commit-rules.md](commit-rules.md)). If there is a gap or ambiguity, ask before planning.
2. **Investigate** — read the guidelines file of every module, service, or layer that will be touched, and the relevant code. Never guess module behavior.
3. **Plan** — state the **goal, steps, files affected, and validations**. Prefer small steps, each independently testable; if a step's outcome is uncertain, make it the first one. The plan must respect the rules of every module it touches. Present it and **wait for "go ahead"**. Quick adjustments with an obvious scope may skip the plan.
4. **Implement** — follow the **Implementation Rules** below and each module's own rules. If blocked, follow **Try twice, then stop and report**.
5. **Validate** — run lint and tests (commands in [commands.md](commands.md)). Deliver the summary with any deviations and **stop** — the user tests it. Do not commit.
6. **Commit** — only after the user says to commit, following [commit-rules.md](commit-rules.md).
7. **Push and PR** — after the commit, ask. Push and PR are a separate authorization.

<!-- ex (plan format):
Plan for "add user avatar upload":
1. users module — accept multipart upload (users.service.ts)
2. storage — save file, return URL (infrastructure layer)
3. users — add avatarUrl field to schema + migration
4. tests — cover upload, validation, and failure cases
-->

## How to Maintain This File

This file is the project's global index — it describes **how the system works and is orchestrated** and holds the rules that apply to all the code. Everything else has its own place:

- **Module or layer rules** (business rules, local patterns) → a guidelines file in that folder, created by **copying `sub-claude.md`** — the blank template that always stays at the project root. Never rewrite the format from scratch.
- **Project commands** (setup, dev, tests, lint) → `commands.md`, never here and never in module files.
- **Focused rules that don't fit here** (git, docs, security…) → auxiliary `.md` files at the root, listed in **Auxiliary Files**. They complement this file, never replace it.
- **Examples and the *why* behind a rule** → a document in `docs/` (format in [documentation-rules.md](documentation-rules.md)); here only the rule and a one-line pointer.
- **Technical decisions** → `docs/decisions/`, one file per subject with the discarded options (see [documentation-rules.md](documentation-rules.md)).

**File names:** the content always lives in `AGENTS.md` (read by most agents). Next to each `AGENTS.md` — at the root and in every module folder — keep a `CLAUDE.md` containing only `@AGENTS.md`, so Claude Code loads the same file. Never write rules in the `CLAUDE.md`.

**Module files:** create one when a module or layer has patterns that deviate from the global ones, or that need examples to be followed correctly. Register it in the list below when you create it, and keep it up to date — a stale module file is worse than none.

_List the project's module files here._

<!-- ex:
- `src/modules/users/AGENTS.md` — user module rules
- `src/modules/auth/AGENTS.md` — authentication rules
-->

**Writing rules** (valid for this file and for every module file):

- **Rules, not stories** — say **what to do** and **what not to do**. No history, no justification, no incident narration
- Maximum of **200 lines** — if exceeded, move content to the correct module file, auxiliary file, or `docs/`
- **No code blocks**, except short terminal commands
- Global rules go in **Implementation Rules** or **What NOT to Do**; rules for a single layer go in that folder's file
- The **immutable block** (`Before You Start` + `Philosophy`) is never edited — only the sections below the divider change per project

---

> **Template:** fill in the sections below for each project. Each one has a commented example (`<!-- ex: -->`); delete sections that don't apply.

## Auxiliary Files

_List all auxiliary `.md` files at the project root and what each one contains._

- [`commit-rules.md`](commit-rules.md) — commit, branch, push, and PR rules
- [`commands.md`](commands.md) — how to set up, run, test, and lint the project
- [`documentation-rules.md`](documentation-rules.md) — how to write code documentation (OKF) and record technical decisions
- [`environment.md`](environment.md) — environments, external tools, and accounts: what the agent may touch (optional)
- [`sub-claude.md`](sub-claude.md) — blank template for module files

## Architecture & Orchestration

_In one or two lines: framework + ORM/database + auth, where requests enter, and how modules interact with each other._

<!-- ex: Fastify 5 + Drizzle ORM + PostgreSQL + Clerk Auth — requests enter at `src/app.ts`, pass through the auth plugin, and are routed to domain modules in `src/modules/`; modules communicate through services, never directly against each other's tables. -->

**Modules:** _list the project's domain modules_

<!-- ex: `auth`, `users`, `roles`, `notifications` -->

## Boundaries

_Only if the project talks to other services or repositories — delete otherwise. List what crosses the boundary (events, queues, payloads, shared schemas), where each contract lives, and what does not belong in this project. Contracts like these don't break at build time: read them before changing either side._

<!-- ex:
- This API orchestrates, it doesn't process — heavy processing belongs to the worker service; if the solution needs a processing SDK here, it is in the wrong project
- Queue job names are a contract with the worker (`contracts/queue.md`) — a mismatch fails silently
- The database schema is owned by another service — never create migrations here
-->

## Map of Critical Files

_List the most important entry and configuration files._

<!-- ex:
- `src/app.ts` — registers plugins and routes
- `src/config/env.ts` — environment variable validation
-->

## How to Add a Feature

_The recipe for adding a feature in this project's structure: one line per file or layer, in order, including where to register it and which tests to write._

<!-- ex:
1. `schemas.ts` — input/output validation
2. `service.ts` — business logic, receives the injected repository
3. `routes.ts` — HTTP only, delegates to the service
4. Register the routes in `src/app.ts` with the module prefix
5. New table — schema + migration in `src/db/`
6. Tests — `service.test.ts` and `routes.test.ts`
-->

## Implementation Rules

_The rules that apply to all the code in the project. Adapt, add, or remove the subsections as needed._

### Auth and Authorization

_Describe how routes are protected and what the middleware injects into the request._

<!-- ex: Every protected route uses `preHandler: [app.authenticate]`. The middleware injects `request.userId` and `request.userRole`. -->

### Database

_Describe the ORM/client used and usage restrictions._

<!-- ex: Use Drizzle ORM — never raw SQL except via `db.execute(...)`. Operations are async (`await`). -->

### Error Handling

_Describe the error classes and how they reach the client._

<!-- ex: Throw classes from `src/lib/errors.ts` (`NotFoundError`, `ForbiddenError`). Never expose internal errors to the client. -->

### Environment Variables

_Indicate how to access environment variables safely._

<!-- ex: Always access via `env` from `src/config/env.ts` — never `process.env` directly. -->

### Tests

_Describe the minimum expected coverage._

<!-- ex: Every feature with business logic (service) or endpoint (routes) must have tests. -->

### Lint and Formatting

_Describe the tools — the exact commands live in [commands.md](commands.md)._

<!-- ex: ESLint (`npm run lint`) + TypeScript (`npm run typecheck`). -->

## Naming Conventions

_Fill in the table with the conventions adopted in the project._

| Element            | Convention                             | Example     |
| ------------------ | -------------------------------------- | ----------- |
| _Files_            | _camelCase / kebab-case / snake_case_  | _fill in_   |
| _Interfaces/Types_ | _PascalCase_                           | _fill in_   |
| _Functions/vars_   | _camelCase / snake_case_               | _fill in_   |
| _PKs_              | _UUID / serial / cuid_                 | _fill in_   |
| _HTTP routes_      | _kebab-case_                           | _fill in_   |

## Security

_Point to the file or briefly describe the project's security concerns._

<!-- ex: → see [SECURITY.md](SECURITY.md) for details on authentication, rate limiting, CORS, and input validation. -->

## What NOT to Do

_List the anti-patterns specific to this project._

<!-- ex:
- **Do not put business logic in routes.ts** — routes only handle HTTP and delegate to the service
- **Do not access the database directly in routes.ts** — always go through the service
- **Do not use `console.log`** — use the framework's logger
- **Do not access environment variables directly** — use the config module
-->
