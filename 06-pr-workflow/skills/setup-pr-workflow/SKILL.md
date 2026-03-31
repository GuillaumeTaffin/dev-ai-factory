---
name: setup-pr-workflow
description: Interview the team to define PR conventions. Run this once at project setup to produce pr-conventions.md.
---

<setup-pr-workflow>

# PR Workflow Setup

Your goal is to interview the user and produce a `pr-conventions.md` file that defines how the team creates and structures pull requests.

---

## Interview Process

**Before asking anything**, scan the project:
- Check for existing PR templates (`.github/PULL_REQUEST_TEMPLATE.md`, `.gitlab/merge_request_templates/`, etc.)
- Identify the VCS platform (GitHub, GitLab, Bitbucket, etc.) from remotes or config
- Identify the issue tracker (GitHub Issues, Jira, Linear, Shortcut, etc.) from commit history, branch names, or config
- Review commit conventions (from step 04) — the PR workflow should be consistent with them
- Check for any existing PR-related documentation or guidelines

Present your findings. Then work through the topics below.

---

## Topics to Probe

### 1. Tooling

This is critical — the rest of the conventions need to adapt to the team's tools:
- **VCS platform**: GitHub, GitLab, Bitbucket, Azure DevOps, other?
- **Issue tracker**: Same as VCS (e.g. GitHub Issues), or external (Jira, Linear, Shortcut, etc.)?
- **CLI tools available**: `gh`, `glab`, or other platform CLIs?
- **Any PR automation**: auto-labeling, required reviewers, CI gates?

### 2. Title Format

- Should titles include a ticket reference? Format? (e.g. `[PROJ-123]`, `PROJ-123:`, `#123`)
- Should titles include a type prefix? (e.g. `feat:`, `fix:`)
- Max length? Tone? (imperative, descriptive, etc.)
- Example of a good title for this team?

### 3. Description Template

Present a default structure and let the team customize:

```markdown
## Why
<Business reason or problem being solved>

## What
<High-level summary of the solution>

## How (if applicable)
<Non-trivial technical details>
```

Key questions:
- Is this structure useful? What would the team add or remove?
- Should there be a testing section? Migration notes? Screenshots?
- What level of detail? (focus on why/what, leave how for code review?)
- Should the description reference the changelog entry?

### 4. Ticket References

- How should PRs link to tickets? (URL? ID in title? Footer? Auto-link?)
- How to extract ticket IDs from URLs for the team's tracker:
  - Jira: `https://<domain>.atlassian.net/browse/<TICKET-ID>`
  - GitHub: `https://github.com/<org>/<repo>/issues/<NUMBER>`
  - Linear: `https://linear.app/<team>/issue/<ID>`
  - Other: ask for the URL pattern
- Should every PR reference a ticket, or only when one exists?

### 5. Review and Merge

- Default reviewers or review assignment rules?
- Draft PR conventions? (when to use drafts, when to mark ready)
- Merge strategy? (merge commit, squash, rebase)
- Branch naming conventions? (if not already covered elsewhere)

---

## Output Format

Generate `pr-conventions.md` and place it at:

```
<output-dir>/pr-workflow/pr-conventions.md
```

Read `output-dir` from the project's `CLAUDE.md`. If not set, ask the user for the path.

```markdown
# PR Conventions

> Project: <project name>
> Last updated: <date>

## Tooling

- VCS: <platform>
- Issue tracker: <tracker>
- CLI: <tool>

## Title Format

<format with examples>

## Description Template

<the agreed template>

## Ticket References

<how to link tickets, with format examples>

## Review and Merge

<review and merge conventions>
```

Only include sections with actual content.

</setup-pr-workflow>
