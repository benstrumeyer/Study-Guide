---
title: "Property-Based & Fuzz Testing"
type: index
tags: [testing, property-based-testing, fuzzing, fast-check, hypothesis, quality-assurance]
---

# Property-Based & Fuzz Testing

Property-based testing replaces fixed input/output examples with universally-quantified claims — "for all inputs of this shape, this must hold" — and lets a generator throw thousands of random, structured, and adversarial inputs at the claim until it finds the one that breaks it. Fuzzing extends the same idea past pure functions, steering mutation with code-coverage feedback to find the crash you never thought to write a test case for. This guide runs from the first property test that catches a bug an entire example suite missed, through generator design, shrinking, the core property-pattern library, and stateful/model-based testing, up through coverage-guided fuzzing harnesses, CI operationalization, and designing an org-wide continuous fuzzing program.

## Map

- [Rubric](./rubric.md) — how to rate yourself 1-10 across the discipline's core skills
- [Concepts Ladder](./concepts.md) — the route from a single property test to an org-wide fuzzing program
- [Dictionary](./dictionary.md) — every term in this guide, defined

## Lessons

1. [Why Your Example Tests Keep Missing Bugs](./lessons/L01-why-examples-miss-bugs.md)
2. [Building Generators for Your Domain](./lessons/L02-building-domain-generators.md)
3. [Reading the Shrink: From Failure to Minimal Counterexample](./lessons/L03-reading-the-shrink.md)
4. [The Property Patterns Playbook](./lessons/L04-property-patterns-playbook.md)
5. [Testing Stateful Systems with Model-Based Properties](./lessons/L05-stateful-model-based-testing.md)
6. [From Random Inputs to Coverage-Guided Fuzzing](./lessons/L06-coverage-guided-fuzzing.md)
7. [Triaging Failures Into a Permanent Regression Suite](./lessons/L07-triage-to-regression-suite.md)
8. [Running Generative Tests in CI Without Losing Your Mind](./lessons/L08-generative-tests-in-ci.md)
9. [Finding the High-Value Boundary: APIs, Concurrency, and Security](./lessons/L09-high-value-fuzzing-targets.md)
10. [The Architect: Building a Continuous Fuzzing Program](./lessons/L10-continuous-fuzzing-program.md)
