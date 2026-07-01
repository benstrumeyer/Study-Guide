---
tags: [testing, test-design, test-doubles, mocking, fixtures, property-based-testing, concepts-ladder]
---

# Writing Good Tests — Test Design & Doubles: Concepts Ladder

Most engineers learn to write a passing test long before they learn to write a *good* one — and the difference is enormous. A good test catches the bug it was written for and stays quiet otherwise; a bad test fails on a harmless rename, passes while the feature is broken, or buries its one meaningful claim under setup nobody understands. The cost shows up later, when the suite is so brittle that people stop refactoring, or so untrustworthy that a red bar gets ignored. This ladder is the craft of the individual test: how to shape it, name it, isolate it, feed it data, and replace its collaborators so that it remains a sharp tripwire rather than a maintenance tax. It assumes you can already run a test and write an assertion. It does not re-teach the test pyramid (which level to test at) or the red-green-refactor loop — it teaches what makes any single test, at any level, worth keeping. The rungs build: you cannot reason about doubles before you can structure a test, you cannot judge over-mocking before you can name the doubles, and you cannot set team conventions before you have personally felt every trap below them. Each rung names a cluster of ideas and a handle — a concrete artifact that proves you own it.

---

## Rung 1 — [Beginner] Arrange, Act, Assert

**Cluster: the three-phase shape and the empty-assertion trap**

Every test, no matter the language or level, has the same skeleton: you *arrange* a situation, *act* by performing the one thing under test, then *assert* that a specific observable result holds. Making those three phases visible — even with a blank line between them — is the single cheapest thing you can do to make a test readable, because a future reader can see at a glance what was set up, what was exercised, and what was expected. The discipline that matters most here is keeping the act phase to a *single* call. When a test performs three actions and then asserts, a failure no longer tells you which action broke; the test has quietly become three tangled tests sharing one verdict.

The trap to internalize at this rung is the assertion that cannot fail. A test that runs your code and then checks nothing — or checks something vacuously true, like that an object is not null when it could never be null — is worse than no test at all, because it shows green and earns trust it never deserved. It is a smoke alarm with no battery. The other half of the trap is asserting on the wrong thing: pinning down some incidental detail the code happens to expose rather than the result you actually care about. The assertion *is* the test; everything before it is staging. Get into the habit of asking, before you write it, "what claim am I making, and what change would rightly turn this red?"

**Handle:** Take a test you wrote and mark its three phases explicitly; confirm the act phase is one call, and rewrite the assertion to name the one result you actually care about (deleting any assertion that could never fail).

---

## Rung 2 — [Beginner] One Reason to Fail

**Cluster: single behavior per test, and names that read as sentences**

A good test is precise about *why* it would go red. If a single test asserts six unrelated things, then a red bar tells you only that "something in this big test broke" — you still have to open it and read to learn which. The fix is one behavior per test: each test guards a single, nameable claim, so that when it fails, the failure itself is the diagnosis. This is not a rule against multiple assertions — several assertions describing one coherent outcome are fine — it is a rule against testing several *different* behaviors in one body. The smell is the word "and" in what the test does: "creates the user and sends the email and logs the event" is three tests wearing a trench coat.

The lever that makes this pay off is naming. A test name should describe the behavior and the condition: *what* happens, and *when*. A name like `transfer_fails_when_source_account_is_overdrawn` turns a CI failure into a readable sentence — you know what broke before opening the file. A name like `test_transfer_2` tells you nothing and forces a read. Good names also keep you honest: if you cannot name the single behavior a test checks, that is a sign the test is doing too much. The combination — one behavior, one failure reason, one descriptive name — is what lets a suite act as a precise instrument instead of a vague alarm.

**Handle:** Find a test that checks more than one behavior, split it into separate tests each guarding one behavior, and rename each so the name states what happens and under what condition.

---

## Rung 3 — [Novice] Readable, Independent Tests

**Cluster: tests as local stories; isolation, order-independence, cleanup**

A test is read far more often than it is written — usually by someone debugging at 2 a.m. who needs to know, fast, what it claims and why it broke. So a good test reads top-to-bottom as a small, self-contained story, with the inputs that *matter* visible right at the point of use, not buried in a setup block three screens away. The "mystery guest" problem — where the data driving the test lives somewhere distant and the test body is incomprehensible without hunting for it — is the chief enemy of readability. The cure is to keep the salient values local and obvious, and to push only genuinely shared, irrelevant scaffolding into setup.

The other half of this rung is independence. Each test must pass or fail on its own, regardless of what ran before it, in any order, in parallel or alone. A test that only passes "if you run the whole file in order" is a latent flake waiting for a parallel runner or a reordering to expose it. The usual culprits are shared mutable state — a static cache, a module-level variable, a database row left behind — that leaks from one test into the next. The discipline is to set up fresh state per test and tear down what you create, so tests are hermetic. Independent, readable tests are the precondition for everything later: you cannot trust a double, a property, or a fixture inside a test whose result depends on its neighbors.

**Handle:** Take a test file with shared mutable setup, make one test fully independent (fresh state, cleanup, no order dependency) and inline the inputs that matter into the test body, then prove it passes run alone and run in isolation.

---

## Rung 4 — [Novice] The Family of Test Doubles

**Cluster: dummy, stub, fake, spy, mock — and choosing the lightest one**

"Mock" is the word everyone overloads, but the family of test doubles has distinct members, and using the right one keeps a test honest about what it actually verifies. A *dummy* is a placeholder passed to satisfy a signature but never used. A *stub* returns canned answers to feed the code under test a controlled input — it is how you say "pretend the database returned this row." A *fake* is a real, working, but simplified implementation, such as an in-memory store standing in for a database. A *spy* records how it was called so the test can inspect the calls afterward. A *mock* is pre-programmed with *expectations* and fails the test itself if those interactions do not happen as specified.

The crucial distinction is direction: a stub feeds *into* the test (it provides input), while a mock asserts *about* the test (it checks an interaction occurred). Get this backwards and you get tests that either assert nothing or assert the wrong thing. The skill at this rung is reaching for the *lightest* double that does the job: if you only need a collaborator to return a value, a stub is enough — do not reach for a mock with verification machinery you will not use. If you need realistic behavior across many calls, a fake beats a forest of stubbed return values. Choosing deliberately, and naming what you chose, is what separates a test that documents a collaboration from one that just makes the red go away.

**Handle:** For one unit with a collaborator, write three versions of a test that replace the collaborator with (a) a stub, (b) a fake, and (c) a spy or mock, and write one sentence on what each version is actually verifying and why you'd pick it.

---

## Rung 5 — [Intermediate] Contract, Not Implementation

**Cluster: testing observable behavior; what every assertion promises not to change**

A unit has a contract — the inputs it accepts, the outputs it returns, and the externally observable effects it produces — and underneath, an implementation that fulfills that contract. The single most important idea for a durable suite is to test the contract and not the implementation. A test that asserts on the result a caller observes survives any refactor that keeps that result the same; a test that asserts on *how* the result was produced — which private method ran, in what order, how many times an internal helper was called — breaks the moment you rearrange the internals, even when behavior is perfectly preserved. Those broken tests are pure tax: they cost you a rewrite for a change that fixed nothing and broke nothing.

The mental model that makes this concrete: every detail a test pins down is a detail you have promised not to change cheaply. Pin down only what callers actually depend on. This is also where interaction assertions earn nuance — sometimes the *interaction is the contract*. "An email was sent to the customer" or "the payment gateway was charged exactly once" are externally meaningful effects, and asserting on them is testing behavior, not implementation. The judgment is distinguishing an interaction that is a genuine observable promise from one that is merely an internal step that happens to be visible through a mock. Test the former; never the latter.

**Handle:** Take a test that asserts on internal calls (a private method or a sequence of helper invocations), decide whether the interaction is a real contract or an internal detail, and rewrite it to assert on observable output — or, if it is a true contract, justify the interaction assertion in one sentence.

---

## Rung 6 — [Intermediate] Fixtures, Factories, and Builders

**Cluster: producing valid test data with intent; the over-shared-fixture trap**

Tests need objects to work on, and how you produce those objects quietly determines how readable and how brittle the suite becomes. There are three tools. A *fixture* is shared setup — useful when many tests genuinely need the same starting state, dangerous when it becomes a rigid blob that dozens of tests depend on and nobody can change. A *factory* is a function that builds a valid object with sensible defaults, so a test that does not care about the details gets a working object for free. A *builder* lets a test start from a valid default and override only the one field its behavior actually depends on — `aUser().withBalance(0).build()` says, loudly, "this test is about a zero balance and nothing else."

The art is making the *default valid* and the *override salient*. When a factory produces an object that is already in a valid, ordinary state, each test can mutate only what matters to it, and the mutation becomes the test's intent statement — the reader sees instantly what the test is really about. The trap on the other side is the over-shared fixture: one big setup that fifty tests lean on, so that changing it to suit a new test breaks twenty old ones, and so that any given test's relevant inputs are invisible because they were set far away. Builders and per-test factories dissolve this by keeping the irrelevant defaults out of sight and the relevant overrides in plain view.

**Handle:** Build a factory or builder for a domain object that returns a valid default, then rewrite two tests to use it so each overrides only the field its behavior cares about — and identify one over-shared fixture in your codebase that this would replace.

---

## Rung 7 — [Advanced] Deterministic Tests

**Cluster: killing nondeterminism — time, randomness, order, concurrency, environment**

A test must give the same verdict every time it runs, on every machine, or it cannot be trusted — and a test you cannot trust is worse than none, because a flaky red bar trains the whole team to ignore red bars. The sources of nondeterminism are well-known and finite: the wall clock (a test that compares to "now" breaks at midnight or in another timezone), randomness (an unseeded generator produces a different value each run), unstable ordering (iterating a hash whose order is not guaranteed, or assuming the database returns rows sorted), concurrency (race conditions between async operations), and environment (a test that reads a real file, a real network, or an ambient configuration). Each source has a standard countermeasure: inject a controllable clock instead of calling "now" directly, seed the random source or inject it, control ID generation, sort before asserting on collections, replace real sleeps with controllable time, and isolate from network and filesystem with fakes.

The deeper discipline is refusing to paper over a flake with a retry. A retried test that passes on the second attempt has not been fixed — its nondeterministic cause is still there, now muted. The professional move is to treat every flake as a real bug in the test (or sometimes a real race in the code, which is even more valuable to have caught) and to chase it to its true source. This rung depends on everything below it: a deterministic test is one whose single reason to fail (Rung 2) is behavior, whose isolation (Rung 3) prevents cross-test leakage, and whose collaborators (Rung 4) are controllable doubles rather than live, drifting systems.

**Handle:** Take a test that touches time or randomness, make it deterministic by injecting a fixed clock and a seeded source, then take one known flaky test, diagnose its true nondeterministic cause, and fix the cause rather than adding a retry.

---

## Rung 8 — [Advanced] Over-Mocking and Brittleness

**Cluster: when doubles backfire; mocking what you don't own; brittle vs robust**

Doubles are a sharp tool, and the advanced failure is using too many. When a unit is wrapped so thoroughly in mocks that the test merely re-states the implementation step by step, three bad things happen at once: the test couples to *how* the code works so it shatters on every refactor, it can pass while the real collaboration is broken (because the mocks always behave perfectly), and it stops verifying behavior and starts verifying that the code calls the methods the test author expected. Such a test is brittle and dishonest simultaneously — high churn, low confidence. The tell is a test where the mock setup is longer than the production logic it guards, or where reading the test teaches you the implementation but nothing about the behavior.

A specific, important sub-rule: be wary of mocking types you do not own — a third-party HTTP client, a cloud SDK, the standard library. When you stub a dependency you do not control, you are encoding your *assumptions* about how it behaves, and those assumptions can be wrong and will not get corrected when the real thing changes under you. The standard remedy is to wrap the foreign dependency in a thin interface you *do* own, test your code against a fake of that wrapper, and verify the wrapper itself against the real thing separately. The broader judgment is the same trade-off the classicist/mockist schools argue about: heavy mocking buys sharp failure localization at the cost of refactor-fragility and integration blindness, while real collaborators buy refactor-tolerance and integration coverage at the cost of coarser failures and more setup. The advanced practitioner picks per situation and can rewrite a brittle mock-laden test to assert behavior at a stabler boundary.

**Handle:** Find a mock-heavy test where the mock setup rivals the production code, rewrite it to use a fake or a real collaborator and assert on observable behavior, and separately replace one mock of an un-owned dependency with a fake of a thin owned wrapper.

---

## Rung 9 — [Expert] Generative & Table-Driven Tests

**Cluster: beyond hand-picked examples — tables, properties, invariants, shrinking**

Hand-written example tests check the cases you thought of, which is exactly their weakness: bugs love the cases you did not think of. Two techniques push past this. *Table-driven* tests run a single behavior across a list of cases — input and expected output — through one shared test body, so adding a case is one line, not a copy-pasted function. They keep the behavior under test in one place and make the full set of cases legible as a table, which both reduces duplication and makes gaps obvious. *Property-based* tests go further: instead of specifying inputs and outputs, you specify a *property* that must hold for *all* inputs, and the framework generates many inputs trying to break it. When it finds a failure, it *shrinks* the counterexample to the smallest input that still fails, handing you a minimal reproduction.

The expert skill is recognizing which properties are worth asserting, because not all behavior has a clean one. The classic patterns: *round-trips* (decode(encode(x)) equals x), *invariants* (a sorted list is the same length and the same multiset as the input), *idempotence* (applying twice equals applying once), and *oracles* (the fast implementation agrees with an obviously-correct slow one). Property testing routinely finds edge cases — empty inputs, huge values, unicode, duplicates — that example tests never imagine. But it has real costs: failures can be harder to read, generators often need constraining to produce valid inputs, and some behaviors genuinely have no clean property and are clearer as examples. The mastery is choosing example, table, or property testing by what the behavior affords, not by fashion.

**Handle:** Convert a cluster of copy-pasted example tests into one table-driven test, then write one property-based test for a behavior with a clean property (a round-trip, invariant, or idempotence) and report the minimal counterexample it shrinks to — or, if none, why an example test was the right call.

---

## Rung 10 — [Master] Owning Test-Design Conventions

**Cluster: team conventions, doubles policy, flake policy, and the north star**

The master sets the conventions a team writes tests by, and defends them without dogma. That means a documented naming scheme so a red CI bar reads as a sentence across everyone's code; explicit *stable assertion boundaries* so that internal refactors do not cascade into mass test rewrites; a *doubles policy* that says what may be mocked, what must be faked, and what is tested for real, so five engineers do not invent five incompatible mocking styles; a *flake policy* that treats nondeterminism as a bug to fix rather than a retry to add; and a shared way to produce test data — the factories, builders, and fakes that make the right test the easy test. The unglamorous infrastructure work — shared fakes for the systems everyone touches, custom matchers that make domain assertions read clearly, builders for the core domain objects — is what makes good test design the path of least resistance rather than a thing only the diligent do.

Holding the line requires an explicit north star: tests exist for *confidence and changeability*, not a coverage number and not ceremony. The master can say this to a skeptic who thinks testing is theater and to a zealot who treats 100% coverage as virtue, and back it with judgment rather than folklore — coverage chased as a target stops measuring confidence and starts measuring itself. The capstone ability is auditing a real suite: naming its specific diseases (brittle interaction tests, over-shared fixtures, mocked-out un-owned dependencies, muted flakes, vacuous assertions), explaining the trust and maintenance cost each imposes, and laying out the migration that turns the suite back into an asset. And then writing the conventions down so the practice survives any one person leaving.

**Handle:** Write a one-page test-design convention doc for a real codebase — naming scheme, stable assertion boundaries, doubles policy, flake policy, and test-data approach — and attach an audit of that suite naming its three worst test-design problems and the migration that fixes each.
