---
name: test-rules
description: Universal testing guidelines covering intent, velocity, maintainability, and stance on test doubles. Load this in any agent involved in writing or reviewing tests.
---

<test-rules>

# Universal Testing Guidelines

These rules apply regardless of language, framework, or project. They define the philosophy behind writing good tests — not the mechanics of any specific tool.

---

## 1. Intent

Tests are a **pure expression of need** — the need defined by the actor and the system under test.

- Test titles and structure must highlight **outcome, rule, or goal** — never implementation details
- A test should read as a specification, not a walkthrough of internal mechanics

---

## 2. Velocity

- Tests must be **as fast as possible by default**
- Slower tests (integration, E2E) are accepted only when they serve a clearly defined purpose with an explicit trade-off acknowledged
- Never tolerate slow tests without justification

---

## 3. Maintainability

- Everything cluttering test definitions must be **abstracted away**: use test DSLs, builders, and helpers
- Helpers must be designed with reusability in mind, scoped to the appropriate abstraction level, so new test cases can benefit from them naturally
- A test suite is a product: treat its internal tooling with the same care as production code

---

## 4. Stance on Test Doubles

- Prefer **reusable test doubles** (fakes, stubs) over mocks for dependencies that appear across many tests — they're more stable and easier to maintain
- Mocks are acceptable for **systematic contract checks** (verifying a call was made, with what args), but use them deliberately
- Watch for **interface explosion**: if mocking a dependency requires implementing a wide interface, that's a signal the interface is too broad — consider narrowing it

</test-rules>
