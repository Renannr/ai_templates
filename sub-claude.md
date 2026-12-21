# sub-claude.md — MODULE TEMPLATE

Blank template for module-level guidelines. **This file always stays at the project root, next to `CLAUDE.md`** — it is the single source of truth for the module document format.

When you need to create module guidelines, **copy this file** into the module folder as `CLAUDE.md` (or `AGENTS.md`) and fill in the sections below — e.g. `src/modules/users/CLAUDE.md`. Never rewrite the format from scratch and never copy an existing module's file as a base: copying this template is what keeps every sub-CLAUDE consistent.

## Rules for module files

- **Copy, don't recreate** — always start from this template so all module files share the same structure
- **Delete what you don't fill in** — a section that doesn't apply to the module must be removed from the copy; only filled-in sections stay
- **Only module-specific content** — business rules, local patterns, and constraints of this module
- **No project commands** — setup, dev, test, and lint live in the root `commands.md`
- **No global rules** — they live in the root `CLAUDE.md`; link to it instead of copying
- **Keep it short** — if the module grows complex, split into more focused docs (see `documentation-rules.md`)

---

> **Template:** fill in the sections below for each module. Delete any section you leave empty.

## Module Purpose

_What is this module responsible for? One paragraph, including its boundaries: what it owns and what it does not._

<!-- ex: The users module owns user accounts: registration, profile data, and deactivation. It does not handle authentication (see the auth module) or permissions (see the roles module). -->

## Business Rules

_The domain rules specific to this module._

<!-- ex:
- A user can have at most 3 active sessions
- Deactivating a user is a soft delete — the record stays for audit
- Email must be verified before the user can publish content
-->

## Local Patterns

_Patterns used inside this module that deviate from the global conventions — with short examples._

<!-- ex:
- All service functions return `Result<T, Error>` instead of throwing
- List endpoints always paginate with cursor-based pagination, never offset
-->

## Constraints & Gotchas

_What not to do in this module, known pitfalls, performance notes._

<!-- ex:
- Never query the sessions table directly — always go through `SessionService`
- The profile photo field is stored as a URL, never as base64
-->

## Key Files

_List the most important files of this module._

<!-- ex:
- `src/modules/users/users.service.ts` — business logic
- `src/modules/users/users.routes.ts` — HTTP handlers
- `src/modules/users/users.schema.ts` — input validation
-->

---

## Filled-in example

_A complete, minimal example of what a module file looks like after filling this template in (the "users" module):_

```markdown
# CLAUDE.md — users module

## Module Purpose

Owns user accounts: registration, profile data, and deactivation. Does not handle
authentication (see `../auth/CLAUDE.md`) or permissions (see `../roles/CLAUDE.md`).

## Business Rules

- A user can have at most 3 active sessions
- Deactivating a user is a soft delete — the record stays for audit
- Email must be verified before the user can publish content

## Constraints & Gotchas

- Never query the sessions table directly — always go through `SessionService`
- The profile photo field is stored as a URL, never as base64

## Key Files

- `users.service.ts` — business logic
- `users.routes.ts` — HTTP handlers
- `users.schema.ts` — input validation
```

Note: the example omits "Local Patterns" because it doesn't apply to this module — that's the "delete what you don't fill in" rule in action.
