# L03 — Integration Testing Strategy and the Test Double Line

> **Every integration test is a decision**: which collaborators run for real, and which ones are stand-ins — and getting that decision wrong, in either direction, is where most integration test suites fall apart.

**Tier:** Novice  ·  **Lesson handle:** A collaborator table for one component listing each dependency as real-or-doubled, with the double kind named, the one-line reason recorded, and the single cell where over-mocking would let a real bug slip through green.

---

## Intuition

Imagine you are staging a rehearsal for a Broadway musical. You have a full cast, an orchestra pit, a lighting crew, costume designers, and a stage manager. On opening night, everything runs together — that is production. But you cannot afford to hire the real orchestra for every blocking rehearsal. The violins alone cost a fortune, they are hard to schedule, and when the second-act choreography is broken, you do not need them there to find it.

So you make deliberate decisions. The lead actors are always in the room — they are the thing you are actually rehearsing. The stage manager is always there — they call cues and their timing is load-bearing. But the orchestra? You run a backing track. The costume designer? You use stand-in pieces. The lighting crew? You tell them "spot on center stage" and they nod, but you are not actually watching the lights.

That is exactly the decision an integration test makes. You are rehearsing the interaction between real components — the code under test and the collaborators whose behavior shapes its output. The question is never "should I use stand-ins?" The question is always "which stand-ins are acceptable here, and which ones would let me miss a real problem?"

Where most teams go wrong is treating this as a binary: either "use mocks everywhere" (fast, fake, green-means-nothing) or "spin up everything real" (slow, fragile, expensive). The craft is in drawing the line thoughtfully, naming what you chose and why, and knowing what class of bug each choice leaves unchecked.

The word "mock" has become a catch-all that collapses four genuinely different concepts. When you call everything a mock, you hide the thinking. A stub is doing a different job than a mock, which is doing a different job than a fake, which is doing a different job than a spy. Getting the vocabulary right is not pedantry — it is how you stay honest with yourself about what your test is actually verifying.

---

## What's actually happening

### The four kinds of test double

Gerard Meszaros coined the term "test double" as an umbrella (the way "stunt double" means "someone standing in for the real actor"). Under the umbrella live four distinct tools. Each has a different job, and reaching for the wrong one creates silent gaps.

#### Stub

A stub returns canned, predetermined answers so the code under test has something to work with. It does not care how it was called. It has no memory of how many times it was called or with what arguments. It just produces output on demand.

The prototypical stub is a dependency that returns a fixed response. Imagine a pricing service that your order module calls to get the current price of a product. In a unit or partial-integration test for the order module, you do not want to call the real pricing service — it might be slow, it might be flaky, or its prices might change and break your test. So you stub it: "whenever someone asks for the price of item 42, return 9.99." The stub is silent otherwise. It makes no assertion.

Stubs are for controlling inputs to the code under test. They are passive.

#### Mock

A mock is pre-programmed with expectations and it asserts on the interaction. After the test runs, the mock verifies that it was called in a specific way — with specific arguments, a specific number of times, in a specific order. If the expectation is not met, the test fails.

The critical distinction from a stub: a mock is an assertion mechanism, not just an input-control mechanism. When you use a mock, you are saying "I care not just what output my code produces, but how it communicates with this collaborator." For example: "I expect the email service to be called exactly once, with this recipient address, after an order is placed." That is a behavioral assertion, and a mock enforces it.

The risk with mocks is that they tightly couple the test to the implementation's communication pattern. If you refactor the order module to batch emails instead of sending one at a time, and the observable behavior is the same, the mock fails because the call pattern changed. This is the right failure if you intended to assert on the calling convention; it is an annoying false negative if you did not mean to. Choose mocks deliberately when the interaction itself is the thing being verified.

```typescript
// Stub: just returns something so the code has data to work with
const pricingService = { getPrice: () => 9.99 };

// Mock: asserts on the interaction itself
const emailService = { send: jest.fn() };
await placeOrder(order, { pricingService, emailService });
expect(emailService.send).toHaveBeenCalledWith(order.customerEmail, "order-confirmation");
```

#### Fake

A fake is a real, working, lightweight implementation that is suitable for tests but not for production. It is not a stand-in that returns canned answers — it actually does the work, just in a simplified way.

The canonical example is an in-memory database. It accepts real SQL (or real key-value operations), enforces constraints, returns real query results, and behaves like a database in all the ways your application code touches — but it stores everything in RAM and evaporates when the process exits. Another example: a local file store that uses the filesystem in the test process instead of calling a remote object storage API.

Fakes are the most powerful double because they exercise real code paths against real behavior. They are also the most expensive to build and maintain — someone has to write the fake and keep it in sync with the real thing. But when a well-maintained fake exists, it is often far better than either stubs (too passive) or mocks (too interaction-coupled).

The flight simulator analogy is exact: a flight simulator is a fake. It is not a real plane, but it does real work — it models physics, instruments, navigation, communication. A good simulator catches real problems that a checklist (stub) or a recorded flight (mock) never could. But you still know it is not the same as the actual plane, which is why you eventually test on the real thing too.

#### Spy

A spy is a thin wrapper around a real (or fake) collaborator that records how it was called, so the test can inspect those calls afterward. Unlike a mock, it does not pre-program expectations up front — it lets the interaction happen, records it, and then the test makes assertions on the recording after the fact.

The practical difference is one of style and flexibility. With a mock, you say before the code runs: "I expect to see X." With a spy, you let the code run and then say: "Let me look at what actually happened." Spies are particularly useful when you want to verify a side effect (an event was emitted, a log was written, a message was queued) without blocking the primary behavior.

### Why naming the kind forces clarity

When a developer writes "I'll just mock the database," they are making a low-resolution decision. They do not know yet whether they want to:

- Return canned rows to drive the code under test (stub)
- Verify the database was queried with a specific SQL string (mock)
- Run a real lightweight in-memory database (fake)
- Record which queries were executed for later inspection (spy)

These are four different answers to four different questions. Conflating them under "mock" means you write the test first and discover its actual semantics only when it breaks — or when it does not break when it should.

Naming the kind is a forcing function. It demands that you answer: "What is the job of this stand-in?" And that answer, made explicit, shapes a much tighter, more honest test.

### The strategic line: real vs. doubled

Deciding which collaborators run real and which get doubled is a strategic question, not a mechanical one. The right frame is risk-weighted cost.

**Run real when it is cheap, deterministic, and yours.**

The most valuable integration bugs hide at the boundary between your code and the services you control: your database schema, your cache, your message broker that you operate. These are the boundaries where schema drift bites, where query semantics surprise you, where constraint enforcement catches bad assumptions. If running your database real costs you one second of test time, that is nearly always worth paying.

An in-memory version of your database — even a well-maintained fake — silently hides an entire class of bug: migration behavior. Schema-change scripts exercise real database features (type casting, index behavior, constraint evaluation, transaction isolation) that in-memory substitutes silently fail to reproduce. When your migration breaks silently against the real engine, the only test that catches it is the one that ran against the real engine.

Similarly, an in-process message broker (if your broker library offers one) is cheap to run and exercises your message serialization, routing, and handler invocation in ways a stub never could. If it is deterministic and fast, run it real.

**Double the slow, costly, non-deterministic, and unowned.**

Third-party payment gateways, external email providers, SMS services, and upstream APIs you do not control are the right candidates for doubling. There are several overlapping reasons:

- They introduce real-world latency that makes your suite slow.
- They have rate limits and costs that scale painfully with test runs.
- They are non-deterministic — the same request might return different results depending on network state, their internal state, or time.
- You cannot control their failure modes for testing (what happens when the payment gateway returns a 503? you need to simulate that).
- They are not yours to operate, so you cannot guarantee uptime or isolation.

For these, you want a stub (for passive input-control: "the payment gateway returns a success response") or a fake (for behavioral coverage: a local in-memory implementation of the payment protocol). You might also reach for record-and-replay, which captures real interactions once and replays them in tests — but that is a technique for later rungs.

The deciding question is not "is this real?" but "does running this real give me integration confidence I cannot get more cheaply another way?" For your own database: yes. For a third-party API: almost always no, especially once you combine a contract or a well-maintained fake with verification against the real thing in a pre-deploy environment.

```mermaid
flowchart TD
    A[Collaborator this operation touches] --> B{"Cheap, deterministic,<br/>and yours to operate?"}
    B -->|Yes| C{"Is this where real<br/>integration bugs hide?"}
    C -->|Yes| D[Run it real]
    C -->|No| E[Double it]
    B -->|No| E
    E --> F{"What job does<br/>the double need to do?"}
    F -->|"Return controlled data"| G[Stub]
    F -->|"Verify how it was called"| H[Mock]
    F -->|"Behave like the real thing, lightweight"| I[Fake]
    F -->|"Record calls for later inspection"| J[Spy]
```

*Deciding whether a collaborator runs real or gets doubled, and which kind of double to reach for.*

### Over-mocking: the silent green failure

Over-mocking is the failure mode where so much of the test is faked that the test verifies the code talking to a fiction — and it passes green while the real integration is broken.

Here is the concrete scenario. You have a user registration flow. It validates the email address, writes a record to the database, sends a confirmation email, and emits an event to an analytics queue. You want to integration-test this flow.

In an over-mocked version of this test, you stub the database to return success, stub the email service to return success, and stub the analytics queue to return success. The test passes. But what have you verified? You have verified that your code calls these things in the right order and passes something to each of them. You have not verified that:

- The database write actually persists the correct fields with the correct types.
- The email service actually receives a well-formed message payload.
- The queue message is serializable in a way the consumer can read.

The test is green. The real system is broken. The test is lying.

This is not hypothetical — it is the dominant failure mode of codebases that adopted mocking frameworks eagerly without asking the strategic question first. The suite grows large and green and gives false confidence. Engineers stop trusting it, not because it fails too often, but because it does not fail when things are wrong.

The antidote is the test double line: for each collaborator, you make an explicit decision and record a reason. The act of recording the reason forces you to confront whether "because it's easier to stub" is an acceptable answer, or whether you are leaving a real integration gap.

### Double drift: when the stand-in diverges from reality

Even a well-chosen stub or fake degrades over time if it is not maintained. This is double drift: the divergence between what your test double does and what the real collaborator actually does today.

Consider a stub for a payment gateway that models the response schema from two years ago. The payment gateway has added a new required field to its callback, and your stub still returns the old schema. Your tests pass. But your production code, which now needs to handle the new field, has never been tested against the right shape of response.

Double drift is insidious because it is silent and gradual. The stub worked when you wrote it. It stopped working when the real thing changed. The test suite gave you no signal, because the tests never ran against the real thing.

The mitigations are:

- For fakes you own: maintain them with the same rigor as production code.
- For external service stubs: pin to explicit schema versions and review when the dependency updates.
- For critical third-party integrations: complement stubs with a contract test or an occasional live verification run. (This is precisely what consumer-driven contract testing at Rung 8 is for.)

The broader principle is: every test double is a bet that the real thing behaves the way the double claims. The longer that bet runs without being checked, the more likely it has gone stale.

### The spectrum of integration granularity

Integration tests exist on a spectrum of how much they integrate. At one end, you have a test that exercises your repository layer against a real database but stubs every HTTP dependency. At the other end, you have a test that spins up your entire service and calls it over real HTTP but stubs only third-party services. Both are "integration tests." The label does not tell you what is inside.

This is why your collaborator decision table — the lesson's artifact — is more useful than the label. It is a precise map of what real machinery a given test exercises. When the test fails, that map tells you immediately whether the failure is in the database path, the HTTP path, or somewhere between.

The granularity decision follows the same risk-weighted cost principle: run more real machinery when the interaction is where the bugs are likely to be, run less real machinery when cost outweighs the coverage.

---

## The workflow (copy this)

Use this workflow whenever you are writing a new integration test or auditing an existing one.

**Step 1: Name the component under test.**
Write it down. "I am testing the OrderService's place-order operation." Be specific about the operation, not just the component.

**Step 2: List every collaborator that operation touches.**
Walk the code path. For each dependency that is invoked — database, cache, message broker, external API, internal service, file system — write it in a row of your table.

**Step 3: For each collaborator, ask the two-part question.**
- Is this collaborator cheap, deterministic, and mine to operate?
- Is the integration between my code and this collaborator a place where real bugs could hide?

If both answers are yes: run it real.
If either is no (slow, non-deterministic, not mine, bug-hiding risk is low): choose a double.

**Step 4: For collaborators you are doubling, name the kind.**
Ask: what job does this double need to do?
- I need it to return controlled data so my code has something to work with → stub.
- I need to verify my code called it in a specific way → mock.
- I need it to behave like the real thing in a lightweight way → fake.
- I need to record what happened and inspect afterward → spy.

Write the kind in your table.

**Step 5: Write the one-line reason for each decision.**
"Real: migration behavior and query semantics are where bugs hide."
"Stub: third-party rate limits and non-determinism; behavior verified by contract test."
"Fake: full behavioral coverage of message routing without production broker latency."

This line is your accountability. If you cannot write a genuine reason, you have not decided — you have defaulted.

**Step 6: Identify the over-mocking risk cell.**
For each doubled collaborator, ask: if I double this and it drifts, what real bug would I miss? Write that risk in the table. This is the cell where over-mocking would let a real bug through green.

**Step 7: Write the test.**
Now that you know exactly what is real and what is not, the test is much easier to set up. You know exactly what setup fixtures you need, exactly what stand-ins to configure, and exactly what you are verifying.

---

## Produce the artifact

The deliverable for this lesson is the collaborator decision table. Here is the template, followed by a worked example.

```markdown
## Collaborator Decision Table — [Component] [Operation]

| Collaborator         | Real or Doubled | Double Kind (if doubled) | Reason                                                              | Over-mocking risk if drifts                                      |
|----------------------|-----------------|--------------------------|---------------------------------------------------------------------|------------------------------------------------------------------|
| [Collaborator name]  | Real            | —                        | [One-line reason]                                                   | —                                                                |
| [Collaborator name]  | Doubled         | Stub                     | [One-line reason]                                                   | [What bug would pass green if this stub diverges from reality]   |
| [Collaborator name]  | Doubled         | Fake                     | [One-line reason]                                                   | [What bug would pass green if this fake diverges from reality]   |
| [Collaborator name]  | Doubled         | Mock                     | [One-line reason]                                                   | [What bug would pass green if this mock expectation is wrong]    |
| [Collaborator name]  | Doubled         | Spy                      | [One-line reason]                                                   | [What bug would pass green if spy recording assumptions are off] |
```

**Worked example — OrderService.placeOrder()**

```markdown
## Collaborator Decision Table — OrderService.placeOrder()

| Collaborator           | Real or Doubled | Double Kind | Reason                                                                                   | Over-mocking risk if drifts                                                  |
|------------------------|-----------------|-------------|------------------------------------------------------------------------------------------|------------------------------------------------------------------------------|
| Orders database        | Real            | —           | Schema constraints, query semantics, and migration behavior are where bugs hide          | —                                                                            |
| Inventory service      | Real            | —           | Owned internally, fast, deterministic; stock-level constraint bugs hide at this boundary | —                                                                            |
| Payment gateway        | Doubled         | Stub        | Third-party; rate-limited, costly, non-deterministic; contract test covers schema drift  | A changed response schema would not be caught; payment parsing bugs go green |
| Email service          | Doubled         | Fake        | Owned SMTP wrapper; full send behavior needed without real delivery                      | If fake's MIME encoding diverges from real wrapper, malformed emails go green|
| Analytics event queue  | Doubled         | Spy         | Record which events were emitted; verify payload shape after the fact                    | If event schema assumption is wrong, consumer deserialization bugs go green  |
| Feature flag service   | Doubled         | Stub        | Read-only, deterministic to control; flags do not themselves have integration bugs here  | A flag evaluation logic change would not be caught                           |
```

Fill this table before you write a single line of test setup. It is a two-minute exercise that will save you from weeks of false confidence.

---

## Pitfalls

**Pitfall 1: "Mock" as a catch-all — vocabulary collapse**
The tell: your team uses "mock" to mean any test double, and your test reviews discuss "mocking the database" without specifying what kind of double or what job it is doing.
Fix: Introduce the four-kind vocabulary at your next retro or PR review. When someone says "mock," ask: "Stub, mock, fake, or spy?" Do it consistently for two weeks. It will feel pedantic and then it will feel obvious.

**Pitfall 2: Mocking what you own because it is easier**
The tell: your own database is stubbed with a hand-rolled in-memory map, your own cache is stubbed to always return nil, and your own message broker is stubbed to swallow messages silently — even though spinning the real things up would take under a second.
Fix: Audit your test setup. For every collaborator you own and operate, ask: "Is running this real actually hard, or do I just have the habit of stubbing it?" Often the answer is that someone made the stub early and nobody revisited it.

**Pitfall 3: Over-mocking the test into uselessness**
The tell: your integration test has more setup lines configuring stubs than it has lines exercising the code under test. When the test fails, nobody knows whether the application broke or the stub setup broke.
Fix: Fill the collaborator table. If more than half your collaborators are doubled, ask whether this is really a unit test wearing integration test clothing — and whether it should be explicitly a unit test, or whether some doubles should run real.

**Pitfall 4: Mock expectations encoding the implementation, not the behavior**
The tell: you refactor a function to produce the same observable output more efficiently, and three mock-based tests fail because the internal calling pattern changed — even though no behavior changed.
Fix: Ask before writing each mock expectation: "Am I asserting on the observable result (right) or on the internal communication pathway (maybe wrong)?" Reserve mocks for collaborators where the calling convention is itself the specified behavior — like verifying an audit log was written, or exactly one charge was attempted.

**Pitfall 5: Double drift caught only in production**
The tell: a test stub or fake was written correctly two versions ago, the real dependency updated its schema or behavior, nobody updated the double, and the first signal of the mismatch was a production incident.
Fix: Establish an update discipline. When a dependency's version bumps, its doubles are reviewed as part of the same change. If you cannot afford that review cadence, complement the double with a contract test or a periodic live-verification run that would catch divergence before deploy.

**Pitfall 6: Drawing the test double line inconsistently across the suite**
The tell: different tests for the same component draw the line in different places — one test runs the database real, another stubs it — with no documented reason. The suite gives inconsistent coverage and engineers cannot reason about what is and is not verified.
Fix: Make the collaborator table a team-level artifact, not per-test. For a given component, document the canonical line, share it, and make deviations explicit and justified. Consistency lets you reason about gaps across the whole suite.

---

## Terms used

- **Test double**: A general term for any stand-in that replaces a real collaborator in a test, spanning stubs, mocks, fakes, and spies.

- **Stub**: A test double that returns canned, predetermined answers so the code under test has something to work with, without asserting on how it was called.

- **Mock**: A test double pre-programmed with expectations that asserts on the interaction — that a method was called, with given arguments, a given number of times.

- **Fake**: A real, working, lightweight implementation suitable for tests but not production, such as an in-memory database or local file store.

- **Spy**: A test double that records how it was called so the test can inspect those calls afterward.

- **Over-mocking**: The failure mode where so much of a test is faked that it verifies the code talking to a fiction, passing green while the real integration is broken.

- **Double drift**: The divergence over time between a test double's behavior and the real collaborator it stands for, causing tests to verify a stale assumption rather than the actual integration.

- **Integration test**: A test that exercises two or more real components against each other, crossing at least one real boundary such as a database, HTTP call, file system, or message queue.

- **Unit test**: A test that isolates one small piece of logic with all collaborators replaced by doubles, running in milliseconds and pinpointing failures, but proving nothing about whether components fit together.

- **Test boundary spectrum**: The continuum along which a test is placed by how much real machinery it exercises, from a single isolated function to the whole assembled system.

- **Migration behavior**: How schema-change scripts actually run against the real database engine — a class of behavior in-memory substitutes silently fail to reproduce.

---

## Going deeper

**Read:** The taxonomy of test doubles is worked out precisely in Gerard Meszaros's writing on the subject — even if you encounter it secondhand in testing framework documentation, the concepts are stable and worth reading in their original framing. Look specifically for the distinction between "indirect inputs" (what stubs control) and "indirect outputs" (what mocks and spies verify).

**Practice:** Take one existing integration test in your codebase and fill in the collaborator table for it retroactively. Do not change the test — just audit it. You will almost certainly find at least one place where the double kind is wrong (a mock where a stub would do, or a stub where the double drift risk is high enough to warrant a fake) or one place where a real collaborator is doubled for no recorded reason. That audit is the real exercise.

**Practice:** Find one integration test that you suspect is over-mocked — one that passes consistently but that you do not trust. Fill the collaborator table for it. In the "over-mocking risk" column, write out what real bug each doubled collaborator would let through. Then look at the test's history: has it ever caught a real bug? If not, is that because the code is good or because the test is a fiction?

**Bridge to Rung 4:** This lesson has established that running your own database real is often the right call. But now comes the mechanical question: how? In a typical development machine or CI environment, you do not want to depend on a shared, fragile, manually-maintained database instance. You want something disposable, deterministic, and automatically scoped to the test run. Rung 4 introduces the Testcontainers approach — spinning a real backing service as a container that lives only for the duration of your test session, reachable on a dynamically assigned port, and torn down cleanly afterward. The flight simulator analogy applies one more time: this lesson told you when to fly the real plane; Rung 4 tells you how to get the real plane on the tarmac without it becoming a shared, permanently-running, everyone-is-afraid-to-touch-it fixture.
