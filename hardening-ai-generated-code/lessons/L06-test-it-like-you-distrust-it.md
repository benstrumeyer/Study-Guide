# Rung 6 — Test It Like You Distrust It

> **A generated test suite that's green tells you the code and the tests agree — not that either one is right.**

**Tier:** Intermediate  ·  **Lesson handle:** Take a generated function together with its generated tests and produce a testing pass: write at least three adversarial tests of your own (edge / failure-injection / property-based) with expected values you derived independently, then audit the model's tests — for each, state whether it would fail if the code were wrong, and identify at least one that tests the wrong thing, is tautological, or mocks away what it claims to test, and what you replaced it with.

---

## Intuition

Picture a forensic accountant handed two documents: a company's financial statements, and a set of reconciliation notes prepared by the same person who prepared the statements. If the notes confirm the statements, has anything been verified? No — the notes and the statements could both be wrong in exactly the same way, because they came from the same hand, the same assumptions, the same blind spots. Verification requires an independent source: a bank statement the preparer didn't touch, a physical count someone else performed, a number derived from a different method entirely.

Generated code and generated tests are the financial statements and the reconciliation notes. When a model writes a function and then writes tests for that function, the tests are not an independent check — they are an echo. If the model misunderstood the spec, both the code and the tests will faithfully implement the misunderstanding, and the suite will be green. A green suite in this situation is not evidence of correctness. It's evidence of *self-consistency*, which is a much weaker and more dangerous thing to mistake for correctness, because self-consistency is exactly what a green checkmark looks like from a distance.

This rung asks you to do two things that most engineers only do one of, if either. First: test the generated code harder than you'd test your own, because you didn't build the mental model that comes from writing it — you don't have the intuition for where it's fragile, so you have to manufacture adversarial pressure deliberately instead of relying on the instinct that would normally flag it. Second, and this is the one that catches people off guard: treat the generated tests themselves as a second artifact under suspicion, not as a trust anchor. A generated function is guilty until the tests prove it innocent — but only if those tests were built to actually convict it, and you have to check that they were.

---

## What's Actually Happening

### Guilty until the tests prove it innocent

Start from the adversarial default. A generated function passed one demonstration input and produced a plausible-looking output — that is not evidence, that's a demo. Your working assumption should be that the function is wrong somewhere you haven't looked yet, and your job is to go find where, not to confirm that the parts you already checked are fine.

This reframes what "testing" means. You are not writing tests to document expected behavior for future maintainers (though that's a nice side effect). You are actively trying to break the thing in front of you, the way a penetration tester approaches a system: assume it fails, go looking for the failure, and only relax once you've tried and failed to find one.

### Why generated code's defects cluster differently

Hand-written bugs tend to cluster where the author was uncertain, rushed, or fighting the clock — you can often predict where a human's bugs are because you know the conditions under which they wrote the code. Generated code's defects cluster somewhere else: at the edges the model didn't weight heavily during generation, in the interaction between two requirements that individually look satisfied but jointly aren't, and in the assumptions baked into training data that don't match your actual system (an off-by-one convention that's common in tutorials but wrong for your API, a locale assumption, a concurrency model that assumes single-threaded access because most example code does).

Because you don't know the model's "state of mind" the way you'd know a teammate's, you can't target your testing at "where were they probably tired." You have to cover the input space more systematically instead of intuitively.

### The four categories of adversarial input

Push on these categories at every function boundary the generated code introduces:

- **Empty and null.** Empty collections, empty strings, null and undefined, missing optional fields. Does the code have an explicit path for "nothing was given," or does it silently assume something was?
- **Boundary values.** The first and last valid values, one before and one after them, zero, negative numbers where only positive make sense, the maximum size the type or system allows.
- **Concurrent and repeated calls.** What happens if this is called twice with the same input at the same time? What happens on retry — does it double-charge, double-insert, double-send? Idempotence and race conditions are exactly the kind of thing a single-threaded demo prompt never exercises.
- **Malformed and hostile payloads.** Wrong types, truncated JSON, strings with embedded control characters, inputs deliberately shaped to exploit whatever parsing or string-building the function does.

For every dependency the function calls — a database, an API, a file system, another service — ask what happens when that dependency fails, times out, or returns something unexpected. A generated function's happy-path handling of a successful dependency call is usually fine. Its handling of that dependency's failure is where you'll find the gaps, because the demo that produced the code almost never modeled failure.

### Property-based testing where the logic is intricate

For genuinely intricate logic — parsers, serializers, sorting or merging algorithms, anything with invariants that should hold across a wide space of inputs — reach for property-based tests rather than trying to hand-pick examples. State the invariant ("parsing then serializing returns the original input," "the output is always sorted," "the merged result contains exactly the union of the inputs, no duplicates, no drops") and let a property-testing framework generate hundreds of inputs to try to violate it.

The reason this matters specifically for generated code: the model's failures are frequently in a region of input space you would not have thought to construct by hand, precisely because you weren't the one who wrote the logic and don't have a feel for its blind spots. Property-based testing explores that space for you instead of relying on your imagination to enumerate it.

### The tests are generated too — and that's the trap

Ask a model to "write tests for this" and you'll typically get a suite that runs green, looks thorough, and has real problems hiding underneath the reassuring color. The recurring failure patterns:

- **Weak assertions.** The test checks that the result is non-null, or has the right type, or has the right length — but never checks that the value is actually correct.
- **Bug-echoing expected values.** The test's expected value was derived by running the (buggy) implementation and copying its output, rather than computed independently. The test now passes *because* the code is wrong — it has encoded the bug as the spec.
- **Mocking away the thing under test.** The test mocks the exact function, calculation, or branch it claims to verify, so it can never fail regardless of what that logic actually does.
- **Happy-path-only coverage.** The tests exercise the same cooperative, well-formed inputs the code was generated against, and never touch the edges from the previous section.

A passing AI-written test suite is evidence that the code and the tests agree with each other. It is not evidence that either one is correct, because both came from the same source and inherit the same misunderstandings.

```javascript
// generated test — weak assertion, would pass even if the math is wrong
test("applies discount", () => {
  const result = applyDiscount(100, 20);
  expect(result).toBeGreaterThan(0); // never actually checks the value
});

// replacement — expected value computed independently, by hand
test("applies discount", () => {
  expect(applyDiscount(100, 20)).toBe(80); // 100 - (100 * 20 / 100), derived by hand
});
```

*The first test would pass for almost any implementation, including a broken one; the second can only pass for the correct one.*

### The load-bearing question for every generated test

For every test in the generated suite, ask one question and force yourself to actually answer it, not just skim past it: **would this test fail if the code were wrong in the way I'm worried about?**

If you can't answer that question — if you genuinely don't know whether the assertion would catch a specific plausible bug — that's not a passing test, it's an untested line with a checkmark next to it. Trace through what would happen if the logic were subtly wrong (off-by-one, inverted condition, wrong rounding direction) and check whether the assertion would actually flag it.

### Independently-derived expected values are the whole game

The single highest-leverage discipline in this rung: when a test's expected value matters, compute it yourself, by a method independent of the code under test. If you're testing a currency conversion, compute the expected result with a calculator or a different formula, not by running the function and eyeballing whether the output "looks right." If you're testing a sort, construct the expected order by hand for a small case rather than trusting that the function's own output, sorted by inspection, matches its own output.

This is the difference between a test that constrains the code and a test that merely narrates it. A test whose expected value was back-filled from the implementation's output can never fail — it's a mirror, not a check.

### Suspicion is proportional to how easily it passed

Be most suspicious of the test that passes on the first try for logic you know is tricky. A test that has never failed has never demonstrated that it *can* fail — which means it hasn't demonstrated it constrains anything. Deliberately break the implementation (comment out a line, invert a condition, off-by-one an index) and rerun the suite. If nothing turns red, the suite isn't testing what you think it's testing, no matter how many assertions it contains.

---

## The Workflow (copy this)

1. **Read the function and its generated tests together before writing anything new.** Understand what the code claims to do and what the existing tests claim to verify — you need both before you can find the gap between them.

2. **List the adversarial categories for this function's inputs.** Empty/null, boundary values, concurrent/repeated calls, malformed/hostile payloads, and every dependency failure mode. Not every category applies to every function — note which ones are relevant here.

3. **Write at least three tests of your own from that list**, prioritizing the categories the generated suite skipped entirely. At least one should be a genuine failure-injection test (a dependency call fails, a timeout occurs, a retry happens).

4. **Derive every expected value independently.** Compute it by hand, by a different formula, from documentation, or from a trusted reference — never by running the implementation and copying its output.

5. **If the logic is intricate enough to warrant it, write a property-based test.** State the invariant explicitly before you write the generator or the check.

6. **Run your new tests against the unmodified code.** If any of them fail, you found a real bug — stop and report it before continuing the audit.

7. **Audit each existing generated test.** For every one, answer the load-bearing question explicitly: would this fail if the code were wrong in the way I'm worried about? Write the answer down, don't just think it.

8. **Deliberately break the implementation and rerun the full suite**, including the generated tests. Confirm that tests you believe are meaningful actually turn red. Anything that stays green when it should fail gets flagged.

9. **Replace or rewrite at least one defective generated test**, and record what specifically was wrong with it (weak assertion, bug-echoed value, mocked-away target, happy-path-only) and what you changed.

---

## Produce the Artifact

```
## Adversarial Testing Pass — [function / module name]

### Adversarial coverage checklist
- [ ] Empty / null inputs: _______________________________________
- [ ] Boundary values (min, max, ±1): _____________________________
- [ ] Concurrent / repeated calls (idempotence, races): __________
- [ ] Malformed / hostile payloads: _______________________________
- [ ] Dependency-failure paths (timeout, error, empty response): __

### My own tests (independently derived expected values)
1. [test name] — category: _______ — expected value derived by: _______
2. [test name] — category: _______ — expected value derived by: _______
3. [test name] — category: _______ — expected value derived by: _______
   (add more as needed)

### Property-based test (if applicable)
- Invariant under test: __________________________________________
- Generator / input space: _______________________________________

### Mutation check
- [ ] I deliberately broke the implementation (describe the break): ____
- [ ] Confirmed which tests turned red and which stayed green: ____

### Audit of the model's generated tests
For each existing test:
| Test | Would it fail if code were wrong? | Verdict (sound / weak assertion / bug-echoed / mocked-away / happy-path-only) | Action taken |
|------|-----------------------------------|-------------------------------------------------------------------------------|--------------|
|      |                                   |                                                                                 |              |

### At least one rewritten test
- Original defect: _______________________________________________
- Replacement (with independently-derived expected value): ________
```

---

## Pitfalls

**Pitfall 1: Treating a green generated suite as sufficient evidence**

The tell: the model produced both the function and its tests, everything passes, and you move on without writing a single test of your own.

Fix: remember the suite is self-consistency, not verification. Before trusting it, write your own adversarial tests with independently-derived expected values, and only then decide whether the green suite adds anything.

---

**Pitfall 2: Deriving expected values by running the code under test**

The tell: your test's expected value was produced by running the function once, eyeballing the output, and pasting it into the assertion.

Fix: compute expected values by a method that does not touch the implementation — by hand, from a spec, from a different formula, from an authoritative reference. If you can't derive it independently, that's a sign you don't actually understand the expected behavior yet, which is worth stopping for on its own.

---

**Pitfall 3: Testing only the happy path a second time**

The tell: your "adversarial" tests turn out to be slight variations on the same well-formed, cooperative input the model's own tests already used.

Fix: work explicitly through the four categories (empty/null, boundary, concurrent/repeated, malformed/hostile) plus dependency failures. If you can't name which category a new test belongs to, it probably isn't adversarial.

---

**Pitfall 4: Accepting a mocked-out test as coverage**

The tell: the test under audit mocks the exact function, calculation, or condition it claims to be testing, so the assertion can pass no matter what that logic does.

Fix: for every mock in a test, ask what would happen if the real implementation were substituted. If the test would pass or fail identically either way, the mock has eaten the thing under test — rewrite it to exercise the real logic, or narrow the mock to only the parts genuinely external to what's being verified.

---

**Pitfall 5: Never running the mutation check**

The tell: you audit the generated tests by reading them, decide they look reasonable, and never actually break the code to see which ones catch it.

Fix: deliberately introduce a plausible bug (invert a condition, shift an index, drop an edge case handler) and rerun everything. Tests that stay green are not doing their job regardless of how convincing they read on the page.

---

**Pitfall 6: Trusting a test that passed on the first try for hard logic**

The tell: for a piece of logic you know is tricky — concurrency, rounding, recursive merging — the generated test suite passed immediately with no debugging, and you take that as a good sign.

Fix: treat first-try-green on hard logic as a signal to look harder, not to relax. A test that's never seen red hasn't demonstrated it can turn red. Run the mutation check specifically on this test before trusting it.

---

## Terms Used

- **Self-consistency**: The property of code and tests agreeing with each other. Distinct from correctness — code and tests generated by the same source can be self-consistent while both being wrong, because they share the same misunderstanding of the spec.

- **Adversarial testing**: Writing tests with the explicit goal of breaking the code, rather than documenting its expected behavior. Starts from the assumption that the code is wrong somewhere and searches for where, rather than confirming what's already been checked.

- **Property-based test**: A test that states an invariant that should hold across a wide space of inputs (e.g., "parse then serialize returns the original") and lets a framework generate many inputs automatically to try to violate it, rather than relying on a small set of hand-picked examples.

- **Bug-echoing test**: A test whose expected value was derived by running the (possibly incorrect) implementation and copying its output, rather than computed independently — such a test passes precisely because the code and the test share the same bug.

- **Tautological test**: A test whose assertion is structured so that it passes regardless of whether the underlying logic is correct — for example, asserting non-nullness instead of a specific value, or asserting a property that would hold under both correct and incorrect implementations.

- **Mocked-away target**: A test that mocks the exact function, calculation, or dependency it claims to verify, so the real logic under test never actually executes during the test run.

- **Mutation check**: Deliberately introducing a plausible bug into working code and rerunning the test suite to confirm the tests that are supposed to catch that class of bug actually turn red. A cheap, direct way to measure test efficacy rather than assuming it.

- **Failure injection**: Deliberately simulating a dependency failure (timeout, error response, malformed data from an upstream call) in a test, to verify the code under test handles that failure the way it's supposed to, rather than only ever exercising the case where every dependency succeeds.

---

## Going Deeper

**Read:** Take a function a model generated for you recently, along with the tests it generated alongside it. Run the mutation check on the existing suite: introduce three different plausible bugs one at a time and see how many the suite actually catches. The gap between "number of tests" and "number of bugs caught" is the real measure of what that suite was worth.

**Practice:** For the next generated function you accept, write your three adversarial tests and derive every expected value before you even look at what tests the model produced. Then compare your list of covered categories against its list. The categories only you covered are the ones that would have shipped untested.

**Bridge to Rung 7:** Testing tells you whether a change behaves correctly in isolation — against the inputs you threw at it, against the failures you injected. It does not tell you whether the change *belongs* where it landed: whether it duplicates logic that already exists elsewhere in the system, whether it introduces a new pattern where a system-wide convention already covers the case, whether it fits the architecture or just technically compiles inside it. Rung 7, "Fit It to the System," is the last personal-craft rung before the work becomes explicitly about the system as a whole — judging not just "is this correct" but "does this belong."
