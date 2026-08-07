---
title: "Property-Based & Fuzz Testing — Concepts Ladder"
type: concepts
tags: [testing, property-based-testing, fuzzing, concepts]
---

# Concepts Ladder

The route up, one rung at a time.

1. **Example-based vs. property-based testing** — The paradigm shift from fixed input/output pairs to universally-quantified claims: instead of asserting `f(2) == 4`, you assert "for all valid `x`, this always holds" and let a tool generate the inputs. This single reframing is the foundation everything else in this guide builds on.
2. **Properties and invariants** — A property is a claim about behavior that must hold for every input in a domain; an invariant is the specific condition being checked (sortedness, conservation of total, no negative balance). Learning to spot invariants in code you didn't write is the core skill this whole discipline trains.
3. **Generators/arbitraries** — The random-value factories (fast-check's `Arbitrary`, Hypothesis's `strategy`) that produce the inputs a property is checked against. Composing them well — mapping, filtering, and biasing toward edge cases — determines whether your properties test realistic data or noise.
4. **Shrinking** — When a randomly-generated input fails a property, shrinking automatically reduces it to the smallest, clearest counterexample that still fails, turning an unreadable random blob into a debuggable minimal case.
5. **Property pattern library** — A small set of reusable property shapes — round-trip, oracle/differential, metamorphic, idempotence/commutativity — that let you write a meaningful property for almost any function, even one with no obvious "expected output" to check against.
6. **Stateful / model-based testing** — Extends properties from pure functions to systems with state, by generating random sequences of commands and checking that a real stateful component and a simplified reference model stay in agreement after every step.
7. **Coverage-guided fuzzing** — Crosses from black-box property testing into fuzzing, where a feedback loop instruments the target so mutation is steered toward inputs that exercise new code paths, rather than blindly generating random bytes.
8. **Fuzzing harness design** — The engineering work of exposing a real target function or binary to a fuzzer's input loop and wiring in sanitizers (ASan/UBSan/MSan) so memory-safety and undefined-behavior bugs crash loudly instead of corrupting silently.
9. **Seed corpus, reproducibility, and crash triage/deduplication/minimization** — Once a fuzzer or property test finds failures, they need a seed corpus to grow from, a recorded seed for deterministic replay, and a triage workflow that dedups and minimizes raw crashes into root-caused bugs.
10. **CI integration** — Operationalizing generative tests means time-boxing property runs as a PR gate, persisting fuzz corpora across nightly runs, and setting a flakiness budget so inherent randomness doesn't erode trust in CI signal.
11. **Domain-specific application** — Properties and fuzzing pay off most at specific high-value boundaries — parsers, APIs, concurrency, security boundaries, and migrations — and part of the skill is judging which boundary to target first.
12. **Org-level rollout** — At scale, this becomes a portfolio decision: a phased continuous-fuzzing program, build-vs-buy tooling choices, adoption strategy, and an ROI narrative that gets the investment funded and sustained.
