# Lesson 8 — Consumer-Driven Contract Testing

> **The parts spec sheet**: Prove two independently deployed services still agree on their interface without ever standing both up together.

**Tier:** Advanced  ·  **Lesson handle:** For a consumer/provider pair: a concrete description of the flow — what the consumer's test asserts, what the generated contract contains for one interaction (request shape + expected response), the provider state it needs, how the provider verifies it — plus one bug it catches that single-side integration tests miss and one it cannot catch.

---

## Intuition

Picture two factories on opposite sides of a country. Factory A makes car bodies; Factory B makes engines. At some point, Factory A's assembly team realized they need the engine's mounting bracket to be exactly 14 cm wide, with four bolt holes at specific positions, and an electrical connector on the left side. Factory B's engineers designed to those specs. Both factories then shipped their first production run — and the car went together perfectly on launch day.

Now a year passes. Factory B quietly redesigns the engine to save weight. Their internal quality checks still pass. The engine runs great in isolation. But they moved the electrical connector to the right side.

Factory A's assembly line breaks — not because either factory made a bad product in isolation, but because the interface agreement between them silently drifted. Neither factory's own tests caught it. The only test that would have caught it — physically trying to bolt the two parts together — is the expensive, slow, last-minute prototype review that both factories dread scheduling.

Consumer-driven contract testing is the solution the smart procurement officer invented: instead of shipping prototype engines back and forth, Factory A (the consumer) writes down a precise **parts spec sheet** — the exact shape and dimensions and positions of everything they depend on. Factory B (the provider) then checks that spec sheet against their actual engine on their own floor, on their own schedule, without Factory A ever being present. If the connector moved, the check fails immediately in Factory B's own workshop — not on the shared assembly line two weeks later.

That parts spec sheet is the contract. The act of checking it against the real implementation, independently, on each side's own schedule, is the whole point.

---

## What's actually happening

### The coordination problem that precedes this technique

By the time you reach Rung 8, you have already seen the testing options available to you. End-to-end tests confirm real behavior but require the whole system to be assembled. Shared staging environments give you a real integration surface but become a coordination bottleneck — when Service B's build is broken, Service A's team cannot test. When the shared environment has stale data, everyone's E2E suite goes red. When Service C needs a migration, someone has to stand by to coordinate the deploy window.

For services deployed independently — which is the whole promise of microservices — this coupling is deeply ironic. You built independent services to release independently. Then you reintroduced tight coupling through the test environment.

The integration tests from Rung 3 help inside a single team's codebase. Testcontainers from Rung 4 spin up real backing services. But neither technique tells you whether your HTTP client's expectations still match your partner team's HTTP server after their last deploy.

Consumer-driven contract testing — the style popularized by the Pact ecosystem — targets exactly this gap.

### The core split: two independent half-tests

The insight is that verifying an interface has two independent halves:

1. **The consumer side**: does the consumer make the right kind of request, and can it handle the response correctly?
2. **The provider side**: given a request shaped the way the consumer sends it, does the provider respond with the shape the consumer expects?

These two questions can be answered separately, by each team, in their own build pipeline, without ever running both services simultaneously.

Here is what actually happens, step by step.

### Step 1 — The consumer writes tests against a mock provider

The consumer's test suite does not call the real provider. Instead, it runs against a **mock provider** — a lightweight process that the Pact-style library starts in-process or as a local server. The consumer's test says something like: "I am going to call GET /users/42. I expect the response to have a 200 status and a JSON body with at least a `name` field and an `email` field."

The consumer writes that expectation before making the call. Then the test runs the real consumer code against the mock provider. If the consumer code correctly parses the response and does something meaningful with `name` and `email`, the test passes. The mock provider enforces that the consumer actually issues the expected request — the right method, path, headers, and body.

```javascript
await provider
  .given("a user with id 42 exists")
  .uponReceiving("get user 42")
  .withRequest({ method: "GET", path: "/users/42" })
  .willRespondWith({
    status: 200,
    body: { id: 42, name: like("Test User"), email: like("t@example.com") },
  });

const user = await userClient.getUser(42);
expect(user.name).toBeTruthy();
```

This means the consumer's test is not a fiction. It exercises the real consumer code — the actual HTTP client, the actual deserialization, the actual business logic that consumes the response. Only the far end (the provider) is a controlled stand-in. That is precisely the right double-line from Rung 3: you mock at the network boundary, where you do not own the implementation.

### Step 2 — The contract is emitted as a byproduct

Here is the key mechanical insight: as a **byproduct** of the consumer's tests passing, the Pact-style library writes out a JSON file describing every interaction that occurred. This file is the **contract**. It contains, for each interaction:

- A human-readable description: "get user 42"
- The **provider state** the interaction assumes: "a user with id 42 exists"
- The exact request the consumer made: method, path, headers, body
- The minimum response shape the consumer verified it can handle: status code, headers, body structure (often expressed as flexible matchers — "has a string field called `name`" — rather than exact value equality)

The contract is not written by hand. Nobody sits down and documents the API. It falls out of the consumer's test run automatically. This matters enormously: the contract always reflects what the consumer's code actually does, not what a human thought it did three months ago.

### Step 3 — The contract is published to a broker

The consumer's pipeline publishes the contract to a **broker** — a contract registry that acts as the exchange point between teams. The broker stores the contract tagged with the consumer's version and the provider name. It also stores all previous contracts and all verification results.

This means the provider team does not need to coordinate with the consumer team to get the latest contract. They pull it from the broker whenever their build runs. The broker is the neutral shared record.

### Step 4 — The provider verifies the contract against its real implementation

The provider's build pipeline pulls the contract from the broker and runs a **provider verification** step. This step does not start the consumer. It starts the provider itself — the real service, with its real code, against a real database or a controlled test database. Then it replays each interaction from the contract:

- It reads the **provider state** ("a user with id 42 exists") and runs a setup hook that puts the system into that state — perhaps inserting a row, perhaps configuring a fake, perhaps resetting a database fixture.
- It sends the exact request described in the contract to the running provider.
- It checks that the response matches the expectations recorded in the contract — the right status code, the right fields present, values matching any matchers the consumer declared.

If the provider's response satisfies the contract, verification passes and the result is published back to the broker. If the provider has dropped a field, changed a status code, or broken its response structure in a way the consumer depends on, verification fails — in the provider's own build, before anyone deployed anything.

```mermaid
sequenceDiagram
    participant Consumer as Consumer Tests
    participant Mock as Mock Provider
    participant Broker as Contract Broker
    participant Verifier as Provider Verification
    participant Provider as Provider Service

    Consumer->>Mock: GET /users/42
    Mock-->>Consumer: 200 with name, email
    Consumer->>Broker: publish generated contract
    Verifier->>Broker: pull contract
    Verifier->>Provider: run state hook, user 42 exists
    Verifier->>Provider: replay GET /users/42
    Provider-->>Verifier: 200 with name, email
    Verifier->>Broker: publish verification result
```

*Consumer and provider each verify their half of the interface independently, coordinated only through the broker.*

### Why this catches breakage earlier than a shared environment

With a shared staging environment, the sequence is: consumer deploys, provider deploys, someone runs E2E tests, something fails, someone investigates, discovers it was a provider change from last Tuesday. The gap between cause and detection is wide, and the failure surfaces in a environment both teams share — so it blocks everyone.

With contract testing, the sequence is: provider changes a response field, provider's CI runs verification, verification goes red, the provider team's own build fails, they fix it before merging. The consumer never sees the breakage. The shared environment never sees it. The detection happened at the source.

### Provider states in detail

**Provider states** deserve their own explanation because they are the part most teams initially get wrong. Every interaction in a contract assumes a particular world state. "GET /users/42 returns user data" only makes sense if user 42 exists. "GET /orders/99/status returns cancelled" only makes sense if order 99 is in a cancelled state.

The contract records that assumption as a named provider state string: `"a user with id 42 exists"` or `"order 99 is cancelled"`. The provider verification framework, before replaying each interaction, calls a setup hook keyed on that string. The provider team writes those hooks. They might insert database rows, they might set up an in-memory fixture, they might configure a test double for an upstream dependency. The hook is entirely in the provider's control — the consumer does not dictate implementation, only the precondition name.

This is the boundary of consumer authority: the consumer says what condition the world must be in, but the provider decides how to produce that condition. The contract records the precondition name; the provider hook is the implementation.

### Can-i-deploy

The broker adds one more capability that turns contract testing from a build-time check into a release-time gate: **can-i-deploy**. Before either team deploys a new version to production, they query the broker: "Can version 1.7.3 of the consumer be deployed alongside the currently deployed version of the provider?" The broker checks all recorded verification results and answers yes or no.

This is powerful because it closes the loop. Without can-i-deploy, you might pass verification in CI but still deploy incompatible versions if the provider deployed a new version between your consumer's CI run and your deploy. With can-i-deploy, you check compatibility against the specific versions actually running in production right now.

### The boundary of what this technique verifies

Contract testing verifies **interface compatibility** — the shape and semantics of the request/response exchange. It does not verify end-to-end business correctness.

If the consumer calls `POST /payments` and expects a 200 with a transaction ID, and the provider returns a 200 with a transaction ID, the contract is satisfied. Contract testing does not verify that money actually moved, that the downstream accounting system was notified, that the email was sent, or that the user's balance reflects the payment. Those are business-level correctness concerns that require a different kind of test — an E2E test, a smoke test, or a targeted integration test against a real environment.

Contract testing is also a coordination technique. It works when you can get both teams to participate: the consumer publishes contracts, the provider runs verification. If a team does not run verification in their pipeline, the contract is just a document — it has no enforcement. Adopting contract testing requires buy-in from both sides.

There is a second boundary worth naming: contract testing verifies the current state of the consumer's code against the current state of the provider's code. It does not verify history — old consumer versions that might still be deployed in some environment, or old provider versions that a rollback might restore. The can-i-deploy gate handles the deployed-version question, but only if you keep verification results current.

### Spectrums, not binaries

Contract testing is often presented as a binary — you either do it or you do not — but in practice it lives on a spectrum.

**Coverage depth**: You can write contracts for every interaction a consumer makes, or just the most critical ones. Starting with the one or two calls that have caused production incidents before is a valid incremental adoption.

**Matcher strictness**: Contracts can require exact values (fragile, but useful for IDs) or structural matchers (flexible: "this field is a string," "this array has at least one element"). Most mature contract suites lean toward structural matchers, reserving exact-value checks for fields whose exact value truly matters to the consumer's logic.

**Consumer count**: A single provider may have many consumers, each with their own contract. The provider must satisfy all of them simultaneously. This is where the consumer-driven name earns its meaning — the provider cannot remove a field without checking whether any consumer depends on it. The broker makes this visible.

**Pipeline integration depth**: Some teams run can-i-deploy only as an advisory check; others make it a hard gate on deployment. Hard gating is the fully realized form, but advisory gives you data before you commit to enforcement.

---

## The workflow (copy this)

1. **Identify the integration point.** Pick a specific consumer/provider pair and a single interaction to start — one HTTP endpoint, one message format. Do not try to contract-test everything at once.

2. **Write the consumer test.** In your consumer's test suite, set up the Pact-style mock provider. Define the interaction: the expected request (method, path, headers, body matchers) and the expected response (status, headers, body matchers). Write the test so it exercises real consumer code — the actual HTTP client and the actual code that uses the response. Run it. It should pass.

3. **Inspect the generated contract file.** Look at the JSON the library emitted. Verify it captured the interaction description, the provider state name, the request shape, and the response matchers correctly. This is your parts spec sheet.

4. **Write a meaningful provider state name.** Choose a name that describes the precondition in business language, not in implementation language. `"a user with id 42 exists"` is good. `"database row inserted with id 42"` leaks implementation. The name is the contract between the two teams about how to refer to this precondition.

5. **Publish the contract to a broker.** Configure your consumer's CI pipeline to publish the contract file to the broker after the consumer tests pass, tagged with the consumer's current version.

6. **Write the provider state hook.** In the provider's test infrastructure, add a handler for the provider state name. The handler sets up the condition — inserts data, configures doubles, resets state — so the interaction can be replayed meaningfully.

7. **Run provider verification.** Start the real provider. Pull the contract from the broker. Let the verification framework replay each interaction, invoking the state hook first, then sending the request, then checking the response. Review failures — they pinpoint exactly which field or status code diverged.

8. **Publish verification results.** Configure the provider's CI to publish the pass/fail result to the broker after verification runs.

9. **Add can-i-deploy to release pipelines.** Before deploying either service, query the broker to confirm the version being deployed is compatible with the versions already deployed. Treat a failing can-i-deploy as a deployment blocker.

10. **Iterate on coverage.** Add interactions for error paths, pagination, authentication headers, and other edge cases. Review the contract suite in team retrospectives the same way you would review test coverage.

---

## Produce the artifact

Below is a concrete description of the complete flow for one consumer/provider interaction. Use this as the template to fill in for your own pair.

```
CONSUMER/PROVIDER CONTRACT FLOW — WORKED EXAMPLE

=== Pair ===
Consumer:  OrderService (calls UserService to look up order owner)
Provider:  UserService (owns the /users/{id} endpoint)

=== Consumer test (what it asserts) ===
Given:     Mock provider is configured to expect a GET /users/42
           with Accept: application/json header
Expects:   Response status 200
           Response body contains:
             - id: integer matching 42
             - name: any non-empty string
             - email: any string matching email format
           (NOTE: consumer does NOT assert on phone, address, or any
            field it does not use — only what its code actually reads)
Test body: Calls the real OrderService.getOwnerForOrder(orderId=7)
           method, which internally calls GET /users/42
           Asserts the returned owner object has a truthy name and email

=== Generated contract (one interaction) ===
{
  "description": "get user 42 for order owner lookup",
  "providerState": "a user with id 42 exists",
  "request": {
    "method": "GET",
    "path": "/users/42",
    "headers": { "Accept": "application/json" }
  },
  "response": {
    "status": 200,
    "headers": { "Content-Type": "application/json" },
    "body": {
      "id": 42,
      "name": "<string matcher>",
      "email": "<string matcher>"
    }
  }
}

=== Provider state ===
Name in contract: "a user with id 42 exists"
Provider hook:    INSERT INTO users (id, name, email, phone)
                  VALUES (42, 'Test User', 'test@example.com', '555-0100')
                  (or equivalent in-memory fixture)

=== Provider verification ===
1. Provider state hook runs — user 42 exists in test DB
2. Verification sends: GET /users/42 with Accept: application/json
3. Provider returns: 200 { id: 42, name: "Test User",
                            email: "test@example.com", phone: "555-0100" }
4. Verification checks: status is 200 ✓
                        body has id=42 ✓
                        body has non-empty string name ✓
                        body has string email ✓
                        (phone field present but not required — ignored) ✓
Result: VERIFIED

=== One bug this catches that single-side integration tests miss ===
Provider team renames "email" to "emailAddress" in a refactor.
Their own unit and integration tests all pass — they updated
every internal reference. But the contract verification fails:
the consumer's interaction requires a field called "email" and
it is now absent. This is caught in the provider's own pipeline
before any deployment, before any shared environment, before
the consumer's team knows anything happened.

=== One bug this CANNOT catch ===
The provider returns email: "test@example.com" and the contract
passes. But the UserService has a bug where it looks up the wrong
user's email when the requesting service does not pass a
tenant ID header. The contract only verifies the shape and that
the field is present — it does not verify that the business logic
of the provider correctly resolves user identity across tenants.
That class of correctness requires an E2E test or a
targeted integration test against a real environment.
```

---

## Pitfalls

**Pitfall 1: Asserting too much in the consumer test**
The tell: The contract requires exact values for fields the consumer does not actually use — exact timestamps, exact UUIDs, exact secondary fields that happen to be in the fixture. Every time the provider's test data changes, verification fails for non-reasons.
Fix: Write matchers for what the consumer's code actually reads. If the code only reads `name` and `email`, the contract should only require `name` and `email` to be present with the right types. Exact-value matchers belong only on fields whose exact value drives consumer logic — like an enum that determines a code path.

**Pitfall 2: Provider state hooks that do too much**
The tell: Provider state hooks grow to hundreds of lines, insert dozens of rows, set up complex cascading fixtures, and become as fragile as a golden seed dataset. State names multiply without discipline.
Fix: Each provider state should set up exactly what the interaction needs, no more. Treat state names as a small, reviewed vocabulary. If you find yourself writing a state hook that rivals a full database seed, the interaction is testing too many things at once — split it.

**Pitfall 3: Not running verification in CI**
The tell: Contracts exist and are published, but provider verification is a manual step someone runs "when they remember." Months pass. The broker shows no recent verification results. Can-i-deploy queries return stale data.
Fix: Verification must run automatically in the provider's CI pipeline on every merge. It is not optional infrastructure. A contract that is not verified on a schedule is weaker than no contract, because it creates false confidence.

**Pitfall 4: Treating contract testing as a replacement for all integration testing**
The tell: The team removes all integration tests for the consumer/provider boundary the moment contracts are in place. When a business-logic bug crosses the boundary — wrong data returned for a valid shape — it reaches production.
Fix: Contract testing replaces the need to stand up both services together to verify interface compatibility. It does not replace tests for business correctness. Keep targeted integration tests for behavior that cannot be expressed as shape assertions — state transitions, authorization rules, cascading side effects.

**Pitfall 5: Using implementation-flavored provider state names**
The tell: State names like `"mock returns user from stub id 42"` or `"DB row seeded via factory helper"` creep into contracts. They couple the state name to implementation details of the provider's test setup, making the contract harder to read and the state harder to implement if the storage layer changes.
Fix: State names are part of the public contract vocabulary between teams. Write them in business language: `"a verified user with id 42 exists"`, `"order 99 has been cancelled"`. The provider hook is free to implement that in whatever way makes sense internally.

**Pitfall 6: Skipping can-i-deploy and relying only on CI verification**
The tell: Verification passes in both teams' CI pipelines, but a provider team deploys a breaking change after the consumer's CI ran and before the consumer deploys. The incompatibility reaches production because nobody checked compatibility at deploy time.
Fix: Can-i-deploy must run at the moment of deployment, not just at the moment of CI. The broker's value is that it records which specific versions are compatible. Checking compatibility against the currently deployed versions — not just the latest CI-verified versions — is the safety net that makes independent deployment actually safe.

---

## Terms used

- **Consumer**: The service or client that calls an interface and whose expectations define the contract. In contract testing, the consumer's tests generate the contract.

- **Provider**: The service that implements an interface and verifies its real implementation still satisfies a contract. The provider never needs to run the consumer.

- **Mock provider**: A stand-in the consumer's tests run against to generate the contract without the real provider present. The Pact-style library starts and manages this mock locally during consumer tests.

- **Contract**: A precise record of the requests a consumer makes and the responses it expects, generated as a byproduct of the consumer's tests against a mock provider. Stored as a structured file (typically JSON).

- **Provider verification**: The provider replaying a contract against its real implementation to prove it still satisfies every consumer's expectations. Runs in the provider's own build pipeline.

- **Provider state**: A precondition the provider sets up so a contract interaction's assumption holds, such as "a user with id 42 exists." Named in business language in the contract; implemented via a setup hook in the provider's test infrastructure.

- **Broker / contract registry**: A service that stores published contracts and verification results so consumer and provider pipelines can exchange them without direct team coordination.

- **Can-i-deploy gate**: A release check that verifies whether a given version of one service is compatible with the deployed versions of its partners before allowing deployment. Queries the broker's recorded verification results.

- **Consumer-driven contract testing**: A technique (Pact style) letting two independently deployed services prove they still agree on their interface without ever running together. The consumer drives the contract definition; the provider verifies against it.

- **Test double**: A general term for any stand-in that replaces a real collaborator in a test. The mock provider in contract testing is a specific, structured test double for the network boundary.

- **Double drift**: The divergence over time between a test double's behavior and the real collaborator it stands for. Contract testing is specifically designed to detect and prevent double drift at service boundaries.

- **Integration test**: A test that exercises two or more real components against each other, crossing at least one real boundary. Contract testing is a specialized form that verifies the integration contract without requiring both services to run simultaneously.

- **End-to-end (E2E) test**: A test that drives the entire assembled system. Contract testing reduces the need for E2E tests at the interface-compatibility level, but does not replace E2E tests for business-correctness scenarios.

- **Tiered pipeline**: A pipeline that stages tests by cost. Contract testing fits naturally into a tiered pipeline: consumer tests and provider verification run in each team's own pipeline; can-i-deploy gates the deployment tier.

- **Distributed monolith**: A set of services so tightly coupled they must be deployed together. Contract testing is part of the discipline that prevents services from becoming a distributed monolith — it enables genuinely independent deployment by making interface compatibility a verifiable, automated property rather than a coordination ceremony.

---

## Going deeper

**Read:**
- The Pact documentation (pact.io) explains the mechanics of the consumer/provider split, matcher syntax, broker setup, and can-i-deploy in practical detail. Read the conceptual overview section before diving into language-specific guides.
- Martin Fowler's article "Consumer-Driven Contracts" (on martinfowler.com) gives the intellectual history and the original motivation, including the critique of integration testing by shared environment that contract testing was designed to replace.

**Practice:**
- Take two services you own or can influence. Pick the single most-called endpoint between them. Write one consumer-side Pact-style test that exercises real consumer code. Inspect the generated contract. Show it to the provider team. Ask: does this accurately describe what we agreed on?
- Write the provider state hook for that one interaction. Run verification. Observe what happens when you deliberately break the provider response — remove a field the contract requires. That red verification result in your own build, without the consumer involved, is the thing you are learning to trust.
- Add can-i-deploy to a pre-deploy script for one of the services, initially in advisory mode. Run it a few times and read what it reports. Then decide whether to make it blocking.

**Bridge to Rung 9:**
Contract testing solves the interface-compatibility problem for a consumer/provider pair. Rung 9 zooms out to the whole test architecture: where does contract testing sit in the pipeline relative to unit tests, integration tests, Testcontainers-backed tests, and the thin E2E smoke suite? How do you assign each test to the right environment — local, CI, staging, production synthetic — so the pipeline stays fast, trustworthy, and affordable? The hermetic environment, the ephemeral per-PR environment, the tiered pipeline, and the cost-of-a-bug-by-stage principle are the vocabulary for that next-level design conversation.
