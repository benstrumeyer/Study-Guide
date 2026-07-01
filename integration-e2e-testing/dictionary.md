# Integration, E2E & Contract Testing — Testing Across Boundaries — Dictionary

Every term used across the ten rungs of this guide, defined in plain English and sorted roughly alphabetically.

---

- **API-driven test**: A system-level test that drives the system through its public API rather than through a browser UI. It reaches nearly the same backend behavior as a UI-driven test at a fraction of the cost and flake, because it sidesteps rendering engines, layout timing, and selector coupling entirely.

- **Async race**: A flake source where a test asserts on a result before the system under test has actually finished settling. The classic symptom is a test that passes when the machine is fast and fails when it is slow or under load.

- **Auto-retry masking**: The harmful practice of wrapping a flaky test in a blanket retry policy so it eventually goes green. It hides the failure signal instead of fixing the underlying cause, letting a real bug stay invisible until it bites production.

- **Broker / contract registry**: A service (Pact Broker being the canonical example) that stores published contracts and their verification results so consumer and provider pipelines can exchange them without coordinating deployments directly. It is the handshake point between two independently evolving services.

- **Can-i-deploy gate**: A release check that queries the broker to verify whether a specific version of one service is compatible with the currently deployed versions of all its partners before that version is allowed to ship. It is the enforcement mechanism that makes contract testing actionable in a CD pipeline.

- **Confidence vs. cost trade-off**: The principle that more realistic tests catch more classes of bugs — mismatched schemas, wrong SQL, network serialization errors — but cost more in execution time, setup complexity, flakiness, and failure-localization difficulty. Every testing decision is a point on this curve.

- **Consumer**: The service or client that calls an interface and whose observed usage patterns define what the contract must guarantee. If the consumer never reads a field, the provider is free to remove it; if the consumer reads it and the contract captures that, the provider cannot.

- **Consumer-driven contract testing**: A technique (associated with the Pact family of tools) in which the consumer defines the contract through its own tests against a mock provider, publishes that contract to a broker, and the provider verifies its real implementation satisfies it — all without both services ever running together in the same process.

- **Container-per-test vs. shared container**: The granularity trade-off in Testcontainers usage. A fresh container per test gives perfect isolation at heavy startup cost; a single shared container across the suite is fast but requires explicit data-isolation discipline to prevent tests from trampling each other.

- **Contract**: A precise, machine-readable record of the requests a consumer makes to a provider and the responses it expects back, generated as a byproduct of running the consumer's tests against a mock provider. It captures only what the consumer actually uses, not the provider's full API surface.

- **Cost-of-a-bug-by-stage**: The principle that a bug becomes more expensive to fix the later in the delivery pipeline it is caught — cheapest at the editor, costlier in CI, costly in staging, most costly in production. It is the honest basis for deciding how much to invest in shifting detection left, rather than an excuse to test everything.

- **Distributed monolith**: A set of nominally separate services so tightly coupled at the data or API level that they must be deployed together to function. It defeats the independence that contract testing and per-service pipelines are designed to protect and is a signal that service boundaries were drawn in the wrong place.

- **Double drift**: The divergence that accumulates over time between a test double's behavior and the real collaborator it stands in for. As the real collaborator evolves and the double is not updated, tests continue passing green while the actual integration is quietly broken.

- **End-to-end (E2E) test**: A test that drives the entire assembled system the way a real user or external caller would — through the real UI or the public API and every layer behind it, including databases, queues, and third-party calls. It has the highest confidence and the highest cost of any test type.

- **Ephemeral per-PR environment**: A temporary environment spun up automatically for each pull request and torn down when the PR closes, giving every change isolated, reproducible state without contending with other teams. It makes E2E and smoke tests much more trustworthy than running them against a shared environment.

- **Factory / builder**: A helper that constructs exactly the test data a given test needs — the right entity with the right fields set — rather than relying on a large shared golden dataset. Factories keep each test self-describing and prevent the coupling that makes shared seeds brittle.

- **Failure localization**: How precisely a failing test points to the location of the problem. A unit test failing on a single function points sharply; an E2E test failing anywhere in a call chain that touches ten services points vaguely, making diagnosis slow and expensive.

- **Fake**: A test double that is a real, working, lightweight implementation of a collaborator — such as an in-memory database, a local SMTP stub, or an in-process message bus — that behaves correctly enough for tests but is unsuitable for production scale.

- **Flakiness**: The behavior of a test that passes and fails without the production code changing, caused by timing dependencies, leaked state, network instability, or environmental differences. Flakiness is treated as a first-class defect because even one flaky test degrades trust in every red build.

- **Golden seed dataset**: A single large fixed dataset that every test in a suite depends on, loaded once and left in place. It becomes a coupling nightmare — tests rely on the presence and shape of specific rows, nobody dares change it, and test failures often trace to stale assumptions about shared data.

- **Hermetic environment**: A test environment designed so that every run starts from clean, known, reproducible state, isolated from other concurrent runs. Hermeticity is the property that makes a test suite trustworthy enough to gate a release.

- **Ice-cream cone (inverted pyramid)**: The anti-pattern of a test suite dominated by slow, brittle end-to-end and manual tests sitting atop almost no unit tests. It produces slow CI, constant flake, distrust in the suite, and a team that manually verifies more than it automates.

- **Integration test**: A test that exercises two or more real components against each other, crossing at least one real boundary such as a database connection, an HTTP call, a file system read, or a message queue publish. It sits between a unit test and a full E2E test in confidence and cost.

- **Lifetime maintenance cost**: The total cost of writing, running, and maintaining a test across its entire life — including the time spent diagnosing flake, updating it after refactors, and keeping its environment running. This cost, weighed against the bugs the test would actually catch, is the honest basis for deciding whether to keep, demote, or delete it.

- **Mapped port**: The dynamically assigned host port that Testcontainers binds a containerized service to at startup. Tests discover the correct port at runtime rather than assuming a fixed one, which prevents port collisions and enables multiple parallel test runs on the same machine.

- **Migration behavior**: The actual behavior of schema-change scripts (migrations) as they run against a real database engine — covering constraint checks, index creation order, data type coercions, and engine-specific quirks. In-memory database substitutes silently skip or misrepresent this class of behavior, which is one of the strongest arguments for running tests against a real engine.

- **Mock**: A test double that is pre-programmed with expectations and verifies them: it asserts that a method was called, with given arguments, a given number of times. It combines the behavior of a stub with active assertions, making it the most opinionated kind of double.

- **Mock provider**: A stand-in that the consumer's tests run against to generate the contract, recording the interactions without the real provider present. It is a Pact-managed artifact, not a hand-rolled mock, so the recorded interactions become the contract file.

- **Observable condition**: A real, checkable signal that a test waits on — an element appeared in the DOM, a status field changed value, a response arrived — rather than sleeping a guessed number of milliseconds. Tests that wait on observable conditions are inherently more resilient than those that sleep.

- **Order-dependent test**: A test that passes in isolation or in one run order but fails when suite order changes, almost always because a previous test left state behind that this test accidentally depends on. Order-dependence is a symptom of leaked state, not a logic bug in the test subject.

- **Over-mocking**: The failure mode where so much of the code under test's environment is faked that the test ends up verifying code talking to an elaborate fiction. The test suite stays green while the real integration quietly diverges.

- **Page object**: A design pattern that concentrates the UI coupling for a given screen or component in one maintainable class, instead of scattering selectors across every test. When the markup changes, only the page object needs to be updated.

- **Per-test schema/namespace**: An isolation strategy that gives each test its own database schema, namespace, or database instance, so test data never bleeds between tests. It pairs naturally with parallel execution because there is no shared state to contend over.

- **Provider**: The service that implements an interface and must verify that its real implementation still satisfies the contracts published by every consumer that depends on it. The provider runs verification as part of its own CI pipeline without knowing anything about the consumer's internals.

- **Provider state**: A precondition the provider sets up before replaying a specific contract interaction — for example, "given a user with id 42 exists" — so that the interaction's assumptions hold when the provider's real code handles the request.

- **Provider verification**: The step in which the provider replays each interaction from a published contract against its real running implementation to confirm it still satisfies every consumer's expectations. A failing verification is a breaking change signal before either service is deployed.

- **Record-and-replay**: A technique for testing integrations with external dependencies you do not own — capturing real HTTP interactions once and replaying them deterministically in future test runs. It avoids hammering third-party rate limits and makes tests reproducible, at the cost of drift when the external API changes.

- **Role/accessible-name selector**: A UI-test selector strategy that targets elements by their semantic role (button, heading, dialog) and accessible name (label text) rather than by CSS class, XPath, or internal test IDs. Role-based selectors are resilient to visual redesigns and reinforce accessible markup as a side effect.

- **Screenplay pattern**: A UI-test structuring pattern that organizes tests around actors (who), tasks (what they do), and questions (what they assert), rather than around page objects or raw driver calls. It scales better for large suites and keeps tests readable as business-level descriptions of behavior.

- **Shared QA environment**: A single long-lived environment that multiple teams or CI jobs exercise simultaneously. It is a flake-and-contention bottleneck: tests interfere with each other's data, deployments step on in-flight runs, and failures are hard to attribute to a specific change.

- **Smoke / synthetic test**: A deliberately thin test run after a deployment against a staging or production environment to confirm the real assembled system is alive and its critical paths respond. It is not a full regression suite; its job is fast go/no-go confidence that the deploy succeeded.

- **Spy**: A test double that wraps a real (or fake) collaborator and records how it was called — which methods, with which arguments, how many times — so the test can inspect those calls afterward without replacing the collaborator's real behavior.

- **Stub**: A test double that returns canned, predetermined answers so the code under test has something to work with. It does not assert on how it was called; it only provides a scripted response to keep the code path moving.

- **Teardown**: The cleanup phase of a test (or test suite) that returns shared state to a known baseline after the test completes. A test that fails to clean up after itself will eventually corrupt a later test's assumptions, producing mysterious failures that reproduce only in certain run orders.

- **Test boundary spectrum**: The continuum along which any test is placed by how much real machinery it exercises, from a single isolated function at one end (unit) to the fully assembled system driven by a real user or caller at the other (end-to-end). Every testing decision is a point placement on this spectrum, with confidence and cost both rising as you move toward the end-to-end pole.

- **Test double**: A general umbrella term for any stand-in that replaces a real collaborator in a test. The four species — stub, mock, fake, spy — differ in what they do with calls they receive and whether they make assertions.

- **Testcontainers approach**: A library-level technique for starting real backing services (databases, message brokers, caches) as disposable Docker containers scoped to the test run, reachable on dynamically mapped ports, and automatically torn down when the run ends. It eliminates the "mock the database" vs. "share a fragile instance" false dichotomy.

- **Testing pyramid**: The canonical default proportioning of a test suite: a broad base of fast, cheap unit tests, a narrower middle band of integration tests, and a thin cap of slow, expensive end-to-end tests. The shape encodes the principle that you should have many more fast tests than slow ones.

- **Testing trophy**: The alternative shape proposed for web and application codebases where integration tests deserve the most weight, because the most meaningful user behavior lives at the boundary between code and its real collaborators. It critiques a pure unit-heavy pyramid as testing implementation details rather than behavior.

- **Tiered pipeline**: A CI/CD pipeline organized so that tests run in ascending cost order — fast unit and integration checks on every commit, slower real-environment tests on merges or a schedule, and expensive E2E suites only pre-deploy. Each tier fails fast on cheap signals before spending money on expensive ones.

- **Transaction-rollback isolation**: A test isolation strategy that wraps each test in a database transaction and rolls it back at the end, leaving the schema clean for the next test. It is fast and produces no lasting state, but it cannot test code that itself commits a transaction or that opens multiple independent connections.

- **Truncate-and-reseed**: A test isolation strategy that empties tables and repopulates them with known fixture data between tests. It is slower than transaction rollback but honest: it exercises the same code paths production uses and works with code that commits its own transactions.

- **UI-driven test**: A system-level test that drives the real browser UI, automating clicks, form fills, and navigation through a real rendering engine. It is maximally realistic — covering JavaScript execution, CSS rendering, and browser APIs — and the most fragile and expensive test type in the suite.

- **Unit test**: A test that isolates one small piece of logic — a single function or class — with all collaborators replaced by test doubles. It runs in milliseconds and pinpoints failures precisely, but proves nothing about whether components integrate correctly.
