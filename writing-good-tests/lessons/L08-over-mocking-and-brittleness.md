# Lesson 8 — Over-Mocking and Brittleness: When Doubles Backfire

> **The mirror trap**: a test that restates the implementation is a mirror, not a check — it reflects the code perfectly and catches nothing.

**Tier:** Advanced  ·  **Lesson handle:** Find a mock-heavy test where setup rivals the production code, rewrite it to use a fake or real collaborator and assert on behavior, and separately replace one mock of an un-owned dependency with a fake of a thin owned wrapper.

---

## Intuition

Imagine a crash-test dummy built with extraordinary fidelity. Not just the right weight and dimensions — this one has a simulated skeleton, synthetic organs, articulated fingers. The engineers spent three weeks constructing it. Then they bolt it to the seat, run the car into a wall, and inspect the results. The dummy's sensors confirm exactly what they predicted: the force sequence matches the calculated model. The airbag fired at the right millisecond. The seatbelt locked correctly. Every measurement lines up.

There is one problem. The dummy was bolted to the seat frame. It could not move in the ways a real human body moves. The readings confirm that the car performed the choreography the engineers scripted — the dummy did exactly what the simulation said a dummy would do. What the test did not capture is what happens when mass shifts unexpectedly, when the occupant is braced differently, when the interaction between seat, belt, and body creates a force path the model didn't anticipate. The dummy confirmed the model. It did not confirm the car.

A heavily mocked test works exactly like this. Each mock is a puppet you built to behave a certain way. When you call the code under test and it calls those mocks, and the mocks do what you told them to do, and the test passes — what you have confirmed is that your code performs the choreography you scripted. You have not confirmed that the behavior is correct. You have confirmed that the code is consistent with your current mental model of how the collaboration should work.

This is the central irony of over-mocking: it feels rigorous. There are many setup lines. There are explicit expectations. The test looks serious. But it is actually less honest than a test with no doubles at all, because a test with no doubles at least exercises a real path. The over-mocked test exercises a simulation of a path that you designed to pass.

Now extend the analogy in a second direction. Suppose the engineers redesign the airbag timing. Everything about the outcome for an occupant is identical — in fact, slightly better. But the internal sequence changed: the airbag fires 8 milliseconds later because the sensor algorithm was improved. The crash-test dummy, bolted to its expectations about call-at-millisecond-47, now fails. The engineers have to update the test. The car is safer. The test is red. This is the definition of a brittle test: it breaks on changes that preserve or improve behavior.

These two failure modes — dishonesty and brittleness — appear together whenever a test has more mock setup than logic. They are inseparable because the same act (asserting on internal call sequences) is both what makes the test fragile and what makes it a mirror rather than a genuine check.

---

## What's Actually Happening

### The three simultaneous harms of over-mocking

Heavy mocking does not have one problem. It has three, and they compound.

**Harm 1: Coupling to how.** When a test pre-programs mock expectations for which methods get called, in which order, with which arguments, it pins the implementation. The test now encodes not just what the unit should do but how it does it at the level of method dispatch. Every internal refactor — extracting a helper, inlining a loop, changing the order of two operations that produce the same result — is visible to the test. The test breaks. You fix it. The feature is unchanged. This is pure maintenance tax with zero signal.

The tell is when you find yourself reading a test to understand the production code rather than to understand the behavior. If a test teaches you the implementation, it is a spec of the internals. If it teaches you the behavior, it is a spec of the contract. Only the latter is valuable over time.

**Harm 2: False confidence.** A mock always behaves perfectly. You told it exactly what to return and it returns that, every time, with no drift, no latency, no surprising edge case. This means a test that mocks a database returns the data you said to return, regardless of whether the real database would behave that way in that situation. The test passes. You deploy. The real database does something unexpected — a null field, a row that wasn't there, a constraint violation — and the feature breaks in production.

The test was green. The feature was broken. This is the worst outcome a test suite can produce. It is worse than no test, because no test causes anxiety and prompts caution. A passing test causes confidence, and false confidence is more dangerous than admitted ignorance.

**Harm 3: Reading the test teaches the implementation, not the behavior.** When you come back to a test six months later and try to understand what it was testing, you read the mock setup: "OK, it's mocking the repository, expects `findById` to be called with `42`, returns this user object, expects `save` to be called with a modified user..." What you learn is the internal machinery. What you do not learn is: what is the observable outcome? What is the user-visible guarantee this test enforces? A well-written test answers that in its name and its assertion. A mock-heavy test buries the answer under infrastructure.

### The mock-setup-to-logic ratio

This ratio is the quickest empirical signal that a test has gone wrong. Measure it concretely: count the lines of mock configuration (creating mocks, setting return values, setting expectations) against the lines that exercise and assert behavior.

When setup rivals or exceeds the logic, the test is almost certainly brittle and probably dishonest. A test guarding a ten-line method should not have forty lines of mock configuration. If it does, one of two things is true: either the method genuinely does too much (a design problem in the production code), or the test has chosen to model the implementation rather than the behavior (a design problem in the test).

Both situations are worth fixing. But they are fixed differently. If the production code is genuinely too complex, the test is a signal to refactor it. If the production code is fine but the test is over-constrained, the fix is to loosen the test toward a behavioral assertion.

### Brittle vs. robust as a spectrum

Brittleness is not a binary. Tests exist on a spectrum from completely coupled to the implementation on one end to fully decoupled from internals on the other. A few reference points:

- **Most brittle:** Verify that specific private methods are called in a specific order. The test breaks on any internal restructuring. This is almost always wrong.
- **Quite brittle:** Verify that specific public methods on a collaborator are called with specific arguments. Breaks when you rename a method, split it into two, or change argument shape while preserving behavior.
- **Moderately stable:** Verify that an interaction happened (a method was called at all, or called once), but not the exact arguments. Breaks when you add or remove a collaborator.
- **Stable:** Assert on the observable output or state after the operation. Survives refactors that preserve behavior.
- **Most stable:** Assert on durable invariants and outcomes, using real or very-close-to-real collaborators. Survives wide refactoring, catches real integration issues.

The goal is not to always be at the most-stable end. Sometimes an interaction is itself the observable behavior — an email sent is a side effect worth verifying as a sent email, not just as a database record. But the default should be: push toward the stabler end unless there is a specific reason to go toward the brittle end.

The question to ask when choosing where to assert is: "If I completely reimplemented this unit's internals while preserving its contract, would this test still pass?" If the answer is no, the test is coupled to the implementation.

### Mocking what you don't own

There is a specific and particularly common form of over-mocking that deserves its own treatment: mocking third-party dependencies directly.

When you stub an HTTP client library, a cloud storage SDK, an email service library, or anything in the standard library that crosses a process boundary, you are doing something subtle and dangerous. You are encoding your assumptions about that library's behavior into your test setup. Those assumptions might be correct today. They might be wrong today in subtle ways you have not discovered. And they will not self-correct when the library changes.

Consider stubbing an HTTP client to return a specific error when the server is unreachable. Your stub does this by returning a particular exception type. Later, the library authors change their error-handling: the same scenario now raises a different exception type, or returns a value and sets an error field, or propagates the error differently. Your stub still behaves the old way. Your unit tests still pass. Your production code now fails to handle the error correctly because the error path was never tested against the real thing.

You have tests. The tests pass. The feature is broken. Same failure mode, different cause.

The remedy is the thin owned wrapper pattern. Instead of mocking the HTTP client directly, you define a small interface that represents what your domain needs from the network — for example, an interface called `EmailGateway` with a method `send(recipient, subject, body)`. In production, the implementation of this interface talks to the real HTTP client or SDK. In unit tests, you fake the interface with a simple in-memory implementation. The interface is yours: you control its shape, its semantics, and its error model.

This buys you two things. First, your unit tests are now testing against an interface you defined and understand, not against someone else's library. Second, you can write a separate, integration-level contract test that verifies your real `EmailGateway` implementation behaves correctly against the real thing. The unit tests verify the logic around the gateway. The contract test verifies the gateway itself. The concerns are separated, and both are actually verified.

The guiding principle is: only mock what you own. If you do not own the type, wrap it until you do.

### The classicist/mockist axis (referenced, not re-taught)

This lesson is not the right place to re-teach the full classicist versus mockist debate — that belongs to the TDD guide and Rung 4's introduction to doubles. But a brief reference is useful as context.

The classicist school prefers real collaborators wherever practical, asserting on state and outcomes. This approach is refactor-tolerant and provides some integration coverage for free. The tradeoff is coarser failure messages — when a test fails, it might be any of the collaborators involved, and diagnosis requires more investigation.

The mockist school isolates every unit behind mocks and asserts on interactions. Failure localization is sharp — when a test fails, it is almost certainly this specific unit. The tradeoff is fragility on refactors and no coverage of the integration between units.

Neither is universally correct. Most experienced practitioners occupy a middle ground: use real collaborators for things that are fast and deterministic (pure logic, in-memory data structures, simple value transformations), use fakes for things that are slow or stateful (databases, external services, file systems), use mocks sparingly for things where the interaction itself is the contract (sending exactly one email per order, not two).

The practical implication for this lesson: when you find a test with a mock-setup-to-logic ratio above roughly 1:1, the first question to ask is not "how do I fix the mock setup?" but "should there be a mock here at all?"

### Passing while the real collaboration is broken

This deserves a standalone section because it is the most insidious consequence of over-mocking.

Consider two units: `OrderProcessor` and `InventoryService`. `OrderProcessor` calls `InventoryService.reserve(itemId, quantity)`. A heavily mocked test of `OrderProcessor` stubs `InventoryService` to return success. The test verifies `OrderProcessor` handles the success case correctly.

Now someone changes the signature of `reserve` to take an `InventoryRequest` object instead of two parameters. They update `InventoryService`. They forget to update `OrderProcessor`. The stub in the test still returns success for any call. The test still passes. The integration is broken.

If the test had used a real `InventoryService` (or a carefully maintained fake that mirrors the real interface), the compilation or runtime error would have surfaced immediately. The mock, by being infinitely compliant, hid the breakage.

This is not a theoretical scenario. It happens constantly in codebases where mocking is the reflex, and it is one of the primary reasons teams lose confidence in their test suites over time. Green tests, broken features — the suite has become a ceremonial artifact rather than a safety net.

---

## The Workflow (Copy This)

Use this five-step audit whenever you suspect a test has become brittle or dishonest.

**Step 1: Measure the mock-setup-to-logic ratio.**

Count the lines of mock configuration in the arrange phase. Count the lines that constitute the actual logic under test. Count the lines in the assertion. If setup is larger than assert + act combined, flag the test for review. This is not a strict rule — a genuinely complex collaboration might need meaningful setup — but the ratio is a reliable first signal.

**Step 2: Ask the broken-collaborator question.**

Mentally break the real collaborator. Imagine the actual database returns empty. Imagine the actual HTTP service returns a 500. Imagine the actual email library throws an unexpected exception type. Does the test still pass? If yes, the test provides no coverage of the interaction between your unit and the real thing. Make a note of which interactions are unverified.

**Step 3: Identify what the test is actually asserting on.**

List the assertions. Are they on state — a return value, a resulting record, a side effect visible to a caller? Or are they on interactions — which methods were called, how many times, with what arguments? For each interaction assertion, ask: is this interaction itself the observable contract, or is it merely the current mechanism by which the contract is fulfilled? If it is the latter, it should not be an assertion at all.

**Step 4: Replace where practical.**

For mocks of collaborators you own: if the collaborator is fast and deterministic (pure logic, simple data), consider using the real thing. If the collaborator is slow or has side effects (I/O, external service), write or find a maintained fake that implements the same interface and use that instead. Delete mock expectations that were testing internal choreography rather than outcomes. Replace them with state-based assertions.

For mocks of collaborators you don't own: introduce a thin owned wrapper interface. Write a fake of that wrapper for unit tests. Write a contract or integration test that exercises the real implementation of the wrapper against the real dependency. Remove the direct mock of the third-party type.

**Step 5: Verify the rewritten test can catch real bugs.**

After rewriting, deliberately introduce a bug in the production code. Does the test go red? If not, the test still isn't catching what it should. Try introducing the specific bug the original test was meant to guard against, then verify the rewritten test catches it.

---

## Produce the Artifact

### Brittleness audit checklist

Run this checklist against any test you suspect has gone wrong.

```
BRITTLENESS AUDIT CHECKLIST
============================

[ ] Mock-setup-to-logic ratio
    Lines of mock config: ___
    Lines of act + assert: ___
    Ratio > 1:1? FLAG.

[ ] Broken-collaborator test
    Would the test pass if the real collaborator were broken?
    Yes → test provides no integration coverage for this path. FLAG.

[ ] Assertion type
    Are assertions on state/outcome, or on internal call sequences?
    Mostly internal call sequences → test is coupled to HOW. FLAG.

[ ] "What behavior does this test guarantee?" question
    Can you answer in one sentence without describing internal steps?
    No → test is documenting implementation, not behavior. FLAG.

[ ] Owns its mocks?
    Are any mocked types owned by a third party (library, SDK, stdlib)?
    Yes → direct mock of foreign type. Wrap + fake instead. FLAG.

[ ] Redundancy with real test
    Does a higher-level test (integration, E2E) cover this path?
    No + test has FLAGs above → brittleness buys nothing here.

[ ] Would a rename of an internal helper break this test?
    Yes → test is too tightly coupled to the implementation.
```

### Before/after rewrite example

The following is a language-agnostic pseudocode pair. The "before" version is a realistic mock-heavy test. The "after" version asserts on behavior using a fake.

```
// ============================================================
// BEFORE: over-mocked, brittle, and partly dishonest
// ============================================================

test "processOrder places reservation and creates order record" {

    // 40-ish lines of mock setup
    mockInventoryService = mock(InventoryService)
    mockOrderRepository  = mock(OrderRepository)
    mockEmailService     = mock(EmailService)
    mockAuditLogger      = mock(AuditLogger)

    when(mockInventoryService.reserve("ITEM-99", 2)).thenReturn(ReservationResult.SUCCESS)
    when(mockOrderRepository.nextOrderId()).thenReturn("ORDER-001")
    when(mockOrderRepository.save(any(Order))).thenReturn(void)
    when(mockEmailService.send(any(EmailRequest))).thenReturn(void)
    when(mockAuditLogger.log(any(AuditEvent))).thenReturn(void)

    processor = new OrderProcessor(
        mockInventoryService,
        mockOrderRepository,
        mockEmailService,
        mockAuditLogger
    )

    processor.process(order(customerId: "CUST-1", itemId: "ITEM-99", qty: 2))

    // Asserts on internal choreography, not outcomes
    verify(mockInventoryService).reserve("ITEM-99", 2)          // HOW
    verify(mockOrderRepository).nextOrderId()                   // HOW
    verify(mockOrderRepository).save(argThat(o -> o.id == "ORDER-001")) // HOW + brittle ID coupling
    verify(mockEmailService).send(argThat(e -> e.recipient == "CUST-1"))// HOW
    verify(mockAuditLogger).log(any(AuditEvent))                // HOW
}

// Problems:
// - setup is ~3x the logic
// - every assertion is on internal call sequences
// - rename or reorder any internal step → test breaks
// - if InventoryService.reserve changes signature → test still passes
// - teaches the implementation, not the behavior

// ============================================================
// AFTER: fake collaborators, behavioral assertions
// ============================================================

test "processOrder creates a confirmed order and notifies the customer" {

    // Fakes are pre-built, maintained, mirror real interfaces
    inventory = new FakeInventoryService()          // in-memory, starts with no reservations
    inventory.addItem("ITEM-99", stockQty: 10)

    orders    = new FakeOrderRepository()           // in-memory, implements OrderRepository
    emails    = new FakeEmailSender()               // records sent emails

    processor = new OrderProcessor(inventory, orders, emails)

    processor.process(order(customerId: "CUST-1", itemId: "ITEM-99", qty: 2))

    // Assert on WHAT, not HOW
    savedOrder = orders.findByCustomerId("CUST-1").first()
    assert savedOrder != null
    assert savedOrder.status == OrderStatus.CONFIRMED
    assert savedOrder.lineItems.contains(item("ITEM-99", qty: 2))

    assert inventory.reservedQtyFor("ITEM-99") == 2        // observable effect
    assert emails.sentTo("CUST-1").count() == 1            // observable effect, not call-verify

    // Note: no assertions on which internal methods were called or in what order.
    // Refactor the internals freely — these assertions survive.
}

// ============================================================
// WRAPPING AN UN-OWNED DEPENDENCY
// ============================================================

// Original brittle pattern: mocking the HTTP library directly
test "sendWelcomeEmail calls HTTP client with right payload" {
    mockHttpClient = mock(HttpClient)         // third-party type — DO NOT mock this
    when(mockHttpClient.post(any(Request))).thenReturn(Response(200))
    ...
    verify(mockHttpClient).post(argThat(r -> r.body contains "Welcome"))
    // Encodes YOUR assumption about the library's interface.
    // Library upgrades silently break this assumption.
}

// Better: own the boundary

interface EmailGateway {
    fun send(to: String, subject: String, body: String): SendResult
}

class RealEmailGateway(httpClient: HttpClient) : EmailGateway {
    // uses httpClient internally — tested in a contract test, not here
    override fun send(...) { ... }
}

class FakeEmailGateway : EmailGateway {
    val sent = mutableListOf<EmailRecord>()
    override fun send(to, subject, body) {
        sent.add(EmailRecord(to, subject, body))
        return SendResult.OK
    }
}

// Unit test uses FakeEmailGateway — asserts on behavior
test "sendWelcomeEmail delivers a message addressed to the new user" {
    gateway   = new FakeEmailGateway()
    service   = new WelcomeService(gateway)

    service.onUserRegistered(User(email: "ada@example.com", name: "Ada"))

    assert gateway.sent.size() == 1
    assert gateway.sent[0].to == "ada@example.com"
    assert gateway.sent[0].subject contains "Welcome"
    // No assumptions about HttpClient internals whatsoever.
}

// Contract test (integration level, runs against real HTTP service in CI):
test "RealEmailGateway.send successfully delivers through the real provider" {
    realGateway = new RealEmailGateway(realHttpClient)
    result = realGateway.send("test@internal.example.com", "Contract test", "body")
    assert result == SendResult.OK
    // This is the only test that touches the real HTTP client.
    // If the library changes, this fails. Everything else is insulated.
}
```

---

## Pitfalls

**Pitfall 1: Mock setup longer than the production logic it guards.**
The tell: the arrange phase is four times as long as the act phase. You find yourself maintaining the test as if it were a second copy of the implementation.
Fix: measure the ratio explicitly. If setup outweighs behavior, replace mocks with fakes or real collaborators. If the production code genuinely has too many collaborators, the test is signaling a design smell in the production code — address that first.

**Pitfall 2: Verifying internal call sequences as if they were the contract.**
The tell: your assertions are `verify(mock).method(args)` rather than assertions on return values or state. The test passes after a refactor that changes the internal structure, then you discover you have to update the test even though the feature still works.
Fix: identify what observable outcome the test is actually trying to protect. Assert on that outcome. Delete the interaction verifications unless the interaction itself is the external contract (e.g., an event published to an external bus, a charge attempted exactly once on a payment gateway).

**Pitfall 3: Mocking un-owned types directly.**
The tell: your mock setup reaches into a library type — an HTTP client, a cloud SDK class, a database driver interface — that your codebase did not define. You find yourself matching against method names and argument shapes that belong to someone else's API.
Fix: wrap the foreign dependency in a thin interface you own. Fake that interface in unit tests. Write a focused contract test that exercises the real wrapper against the real thing. The foreign type appears in exactly one place in your tests: the contract test.

**Pitfall 4: Fakes that drift from real behavior.**
The tell: a unit test suite is green, but a manually observed feature is broken. Investigation reveals the fake collaborator was never updated when the real implementation changed its semantics (e.g., the real service now returns a different error code for a specific case, the fake still returns the old code).
Fix: treat fakes as first-class production artifacts, not throwaway test scaffolding. Keep them in the same repository. Add contract tests that verify the fake and the real implementation agree on a set of behavioral scenarios. When the real thing changes, the contract test goes red and reminds you to update the fake.

**Pitfall 5: Mocking everything reflexively.**
The tell: you reach for the mock framework as the first tool regardless of whether the collaborator is fast, pure, and deterministic. An in-memory map gets mocked. A small utility function gets mocked. A value object gets mocked.
Fix: adopt a deliberate doubles policy. Real implementations for fast, deterministic collaborators. Fakes for I/O, slow, or stateful ones. Mocks only when the interaction is the contract and the collaborator is owned. Default to the lightest double that is not dishonest.

**Pitfall 6: Tests are green while the feature is broken.**
The tell: after deploying, production breaks. You look at the test suite and everything is green. Investigation reveals that the mocks were returning values that the real system would never return in that scenario.
Fix: this pitfall is the combined consequence of pitfalls 1-5. The remedy is the broken-collaborator question from the workflow: before accepting a mock-based test, deliberately break the real collaborator and verify the test goes red. If it does not, the test provides no actual coverage of that path and should be rewritten or supplemented with an integration test.

---

## Terms Used

- **Over-mocking**: Wrapping a unit in so many mocks that the test restates the implementation, shatters on refactors, and can pass while the real collaboration is broken.

- **Brittle test**: A test that breaks on changes that preserve behavior, imposing maintenance cost without catching real bugs.

- **Robust test**: A test that stays green through behavior-preserving refactors and goes red only for real behavioral regressions.

- **Mock**: A double pre-programmed with expectations that fails the test itself if the specified interactions do not occur.

- **Fake**: A working but simplified implementation of a dependency, such as an in-memory store standing in for a database.

- **Stub**: A double that returns canned answers, feeding controlled input into the code under test.

- **Stub-feeds, mock-asserts**: The directional distinction that a stub provides input to the test while a mock verifies an interaction about the test.

- **Mocking what you don't own**: Stubbing a third-party or standard-library dependency directly, which encodes unverified assumptions about external behavior.

- **Thin owned wrapper**: A small interface you control wrapped around a foreign dependency, faked in unit tests and verified against the real thing separately.

- **Contract**: A unit's externally observable promise — its inputs, outputs, and visible effects — as opposed to its internal implementation.

- **Implementation detail**: The internal steps (private methods, call order, helper counts) by which a unit fulfills its contract; tests that assert on these break on harmless refactors.

- **State-based assertion**: An assertion on the result or resulting state a caller observes, which survives behavior-preserving refactors.

- **Interaction-based assertion**: An assertion that a collaborator was called in a certain way; appropriate only when the interaction is itself an observable contract.

- **Observable effect**: An externally meaningful consequence (an email sent, a gateway charged once) that is a genuine part of the contract worth asserting on.

- **Stable assertion boundary**: A deliberately chosen layer at which tests assert, drawn so internal refactors do not cascade into mass test rewrites.

- **Classicist (Detroit) school**: The testing style that prefers real collaborators and asserts on resulting state; refactor-tolerant but coarser in failure localization.

- **Mockist (London) school**: The testing style that isolates a unit with mocks and asserts on interactions; sharp failure localization but refactor-fragile.

- **Doubles policy**: A team convention specifying what may be mocked, what must be faked, and what is tested for real.

- **Test double**: A stand-in for a real collaborator used in a test; the family includes dummy, stub, fake, spy, and mock.

- **Hermetic test**: A test that controls its own world entirely and does not reach out to live, drifting external systems.

- **Confidence and changeability**: The north star of testing — tests exist to enable safe change, not to satisfy a coverage number or ceremony.

---

## Going Deeper

**Read:**
- "Growing Object-Oriented Software, Guided by Tests" (Freeman and Pryce) is the canonical source for the mockist school done well. Read it specifically to understand what the style looks like when applied with discipline — and to see why even its authors rely heavily on owned interfaces and integration-level testing to catch what unit mocks cannot.
- "Unit Testing: Principles, Practices, and Patterns" (Khorikov) devotes substantial attention to the over-mocking failure mode and the classicist alternative. His four-quadrant framework for categorizing tests by complexity and collaboration is practical.

**Practice:**
- Take a test suite you work in and run the brittleness audit checklist against the five most recently added tests. Note the ratio, the assertion type, and whether any third-party types are being mocked directly. One finding per test is enough.
- Find one test where a mock of a third-party type exists. Write the thin owned wrapper interface and a fake for it. Note how the test changes — specifically, note how the setup shrinks.
- Deliberately break the real collaborator behind a mock-based test and observe whether the test catches it. Then do the same experiment with a fake-based test. The difference in what gets caught is the difference in coverage.

**Bridge to Rung 9 — Generative and Table-Driven Tests:**
Rung 8 has focused on a particular kind of missing coverage: the coverage lost when mocks substitute invented behavior for real behavior. Rung 9 addresses a different and complementary kind of missing coverage: the coverage lost when hand-picked examples fail to explore the space of inputs.

A mock-free test that asserts on real behavior is a much better candidate for generative testing than a mock-laden one. When your test exercises a real fake collaborator with a specific input, you can often generalize it: instead of one chosen input, a property test generates many. Instead of checking one specific output, you check an invariant — a property that must hold across all outputs.

The shift from Rung 8 to Rung 9 is the shift from "does this specific example work?" to "does this property hold for all examples?" Both rungs share the same foundation: tests that assert on observable behavior at stable boundaries. The generative rung builds directly on the behavioral rung. If your tests are still asserting on internal call sequences, property testing will not help — there is no stable property to assert on when the test is coupled to the implementation.
