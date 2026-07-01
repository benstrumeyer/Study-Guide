# Test-Driven Development — Building the Habit, Then Knowing When to Break It — Dictionary

Every term used across the ten lessons of this guide, defined in plain English and ordered roughly alphabetically.

---

- **Acceptance test**: A test written from the perspective of an end-to-end user story or business requirement. It exercises the full stack (or near-full stack) to confirm that a feature works as the stakeholder expects, not merely that an individual unit behaves correctly.

- **Arrange-Act-Assert (AAA)**: A three-section structure for writing a single test. *Arrange* sets up the objects and data needed; *Act* calls the one thing being tested; *Assert* checks the outcome. Keeping these sections visually distinct makes tests easy to scan and diagnose.

- **Assertion**: The statement inside a test that declares what the correct outcome must be. If the assertion fails at runtime, the test is red; if it passes, the test is green. Every meaningful test contains at least one assertion.

- **Behavioral claim**: The human-readable intent encoded in a test name and its assertions — what the system is supposed to *do*, not how it does it. Writing tests as behavioral claims keeps the suite useful as documentation even when the implementation changes.

- **Behavior-preserving change**: A code modification that alters structure, naming, or internal organization while leaving all observable outputs identical. Refactoring is, by definition, a behavior-preserving change; the test suite running green before and after is the proof.

- **Bottom-up decomposition**: A development approach that builds and tests small, low-level units first, then composes them into larger structures. Contrast with top-down decomposition, where you start from the high-level interface and work inward.

- **Boundary**: The edge between two distinct systems, layers, or concerns — for example, the line between your domain logic and a third-party API. Defining clear boundaries makes it possible to test each side independently.

- **Brittle test**: A test that breaks frequently for reasons unrelated to actual defects — typically because it is over-specified to implementation details rather than behavior. Brittle tests create noise that erodes trust in the suite.

- **Builder**: A test-utility pattern that constructs complex objects through a fluent chain of method calls. Builders let each test configure only the fields it cares about without duplicating boilerplate construction code.

- **Classicist (Detroit/Chicago) school**: A TDD style that prefers testing units of behavior through real collaborators rather than mocks, reserving test doubles for genuine external dependencies like databases or network calls. Also called the Detroit or Chicago school after its early proponents.

- **Clock injection**: A technique for making time-dependent code deterministic in tests by passing in a clock abstraction rather than calling system time directly. The test supplies a fake clock it can advance at will; production code receives the real system clock.

- **Collaborator**: An object or module that a unit under test calls upon to do part of its work. Identifying collaborators is the first step in deciding whether to use real objects or test doubles.

- **Confidence and changeability**: The twin purposes of a test suite. Confidence means the suite tells you when something is broken. Changeability means the suite does not fight you when you need to restructure the code. A healthy suite balances both; optimizing for one at the expense of the other creates problems.

- **Constructor injection**: A form of dependency injection where a collaborator is passed into an object through its constructor and stored for later use. This makes every dependency explicit in the type signature and easy to swap in tests.

- **Contract**: A formal or informal agreement about the interface between two components — what inputs are acceptable, what outputs will be produced, and what errors may occur. Contract tests verify that both sides of an integration honor the same contract.

- **Contract test**: A test that checks whether a component (or a test double representing it) still satisfies the behavioral contract expected by its consumers. Contract tests catch mismatches between what a stub simulates and what the real implementation actually does.

- **Coverage**: A metric that measures which lines, branches, or paths in production code were executed during the test run. Coverage is a useful lower bound but not a quality guarantee — code can be executed without being meaningfully asserted against.

- **Coupling**: The degree to which one module depends on the internals of another. High coupling means changing one module forces changes in others; it also makes isolated testing harder. Tests that are hard to write are often a signal of excessive coupling.

- **Dependency injection (DI)**: The practice of passing an object's collaborators in from the outside rather than having the object create or look them up itself. DI makes dependencies explicit and swappable, which is the foundation of testable design.

- **Deterministic time**: Code behavior that produces the same result regardless of when it runs because it does not call the real system clock. Achieved through clock injection or other time-abstraction techniques.

- **Design feedback**: The signal a TDD practitioner reads from how difficult a test is to write. Pain in the test — hard to instantiate, too many stubs, unclear arrange phase — is feedback that the design has a coupling or responsibility problem.

- **Dummy**: The simplest test double: an object passed to satisfy a parameter signature but never actually called during the test. A dummy carries no behavior; it just fills a slot.

- **Duplication**: Two or more code locations that express the same knowledge. The rule of three and the refactor step of red-green-refactor both target duplication; eliminating it is the primary driver of the generalization phase.

- **Exploration**: Work done to learn about a problem space before committing to a design. In TDD, exploration often takes the form of a spike — code written to discover feasibility, not to ship.

- **Extreme Programming (XP)**: The software development methodology, popularized by Kent Beck, from which TDD emerged. XP combines short iterations, continuous integration, pair programming, and test-first development as a coherent set of practices.

- **Factory**: A test-utility function or object that creates valid instances of a type with sensible defaults. Factories reduce duplication in the arrange phase and insulate tests from changes to constructor signatures.

- **Fake**: A test double with a real, lightweight implementation of the interface it replaces — for example, an in-memory database. A fake actually runs logic; it just does so in a simpler way than the production dependency.

- **Fake it till you make it**: A TDD micro-technique where you make a failing test pass with the simplest possible implementation — often a hardcoded constant — before generalizing. It deliberately separates the problem of satisfying one example from the problem of writing a general algorithm.

- **Fixture**: The precondition state a test needs in order to run. Setting up the fixture is the Arrange phase; fixture can be created inline, shared across tests, or produced by factories and builders.

- **Flake policy**: A team's agreed-upon procedure for handling flaky tests — tests that pass and fail non-deterministically. A flake policy typically requires that a flaky test be quarantined or deleted within a defined time window so it does not erode confidence in the suite.

- **Flaky test**: A test that produces different results on successive runs without any change to the code under test. Flakiness is usually caused by nondeterminism: shared mutable state, real clocks, real network calls, or race conditions.

- **Generalization**: The step after triangulation where you replace a hardcoded constant or special-cased logic with a general algorithm that handles all the examples you have accumulated. Generalization is driven by evidence (multiple failing examples) rather than anticipation.

- **Global state**: State stored in a location accessible from anywhere in the codebase — class-level fields, process-wide singletons, environment variables. Global state makes tests order-dependent and hard to isolate; it should be hidden behind injectable boundaries when possible.

- **Goodhart's law**: The principle that when a measure becomes a target it ceases to be a good measure. Applied to TDD: chasing a coverage percentage rather than meaningful tests produces a suite that satisfies the metric while providing little real confidence.

- **Green (passing test)**: The state of a test after the production code satisfies its assertion. In the red-green-refactor cycle, you work toward green by writing the minimum code needed, then pause to assess whether refactoring is warranted before moving to the next test.

- **Green bar**: The visual indicator in many test runners that all tests are currently passing. "Being on green" is the prerequisite for refactoring; never restructure code when any test is red.

- **Hardcoded constant**: An implementation that returns a fixed value rather than a computed one, used deliberately as the first step of fake it till you make it. The constant satisfies exactly one example; triangulation with further examples forces generalization.

- **In-memory fake**: A fake implementation that stores data in a plain data structure (a list, a map) rather than an external store. In-memory fakes are fast, deterministic, and sufficient for many unit-test scenarios that would otherwise require a real database.

- **Inside-out development**: A TDD approach that starts by building and testing small, foundational units and composes them upward toward the full feature. Contrast with outside-in development.

- **Integration risk**: The probability and severity of defects that arise at the seams between components — where unit tests, which test each component in isolation, are blind. Integration tests and contract tests address integration risk.

- **Integration test**: A test that exercises two or more real components wired together, verifying that their interaction produces the expected outcome. Integration tests run slower than unit tests but catch a class of defects that unit tests cannot.

- **Intent vs mechanism**: The distinction between *what* code is supposed to accomplish (intent) and *how* it accomplishes it (mechanism). Good test names and assertions express intent; tests that assert on mechanism become brittle when the mechanism changes.

- **Kata**: A short, repeatable coding exercise practiced deliberately to build muscle memory. In TDD, common katas (such as FizzBuzz, the String Calculator, or the Roman Numerals converter) are used to internalize the red-green-refactor rhythm.

- **Living documentation**: A test suite whose names and structure describe what the system does in terms a domain expert can read. When tests are named as behavioral claims, they remain accurate documentation by construction — they fail if the behavior changes.

- **Matcher**: A composable predicate used in assertions to express expected conditions in readable English. Matcher libraries (like Hamcrest-style matchers) let you write `expect(result).to.equal(42)` or `expect(list).to.contain("x")` instead of raw boolean comparisons.

- **Minimum implementation**: The smallest amount of code that makes a failing test pass without breaking any currently-passing tests. Writing the minimum implementation keeps you honest about what the tests are actually requiring versus what you imagine they will require.

- **Mocking conventions**: A team's agreed rules for when to use mocks, which kinds of doubles to prefer, what not to mock (typically things you don't own), and how to name and organize test double usage. Consistent conventions reduce cognitive overhead when reading others' tests.

- **Mocking what you don't own**: The practice of wrapping a third-party API in your own interface and mocking *your* wrapper rather than the third-party type directly. This keeps tests insulated from API churn and makes contract tests the check on whether the wrapper still matches reality.

- **Mock**: A test double pre-programmed with expectations about which calls it should receive. If those calls do not happen, or happen with wrong arguments, the mock fails the test. Mocks assert on interaction, not state.

- **Mockist (London) school**: A TDD style that isolates every unit by replacing all collaborators with mocks, verifying behavior through interaction assertions. The London school surfaces design problems early but can produce fragile, over-specified tests when overused.

- **Mother object (shared fixture)**: A factory pattern that provides a single canonical place to create complex test objects with sensible defaults. Named after the "Object Mother" pattern; reduces duplication across a large test suite.

- **Nondeterminism**: Any source of variability in a test's outcome that is not caused by the code under test — real clocks, random numbers, network calls, thread scheduling. Nondeterminism is the primary cause of flaky tests.

- **Obvious implementation**: A TDD micro-technique where, instead of faking it, you write the correct general implementation immediately because the algorithm is simple and clear. Reserved for cases where fake-it-triangulate would feel like theatrical ceremony.

- **Over-specified test**: A test that asserts more than it needs to — verifying internal implementation details, the exact order of calls, or incidental data values. Over-specified tests break when the code is restructured even if the behavior is unchanged.

- **Outside-in development**: A TDD approach that begins from the outermost interface (typically an acceptance test or public API) and works inward, letting each failing test drive the creation of collaborators. Also called top-down decomposition in this context.

- **Parameter injection**: A form of dependency injection where a collaborator is passed directly as an argument to the function or method that needs it, rather than being stored in the object. Simple and explicit; useful when the dependency is only needed for one operation.

- **Port**: An abstraction point — typically an interface or abstract class — through which your domain code communicates with the outside world. The term comes from the Ports and Adapters (Hexagonal Architecture) pattern; ports are what you mock or fake in tests.

- **Prototype**: Exploratory code built to prove a concept, not to ship. Like a spike, a prototype is typically thrown away; its value is the learning, not the artifact.

- **Red (failing test)**: The state of a test when the production code does not yet satisfy its assertion. Watching a test go red before writing code is the TDD guarantee that the test is actually exercising real production behavior and that making it green will require real work.

- **Red-green-refactor**: The three-phase heartbeat of TDD. Write a failing test (red), write the minimum code to make it pass (green), then improve the design without changing behavior (refactor). The cycle repeats for every new piece of behavior.

- **Refactor**: The third phase of red-green-refactor. Structural improvement to code — renaming, extracting functions, removing duplication — that leaves all observable behavior unchanged. Refactoring is only safe to do on green and should be followed immediately by re-running the suite.

- **Regression**: A defect introduced into previously-working behavior, typically by a later change. Regressions are caught when existing tests that used to pass start failing.

- **Regression test**: A test added specifically to reproduce a bug that was found in production or QA, ensuring the bug does not recur. Writing a regression test before the fix is a direct application of test-first discipline.

- **Risk-matching**: The principle that the depth and style of testing should be proportional to the probability and cost of failure. High-risk, complex logic warrants thorough unit tests; trivial glue code may not justify the same investment.

- **Rule of three**: A heuristic that says duplication should be tolerated once, questioned twice, and eliminated on the third occurrence. In TDD, seeing the same shape of test three times is a signal to refactor.

- **Seam**: A place in the code where you can alter behavior without modifying the code itself — typically a constructor parameter, a function argument, or a virtual method. Seams are what make dependency injection and test doubling possible.

- **Seeded randomness**: A technique for making random-number-dependent code deterministic in tests by supplying a fixed seed. The output is pseudo-random but reproducible, so tests can assert on exact values.

- **Service locator**: A global registry from which code fetches its dependencies by name or type. Service locators are an alternative to dependency injection but make dependencies implicit and harder to see in tests.

- **Singleton**: An object of which only one instance exists in the process. Singletons that hold mutable state are a form of global state and share its testability problems.

- **Specification (executable)**: A test suite that describes the expected behavior of a system precisely enough that running it tells you unambiguously whether the system conforms. An executable specification is the formal goal behind naming tests as behavioral claims.

- **Spike**: A focused, time-boxed piece of exploratory code written to answer a technical question. A spike is not meant to be shipped; it is deliberately thrown away (or rewritten test-first) once the question is answered.

- **Spike-then-rederive**: The pattern of writing a spike to explore an unfamiliar problem, then discarding it and re-implementing the solution test-first, using the spike's insights to write confident tests from the start.

- **Spy**: A test double that records the calls made to it so you can assert on them after the fact. A spy is less strict than a mock: it does not fail the test during the call — you inspect its records in the assert phase.

- **Stable boundary**: An interface point that changes rarely, making it a good place to draw the line between what you test with real objects and what you replace with doubles. Testing across stable boundaries keeps the suite meaningful without excessive brittleness.

- **State-based assertion**: An assertion that checks the resulting state of an object or system after an operation — what value was returned, what the object's fields now contain. State-based assertions are the classicist default and tend to be more resilient to refactoring than interaction-based ones.

- **State of the evidence**: The honest, mixed, and sometimes contradictory body of empirical research on TDD's effects on defect rates, design quality, and productivity. A practitioner at the expert and master level holds this evidence accurately rather than treating TDD as a proven universal law.

- **State verification**: Checking correctness by inspecting the state of objects after an action. Synonymous with state-based assertion in most usage.

- **Step size**: How large a bite of new behavior you try to introduce with each red-green-refactor cycle. Beginners often take steps that are too large; experienced practitioners learn to tune step size to their current uncertainty — smaller when lost, larger when the territory is familiar.

- **Stub**: A test double that returns canned responses to specific calls. A stub makes the test deterministic by replacing an unpredictable dependency with a predictable one; it does not assert that it was called.

- **Suite as asset**: The perspective that a test suite has ongoing maintenance cost and strategic value, not just a pile of passing tests. A suite managed as an asset is pruned, refactored, and kept meaningful; one that is not becomes a liability.

- **Suite pathologies**: Recurring problems that degrade a test suite over time — for example, excessive flakiness, brittle over-specification, redundant coverage, or slow execution. Naming pathologies helps teams diagnose and address them systematically.

- **Test churn**: The overhead of updating tests every time implementation details change, typically caused by over-specified tests or mockist tests that assert on internal call sequences. High test churn is a sign that tests are coupled to mechanism rather than intent.

- **Test double**: The umbrella term for any object that stands in for a real collaborator in a test. The family includes dummies, stubs, fakes, spies, and mocks. The term was coined by Gerard Meszaros; "mock" is often used colloquially for any double, but precision matters.

- **Test-after**: The practice of writing tests after production code is already written. Common in legacy codebases and in exploratory work; less effective as a design tool because the implementation already exists and shapes what tests feel natural.

- **Test-during**: Writing tests and production code in interleaved bursts without a strict alternation of red-green-refactor. A hybrid often used by developers who are somewhat familiar with TDD; it retains some design benefit but loses the discipline of seeing every test fail first.

- **Test-first**: The discipline of writing the test before writing the production code it exercises. Test-first is the defining commitment of TDD; it shapes interfaces, surfaces design problems early, and ensures every test has been seen to fail.

- **Test naming scheme**: A convention for how tests are named within a project — for example, `should_<behavior>_when_<condition>` or `<unit>_<scenario>_<expected outcome>`. A consistent naming scheme makes the suite readable as living documentation.

- **Test runner**: The tool that discovers test files, executes them, and reports results. Common runners include Jest, pytest, JUnit, RSpec, and Go's built-in testing package. The runner is what produces the red/green feedback at the heart of the TDD loop.

- **Test strategy**: A deliberate, documented decision about which kinds of tests to write, in what proportions, at which boundaries, and with what conventions. A test strategy makes the suite coherent rather than a random accumulation of whatever individuals happened to write.

- **Test utilities**: Shared helper code — factories, builders, custom matchers, fixture loaders — that reduces duplication across a test suite. Well-maintained test utilities are as important to suite health as production utilities.

- **Testing layers**: The distinct categories of tests in a test strategy — typically unit, integration, and end-to-end — each with a different scope, speed, and cost. Matching risk to the right layer avoids both under-testing and over-testing.

- **Testing pyramid**: A model that prescribes many fast, isolated unit tests at the base; fewer, slower integration tests in the middle; and a small number of end-to-end tests at the top. The pyramid is a useful starting heuristic but is not a universal law.

- **Top-down decomposition**: A development approach that begins with the outermost interface and works inward, using failing tests at each level to drive the discovery of the next layer of collaborators. Synonymous with outside-in development.

- **Triangulation**: A TDD technique for forcing generalization out of a fake implementation by adding additional test examples that the hardcoded constant or special case cannot satisfy. Each new example narrows the space of valid implementations until the general algorithm is the only one that works.

- **Two hats (Kent Beck)**: A mental model that you wear only one hat at a time: either the "adding functionality" hat (write a test, make it pass) or the "refactoring" hat (improve structure, keep tests green). Switching hats mid-step introduces risk; finishing one task before starting the other is the discipline.

- **Unit test**: A test that exercises a single unit of behavior — typically a class or function — in isolation from real external dependencies. Unit tests are fast, precise, and the primary feedback mechanism in the red-green-refactor loop.

- **Well-understood domain**: A problem space in which the expected behavior is clear, stable, and expressible as concrete examples before coding begins. TDD provides its greatest design and confidence benefits in well-understood domains; exploratory work often requires a spike first.

- **YAGNI (You Aren't Gonna Need It)**: The XP principle that you should not add code for functionality that is not currently required. In TDD, YAGNI is enforced naturally: you only write production code in response to a failing test, so speculative code never gets written.
