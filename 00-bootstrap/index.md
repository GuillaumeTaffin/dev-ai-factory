# 00 — Bootstrap

## Purpose

Establish foundational team configuration that agents need before any workflow step runs. This is part of the team setup — it defines shared settings that shape how agents work in this project.

## What belongs here

Team-level settings that agents reference during their work:

- Where agents should write work artifacts (`output-dir`) — plans, PRDs, task breakdowns, research notes

**What does not belong here**: coding philosophy (that's `core-rules`), conventions, or workflow definitions. Those are steps.

## Artifacts

| Artifact | Type | Description |
|---|---|---|
| [setup-output-dir](./skills/setup-output-dir/SKILL.md) | Skill | Sets the `output-dir` property in the target project's CLAUDE.md |

## How to use

Run `setup-output-dir` once at the start of project setup. It will ask where agents should place work artifacts and write the path to your project's `CLAUDE.md`.
