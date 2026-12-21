# documentation-rules.md — DOCUMENTATION GUIDELINES

Guide for writing code documentation in this project. Simple rule, big payoff: documentation that humans **and** AI agents can read without special tools.

## The Rule: Use OKF

**All project documentation must be written in OKF (Open Knowledge Format).**

OKF is an open format for representing knowledge: a directory of Markdown files with YAML frontmatter. No proprietary tooling, no schema registry, no central authority. If you can `cat` a file, you can read it; if you can `git clone` a repo, you can ship it.

## What is OKF?

An OKF bundle is just a folder of Markdown files. Every file is a **concept document** — one unit of knowledge (an API, a module, a database table, a procedure, a runbook, a decision). Each document has two parts:

1. **YAML frontmatter** — structured metadata. The only mandatory field is `type`.
2. **Body** — standard Markdown (GFM). No custom syntax.

Two reserved filenames organize the bundle and must not be used for concept documents:

- `index.md` — lists the documents in its directory, with descriptions. Lets a reader (human or agent) see what's available before opening anything.
- `log.md` — chronological update history, newest entries first. Records what changed and when.

## Example: bundle structure

```
docs/
├── index.md          ← root listing
├── log.md            ← root update history
├── decisions/
│   ├── index.md
│   └── connection-pools.md
├── modules/
│   ├── index.md
│   ├── auth.md
│   └── payments.md
└── models/
    ├── index.md
    └── user.md
```

## Example: concept document

```markdown
---
type: Guide
title: Authentication flow
description: How login, token refresh, and session expiry work.
tags:
  - auth
  - security
timestamp: 2026-12-21T10:00:00Z
---

# Authentication flow

Explain the concept here, in plain Markdown.

- Link to other concepts with regular Markdown links (relative paths).
- Cite external sources that back a claim when relevant.
```

Frontmatter fields (only `type` is required):

| Field         | Purpose                                              |
| ------------- | ---------------------------------------------------- |
| `type`        | What kind of knowledge this is (e.g. `Guide`, `Log`) |
| `title`       | Human-readable name                                  |
| `description` | One sentence summary (used in indexes and previews)  |
| `tags`        | Short strings for cross-cutting categorization       |
| `timestamp`   | ISO 8601 datetime of the last significant change     |

## Technical Decisions

Every technical decision is recorded in `docs/decisions/`: sizing (instance, pool, limit), choice of a resource or service, deployment model, and any technical requirement someone could challenge.

- **One file per subject**, with `type: Decision` in the frontmatter
- **Required content:** date, what was decided, **the discarded options, and why** — a decision without its alternatives doesn't survive the first person who disagrees
- **Decision changed?** Revise the existing file, marking what changed and why — never create a second file on the same subject
- **Code comments and PR descriptions point to the decision**, they never replace it

## When to document

- **New module or layer** — create a concept document for it.
- **Technical decision** — record it in `docs/decisions/` (see **Technical Decisions**) and append to `log.md`.
- **Changed behavior** — update the affected document and append to `log.md`.

Keep documents short and focused: one concept per file. If a document grows beyond one topic, split it.

## What NOT to Do

- **Do not write documentation outside OKF** — no random `.txt`, no docs platform lock-in.
- **Do not create concept documents without a `type` in the frontmatter** — it's the only hard requirement, and it's what makes the file discoverable.
- **Do not use `index.md` or `log.md` for concept content** — they are reserved.
- **Do not duplicate knowledge** — link between documents instead of copying text.
- **Do not record a decision without the discarded options** — or only in a code comment or PR description.
