# 02 — Test Rules

## Purpose

Define the universal testing philosophy loaded by any agent involved in writing or reviewing tests.

Like core-rules, these are language- and framework-agnostic — they encode testing philosophy, not tool preferences. They apply to any agent with a testing responsibility: a developer agent, a reviewer, a TDD coach.

## What belongs here

Rules that hold true across the vast majority of testing situations:

- What a test should express and how to title it
- Performance expectations for the test suite
- How to keep tests maintainable over time
- When and how to use test doubles

**What does not belong here**: framework-specific setup, language-specific patterns, or project-specific testing conventions. Those live in role or project-level artifacts.

## Artifacts

| Artifact | Type | Description |
|---|---|---|
| [test-rules](./skills/test-rules/SKILL.md) | Skill | Universal testing guidelines — intent, velocity, maintainability, and stance on test doubles |

## How to use

Copy `skills/test-rules/SKILL.md` into your project's skills directory. Load it in any agent that writes or reviews tests, alongside `core-rules`.
