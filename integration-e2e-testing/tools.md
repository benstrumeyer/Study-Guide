# Integration, E2E & Contract Testing: Tools

> The staff engineer's instrument panel for testing across boundaries — what each tool actually tells you, how a pro drives it, and the question it can never answer.

The tools of this domain are not a language or a framework. They are the instruments you reach for when a test spans more than one real component — a test runner that can hold a container up while it runs, a real database in a throwaway box, a browser you drive like a user, a contract broker that lets two services agree without meeting. This page is the panel of those instruments. It assumes the vocabulary of [the concepts ladder](./concepts.md): the test boundary spectrum, the test-double line, disposable real infrastructure, the flake economics, and the UI-vs-API entry-point decision. Read those first; this page tells you which instrument to reach for once you know what you're trying to see.

The staff move that runs through everything here: you do not pick a tool because it is fashionable. You pick the *cheapest instrument that can honestly answer the question in front of you*, and you refuse to let a fancier one lie to you more expensively.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| **Test runner (with lifecycle hooks)** | "Did these real components produce the right behavior together — and did each test start from clean state?" | Every integration or E2E test; it is the frame everything else hangs on. Its setup/teardown ordering *is* your isolation. |
| **Disposable real dependencies (Testcontainers-style)** | "Does my code work against the *real* engine — real SQL dialect, real constraints, real migrations — not an in-memory pretender?" | When you decided a collaborator you own (DB, broker, cache) should run for real (Rung 4). |
| **Browser driver (Playwright / Selenium / Cypress class)** | "Does the actual user-facing path work end to end, in a real rendering engine?" | Only for journeys that are genuinely *about* the UI. Everything else goes down a level. |
| **HTTP/API client in tests** | "Does the fully assembled backend behave correctly at its public seam?" | The default entry point for system-level tests — same coverage as UI, a fraction of the flake. |
| **Contract framework + broker (Pact-style)** | "Do two independently deployed services still agree on their interface, without standing both up?" | Cross-service boundaries where a shared E2E environment is the bottleneck (Rung 8). |
| **Test-double library (stubs/mocks/fakes/spies)** | "What does my code do when the thing it can't run for real returns X?" | The seams you deliberately chose *not* to make real: slow, costly, external, non-deterministic. |
| **Data factories / builders** | "Can this test construct exactly the state it needs, and nothing it doesn't?" | Any stateful suite. The alternative — a giant golden seed — is a slow-motion coupling disaster. |
| **CI pipeline + container runtime** | "Which tests gate this commit, which gate this deploy, and is the whole thing still affordable?" | The orchestration layer of the entire strategy (Rung 9). |
| **Traces / structured logs / correlation IDs** | "When a multi-component test failed, *which* component was wrong?" | Failure localization — the difference between a 5-minute and a 5-hour debug. |

---

## Core tools, deeply

### The test runner and its lifecycle hooks

**What it is.** Your ordinary test runner — but at this layer you stop caring about the assertion library and start caring about the *lifecycle*: the before-all, before-each, after-each, after-all seams, and how it parallelizes. In integration and E2E testing, those hooks are not boilerplate. They are where your isolation strategy lives.

**How a staff engineer actually uses it.** The tutorial teaches you to put `expect` calls in the body. The real work is in the margins: bringing a container up once in before-all so a hundred tests share it, and resetting *data* (not the whole engine) in before-each so they don't poison each other — the truncate-reseed or transaction-rollback discipline from Rung 5. A staff engineer treats the hook ordering as a design decision and can tell you, for any given suite, exactly what state each test can assume on entry and what it is obligated to leave behind. They also know their runner's parallelism model cold, because a suite that shares one database and runs tests concurrently will produce order-dependent flake that looks like a logic bug and isn't.

**One power move.** Bind the *scope* of your expensive resource to the *slowest acceptable reset*. Start the real dependency once at the highest scope you can (per file, per worker), and isolate per-test with the cheapest reset that is still honest — a transaction that rolls back where nothing commits, a truncate where things do. That single alignment is the difference between a 40-second suite and a 40-minute one, with identical coverage.

**Its blind spot.** The runner reports pass/fail; it cannot tell you whether green is *earned*. A suite where every collaborator is faked passes beautifully while the real integration is broken. The runner will never warn you that you are testing a fiction — only a human reading the test-double line can.

### Disposable real dependencies (the Testcontainers pattern)

**What it is.** A library that starts a genuine backing service — Postgres, Redis, Kafka, a message broker — inside a container scoped to your test run, reachable on a dynamically mapped port, and thrown away when the run ends. You get the real engine with none of the shared-environment contention.

**How a staff engineer actually uses it.** Not "a fresh container per test" — that is the naive default that makes people conclude containers are too slow. They start *one* real instance per suite or per worker, wait on a genuine readiness signal (the port accepts connections, the service answers a health probe) rather than a fixed sleep, apply the *same migrations production uses* against it, and then lean on data-level isolation for per-test cleanliness. The point is not merely "a database exists." The point is that this is the exact engine, the exact SQL dialect, the exact constraint and trigger behavior, the exact migration path production runs — so the "works against SQLite, explodes against Postgres" class of bug dies here instead of in prod.

**One power move.** Run your real migrations against the throwaway container as part of setup. Now a broken migration fails a *test*, in a branch, in CI — the cheapest possible place — instead of failing a deploy at 2 a.m. against the genuine article.

**Its blind spot.** It proves your code works against that engine *in isolation*. It says nothing about whether the network between services in production behaves the same, whether the managed cloud version of that database has different limits or extensions, or whether the config you run in CI matches the config you run in prod. A green container test and a broken production config can coexist happily.

### The browser driver (Playwright / Selenium / Cypress class)

**What it is.** A tool that drives a real browser the way a user would — clicking, typing, navigating — and asserts on what the page actually shows. The most realistic instrument you own, and the most expensive and flaky.

**How a staff engineer actually uses it.** Sparingly, and defensively. They test through the UI only what is genuinely *about* the UI — a critical journey, a rendering or interaction concern only a browser can verify — and push everything else to the API layer (Rung 7). When they do write a browser test, they select elements by *user-facing role and accessible name*, not by brittle CSS selectors or XPath that shatter when a designer renames a class. They *wait on application state* — an element appeared, a status changed — never on a guessed number of milliseconds. And they keep the inevitable UI coupling behind a page-object or screenplay boundary so a markup change touches one file, not forty. See [the Playwright guide](../playwright/_index.md) for the concrete driver.

**One power move.** Reuse an authenticated session instead of driving the login form before every test. Logging in through the UI on every scenario is slow, flaky, and tests the same three fields a thousand times. Establish auth once, replay the stored state, and spend your browser budget on the journey that actually matters.

**Its blind spot.** It tells you *that* the user path broke, rarely *where*. A red browser test can mean a backend bug, a serialization drift, a slow network, a race, or a renamed button — the instrument cannot distinguish them. It is a smoke alarm, not a diagnosis.

### The in-test HTTP/API client

**What it is.** Plain code that drives your system through its public API — the same handlers, services, database, and integrations a real caller hits — without the browser.

**How a staff engineer actually uses it.** As the *default* system-level entry point. It reaches almost all the behavior a UI test does at a fraction of the cost and flake, because it skips the entire brittle rendering layer. The mature instinct, staring at a bloated browser suite, is to reassign most of its scenarios here without losing real coverage. An API test that exercises the assembled backend against real containerized dependencies is often the single highest-leverage test in the whole strategy.

**One power move.** Drive the API against the *fully wired* app — real router, real middleware, real DB container — in one process. You catch wiring, serialization, auth, and config bugs that unit tests never see, while staying fast and debuggable enough to run on every push.

**Its blind spot.** It cannot see the browser. Rendering bugs, client-side state, layout, interaction timing — the things that are actually about the UI — are invisible to it. That residue is exactly, and only, what your small browser suite is for.

### Contract framework and broker (the Pact pattern)

**What it is.** A tool that lets a consumer and a provider verify they still agree *without ever running together*. The consumer tests against a mock provider and, as a byproduct, emits a contract — a precise record of the requests it makes and responses it expects. The provider replays that contract against its real implementation. A broker stores the contracts and verification results and answers "can I deploy?"

**How a staff engineer actually uses it.** To *delete* a whole class of expensive shared-environment E2E tests. Instead of standing up both services (and their dependencies) to prove they agree, each pipeline verifies its own half independently — the instant a provider drops a field a consumer relies on, the provider's own build goes red. They wire *provider states* so the provider can set up the precondition an interaction assumes, publish contracts to the broker, and gate deploys on the can-I-deploy check so an incompatible version never ships. See the dedicated [contract-testing guide](../contract-testing/_index.md) for the full treatment.

**One power move.** Put the can-I-deploy gate in the release pipeline, not in a human's head. Now "is version 4.2 of the checkout service compatible with what's actually deployed of its partners?" is answered by the broker before release, automatically, instead of discovered in production.

**Its blind spot.** It verifies the *shape and semantics of the interface* — not end-to-end business correctness. Two services can satisfy every contract and still produce a wrong result together, because the contract never asserted the business outcome, only the message shape. It also presumes you can coordinate with or control both sides; against a third party who won't play, it does nothing.

### Test doubles: stubs, mocks, fakes, spies

**What it is.** The library that stands in for a collaborator you chose not to run for real. Four distinct tools, and using the right word forces you to know which job you're doing: a **stub** returns canned answers; a **mock** is pre-programmed with expectations and asserts on the interactions; a **fake** is a real, lightweight working implementation; a **spy** records calls for later inspection.

**How a staff engineer actually uses it.** Only past the test-double line — for the slow, costly, external, non-deterministic seams (a payment gateway, an email provider, a flaky upstream you don't own). They pick the *kind* deliberately: a fake in-memory implementation when the code just needs a working collaborator, a mock only when the *interaction itself* is the behavior under test. They are allergic to mocking their own database, because that is exactly where integration bugs hide.

**One power move.** Prefer a fake over a pile of stubs whenever the collaborator has real behavior worth exercising. A stub-per-call test ossifies around your implementation and asserts a fiction; a good fake lets the test exercise real logic against a lightweight-but-honest stand-in.

**Its blind spot.** A double is a snapshot of your *belief* about the real thing, frozen in time. When the real service evolves and your double doesn't, the test stays green while reality diverges — the over-mocking failure mode. No mock can tell you it has drifted from the truth; only a contract test or a real-dependency test can.

### Data factories and builders

**What it is.** Small constructors that build exactly the objects a test needs — a user, an order, a subscription — with sensible defaults and per-test overrides, instead of leaning on one giant shared seed dataset.

**How a staff engineer actually uses it.** Every test asks for precisely the state it exercises and nothing more, so the test *reads* as a statement of its own preconditions. They avoid the "golden dataset" that every test secretly couples to and that nobody dares change, because that dataset is a distributed coupling that turns one schema change into a hundred broken tests. See [test-data-management](../test-data-management/_index.md) for the deep version.

**One power move.** Make factories produce the *minimum valid* object by default and force the test to name only the fields it cares about. A test that says "a user with a canceled subscription" and nothing else is self-documenting and survives schema churn that a fully-specified fixture would not.

**Its blind spot.** Factories build the state you *thought of*. They cannot generate the malformed, adversarial, or edge-case data you didn't imagine — that's the territory of property-based and fuzz testing, a different instrument entirely.

### CI pipeline and container runtime

**What it is.** The orchestration layer — the runner of runners — that decides which tests execute on which trigger, provides the Docker (or equivalent) runtime the container tests need, and enforces the cost budget.

**How a staff engineer actually uses it.** To place each test where it belongs: fast unit and container-backed integration tests gate *every* commit; contract verification runs in each service's own pipeline; a deliberately thin set of smoke or synthetic tests runs *after* deploy against staging or prod. They never block a developer on hours of E2E flake. They put an actual price on the suite — wall-clock, compute, human triage — and make explicit tradeoffs to keep it affordable, because an unaffordable suite gets disabled, and a disabled suite protects nothing. See [testing-in-ci](../testing-in-ci/_index.md).

**One power move.** Split the pipeline by *trust and speed*, not by test type. The gate that must be green to merge holds only the fast, deterministic tests; the slow, real, occasionally-flaky ones run on a schedule or pre-deploy where their flake can't hold the team hostage.

**Its blind spot.** The pipeline enforces *your* placement decisions; it has no opinion on whether they're correct. It will happily run an ice-cream-cone suite forever, burning hours per build, and never suggest that most of those E2E tests belong three levels down.

### Traces, structured logs, and correlation IDs

**What it is.** The observability you build *into the system under test* so that when a multi-component test fails, the failure names its own location — a correlation ID that threads a single request across service boundaries, structured logs you can pin to a specific test, distributed traces that show which hop was slow or wrong.

**How a staff engineer actually uses it.** As the antidote to the browser driver's blind spot. When an E2E test goes red, the correlation ID turns "something in the whole system broke" into "the payment service returned a 500 on this exact request." They capture the trace and the relevant logs *as an artifact of the failing run* so a flake that won't reproduce still left evidence behind.

**One power move.** Stamp every test run with an identifier that flows through to the system's logs and traces. Now the failing test and the server-side story of *why* are joined by a single searchable key — you stop guessing and start reading.

**Its blind spot.** Observability shows you *what happened*, not *what should have*. It localizes the fault brilliantly and judges correctness not at all. And instrumentation you didn't add before the incident is not there when you need it — which is the whole point of the setup section below.

---

## Choosing under pressure

**"A cross-service integration keeps breaking in the shared environment."** Reach for the **contract framework** first, not another E2E test. The shared environment is the disease; a consumer-driven contract that each pipeline verifies independently is the cure. Save the full-system test for the one journey that genuinely needs both services live.

**"A test passes alone and fails in the suite."** Do not touch the test logic. Reach for the **runner's lifecycle hooks** and your **isolation strategy** — this is leaked state from a sibling test almost every time (Rung 5). The fix is at the isolation layer: transaction-rollback, truncate-reseed, or per-test schema.

**"An E2E test flakes intermittently in CI."** Reach for **traces and the correlation ID** to see *where* it broke, then classify the flake source: timing/async race (fix by waiting on an observable condition, never a sleep), shared state (isolation), or real network variance. Only after you know the source do you decide fix-or-demote. Never bury it under a blanket auto-retry — that masks the one real failure you'll need someday.

**"We need confidence my code works against the real database."** Reach for **disposable real dependencies** with your **real migrations** applied and **factories** building the state. Not an in-memory fake — the whole value is the real engine's real behavior.

---

## Setup that pays rent

The staff move is that the incident is not the time to add logging. These are the things you wire in *before* you need them, so that when a boundary test goes red at the worst possible moment, the instruments are already on.

- **Correlation IDs threaded end to end, before the first E2E test.** When a full-system test fails at 4 p.m. on release day, the ID that ties the failing request to the server-side story is either already flowing or it isn't. You cannot add it after the failure.

- **Real migrations wired into container setup from day one.** Make the throwaway database build itself the way production does. A broken migration should fail a branch's tests, not a deploy — and that only happens if the plumbing was there first.

- **Isolation strategy decided and encoded in shared hooks, not left to each test author.** Pick transaction-rollback / truncate-reseed / per-test schema *once*, put it in the runner's setup, and make it the default every test inherits. Order-dependent flake is what you get when this is improvised per test.

- **A contract broker and a can-I-deploy gate stood up before the second service ships.** The moment two services deploy independently, the coordination cost is already there; the broker is how you pay it in CI instead of in production incidents.

- **The pipeline split by trust before the suite gets slow.** Decide which tests gate a merge and which run pre-deploy while the suite is still small. Retrofitting that split onto an hour-long everything-blocks-everything pipeline is far harder than designing it in.

- **Failure artifacts captured automatically — traces, logs, screenshots, the container's state on failure.** A flake that won't reproduce still has to leave evidence. Configure the run to preserve it, because the failure you most need to understand is the one that only happened once.

- **Session/auth reuse and test-data factories established early.** These feel like conveniences until the suite is large; then they are the difference between an affordable suite and one the team quietly disables.

---

## See also

- [Concepts ladder](./concepts.md) — the ten rungs these instruments serve.
- [Debugging at staff level](./debug.md) — when the instruments show red, this is how you read them.
- [L04: real dependencies with testcontainers](./lessons/L04-real-dependencies-testcontainers.md) and [L07: UI vs API testing](./lessons/L07-ui-vs-api-testing.md) — the two rungs most about tool choice.
- Sibling guides: [contract-testing](../contract-testing/_index.md), [test-data-management](../test-data-management/_index.md), [playwright](../playwright/_index.md), [testing-in-ci](../testing-in-ci/_index.md).
