# L04 — Resetting Database State Between Tests

## Intuition

Every integration test that touches a real database makes a promise: "I will tell you what's broken in your code." The moment two tests can see each other's leftover rows, that promise breaks, and the test suite starts telling you what's broken in your *test order* instead. You've felt this if you've ever re-run a single failing test in isolation and watched it pass — that's not a flaky test, that's a test with an undisclosed dependency on whatever ran before it.

Resetting database state is the plumbing that makes "each test starts from zero" actually true. It sounds like a solved problem — "just wrap it in a transaction and roll back" — and often it is. But the four common techniques (transactional rollback, truncate-between-tests, ephemeral containers, snapshot/restore) sit on a real trade-off curve between speed, isolation strength, and how close the test environment is to production reality. Picking the wrong one for your situation either burns 20 minutes of CI time a day or lets a whole class of bugs (triggers, cross-connection visibility, migration drift) sail through green.

Think of it like resetting a hotel room between guests. Transactional rollback is "the guest never actually touched anything — we just pretended and reset the key." Truncate-between-tests is "housekeeping empties every drawer after checkout." Ephemeral containers are "we tear down the whole room and build a new one." Snapshot/restore is "we keep a pristine reference room in storage and clone it." All four leave you a clean room; they differ wildly in cost and in what they let the guest get away with while inside.

## What's actually happening

Under the hood, "reset the database" is really answering one question repeated four different ways: **at what layer do we intervene to erase the effects of the last test, and what does that layer cost us?**

**Transactional rollback** intervenes at the layer the database already gives you for free: the transaction. Before each test, you `BEGIN`; the test runs its inserts, updates, and queries inside that open transaction; when the test ends (pass or fail), you `ROLLBACK`. The database throws away every write as if it never happened. This is essentially free — rollback is O(log of the transaction), not O(size of the database) — and it composes with the database's own MVCC machinery, so you get correctness guarantees you didn't have to write.

The catch is that a transaction is invisible to *other connections* until it commits. If the code under test opens its own connection (a background worker, a second service, a browser driving your app over HTTP against a real server process), that code cannot see the test's uncommitted writes, and the test hangs or fails with "row not found." This is the single most common reason teams abandon rollback wrapping for a slice of their suite — not because it's flawed, but because their system-under-test doesn't share a connection/transaction with the test harness.

**Truncate-between-tests** intervenes at the layer above the transaction: after each test *commits* its work for real, you truncate (or delete-all-from) every table before the next test starts. This is why it pairs so naturally with multi-connection tests — the test's writes are genuinely committed, so any process can see them, and cleanup happens as a separate step afterward. The cost is that `TRUNCATE` (or `DELETE FROM`) is proportional to what accumulated, you have to get the table order right to satisfy foreign keys (or defer constraint checks), and identity/sequence columns may or may not reset depending on whether you used `TRUNCATE ... RESTART IDENTITY` or a plain `DELETE`.

**Ephemeral containers** intervene at the layer above the schema entirely: instead of cleaning rows inside a database, you throw away the whole database process and start a fresh one, typically via testcontainers (or docker-compose down/up, or a fresh SQLite file). This gives you the strongest isolation available short of separate machines — no leaked rows, no leaked sequences, no leaked session state, no leaked extensions or triggers installed by a previous test run — at the cost of container startup time, which for Postgres is commonly 1-3 seconds cold and image-pull time if the layer cache is cold.

**Snapshot/restore** intervenes at the storage layer: you take a filesystem- or database-level snapshot of a known-good state (a ZFS/LVM snapshot, a `pg_dump`/`pg_restore` cycle, a Docker volume snapshot, or a database-native mechanism like Postgres `CREATE DATABASE ... TEMPLATE`) and restore it between runs — sometimes between every test, more often between test files or suites. This buys you container-level isolation without full container-recreation cost, because restoring a snapshot is usually faster than reinitializing a database from empty and rerunning migrations.

The trade-off underneath all four: **speed, isolation, and realism pull against each other.** Rollback is fastest and gives per-test isolation but sacrifices realism (single-connection assumption, no chance to test what actually happens on commit — triggers that fire `AFTER COMMIT`, replication, notify/listen). Truncate is realistic (real commits) but slower and only as isolated as your truncate script is thorough. Containers are maximally realistic and isolated but slow, so they get used per-*suite* not per-*test*. Snapshot/restore tries to buy back some of the speed containers cost while keeping most of the realism.

| Technique | Speed (typical) | Isolation strength | Realism | Multi-connection safe? |
|---|---|---|---|---|
| Transactional rollback | ~1-5ms/test | Very high (nothing escapes) | Low-medium (uncommitted, single-connection) | No |
| Truncate-between-tests | ~10-100ms/test | High if truncate list is complete | High (real commits) | Yes |
| Ephemeral containers (per suite) | seconds per container | Very high (fresh process) | Very high | Yes |
| Snapshot/restore | tens of ms to ~1s | Very high | Very high | Yes |

## The workflow

1. **Classify the test, not the suite.** Decide per test-file (or per test-tag) whether the code under test opens its own DB connection outside the harness's control. If it always shares the harness's connection, rollback is available. If it spawns a real server process, a background job runner, or drives the app over HTTP, rollback is off the table for that slice — you need truncate, containers, or snapshot/restore.

2. **Default to transactional rollback wherever it's legal.** It's the cheapest option by a wide margin, so make it the default and only escalate for tests that specifically need commit-visible, multi-connection behavior. A typical wrapper:

```python
# pytest fixture, SQLAlchemy-style
import pytest
from sqlalchemy import create_engine
from myapp.db import Session

@pytest.fixture
def db_session():
    engine = create_engine(TEST_DATABASE_URL)
    connection = engine.connect()
    transaction = connection.begin()
    session = Session(bind=connection)

    # nested SAVEPOINT so code under test can call session.commit()
    # without actually releasing the outer transaction
    nested = connection.begin_nested()

    @sqlalchemy.event.listens_for(session, "after_transaction_end")
    def restart_savepoint(sess, trans):
        nonlocal nested
        if not nested.is_active:
            nested = connection.begin_nested()

    yield session

    session.close()
    transaction.rollback()
    connection.close()
```

The nested-SAVEPOINT trick matters: application code that calls `commit()` internally (very common — repositories, unit-of-work patterns) would otherwise end the outer transaction early and defeat the wrapper. Re-opening a SAVEPOINT after every inner commit keeps the outer rollback boundary intact no matter how many times the code under test "commits."

3. **For tests that need real commits, use truncate-between-tests with an explicit, dependency-ordered table list — or defer constraints.**

```sql
-- Option A: order matters (children before parents)
TRUNCATE TABLE order_items, orders, payments, customers RESTART IDENTITY CASCADE;

-- Option B: let CASCADE handle FK order for you (Postgres)
TRUNCATE TABLE customers RESTART IDENTITY CASCADE;
```

`RESTART IDENTITY` matters if any test or assertion depends on predictable IDs (e.g., "the first customer inserted has id 1"); without it, sequences keep climbing across the whole run and IDs become test-order-dependent, which is its own hidden coupling. Run this in a `beforeEach`/`setup` hook, not `afterEach` — cleaning up *before* the next test (rather than after the current one) means a test that dies mid-assertion (before its own teardown runs) doesn't leave the database dirty for the one after it.

4. **For suite-level isolation, spin up one ephemeral container per test file or per worker process, not per test.** Testcontainers example:

```python
from testcontainers.postgres import PostgresContainer

@pytest.fixture(scope="session")
def postgres_container():
    with PostgresContainer("postgres:16-alpine") as pg:
        run_migrations(pg.get_connection_url())
        yield pg

@pytest.fixture(scope="function")
def clean_db(postgres_container):
    # truncate here, container itself stays up for the whole session
    truncate_all_tables(postgres_container.get_connection_url())
    yield postgres_container
```

Note the composition: the container gives you process-level isolation from *other test runs* (nothing on the host, no port clashes, no state left by a previous CI job), while truncate still handles per-test cleanliness *within* that container. Containers and truncate aren't competitors — containers usually wrap one of the other three techniques inside them.

5. **For faster reset-to-known-state than truncate+reseed, use snapshot/restore, most simply via Postgres's `CREATE DATABASE ... TEMPLATE`.**

```sql
-- one-time: build a fully migrated + seeded template
CREATE DATABASE app_test_template WITH TEMPLATE app_test_seeded;

-- per test file: clone the template near-instantly (Postgres copies at file level)
DROP DATABASE IF EXISTS app_test_worker_3;
CREATE DATABASE app_test_worker_3 TEMPLATE app_test_template;
```

This sidesteps re-running migrations and seed scripts for every parallel worker — you migrate and seed once, then clone. It's the technique of choice when migrations are slow (hundreds of them) or seeding is expensive, and you're running many parallel workers that each need a full, independent, pre-seeded database.

6. **Handle parallel workers explicitly — they change the calculus.** A single shared database with N parallel test workers means truncate-between-tests on worker A can wipe rows worker B is mid-assertion on. Two common fixes: give each worker its own database (`app_test_worker_0`, `app_test_worker_1`, ...), cloned cheaply via `CREATE DATABASE ... TEMPLATE` (step 5) so you're not re-running migrations N times; or keep one shared database but make rollback the default, since per-transaction isolation means workers never see each other's uncommitted writes in the first place. This is the point where "which technique" and "how do we parallelize CI" stop being separate decisions — pick the reset strategy with parallelism already in view, not as an afterthought once the suite is slow.

7. **Measure, don't guess.** Time the suite before and after any change to the reset strategy. The artifact for this lesson requires exactly this number — teams routinely assume containers are "obviously slower" or rollback is "obviously fine" without ever putting a stopwatch on it, and get surprised in both directions (rollback wrappers with a badly-implemented SAVEPOINT nesting can be *slower* than truncate; naively-scoped containers, one per test instead of one per file, can turn a 40-second suite into an 8-minute one).

**Quick decision guide:**

| If... | Use |
|---|---|
| Test and app-under-test share one connection/transaction | Transactional rollback |
| App-under-test opens its own connection or runs as a separate process | Truncate-between-tests |
| You need a fresh database engine per test file (extensions, triggers, replication behavior) | Ephemeral container, scoped per file/session |
| Migrations or seed data are slow and you're running many parallel workers | Snapshot/restore via template database |
| You're testing the reset mechanism itself, or a migration | Ephemeral container (nothing else gives you a truly blank engine) |

## Produce the artifact

**The deliverable:** a short decision doc plus the implementation, with a measured before/after runtime for one real integration suite.

**Step 1 — Decision doc (keep it to half a page, this can live as an ADR, see `design-docs-adrs`):**

```markdown
# ADR: Database reset strategy for `orders-service` integration suite

## Context
72 integration tests hit a real Postgres instance. Tests were sharing state:
3 flaky tests traced to leftover rows from `test_create_order` bleeding into
`test_list_orders_pagination`. No test opens its own DB connection outside
the shared test session — the app-under-test and the test harness use the
same connection pool in-process.

## Decision
Use transactional rollback (SAVEPOINT-nested) as the default for all 72
tests. No test in this suite currently needs multi-connection visibility;
if a future test needs to exercise a background worker in a separate
process, it gets tagged `@pytest.mark.needs_commit` and moved to a
truncate-based fixture instead.

## Consequences
- Suite runtime measured before/after (see below).
- New constraint: application code must not call session.commit() in a
  way that assumes it's terminal — verified via the SAVEPOINT-restart
  listener, tested explicitly in test_db_fixture_isolation.py.
- If we later split orders-service's worker into its own process for
  local dev, this suite's fixture will need to move to truncate or
  containers for the affected subset.

## Alternatives considered
- Truncate-between-tests: rejected as default (no multi-connection need
  yet, and it's ~15x slower per test here — see measurement below);
  kept available as an opt-in fixture for future multi-connection tests.
- Ephemeral containers per test: rejected, container startup (~1.8s)
  dwarfs the ~50ms average test runtime; used at suite level only
  (one container for the whole pytest session).
```

**Step 2 — Implementation**: the SAVEPOINT-nested pytest fixture from step 2 of the workflow above, wired into `conftest.py`, replacing whatever ad hoc cleanup existed before (commonly a hand-rolled `afterEach: db.query('DELETE FROM ...')` per table, which is what truncate-without-ordering usually degrades into).

**Step 3 — Measurement.** Run the suite 3 times before the change and 3 times after, report median wall-clock:

```
Before (per-test manual DELETE cleanup, 72 tests):
  run 1: 41.2s   run 2: 39.8s   run 3: 40.5s   median: 40.5s

After (transactional rollback, SAVEPOINT-nested, 72 tests):
  run 1: 4.1s    run 2: 3.9s    run 3: 4.0s    median: 4.0s

Result: 10.1x faster suite, zero cross-test flakiness in 50 consecutive
CI runs post-change (previously ~3 flaky failures per 50 runs).
```

Ship the ADR and the fixture together, and keep the flakiness count — "isolation" is a claim you back with a run count, not an assertion.

## Pitfalls

- **Rollback + multi-connection code = silent hangs or ghost failures.** If the app-under-test spawns its own connection (common with background job frameworks, or any test that goes over HTTP to a live server process), it cannot see the test transaction's uncommitted writes. Symptom: "row not found" or the test hangs waiting on a lock the outer transaction holds. Fix by identifying these tests and moving them to truncate or containers — don't try to force rollback to work here.

- **Forgetting nested SAVEPOINTs when application code calls `commit()` internally.** Without the SAVEPOINT-restart listener, the first `session.commit()` inside the code under test ends your outer transaction, and the "rollback" at teardown does nothing — the writes are already permanent. This is the most common way rollback wrapping silently stops working after looking fine for months (it works until some new code path calls commit, and then it quietly leaks).

- **Truncate lists that go stale.** A new table gets added to the schema, nobody adds it to the truncate list, and now that table accumulates rows across the whole test run. This bites hardest with junction/join tables that are easy to forget. Mitigate by generating the truncate list dynamically from the schema (`information_schema.tables`) rather than hand-maintaining a literal list.

- **Sequence/identity drift breaking ID-based assertions.** `DELETE FROM` (unlike `TRUNCATE ... RESTART IDENTITY`) does not reset auto-increment counters, so `assert new_id == 1` passes in isolation and fails the moment the test runs after any other test that inserted a row. This is a case of a "data-caused failure" masquerading as a code bug (see L01) — the fix is either resetting identities or (better) never asserting on a specific ID value at all.

- **One container per test instead of per suite.** Container startup (roughly 1-3s for Postgres, longer cold) is fine amortized across a whole test file's worth of tests, catastrophic per individual test. If your CI suddenly takes 10x longer after adopting testcontainers, check the fixture scope first — this is almost always a `scope="function"` that should be `scope="session"` or `scope="module"`.

- **Snapshot/restore skipping migrations silently.** A template database built once at the start of a long-lived CI cache can drift from `HEAD` if new migrations land and nobody rebuilds the template. Tests then pass against a schema that no longer matches production. Rebuild the template as part of the same CI step that runs migrations, not as a separately cached artifact with its own lifecycle.

- **Confusing "fast" with "isolated."** Rollback is fast *and* isolated for single-connection tests, but teams sometimes reach for it as a default without checking the single-connection assumption, then spend a day debugging why 3 tests intermittently fail only in CI (where the app runs as a subprocess) but never locally (where it happened to share a connection in-process).

- **Not measuring at all.** "We switched to containers, it feels slower" is not a decision-quality input. Put a number on it — before/after wall-clock, plus a flakiness count over N runs — every time you change reset strategy, because the right answer differs by codebase and intuition about database internals is unreliable even for experienced engineers.

- **Parallel workers stepping on each other's truncate.** Running truncate-between-tests against a single shared database with 8 parallel CI workers means worker 3's cleanup can delete rows worker 5 just inserted a millisecond ago. The failure looks exactly like a race condition in application code, and teams have burned days debugging "flaky" production logic that was actually a test-infrastructure collision. The fix is structural (one database per worker, or a reset strategy that doesn't touch other workers' data), not a retry or a sleep.

- **Assuming `AFTER COMMIT` triggers or `LISTEN/NOTIFY` will fire under rollback.** Some database features (Postgres `NOTIFY`, event triggers scoped to commit, some ORM "after commit" hooks) only fire on an actual `COMMIT`, never on a transaction that gets rolled back. A rollback-wrapped test suite will never exercise this code path at all — it'll look covered (the test "passes") while silently testing nothing about the commit-triggered behavior. If that behavior matters, it needs a truncate- or container-based test specifically, not just broader rollback coverage.

## Terms used

- **Transaction**: a unit of database work that's atomic — either every write in it takes effect (`COMMIT`) or none do (`ROLLBACK`).
- **Rollback**: discarding all writes made inside an open, uncommitted transaction.
- **SAVEPOINT**: a named point inside a transaction you can partially roll back to, without undoing the whole outer transaction. Used here to let application code call "commit" without actually ending the test's outer transaction.
- **Truncate**: a DDL/DML operation (`TRUNCATE TABLE` or `DELETE FROM`) that removes all rows from a table, faster and less logged than row-by-row delete in most databases.
- **`RESTART IDENTITY`**: a Postgres `TRUNCATE` modifier that resets auto-increment sequence counters back to their start value, so the next inserted row gets id 1 again.
- **Ephemeral container**: a Docker (or similar) container spun up fresh for a test run and discarded afterward, giving process-level isolation.
- **Testcontainers**: a library (Java, Python, Node, Go, etc.) that manages the lifecycle of ephemeral Docker containers from inside test code — start, wait-for-ready, connection string, teardown.
- **Snapshot/restore**: capturing a point-in-time copy of database (or filesystem) state and restoring it later, faster than rebuilding that state from scratch.
- **`CREATE DATABASE ... TEMPLATE`**: a Postgres-specific fast-clone mechanism that copies an existing database's files rather than re-running schema and seed scripts.
- **MVCC (multi-version concurrency control)**: the mechanism most relational databases use to let concurrent transactions see consistent snapshots of data without blocking each other; it's what makes uncommitted writes invisible to other connections.
- **Flaky test**: a test that passes or fails nondeterministically without code changes, frequently caused by shared/leaked state rather than by the code under test.
- **Fixture**: in test frameworks (pytest, Jest, etc.), a reusable setup/teardown unit that tests declare a dependency on.

## Going deeper

- `hermetic-tests-isolation-contract` (L03 in this guide) — the isolation contract this lesson implements one specific piece of; read it first if "hermetic" isn't already a load-bearing term for you.
- `seeding-known-good-baselines` (L05 in this guide) — once you can reliably reset to *empty*, the next problem is reliably resetting to a *known non-empty* state; this lesson is the prerequisite.
- [[relational-databases]] — for the underlying transaction/MVCC mechanics that make rollback cheap and truncate/DELETE expensive.
- [[database-internals]] — if you want to understand *why* TRUNCATE is faster than DELETE at the storage-engine level (it deallocates pages rather than logging row-by-row removals).
- [[docker]] — container lifecycle basics underpin the testcontainers approach; useful if you've never managed container startup/teardown programmatically before.
- [[testing-in-ci]] — reset-strategy choices interact directly with CI parallelism (each parallel worker typically needs its own isolated database or template clone).
- [[integration-e2e-testing]] — the broader category of tests this lesson serves; this lesson is the "how do I not go insane running these repeatedly" plumbing underneath that broader practice.
- [[design-docs-adrs]] — for the ADR format used in the artifact section; worth reading if half-page decision docs aren't already a habit.
- Postgres docs on `CREATE DATABASE ... TEMPLATE` and `TRUNCATE ... RESTART IDENTITY CASCADE` for the exact semantics referenced in the workflow section above.
- The testcontainers project docs (per-language) for container lifecycle, wait strategies, and reused-container patterns across a test session.
