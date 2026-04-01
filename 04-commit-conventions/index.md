# 04 — Commit Conventions

## Purpose

Define how the team writes commit messages and structures commit history. Good commits make the git tree a navigable index — each entry has a clear purpose, a useful summary, and links to the artifacts and decisions it relates to.

This is not about enforcing a rigid format for its own sake. It's about making commits a reliable source of context: for reviewers, for future developers, and for automated tools (changelogs, release notes, bisecting).

## What belongs here

Decisions about commit structure that the team has agreed on:

- Message format (subject, body, footer conventions)
- Commit granularity — what constitutes a single commit
- How to reference tickets, issues, or artifacts
- How to signal the type and scope of a change
- Any team-specific conventions beyond standard practices

**What does not belong here**: PR workflow (that's a separate step), changelog generation (that builds on top of this), or code style (that's `code-conventions`).

## Artifacts

| Artifact | Type | Description |
|---|---|---|
| [setup-commit-conventions](./skills/setup-commit-conventions/SKILL.md) | Skill | Interviews the team and generates `commit-conventions.md` — run once at project setup |
| [commit-conventions](./skills/commit-conventions/SKILL.md) | Skill | Loads and applies the agreed commit conventions — load in every agent that commits code |

## How to use

1. Run `setup-commit-conventions` with your team to produce `commit-conventions.md`
2. Copy `skills/commit-conventions/` into your project's skills directory
3. Load `commit-conventions` in any agent that creates commits

Update `commit-conventions.md` directly as conventions evolve.
