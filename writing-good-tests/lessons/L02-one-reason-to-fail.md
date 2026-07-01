# One Reason to Fail: Single Behavior and Names That Read as Sentences

> **The name is the failure report written in advance**: a test that guards exactly one behavior turns a red bar into a sentence — you know what broke before you open a file.

**Tier:** Beginner  ·  **Lesson handle:** Find a test that checks more than one behavior, split it into separate tests each guarding one behavior, and rename each so the name states what happens and under what condition.

---

## Intuition

Imagine a building's electrical panel. In an older wiring job, the whole ground floor runs through a single fuse — lights, outlets, the refrigerator, the dishwasher, all of it on one circuit. When that fuse blows at 2 AM, you know power is out somewhere on the ground floor. What you do not know is why. Was it the dishwasher heating element? A lamp that shorted? Someone plugging in a space heater that drew too much current? You have to start working backward in the dark, literally, to find the cause.

A modern panel has circuit breakers, each protecting one circuit and labeled. When the breaker for "Kitchen Appliances — East Wall" trips, the diagnosis is already printed on the panel door. You walk directly to that circuit, you do not wonder whether the living room lights are involved, and you fix the thing that tripped.

Tests work the same way. A test that checks whether creating a user record also sends a welcome email and also logs the event is a single fuse protecting three unrelated circuits. When it goes red, the red bar tells you "UserCreation_test failed." Full stop. You still have to open the test, read the body, figure out which of the three things broke, and mentally separate the setup that matters for that thing from the setup that does not. This is the hidden tax on multi-behavior tests: the tax is paid not when you write the test, but every single time it fails.

Three separate tests — one for the record creation, one for the welcome email, one for the event log — are three labeled circuit breakers. When the email test goes red, the label reads: `creates_welcome_email_when_user_registers`. You already know what broke. You walk directly to the email-sending code. No archaeology required.

There is a second force at work here that is easy to overlook: the name. A circuit breaker's label is only useful if it describes the actual circuit. A label that reads "Circuit 7" tells you nothing at 2 AM. A test named `test_user_2` is Circuit 7. It is a number, not a sentence. But a test named `registration_sends_welcome_email_to_the_address_provided` is a sentence. That sentence is the failure report, written before the failure ever happened. When CI goes red and you see that name in the output, you have already been handed the first two paragraphs of your bug report. The test name is not a formality. It is the primary interface between a failing test and the engineer who needs to fix it.

---

## What's actually happening

### One reason to fail does not mean one assertion per test

This is the most common misreading of the principle, and it is worth clearing up immediately so it does not cause you to over-split tests into uselessness.

"One reason to fail" means one **behavior under test** — one nameable, observable thing the code is supposed to do. A behavior can have multiple observable consequences, and you may legitimately assert on all of them in a single test as long as every assertion is describing the same coherent outcome.

Consider a function that parses a date string into a structured date object. The behavior is: parsing a valid ISO date string produces the correct year, month, and day. Asserting on year, month, and day separately — three assertions in one test — is not a violation of one reason to fail. Those three assertions are all describing the same outcome: the parse succeeded and produced the right result. If any one of them fails, the failure is still "the parse produced the wrong result." The single behavior is intact.

Contrast that with a test that parses the date and then also verifies that parsing increments a metrics counter. Now there are two behaviors: the parse result, and the side-effect on the metrics system. These are different concerns. A failure could mean the parse is wrong, or the metrics call is wrong, or both. Splitting that into two tests is the right move.

The practical test: can you write a single coherent sentence that describes all the things your assertions are checking? If yes, it is probably one behavior. If the sentence requires an "and" that connects genuinely separate concerns, you have found the split point.

### The "and" smell

When you are writing a test or reading an existing one, the word "and" in the test name or in the body's assertion list is a strong signal that more than one behavior is present.

A test named `creates_user_and_sends_email_and_logs_event` is three tests wearing a trench coat. The name itself tells you. Any time you find yourself naming a test with "and" between distinct behaviors, stop and ask whether those behaviors should be separate tests.

The same smell appears in the body. If you see a group of assertions about user creation, followed by a blank line, followed by assertions about an email, followed by assertions about a log entry — that visual grouping in the test body is your codebase telling you those are three separate acts, not one. The blank lines are the seams where you should cut.

This does not mean every "and" in a name is wrong. "creates_user_and_returns_the_new_id" is fine — the return value is part of the creation behavior, not a separate behavior. The smell is when "and" connects outcomes that could fail for completely different reasons.

### Why this matters when the test breaks

The economic argument for single-behavior tests is strongest at failure time. When a multi-behavior test breaks, the diagnosis takes longer in proportion to the number of behaviors it was guarding. You have to:

1. Open the test file and navigate to the failing test.
2. Read the entire test body to understand what it was doing.
3. Look at the specific assertion that failed and determine which behavior it was part of.
4. Mentally filter out all the assertions for the other behaviors to avoid chasing the wrong thing.
5. Then, and only then, start investigating the actual problem.

Steps 2 through 4 are pure overhead. They add no information about what broke; they only establish context that should have been in the test name. When a single-behavior test fails, steps 2 through 4 collapse. The name tells you the behavior; the failed assertion (which is the only assertion about that behavior) tells you the specific condition. You skip to step 5 immediately.

At scale, in a CI environment where dozens of tests might fail on a bad branch, this overhead compounds. A suite of well-named single-behavior tests failing produces a failure list that reads like a summary of what is broken in the system. A suite of kitchen-sink tests failing produces a list of test IDs that must each be investigated to understand what they even mean.

### Names as the primary lever

If the "one behavior" principle is the rule, naming is the mechanism by which you enforce and verify it.

The naming template that works across every language and framework is:

**[behavior that should happen] + [condition or context under which it happens]**

The condition half is what most beginners skip. A test named `transfer_fails` is half a sentence. Fails when? With a zero balance? With a negative transfer amount? When the target account is frozen? Each of those is a different test guarding a different behavior. The condition is the part of the name that tells you which case broke.

A fully formed name reads like a fact about the system:

- `transfer_fails_when_source_account_has_insufficient_funds`
- `transfer_fails_when_transfer_amount_is_negative`
- `transfer_succeeds_and_returns_new_balance_when_funds_are_available`

Read any of those in a CI failure list and you know exactly what broke and under what circumstances. This is the failure report written in advance.

### The naming spectrum

Names exist on a spectrum from completely opaque to perfectly clear, and the path from left to right is worth tracing:

**Opaque end:**
- `test1`
- `test_transfer_2`
- `it_works`

These are worse than useless. They tell you nothing when they fail and provide no documentation value when they pass. They are the equivalent of labeling every circuit breaker in your panel with a number.

**Partially descriptive:**
- `test_transfer`
- `transfer_test`
- `test_transfer_failure`

Better, but still incomplete. They name a domain area without naming the specific behavior or condition. When `test_transfer_failure` goes red, you know it is about a failing transfer, but you do not know which of the many ways a transfer can fail this test was covering.

**Behavior-only (missing the condition):**
- `transfer_fails`
- `user_is_created`
- `email_is_sent`

Getting closer. These name the expected outcome but not the specific scenario. They are fine if there is genuinely only one scenario in which that behavior manifests, but in practice there usually are not.

**Fully formed sentence:**
- `transfer_fails_when_source_account_is_overdrawn`
- `transfer_fails_when_amount_exceeds_daily_limit`
- `user_registration_sends_confirmation_to_provided_email_address`

These read as claims about the system. The test either proves the claim or shows it to be false. When it fails, the claim tells you exactly what aspect of the system to investigate.

### Naming conventions by stack

Different communities have different surface syntax for expressing this same underlying idea. The behavior-plus-condition structure is constant; what varies is the wrapper.

**Snake case (Python, Go, Rust):**
```
test_transfer_fails_when_source_account_is_overdrawn
transfer_fails_when_source_account_is_overdrawn
```

**CamelCase with should (Java, C#):**
```
ShouldFailTransferWhenSourceAccountIsOverdrawn
TransferFailsWhenSourceAccountIsOverdrawn
```

**Given-When-Then (BDD style, Cucumber, RSpec, some JUnit):**
```
given a source account with insufficient funds, when a transfer is requested, then the transfer is rejected
```
Or in code, nested describe blocks:
```
describe("transfer") {
  describe("when source account is overdrawn") {
    it("rejects the transfer")
    it("does not debit the account")
  }
}
```

**Display name / backtick style (JavaScript, TypeScript with Jest or Vitest):**
```javascript
it('fails when the source account is overdrawn')
it('rejects transfers that would exceed the daily limit')
```

The specific syntax does not matter as much as the consistency and the content. Pick one convention for your codebase and apply it uniformly. A mixed bag of naming styles adds cognitive friction; a uniform style makes the suite scannable.

### Names keep you honest about scope

There is a useful self-check embedded in the naming requirement: if you cannot write a clear single sentence that describes what your test is checking, the test is probably doing too much.

When you sit down to write the name and find yourself writing "and" between distinct behaviors, the name is telling you to split the test. When the condition clause would need to be a paragraph to capture all the scenarios your test covers, the test is covering too many scenarios. The naming act is not a cosmetic step you do after writing the test; it is a design step that shapes the test.

This is why the discipline of writing the name first — or at least stating the behavior in a sentence before you write the assertions — is valuable. It commits you to a scope before the code is written.

---

## The workflow (copy this)

Use this sequence every time you write a new test or refactor an existing one.

**Step 1: State the behavior in a sentence.**
Before you write a single line of test code, write a sentence describing what the system should do. Not the inputs you will pass. Not the function you will call. What behavior you are asserting. "The transfer is rejected when the source account has insufficient funds." Write this down literally — in a comment, in the test name draft, anywhere.

**Step 2: Check the sentence for "and."**
Read the sentence you wrote. Does it contain "and" connecting two behaviors that could fail for different reasons? If yes, you have found the split point. Write one sentence for each behavior. Each sentence becomes one test.

**Step 3: Identify the condition.**
Does your sentence include the specific condition under which this behavior happens? "The transfer is rejected" is not enough — when? Add the when clause: "when the source account has insufficient funds." If your sentence applies under many different conditions that would invoke different logic paths, consider whether those should be separate tests with separate condition clauses.

**Step 4: Turn the sentence into the test name.**
Convert the sentence into the naming convention your codebase uses. Drop articles ("a", "the") to keep it concise. Use underscores or the stack's preferred casing. The result should read as a fact about the system when you scan it in a CI output.

**Step 5: Write the test body.**
Now write Arrange, Act, Assert. Set up precisely the condition you named. Perform exactly the one behavior you named. Assert exactly the outcome the behavior should produce.

**Step 6: Verify the name predicts the failure.**
After writing the test, ask: if this test goes red, does the name immediately tell me what broke? Read the name as if you have never seen it before, coming to it cold in a CI failure list. Does it give you the failure report without opening the file? If yes, you are done. If no, revise the name until it does.

**Step 7 (for existing tests): Apply the split.**
When you encounter a fat test that covers multiple behaviors, do not just add more tests alongside it — replace it. Extract each behavior into its own test with its own name. Delete the original. Update any test IDs or references. A test suite that has both the original fat test and the extracted single-behavior tests is confusing and likely to produce duplicate coverage that diverges over time.

---

## Produce the artifact

The artifact for this lesson is a before/after split of a fat test, plus a naming template you can apply immediately.

### Naming template

```
[what the system does] + "_when_" + [the specific condition or context]
```

Examples:
```
registration_sends_confirmation_email_when_email_address_is_valid
registration_rejects_signup_when_email_address_is_already_taken
registration_rejects_signup_when_password_does_not_meet_minimum_length
transfer_deducts_from_source_account_when_funds_are_sufficient
transfer_fails_when_source_account_is_overdrawn
transfer_fails_when_requested_amount_is_negative
cart_applies_discount_when_promo_code_is_valid
cart_ignores_promo_code_when_code_has_expired
```

For behaviors that happen under the "normal" or "happy path" condition and have no meaningful when clause, omit it rather than add a vacuous one:
```
checkout_returns_order_confirmation_with_correct_total
user_profile_returns_display_name_and_avatar_url
```

### Before: one fat test covering multiple behaviors

```python
def test_user_registration():
    # Arrange
    repo = FakeUserRepository()
    email_service = SpyEmailService()
    logger = SpyLogger()
    service = RegistrationService(repo, email_service, logger)

    # Act
    result = service.register("alice@example.com", password="correcthorsebatterystaple")

    # Assert
    assert result.success is True
    assert repo.find_by_email("alice@example.com") is not None          # behavior 1
    assert email_service.sent_count() == 1                               # behavior 2
    assert email_service.last_recipient() == "alice@example.com"        # behavior 2
    assert logger.last_event() == "user_registered"                     # behavior 3
    assert logger.last_metadata()["email"] == "alice@example.com"       # behavior 3
```

This test will go red for three different reasons. When it does, the name `test_user_registration` gives you nothing.

### After: three single-behavior tests

```python
def test_registration_creates_user_record_for_provided_email():
    repo = FakeUserRepository()
    service = RegistrationService(repo, SpyEmailService(), SpyLogger())

    service.register("alice@example.com", password="correcthorsebatterystaple")

    assert repo.find_by_email("alice@example.com") is not None


def test_registration_sends_confirmation_to_provided_email_address():
    email_service = SpyEmailService()
    service = RegistrationService(FakeUserRepository(), email_service, SpyLogger())

    service.register("alice@example.com", password="correcthorsebatterystaple")

    assert email_service.sent_count() == 1
    assert email_service.last_recipient() == "alice@example.com"


def test_registration_logs_user_registered_event_with_email():
    logger = SpyLogger()
    service = RegistrationService(FakeUserRepository(), SpyEmailService(), logger)

    service.register("alice@example.com", password="correcthorsebatterystaple")

    assert logger.last_event() == "user_registered"
    assert logger.last_metadata()["email"] == "alice@example.com"
```

Now when CI goes red on `test_registration_sends_confirmation_to_provided_email_address`, you know before opening a file that the email sending is broken. The other two tests remain green and give you a signal that user creation and logging are not affected.

Notice also that each test now sets up only what it needs. The first test does not care about the email service or the logger. The second test does not care about the repository beyond it not throwing. Removing irrelevant setup is a side effect of focusing each test on one behavior, and it makes the test body a better description of what matters.

---

## Pitfalls

**Pitfall 1: The kitchen-sink test**
The tell: one test function contains assertions interleaved across multiple domains — database state, email calls, event logs, return values — with conceptual blank lines separating them. The test name is vague or includes "and" between different system concerns.
Fix: Treat each blank-line-separated cluster of assertions as a separate test. Name each one, split them apart, delete the original. If the split reveals shared setup, extract it into a helper function (not a shared fixture — that is Rung 3's territory) that each test calls directly.

**Pitfall 2: Numbered or opaque names**
The tell: test names like `test_user_1`, `test_transfer_2`, `scenario_a`, or `check_thing`. These are often generated or written in a hurry with the intent to "come back and name it properly" — which never happens.
Fix: Never leave a test unnamed. It takes ten seconds to write a behavior-plus-condition name and it saves minutes every time the test fails. If you are writing a test and cannot immediately name it, that is a sign you do not yet understand what behavior you are testing — stop, clarify, then write.

**Pitfall 3: Names that describe inputs rather than behavior**
The tell: names like `test_with_empty_string`, `test_negative_number`, `test_null_input`, `test_valid_user`. These describe what you are passing in, not what should happen. They are half a sentence.
Fix: Start from the outcome and work backward to the condition. "What should happen when I pass an empty string?" → "Validation rejects the input." Name: `validation_rejects_input_when_email_field_is_empty`. The input is the condition; the behavior is what you assert on.

**Pitfall 4: Asserting in a loop and hiding which case failed**
The tell: a single test iterates over a list of cases, each asserting the same property with different inputs. When one case fails, the failure message says something like `AssertionError at index 3` with no indication of what the input was or what the expected behavior was for that case.
Fix: If you have multiple cases for a single behavior, use your framework's parameterized test or table-driven test mechanism, which runs each case as its own named test with its own pass/fail signal. At the beginner level, simply split the cases into separate tests with descriptive names. The Rung 9 lesson covers proper table-driven and property-based approaches; for now, prefer clarity over brevity.

**Pitfall 5: Over-splitting trivially coupled assertions**
The tell: splitting assertions that describe the same coherent outcome into separate tests, such that each new test has only one assertion and the tests read as oddly granular. For example, splitting `assert result.year == 2024` and `assert result.month == 6` into two separate tests named "parse_returns_correct_year" and "parse_returns_correct_month."
Fix: Remember that one reason to fail means one behavior, not one assertion. Year and month are aspects of the same parsing outcome. If both assertions are describing "the date was parsed correctly," they belong in the same test. Only split when two assertions could fail for genuinely independent reasons — different code paths, different dependencies, different observable effects.

**Pitfall 6: Writing the name after the test body, as a formality**
The tell: test names that are vague, slightly wrong, or clearly written to match what the test actually ended up testing rather than what it was designed to test. Sometimes the name describes a slightly different behavior than the assertions actually check.
Fix: Write the behavior sentence first, before touching the test body. This commits you to a scope. If you finish writing the body and the name no longer fits, one of them is wrong — either the scope drifted during implementation or the original sentence was imprecise. Reconcile them before moving on. The name-first practice is the strongest enforcement of the one-reason-to-fail principle.

---

## Terms used

- **Behavior under test:** The single observable thing a test guards. If you cannot name it in one sentence, the test is doing too much.

- **One reason to fail:** The principle that a test should go red for exactly one nameable behavior, so the failure is its own diagnosis. Note carefully: one behavior, not necessarily one assertion.

- **Test name as a sentence:** A name that states what happens and under what condition — for example, `transfer_fails_when_source_account_is_overdrawn` — turning a CI failure into a readable diagnosis without opening the file.

- **Assertion:** The executable claim a test makes about an observable result. Multiple assertions can describe one coherent outcome and still belong in a single test.

- **Vacuous assertion:** An assertion that can never fail (for example, asserting not-null on a value that is never null). Shows green and earns undeserved trust — worse than no test because it creates false confidence.

- **Arrange-Act-Assert (AAA):** The three-phase shape of a test — set up the situation (arrange), perform the one behavior under test (act), then assert on an observable result. Covered in depth in Rung 1.

- **Act phase:** The single call in a test that exercises the behavior under test. Keeping it to one call makes a failure unambiguous.

- **Test double:** A stand-in for a real collaborator used in a test. The family includes dummy, stub, fake, spy, and mock. In the before/after example above, `FakeUserRepository`, `SpyEmailService`, and `SpyLogger` are all doubles — covered fully in Rung 4.

- **Spy:** A double that records how it was called so the test can inspect those calls afterward. Used in the after-example to check email recipients and log events.

- **Fake:** A working but simplified implementation of a dependency, such as an in-memory store standing in for a database. `FakeUserRepository` above is a fake.

- **Observable effect:** An externally meaningful consequence — an email sent, a record written, an event logged — that is a genuine part of the behavior worth asserting on.

---

## Going deeper

**Read:**
- The Rung 1 lesson (Arrange, Act, Assert) if you have not read it yet — the AAA structure is the foundation that single-behavior naming builds on. A single act per test and a single behavior per test reinforce each other; when you name the behavior you are usually naming the act.
- Kent Beck's *Test Driven Development: By Example* touches on test granularity through the red-green-refactor cycle. The practice of writing small, focused tests is implicit throughout.
- The "Four-Phase Test" pattern from Gerard Meszaros's *xUnit Test Patterns* is an alternative framing of AAA with explicit teardown. The naming discussion here is independent of which framing you prefer.

**Practice:**
- Go to an existing test suite you work in. Read the test names in CI or in the file. Can you tell from the name alone what each test guards and under what condition? For every test where you cannot, open it, state the behavior in a sentence, and rename it. You do not need to change the code — just the name. This is low-risk practice with immediate payoff.
- Pick one test that has more than one behavior (look for "and" in the name or blank-line-separated assertion clusters in the body). Split it. Measure how long the split takes and how much clearer the names are. Most engineers who do this exercise report that the split takes under five minutes and the result is embarrassingly clearer.

**Bridge to Rung 3 — Readable, Independent Tests:**
Single-behavior tests with sentence names are necessary but not sufficient for a readable suite. Rung 3 focuses on two additional properties: the test should read as a complete, self-contained story with all its salient inputs visible in the body (eliminating the "mystery guest" where crucial data lives in distant setup), and the test should pass identically alone, in any order, and in parallel with other tests (eliminating order dependence and shared mutable state leaks). A test can have a perfect name and still be unreadable because its inputs are hidden; it can guard exactly one behavior and still be flaky because it shares state with a neighboring test. Rung 3 closes both gaps.
