# environment.md — ENVIRONMENT, TOOLS, AND ACCOUNTS

What the agent may touch outside the code: environments, external tools, and accounts. How to run the project lives in `commands.md`; this file says what is allowed against everything else. **Optional** — delete it if the project uses no external service.

## Rules

- **Read by default.** Against external services (cloud, auth provider, remote database, git host), only read. Changes go through the project's official path (IaC, pipeline, admin panel) — never through an ad-hoc CLI command
- **Confirm the target before any command** against an external service: account, project, and environment. Never touch another product's resources or production without an explicit request
- **Expired session or missing permission** → ask the user to log in again. Never work around it with another credential
- **No secrets in this file** — no tokens, passwords, or keys. Only names, targets, and where each thing lives

---

> **Template:** fill in the sections below. Each one has a commented example (`<!-- ex: -->`); delete sections that don't apply.

## Environments

_List each environment: what it is, where it runs, and how deploys reach it._

<!-- ex:
- `local` — your machine; databases run via `docker compose` (see `commands.md`), apps run on the host
- `dev` — cloud account `<account>`; deployed on merge to `develop`
- `prod` — separate cloud account; deployed from `main` with manual approval
-->

## Tools and Accounts

_One entry per tool: what it is used for, how to log in, the correct target, and what is read-only._

<!-- ex:
- **Cloud CLI** — login with `<cli> login`; account `<account>`, region `<region>`. Read-only: infrastructure changes go through IaC
- **Auth provider** — project `<project>` only; the other projects in the account belong to other products — never change them
- **Git host** — PRs via `<cli> pr create`, always to `develop`
-->

## Pipeline Only

_What must never run locally because it belongs to the pipeline._

<!-- ex:
- IaC: locally only `fmt` and `validate`; `plan` runs on every PR, `apply` only in the pipeline with approval
- Database migrations on `dev`/`prod` run in the deploy, never from your machine
-->

## Where Things Live

_Pointers to the sources of truth for environment data — never copy the values here._

<!-- ex:
- Environment variables per service → `docs/env-matrix.md`
- Ports and local services → `README.md`
-->

## What NOT to Do

_List the environment-specific anti-patterns._

<!-- ex:
- **Do not run `apply` or any write command from your machine** — changes go through the pipeline
- **Do not create resources by hand in the console** — anything outside IaC is lost on the next apply
-->
