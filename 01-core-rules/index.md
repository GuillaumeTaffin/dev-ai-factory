# 01 — Core Rules

## Purpose

Define the universal coding philosophy that **every agent loads by default**, regardless of role.

This is the baseline behavioral contract for the entire team. It is intentionally language- and framework-agnostic — it encodes design philosophy, not syntax preferences. Role-specific guidelines (testing agent, reviewer, architect...) layer on top of these rules but never replace them.

## What belongs here

Rules that are true in the vast majority of situations, for any agent, on any task:

- How to structure code and define boundaries
- When to abstract and when not to
- How to handle errors
- How to manage complexity
- Which paradigms to reach for and when

**What does not belong here**: anything specific to a role, a language, a framework, or a testing strategy. Those live in their own steps.

## Artifacts

| Artifact | Type | Description |
|---|---|---|
| [core-rules](./skills/core-rules/SKILL.md) | Skill | Universal coding guidelines — the default behavioral baseline for all agents |

## How to use

Copy `skills/core-rules/SKILL.md` into your project's skills directory. It will be loaded into every agent. Treat it as a starting point: deviate deliberately and document why when your context requires it.
