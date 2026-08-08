# L04 — The Family of Test Doubles: Dummy, Stub, Fake, Spy, Mock

> **Stub feeds, mock asserts**: every test double exists to do exactly one of those two jobs — give the code under test a controlled input, or catch and verify what it did afterward.

**Tier:** Novice  ·  **Lesson handle:** For one unit with a collaborator, write three versions of a test — one using a stub, one using a fake, one using a spy or mock — and write one sentence on what each version verifies and why you would pick it.

---

## Intuition

Picture a film set shooting an action sequence downtown. The lead actor plays his character, but he is surrounded by people who are *not* what they appear.

The window he smashes is not real glass. It is a sugar-glass prop: same look, half the weight, none of the danger. Nobody cares what happens to it. It was placed there only so the scene could be filmed. That is a **dummy** — something that has to exist to fill a slot in the frame, but nothing in the story depends on what it does.

The café in the background has a TV playing. A producer printed a fake news segment and looped it on the screen. Every take shows the same chyron, the same weather map. It does not respond to anything. It just gives the scene a reliable, scripted backdrop. That is a **stub** — pre-programmed, returns fixed answers, completely inert beyond its one canned output.

The car that explodes is a fully functional vehicle rigged with a fuel-delivery system, custom chassis reinforcements, and pyrotechnic charges. It actually *works* — just not the way a car on a public road works. It is simplified and purpose-built for the controlled environment of the set. That is a **fake** — a working implementation, not a hollow stand-in, but built for the test world rather than the production world.

Off to the side, a camera operator has a second rig rolling the whole time. When the director calls cut, she can replay every frame and tell you exactly how many times the actor crossed the threshold, whether he turned left or right, whether he hit his mark. She recorded everything without interrupting the scene. That is a **spy** — passive, observational, lets the act complete and reports the receipts.

The director herself stands beside the monitor with a script. Before the take, she told the assistant director: "If the actor says that line from the wrong position, stop filming and tell me immediately." She does not wait for the scene to end. If the expectation is violated mid-take, the take fails. That is a **mock** — pre-programmed with what *must* happen, and it fails the test the moment the contract is broken.

Every test double on this film set is doing a different job. The dummy fills a role nobody calls on. The stub hands the scene exactly the input it needs. The fake actually operates, just in a controlled way. The spy watches and reports. The mock enforces. When you are writing tests, each of these doubles is a tool for a specific situation, and reaching for the wrong one either fails to test anything meaningful or makes the test so fragile it breaks every time you touch unrelated code.

---

## What's actually happening

### The five kinds of test double

The terminology comes from Gerard Meszaros's *xUnit Test Patterns* and has been the clearest vocabulary for thinking about this problem for over a decade. Your framework may call everything a "mock object" or a "stub" — that is a naming accident of history, not a design principle. The five concepts are distinct in the job they do even when the API that creates them is the same.

**Dummy**

A dummy is an object you pass into a unit only to satisfy a method signature or a constructor, with the certainty that this particular code path will never actually invoke it. If you are testing a `UserRegistration` class and its constructor requires a `MetricsCollector` parameter, but the behavior under test (say, validating an email address format) never touches the metrics system, you can pass a dummy — `null`, an empty object, a stub with no behavior configured — and the test is accurate. The key property is *never used*. The moment the code actually calls a method on the dummy, it is no longer a dummy.

Dummies are the lightest thing in the family. They exist to remove noise from test setup. You will often write tests where several constructor arguments are dummies and only one is the collaborator you actually care about.

**Stub**

A stub is a double that returns predetermined answers when called. It does not verify anything. It does not record anything. It just hands back what you told it to hand back.

A classic use: you are testing a discount calculation rule. The rule calls a `CustomerRepository` to look up whether the customer is a premium member. You do not want to hit a real database. You configure a stub: when `getCustomer("user-42")` is called, return a `Customer` object with `premiumMember = true`. Your test then exercises the discount path and asserts on the resulting price. The stub fed the calculation a controlled input. That is all it did.

The key direction: stubs feed *into* the code under test. They are input infrastructure. They shape the branch the test is exploring. A stub has no opinion about whether it was called once, twice, or not at all. If nothing in your production code ever calls the stub, the test still passes. That permissiveness is a feature — it means the test is focused on the output, not on how the output was produced.

**Fake**

A fake is a working implementation, not a hollow stand-in. It actually does something. It just does it in a simpler, environment-appropriate way.

The canonical example is an in-memory store standing in for a real database. A real `UserRepository` backed by PostgreSQL opens connections, executes SQL, manages transactions. A `FakeUserRepository` stores users in a plain dictionary or map in memory. It has a `save()` method that puts an entry in the map. It has a `findById()` method that looks up the map. It is not a stub returning a canned answer — it actually behaves like a repository, including the state changes. If your test saves a user and immediately retrieves it, the fake returns that exact user. If your test saves two users with the same email and your fake enforces the uniqueness constraint, tests for duplicate-email rejection will also work.

Fakes shine when multiple calls to the collaborator interact with each other, or when the thing you are testing builds up state through a sequence of operations. A stub can only say "when called with X, return Y." A fake can say "I maintain a list, and whatever you put in me, you can get back out." For workflows with multiple collaborating steps — add-to-cart, apply-coupon, complete-checkout — a single stub returning a fixed answer usually cannot model the evolving state. A fake repository can.

The danger with fakes, which Rung 7 covers more fully, is drift. A fake that does not correctly model the real dependency's behavior eventually lets bugs pass that the real system would catch. Fakes need maintenance. They are more capable but heavier.

**Spy**

A spy is a double that records the calls made to it — arguments, order, count — so the test can inspect those records after the act phase completes. The spy does not interrupt. It does not pre-declare what must happen. It watches, and later you interrogate it.

A spy is useful when the interaction is genuinely part of the observable contract. Suppose you are testing an `OrderService` that, when an order is placed, must send a confirmation email. The email-sending is a side effect you need to verify. A spy wraps the `EmailSender` collaborator: it still passes through to a stub or no-op implementation (or it can just record the call and do nothing), and after the order-placement code runs, you assert: "the spy was called exactly once, with an address that matches the customer's email, and a subject line that mentions the order number."

The test structure with a spy feels exactly like arrange-act-assert: you set up the spy, you invoke the unit, and then in the assert phase you inspect what the spy recorded. This is clean and natural.

**Mock**

A mock is a spy that moves the assertion into the double itself, before the act phase completes. You configure it upfront: "you must be called exactly once with argument X." Then you run the act. If the expectation is not met — the collaborator was never called, was called twice, or was called with the wrong argument — the test fails immediately, inside the mock infrastructure, during or immediately after the act.

With frameworks that provide mock objects, the typical pattern is: configure expectations in the arrange phase, call the unit, and then call something like `verify()` (or it happens automatically at teardown). If an expected call was never made, the test fails.

Mocks carry the strongest assertion semantics. They are also the most demanding to configure, and the most fragile when the code changes its internal behavior. This is why the lesson is: use the lightest double that does the job.

### The crucial direction: stub feeds, mock asserts

This is worth saying plainly and then saying again in different words, because it is where most confusion lives.

When you write a stub, you are saying: "The code under test needs some input from this collaborator. I will provide that input in a controlled way." The stub is infrastructure. It is part of the arrange phase. The *assertion* happens later, on the output the code produces — a return value, a state change you can inspect, an exception. The stub has nothing to do with the assertion.

When you write a mock (or spy), you are saying: "The interaction with this collaborator is itself the thing I am testing. I want to verify that the code called this collaborator in the right way." The mock *is* the assertion mechanism.

Getting this backwards produces two opposite failure modes.

If you use a mock when you should have used a stub, you end up with tests that are coupled to how the code works internally. Every time you refactor — even when the behavior is identical and all the real outputs are the same — the mock expectations break, because the internal call pattern changed. The tests are punishing you for improving the code.

If you use a stub when you should have used a mock, you end up with tests that do not verify the interaction at all. The stub just returns whatever you configured. The code could skip calling the email sender entirely, and the stub-based test would still pass. You have a test that earns false confidence.

The rule for choosing: ask yourself what this test is *for*. Is the test checking what value the unit computes? Use a stub for the collaborator and assert on the output. Is the test checking whether the unit correctly triggered a side effect? Use a spy or mock for the collaborator and assert on the interaction.

### Terminology drift in frameworks

This vocabulary was established in academic and community writing about object-oriented testing, but almost every testing framework chose its own naming. A test framework might offer a `jest.fn()` that behaves like a spy but is called a "mock function." Another framework calls `sinon.stub()` something that can behave as either a stub or a spy depending on how you configure it. A third framework's documentation uses "mock" to mean "any test double."

This is not the framework being wrong. It is the natural compression that happens when a library has to pick one word for a family of related tools. The vocabulary in this lesson — dummy, stub, fake, spy, mock — is for *thinking*. You use it to reason about what a test needs and what you are asserting. Then you look at what your specific framework offers and pick the construct that matches the role. Verify your stack's terms against its current documentation; do not assume that because Mockito's `@Mock` annotation and Jest's `jest.mock()` share a word they have the same semantics.

```javascript
// Jest's jest.fn() plays double duty — the same object can be a stub and a spy.
const sendEmail = jest.fn().mockResolvedValue({ ok: true }); // stub: a canned return
await notifyUser(sendEmail, "a@example.com");
expect(sendEmail).toHaveBeenCalledWith("a@example.com", "Welcome"); // now read as a spy
```

### Choosing the lightest double

The spectrum runs from lightest to heaviest: dummy, stub, fake, spy, mock. Heaviness is a rough measure of how much configuration and assertion machinery you bring into the test. More machinery means more opportunity to over-specify, more maintenance when the code changes, and more test code to read.

The principle: reach for the lightest double that honestly covers what the test needs to verify.

If all the test needs is a plausible return value from a collaborator, a stub is the honest choice. Introducing a mock here means you are asserting on how the value was retrieved, which is an implementation detail — you have promised not to change it even when the behavior stays the same.

If the test needs the collaborator to accumulate state across several calls and respond differently based on that state, a stub is not powerful enough. A fake is the honest choice.

If the test is specifically verifying that a side effect happened — an event was published, a metric was incremented, an audit record was created — a spy or mock is the honest choice, because the interaction is the contract.

If a parameter exists purely to satisfy a method signature and the code under test never touches it, a dummy is the honest choice.

```mermaid
flowchart TD
  A{"Does the code path under test<br/>actually call this collaborator?"}
  A -->|No| Dummy["Dummy"]
  A -->|Yes| B{"Checking a computed<br/>value/state, or an interaction?"}
  B -->|Value or state| C{"Single fixed return,<br/>or stateful across calls?"}
  C -->|Single return| Stub["Stub"]
  C -->|Stateful, multi-call| Fake["Fake"]
  B -->|Interaction is the contract| D{"Assert after the act,<br/>or enforce during it?"}
  D -->|After the act| Spy["Spy"]
  D -->|During, fail-fast| Mock["Mock"]
```
*The lightest-double decision procedure from "Choosing the lightest double," walked as a series of questions.*

---

## The workflow (copy this)

**Step 1: Name the collaborator and what the unit does with it.**

Write one sentence per collaborator: "The unit calls `PaymentGateway.charge()` to take money and returns a receipt." That sentence tells you whether the unit consumes the collaborator's output (stub territory) or whether calling the collaborator correctly is itself the point (spy/mock territory).

**Step 2: Ask the direction question.**

"Is this test checking a computed value or observable state? Or is it checking that an interaction occurred?" If value/state — lean stub or fake. If interaction — lean spy or mock.

**Step 3: Ask the complexity question.**

"Does the collaborator need to maintain state across calls, or does it just need to return a single thing?" If single return — stub is enough. If stateful multi-call behavior — consider a fake.

**Step 4: Pick the lightest double that covers the need.**

Match: only a placeholder needed → dummy. Controlled return value, no verification → stub. Realistic stateful behavior → fake. Verify interaction after the act → spy. Enforce interaction during the act → mock.

**Step 5: Name your double in the test.**

A variable named `stubPricingService` or `spyEmailSender` or `fakeUserRepository` communicates intent to the next reader. Do not call everything `mockX` regardless of type; the name is the first signal of which role the double plays.

**Step 6: Check for unused verification machinery.**

Before committing: if you set up mock expectations that are never actually exercised by the behavior path the test covers, remove them. If you configured spy assertions that the test never reaches (because an exception was thrown first), that is a signal to restructure. Unused machinery is dead weight that misleads readers.

---

## Produce the artifact

The handle for this lesson is: write three versions of a test for the same unit, one using a stub, one using a fake, one using a spy or mock, and write one sentence after each explaining what it verifies and why you would reach for it.

Below is the **doubles decision table** and a **three-version test sketch** in pseudocode. The sketch uses a `NotificationService` that depends on a `UserRepository` and an `EmailSender`.

```
DOUBLES DECISION TABLE

Need                                         | Double to reach for
---------------------------------------------|------------------
Fill a signature; value never used           | Dummy
Provide a controlled return value            | Stub
Stateful multi-call collaborator behavior    | Fake
Verify an interaction happened (post-act)    | Spy
Enforce an interaction contract (fail-fast)  | Mock
```

```
// The unit under test:
//   NotificationService.notifyUser(userId, message)
//     - loads user from UserRepository
//     - sends email via EmailSender

// ─────────────────────────────────────────────
// VERSION A: Stub
// ─────────────────────────────────────────────
test("notifyUser does not throw when user exists") {
  // Arrange
  stubUserRepository = stub()
  stubUserRepository.findById("u1") returns User(email: "a@example.com")

  stubEmailSender = stub()
  // No return value configured — we do not care what it does

  service = new NotificationService(stubUserRepository, stubEmailSender)

  // Act
  result = service.notifyUser("u1", "Hello")

  // Assert — on the output/state, not the interaction
  assert result.success == true
}
// Verifies: the service returns a success result when the repository yields a valid user.
// Pick it when: you are testing the computation path and the side-effect is not the point.

// ─────────────────────────────────────────────
// VERSION B: Fake
// ─────────────────────────────────────────────
test("notifyUser fails gracefully when user does not exist") {
  // Arrange
  fakeUserRepository = new InMemoryUserRepository()
  // Note: we do NOT insert "u99" — the user is absent

  stubEmailSender = stub()

  service = new NotificationService(fakeUserRepository, stubEmailSender)

  // Act
  result = service.notifyUser("u99", "Hello")

  // Assert — on the observable result of a realistic missing-user scenario
  assert result.success == false
  assert result.error == "USER_NOT_FOUND"
}
// Verifies: the service handles the not-found case correctly using a realistic store.
// Pick it when: absence, presence, and retrieval semantics all need to be realistic.

// ─────────────────────────────────────────────
// VERSION C: Spy / Mock
// ─────────────────────────────────────────────
test("notifyUser sends exactly one email to the correct address") {
  // Arrange
  stubUserRepository = stub()
  stubUserRepository.findById("u1") returns User(email: "a@example.com")

  spyEmailSender = spy()   // records all calls

  service = new NotificationService(stubUserRepository, spyEmailSender)

  // Act
  service.notifyUser("u1", "Hello")

  // Assert — on the interaction (the side effect IS the contract)
  calls = spyEmailSender.callsTo("send")
  assert calls.count == 1
  assert calls[0].args.to == "a@example.com"
  assert calls[0].args.body contains "Hello"
}
// Verifies: the service delegates email-sending to the EmailSender with the right address.
// Pick it when: the correct triggering of a side effect is the behavior under test.
```

After you write your three versions, fill in this sentence template for each:

```
Version A (stub):   "This test verifies [___] and I would pick it when [___]."
Version B (fake):   "This test verifies [___] and I would pick it when [___]."
Version C (spy):    "This test verifies [___] and I would pick it when [___]."
```

The exercise reveals whether your double choice matches the thing the test is actually asserting on.

---

## Pitfalls

**Pitfall 1: Calling everything a mock**

The tell: your test uses a mocking framework and every collaborator is configured with `mock()`, regardless of whether you ever assert on it.

Fix: after writing a test, read its assertion. If you are asserting on the unit's return value or resulting state, rename the double `stub` or `fake` in your mental model (and in the variable name). Swap it to a stub configuration if your framework lets you. Calling a stub a mock trains the next reader to look for interaction assertions that are not there.

**Pitfall 2: Using a mock when a stub suffices**

The tell: a collaborator has pre-programmed expectations ("must be called once") but the test is actually checking a computed value — the expectation is incidental to what the test is for.

Fix: strip the expectation. Return the value the code needs and assert on the unit's output. If the test is not specifically about the interaction, do not encode it. Every unused assertion is a promise to never refactor, and you will regret it.

**Pitfall 3: Stubbing when you meant to verify**

The tell: the test passes even when you comment out the call to `EmailSender.send()`. The "test for sending email" was actually a test that only checked the return value; the sending could be entirely omitted and nobody's test noticed.

Fix: if the interaction is the contract, use a spy or mock. Write the assertion on the collaborator invocation explicitly. Run the test, then comment out the call in production code, and watch the test fail. If it does not fail, you have not tested the interaction.

**Pitfall 4: Fakes that drift from the real implementation**

The tell: a subtle bug passes because the fake's behavior diverges from the real dependency. The fake always succeeds on concurrent writes; the real database rolls one back.

Fix: treat fakes like small production code. Write tests for the fake itself (a "contract test") that pin down the key behaviors the real system would exhibit. At minimum, when the real system gains a new constraint or edge case, update the fake to match. Document the known simplifications the fake makes so readers know what it does not model.

**Pitfall 5: Over-verifying call counts**

The tell: mock expectations specify `exactly(1)` for a collaborator when the test does not care whether it is called once or several times — you just care that it was called *at all* with the right arguments.

Fix: assert the minimum you actually care about. `atLeastOnce()` is often more accurate than `exactly(1)`. Over-precise counts couple the test to an optimization the code is entitled to make — for instance, batching two calls into one or caching and skipping the second call.

**Pitfall 6: Mixing stub and mock concerns in one double**

The tell: a single double both returns a configured value that the code uses as input *and* has strict expectations on how many times it was called. When the test fails, you cannot tell whether the computation was wrong or the interaction count was wrong.

Fix: separate the concern when possible. Use one double to provide inputs and a second double to observe side effects. If your framework makes this inconvenient, at least place the interaction assertions last, clearly separated from the output assertions, so a failure is localizable.

---

## Terms used

- **Test double**: A stand-in for a real collaborator used in a test; the family includes dummy, stub, fake, spy, and mock.

- **Dummy**: A placeholder object passed only to satisfy a signature and never actually used by the code under test.

- **Stub**: A double that returns canned answers, feeding controlled input into the code under test. It does not verify or record.

- **Fake**: A working but simplified implementation of a dependency — such as an in-memory store standing in for a database — that actually operates but in a controlled, environment-appropriate way.

- **Spy**: A double that records how it was called (arguments, order, count) so the test can inspect those records in the assert phase.

- **Mock**: A double pre-programmed with expectations that fails the test itself if the specified interactions do not occur.

- **Stub-feeds, mock-asserts**: The directional distinction that a stub provides input *to* the test while a mock verifies an interaction *about* the test.

- **Interaction-based assertion**: An assertion that a collaborator was called in a certain way; appropriate when the interaction is itself an observable contract.

- **State-based assertion**: An assertion on the result or resulting state a caller observes, which survives behavior-preserving refactors.

- **Observable effect**: An externally meaningful consequence — an email sent, a gateway charged — that is a genuine part of the unit's contract and worth asserting on.

- **Hermetic test**: A test that controls its own world entirely and does not reach out to live, drifting external systems.

- **Arrange-Act-Assert (AAA)**: The three-phase shape of a test — set up the situation, perform the one behavior under test, then assert on an observable result.

---

## Going deeper

**Read:**
- Gerard Meszaros, *xUnit Test Patterns* — the original rigorous treatment of the five doubles. Chapter 11 ("Using Test Doubles") is the canonical reference even today.
- Martin Fowler's essay "Mocks Aren't Stubs" (martinfowler.com) — the widely-cited plain-English articulation of the stub/mock directional distinction and the classicist/mockist divide.

**Practice:**
- Take any unit you wrote recently that touches two or more collaborators. Identify which collaborator feeds the unit input and which collaborator the unit reports to as a side effect. Write the test twice: once with only stubs (asserting on output), once with a spy or mock (asserting on the interaction). Notice what each version misses.
- Build a tiny in-memory fake for one of your real repositories or caches. Add a test that saves something, retrieves it, and confirms the round-trip. Then add a test for a constraint the real store enforces (uniqueness, ordering). You are now writing contract tests for your fake.

**Bridge to Rung 5 — Contract, Not Implementation:**
The doubles vocabulary you built here is the foundation for the harder question Rung 5 confronts: *when* should you ever assert on an interaction at all? Mocks are legitimate tools, but every mock expectation encodes an implementation detail — the fact that your unit calls *this* collaborator in *this* way. Rung 5 draws a sharper line: the contract is what an external caller observably experiences; implementation details are everything else. A mock asserting on a private method call or an internal cache-hit count is not a contract assertion, it is an implementation assertion, and it breaks on every refactor that does not change behavior. After this lesson you know how to use doubles. Rung 5 teaches you when using a mock is the right call versus when it is a test that is promising too much.
