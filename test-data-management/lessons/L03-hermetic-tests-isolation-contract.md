# L03 — Hermetic Tests and the Isolation Contract

## Intuition

A hermetic test is a sealed vessel. Everything the test needs — inputs, dependencies, starting state — comes in through the vessel wall on purpose, and nothing the test does leaks back out into the room. Run it alone, run it next to a hundred others, run it at 2pm or on Sunday at midnight, run it on your laptop or on a CI runner that's mid-way through someone else's build: the result doesn't move.

Contrast that with the far more common shape: a test that *happens* to pass because it's the only one touching a particular database row, or because it always runs after some other test that conveniently left a customer record lying around, or because nobody's ever run the suite with more than one worker. That test isn't wrong today. It's a loan against tomorrow, and the interest rate is a flaky CI run at 4:58pm on a Friday that nobody can reproduce.

Test data management usually focuses on *how you build* the data (L01, L02). Hermeticity is about *where that data lives* once it exists, and who else can see it. A factory that builds perfectly-shaped orders is still a hermeticity bug if two of those orders get written to the same row.

The isolation contract is the explicit, written-down answer to: "What is this test allowed to assume is exclusively its own, and what must it never assume is exclusively its own?" Most suites never write this down. They discover it the hard way, one intermittent CI failure at a time.

## What's actually happening

"Hermetic" isn't one property — it's a bundle of independent guarantees, each of which can leak on its own. A suite can be perfectly database-isolated and still fail because two tests race on the same TCP port. Break the contract into the dimensions that actually bite in practice:

| Dimension | What "isolated" means | What a leak looks like |
|---|---|---|
| **Process** | No shared in-memory state (module-level caches, singletons, counters) survives between tests | Test B sees a cache warmed by test A; `jest.spyOn` mock from test A still active in test B |
| **Filesystem** | Every test reads/writes its own unique path, never a fixed repo-relative path | Two parallel workers both write `./tmp/output.csv`, one clobbers the other mid-write |
| **Network** | No test depends on reaching a real external endpoint whose state persists across runs | Test hits a shared third-party sandbox account; another CI job's webhook fires mid-test and mutates state |
| **Time / clock** | The system-under-test's notion of "now" is injected, not read live from the OS | Test asserts on `Date.now()` and flakes at a day/DST/timezone boundary |
| **Database** | Rows/keys a test creates are invisible to and non-colliding with every other test | Two tests both insert `email = 'test@example.com'`; second one hits a unique-constraint violation |
| **Concurrency / ordering** | The test's correctness doesn't depend on which order tests run in, or which worker runs them | `describe` block B silently depends on state left behind by `describe` block A; passes serially, fails shuffled |

The unifying failure underneath all six rows is the same thing: **shared mutable state**. Something exists that more than one test can write to, and at least one test's correctness depends on nobody else having written to it recently. Isolation strategies are just different answers to "how do we stop that something from being shared, or stop it from being mutable, or stop it from mattering."

Two failure signatures tell you which kind of leak you have:

- **Cross-test leakage**: fails only when run with other tests, in a particular order, or in parallel. Root cause is almost always process, filesystem, or database state shared *within a single run*.
- **Cross-run leakage**: passes the first time (fresh environment), fails the second time you run the exact same suite against the exact same environment without a reset in between. Root cause is state that outlives a single test run — a persistent shared database, a cache with a TTL, an external sandbox account.

Namespacing is the general-purpose fix for both: instead of preventing sharing, make every piece of data a test creates carry a unique identifier (a run ID, worker ID, or per-test UUID) baked into its key, so collisions become structurally impossible even when the underlying resource *is* shared. Namespacing is cheaper than full isolation (no new container, no new schema) but it only works where the system-under-test doesn't care about the literal value — an email address can be namespaced, a foreign-key relationship generally can't be worked around that way.

**Test isolation levels.** Don't treat "hermetic" as binary. Most suites climb a ladder, and knowing which rung you're on tells you what kind of failure to expect next:

| Level | Guarantee | Typical symptom if you're stuck below it |
|---|---|---|
| L0 — None | Tests share a process, a database, everything; order-dependent by default | Suite only ever runs serially, in one fixed order, by convention nobody wrote down |
| L1 — Process | Module-level state reset between tests; no leaking singletons/mocks | Flakes appear the moment a new test file is added near an existing one, no DB involved |
| L2 — Environment | Filesystem paths, ports, and network calls are unique/stubbed per test | Fine on a single laptop; breaks the first time CI runs two jobs on the same box |
| L3 — Data (namespaced) | DB rows/keys carry a unique identifier; shared schema, no collisions | Fine at low concurrency; unique-constraint violations appear as parallelism increases |
| L4 — Data (transactional/ephemeral) | Each test's writes are fully undone (rollback) or run against a throwaway instance | Solid under parallelism; can still leak across runs if the reset step is skipped or fails silently |
| L5 — Verified parallel-safe | Shuffled order + N workers + back-to-back reruns all pass in CI, continuously | This is the target state, not a one-time achievement — regressions creep back in as the suite grows |

Most teams believe they're at L4 and are actually at L2 or L3 — the gap only shows up under the exact conditions (parallel workers, shuffled order, back-to-back reruns) that the workflow below deliberately forces.

This is a different axis from *database* isolation levels (READ COMMITTED, REPEATABLE READ, SERIALIZABLE) — those govern what one transaction can see of another's uncommitted writes *while both are in flight*, inside a single database engine. Test isolation levels, above, govern whether two *tests* can affect each other's outcome at all, across process, filesystem, network, and database combined. A database at SERIALIZABLE isolation says nothing about whether your test suite is hermetic — you can absolutely write a suite at L0 against a SERIALIZABLE database.

## The workflow

1. **Write the isolation contract down.** One paragraph per dimension (process, filesystem, network, time, database, concurrency) stating what's shared and what's guaranteed unique. If you can't state it, you don't have one — you have a suite that's accidentally hermetic until it isn't.

   Example — the database paragraph of a real isolation contract:

   > **Database.** Every row a test creates carries a unique `runId` (UUID) embedded in its natural key (`email`, `slug`, `sku`). No two tests, workers, or runs may ever collide on a natural key. Tests that only read pre-seeded reference data (currency codes, plan tiers) may share those rows; any test that writes must never assume another row in the table belongs to it.

2. **Inventory every shared resource the suite touches.** Grep for: module-level `let`/`const` holding mutable state, hardcoded ports, hardcoded file paths, hardcoded emails/usernames/IDs in test bodies, `new Date()` / `Date.now()` in assertions, any `fetch`/HTTP client not going through a mock/stub layer, any database connection string pointed at a long-lived instance.

3. **For each shared resource, pick a strategy** — don't default to "give it its own container," that's the most expensive option and often not needed:

   | Resource | Cheapest fix that works | Escalate to this when the cheap fix doesn't hold |
   |---|---|---|
   | In-memory cache/singleton | Reset in `afterEach` | Refactor to be constructed per-test via DI (no true global) |
   | File path | `fs.mkdtempSync()` per test | Per-worker tmp root, cleaned in `afterAll` |
   | Network call | Mock/stub the client (nock, MSW, WireMock) | Contract-test against a recorded fixture; never hit the real endpoint in CI |
   | Clock | Inject a `Clock`/`now()` dependency, fake it per test | Freeze time library (sinon fake timers, `freezegun`) at process level |
   | Database row | Namespace the data (unique key per test) | Transaction-per-test with rollback |
   | Database schema-wide state (sequences, migrations) | N/A — this is inherently shared | Ephemeral container or schema-per-worker (see L04) |

4. **Detect violations by breaking the assumptions that hide them.** A serial, single-worker, always-same-order run is the worst possible environment for finding hermeticity bugs — it's the one environment that maximizes accidental isolation. Instead:
   - Run the suite with a **shuffled/random order** (most runners support `--randomize`/`--seed`).
   - Run it with **N parallel workers** (`--maxWorkers=4` or equivalent) several times.
   - Run it **twice back-to-back against the same persistent environment**, with no reset step between runs, to catch cross-run leakage.
   - If any of the three finds a new failure that serial/single-worker/single-run didn't, you've found a hermeticity bug — not a flaky test to retry, a contract violation to fix.

5. **Fix the leak at its source**, not by adding a retry or a `sleep`. The fix is almost always one of: namespace the data, scope the connection to a transaction that rolls back, or inject the dependency (clock, cache, HTTP client) so the test controls it instead of reaching for ambient global state.

6. **Enforce it in CI**, not just locally. Make shuffled order and parallel workers the *default* CI configuration, not an opt-in nightly job — a hermeticity bug that only shows up in a special "chaos" run will get deprioritized forever. Where you can, fail the build on unexpected network egress (tools like `nock.disableNetConnect()` at the top of the whole suite turn "an external call happened" from a silent flake into a hard failure with a stack trace pointing at the offending test).

   ```jsonc
   // jest.config.js — make the detector part of the default run, not a special mode
   module.exports = {
     maxWorkers: 4,          // force real parallelism every CI run
     testSequencer: './random-sequencer.js',  // shuffle order every run
     // ...
   };
   ```

   ```python
   # pytest.ini — same idea via pytest-xdist + pytest-randomly
   [pytest]
   addopts = -n 4 -p randomly
   ```

   The point isn't the specific flags — it's that "run parallel and shuffled" moves from something a curious engineer does once a quarter to something that gates every merge.

Not every suite needs L5. A handful of slow, deliberately serial smoke tests that always run alone in a dedicated CI stage don't need transactional rollback or namespacing — the cost of building that infrastructure only pays for itself once the suite is large enough, or run often enough in parallel, that leakage becomes a recurring tax. The judgment call is scope, not principle: decide *which* suites need to reach L4/L5 before investing, rather than either skipping isolation everywhere or gold-plating a ten-test smoke suite that will never run in parallel.

## Produce the artifact

**Part A — the hermeticity checklist.** Run this against a real integration suite (pick the one most likely to be sharing a database — an "orders," "billing," or "accounts" integration suite is usually the fastest hit).

```
HERMETICITY CHECKLIST — run against: <suite name>

[ ] PROCESS — grep for module-level `let`/`var`/mutable singletons.
    Found: ________________________________
    Reset between tests (afterEach) or refactored to per-test construction? Y/N

[ ] FILESYSTEM — grep for string literals ending in a file extension, or
    fs.writeFile/createWriteStream calls, outside of a tmp-dir helper.
    Found: ________________________________
    All writes go through fs.mkdtemp or equivalent unique path? Y/N

[ ] NETWORK — grep for fetch/axios/http.request not passing through a
    mock/stub layer. Confirm disableNetConnect (or equivalent) is active.
    Found: ________________________________
    Real network calls possible during test run? Y/N

[ ] TIME — grep for `new Date()` / `Date.now()` in both test files AND
    the code paths they exercise.
    Found: ________________________________
    Clock is injectable/fakeable, not read live from the OS? Y/N

[ ] DATABASE — grep for string/number literals used as primary-key-ish
    values (emails, usernames, order IDs, SKUs) in test bodies.
    Found: ________________________________
    Every literal is either namespaced (unique per test) or the test
    runs inside a transaction that's rolled back? Y/N

[ ] CONCURRENCY — run suite 3x: (a) shuffled order, (b) 4 parallel
    workers, (c) twice back-to-back with no reset between runs.
    (a) new failures? Y/N   (b) new failures? Y/N   (c) new failures? Y/N

VERDICT: PASS only if every Y/N above resolves to "isolated."
```

**Part B — the concrete fix.** A realistic finding from running this checklist against an "orders" integration suite:

Before — passes serially, fails under `--maxWorkers=4` with an intermittent unique-constraint violation, and fails on the second consecutive run against a shared CI database:

```ts
// orders.integration.test.ts (LEAKY)
let pool: Pool;

beforeAll(async () => {
  pool = new Pool({ connectionString: process.env.DATABASE_URL });
});

test('creates an order for a new customer', async () => {
  const email = 'test@example.com';           // fixed literal — shared across
  await pool.query(                            // every worker and every run
    'INSERT INTO customers (email) VALUES ($1)', [email]
  );
  const order = await createOrder(pool, { email, sku: 'WIDGET-1' });
  expect(order.status).toBe('pending');
});
```

```mermaid
sequenceDiagram
    participant W1 as Worker 1 (test)
    participant W2 as Worker 2 (test)
    participant DB as Shared Postgres

    W1->>DB: INSERT customers, email test@example.com
    DB-->>W1: OK, row created
    W2->>DB: INSERT customers, email test@example.com
    DB-->>W2: ERROR, unique constraint violation
    Note over W1,W2: Both workers ran the exact same literal,<br/>only race timing decides which one fails
```
*Two parallel workers racing on the same fixed literal — the collision is structural, not flaky.*

Diagnosis: two leaks stacked on top of each other. (1) The email is a fixed literal, so any two tests — or any two parallel workers, or the same test on a second run — collide on the `customers.email` unique constraint. (2) There's no teardown, so rows accumulate in a shared database across runs, which is *also* why re-running locally against the same Postgres instance starts failing after the first pass.

Fix — namespace the data with a per-test run ID, and scope the connection to a transaction that's rolled back so nothing persists past the test:

```ts
// orders.integration.test.ts (HERMETIC)
import { randomUUID } from 'crypto';

let pool: Pool;
let client: PoolClient;

beforeAll(async () => {
  pool = new Pool({ connectionString: process.env.DATABASE_URL });
});

beforeEach(async () => {
  client = await pool.connect();
  await client.query('BEGIN');                 // isolate this test's writes
});

afterEach(async () => {
  await client.query('ROLLBACK');               // undo everything, every time
  client.release();
});

test('creates an order for a new customer', async () => {
  const runId = randomUUID();
  const email = `test-${runId}@example.com`;    // unique per test, worker, run
  await client.query(
    'INSERT INTO customers (email) VALUES ($1)', [email]
  );
  const order = await createOrder(client, { email, sku: `WIDGET-${runId}` });
  expect(order.status).toBe('pending');
});
```

Note the second, easy-to-miss change: `createOrder(client, ...)` instead of `createOrder(pool, ...)`. If the code-under-test grabs its own connection from the pool instead of using the one the test opened, the transaction-rollback trick silently does nothing — the app writes on a different connection outside the test's transaction, and `ROLLBACK` has nothing to undo. This is the single most common reason "we added rollback and it's still flaky" tickets exist. The fix requires the app code to accept an injected connection/client (dependency injection), which is a deeper change than the test file alone — flag it, don't paper over it with a `TRUNCATE` in `afterAll` that only cleans up between *files*, not between *tests in the same file*.

Run the checklist's parallel + shuffled + back-to-back sequence again after the fix; all three should now come back clean.

## Pitfalls

- **The green-build lottery.** Suite passes 100% of the time serially, in a fixed order, single worker — and flakes 1-in-20 under `--randomize` or `--maxWorkers>1`. Retrying the flaky run "fixes" the build, not the bug. The lottery keeps paying out until a release depends on the unlucky run.
- **"Works on my machine" cross-run leakage.** Passes against a fresh local database, fails the second time you run it without recreating the DB. Almost always a missing teardown or a `beforeAll`-only seed that isn't idempotent (see L05).
- **Leaky mocks.** `jest.spyOn`/`unittest.mock.patch` applied without a matching restore bleeds into the next test in the same file — that test now silently runs against a stubbed dependency it never asked for.
- **Fixed ports for embedded servers.** A test spins up `app.listen(3000)` for an in-process HTTP server; two parallel workers both grab port 3000, one fails with `EADDRINUSE`. Use port 0 (OS-assigned) or a worker-derived port.
- **Wall-clock coupling.** Assertions built on `new Date()` at test time vs. `Date.now()` inside the code under test — usually fine, occasionally flakes exactly at midnight, month-end, or a DST transition, and is nearly impossible to reproduce on demand.
- **Sequential-ID assumptions.** A test asserts `order.id === 1`, implicitly assuming an empty table and first-to-run status. Breaks the instant another test (or a parallel worker) inserts first.
- **Rollback-that-isn't.** Cleanup lives in `afterAll` (once per file) instead of `afterEach` (once per test) — tests within the same file still see each other's leftover rows, only cross-*file* pollution is prevented.
- **Shared external sandboxes.** Two CI jobs (different PRs, same repo) both point at one shared Stripe/Twilio/SendGrid test account. They race on the same customer ID or webhook and produce failures that look like application bugs but are actually two unrelated builds stepping on each other.
- **Fixture object mutated in place.** A `beforeAll` builds one fixture object and hands the same reference to every test in the `describe` block; one test mutates a nested field, subsequent tests silently see the mutated version. Looks like shared setup, is actually shared mutable state.
- **CI retry-on-flake as policy.** Auto-retrying failed tests up to N times is sometimes a legitimate hedge against genuinely flaky infrastructure, but when it's used to paper over reproducible hermeticity violations, it converts a fixable bug into permanent, growing CI cost and a suite nobody trusts.
- **Environment variable bleed.** A test sets `process.env.FEATURE_X = 'true'` to exercise a branch and never restores it; every test that runs afterward in the same process inherits the mutated flag. Looks like an unrelated test's logic bug until someone diffs `process.env` before and after.
- **Shared snapshot/golden files as scratch space.** A test writes its actual output to the same path a snapshot-comparison step reads from (see L08), and a second test overwrites it mid-comparison. The fix is the same namespacing principle as everything else here, but it's easy to miss because "snapshot" sounds read-only until you notice the test suite is also the thing writing it.

## Terms used

- **Hermetic test** — a test whose outcome depends only on inputs it explicitly controls, and which has no observable effect outside itself.
- **Isolation contract** — the explicit statement of what a test suite guarantees is exclusive-to-a-test vs. shared, across process, filesystem, network, time, database, and concurrency dimensions.
- **Shared mutable state** — any resource more than one test can write to, where at least one test's correctness assumes recent writes by others didn't happen.
- **Namespacing** — making test data collision-proof by embedding a unique identifier (test ID, worker ID, run ID) into keys/values instead of eliminating sharing outright.
- **Transactional rollback** — wrapping a test's database writes in a transaction that's rolled back at teardown, so nothing persists; requires the code-under-test to use the same connection as the test.
- **Cross-test leakage** — a failure that only appears when tests run alongside others, in a specific order, or in parallel.
- **Cross-run leakage** — a failure that only appears on a second or later run against the same persistent environment, absent an intervening reset.
- **Test pollution** — the general term for state left behind by one test corrupting the inputs or environment of another.
- **Flaky test** — a test whose pass/fail outcome is nondeterministic given the same code; hermeticity violations are one of the most common root causes.
- **Parallel-safe / shardable** — a suite designed so that splitting it across multiple workers or machines produces identical results to running it serially.
- **Network egress blocking** — actively preventing real outbound network calls during a test run (e.g., `nock.disableNetConnect()`) so an accidental live call fails loudly instead of silently succeeding or timing out.
- **Ephemeral environment** — infrastructure (container, schema, namespace) created fresh for a test run and destroyed after, guaranteeing no cross-run state survives by construction.
- **Test isolation level** — the rung on the L0–L5 ladder above; a graded, not binary, measure of how thoroughly tests are prevented from affecting each other. Distinct from database transaction isolation levels (READ COMMITTED, SERIALIZABLE, etc.), which govern visibility of in-flight writes within one database engine, not whether two tests can influence one another.
- **Test sharding** — splitting a suite across multiple machines/workers to run in parallel for speed; the practice that most directly exposes hermeticity gaps, since sharding assumes L4/L5 isolation to produce trustworthy results.
- **Correlation ID / run ID** — the unique identifier (often a UUID) generated per test or per run and threaded through every piece of data that test creates, making namespacing possible.

## Going deeper

Sibling lessons in this guide:
- [[L01 — Test Data as a Controlled Variable]] → `./L01-test-data-as-a-controlled-variable.md` — why data-caused failures need to be separated from code-caused failures before isolation even becomes legible as a category of bug.
- [[L02 — Factories, Builders, and a Shared Test-Data Toolkit]] → `./L02-factories-builders-shared-toolkit.md` — the construction layer; a factory that doesn't namespace its output is a hermeticity bug wearing a convenience-tool costume.
- [[L04 — Resetting Database State Between Tests]] → `./L04-resetting-database-state-between-tests.md` — the deep dive on transactional rollback vs. truncate-between-tests vs. ephemeral containers vs. snapshot/restore that this lesson only sketches.
- [[L05 — Seeding Known-Good Baselines]] → `./L05-seeding-known-good-baselines.md` — idempotent seeding is what makes the "run twice back-to-back" hermeticity check even possible to pass.
- [[L09 — Test Data Across Environments]] → `./L09-test-data-across-environments.md` — the isolation contract has to hold differently (and often more loosely) once you leave a single CI run for shared staging/demo environments.

Existing corpus guides worth cross-linking:
- `../testing-strategy/_index.md` — where hermeticity fits in the broader test-pyramid/strategy conversation.
- `../integration-e2e-testing/_index.md` — integration and e2e suites are where isolation contracts get stress-tested hardest, since they're the layer most likely to touch real shared infrastructure.
- `../testing-in-ci/_index.md` — parallelism, sharding, and shuffled-order execution are CI configuration decisions, not just test-code decisions.
- `../environments/_index.md` — the boundary between "isolated per test" and "isolated per environment" is where a lot of hermeticity discussions actually live.
- `../docker/_index.md` — ephemeral containers are the heaviest-weight (and most reliable) isolation strategy for database/process isolation; know when it's worth the cost.
- `../database-internals/_index.md` and `../relational-databases/_index.md` — understanding transaction isolation levels and locking is a prerequisite for reasoning correctly about whether a rollback-based strategy is actually safe under parallel load.
- `../cicd-pipelines/_index.md` — enforcing shuffled/parallel-by-default execution is a pipeline configuration change, and belongs in the same conversation as build caching and job matrix design.
