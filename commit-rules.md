# commit-rules.md — GIT GUIDELINES

Project versioning rules. Following this guide ensures a clean history, reviewable PRs, and predictable deploys.

## Branch check before implementing

Check the current branch with `git branch --show-current`. If you are on `main`, `staging`, or `develop`, **do not start** — create a new branch:

- New feature → `feat/<name>`
- Bug fix → `fix/<name>`
- Technical/infra task → `chore/<name>`
- Refactor → `refactor/<name>`
- Documentation → `docs/<name>`
- Urgent production fix → `hotfix/<name>`

## Lint and tests before commit

> **⚠ Do not commit without running lint and tests.** Broken code pollutes history and blocks CI.

<!-- ex: npm run lint && npm run typecheck && npm run test -->

## When to commit

After completing the implementation and running lint and tests, suggest committing. Never execute without authorization.

> **⚠ NEVER run `git commit` unless asked.**

## When to push and open a PR

After everything is done, you may suggest the push. Never execute without explicit authorization.

> **⚠ NEVER run `git push` or open a PR unless asked and authorized.**

## Commits — Conventional Commits

Format: `<type>(<optional scope>): <short description>`

**Types:**

| Type       | When to use                                   |
| ---------- | --------------------------------------------- |
| `feat`     | new user-visible functionality                |
| `fix`      | bug fix                                       |
| `refactor` | code change without altering behavior         |
| `chore`    | maintenance tasks (deps, config, scripts)     |
| `docs`     | documentation only                            |
| `test`     | adding or fixing tests                        |
| `perf`     | performance improvement                       |
| `ci`       | changes to CI/CD pipelines                    |

**Rules:**

- English, imperative, no trailing period: `add`, `fix`, `remove` — not `added`, `fixes`
- Maximum 72 characters on the first line
- Scope identifies the module: `feat(auth):`, `fix(users):` or just `feat:`
- Breaking changes: `feat(api)!:` with details in the commit body

**Examples:**

```
feat(auth): add JWT refresh token rotation
fix(users): prevent duplicate email on signup
refactor(feed): extract pagination logic to helper
chore: update drizzle-orm to v0.30
```

Breaking change with body:

```
feat(payments)!: replace Stripe with Adyen

BREAKING CHANGE: PaymentIntent shape changed — see migration guide
```

## Branches

Inspired by Git Flow, with short naming:

```
main        ← production (always stable)
develop     ← feature integration
└── feat/<description>
└── fix/<description>
└── chore/<description>
└── refactor/<description>
└── docs/<description>
└── hotfix/<description>    ← urgent, straight from main
```

Naming: `kebab-case`, short and descriptive — `feat/user-avatar`, `fix/signup-validation`.

**Flow:**

1. Create the branch from `develop` (or `main` for hotfix)
2. Atomic commits — one subject per commit, always after lint and tests pass
3. Open a PR to `develop` when done

## Technical push rules

- **Never force-push to `main` or `develop`**
- Force-push on personal branches is allowed after rebase — use `--force-with-lease`
- Prefer rebase over merge to keep history linear: `git rebase develop`
- Push only when done — avoids rebasing a branch that is already on origin

## Pull Requests

_Fill in the project-specific rules._

### Size
_Define the expected maximum PR size._
<!-- ex: Ideally fewer than 400 lines. Larger PRs must be justified. -->

### Review
_Define how many approvals are required._
<!-- ex: Minimum 1 approval. PRs affecting auth or the database require 2. -->

### CI
_List the mandatory checks before merge._
<!-- ex: lint, typecheck, and tests must pass. -->

### Description
_Describe what a PR description should contain._
<!-- ex: What was done, why, and how to test. Screenshots for visual changes. -->

## What NOT to Do

- **Do not run `git commit` or `git push` without explicit authorization** — not even in sessions where authorization was given earlier
- **Do not commit directly to `main`, `staging`, or `develop`** — always via PR
- **Do not mix subjects in the same commit** — one commit, one responsibility
- **Do not use vague messages** — `fix bug`, `update`, `WIP` are not acceptable
- **Do not force-push to shared branches** — prefer `--force-with-lease` on personal branches
