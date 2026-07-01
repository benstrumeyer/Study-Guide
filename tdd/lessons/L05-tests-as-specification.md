# Rung 5 — Tests as Specification

> **The suite stops being a pile of checks and becomes a readable specification of what the system does.** Naming is the lever; asserting on what (state) rather than how (interaction) is the deeper skill.

**Tier:** Intermediate  ·  **Lesson handle:** A small feature written as a sequence of behavior-named tests so the file reads top-to-bottom as a spec, each test labeled state-based or interaction-based with the reasoning for that choice.

---

## Intuition

Imagine a technical book where the table of contents reads like this:

- Chapter 4: A transfer fails when the source account has insufficient funds
- Chapter 5: A transfer succeeds when funds are sufficient and posts to both ledgers
- Chapter 6: A transfer to a closed account is rejected with a specific error code
- Chapter 7: A zero-amount transfer is rejected before any ledger is touched

You have not opened a single chapter, but you already know a great deal about what the system is supposed to do. You know the rules the domain enforces, the failure modes worth caring about, and the rough boundaries of the feature. If one of those chapters later turned out to be missing, you would immediately sense a gap. If one of those chapters was retitled to "Chapter 4: calls `debit()` once and `credit()` once," you would feel the table of contents had betrayed you — it is describing the machinery, not the promise.

That is exactly the difference between a test suite that serves as a specification and one that does not.

A well-named test file is a table of contents for the system's promises. A reader — including the version of you that comes back to this code in eight months — can scroll through the test names and learn what the system is supposed to do without opening the production code at all. The names are chapter titles. Each test body is the proof that the chapter's claim holds right now, running on the actual code, enforced on every CI run.

This is a property that no other documentation artifact can claim. Comments can lie. Wiki pages drift. Architecture diagrams are optimistic. But a test named `transfers_fail_when_source_account_is_overdrawn` that is currently green is making a live, executable claim that that behavior exists in the code as it stands today. The moment someone accidentally removes the overdraft check, the test turns red, and the documentation screams.

The jump from rung 4 to rung 5 is the jump from thinking about tests as guards to thinking about tests as statements. You have been practicing the loop, you have been making small changes, you have been refactoring under green. Now you start asking a different question before you write each test: not "what should I verify?" but "what does this system promise, and how do I say that promise in one sentence?"

---

## What's actually happening

### Each test is an executable behavioral claim

When a test passes, it is asserting that a specific behavioral claim about the system is currently true. When it fails, it is announcing that the claim is no longer true. That framing is not poetic — it has practical consequences for everything: how you name the test, what you put in the assertion, how you decide when a test is doing too much.

A behavioral claim has two parts: a scenario and an expectation. The scenario is the situation you are describing — the inputs, the preconditions, the context. The expectation is the outcome you are guaranteeing — the returned value, the changed state, the observable effect on the outside world. A good test name encodes both parts so that a red line in a CI log is self-describing. When you see `FAIL: transfers_fail_when_source_account_is_overdrawn`, you know exactly which promise broke. When you see `FAIL: test_transfer_2`, you know nothing.

The deeper consequence is architectural. If you treat each test as a claim, you are forced to identify what your feature actually promises before you write the code. That is what the TDD loop has been trying to install since rung 1. By rung 5 you are ready to make it explicit: the test file is the specification, written first, one behavioral sentence at a time.

### Naming as documentation

Naming is the first-order lever for turning a test file into a specification. The name is the only part of the test that a reader sees without opening the test body. It is the only part that appears in a CI failure email, in a test-report summary, on a pull request's test tab. The name is load-bearing in a way that the test body is not.

There are many naming schemes. Some teams favor underscored sentences: `transfers_fail_when_source_account_is_overdrawn`. Some favor the Given/When/Then pattern as method names. Some use nested describe blocks — `describe("Account transfer") > describe("when source is overdrawn") > it("rejects the transfer")` — and compose the specification sentence from the nesting. None of these is inherently better. The critical property is consistency: once you pick a scheme, the entire file follows it, so the reader's eye can parse the structure without decoding a different convention every few lines.

The names to avoid are:

- **Vague coverage names**: `test_transfer`, `user_test`, `works`. These tell you what code path was touched, not what behavior was verified. When the test fails, you have no idea what broke.
- **Mechanism names**: `test_transfer_calls_debit_before_credit`. This names the implementation detail, not the behavior. If you refactor to a different internal sequencing that still produces the correct ledger outcome, this test screams red when nothing actually broke.
- **Enumerated names**: `test_transfer_1`, `test_transfer_2`. Enumeration is a sign that the author did not yet have a mental model of what the behaviors were. The cure is to stop and list the behaviors as sentences before writing any tests.

Notice how different these names feel to read:

```
# A spec-style test file for account transfers
transfers_are_rejected_when_source_account_is_overdrawn
transfers_post_a_debit_and_credit_when_funds_are_sufficient
transfers_to_closed_accounts_are_rejected_with_ACCOUNT_CLOSED_error
zero_amount_transfers_are_rejected_before_any_ledger_entry_is_written
concurrent_transfers_never_overdraw_the_source_account_below_zero
```

versus:

```
test_transfer
test_transfer2
transfer_should_work
test_overdraft
test_edge_cases
```

The first list reads. The second list does not. The first list can be extracted from the file and shown to a product manager who does not write code, and they would be able to verify whether the list matches the spec they wrote. The second list is opaque even to the engineer who wrote it.

### Living documentation

Documentation that cannot drift silently is a rare thing. Living documentation is the name for documentation that is mechanically coupled to the behavior it describes, so that when the behavior changes the documentation immediately becomes visibly wrong.

Tests are the canonical example of living documentation. A comment that says "this method rejects overdrawn accounts" can survive unmodified through five refactors that silently break the overdraft check. The test named `transfers_are_rejected_when_source_account_is_overdrawn` cannot. The moment the overdraft check disappears, the test turns red. The documentation has not drifted — it has turned into a visible alarm.

This is the property that makes spending time on naming worth the investment. When you write a vague name, you are not just losing readability — you are degrading the documentation's ability to point at a specific broken promise. A red line that says `FAIL: test_transfer_2` tells you that something in the transfer code broke. A red line that says `FAIL: transfers_are_rejected_when_source_account_is_overdrawn` tells you that the overdraft protection broke. The second failure message saves fifteen minutes of investigation before you even open the code.

The living documentation property is also why tests are a better specification artifact than most alternatives. A requirements document in a wiki lists what the system should do. A test file specifies what the system currently does. When a requirement changes, the engineer updates both the code and the test. If the engineer updates the code but forgets the wiki, the wiki lies. If the engineer updates the code but forgets the test, the test turns red and refuses to let the lie stand.

### State vs interaction assertions

This is the deeper skill of rung 5, and it requires a concept that will receive much fuller treatment in rung 7. For now, the distinction is sharp and practical.

A **state-based assertion** checks the result: the return value of a function, the new state of an object, the contents of a database, the output of a method. It does not care how the code produced that result — only that the result is correct. State-based assertions survive any refactor that preserves behavior because they are not coupled to the internal structure.

An **interaction-based assertion** checks that a collaborator was called in a specific way: that a method was invoked, that it received specific arguments, that it was called a certain number of times. It cares about how the code produced the result — specifically, which other objects it talked to and how.

Neither is wrong. The question is which one you should reach for by default, and why.

The default should be state-based assertions, for a straightforward reason: they are coupled to the contract, not the mechanism. The contract of a bank transfer is that the source balance decreases and the destination balance increases by the right amount. That is state. An assertion that checks the resulting balances will pass through any internal refactor that preserves those outcomes — whether you use a transaction, a saga, an event, or any other mechanism.

An interaction-based assertion that checks whether a `Ledger.debit()` method was called once with the right arguments is coupled to the mechanism. If you refactor to a different internal model — say, posting a single journal entry instead of a debit/credit pair — the interaction assertion breaks even though the external behavior is identical. The test has false-failed: the contract was not broken, but the test says it was.

Interaction assertions earn their place when the interaction itself is the observable behavior from the outside. If your system is supposed to send an email when a transfer completes, and you cannot cheaply observe a sent email in a state-based way, checking that a `Mailer.send()` method was called with the right arguments is entirely legitimate. The observable side-effect is the point. Rung 7 will go much deeper on when each style is appropriate and how to reason about the London/Detroit split. For now, the rule of thumb is: assert on what you promised, not on how you deliver it.

### Asserting what, not how

The principle of asserting what not how is the practical expression of the state/interaction distinction, stated as a writing habit.

The tell is catching yourself checking internal call counts, execution order between private methods, intermediate values that are never visible outside the unit, or the specific sequence in which side effects happen inside the module. These are assertions about mechanism.

The rewrite toward intent asks: what would a caller who was promised a certain behavior want to know? They want to know that the balance changed by the right amount. They want to know that the error code returned is the right one. They want to know that the email arrived. They do not want to know that `debit()` was called before `credit()` unless that sequencing is literally the contract — unless there is a rule saying "debit must always happen before credit" and that rule is in the requirements.

Here is a concrete example. Suppose you are testing an order-processing service. The naive interaction-heavy version might look like:

```
# mechanism-focused
verify that discount_calculator.calculate() was called with order.items
verify that tax_engine.compute() was called with subtotal
verify that payment_gateway.charge() was called with total
```

The state-focused version looks like:

```
# behavior-focused: what did the caller get?
the returned invoice total reflects the correct discount and tax
the order status is CONFIRMED after processing
the customer receives a confirmation with the correct amount
```

The first version is an x-ray of the internal wiring. Any refactor that changes the internal sequence — even if it produces the same result — breaks these tests. The second version describes outcomes. They survive internal reorganization because they do not care about the wiring.

---

## The workflow (copy this)

Use this workflow whenever you are writing a new feature or revisiting an existing one.

1. **List the behaviors as sentences.** Before writing any test code, write a plain-English list of every behavioral promise the feature makes. One sentence per behavior. Use active voice with a subject and a result: "A transfer fails when the source balance is insufficient." Do not write code yet.

2. **Write one test per behavior, named as the sentence.** Turn each sentence into a test name. Translate the sentence into your naming scheme. Write the test body to match the behavioral claim: arrange the scenario, act on the system, assert the expected outcome.

3. **For each test, decide: state-based or interaction-based?** Ask yourself: is the observable thing here a resulting state — a value, a stored record, an error — or is the observable thing the fact that a specific side effect was triggered? If state, write a state assertion. If triggered side effect, an interaction assertion may be appropriate. Write a one-line comment inside the test recording your reasoning: `# state: checking returned balance after transfer` or `# interaction: mailer call is the observable effect`.

4. **Read the file top-to-bottom as a specification.** When all the test stubs are in place (they can be failing or empty), scroll through the file and read only the test names. Ask: does this read as a spec? Are there obvious gaps? Are there behaviors you implied in the code but never named as a test? Fill the gaps before implementing.

5. **Implement to make each test pass in the order you listed them.** Follow the loop from rungs 1-4. When you reach green, refactor. The file should remain readable as a spec throughout.

---

## Produce the artifact

This is the template for a spec-style test file outline. Fill it out for your feature before writing any production code. The justification column is the key discipline — it forces you to be explicit about why you chose state or interaction for each test.

```
# Spec outline: <Feature name>
# Date: <date>
# Author: <you>
#
# Behavioral sentence -> test name -> assertion type -> justification
#
# -----------------------------------------------------------------------

BEHAVIOR:
  A transfer fails when the source account has insufficient funds.
TEST NAME:
  transfers_fail_when_source_account_is_overdrawn
ASSERTION TYPE:
  State-based
JUSTIFICATION:
  The observable outcome is the rejection/error value returned to the caller.
  Internal mechanism (which guard clause fired) is not part of the contract.

# -----------------------------------------------------------------------

BEHAVIOR:
  A transfer succeeds when funds are sufficient and posts to both ledgers.
TEST NAME:
  transfers_post_correct_debit_and_credit_when_funds_are_sufficient
ASSERTION TYPE:
  State-based
JUSTIFICATION:
  The observable outcomes are the updated source and destination balances.
  These are the contractual guarantees. Internal sequencing is not.

# -----------------------------------------------------------------------

BEHAVIOR:
  A transfer to a closed account is rejected with a ACCOUNT_CLOSED error code.
TEST NAME:
  transfers_to_closed_accounts_are_rejected_with_ACCOUNT_CLOSED
ASSERTION TYPE:
  State-based
JUSTIFICATION:
  The error code returned is the contract. No side effects involved.

# -----------------------------------------------------------------------

BEHAVIOR:
  A transfer triggers a confirmation email to the sender on success.
TEST NAME:
  successful_transfers_send_a_confirmation_email_to_sender
ASSERTION TYPE:
  Interaction-based
JUSTIFICATION:
  The observable behavior IS the outbound email call. There is no
  returned state to check. The mailer side-effect is the promise.
  (Caveat: if we can inspect an email outbox state later, prefer that.)

# -----------------------------------------------------------------------

BEHAVIOR:
  A zero-amount transfer is rejected before any ledger entry is written.
TEST NAME:
  zero_amount_transfers_are_rejected_before_any_ledger_mutation
ASSERTION TYPE:
  State-based (with optional interaction guard)
JUSTIFICATION:
  Primary check: no balance changes in either account (state).
  Secondary check (optional): ledger.write() was never called (interaction).
  The "before any mutation" language in the requirement makes the
  interaction guard meaningful — it is part of the contract, not just
  an implementation detail.

# -----------------------------------------------------------------------

# After filling this outline, scroll through and read only the TEST NAME rows.
# Does it read as a table of contents for the feature?
# If not, revise names before writing any code.
```

---

## Pitfalls

**Pitfall 1: Vague names that throw away the failure line's value**

The tell: your test names include words like `works`, `test_user`, `test1`, `handles_it`, or `edge_case`. When one of these fails in CI, you cannot determine what broke from the name alone.

Fix: before every test, write the behavioral sentence first. If you cannot write the sentence, you do not yet have a clear behavioral claim. Stop and clarify the requirement before writing the test.

**Pitfall 2: The one mega-test that asserts five behaviors**

The tell: a single test body contains multiple unrelated assertions — it checks the returned value, the updated balance, the emitted event, the logged entry, and the email notification all in one test. When it fails, you do not know which of the five behaviors broke.

Fix: one behavior, one test. Split the mega-test into individual tests, each named for the behavior it verifies. The rule of thumb: if you cannot name the test with a single behavioral sentence, it is doing too much.

**Pitfall 3: Interaction assertions used by default instead of by choice**

The tell: every test checks that specific methods were called on collaborators. The test file reads like an execution trace: "called A, then called B with argument X, then called C once." This happens when a developer reaches for mocking as the primary testing strategy without asking whether state is available.

Fix: for each test, ask the question explicitly: is there a state I can check instead? If the answer is yes, prefer the state assertion. Reserve interaction assertions for cases where the triggered side effect is the observable promise, or where state is genuinely inaccessible without invasive changes.

**Pitfall 4: Names that describe the method, not the behavior**

The tell: test names look like API documentation — `test_transfer_method`, `test_getBalance_returns_float`, `test_Account_constructor`. These describe what code you exercised, not what behavioral promise you verified.

Fix: flip the perspective. Instead of "what method did I call?", ask "what does the system promise in this scenario?" The method is the mechanism; the promise is the behavior. Name the promise: `account_balance_reflects_all_posted_credits`, not `test_getBalance`.

**Pitfall 5: Tests that document the current code's guts rather than its contract**

The tell: you read a test and think "this test would break if I changed the internal implementation, even if the behavior stayed exactly the same." The test has become a transcript of how the code works today, not a specification of what it guarantees.

Fix: ask yourself "would a user of this code care about what this test checks?" If the answer is no, the test is documenting internals rather than the contract. Rewrite toward the observable outcome that the caller depends on.

**Pitfall 6: An inconsistent naming scheme that makes the file unreadable as a spec**

The tell: some tests use Given/When/Then, others use underscored sentences, others use camelCase descriptions, and a few use vague single words. The file looks like it was written by five different people with five different intentions. Reading through the names does not feel like reading a specification.

Fix: pick one scheme and document it in a comment at the top of the file or in the team's testing conventions. Enforce it in code review. Consistency matters more than which convention you pick, because a consistent naming scheme lets the reader's eye parse meaning without decoding the convention on each line.

---

## Terms used

- **Living documentation**: documentation that is mechanically coupled to the code it describes, so that when the code's behavior changes the documentation turns visibly wrong (goes red) rather than silently drifting. Tests are the canonical example.

- **Behavioral claim**: the assertion embedded in a single test that a specific scenario produces a specific outcome. A passing behavioral claim means the system currently honors that promise; a failing one means the promise is broken.

- **Test naming scheme**: the consistent syntactic convention a team uses to express behavioral claims as test names — underscored sentences, Given/When/Then nesting, describe/it hierarchies, or others. The scheme matters less than its consistent application across the file.

- **Specification (executable)**: a description of the system's expected behavior written in a form that can be run against the implementation. A test suite written spec-style is an executable specification: it documents what the system should do and simultaneously verifies that it does.

- **State-based assertion**: an assertion that checks a resulting value, a changed object state, or a stored record after the system under test acts. Does not inspect how the result was produced; survives any behavior-preserving refactor.

- **Interaction-based assertion**: an assertion that checks whether a collaborator was called, how many times, and with what arguments. Couples the test to the implementation's internal wiring. Appropriate when the triggered side effect is itself the observable behavioral promise.

- **State verification**: the practice of confirming correct behavior by examining the resulting state of the system after an action; synonymous with state-based assertion in usage.

- **Interaction verification**: the practice of confirming correct behavior by examining how the system communicated with its collaborators; synonymous with interaction-based assertion in usage.

- **Contract**: the externally visible promises a piece of code makes to its callers — its inputs, outputs, error conditions, and side effects. Tests should assert the contract, not the implementation that fulfills it.

- **Intent vs mechanism**: the distinction between what a system promises (intent) and how it delivers that promise (mechanism). Spec-style tests name and assert on intent; mechanism-focused tests name and assert on internal execution details.

---

## Going deeper

**Read:**
- Kent Beck's _Test-Driven Development: By Example_ for the original articulation of tests as communication. Dan North's early writing on Behaviour-Driven Development extended this into the explicit claim that tests should be behavioral sentences — BDD as a naming discipline, not a tool category.

**Practice:**
- Take an existing test file in a codebase you work in. Read only the test names. Ask: if you had never seen this code before, would you know what the system promises? Write down every behavioral claim that is missing from the list. Add tests for the gaps. Then rename every vague test using the sentence pattern. Notice how the file changes.
- Write a new feature's test file entirely in spec-outline form (the artifact template above) before writing any production code. When you are done implementing, show just the test names to a colleague who did not write the feature and ask them to describe the feature back to you. If they get it right from the names alone, the file is working as a spec.

**Bridge to Rung 6:**
Rung 5 teaches you to write tests that read as a specification. Rung 6 asks a harder question: what happens when writing a clear behavioral test is painful? When the test requires intricate setup, elaborate mocking, or contorted arrangement to get the system into the scenario you need — that pain is a signal. Not a signal that you are bad at testing. A signal that the design of the production code is resisting the test. Rung 6 is about learning to read test pain as a coupling diagnosis. The same instinct that makes you name tests as behavioral sentences — describing the contract, not the mechanism — will start pointing you toward the design changes that make the contract testable in the first place.
