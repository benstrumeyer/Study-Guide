# L07 — Where Contract Tests Live in the Test Topology

## Intuition

Draw the classic test pyramid and try to place "does the Payments service still accept the request shape Checkout sends it" on it. It doesn't fit. It's not a unit test — a unit test mocks Payments away, so it can't tell you Payments changed. It's not really an integration test either, if "integration test" means Checkout talking to its own database. And it's technically an end-to-end test, but running the whole checkout journey through five real services just to check one field rename is a sledgehammer for a thumbtack.

That gap is where teams get hurt. Without a deliberate slot for it, the check either doesn't happen (nobody notices Payments renamed `card_last4` to `lastFourDigits` until a customer can't pay), or it happens the expensive way: a shared staging environment where every service's latest deploy has to coexist, and nobody can deploy until everyone's deploy is "green" against everyone else's. That's the shared-staging deploy standoff — five teams, one staging environment, and a Slack channel called `#staging-is-down` that never stops pinging.

Contract tests exist to fill that exact gap: fast enough to run on every commit like a unit test, but checked against the real provider like an e2e test — because they're scoped to only the boundary, not the whole system. Placing them correctly in your topology is what makes that payoff real. Place them wrong (or skip the placement decision entirely) and you just end up with a fourth kind of slow, flaky test.

Here's what the standoff looks like from the inside, concretely. It's Friday, 3pm. `payments-service` wants to deploy a fix. `checkout-service` deployed to staging an hour ago and is mid-verification. `inventory-service` deployed this morning and staging has been flaky since. Payments can't get a clean signal — is staging red because of *their* change, or because of one of the other two? They wait. Checkout, watching the same shared environment, sees Payments' deploy land and now can't tell if a new staging failure is theirs or Payments'. Nobody can safely say "my code is fine" because "fine" is defined relative to whatever else happens to be sitting in that one shared environment at that moment. That's not a tooling problem, it's a topology problem: three teams are using an environment as their integration point instead of using each other's actual, versioned behavior as the integration point.

## What's actually happening

A test topology is not just "the pyramid" — it's the actual set of test types your CI runs, what each one exercises, how long each takes, and what stage of the pipeline runs it. For a multi-service system, a realistic topology has five layers:

| Layer | What it exercises | Real dependencies? | Typical runtime | Who runs it |
|---|---|---|---|---|
| Unit | One function/class/module | None — all collaborators mocked/faked | ms–seconds | Every commit, every service |
| Integration | One service + its own infra (DB, cache, queue) | Real DB/queue, in-process or via testcontainers | seconds–low minutes | Every commit, every service |
| **Contract** | **One boundary between two services** — a consumer's real usage against a provider's real behavior | Real provider code, no real network hop between them, no full env | seconds–low minutes | Every commit, both consumer and provider CI |
| E2E / system | A full user journey across N real, running services | Real deployed (or ephemeral) services, real network | minutes–tens of minutes | Scheduled, or pre-release gate — not every commit |
| Manual / exploratory | Whatever the humans decide to poke at | Real everything | hours | Occasionally, pre-launch |

The load-bearing row is Contract. It sits between Integration and E2E because it answers a question neither of the others can:

- Integration tests prove *your* service works against *its own* infra. They say nothing about whether the service you call still behaves the way you think it does.
- E2E tests prove the *whole chain* works right now, in one environment, at one moment in time — but they require that whole chain to be deployed and healthy simultaneously, which is exactly the shared-staging bottleneck.

Contract tests answer: "does the boundary between A and B still hold, independent of whether the rest of the system is deployed anywhere?" That's a narrower, cheaper, more frequently-askable question, and it's the one that actually causes most production incidents at service boundaries — not "the whole system fell over," but "one edge quietly stopped matching."

**Provider verification is the mechanism that makes this trustworthy rather than aspirational.** It's not enough for the consumer team to write down what they expect (that's L05's CDC file). Someone has to run those expectations against the *actual* provider codebase — not a stub, not the provider's own hand-written tests, the real request-handling code — and prove it still produces matching output. That's provider verification: the provider's CI pulls the consumer-authored contract, stands up the real provider (or the real provider process against test doubles for *its* downstream dependencies, using provider states to seed the right server-side conditions — see L06), replays every interaction the consumer recorded, and asserts the responses still match. If it fails, the provider team finds out in their own CI, before they deploy, without needing a shared staging environment or the consumer's code anywhere in sight.

This is the piece that resolves the deploy standoff. Nobody needs to wait for a shared environment where both services happen to be running compatible versions — the provider verifies against a recorded contract, not against the consumer's live process. Consumer and provider can deploy independently, in either order, as long as their respective contract checks pass.

It's worth naming why this specific placement — between integration and e2e — is load-bearing and not arbitrary. Push contract checks earlier (into unit-test territory, mocked) and you lose the "against the real provider" property that makes provider verification meaningful; you're back to a hand-maintained mock that silently drifts from reality. Push them later (into e2e territory, requiring a deployed environment) and you lose the "independent of the rest of the system being up" property that breaks the standoff — you've just built a faster e2e test, not a contract test. The whole value of this layer comes from sitting exactly at the boundary: real provider code, no real network topology.

## The workflow

Here's the placement worked through as an actual CI pipeline, not just a diagram. Assume a consumer service (`checkout-service`) and a provider service (`inventory-service`).

**Consumer-side pipeline (`checkout-service` CI):**

```yaml
jobs:
  unit:
    steps: [run unit tests]              # mocks everything, ~30s

  integration:
    needs: [unit]
    steps: [run tests against real Postgres via testcontainers]  # ~2min

  contract-consumer:
    needs: [unit]
    steps:
      - run pact-style consumer tests    # generates inventory-service.json
      - publish contract to broker       # tags it with checkout-service's
                                          # git sha / version
    # no network call to real inventory-service — everything here is local

  e2e-smoke:
    needs: [integration, contract-consumer]
    if: nightly OR pre-release-tag       # NOT every commit
    steps: [run 3-5 critical-journey tests against staging]
```

**Provider-side pipeline (`inventory-service` CI):**

```yaml
jobs:
  unit:
    steps: [run unit tests]

  integration:
    needs: [unit]
    steps: [run tests against real Postgres]

  contract-provider-verify:
    needs: [unit]
    steps:
      - start real inventory-service (real handlers, real routing, real
        serialization — fake or in-memory downstream-of-inventory deps)
      - pull all pending contracts for inventory-service from the broker
      - for each contract interaction:
          - apply the declared provider state (e.g. "SKU-4471 has 3 units
            in stock") to seed inventory-service's own store
          - replay the recorded request against the running service
          - assert the real response matches the contract
      - publish verification result back to broker, tagged with both
        consumer version and provider version

  e2e-smoke:
    needs: [integration, contract-provider-verify]
    if: nightly OR pre-release-tag
```

Notice what each stage buys you and where the cost lives:

1. **Unit and integration** run on every commit in both services independently — cheap, no cross-service coordination, catch logic bugs.
2. **Contract-consumer** runs on every commit in the consumer's CI, with zero network dependency on the provider being deployed anywhere. It's as fast as a unit test suite because it *is* one, structurally — it just also emits an artifact (the contract) as a side effect.
3. **Contract-provider-verify** runs on every commit (or on every contract publish, via broker webhook) in the provider's CI, against the provider's *own* real code. It's slower than a pure unit test (you're booting the real service process) but nowhere near e2e-slow, because there's no second real service and no shared environment — just the one process replaying pre-recorded interactions.
4. **E2E/smoke** is now deliberately small and deliberately infrequent — a handful of true cross-service business-journey tests, run on a schedule or as a pre-release gate, not blocking every commit from every team.

The `can-i-deploy` gate (L08 covers this in depth) sits after step 3, checking the broker for "is the version of me I'm about to deploy verified-compatible with whatever's currently deployed of everyone I talk to." That's the piece that replaces "deploy to shared staging and see what breaks."

## Produce the artifact

The artifact for this lesson is a test-topology diagram for one real multi-service system — draw yours; here's a worked example for an online retailer's checkout path, with 4 services plus a browser client.

**Component/dependency map:**

```
  [Web Client]
       |  HTTP
       v
  [Web BFF]  ------------------------------+
       |  HTTP                             | HTTP
       v                                   v
  [Checkout Service]  --HTTP-->  [Inventory Service]
       |
       | HTTP
       v
  [Payments Service]

  [Checkout Service] --publishes event--> [Notifications Service]
       (async — contract mechanics differ, see L09)
```

**Test-topology overlay — where each test type sits, per boundary:**

```
Boundary                          Test type            CI stage / trigger
----------------------------------------------------------------------------
Web Client -> Web BFF             Component/UI tests    per-commit, web repo
Web BFF -> Checkout Service       CONTRACT              per-commit, both repos
                                     consumer: web-bff CI
                                     provider-verify: checkout-service CI
Checkout Service -> Inventory     CONTRACT              per-commit, both repos
                                     consumer: checkout-service CI
                                     provider-verify: inventory-service CI
Checkout Service -> Payments      CONTRACT              per-commit, both repos
                                     consumer: checkout-service CI
                                     provider-verify: payments-service CI
Checkout Service -> Notifications EVENT CONTRACT         per-commit, schema
   (async, via event)               (schema-registry check, see L09)
Full journey: browse -> add to    E2E (small, curated)   nightly + pre-release
cart -> checkout -> pay -> confirm                       tag, ephemeral env
```

**Which existing staging/e2e tests this makes redundant:**

| Existing e2e test | Keep or retire? | Why |
|---|---|---|
| "BFF calls Checkout `/cart`, gets 200 with expected item shape" | **Retire** — replaced by BFF↔Checkout contract | Pure shape/status check, no real cross-system business behavior |
| "Checkout calls Inventory `/stock/{sku}`, gets correct availability shape" | **Retire** — replaced by Checkout↔Inventory contract | Same — shape-only assertion, contract test covers it faster |
| "Checkout calls Payments `/charge`, handles declined-card response correctly" | **Retire the shape check; keep a narrow provider-state contract** | The *shape* of a decline response is a contract concern (provider state: "card is declined"); no need for a live staging Payments sandbox to prove it |
| "User completes full checkout: item in stock, card charged, confirmation email queued" | **Keep as e2e** | Genuinely cross-service *state* assertion — inventory actually decrements, a charge actually posts, an event actually fires. No pairwise contract captures the whole chain's emergent behavior. |
| "User checks out last unit of an item; second concurrent user sees out-of-stock" | **Keep as e2e** | Race condition / real concurrent state — inherently not a two-party contract question |

The pattern in that table is the artifact's real payoff: contract tests absorb every e2e test whose actual assertion is "did I call you correctly and did you answer in the shape I expect," and leave e2e tests to own only the ones whose assertion is about *emergent, cross-service state* that no single boundary contract can express. If you draw this diagram for your own system and every one of your e2e tests turns out to belong in the "retire" column, that's a sign you don't have enough contract coverage yet, not that you don't need e2e tests at all.

A quick heuristic for classifying an existing e2e test while you draw your own version of this diagram: ask "does this test still tell me something if I replace every real downstream service with a contract-verified double?" If yes — the assertion is entirely about what got sent and what came back at each hop — it's a contract test wearing an e2e costume; retire it in favor of the pairwise contracts. If no — the assertion depends on state changing somewhere real (a row updates, a balance changes, two requests race each other) — it earns its keep as e2e and should stay.

```mermaid
flowchart TD
  A["Existing e2e test"] --> B{"Still tells you something if every real<br/>downstream service is replaced by a<br/>contract-verified double?"}
  B -->|"Yes — assertion is only about<br/>what was sent and came back"| C["Retire it — a pairwise<br/>contract test covers this"]
  B -->|"No — assertion depends on<br/>state changing somewhere real"| D["Keep as e2e"]
```
*The keep-or-retire test for an existing e2e case, applied per test.*

## Pitfalls

- **Deleting e2e coverage entirely.** Contract tests verify *interfaces*, not *outcomes*. "Checkout got a 200 from Payments" is a contract fact; "money actually moved and the ledger balanced" is not. Keep a small, curated e2e suite for genuine business-outcome assertions — don't let "we have contract tests now" become an excuse to stop testing the real system ever runs end to end.

- **Running provider verification nightly instead of per-commit/per-deploy.** If verification only runs overnight, a provider can merge and deploy a breaking change in the eight hours between runs, and you're back to finding out in production. Provider verification belongs in the pre-deploy gate, not the housekeeping cron.

- **Keeping the redundant e2e tests "just in case."** If you add contract tests but don't retire the shape-checking e2e tests they replace, you've added a test suite, not replaced one. Maintenance cost doubles, the full suite stays slow, and teams quietly start skipping the e2e run — which erases the actual safety net (the outcome-level tests you *did* mean to keep).

- **Provider team treats verification as the consumer's problem.** If `inventory-service`'s own CI doesn't run the provider-verify job — if it's bolted on only in the consumer's pipeline, or run by a separate "contract testing team" — then the provider can still merge and deploy without ever seeing a failure. The entire point of placing provider verification *in the provider's own pipeline* is that the team who can fix the break is the team who sees it, before they ship.

- **Confusing contract-test placement with unit-test placement.** A common mistake is writing the "contract test" as a mocked-provider unit test with a `Pact` library import and calling it done — no publish step, no provider verification ever runs. That's a unit test wearing a contract-test costume: it catches nothing the provider changed, because nothing about it ever touches the provider's real code.

- **Confusing contract-test placement with e2e placement.** The opposite mistake: standing up the full provider service, its real database, and a real network hop for "contract" tests. That's an e2e test wearing a contract-test costume — it's now exactly as slow and flaky as the thing contract tests exist to avoid, and it usually means someone skipped provider states in favor of "just point it at a shared instance."

- **Stale provider states.** Provider verification is only as honest as its fixtures. If "SKU-4471 has 3 units in stock" was accurate a year ago but nobody updates provider states as the domain model evolves (a `reserved` quantity field gets added, say), verification keeps passing against a fixture that no longer resembles real data — a green check that means less than it appears to.

- **Making the broker a hard, unmitigated dependency with no fallback.** Once `can-i-deploy` and provider-verify both depend on the broker being reachable, a broker outage can block every deploy across every team simultaneously — a new, worse version of the shared-staging standoff, just moved to a different piece of infrastructure. (L08 covers broker resilience and self-hosting tradeoffs.)

## Terms used

- **Test topology** — the actual arrangement of test types your system runs (unit, integration, contract, e2e, manual), what each exercises, and which CI stage each lives in — as opposed to the idealized "pyramid," which doesn't have a native slot for boundary-scoped tests.
- **Shared-staging deploy standoff** — the failure mode where N services share one staging environment, so no team can safely deploy until every other team's current staging deploy is also compatible; deploys queue, block, and conflict.
- **Provider verification** — running a consumer-recorded contract's interactions against the real, running provider codebase (not a stub or the provider's own hand-written tests) to prove the provider still produces matching responses; see L06 for the full mechanics.
- **Provider states** — named setup fixtures ("SKU-4471 has 3 units in stock") that a provider-verify run applies before replaying a given contract interaction, so the provider's own data store is in the state the interaction assumes.
- **Contract-consumer test** — the consumer-side test that exercises the consumer's real client code against a recorded/mocked provider double and, as a side effect, emits the contract artifact to be published.
- **Broker** — the coordination service that stores published contracts and verification results, keyed by consumer/provider version pairs (introduced here, owned by L08).
- **can-i-deploy** — the gate, backed by the broker, that checks whether a given service version is verified-compatible with whatever's currently deployed of the services it talks to (or that talk to it) before allowing a deploy (owned by L08).
- **E2E / system test** — a test that runs a full user journey across multiple real, running services; in this topology, deliberately kept small and run on a schedule or pre-release gate rather than per-commit.
- **Ephemeral environment** — a short-lived, on-demand deployed environment (as opposed to a shared, always-on staging environment) sometimes used for the remaining e2e tests to sidestep the standoff for the tests that still need one.

## Going deeper

- L05 [Consumer-Driven Contracts — Let the Consumer Write the Spec](./L05-consumer-driven-contracts.md) — where the contract artifact placed in this topology actually comes from.
- L06 [Provider Verification — Prove the Real Server Honors It](./L06-provider-verification.md) — the mechanics of the provider-verify stage this lesson places in the pipeline.
- L08 [The Broker and Can-I-Deploy](./L08-the-broker-and-can-i-deploy.md) — the coordination infrastructure this lesson's pipeline diagrams assume, and what replaces the deploy standoff at the deploy-gate level.
- L09 [Contracts Beyond Request/Response](./L09-contracts-beyond-request-response.md) — how this topology changes when the boundary is an event, not a synchronous call (the Notifications edge sketched above).
- L10 [Architecting Contract Testing Across an Organization](./L10-org-wide-contract-governance.md) — what it takes to make "contract tests own the boundary, e2e owns the outcome" the default across every team, not one team's local convention.
- [testing-strategy](../../testing-strategy/_index.md) — the general test-pyramid and test-selection principles this lesson extends with a boundary-scoped layer.
- [integration-e2e-testing](../../integration-e2e-testing/_index.md) — deeper treatment of what e2e/system tests should and shouldn't cover, relevant to the "keep or retire" decision in this lesson's artifact.
- [cicd-pipelines](../../cicd-pipelines/_index.md) — pipeline staging, job dependency graphs, and gating patterns referenced in the workflow section.
- [testing-in-ci](../../testing-in-ci/_index.md) — runtime budgets, flake management, and per-commit vs. scheduled test selection.
- [microservices](../../microservices/_index.md) — the service-boundary and independent-deployability assumptions this whole topology is built on.
- [release-management](../../release-management/_index.md) — how deploy gates like can-i-deploy fit into a broader release process.
