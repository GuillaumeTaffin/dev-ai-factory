---
name: setup-commit-conventions
description: Interview the team to define commit message conventions. Run this once at project setup to produce the commit-conventions.md artifact.
---

<setup-commit-conventions>

# Commit Conventions Setup

Your goal is to interview the user and produce a `commit-conventions.md` file that encodes how the team writes commits.

The output should be concise and actionable — agents will read it before every commit.

---

## Interview Process

**Before asking anything**, scan the project:
- Read recent git history (`git log --oneline -30`) to observe existing patterns
- Check for any existing commit convention config (`.commitlintrc`, `commitlint.config.js`, `.czrc`, etc.)
- Look for mentions of commit conventions in existing docs or CLAUDE.md
- Identify the ticket/issue tracking system in use (GitHub Issues, Jira, Linear, etc.)

Present your findings. Confirm what's intentional, correct what's accidental.

Then work through the topics below. Only record decisions that represent a real team agreement — skip anything the team is happy to leave to individual judgment.

---

## Topics to Probe

### 1. Message Format

Most teams benefit from a structured format. Present common options and let the team choose:

- **Conventional Commits** (`type(scope): description`) — widely adopted, tooling-friendly
- **Prefixed** (`[type] description` or `type: description`) — lighter structure
- **Freeform with guidelines** — no enforced format, but agreed principles
- **Custom** — the team has their own format

Key questions:
- Should the subject line have a type prefix? Which types? (feat, fix, refactor, docs, test, chore, etc.)
- Should scope be included? Required or optional?
- Max subject line length?
- Should the body be required, encouraged, or optional?
- Footer conventions (breaking changes, ticket references)?

### 2. Commit Granularity

- What constitutes a single commit? (One logical change? One file? One feature?)
- Should refactoring be in separate commits from feature work?
- How should work-in-progress be handled? (Squash before PR? Keep granular?)

### 3. Linking and References

- How should commits reference tickets/issues? (`Fixes #123`, `[PROJ-456]`, footer reference?)
- Should every commit reference a ticket, or only when relevant?
- Are there other artifacts commits should link to? (Design docs, ADRs, etc.)

### 4. The Git Tree as an Index

- Does the team want commits to be a reliable historical record? (If yes: no squash-all, meaningful messages)
- Any conventions for merge vs. rebase workflow?
- Should commit messages help with `git bisect`? (Implies: each commit should be a working state)

### 5. Tooling

- Any commit linting in CI? (commitlint, etc.)
- Pre-commit hooks for message validation?
- Should the conventions be enforceable by tooling, or advisory?

---

## Output Format

Generate `commit-conventions.md` and place it at:

```
<output-dir>/commit-conventions/commit-conventions.md
```

Read `output-dir` from the project's `CLAUDE.md`. If not set, ask the user for the path.

```markdown
# Commit Conventions

> Project: <project name>
> Last updated: <date>

## Format

<the agreed format, with examples>

## Granularity

<rules about what goes in a single commit>

## References

<how to link tickets, issues, artifacts>

## Examples

### Good commits
<2-3 real examples following the conventions>

### Avoid
<1-2 counter-examples showing what not to do>
```

Only include sections with actual content. Keep rules concise and actionable.

</setup-commit-conventions>
