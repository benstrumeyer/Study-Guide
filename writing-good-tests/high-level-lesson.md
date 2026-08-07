# Writing Good Tests: Test Design & Doubles — The Complete Ladder

Most engineers learn to write a *passing* test long before they learn to write a *good* one. A good test is a tripwire: it catches the bug it was built for and stays quiet otherwise. A bad test fails on a harmless rename, passes while the real feature is broken, or buries its one meaningful claim under setup nobody understands. The cost of bad tests shows up later — when the suite is so brittle that people stop refactoring, or so untrustworthy that a red bar gets ignored.

This lesson teaches the craft of the *individual test*: how to shape it, name it, isolate it, feed it data, and replace its collaborators — so it stays a sharp instrument instead of becoming a maintenance tax. It assumes you can already run a test and write an assertion. It does not cover the test pyramid (which level to test at) or the red-green-refactor loop of TDD — it covers what makes any single test, at any level, worth keeping.

After all ten levels, you'll be able to: structure any test so its failure is self-diagnosing; choose the correct test double instead of calling everything "a mock"; write tests that survive refactors because they check contracts, not internals; produce test data that reveals intent instead of hiding it; kill every common source of flakiness; recognize when your own doubles have made a test dishonest; go beyond hand-picked examples with tables and generated properties; and set the team-wide conventions that make good testing the path of least resistance.

**How to use this lesson:** The levels build strictly on each other — you cannot judge over-mocking (Level 8) before you can name the doubles (Level 4), and you cannot set team conventions (Level 10) before you've personally felt every trap below them. Read in order. Use the glossary at the end as a lookup while we talk through examples.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Structure any test as three visible phases (Arrange/Act/Assert); kill vacuous assertions |
| 2 | Beginner | Write each test so exactly one behavior makes it fail; name tests as self-diagnosing sentences |
| 3 | Novice | Write tests that read as local stories and pass alone, in any order, and in parallel |
| 4 | Novice | Name and correctly choose among dummy, stub, fake, spy, and mock |
| 5 | Intermediate | Assert on a unit's observable contract, not its internal implementation |
| 6 | Intermediate | Produce test data with fixtures, factories, and builders — valid by default, salient by override |
| 7 | Advanced | Eliminate every source of nondeterminism instead of retrying flaky tests |
| 8 | Advanced | Recognize over-mocking and brittleness; stop mocking what you don't own |
| 9 | Expert | Move beyond hand-picked examples with table-driven and property-based tests |
| 10 | Master | Set and defend a team's naming, assertion-boundary, doubles, flake, and test-data conventions |

---

## Level 1 — Arrange, Act, Assert

**Capability:** Structure any test as three visible phases — arrange, act, assert — keep the act to a single call, and never let a vacuous assertion pass as coverage.

**Concepts in this level's cluster:** the three-phase shape (Arrange-Act-Assert / AAA), the single-call act phase, the empty-assertion trap, the vacuous assertion, asserting on the wrong thing, and the "what change rightly turns this red?" test.

### Teaching

Every test, in every language, has the same skeleton. You **arrange** a situation — construct objects, seed data, wire up collaborators. You **act** — perform the one call that exercises the behavior under test. You **assert** — make a specific, falsifiable claim about the observable result. Separating these three phases visually (blank lines, or `// Arrange` / `// Act` / `// Assert` comments) costs nothing and buys you the ability to jump straight to the one line that broke when a test goes red at 2 a.m.

The **act** must be a single call in the overwhelming majority of tests. This isn't aesthetic — it's diagnostic. If the act is one call, a failure tells you exactly which behavior broke. If a test does act-assert-act-assert, it's secretly two tests sharing one body: the second act runs against a world already mutated by the first, so the second assertion is now testing a *composed* behavior, and a failure can't tell you which link in the chain snapped.

The single most dangerous test in the world is the one with no meaningful assertion. This comes in two shapes. **Shape one — no assertion at all**: the test calls the code, doesn't crash, and that's treated as a pass. **Shape two — the vacuous assertion**: a check that can never fail given how the system is built, such as `assert result is not None` on a function that never returns None, or `assert len(items) >= 0`. Both shapes are worse than no test, because they show green and earn trust they never deserved — a smoke alarm with no battery. The universal diagnostic: *what code change — realistic, plausible — would make this assertion fail?* If you can't name one, delete the assertion and write a real one.

A subtler failure is asserting on a real thing but the *wrong* thing — checking that a return value is the right *type* rather than the right *value*, or pinning an internal counter that happens to be exposed via a debug getter rather than the externally observable result. The rule: **the assertion is the actual point of the test; everything before it is staging.** Assert on what a caller actually cares about.

Note the nuance often missed: AAA does *not* mean "one assertion per test." If a single behavior produces several observable consequences that together are one coherent outcome — a returned order object with an ID, a status, and a timestamp — asserting on all three in one test is still one act, one reason to fail. What's forbidden is the act-assert-act-assert interleave that hides two genuinely separate behaviors in one body.

**Workflow in brief:** name the behavior in one sentence before writing code; write the assertion *first* (it forces precision about what you actually care about); work backward to the minimal arrange needed to make that assertion meaningful; write exactly one act; separate the phases visually; and finally, interrogate the assertion with "what change rightly turns this red?"

**Prove it:** Take a test you wrote, mark its three phases explicitly with blank-line separators or comments, confirm the act is exactly one call, and rewrite the assertion to name the one result you actually care about — deleting any vacuous assertion that was there before.

---

## Level 2 — One Reason to Fail

**Capability:** Write each test so exactly one nameable behavior can make it go red, and give it a name that reads as a sentence — a failure report written in advance.

**Concepts in this level's cluster:** single behavior per test (not single assertion), the "and" smell, the economics of diagnosing a multi-behavior failure, and the naming template of behavior-plus-condition.

### Teaching

Think of an old electrical panel where the whole ground floor runs through one fuse. When it blows, you know power is out somewhere — you don't know why. A modern panel has labeled breakers: when "Kitchen Appliances — East Wall" trips, the diagnosis is printed on the door. A test that checks whether creating a user *also* sends an email *and* logs an event is a single fuse protecting three circuits. When it fails, "UserCreation_test failed" tells you nothing; you have to open the file, read the whole body, and mentally separate which of the three things broke — every single time it fails, not just once.

**One reason to fail does not mean one assertion.** It means one nameable, observable *behavior*. A function parsing a date into year/month/day can have three assertions in one test and still guard one behavior: "the parse produced the right result." The practical test — can you write a single coherent sentence describing everything your assertions check? If yes, one behavior. If the sentence needs an "and" connecting genuinely separate concerns, split it.

The **"and" smell** is the fastest tell. A test named `creates_user_and_sends_email_and_logs_event` is three tests wearing a trench coat. The same smell shows up structurally: blank-line-separated clusters of assertions in a test body are your codebase telling you where to cut. (Not every "and" is bad — `creates_user_and_returns_the_new_id` is fine, because the return value is part of the creation behavior, not a separate one.)

The economic case for this discipline is strongest at failure time. A multi-behavior test's failure requires you to open the file, read the whole body, find which assertion actually failed, and mentally filter out the other behaviors before you can even start investigating. That overhead is pure tax — it adds no information that should have already been in the test name. At CI scale, with many tests potentially failing on a bad branch, a suite of well-named single-behavior tests produces a failure list that *is* a summary of what's broken; a suite of kitchen-sink tests produces a list of IDs that must each be independently investigated.

**Naming is the enforcement mechanism.** The universal template is **[behavior] + "_when_" + [condition]**. `transfer_fails` is half a sentence — fails when? `transfer_fails_when_source_account_has_insufficient_funds` is a fact about the system: read it cold in a CI failure list and you know exactly what broke. The surface syntax varies by stack (snake_case, `ShouldFailWhenX` CamelCase, Given-When-Then/BDD blocks, Jest's backtick strings) but the underlying structure — behavior plus condition — is constant. Pick one convention and apply it uniformly.

If you cannot write the sentence without an "and" joining unrelated concerns, the test is doing too much — the naming act is itself a design check that should happen *before* you write the test body, not after.

**Prove it:** Find a test that checks more than one behavior, split it into separate tests each guarding one behavior, and rename each so the name states what happens and under what condition.

---

## Level 3 — Readable, Independent Tests

**Capability:** Write tests that read top-to-bottom as a complete local story, and that pass or fail identically whether run alone, in any order, or in parallel.

**Concepts in this level's cluster:** the mystery guest, salient vs. scaffolding setup, the three conditions of independence (alone / any order / parallel), shared mutable state, hermetic tests vs. shared expensive fixtures, and setup/teardown discipline.

### Teaching

Imagine it's 2 a.m., CI is red, and the failing test is one line: `expect(result).toBe(false)`. Where did `result` come from? You scroll up to a `beforeEach`, which calls a helper, which lives in another file, which loads a fixture edited six months ago by someone who's left the team. This is the **mystery guest**: a test whose driving data lives far away, making the body incomprehensible on its own. The cure is discipline, not cleverness — **inline the inputs that matter.** If a balance of 50 is the whole point of the test, write `50` in the test body; don't let it hide in shared setup.

The distinction that makes this workable: **scaffolding** (things every test genuinely needs identically — a running test server, a DB connection, the module import) belongs in shared setup. **Salient inputs** (the balance, the flag, the specific value that determines what the behavior does) belong inline, at the point of use. Setup drifts over time as scaffolding silently accumulates salient values that authors found convenient to put there — the ongoing discipline is asking, for every value in shared setup, "does every test need exactly this, or was it just convenient?"

**Independence** has three tightening conditions that must *all* hold: the test passes **alone** (as the only test in the process), in **any order** (first, last, sandwiched anywhere), and **in parallel** (concurrently with other tests). A test can satisfy any two of these and still fail the third — passing alone and in a fixed order but failing under parallel execution because it touches shared mutable state without synchronization.

The recurring culprits are all variations on one theme: **globally visible mutable state that outlives the test that created it.** Module-level variables and static caches that persist across the whole test process. Leftover database rows from tests that never clean up. Ambient singletons (a global service locator) that one test mutates and never restores. Environment variables or filesystem state left dirty.

The cure is symmetric: **fresh state per test**, built anew rather than inherited, and **teardown of anything created**, run unconditionally (not just on success) — often made automatic by wrapping DB tests in a transaction that always rolls back. Not everything must be maximally hermetic: a **hermetic test** controls its entire world and is the most trustworthy but sometimes the most expensive to set up; a **shared expensive fixture** amortizes genuinely costly setup across many tests, and is safe *only* as long as every test in the group treats it as read-only. The moment one test mutates the shared fixture, you either give each test an isolated copy (transactions, schemas, namespaces) or accept fragility.

This level is foundational precisely because everything after it — doubles, contracts, property tests — is only trustworthy inside an independent test. A spy's recorded calls mean nothing if a prior test already poked the same singleton; a property test generating a hundred inputs is useless if input three leaves behind state that makes input eleven fail for a non-behavioral reason.

**Prove it:** Take a test file with shared mutable setup, make one test fully independent (fresh state, cleanup, no order dependency), inline the inputs that matter into the test body, then prove it passes run alone and run in isolation.

---

## Level 4 — The Family of Test Doubles

**Capability:** Name and correctly distinguish dummy, stub, fake, spy, and mock — and reach for the lightest one that honestly covers what the test needs.

**Concepts in this level's cluster:** the five doubles (dummy, stub, fake, spy, mock), the directional rule "stub feeds, mock asserts," terminology drift across frameworks, and choosing the lightest double.

### Teaching

Picture a film set. The window that gets smashed is sugar glass — a **dummy**, present only to fill a slot in the frame, never actually depended on; the moment code *does* call a method on it, it's stopped being a dummy. The café TV loops a pre-recorded segment regardless of what happens around it — a **stub**, pre-programmed with canned answers, feeding the scene (and the test) a controlled input, asserting nothing itself. The exploding car is a real, working, purpose-built vehicle — a **fake**: a genuine, simplified implementation (the canonical example is an in-memory store standing in for a real database) that maintains state correctly across multiple calls, unlike a stub which can only say "when called with X return Y." A camera quietly rolling throughout the whole take and replayable afterward is a **spy** — passive, records calls (arguments, count, order) for the test to interrogate *after* the act. The director standing by with an expectation that stops the take mid-scene if violated is a **mock** — pre-programmed with expectations, and it fails the test itself the moment the contract breaks.

The single most important rule in this cluster: **stub feeds, mock asserts.** A stub is arrange-phase infrastructure — it exists so the code under test has something to consume; it has no opinion about whether it was called once, twice, or never. A mock (or spy, less eagerly) *is* the assertion mechanism — it's verifying that an interaction happened. Get this backwards in either direction and you get a specific failure mode: using a mock where a stub would do couples your test to *how* the code works internally, so a harmless refactor that preserves behavior still breaks the test; using a stub where interaction verification was actually needed lets the code silently skip the collaboration entirely while the test stays green, earning false confidence.

Frameworks muddy this vocabulary constantly — a `jest.fn()` behaves like a spy but is called a "mock function"; `sinon.stub()` can act as either a stub or a spy depending on configuration. This vocabulary (dummy/stub/fake/spy/mock) is for *thinking*, independent of what your specific tool calls its constructs. Verify your stack's actual APIs against current docs.

**Choosing the lightest double** is the practical skill: if all you need is a plausible return value, a stub is the honest choice — reaching for a mock there means asserting on *how* the value was retrieved, an implementation detail you didn't need to promise. If the collaborator needs to accumulate state across calls and respond differently based on it, a stub isn't powerful enough — use a fake. If the test is specifically verifying a side effect happened (an event published, an email sent), a spy or mock is honest because the *interaction itself* is the contract. If a parameter exists only to satisfy a signature and is never touched, a dummy is the honest — and lightest — choice.

**Prove it:** For one unit with a collaborator, write three versions of a test that replace the collaborator with (a) a stub, (b) a fake, and (c) a spy or mock, and write one sentence on what each version is actually verifying and why you'd pick it.

---

## Level 5 — Contract, Not Implementation

**Capability:** Assert on a unit's observable contract — what a caller sees — never on its internal implementation, except in the specific cases where an interaction genuinely *is* the contract.

**Concepts in this level's cluster:** contract vs. implementation detail, state-based vs. interaction-based assertions, the promise metaphor, the mockist/classicist tension, and snapshot tests as an implementation-pinning trap.

### Teaching

A vending machine's contract is: money in, correct drink out. You don't care whether the internal conveyor moved left or right, or in what order the solenoid and motor fired — those are private mechanical decisions the manufacturer can freely redesign as long as your cola still drops. If you wrote a test asserting "the solenoid must fire, then the motor, then the belt moves exactly 3cm left," you've made promises you didn't need to make; when the manufacturer improves the internals without changing the customer experience, your test breaks for no real reason.

A unit's **contract** is everything a caller legitimately observes: return values and outputs, observable state changes visible through the public interface, and external effects other parts of the system depend on (an email sent, a charge applied, a record written that gets read elsewhere). The **implementation** is everything else: which private helpers ran, in what order, how many times an internal counter incremented, whether a loop or recursion did the work. The guiding question for any assertion: **does a caller outside this unit observe or depend on this detail?** If yes, contract. If no, implementation — don't pin it.

State-based assertions ("the returned balance is 400") survive any refactor that preserves that outcome, because they only check the *what*. Interaction-based assertions sit on a spectrum: "the payment gateway was charged exactly once with amount 400" is an externally meaningful fact worth asserting — the interaction *is* an observable promise. "The internal fee-calculator helper was called with (400, 0.02)" is a private mechanical decision no caller depends on — asserting it is pure implementation-pinning. The practical test for any interaction assertion: **would a caller outside this unit, or a stakeholder reading the requirements, care whether this happened?**

Frame every assertion as a promise: "this detail will be true after every valid future change to this codebase, or my test goes red and someone has to investigate." State-based assertions on meaningful outputs are cheap promises — they only break when something real breaks. Interaction assertions on internal steps are expensive promises — they break whenever someone reorganizes code without changing a single observable behavior, generating investigative overhead for zero value.

This connects to the classicist (Detroit) vs. mockist (London) schools: classicists prefer real collaborators and assert on state, which is naturally immune to this failure mode because there are no mocks to over-assert on; mockists isolate every unit with mocks and assert on interactions, which requires exactly the Level-5 discipline to keep only contract-level assertions and drop internal-step ones. Neither school is wrong — the discipline of asking "is this interaction a real promise or an internal step?" is what keeps either style honest.

Snapshot tests deserve a specific callout: a snapshot capturing an entire rendered output — including incidental whitespace, generated keys, implementation-specific field order — pins the *entire implementation surface* and breaks on every safe internal change. A snapshot is fine when the full output genuinely *is* the contract (a stable wire format); it's a trap when it captures internal representation nobody outside the unit inspects directly.

**Prove it:** Take a test that asserts on internal calls (a private method or a sequence of helper invocations), decide whether the interaction is a real contract or an internal detail, and rewrite it to assert on observable output — or, if it is a true contract, justify the interaction assertion in one sentence.

---

## Level 6 — Fixtures, Factories, and Builders

**Capability:** Produce test data with intent — shared fixtures only where genuinely shared, factories that default to valid, and builders whose one override announces exactly what the test is about.

**Concepts in this level's cluster:** fixtures vs. factories vs. builders, the Object Mother pattern, "make the default valid, make the override salient," the over-shared-fixture trap, and determinism in factories.

### Teaching

You don't order a latte by specifying water temperature, bean grind, and milk ratio — you say "a latte, oat milk, no sugar," starting from a canonical default and stating only what differs. Good test data works the same way: a test about "transfer fails when balance is zero" cares about exactly one field. It needs the rest of the account to be *valid* (or the code will crash on precondition checks before you reach the behavior you care about), but the name, address, and creation date are noise the test shouldn't have to state.

Three tools sit on a spectrum from maximum locality to maximum reuse. **Inline literal data** — constructing the object directly in the test body — is maximally visible but verbose; fine for a two-field value object, a wall of noise for a fifteen-field entity. **Fixtures** are shared setup blocks (`beforeEach`, `setUp`) that amortize construction cost across tests that genuinely need identical starting state; their risk is scope creep — once a fixture is load-bearing for fifty tests, changing it for a new test means auditing whether it breaks the other forty-nine. **Factories** are functions that build a valid object with sensible defaults, centralizing "what does a valid object look like" in one place. **Builders** add a fluent override chain on top — `aUser().withBalance(0).build()` — ideal when objects have many optional dimensions and different tests vary different combinations; the chain of `.with` calls reads as a sentence describing what's relevant. A related named pattern, the **Object Mother**, offers ready-made canonical objects (`anActiveUser()`, `aSuspendedUser()`) for a small vocabulary of common scenarios, but combines poorly once you need combinations of states — at which point you've reinvented the builder.

The core discipline is two-sided: **make the default valid, make the override salient.** A factory that produces an *invalid* object (missing a required email, say) forces every caller to patch it up before use, and those patches scatter across the suite as invisible, copy-pasted noise — the factory has failed at its one job. When the default is valid, the single override a test makes is the loudest thing in the arrange block; the reader's eye lands on it first and understands immediately what the test is about. Every field you specify that isn't the subject of the test is a noise word.

The **over-shared fixture** is the predictable decay product: a setup block reasonable when five tests needed it, grown to serve fifty, most of which only need a fraction of what it provides. It does three things wrong simultaneously — wastes setup on tests that don't need it (and breaks all of them if any one constructor changes), hides the relevant data from each test (an account's "real" balance is buried in a fixture nobody wants to touch), and creates accidental coupling (you can't change the fixture for one test without risking twenty others, so people mutate results in the test body instead, which is worse). This is the Level-3 mystery guest at team scale; the fix is always to replace the fixture with per-test factory calls that build exactly the state needed.

None of these tools is mutually exclusive — inline construction for trivial value objects, fixtures for genuinely stable shared infrastructure, factories as the general workhorse, builders when combinations proliferate. The mistake is letting inline construction sprawl or a fixture calcify, not using any particular tool.

A quiet but important warning: **factories that reach for randomness or the wall clock silently introduce nondeterminism.** A random ID can collide across a test run; a `DateTime.now()` timestamp can land on an inconvenient boundary. Factories feeding deterministic tests must themselves use fixed, literal values (or a deterministic counter for uniqueness) — this is the direct bridge into Level 7.

**Prove it:** Build a factory or builder for a domain object that returns a valid default, then rewrite two tests to use it so each overrides only the field its behavior cares about — and identify one over-shared fixture in your codebase that this would replace.

---

## Level 7 — Deterministic Tests

**Capability:** Build tests that give the same verdict on every run and every machine, by eliminating — not retrying past — every source of nondeterminism.

**Concepts in this level's cluster:** the five nondeterminism sources (wall clock, randomness, unstable ordering, concurrency, environment), injected clocks and seeded random sources, refusing retry-as-fix, and quarantine as a bounded stopgap.

### Teaching

Imagine a bathroom scale that reads a different number every time you step on it, even standing perfectly still. You stop trusting it within a week — you glance at it out of habit and walk away without registering the reading. That's a flaky test suite: the danger isn't any one wrong reading, it's that the whole team learns to interpret red as probably noise, so the one time it's a real regression, it gets dismissed alongside the phantom failures.

Nondeterminism enters through five well-known, finite sources, each with a known countermeasure.

**Wall clock** — code calling "now" directly produces different values across runs, breaking at midnight, across timezones, or at DST boundaries. Countermeasure: inject a clock as a collaborator instead of calling the system clock directly; production wires in the real clock, tests inject a fixed one frozen at a known instant. Both sides of any time-based assertion should reference the *same* frozen instant.

**Randomness** — an unseeded generator produces a different sequence every run, so the test is a lottery you didn't know you were playing. Countermeasure: seed the generator with a fixed value, or better, inject the random source as a collaborator the test fully controls. The same applies to ID generation — inject the generator, or assert on properties of the ID (non-empty, unique, valid format) rather than its exact value.

**Unstable ordering** — hash maps, sets, and unordered query results have no guaranteed iteration order; a test asserting on the raw order of such a collection is asserting on a promise that was never made, and can pass for months before a runtime upgrade or query-planner change flips it. Countermeasure: sort both the actual and expected collections by the same key before comparing, unless order truly is part of the contract (a priority queue), in which case make that sort explicit in production code.

**Concurrency** — real async work interleaves nondeterministically; a test that spawns background work and asserts before it's guaranteed to finish is a race, passing most of the time and failing occasionally with no obvious trigger. Real sleeps (`Thread.sleep`) are the worst countermeasure — they don't guarantee completion, they always cost the full sleep duration even when work finishes early, and they introduce their own race between sleep duration and work duration. The real fix: inject a controllable/synchronous scheduler, or use an explicit signal (a latch, a promise) that the code resolves when work completes.

**Environment** — reaching a real filesystem, network, database, or ambient environment variable puts the test at the mercy of external drift. Countermeasure: replace with fakes or stubs that behave identically everywhere; this is the same fix Level 3 uses for independence and Level 4 provides the vocabulary for.

The deeper discipline is **refusing the retry.** A flaky test's easiest "fix" is a framework retry — run it up to three times, count any pass as a pass. This is wrong for three compounding reasons: the underlying cause is still there and will keep costing CI time as it accumulates across the suite; the flake might be revealing a *real* race condition in production code, which the retry then ships unfixed; and establishing the norm that red sometimes just needs a re-run degrades the signal value of *every* red bar, not just the flaky ones. The only acceptable use of isolation is **quarantine** — a temporary, tracked removal from the blocking suite (measured in days, with an open ticket and a named owner) while the real cause is investigated; quarantine that never gets resolved is the retry anti-pattern wearing a badge.

Determinism sits on top of everything below it in this ladder: Level 2's one-reason-to-fail means that once you eliminate timing noise, a remaining failure is unambiguously about behavior. Level 3's independence means cross-test state leakage isn't secretly the real cause. Level 4's doubles give you the mechanism (fakes, injected clocks) to make the environment source controllable. Nondeterminism is where all three disciplines have to already be in place.

**Prove it:** Take a test that touches time or randomness, make it deterministic by injecting a fixed clock and a seeded source, then take one known flaky test, diagnose its true nondeterministic cause, and fix the cause rather than adding a retry.

---

## Level 8 — Over-Mocking and Brittleness

**Capability:** Recognize when doubles have backfired — when a test restates the implementation instead of guarding behavior — and know specifically why mocking a dependency you don't own is dangerous.

**Concepts in this level's cluster:** the mock-setup-to-logic ratio, the three harms of over-mocking, brittle vs. robust as a spectrum, mocking what you don't own, and the thin owned wrapper remedy.

### Teaching

Picture an extraordinarily realistic crash-test dummy — synthetic organs, articulated fingers — bolted to a seat, confirming every sensor reading matches the engineers' calculated model exactly. The test *confirmed the model*, not the car: it couldn't capture what happens when mass shifts unexpectedly in ways the model didn't anticipate. A heavily mocked test does the same thing — when every collaborator does exactly what you told it to do and the test passes, you've confirmed your code performs the choreography *you* scripted, not that the behavior is actually correct. This is the central irony: over-mocking *feels* rigorous (lots of setup, explicit expectations) while being less honest than a test with no doubles at all, because at least the undoubled test exercises a real path.

Over-mocking causes three harms simultaneously. **Coupling to how**: pinning which methods get called, in what order, with what arguments encodes not just what the unit should do but exactly how — every harmless refactor (extracting a helper, reordering two independent operations) breaks the test for zero behavioral reason. **False confidence**: a mock always behaves perfectly by construction, so a test mocking a database returns exactly what you told it to, regardless of whether the real database would ever actually behave that way in that situation — the test is green, the feature ships broken. **Teaches implementation, not behavior**: six months later, reading the mock setup teaches you the internal machinery, not the observable guarantee the test enforces.

A fast empirical signal: the **mock-setup-to-logic ratio**. Count lines of mock configuration against lines of act+assert. When setup rivals or exceeds the logic, the test is almost certainly brittle and probably dishonest — either the production code genuinely does too much (fix the code) or the test modeled the implementation instead of the behavior (fix the test).

Brittleness is a spectrum, not a binary: most brittle is verifying specific private methods called in a specific order (almost always wrong); quite brittle is verifying specific public methods with specific arguments (breaks on any signature-preserving rename or split); moderately stable is verifying an interaction happened at all, without exact arguments; stable is asserting on observable output or state; most stable is asserting on durable invariants with real or near-real collaborators. The self-check: *if I completely reimplemented this unit's internals while preserving its contract, would this test still pass?* If no, it's coupled to the implementation.

The most insidious specific consequence: **tests can pass while the real collaboration is broken.** If `OrderProcessor` calls `InventoryService.reserve(itemId, quantity)` and a test stubs `InventoryService` to always return success, then someone changes `reserve`'s signature and forgets to update the caller — the stub, being infinitely compliant, still returns success. The test stays green. The integration is broken. A real or faithfully-maintained fake collaborator would have surfaced the break immediately.

A specific, especially damaging sub-case: **mocking what you don't own.** Stubbing a third-party HTTP client, cloud SDK, or standard-library type directly encodes *your* assumptions about its behavior into the test. Those assumptions can be wrong today and will never self-correct when the library changes — the library updates its error-handling, your stub still returns the old shape, your tests stay green, and the real error path is untested. The remedy is a **thin owned wrapper**: define a small interface representing exactly what your domain needs (e.g., `EmailGateway.send(to, subject, body)`), implement it against the real library in production, fake the interface in unit tests, and write a separate, narrow integration/contract test that verifies the real wrapper against the real dependency. Only mock what you own; wrap what you don't until you do.

This connects to the classicist/mockist axis from Level 5: neither school is universally correct. Most experienced practitioners use real collaborators for fast, deterministic, pure logic; fakes for slow or stateful dependencies; and mocks sparingly, only where the interaction itself is the contract.

**Prove it:** Find a mock-heavy test where the mock setup rivals the production code, rewrite it to use a fake or a real collaborator and assert on observable behavior, and separately replace one mock of an un-owned dependency with a fake of a thin owned wrapper.

---

## Level 9 — Generative & Table-Driven Tests

**Capability:** Move beyond hand-picked examples — collapse copy-pasted cases into a table, and assert properties that must hold across all generated inputs, letting the framework shrink failures to a minimal counterexample.

**Concepts in this level's cluster:** table-driven tests, property-based tests, the four property patterns (round-trip, invariant, idempotence, oracle), metamorphic properties, generators and shrinking, and choosing example vs. table vs. property by what the behavior affords.

### Teaching

A blacksmith tests a new sword against the props lying around — a straw dummy, a plank, a rope — and ships it, satisfied. Months later a knight returns it broken from an angle nobody in the shop thought to test. That's the boundary of hand-picked example tests: they check the cases you imagined, and bugs live precisely in the cases you didn't.

**Table-driven tests** solve half this problem. A shared test body — the arrange/act/assert you'd have written anyway — runs once per row of a table of (input, expected) pairs. Adding a case becomes a one-line addition instead of a copy-pasted function. Two things matter: each row needs a human-readable **description**, because otherwise a failure just says "case index 3 failed" and you're back to spelunking (this connects directly to Level 2's one-reason-to-fail — the row's label is its failure report); and the table, read top to bottom, makes coverage *auditable at a glance* — you can literally see "we tested empty, one, and ten — do we have the maximum? a negative number?" Use a table when one behavior has multiple cases sharing a body; don't use one when each "case" actually needs meaningfully different setup — that's multiple behaviors, not one family of cases.

**Property-based tests** go further: instead of specifying inputs and outputs, you state a **property** — a fact that must hold for *all* valid inputs — and a generator throws hundreds of inputs at it trying to break it. When it finds a failure, it **shrinks** the counterexample: systematically simplifying the failing input (removing characters, trying smaller numbers) while confirming the failure persists, until it can't reduce further. The result is the smallest input that still breaks the property — a minimal, comprehensible bug report, not a 2,000-character generated string.

Four property patterns are worth knowing by name. **Round-trip**: `decode(encode(x)) == x` — encoding and decoding are inverses, and this property exercises both sides simultaneously, catching asymmetries no one would hand-pick. **Invariants**: something always true about output regardless of input — a sorted list has the same length and multiset of values as its input, and is non-decreasing. **Idempotence**: `f(f(x)) == f(x)` — applying an operation twice equals applying it once, valuable for normalization, formatting, deduplication. **Oracles**: comparing a fast, optimized implementation against a slow, obviously-correct reference (`fast(x) == slow(x)`) — the oracle can be a naive loop or brute-force search whose simplicity makes it trustworthy even though it's too slow for production. A fifth, harder pattern is the **metamorphic property**: when no oracle or exact expected output exists, you can still state a *relationship* between related inputs — adding a duplicate item to a set shouldn't decrease the count of results containing it.

Property tests routinely find edge cases example tests never imagine: empty inputs, boundary values (INT_MIN/MAX), unicode and special characters, duplicates, and unexpected orderings — because generators explore these systematically rather than by human imagination. But there are real costs: failures are harder to read *before* shrinking (trust the shrinker; don't diagnose the raw generated input), generators typically need constraining to the function's valid domain (an unconstrained generator feeding `factorial(n)` negative numbers produces noise, not bugs), and some behaviors have no clean property at all — a function whose correctness is "produce this exact formatted string" is an example, and forcing a property onto it (checking only that the output "contains the invoice number") produces a weaker test that misses everything else about the output.

The most common property-testing failure is **writing a property that restates the implementation** — asserting `add(a, b) == a + b` is a tautology built from the same operation the implementation uses, and it will always pass even if the implementation is wrong. Properties must say something about *structure* (round-trips, invariants, relationships), not re-derive the value.

The choice among example, table, and property is not a hierarchy — it's three shapes for three kinds of correctness, and they combine: a string encoder might deserve a round-trip property, an example test for one known problematic character, *and* a table for a full set of known escape sequences.

**Prove it:** Convert a cluster of copy-pasted example tests into one table-driven test, then write one property-based test for a behavior with a clean property (a round-trip, invariant, or idempotence) and report the minimal counterexample it shrinks to — or, if none, why an example test was the right call.

---

## Level 10 — Owning Test-Design Conventions

**Capability:** Set and defend the conventions a whole team writes tests by — naming, stable assertion boundaries, doubles policy, flake policy, and test-data approach — backed by shared infrastructure that makes the right test the easy test, and defended against both the skeptic and the zealot.

**Concepts in this level's cluster:** the five policy areas, shared fakes/matchers/builders as unglamorous infrastructure, the north star of confidence-and-changeability vs. coverage-as-goal, and the capstone skill of auditing a real suite.

### Teaching

Picture a neighborhood built by five contractors, each with their own idea of "up to code" — different footing depths, one using cheaper aluminum wiring. No individual house is necessarily incompetent, but the neighborhood is structurally inconsistent and unsafe in spots, because nobody wrote the building code first. A test suite drifts the same way: five engineers, left alone, invent five naming schemes, five doubles philosophies, five flake-handling habits. The master's job at this level isn't writing one more good test — it's writing the building code, and more importantly, building the infrastructure that makes following it the *easy* path.

**Five policy areas** need explicit answers. **Naming** (Level 2 at team scale): specify the pattern (subject-behavior-condition or your idiom's equivalent), and specifically forbid naming after the *method* under test rather than the *behavior* — `UserService_save_throwsWhenEmailIsNull` goes stale the moment you rename `UserService`; `save_user_rejects_null_email_with_validation_error` doesn't. **Stable assertion boundaries** (Levels 5 and 8): define, concretely for your codebase, what "externally meaningful effect" means — an audit record's existence is observable and worth asserting; whether an internal formatter was called is not. **Doubles policy** (Levels 4 and 8), the most contentious area: what may be mocked (only types you own — third parties get a thin wrapper); what must be faked (heavy shared infrastructure like a DB layer or message queue gets one shared, contract-tested in-memory fake, not fifty divergent hand-rolled ones); what's tested for real (pure functions, simple value objects — don't double what's safe to exercise directly). **Flake policy** (Level 7): a specific threshold for "flaky," a mandated response (open a ticket, quarantine within a bounded window, fix the actual nondeterminism source), and an explicit ban on retries as anything but a named, ticketed stopgap. **Test-data approach** (Level 6): a factory or builder per domain object, living in a shared package, with over-shared fixtures for test data explicitly forbidden.

Writing the document is the visible work; the **unglamorous infrastructure** is what actually determines whether it sticks. Three investments pay for themselves repeatedly: **shared fakes** for the systems everyone touches (a DB layer, a message bus) — implemented against the real interface's actual contract, not a hand-waved approximation, and verified against the real thing in an integration test so the fake can't silently drift. **Custom matchers** that turn verbose field-by-field comparisons (`assertEqual(order.status, "completed")`, `assertEqual(order.items.length, 2)`...) into a domain sentence (`assertOrderCompleted(order, {items: 2, total: 49.99})`) with a failure message that actually diagnoses the problem. **Builders for the three-to-five domain objects** that dominate the suite, so that `new OrderBuilder().withStatus("pending").build()` announces intent instantly instead of forcing readers to guess which of twelve set fields matters.

The **north star** every convention decision answers to is **confidence and changeability** — not a coverage number, not ceremony. **Coverage-as-goal is Goodhart's Law applied to testing**: a percentage chased as a target stops measuring confidence and starts measuring itself; a suite at 95% coverage built from vacuous assertions and over-mocking provides *less* real confidence than a leaner suite of sharp behavioral tests. The convention document should say this explicitly, protecting the team from a manager's coverage gate accidentally incentivizing the wrong behavior.

The **capstone skill** is auditing a real, already-evolved suite. Five recognizable diseases recur constantly: **brittle interaction tests** (every collaborator mocked, every mock call verified — restating the implementation rather than the contract); **over-shared fixtures** (a `beforeAll` blob a hundred tests depend on, impossible to touch safely); **mocked-out unowned dependencies** (a third-party library mocked directly, invisible until the real integration breaks); **muted flakes** (a retry count masking a real, accumulating nondeterminism problem — often 15% of a suite once you strip the retries and look); and **vacuous assertions** (green, trusted, protecting nothing — the hardest to spot because they look fine on a casual read). A useful audit names each disease's location, quantifies its **trust cost** (how it misleads the team about whether the software works) and **maintenance cost** (how it makes change expensive), and — critically — pairs every finding with a concrete migration: a sequence of steps, an owner, and a way to verify it's actually fixed. An audit with no migration is just a written indictment; it changes nothing.

Two failure modes bracket this work. The skeptic ("I've built fine without this for twenty years") is answered not with "rules are good" but with the specific cost the convention prevents. The zealot (100% coverage as virtue, gold-plated ceremony) is answered with the same north star: a convention that costs more than it prevents is a bad convention. Conventions should be phrased as defaults with explicit escape hatches, not commandments — and they need an owner and a scheduled review, because a convention that fit a team of three breaks, not from being wrong, but from the codebase changing shape underneath it.

**Prove it:** Write a one-page test-design convention doc for a real codebase — naming scheme, stable assertion boundaries, doubles policy, flake policy, and test-data approach — and attach an audit of that suite naming its three worst test-design problems and the migration that fixes each.

---

## Glossary

- **Act phase**: The single call in a test that exercises the behavior under test. Keeping it to exactly one call makes a failure unambiguous.
- **Arrange-Act-Assert (AAA)**: The three-phase shape of a test — set up, perform one action, assert one observable result — made visually distinct so a reader can jump straight to what matters.
- **Assertion**: The executable claim a test makes about an observable result. The assertion is the point of the test; everything before it is staging.
- **Behavior under test**: The single observable thing a test guards. If you can't name it in one sentence, the test is doing too much.
- **Brittle test**: A test that breaks on changes that preserve behavior, imposing maintenance cost without catching real bugs.
- **Builder**: A construct starting from a valid default object, letting a test override only the one field its behavior depends on.
- **Classicist (Detroit) school**: Prefers real collaborators and asserts on resulting state; refactor-tolerant, coarser failure localization.
- **Confidence and changeability**: The north star of testing — tests exist to enable safe change, not to satisfy a coverage number or ceremony.
- **Contract**: A unit's externally observable promise — inputs, outputs, visible effects — as opposed to its internal wiring.
- **Coverage-as-goal (Goodhart)**: The trap where a coverage percentage chased as a target stops measuring confidence and starts measuring itself.
- **Custom matcher**: A reusable, domain-specific assertion that reads in business language rather than raw value diffs.
- **Determinism**: The property that a test gives the same verdict on every run and every machine, depending only on the behavior under test.
- **Doubles policy**: A team convention specifying what may be mocked, what must be faked, and what is tested for real.
- **Dummy**: A placeholder passed only to satisfy a signature and never actually used.
- **Fake**: A working but simplified implementation of a dependency (e.g., an in-memory store standing in for a database).
- **Fixture**: Shared test setup — useful when many tests genuinely share state, dangerous when it becomes a rigid, over-relied-on blob.
- **Flake policy**: A team convention treating nondeterminism as a bug to fix, never a failure to retry.
- **Flaky test**: A test that sometimes passes and sometimes fails without any behavioral change — trains the team to ignore red bars.
- **Factory**: A function that builds a valid object with sensible defaults so tests get a working instance without specifying every field.
- **Generator**: The component of a property test that produces inputs, often constrained to the function's valid domain.
- **Hermetic test**: A test that controls its own world entirely and doesn't reach out to live, drifting external systems.
- **Idempotence**: The property that applying an operation twice yields the same result as applying it once.
- **Implementation detail**: The internal steps (private methods, call order, helper counts) by which a unit fulfills its contract; tests asserting on these break on harmless refactors.
- **Injected clock**: A controllable time source passed into code as a dependency, instead of calling the wall clock directly.
- **Interaction-based assertion**: An assertion that a collaborator was called in a certain way — appropriate only when the interaction is itself an observable contract.
- **Invariant**: A condition that must always hold regardless of input.
- **Metamorphic property**: A relationship between outputs for related inputs, used when no exact oracle exists.
- **Mock**: A double pre-programmed with expectations that fails the test itself if the specified interactions don't occur.
- **Mockist (London) school**: Isolates a unit with mocks and asserts on interactions; sharp failure localization, more refactor-fragile.
- **Mocking what you don't own**: Stubbing a third-party or standard-library dependency directly, encoding unverified assumptions about it.
- **Mystery guest**: A test whose driving data lives far away in distant setup, making the body incomprehensible on its own.
- **Nondeterminism sources**: The finite causes of flakiness — wall clock, randomness, unstable ordering, concurrency, environment.
- **Object Mother**: A named-helper pattern returning ready-made canonical test objects for common scenarios.
- **Observable effect**: An externally meaningful consequence (an email sent, a gateway charged) that is a genuine part of the contract.
- **One reason to fail**: The principle that a test should go red for exactly one nameable behavior.
- **Oracle**: A simpler, obviously-correct reference implementation a property test compares the real implementation against.
- **Order dependence**: A latent flake where a test only passes if certain other tests ran first.
- **Over-mocking**: Wrapping a unit in so many doubles that the test restates the implementation and can pass while the real collaboration is broken.
- **Over-shared fixture**: A large shared setup many tests lean on, so changing it for one test breaks others and hides relevant inputs.
- **Property**: An invariant or relationship that must hold across all inputs.
- **Property-based test**: A test asserting a property holds for all generated inputs, with failures shrunk to a minimal counterexample.
- **Quarantine**: Temporarily isolating a flaky test from the main suite — acceptable only as a short, tracked stopgap.
- **Retry-as-fix**: The anti-pattern of re-running a flaky test until it passes instead of investigating the cause.
- **Robust test**: A test that stays green through behavior-preserving refactors and turns red only for genuine regressions.
- **Round-trip property**: `decode(encode(x)) == x` — one of the most reliable, broadly applicable properties.
- **Salient override**: The single field a test changes from a factory/builder default, doubling as its statement of intent.
- **Seeded random source**: A random generator initialized with a fixed seed so generated values are reproducible.
- **Setup / teardown**: Code establishing fresh state before a test and cleaning up what it created afterward.
- **Shared mutable state**: State (a static cache, module-level variable, leftover DB row) that leaks between tests and breaks independence.
- **Shrinking**: A property-testing feature that reduces a failing input to the smallest counterexample that still fails.
- **Spy**: A double that records how it was called so the test can inspect the calls afterward.
- **Stable assertion boundary**: A deliberately chosen layer at which tests assert, drawn so internal refactors don't cascade into mass rewrites.
- **State-based assertion**: An assertion on the result or state a caller observes, surviving behavior-preserving refactors.
- **Stub**: A double that returns canned, predetermined answers, feeding controlled input into the code under test.
- **Stub-feeds, mock-asserts**: The directional distinction — a stub provides input; a mock verifies an interaction.
- **Suite audit**: A structured review naming a test suite's specific design diseases, their cost, and the migration that fixes them.
- **Table-driven test**: A single test body run over a list of (input, expected) cases.
- **Test double**: A stand-in for a real collaborator; the family is dummy, stub, fake, spy, mock.
- **Test independence**: The property that a test passes or fails the same way alone, in any order, and in parallel.
- **Test name as a sentence**: A name stating what happens and under what condition, turning a CI failure into a readable diagnosis.
- **Thin owned wrapper**: A small interface you control around a foreign dependency, faked in unit tests, verified against the real thing separately.
- **Valid-by-default**: A factory or builder design where the produced object is already valid without any caller-supplied values.
- **Vacuous assertion**: An assertion that can never fail — shows green and earns undeserved confidence; worse than no assertion at all.
