# 06 — PR Workflow

## Purpose

Define how the team creates pull requests — naming, description structure, and the conventions that make PRs a useful knowledge artifact rather than just a merge mechanism.

A well-structured PR is easier to review, easier to discover later, and provides context that commits alone don't capture. This step establishes the team's PR conventions and provides a skill agents can use to create PRs that follow them.

This step builds on `commit-conventions` (step 04) — commit messages feed into PR description generation. It also connects to `changelog` (step 05) — notable changes surfaced in PRs should match changelog entries.

## What belongs here

Decisions about PR structure and workflow:

- PR title format (with or without ticket references, type prefixes, etc.)
- Description template (what sections, what level of detail)
- How to reference tickets and issues
- Which VCS platform and issue tracker the team uses (so skills can adapt)
- Review and merge conventions

**What does not belong here**: commit message format (that's `commit-conventions`), code style (that's `code-conventions`), or CI/CD pipeline config (that's tooling).

## Artifacts

| Artifact | Type | Description |
|---|---|---|
| [setup-pr-workflow](./skills/setup-pr-workflow/SKILL.md) | Skill | Interviews the team and generates `pr-conventions.md` — run once at project setup |
| [create-pr](./skills/create-pr/SKILL.md) | Skill | Creates well-structured PRs following the agreed conventions — use when a PR needs to be created |

## How to use

1. Run `setup-pr-workflow` with your team to define PR conventions
2. Copy `skills/create-pr/` into your project's skills directory
3. Load `create-pr` in any agent that creates pull requests

The `create-pr` skill reads `pr-conventions.md` and adapts its behavior to the team's VCS platform and issue tracker.
