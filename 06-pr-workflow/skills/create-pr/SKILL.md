---
name: create-pr
description: Create a well-structured pull request following the team's PR conventions. Use this when changes are ready for review.
---

<create-pr>

# Create Pull Request

Create a pull request following the conventions in `pr-conventions.md`, located next to this skill file.

---

## Process

### 1. Read Conventions

Load `pr-conventions.md` to know:
- The team's VCS platform and CLI tool
- Title format and ticket reference style
- Description template
- Review and merge conventions

### 2. Analyze Changes

Before creating the PR:
- Run `git log` to review commits since branching from the base branch
- Run `git diff` against base branch to understand scope
- Identify the **purpose** of changes from commit messages and diff
- Look for non-trivial implementation details worth mentioning

### 3. Extract Ticket Reference

If a ticket URL or ID is provided:
- Extract the ticket identifier using the pattern defined in `pr-conventions.md`
- Format it according to the title convention (e.g. `[PROJ-123]`, `#123`)

If no ticket is provided but the conventions require one, ask.

### 4. Generate PR Content

**Title**: Follow the format in conventions. Keep it concise (< 72 chars).

**Description**: Use the team's template. Default to:

```markdown
## Why
<Business reason or problem being solved>
<Prioritize user-provided context over git analysis>

## What
<High-level summary of the solution>

## How (if non-trivial)
<Technical approaches worth noting>
- New patterns introduced
- Architecture decisions
- Breaking changes or migration steps
```

Focus on:
- **Why** over what — the diff shows what changed, the description explains why
- **User context first** — if the user explained the purpose, use their words
- **Non-obvious details** — only mention technical approaches that a reviewer wouldn't immediately see

Avoid:
- Line-by-line change descriptions
- Obvious implementation details ("added a function", "updated import")
- File paths unless relevant to understanding the change

### 5. Confirm Before Creating

Show the user the title and description. Wait for confirmation before creating the PR. If the user provides corrections or additional context, update accordingly.

### 6. Create the PR

Use the CLI tool from `pr-conventions.md` (e.g. `gh pr create`, `glab mr create`).

Apply any additional conventions:
- Draft status if appropriate
- Reviewers if specified
- Labels if applicable
- Base branch per project convention

---

## Defaults (when conventions file is missing or empty)

If no conventions are defined:
- Detect the VCS platform from git remotes
- Use `gh pr create` for GitHub, `glab mr create` for GitLab
- Title: clear, imperative summary of the change
- Description: Why/What/How template
- Ask for ticket reference if branch name contains a ticket-like pattern
- Target the default branch (`main` or `develop`)

---

## Pre-flight Checks

Before creating the PR, verify:
- Current branch is not the base branch
- There are commits to include
- Remote is accessible
- CLI tool is authenticated

If any check fails, inform the user with the specific issue and how to resolve it.

</create-pr>
