---
name: update-changelog
description: Update the project changelog following the team's agreed conventions. Use this when making changes that warrant a changelog entry.
---

<update-changelog>

# Update Changelog

When you make a change that warrants a changelog entry, update the project's changelog file following the conventions in `changelog-conventions.md`, located next to this skill file.

## Process

1. **Read the conventions** from `changelog-conventions.md` to know the format, criteria, and placement rules.
2. **Determine if the change qualifies** — check the "What Gets an Entry" criteria. Not every commit needs a changelog entry.
3. **Write the entry** — follow the agreed format. Focus on what changed from the user's or developer's perspective, not implementation details.
4. **Place it correctly** — typically under an "Unreleased" heading at the top, or as specified in the conventions.

## Defaults (when conventions file is missing or empty)

If no conventions are defined, use Keep a Changelog format:

- File: `CHANGELOG.md` at project root
- Group entries under: Added, Changed, Deprecated, Removed, Fixed, Security
- Maintain an `## [Unreleased]` section at the top
- Write entries as bullet points in past tense
- Only include user-facing changes

## What Makes a Good Entry

- **Audience-focused**: describe the impact, not the implementation
- **Concise**: one line per change, with enough context to understand it
- **Grouped**: related changes under the appropriate category
- **Linked**: reference the PR or issue when available

</update-changelog>
