# Lesson 4 — Real Dependencies with Testcontainers

> **The modern answer to "run a real database in tests"**: spin a disposable container that lives exactly as long as your test run, mapped to a dynamic port, then vanish it — no hand-maintained shared instance, no in-memory impostor.

**Tier:** Novice  ·  **Lesson handle:** A short plan for running one real backing service as a disposable container in tests: image, how the test discovers the mapped port/connection string, start/stop timing, migration application, and a justified choice of container-per-test vs shared container.

---

## Intuition

Picture a restaurant kitchen. Most kitchens are permanent fixtures — plumbing bolted to the wall, equipment owned and maintained by the house, staff sharing one set of burners for every service. That is a shared QA environment: it existed before you arrived, other teams are using it right now, someone left last night's mise en place on the counter, and if you spill something it affects everyone.

Now imagine a different model. A rental popup kitchen arrives on a truck before dinner service: a self-contained unit, fully plumbed, stocked with fresh utensils, rolled into the parking lot for exactly one dinner, then hauled away when the last dish is washed. Nothing from the previous service can contaminate yours. Your cooks have the whole space to themselves. When it drives away, every trace is gone.

That is the Testcontainers approach to test infrastructure. Before your tests run, a real Postgres — or Redis, or Kafka, or whatever backing service you need — boots inside a container attached to your test process. It is reachable on a port the system chose dynamically, so it never collides with anything. Your tests connect, do real work, and when the suite finishes the container is torn down and discarded. No lingering state. No reservation required. No conversation with DevOps about who changed the shared instance.

The rental kitchen analogy holds in one more direction: it takes a little time to roll the truck in. You do not pay that cost mid-service — you pay it at setup. That startup time is the main cost you will manage, and the central design question of this lesson is how finely to scope the "one service" to a test: one container for the whole suite, or one per test?

---

## What's actually happening

### Why a real engine and not a fake one

Before getting to containers, it is worth being precise about what problem they solve — because the obvious alternative, an in-memory substitute, genuinely handles a lot of cases. An in-memory SQLite stand-in for Postgres, for example, will correctly test that your ORM assembles a query and that a result row is mapped to your domain object. That is not nothing.

What it will not do is reproduce the real engine's behavior. This difference is the whole argument.

**SQL dialect divergence.** Different SQL databases accept different syntax. A query that runs fine against SQLite may fail against Postgres because of differences in how string functions, type casts, JSON operators, window functions, or recursive CTEs are expressed. Your ORM may hide most of this behind an abstraction layer, but the moment you drop to a raw query — which you will, eventually — you are writing SQL against a specific engine. Testing that query against a different engine gives you false confidence.

**Constraint and trigger enforcement.** Postgres enforces foreign keys, unique constraints, check constraints, and deferred constraints with specific timing semantics. An in-memory fake may either not enforce them at all or enforce them with subtly different behavior. A test that passes against the fake can fail in production on the first INSERT that violates a constraint the fake did not check.

**Transaction semantics.** Isolation levels, locking behavior, serialization failures, and deadlock detection differ between engines. Code that wraps work in a transaction and relies on Postgres's specific visibility rules is not really testable against a different engine's transaction model.

**Migration behavior.** Schema migrations run through real migration tooling (Flyway, Liquibase, Alembic, golang-migrate, whatever your project uses) will exercise the real engine's DDL. If a migration uses a Postgres-specific feature — a partial index, a generated column, an enum type — the migration either cannot run against the substitute or runs against a different surface. This means the in-memory tests can go green across an entire migration that will fail the moment it runs against the real database.

The summary is that in-memory substitutes test a fiction. They are fast, they are convenient, and they catch logic bugs — but they do not tell you whether your code actually works against the database it will talk to in production.

A container running the real image closes all of those gaps.

### The testcontainers lifecycle

The mechanics are straightforward once you see them laid out.

**Image selection.** You pick a container image — the same family as your production database, ideally the same major version. You are not required to pin to an exact patch, but staying close to production protects you from behavior differences that crept in between major versions.

**Start before tests.** The container is started before any test that needs it. In most test frameworks this is a suite-level or module-level setup hook — a `beforeAll` in Jest, a `@BeforeAll` in JUnit, a `setup_module` in pytest, a `TestMain` in Go's testing package. The container starts, the framework waits until it is ready to accept connections (a health check or a probe that attempts a connection), and then the tests begin.

**Dynamic port mapping.** This is the key detail that makes the whole approach work in parallel environments. You do not say "bind port 5432 on the host." You let the container runtime assign whatever free port is available. After the container starts, you query it for the mapped port. Your test code uses that port — and only that port — to construct a connection string. Because the port was assigned by the OS, two parallel test runs on the same machine each get a different port and never collide.

**Connection string discovery.** The test code reads the host, the mapped port, the database name, the username, and the password from the container object and assembles a connection string at runtime. Nothing is hardcoded. This is the clean break from shared-instance thinking: there is no `DATABASE_URL` environment variable pointing at a permanent instance. The container tells you where it is.

```typescript
const container = await new GenericContainer("postgres:16")
  .withEnvironment({ POSTGRES_PASSWORD: "test" })
  .withExposedPorts(5432)
  .start();

const port = container.getMappedPort(5432);
const connStr = `postgresql://postgres:test@${container.getHost()}:${port}/postgres`;
```

**Migration on startup.** Before tests run their first assertion, the schema needs to exist. The standard pattern is to run your real migration tooling against the container immediately after it becomes reachable. This is intentional: you are testing your migration path, not just your application logic. If a migration has a syntax error or uses a feature your Postgres version does not support, this is exactly where you want to find out.

**Teardown.** When the suite finishes, the container is stopped and removed. In most Testcontainers implementations this happens automatically through a resource management hook (a try-with-resources block, a destructor, a cleanup registration) so you do not have to remember to call it explicitly. Even if the test process crashes, a "Ryuk" reaper sidecar container watches for orphaned containers and removes them.

```mermaid
sequenceDiagram
    participant Test as Test Suite
    participant CR as Container Runtime
    participant DB as Postgres Container
    participant Mig as Migration Tool

    Test->>CR: start postgres:16 image
    CR->>DB: boot container
    DB-->>CR: assign mapped port
    Test->>DB: connection probe
    DB-->>Test: ready to accept connections
    Test->>Mig: run migrations against mapped port
    Mig->>DB: apply schema
    DB-->>Mig: schema applied
    Test->>DB: run test queries
    Test->>CR: stop and remove container
```

*The testcontainers lifecycle: start, discover the mapped port, migrate, test, tear down.*

### Dynamic ports: why they matter for parallel runs

Imagine two test suites running simultaneously in CI — perhaps a monorepo where two services each have their own integration tests, both wanting a Postgres. If both pinned to port 5432, one would fail to bind. With dynamic ports, the OS gives each container its own port from the ephemeral range. The suites never know each other exist.

This extends to running tests in parallel within a single suite. If you are spinning per-test containers (more on that shortly), multiple containers can run at the same time because they all have different ports. The tests query their own container object for its own port. The addresses are completely independent.

### The granularity trade-off

This is the most important design decision at this rung, and it has no single correct answer — it is a trade-off you make consciously based on your suite's constraints.

**Container-per-test.** A fresh container for every test. You get perfect isolation: no test can possibly contaminate another through leftover state, because there is no shared state. The test is finished and the container is gone. This is the maximum correctness position.

The cost is time. Containers take real time to start. Starting a new Postgres for every test case in a suite of hundreds of tests makes that suite impractical. Container-per-test is usually reserved for suites with a small number of high-stakes integration tests, or for situations where the service starts very fast.

**Shared container with per-test data isolation.** One container starts at the beginning of the suite and lives until the end. All tests in the suite share it. This is dramatically faster — you pay the startup cost once — but it requires discipline: every test must leave the database in a state that does not affect any other test. If tests share state silently, you get order-dependent failures that appear randomly and are painful to debug.

The shared-container approach is the practical default for most real suites. It is fast enough to be part of a CI pipeline. It works well as long as the data isolation is rigorous — and that rigor is what Rung 5 of this guide is entirely about.

For now, the important understanding is: if you choose a shared container, you are taking on an obligation. The container is clean. Your data is not automatically clean between tests. You need a strategy for that, which is coming next.

### Reusable containers and startup reuse

Some Testcontainers implementations offer a "reuse" mode where a container is not torn down at the end of a run but persisted locally, identified by a hash of its configuration. The next run that asks for the same container image and configuration finds it already running and skips startup. This can dramatically reduce the feedback loop during local development where you are running the suite repeatedly.

The trade-off is that reuse means the database is not necessarily fresh — it carries state from previous runs. This is usually fine during local development where you control when to wipe it, but it requires care and is typically disabled in CI where you want hermetic runs. Think of it as the popup kitchen leaving the truck parked overnight rather than driving it away — convenient, but you are starting the next service with last night's pots still in the sink unless someone explicitly cleaned them.

### Docker as an infrastructure requirement

Testcontainers needs a container runtime — Docker being the most common, though alternatives exist (Podman, others). This means your CI environment must have Docker available and your developers must have a container runtime installed. For most modern software teams this is already true, but it is a real requirement, not a given. CI pipelines in locked-down corporate environments, certain embedded CI systems, or minimal serverless build environments may require additional setup to make the Docker socket accessible to the test process.

The investment is usually worth it: the alternative is either maintaining a shared database instance (operational burden, contention, flake) or using an in-memory substitute (the dialect/constraint/migration gap described above). Neither alternative is free either.

---

## The workflow (copy this)

1. **Identify the backing service.** Decide which service you are replacing with a container: a relational database, a cache, a message broker, a search engine. Pick the same family as production.

2. **Choose a container image.** Use the official image for that service. Stay on a major version that matches or closely tracks your production version. Do not invent or guess a version number — check your production configuration and use the same major version.

3. **Decide container granularity.** For a suite with many tests, default to a shared container. For a small number of high-stakes tests where contamination is especially dangerous, consider per-test. Document your choice and the reason.

4. **Wire the startup hook.** In your test framework's suite-level setup, start the container and wait for it to be ready. Use the health check or connection probe provided by your Testcontainers library — do not sleep a fixed number of seconds.

5. **Read the dynamic port and assemble the connection string.** After startup, query the container for its mapped port and construct the full connection string programmatically. Pass this string to your database client or ORM. Store it somewhere the tests can reach (a module-level variable, a test fixture, a context object).

6. **Run migrations immediately after the container is ready.** Invoke your real migration tooling against the container before the first test starts. Treat a migration failure here as a hard test failure — do not swallow it.

7. **Run your tests.** Each test connects using the dynamically assembled connection string. Tests that modify state are responsible for not leaving debris (if you are using a shared container — that cleanup strategy is Rung 5's topic).

8. **Confirm teardown is registered.** Verify that your cleanup hook will fire even if the suite crashes partway through. Most Testcontainers implementations handle this automatically with their resource management, but confirm it for your language and framework.

9. **Verify it works in CI.** Run the suite in your CI pipeline and confirm Docker is available and the container starts successfully. Note startup time and decide whether it is acceptable in your pipeline's budget.

---

## Produce the artifact

Below is a template for a short container plan — the concrete deliverable for this lesson. Fill it in for one backing service in your actual project or a project you are studying.

```
## Container Plan: [Service Name]

### Image
Image family: [e.g. postgres, redis, kafka]
Production major version: [check your production config — do not guess]
Image to use in tests: [family:major-version tag, e.g. postgres:16]

### How the test discovers the connection
- After container starts, read from: [container object / fixture / test context]
- Connection string assembled from:
    host: [container.getHost()]
    port: [container.getMappedPort(native_port)]
    database: [test database name]
    user: [test user — never production credentials]
    password: [test password]
- Example (pseudocode):
    conn_str = f"postgresql://{user}:{pass}@{host}:{port}/{dbname}"

### Start / stop timing
- Container starts in: [suite-level beforeAll / module setup / TestMain]
- Container stops in: [afterAll / defer / try-with-resources / auto-reaper]
- Health check strategy: [connection probe / HTTP check / TCP probe]
  — do NOT use a fixed sleep

### Migration application
- Tooling: [Flyway / Alembic / golang-migrate / Liquibase / etc.]
- Invoked: [immediately after health check passes, before first test]
- Failure handling: [migration failure = hard suite failure, do not swallow]

### Granularity choice
- Decision: [ container-per-test  |  shared container + per-test isolation ]
- Justification:
    [ If shared: "Suite has N tests. Per-test startup would add Xm to CI.
      Data isolation handled by [strategy — detail in Rung 5]." ]
    [ If per-test: "Suite has N tests (<20). Contamination risk is high
      because [reason]. Startup time is acceptable at this size." ]

### CI requirement check
- Container runtime available in CI: [yes / needs Docker socket / unknown — investigate]
- Any known CI environment constraints: [note them]
```

This plan is short enough to fit in a comment at the top of your test setup file or in a brief ADR (architecture decision record) for the team. Its purpose is to force the decisions into explicit, reviewable form rather than leaving them as implicit consequences of whatever happened to work first.

---

## Pitfalls

**Pitfall 1: Fixed port in the connection string**
The tell: someone hardcodes `localhost:5432` (or whatever the service's native port is) in the test's connection configuration instead of reading the mapped port from the container object after startup. Everything works on their machine where nothing else is on 5432. In CI, or when another developer also has a Postgres running, the test process tries to bind or connect to 5432 and hits either a collision or an entirely different database.
Fix: always read the host and port from the container object at runtime. Treat any hardcoded port in test connection strings as a bug. The dynamic port is the whole point.

**Pitfall 2: Sleeping instead of health-checking**
The tell: the startup hook does `sleep(3)` (or whatever number seemed safe) and then connects. Sometimes this is enough. On a slow CI machine, or when the image pull adds latency, the container is not yet ready and the first connection attempt fails. The failure looks like a flaky test, not a timing problem.
Fix: use the connection probe or health check that your Testcontainers library provides. It will retry until the service is actually accepting connections. Do not guess how long to sleep.

**Pitfall 3: Skipping migrations**
The tell: instead of running real migrations, the test setup calls some ORM method that creates all tables from the current model definition — `schema.create_all()`, `syncDatabase()`, or similar. This is fast and convenient. It does not test whether your migrations actually work, and it does not test migration-specific behaviors like data backfills, constraint additions to existing data, or column renames.
Fix: run real migration tooling against the container, in the same order and with the same scripts that will run in production. Treat the migration step as a first-class part of the test setup.

**Pitfall 4: Letting tests leak state (with a shared container)**
The tell: you chose a shared container for speed, but tests do not clean up after themselves. Early tests in the run pass; later tests fail because they find rows, keys, or messages left by earlier tests. The suite is order-dependent. Re-running a single failing test in isolation passes, which makes the failure look intermittent and mysterious.
Fix: commit to a data isolation strategy before using a shared container. This is exactly what Rung 5 covers — transaction rollback, truncate-and-reseed, per-test schemas, or factories with unique keys. Do not adopt a shared container without also adopting an isolation discipline.

**Pitfall 5: Not confirming Docker availability in CI early**
The tell: the Testcontainers setup works perfectly in local development. The first time it runs in CI, the build fails immediately because the CI runner does not have Docker available, or the Docker socket is not accessible to the test process, or the runner is in a network segment that cannot pull images.
Fix: validate your CI environment explicitly — run a trivial container as a smoke test in the pipeline before you invest in building out your full Testcontainers suite. Discover the infrastructure gap early, when it is cheap to fix, not after you have written a hundred tests that depend on it.

**Pitfall 6: Using a different image family than production**
The tell: production uses Postgres but the tests use SQLite (or MySQL, or some other engine) because "the SQL is basically the same" or because someone wanted faster local tests and reached for the in-memory option before Testcontainers existed. The suite is green. Production breaks on a Postgres-specific constraint violation, JSON operator syntax, or migration DDL.
Fix: use the same image family as production. This is the core guarantee the container approach provides. A test suite running against SQLite when production is Postgres is not testing the integration — it is testing a related but distinct fiction.

---

## Terms used

- **Testcontainers approach:** Running a real backing service (database, broker, cache) as a disposable container scoped to the test run, started before tests, reachable on a dynamically mapped port, and torn down after.

- **Mapped port:** A dynamically assigned host port that a containerized service is reachable on, letting tests discover the connection without fixed-port collisions and enabling parallel runs.

- **Container-per-test vs. shared container:** The granularity trade-off between perfect isolation at heavy time cost (a fresh container per test) and speed requiring data-isolation discipline (one shared container).

- **Migration behavior:** How schema-change scripts actually run against the real database engine — a class of behavior in-memory substitutes silently fail to reproduce.

- **Integration test:** A test that exercises two or more real components against each other, crossing at least one real boundary such as a database, HTTP call, file system, or message queue.

- **Fake:** A real, working, lightweight implementation suitable for tests but not production, such as an in-memory database or local file store. (An in-memory substitute is a fake — the thing this lesson argues has limits.)

- **Over-mocking:** The failure mode where so much of a test is faked that it verifies the code talking to a fiction, passing green while the real integration is broken. Running tests against a wrong-engine substitute is a form of this.

- **Hermetic environment:** A reproducible test environment where each run gets clean, known state, isolated from other runs. A fresh container approaches this property; a shared long-lived instance does not.

- **Shared QA environment:** A single long-lived environment many teams test against simultaneously, which becomes a flake-and-contention bottleneck. The popup-kitchen model replaces this for database-backed integration tests.

- **Order-dependent test:** A test that passes alone but fails inside the suite, or passes one run and fails the next, almost always caused by leaked state rather than a logic bug. Shared containers without isolation discipline produce these.

- **Flakiness:** A test passing and failing without the code changing, treated as a first-class defect because it destroys trust in red builds. Leaked state in a shared container is a common flake source.

- **Teardown:** The cleanup phase of a test that returns shared state to a known baseline. With containers, teardown is the container going away — but with shared containers, per-test data teardown is a separate and necessary concern.

---

## Going deeper

**Read:**
- The documentation for the Testcontainers library in your language (Testcontainers for Java, testcontainers-go, testcontainers-python, testcontainers-node, and others all share a common design philosophy with language-specific APIs).
- The documentation for your migration tooling to understand how to invoke it programmatically or as a CLI step inside test setup.
- Your CI provider's documentation on Docker socket availability — this is the infrastructure question to resolve before building out the suite.

**Practice:**
- Take one test in your project that currently connects to a shared or in-memory database. Replace it with a Testcontainers-backed test. Fill in the artifact template above as you go. Notice which parts of the connection-string setup feel awkward — that friction usually points at assumptions baked into the production connection code that make it hard to inject a test-time address.
- Deliberately break a migration script with a Postgres-specific DDL command that your in-memory substitute would have silently accepted. Confirm the container-backed test fails loudly and the in-memory test passes. This is the educational demonstration of the gap.

**Bridge to Rung 5:** You now have a real engine running in a disposable container. If you chose a shared container — which most suites will, for speed — you have taken on a debt: the database accumulates state across tests. The moment two tests touch the same table, you risk order-dependence. Rung 5 is entirely about paying that debt rigorously: transaction-rollback isolation, truncate-and-reseed, per-test schemas, and factories that produce unique data. None of those strategies are interesting without a real database to run them against — which is exactly what this rung gave you. The container is clean; now learn to keep it that way between tests.
