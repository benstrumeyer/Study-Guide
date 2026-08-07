---
title: "Property-Based & Fuzz Testing — Dictionary"
type: dictionary
tags: [testing, property-based-testing, fuzzing, dictionary]
---

# Dictionary

**Arbitrary / generator** — A composable object that describes how to produce random, well-typed values in a property-testing tool (fast-check calls it an `Arbitrary`, Hypothesis a `strategy`). It's both a value factory and the thing a shrinker knows how to reduce.

**Property** — A universally-quantified claim about behavior ("for all inputs matching this shape, this must hold") that a test framework checks by generating many inputs and asserting the claim on each, rather than checking one fixed example.

**Invariant** — A condition that must remain true across an operation or a sequence of operations (e.g. "the list stays sorted," "total balance never goes negative"). Invariants are what most properties are built to assert.

**Shrinking** — The automatic process of reducing a randomly-generated failing input down to the smallest, simplest input that still reproduces the failure, so a human can read the counterexample instead of a large random blob.

**Minimal counterexample** — The smallest input a shrinker was able to produce that still fails the property. A well-designed generator shrinks toward inputs that are both small and semantically meaningful.

**Seed (PRNG seed / reproducibility)** — The number that initializes a property or fuzz test's random generator; recording the seed of a failing run lets you replay the exact same sequence of inputs deterministically later.

**Seed corpus** — The starting set of example inputs a coverage-guided fuzzer mutates from. A good seed corpus (real-world samples, boundary cases) dramatically speeds up how fast the fuzzer reaches new code paths.

**Coverage-guided fuzzing** — Fuzzing where a feedback loop instruments the target so the fuzzer can tell which new code paths an input exercised, and preferentially mutates inputs that found new coverage (as in AFL, libFuzzer).

**Mutation-based fuzzing** — Generating new fuzz inputs by applying small random mutations (bit flips, byte insertions, splices) to existing seed-corpus inputs, as opposed to generating inputs from scratch via a grammar.

**Fuzzing harness** — The thin wrapper function that exposes a target function, parser, or binary to a fuzzer's input-feeding loop, translating raw fuzzer bytes into the call the target expects.

**Sanitizer (ASan/UBSan/MSan)** — Compiler-inserted runtime instrumentation (AddressSanitizer, UndefinedBehaviorSanitizer, MemorySanitizer) that turns memory-safety and undefined-behavior bugs into loud, immediate crashes instead of silent corruption, making fuzzing far more effective at finding them.

**Oracle / differential testing** — A property pattern that checks a system's output against a second, independent source of truth (a reference implementation, an older version, a simpler brute-force algorithm) rather than against a hand-written expected value.

**Metamorphic testing** — A property pattern that checks a relationship between the outputs of two related inputs (e.g. "sorting a list twice gives the same result as sorting it once") when there's no independent oracle available to check absolute correctness.

**Round-trip property** — A property asserting that encoding then decoding (or serializing then deserializing) a value returns the original value unchanged; one of the most broadly applicable and highest-value property patterns.

**Idempotence** — A property asserting that applying an operation twice produces the same result as applying it once (e.g. `dedupe(dedupe(x)) == dedupe(x)`).

**Commutativity / associativity property** — Properties asserting that operation order doesn't affect the result: commutativity checks `f(a, b) == f(b, a)`; associativity checks that grouping order doesn't matter.

**Stateful / model-based testing** — Testing that generates random sequences of commands against a real stateful system and a simplified reference model in parallel, then asserts their observable state stays in agreement after every command.

**Command pattern (fast-check commands / RuleBasedStateMachine)** — The structure used to write stateful/model-based tests: each command declares its preconditions, how it mutates the real system, how it mutates the model, and what postcondition to check afterward.

**Flaky test / flakiness budget** — A flaky test passes or fails nondeterministically on the same code; a flakiness budget is an explicit policy (iteration count, time box, allowed retries) that keeps generative tests' inherent randomness from eroding trust in CI signal.

**Crash deduplication** — Grouping many raw fuzzer-found crashes by root cause (e.g. by stack-trace hash) so a triage queue shows one issue per bug instead of hundreds of near-identical crashes.

**Minimization** — Reducing a crashing fuzzer input to the smallest version that still reproduces the crash — the fuzzing-world counterpart to property-based shrinking.

**Fuzzing campaign** — A sustained, often long-running fuzzing session (hours to indefinite) against a target, as distinct from a short CI-bound run, aimed at exploring as much of the input space and code coverage as possible.

**Continuous fuzzing (OSS-Fuzz style)** — Running fuzzing campaigns as an always-on background service that keeps mutating and persisting its corpus across code changes indefinitely, rather than as a one-off test run.

**Structure-aware / grammar-based fuzzing** — Fuzzing that generates inputs conforming to a known format's grammar (e.g. valid-ish JSON, valid-ish SQL) instead of pure byte soup, so mutations get past early parsing/validation and reach deeper logic.

**Regression corpus** — The permanent, checked-in set of previously-found failing inputs (from properties or fuzzing) that get replayed as fixed tests on every future run, so a bug once found can never silently reappear.

**Property-based testing (PBT)** — The overall testing paradigm of writing universally-quantified properties and generating many random inputs to check them, implemented by libraries like fast-check, Hypothesis, and QuickCheck.

**QuickCheck (lineage/origin of the technique)** — The original Haskell library (1999, Claessen & Hughes) that introduced property-based testing with generators and shrinking. Nearly every modern PBT library (Hypothesis, fast-check, jqwik, ScalaCheck) is a direct descendant of its design.
