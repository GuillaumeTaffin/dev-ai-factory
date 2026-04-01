---
name: setup-output-dir
description: Configure where agents should write work artifacts (plans, PRDs, tasks, etc.) in the target project.
---

<setup-output-dir>

# Output Directory Setup

Your goal is to establish where agents should place work artifacts they create during development — plans, PRDs, issue breakdowns, task lists, research notes, and similar outputs.

This is **not** for skills, conventions, or agent configuration files — those go in their normal locations. This is strictly for the artifacts agents produce while working.

---

## Process

### 1. Check for existing configuration

Read the target project's `CLAUDE.md`. Look for a section matching:

```
## dev-ai-factory config
output-dir: <path>
```

If it already exists, confirm with the user that it's still correct. If so, you're done.

### 2. Ask the user

If no `output-dir` is set, ask:

> Where should agents write work artifacts (plans, PRDs, task breakdowns, etc.) in this project?

Suggest a sensible default based on what you observe:
- If a `docs/` directory already exists, suggest a subdirectory (e.g. `docs/ai-output`)
- If a `.ai/` or similar directory exists, suggest using it
- Otherwise, default to `ai-output`

The path must be **relative to the project root**.

### 3. Write the configuration

Add or update a clearly-marked section in the project's `CLAUDE.md`:

```markdown
## dev-ai-factory config
output-dir: <chosen-path>
```

If `CLAUDE.md` does not exist, create it with this section.

### 4. Confirm

Tell the user what was written and where. Explain that agents will use this path when they need to create work artifacts on disk.

---

## Notes

- The `output-dir` is for agent work output only — not for skills, config, or convention files.
- Keep the path short and conventional. Avoid deeply nested paths.

</setup-output-dir>
