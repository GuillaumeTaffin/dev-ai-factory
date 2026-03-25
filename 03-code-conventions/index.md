# 03 — Code Conventions

## Purpose

Define the project-specific coding conventions that all agents will apply when writing or reviewing code.

Unlike `core-rules`, which encodes universal philosophy, this step is entirely project-specific. It must be done with the team — the output is a shared artifact (`codestyles.md`) that becomes the authoritative reference for patterns, naming, structure, and anything else the team has agreed on.

## What belongs here

Only **deviations from and explicit extensions to standard best practices** for this project's stack. The `code-conventions` skill applies idiomatic defaults automatically — `codestyles.md` only captures what the team has consciously decided to do differently or in addition.

If a convention would be obvious to any competent developer using this stack, it does not belong here.

Examples of what does belong:
- A naming pattern specific to this project's domain
- An architectural constraint the team explicitly adopted
- A library chosen over the ecosystem default
- A pattern banned from this codebase for a specific reason

**What does not belong here**: universal philosophy (that's `core-rules`), testing strategy (that's `test-rules`), role-specific behavior, or anything already enforced by the linter or framework.

## Artifacts

| Artifact | Type | Description |
|---|---|---|
| [setup-code-conventions](./skills/setup-code-conventions/SKILL.md) | Skill | Interviews the team and generates `codestyles.md` — run once at project setup |
| [code-conventions](./skills/code-conventions/SKILL.md) | Skill | Loads `codestyles.md` and applies it — load in every agent that writes or reviews code |
| [codestyles.md](./skills/code-conventions/codestyles.md) | Artifact | The generated conventions document — edit directly to update team agreements |

## How to use

1. Run `setup-code-conventions` with your team to produce `codestyles.md`
2. Copy `skills/code-conventions/` (both `SKILL.md` and `codestyles.md`) into your project's skills directory
3. Load `code-conventions` in any agent that writes or reviews code, alongside `core-rules`

Update `codestyles.md` directly as conventions evolve — no need to re-run the setup interview for small changes.
