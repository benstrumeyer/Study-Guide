# Writing Good Tests — Test Design & Doubles — Dictionary

Every term used across the ten lessons of this guide, defined in plain English and listed roughly alphabetically.

---

- **Act phase**: The single call in a test that exercises the behavior under test. Keeping it to exactly one call makes a failure unambiguous — if two things happen in the act, you cannot tell which one caused the red bar.

- **Arrange-Act-Assert (AAA)**: The three-phase shape of a test — set up the situation (arrange), perform the one behavior under test (act), then check an observable result (assert). Making each phase visually distinct stops tests from becoming tangled prose.

- **Assertion**: The executable claim a test makes about an observable result. The assertion is the actual point of the test; everything before it is staging. A test with no meaningful assertion earns a false green and offers no confidence.

- **Behavior under test**: The single observable thing a test guards. If you cannot name it in one sentence the test is probably doing too much, and a failure will leave you guessing which behavior broke.

- **Brittle test**: A test that breaks on changes that preserve behavior, imposing maintenance cost without catching real bugs. Brittleness is the tax on asserting implementation details instead of contracts.

- **Builder**: A construct that starts from a valid default object and lets a test fluently override only the one field its behavior depends on. Builders make the salient override visible without drowning it in boilerplate.

- **Classicist (Detroit) school**: The testing style that prefers real collaborators wherever practical and asserts on resulting state rather than interactions. Refactor-tolerant but coarser in failure localization — a red bar may not pinpoint which unit broke.

- **Confidence and changeability**: The north star of testing. Tests exist to enable safe change — to make a refactor or feature addition feel low-risk — not to satisfy a coverage number or ceremonial process.

- **Contract**: A unit's externally observable promise — its inputs, outputs, and visible effects — as opposed to its internal wiring. Testing a contract means tests survive behavior-preserving refactors because the promise hasn't changed.

- **Coverage-as-goal (Goodhart)**: The trap where a coverage percentage chased as a target stops measuring confidence and starts measuring itself. High line coverage achieved by vacuous assertions or over-mocking gives a false sense of safety.

- **Custom matcher**: A reusable assertion that expresses a domain-specific check in clear, named terms. Matchers reduce assertion noise and make test failures read in business language rather than raw value diffs.

- **Determinism**: The property that a test gives the same verdict on every run and every machine, depending only on the behavior under test. A non-deterministic test is a liability, not an asset.

- **Doubles policy**: A team convention specifying what may be mocked, what must be faked, and what is tested for real. A written policy prevents the gradual drift toward over-mocking that no individual commit seems to cause.

- **Dummy**: A placeholder object passed only to satisfy a signature and never actually used. If the test doesn't care about the collaborator at all, a dummy is the lightest and most honest choice.

- **Fake**: A working but simplified implementation of a dependency — such as an in-memory store standing in for a database. Fakes behave correctly (unlike stubs) and are safe to use across many tests without the brittleness of interaction assertions.

- **Fixture**: Shared test setup that establishes state once for a group of tests. Useful when many tests genuinely need identical starting state; dangerous when it becomes a rigid blob that hides each test's relevant inputs.

- **Flake policy**: A team convention treating nondeterminism as a bug to fix rather than a failure to retry. Without a policy, flaky tests accumulate silently until the team stops trusting the suite entirely.

- **Flaky test**: A test that sometimes passes and sometimes fails without any behavioral change in the code. Flaky tests train the team to ignore red bars, which is the most corrosive thing a test suite can do.

- **Factory**: A function that builds a valid object with sensible defaults so tests get a working instance without specifying every field. Factories remove the boilerplate of explicit construction and make defaults visible in one place.

- **Generator**: The component of a property test that produces inputs, often constrained to yield only values that are valid for the domain. Good generators find edge cases no human would think to write by hand.

- **Hermetic test**: A test that controls its own world entirely and does not reach out to live, drifting external systems. Hermetic tests are fast, deterministic, and safe to run anywhere.

- **Idempotence**: The property that applying an operation twice yields the same result as applying it once. A useful property to check with property-based tests wherever an operation is supposed to be safe to repeat.

- **Implementation detail**: The internal steps — private methods, call order, helper counts — by which a unit fulfills its contract. Tests that assert on these break on harmless refactors and constrain the implementation without adding confidence.

- **Injected clock**: A controllable time source passed into code as a dependency rather than calling the wall clock directly. Code that accepts an injected clock can be tested with a frozen or fast-forwarded time without sleeping or relying on real time.

- **Interaction-based assertion**: An assertion that a collaborator was called in a certain way. Appropriate only when the interaction itself is an observable contract (e.g., an email gateway must be called exactly once); overused when it merely restates internal wiring.

- **Invariant**: A condition that must always hold regardless of input — for example, that a sort operation produces a list with the same length and elements as its input. Invariants are a natural fit for property-based tests.

- **Metamorphic property**: A relationship between outputs for related inputs, used when no exact expected output or reference oracle exists. For example, adding an element to a set and then querying its size should increase by at most one.

- **Mock**: A double pre-programmed with expectations that fails the test itself if the specified interactions do not occur. Mocks assert on behavior; stubs merely feed data — conflating the two leads to over-mocked, brittle suites.

- **Mockist (London) school**: The testing style that isolates a unit from all collaborators using mocks and asserts on interactions. Offers sharp failure localization but is more refactor-fragile than classicist tests because internal wiring is pinned.

- **Mocking what you don't own**: Stubbing a third-party or standard-library dependency directly, which encodes unverified assumptions about that library's behavior into your tests. When the library changes, tests may stay green while real behavior breaks.

- **Mystery guest**: A test whose driving data lives far away in distant setup or shared fixtures, making the test body incomprehensible without scrolling. The fix is to bring the salient data into the test body itself.

- **Nondeterminism sources**: The finite causes of flakiness: wall clock, randomness, unstable ordering, concurrency races, and environment differences. Naming the source is the first step to eliminating it.

- **Object Mother**: A named-helper pattern that returns ready-made canonical test objects for common scenarios — for example, `UserMother.admin()` or `OrderMother.shipped()`. Centralizes construction logic and keeps test intent legible.

- **Observable effect**: An externally meaningful consequence — an email sent, a gateway charged exactly once — that is a genuine part of the unit's contract and therefore worth asserting on.

- **One reason to fail**: The principle that a test should go red for exactly one nameable behavior. When a test can fail for several reasons, a red bar requires investigation rather than serving as its own diagnosis.

- **Oracle**: A simpler, obviously-correct reference implementation that a property test compares the real implementation against. When an oracle exists, the property is simply "both produce the same output for all inputs."

- **Order dependence**: A latent flake where a test only passes if earlier tests ran first — typically because shared mutable state left behind by those tests is silently required. Exposed by reordering or running tests in parallel.

- **Over-mocking**: Wrapping a unit in so many doubles that the test restates the implementation step by step. Over-mocked tests shatter on refactors and can pass while the real collaboration between components is broken.

- **Over-shared fixture**: A large shared setup many tests lean on, so that changing it for one test breaks others and hides each test's relevant inputs behind a screen of shared state.

- **Property**: An invariant or relationship that must hold across all inputs — patterns include round-trips, structural invariants, idempotence, and comparisons against an oracle. Properties express what is always true, not what a hand-picked example returns.

- **Property-based test**: A test that asserts a property holds for all (generated) inputs while the framework tries many inputs automatically trying to find a counterexample. On failure the framework shrinks the input to a minimal reproduction.

- **Quarantine**: Temporarily isolating a flaky test from the main suite so it no longer poisons CI results. Acceptable only as a short-term stopgap with an obligation to diagnose and fix the real cause.

- **Retry-as-fix**: The anti-pattern of re-running a flaky test until it passes rather than investigating the nondeterministic cause. Retries hide the problem, lower trust in CI signals, and allow the root cause to persist indefinitely.

- **Robust test**: A test that stays green through behavior-preserving refactors and turns red only for genuine behavioral regressions. Robustness is the direct result of asserting on contracts rather than implementation details.

- **Round-trip property**: The property that decoding an encoded value returns the original — `decode(encode(x)) == x`. One of the most reliable and broadly applicable properties to check with property-based testing.

- **Salient override**: The single field a test changes from the default in a factory or builder. Because it is the only thing different from a valid baseline, it doubles as the test's statement of what behavior it is examining.

- **Seeded random source**: A random generator initialized with a fixed, known seed so that generated values are reproducible across runs. Code that accepts an injected random source can be tested without flakiness.

- **Setup / teardown**: Code that establishes fresh state before each test and cleans up what it created afterward. Proper teardown keeps tests hermetic by preventing state from leaking into subsequent tests.

- **Shared mutable state**: State — a static cache, module-level variable, leftover database row — that leaks between tests and breaks independence. The most common cause of order-dependent and intermittently failing tests.

- **Shrinking**: A property-testing framework feature that, on finding a failing input, reduces it to the smallest counterexample that still triggers the failure. Shrinking turns an enormous random input into a minimal reproduction a developer can reason about.

- **Spy**: A double that records how it was called — arguments, call count, call order — so the test can inspect those calls afterward. Spies are less prescriptive than mocks because they do not fail eagerly; the test decides what to assert.

- **Stable assertion boundary**: A deliberately chosen layer at which tests assert, drawn so that internal refactors do not cascade into mass test rewrites. Choosing the right boundary is the central design decision in test architecture.

- **State-based assertion**: An assertion on the result or state a caller observes after an operation, rather than on how the operation was carried out internally. State-based assertions survive behavior-preserving refactors.

- **Stub**: A double that returns canned, predetermined answers, feeding controlled input into the code under test. A stub does not assert anything — it only provides data. Confusing stubs with mocks is the most common doubles mistake.

- **Stub-feeds, mock-asserts**: The directional distinction between the two most important doubles. A stub provides input to the system under test; a mock verifies that the system under test produced expected output in the form of a specific interaction.

- **Suite audit**: A structured review that names a test suite's specific design diseases — brittleness, over-mocking, flakiness sources, fixture coupling — the cost each imposes, and the migration that would fix them.

- **Table-driven test**: A single test body run over a list of (input, expected) cases. Tables reduce duplication, make the full case set legible at a glance, and make adding a new case a one-liner.

- **Test double**: A stand-in for a real collaborator used in a test. The family includes dummy, stub, fake, spy, and mock, each with a different role. Choosing the lightest double that does the job keeps tests honest.

- **Test independence**: The property that a test passes or fails the same way alone, in any order, and in parallel, regardless of what other tests have run. Independence is the foundation of a trustworthy suite.

- **Test name as a sentence**: A name that states what happens and under what condition — for example, `transfer_fails_when_source_account_is_overdrawn` — turning a CI failure into a readable, self-diagnosing line.

- **Thin owned wrapper**: A small interface you control, wrapped around a foreign dependency, that can be faked cleanly in unit tests and verified against the real thing in a narrow integration test. The antidote to mocking what you don't own.

- **Valid-by-default**: A factory or builder design where the produced object is already in a valid, ordinary state without any caller-supplied values. Tests using valid-by-default factories need only override the one field relevant to them.

- **Vacuous assertion**: An assertion that can never fail — such as asserting not-null on a value that is never null — which shows green regardless of actual behavior and earns undeserved confidence. It is actively worse than no assertion because it creates false trust.
