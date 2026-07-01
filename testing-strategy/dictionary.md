# Testing Strategy & the Test Pyramid — Deciding What to Test, at Which Level, and Why — Dictionary

Every term used across the ten lessons of this guide, defined in plain English and sorted roughly alphabetically.

---

- **Arrange-Act-Assert (AAA)**: The three-phase structure of a well-formed test. Arrange sets up the preconditions and inputs, Act executes the thing under test, and Assert checks that the output or side effect matches what was claimed. Keeping the three phases visually distinct makes tests easier to read and easier to debug when they fail.

- **Assertion**: A statement inside a test that declares what the outcome must be. If the assertion is false at runtime the test fails; if every assertion passes the test passes. A test with no assertions is vacuous — it can never fail and therefore proves nothing.

- **Blast radius (impact)**: How much of the system, data, or user experience is damaged when a given piece of code fails in production. A function that corrupts the primary payments table has a large blast radius; a function that formats a tooltip string has a tiny one. Blast radius is one of the two primary axes of risk.

- **Blast radius of execution**: The scope of side effects that a single test run touches — which processes, databases, queues, or external services are invoked. A test with a large execution blast radius is slower, harder to isolate, and more likely to leave dirty state behind.

- **Branch coverage**: A coverage metric that asks whether both the true and false branches of every conditional have been executed. It catches more gaps than line coverage because a line containing an `if` can be "covered" by line coverage even if only one branch was ever taken.

- **Brittle test**: A test that fails when the implementation changes but the observable behavior does not — for example, a test that asserts the exact sequence of private method calls. Brittle tests slow down refactoring and erode trust because they cry wolf.

- **Canary / progressive release**: A deployment strategy where a new version is rolled out to a small slice of real traffic first, letting you observe real error rates and latency before committing to a full rollout. Canary deployments form part of the safety net that operates after the pre-merge test suite ends.

- **Change-detector test**: A test that does nothing but encode the current implementation and will fail whenever the implementation changes, regardless of whether any externally observable behavior changed. It produces noise rather than signal and should be deleted.

- **Code coverage**: A family of metrics that report which parts of the source code were executed by the test suite. Coverage tells you what ran; it says nothing about whether the assertions were meaningful or whether all important behaviors were exercised.

- **Confidence per dollar**: An informal measure of how much real assurance a test buys relative to the time, infrastructure cost, and maintenance burden it consumes. The goal of test-level selection is to maximize confidence per dollar across the whole suite.

- **Confidence to change**: The degree to which a test suite lets engineers refactor or extend code without fear of silently breaking something. A suite that is both thorough and honest — testing behavior rather than implementation — maximizes confidence to change.

- **Confidence-vs-speed/cost/flakiness trade-off**: The fundamental tension in test design: tests that exercise more of the system provide more realistic confidence but run slower, cost more infrastructure, are harder to diagnose when they fail, and are more prone to flakiness. Every test-level choice is a point on this trade-off curve.

- **Contract test**: A test that verifies the interface between two independently deployable components — typically a consumer and a provider — by checking that the provider's actual responses match the expectations the consumer has recorded. Contract tests catch integration breakage without requiring both sides to be running at the same time.

- **Cost of a bug by where it's caught**: The observation that a bug found by a developer's local unit test costs far less to fix than the same bug found in production, because the feedback loop is shorter, the context is still fresh, and no users have been affected. This is the economic argument behind shift left.

- **Coverage as floor not goal**: The principle that a coverage number is useful as a lower-bound sanity check — "we should at least have run every branch" — but should never be the primary objective. Optimizing for the number rather than for meaningful assertions is a classic Goodhart's law trap.

- **Coverage measures what ran not what was verified**: The core limitation of coverage metrics. A test that calls a function but asserts nothing will show 100% line coverage while proving nothing about correctness. Coverage and adequacy are different dimensions.

- **Coverage target / gate**: A configured threshold that fails the build when coverage drops below a set percentage. Useful as a coarse guardrail against large uncovered additions, but dangerous if treated as a quality proxy, because it incentivizes writing assertions-free tests just to hit the number.

- **Deliberate under-testing**: The conscious decision to invest less test effort in a specific area because a risk analysis has concluded that the likelihood of failure is low, the impact is small, the code is trivially simple, or some other safety net covers it more cheaply. The key word is deliberate — the decision is made explicitly, not by accident.

- **Detectability**: How quickly and clearly a failure in a given piece of code will be noticed once it occurs — whether by automated monitoring, user reports, or internal signals. High detectability reduces the effective risk of a failure because it shortens the time between breakage and recovery.

- **Determinism**: The property of a test that always produces the same result given the same code, regardless of when it runs, on what machine, or in what order relative to other tests. Non-determinism is the root cause of flakiness.

- **Dummy**: A test double that is passed to satisfy a parameter signature but is never actually used in the test. Dummies exist solely to make the code compile or the function signature happy.

- **End-to-end (e2e) test**: A test that exercises the system from the outermost user-facing entry point — a browser, a CLI, an API endpoint — all the way through to real backing services. E2e tests provide the most realistic confidence but are the slowest, most expensive, most flaky, and hardest to diagnose of the three main levels.

- **Ephemeral environment**: A temporary, isolated deployment of the full system (or a significant portion of it) created specifically for a test run and destroyed afterward. Ephemeral environments eliminate shared-state contamination between runs at the cost of provisioning time.

- **Escaped defect**: A bug that reached production without being caught by the pre-production safety net. Escaped defect rate is a primary outcome metric for a testing strategy because it measures what ultimately matters — user-facing failures — rather than proxy metrics like coverage.

- **Everything-is-a-unit-test dogma**: The belief that all tests must be unit tests and any reliance on real collaborators is a sin. This dogma leads to suites so heavily mocked that they verify the implementation rather than the behavior, and integration bugs go undetected.

- **Expensive failure mode**: A specific way a system can break that carries high cost — financial, reputational, safety, or legal. Identifying expensive failure modes is the starting point of risk-based testing; those modes deserve more thorough testing regardless of how likely they are.

- **Failure localization / diagnosability**: How quickly and precisely a failing test points to the broken code. A unit test that fails almost always implicates a single function; a failing e2e test can implicate anything in the stack. Good failure localization reduces mean-time-to-fix.

- **Fake (in-memory implementation)**: A test double that is a real, working implementation of a dependency but simplified for speed or control — for example, an in-memory database that supports the same interface as the production database. Fakes are the most trustworthy kind of double because they exercise real logic.

- **Feature flag**: A configuration switch that enables or disables a feature at runtime without a code deployment. Feature flags allow incomplete features to be merged to trunk safely and support canary releases by exposing new behavior to a fraction of users.

- **Feedback time / feedback loop**: The elapsed time between a developer writing code and receiving a signal that something is broken. Short feedback loops (milliseconds for a unit test, seconds for a local suite) let engineers fix problems while context is still loaded; long feedback loops (hours for a full e2e suite) mean developers have moved on and context-switching is expensive.

- **Fitting strategy to the system**: The practice of designing a test strategy based on the specific architecture, failure modes, change rate, and team dynamics of the system at hand rather than applying a one-size-fits-all pyramid. A data pipeline, a library, a real-time embedded system, and a web monolith each call for different proportions and different safety nets.

- **Flakiness / flaky test**: The property of a test that sometimes passes and sometimes fails without any change to the code under test. Flakiness destroys trust in the suite because it makes red signals ambiguous — was that a real failure or the flake?

- **Fuzzing**: A testing technique that generates large volumes of random or semi-random inputs and feeds them to the system looking for crashes, assertion violations, or unexpected behavior. Fuzzing is especially effective at finding edge cases in parsers, serializers, and input-handling code that human-written tests would miss.

- **Generated code**: Code produced entirely by a tool (a code generator, a protobuf compiler, a scaffold) rather than hand-written by an engineer. Generated code is generally not worth testing directly because the correct target of testing is the generator itself, not its output.

- **Goodhart's law**: The principle that when a measure becomes a target it ceases to be a good measure. In testing, this most commonly manifests when a coverage percentage becomes a CI gate: engineers write assertions-free tests to satisfy the gate, the number stays green, and the quality signal degrades.

- **Heuristic vs law**: A heuristic is a rule of thumb that works well most of the time but admits exceptions based on context. The test pyramid is a heuristic — a sensible default shape for most codebases — not a law that must be obeyed regardless of what the system demands.

- **Ice-cream cone (inverted pyramid)**: The anti-pattern where a test suite has many slow, expensive e2e or manual tests, a moderate number of integration tests, and almost no unit tests. The shape provides poor failure localization, slow feedback, and high maintenance cost relative to the confidence it buys.

- **Implementation detail**: Anything about how a function achieves its result that is not visible through the public interface — private helper methods, internal variable names, the specific algorithm chosen. Tests that assert implementation details become change-detector tests and must be rewritten on every refactor.

- **Integration test**: A test that exercises two or more real components working together — for example, a service method calling a real database or a module collaborating with another module through its actual interface. Integration tests catch contract and wiring bugs that unit tests cannot, at the cost of speed and isolation.

- **Invariant**: A property of a system that must be true before and after every operation, regardless of the specific inputs or sequence of calls. Invariants are the natural targets of property-based tests: "the list is always sorted," "the total balance never goes negative," "serialize then deserialize always recovers the original value."

- **Level-owns-risk mapping**: A written agreement specifying which test level is responsible for covering which category of risk. For example: "unit tests own algorithmic correctness; integration tests own database contracts; e2e tests own the three core user journeys." Explicit mapping prevents gaps and duplicate coverage.

- **Line coverage**: The simplest coverage metric, reporting the percentage of source lines that were executed during the test suite. Line coverage misses the fact that a line with a branching condition may be executed only along one of its paths.

- **Load / performance test**: Tests that drive a system with realistic or beyond-realistic volumes of traffic to verify that it meets latency, throughput, and resource utilization requirements. Load tests answer questions that functional tests cannot: "does it still respond in under 200ms at ten thousand requests per second?"

- **Maintenance cost vs bug-catching value**: The economic lens for evaluating whether a test should be kept, rewritten, or deleted. A test that catches real bugs infrequently but costs significant maintenance time on every refactor may be costing more than it earns.

- **Marginal test value**: The additional confidence or defect-catching capability that one more test adds, given that other tests already exist. As a suite grows, marginal test value generally declines for well-covered areas and remains high in under-tested risky areas.

- **Metrics-as-goals trap**: The failure mode where a team optimizes for the measurement — coverage percentage, test count, pipeline green rate — rather than for the underlying goal of catching real defects and enabling confident change. Closely related to Goodhart's law.

- **Mock**: A test double pre-programmed with expectations about which calls it will receive and in what order. The test passes or fails partly based on whether those interaction expectations were met, making the test sensitive to the sequence of calls rather than only the final state.

- **Mock at the boundary, real within**: A design principle for test doubles: use fakes or mocks only at the outermost boundary of the system under test — at external services, databases, or network calls — and let all internal collaborators run as real code. This preserves integration coverage within the unit while still controlling external dependencies.

- **Mock drift / stale assumption**: The condition where a mock or stub was written to model a collaborator's behavior, but the collaborator's actual behavior has since changed without the mock being updated. The test continues to pass against the old assumption while the real integration is broken.

- **Mocking what you don't own**: The anti-pattern of writing mocks for third-party libraries or framework internals rather than for your own abstractions. Because you do not control the third party's interface, your mock encodes your guess about its behavior — a guess that can be wrong or become stale.

- **Mutant (surviving / killed)**: In mutation testing, a mutant is a slightly modified copy of the source code (for example, a `>` changed to `>=`). A mutant is killed if at least one test fails on it, proving that a test would catch that specific kind of mistake. A surviving mutant is one that all tests still pass on, revealing a gap in the suite.

- **Mutation testing**: A technique for evaluating test suite quality by automatically introducing small, plausible bugs (mutants) into the source code and measuring what percentage the tests catch. Mutation score measures what was verified, not merely what was executed, making it a stronger quality signal than line or branch coverage.

- **Negative space (what not to test)**: The intentional decisions about code that is not worth testing — trivial pass-throughs, third-party internals, generated code, throwaway prototypes. Defining the negative space is as important as defining what to test, because testing everything wastes effort and adds maintenance burden.

- **Nondeterminism (time, randomness, ordering)**: Sources of test variability that are not controlled by the test itself — calls to the current time, random number generation, floating-point rounding, test execution order, network timing. Uncontrolled nondeterminism is the primary cause of flaky tests.

- **Observable behavior**: What a piece of code does that can be seen from outside — return values, thrown exceptions, state changes visible through the public API, and side effects to external systems. Testing observable behavior means the test does not need to change when the implementation is refactored.

- **Observability**: The degree to which the internal state of a running system can be inferred from its external outputs — logs, metrics, traces. Observability forms part of the post-deployment safety net; a highly observable system in production can catch failures that no pre-merge test suite would have found.

- **Only-e2e-is-real dogma**: The belief that unit and integration tests are not worth writing because only a full end-to-end test exercises "real" behavior. This dogma produces ice-cream cone suites with catastrophic feedback times and no ability to localize failures.

- **Outcome metrics (escaped defects / feedback time / trust)**: The three indicators that most honestly reflect whether a testing strategy is working: how many bugs reach production, how quickly developers learn their code is broken, and whether the team trusts the suite enough to act on its signals. These are preferred over proxy metrics like coverage.

- **Parallelization**: Running tests concurrently to reduce total suite execution time. Parallelization requires tests to be fully isolated — they must not share mutable state, rely on execution order, or contend for the same external resources.

- **Pitfall of over-mocking**: See Everything-is-a-unit-test dogma and Mock drift / stale assumption.

- **Property-based testing**: A testing technique where instead of writing specific input-output examples, you specify a general property that must hold for all (or a large random sample of) inputs, and a framework generates the inputs automatically. Property-based tests are effective at finding edge cases that example-based tests miss.

- **Pruning tests / redundant test**: The practice of removing tests that duplicate coverage already provided by other tests at no additional diagnostic value, or tests whose maintenance cost has come to exceed their defect-catching value. A healthy suite requires active pruning, not just accumulation.

- **Public contract**: The externally visible interface of a module or service — the method signatures, return types, thrown exceptions, and documented behavior that callers depend on. Tests should verify the public contract rather than internal mechanics, because the contract is what must remain stable across refactors.

- **Quarantine**: The practice of marking a known-flaky test so it no longer blocks the main pipeline while it is being investigated. Quarantine is a short-term tactic; tests should be root-caused and either fixed or deleted, not left in quarantine indefinitely.

- **Regression / tripwire**: A test that encodes a behavior that was once broken and then fixed, ensuring it does not silently break again. The term "tripwire" emphasizes that the test exists specifically to be tripped if that specific failure recurs.

- **Reversibility**: How easily the effects of a failure can be undone — whether a bad deployment can be rolled back, whether corrupted data can be restored from backup, whether a mistaken action can be cancelled. High reversibility reduces the effective risk of a failure and can justify investing less in preventing it.

- **Risk = likelihood x impact**: The canonical formula for risk prioritization: the probability that something fails multiplied by the cost if it does. High-likelihood low-impact failures and low-likelihood high-impact failures both deserve attention, in proportion to their product.

- **Risk triage**: The process of surveying a codebase or feature and explicitly classifying each area by its risk level so that test effort can be allocated proportionally. Risk triage turns "test everything" into "test the right things at the right depth."

- **Risk-based testing**: The strategy of allocating finite test effort in proportion to the risk of each area — concentrating tests where failure is likely and costly, and deliberately investing less in areas where failure is unlikely, cheap, or easily caught by other means.

- **Root-cause / deflake / delete**: The three-option response to a flaky test: find and fix the underlying source of nondeterminism (root-cause), rewrite the test so it controls its environment better (deflake), or remove the test if it cannot be made deterministic at reasonable cost (delete). All three are valid; leaving it flaky and untreated is not.

- **Round-trip / idempotence property**: A property that says applying an operation and then its inverse (or applying the same operation twice) returns to the original state. "Serialize then deserialize gives back the original object" is a round-trip property. These are natural candidates for property-based tests.

- **Safety net (beyond pre-merge tests)**: The full set of mechanisms that catch bugs beyond the automated pre-merge suite — contract tests, property tests, load tests, canary releases, feature flags, production observability, and on-call alerting. The pre-merge suite is one layer; the safety net is the whole stack.

- **Seeing a test fail (red-first)**: The practice of running a newly written test before the implementation exists, and confirming it fails for the right reason. A test that was never seen to fail could be vacuous, could be testing the wrong thing, or could have a subtle bug that always causes it to pass.

- **Shared mutable state**: Data that is written by one test and readable by subsequent tests — a global variable, a shared database table, a singleton. Shared mutable state is the most common source of test-order dependence and is the primary cause of tests that pass in isolation but fail in a full suite run.

- **Shift left**: Moving quality checks earlier in the development process — catching bugs in unit tests rather than integration tests, in local runs rather than CI, in code review rather than production. "Left" refers to earlier on a timeline where production is on the right.

- **Spy**: A test double that wraps a real implementation but records information about calls — which methods were called, with what arguments, how many times. A spy is used when you want to verify interactions after the fact without fully replacing the collaborator.

- **State verification**: A test approach that checks correctness by inspecting the state of the system after the action — return values, database records, object fields. State verification is generally more robust than interaction verification because it is less sensitive to implementation changes.

- **Stub**: A test double that returns canned responses to specific calls, allowing the test to control the behavior of a dependency without executing its real logic. Unlike a mock, a stub has no built-in expectation that it will be called; it simply stands by to hand back pre-configured values.

- **Suite as a designed system**: The perspective that a test suite is not a bag of independent scripts but a system with its own architecture — tiered pipelines, feedback-time budgets, isolation contracts, ownership boundaries, and active maintenance. Treating it as a designed system means applying the same engineering discipline to the tests as to the production code.

- **System architecture (library/service/pipeline/embedded)**: The structural category of the system being tested — a reusable library, a long-running network service, a batch data pipeline, embedded firmware, etc. Architecture determines what failure modes matter, what test levels are feasible, and what safety net mechanisms are available.

- **Test (executable claim)**: A piece of code that makes a specific, falsifiable claim about the behavior of the system under test and can be run automatically to verify that claim. Its value comes entirely from its ability to fail: a test that cannot fail is not a test.

- **Test data management**: The set of practices for creating, seeding, isolating, and cleaning up the data that tests depend on. Poor test data management is a leading cause of test interdependence and flakiness in suites that touch real or realistic storage.

- **Test double**: Any replacement for a real collaborator used inside a test — includes fakes, stubs, mocks, spies, and dummies. The general term avoids the common conflation of all doubles with "mocks."

- **Test isolation**: The property of a test that its setup, execution, and teardown do not affect the outcome of any other test. Fully isolated tests can run in any order, in parallel, and on any machine and always produce the same result.

- **Test level / test size**: The classification of a test by how much of the system it exercises — unit (one component in isolation), integration (two or more real components), or end-to-end (the full stack). Test level determines the trade-offs of speed, confidence, cost, flakiness, and diagnosability.

- **Test platform / CI investment**: The infrastructure, tooling, and engineering time dedicated to making tests easy to write, fast to run, and reliable to interpret — test runners, CI pipelines, ephemeral environments, coverage tooling, flakiness dashboards. Investment in the platform lowers the marginal cost of writing good tests across all teams.

- **Test pyramid**: The heuristic that a healthy test suite should have many fast unit tests forming a wide base, a smaller layer of integration tests in the middle, and a narrow top of slow e2e tests. The shape reflects the confidence-vs-cost trade-off: invest most heavily where tests are cheapest and fastest.

- **Test seam**: A place in the code where behavior can be changed for testing purposes without modifying the surrounding logic — a constructor parameter, a function argument, a configuration injection point, an interface boundary. Good seams make code testable without requiring rewrites.

- **Test theater**: Writing tests that look thorough — many files, high line coverage, green badges — but provide little real assurance because assertions are trivial or absent, mocks are so pervasive that no real behavior is exercised, or the tests simply encode the current (possibly wrong) implementation.

- **Testing as risk management with a cost**: The framing that testing is not free quality assurance but an investment in reducing risk, and like all risk management it must be calibrated: too little testing means unacceptable risk exposure; too much testing wastes engineering and infrastructure resources. The goal is to find the cost-effective frontier.

- **Testing diamond**: A suite shape with roughly equal numbers of integration tests and unit tests, and fewer e2e tests than integration tests — wider in the middle than at the top or bottom. It arises in systems where integration tests are cheap (for example, a well-seamed service with fast in-memory fakes) and pure unit tests are of limited additional value.

- **Testing in production**: The practice of relying on real production traffic to validate behavior that is impractical or impossible to replicate in a pre-production environment. Requires strong observability, feature flags, canary releases, and fast rollback. It is a complement to pre-merge testing, not a replacement.

- **Testing trophy**: An alternative to the pyramid, popularized in the context of front-end web development, that places integration tests at the widest tier. It reflects the view that, for UIs and component interactions, integration-level tests buy more confidence per dollar than isolated unit tests against heavily mocked collaborators.

- **Third-party / framework internals**: Code owned and maintained by an external team or library that you consume but do not control. Testing its internals is wasteful — you can't fix bugs there — and your tests of it will not survive the library's own version bumps.

- **Throwaway prototype**: Code written to explore a concept or demonstrate feasibility that is explicitly intended to be discarded before production. Investing in a test suite for a throwaway is waste; the code itself is the deliverable.

- **Tiered pipeline (save/commit/merge/nightly)**: The practice of distributing tests across multiple CI stages that run at different points in the development workflow — on save (fastest subset), on commit, on merge to main, and nightly (slowest full suite). Tiering ensures that fast feedback is available early while expensive tests still run regularly.

- **Trivial pass-through / getter-setter**: Code so simple — a property getter that returns a field, a function that forwards its argument unchanged — that a test of it would only encode the implementation. Testing trivial pass-throughs adds maintenance burden without adding safety.

- **Unit test**: A test that exercises a single unit of code — typically one function, class, or module — in isolation from its real collaborators. Unit tests are fast, cheap, and precise, making them excellent for verifying logic; they cannot catch bugs that arise only when components interact.

- **Useless / over-loose test**: A test that always passes because its assertions are so weak that no realistic failure could trigger them — for example, asserting only that a function returns something rather than what it returns. An over-loose test creates false confidence.

- **Volatility / change rate**: How frequently a given piece of code is modified. High-volatility code is more likely to introduce regressions and therefore justifies more test coverage; low-volatility stable code is less likely to break and may be a candidate for deliberate under-testing.

- **Written defaults and guardrails**: Explicit, documented organizational agreements about testing — which test levels own which risk categories, what coverage floors mean, how flakiness is handled, what makes a test acceptable for merge. Written defaults reduce the cognitive load on individual engineers and make strategy legible to newcomers.
