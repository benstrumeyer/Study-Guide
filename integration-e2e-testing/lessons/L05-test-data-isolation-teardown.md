# L05 — Test Data, Isolation, and Teardown

> **Shared mutable state is a slow poison**: the moment two tests write to the same database rows, one will eventually corrupt the other's assumptions — and the failure will look like a logic bug when it is actually a housekeeping failure.

**Tier:** Intermediate  ·  **Lesson handle:** A chosen isolation strategy justified against your Rung-4 dependency, a factory/builder sketch for one core entity, and one realistic order-dependent failure with the exact point in the isolation design that prevents it.

---

## Intuition

Imagine a teaching hospital where every surgical resident practices on the same training mannequin. The first resident leaves a scalpel inside the cavity. The second resident opens the chest to practice a different procedure, finds the scalpel, and the simulation crashes before they even start. Was the second resident wrong? No. Did they make a mistake? No. The mannequin was dirty when they picked it up.

Now imagine the hospital bought a separate sealed glovebox for each resident. They wheel it in, use it, wheel it back out. Whatever mess they made is sealed inside. The next resident gets a fresh, factory-reset glovebox. Every simulation runs against a known starting condition.

That is the entire game of test data isolation. Not "write less state." Not "reorder the tests so the clean-up test runs first." Give each test a glovebox — or at least guarantee someone wipes down the shared bench before the next experimenter sits down.

The interesting engineering question is not whether to isolate. It is which glovebox design you can afford. Some gloveboxes cost almost nothing but have a small blind spot. Others cost real time but handle every case. Rung 5 is about understanding each option, recognising which one your stack and your Rung-4 container setup make natural, and then building the tooling — factories, builders, teardown hooks — that makes isolation automatic and invisible to the test author.

---

## What's actually happening

### The order-dependent test: your canary

You will know you have a state-isolation problem before you know what it is. The tell is a specific, unmistakable pattern:

- A test passes when run alone (`pytest path/to/test_foo.py::test_specific_thing`) but fails when run as part of the full suite.
- Or the suite passes on the first run after a clean database but fails on the second run without any code changes.
- Or it fails intermittently depending on which tests ran before it, and the failure moves around when you reorder the file.

Developers who encounter this for the first time almost always look for a logic bug. They stare at the assertion. They add logging. They wonder if there is a timing issue. They may add a retry. None of that works, because the problem is not in the test logic. The problem is that the database — or the file system, or the message queue, or the in-memory cache — is carrying forward residue from a previous test.

An order-dependent test is almost never a logic bug. It is a housekeeping failure. The fix belongs at the isolation layer, not inside the test body.

The reason this matters enough to be its own rung is that the wrong fix — reordering tests, adding retries, adding `sleep`, commenting out "conflicting" tests — makes the problem worse over time. Every workaround creates a new hidden dependency. Eventually the suite becomes so fragile that people stop trusting red builds, and when people stop trusting red builds, the test suite has failed at its only job.

### What counts as leaked state

Leaked state is any side effect a test leaves in a shared resource that a subsequent test can observe. The obvious example is a row in a shared database, but the category is broader:

- **Database rows**: a test creates a user with email `alice@example.com`. The next test tries to create a user with the same email and fails on a uniqueness constraint.
- **Counters and sequences**: a test reads an auto-increment ID expecting it to be 1, but a previous test already incremented it to 47.
- **Files on disk**: a test writes a temp file and does not delete it; another test checks whether the file exists.
- **In-process caches**: a module-level cache is warm with stale data from an earlier test.
- **Environment variables**: a test sets `FEATURE_FLAG=true` and does not restore it.
- **Network side effects**: a test sends an email or an SMS via a real third-party API; later tests assert on sent-message counts.
- **External services**: a test creates a Stripe customer; the next test pulls the customer list and finds unexpected rows.

The isolation strategies below address the database case in depth because that is where most integration test suites bleed, but the same principles apply across all shared resources.

### Isolation strategy 1: transaction-rollback

The cheapest strategy is to wrap every test in a database transaction and roll it back at the end, regardless of whether the test passed or failed.

The mechanics are straightforward. Before the test body runs, your test harness opens a transaction and passes that connection (or transaction context) to the application code under test. After the test body finishes — pass or fail — the harness calls `ROLLBACK`. Every insert, update, and delete the test performed disappears. The next test starts with the same baseline state that existed before the transaction opened.

This is extremely fast because the database never needs to actually write anything to its durable storage in a way that persists. The disk I/O of seeding a clean state is replaced by the nearly-free operation of discarding an in-flight transaction.

**When it works well:** stateless CRUD paths, single-connection tests, anything that does not cross a commit boundary.

**Where it breaks down:**

The strategy has a real blind spot that you need to know before you commit to it. Any code path that itself issues a `COMMIT` will escape the outer transaction. This is common in a few places: database migrations (which often auto-commit), event outbox patterns (which commit the event row alongside the business row), and any application code that opens its own connection or connection pool instead of using the one the harness injected. When your Rung-4 container hosts a real PostgreSQL instance and your application code opens its own pool, the harness transaction and the application transaction are on different connections — the rollback only covers the harness connection.

This strategy also cannot test transactional behaviour itself. A test that verifies "if step 2 fails, the whole operation rolls back" cannot run inside an outer rollback without the semantics becoming recursive and confusing.

**The verdict:** Transaction-rollback isolation is the right first choice for straightforward integration tests against a simple CRUD service. It is a bad fit once your application uses multiple connections, connection pools, or has code paths that commit explicitly.

```python
@pytest.fixture
def db_session():
    conn = engine.connect()
    txn = conn.begin()
    session = Session(bind=conn)
    yield session
    session.close()
    txn.rollback()  # every insert/update the test made vanishes
    conn.close()
```

### Isolation strategy 2: truncate-and-reseed

The second strategy abandons transactional magic entirely. Between each test (or between each test class/suite, depending on your tolerance), you issue `TRUNCATE` or `DELETE FROM` against every relevant table, then you reseed any reference data the tests require.

This is honest. It does not rely on any cooperation from the application code. It does not care whether the application commits, uses multiple connections, or spawns background threads. The next test genuinely sees a clean database because you actually cleaned it.

**The trade-off is speed.** Truncating and reseeding tables takes real time, especially when your schema has dozens of tables with foreign-key constraints. You need to truncate in dependency order, or use `CASCADE`, or temporarily disable foreign-key checks — all of which add complexity. On a large schema, running this between every single test can add seconds per test, which adds up to minutes for a suite of hundreds.

Common mitigations:

- Truncate only the tables that are actually mutated by any test in the run, not the entire schema.
- Truncate between test classes or test files rather than between individual test methods, accepting that tests within a class share state and must be written to be internally ordered (which is a reasonable constraint if the class explicitly documents it).
- Accept the speed cost and invest in faster machines or parallel sharding to compensate.

**Where it shines:** anywhere transaction-rollback breaks down — multi-connection applications, event-driven systems, tests that need to verify commit behavior, tests that exercise long-running background jobs.

**The verdict:** Truncate-and-reseed is the most honest isolation strategy and has the fewest sharp edges. Pay its speed cost knowingly and compensate with hardware or parallelism.

### Isolation strategy 3: per-test schema or namespace

The third strategy gives each test its own schema, namespace, or database. A common pattern: each test worker creates a schema named after its worker ID and run number (`test_worker_3_run_abc123`), runs all migrations against it, runs its tests, and drops the schema at the end.

This is the strongest possible isolation. No two tests can ever see each other's data because they are literally in separate namespaces. It pairs naturally with parallel test execution, because each worker's namespace is independent and there is no shared resource to contend over.

**The cost is setup time.** Running migrations against a fresh schema for every test is prohibitively slow if done naively. The standard mitigation is to use Rung-4's shared-container approach: keep one container alive, run migrations once to create a clean baseline schema, then clone or snapshot that schema for each worker. Some databases support cheap schema cloning natively. Others require you to create a new schema and run migrations — but migrations against an already-migrated source copy run faster than migrations from scratch.

This strategy is the natural companion to Testcontainers when you are running tests in parallel. Each parallel worker gets its own schema in the shared container. Cleanup is drop-schema, which is fast and thorough.

**Where it shines:** parallel test suites, teams running CI with many concurrent workers, any situation where you want to guarantee isolation at the infrastructure level rather than the discipline level.

**The verdict:** Per-test schema/namespace is the gold standard for a mature parallel suite. The setup investment is real but pays dividends over the lifetime of the test suite.

### How to pick: a decision tree against your Rung-4 dependency

You came out of Rung 4 with a real database running in a container. The question is which isolation strategy to pair with it.

Start here:

1. Does your application code open its own connection pool, or will you inject a single connection from the harness? If you can inject a connection, transaction-rollback is available. If you cannot, skip to step 2.

2. Do any of the code paths under test issue an explicit `COMMIT`, or does the application use multiple connections during a single request? If yes, transaction-rollback will leak. Move to truncate-and-reseed.

3. Do you need the suite to run in parallel to meet a CI time budget? If yes, per-test schema/namespace is the most robust path, even if it requires more setup.

4. Are you early in a project and want the simplest thing that works? Truncate-and-reseed between test files is a safe, simple default that you can tighten later.

```mermaid
flowchart TD
    A["Can you inject a single<br/>connection from the harness?"] -->|No| B[Truncate-and-reseed]
    A -->|Yes| C{"Does the code commit explicitly<br/>or use multiple connections?"}
    C -->|Yes| B
    C -->|No| D{"Does the suite need<br/>to run in parallel?"}
    D -->|Yes| E[Per-test schema/namespace]
    D -->|No| F[Transaction-rollback isolation]
```

*Choosing an isolation strategy against your Rung-4 dependency.*

Write this decision down. Put it in a comment at the top of your test setup file or in a short ADR. Future contributors should not have to reverse-engineer why your harness is structured the way it is.

### Data construction: factories and builders

Choosing an isolation strategy solves the cleanup problem. The construction problem is separate and equally important: how do you get the test data you need into the database in the first place?

The naive approach is a shared golden seed dataset — a big SQL file or fixture file that populates the database with a large, realistic-looking set of rows before the suite runs. Every test works against this shared dataset.

This approach feels convenient in the short term and becomes a coupling nightmare in the medium term. The problems accumulate:

- **Hidden coupling**: test A passes because there happen to be exactly three orders in the golden seed for user 42. A week later someone adds a fourth order for user 42 to make a different test work. Test A silently breaks.
- **Fear of change**: after the golden seed grows large enough, no one dares modify it. Adding a row might break an unrelated test. Removing a row definitely will. The seed becomes fossilised.
- **Unclear ownership**: no one knows which tests depend on which rows. The seed is a shared global that everyone reads and no one fully understands.
- **Setup / assertion confusion**: when a test asserts on a count or an aggregate, you need to know whether the golden seed already contains matching rows. The test implicitly depends on the seed's exact state.

The better approach is factory functions or builder objects. A factory is a helper that creates exactly the objects a given test needs, inserts them into the database (or returns them as in-memory objects, depending on the test), and returns handles so the test can reference them by known IDs.

A minimal factory sketch:

```
# Pseudocode — adapt to your language and ORM

def make_user(overrides={}):
    defaults = {
        "email": f"user_{uuid()}@example.com",
        "name": "Test User",
        "role": "member",
        "created_at": now(),
    }
    return db.insert("users", {**defaults, **overrides})

def make_order(user=None, overrides={}):
    user = user or make_user()
    defaults = {
        "user_id": user.id,
        "status": "pending",
        "total_cents": 1000,
    }
    return db.insert("orders", {**defaults, **overrides})
```

With factories, each test creates exactly what it needs and nothing more. The test that needs to verify "a user with three orders sees a summary" creates one user and three orders, explicitly, in its own setup. It does not go hunting through a shared seed hoping the right rows are there.

**Key properties of a good factory:**

- Generates unique values for unique-constrained fields by default (use a UUID or a counter, not a hardcoded string like `"alice@example.com"`).
- Allows the caller to override any field when the test cares about a specific value.
- Handles required associations automatically (creating a user when creating an order, if no user was supplied).
- Is callable without arguments for the common case.
- Does not create more rows than necessary — it does not seed a full realistic dataset, it creates the minimum graph of objects the test needs.

Builder patterns (fluent or otherwise) are a style variation on the same idea: instead of a function with an `overrides` dict, you construct an object step by step and call `.build()` or `.create()` at the end. Choose whichever feels more natural in your language and team.

### Teardown: making cleanup a first-class concern

Teardown is the cleanup phase that runs after a test, regardless of whether the test passed or failed. This "regardless" is the critical word. If you only clean up on success, a failing test leaves the database dirty, which may cause the next test to fail — and now you have an apparently-failing test that is actually just collateral damage from an earlier failure. Debugging that is painful.

Your test harness should execute teardown in a `finally` block or an `afterEach`/`teardown` hook that is guaranteed to run. Most test frameworks provide this. Use it.

**What must be cleaned:**

- Any state written to a shared resource that the isolation strategy does not automatically handle. If you are using transaction-rollback, the database is already handled; focus on anything else the test touched (file system, external service mocks, environment variables, in-memory caches).
- Any resources the test allocated: open file handles, network connections, background threads or goroutines that the test started.

**What is disposable:**

- Any state inside the container's database if the next run will apply truncate-and-reseed or per-test schema strategies — in that case, the teardown strategy handles cleanup automatically and individual tests do not need to worry about it.
- Log output, timing data, and other observability artifacts that do not affect test outcomes.

**The cascading failure pattern:**

The most damaging failure mode is a test that creates a unique-constrained row and then fails before cleaning it up. The unique constraint means every subsequent run will fail at the setup phase of that test — not because the test logic is wrong, but because the dirty row is still sitting there. If your CI pipeline does not start from a clean database, this can block the entire suite until someone manually cleans the database.

Transaction-rollback prevents this automatically. Truncate-and-reseed prevents it at the start of the next run. Per-test schema prevents it because the schema is dropped and recreated. Manual teardown in individual tests prevents it within a run but not across runs if the cleanup code itself is unreachable (because the test panicked, for instance).

The lesson: prefer isolation strategies that make cleanup automatic over isolation strategies that rely on disciplined manual teardown in every test body. Manual teardown is fine as a supplement; it is risky as the primary mechanism.

### Parallelism as the speed lever

Once isolation holds, you have unlocked the most powerful speed lever available to a stateful test suite: parallel execution.

Without isolation, parallel tests poison each other. You cannot run them in parallel, so the suite scales linearly with the number of tests. A suite of five hundred integration tests that each take half a second runs for four minutes minimum, in a single-threaded world.

With strong isolation — especially per-test schema — you can assign each test to a worker, run all workers simultaneously, and the wall-clock time becomes (roughly) the time of the slowest test times a small overhead factor. That same five-hundred-test suite might finish in under a minute on an eight-core CI machine.

The work to get there is real. You have to:

- Ensure your factory-generated data uses random or worker-scoped unique values, not fixed strings that will collide across workers.
- Scope your database connections and schemas to the worker, not the process.
- Ensure teardown is worker-scoped, not global (so workers do not race to truncate shared tables).
- Check for any global in-process state (module-level caches, singletons) that a parallel run might expose.

None of this is mysterious once you understand the isolation layer. It is engineering work, but it is predictable engineering work with a clear payoff.

### The golden seed anti-pattern revisited

It is worth spending one more moment on the golden seed because it is genuinely tempting and widely misused.

The temptation: "We have a realistic-looking database dump from staging. Let's just load it into the test database and write tests against it. It feels real."

The problem: that dump encodes every detail of production data as test assumptions. The user count, the order amounts, the exact timestamps — your tests will start implicitly depending on all of it. When the dump is refreshed from a newer staging snapshot, tests break. When you add a migration, the dump needs to be rebuilt. When a compliance requirement means you have to scrub certain data from the dump, a dozen tests suddenly fail because they were counting on exactly that data being there.

More subtly: the golden seed is an implicit shared fixture. When test A passes because row 47 has `status = "pending"` and test B updates row 47 to `status = "shipped"`, the tests are secretly coupled. If they run in the wrong order, or if parallelism means they interleave, test A fails. The seed made the coupling invisible.

Use factories. Let each test tell a story about the exact state of the world it needs. The test becomes self-documenting — you can read it and know exactly what data was in play.

---

## The workflow (copy this)

This is the sequence you follow when introducing or overhauling isolation in an integration test suite.

**Step 1: Diagnose the current state.**
Run the suite twice in a row without a clean reset between runs. If any tests flip between pass and fail, you have leaked state. Run a single failing test in isolation — if it passes alone, the failure is order-dependent by definition.

**Step 2: Identify all shared mutable resources.**
List every external resource your tests touch: database tables, file paths, in-memory caches, external service accounts. These are all candidates for state leakage.

**Step 3: Choose an isolation strategy.**
Apply the decision tree: Can you inject a single connection? → try transaction-rollback. Do code paths commit explicitly or use multiple connections? → use truncate-and-reseed. Do you need parallelism? → invest in per-test schema. Write the choice down.

**Step 4: Implement the strategy in a shared test harness.**
Put the setup and teardown logic in one place — a base class, a fixture, a hook — not inside individual test bodies. Every test inherits the isolation automatically.

**Step 5: Introduce factories for core entities.**
Start with the two or three entities that appear most frequently across tests. Write a factory for each. Migrate existing tests from the golden seed to factory calls one test file at a time.

**Step 6: Audit teardown paths.**
Verify that teardown runs in a `finally` / `afterEach` / `teardown` hook that executes even when the test body raises. Add anything that is currently only cleaned up on success.

**Step 7: Enable parallelism.**
Once isolation is confirmed (run the suite several times, vary the ordering), enable parallel execution in your test runner. Start with two workers and verify no new failures appear. Scale up.

**Step 8: Document the strategy.**
Add a comment at the top of your test setup file explaining which strategy you chose and why. Future contributors will thank you.

---

## Produce the artifact

The handle for this lesson is a short strategy document you produce for your own suite. Here is the template:

```markdown
## Isolation Strategy Record — <Suite Name>

### Rung-4 dependency
- Container: <e.g., PostgreSQL 15 via Testcontainers>
- Connection model: <single injected connection | application-managed pool>
- Any explicit commits in application code paths under test: <yes | no | describe>

### Chosen strategy
<transaction-rollback | truncate-and-reseed | per-test schema>

### Justification
<2-4 sentences: why this strategy over the alternatives given the above>

### Factory sketch — <EntityName>

```python
def make_<entity>(overrides={}):
    defaults = {
        "<unique_field>": f"<prefix>_{uuid()}",
        "<required_field>": "<sensible_default>",
        # ... one line per required field
    }
    return db.insert("<table>", {**defaults, **overrides})
```

### Realistic order-dependent failure this prevents

**Scenario:** <Test A creates X. Test B asserts Y about X's state without creating its own X.>
**Failure mode:** <When B runs after A, it sees A's X and behaves unexpectedly.>
**Prevention point:** <The specific mechanism in the chosen strategy that guarantees B never sees A's X.>
```

Fill this in for your actual suite. The exercise of writing the "prevention point" is where the understanding solidifies — you are tracing a concrete failure to a concrete design decision.

---

## Pitfalls

**Pitfall 1: Reordering tests to fix order-dependence**
The tell: you notice a test fails when run after a specific other test, so you change the test file order or annotate the test with a "must run first" marker.
Fix: this is a symptom suppression, not a fix. The leaked state is still there. The next person who adds a test in a different order will hit it again. Implement isolation and delete the ordering annotation.

**Pitfall 2: Rollback isolation with a connection pool**
The tell: transaction-rollback is in place, but tests still leak state occasionally. The failures are intermittent and confusing.
Fix: the application is opening its own connections from a pool. Those connections are outside the harness's transaction. Either inject the harness connection into the application code (if the architecture allows it) or switch to truncate-and-reseed, which does not require cooperation from the application's connection handling.

**Pitfall 3: Hardcoded unique values in factories**
The tell: tests fail with uniqueness-constraint violations when run in parallel, even though isolation is in place.
Fix: factories are generating fixed values for unique fields (e.g., `email: "testuser@example.com"`). Replace with generated unique values (`email: f"user_{uuid()}@example.com"`). Parallelism exposes this quickly because two workers will call the factory simultaneously.

**Pitfall 4: Teardown only on success**
The tell: when a test fails, the next run of the same test also fails — often with a confusingly different error, like a unique-constraint violation that has nothing to do with the original failure.
Fix: move cleanup into a `finally` block or a test-framework teardown hook that runs unconditionally. Never put cleanup inside the test body where it can be skipped by an earlier exception.

**Pitfall 5: Letting the golden seed grow**
The tell: the test setup file loads a large fixture file. No one is sure which tests depend on which rows. Changing the fixture breaks unrelated tests.
Fix: freeze the golden seed at its current size (or delete it entirely). Migrate tests to factories as you touch them. Do not add new rows to the seed; create them in factories instead.

**Pitfall 6: Per-test schema without scoping factories to the schema**
The tell: you have implemented per-test schemas, but factories still insert into the default schema. Tests in one schema can corrupt tests in another.
Fix: the factory's database connection must be scoped to the test's schema. Pass the schema-scoped connection to the factory, or configure the connection's `search_path` (Postgres) or equivalent before any factory calls.

---

## Terms used

- **Order-dependent test**: a test that passes alone but fails inside the suite, or passes one run and fails the next, almost always caused by leaked state rather than a logic bug.
- **Transaction-rollback isolation**: wrapping each test in a database transaction that rolls back at the end — fast and clean, but unable to test code that itself commits or spans connections.
- **Truncate-and-reseed**: an isolation strategy that empties and repopulates tables between tests — robust and honest at the cost of speed.
- **Per-test schema/namespace**: giving each test its own schema, namespace, or database for strong isolation that pairs naturally with parallel execution.
- **Factory / builder**: a helper that constructs exactly the test data a given test needs, preferred over a brittle shared golden seed dataset that every test secretly couples to.
- **Golden seed dataset**: a single large fixed dataset every test depends on, which becomes a coupling nightmare nobody dares change.
- **Teardown**: the cleanup phase of a test that returns shared state to a known baseline; a test that fails to clean up eventually corrupts the whole run.
- **Testcontainers approach**: running a real backing service as a disposable container scoped to the test run — the Rung-4 dependency this lesson's isolation strategy builds on top of.
- **Container-per-test vs. shared container**: the granularity trade-off between perfect isolation at heavy time cost and speed requiring data-isolation discipline.
- **Flakiness**: a test passing and failing without the code changing, treated as a first-class defect because it destroys trust in red builds.
- **Integration test**: a test that exercises two or more real components against each other, crossing at least one real boundary such as a database.
- **Migration behavior**: how schema-change scripts actually run against the real database engine — a class of behavior that in-memory substitutes silently fail to reproduce.

---

## Going deeper

**Read:**
- The chapter on test fixtures in _Growing Object-Oriented Software Guided by Tests_ (Freeman & Pryce) treats data construction as a design problem, not just a setup problem — worth reading even if your stack is not Java.
- The Testcontainers documentation for your language discusses shared container patterns and lifecycle hooks, which are the implementation surface for the strategies in this lesson.
- Search for "database cleaner strategies" in the context of your test framework — most major frameworks have a well-worn library that implements all three strategies described here, and reading its documentation will surface the edge cases specific to your ORM.

**Practice:**
- Take an existing test suite and run it twice in a row without resetting state. Catalogue every failure. Classify each as transaction-rollback-fixable, truncate-reseed-fixable, or schema-isolation-fixable. Implement the chosen strategy and rerun.
- Write a factory for your most frequently-tested entity. Then audit every test that previously relied on a golden seed row for that entity, and migrate them to use the factory instead. Measure whether test clarity improves.
- Enable two parallel workers in your test runner and observe which tests fail. Each failure is a leaked coupling the isolation strategy did not yet catch.

**Bridge to Rung 6:**
Everything you built in this lesson — clean baselines, factories that create minimal state, teardown that runs unconditionally — directly attacks one of the biggest sources of E2E test flakiness. E2E tests fail intermittently for two broad reasons: timing (the UI has not settled yet) and data (a previous test or a previous run left unexpected state). Rung 6 takes on timing with the concept of waiting on observable conditions instead of sleeping. But the data problem is exactly what you solved here. When you reach Rung 6 and encounter a flaky E2E test, the first question to ask is always "is this a timing flake or a data flake?" — and now you have the vocabulary and the tools to answer the second half of that question cleanly.
