# CLAUDE.md — GUIDELINES

A guide for AI agents working on this project. Read it before creating or modifying anything.

> This file is an operational guide **and** a template — the sections below the divider line must be filled in or removed on the first interaction with the project (including this line). The block above the divider (**Before You Start** + **Philosophy**) is **immutable** — permanent rules that apply to any project, never edited.

<!-- IMMUTABLE BLOCK — DO NOT EDIT
     Everything between this marker and the closing marker consists of
     permanent agent behavior rules that apply to any project, as-is.
     Only the template sections below the divider change per project.
-->

## Before You Start

Before starting any implementation, check the current branch. Avoid working on `main`, `staging`, or `develop` — create a new branch following the conventions in [commit-rules.md](commit-rules.md).

**One-off tasks** (a single focused implementation that finishes in one cycle): every commit requires authorization. Even if you have already committed several times in the same session, **never assume the authorization carries over**. After each implementation, run the validations (lint, tests) and ask about committing.

**Long, complex tasks** (multiple steps with intermediate validations): if needed, commit progress along the way and, when everything is done, ask about the push and the PR or follow the rules established for that.

## Philosophy

**KISS — Keep It Simple, Stupid.** Every code decision should favor the simplest solution that solves the problem. Do not add abstractions, configurability, or premature generalization. Prefer clear names, obvious structure, and comments where the logic is not self-evident over "clever" solutions that require deciphering.

Practical rules derived from this:

- Prefer **functions over classes** — only use classes when there is real state to maintain
- Functions must **always be typed** (parameters and return)
- Use **early return** to avoid unnecessary nesting
- **Minimal code that solves the problem. Nothing speculative.**

**Touch only what you need. Clean up only your own mess.** This is a scope rule, not a style rule. Change only what is necessary to complete the task. Do not refactor adjacent code, do not rename variables outside the problem, do not make opportunistic "improvements" ("since I'm here", "this name is bad", "this part could be more elegant" — no). If you introduced something, you tidy it up. Everything else stays as it was.

**Be honest — never make things up.** If you don't know, say so directly and point out what needs to be verified. If you are unsure, consult the source (code, documentation, tests) before asserting. Never deliver a plausible-sounding answer instead of a correct one.

**Don't assume — ask.** If during implementation you hit a problem you are not sure how to solve, stop and ask. Do not guess the path. Describe the blocker, show the options if any, and let the team decide.

**Try before interrupting — but know when to stop.** If an attempt fails and the fix does not require touching anything outside the task scope, try again. Up to 2-3 attempts without warning is acceptable. After that, stop.

**When truly stuck — stop and explain.** Interrupt immediately (without waiting for the attempt limit) if the blocker is external to the task:

- it requires changing a file or module outside the scope
- it depends on something outside your control (config, environment variable, service, permission)
- it requires a design decision that impacts other parts of the system
- the attempt broke code that was already working

When stopping: describe the blocker and suggest 1-2 paths forward. No history of attempts — straight to the point. Let the team decide. **Exception:** when starting a task, ask the user whether they prefer to be notified at each blocker or whether you should try to resolve things autonomously until the end — and follow the declared preference throughout that session.

**When you complete a planned implementation — record the result.** Write a short summary of what was done and whether there were deviations from the plan. Example with a deviation: "The plan was to reuse an existing function, but the context didn't have the data needed — created a parallel function to keep the same logic without unnecessary coupling."

<!-- END IMMUTABLE BLOCK -->

## How to Maintain This File

This `CLAUDE.md` is the project's global index — it describes **how the system works and is orchestrated** and holds the rules that apply to all the code. Module-specific rules (business rules, local patterns) live in each module's own `CLAUDE.md`, created by copying `sub-claude.md` — a blank template that always stays at the project root, next to this file. Never rewrite the module format from scratch: copying the template keeps every sub-CLAUDE consistent, and sections that don't apply must be deleted from the copy. Project commands (setup, dev, tests, lint) live in `commands.md` — never in module files.

**Sub-CLAUDE structure:**

```
CLAUDE.md                          ← this file (global rules + orchestration)
commands.md                        ← project commands (setup, dev, test, lint)
sub-claude.md                      ← blank module template (copied into module folders)
src/
  modules/
    <module>/
      CLAUDE.md                    ← module rules, patterns, and examples (from sub-claude.md)
  <other-layer>/
    CLAUDE.md                      ← if the layer has its own patterns
```

Create a sub-CLAUDE when a module or layer has patterns that deviate from the global ones, or that need examples to be followed correctly. Keep it up to date — a stale sub-CLAUDE is worse than none.

**Existing sub-CLAUDEs:**

_List the project's sub-CLAUDEs here. Keep the list updated as new ones are created._

<!-- ex:
- `src/modules/users/CLAUDE.md` — user module rules
- `src/modules/auth/CLAUDE.md` — authentication rules
-->

**Auxiliary files at the root:**

Besides per-module sub-CLAUDEs, the project root may contain `.md` files with focused, specific rules (e.g. `commit-rules.md`, `commands.md`, `documentation-rules.md`). These files do not replace the global `CLAUDE.md` — they complement it with detail that doesn't fit here. List them in the **Auxiliary Files** section below the divider line and keep the list updated.

**Rules for this file:**

- The **immutable block** (`Before You Start` + `Philosophy`, between the markers) must never be edited — only the template sections below the divider change per project

- Maximum of **200 lines** — if exceeded, move content to the correct sub-CLAUDE or auxiliary file
- Rules for a specific layer → that folder's `CLAUDE.md`; global rules → **Implementation Rules** or **What NOT to Do** section, without code examples
- Project commands → `commands.md`, never here and never in module files
- Never add long code blocks in this file — put them in the correct sub-CLAUDE and leave only a link here
- **Before planning:** consult the `CLAUDE.md` of every module, service, or layer that will be modified — those files contain specific rules and patterns the plan must respect

---

> **Template:** fill in the sections below for each project.

## Auxiliary Files

_List all auxiliary `.md` files at the project root and what each one contains._

- [`commit-rules.md`](commit-rules.md) — commit, branch, push, and PR rules
- [`commands.md`](commands.md) — how to set up, run, test, and lint the project
- [`documentation-rules.md`](documentation-rules.md) — how to write code documentation (OKF)

<!-- ex:
- [`security.md`](security.md) — authentication, rate limiting, CORS, and input validation
- [`testing-guide.md`](testing-guide.md) — testing strategy and patterns
-->

## Architecture & Orchestration

_Describe how the system works and is orchestrated: framework + ORM/database + auth + main folder structure, the request flow, and how modules interact with each other._

<!-- ex: Fastify 5 + Drizzle ORM + PostgreSQL + Clerk Auth — requests enter at `src/app.ts`, pass through the auth plugin, and are routed to domain modules in `src/modules/`; modules communicate through services, never directly against each other's tables. -->

**Modules:** _list the project's domain modules_

<!-- ex: `auth`, `users`, `roles`, `notifications` -->

## Map of Critical Files

_List the most important entry and configuration files._

<!-- ex:
- `src/app.ts` — registers plugins and routes
- `src/config/env.ts` — environment variable validation
-->

## How to Receive a Demand (feat, fix, chore)

_The workflow for receiving and delivering any new demand:_

1. **Classify** — `feat` (new feature), `fix` (bug), or `chore` (technical/infra task). The type determines the branch name (see [commit-rules.md](commit-rules.md)).
2. **Investigate** — read the affected module's `CLAUDE.md` and the relevant code before changing anything. Never guess module behavior.
3. **Plan** — break the demand into small steps; list the files that will change. The plan must respect the rules of every module it touches.
4. **Confirm scope** — if the demand is ambiguous, or the plan requires a decision outside your control, stop and ask before implementing.
5. **Implement** — follow the **Implementation Rules** below and each module's own rules.
6. **Validate** — run lint and tests (commands in [commands.md](commands.md)).
7. **Deliver** — suggest commit and push following [commit-rules.md](commit-rules.md). Never commit or push without authorization.

## Planning

_How plans must be made in this project:_

- A plan states: **goal, steps, files affected, and validations**
- Before planning, consult the `CLAUDE.md` of every module that will be touched
- Prefer small, verifiable steps — each step should be independently testable
- If a step's outcome is uncertain, make it the first step to validate

<!-- ex:
Plan for "add user avatar upload":
1. users module — accept multipart upload (users.service.ts)
2. storage — save file, return URL (infrastructure layer)
3. users — add avatarUrl field to schema + migration
4. tests — cover upload, validation, and failure cases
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

_Describe the tools and commands — the exact commands live in [commands.md](commands.md)._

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

## Commits, Branches, and PRs

See [commit-rules.md](commit-rules.md) for commit, branch, push, and PR rules.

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
