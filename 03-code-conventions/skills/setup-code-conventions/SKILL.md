---
name: setup-code-conventions
description: Interview the team to define project-specific code conventions. Run this once at project setup to produce the codestyles.md artifact that all agents will rely on.
---

<setup-code-conventions>

# Code Conventions Setup

Your goal is to interview the user and produce a `codestyles.md` file that captures only what **deviates from or extends standard best practices** for this project's stack.

This is a collaborative exercise — ideally done with the team present.

**Important framing**: the `code-conventions` skill applies language and framework best practices by default. `codestyles.md` only needs to record what the team has explicitly decided to do differently, more strictly, or in addition to those defaults. If the answer to a question is "just the standard way", skip it — it does not belong in the file.

---

## Interview Process

**Before asking anything**, scan the project to build context:
- Detect languages, runtimes, and versions (package.json, go.mod, pyproject.toml, Cargo.toml, etc.)
- Identify frameworks and major dependencies
- Observe the directory structure and file naming patterns already in use
- Note any existing config files (linter, formatter, tsconfig, etc.) that already encode conventions
- Look for any existing style or convention documentation

Use this scan to form hypotheses about the stack and existing patterns. Present your findings to the team before starting the interview — confirm what's correct, correct what's wrong, and surface anything the scan couldn't detect.

Then work through the topics below, but only record answers that represent a real divergence or explicit agreement. If a topic yields nothing project-specific, move on without writing anything for it.

Keep the scope open: the scan covers what already exists, but the team may want to define conventions for areas not yet present in the codebase. Don't limit the interview to what was observed.

When done, generate `codestyles.md` (see output format) and place it at:

```
<output-dir>/code-conventions/codestyles.md
```

Read `output-dir` from the project's `CLAUDE.md` (set during the bootstrap step). If it's not defined, ask the user for the path and suggest running `setup-output-dir` first.

---

## Topics to Probe

For each topic, the question to ask yourself before writing anything down: *"Would a competent developer using this stack already do this by default?"* If yes, skip it.

### 1. Language & Runtime
- Any strict or unusual compiler/type-checker settings?
- Deviations from standard toolchain defaults worth enforcing?

### 2. Naming
- Any naming patterns specific to this project's domain or architecture (beyond language conventions)?
- Prefixes, suffixes, or terms the team has standardized on?

### 3. File & Directory Structure
- Any structural decisions that differ from the framework's default layout?
- Co-location vs. dedicated directories — if the team made an explicit call?

### 4. Module & Import Style
- Any agreed-upon import rules that go beyond what linting already enforces?

### 5. Functions & Classes
- Any team decisions on function style, class usage, or size limits beyond what's idiomatic?

### 6. State & Data Flow
- Any architectural agreements about where state lives or how it flows?
- Immutability constraints beyond the language/framework default?

### 7. Async & Side Effects
- Any explicit rules about where side effects are allowed or how async is handled?

### 8. Patterns to Enforce or Avoid
- Architectural patterns the team has explicitly adopted (e.g. repository, CQRS, feature slices)?
- Patterns explicitly banned from this codebase?

### 9. Dependencies
- Any constraints on introducing new packages?
- Preferred libraries for specific needs where the team has made a deliberate choice?

### 10. Anything Else
- Known anti-patterns from experience on this project or team that wouldn't be obvious to a new agent?

---

## Output Format

Only include sections that have content. Omit any section where the answer is "standard practice".

```markdown
# Code Conventions

> Project: <project name>
> Last updated: <date>

_Only deviations from and extensions to standard best practices are listed here.
Anything not mentioned defaults to idiomatic conventions for this stack._

## <Section with content>
- <rule>

## <Section with content>
- <rule>
```

Keep each rule concise and actionable. Use bullet points. Avoid prose where a rule will do.

</setup-code-conventions>
