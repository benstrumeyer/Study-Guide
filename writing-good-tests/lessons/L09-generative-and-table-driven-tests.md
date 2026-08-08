# L09 — Generative & Table-Driven Tests

> **Beyond hand-picked examples**: example tests check the cases you thought of — bugs live in the cases you didn't.

**Tier:** Expert  ·  **Lesson handle:** A table-driven test collapsing a cluster of copy-pasted example tests, plus a property-based test with its property stated in plain English and the shrunk counterexample recorded.

---

## Intuition

Imagine you are a blacksmith testing a new sword. The obvious move is to swing it at a few things you have lying around — a straw dummy, a plank of wood, a suspended rope. The sword handles all of them. You ship it.

Three months later, a knight returns the sword in two pieces. He tried to parry a blow at an angle nobody in the shop had thought to test.

That is the failure mode of hand-picked example tests. You test the inputs you thought of. You test the happy path, the null case, the one edge case that burned you last year. Your test suite is green and your confidence is real — but it is confidence bounded by your own imagination. Bugs do not live in the cases you thought of. They live in the strange corners: the empty string you never passed, the input that is just one element too long, the unicode character that trips up a byte-length check, the value that is technically valid but exposes a boundary condition your mental model never formed.

Table-driven tests are a partial solution to the first problem: once you have written the logic of a test once — the arrange, the act, the assert — you can attach a spreadsheet of cases to it. Adding a new case is one row, not a copy-pasted function. More importantly, when all your cases live as rows in a table you can read the table top-to-bottom and see the gaps. "We have zero, one, and ten — do we have a case for the maximum? Do we have a case for a negative number?" The table makes the shape of your case coverage visible.

Property-based tests take a different angle entirely. Instead of you picking the inputs, you describe a property — a fact that must hold for *all* inputs — and then you hire an adversary. The adversary is the framework's generator. It throws hundreds or thousands of inputs at your code, automatically, trying to find one that breaks your stated property. If it finds one, it does not just hand it to you raw. It *shrinks* the failure — it removes parts of the input, tries smaller values, strips out noise — until it has the smallest possible input that still breaks the property. That is your minimal counterexample. It is a gift: the exact thing you need to understand and fix the bug.

Neither technique replaces example tests. The discipline is knowing which shape a given behavior calls for.

---

## What's actually happening

### Table-driven tests

A table-driven test has three parts: a shared test body, a list of cases, and a loop (or language construct) that runs the body once per case.

The shared body is the test you would have written anyway. It arranges a scenario, calls the function, and asserts. The difference is that the inputs and expected outputs are not literals — they come from the current row of the table.

```
cases = [
  { desc: "empty string returns zero",     input: "",          want: 0 },
  { desc: "single word",                   input: "hello",     want: 5 },
  { desc: "multiple words with spaces",    input: "hi there",  want: 8 },
  { desc: "leading and trailing spaces",   input: "  hi  ",    want: 6 },
]

for each case:
  got = countNonSpaceCharacters(case.input)
  assert got == case.want, label: case.desc
```

This is pseudocode on purpose — the pattern exists in every language. Go has it as an idiom with struct slices and `t.Run`. Jest has `it.each`. Python's `pytest` has `@pytest.mark.parametrize`. The language does not matter; the shape does.

**Why the description field matters.** This connects directly to rung 2: one reason to fail. When a row fails, the test runner must tell you *which* row failed and *why*. If your rows are labeled — "leading and trailing spaces" — a failure is self-diagnosing. If your rows are not labeled, you get "case index 3 failed" and you are back to spelunking. Always give each row a human-readable description.

**What a table makes visible.** Before you had a table, you had five functions scattered across a file. You had no easy way to see that you tested `""` but not `" "` (all spaces). The table is a two-dimensional view of your intent. Reading down the `input` column, gaps become obvious. This is the table's highest value: it makes coverage *auditable at a glance*.

**When to use a table.** Use a table when you have one behavior and multiple cases that share the same body. The tell is that you are copy-pasting a test function and changing only the literals. The moment you catch yourself doing that, collapse it into a table. Do not use a table when each case requires meaningfully different setup — that is not a family of cases, those are different behaviors, and they belong in separate tests.

**Adding a case is the right unit of work.** A table test has a healthy forcing function: the cost of a new case is one row. That low cost means people add cases. When examples are copy-pasted functions, the cost is higher and people skip edge cases. The table lowers the marginal cost of coverage to almost nothing.

### Property-based tests

A property-based test does not specify a list of inputs. It specifies a *property* — a logical statement that must be true for all valid inputs — and a generator that produces inputs to try it against.

The framework runs the property many times (often a hundred or more by default) with inputs the generator produces. If the property holds on all of them, the test passes. If it fails on any one, the framework shrinks.

```python
from hypothesis import given, strategies as st

@given(st.lists(st.integers()))
def test_sort_is_idempotent(xs):
    once = sorted(xs)
    twice = sorted(once)
    assert once == twice  # applying sort a second time changes nothing
```

**What shrinking is.** Shrinking is the most important feature of a property testing framework and the one most often underestimated. A generator might produce a failing input that looks like a 2,000-character string with mixed unicode and control characters. That input is a witness to the bug, but it is hard to reason about. The shrinker systematically tries to reduce it: remove characters, try smaller numbers, simplify structure — while verifying that the property still fails. It stops when it can reduce no further. The result is the *minimal counterexample*: the smallest, simplest input that still breaks the property. In practice this is often something like `""` or `[0]` or `-1`, and it points directly at the boundary condition the implementation missed.

A shrunken counterexample is not just useful for debugging. It is documentation. Record it in a comment near the property. "The generator found that `sort([])` violated the length invariant when the input was an empty list — the fix was to guard the early return." That comment explains why the guard is there.

**Patterns worth knowing for picking properties.**

*Round-trip properties.* If you encode something and then decode it, you should get back what you started with. `parse(format(x)) == x`. `decompress(compress(x)) == x`. `deserialize(serialize(x)) == x`. These are among the most common and most valuable properties because they come for free whenever you have a pair of inverse operations. They exercise both sides of the pair simultaneously and catch asymmetries you would never hand-pick.

*Invariants.* Something that must always be true about the output, regardless of input. Sorting a list: the output must have the same length as the input, must contain the same multiset of values, and must be in non-decreasing order. You can assert all three without caring what the specific input was. Any input that breaks one of these three is a bug. Invariants are excellent for data transformation functions.

*Idempotence.* Applying an operation twice must yield the same result as applying it once: `f(f(x)) == f(x)`. Normalization, formatting, deduplication, and similar operations should all have this property. "Running the formatter twice does not change the output" is a real property that real formatters have violated in real systems.

*Oracles.* If you have a fast, optimized implementation and a slow, obviously-correct reference implementation, a property test can assert that they agree: `fast(x) == slow(x)`. The oracle does not have to be production code. It can be a naive loop, a brute-force search, a standard library function you trust. Its value is being so simple it cannot hide bugs. The oracle property is the strongest kind: it fully specifies correct behavior. The cost is that you need to write and maintain the oracle.

*Metamorphic properties.* Sometimes you have no oracle. You cannot say what the output should *be*, but you can say something about how the output should *change* when the input changes in a known way. A search function: adding a duplicate of an item to the collection should not decrease the number of results containing that item. A sort: reversing the input and then sorting should give the same result as sorting the original. You cannot state the exact output, but you can state a relationship between two related outputs. These are harder to design but often the only option for complex systems.

**What property tests catch that examples miss.** Property tests are especially likely to find failures at:

- Empty inputs. Generators produce empty lists, empty strings, and zero-length slices. Hand-picked tests often skip these.
- Boundary values. Generators produce `INT_MIN`, `INT_MAX`, very large collections, and values at every numeric boundary.
- Unicode and special characters. Most generators for strings produce the full unicode range. The assumption that strings are ASCII is a common hidden bug.
- Duplicates. Generators will produce lists where all values are the same, or where half the values collide. Implementations that assume uniqueness break here.
- Unexpected ordering. Generators may produce inputs in any order, exposing order assumptions.

**The costs and limits.** Property tests are slower. Running a property a hundred times against a function that calls a database is not feasible — you need fast, pure, or in-memory collaborators for property tests to run in a reasonable CI loop.

Failures can be harder to read before shrinking. A long generated input mid-test is disorienting. Trust the shrinker. Wait for the shrunk counterexample before trying to diagnose.

Generators often need constraining. If your function takes a list of *positive* integers and your generator produces all integers, you will get many "invalid input" failures that are not bugs in your function. You constrain the generator to the function's valid domain: `generate positive integers`, `generate non-empty strings`, `generate lists of length 1 to 100`. Unconstrained generators produce noise.

Some behaviors have no clean property and are better expressed as examples. A function whose correctness is essentially "produce this exact output" has no invariant you can state without restating the implementation. A function that produces a formatted report, a localized error message, or a specific JSON shape — these are examples, not properties. Forcing a property onto them produces a property that just reimplements the function in the test, which is the most useless kind of test you can write.

### Choosing among example, table, and property

These are not a hierarchy. They are three shapes, each suited to a different kind of behavior.

Use an **example test** when: the behavior's correctness is essentially about specific values, the case is the canonical illustration of a feature, or the setup requires meaningful context that does not generalize. Examples are also correct when there is no clean property to state and no family of cases to collapse into a table.

Use a **table test** when: you have one behavior and multiple cases that share the same body, and the correctness of each case is about a specific input-output pair. Tables are also excellent for encoding all the known edge cases discovered from production bugs — each fixed bug becomes a new row.

Use a **property test** when: the behavior has a structural invariant (a round-trip, an idempotence, an oracle), you want to explore a behavior's boundaries systematically rather than relying on imagination, or you have reason to believe bugs lurk in unusual inputs that you wouldn't generate by hand.

Combine them. A function like a string encoder might deserve a property test for the round-trip invariant *and* an example test for the specific case of encoding a known problematic character, *and* a table for the full set of known-escape-sequence pairs. None of these overlap — they cover different aspects of correctness.

```mermaid
flowchart TD
  A{"Correctness is about one<br/>specific value, or setup<br/>doesn't generalize?"}
  A -->|Yes| Example["Example test"]
  A -->|No| B{"Same test body works<br/>across many input/output pairs?"}
  B -->|Yes| Table["Table-driven test"]
  B -->|No| C{"Round-trip, invariant,<br/>idempotence, or oracle exists?"}
  C -->|Yes| Property["Property-based test"]
  C -->|No| Example
```
*Choosing among example, table, and property testing by what the behavior affords.*

---

## The workflow (copy this)

**1. Spot copy-pasted example tests.**

Look for two or more test functions with the same body shape but different literals. If you can squint at them and see they are the same test with different values, they belong in a table.

**2. Collapse them into a table.**

Write one test body. Extract the inputs and expected outputs into a list of named cases. Add a description to each case. Run the suite — all cases should pass. Your table is now the documentation of that behavior's case coverage.

**3. Read the table and look for gaps.**

With the cases visible as rows, scan for what is missing. Common gaps: the empty case, the single-element case, the maximum-length case, a case where all values are the same, a case with a negative number if that is valid. Add any missing rows.

**4. For a behavior with a clean property, identify the property type.**

Ask: is there a round-trip? An invariant that must always hold? Does this operation have idempotence? Is there a slow but obviously-correct oracle? If any answer is yes, you have a property.

**5. Write the property in plain English before writing code.**

Literally write a comment: "For any non-empty list of integers, sorting it should produce a list of the same length, containing the same multiset of values, in non-decreasing order." This plain-English statement is your specification. The code is just a translation.

**6. Constrain the generator to the function's valid domain.**

Before running, decide what inputs are valid. If the function requires a non-empty list, generate non-empty lists. If it requires a positive integer, generate positive integers. Write the constraint in the generator. Do not let the test fail because of invalid inputs — that noise obscures real failures.

**7. Run the property test and inspect the output.**

If it passes, note how many runs succeeded. If it fails, *do not look at the raw generated input*. Wait for the shrinker. Read the shrunk counterexample. It is the smallest input that breaks the property — that is your bug report.

**8. Record the shrunk counterexample.**

Add a comment to the property test: "The generator found that `x = []` breaks the length invariant. Root cause: the early-return on empty input did not copy the list. Fixed by returning a new empty list." This comment lives with the property and explains why the property is worth having.

**9. Keep example tests for behaviors that have no clean property.**

Not every behavior has an invariant. If you cannot state a property without essentially reimplementing the function in the test, write an example. A property test that just restates the implementation is worse than an example — it is harder to read, slower, and provides false confidence.

---

## Produce the artifact

A table-driven test and a property-based test, together, for a real behavior.

```
# ── ARTIFACT TEMPLATE ──────────────────────────────────────────────
#
# Part 1: Table-driven test
#
# Before (copy-pasted examples — smells like a table):
#
#   test "empty input returns empty" { assert normalize("") == "" }
#   test "lowercase only" { assert normalize("hello") == "hello" }
#   test "trims leading spaces" { assert normalize("  hi") == "hi" }
#   test "trims trailing spaces" { assert normalize("hi  ") == "hi" }
#   test "collapses internal spaces" { assert normalize("hi  there") == "hi there" }
#
# After (collapsed into a table):
#
# CASES = [
#   { desc: "empty input",             input: "",           want: ""        },
#   { desc: "already normalized",      input: "hello",      want: "hello"   },
#   { desc: "leading spaces",          input: "  hi",       want: "hi"      },
#   { desc: "trailing spaces",         input: "hi  ",       want: "hi"      },
#   { desc: "internal multiple spaces",input: "hi  there",  want: "hi there"},
#   { desc: "only spaces",             input: "   ",        want: ""        },  ← gap spotted from table
#   { desc: "tabs and spaces mixed",   input: "\thi  ",     want: "hi"      },  ← gap spotted from table
# ]
#
# for each case in CASES:
#   got = normalize(case.input)
#   assert got == case.want, label: case.desc
#
#
# Part 2: Property-based test
#
# PROPERTY (plain English first):
#   "For any string, normalize(normalize(x)) must equal normalize(x).
#    Normalization is idempotent."
#
# GENERATOR CONSTRAINT:
#   Any string — no constraint needed for idempotence.
#   (If the function required valid identifiers, we would constrain here.)
#
# PROPERTY CODE (pseudocode):
#   property "normalize is idempotent":
#     for_all strings x:
#       assert normalize(normalize(x)) == normalize(x)
#
# SHRUNK COUNTEREXAMPLE (record what the generator found, if anything):
#   [Record here, e.g.: "Generator found x = ' ' (non-breaking space).
#    normalize handled it as a non-space character. Fixed by expanding the
#    definition of 'space' to include unicode space characters."]
#
#   [Or if no failure: "Property held across N runs. No counterexample found."]
#
# ── END ARTIFACT TEMPLATE ──────────────────────────────────────────
```

The artifact you deliver at the end of rung 9 is a file (or a section of a code review, or a PR) that contains:

1. The original copy-pasted tests, as a comment, showing the smell.
2. The collapsed table with at least two rows added after reading the gaps.
3. A property with its plain-English statement as a comment.
4. The generator constraint.
5. The recorded shrunk counterexample or a note that none was found.

---

## Pitfalls

**Pitfall 1: The property that restates the implementation.**

This is the most common failure mode in property-based testing and it is worth belaboring. Suppose you are testing a function `add(a, b)`. You write the property `add(a, b) == a + b`. That property uses `+` — the exact operation your implementation uses. You have written a tautology. The test will always pass, even if the implementation is completely wrong, because the assertion is constructed from the same mental model as the implementation. The tell: your property reads like a translation of the implementation's body. The fix: properties should say something about *structure* — round-trips, invariants, relationships — not about value. If you can't state the property without doing the computation yourself, use an example test.

**Pitfall 2: Unconstrained generators producing invalid inputs.**

Your function `factorial(n)` is defined only for non-negative integers. Your generator produces all integers, including `-5` and `-1000`. The function panics or returns an error. Your property fails on every run — not because of a bug, but because you are testing inputs outside the domain. The tell: failures on the very first generated input, consistently, before the shrinker runs much. Fix: add the constraint before writing a single assertion. "generate integers where n >= 0". Constrain first, assert second.

**Pitfall 3: Flaky property tests from un-seeded or inconsistent generation.**

Property tests can become flaky if the random seed is not fixed for a given run. Most frameworks allow a seed to be set from an environment variable or a CI flag. In normal development runs, the seed varies — that is good, it explores more space over time. But when a failure is found, the seed that reproduced it should be logged and re-runnable. If you cannot reproduce the failure because you cannot reconstruct the generator's state, you lose the value of the shrinker's output. The tell: "it failed once and I cannot reproduce it." Fix: check that your framework logs the seed on failure and that you can pass that seed back to reproduce exactly.

**Pitfall 4: Ignoring the shrunk counterexample.**

The generator found a failure. You see the raw input first — it is a 500-character string of mixed unicode. You think "that is an impossible input, users will never send that." You skip it. The tell: the test is green because you excluded the case, but you never understood what the shrinker would have shown you. Fix: always wait for the shrunk counterexample. It is almost never the 500-character string. It is almost always something like `" "` or `""` or `[0, 0]`. That minimal input is the real bug report. Ignoring it means leaving a bug in production waiting for an unusual-but-real input to trigger it.

**Pitfall 5: Forcing a property where an example is clearer.**

Not every behavior has an invariant. A function that formats an invoice as a specific string has no round-trip property, no idempotence, and no oracle you could write more easily than just checking the output. Writing a property for it — "the output always contains the invoice number" — is technically a property test but it is checking one tiny slice of the output and missing everything else. The tell: your property only checks a single field of a complex output and the rest of the output could be completely wrong without the property noticing. Fix: use an example test with a concrete expected value. Snapshot tests are sometimes appropriate here. Properties are for behaviors with structure; examples are for behaviors with specific correct outputs.

**Pitfall 6: Tables that hide which row failed.**

This connects directly to rung 2 (one reason to fail). A table without descriptions produces failure messages like "case 4 failed: got 3, want 5." You go to the code, count rows, find row 4, and only then understand what case it was. The tell: a failing test that requires you to do work to identify which behavior broke. Fix: every row gets a description that names the behavior being checked. The failure message should be a complete sentence: "leading and trailing spaces: got 'hi  ', want 'hi'." This is not optional ceremony — it is the table test's obligation to the reader.

---

## Terms used

- **Table-driven test**: A single test body run over a list of (input, expected) cases, reducing duplication and making the case set legible as a table.

- **Property-based test**: A test that asserts a property holding for all inputs while the framework generates many inputs trying to break it.

- **Property**: An invariant that must hold across all inputs — patterns include round-trips, invariants, idempotence, and oracles.

- **Round-trip property**: The property that decoding an encoded value returns the original — `decode(encode(x)) == x`. Strong because it tests both sides of an inverse pair simultaneously.

- **Invariant**: A condition that must always hold, regardless of input — for example, a sorted list has the same length and the same multiset of values as its input.

- **Idempotence**: The property that applying an operation twice yields the same result as applying it once — `f(f(x)) == f(x)`. Common in normalization, formatting, and deduplication.

- **Oracle**: A simpler, obviously-correct reference implementation that a property test compares the real implementation against. Fully specifies behavior but requires writing and maintaining the reference.

- **Metamorphic property**: A relationship between outputs of related inputs, used when no exact oracle exists. States how the output should change when the input changes in a known way.

- **Shrinking**: A property-testing feature that reduces a failing input to the smallest counterexample that still fails, giving a minimal reproduction. The shrinker's output is the real bug report.

- **Generator**: The component of a property test that produces inputs. Often needs to be constrained to yield only inputs in the function's valid domain.

- **One reason to fail**: The principle that a test should go red for exactly one nameable behavior. In a table test, this requires each row to carry a description so failures are self-diagnosing.

- **Flaky test**: A test that sometimes passes and sometimes fails without a behavioral change. Property tests can become flaky if seeds are not logged on failure, making failures impossible to reproduce.

- **Determinism**: The property that a test gives the same verdict on every run. Property tests are inherently non-deterministic across runs (different seeds) but must be reproducible from a fixed seed.

---

## Going deeper

**Read.**
- The original QuickCheck paper (Claessen and Hughes, 2000) is short and readable. It explains why shrinking is not an optional feature — it is what makes property testing usable in practice.
- "The Art of Property-Based Testing" is a concept worth exploring in any language — search for introductory blog posts in your language's ecosystem (Hypothesis for Python, fast-check for JavaScript/TypeScript, QuickCheck for Haskell, proptest for Rust, jqwik for Java).
- Fred Hebert's *Property-Based Testing with PropEr, Erlang, and Elixir* is thorough on generator design and the constraint problem, even if you do not use those languages.

**Practice.**
- Take any pure function in your current codebase that transforms a collection (sorts, deduplicates, filters, groups). Write all four property types for it: invariant, round-trip if applicable, idempotence if applicable, oracle against a naive reference.
- Find the oldest test file in a codebase you work on. Count how many test functions are copies of each other with different literals. Collapse them into a table. Read the table and add the first two missing rows you spot.
- Write a property test, run it until it finds a failure, record the shrunk counterexample, fix the bug, and record what the counterexample told you. This exercise builds the intuition for what the shrinker is doing.

**Bridge to Rung 10: Owning conventions.**

Rung 9 is about applying these techniques to your own code. Rung 10 is about making them work at team scale. The questions that open up at rung 10 are: What is the team's policy on when to use a table versus a property? Are there shared generator libraries so that "generate a valid User" is one call, not fifty? When a property test finds a new shrunk counterexample that reveals a bug, does the team's workflow capture that counterexample as a permanent example test — a regression guard — after the fix? Who owns the shared fakes and matchers, and how are they evolved without breaking every test that depends on them? The techniques of rung 9 are individual skills. The conventions of rung 10 make those skills composable and maintainable across a whole team over time.
