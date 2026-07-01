# L01 — Arrange, Act, Assert: The Shape of Every Test

> **The skeleton that makes every test legible**: a test is a tiny scientific experiment — set up conditions, perform one manipulation, observe one outcome — and giving those three phases explicit names is the first and most durable skill a test-writer develops.

**Tier:** Beginner  ·  **Lesson handle:** Take a test you wrote, mark its three phases explicitly with blank-line separators or comments, confirm the act is exactly one call, and rewrite the assertion to name the one result you care about — deleting any vacuous assertion that was there before.

---

## Intuition

Imagine you are a food scientist tasked with finding out whether adding a pinch of salt to bread dough makes the crust crispier. Before you do anything else you need three things to be true about your experiment: the conditions have to be controlled and repeatable, you have to do exactly one thing differently from the baseline, and you have to measure exactly one outcome. If you change the hydration *and* add salt at the same time, you learn nothing useful when the crust changes. If you forget to bake at all and just taste the raw dough, you are not measuring what you claimed to measure. And if you bake the bread, take it out of the oven, and then write in your lab notebook "experiment concluded — bread exists," you have consumed oven time and learned absolutely nothing.

A software test has exactly the same structure. There is a phase where you set up the world — the ingredients, the oven temperature, the timer. There is a phase where you perform the one manipulation under study — put the dough in the oven. And there is a phase where you observe a specific, meaningful outcome — measure the crust hardness with a calibrated tap.

Or think of it as a recipe card divided into three labeled sections: **Prep** (everything you do before the heat comes on), **Cook** (the one thing the recipe is actually about), and **Taste** (the specific judgment you are trying to reach). A recipe that mixes prep steps in with the cooking steps is confusing to follow. A recipe that never tells you what the finished dish should taste like is useless. And a recipe whose tasting instruction says "confirm that food is present" is insulting your time.

The three-phase pattern has a name: **Arrange, Act, Assert** — often abbreviated **AAA**. It is not a rule invented by a testing library author. It is a description of what every useful test already does, distilled into a name so that you can enforce it deliberately. Once you internalize AAA, you stop writing tests by instinct and start writing them by intention — and the difference shows up immediately in how fast you can read a failing test and understand exactly what broke.

---

## What's actually happening

### The three phases defined

**Arrange** is the setup phase. It builds the world the code-under-test will operate in. That means constructing objects, setting variable values, wiring collaborators together, seeding a database, or pointing a dependency at a controlled fake. Arrange answers the question: *what has to be true before the behavior I care about can occur?* Everything in this phase is staging. It exists to serve the act.

**Act** is the execution phase. It is the one call that exercises the behavior under test. One function call. One method invocation. One HTTP request dispatch. The act should be a single line in the vast majority of tests — not because there is a rule against two lines, but because if you need two separate calls to trigger the behavior, you almost certainly have two behaviors and should write two tests.

**Assert** is the verification phase. It makes a claim about an observable result. That claim is the actual point of the test. Everything in arrange and act is infrastructure that exists only so this line can mean something. Assert answers the question: *what specifically is different about the world after the behavior runs, and is that difference exactly what we promised?*

### Why the act must be exactly one call

The act phase being a single call is not aesthetic preference. It is a diagnostic tool. When a test goes red, the failure message — however detailed — ultimately points you back to the act. If there is one act, the failure tells you exactly which behavior broke. If there are two acts, the failure is ambiguous: which one caused it? You now have a debugging problem on top of the regression.

There is a subtler version of this problem: a test that acts, then asserts, then acts again, then asserts again. This is two tests sharing a body. The first assertion might catch the first breakage, but if it passes, the second act runs in a world already mutated by the first — and the second assertion is now testing a composed behavior, not a single one. The failure message cannot tell you which link in the chain broke. Separate these into two tests, each with one act, and each failure becomes its own diagnosis.

### The spectrum from implicit to explicit phases

Many tests written by instinct have all three phases present but jumbled together. The arrange leaks into the act. The act is buried three lines down between two assertions. The assertion is at the top. Readers have to parse the whole body to reconstruct what is being tested.

At one extreme — the worst case — phases are completely interspersed: an assertion checks a precondition, then setup continues, then another assertion mid-act checks an intermediate state. At the other extreme — the clearest case — each phase is a block of consecutive lines separated by a blank line (or a `// Arrange`, `// Act`, `// Assert` comment), and each block has a single clear purpose.

Blank lines cost nothing. Comments cost almost nothing. The benefit is that a reader skimming a test body in a failing CI run can jump immediately to the act — the one line that tells them what behavior broke — and immediately to the assert — the one line that tells them what went wrong. This is not tidiness for its own sake. It is respect for the person reading the test at two in the morning.

### The empty-assertion trap

Here is the most dangerous test in the world:

```python
def test_user_creation():
    user = create_user("alice", "alice@example.com")
    assert user is not None
```

This test is green. It will probably always be green. A `create_user` function that raises an exception will turn it red — which is some value — but a `create_user` function that returns a wrong object, with the wrong email, with a null ID field, with a permission level that should not have been granted, will leave it green. You have burned test infrastructure to verify that Python's object system did not spontaneously return `None` from a function call.

The smoke alarm analogy: this test is a smoke alarm with no battery. It is installed in the right place. It looks like it is doing its job. It will not wake you when the house is on fire.

The empty-assertion trap has two shapes:

**Shape one: no assertion at all.** The test calls the code, does not crash, and that is considered a pass. In some dynamic languages this catches import errors and `AttributeError`s. It is better than nothing, but it is not a test in any meaningful sense.

**Shape two: a vacuous assertion.** The assertion cannot logically fail given how the system is built. `assert result is not None` when the function contract promises to never return `None`. `assert len(results) >= 0` because list lengths cannot be negative. `assert response.status_code != 599` when your framework does not even use status 599. These pass on every run, including runs where the behavior being allegedly tested is completely broken.

The question to ask every assertion: *what code change — a realistic, plausible code change — would make this assertion fail?* If you cannot name one, the assertion is vacuous. Delete it and write a real one.

### Asserting on the wrong thing

A subtler version of the same problem is asserting on a real thing, but not the right thing.

Suppose you are testing a function that converts a temperature from Celsius to Fahrenheit. The function returns a float. You write:

```python
result = celsius_to_fahrenheit(0)
assert isinstance(result, float)
```

This asserts that the result is a float. That is probably true for any reasonable implementation. But what you care about is whether the conversion is correct — whether `celsius_to_fahrenheit(0)` returns `32.0`. The type assertion is a proxy for the real claim, and a weak one.

The principle here is: **the assertion is the test; the staging is just staging**. If your assertion does not name the actual outcome the behavior is supposed to produce, you are not testing the behavior. You are testing something nearby, something incidental. Real assertions say: this value equals this expected value, or this state holds this property, or this list contains exactly these items in this order.

Pinning incidental exposed detail is easy to do accidentally. If your function under test happens to set an internal counter and you write a getter for debugging purposes, it is tempting to assert on that counter. But the counter is an implementation detail. The externally observable contract — the thing callers actually depend on — is the return value and the visible side effects. Assert on those. The staging is just staging.

### Multiple assertions per test: the nuanced view

The beginner instinct, after learning AAA, is often "one test = one assertion." This is too strict. What AAA actually asks for is one act, one reason to fail. If a single behavior produces several observable consequences that together constitute its contract, asserting on all of them in one test is correct.

For example, a function that creates an order might produce a return value with multiple fields — an ID, a status, a timestamp. Asserting on all three is asserting on one thing: the shape of the returned order. That is one assert block, even if it has three assertion lines.

What is not acceptable is the act-assert-act-assert interleave:

```python
# BAD: two behaviors, one test
result1 = create_order(cart)
assert result1.status == "pending"

result2 = cancel_order(result1.id)
assert result2.status == "cancelled"
```

This is two tests. The second act depends on the first. If `create_order` returns the wrong status but `cancel_order` still works, the second assertion might pass and the first might fail — or vice versa. More importantly: what is this test named? What behavior does it guard? It guards two behaviors at once, so its name will be vague, its failure will be ambiguous, and it will be harder to maintain than two honest tests.

---

## The workflow (copy this)

Follow these steps every time you sit down to write a test.

**Step 1 — Name the behavior in one sentence.**
Before you type a single line of test code, say out loud (or type in a comment) what behavior you are testing. "Returns the sum of two positive integers." "Raises an error when the input is negative." "Sends exactly one email when an order is confirmed." If you cannot finish the sentence without using "and," you have two behaviors and should write two tests.

**Step 2 — Write the assertion first.**
Start with the assert. What observable result should this behavior produce? Write that claim before you have written any setup or any call. This is counterintuitive but powerful: writing the assertion first forces you to be precise about what you actually care about, before you get lost in the mechanics of making the test compile. It also surfaces API design problems — if you cannot write the assertion cleanly, the interface you are testing may be making the wrong thing observable.

**Step 3 — Work backward to the minimal arrange.**
Now that you know what behavior you are asserting, ask: what is the minimum world-state required for that behavior to occur? Build only that. Do not create objects you do not need. Do not seed data rows that are never touched. The arrange should be the minimum substrate that makes the act meaningful.

**Step 4 — Write exactly one act.**
The act is one call. If you need two calls to trigger the behavior, ask whether the second call is genuinely part of the behavior under test (in which case it can be part of the act line, e.g., calling a method on the return value of the first call), or whether you are actually testing two behaviors (in which case write two tests).

**Step 5 — Separate the phases visually.**
Add a blank line between arrange and act, and another between act and assert. Or add `// Arrange`, `// Act`, `// Assert` comments. Do this even for short tests. The habit costs nothing and saves reading time.

**Step 6 — Ask: what change rightly turns this red?**
Read your assertion. Name a code change that would make this test fail. If you cannot name one, the assertion is vacuous — rewrite it. If the change you name is a harmless refactor (you renamed a private method), the assertion is pinning an implementation detail — rewrite it. The right change to make a test fail is a change to the behavior the test is supposed to guard.

---

## Produce the artifact

Copy this annotated AAA template and use it for your next test. Then go back to one test you wrote recently and apply the "what change rightly turns this red?" check to its assertion.

```
// ─── TEMPLATE: Annotated AAA Test ───────────────────────────────────────────

// TEST NAME: <what happens> when <condition>
// e.g.: transfer_fails_when_source_account_is_overdrawn
//       invoice_total_includes_tax_at_correct_rate

[test annotation or decorator here]
function test_<behavior>_when_<condition>() {

    // ── Arrange ──────────────────────────────────────────────────────────────
    // Build the minimum world the act needs.
    // Ask: "does the act actually use this?"
    // If no, delete it.
    const <thing> = <constructor or factory>(<only salient overrides>);

    // ── Act ───────────────────────────────────────────────────────────────────
    // ONE call. The behavior under test.
    // If you have two lines here, you may have two tests.
    const result = <unit>.<method>(<thing>);

    // ── Assert ────────────────────────────────────────────────────────────────
    // The actual point of the test.
    // Assert the observable result, not a proxy for it.
    // Ask: "what code change would make THIS line fail?"
    expect(result).<matcher>(<expected value>);
}
```

**The "what would make this fail?" checklist — run it on every assertion:**

- [ ] I can name a realistic code change that would turn this assertion red.
- [ ] That code change is a behavioral regression, not a harmless refactor.
- [ ] The assertion checks an observable result, not an internal counter or state.
- [ ] The assertion is not a type check on a value whose type is already guaranteed.
- [ ] The assertion is not a trivially-true comparison (length >= 0, value != null when null is impossible).
- [ ] If the assertion passes today, it will also catch the specific bug I am guarding against.

**Phase discipline checklist — run it on every test body:**

- [ ] Arrange, Act, and Assert are visually separated (blank lines or comments).
- [ ] Every line in the arrange block is actually used by the act.
- [ ] The act is exactly one call (or one expression composed of calls, with one return value).
- [ ] There is no second act after the first assert.
- [ ] The assert block asserts on the observable result of the act, not on setup values.

---

## Pitfalls

**Pitfall 1: No assertion — "smoke test" masquerading as a unit test**

The tell: the test body calls the code under test and then ends. No `assert`, no `expect`, no `should`. The test passes if the code does not raise an exception.

Fix: Ask what the behavior is supposed to produce. Identify the observable result — a return value, a state change on a passed-in object, a record in a store. Write the assertion. If no observable result exists at all, the code may need a design change to make its outputs testable.

---

**Pitfall 2: Vacuous assertion — the smoke alarm with no battery**

The tell: the assertion is always true regardless of whether the code does what it is supposed to do. Classic examples: `assert result is not None` when the function never returns `None`, `assert len(items) > 0` when the list is pre-seeded and the function cannot empty it, `assert response.status_code < 600` when your framework caps at 503.

Fix: Apply the "what change rightly turns this red?" check. If you cannot name the change, the assertion is vacuous. Replace it with a precise claim: the exact value, the exact length, the exact status code.

---

**Pitfall 3: Multiple acts — the test that is secretly two tests**

The tell: you see a test that acts, then asserts, then acts again. Or a test where the act phase has two calls whose results are both asserted on, and neither call sets up the other. Or a test whose name contains "and."

Fix: Identify the boundary between the two behaviors. Write two tests, each with one act. If both share the same arrange, extract a factory or setup helper rather than duplicating setup code — but keep the acts and asserts separate.

---

**Pitfall 4: Asserting on an implementation detail**

The tell: the assertion checks a private method return value exposed through a getter added only for tests, an internal call count on a helper, or the order in which internal steps executed — rather than the observable output the caller actually receives.

Fix: Ask "is this the result the caller cares about?" If the thing you are asserting on is invisible to callers and could change without breaking any user of the code, you are asserting on a detail. Find the observable result — the return value, the side effect visible to callers — and assert on that instead.

---

**Pitfall 5: Arrange so large it buries the act**

The tell: twenty lines of setup, then a single call, then an assertion. After reading the arrange you have forgotten what the test was about. The relevant inputs — the ones that actually affect the outcome — are hidden among a dozen irrelevant ones.

Fix: Use a factory or builder that produces valid-by-default objects. Set only the fields that are salient to this test. If your arrange is long because the code requires many dependencies, that is a design signal — consider whether the unit under test has too many responsibilities. As a tactical fix: add a `// Arrange` comment and put the most relevant value on the last line before the act.

---

**Pitfall 6: Testing the framework, not your logic**

The tell: the test exercises behavior provided entirely by a library or language runtime. Testing that `Array.sort()` sorts, that a framework's HTTP client sets the `Content-Type` header, that a built-in JSON parser round-trips a string.

Fix: Ask "is this code I wrote or code someone else maintains?" If someone else maintains it, your test gives you no confidence about your logic — only about theirs. Trust the library. Test your code's behavior: did you call the library correctly? Did you do the right thing with what it returned? Did you handle the error case your library throws?

---

## Terms used

- **Arrange-Act-Assert (AAA)**: The three-phase shape of a test — set up the situation (arrange), perform the one behavior under test (act), then assert on an observable result. The phases should be visually distinct in the test body.

- **Act phase**: The single call in a test that exercises the behavior under test. Keeping it to one call makes a failure unambiguous — there is exactly one thing that could have broken.

- **Assertion**: The executable claim a test makes about an observable result. The assertion is the actual point of the test; everything before it is staging. Without a meaningful assertion, a test provides no confidence.

- **Vacuous assertion**: An assertion that can never fail — for example, `not-null` on a value that is never null, or `length >= 0` on a list. Vacuous assertions show green and earn undeserved trust. They are worse than no test because they create the illusion of coverage.

- **Behavior under test**: The single observable thing a test guards. If you cannot name it in one sentence the test is probably doing too much. The behavior under test is what the test's name should describe.

- **Test name as a sentence**: A name that states what happens and under what condition — for example, `transfer_fails_when_source_account_is_overdrawn`. A sentence name turns a red CI bar into a readable diagnosis without opening the test body.

- **Observable effect**: An externally meaningful consequence that is a genuine part of the code's contract — a return value, a state change visible to callers, a record written, a message sent. Assertions belong on observable effects, not on internal steps.

- **Implementation detail**: The internal steps by which a unit fulfills its contract — private method calls, helper invocation counts, intermediate variable values. Tests that assert on these break on harmless refactors.

- **Confidence and changeability**: The north star of testing. Tests exist to let you change code safely, not to satisfy a coverage metric or a process ceremony. A test that does not give you confidence when it passes, or a clear signal when it fails, is not serving this goal.

---

## Going deeper

**Read:** Kent Beck's *Test-Driven Development: By Example* covers the red-green-refactor loop that AAA fits inside. The AAA shape is the "green" step at full resolution.

**Read:** Gerard Meszaros's *xUnit Test Patterns* uses the term "Four-Phase Test" (Fixture Setup, Exercise SUT, Result Verification, Fixture Teardown). "SUT" (System Under Test) is the act; this framing adds an explicit teardown phase useful for tests that create persistent resources.

**Practice:** Take the last five tests you wrote. For each one, add explicit blank-line separators between the three phases. Then apply the "what change rightly turns this red?" check to each assertion. Count how many assertions survive the check without revision. Be honest.

**Practice:** Write a test deliberately with a vacuous assertion, run it, confirm it is green, then delete the assertion entirely, run it again, and confirm it is still green. Observe that the test was providing zero value. Do this once to make the lesson visceral.

**Bridge to Rung 2 — One Reason to Fail:** Once your tests have the right shape, the next question is whether each test guards exactly one behavior. A test can have perfect AAA form and still be doing too much — its assertion might be checking several behaviors at once, or its act might secretly trigger two behaviors whose individual failures are indistinguishable. Rung 2 gives you the tools to split those tests and name each piece so that every red bar is its own diagnosis.
