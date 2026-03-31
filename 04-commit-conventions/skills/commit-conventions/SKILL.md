---
name: commit-conventions
description: Apply the team's commit conventions when creating commits. Load this in any agent that commits code.
---

<commit-conventions>

# Commit Conventions

When creating a commit, follow the conventions defined in `commit-conventions.md`, located next to this skill file.

That file records the team's explicit agreements about:
- **Message format** — structure, types, scopes, line lengths
- **Granularity** — what constitutes a single commit
- **References** — how to link tickets, issues, and artifacts

Apply these conventions to every commit you create. When in doubt, favor clarity and purpose over mechanical compliance — the goal is a git history that's useful to read, not just syntactically correct.

If `commit-conventions.md` is empty or missing, fall back to these defaults:
- Write a clear, imperative subject line (< 72 chars)
- Separate subject from body with a blank line
- Use the body to explain **why**, not what
- Reference related tickets or issues when applicable
- One logical change per commit

</commit-conventions>
