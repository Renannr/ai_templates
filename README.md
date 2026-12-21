# ai_templates

Ready-to-use templates for AI coding agent guidelines — the `AGENTS.md` / `CLAUDE.md` files that tell AI agents how to work on your project.

Drop them in your repo root, fill in the project-specific sections, and your agent (Claude Code, Codex, Cursor, etc.) gets consistent rules on every session. Works for new projects and existing ones alike.

## General Idea

AI coding agents read project guidelines at the start of every session — but most teams write them ad hoc, and quality drifts from commit to commit. These templates standardize that with one canonical structure:

- **The root file is the source of truth** — `AGENTS.md` describes how the system works and is orchestrated, how demands (feat/fix/chore) arrive and are delivered, how to plan, and the global implementation rules.
- **Permanent behavior rules come first** — the immutable block (`Before You Start` + `Philosophy`) encodes how the agent should behave: KISS, minimal scope, honesty over plausible answers, ask instead of assume, commit and push only with authorization. It is never edited from project to project.
- **One responsibility per file** — git rules (`commit-rules.md`), commands (`commands.md`), documentation and decisions (`documentation-rules.md`), and environment (`environment.md`, optional) are auxiliary files that complement the root file, keeping it slim (200-line max).
- **Modules carry their own context** — each module folder gets its own `AGENTS.md` copied from `sub-claude.md`, holding that module's business rules and local patterns, so the agent reads the context closest to the code it touches.
- **Standards across the whole team** — the files are not just for agents: humans read the same guidelines, so the entire team follows the same conventions, patterns, and workflows. The codebase stays consistent regardless of who (or what) is writing it.
- **New and existing projects alike** — on a new project, fill the templates from day one; on an existing one, the top half applies as-is and the sections below the divider are filled in gradually as the team formalizes its conventions.

The goal: the agent gets the same reliable context in every session, and the whole team develops under one shared standard that stays coherent as the project grows.

## What's inside

| File                      | Purpose                                                                                                                                                     |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `AGENTS.md`               | Root guidelines: how the system works and is orchestrated, demand workflow (feat/fix/chore), planning, global implementation rules                          |
| `commands.md`             | Project commands: setup, dev, tests, lint, build                                                                                                            |
| `commit-rules.md`         | Git workflow: branches, Conventional Commits, push rules, and PR expectations                                                                               |
| `documentation-rules.md`  | How to write code documentation using OKF (Open Knowledge Format) and record technical decisions                                                            |
| `environment.md`          | Optional — environments, external tools, and accounts: what the agent may touch and what is read-only                                                      |
| `sub-claude.md`           | Blank module template — always stays at the root next to the guidelines file; agents copy it into module folders so every module file keeps the same pattern |

## How to use

1. **Copy** the root files into your project root: `AGENTS.md`, `CLAUDE.md` (contains only `@AGENTS.md`, so Claude Code loads the same file), `commands.md`, `commit-rules.md`, `documentation-rules.md`, and `environment.md` if the project uses external services.
2. **Read the top half** of the guidelines file — everything above the `---` divider is permanent rules that apply as-is (philosophy, scope discipline, when to stop and ask, commit authorization). The **immutable block** (`Before You Start` + `Philosophy`, between the markers) must never be edited in your project.
3. **Fill in the template sections** below the divider — architecture & orchestration, critical files, demand workflow, planning, implementation rules, naming conventions, security, anti-patterns. Each section has a commented example (`<!-- ex: ... -->`) to guide you.
4. **For each module**, copy `sub-claude.md` (which always stays at the root as the blank template) into the module folder as `AGENTS.md` (plus a `CLAUDE.md` containing only `@AGENTS.md`) and fill in the module's business rules and local patterns. Delete sections that don't apply. Module files never carry commands — those live in `commands.md`.
5. **Remove the divider and unused sections**, then delete the examples you don't need.
6. **Keep it short** — the root guidelines file has a 200-line max.

## Key ideas

- **Root = system + orchestration** — the root file describes how the system works, how demands arrive and are delivered, and the rules that apply to all code. Business rules live in modules.
- **Commands live in one place** — `commands.md` is the single source for setup/dev/test/lint commands; no module file repeats them.
- **Templates, not opinions** — placeholder sections with commented examples, so you adapt instead of inheriting someone else's stack decisions.
- **Agent behavior rules included** — KISS philosophy, "touch only what you need", honesty over plausible answers, ask instead of assume, and explicit authorization before `git commit` / `git push`. These live in the immutable block and are preserved as-is in every project.

## Languages

- Root: **English**
- [`pt-br/`](pt-br/): **Portuguese (BR)** — all files translated

## Suggested repo structure

```
your-project/
├── AGENTS.md              ← root guidelines
├── CLAUDE.md              ← only `@AGENTS.md`
├── commands.md            ← setup/dev/test/lint commands
├── commit-rules.md
├── documentation-rules.md
├── environment.md         ← optional: environments, tools, accounts
├── sub-claude.md          ← blank module template (stays at the root)
└── src/
    └── modules/
        └── users/
            ├── AGENTS.md  ← copy of sub-claude.md, filled in
            └── CLAUDE.md  ← only `@AGENTS.md`
```

## Author

**Renann Rodrigues** ([@Renannr](https://github.com/Renannr))
