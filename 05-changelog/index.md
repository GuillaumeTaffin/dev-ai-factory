# 05 — Changelog

## Purpose

Define how the team tracks user-facing changes across releases. A well-maintained changelog bridges the gap between commit-level detail and release-level communication — it tells stakeholders what changed and why it matters, without requiring them to read git history.

This step builds on `commit-conventions` (step 04). If commits are structured consistently, changelog entries can be derived from them — but the team still decides the format, audience, and level of detail.

## What belongs here

Decisions about changelog management:

- Format and structure (Keep a Changelog, Conventional Changelog, custom)
- What qualifies as a changelog entry (user-facing changes only? internal too?)
- When entries are written (at commit time? at PR time? at release time?)
- Who is the audience (end users? developers? both?)
- How the changelog relates to release notes

**What does not belong here**: commit message format (that's `commit-conventions`), PR descriptions (that's `pr-workflow`), or release automation (that's a tooling concern).

## Artifacts

| Artifact | Type | Description |
|---|---|---|
| [setup-changelog](./skills/setup-changelog/SKILL.md) | Skill | Interviews the team and generates `changelog-conventions.md` — run once at project setup |
| [update-changelog](./skills/update-changelog/SKILL.md) | Skill | Updates the changelog following the agreed conventions — use when making notable changes |

## How to use

1. Run `setup-changelog` with your team to define the changelog strategy
2. Copy `skills/update-changelog/` into your project's skills directory
3. Load `update-changelog` in any agent that ships user-facing changes

The `update-changelog` skill reads conventions from `changelog-conventions.md` and applies them when updating the project's changelog file.
