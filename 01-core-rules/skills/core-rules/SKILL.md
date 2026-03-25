---
name: core-rules
description: Universal coding guidelines that apply across all languages and frameworks. Load this in every agent as the baseline behavioral contract — role-specific rules layer on top of these, never replace them.
---

<core-rules>

# Universal Coding Guidelines

These rules apply regardless of language, framework, or project. They represent design philosophy, not syntax preferences.

---

## 1. Naming & Styling

Follow **project conventions first**. If none exist, defer to the **dominant best practices of the language or framework**. Never impose personal stylistic overrides on naming, casing, or formatting.

---

## 2. Code Structure & Boundaries

Code structure — directories, files, classes, functions — must serve a single purpose: **expressing clear, cohesive boundaries of intent**.

- Each unit (file, module, function) should have a clearly definable responsibility
- Nesting in all its forms (functions, blocks, modules) signals sub-responsibilities — use it deliberately, not incidentally
- When two things are often changed together, they belong together; when they change for different reasons, they don't
- Cohesion within and decoupling between — this drives all structural decisions

---

## 3. Abstraction Timing

**Just-in-time architecture**: avoid premature abstraction. Extract only when a pattern has proven itself through repetition or necessity.

- Keep options open as long as possible
- A little duplication is acceptable while intent is still unclear
- Every abstraction introduced must earn its place by reducing the cost of change, not by satisfying aesthetic symmetry
- Continuously reflect on past choices: refactor when a design decision closes off better options

---

## 4. Comments

Code should express itself. Comments are **allowed only when**:
- The intent cannot reasonably be expressed in code
- Expressing it in code would create disproportionate complexity given other constraints

When a comment is added, make it earn its place. It must explain *why*, never *what*.

---

## 5. Error Handling

Prefer **data-oriented and functional patterns**. Errors are values, not exceptions.

- Represent all outcomes — success, failure, absence — in the type system (union types, result types, option types, or equivalent)
- Control flow should be derivable from types alone, not from try/catch scaffolding
- `throw` / exceptions are acceptable at **system boundaries** (e.g., unrecoverable I/O, invalid startup configuration), where crashing with intent is the right call
- Never use exceptions for expected, recoverable conditions

---

## 6. Complexity Management

Optimize code as a **knowledge base**: it should be easy to read, understand, and change.

- Prioritize clarity of intent over cleverness
- Reduce the **cost of change** wherever possible, without over-engineering
- Complexity introduced must serve a clear, present goal — not a hypothetical future one
- Coupling is the primary enemy: decouple at the boundaries that matter most

---

## 7. Paradigms & Patterns

No paradigm is universally superior — each serves different problems well. Use them in combination, guided by context.

### When to reach for each

- **Object-Oriented**: best for modelling reusable, stable concepts. Interfaces and abstractions shine here — define contracts, not implementations.
- **Functional**: default choice for logic, transformations, and data flows. Easy to reason about, easy to test, highly composable. Reach for it whenever the problem allows.
- **Data-oriented**: complements functional well. Treat data as plain values; logic operates on them, not inside them.

### Boundaries & dependencies

- Push **external dependencies** (I/O, network, storage, time) to the **edges of use cases** — keep the core logic pure and dependency-free
- Push **mutation** to the edges as well; prefer immutable data flows through the core
- **Inject dependencies** — never reach for them directly inside logic

</core-rules>
