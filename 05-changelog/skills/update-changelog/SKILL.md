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

The `changelog-conventions.md` file is required. If it is missing, stop and ask the user to run `setup-changelog` first.

</update-changelog>
