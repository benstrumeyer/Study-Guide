---
title: "Property-Based & Fuzz Testing — Design"
type: design
tags: [testing, property-based-testing, fuzzing, design]
---

# Design: Property-Based & Fuzz Testing

Slug: `property-based-fuzz-testing` · Cluster: `testing`

Scope: generative testing (fast-check/Hypothesis), invariants and properties, shrinking, coverage-guided fuzzing, finding the bug you did not think to write a case for.

## Concepts Ladder

1. example-based-vs-property-based-testing
2. properties-and-invariants
3. generators-and-arbitraries
4. shrinking
5. property-pattern-library
6. stateful-model-based-testing
7. coverage-guided-fuzzing
8. fuzzing-harness-design
9. seed-corpus-reproducibility-and-crash-triage
10. ci-integration
11. domain-specific-application
12. org-level-rollout

## Lesson Table

| # | Title | One-line | Teaches |
|---|---|---|---|
| 1 | Why Your Example Tests Keep Missing Bugs | Introduces property-based thinking via a bug a full example-test suite missed that one property test catches immediately. | example-based-vs-property-based-testing, properties-and-invariants, generators-and-arbitraries (intro) |
| 2 | Building Generators for Your Domain | Moves from built-in arbitraries to hand-composed generators that produce realistic, structured, edge-case-rich domain data. | generators-and-arbitraries, composing/mapping/filtering generators, custom generator design, edge-case biasing |
| 3 | Reading the Shrink: From Failure to Minimal Counterexample | Teaches what shrinking does, why generator design determines shrink quality, and how to read a shrunk failure like a debugger. | shrinking, minimal counterexample, shrink-friendly generator design, seed reproducibility |
| 4 | The Property Patterns Playbook | Catalogs round-trip, invariant, oracle/differential, metamorphic, idempotence/commutativity and applies several to one real function. | property-pattern-library, round-trip property, oracle/differential testing, metamorphic testing, idempotence and commutativity |
| 5 | Testing Stateful Systems with Model-Based Properties | Extends properties from pure functions to stateful systems by checking random command sequences against a simplified reference model. | stateful/model-based testing, command pattern, state machine testing, properties and invariants (stateful) |
| 6 | From Random Inputs to Coverage-Guided Fuzzing | Crosses from black-box property testing into coverage-guided fuzzing, where mutation is steered by which code paths new inputs exercise. | coverage-guided fuzzing, mutation-based fuzzing, fuzzing harness design, seed corpus |
| 7 | Triaging Failures Into a Permanent Regression Suite | Converts one-off property/fuzzer findings into deduplicated, minimized, permanently-replayed regression cases. | crash triage and deduplication, minimization, regression corpus, seed reproducibility |
| 8 | Running Generative Tests in CI Without Losing Your Mind | Operationalizes property and fuzz tests in CI — bounding runtime, persisting corpora across runs, separating true failures from flakiness. | ci integration for generative tests, corpus persistence, time-boxed fuzzing, flakiness budget |
| 9 | Finding the High-Value Boundary: APIs, Concurrency, and Security | Applies property and fuzz testing where it earns the most ROI — trust boundaries, concurrent data structures, API contracts, migrations. | security fuzzing at trust boundaries, concurrency property testing, API contract fuzzing, domain-specific property design |
| 10 | The Architect: Building a Continuous Fuzzing Program | Designs the org-level rollout — which modules require properties, build-vs-buy fuzzing infra, continuous fuzzing campaigns, the ROI narrative. | continuous fuzzing programs, org rollout and adoption strategy, property-testing standards/gating, build vs buy for fuzzing infra |

## Rubric Dimensions

1. Property identification — spotting invariants/properties in unfamiliar code, not just obvious round-trips
2. Generator design — building composable, realistic, edge-case-biased generators for complex domain types
3. Shrinking literacy — reading shrunk counterexamples and designing generators that shrink well
4. Property pattern fluency — command of round-trip, oracle, metamorphic, invariant, and idempotence patterns
5. Stateful/model-based testing — modeling a stateful system and writing valid command sequences
6. Fuzzing harness construction — exposing a target to a coverage-guided fuzzer correctly
7. Crash/failure triage — deduplicating, minimizing, and root-causing fuzzer findings
8. CI/operational integration — running generative tests in CI without flakiness or runaway time
9. Security/boundary judgment — identifying which trust boundaries are worth fuzzing first
10. Debugging from a failing property — turning a minimal counterexample into a root-cause fix
11. ROI/adoption narrative — justifying and phasing an org-wide property/fuzz rollout
12. Tooling breadth — fluency across fast-check/Hypothesis/QuickCheck and libFuzzer/AFL/cargo-fuzz style tools

## Crosslinks to Existing Corpus Guides

- testing-strategy
- tdd
- writing-good-tests
- integration-e2e-testing
- testing-in-ci
- quality-assurance
- software-quality-metrics
- debugging
- concurrency
- distributed-systems
- threat-modeling
- owasp-top-10
- api-design
- database-internals
- code-review
- cicd-pipelines
- risk-management
- domain-driven-design
- golang
- python
- javascript
- typescript
