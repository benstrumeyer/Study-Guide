# L05 — Contract, Not Implementation

> **Every detail you pin down is a promise you've made not to change it cheaply**: assert on what a caller observes, not on the private gears that got you there.

**Tier:** Intermediate  ·  **Lesson handle:** A rewritten test (or a one-sentence justification) for each interaction assertion in a unit under review — classifying it as either a genuine observable contract or an internal step that should be dropped.

---

## Intuition

Picture a vending machine on a street corner. You walk up, slot in your coins, press the button for a cola, and a cold can drops into the tray. That's the contract: money in, correct drink out. You, the caller, don't care whether the machine's internal conveyor belt moved left or right, how many times the internal coin-counting mechanism incremented an internal variable, or in what order the refrigeration motor and the dispense solenoid fired. Those are private mechanical decisions. The manufacturer can redesign the internals completely — swap out a mechanical counter for a digital one, reverse the belt direction, replace the motor with a different model — and as long as money in still yields correct drink out, you have no complaint. The contract was honored.

Now imagine you're a maintenance engineer, and you've written a test that says: "after a customer presses the cola button, the solenoid must fire, then the motor must activate, then the belt must move exactly 3 centimeters to the left." You've just made three promises you didn't need to make. When the manufacturer decides to move the belt 3.1 centimeters, or reverse direction because the new model's layout is mirrored, your test breaks — even though every customer still gets their cola. You've wired your test to the machine's internals, not to the machine's promise. Every failing test now demands investigation. Is this a real regression? Did something stop working for customers? No — but you can't know that at a glance, because you wrote a test that conflates mechanism with outcome.

This is the central insight of rung 5: **the contract is the promise to callers; the implementation is the private means of honoring it**. Tests should be written from the caller's perspective — what did I observe? — not from an internal supervisor's perspective — what did the unit do to itself?

The flip side is equally important, and it's the nuance most developers miss when they hear "don't assert on interactions." Some interactions genuinely are the contract. If a user triggers a "reset password" action, the contract includes: an email was sent to the user's address. Not "an email library was called" in the internal sense, but "an email landed in an external system that the user will receive." That is observable. That is meaningful to callers. Asserting that it happened is absolutely testing behavior, not implementation — the distinction is whether the interaction is an external promise or an internal step that happens to be visible through a mock.

Keep the vending machine in mind throughout this lesson. Contract: drink comes out. Internal detail: how the gears turned. Observable external effect: the drink is cold and sealed (also part of the contract). The moment you find yourself testing gear rotation counts, ask: does a customer depend on this?

---

## What's actually happening

### Defining contract and implementation

A unit's **contract** is everything a caller legitimately observes and depends on:

- **Return values and outputs:** what the function returns, what it writes to a shared data structure, what it emits on an output channel.
- **Observable state changes:** the state of an object after a method call, as read through its public interface.
- **External effects that callers depend on:** an email sent to a user, a charge applied to a payment gateway, a record written to a persistent store that other parts of the system read.

The **implementation** is everything else:

- Which private helper methods were called, and in what order.
- Which internal variables were incremented.
- How many times an internal formatting function ran.
- Whether computation happened eagerly or lazily, in a loop or through recursion.

The line is not always obvious, which is why this rung takes real practice. The guiding question is: **does a caller outside this unit observe or depend on this detail?** If yes, it's contract. If no, it's implementation.

### State-based assertions survive refactors

When you assert on output or resulting state, your test makes a minimal claim: "given this input, the observable world looks like this afterward." A refactor that preserves that outcome — restructured internals, renamed helpers, reordered operations — leaves the test green. The test is checking the what, and the what didn't change.

A **state-based assertion** looks like: the returned list has length 3, the account balance is now 400, the serialized string matches this format. It does not care how the function arrived there.

### Interaction assertions and when they're right

An **interaction-based assertion** checks that a collaborator was called in a certain way. These assertions are powered by mocks and spies, and they are not inherently wrong — they become wrong when the interaction being asserted is an internal step rather than an external promise.

The spectrum runs like this:

```
Pure state assertion
  ← "The returned balance is 400"

Observable-effect interaction assertion
  ← "The payment gateway was charged exactly once with amount 400"

Internal-step interaction assertion  ← avoid this end
  ← "The internal fee-calculator helper was called with (400, 0.02)"
```

The left end is almost always correct — it asserts on what callers see. The middle is often correct — whether a payment gateway was charged once is an externally meaningful fact; it's part of the system's contract with the world. The right end is almost always wrong — whether an internal helper was called is a private mechanical decision.

The practical test for an interaction assertion: **would a caller outside this unit, or a stakeholder reading the requirements, care whether this happened?** "An email was sent" — yes, the user cares. "The internal email-formatter was invoked before the dispatcher" — no, only the current implementation cares.

### The promise metaphor

Think of every assertion as a promise. You're promising: "this detail will be true after every valid change to this codebase, forever, or my test will go red and someone will have to fix it." State-based assertions on meaningful outputs are cheap promises — the behavior they protect is the same behavior product requirements describe, so the promise only breaks when something real breaks. Interaction assertions on internal steps are expensive promises — they break whenever a developer improves, reorganizes, or optimizes internals without changing a single behavior, generating investigative overhead with zero customer value.

When you write a test, ask: "am I willing to maintain this promise through every future refactor?" If the answer is "only if the implementation stays exactly like this," you've written an implementation promise, not a contract promise.

### The mockist/classicist tension

You'll hear this framed as the debate between the London (mockist) school and the Detroit (classicist) school of TDD. The mockist school isolates a unit from all collaborators with mocks and asserts heavily on interactions; the classicist school wires real collaborators together and asserts on resulting state. This rung doesn't adjudicate that entire debate — the TDD guide covers it — but it identifies the failure mode that mockist-style testing slides into: because mocks make every interaction visible, the temptation is to assert on all of them. The discipline required is to assert only on the ones that are genuine contract.

Classicist-style tests are naturally immune to this failure because they don't have mocks to over-assert on. But they have their own failure modes (coarser localization, harder setup, slower feedback loops). The right synthesis is: use the lightest double that enables the test (rung 4), and when you have a mock or spy in hand, ask the rung-5 question before asserting on its interactions.

### Snapshot tests and the whole-guts problem

Snapshot testing is a common offender at the implementation end of the spectrum. A snapshot test that captures a full rendered output — including incidental whitespace, implementation-specific ordering, auto-generated class names, internal nesting structure — is asserting on the entire implementation surface. It will go red every time an internal change happens, even a safe one. Snapshots are not inherently wrong; a snapshot of a stable, meaningful output (the final rendered HTML of a semantic component, the canonical serialized form of a wire format) can be a valid contract assertion. But a snapshot of an internal intermediate representation, or of layout details that callers never inspect directly, is pinning implementation.

The question applies to snapshots as to mocks: is this snapshot covering what callers depend on, or is it covering what happened to be true about how the unit was built today?

---

## The workflow (copy this)

Use this four-step loop whenever you're writing a new test or reviewing an existing one.

**Step 1: Write down what a caller actually observes.**

Before touching test code, write a sentence (or a brief list) answering: "After this operation, what can a caller see or measure?" This forces you into the caller's perspective. Be specific. "The function returns the filtered list" is concrete. "The function processes items correctly" is not.

**Step 2: Assert on that — and only that.**

Turn the observation into an assertion. If your observation was "the account balance is 150 after a 50-unit withdrawal from a 200-unit account," write exactly that assertion. Do not add assertions about which internal method computed the balance.

**Step 3: For each interaction assertion, ask the contract question.**

Look at every `verify(mock.method(...))` or `expect(spy).toHaveBeenCalledWith(...)` line in the test. For each one, ask: "Is this interaction an external promise, or an internal step?" Apply the stakeholder test: would a product requirement, an API contract, or a downstream caller break if this interaction did not happen? If yes, keep the assertion. If no, remove it and check whether your step-2 state assertion already covers the behavior.

**Step 4: Keep promises, drop steps.**

After the audit, what remains should be assertions about externally observable things: return values, resulting state, external effects that matter. What's gone should be assertions about internal mechanics. If removing an interaction assertion leaves the test feeling incomplete, that usually means the state assertion from step 2 wasn't thorough enough — tighten the state assertion, don't restore the internal-step assertion.

Run this loop both when writing new tests from scratch and when you encounter a test that's breaking on a "safe" refactor. A test that breaks on a safe refactor is almost always pinning an internal step it didn't need to pin.

---

## Produce the artifact

The deliverable for this lesson is a **Contract vs. Implementation Worksheet** — applied to a real unit you're testing. Here is the template:

```
CONTRACT VS. IMPLEMENTATION WORKSHEET
======================================

Unit under review: <ClassName / function name>

--- OBSERVABLE PROMISES (the contract) ---

List every thing a caller outside this unit can observe or depend on:

1. Return value: _______________________________________________
2. State change (observable through public interface): __________
3. External effect (email sent, charge applied, record written): ___

--- EXISTING INTERACTION ASSERTIONS ---

For each interaction assertion in the current test, classify it:

| Assertion                          | External promise or internal step? | Keep / Drop |
|------------------------------------|-------------------------------------|-------------|
| mock.emailer.send() called once    | External promise (email was sent)   | KEEP        |
| helper.formatAmount() called with  | Internal step (not a contract)      | DROP        |
| gateway.charge(400) called once    | External promise (charge applied)   | KEEP        |
| counter.increment() called 3 times | Internal step                       | DROP        |

--- THE REWRITE ---

Original "how" test (asserting on internal step):
```
test("processes payment") {
  // arrange ...
  payment.process(400)
  verify(internalFeeCalculator).compute(400, 0.02)   // internal step
  verify(internalFormatter).format(anyAmount())      // internal step
}
```

Rewritten "what" test (asserting on observable outcome):
```
test("charges the gateway the full amount after fees") {
  // arrange ...
  payment.process(400)
  verify(gateway).charge(392)    // external promise: the charge happened
  // state: confirm no exception, or check returned receipt
}
```

--- JUSTIFICATION (if you kept an interaction assertion) ---

Write one sentence explaining why the interaction IS the contract:
"Asserting that gateway.charge() was called exactly once is a contract assertion
 because the business requirement is that a customer is charged exactly once per
 transaction, never zero times (lost revenue) and never twice (double-charge)."
```

Fill this worksheet for any unit you find yourself wanting to test. The discipline of listing observable promises before writing assertions is the habit rung 5 is building.

---

## Pitfalls

**Pitfall 1: Asserting on private methods — "The test reached inside the unit."**

The tell: the test calls a private or package-internal method directly, or uses a mock to verify that an internal helper was invoked. Some test frameworks allow reaching into private methods; just because you can doesn't mean you should.

Fix: Ask what the private method's output eventually causes in the public interface. Assert on that public outcome instead. If there's no way to observe the effect publicly, either the behavior doesn't matter to callers (in which case drop the assertion) or the design needs a seam — a small, focused collaborator with its own contract test.

**Pitfall 2: Verifying call order that doesn't matter — "The test cares about sequence, not outcome."**

The tell: the test uses ordered interaction verification (`InOrder`, `inSequence`, or similar) to assert that method A happened before method B, even though the end state would be identical regardless of order.

Fix: Ask whether the order is a real requirement. If a fee must be calculated before a charge is applied, that might be a real invariant — but express it as a state assertion: the charge amount reflects the fee. If the order just happens to be how the current code runs, drop the ordered assertion. Order verification is extremely brittle; it breaks on any optimization or refactor that resequences independent operations.

**Pitfall 3: Snapshot tests that pin the whole guts — "Snapshot as accident record."**

The tell: a snapshot test that was created with `--updateSnapshot` the first time, capturing the full output including internal nesting, generated keys, incidental whitespace, or implementation-specific field order. Every refactor of the internal representation breaks it. Developers routinely update the snapshot without reading it, which means the test catches nothing real.

Fix: Write narrow assertions on the parts of the output that are contract. If the full serialized output really is the contract (a wire format, a stable API response), a snapshot is fine — but review it carefully when it breaks instead of accepting the update reflexively. Prefer explicit property assertions over full-snapshot assertions when only some properties matter.

**Pitfall 4: Over-specifying so that refactors cascade — "The test is a transcript of the implementation."**

The tell: the test reads like a step-by-step description of the current code: "first this mock is called with these args, then that mock is called, then this counter is checked." There is a one-to-one correspondence between implementation lines and test assertions. Any internal change — even extracting a helper, inlining a loop, reordering independent operations — breaks multiple tests simultaneously.

Fix: Pull back to the state-based or observable-effect assertions from step 2 of the workflow. If you find the test is essentially restating the implementation in test syntax, the test has zero predictive value (it can only catch changes that the developer didn't intend to make) and high maintenance cost. Rewrite from the caller's perspective.

**Pitfall 5: Mistaking a side effect's mechanism for the side effect — "It's not that the adapter was called; it's that the email was sent."**

The tell: the test asserts `verify(emailAdapter.send(...))` and considers that proof that an email was sent, but the assertion is really about calling an adapter, not about the email. If the adapter's `send()` method silently swallows the message or connects to the wrong service, the test passes.

Fix: Recognize that what the contract requires is "an email was sent." In a unit test, asserting that the adapter was invoked with the correct address and body is a reasonable proxy for this — but frame the assertion as a contract assertion about the effect, not a mechanism assertion about the adapter. Name it that way in the test. And separately, have an integration-level test (or a contract test on the adapter itself) that verifies the adapter actually does what it claims. The unit test's interaction assertion is honest only when it's backed by a separate test of the adapter's real behavior.

**Pitfall 6: Confusing "internal visibility" with "contract" — "I can see it through the mock, so it must matter."**

The tell: the developer looks at a mock's interaction log and, because all those calls are right there, asserts on all of them. The mock makes internals visible; visibility is mistaken for importance.

Fix: Visibility is not relevance. Mocks and spies surface everything the unit does; contract tests should assert only on what callers care about. The heuristic: if you removed this assertion and the test still protected every behavior a user or downstream system depends on, the assertion was redundant. Remove it.

---

## Terms used

- **Contract:** A unit's externally observable promise — its inputs, outputs, and visible effects — as opposed to its internal implementation. The contract is what callers legitimately depend on.

- **Implementation detail:** The internal steps (private methods, call order, helper counts) by which a unit fulfills its contract. Tests that assert on these break on harmless refactors, generating investigative overhead without catching real bugs.

- **State-based assertion:** An assertion on the result or resulting state a caller observes. Survives behavior-preserving refactors because it cares only about outcomes, not about the path to get there.

- **Interaction-based assertion:** An assertion that a collaborator was called in a certain way. Appropriate when the interaction is itself an external contract — an email sent, a gateway charged — and inappropriate when the interaction is an internal step visible only because a mock makes it visible.

- **Observable effect:** An externally meaningful consequence (an email sent, a gateway charged once, a record written to a persistent store) that is a genuine part of the contract and worth asserting on.

- **Mock:** A double pre-programmed with expectations that fails the test if the specified interactions do not occur. Powerful, but tempts the developer to assert on all interactions rather than only contractually meaningful ones.

- **Spy:** A double that records how it was called so the test can inspect those calls afterward. Lighter than a mock; the test decides what to assert after the fact, which gives more flexibility to assert only on contract-relevant calls.

- **Stub:** A double that returns canned answers, feeding controlled input into the code under test. Does not assert on calls; used to control the environment, not to verify behavior.

- **Brittle test:** A test that breaks on changes that preserve behavior, imposing maintenance cost without catching real bugs. Implementation-asserting tests are systematically brittle.

- **Robust test:** A test that stays green through behavior-preserving refactors and goes red only for real behavioral regressions. Contract-asserting tests tend toward robustness.

- **Over-mocking:** Wrapping a unit in so many mocks and asserting on so many interactions that the test restates the implementation. The test can pass while the real collaboration is broken because it's testing wiring, not outcomes.

- **Classicist (Detroit) school:** The testing style that prefers real collaborators and asserts on resulting state; naturally avoids the implementation-assertion trap because there are no mocks to over-assert on.

- **Mockist (London) school:** The testing style that isolates a unit with mocks and asserts on interactions; requires the rung-5 discipline to keep only contract-level interaction assertions and drop internal-step ones.

- **Stable assertion boundary:** A deliberately chosen layer at which tests assert, drawn so that internal refactors do not cascade into mass test rewrites. Contract-level assertions naturally sit at a stable boundary; internal-step assertions do not.

- **Confidence and changeability:** The north star of testing — tests exist to enable safe change, not to satisfy a coverage number. A test suite that breaks on safe refactors erodes changeability even if it technically has high coverage.

---

## Going deeper

**Read:**

- The classic formulation of "test behavior, not implementation" appears in discussions of the classicist/mockist distinction. If you haven't read the TDD guide in this series, rung 5 of that guide covers the Detroit/London schools and the refactor-tolerance tradeoff directly.
- The idea of a "contract" maps closely to Bertrand Meyer's design-by-contract thinking, though you don't need to study that formally — the caller-perspective heuristic in this lesson captures the practical version.

**Practice:**

- Take any test you wrote this week that uses a mock or spy. Run the contract-vs-implementation worksheet on it. For each interaction assertion, write one sentence of justification. If you can't justify it, remove it and verify the test still protects what matters.
- Introduce a behavior-preserving refactor to the production code under test — extract a private helper, inline a loop, reorder two independent operations — and observe which tests go red. Any test that breaks is pinning an implementation detail. Rewrite it.
- Look at a snapshot test in your codebase. Identify which parts of the snapshot are contract (a downstream caller would break if these changed) and which parts are incidental. Narrow the assertion to the contract parts.

**Bridge to Rung 6 — Fixtures, Factories, and Builders:**

Writing contract tests exposes a quiet upstream problem: if it's hard to construct the inputs and context a unit needs, tests start over-specifying just to get the unit into a testable state — and complexity in setup creates pressure to reuse setup, which creates the over-shared fixture. Rung 6 addresses this directly. Factories and builders let you produce valid-by-default test objects and override only the one salient field your contract test depends on, keeping the test's intent visible and the setup minimal. The discipline of rung 5 (assert only what matters) pairs naturally with the discipline of rung 6 (arrange only what matters). Together they form the habit of writing tests that read as precise, local, honest statements about behavior — which is what a test suite that enables confident change looks like.
