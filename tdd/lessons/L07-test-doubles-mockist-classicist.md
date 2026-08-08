# Lesson 7 — Test Doubles and the Mockist/Classicist Split

> **Every stand-in has a job title**: the word "mock" names one specific role in a cast of five, and confusing the cast makes your tests lie about what they actually verify.

**Tier:** Advanced  ·  **Lesson handle:** The same small collaboration tested twice — once classicist (real collaborator, assert on resulting state) and once mockist (mock the collaborator, assert on interactions) — with a written account of what each version catches and what each misses.

---

## Intuition

Picture a film shoot. The director needs a crowd scene but the budget is gone. The production team fills the background with cardboard cutouts of people. Nobody expects those cutouts to say lines or move — they just need to occupy space so the frame doesn't look empty. That is a **dummy**.

The lead actor has a scene where they receive a phone call with bad news. The actor doesn't need a real telephone exchange routed to a real person on the other end. They need someone in their earpiece who reads a fixed script: "Your partner left. The deal fell through. Come home." The voice reads exactly those lines no matter how the actor responds, because the scene is about the actor's face, not about what's happening on the other end of the line. That is a **stub**.

There's also a complicated action sequence involving a helicopter landing on a rooftop. The real helicopter costs a thousand dollars a minute. For rehearsal, the stunt coordinator rolls a golf cart in and says "pretend this is the helicopter." The golf cart actually moves, it actually parks, the actors actually time their dives around it — it just doesn't fly or cost anything. A working substitute that behaves like the real thing in all the ways that matter for this purpose, but with the expensive bits removed. That is a **fake**.

A continuity supervisor sits off to the side of every take with a notepad, logging exactly what the lead actor did with their left hand at second fourteen. Nobody asked the supervisor to change the scene. They're just recording. When the director asks "did she touch her collar before or after the cut to the window?" the supervisor reads from the notes. That is a **spy**.

Finally, imagine the director is training a new actor and is obsessive about hitting specific marks at specific moments. Before the take, the director says: "At second eight you will turn left, at second twelve you will raise your hand, and at second twenty you will say the line. If any of those don't happen on cue, we stop and start over." The scene is pre-programmed with expected behaviors, and if the actor deviates, the director fails the take on the spot. That is a **mock**.

Five roles. Five different jobs. The industry calls all of them "stand-ins," but confusing a continuity supervisor (spy) with a director who fails scenes on missed cues (mock) would lead to very different results on set. The same is true in tests.

---

## What's actually happening

### The family of test doubles

A **test double** is any object that stands in for a real dependency during a test. The term comes from the film industry's "stunt double" — an umbrella word for any replacement, not a specific kind. Gerard Meszaros codified the five roles in *xUnit Test Patterns*, and the precision of his vocabulary is the entire point.

**Dummy**

A dummy is passed to fill a parameter slot but never actually used by the code under test. Its only job is satisfying a type signature. If your method accepts a logger but only uses it in an error path you're not testing, pass a null or an empty stub — it doesn't matter, because nothing calls it. When you reach for a dummy, you're saying: "this collaborator doesn't participate in the behavior I'm verifying right now."

The danger of dummies is accidental use: if the code under test *does* call the dummy unexpectedly, you often get a null pointer or a silent failure rather than a clear signal. A light-touch spy or a simple stub-that-throws-on-any-call can catch that surprise better than a plain null.

**Stub**

A stub returns canned answers to calls. It feeds controlled inputs into the code under test. When you need the repository to return a specific user, or the clock to report a specific time, or the feature-flag service to say "enabled," you configure a stub with those answers. The stub doesn't care how many times it was called or in what order. It has no opinion on the conversation — it just reads its lines on cue.

Stubs answer the question: *given this input from a collaborator, does my code produce the right output?* They're about controlling what flows *into* the unit.

**Fake**

A fake is a working implementation with shortcuts. It behaves correctly enough to let real logic run against it, but it cuts corners that would be unacceptable in production. An in-memory hash map standing in for a database is the canonical example: it really stores and retrieves records; it just doesn't survive a process restart, doesn't support transactions, and doesn't scale. An in-process SMTP server that captures sent emails in a list rather than actually delivering them is another. A fake lets you run code that genuinely uses the collaborator's interface without the cost or side effects of the real thing.

Fakes are the most trustworthy doubles for the code under test, because the code is exercising a real contract, not a pretend one. The risk is maintenance: a fake has to be kept consistent with the real thing's behavior, or your tests give false confidence. This is why **contract tests** matter — a suite of tests that both the real implementation and the fake must pass, ensuring they stay aligned.

**Spy**

A spy wraps a real (or fake) collaborator and records what happens to it: which methods were called, how many times, with what arguments. You run the code, then inspect the spy's records afterward. A spy is the double-checking friend who watches the interaction silently and gives you a report when you ask.

The key distinction between a spy and a mock: a spy records first, you assert later; a mock pre-declares expectations, it fails immediately if they're not met. Both verify interaction. The spy is more like a black box recorder; the mock is a strict director with a shot list.

**Mock**

A mock is pre-programmed before the code runs. You configure it with exact expectations: "I expect method `sendEmail` to be called exactly once, with subject 'Order Confirmation'." When the code under test finishes, the mock verifies that all declared expectations were met. If any were missed, or if unexpected calls happened, the test fails — not because of a return value, but because the protocol was violated.

Mocks assert on **interactions** — the *how* of calling collaborators — rather than on results. This makes them the right tool when the interaction *is* the observable behavior (an email actually being sent, an audit log entry being written, a payment being charged). It makes them the wrong tool when the interaction is merely an internal implementation step that could change without altering the visible outcome.

```mermaid
sequenceDiagram
    participant Test
    participant Mock
    participant Unit

    Test->>Mock: pre-declare expected call to sendEmail
    Test->>Unit: process(order)
    Unit->>Mock: sendEmail with confirmation subject
    Test->>Mock: verify expectations were met
    Mock-->>Test: pass or fail
```
*A mockist test pre-programs the expectation before the unit runs, then checks it was honored.*

### State verification vs interaction verification

These are two fundamentally different ways of deciding whether a test passes.

**State verification**: run the code, then inspect the resulting state of the world. Did the order end up in the list? Does the account balance reflect the withdrawal? Is the parsed result the right shape? State verification asks *what happened as a result*, and it doesn't care which internal steps were taken to get there. If the implementation changes but the result is the same, the test stays green.

**Interaction verification**: instead of checking results, check that specific calls were made. Did the email service receive `send()` with the right arguments? Did the repository's `save()` method get called with the right entity? Interaction verification asks *did this code speak to its collaborators in the right way*. If the implementation changes — even if the outcome is identical — a test using interaction verification can fail because the call pattern changed.

Interaction verification is the right choice when the interaction genuinely *is* the contract: there's no state to inspect because the outcome lives outside the system (an email leaving the network boundary, a charge hitting a payment processor, a message being published to a broker). In those cases, calling `sendEmail` is the behavior. Asserting it was called is honest.

Interaction verification is the wrong choice when the interaction is incidental: when you've mocked a collaborator call that's really just an internal step, and whether that step happens via method A or method B or an inline computation doesn't matter to anything external. Asserting on incidental calls couples the test to the implementation's current shape. The test will break during refactors that don't change behavior — which is the opposite of what rung 4 taught us to protect.

### The classicist (Detroit / Chicago) school

The classicist school — also called the Detroit school or the Chicago school, names that trace back to the geography of where it was practiced and discussed — grounds TDD in a simple principle: prefer real collaborators wherever practical. A "unit" is a behavior, not necessarily a single class or a single function. You test a cluster of objects working together if that's how the behavior naturally arises, and you assert on the resulting state.

In the classicist approach, you reach for a test double only when the real collaborator is genuinely unsuitable for a test: it talks to a network, it costs money, it takes seconds to initialize, it has nondeterministic behavior, or it causes real-world side effects. Everything else runs as real code.

The strengths are substantial. Classicist tests are **refactor-tolerant**: because they verify state rather than implementation steps, you can reorganize the internals of the collaborating objects freely without rewriting the tests. They **catch integration bugs between real objects** — when two real classes interact, if their contracts are subtly misaligned, a classicist test will expose it. They **verify the real system**: if the real `DiscountCalculator` and the real `OrderRepository` have always been tested together, you know they work together.

The costs are real too. Setup can be heavy: constructing a web of real objects takes more code than swapping in a stub. **Failure localization is coarser**: when a classicist test fails, the failure could be in any of several collaborators, and diagnosing which one takes more investigation. The suite can be **slower** if real implementations have nontrivial cost to construct. And truly external dependencies — network, filesystem, time, randomness — still need to be controlled somehow, which means you're doing dependency injection regardless.

### The mockist (London) school

The mockist school — called the London school because it grew in part from the community around the London XP group — takes the opposite stance: isolate the unit under test completely, replacing every collaborator with a mock that you control. Assert on the interactions: did the unit call its collaborators in the right way?

In the mockist approach, test isolation is total. Each class is tested with all of its neighbors replaced by mocks. This means you can write the test for a class before its collaborators exist — the mocks define the interfaces you expect those collaborators to expose, which makes TDD drive **outside-in design**. You start at the top (the acceptance test or the entry point), mock out the next layer, get that layer's unit tests green, then build the mocked layer — whose collaborators you mock in turn. The mocks serve as a scaffolding that describes what the next thing to build must look like.

The strengths here are equally real. **Failure localization is sharp**: when a mockist test fails, the cause is definitionally in the unit under test, because all collaborators are controlled. Tests are **fast** because nothing real ever initializes. The **outside-in workflow** is a genuine design tool: you're forced to name the interface of the next collaborator before you write it, which catches design problems early. Tests that isolate a class completely can be written even when the class's dependencies don't exist yet.

The costs are equally real. **Over-specification is the endemic failure mode**: the test encodes not just what the unit should achieve but exactly how it should speak to every collaborator, which means any refactor that changes the call pattern — even a behavior-preserving one — breaks the test. Mockist tests **couple to implementation** by definition. Worse, they can **stay green while the integrated system is broken**: if two classes have a contract mismatch that would be caught by running them together, mocking both sides independently never sees that mismatch. Both tests are green. The production code is wrong.

### The symmetric tradeoff

It is tempting to crown one school. Both schools have passionate advocates, and both have produced excellent software. The honest view is that the tradeoff is symmetric: each side buys something real and pays a real price.

The axes worth naming explicitly:

**Refactor tolerance**: classicist tests are more tolerant of internal restructuring because they assert on outcomes. Mockist tests are more brittle because they encode call patterns.

**Failure localization**: mockist tests fail sharp — one class, one clear cause. Classicist tests fail broad — somewhere in this cluster of collaborating objects.

**Integration coverage**: classicist tests exercise real interactions between real objects and catch contract mismatches. Mockist tests trust each class in isolation; mismatches between real classes go undetected until an integration test runs.

**Design discovery**: the mockist outside-in loop forces interface design before implementation — a genuine creative constraint that improves designs. Classicist TDD still improves design (running the real objects drives toward simple, composable APIs) but doesn't impose the same top-down discipline.

**Coupling**: mocks encode the current call protocol. If you're not careful, the test suite becomes a detailed log of how the code currently works, and every implementation improvement requires a test rewrite that teaches you nothing new.

The practical heuristic many experienced practitioners land on: use classicist style as the default, reach for mockist isolation when a collaborator is genuinely difficult (external boundary, expensive setup, nondeterministic), and use interaction verification only when the interaction is the contract — not as a shortcut for avoiding real setup.

### Mocking what you don't own

There is a particular hazard worth naming separately: mocking (or stubbing) third-party types you don't control. When you stub an external library's API, you are encoding your current *belief* about how that library behaves. The stub passes the test. The real library behaves differently in some edge case you didn't anticipate, and that discrepancy lives silently in your stub, invisible to the suite, until something breaks in production.

The problem compounds because third-party APIs change across versions. Your stub stays pinned to your belief from six months ago. The library at the version you actually ship has a different error model, a different timeout behavior, a subtly different return type. The stub says: everything is fine. The production runtime says: exception.

The practical response: don't stub third-party types directly. Instead, wrap the third-party dependency in an adapter you own — a thin layer that translates the external API into your domain's terms. Now when you stub, you're stubbing your own interface, which you control and which you understand. For the adapter itself, write a contract test that runs against the real library to verify your adapter actually handles the real behavior correctly. The contract test can be slow; that's fine — it lives in the integration layer. The unit tests stub your adapter, not the library.

This principle is sometimes stated as "only mock types you own." It is a strong rule with a clear rationale.

---

## The workflow (copy this)

Follow these steps whenever you face a collaboration and need to decide how to test it.

**Step 1: Identify the dependency and name its role.**
What is this collaborator for? Does it provide *inputs* to the unit (data, configuration, decisions)? Does it receive *outputs* from the unit and perform an observable external effect? Or is it purely an implementation detail — used internally but invisible from the outside?

**Step 2: Ask whether the interaction is the behavior.**
If the collaborator receiving a call *is itself* the observable contract — the email leaving the system, the charge being submitted, the event being published — then asserting the interaction is honest and correct. If the call is just an internal step toward a result you *can* inspect directly, prefer state verification.

**Step 3: Pick the double by intent.**
- Providing controlled input to the unit → **stub** (canned return values) or **fake** (working simplified implementation).
- Outgoing effect that is the contract → **mock** (pre-programmed expected calls) or **spy** (record and assert afterward).
- Filling a parameter you won't use → **dummy**.
- Needed by real integration tests or when a fake must track fidelity → prefer a **fake with contract tests**.

**Step 4: Write the classicist version.**
Use the real collaborator if it's feasible. Construct it, run the behavior through both objects, and assert on the resulting state. Note what you had to set up, how long it took, and whether the test is clear.

**Step 5: Write the mockist version.**
Replace the collaborator with a mock or spy. Pre-declare the expected call (or record and assert). Run the unit in isolation. Note how the setup changed.

**Step 6: Compare what each catches and what each misses.**
Write it down explicitly. The classicist version: what integration bugs would it catch that the mockist version won't? What refactors would leave it green? The mockist version: what design pressure does it exert? What refactors would break it even if behavior is preserved? This written comparison is your artifact. It is more valuable than either test in isolation because it makes the tradeoff visible.

---

## Produce the artifact

Write both versions of the same collaboration test, then fill in the comparison table. Here is the template:

```
## Collaboration Under Test
Unit:        <the class or function being tested>
Collaborator: <the dependency>
Behavior:    <what the unit is supposed to do>
Interaction: <is the call to the collaborator the observable contract, or incidental?>

---

## Classicist Version (real collaborator, state verification)

Setup:
  <construct the real collaborator with whatever state it needs>
  <construct the unit with the real collaborator>

Exercise:
  <call the method under test>

Assert:
  <inspect resulting state — what changed, what was returned, what is stored>

---

## Mockist Version (mock/spy collaborator, interaction verification)

Setup:
  <create a mock/spy of the collaborator interface>
  <pre-declare expected calls if using a mock>
  <construct the unit with the mock>

Exercise:
  <call the method under test>

Assert:
  <verify the interaction — which method was called, how many times, with what args>
  <if spy: inspect recorded calls and assert>

---

## Comparison

| Axis                    | Classicist version                         | Mockist version                                   |
|-------------------------|--------------------------------------------|---------------------------------------------------|
| What it catches         | Contract mismatches between real objects;  | Protocol violations — wrong method, wrong args,   |
|                         | state bugs in the real collaborator        | wrong call count                                  |
| What it misses          | Isolated bugs in the unit when the         | Integration bugs between the real objects;        |
|                         | collaborator masks them                    | behavior-preserving refactors break the test      |
| Refactor tolerance      | High — internals can change freely if      | Low — any change to call pattern breaks it        |
|                         | observable state is preserved              | even if outcome is identical                      |
| Failure localization    | Broad — could be unit or collaborator      | Sharp — failure is definitionally in the unit     |
| Design pressure         | Mild — discovers interface needs via use   | Strong — forces interface declaration up front    |
| Appropriate when        | Collaborator is cheap to construct;        | Collaborator is expensive/external; interaction   |
|                         | integration coverage is the goal           | is the observable contract; outside-in design     |

Notes on this specific collaboration:
<write 2-4 sentences about which version you'd choose in practice and why, given
whether the interaction is the contract and how expensive the real collaborator is>
```

---

## Pitfalls

**Pitfall 1: Calling every double a "mock"**
The tell: your code comments and PR descriptions say "I mocked the repository" when you actually gave it canned return values. Nobody challenges the vocabulary because everyone does it. The fix: use the precise term. If it returns canned answers, say "stub." If it records calls for later inspection, say "spy." If it has pre-declared expectations, say "mock." If it's a working simplified implementation, say "fake." Precision here is not pedantry — it directly affects how you reason about what the test is actually verifying.

**Pitfall 2: Mocking by reflex**
The tell: whenever you write a test, you immediately reach for the mocking library regardless of whether the collaborator is expensive or whether you need isolation. Every test in the suite mocks every dependency, including value objects, pure functions, and cheap in-memory data structures. The fix: ask first whether the real collaborator is actually problematic. If it's not, use it. Reserve doubles for genuine costs.

**Pitfall 3: Asserting on incidental calls**
The tell: your mock asserts that `calculateTax()` was called once inside `processOrder()`, but `calculateTax()` is just an internal computation step, not an external contract. When you inline the tax logic for performance, the test breaks even though the order total is still correct. The fix: assert on the *result* of the order being processed — the state — unless the call itself is genuinely the contract. If you're tempted to assert on an internal call, ask: would a caller of this unit care if this call happened via a different code path? If no, assert on state.

**Pitfall 4: Mocking value objects**
The tell: you've created a mock for `Money`, `Address`, or `Email` — simple, immutable, behavior-rich objects whose entire purpose is to carry and validate data. The mock strips out their logic and returns whatever you configure, which means your tests are now testing the mock rather than the object. The fix: never mock value objects. Construct them with real values. Their behavior is part of what you should be testing.

**Pitfall 5: Mocking types you don't own**
The tell: your test stubs `StripeClient.charge()` directly, encoding your current belief about what parameters Stripe expects and what it returns. Six months later, after a library upgrade, Stripe's error type changed and your stub faithfully returns the old error structure while the real client throws a different one. Production breaks; the suite stays green. The fix: wrap the third-party type in an adapter you own, stub your adapter in tests, and write a contract test that runs against the real client to validate the adapter's assumptions.

**Pitfall 6: Mock-heavy tests that pass while production burns**
The tell: the unit test suite is entirely green, and then an integration test or a staging environment reveals that two classes have completely misaligned contracts — one calls `save(entity)`, the other expects `persist(id, data)`. Every mockist unit test passed because both sides were mocked against their own assumptions. The fix: classicist tests or integration tests at the boundaries between real collaborators. Mockist tests are a poor substitute for actually running the things together. Keep a layer of tests that uses real implementations end-to-end, even if it's smaller.

**Pitfall 7: Over-isolating so nothing real ever runs together**
The tell: the codebase has hundreds of unit tests with full mock coverage and no integration tests at all. The suite is fast and always green. The code is full of bugs at the seams between components. The fix: the mockist school does not argue against integration tests — it argues for unit isolation in the unit test layer. You need both. Over-isolation is a misreading of the mockist philosophy, not an implication of it.

---

## Terms used

- **Test double**: any object that stands in for a real dependency during a test; the umbrella term for all five roles below.
- **Dummy**: a test double passed to fill a parameter slot but never actually used by the code under test.
- **Stub**: a test double that returns canned answers to calls, feeding controlled inputs into the code under test without asserting on how it was called.
- **Fake**: a test double that is a working but simplified implementation of the real collaborator — it really behaves, but cuts corners unacceptable in production (e.g., an in-memory store).
- **Spy**: a test double that records calls made to it for later inspection; the code runs, then you assert on what was recorded.
- **Mock**: a test double pre-programmed with expected calls before the code runs; fails the test immediately if the expected interactions don't happen as declared.
- **State verification**: asserting on the resulting state of the world after code runs — the output, the stored value, the returned object — without regard for internal steps.
- **Interaction verification**: asserting that specific methods were called on collaborators, with specific arguments, in a specific order or count.
- **Classicist (Detroit/Chicago) school**: the TDD approach that prefers real collaborators wherever practical, defines a "unit" as a behavior rather than a class, and asserts on state.
- **Mockist (London) school**: the TDD approach that isolates every unit by replacing all collaborators with mocks, asserts on interactions, and drives outside-in design by forcing interface definition before implementation.
- **Outside-in development**: a design approach that starts from the desired external behavior and works inward, with mocks defining the next interface to implement at each layer.
- **Contract test**: a test (or suite) that both the real implementation and a substitute (fake, stub) must pass, ensuring they stay behaviorally consistent.
- **Mocking what you don't own**: the practice of stubbing or mocking types from third-party libraries you don't control, which encodes beliefs about external behavior that can drift silently.
- **Failure localization**: the ability to identify quickly which specific component caused a test failure; mockist tests localize sharply, classicist tests localize more broadly.
- **Over-specified test**: a test that asserts on implementation details rather than behaviors, breaking on refactors that preserve all observable outcomes.
- **Brittle test**: a test that fails for reasons unrelated to the behavior it was written to protect — typically caused by interaction verification on incidental calls or by mocking what you don't own.
- **Collaborator**: an object that the unit under test depends on to fulfill its behavior.
- **Seam**: a place in the code where behavior can be replaced without editing the calling code — the prerequisite for substituting a test double.
- **Coupling**: the degree to which a test (or code) is dependent on specific internal details; high coupling causes brittleness.
- **In-memory fake**: the canonical example of a fake — a hash map or list that stores data in memory, implementing a repository or store interface without touching a real database.

---

## Going deeper

**Read:**
Martin Fowler's essay "Mocks Aren't Stubs" is the reference document for the family of doubles and the classicist/mockist distinction. Read it qualitatively — pay attention to how he frames the two schools' concerns, not as opposites where one is wrong, but as genuinely different emphases that lead to genuinely different tests. Notice that his sympathies are classicist, and notice why.

Steve Freeman and Nat Pryce's book *Growing Object-Oriented Software, Guided by Tests* is the definitive articulation of the mockist outside-in approach. Even if you end up preferring classicist defaults, reading how the London school thinks about design discovery is worth the investment. The book's central insight — that mocks serve as a design tool, not just a testing tool — is the part most practitioners miss.

**Practice:**
Take any collaboration in a project you know: a service that calls a repository, a handler that calls an email sender, a calculator that calls a pricing rule. Write both versions of a test — classicist with the real object and state verification, mockist with a mock and interaction verification. Fill in the comparison table from the artifact template. Do this three times with three different collaborations. By the third, the choice of which to use will feel natural rather than arbitrary.

**Bridge to Rung 8:**
Rung 7 gave you a full toolkit and a vocabulary for the tradeoffs between ways of testing a collaboration. Rung 8 asks the harder question: given that toolkit, when should you not use TDD at all? Not every problem benefits from the red-green-refactor loop. Exploratory spikes, UI layout, machine learning experiments, and deeply integrated legacy paths all resist the loop in different ways. The practitioner who understands the doubles taxonomy precisely — who knows exactly what each tool buys and what it costs — is also the practitioner best equipped to recognize when the tool doesn't fit. Rung 8 is about building an honest map of fit.
