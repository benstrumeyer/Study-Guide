# Integration, E2E & Contract Testing — Testing Across Boundaries

This is a ten-level mini-course on how to test software that spans real boundaries — a database, a broker, another team's service, a browser. The organizing idea, repeated at every level: **put every behavior at the cheapest level that can honestly verify it — never higher.** Realism and trust pull in opposite directions. The more real machinery a test touches, the more bugs it can catch — and the slower, flakier, and more expensive it becomes. Mastery is not writing more tests or more realistic tests; it's placing each test at the right altitude and being able to defend every placement, including the expensive tests you deliberately didn't write.

By Level 10 you'll be able to walk into a real multi-service system and design (or repair) its complete cross-boundary test strategy: what runs as a unit test, what needs a real containerized database, what gets replaced by a contract instead of a shared environment, which handful of journeys earn a full end-to-end test, and how the whole thing runs cheaply and trustworthily in CI and production.

## How to use this lesson

Read it top to bottom once — each level assumes the vocabulary of the ones below it. Then use it as a reference: when you hit a real testing decision, find the matching level and re-read its "Teaching" section. Ask me to quiz you, argue the other side of a tradeoff, or work through your own system using any level's "Prove it" prompt.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Place tests on the boundary spectrum (unit → integration → E2E) and read the confidence-vs-cost trade-off |
| 2 | Beginner | Budget test effort with the pyramid (and know the trophy critique) |
| 3 | Novice | Draw the real-vs-doubled line in integration tests; name test doubles precisely |
| 4 | Novice | Run real dependencies as disposable containers (Testcontainers) |
| 5 | Intermediate | Isolate test data so stateful suites are order-independent and parallel-safe |
| 6 | Intermediate | Write E2E tests that survive, and price the ones that don't (flakiness economics) |
| 7 | Advanced | Choose UI vs. API as the entry point for system-level tests |
| 8 | Advanced | Verify cross-service interfaces with consumer-driven contract testing |
| 9 | Expert | Design the environments and pipeline that run the whole strategy affordably |
| 10 | Master | Design and defend the complete cross-boundary test strategy for a real system |

---

## Level 1 — The Test Boundary Spectrum

**Capability:** Explain that tests live on a spectrum by how much real machinery they exercise, and state the core trade-off in one sentence.

**Concepts in this level's cluster:** the test boundary spectrum itself; what a unit test actually is; what an integration test actually is; what an end-to-end (E2E) test actually is; the confidence-vs-cost trade-off; failure localization.

### Teaching

Stop thinking "unit vs. everything else." Tests sit on a continuous line defined by how much real machinery each one runs — the same way "short/medium/tall" are landmarks on a continuous height scale, not separate species. What matters is never the label; it's two questions: *what real boundaries does this test cross*, and *what failure class is it designed to catch*.

A **unit test** runs one function or class with every collaborator replaced by a double (a fake database, a stubbed HTTP client, a pinned clock). It runs in milliseconds, you can run thousands of them, and a failure points at exactly one piece of logic. But it proves nothing about whether the pieces actually fit together — the stub might not behave like the real thing at all.

An **integration test** runs two or more real components against each other across at least one real boundary: your handler against a real database, your producer against a real broker. "Real" is the load-bearing word — a test that fakes the database isn't an integration test no matter what it's named. Integration tests catch a different bug class than unit tests: wiring bugs (argument order swapped, camelCase vs. snake_case), schema drift (a NOT NULL column with no default that a fake DB never knew about), serialization bugs (a JSON serializer that drops null fields the consumer actually depends on), config bugs, and constraint violations that only the real engine enforces.

An **end-to-end (E2E) test** drives the entire assembled system the way a real user or external caller would — through the real UI or public API, through every layer behind it. It can catch things nothing else can: integration-of-integrations bugs (A talks to B talks to C, and only the *chain* is wrong), whole-system configuration problems (a stale TLS cert, a misrouted environment variable), and cross-cutting concerns like auth and rate limiting that integration tests often bypass.

The **confidence-vs-cost trade-off** is the whole lesson in one line: every step up the spectrum buys you the ability to catch bugs involving more real moving parts, and costs you speed, setup complexity, flakiness (every real moving part is a new source of nondeterminism), and **failure localization** — how precisely a failure points at the culprit. A unit test failure names a function. An E2E failure says "something broke somewhere in the whole stack," and someone has to investigate.

The beginner trap is equating "more realistic" with "better tested." It isn't — a dense unit suite covering forty edge cases of your core logic in ten seconds often gives more real behavioral coverage than a handful of slow, brittle E2E tests exercising a few happy paths. The right answer is a *balance*, weighted toward the cheap, stable end, with expensive tests deployed only for the failure classes that genuinely require them. Pick the level by asking which failure you're trying to catch, not by preference: pure input/output logic → unit; "do these two components actually agree on schema/serialization/config?" → integration; "does the whole assembled system produce the right visible outcome?" → E2E.

**Prove it:** Write a half-page note placing unit, integration, and E2E tests on a spectrum for a system you know, with one concrete example of each. For each level, write one sentence on what it catches that the level below can't, and one sentence on what it costs.

---

## Level 2 — The Testing Pyramid and Its Critics

**Capability:** Draw and defend the testing pyramid's proportions, articulate the testing-trophy critique, and diagnose the ice-cream-cone anti-pattern.

**Concepts in this level's cluster:** the testing pyramid; the testing trophy; the ice-cream cone (inverted pyramid); what both shapes agree on; treating the pyramid as heuristic, not law.

### Teaching

Level 1 told you what each level costs and catches. Level 2 asks: given a finite budget, how much of each should you write? The **testing pyramid** is the classic default: a broad base of fast unit tests, a narrower band of integration tests, a thin cap of E2E tests. The shape isn't arbitrary — it falls straight out of the Level 1 trade-off run in the direction of volume. Unit tests are nearly free to have many of, so make the base wide. Integration tests cost more (slower, need real infra, flake more), so keep the band narrower — enough to cover the seams, not enough to blow up CI. E2E tests are the most expensive and fragile, so the cap stays thin and each one has to earn its keep.

Teams drift into the **ice-cream cone** (inverted pyramid — a fat glob of E2E/manual tests over almost no unit tests) through a sequence of individually reasonable-looking decisions: the codebase has no clean seams, so writing a unit test means untangling framework wiring nobody has time for, and an E2E test is faster to write in the moment; bugs get regression tests at the level they were caught (usually the system level); no integration harness ever gets built, so E2E fills the gap by default. The cone's cost is not aesthetic — it's compounding and real: CI duration balloons into hours; a chronic flake rate means someone triages red builds every morning as pure waste; and worst of all, the team's relationship with red degrades — "probably flake, re-run it" becomes the reflex, which means the day a *real* regression lands, it gets re-run away too.

The **testing trophy** is the serious modern critique: for many web/application codebases, pure unit tests don't cover what matters to users — user-meaningful behavior lives at the boundary where code meets its real collaborators. A test that fakes the database, the HTTP client, and the queue is really testing whether your code talks to your fakes correctly. And because modern tooling (see Level 4) has made spinning up a real dependency cheap, the argument that integration tests are "too expensive to be the biggest band" has weakened. The trophy shape bulges in the *integration* band instead of the unit band.

Here's the crucial move: don't treat this as picking a winner. **What both shapes agree on** matters more than where they differ — spend the bulk of your budget where tests are cheap and stable (pyramid says unit; trophy says integration, for many systems); keep E2E thin and deliberate, always; every expensive test must justify its lifetime maintenance cost; and the ice-cream cone is the worst possible outcome, full stop, on both views. Where they differ is narrower than the debate suggests — it's about which layer is *widest* for a given kind of system, a context-specific engineering judgment (a calculation-heavy system may genuinely want a unit-heavy base; a coordination-layer service talking mostly to a DB and a queue may want an integration-heavy middle). Hold the pyramid as an excellent default for someone who doesn't yet know enough about their system to argue for something else — and deviate deliberately, with a reason, once you do know.

**Prove it:** Sketch both the pyramid and the trophy, labeled, with a paragraph on what they agree about and where they differ. Then describe, concretely, what an ice-cream-cone suite would cost a real team — CI time, flake, trust.

---

## Level 3 — Integration Testing Strategy and the Test Double Line

**Capability:** For any component, decide precisely which collaborators run real and which are doubled — and name the double kind correctly.

**Concepts in this level's cluster:** test double (umbrella term); stub; mock; fake; spy; the real-vs-doubled strategic line; over-mocking; double drift; the spectrum of integration granularity.

### Teaching

Every integration test is a decision: which collaborators run for real, which are stand-ins. "Mock" as a catch-all hides that thinking, so get the vocabulary exact. A **test double** is the umbrella term (coined by Gerard Meszaros) for any stand-in. Under it: a **stub** returns canned answers so the code under test has something to work with — it's passive, makes no assertion about how it was called ("whenever someone asks for the price of item 42, return 9.99"). A **mock** is pre-programmed with expectations and *asserts on the interaction* — that a method was called, with specific arguments, a specific number of times. It's an assertion mechanism on the *calling convention itself*, which means it can break on a harmless refactor that preserves behavior but changes how components talk — use mocks only when the interaction pattern really is the spec. A **fake** is a real, working, lightweight implementation suitable for tests but not production — an in-memory database, a local file store — it's the most powerful double because it does real work, and the most expensive to build and keep in sync. A **spy** wraps a real (or fake) collaborator and records how it was called, so you can inspect the recording after the fact rather than pre-declaring expectations.

The **strategic line** — which collaborators run real, which get doubled — follows risk-weighted cost. Run real when it's **cheap, deterministic, and yours**: your own database, an in-memory broker. This is exactly where integration bugs hide — schema drift, migration behavior, constraint enforcement, query semantics that an in-memory substitute silently gets wrong. Double the **slow, costly, non-deterministic, or unowned**: a third-party payment gateway, an email provider — things with real-world latency, rate limits, non-determinism, and failure modes you need to simulate but can't control.

**Over-mocking** is the failure mode where so much is faked that the test verifies your code talking to a fiction — green while the real integration is broken. A user-registration test that stubs the database, the email service, and the analytics queue "passes" without ever proving the database write persists the right types, the email payload is well-formed, or the queue message is deserializable. The antidote is the *test double line*: for every collaborator, an explicit decision with a written one-line reason. If you can't write a genuine reason, you haven't decided — you've defaulted.

**Double drift** is the slow-motion version of the same failure: a stub or fake was correct when written, the real collaborator's behavior (a schema, an API response shape) changed since, and nobody updated the double — so tests stay green while production quietly diverges. Mitigate by maintaining owned fakes with production-level rigor, pinning stub schema versions and reviewing them on dependency bumps, and — for critical third-party integrations — complementing stubs with contract tests (Level 8) or occasional live verification.

Finally: integration tests exist on a spectrum of *how much* they integrate (a test that runs a real DB but stubs all HTTP, vs. one that spins the whole service and stubs only third parties) — both are legitimately "integration tests." The collaborator decision table, not the label, is what tells you what a given test actually verifies.

**Prove it:** For one component with several collaborators, build a table: each collaborator, real-or-doubled, the double kind if doubled, a one-line reason, and — for every double — what real bug would slip through green if it drifted.

---

## Level 4 — Real Dependencies with Testcontainers

**Capability:** Run a real backing service as a disposable container scoped to the test run, and choose the right granularity for doing so.

**Concepts in this level's cluster:** the Testcontainers approach; mapped port; container-per-test vs. shared container; migration behavior; the reuse mode trade-off; Docker as an infrastructure requirement.

### Teaching

Level 3 established that running your own database real is usually the right call. This level answers *how* — without a shared, hand-maintained instance that three teams fight over, and without an in-memory substitute that silently lies. The **Testcontainers approach**: start a real Postgres/Redis/Kafka/whatever, in a disposable container scoped to the test run, reachable on a dynamically **mapped port**, torn down when the run ends.

Why not an in-memory substitute? Because it silently fails to reproduce exactly the behavior that matters: **SQL dialect divergence** (a raw query that works against SQLite fails against Postgres's JSON operators or window functions); constraint and trigger enforcement (foreign keys, unique constraints, timing semantics a fake doesn't check); transaction semantics (isolation levels, locking, serialization failures); and above all **migration behavior** — schema-change scripts running through your real migration tooling against the real engine, exercising real DDL (partial indexes, generated columns, enum types) that an in-memory fake either can't run or silently misrepresents. A migration bug can go green across the entire in-memory suite and explode the moment it runs for real.

The lifecycle: pick an image matching production's major version; start it before tests (a suite-level setup hook, waiting on a real health check — never a fixed sleep); read the **mapped port** at runtime and assemble the connection string programmatically (never hardcode a port — that's what lets two parallel CI runs on the same machine each get their own container without colliding); run your real migration tooling immediately after the container is reachable, before the first test — a migration failure here is a hard failure, not something to swallow; and let teardown fire automatically (most Testcontainers implementations use a resource-management hook, plus a reaper sidecar that catches orphans if the process crashes).

The central design decision is **container-per-test vs. shared container** — a real trade-off with no universally correct answer. Container-per-test gives perfect isolation (no test can possibly contaminate another) at a heavy time cost — practical only for a small number of high-stakes tests. A shared container that lives for the whole suite is dramatically faster, but it's an obligation: the container is clean, your *data* is not automatically clean between tests, and you now owe the discipline that Level 5 is entirely about. Most real suites default to shared-container-plus-isolation.

Some libraries offer a "reuse" mode — persisting a container across local runs instead of tearing it down — which speeds up the local feedback loop but sacrifices freshness; disable it in CI where hermetic runs matter. And note the underlying requirement: Testcontainers needs a real container runtime (Docker or equivalent) available in CI — validate this early with a trivial smoke container before building a whole suite atop the assumption.

**Prove it:** For one real backing service, write a short plan: image and version, how the test discovers the mapped port/connection string, start/stop timing and health-check strategy, how migrations are applied, and a justified container-per-test-vs-shared choice.

---

## Level 5 — Test Data, Isolation, and Teardown

**Capability:** Make a suite of stateful tests order-independent, repeatable, and parallel-safe.

**Concepts in this level's cluster:** order-dependent test (the diagnostic symptom); leaked state; transaction-rollback isolation; truncate-and-reseed; per-test schema/namespace; factory/builder; the golden seed dataset anti-pattern; teardown; parallelism as the payoff.

### Teaching

The moment tests share real mutable state, they can poison each other, and the tell is unmistakable: an **order-dependent test** — it passes alone but fails in the full suite, or passes on the first run and fails on the second. This is *never* a logic bug in the test's own assertions; it's leaked state from a sibling test or a previous run, and the fix belongs at the isolation layer — never in reordering tests, adding retries, or sprinkling sleeps, all of which hide the leak and make the suite more fragile over time. **Leaked state** is broader than DB rows: it's stale counters/sequences, orphaned temp files, warm in-process caches, unrestored env vars, or side effects left in a real third-party account.

You have three isolation strategies, each with a real trade-off:

**Transaction-rollback isolation** wraps each test in a DB transaction, rolled back at the end — fast, since nothing durable is ever written. It breaks down the instant any code path issues its own `COMMIT` (migrations, event-outbox patterns, application code that opens its own connection pool) — the harness's rollback simply doesn't cover connections it doesn't own — and it can't test transactional behavior itself. Good default for simple single-connection CRUD; wrong choice once your app uses multiple connections or commits explicitly.

**Truncate-and-reseed** empties tables and repopulates them between tests. It's honest — it doesn't need cooperation from the application, and it handles multi-connection and commit-heavy code correctly — at real speed cost (truncating a large schema in FK-dependency order, per test, adds up). Mitigate by truncating only mutated tables, or between test files rather than every test.

**Per-test schema/namespace** gives each test (or worker) its own schema, dropped afterward — the strongest isolation, and the natural companion to parallelism because there's no shared resource to contend over. The cost is setup time, typically paid down by cloning a pre-migrated baseline schema per worker rather than re-running migrations from scratch each time.

Pick using a decision tree: can you inject a single connection into the app code? → transaction-rollback is available. Does any code path commit explicitly or use multiple connections? → truncate-and-reseed. Need the suite to run in parallel to meet a CI budget? → per-test schema is the robust path.

Isolation solves *cleanup*; construction is a separate concern. The temptation is a **golden seed dataset** — one big shared fixture everyone's tests read from. It feels convenient and becomes a coupling nightmare: test A silently depends on user 42 having exactly three orders; someone adds a fourth for an unrelated test; A breaks with no visible cause. Nobody dares change the seed once it's load-bearing everywhere. The fix is **factories/builders** — helpers that construct exactly the entity graph a given test needs, with unique generated values for unique-constrained fields (never a hardcoded string like `"alice@example.com"` — parallel workers will collide on it), sensible defaults, and override support.

**Teardown** must run unconditionally — in a `finally`/`afterEach`, not only on success — because a test that fails before cleaning up a unique-constrained row will make every subsequent run fail at setup with a *different*, confusing error. Isolation strategies that make cleanup automatic (rollback, truncate-reseed, schema-drop) are inherently safer than relying on disciplined manual teardown in every test body.

Once isolation genuinely holds, you unlock **parallelism** — the biggest speed lever available. Five hundred sequential integration tests at half a second each is four minutes minimum; with real isolation and enough workers, the same suite can finish in under a minute. But it demands real engineering: worker-scoped unique values in factories, worker-scoped connections/schemas, worker-scoped teardown, and an audit for any leftover global in-process state.

**Prove it:** Choose an isolation strategy for a stateful suite and justify it against your Level-4 container choice. Sketch a factory for one core entity. Describe one realistic order-dependent failure and name exactly where in your isolation design it gets prevented.

---

## Level 6 — End-to-End Testing and the Economics of Flakiness

**Capability:** Write E2E tests that survive, and make a disciplined keep-or-demote call on every candidate.

**Concepts in this level's cluster:** the wiring layer (what only E2E catches); the four named sources of flakiness (async races, shared mutable state, network/third-party variance, order dependence); observable condition; auto-retry masking; the keep-or-demote decision; lifetime maintenance cost.

### Teaching

An E2E test's unique value is coverage of the **wiring layer**: configuration, dependency injection, environment variables, network bindings, startup ordering — whether the handler is actually wired into the router, whether the JWT middleware runs in the right order, whether the deployed environment variable is populated. No unit or integration test, however thorough, can see this, because none of them exercise the assembled, configured, *deployed* thing. That value is inseparable from the fragility: every layer the test touches is one more source of non-determinism.

Flakiness is not bad luck — it has four named, fixable sources. **Source 1, and by far the biggest: timing/async races** — asserting before the system has settled (clicking a button and immediately checking for a success message that arrives over an async request). The naive "fix" is a fixed `sleep()`, which is the worst possible solution: too long on a fast day (wastes time), too short on a slow day (still flakes) — simultaneously slower *and* less reliable. The correct fix is waiting on an **observable condition** — a real signal the system produces when it's actually done (an element present with specific text, a status field changed, a response received) — not a guess about duration. This generalizes past browsers: an API-level E2E test should poll a status endpoint or subscribe to a completion event, never sleep.

**Source 2: shared mutable state across tests** — this is exactly the Level 5 problem recurring at the E2E scale; the cure is the same isolation discipline, just at a higher boundary (resetting the whole application's state, not one table). **Source 3: real network and third-party variance** — sandboxes go down, rate limits get hit, DNS adds latency; the spectrum of responses runs from record-and-replay/local fakes (deterministic, but doesn't prove the real integration still works) to accepting the flakiness as the price of realism on a schedule (nightly/pre-release) rather than every commit. **Source 4: order dependence** — often a Source-2 leak, but sometimes subtler: a global config one test mutates and never restores, a rate limiter that fires after the Nth request regardless of which test made it. Diagnose by running the suite with randomized order; if failure rate changes, you have a leak.

The economics matter more than the mechanics. The naive cost of a flaky test is wasted CI minutes; the *real* cost is behavioral. Once red-but-actually-flaky becomes common, the rational team response — re-run until green — becomes policy, and the day a genuine regression lands, it gets re-run away too, because nobody can any longer distinguish "probably flake" from "actually broken." A flaky suite has destroyed the meaning of a red build. **Auto-retry masking** — wrapping flaky tests in a blanket retry — feels pragmatic and is actually catastrophic: it doesn't fix the race or the leak, it hides it, and it treats "sometimes wrong" and "pointing at a real bug" identically. The mature stance: a flaky test is a first-class defect, fixed or deleted on a severity-appropriate timeline, never silenced with retry.

Every candidate E2E test earns a **keep-or-demote** decision, weighing its **lifetime maintenance cost** (runtime, setup, flake risk, ongoing maintenance as the UI/API evolves) against what bug class it catches that nothing cheaper would. If you can name a concrete bug ("this catches a missing middleware registration no integration test can see"), it earns its place. If the best answer is "it tests the whole thing end to end" — vague — it's a candidate to demote: to an integration test (component-interaction bugs without full wiring), to a contract test (interface-agreement bugs, Level 8), or to a unit test (pure logic). Most things written as E2E tests should not be.

**Prove it:** Take a naive E2E scenario with fixed sleeps and incidental assertions; rewrite it to wait on observable conditions and assert on stable signals; list its remaining flake exposures; make the keep-or-demote call and justify it on lifetime cost.

---

## Level 7 — Testing Through the UI vs. Through the API

**Capability:** Choose the cheapest honest entry point for a system-level test, and keep the UI tests you do write resilient.

**Concepts in this level's cluster:** UI-driven test; API-driven test; the resolving principle ("test through the UI only what is genuinely about the UI"); role/accessible-name selector; waiting on observable conditions (applied to UI); page object; screenplay pattern; the API-design feedback loop.

### Teaching

The choice of *entry point* for a system-level test is one of the highest-leverage decisions in this whole topic. A **UI-driven test** launches a real browser and interacts the way a human would — maximally realistic (every layer, including JS, rendering, and browser APIs, actually runs) and maximally fragile: coupled to markup (a renamed CSS class breaks it with zero behavior change), rendering timing (a 50ms-slower spinner under CI load), heavy browser-driver overhead, and vague failure localization (a failed browser test could be JS, network, server, DB, or a stale selector).

An **API-driven test** drives the system through its public API, skipping the browser entirely. It reaches nearly all the same backend behavior — routing, middleware, business logic, database, integrations — because most of what's *interesting* (authorization, validation, persistence, business rules, error handling) lives in the backend, not the rendering layer. It couples only to the API contract (URL shape, request/response schema, status codes) — a surface intentionally designed to be stable — has no rendering timing to race, and runs in milliseconds with a stacktrace pointing straight at your server.

The resolving principle: **test through the UI only what is genuinely about the UI** — a critical user journey where the rendered path itself matters (a multi-step checkout wizard with a third-party payment iframe), rendering/interaction concerns only a browser can verify (keyboard navigation, focus management, drag-and-drop, a CSS animation gating progress), or JavaScript-heavy behavior that lives almost entirely client-side. Everything else — authorization, validation, the happy-path "create an account" flow, the shape of a 404 — pushes down to API (or unit) level. This isn't a binary; it's a dial across a spectrum from "full browser test with real server and DB" down to "unit test with all collaborators doubled," and you draw the line at the seam that matches Level 3's real-vs-doubled logic applied to the rendering layer specifically.

When you do keep a browser test, fix its two fragility sources directly. For **selectors**, target what the element *is to the user* — its ARIA role and accessible name — rather than what it *is in the DOM* (a CSS class, an auto-generated ID, positional XPath). A test that breaks because a class was renamed wasted everyone's time; a test that breaks because "Submit Order" became "Place Order" is doing its job correctly, since that's a real user-facing change. For **timing**, wait on observable conditions exactly as in Level 6 — an element visible, a network request completed, a URL changed — never a fixed sleep.

Unavoidable UI coupling should be *concentrated*, not smeared across forty test files. The **page object** pattern puts all selectors and interactions for one screen behind methods expressed at the level of user intent (`submitOrder()`, not `clickElementWithId('#submit-btn')`) — when the markup changes, you fix one file. The **screenplay pattern** goes further, organizing tests around actors, tasks, and questions, scaling better for large suites of business-level scenarios.

The advanced skill is auditing an inherited, bloated browser suite: for each scenario, ask "if I replaced the browser interaction with a direct API call, would this still catch the same bug class?" If yes, it belongs at the API layer (nothing about the rendering mattered). If no — because the concern really is client-side state, an interaction, or an accessibility behavior — it stays in the browser. This reassignment is not a demotion; an equivalent-coverage API test is strictly better on every axis.

Finally, name the feedback loop to API design: API-level testing is only practical if the backend has a clean, well-specified, session-independent (token-based) public API. If you're forced into browser tests for things that shouldn't need one — because auth only works via a browser session, because there's no documented contract — that's an API-design problem the test suite is surfacing, not a testing problem to route around.

**Prove it:** For a suite of UI-driven E2E tests, build a per-scenario decision table (keep-in-UI vs. reassign, with reasons). For the scenarios that stay, rewrite selectors to role/accessible-name and waits to state-based, and sketch where the page-object boundary would live.

---

## Level 8 — Consumer-Driven Contract Testing

**Capability:** Prove two independently deployed services still agree on their interface, without ever standing both up together.

**Concepts in this level's cluster:** consumer; provider; mock provider; contract; broker/contract registry; provider state; provider verification; can-i-deploy gate; the boundary of what contract testing verifies; distributed monolith.

### Teaching

Integration and E2E tests both struggle with one specific problem: confirming that two *independently deployed* services still agree on their interface. Doing it end-to-end means standing both up together — slow, a coordination bottleneck, and a source of flake that has nothing to do with whether the interface is actually compatible. **Consumer-driven contract testing** (the Pact style) splits the verification into two independent halves, each answerable by one side alone.

Step 1: the **consumer** writes tests against a **mock provider** — a lightweight local stand-in — asserting exactly what it needs: "I call `GET /users/42`, I expect 200 with a `name` and `email` field." This exercises the *real* consumer code (its actual HTTP client, its actual deserialization and business logic) against a controlled double at the network boundary — precisely the right double-line call from Level 3, since you don't own the provider's implementation.

Step 2: as a **byproduct** of that test passing, the library emits a **contract** — a JSON file recording, per interaction, a description, the **provider state** it assumes ("a user with id 42 exists"), the exact request shape, and the response shape the consumer actually verified it can handle (often via flexible structural matchers — "a string field called name" — rather than exact values, so the provider isn't locked to specific test fixture data). Crucially, the contract only records what the consumer *actually uses* — if the consumer never reads a field, the provider stays free to remove it.

Step 3: the contract publishes to a **broker** — a registry storing contracts and verification results, so the provider team never has to coordinate directly with the consumer team to get the latest version.

Step 4: the **provider** pulls the contract in its own pipeline and runs **provider verification**: it starts its real implementation, uses the **provider state** name to set up the precondition via a hook the provider itself writes (insert a row, configure a fixture — the consumer dictates only the *name* of the precondition, never the implementation), replays the exact recorded request, and checks the real response against the contract's expectations. A failing verification means a breaking change is caught in the *provider's own build*, before either side deploys — far earlier and faster than a shared staging environment would ever surface it.

The **can-i-deploy gate** turns this into a release-time check, not just a build-time one: before deploying, query the broker — "is the version I'm about to ship compatible with the versions of my partners that are *actually currently deployed* right now?" This matters because CI verification alone can go stale between a green build and an actual deploy.

Know the technique's **boundary** precisely: contract testing verifies the *shape and semantics of the interface* — status codes, field presence, types — not end-to-end business correctness. A provider can satisfy a contract (return a valid-looking transaction ID) while a business-logic bug (wrong tenant's data resolved) silently exists underneath; that requires an E2E or targeted integration test to catch. It also presumes you can get both teams to actually run verification — an unenforced contract is just a document. And it's a precise fit for microservices/API-design contexts, where teams that deploy independently would otherwise reintroduce a shared-environment bottleneck (a **distributed monolith** in the test pipeline, even if the services are architecturally separate) — contract tests let teams often *stop* spinning up partner services in tests at all.

**Prove it:** For a consumer/provider pair, describe the flow concretely: what the consumer's test asserts, what the generated contract contains for one interaction, what provider state it needs, how the provider verifies it. Name one bug this catches that a single-sided integration test would miss, and one kind of bug it cannot catch.

---

## Level 9 — Environment Management and the Whole Test Architecture

**Capability:** Design the environments and pipeline that keep the entire test strategy fast, trustworthy, and affordable at scale.

**Concepts in this level's cluster:** the tiered pipeline; hermetic environment vs. shared QA environment; ephemeral per-PR environment; secrets/configuration management; seeding and resetting state per environment; taming external dependencies (record-and-replay, sanctioned sandboxes, contracts); pricing the suite (wall-clock, compute, human triage cost); cost-of-a-bug-by-stage.

### Teaching

A strategy is only as good as the pipeline that runs it. The expert skill is a **tiered pipeline**: place each kind of test at the pipeline stage matching its cost, so cheap deterministic signals gate *every* commit while expensive, realistic ones run on a schedule or pre-deploy — never blocking developers for hours on E2E flake.

Concretely: **on every push**, unit tests and container-backed integration tests (Levels 1–5) run — fast, deterministic, locally reproducible, and every test here must own its own state (order-dependent tests do not belong in this tier). **In each service's own pipeline**, contract verification (Level 8) runs — the consumer publishes, the provider verifies, entirely independently of the other service's health, which is exactly what makes independent deployability real rather than aspirational. **After deploy**, a deliberately thin set of smoke/synthetic tests runs against staging or production — not comprehensive coverage, a heartbeat check: one authenticated call, one page load, one message through the queue, confirming the assembled thing is alive.

The core environmental distinction is a **hermetic environment** (each run gets clean, known state, isolated from other runs) versus the **shared QA environment** — one long-lived environment many teams mutate simultaneously, which inevitably becomes a flake-and-contention bottleneck: run A's leftover data corrupts run B's assumptions, a developer's manual debugging session leaves a half-finished transaction, and nobody can tell "was that a real failure or did someone else mangle the environment." The strong modern answer is the **ephemeral per-PR environment**: a full, isolated deployment spun up fresh per pull request and torn down on merge/close, each with its own namespace, database, and seeded state. The cost is real (provisioning dozens of containers per PR is not free), so at scale teams often compromise — ephemeral environments only for actively-changing services, with stable shared backing services for the rest, made *explicit* rather than accidental.

**Secrets and configuration** demand real operational discipline: production credentials never appear in a test pipeline; secrets are never baked into images or committed; every environment (local/CI/staging/production) has its own credential scope granted by identity, not shared passwords. The most common violation is the "convenience secret" — a real API key added years ago to unstick a flaky test, still sitting in CI config with production write access nobody remembers granting.

**Seeding and resetting state** differs by tier: the inner CI tier owns its state entirely (Level-4/5 containers, fresh migrations, factory-seeded per test); ephemeral per-PR environments seed reference data at bootstrap from version-controlled scripts; staging accumulates and gets a periodic reset from an anonymized snapshot (tests here must tolerate extra data, querying for known records rather than total counts); production is never reset, so smoke tests must be read-only or use dedicated test accounts/tenants that leave no visible side effect.

For **external dependencies you don't own** — payment processors, identity providers — there's a hierarchy: **record-and-replay** (capture a real interaction once, replay deterministically; fast and free, but recordings drift from reality over time and must be treated as dated artifacts needing periodic refresh); **sanctioned sandboxes** (more realistic, but inherit real uptime/latency variance — use for pre-deploy checks, not inner-loop CI); and **consumer-driven contracts** (Level 8, applied to the third party if they support it or publish a spec) — the cleanest option, since inner-loop tests then never touch the network at all.

Finally, an expert **prices the suite** explicitly across three dimensions: wall-clock time (how long from push to signal — inner-loop should be minutes, not tens of minutes), compute cost (every container, every parallel pipeline, every ephemeral environment costs money that scales with push frequency), and — the most commonly undercounted — human triage time (a suite affordable in compute but expensive in engineer-minutes spent confirming "was that flake" is not actually affordable). This connects to the general principle of **cost-of-a-bug-by-stage**: a bug is cheapest to fix at the editor, costlier in CI, costlier in staging, most expensive in production — the honest basis for deciding how much to invest in shifting detection left, not an excuse to test everything at every stage. The economic punchline: an unaffordable suite gets disabled, and a disabled suite protects nothing — so every explicit trade-off (a scope cap, a demoted tier, a smaller per-PR footprint) that keeps the suite sustainable is a legitimate engineering decision, as long as it's made visibly rather than discovered the hard way.

**Prove it:** Draw a test-and-environment map for a multi-service system: which tests run on commit, in each service's pipeline, and post-deploy, against which environment. Specify state seeding/reset per environment, secrets handling, and how you tame one external dependency you don't own. Add a cost estimate and one explicit affordability trade-off.

---

## Level 10 — The Coherent Cross-Boundary Test Strategy

**Capability:** Walk into a real multi-service system and design (or repair) the complete testing strategy across every boundary — and defend every placement, including the tests you deliberately didn't write.

**Concepts in this level's cluster:** the organizing principle (cheapest honest level); the five-layer assignment (unit / integration-with-containers / contract / E2E-API-and-UI / production synthetic); the "tests deliberately not written" discipline; pairing the strategy with microservices/API-design decisions; defending cost-vs-risk under pushback; evolving the strategy without letting it decay into the cone.

### Teaching

Every level of this guide has been building toward one **organizing principle**: place every behavior at the cheapest level that can *honestly* verify it. "Honestly" is load-bearing — a test placed too low can be green while the real integration silently breaks (over-mocking, Level 3); a test placed too high re-verifies what a cheaper layer already covers while adding flake and a vague failure message. The principle rejects both "push everything to unit tests" (integration bugs go undetected) and "more realism is always better" (the ice-cream cone, Level 2).

Walk the five layers as a single decision tree. **Isolated logic** — pure computation with no collaborators whose correctness doesn't depend on how anything else behaves — goes to **unit tests**; there's no cheaper honest coverage. (Caveat: a function that calls a repository via an interface can be unit-tested with a stub only if something *else* — an integration or contract test — actually verifies the real repository behaves like the stub claims; otherwise your green unit suite is verifying a fiction.) **Code meeting infrastructure** — any real I/O — goes to **integration tests with containerized dependencies** (Level 4), because only a real engine honestly covers migration behavior, query correctness, transaction semantics, and serialization round-trips; Level 5's data isolation is not optional here, or the tests become order-dependent and self-poisoning. **Services meeting each other** go to **consumer-driven contract tests** (Level 8) rather than a shared environment — the naive alternative recreates a distributed monolith in your pipeline even when the services themselves are properly decoupled. Contracts are most valuable specifically when they *replace* a would-be E2E test that only existed because an engineer was nervous about interface drift; recognizing that nervousness and swapping in a contract + integration-test pair is a named skill.

The **handful of journeys that truly need full realism** — a checkout spanning four services and a real payment provider, a multi-step auth flow — get a deliberately small set of **E2E tests**, split by entry point per Level 7 (API-driven wherever the concern isn't genuinely about the UI; UI-driven only for the few interactions where the DOM behavior itself is the thing under test) and priced per Level 6's lifetime-cost discipline. If you find yourself writing dozens of E2E tests, something upstream is missing — the contract layer, the integration layer, or engineer discipline defaulting to E2E under uncertainty. Finally, **the few things only production can prove** — real CDN behavior, real DNS, real third-party uptime, the schema actually present after a real migration — get narrow, non-destructive **synthetic monitors** (Level 9) running on a schedule in production; they're not a substitute for pre-deploy layers, they cover what pre-deploy fundamentally cannot.

The mark of mastery — the thing that separates this from a well-informed intermediate view — is the **"tests deliberately not written" discipline**: for every expensive test you chose not to write, you can name the specific behavior it would have covered, the failure mode it would have caught, and the *cheaper coverage that actually protects that risk instead* ("no E2E test for preference updates — the provider publishes a contract, the consumer has a response-shape test, and an integration test covers the real repository round-trip; an E2E would only additionally confirm the HTTP call fires in a real environment, which the contract already covers more precisely and without flake"). This is not defensive hand-waving; it's an architectural trace from a failure mode through the layer that actually covers it.

The strategy is not a standalone artifact — it's the testing face of the system's **microservices and API-design** decisions. Every service boundary should appear as a named contract pair; every public endpoint should have a named coverage owner (contract? caller-side integration test? API-E2E?). When a service splits, a contract pair gets added; when two merge, a contract becomes an internal integration test. Defending a choice under skeptical pushback always reduces to the same move: name the specific bug class the proposed extra test would catch that nothing cheaper already catches — "I'd feel better" is a cost with no coverage benefit, and is not a justification. And because suites decay toward the cone under pressure (E2E tests are easy to reach for when uncertain; unit and integration tests require more upfront discipline), the strategy needs active governance — a written E2E budget, a merge-time "which layer does this belong at" review question, a quarterly audit — treated as a living document that tracks the system's actual current shape, not a wiki page nobody revisits.

**Prove it:** Produce a one-page test strategy for a sample multi-service system: assign every significant behavior to a level and justify cost vs. risk; include the pipeline/environment plan; name one contract that replaces a would-be E2E test; list two or three expensive tests you deliberately did *not* write and the cheaper coverage that protects that risk instead; close by naming how the strategy maps onto the system's microservices and API-design decisions.

---

## Glossary

- **API-driven test** — A system-level test that drives the system through its public API rather than a browser UI; reaches nearly the same backend behavior at a fraction of the cost and flake.
- **Async race** — A flake source where a test asserts on a result before the system under test has actually settled.
- **Auto-retry masking** — Wrapping a flaky test in a blanket retry so it eventually goes green; hides the failure signal instead of fixing the cause.
- **Broker / contract registry** — A service (Pact Broker being canonical) that stores published contracts and verification results so consumer and provider pipelines can exchange them without direct coordination.
- **Can-i-deploy gate** — A release check querying the broker to verify a specific version of one service is compatible with the currently deployed versions of its partners before it ships.
- **Confidence vs. cost trade-off** — The principle that more realistic tests catch more bug classes but cost more in speed, setup, flakiness, and failure-localization difficulty.
- **Consumer** — The service/client that calls an interface; its observed usage defines what the contract must guarantee.
- **Consumer-driven contract testing** — A technique (Pact family) where the consumer defines the contract via its own tests against a mock provider, and the provider verifies its real implementation satisfies it, without both services ever running together.
- **Container-per-test vs. shared container** — The Testcontainers granularity trade-off: perfect isolation at heavy startup cost vs. speed requiring data-isolation discipline.
- **Contract** — A precise, machine-readable record of the requests a consumer makes and the responses it expects, generated as a byproduct of the consumer's tests.
- **Cost-of-a-bug-by-stage** — A bug becomes more expensive to fix the later it's caught (editor → CI → staging → production); the honest basis for how much to invest in shifting detection left.
- **Distributed monolith** — Nominally separate services so tightly coupled at the data/API level they must deploy together; defeats the independence contract testing protects.
- **Double drift** — The divergence over time between a test double's behavior and the real collaborator it stands in for.
- **End-to-end (E2E) test** — A test driving the entire assembled system the way a real user or external caller would, through every layer.
- **Ephemeral per-PR environment** — A temporary environment spun up per pull request and torn down on close, giving isolated reproducible state per change.
- **Factory / builder** — A helper that constructs exactly the test data a given test needs, rather than relying on a shared golden dataset.
- **Failure localization** — How precisely a failing test points at the problem's location — sharp for unit tests, vague for E2E.
- **Fake** — A test double that is a real, working, lightweight implementation (in-memory DB, local file store) suitable for tests but not production.
- **Flakiness** — A test passing and failing without code changes; a first-class defect because it degrades trust in red builds.
- **Golden seed dataset** — A single large fixed dataset every test depends on; a coupling nightmare nobody dares change.
- **Hermetic environment** — A test environment where every run starts from clean, known, reproducible state.
- **Ice-cream cone (inverted pyramid)** — A suite dominated by slow, brittle E2E/manual tests atop almost no unit tests.
- **Integration test** — A test exercising two or more real components across at least one real boundary (DB, HTTP call, file system, queue).
- **Lifetime maintenance cost** — The total cost of writing, running, and maintaining a test across its life, weighed against the bugs it actually catches.
- **Mapped port** — The dynamically assigned host port a Testcontainers service binds to, discovered at runtime rather than assumed fixed.
- **Migration behavior** — How schema-change scripts actually run against a real database engine — a class of behavior in-memory substitutes silently misrepresent.
- **Mock** — A test double pre-programmed with expectations that asserts on the interaction (called with specific args, N times).
- **Mock provider** — A stand-in the consumer's tests run against to generate the contract; a Pact-managed artifact, not a hand-rolled mock.
- **Observable condition** — A real, checkable signal a test waits on (element appeared, status changed, response arrived) instead of sleeping a guessed duration.
- **Order-dependent test** — A test that passes alone but fails in the suite (or on rerun), almost always from leaked state, not a logic bug.
- **Over-mocking** — Faking so much of a test's environment that it verifies code talking to a fiction while the real integration is broken.
- **Page object** — A pattern concentrating a screen's UI coupling in one maintainable class instead of scattering selectors across tests.
- **Per-test schema/namespace** — Giving each test its own schema/database for strong isolation that pairs naturally with parallelism.
- **Provider** — The service implementing an interface, verifying its real implementation satisfies every consumer's published contract.
- **Provider state** — A precondition the provider sets up before replaying a contract interaction (e.g., "given a user with id 42 exists").
- **Provider verification** — The provider replaying each contract interaction against its real implementation to confirm compatibility.
- **Record-and-replay** — Capturing real interactions with an external dependency once and replaying them deterministically in tests.
- **Role/accessible-name selector** — Selecting UI elements by semantic role and accessible name rather than CSS class or XPath.
- **Screenplay pattern** — A UI-test structuring pattern organizing tests around actors, tasks, and questions.
- **Shared QA environment** — A single long-lived environment multiple teams exercise simultaneously; a flake-and-contention bottleneck.
- **Smoke / synthetic test** — A deliberately thin post-deploy test confirming the real assembled system is alive.
- **Spy** — A test double wrapping a real/fake collaborator that records how it was called for later inspection.
- **Stub** — A test double returning canned answers without asserting on how it was called.
- **Teardown** — The cleanup phase returning shared state to a known baseline after a test; must run unconditionally.
- **Test boundary spectrum** — The continuum from a single isolated function (unit) to the fully assembled system (E2E), by how much real machinery a test exercises.
- **Test double** — The umbrella term for any stand-in replacing a real collaborator: stub, mock, fake, or spy.
- **Testcontainers approach** — Starting real backing services as disposable containers scoped to the test run, on dynamically mapped ports, torn down after.
- **Testing pyramid** — The canonical proportioning: broad unit base, narrower integration middle, thin E2E cap.
- **Testing trophy** — The critique that integration tests deserve the most weight for systems where user-meaningful behavior lives at the boundary with real collaborators.
- **Tiered pipeline** — A CI/CD pipeline running tests in ascending cost order, each tier failing fast on cheap signals before spending on expensive ones.
- **Transaction-rollback isolation** — Wrapping each test in a DB transaction rolled back at the end; fast, but can't test code that itself commits or spans connections.
- **Truncate-and-reseed** — Emptying and repopulating tables between tests; slower than rollback, but honest and works with commit-heavy code.
- **UI-driven test** — A system-level test driving the real browser UI; maximally realistic and the most fragile/expensive test type.
- **Unit test** — A test isolating one small piece of logic with all collaborators doubled; fast and precise, but proves nothing about integration.
