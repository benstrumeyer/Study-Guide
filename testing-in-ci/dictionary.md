# Testing in CI & Flaky-Test Reliability — A Green Build You Can Actually Trust — Dictionary

Every term used across the ten lessons of this guide, defined in plain English and ordered roughly alphabetically.

---

- **Accidental end-to-end test**: A test that spins up far more real machinery than its name implies — spinning a full server, connecting to a real database, rendering an entire UI stack — while appearing in the unit or integration suite. It inflates runtime without delivering the isolation guarantees of a unit test or the coverage breadth of a deliberate end-to-end test.

- **Async timing flake**: A flake caused by a test not properly awaiting an asynchronous operation, so it sometimes checks the result before the operation has finished. The test may pass when the machine is fast and fail when it is under load, because the timing of completion varies.

- **Band-aid (vs. real fix)**: A change that lowers a flake's observed failure rate — such as inserting a longer sleep — without removing the underlying nondeterminism. A real fix eliminates the nondeterminism itself, making the failure impossible rather than merely less probable.

- **Base branch**: The branch a change is intended to be merged into (typically `main` or `develop`). Checking whether the base branch itself is red before diagnosing a failure tells you whether the breakage pre-existed your change or was introduced by it.

- **Blast radius**: How far a change can plausibly reach through the codebase — which modules it might affect, directly or transitively. Blast radius reasoning is used to size how much of the test suite a given change should trigger.

- **Blocks merge vs. informs**: The distinction between a gate that must pass before a change can be merged (a hard requirement) and a check that merely reports information without blocking the merge. Understanding which category a check falls into determines how seriously a team treats a failure.

- **Cadence**: The schedule on which an expensive check is run — nightly, weekly, or scoped to changed files — rather than on every push. Cadence choices balance thoroughness against the cost of running slow or resource-intensive tools continuously.

- **CI run**: A single execution of the pipeline triggered by an event, consisting of a sequence of ordered steps or jobs and ending in an overall pass or fail result. Each run is independent; it starts from a clean state on its runner.

- **Compile/install failure**: A CI failure that occurs before any tests run, because the code could not be compiled or dependencies could not be resolved. It is distinct from a test assertion failure and usually points to a configuration or dependency problem rather than application logic.

- **Continuous integration (CI)**: The practice of automatically running the same build and test checks in the same way on a neutral shared machine for every change, so a passing build means the same thing to everyone on the team. Its core value is a fast, standardized feedback loop.

- **Coverage**: A measure of how much of the codebase actually executed during the test run, typically expressed as a percentage of lines, branches, or statements. High coverage proves a line was reached; it does not prove its behavior was meaningfully asserted.

- **Coverage as a floor**: The practice of using coverage primarily to catch untested files and to track trends over time, rather than as a hard target to be maximized. A floor surfaces obvious gaps; treating coverage as a target invites gaming.

- **Coverage gaming**: Writing assertion-free or trivially-asserting tests whose only purpose is to execute lines and raise the coverage number. It produces a false sense of safety because covered code is not the same as verified code.

- **Dependency graph**: A model of which modules, packages, or files depend on which others, used to determine the set of tests a given change can possibly affect. A sound dependency graph must follow transitive dependencies, not just direct ones.

- **Determinism**: The property that a test produces the same result every time it is run against the same code, regardless of when it runs, in what order, or on what machine. A test that is not deterministic cannot be trusted.

- **Deterministic reproduction**: The ability to make a flaky test fail on demand and reliably, rather than intermittently. Techniques include tight retry loops, CPU and memory stress, varied random seeds, and varied test ordering; without reproducibility a flake's root cause cannot be observed or verified fixed.

- **Dynamic import**: A dependency loaded at runtime — through a plugin system, reflection, environment variable, or runtime `require`/`import` call — that a static dependency graph cannot see. Dynamic imports are a classic source of soundness gaps in affected-tests selection.

- **Errored test**: A test that crashed before it could make any assertion — because of a missing import, a null pointer in setup, a connection that was never established. An errored test is a plumbing problem, not a logic problem, and requires different diagnosis than a failed test.

- **Fake timer / clock control**: Replacing the real system clock with a programmable test double so that time-dependent code can be tested deterministically. With a fake timer, code that waits for a timeout or checks the current date can be exercised without actually waiting or being sensitive to the calendar.

- **Failed test**: A test that ran to completion and made an assertion that turned out to be false. A failed test is a signal about the logic of the code under test, as opposed to an errored test, which is a signal about the test infrastructure.

- **Feedback loop**: The cycle from the moment a developer introduces a change to the moment they learn whether it broke something. CI's primary value is shortening this loop and making it consistent across the team.

- **Fixed overhead**: The startup cost every shard in a parallel run must pay — spinning up a runner, installing dependencies, building the project — regardless of how many tests it runs. Adding too many shards makes total run time grow rather than shrink because overhead dominates test time.

- **Fixture**: Predefined setup data, objects, or state that a test depends on to run. Oversized fixtures that are rebuilt from scratch for every test are a common and avoidable runtime sink.

- **Flake amplifier**: The property that parallelism tends to surface isolation defects that serial runs hide. When tests run concurrently they contend for shared resources, so a test that silently passed in serial execution due to lucky ordering or timing may fail intermittently under parallelism.

- **Flake detection**: The practice of systematically tracking pass/fail history for each test and flagging tests that fail then pass on the same code without any change. Effective detection requires aggregating results over many runs, not just inspecting individual failures.

- **Flaky feature**: A product behavior that is genuinely nondeterministic — a real race condition in the application, not the test. A test that flakes because of a flaky feature is reporting a real defect; silencing it hides a production bug.

- **Flaky test**: A test that passes and fails on the same version of the code because its result depends on something other than the code under test — timing, ordering, randomness, environment noise. Flakiness is a property of the test (or the product), not the result of a single run.

- **Full-run safety net**: Running the entire test suite on a schedule (such as nightly) or before a release, even when per-change runs use test selection. The safety net bounds how long a selection miss goes undetected: at most one cycle.

- **Gate theater**: A gate that adds process and friction but catches nothing meaningful, giving the team a false sense of protection. Gates become theater when they are never red, when they test the wrong things, or when their failure is routinely overridden without investigation.

- **Hermetic test**: A test whose result depends only on its own explicit inputs and setup, with no dependence on the network, the real clock, other tests, or ambient system state. Hermetic tests are the strongest form of isolation.

- **Infrastructure error**: A CI failure caused by the environment rather than the code — a runner running out of memory, a network timeout fetching a package registry, a flapping external service. Infrastructure errors must be distinguished from test failures to avoid chasing phantom bugs.

- **Isolation**: The design principle that each test sets up everything it needs and tears down everything it created, so that no test can see or be influenced by another test's residue. Isolation is the prerequisite for determinism in a suite.

- **Long pole**: The single shard or test that finishes last and therefore determines the total wall-clock time of the run, regardless of how quickly the other shards finish. Shard balancing aims to eliminate the long pole.

- **Merge gate**: The CI requirement that certain checks pass before a change is allowed to merge into the target branch. A merge gate converts a green build from a courtesy signal into a enforced contract.

- **Mutant**: A small deliberate change introduced into the production codebase by a mutation testing tool — a flipped comparison operator, a deleted return statement, a changed constant — used to probe whether the test suite catches it.

- **Mutation testing**: A technique for measuring whether tests actually verify behavior by introducing mutants and checking whether the suite turns red. A suite that lets many mutants survive has large gaps in meaningful assertion, even if coverage is high.

- **Order dependence**: A defect where a test's result depends on what ran before it — it only passes after a certain other test has set up some state, or it only fails after another test has left a side effect. Order-dependent tests are broken by definition.

- **Over-inclusion**: Running more tests than are strictly necessary when the dependency analysis is uncertain, as the safe bias for test selection. The cost is some wasted time; the benefit is not missing a test that the change actually affects.

- **Parallelism**: Running multiple tests concurrently within a single machine by using multiple worker processes, taking advantage of multiple CPU cores to reduce wall-clock time. Parallelism requires that workers have isolated resources.

- **Quarantine**: Moving a confirmed flaky test out of the merge-blocking suite without deleting it — keeping it visible, tracked, and owned, with a defined path back into the main suite once fixed. Quarantine stops a flaky test from blocking the team while making clear someone is responsible for fixing it.

- **Render race**: A flake in UI or browser tests caused by asserting on an element while it is mid-animation, mid-transition, or before a rerender has completed. The assertion sometimes wins the race and sometimes loses it.

- **Resource contention**: Tests competing under parallelism for a finite shared resource — a port number, a database connection, a file handle, available memory — causing intermittent failures when two tests collide.

- **Retry (responsible)**: Automatically re-running a failed test a small, bounded number of times to filter out irreducible environmental noise such as transient network blips. Responsible retries are bounded, logged, and never applied to tests that flake because of a real product race condition.

- **Runner**: The machine — typically ephemeral and freshly provisioned — on which a CI job executes. Runners are designed to be neutral: they do not carry state from one run to the next and do not reflect any individual developer's local environment.

- **Sedative (anti-pattern)**: Using retries to convert a red test into a green result, masking an intermittent bug rather than fixing it. The defect continues to exist in production while the build appears healthy.

- **Setup/teardown**: The code that runs before a test to establish the state it needs and after a test to clean up what it created. Correct teardown is essential for isolation; slow or redundant setup/teardown is a major runtime sink.

- **Shard balancing**: Distributing the test suite across shards by historical timing data so that all shards finish at roughly the same time. Balancing by file count or alphabetical order produces long poles because test durations vary widely.

- **Sharding**: Splitting the test suite into disjoint, non-overlapping slices and running each slice in a separate CI job, typically on separate runner machines. Results are combined at the end, and the total wall-clock time is the duration of the slowest shard.

- **Shared state / leaked state**: Data, globals, or external state left behind by one test that affects the behavior of a later test. Common forms include database rows not cleaned up, module-level variables mutated in place, and temporary files not deleted.

- **Shift-left (in CI)**: The principle of catching defects as early in the pipeline as possible, where they are cheapest and fastest to fix. Linting before building, building before testing, and running fast unit tests before slow integration tests are all expressions of shift-left.

- **Sleep**: A literal fixed wait — `sleep(500)` or `time.Sleep(...)` — inserted into a test to give an asynchronous operation time to complete. Sleeps slow the suite unconditionally and only lower a flake's failure rate rather than removing the underlying race.

- **Soundness (of selection)**: The property that a test selection model reliably includes every test that a change could possibly affect. A sound model may include extra tests (over-inclusion) but never misses one that matters; an unsound model can silently skip a test that the change breaks.

- **Step / job**: A discrete unit of work in a CI pipeline. A step is a single command or action; a job is a group of steps that run together on a runner. Jobs can run sequentially or in parallel depending on how the pipeline is configured.

- **Suite runtime**: The total wall-clock time from when the test suite starts to when it finishes. Suite runtime is a first-class metric because a suite that takes too long gets skipped, batched, or ignored — and stops protecting the codebase.

- **Surviving mutant**: A mutant that the test suite fails to catch — the suite stays green despite the deliberate code change. Each surviving mutant identifies a behavior the tests do not actually verify.

- **Test result analytics**: The practice of aggregating and analyzing test outcomes over time — failure rates, flake rates, slowest tests, runtime trends — to drive decisions about quarantine, deletion, suite restructuring, and runtime regression detection.

- **Test selection / affected-tests**: Running only the tests that a given change can plausibly affect, rather than the full suite, determined by a dependency graph, file-to-test mapping, or coverage data. Selection reduces feedback time on a per-change basis while a full-run safety net catches what selection misses.

- **Time sink**: A category of wasted time in suite runtime — real network I/O, oversized fixture reconstruction per test, literal sleeps, redundant setup, or accidental end-to-end tests masquerading as fast tests. Identifying and eliminating time sinks is how teams defend their runtime budget.

- **Transitive dependency**: An indirect dependency — A depends on B, which depends on C, so A transitively depends on C. A sound test selection model must follow transitive dependencies; a model that only looks at direct imports will miss tests that are affected through intermediate modules.

- **Trigger**: The event that causes a CI pipeline to start — typically a push to a branch, the opening or updating of a pull request, or a scheduled timer. Different triggers can run different subsets of checks.

- **Trust gate**: A check in the CI pipeline whose pass/fail result is used to decide whether a build is trustworthy enough to merge or deploy. Each gate must be understood for exactly what it proves and what it does not prove; a collection of gates with known properties forms a trust portfolio.

- **Unseeded randomness**: Using random data in a test without fixing the random seed, so the test occasionally generates an input that triggers a bug. Because the seed varies per run, the failure is intermittent and hard to reproduce.

- **Wall-clock dependence**: A test that uses the real current time or the local timezone — checking that today's date equals something, or that a calculation is correct at midnight — so it fails on date boundaries, in different timezones, or on servers set to UTC.

- **Worker**: A process running a slice of tests in parallel on a single machine. Workers need their own isolated resources — separate database schemas, separate temp directories, distinct port ranges — so they do not contend with each other.
