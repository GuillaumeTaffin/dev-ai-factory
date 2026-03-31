---
name: setup-changelog
description: Interview the team to define changelog management conventions. Run this once at project setup to produce changelog-conventions.md.
---

<setup-changelog>

# Changelog Setup

Your goal is to interview the user and produce a `changelog-conventions.md` file that defines how the team manages its changelog.

---

## Interview Process

**Before asking anything**, scan the project:
- Look for an existing changelog file (`CHANGELOG.md`, `CHANGES.md`, `HISTORY.md`, `changelog.md`)
- Check if the project uses release tooling (`release-please`, `semantic-release`, `standard-version`, `changesets`, etc.)
- Review commit conventions (from step 04) — do they already encode change types usable for changelog generation?
- Check for any existing release notes or versioning strategy

Present your findings. Then work through the topics below.

---

## Topics to Probe

### 1. Format

Present common options:
- **Keep a Changelog** (`keepachangelog.com`) — human-written, grouped by Added/Changed/Deprecated/Removed/Fixed/Security
- **Conventional Changelog** — auto-generated from conventional commits
- **Custom** — the team has their own format

Key questions:
- Who reads the changelog? (End users? Developers? Both?)
- Should it be human-curated or auto-generated from commits?
- If curated: should agents draft entries, or only humans write them?

### 2. What Gets an Entry

- Only user-facing changes? Or internal refactors and dev tooling too?
- What's the threshold? (Every fix? Only notable ones?)
- Should breaking changes be highlighted specially?

### 3. When Entries Are Written

- At commit time (as part of the commit)?
- At PR time (added to the PR)?
- At release time (batched and written before tagging)?
- Continuously in an "Unreleased" section?

### 4. Versioning Connection

- Does the project use semantic versioning?
- Should the changelog drive version bumps? (e.g. a "breaking" entry → major bump)
- How are releases tagged? (git tags, GitHub releases, both?)

### 5. Tooling

- Any existing changelog automation?
- Should agents run changelog tools, or just update the file manually?

---

## Output Format

Generate `changelog-conventions.md` and place it at:

```
<output-dir>/changelog/changelog-conventions.md
```

Read `output-dir` from the project's `CLAUDE.md`. If not set, ask the user for the path.

```markdown
# Changelog Conventions

> Project: <project name>
> Last updated: <date>

## Format

<the agreed format>

## What Gets an Entry

<criteria for changelog-worthy changes>

## When to Update

<when entries are written>

## Example Entry

<a concrete example following the conventions>
```

Only include sections with actual content.

</setup-changelog>
