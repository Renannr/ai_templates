# sub-claude.md — MODULE TEMPLATE

Blank template for module-level guidelines. **This file always stays at the project root, next to `AGENTS.md`** — it is the single source of truth for the module file format.

To create a module file, **copy this file** into the module folder as `AGENTS.md`, fill in the sections below, and add a `CLAUDE.md` next to it containing only `@AGENTS.md` — e.g. `src/modules/users/AGENTS.md`. Never rewrite the format from scratch and never copy an existing module's file as a base.

## Rules for module files

> **A module file is a rule, not documentation.** It states the patterns to follow and what not to do in that folder — never what the code does, which changes at every refactor. If a line only describes a file or a function, delete it.

- **Copy, don't recreate** — always start from this template so all module files share the same structure
- **Delete what you don't fill in** — only filled-in sections stay in the copy
- **Only module-specific content** — no global rules (link to the root `AGENTS.md` instead) and no project commands (they live in `commands.md`)
- **Same writing rules as the root file** — rules, not stories; no code blocks except short terminal commands; 200 lines max
- **Examples and the *why*** → a document in `docs/` (see `documentation-rules.md`); here only the rule and a one-line pointer
- **Register it** in the module files list of the root `AGENTS.md`
- **Too big?** Move the rules of a subfolder into its own module file (e.g. `integrations/redis/AGENTS.md`)

---

> **Template:** fill in the sections below for each module. Delete any section you leave empty.

# <folder>/ — <role in a few words>

_One line on the boundaries: what this module owns and what it does not._

<!-- ex:
# users/ — user accounts

Owns registration, profile data, and deactivation. Does not handle authentication (see `../auth/AGENTS.md`) or permissions (see `../roles/AGENTS.md`).
-->

## Business Rules

_The domain rules specific to this module._

<!-- ex:
- A user can have at most 3 active sessions
- Deactivating a user is a soft delete — the record stays for audit
- Email must be verified before the user can publish content
-->

## Local Patterns

_Patterns used inside this module that deviate from the global conventions._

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

## Entry Points

_Only the 1-3 files where work in this module starts — one line each, with the role, never the contents. Do not list every file._

<!-- ex:
- `users.routes.ts` — HTTP entry, delegates to the service
- `users.service.ts` — business rules
-->
