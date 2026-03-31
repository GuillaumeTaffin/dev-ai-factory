---
name: setup-output-dir
description: Configure where generated artifacts will be written in the target project. Run this before any other setup step.
---

<setup-output-dir>

# Output Directory Setup

Your goal is to establish where dev-ai-factory artifacts (skills, conventions, templates) will be written in the target project.

This is the first thing to configure — every subsequent setup step depends on it.

---

## Process

### 1. Check for existing configuration

Read the target project's `CLAUDE.md` (or equivalent agent config file). Look for a line matching:

```
output-dir: <path>
```

If it already exists, confirm with the user that it's still correct. If so, you're done.

### 2. Ask the user

If no `output-dir` is set, ask:

> Where should generated artifacts (skills, conventions, templates) be placed in this project?

Suggest a sensible default based on what you observe:
- If a `.claude/` or `.ai/` directory already exists, suggest using it (e.g. `.claude/skills`)
- If the project uses a `docs/` or `config/` pattern, suggest something consistent
- Otherwise, default to `.ai/skills`

The path must be **relative to the project root**.

### 3. Write the configuration

Add or update a clearly-marked section in the project's `CLAUDE.md`:

```markdown
## dev-ai-factory config
output-dir: <chosen-path>
```

If `CLAUDE.md` does not exist, create it with this section.

### 4. Confirm

Tell the user what was written and where. Explain that subsequent setup steps will use this path as the base directory for all generated artifacts.

---

## Notes

- The `output-dir` is the root for all generated artifacts. Individual steps may create subdirectories within it (e.g. `<output-dir>/code-conventions/`, `<output-dir>/commit-conventions/`).
- Keep the path short and conventional. Avoid deeply nested paths.
- This property is read by other setup skills — if it's missing, they will fall back to asking the user directly.

</setup-output-dir>
