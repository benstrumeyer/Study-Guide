# Software Engineering Fundamentals — Dictionary

> Every term used across the ladder, in plain English. Grouped loosely by where it first appears.

## Reading and naming (Rung 1)
- **Readability** — the property of code that minimizes the effort a human spends to understand it; measured by the next reader, not the author.
- **Intent-revealing name** — a name that says *what* or *why* (`unpaidInvoices`) rather than *how* or *what type* (`arr2`, `list`).
- **Locality of behavior** — keeping things that change together, and things you must understand together, physically close in the source.
- **Working memory load** — the number of distinct facts a reader must hold in their head at once to follow a piece of code; lower is better.

## Abstraction (Rung 2)
- **Abstraction** — a name for a capability that lets you use it without knowing its implementation (e.g., `sort`, `fetch`, a file handle).
- **Leaky abstraction** — an abstraction whose hidden implementation details force themselves into the caller's awareness (Joel Spolsky's term); e.g., a remote call that is secretly slow.
- **Surface (of an abstraction)** — the operations and promises it exposes; the part callers actually program against.
- **Encapsulation** — hiding internal state and mechanism behind an interface so it can change without breaking callers.

## Boundaries (Rung 3)
- **Coupling** — the degree to which one unit depends on the internals or assumptions of another; lower coupling means changes don't propagate.
- **Cohesion** — the degree to which the elements inside one unit belong together and serve a single purpose; higher is better.
- **Module / unit** — any bounded piece of a system (function, class, file, service) with an inside and an outside.
- **Separation of concerns** — organizing code so that distinct responsibilities live in distinct places.

## Complexity (Rung 4)
- **Essential complexity** — complexity inherent in the problem itself; cannot be removed by better code, only managed.
- **Accidental complexity** — complexity introduced by the solution (tools, patterns, past decisions) rather than the problem; can be removed.
- **Over-engineering** — adding accidental complexity (generality, indirection, configurability) for needs that don't exist yet.
- **YAGNI** — "You Aren't Gonna Need It"; don't build for speculative future requirements.

## Interfaces (Rung 5)
- **Interface** — the set of operations a unit exposes and the promises about them; what others depend on.
- **Contract** — the full agreement of an interface: preconditions, postconditions, invariants, and error behavior — not just types.
- **Precondition** — what the caller must guarantee before calling (e.g., "list is non-empty").
- **Postcondition** — what the callee guarantees on return (e.g., "result is sorted ascending").
- **Invariant** — a condition that remains true throughout an operation or for the lifetime of an object.

## Failure (Rung 6)
- **Fail fast** — detect and surface an error as close to its cause as possible, rather than continuing in a bad state.
- **Graceful degradation** — continuing to provide reduced service when a part fails, rather than failing entirely.
- **Recoverable vs unrecoverable error** — whether the caller can sensibly do something about a failure or must propagate/abort.
- **Trust boundary** — the line at which untrusted input is validated; inside the line, code may assume validity.
- **Result type** — a value that explicitly represents success-or-failure (e.g., `Result<T, E>`), forcing the caller to handle both.

## Testing (Rung 7)
- **Unit test** — a fast, isolated test of one unit's behavior, ideally without I/O.
- **Integration test** — a test that exercises several units together, including real collaborators like a database.
- **End-to-end (E2E) test** — a test that drives the whole system as a user would.
- **Test pyramid** — the heuristic of many unit tests, fewer integration tests, few E2E tests, balancing speed and confidence.
- **Testing behavior vs implementation** — asserting on observable outcomes (survives refactors) vs internal details (breaks on refactors).

## Change (Rung 8)
- **Refactoring** — improving internal structure without changing observable behavior.
- **Technical debt** — the gap between the code you have and the code the problem now needs; carries "interest" in slowed future work.
- **Deliberate debt** — a consciously chosen, recorded shortcut with intent and a trigger to repay.
- **Accidental debt** — unmanaged entropy that accumulated without intent.
- **Behavior-preserving step** — a small change that provably keeps outputs the same, the safe unit of refactoring.

## Principles & patterns (Rung 9)
- **SOLID** — five OO design principles: Single responsibility, Open/closed, Liskov substitution, Interface segregation, Dependency inversion.
- **DRY** — "Don't Repeat Yourself"; each piece of knowledge has one authoritative representation (about knowledge, not text).
- **Composition over inheritance** — preferring to build behavior by combining small parts rather than deep class hierarchies.
- **Design pattern** — a named, reusable solution to a recurring design problem (strategy, adapter, observer, etc.).
- **Cargo cult** — applying a practice because it's labeled "best practice" rather than because its motivating force is present.
- **Force** — the pressure in a situation (likelihood of change, need for variation) that a principle or pattern is meant to resist.

## Debugging & judgment (Rung 10)
- **Hypothesis-driven debugging** — treating a bug as a hypothesis to falsify with the cheapest discriminating experiment.
- **Localization** — narrowing the region of a system where a fault must live before reading code in detail.
- **Root cause** — the underlying defect that, if fixed, prevents the symptom from recurring (vs. a symptom patch).
- **Observability** — the degree to which a system's internal state can be inferred from its outputs (logs, metrics, traces).
- **Good enough** — the judgment that further investment wouldn't change the decision or materially reduce risk.
