# 00 — Bootstrap

## Purpose

Configure the foundational settings that all subsequent setup steps depend on. This is not a "layer" of team configuration — it's the prerequisite plumbing that makes the rest of the flow work.

Run this before any numbered step.

## What belongs here

Settings and paths that other steps need to function:

- Where generated artifacts should be written (`output-dir`)
- Any project-level config that the setup flow itself depends on

**What does not belong here**: team philosophy, coding rules, conventions, or workflow definitions. Those are steps.

## Artifacts

| Artifact | Type | Description |
|---|---|---|
| [setup-output-dir](./skills/setup-output-dir/SKILL.md) | Skill | Sets the `output-dir` property in the target project's CLAUDE.md |

## How to use

Run `setup-output-dir` once at the start of project setup. It will ask where artifacts should go and write the path to your project's `CLAUDE.md`. All subsequent steps read this path automatically.
