# L06 — Provider Verification — Prove the Real Server Honors It

## Intuition

L05 got you a pact file: a recording of exactly what a consumer expects from a provider, captured from real consumer code talking to a mock. That file is a claim, not a fact. A claim sitting in a broker or a JSON file on disk has never touched the provider's actual code. It doesn't know if the provider's route handler still exists, still returns that field, still returns that status code, or still behaves that way when the database has zero rows instead of three.

Provider verification is the step that turns the claim into a fact. You take the pact — the literal request/response pairs the consumer recorded — and you replay each request against the *real* provider application: real router, real controller, real serialization, real middleware. Not a hand-maintained fake of the provider. The actual thing that will run in production. If the real response matches what the consumer recorded, the pact is verified. If it doesn't, you have a break, and you have it in CI, on a pull request, days or weeks before either side would have discovered it in a shared staging environment or — worse — in production.

The one wrinkle that makes this non-trivial: a single endpoint often needs to behave differently for different consumer expectations. `GET /orders/42` when order 42 exists and has three line items is a different response than `GET /orders/42` when order 42 doesn't exist. The consumer recorded both scenarios as separate interactions in the pact, each tagged with a *provider state* — a plain-English label like "order 42 exists with 3 line items" or "order 42 does not exist." Provider verification's second job, beyond replaying requests, is setting up the provider's actual state (seed the test database, stub a downstream call, whatever it takes) so that when the request replays, the provider is actually in the condition the consumer assumed.

## What's actually happening

Mechanically, provider verification is a test — but an unusual one, because its assertions come from an external file instead of code you wrote.

1. **Fetch the pact(s).** The provider's CI pulls the relevant pact file(s) — either from a broker (query "give me every pact where I'm the provider, for consumer versions currently deployed to `production`/`staging`") or, in the L5 minimal case, directly from a file path or URL the consumer's build published.

2. **Stand up the provider in test mode.** This is the real application — the real HTTP server, or in-process equivalent — started with a test configuration: an in-memory or ephemeral database, external calls stubbed at the network boundary, but the actual routing/controller/serialization code path.

3. **For each interaction in the pact, resolve the provider state.** Every interaction carries a `providerState` string (e.g. `"user 123 has a premium subscription"`). The verification framework looks up a state handler registered under that exact string and runs it before firing the request. The state handler's job is arranging real data or real stubs so the claim is true when the request lands.

4. **Replay the recorded request.** The framework fires the exact method, path, headers, query params, and body the consumer sent — against the real provider, over the real (test-mode) HTTP stack.

5. **Diff the real response against the recorded expectation.** Not byte-for-byte — semantically, respecting the matching rules the consumer set (type match, regex match, "array of any length," etc., from L05). Extra fields the provider added since the pact was recorded are fine (open matching, forward-compatible). Missing fields, wrong types, or wrong status codes are a mismatch.

6. **Report and publish results.** Pass/fail per interaction, rolled up per pact. If pulled from a broker, the verification result — pass, provider version, git commit — is published back to the broker, which is what later powers `can-i-deploy` (L08).

```mermaid
sequenceDiagram
    participant CI as Provider CI
    participant Broker as Broker
    participant App as Real provider (test mode)
    participant State as State handler

    CI->>Broker: fetch pending pacts for this provider
    Broker-->>CI: pact interactions, incl. provider states
    loop each interaction
        CI->>State: resolve provider state
        State->>App: seed real data/stubs
        CI->>App: replay recorded request
        App-->>CI: real response
        CI->>CI: diff response against recorded expectation
    end
    CI->>Broker: publish pass/fail result
```
*Provider verification replays a consumer's recorded pact against the real, running provider — not a stub of it.*

The critical inversion to hold onto: in a normal integration test, you write both the request and the assertions — you're testing your own beliefs about your own system. In provider verification, the request and the expected response are *data you don't control*, authored by someone else's test run, sometimes someone on another team. You're not asserting what you think should happen. You're asserting what someone else is depending on actually happening. That's why it catches things ordinary tests miss: it's an assertion your team never thought to write, because your team doesn't know every way it's being consumed.

Here's what a real mismatch looks like when step 5 fails — this is the actual signal a provider engineer sees on a red PR:

```
Verifying a pact between checkout-web and orders-service

  Given order 42 exists with 3 line items
    GET /orders/42
      returns a response which
        has status code 200 (OK)
        includes headers
          "Content-Type" which equals "application/json" (OK)
        has a matching body (FAILED)

Failures:

1) Verifying a pact between checkout-web and orders-service
   Given order 42 exists with 3 line items - GET /orders/42

   1.1) body: $.lineItems[0].price
        Expected type Number but got Undefined
        (comparing $.lineItems[0].price)
```

That's a diff you can act on in thirty seconds: the `checkout-web` consumer, the `GET /orders/42` interaction, the exact JSON path, the exact type mismatch. Compare that to what a shared-staging break usually looks like — a Slack message that says "checkout is broken, anyone touch orders-service recently?" — and it's clear why this is worth the setup cost.

## The workflow

Concretely, for a provider team (say `orders-service`, consumed by `checkout-web`, whose pact came out of L05):

**1. Register provider state handlers.** Every `providerState` string used across every consumer's interactions needs a matching handler. This is the part teams underestimate — it's real setup code, not a stub.

```javascript
// orders-service/test/pact-provider-states.js
const stateHandlers = {
  "order 42 exists with 3 line items": async () => {
    await db.orders.insert({
      id: 42,
      status: "confirmed",
      lineItems: [
        { sku: "A1", qty: 2, price: 999 },
        { sku: "B7", qty: 1, price: 1499 },
        { sku: "C3", qty: 4, price: 250 },
      ],
    });
  },
  "order 42 does not exist": async () => {
    await db.orders.deleteWhere({ id: 42 });
  },
  "user 123 has a premium subscription": async () => {
    await db.users.insert({ id: 123, plan: "premium" });
  },
};

module.exports = { stateHandlers };
```

**2. Wire the verifier.** Using Pact's provider-verification tooling (illustrated with `pact-js`, but PactFlow/Pact4J/pact-go follow the same shape):

```javascript
// orders-service/test/pact-verify.js
const { Verifier } = require("@pact-foundation/pact");
const { stateHandlers } = require("./pact-provider-states");

module.exports = () =>
  new Verifier({
    provider: "orders-service",
    providerBaseUrl: "http://localhost:4000", // real app, test config
    // Pull pacts from the broker for the right consumer versions
    pactBrokerUrl: process.env.PACT_BROKER_URL,
    pactBrokerToken: process.env.PACT_BROKER_TOKEN,
    consumerVersionSelectors: [
      { mainBranch: true },   // whatever's on checkout-web's main
      { deployedOrReleased: true }, // and whatever's live right now
    ],
    publishVerificationResult: true,
    providerVersion: process.env.GIT_COMMIT,
    stateHandlers,
    // Runs before EVERY interaction, state-agnostic cleanup/setup
    beforeEach: async () => db.reset(),
  }).verifyProvider();
```

**3. Boot the real app before the verifier runs.**

```yaml
# .github/workflows/pact-verify.yml
- name: Start orders-service (test mode)
  run: |
    NODE_ENV=test DATABASE_URL=$TEST_DB_URL node src/server.js &
    npx wait-on http://localhost:4000/health
- name: Verify pacts
  run: node test/pact-verify.js
  env:
    PACT_BROKER_URL: ${{ secrets.PACT_BROKER_URL }}
    PACT_BROKER_TOKEN: ${{ secrets.PACT_BROKER_TOKEN }}
    GIT_COMMIT: ${{ github.sha }}
```

**4. Run on every PR, not just merge to main.** A break should stop a PR from merging, not get discovered after. This is what makes provider verification a *gate*, not a report.

**5. Publish the result back to the broker.** This is what lets `can-i-deploy` (L08) later answer "is it safe for `orders-service@abc123` to go to production given every consumer currently deployed there?" Without publishing, verification is just a local pass/fail with no memory.

**6. Give provider developers a local, fast path.** CI is the gate, but a developer changing `orders-service` locally shouldn't have to push and wait for CI to find out they broke `checkout-web`. Expose the same verifier as an npm script (`npm run pact:verify`) pointed at local pact files or a broker read, so it runs in a couple seconds against the dev's own running instance before they even open a PR.

### Choosing how state gets set up

Not every provider state needs the same setup mechanism. Picking the wrong one is the most common source of flaky or slow verification suites:

| Provider state kind | Setup mechanism | Example | Tradeoff |
|---|---|---|---|
| Data existence/shape | Seed the real test database directly | "order 42 exists with 3 line items" | Fast, exercises real queries; needs migrations kept current in CI |
| Downstream service response | Stub at the network boundary (WireMock, nock, MSW) | "payment gateway approves the charge" | Keeps verification hermetic; must be kept in sync with the real downstream's actual contract (its own pact, ideally) |
| Feature-flagged behavior | Set the flag in the test environment before the request | "new pricing engine is enabled for user 123" | Cheap, but can mask flag-interaction bugs that only show up with multiple flags combined |
| Time-dependent state | Freeze/inject clock (e.g. `sinon.useFakeTimers`) | "subscription renewed within the last 24h" | Necessary for determinism; forgetting this is a top cause of flaky verification |
| Auth/identity | Real token issued by a test-mode auth stub, not a bypass header | "request is from an authenticated premium user" | Slower but catches auth-layer regressions; a bypass header verifies nothing about auth |

A network-boundary stub for the "downstream service response" row above, using `nock`, inside a state handler:

```javascript
// stateHandlers["payment gateway approves the charge"]
nock('https://payments.internal')
  .post('/charge')
  .reply(200, { status: 'approved', chargeId: 'ch_9f81' });
```

## Produce the artifact

The artifact for this lesson is the provider verification test itself, wired into CI, plus its state handlers — the thing that makes L05's recorded pact mean something. Concretely, for the `orders-service` provider and its `checkout-web` consumer from L05:

```
orders-service/
├── src/
│   └── server.js                      # the real app under test
└── test/
    ├── pact-provider-states.js        # state handler registry (above)
    └── pact-verify.js                 # verifier config (above)

.github/workflows/pact-verify.yml      # CI job: boot app, run verifier, publish result
```

Minimal `pact-verify.yml` end to end, assuming a broker (self-hosted or PactFlow) is already reachable — the local-file variant swaps `pactBrokerUrl` for `pactUrls: [path/to/checkout-web-orders-service.json]` and drops publishing:

```yaml
name: Provider Verification — orders-service
on: [pull_request, push]
jobs:
  verify:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env: { POSTGRES_PASSWORD: test }
        ports: ["5432:5432"]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: "20" }
      - run: npm ci
      - name: Migrate test DB
        run: npm run migrate -- --env test
        env: { DATABASE_URL: postgres://postgres:test@localhost:5432/test }
      - name: Start service
        run: |
          NODE_ENV=test DATABASE_URL=postgres://postgres:test@localhost:5432/test \
            node src/server.js &
          npx wait-on http://localhost:4000/health
      - name: Verify consumer pacts
        run: node test/pact-verify.js
        env:
          PACT_BROKER_URL: ${{ secrets.PACT_BROKER_URL }}
          PACT_BROKER_TOKEN: ${{ secrets.PACT_BROKER_TOKEN }}
          GIT_COMMIT: ${{ github.sha }}
```

What "done" looks like: push a commit to `orders-service` that removes a field `checkout-web`'s recorded pact depends on, or that changes a status code from `200` to `204` for the "order exists" state. The workflow above runs, the verifier replays the recorded interaction against the real running app, the response fails the match, the step exits non-zero, and the PR shows a red check with a diff naming exactly which interaction and which field broke — not "some test somewhere failed," but "the `checkout-web` consumer's `GET /orders/42` expectation broke, field `lineItems[].price` was expected as a number, got `undefined`."

## Pitfalls

**State handlers that don't actually change state.** The single most common way teams fake themselves out: a `stateHandlers` entry that logs a message or sets an in-memory flag but never touches the real data layer the app reads from. The request replays, the app's real query returns nothing (because nothing was actually seeded), and you get a false failure — or worse, a false pass because the app's error-handling path happens to coincidentally match what the consumer expected for the empty case. Fix: state handlers must exercise the same persistence layer as the running app, not a shortcut.

**Verifying against a mock of the provider instead of the provider.** Some teams, wanting fast CI, spin up a lightweight stub server that mimics `orders-service`'s routes and verify against *that*. This defeats the entire point — you've turned provider verification back into "does our understanding of our own contract match our understanding of our own contract," which is exactly the tautology CDC exists to avoid. The provider under test must be the real deployable artifact (or as close as `NODE_ENV=test` / an in-memory DB honestly allows).

**Provider state string mismatches.** The consumer wrote `"order 42 exists"`; the provider registered a handler for `"Order 42 Exists"`. Silent skip in some frameworks, hard failure in others — check which your tool does. Treat these strings as an API in their own right: agree on a naming convention (lowercase, present tense, parameterizable) and, where the framework supports it, use parameterized states (`"order {id} exists with {count} line items"`) instead of a combinatorial explosion of literal strings.

**Verifying only the latest consumer pact.** If the broker holds pacts from five different `checkout-web` versions and you only verify the newest, you can silently break a version still deployed in production. `consumerVersionSelectors: [{ deployedOrReleased: true }, { mainBranch: true }]` (or your tool's equivalent) is the fix — verify against what's *actually running*, not just what's newest in git.

**Order-dependent or leaky state handlers.** If interaction A's state handler doesn't clean up after itself and interaction B assumes a clean slate, verification becomes flaky and order-sensitive — passes locally, fails in CI, or vice versa. A `beforeEach` reset (as in the example above) that truly resets to empty/known state before every single interaction is not optional at scale.

**Treating a passing verification as "done forever."** A pact verified today against commit `abc123` says nothing about commit `abc124`. Verification must run on every relevant change — every PR to the provider, and ideally re-run whenever a *new* pact version is published by a consumer, even if the provider hasn't changed. Broker webhooks exist specifically to trigger this re-verification automatically (covered more in L08).

**Confusing "verification passed" with "safe to deploy."** Verification tells you the provider *as of this commit* satisfies the pact *as of this consumer version*. It does not by itself answer "given everything currently deployed to production, is it safe to deploy this provider version right now." That question needs the broker's deployment records plus `can-i-deploy` — the subject of L08. Provider verification is necessary but not sufficient for that decision.

**Skipping states that require expensive setup by faking a happy-path-only handler.** If a provider state needs a genuinely complex fixture (a multi-step saga, a third-party callback), the temptation is to write a handler that "close enough" fakes it. This reintroduces exactly the gap CDC removes. If the state is expensive to construct, that's a signal — either the provider's test seams need improving, or the consumer's interaction is testing something too deep for a contract test and belongs in an integration/e2e test instead (see L07 for where that line sits).

**Letting the verification suite silently grow stale as consumers multiply.** The first consumer's pact is easy — one set of states, one handler file. By the fifth consumer (`checkout-web`, `mobile-app`, `admin-dashboard`, `partner-api`, `fulfillment-service`), state handlers collide, near-duplicate states proliferate (`"order 42 exists"` vs `"order exists with items"` vs `"order 42, confirmed"` — three different consumers describing the same precondition three different ways), and nobody owns cleanup. Left unmanaged, provider verification becomes the thing teams quietly disable rather than untangle. Treat the state-handler registry as a shared artifact with an owner, not a dumping ground — this is the seed of the org-wide governance problem in L10.

**Running verification before the database migration that a new state depends on.** If a consumer's new pact interaction assumes a column or table that a companion PR is adding, and CI runs provider verification before migrations apply (or against a stale schema cache), the failure looks like a contract break when it's actually a sequencing bug in the pipeline. Make sure the "migrate test DB" step in CI genuinely runs before the app boots, every time, not just when someone remembers.

## Terms used

- **Provider verification** — running a consumer's recorded pact interactions against the actual provider codebase (not a stub of it), asserting real responses match recorded expectations.
- **Provider state** — a plain-English label attached to a pact interaction (e.g. `"order 42 exists"`) describing the precondition the provider must be in for that interaction to be meaningful; resolved by a state handler before the request replays.
- **State handler** — provider-side setup code, keyed by provider state string, that arranges real data/stubs so the named precondition is actually true when the recorded request fires.
- **Consumer version selector** — a query against the broker (e.g. "main branch," "currently deployed to production") that determines *which* pact versions get verified, so verification tracks what's actually running, not just the newest commit.
- **Verification result** — the pass/fail outcome of running one provider version against one pact, published back to the broker and later consumed by `can-i-deploy` (L08).
- **Matching rules (recap from L05)** — the type/regex/"any value"/array-shape rules recorded in the pact that let the verifier accept forward-compatible provider responses (extra fields) while still catching real breaks (missing fields, wrong types, wrong status).

## Going deeper

- Provider verification is the half of CDC that makes the "consumer writes the spec" claim credible instead of aspirational — L05's pact is inert data until this lesson's CI job gives it teeth. If you haven't internalized how the mock/interaction pair gets recorded, that context lives in `./L05-consumer-driven-contracts.md`.
- The result this lesson produces — a verified (provider version, pact version) pair, published to the broker — is the raw material `can-i-deploy` queries against. See `./L08-the-broker-and-can-i-deploy.md` for how those results become a deploy gate instead of just a CI report.
- This lesson deliberately sits *between* integration and e2e in the test pyramid: it exercises real provider code (unlike a pure unit test) without needing a real network call to a real running consumer (unlike e2e). The specific staging-environment failure mode this sidesteps — and exactly where the boundary with integration/e2e tests sits — is `./L07-contract-tests-in-the-test-topology.md`.
- For the general vocabulary of what counts as a break in the first place (which is what the verifier's diff is actually checking against), see `./L02-breaking-vs-non-breaking-taxonomy.md`.
- Provider states composing correctly across many consumers, without state-handler sprawl, becomes an org-scale concern once you have more than a couple of consumers per provider — see `./L10-org-wide-contract-governance.md`.
- Outside this guide: the corpus's `../testing-in-ci/_index.md` covers the broader mechanics of gating merges on CI results, which provider verification plugs directly into; `../microservices/_index.md` covers the deployment-independence assumption that makes provider verification necessary in the first place (if provider and consumer always deployed together, you wouldn't need this).
