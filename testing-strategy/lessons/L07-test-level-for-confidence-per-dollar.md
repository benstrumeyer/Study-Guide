# Rung 7 — Choosing the Test Level for Confidence per Dollar

> **The level question is an optimization problem**: every test you write is a purchase — you are buying confidence with a budget of time, compute, and maintenance attention, and the smartest engineers put each test at the level that returns the most confidence per dollar spent.

**Tier:** Advanced  ·  **Lesson handle:** For one module, a one-paragraph pyramid-vs-trophy justification tied to what kind of code it is; plus one mock-heavy test either relocated to a real/faked dependency or justified with a named drift risk accepted.

---

## Intuition

Imagine you are buying insurance for your home. A financially rational person does not buy the same coverage uniformly across every risk. They buy a lot of coverage against fire because the loss is enormous and relatively unpredictable. They buy modest coverage against a cracked window because the loss is small and the repair is cheap. They might self-insure against a broken lightbulb entirely — the premium would cost more than the bulb. Nobody calls this recklessness. It is sensible risk management under a budget constraint.

Testing is the same purchase. The premium you pay per test is: the time to write it, the time it takes to run (multiplied by every future run), the flakiness tax it might charge you, and the maintenance burden it adds to every refactor. The payout is confidence — specifically, the confidence that a certain class of failure will be caught before it reaches a user. Different test levels have very different premium-to-payout ratios depending on what you are testing.

A unit test runs in milliseconds, is perfectly deterministic, and tells you with laser precision which function broke. But it can only verify one isolated piece of logic. It tells you nothing about whether the pieces wire together correctly. Its payout on integration risk is nearly zero.

An end-to-end test exercises the whole system from a user's perspective. Its payout on integration risk is extremely high. But it runs slowly, is susceptible to flakiness from network timeouts and UI rendering quirks, and when it fails it points at a twenty-layer stack trace. You can afford only a handful of them before your CI pipeline becomes a multi-hour ordeal nobody waits for.

Between these extremes sits an enormous middle ground. The advanced skill is not memorizing a rule about proportions. It is learning to ask, for each specific test you are about to write: at which level does this test buy the most confidence per dollar? That question reframes level-choosing as an explicit optimization rather than a tribal allegiance.

---

## What's Actually Happening

### The two dogmas and why both fail

Two camps have calcified in the industry, and both are wrong in ways that mirror each other.

**The everything-is-a-unit-test dogma** says: keep tests small, fast, and isolated. Unit-test every function. Use mocks to eliminate all external dependencies. The benefits are real — speed, determinism, precise failure localization. The failure mode is equally real: you can build a test suite where every unit passes in complete isolation while the assembly quietly breaks at every seam you faked away with a mock. You verified that your function correctly calls `checkout(cart)`. You never verified that `checkout` still accepts a cart in that shape, or that the database schema it writes to still matches the query. The mock you wrote six months ago was a snapshot of what the collaborator did then. The collaborator moved. The mock did not. Tests are green. Production burns.

**The only-e2e-is-real dogma** says: mocks lie, so only tests that touch the whole system count. The benefits are also real — you catch integration failures that the unit suite misses entirely, and you test what users actually experience. The failure mode: you can only afford a small number of e2e tests before your pipeline is too slow to run on every commit, too flaky to trust on its own, and too expensive to maintain. Engineers learn to ignore a red CI because "it's probably the flaky e2e." The suite loses its authority. You now have the illusion of coverage without the reality.

Both dogmas fail because they treat one trade-off dimension (isolation vs. realism) as the only axis that matters, and they universalize a preference that is actually context-dependent.

### The testing trophy — a counter-argument worth understanding

In the mid-2010s, as frontend JavaScript frameworks made unit-testing application code dramatically easier, a different shape emerged as a counter-argument to the unit-heavy pyramid. The **testing trophy** says: for application code — code whose job is to wire things together — the highest-value test band is often integration, not unit.

The reasoning goes like this. Application code is mostly coordination. A web service handler validates input, calls a repository, transforms the result, and returns a response. There is rarely deep algorithmic logic in the handler itself. Most of the bugs are not "the transformation function computed the wrong value" — most of the bugs are "the handler called the repository with the wrong arguments," "the repository query doesn't handle null the way the handler expects," "the middleware that was supposed to attach the user ID isn't running," or "the route is registered at /users/:id but the client calls /user/:id." These are integration bugs. They live in the wiring. A unit test that mocks the repository cannot catch them.

An integration test that starts a real (or high-fidelity in-memory) database, runs the real router, and makes a real HTTP call to the handler will catch all of those bugs in a single test. It runs slower than a unit test — perhaps hundreds of milliseconds rather than single-digit milliseconds — but it runs faster than a browser-driven e2e test by one or two orders of magnitude. It is also dramatically less flaky than e2e because it does not involve a browser, a real network, external services, or a deployed frontend.

The trophy's fattest band is integration because, for application code, integration tests buy the most confidence per dollar in this analysis.

### Trophy does not abolish the pyramid

This is a subtle point that advocates of both shapes sometimes miss. The trophy does not say unit tests are useless. It says the proportion should reflect what your code actually is.

If you have a function that implements a non-trivial algorithm — a pricing engine, a date-range overlap calculator, a parser, a state machine — that function has complex internal logic that an integration test would exercise only partially and diagnose poorly when it breaks. A suite of unit tests around that function buys enormous confidence at low cost. The pyramid's fat unit layer is exactly right for that code.

If you have a service handler that does almost nothing except orchestrate calls between a router, a validator, a service layer, and a database, the pyramid's fat unit layer applied to that code is almost all mock-writing and very little real verification. The trophy's fat integration layer is right for that code.

The advanced move is not choosing between the shapes as ideologies. It is fitting the shape to the nature of the code.

### Logic-dense code leans pyramid; glue-heavy code leans trophy

A practical heuristic for the decision:

**Logic-dense code** is code whose behavior is entirely determined by its inputs and its own computation. Mathematical functions, parsers, state machines, data transformers, validation rules, sorting and filtering logic. This code has many interesting internal paths. It does not depend on external collaborators to produce its interesting behavior. Unit tests shine here: they are cheap, fast, and give you fine-grained coverage over the branches. Integration tests over this code are redundant — they do not catch anything that a unit test missed.

**Glue-heavy code** is code whose behavior is determined by how it orchestrates external collaborators. HTTP handlers, repository implementations, event consumers, message dispatchers, middleware chains, dependency injection wiring. This code has very little internal logic. Its bugs are almost entirely about incorrect wiring. Unit tests over this code degenerate into "did I call the mock with the right arguments" — which only verifies your understanding of what the call should look like, not whether it actually works. Integration tests catch the real bugs at reasonable cost.

Most real codebases contain both kinds. A service might have a rich domain model (logic-dense, leans pyramid) and a thin application layer above it (glue-heavy, leans trophy). Fitting the shape to each module, rather than applying one shape to the whole codebase, is the advanced skill.

### The lever you are always pulling: test doubles

Every time you choose to run a test at a lower level than the full system, you are introducing test doubles to replace collaborators you are not including. Understanding the taxonomy of doubles is essential because each type makes a different kind of bet about a collaborator.

**Fakes** are working implementations, just lightweight. An in-memory database that implements the same interface as your real database. A filesystem stub that stores files in a map. A fake email client that collects sent messages in a list. Fakes are the highest-fidelity doubles because they exercise real behavior. They can drift if the interface changes, but they tend to fail loudly because the fake itself will break when the interface breaks.

**Stubs** return canned responses. When you call `paymentGateway.charge(amount)`, a stub returns `{ success: true, transactionId: 'fake-123' }`. A stub makes no claims about behavior — it simply provides a predetermined response so the system under test can proceed. Stubs drift silently: if the gateway starts returning `{ ok: true, id: 'fake-123' }` instead, your stub still returns the old shape, your tests still pass, and you discover the divergence in production.

**Mocks** are stubs that also assert how they were called. A mock says: "I expect `paymentGateway.charge` to be called exactly once, with argument `{ amount: 4999, currency: 'USD' }`, and if it is not called that way, fail the test." Mocks do interaction verification rather than state verification. They are the most common source of test theater: mocking the very thing you claim to be testing, so you are actually only verifying that your code calls the mock in the way you programmed the mock to expect.

**Spies** are recorders. They let the real implementation run (or a fake run) and record what was called, then you inspect the recording after the fact. Less prescriptive than mocks.

**Dummies** are placeholder arguments that satisfy a type signature but are never actually used in the execution path being tested.

```mermaid
classDiagram
    class TestDouble {
        <<interface>>
    }
    class Fake {
        +workingLightweightImplementation()
    }
    class Stub {
        +returnsCannedResponse()
    }
    class Mock {
        +returnsCannedResponse()
        +assertsHowItWasCalled()
    }
    class Spy {
        +recordsCallsForLaterInspection()
    }
    class Dummy {
        +satisfiesTypeSignatureOnly()
    }
    TestDouble <|-- Fake
    TestDouble <|-- Stub
    TestDouble <|-- Spy
    TestDouble <|-- Dummy
    Stub <|-- Mock
```

*A mock is a stub that also verifies interaction — every other double is a different bet about the collaborator, at a different fidelity.*

### Every double is a guess about a collaborator that can drift

This is the sharpest insight of this lesson, so it deserves a slow, concrete treatment.

When you write a mock, you are making a claim: "my collaborator behaves like this." You express that claim in code — a return value, an expected argument shape, a sequence of calls. That claim was true the day you wrote it, and it will continue to appear true to your test suite regardless of what happens to the actual collaborator afterward. Your tests cannot detect the drift. The mock is a snapshot of an assumption frozen at a point in time.

Consider this sequence of events:

1. Your service calls an internal notifications API. The API accepts `{ userId: string, message: string }` and returns `{ sent: true }`.
2. You mock the notifications API in your service tests. The mock returns `{ sent: true }`.
3. Three months later, the notifications team changes the response shape to `{ delivered: true }` and the old `sent` field disappears.
4. Your service reads `response.sent` and treats the notification as failed when `sent` is falsy.
5. Your tests still pass. The mock still returns `{ sent: true }`. The mock is lying.
6. You deploy. Notifications silently fail for every user.

The mock was not wrong when you wrote it. It just stopped being a model of reality, and nothing told you.

This is not an argument to never mock. It is an argument to mock asymmetrically: mock at boundaries where the drift risk is low or where you have another mechanism (a contract test) to detect it, and prefer real or high-fidelity fake implementations where the integration itself is the risk you are trying to cover.

### Asymmetric mocking: where to mock, where not to

**Mock these:**

- Third-party services that are unreachable from your CI environment (payment gateways, SMS providers, external partner APIs). You have no choice. Accept the drift risk and mitigate it with a contract test or a periodic integration environment run.
- Infrastructure that would make tests unacceptably slow or operationally complex in CI, where a high-fidelity fake is not available (certain cloud messaging services, hardware interfaces).
- Collaborators at a well-defined, stable, versioned interface boundary that changes rarely and is governed by a contract you can test separately.

**Do not mock these:**

- Your own database. This is the most common mistake in unit-heavy suites. Mocking SQL queries means you are verifying that you call `db.query` with a certain string — not that the string is valid SQL, not that the schema matches, not that the indexes make the query performant, not that the transaction semantics are correct. Use a real database (in CI: a Docker container, an in-memory SQLite equivalent, a test schema on a shared instance) or a high-fidelity fake (an in-memory implementation of your repository interface that is tested separately against a real database). The wiring between your application code and your database is often where bugs live. Do not mock it away.

```javascript
// Mocking your own database — verifies nothing about correctness
test('save persists the user', () => {
  const db = { query: jest.fn().mockResolvedValue({ rows: [] }) };
  const repo = new UserRepository(db);
  repo.save(user);
  expect(db.query).toHaveBeenCalledWith('INSERT INTO users ...', [user.id]);
  // passes even if the SQL is malformed or the users table doesn't exist
});

// A fake — a real, lightweight implementation of the same interface
test('save persists the user', async () => {
  const db = new InMemoryUserStore(); // implements the same query interface
  const repo = new UserRepository(db);
  await repo.save(user);
  expect(await db.findById(user.id)).toEqual(user); // asserts on real state
});
```
- Your own internal module boundaries. If you mock the service layer in the controller test and mock the repository in the service test, you have written three suites that each verify only that you called the mock with the right arguments. You have not verified that the controller, service, and repository work together. Push the test level up until the real wiring is exercised.
- HTTP routing within your own service. The route-handler wiring is glue code. Test it with a real (in-process) HTTP request.

### The sharpest tell of test theater

If you find yourself mocking the very collaborator whose behavior is the reason the test exists — the repository in a test whose purpose is to verify that data is persisted correctly, the validator in a test whose purpose is to verify that invalid input is rejected — you have written a test that verifies your assumption about the mock, not the actual behavior. This is test theater. It costs you all the maintenance burden of a test with none of the confidence payout.

Choosing the test level and choosing how much to fake are the same decision. When you pick "unit test," you are committing to mocking most collaborators. When you pick "integration test," you are committing to using real (or fake-but-faithful) implementations. The level decision and the double decision are not separate choices.

---

## The Workflow (copy this)

Use this workflow whenever you are deciding where to place a test, or auditing an existing mock-heavy test that feels wrong.

**Step 1 — Classify the code.**

Look at the module you want to test. Ask: is this code's interesting behavior determined by its own internal logic, or by how it coordinates with external collaborators?

- Primarily internal logic (algorithm, transformation, validation rule, state machine) → logic-dense → leans pyramid → unit tests are the right shape.
- Primarily coordination (handler, repository, dispatcher, middleware chain, wiring) → glue-heavy → leans trophy → integration tests are the right shape.
- Mixed → split the concerns: extract the logic into a pure function (unit-testable), keep the coordination thin and integration-test it.

**Step 2 — Identify what the test is actually trying to verify.**

Write down in one sentence: "This test exists to verify that ___." Then ask: does the current test level actually verify that, or does it just verify that I called a mock the way I programmed it?

If the answer is "I'm verifying a mock," the test is theater. Move to step 3.

**Step 3 — Decide: relocate or justify.**

For each mock-heavy test, you have three options:

- **Relocate up**: move the test to a higher level where the mocked dependency is real or faked with high fidelity. The test becomes slower but actually verifies the thing it claims to.
- **Replace the mock with a fake**: keep the test at the same level, but replace the stub/mock with a working in-memory implementation of the dependency's interface. Faster than a real dependency, more faithful than a mock.
- **Justify the mock and name the drift risk**: if the dependency is a third-party service that genuinely cannot be exercised in CI, keep the mock but write down explicitly: "This mock assumes the dependency returns shape X. If that shape changes, this test will not detect it. The drift risk is mitigated by: [contract test / integration environment / periodic check / acceptance that drift will be caught in staging]."

If you cannot complete that sentence — if you cannot name what mitigates the drift risk — the mock should be replaced or the test should move.

**Step 4 — Produce the pyramid-vs-trophy justification.**

For the module, write one paragraph that answers: what kind of code is this, which shape does that imply, and why? Tie the answer to the nature of the code, not to convention or team preference.

**Step 5 — Apply and verify.**

Make the relocation or replacement. Run the test. Confirm it still fails for the right reason (red-first on the actual behavior you care about). Confirm it passes after the code is correct.

---

## Produce the Artifact

For each module you are analyzing, produce the following two-part artifact.

```
MODULE: <name>
NATURE: <logic-dense | glue-heavy | mixed>
SHAPE: <pyramid | trophy | mixed>

JUSTIFICATION (1 paragraph):
This module is [describe what it does]. Its behavior is primarily determined by
[its own internal logic / how it coordinates with X, Y, Z]. The interesting bugs
for this module are [type of bugs]. Therefore the highest-confidence-per-dollar
tests are [unit / integration / both], because [specific reason tied to what the
module does].

---

MOCK AUDIT:
Test: <test name or description>
Current doubles: <list each mock/stub and what it replaces>
Assessment: <theater | legitimate | borderline>

If theater or borderline:
  ACTION: <relocate to [level] | replace with fake [name what fake] | justify>
  If justify:
    DRIFT RISK: <what the mock assumes about the collaborator>
    MITIGATION: <contract test / integration env / staging / accepted with known exposure>

If legitimate:
  REASON: <why this boundary is appropriate to mock>
  DRIFT MITIGATION: <same question — what catches it if the collaborator changes>
```

Work through every significant mock in the test. For each one, land on a concrete disposition: relocate, replace with a fake, or justify with a named drift risk. A blank drift mitigation field is not acceptable — it means you have accepted an unknown exposure.

---

## Pitfalls

**Pitfall 1: The mock-everything reflex**

*The tell:* Every test in the suite has five or more mocks. The test file imports a mocking library more than it imports the system under test. Refactors that touch interfaces require updating dozens of mock setups even though no behavior changed.

*Fix:* Ask for each mock: is this dependency I cannot actually include, or is it just inconvenient? Inconvenience is not a good enough reason. Prefer real or faked implementations where the integration is the risk. Reserve mocks for genuine boundaries: third-party services unreachable in CI, hardware, services with unacceptable side effects in test (sending real emails, charging real cards).

**Pitfall 2: Mocking what you don't own without a contract test**

*The tell:* Your mock models a third-party API. The third-party API is versioned. You have no test that runs against the real API to verify your mock is still accurate. Months pass. The API changes. Your mocks are still at the old shape. Your tests are green. Production has a silent bug.

*Fix:* Every time you mock a boundary you do not control, ask: what verifies that this mock is still faithful? The answer must be a real test that runs against the real thing at some cadence — even if only in a nightly job against a sandbox environment. Without that test, your mock is a liability, not an asset.

**Pitfall 3: Worshipping one shape for the whole codebase**

*The tell:* The team has a rule: "all tests must be unit tests" or "we do trophy-style integration for everything." The rule is applied without reference to what the code being tested actually does. Logic-dense algorithms are tested with integration tests that are slow and give poor failure localization. Glue-heavy handlers are tested with unit tests that mock away all their dependencies.

*Fix:* Articulate the shape at the module level, not the codebase level. "This module is logic-dense, so we unit-test it" and "that module is glue-heavy, so we integration-test it" can coexist in the same repo. The goal is not consistency of shape; it is consistency of reasoning.

**Pitfall 4: Mocking your own database**

*The tell:* The repository layer has tests that mock a database connection object. The tests verify that `db.query` was called with a specific SQL string. Queries that are syntactically wrong in the real database pass because the mock does not parse SQL. Schema migrations break the queries but not the tests.

*Fix:* Test your repository against a real (or structurally faithful in-memory) database. The cost of a Docker container running a test database in CI is small compared to the confidence you lose by mocking SQL calls. If your database has an in-memory or embedded mode (SQLite for a SQLite-backed app, H2 for a Java JPA app), use it. If not, use a disposable container. The repository-database integration is exactly what repository tests exist to verify. Mocking it away means you have verified nothing.

**Pitfall 5: Over-integrating for false realism**

*The tell:* The team, burned by mock drift, has swung to the other extreme: every test starts the full application stack, spins up real third-party sandboxes, and exercises the complete flow. The suite takes forty minutes. Engineers run it once a day. They commit ten changes before running tests. The "test every commit" loop is broken.

*Fix:* Realism is not the goal — confidence per dollar is. An integration test that exercises real internal wiring but fakes external third-party services gives you most of the confidence of a full e2e test at a fraction of the cost. The fake external service can be a high-fidelity in-process fake (a mock HTTP server, a fake version of the payment gateway that implements its protocol locally) rather than the real external sandbox. Push realism up only as far as needed to exercise the wiring that is actually risky. Stop before you hit the external dependency that is unreliable, slow, or rate-limited.

**Pitfall 6: Mocking the thing you claim to be testing**

*The tell:* The test is described as "verifies that the user is saved to the database." The test mocks the database. The test asserts that `db.save` was called with the user object. The test passes even if `db.save` is never implemented, even if the schema has no users table, even if `db.save` silently discards the object.

*Fix:* Read every test description out loud. Then read the mocks. If the mocks replace the very collaborator that the description claims you are verifying, you have test theater. The test is not verifying what its name says. Either change the test to actually verify the thing (move it to a level where the database is real) or change the description to accurately describe what is verified ("verifies that the handler calls save with the correct user object").

---

## Terms Used

- **Confidence per dollar**: The ratio of assurance gained against the full cost of a test (write time, run time multiplied by run frequency, maintenance burden, flakiness tax). The quantity a sensible test strategy maximizes.

- **Everything-is-a-unit-test dogma**: The position that all tests should be isolated unit tests with mocked collaborators. Fails because it verifies each unit while the assembly at the mocked seams can silently break.

- **Only-e2e-is-real dogma**: The position that only tests exercising the full system from a user perspective count. Fails because the cost of e2e tests limits how many you can afford, making the suite too thin to catch most regressions.

- **Testing trophy**: A test-shape alternative to the pyramid, suited to application code, where the fattest band is integration tests (exercising real internal wiring) rather than unit tests. Attributed to the observation that integration bugs dominate outages in glue-heavy services.

- **Test double**: Any object that stands in for a real collaborator in a test. The category includes fakes, stubs, mocks, spies, and dummies.

- **Fake (in-memory implementation)**: A working, lightweight implementation of a collaborator's interface. An in-memory database, a fake filesystem, a local email collector. Higher fidelity than a mock or stub; can drift if the interface changes but tends to fail loudly.

- **Stub**: A test double that returns predetermined responses. Makes no claims about how it was called. Can drift silently if the collaborator's response shape changes.

- **Mock**: A stub that also asserts how it was called (argument values, call count, call sequence). Performs interaction verification. The most common source of test theater when applied to the very thing the test claims to verify.

- **Spy**: A test double that records calls to a real (or fake) implementation for later inspection, rather than prescribing how the implementation must behave.

- **Dummy**: A placeholder argument that satisfies a type signature but plays no role in the execution path under test.

- **State verification**: Asserting on the resulting state of the system after an action (the database has a new row, the return value is X). Contrasted with interaction verification.

- **Interaction verification**: Asserting on how collaborators were called (this method was invoked with these arguments). The mode of mocks. Risky when the mock is also what the test claims to verify.

- **Mock drift / stale assumption**: The condition where a mock no longer reflects the actual behavior of the collaborator it replaces, but the test continues to pass, hiding the divergence.

- **Mocking what you don't own**: Using a mock to model a third-party collaborator's interface without a separate test that verifies the mock's accuracy against the real collaborator.

- **Test theater**: A test that appears to provide confidence but does not, because it verifies only assumptions about mocks rather than actual system behavior.

- **Mock at the boundary, real within**: The principle that mocks are appropriate at external dependency boundaries (third-party services, hardware, unreachable infrastructure) but that internal module interactions should be tested with real or high-fidelity fake implementations.

- **Logic-dense code**: Code whose behavior is determined primarily by its own internal computation rather than by collaboration with external systems. Well-served by unit tests.

- **Glue-heavy code**: Code whose behavior is primarily determined by how it orchestrates external collaborators. Better served by integration tests that exercise the real wiring.

- **Contract test**: A test that runs against the real collaborator (or a shared mock governed by both sides) to verify that a mock accurately models the collaborator's behavior. The mechanism for detecting mock drift.

- **Test level / test size**: The classification of how much of the system a test exercises — unit, integration, or end-to-end — and the associated trade-offs in speed, cost, flakiness, confidence, and failure localization.

- **Confidence to change**: The feeling that you can modify code without fear of introducing undetected regressions, because the test suite will catch meaningful breaks. The primary value delivered by a well-designed test suite.

---

## Going Deeper

**Read:**
The most influential writing on the testing trophy is Kent C. Dodds' work on the testing philosophy underpinning Testing Library — read his reasoning for why integration is the highest-value band for application code. For the pyramid as originally conceived, Martin Fowler's writing on the test pyramid is the canonical source. Read both not as competing authorities but as analyses of different types of code. Then look at J.B. Rainsberger's work on the costs of integrated tests versus the costs of too much isolation — his thinking on "contract tests" is the cleanest treatment of the mock-drift problem.

**Practice:**
Take a real module from a codebase you work in. Classify it as logic-dense or glue-heavy. Then do the mock audit: for every mock in the module's tests, ask whether it is theater. Attempt to relocate one theater mock to a level where the dependency is real. Measure the before and after: did the test get slower? By how much? Did it catch a bug the old mock was hiding?

**Bridge to Rung 8:**
This lesson has treated individual tests as optimization problems. Rung 8 zooms out: the suite as a whole is also a designed system, and it needs system-level thinking. A suite where each test is locally optimized can still produce globally bad outcomes: tests that are individually fast but collectively take forty minutes because there are ten thousand of them; tests that each use a real database but share mutable state and interfere with each other; a pipeline that runs everything serially when most tests could parallelize. Rung 8 teaches you to set feedback-time budgets for the whole suite, design tiered pipelines that give fast signals on every commit and deep signals on every merge, treat flakiness as a first-class defect with a quarantine and deletion discipline, and prune the tests that cost more in maintenance than they catch in bugs. The per-dollar optimization becomes a portfolio optimization.
