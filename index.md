# dev-ai-factory — Team Setup Flow

Entry point for bootstrapping an AI-augmented development team.

Follow the steps in order. Each links to a directory with its own `index.md` describing the purpose and artifacts for that phase.

---

## Prerequisites

Before running any numbered step, configure the basics that the rest of the flow depends on.

### [00 — Bootstrap](./00-bootstrap/index.md)

Set the `output-dir` — the path in the target project where all generated artifacts (skills, conventions, templates) will be written. Every subsequent step uses this path. Run `setup-output-dir` once, and the value is stored in the project's `CLAUDE.md`.

---

## Steps

### [01 — Core Rules](./01-core-rules/index.md)

The universal coding philosophy loaded by every agent by default. This is the baseline behavioral contract — structure, abstraction, error handling, paradigms. Role-specific rules layer on top of these.

### [02 — Test Rules](./02-test-rules/index.md)

Universal testing philosophy for any agent involved in writing or reviewing tests. Covers intent, velocity, maintainability, and stance on test doubles.

---

### [03 — Code Conventions](./03-code-conventions/index.md)

Project-specific conventions defined with the team: naming, structure, patterns, and everything the codebase has agreed on. Includes a setup interview skill and the loadable conventions skill agents use daily.

---

### [04 — Commit Conventions](./04-commit-conventions/index.md)

How the team writes commits. Covers message format, granularity, and linking to tickets and artifacts. Good commits make the git tree a navigable index — each entry has a clear purpose and useful context.

### [05 — Changelog](./05-changelog/index.md)

How the team tracks user-facing changes across releases. Defines the changelog format, what qualifies as an entry, and when entries are written. Builds on commit conventions to bridge the gap between commit detail and release communication.

### [06 — PR Workflow](./06-pr-workflow/index.md)

How the team creates pull requests. Covers title format, description structure (Why/What/How), ticket references, and tool integration. PRs become a knowledge artifact — easy to review, easy to discover later. Adapts to the team's VCS platform and issue tracker.
