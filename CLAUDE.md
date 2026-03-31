# dev-ai-factory

An opinionated blueprint for bootstrapping AI-augmented development teams.

## What this repo is

Setting up a project with AI agents always involves the same process: defining roles, encoding conventions, configuring capabilities. This repo makes that process explicit and reusable — sensible defaults you fork and adapt per project.

## How steps are structured

The setup flow is defined in `index.md` at the root, which lists steps in order. Each step lives in its own numbered directory (e.g. `01-core-codestyle/`) and has its own `index.md` describing its purpose and artifacts.

Artifacts within each step are formatted as **coding agent skills**: `skills/<skill-name>/SKILL.md`. This makes them directly usable by any agent that supports the skill format — drop them into a project's skills directory and they're active.

When adding a new step:
- Create a `NN-<step-name>/` directory
- Place skills under `NN-<step-name>/skills/<skill-name>/SKILL.md`
- Add the step to `index.md` with a short description of its purpose

## Target project config

Setup skills write a property `output-dir` to the target project's `CLAUDE.md`. This tells all subsequent skills where to place generated artifacts. The format is:

```
## dev-ai-factory config
output-dir: <path-relative-to-project-root>
```

Skills that generate files should read `output-dir` from the target project's `CLAUDE.md` and use it as the base path. If it's not set, fall back to asking the user.
