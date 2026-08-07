# Test-Driven Development: Tools

> The instruments that make red-green-refactor fast, honest, and repeatable — the test runner, the doubles, the coverage lens, and the fixtures — and how a staff engineer wields each one for design feedback rather than as a checkbox.

TDD is a discipline, not a library, so its "tools" are the concrete instruments you run the loop *with*: the runner that gives you the red and green bars, the assertion vocabulary that turns intent into a spec, the family of test doubles that lets you isolate a unit, the coverage and mutation lenses that tell you whether your tests actually bite, and the fixtures and builders that keep the setup honest. None of these are TDD. All of them decide whether your TDD is fast enough to stay a habit or slow enough to quietly abandon. This page is the instrument panel: what each tool answers, how a staff engineer actually reaches for it, and — the part tutorials skip — what each one cannot tell you.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| **Test runner (watch mode)** | "Is the bar red or green *right now*, and did it flip for the reason I expected?" | Every second of the loop — it is the loop's heartbeat. Keep it running continuously, filtered to the unit you're driving. |
| **Assertion / expectation library** | "Did the code do the specific thing I claimed, and does the failure message name what broke?" | Writing the failing assertion in the red step; choosing state-based vs interaction-based checks. |
| **Test-double framework** (stubs, spies, mocks, fakes) | "Can I isolate this unit from a slow, nondeterministic, or unbuilt collaborator?" | Rung 6-7 work: introducing a seam, driving outside-in, replacing the clock/DB/HTTP caller. |
| **Coverage tool** | "Which lines and branches did the suite never exercise?" | As a *gap-finder* after the fact — never as a target. Point it at code you believe is tested to find the branch you forgot. |
| **Mutation testing** | "Would my tests actually *fail* if the code were subtly wrong?" | Periodically, to audit whether green means anything — the honest answer to 'is this coverage real?' |
| **Fixtures / object mothers / builders** | "How do I construct valid test state without 40 lines of setup noise?" | The moment a test's arrange block dwarfs its assertion; when the same setup appears in three tests. |
| **Fake clock / seeded randomness** | "Can I make time and chance deterministic so the test is repeatable?" | Any unit that reads the wall clock, generates IDs, or samples randomness. |
| **CI test gate** | "Does the suite pass on a clean machine, not just mine?" | Continuously, as the backstop that catches the 'works on my box' fixtures and hidden global state. |

---

## Core tools, deeply

### The test runner in watch mode — the heartbeat

**What it is.** The program that discovers your tests, runs them, and reports pass/fail. In TDD its defining feature is not that it runs — it's that it runs *continuously and instantly*, re-executing on every save so the red and green bars are ambient, not something you invoke.

**How a staff engineer actually uses it.** The tutorial usage is "run the tests." The real usage is treating the runner as a design instrument with a sub-second feedback loop. You keep it running filtered to the single unit you're driving — one file, often one test — so the cycle time between writing an assertion and seeing it fail is measured in a heartbeat, not a coffee break. The moment the loop gets slow, TDD stops being reflex and starts being a chore you skip; a staff engineer treats a slow inner loop as a bug in the *tooling*, not a fact of life. They also watch the failure carefully in the red step — TDD's whole trust model rests on watching the test fail *for the reason you expected* (see [L01](./lessons/L01-red-green-refactor-the-loop.md)). A green that appears without a witnessed red is worthless.

**One power move.** Bind the run-focused-test action to reflex and keep the runner scoped to the file under the cursor, so you never once break flow to switch to a terminal. The engineer who can drive an entire feature without leaving the editor runs ten cycles for every one the person alt-tabbing to a terminal runs.

**Its blind spot.** The runner tells you *that* a test passed, never *whether the test was worth passing*. A green bar over a suite of vacuous assertions is the most dangerous artifact in software — it radiates false confidence. The runner cannot tell you your tests assert nothing; that's mutation testing's job.

### The assertion library — turning intent into a spec

**What it is.** The vocabulary you use to state what the code should do: equality, containment, thrown errors, and the like. Its output on failure is as important as the check itself.

**How a staff engineer actually uses it.** They choose the *shape* of the assertion deliberately, because the choice encodes a design decision (see [L05](./lessons/L05-tests-as-specification.md)). A state-based assertion — check the returned value — survives any refactor that preserves behavior. An interaction-based assertion — check that a collaborator was called — couples the test to the implementation's guts and breaks when you rearrange them. The staff move is to default to state-based and reach for interaction-based only when the interaction *is* the behavior (e.g. "it must not double-charge the card"). They also treat the failure message as a first-class deliverable: an assertion that fails with "expected true, got false" is a diagnostic dead end, so they assert on rich values whose mismatch prints the actual-vs-expected story.

**One power move.** Write the assertion *first and specifically*, then let the runner's failure message become your to-do list — the missing symbol, the wrong type, the unbuilt method are all handed to you for free (this is the test-first stance of [L02](./lessons/L02-writing-the-test-first.md)).

**Its blind spot.** An assertion can only check what you thought to claim. It is silent about the behavior you never imagined — the null you didn't expect, the empty-list case, the second concurrent caller. Assertions verify presence of correctness, never absence of surprise.

### The test-double family — isolating the unit

**What it is.** Substitutes you pass in place of real collaborators. The family has distinct members and the names matter (see [L07](./lessons/L07-test-doubles-mockist-classicist.md)): a *dummy* fills a parameter slot but is never used; a *stub* returns canned answers; a *fake* is a working but simplified implementation like an in-memory store; a *spy* records how it was called; a *mock* is pre-programmed with expectations and fails the test if they aren't met.

**How a staff engineer actually uses it.** They use the right double for the question, and they use as few as they can get away with. The tutorial reflex is to mock everything the unit touches; the staff reflex is the opposite — real collaborators wherever they're fast and deterministic (the classicist default), doubles only where a dependency is slow, nondeterministic, or not yet built. Doubles are how you drive outside-in: mock a collaborator into existence to discover the interface it should have before you build it (see [L09](./lessons/L09-tdd-as-design-discipline.md)). Crucially, a staff engineer knows that reaching for a mock is often the code *telling* them the design is over-coupled — the fix is frequently a seam and dependency injection (see [L06](./lessons/L06-designing-for-testability.md)), not more mock setup.

**One power move.** When a collaborator is genuinely a dependency (a database, a queue), write a single well-built *fake* — an in-memory implementation of its interface — once, and reuse it across the whole suite. It runs at memory speed, keeps tests readable, and catches contract mismatches that a pile of ad-hoc stubs never would.

**Its blind spot.** Mocks verify the conversation you *scripted*, not whether the real collaborator would actually hold up its end. A mockist suite can stay fully green while the integrated system is broken, because every mock agreed to a contract the real object never signed. Doubles are blind to integration reality by construction — that's what contract and integration tests are for.

### The coverage tool — a gap-finder, never a target

**What it is.** Instrumentation that reports which lines and branches ran during the suite.

**How a staff engineer actually uses it.** As a *flashlight, pointed backward*. After driving a feature, they glance at coverage to find the branch they forgot — the error path, the empty case, the early return no test exercised. That's its one legitimate use: surfacing untested code you *meant* to test. What a staff engineer never does is turn a coverage percentage into a goal, because the moment coverage is a target it stops measuring confidence and starts measuring itself — Goodhart's law in action (see [L09](./lessons/L09-tdd-as-design-discipline.md)). You can hit 100% coverage with assertions that check nothing.

**One power move.** Read *branch* coverage, not line coverage, and read it per-file on the code you just touched — not as a repo-wide number. The repo-wide percentage is management theater; the uncovered branch in the function you just wrote is a real, actionable gap.

**Its blind spot.** Coverage measures *execution*, not *verification*. A line can be covered by a test that never asserts anything about what that line produced. High coverage over weak assertions is the classic false-confidence trap, and coverage is structurally incapable of detecting it.

### Mutation testing — the audit of whether green means anything

**What it is.** A tool that deliberately introduces small faults ("mutants") into your code — flipping a comparison, deleting a line, changing a constant — and checks whether your suite turns red. A surviving mutant is a change to your code that *no test caught*.

**How a staff engineer actually uses it.** As a periodic honesty audit, not a daily gate — it's expensive to run. They point it at the code they most need to trust (the money path, the auth check) and read the surviving mutants as a precise list of assertions their suite is missing. Where coverage says "this line ran," mutation testing says "this line could be *wrong* and you'd never know" — which is the question you actually care about.

**One power move.** When someone claims a module is "well tested," run mutation testing on it before you believe them. Surviving mutants in critical code are the single most credible evidence that a green suite is lying.

**Its blind spot.** It only mutates code that exists; it says nothing about behavior you never implemented or specified. And it's slow enough that it can't live in the inner loop — it audits the suite, it doesn't drive it.

### Fixtures, builders, and deterministic sources — keeping setup honest

**What it is.** The supporting cast: object mothers and builder helpers that construct valid test state in one readable line, plus injected clocks and seeded random sources that make time and chance repeatable.

**How a staff engineer actually uses it.** They treat test setup as production code with the same standards. When an arrange block grows to dwarf its assertion, that's a signal — either the design is too coupled or the setup needs a builder. A good builder lets a test say "an overdrawn account" in one expression, so the test reads as the specification it's meant to be. For time and randomness, they never let a test read the wall clock or an unseeded generator — those are the seams from [L06](./lessons/L06-designing-for-testability.md), injected so the test controls them completely. A test that fails only at midnight or only on leap years is a tooling failure, not bad luck.

**One power move.** Build one shared, well-named test-data builder per core domain object early, and route every test through it. When the object's shape changes, you fix the builder once instead of editing eighty tests — the difference between a suite that's an asset and one that's an anchor.

**Its blind spot.** A builder encodes *your* idea of a valid object. If production data can be shaped in ways your builder never produces — the account with a null currency, the user with no email — your tests will be uniformly, confidently blind to it.

---

## Choosing under pressure — which tool first

**"I'm about to write a new behavior."** Runner in watch mode first, scoped to the new test file. Write the assertion, watch it fail for the right reason, then move. Do not reach for a mock yet — start with real collaborators and only introduce a double when a specific dependency forces your hand. Premature mocking is the most common way a clean feature turns into a brittle test.

**"This unit is painful to test — too much setup, or I can't control what it does."** Stop and treat the pain as a design message, not a testing problem. Reach for a seam and dependency injection before you reach for the mock framework. The right move is usually to inject the collaborator (or the clock) so the test can pass in a controllable substitute — after which the test that was impossible becomes trivial (see [L06](./lessons/L06-designing-for-testability.md)).

**"The suite is green but I don't trust it."** Coverage first to find outright gaps — the branch nobody exercised — then mutation testing on the critical paths to find the covered-but-unverified code. Coverage finds the holes you can see; mutation testing finds the ones you can't.

**"The test is flaky — passes sometimes, fails others."** Go straight to the nondeterminism sources: injected clock, seeded randomness, and shared state between tests. A flaky test is almost always a hidden dependency on time, order, or global state, and the fix is a seam, not a retry. Never paper over it with a re-run; a tolerated flake trains the whole team to ignore red.

---

## Setup that pays rent

The staff move is that the incident is not the time to add instrumentation — you build the seams and fixtures *before* you need them, so the right thing is the easy thing when you're under pressure.

- **A sub-second inner loop, guaranteed.** Configure the runner's watch mode and focused-test filter on day one, and defend the loop's speed as a first-class property. Every second added to the red-green cycle is a tax paid on every future test. If the loop creeps past a few seconds, that's a ticket, not a shrug.

- **Seams at the boundaries you already know are volatile.** The database, the clock, the HTTP caller, the queue, the random source — inject these from the start rather than reaching for `new` inside a constructor. You cannot retrofit testability cheaply once fifty units have hard-wired their dependencies; you can build it in for free as you go (see [L06](./lessons/L06-designing-for-testability.md)).

- **One fake per real dependency, built once.** Write the in-memory fake for your store or queue early and make it the sanctioned way to test against that dependency. This is the unglamorous infrastructure work that makes a team's TDD stick (see [L10](./lessons/L10-owning-the-teams-test-practice.md)) — it turns "mock the database" from a fifty-line ordeal into one line.

- **Written mocking conventions.** Decide as a team where you sit on the classicist/mockist spectrum and write it down, so five engineers don't invent five incompatible styles that make the suite unreadable (see [L07](./lessons/L07-test-doubles-mockist-classicist.md) and [L10](./lessons/L10-owning-the-teams-test-practice.md)). Convention-by-default beats taste-by-argument.

- **A CI gate on a clean machine.** Run the full suite on a fresh checkout continuously. This is what catches the hidden global state, the fixture that only exists on your laptop, and the test that passes only because another test ran first. If it's green in CI, it's green — and that's the only definition worth trusting.

- **A stated flake policy.** Decide in advance what happens when a test flakes — quarantine and fix within a window, never a silent retry loop. The policy has to exist before the first flake, because in the moment the tempting move is always to re-run and move on, and that's how a suite rots (see [L10](./lessons/L10-owning-the-teams-test-practice.md)).

---

## See also

- [./concepts.md](./concepts.md) — the concepts ladder these tools serve, rung by rung
- [./debug.md](./debug.md) — diagnosing when the *practice itself* is going wrong: flaky, brittle, and lying tests
- [../writing-good-tests/_index.md](../writing-good-tests/_index.md) — what makes an individual test worth keeping
- [../testing-strategy/_index.md](../testing-strategy/_index.md) — where TDD fits in the wider mix of unit, integration, and e2e
- [../debugging/_index.md](../debugging/_index.md) — the general debugging discipline this page's failure-hunting borrows from
