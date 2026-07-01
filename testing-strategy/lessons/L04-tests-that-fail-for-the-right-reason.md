# Rung 4 — Writing Tests That Fail for the Right Reason

> **Most pain blamed on "testing" is really pain from tests failing for the wrong reason**: a test that breaks whenever you rename a method teaches you nothing about behavior, and a test that passes while your code is broken gives you false confidence that's worse than no test at all.

**Tier:** Novice  ·  **Lesson handle:** Take one brittle test and one over-loose test from your codebase (or the examples below); rewrite the brittle one so a behavior-preserving refactor leaves it green; strengthen the loose one so it fails on a real bug; confirm you have seen each new version go red for the right reason before trusting it.

---

## Intuition

Imagine two car alarms on the same block.

The first alarm goes off every time a leaf lands on the hood, a truck drives past, or someone parks too close. It screams constantly. Neighbors stop looking out the window. Eventually the owner disconnects it just to get some peace. The car gets broken into and nobody reacts, because the alarm cried wolf so many times that "alarm sounding" stopped meaning anything.

The second alarm was wired by someone who was in a hurry. They hooked up the power but forgot to connect the sensor to anything that could actually trip it. The alarm never goes off. The car looks safe. One night somebody smashes the window. The alarm stays silent. The owner has no idea until morning.

The first alarm is a **brittle test**: it triggers on noise — on internal reshuffling that changes nothing about observable behavior. Every time you extract a helper method, rename a private field, reorganize a class, or inline a function, the alarm wails. The code is perfectly fine. The test is lying. Developers learn to update the test without thinking, the same way neighbors learn to ignore the screaming car. At that point the test has stopped being a safety signal; it is pure maintenance cost.

The second alarm is a **useless test** (sometimes called an over-loose test): it asserts nothing about the behavior you care about. Maybe it just checks that a function returns something, or that it returns the same value it was given as input, or that it calls through to an underlying method — and it mirrors the implementation so faithfully that it would pass even if the method started doing the wrong thing. The car window breaks; the alarm says nothing.

Both alarms are failures of the same idea: **a test earns its keep only when its failure carries honest information.** The failure message should tell you: something the system is supposed to do stopped working. Not: the author renamed a variable. Not: the author refactored a loop into a map. Not: nothing, actually, everything is fine.

This lesson is about closing the gap between those two failure modes and landing in the middle: tests that are stable enough to survive a refactor, specific enough to catch a real bug, and whose red state points you roughly at the problem.

---

## What's actually happening

### The brittle failure mode

A test is brittle when it is coupled to **how** the code is written rather than **what** the code is supposed to do.

The most common form is direct access to private state. Suppose you are testing a shopping cart. A brittle test might reach into the cart object and check that an internal `_items` array has a specific length and specific contents after `addItem` is called. Now imagine the author refactors: instead of storing items in a flat array, she stores them in a `Map` keyed by product ID, because she wants O(1) lookup. Externally, the cart behaves identically — `addItem` still adds items, `total()` still returns the right total, `checkout()` still works. But the test that was inspecting `_items` blows up, because `_items` is gone. The test is red. The code is fine. The test is lying.

The same pattern appears in interaction-based tests that assert on internal method calls. If a test says "the `processOrder` function must call `_validateStock` exactly twice," it is verifying a private implementation step, not a promise to callers. Refactor `_validateStock` into `_checkAvailability`, or inline the two calls into one smarter call — the test fails. The order still processes correctly. Again, the test is lying.

Brittle tests punish refactoring in a specific and corrosive way: they make the cost of refactoring equal to the cost of refactoring plus the cost of updating every test that was watching the scaffolding rather than the behavior. Over time, developers learn that touching code is dangerous because tests break, and they learn to just update the tests when they break rather than investigating whether they broke for a real reason. That habit is catastrophic. A developer who reflexively updates a failing test without checking whether the test was right is deleting a safety sensor.

Brittle tests often feel thorough because they assert on a lot of things. That is deceptive. They are asserting on the wrong things.

### The useless failure mode

An over-loose test has the opposite problem: it asserts on so little that it cannot distinguish between correct behavior and broken behavior.

The most egregious form is the test that just calls a function and checks it doesn't throw. Fine as a smoke test for the most critical path, terrible as a substitute for behavioral assertions. The function might return garbage. The test will never know.

A subtler form is the **change-detector test** or **mirror test**: a test that asserts the output of a function by literally calling the function and storing whatever it returns, then asserting the output equals that stored value. When you write the test, the function might be broken. The test will pass, because it expects whatever the broken function returns. Months later, you fix the bug. The test will fail, because now the output is different. The test just told you that you changed something — which you already knew — without telling you whether the change was correct or not. This is the definition of a test that fails for the wrong reason: it fails when behavior changes, regardless of whether the change was a fix or a break.

Another useless pattern: asserting return type instead of value. "This function returns a string" asserts nothing about what string. A function that was supposed to return a formatted date and instead returns an empty string will pass this test.

Over-loose tests often appear when a team is trying to hit a coverage number. You add a test, the line turns green in the coverage report, but you never thought through what the test should actually verify. The result is a suite that has high line coverage and low actual safety. (The next lesson, on reading coverage honestly, goes deeper on this.)

### The shared cure: test observable behavior and public contracts

Both failure modes have the same root cause: the test is asserting on the wrong layer of the system. The cure is to identify what layer the test **should** be asserting on, and then assert on that layer and nothing else.

That layer is called **observable behavior** — what a unit promises to the outside world. For most code, this means:

- **Outputs**: given these inputs, the function returns this value (or throws this error).
- **Effects on shared state**: given these inputs, the shared state changes in this way (the row is in the database, the file exists on disk, the counter was incremented).
- **Side effects via collaborators**: given these inputs, the system sends this message outward through a public seam — an event is emitted, a queue message is published, an outgoing HTTP call is made with this payload.

Notice what is not on that list: internal variables, private method call counts, intermediate data structures, the specific order in which private steps happen. Those are all **implementation details** — the mechanism by which the behavior is produced. Mechanisms can change without changing the behavior. A test that is coupled to a mechanism will fail when the mechanism changes, even when the behavior is correct.

The line between observable behavior and implementation detail is not always obvious, and it shifts depending on which layer you are testing. If you are testing a `ShoppingCart` class, then the internal `_items` array is an implementation detail. But if you are testing the `OrderService` that coordinates `ShoppingCart` and `PaymentGateway`, then `ShoppingCart`'s behavior — the items it stores, the total it returns — might become part of what you are observing. The rule is: **draw the line at the public API of the unit under test, where "public" means "the interface this unit exposes to its callers."**

A **public contract** is the formal version of observable behavior: the promises a unit makes to its callers as expressed through its API. If a function has a signature and documented semantics, the contract is those semantics. If a service exposes an HTTP endpoint, the contract is the shape of the request and response. Tests should be enforcing contracts, not peering behind them.

### Making sure a test can actually fail

There is a discipline that exposes both failure modes before they calcify: **see the test go red before you trust it.**

The strongest version of this discipline is test-driven development, where you write the test before the code. The test must fail (because the code doesn't exist yet), then you write the code to make it pass. You have seen the red state. You know the test can detect a real absence of the behavior.

But you don't have to be doing TDD to practice this. After writing a test, you can temporarily break the production code in the precise way the test is supposed to catch. Change the return value to a wrong one. Delete the line that produces the side effect. Invert the conditional. The test should go red. If it stays green, the test is useless — it cannot catch the bug you just introduced.

When the test goes red, look at the failure message carefully. A good failure message says **what broke and roughly where**. Something like: `AssertionError: expected cart total to be 45.00, got 0.00 — CartService.total() returned 0 for 3 items`. That is a lead, not a mystery. You know which function, you know what it returned, you know what it was supposed to return.

A bad failure message says: `NullPointerException at line 847` or `AssertionError: expected true, got false`. That message tells you a test failed somewhere. It does not tell you what the system was supposed to do. You now have to go read the test, understand what it was testing, then trace back through the code to understand the failure. That is expensive debugging work that a well-written test message would have short-circuited.

The failure message is part of the test's value. A test that fails with an opaque message is delivering less value per failure than a test that fails with a precise, readable message.

### Spectrums, not binaries

It is tempting to think of "brittle" and "useless" as binary labels. In practice, they are endpoints on a spectrum. Every test sits somewhere between "fails only when behavior actually breaks" and "fails on every internal change." Your job is not to achieve perfection but to notice when a test has drifted too far toward either endpoint and pull it back.

A test can be slightly over-coupled without being catastrophically brittle. A test can be slightly loose without being completely useless. The craft is in the calibration. The signals to watch for:

- A test that breaks on every refactor but never catches a real bug: too brittle, decouple from internals.
- A test that never fails, even when you introduce bugs to check it: too loose, add specific assertions.
- A test that fails with a message pointing somewhere other than the actual problem: the assertion is at the wrong level, adjust the seam.

### Diagnosing a noisy test suite

When your suite is red frequently in ways that don't track with real behavior changes, the problem is almost always one of three things:

1. **Coupling to implementation** (brittle): the tests are watching internal structure rather than behavior.
2. **Nondeterminism**: the tests depend on something that is not fully controlled — time, random numbers, network calls, ordering of items in a hash map, thread scheduling. The fix is to control or stub that dependency so the test is deterministic.
3. **Shared mutable state between tests**: one test's side effect bleeds into another test's setup, making results dependent on execution order. The fix is proper test isolation — each test arranges its own state and tears it down after.

The first problem is this lesson's subject. The second and third are load-bearing for Rung 8, where you will learn to hunt flakiness as a first-class defect. For now, knowing that the distinction exists is enough: when a test is noisy, your first question should be "is this test coupled to something it shouldn't be watching?" and your second should be "is this test controlling all its dependencies?"

---

## The workflow (copy this)

Use this workflow whenever you encounter a test that feels wrong — either because it breaks too often without a real behavior change, or because it gives you no confidence that anything is actually verified.

**Step 1 — Classify the test.**
Read the test and ask: what is this test actually asserting? Is it asserting on return values and externally visible effects? Or is it asserting on internal state, internal method calls, or the specific sequence of private operations? If it is asserting on internals, you have a brittle test. If its assertions are so vague they would pass while the code is broken, you have a useless test.

**Step 2 — Identify the public contract.**
Identify the public API of the unit under test. What are the inputs it accepts? What are the outputs it promises? What effects on shared state does it commit to? What outward messages does it guarantee to send through public seams? Write this down in a sentence or two, in plain English. "Given a cart with two items, `total()` returns the sum of item prices." "Given a valid email, `sendWelcomeEmail` enqueues exactly one message to the outbound mail queue."

**Step 3 — Rewrite to assert behavior.**
Rewrite the test to assert on the public contract you described, and nothing else. Remove assertions on private fields. Remove assertions on how many times private methods were called. Replace them with assertions on return values, on effects on shared state, or on outward messages through public seams. Use specific expected values — not "a string", not "truthy", not "the same thing the function returned last time."

**Step 4 — Verify the test can fail.**
Break the production code in the precise way the test is supposed to catch. If the test is supposed to verify that `total()` sums correctly, change the `total()` implementation to return `0`. Run the test. It must go red. If it stays green, go back to Step 3 — the assertion is not actually exercising the contract.

**Step 5 — Read the failure message.**
When the test goes red, read the failure message. Does it tell you what behavior broke and roughly where? Or is it opaque? If the message is bad, improve the assertion or add a custom failure message so that when this test fails in production CI at 2am, the on-call engineer has a lead and not a mystery.

**Step 6 — Restore the code and verify green.**
Undo the break. Run the test. It must go green. You now have a test you have actually seen fail for the right reason and pass for the right reason. That test has earned your trust.

---

## Produce the artifact

Below are two test pairs — one brittle, one over-loose — with their rewrites. This is the template you produce for your codebase: one pair per failure mode, showing the original, the rewrite, and a note on the observed failure.

```
=== PAIR A: Brittle Test ===

ORIGINAL (brittle — coupled to internal structure):
  test('addItem stores item in internal array') {
    cart.addItem({ id: 'sku-1', price: 15.00, qty: 2 })
    assert.equal(cart._items.length, 1)            // inspects private field
    assert.equal(cart._items[0].id, 'sku-1')       // inspects private field
  }

PROBLEM:
  Asserts on cart._items, a private implementation detail.
  Any refactor that changes the internal storage structure — Map,
  Set, normalized by ID — will fail this test even if behavior
  is identical.

REWRITE (behavior-focused):
  test('cart total reflects added item') {
    cart.addItem({ id: 'sku-1', price: 15.00, qty: 2 })
    assert.equal(cart.total(), 30.00)   // asserts on public output
  }

OBSERVED FAILURE (break the code to verify):
  Break: change addItem so it silently ignores the qty field (always stores qty=0).
  Failure message: "AssertionError: expected cart.total() to equal 30.00, got 0.00"
  This message is a lead. It points at the total() output and tells
  you the value is wrong. A developer can find the bug in one or two steps.

=== PAIR B: Over-Loose Test ===

ORIGINAL (useless — too vague to catch a bug):
  test('formatDate returns something') {
    const result = formatDate(new Date('2024-03-15'))
    assert.ok(result)                // only checks truthiness
  }

PROBLEM:
  assert.ok(result) passes as long as result is not null/undefined/empty.
  If formatDate returns "INVALID" or "undefined" or an epoch timestamp
  instead of a human-readable date, this test passes. It cannot catch
  the most obvious bugs in a date-formatting function.

REWRITE (specific assertion):
  test('formatDate returns ISO 8601 date string for a known date') {
    const result = formatDate(new Date('2024-03-15T00:00:00Z'))
    assert.equal(result, '2024-03-15')   // asserts on exact expected output
  }

OBSERVED FAILURE (break the code to verify):
  Break: change formatDate to return the raw timestamp integer instead of
  a formatted string.
  Failure message: "AssertionError: expected '1710460800000' to equal '2024-03-15'"
  The message names the function, shows what was returned, and shows
  what was expected. The bug is obvious from the failure alone.
```

Fill in this template with real tests from your codebase. The artifact is the pair of before/after tests, plus a one-sentence note for each on what observed failure confirmed the rewrite was working.

---

## Pitfalls

**Pitfall 1: Asserting on private fields or call counts**
The tell: your test reaches into `._privateField`, `.__dict__`, or uses `verify(mock).method().called(exactly(2))` to assert on internal implementation steps.
Fix: identify what the caller of this unit can observe — the return value, an effect on shared state, an outward message through a public seam — and assert on that instead. If the behavior truly cannot be observed from the outside, ask whether it is worth testing directly or whether it is adequately covered by higher-level tests that exercise it indirectly.

**Pitfall 2: Snapshot-everything change-detectors**
The tell: every test uses a snapshot assertion that stores the entire serialized output and compares it on each run. When you change anything about the output — even adding a harmless new field — the test fails and the "fix" is to update the snapshot. Snapshots stop being reviewed. The tests become change detectors, not behavior verifiers.
Fix: use snapshots selectively for cases where the full shape of the output is the actual contract (rendered HTML output, serialization format). For logic tests, assert on specific fields and values that represent the contract, not the entire output structure.

**Pitfall 3: Never seeing the test go red**
The tell: you write a test, it passes, you commit it, and you have never watched it fail. Six months later you discover the test was wrong all along — it was passing for the wrong reason.
Fix: before committing any new test, introduce a targeted break in the code that the test is supposed to catch. Watch it fail. Read the message. Then revert the break. This takes two minutes and is the most important discipline in this lesson.

**Pitfall 4: Over-loosening tests to stop flakiness**
The tell: a test is failing intermittently, so instead of diagnosing the nondeterminism, someone weakens the assertion — changes `assert.equal(result, 'expected')` to `assert.ok(result)`, or adds a wide tolerance, or removes the assertion entirely. The test turns green. The flakiness disappears. The test is now useless.
Fix: treat flakiness as a bug in the test setup, not in the assertion. Find the nondeterministic dependency — a network call, a real clock, ordering in an unordered collection — and control it. Stub time, seed randomness, sort collections before asserting. Weaken the assertion only when you have confirmed the looser assertion still catches the bugs you care about.

**Pitfall 5: Confusing brittle with thorough**
The tell: a developer defends a brittle test by saying it is "more thorough" because it checks more things. The test asserts on fifteen internal fields after each operation, and it does indeed catch many bugs — but it also breaks on every refactor.
Fix: thoroughness is not measured by the count of assertions but by the coverage of the public contract's edge cases. Thorough means: the happy path, the error path, the boundary cases, the contract-violating inputs. Not: all the internal state after each step. Separate those concerns. Test the contract thoroughly. Leave the internal state alone.

**Pitfall 6: Asserting on the mock you set up**
The tell: a test stubs a dependency to return a specific value, then the assertion checks that the value returned by the function under test matches... the value the stub was set up to return. The test is tautological — it is asserting that the function passed the stubbed value through, which it obviously did because you just told the stub to return that value.
Fix: use the stub to control the environment, but assert on what the system does with that environment — a transformation, a decision, an effect — not merely that the input value propagated to the output unchanged.

---

## Terms used

- **Observable behavior**: what a unit promises to the outside world — return values, effects on shared state, outward messages through public seams. The only valid target for a test assertion.
- **Public contract**: the formal statement of a unit's observable behavior as expressed through its public API: given these inputs, expect these outputs and effects.
- **Implementation detail**: the internal mechanism by which a unit produces its behavior — private fields, internal method call sequences, intermediate data structures. Never a valid target for a test assertion.
- **Brittle test**: a test coupled to implementation detail rather than observable behavior; it breaks when the mechanism changes even though the behavior is unchanged. Punishes refactoring.
- **Useless test / over-loose test**: a test whose assertions are so weak it cannot catch real bugs; it passes even when the code is broken.
- **Change-detector test**: a test that asserts the output equals whatever the code currently produces, making it fail when anything changes and providing no signal about correctness. A form of useless test.
- **Seeing a test fail (red-first)**: the discipline of observing a test in its red state — by writing it before the code, or by breaking the code after writing the test — to confirm it is capable of detecting the failure mode it is meant to catch.
- **Failure message**: the output produced when a test assertion fails. A good failure message names what behavior broke and points near the cause; a bad one is opaque and forces debugging.
- **Assertion**: the specific check inside a test that makes the test pass or fail; the expression of the expected observable behavior.
- **Test isolation**: the property that each test arranges its own state, does not depend on other tests having run first, and does not leave state that affects other tests. Required for deterministic results.
- **Nondeterminism**: a property of a test that produces different results on different runs without any change to the code under test — typically caused by real time, randomness, network calls, or ordering of unordered collections.
- **Test seam**: a place in the code where a dependency can be intercepted and replaced with a controlled substitute for testing purposes. The boundary at which the test accesses the unit under test.
- **Regression / tripwire**: a test whose primary value is catching a previously fixed bug if it reappears.
- **Arrange-Act-Assert**: the canonical three-phase structure of a test — set up the conditions, exercise the unit, check the result.
- **Confidence to change**: the feeling, backed by a reliable test suite, that you can modify code without fear of silently breaking existing behavior. Brittle tests erode this confidence even when they are catching nothing real.

---

## Going deeper

**Read:** The most precise statement of the "test behavior not implementation" principle is in the writing of Kent Beck (the originator of TDD) and in Martin Fowler's essay catalog at martinfowler.com — especially his writing on the difference between state verification and interaction verification, and on test doubles. Read those before proceeding.

**Practice:** Take a class or module from a codebase you know. Write three tests: one that is deliberately brittle (assert on a private field), one that is deliberately useless (assert only that the function returns something), and one that tests the public contract correctly. Then introduce a bug — change a return value, skip an effect — and observe which tests catch it and which don't. This exercise builds intuition faster than reading can.

**Practice:** Pick up a failing test from your CI history. Before fixing it, ask: did it fail because behavior changed, or because implementation changed? If the latter, is it worth rewriting rather than just updating?

**Bridge to Rung 5:** You now know how to write a test that fails for the right reason. The next question is: given finite time and test-writing energy, which behaviors should you write tests for at all? Not everything fails equally. A bug in your payment processing path costs far more than a bug in your admin dashboard footer. Rung 5 introduces **risk-based testing** — a systematic way to allocate test effort by the product of likelihood and impact, so you spend your investment where a failure would actually hurt. The discipline you built here (testing the contract, not the mechanism) is the prerequisite: you can only make a sensible risk-based allocation if you trust that the tests you write will actually catch real failures.
