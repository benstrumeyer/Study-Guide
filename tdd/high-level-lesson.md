# Test-Driven Development: Building the Habit, Then Knowing When to Break It

Test-Driven Development (TDD) inverts the usual order of work: you write a test that describes the behavior you want *before* the code that provides it. On the surface it's a tight three-step rhythm — write a failing test (red), make it pass with the least code possible (green), then improve the structure while tests hold you safe (refactor). Underneath, it's a design technique. Being forced to call code that doesn't exist yet makes you confront its interface, its dependencies, and its seams at the cheapest possible moment.

By the end of this lesson you'll be able to: run the red-green-refactor loop fluently on real code; use tests to shape interfaces before you build them; drive implementations through triangulation instead of guessing; refactor fearlessly under a safety net; write test suites that read as living specifications; design code for testability by cutting seams; speak precisely about the family of test doubles and the classicist/mockist divide; judge when TDD helps versus when it fights you; use TDD as a deliberate design instrument (outside-in vs inside-out); and set a team-wide testing strategy grounded in honest evidence rather than dogma.

**How to use this lesson:** Read it top to bottom once — it's built to climb, each level assumes the last. Then use it as a sparring partner: ask it to quiz you on any level, pressure-test your reasoning on a real piece of code you're working on, or work through a kata (FizzBuzz, String Calculator, Roman Numerals) narrating your reasoning aloud as you go.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | State and run the red-green-refactor loop; explain why red must come first |
| 2 | Beginner | Write the test before the code exists, using it to shape the interface |
| 3 | Novice | Make tests pass with minimum code; triangulate fakes into real logic |
| 4 | Novice | Refactor safely under a green suite without changing behavior |
| 5 | Intermediate | Write tests that read as a specification; choose state vs interaction assertions |
| 6 | Intermediate | Diagnose test pain as a design signal; cut seams via dependency injection |
| 7 | Advanced | Name the full family of test doubles; navigate the mockist/classicist split |
| 8 | Advanced | Judge where TDD pays off and where it fights you |
| 9 | Expert | Use TDD as a design instrument (outside-in vs inside-out); manage the suite as an asset |
| 10 | Master | Set and defend a team's test-design strategy from honest evidence |

---

## Level 1 — The Red-Green-Refactor Loop

**Capability:** State the three steps in order and explain why the test must fail first — a test you've never seen fail is one you can't trust.

**Concepts in this level's cluster:** the red-green-refactor cycle; why red must come first; compile-time vs assertion-time failure; "confirming the red"; minimum implementation as a legitimate first pass; the refactor step as licensed-by-green; test-first vs test-after.

**Teaching**

Think of a metal detector fresh off the loading dock. Before you trust its silence on a passenger's bag, you sweep it over nothing (confirm silence) and then over a known piece of metal (confirm it screams). If you never watch it scream at a known target, its silence means nothing — you're just performing theater. TDD runs on the same logic: before you can trust a passing test, you must have watched it fail, and fail for the *right reason*.

There are two kinds of failure and distinguishing them is the first real skill. A **compile-time / collection-time failure** happens when the function you're calling doesn't exist yet — a `NameError`, an import failure, a test the runner never even collected. That's informative but it isn't the failure you're really after. An **assertion-time failure** happens once the code exists but returns the wrong answer — "Expected 5, got None." This is the red that matters, and its message is data: read it.

Why obsess over this? Because a test that's never been seen failing can be passing *vacuously* — a typo'd matcher (`assertEquals` vs `assertEqual`), a test the runner never discovered because of a naming convention mismatch, an assertion that's trivially true regardless of input, or an assertion reading stale state captured before a mutation. Watching red for the expected reason rules all of these out simultaneously. This is what practitioners mean by "confirming the red" — not just knowing it failed, but reading the message and checking it says what you expected.

Once you have a legitimate red, your only job in the **green** step is to flip the bar — nothing more. "Minimum" is literal: a hardcoded return value is a completely legitimate first implementation. This feels wrong the first time (you *know* the real formula), and that discomfort is intentional — it's the pressure that keeps you writing more tests before generalizing rather than racing ahead into untested territory. Blending "make it pass" with "make it correct" is doing two jobs at once and slows you down.

**Refactor** comes last because it needs a safety net. With tests green, you have a net: if a structural change breaks behavior, the tests catch it immediately — this is the *only* time it's safe to touch structure. "Refactor" has a precise meaning: a **behavior-preserving transformation**. You change how the code is organized, never what it does. You never refactor on red, because then you can't tell whether a new failure came from your structural change or a pre-existing bug. And you run the suite after *every single small move* — not three moves and then check, because if three moves turn something red you don't know which one did it.

Finally, hold the contrast between **test-first** and **test-after** explicitly. Test-after verifies code you've already committed to — it produces a regression suite, but the tests can never have been seen failing meaningfully (they're trivially green from birth), and the code already exists so the tests can't shape the interface. Test-first guarantees the test is seen failing (at minimum a "not found" error), forces you to design the interface as its first caller, and gives you the trust guarantee that makes the eventual green meaningful. Both produce tests; only one produces design feedback and verified trust.

**Prove it:** Run one full red-green-refactor cycle on a trivial function (`add(a, b)`): write the failing assertion, watch it fail for the right reason, make it pass, then explain aloud why failing first mattered.

---

## Level 2 — Writing the Test First

**Capability:** Start new behavior by writing its test first, sitting comfortably with an assertion that references code that doesn't exist yet.

**Concepts in this level's cluster:** the test as first consumer/first caller; design pressure surfaced by awkward setup; keeping tests small and concrete (one behavior, one assertion of record); blank-file paralysis vs. implement-in-head-then-rubber-stamp; behavioral claim vs mechanistic claim; signature, interface/contract.

**Teaching**

Picture an architect standing on an empty lot, miming daily life before pouring concrete — walking in with groceries, noticing where a door should be — rather than pouring the foundation first and cutting doorways wherever the concrete happens to leave a gap. Writing a test before the implementation is the same move: you stand in the caller's position and write the line of code you *wish* you could run, before any concrete has cured.

When you type `const result = formatCurrency(1999, 'USD'); expect(result).toBe('$19.99')`, you've silently made several design decisions: the function's name, its argument order (amount before currency), its return type (a string, not an object), and the formatting convention — all without anyone stopping you to debate them. None of that was written down anywhere; it emerged from writing the call you wished existed. This is what "tests drive design" actually means. The compiler or runner then enumerates exactly what's missing — that error is not a failure, it's the system telling you what to build next.

The moment writing the test *feels hard* is the moment to pay attention — that difficulty is **design pressure**, arriving before any caller depends on the interface. Too many constructor arguments to set up (`new PaymentProcessor(db, logger, mailer, configService, retryPolicy, featureFlags)`) tells you the constructor is demanding too much. A hard-to-construct nested input tells you the function might be asking for a whole object when it only needs one field. Uncertainty about what to assert tells you the return shape isn't decided. An instinct to assert on `emailSender.smtpClient.lastPayload.to` rather than "an email was sent" tells you you've skipped ahead to mechanism before settling the contract.

Keep tests small and honest: **one test, one behavior**, with concrete values (`formatCurrency(1999, 'USD')`, not variables), so a red failure names exactly what broke. If a test has three unrelated assertions, split it — three small tests each with a self-describing name beat one test whose name would have to say "does X and Y and also Z."

There are two failure shapes worth naming. **Blank-file paralysis**: you stare at the empty test file because you don't yet know the whole design. The fix is to start with the name — a sentence like "it formats a dollar amount with two decimal places" — which breaks the freeze; the test doesn't need to be perfect, it needs to exist. **Implement-in-head, then rubber-stamp**: you build the solution mentally (or literally) first, then write a test that merely confirms it. This produces a test that can only pass — it's test-after wearing a test-first costume, and the tell is that writing it felt like transcription, with no discomfort at all.

The key underlying distinction: a **behavioral claim** ("given 1999 and 'USD', it returns '$19.99'") survives refactoring; a **mechanistic claim** ("it calls `Intl.NumberFormat` with these options") does not. Test-first, done well, produces behavioral claims because you're speaking as a caller who doesn't know or care how the internals work yet.

**Prove it:** Pick a behavior you haven't implemented and write its test first — referencing the not-yet-existing function — then describe how the act of writing the call shaped the signature you chose.

---

## Level 3 — The Smallest Change to Pass

**Capability:** Make a red test green with the least code possible, resisting the urge to write the "real" solution before a test demands it.

**Concepts in this level's cluster:** minimum implementation as evidence-bound; fake it till you make it; triangulation; discriminating examples; obvious implementation (chosen by confidence, not ego); the speculative-code smell; YAGNI.

**Teaching**

Picture solving a crossword in pencil: you write the most minimal answer that satisfies the *one* clue you're currently on, marking crossing cells as "constrained but not decided." Each new clue eliminates candidate answers until only one letter survives every crossing constraint — and only then do you ink it in. That's triangulation. The first test tells you almost nothing about the general shape of a function; a hardcoded constant satisfies it completely. A second test that the constant *can't* satisfy — a **discriminating example** — forces the fake to generalize. A third might be needed if two are still ambiguous (e.g., a boundary case both examples happened to avoid).

The core insight of the green step: **any change that turns the bar green is a legitimate response**, as long as it doesn't break other tests — a hardcoded return, an if-statement handling only the tested case, or a full general algorithm are all valid, but the general algorithm is not "more correct," it's riskier, because it encodes assumptions the test never demanded. The moment you write logic for cases no test has asked about, you've left the world of evidence for the world of assumption.

**"Fake it till you make it"** has a precise technical meaning here: return a hardcoded constant that satisfies the current test, even knowing it won't survive the next one. Worked example: `double(2) == 4` → `return 4` (fake it — only one data point, many hypotheses fit it). Add `double(3) == 6` → now `return 4` fails; is the general form forced? With two points, `n * 2` is the only hypothesis surviving both, so the generalization is forced, not guessed — this is triangulation's payoff. Sometimes two points are still ambiguous (e.g., three-way grade categories: below 50 → "fail", above 75 → "distinction" — but what about the middle?), and a third discriminating example is needed to force out the remaining branch. At no point do you write a branch no test has demanded.

**Obvious implementation** is the alternative move: when the general form is genuinely unambiguous and low-risk (e.g., `add(a, b)` → `return a + b`), faking it first would be ceremony. The skill is choosing between fake-it and obvious-implementation by **confidence, not ego** — ask "is the general form the only thing that could possibly be right here?" If yes, write it directly; if there's any ambiguity, fake it and let more examples force the answer. High-confidence domains (arithmetic, concatenation) permit obvious implementation; low-confidence domains (unfamiliar business rules, new algorithms) call for more triangulation.

The **speculative-code smell** is the precise moment you cross from test-driven code into unverified code: the instant you write something no currently-failing test demanded — an extra `elif` for a case you're sure is coming, a loop extracted because you're sure you'll need to iterate, a parameter no test passes yet. That code is now invisible to the suite; if it's wrong, nothing tells you. This is where **YAGNI** ("You Aren't Gonna Need It") lives — not a ban on thinking ahead (thinking ahead is how you know which test to write next), but a rule about *writing* ahead: every line of production code should trace back to a red test that demanded it.

**Prove it:** Take a red test, make it pass with a deliberate fake (a constant), then add tests that triangulate the fake into general logic — labeling each step as fake-it or obvious-implementation with the confidence reasoning written inline.

---

## Level 4 — Refactoring Under Green

**Capability:** Treat refactoring as a first-class, mandatory part of the loop — changing the shape of code without changing its behavior, verified continuously.

**Concepts in this level's cluster:** refactoring as behavior-preserving change; the green bar as license; small-move discipline; the "two hats" (Kent Beck); common safe refactors (extract function, extract variable, rename for intent, rule of three, collapse a special case, replace a magic value); the two mirror-image failure modes.

**Teaching**

Imagine a renovation crew with sensors taped to every load-bearing wall, wired to an alarm. As long as the alarm is silent, the crew can tear out cabinets and retile freely — cosmetic changes are unrestricted. The instant a sensor fires, everyone freezes, identifies which wall was touched, and undoes that move. The alarm doesn't prevent change, it *licenses* change. Your green test suite is that alarm system: while every light is green you're free to reshape the interior — extract a function, rename a variable, remove duplication — because the suite is continuously re-verifying the behavioral contract.

**Refactoring** has a precise meaning: changing internal structure without changing observable behavior (same inputs → same outputs, same errors, same visible side effects). The green bar **licenses** this — without it, every structural edit is a blind gamble.

The central discipline is **small moves**: one atomic operation (extract this expression, rename this parameter, remove this duplicated line), then re-run immediately. If green, lock it in and pick the next smell. If red, revert that one move — don't fix forward — because you know exactly which move caused it. Bundling five moves before running means that when it goes red, you're debugging a refactoring session instead of undoing one step.

Kent Beck's **two hats** metaphor names the discipline precisely: the *behavior hat* (writing tests, minimum code to pass them — where ugly hardcoded code is fine) and the *structure hat* (improving how already-correct code is organized — where no new behavior is allowed). Never wear both at once. Mixing them ("I'm already in here, I'll just add this small behavior") destroys the diagnostic clarity that makes a red bar tell you something specific.

A handful of moves handle most structural debt: **extract function** (name an unnamed block), **extract variable** (name a complex inline expression), **rename for intent** (kill `process`, `data`, `x` in favor of domain language), **remove duplication via the rule of three** (tolerate once, question twice, act on the third occurrence), **collapse a special case** (once more tests show the special case is just a consequence of the general rule, remove it), and **replace a magic value** (name the literal).

There are exactly two mirror-image failure modes. **Never refactor**: minimal code becomes permanent code, small messes compound, and eventually the cost of any change is dominated by navigating scar tissue rather than by the new logic itself — this looks like speed but is borrowed speed with compounding interest. **Refactor while red**: fixing a structural smell mid-green-step, or sneaking a behavior change into a "refactor" (an early return the tests don't cover, a `<=` changed to `<` "because it looks equivalent") — either way you lose the ability to tell whether a red bar came from structure or behavior. The fix for both is the same: respect the hat you're wearing.

**Prove it:** Drive a small feature to green, then refactor it (extract a function, remove a duplication), re-running tests after each move, and show behavior never changed because the tests never went red.

---

## Level 5 — Tests as Specification

**Capability:** Write tests that read top-to-bottom as a readable specification of what the system does, choosing deliberately between state-based and interaction-based assertions.

**Concepts in this level's cluster:** the test as executable behavioral claim; naming as documentation (and the naming failure modes: vague, mechanism, enumerated); living documentation; state-based vs interaction-based assertions; asserting what, not how; intent vs mechanism.

**Teaching**

Imagine a book's table of contents that reads: "A transfer fails when the source account has insufficient funds," "A transfer succeeds when funds are sufficient and posts to both ledgers." You haven't opened a chapter, but you already know the domain's rules. That's what a well-named test file gives a reader — including you, eight months from now. Each test is an **executable behavioral claim**: a scenario plus an expectation, currently proven true by the fact that it's green. Unlike a comment or a wiki page, this documentation cannot silently drift — if the behavior changes, the test turns red and screams.

**Naming is the lever.** Good names encode the scenario and the outcome so a CI failure line is self-describing: `FAIL: transfers_fail_when_source_account_is_overdrawn` tells you exactly what broke; `FAIL: test_transfer_2` tells you nothing. Avoid three shapes of bad names: **vague coverage names** (`test_transfer`, `works`) that describe no promise; **mechanism names** (`test_transfer_calls_debit_before_credit`) that will break on a behavior-preserving refactor because they've named *how*, not *what*; and **enumerated names** (`test_transfer_1`, `test_transfer_2`) that signal the author never built a mental model of the behaviors before writing tests. Whatever naming scheme you pick (underscored sentences, Given/When/Then, nested describe blocks), apply it consistently so a reader's eye doesn't have to re-decode conventions line by line.

This is what "**living documentation**" means precisely: documentation mechanically coupled to the behavior it describes. A comment claiming "rejects overdrawn accounts" can survive five refactors that silently break the check. A test named for that claim cannot — the moment the check disappears, the test goes red.

The deeper skill is the **state vs. interaction** distinction. A **state-based assertion** checks the *result* — a return value, an object's new field, a stored record — without caring how it was produced; it survives any refactor that preserves the observable outcome. An **interaction-based assertion** checks that a collaborator was called in a specific way — a method invoked, with which arguments, how many times; it's coupled to the *mechanism*. Neither is wrong, but the **default should be state-based**, because the contract of most code is about outcomes, not wiring — if you refactor a bank transfer's internals from a debit/credit pair to a single journal entry while keeping the resulting balances correct, an interaction assertion checking `Ledger.debit()` was called breaks even though nothing observable changed; a state assertion checking the resulting balances doesn't. Interaction assertions earn their place only when the interaction itself *is* the observable behavior from outside — e.g., you can't cheaply observe a sent email as state, so asserting `Mailer.send()` was called with the right arguments is honest, because the side effect is the promise. (Level 7 goes much deeper on this split.)

The practical habit this produces is **asserting what, not how**. If you catch yourself checking internal call counts, private-method execution order, or intermediate values never visible outside the unit, you're documenting mechanism. Ask: what would a caller who was promised this behavior actually want to know? Rewrite toward that.

**Prove it:** Write a small feature as a sequence of behavior-named tests so the file reads as a spec, and for each test state whether it asserts on state or on interaction and why that was the right choice.

---

## Level 6 — Designing for Testability

**Capability:** Recognize hard-to-test code as badly-coupled code, and cut seams — most often via dependency injection — to make it testable.

**Concepts in this level's cluster:** test pain as a design signal; seams (Michael Feathers); dependency injection (constructor, parameter, factory-function forms); the usual obstacles (`new` inside a unit, wall-clock reads, random generators, globals/singletons, direct I/O, static methods) and their standard fixes; designing the boundary first.

**Teaching**

Picture two dishwashers in a repair shop. One is sealed shut — no access panels — so testing it means running a full water-and-dishes cycle and inferring what's wrong when it fails. The other has quarter-turn access panels: the technician pulls the pump, drives it at a known voltage on a bench, and measures the output in thirty seconds, no dishes needed. A **seam** — Michael Feathers's term, from *Working Effectively with Legacy Code* — is exactly that access panel: "a place where you can alter behavior without editing the code at that place." When a unit has no seams you can only test it end-to-end, dragging the real database, real clock, and real network along for every test — slow, fragile, nondeterministic. That is not a testing problem; it's a **coupling** problem, and the test pain is the messenger, not the culprit.

The natural instinct when a test is painful to write ("I need fifty lines of setup," "calling this fires a real network request") is to blame the test or downgrade to an integration test. The professional response instead: the code has embedded, invisible assumptions about its environment — it reaches out and grabs what it needs rather than receiving it. A testable unit inverts that control: "tell me what database to use, tell me what time it is, give me a random source" — the caller, including the test, now controls the environment the unit sees.

**Dependency injection (DI)** is the single idea underneath all of this: pass a unit its collaborators rather than having it construct or fetch them internally. Three common forms exist on a spectrum. **Constructor injection** — the collaborator arrives via the constructor and is stored for the object's lifetime; best for long-lived collaborators (a database client, a logger) and makes the object impossible to instantiate without its dependencies made explicit. **Parameter injection** — the collaborator is passed to the specific method that needs it, appropriate for things that vary call-by-call (a timestamp, a per-call random source); lighter weight, no constructor change needed. **Factory-function injection** — you pass a function that creates the instance rather than the instance itself, useful when the unit needs several short-lived instances over its life but you still want to control what gets created. None of these require a framework; a framework just automates the wiring.

The **usual obstacles** are a short, memorizable list, each with a standard cure:
- `new` on a concrete dependency inside a constructor or method → move construction outside, inject the instance (or a factory).
- Reading the wall clock directly (`Date.now()`, `time.time()`) → inject a **clock** — a `now()` collaborator or function — so tests can freeze time or simulate boundaries like midnight or a 30-day window.
- Calling a random generator directly → inject a **seeded/scripted random source**, so tests can reproduce a specific sequence.
- Reaching for a global or singleton → pass the state in explicitly instead of reaching for it by name; if it's truly unavoidable (a logging framework), wrap it in a thin injectable collaborator.
- Direct network or filesystem access → introduce an interface/abstract client boundary and inject something that returns canned data in tests (this leads directly into Level 7's test doubles).
- Static methods on a concrete class → wrap the static call in a thin injectable instance, since static calls can't be intercepted.

The deepest habit to build: **design the boundary first**, not after discovering the pain. When writing test-first, this happens almost automatically — you sit down to test time-dependent logic and immediately ask "how will I control time in this test?" which forces a `now` parameter into existence before the function's body is written. Implementation-first code never gets this for free; the seam has to be cut in later, which is always more work and more risk than being born with one.

**Prove it:** Take a unit that's hard to test because it constructs its own dependency or reads the clock directly, introduce a seam (inject the dependency / inject a clock), and show the test that was impossible before and is now trivial.

---

## Level 7 — Test Doubles and the Mockist/Classicist Split

**Capability:** Name and correctly use the full family of test doubles, and navigate the classicist (Detroit/Chicago) vs mockist (London) schools with a defensible, situation-specific choice.

**Concepts in this level's cluster:** dummy, stub, fake, spy, mock (Gerard Meszaros's taxonomy); state verification vs interaction verification; classicist school; mockist school; the symmetric tradeoff (refactor tolerance, failure localization, integration coverage, design discovery, coupling); outside-in development; mocking what you don't own; contract tests.

**Teaching**

A film-set metaphor pins down the five roles precisely, because "mock" gets overloaded to mean all of them. A **dummy** is a cardboard cutout filling the crowd scene — passed to satisfy a parameter slot, never actually used. A **stub** is the voice in the actor's earpiece reading a fixed script regardless of the actor's reaction — canned answers to specific calls, no opinion about whether or how many times it was called. A **fake** is the golf cart standing in for the helicopter during rehearsal — a real, working, simplified implementation (an in-memory database) that behaves correctly enough to let real logic run against it, minus the expensive parts. A **spy** is the continuity supervisor logging what happened, reporting only when asked afterward — you inspect its records in the assert phase. A **mock** is the director who pre-declares exact marks ("at second eight you turn left") and fails the take the instant a cue is missed — pre-programmed expectations that fail the test immediately if unmet.

This maps onto two fundamentally different ways a test can decide pass/fail. **State verification**: run the code, then inspect the resulting state — did the balance change correctly, is the parsed result the right shape — indifferent to which internal steps produced it; survives refactors that preserve the outcome. **Interaction verification**: check that specific calls happened with specific arguments — did the email service receive `send()` correctly; this is right when the interaction *is* the contract (an email leaving the system, a charge hitting a processor) and wrong when the interaction is incidental (an internal computation step that could be inlined without changing anything external).

The **classicist (Detroit/Chicago) school** grounds TDD in preferring real collaborators wherever practical — a "unit" is a *behavior*, not necessarily a single class — and you assert on resulting state. Reach for a double only when the real thing is genuinely unsuitable (network, cost, nondeterminism, real-world side effects). Strengths: **refactor-tolerant** (internals can change freely if state is preserved), **catches integration bugs** between real objects, **verifies the real system**. Costs: heavier setup, **coarser failure localization** (a failure could be in the unit or any real collaborator), potentially slower if real construction is expensive.

The **mockist (London) school** isolates the unit completely, replacing every collaborator with a mock, and asserts on interactions. This enables **outside-in design**: you can write a test for a class before its collaborators exist, because the mocks *define* the interfaces those collaborators must expose — start at the entry point, mock the next layer down, get that layer green, then build it (mocking *its* collaborators in turn). Strengths: **sharp failure localization** (the cause is definitionally in the unit under test), fast (nothing real initializes), genuine design-forcing discipline. Costs: **over-specification is the endemic failure mode** — the test encodes not just the outcome but the exact call pattern, so behavior-preserving refactors break it; and mockist tests **can stay green while the integrated system is broken**, because a contract mismatch between two independently-mocked real classes is invisible to either test alone.

The tradeoff is genuinely **symmetric** across five axes: refactor tolerance (classicist wins), failure localization (mockist wins), integration coverage (classicist wins), design discovery (mockist's outside-in loop is a real creative constraint that classicist lacks), and coupling (mocks risk becoming a detailed log of current wiring). The practical heuristic many experienced practitioners land on: **classicist by default, mockist isolation when a collaborator is genuinely difficult** (external boundary, expensive setup, nondeterministic), and interaction verification only when the interaction *is* the contract — never as a shortcut to avoid real setup.

A specific hazard deserves its own name: **mocking what you don't own**. Stubbing a third-party library's API directly encodes your current *belief* about its behavior; when the library changes across versions (a different error model, a different timeout), your stub stays pinned to the old belief and the suite lies. The fix: wrap the third-party dependency in an adapter you own, stub *your adapter* in unit tests, and write a **contract test** — a slower test that runs against the real library — to verify the adapter's assumptions actually hold. Only mock types you own.

**Prove it:** Test the same small collaboration twice — once classicist (real collaborator, assert on state) and once mockist (mock the collaborator, assert on interactions) — and write down what each version catches and what each misses.

---

## Level 8 — When TDD Helps and When It Hurts

**Capability:** Hold a reasoned, experience-backed map of where test-first pays off cleanly and where it fights you, and act on it deliberately rather than by habit or guilt.

**Concepts in this level's cluster:** the two variables governing TDD's payoff (behavior clarity, regression cost); where it pays cleanly (business logic, parsing, state machines, bug fixes); where strict test-first fights you (exploration/spikes, UI polish, throwaway prototypes, integration-heavy seam risk); spike-then-rederive; risk-matching; test-first/test-during/test-after as a spectrum.

**Teaching**

A pastry chef weighs flour to the gram but eyeballs the salt — not sloppiness, but calibrated attention: the flour-to-butter ratio is load-bearing, a gram of salt isn't. TDD is the precision scale. It's worth reaching for when the ingredient is load-bearing; using it on everything — weighing the vanilla extract — produces a different kind of failure: brittleness from excess ceremony.

TDD's payoff scales with two variables. First, **how well-defined is the expected behavior before you start?** If you already know the input-output pairs — because the domain is understood or you're fixing a known defect — the test writes itself naturally and the loop flows. If the design itself is unknown, writing tests first forces premature commitment to a structure you don't yet understand, producing tests that constrain rather than specify. Second, **how expensive is a regression?** A billing calculation bug that hits every invoice is expensive; a two-pixel layout shift in a throwaway prototype is not.

**Where it pays cleanly:** business logic and domain calculations (discount tiers, tax rules, access-control policies) — crisp inputs/outputs, high consequence if wrong, and stable over time, so the test file becomes real executable spec. Parsing and transformation — well-defined contracts, easy to enumerate representative cases. State machines — any (current state, event) → (next state, effects) system is a test suite waiting to be written. And especially **bug fixes**: writing the failing test that reproduces the bug *first* proves you actually understand it (you cannot write a reproducing test against a bug you've only vaguely described), gives you a concrete green target, and turns into a permanent regression test by construction.

**Where strict test-first fights you:** **Genuine exploration** — when you honestly don't know whether you need one class or three, an iterative or recursive shape — writing tests first builds a cage around a misunderstanding you'll have to discard along with the code once you actually understand the design. The right tool is a **spike**: throwaway code written purely to learn, with no expectation of survival. **UI layout and visual polish** — pixel positions and spacing have no stable specification a unit assertion can pin; visual correctness belongs to human review or dedicated visual-diffing, not unit tests (snapshot-test churn masquerading as TDD is a specific trap: developers update snapshots reflexively without reviewing them, while real behavioral bugs go uncaught). **Throwaway prototypes** — if the code's explicit purpose is "learn if users want this, then delete it," a regression net serves no future, since there's no future state to regress from. **Integration-heavy code where risk lives at seams** — a function orchestrating three external APIs can be unit-tested for its sequencing logic, but the *expensive* risk (the auth API returning a subtly different shape, silent write failures, pagination quirks that only show up at scale) is structurally invisible to a unit test, no matter how thorough. Feeling safe with 100% unit coverage here is a dangerous false comfort; the fix is integration tests or contract tests actually exercising the boundary.

The principled path when you must spike is **spike-then-rederive**: explore with throwaway code, delete it (or at least don't promote it untested), then rebuild the kept design test-first using what you learned. This isn't always worth the cost — an afternoon spike yielding twenty lines is cheap to rederive; two weeks of stateful infrastructure work is a real investment decision, made consciously, not defaulted into because "it already works." "Already works" describes a point in time, not a guarantee about the next three changes.

The unifying discipline is **risk-matching**: for every part of a feature, ask (a) are inputs/outputs crisp enough to specify in advance, and (b) where does the expensive risk actually live — in the logic, at a seam, or in the design itself? Assign each part to strict-TDD, spike-then-rederive, or integration-coverage accordingly, and write down the one-sentence justification. The comfortable failure modes to avoid are symmetric: dogmatic test-first everywhere (feels virtuous, wastes effort on wiring and exploration) and blanket abandonment ("this feature is too complex/urgent for tests," when complexity is actually the strongest argument *for* TDD, not against it). Finally, hold **test-first / test-during / test-after** as a spectrum, not a moral ladder: test-first gives maximum design feedback, test-during suits partial exploration, test-after is a pragmatic (not shameful) choice for code that genuinely couldn't have been specified in advance — as long as it's a conscious choice and not a broken promise to "add tests later."

**Prove it:** Take one feature and split it into the parts you'd TDD strictly (clear input/output logic), the parts you'd spike-then-rederive, and the parts you'd cover with integration tests instead — justifying each call by where the risk actually lives.

---

## Level 9 — TDD as a Design Discipline

**Capability:** Use the test deliberately as a design instrument — choosing outside-in or inside-out decomposition — and manage the resulting suite as an asset with real maintenance cost.

**Concepts in this level's cluster:** outside-in (London-style) development; inside-out (classicist) development; running both decompositions on one problem; the suite as a managed asset; over-specified tests; brittle mock-heavy tests; coverage-as-goal (Goodhart's law); step size; stable boundary diagnosis; pruning and test-churn ratios.

**Teaching**

Two ways to build a house: draw the floor plan first, frame each room as a stub with the door openings placed where the occupant's life demands them, and furnish later (the floor-plan method) — or hand-form each brick, test its strength, build each room independently, then assemble the solid pieces into a whole (the brickmaking method). Both methods produce the same house; they're not competing philosophies but **different orders of discovery**, and each surfaces different information.

**Outside-in (London-style)** is the floor-plan method. Start with an acceptance test at the public entry point, asserting the outcome a user cares about. It fails because nothing exists. Ask what collaborators you'd need to make it pass, name them, mock them — each mock defines the next interface to build, one layer down. What this reveals early: the API shape at each layer, the collaboration topology, and any place a complicated mock setup signals an awkward interface — feedback arriving before any real implementation exists. The risk: aggressive mocking can describe a collaboration structure that diverges from how the real objects actually behave, so mocks pass while the integrated system is broken. The antidote is contract tests (verifying real implementations honor the mocked interfaces) and integration tests — outside-in doesn't exempt you from these, it makes them more necessary.

**Inside-out (classicist)** is the brickmaking method. Find the smallest useful domain concept, build and test it fully with real objects, find the next one, and compose upward. What this reveals: the actual domain vocabulary the feature needs (`Money`, `Discount`, `TaxRule`), natural seams in the domain model, and higher confidence in each piece because it's tested with real collaborators, not invented mocks. The risk: you might build primitives the top doesn't end up needing, discovering only at composition time that the actual entry point wants a different collaboration shape — the antidote is keeping a loose sketch of the acceptance shape in mind while building bottom-up.

The expert move is **running both decompositions on the same problem** — sketching the mock chain for outside-in and the composition path for inside-out — and comparing what each surfaces. Outside-in usually produces more interfaces and a clearer collaboration topology; inside-out usually produces more reusable primitives and a richer domain vocabulary. Neither is "right"; real expert work often does a lightweight outside-in sketch to understand collaboration shape, then builds inside-out guided by that shape, then confirms the whole thing wires together with a thin acceptance test at the top.

The second half of Level 9 is treating **the suite as a managed asset**, not a pile that only grows. Every test is a maintenance commitment. Three named pathologies define a suite that's outgrown its usefulness: **over-specified tests** pin mechanism rather than behavior (asserting exact call sequences or intermediate data shapes), so refactors that don't change behavior break them anyway, teaching developers to dread refactoring until they stop doing it and the design decays. **Brittle mock-heavy tests** are the mock-specific version — a test expecting `calculateDiscount` called exactly once with exact arguments breaks the moment two private calls are internally rearranged, even though the observable discount is unchanged. **Coverage-as-goal** is Goodhart's law in action: once "hit 90%" becomes the target, developers write tests that execute lines without asserting anything meaningful, chasing the metric while genuinely complex, hard-to-reach paths stay under-tested.

When a TDD attempt produces a tangle, the cause is almost always **wrong step size** or **testing at the wrong boundary**. Steps too large mean you're holding too much in your head and can't triangulate from concrete evidence; steps too small produce ceremony that swamps the actual design thinking. A test's **boundary** should match where the code actually changes — if it tests a private method two layers inside a module, every correct internal reorganization breaks it, even though the *behavior* never changed; the fix is to pull the boundary out to the module's actual public contract.

Finally: watch the **ratio of test-churn to behavior-change**. If a ten-line behavior change causes fifty lines of test rewrites, the suite is over-specified. Deleting redundant or brittle tests is healthy, not reckless — a test that breaks on every correct refactor provides friction, not confidence, and three tests duplicating each other provide three ways for the same false alarm to fire, not extra protection. The suite should get smaller and more trustworthy over time, not just bigger.

**Prove it:** Take one feature and sketch both an outside-in (mock-driven, top-down) and an inside-out (compose-up) decomposition, then name one over-specified or brittle test in an existing suite and rewrite it to assert behavior at a stabler boundary.

---

## Level 10 — Owning a Team's Test-Design Practice

**Capability:** Set and defend a team's testing strategy — which layers get test-first discipline, where stable boundaries are drawn, what the conventions are — grounded in the honest state of the evidence rather than dogma.

**Concepts in this level's cluster:** layer-by-layer strategy decisions; stable boundaries at the org level; mocking conventions; flake policy; confidence and changeability as the north star; the honest evidence about TDD (design feedback, smaller steps, earlier defect discovery — not universal speedups); making the right thing the easy thing (seams, fixtures, test utilities); diagnosing suite pathologies by symptom.

**Teaching**

A city building inspector doesn't personally build the safest house — they write the building code: which structures need rebar inspections at every pour (high-rises) and which need only a final walkthrough (garden sheds), rules that outlast any one crew, so when the original builders leave, the next crew opens the binder and the city doesn't collapse. That's the master's role for a team's TDD practice: no longer primarily writing tests, but writing the rules that govern how everyone else tests.

A team **without** an explicit strategy doesn't have no strategy — it has an accidental one: five engineers invent five mocking styles, integration tests proliferate at the unit layer because nobody drew a boundary, the suite balloons to twenty minutes because nobody decided what belongs in the pre-commit hook, flaky tests accumulate until green stops meaning anything, and coverage climbs to 80% while catching nothing real because everything tests implementation detail. The master's job is making the accidental strategy explicit and replacing the harmful parts deliberately.

**Which layers get strict test-first**: the domain layer — pure business logic, algorithms — benefits most, because mistakes there are costly and invisible, design feedback is strongest, and behavior is stable across refactors even when implementation changes. Infrastructure layers (database adapters, third-party API wrappers) benefit more from **integration tests at the seam** — unit-testing a repository by mocking the driver mostly tests that you wired the mock correctly, not that the query works. Thin controllers/handlers are usually glue best covered by integration tests from the entry point inward, since testing them in isolation with heavy mocking mostly asserts that glue calls the thing it calls.

**Stable boundaries**, at organizational scale, means drawing test interfaces at the layer boundaries you'd draw for good architecture anyway (a domain service's public API, a repository interface, an HTTP contract) rather than at the class or private-method level. The diagnostic question: "if I refactor this layer's internals completely, does a test at this boundary still pass unmodified?" If not, move the boundary outward.

**Mocking conventions** must be written down, not re-litigated every code review: do you mock collaborators you own (generally no — prefer in-memory fakes) versus collaborators you don't own (stub at the boundary, never mock third-party internals directly)? What's the canonical time/randomness injection pattern? When are spies acceptable versus state assertions preferred?

The **flake policy** treats a flaky test as a real bug, not an annoyance: quarantine immediately on first observed flake (move it out of the blocking suite), diagnose and fix the underlying nondeterminism within a defined window, require a run of consecutive clean passes before it rejoins the main suite — and never "fix" it with retries, which hide the nondeterminism rather than curing it. Most flakes trace to the same root causes Level 6 named: real time, real network calls, shared mutable state, or test-order dependencies.

The **north star**, stated so it can be defended to both a skeptic and a zealot, is **confidence and changeability** — not a coverage number, not ritual purity. Confidence: green means you can deploy. Changeability: you can refactor without dreading a mass test rewrite. Everything else — the London/Detroit debate, test-first ritual — serves those two properties or it doesn't belong.

Holding **the honest evidence** matters as much as the technical decisions. TDD's history runs through the Extreme Programming community of the late 1990s/early 2000s — Kent Beck's formalization, not a controlled academic trial. The empirical research is genuinely mixed and confounded: studies disagree on what even counts as "TDD," often use students rather than professionals, and measure different outcomes as if comparable. What the evidence does **not** support with confidence: universal bug-rate reduction, universal speedups, or reliably cleaner code independent of who's doing it — these are folklore claims that collapse under scrutiny and damage credibility with skeptics. What **is** defensible: **design feedback** (being your API's first caller surfaces bad interfaces when they're cheapest to fix), **smaller change steps** (a failing test is a small, defined goal that reduces debugging cognitive load), and **earlier defect discovery** (specifying behavior in executable form before implementing catches spec/implementation misunderstandings at write-time rather than QA-time). A master advocates from exactly this position — not more, not less.

Finally, the master's practical responsibility is **making the right thing the easy thing**: building the seams, in-memory fakes, fixture/factory builders, and time-injection utilities that make writing a test-first unit test take two minutes instead of fifteen — because the fifteen-minute path teaches engineers to skip testing, and no amount of policy fixes that on its own. Conventions only survive team turnover if they're written down somewhere visible (a CONTRIBUTING guide, a `docs/testing-strategy.md`) and pointed to in code review rather than re-explained from first principles to every new hire.

A master can also **diagnose suite pathologies by symptom**: brittle tests trace to implementation coupling (fix: move assertions to state, pull to stable boundaries — Levels 5 & 7); a slow suite traces to too much real I/O too low in the pyramid (fix: find the logic/IO boundary and inject it — Level 6); flaky tests trace to uncontrolled nondeterminism (fix: inject time/randomness rather than retry); a suite that never catches real bugs traces to either wrong-thing assertions or over-mocking that never actually exercises the logic (diagnostic: introduce a deliberate bug — if no test goes red, the coverage was illusory); and "fixture fear" (engineers avoiding tests because setup is painful) traces to either overloaded shared setup or no shared fixtures at all (fix: targeted, composable builders).

**Prove it:** Write a one-page test-design strategy for a real codebase — which layers are test-first, where the stable boundaries are, the mocking conventions, the flake policy, and a candid statement of what TDD does and does not buy this team.

---

## Glossary

- **Acceptance test**: A test written from an end-to-end user story or business requirement, exercising the full (or near-full) stack rather than a single unit.
- **Arrange-Act-Assert (AAA)**: A three-section test structure — set up, act, check the outcome — kept visually distinct for scannability.
- **Assertion**: The statement in a test declaring the correct outcome; if it fails, the test is red.
- **Behavioral claim**: The human-readable intent a test name and assertions encode — what the system does, not how.
- **Behavior-preserving change**: A modification that alters structure but leaves all observable outputs identical; the definition of refactoring.
- **Bottom-up / top-down decomposition**: Building small units first and composing upward, vs. starting from the high-level interface and working inward.
- **Boundary**: The edge between two systems or layers where an interface is explicit and dependencies flow one way.
- **Brittle test**: A test that fails for reasons unrelated to real defects, typically over-specified to implementation detail.
- **Builder / Factory / Mother object**: Test-utility patterns for constructing complex test objects with sensible defaults, reducing setup duplication.
- **Classicist (Detroit/Chicago) school**: Prefers real collaborators, treats a unit as a behavior, asserts on state.
- **Clock injection**: Passing in a clock abstraction instead of calling system time directly, for deterministic tests.
- **Collaborator**: An object or module a unit under test depends on to do part of its work.
- **Confidence and changeability**: The twin purposes of a healthy suite — it tells you when something's broken, and doesn't fight you when you need to restructure.
- **Constructor / parameter injection**: Passing a collaborator via the constructor (long-lived) or directly to the method that needs it (per-call).
- **Contract / contract test**: The formal or informal interface agreement between components; a contract test verifies a double still matches the real thing's behavior.
- **Coupling**: The degree to which a module depends on another's internals; high coupling makes isolated testing hard.
- **Coverage**: A metric of which code paths were executed; a useful floor, a dangerous target (Goodhart's law).
- **Dependency injection (DI)**: Passing collaborators in from outside rather than having a unit construct or locate them.
- **Deterministic time / seeded randomness**: Techniques for making time- or randomness-dependent code reproducible in tests.
- **Discriminating example**: A test case chosen specifically because the current fake can't satisfy it, forcing generalization.
- **Dummy**: A test double passed to fill a parameter slot but never actually used.
- **Duplication / rule of three**: Repeated logic; tolerated once, questioned twice, extracted on the third occurrence.
- **Exploration / spike / prototype**: Throwaway code written to learn a design or validate a hypothesis, not meant to ship.
- **Extreme Programming (XP)**: The methodology (short iterations, CI, pairing, test-first) from which TDD emerged.
- **Fake**: A working but simplified test double (e.g., an in-memory database).
- **Fake it till you make it**: Passing a test with the simplest implementation (often a constant) before generalizing.
- **Flaky test / flake policy**: A test with nondeterministic pass/fail; a team's rules for quarantining and fixing it.
- **Generalization**: Replacing a fake with a general algorithm once evidence (multiple examples) forces it.
- **Global state / singleton / service locator**: Implicit, hidden dependency sources that resist test isolation.
- **Goodhart's law**: When a measure becomes a target, it ceases to be a good measure.
- **Green / green bar**: The state where all tests pass; the precondition for refactoring.
- **In-memory fake**: A fake storing data in a plain structure rather than an external store.
- **Inside-out development**: Building and testing small units first, composing upward.
- **Integration risk / integration test**: The risk (and the test type) that catches defects at the seams between real components.
- **Intent vs mechanism**: What code should accomplish vs. how it does it; good tests assert intent.
- **Interaction / state verification (or -based assertion)**: Checking that a collaborator was called a certain way, vs. checking the resulting state.
- **Kata**: A short, repeatable exercise (FizzBuzz, String Calculator) practiced to build the TDD reflex.
- **Living documentation**: A test suite whose names/structure describe behavior and cannot silently drift, because it goes red when behavior changes.
- **Matcher**: The comparison part of an assertion (e.g., `toBe`, `assertEqual`).
- **Minimum implementation**: The least code that passes a failing test without breaking existing ones.
- **Mock**: A test double pre-programmed with expectations, failing the test if they're unmet.
- **Mockist (London) school**: Isolates units via mocks, asserts on interactions, drives outside-in design.
- **Mocking what you don't own**: Wrapping third-party APIs in your own interface and mocking that wrapper instead, backed by a contract test.
- **Mocking conventions**: A team's written rules for when and how to use doubles.
- **Nondeterminism**: Any variability in test outcome unrelated to the code under test (clocks, randomness, network, thread scheduling).
- **Obvious implementation**: Writing the correct general solution immediately when it's unambiguous and low-risk.
- **Outside-in development**: Starting from the outermost interface, letting mocks define the next layer inward.
- **Over-specified test**: A test asserting more than needed — internals, call order, incidental values — that breaks on safe refactors.
- **Port**: An abstraction point (interface) through which domain code talks to the outside world; what gets mocked or faked.
- **Red / red-green-refactor**: The failing-test state; the three-phase TDD heartbeat.
- **Refactor**: A behavior-preserving structural transformation, done only on green.
- **Regression / regression test**: A reintroduced defect; a test written to guarantee a fixed bug doesn't return.
- **Risk-matching**: Proportioning testing depth/style to the probability and cost of failure.
- **Seam**: A place where behavior can be substituted without editing the code at that place.
- **Spike-then-rederive**: Exploring via throwaway code, then discarding it and rebuilding test-first with the gained insight.
- **Spy**: A double that records calls for later inspection.
- **Stable boundary**: An interface that changes rarely, making it a good place to draw the real-vs-double line.
- **State of the evidence**: The honest, mixed empirical record on TDD's effects — strongest claims are about design feedback and defect-finding, not universal speedups.
- **Step size**: How much behavior one red-green-refactor cycle attempts; tunable to your uncertainty.
- **Stub**: A double returning canned answers, without asserting on how it was called.
- **Suite as asset / suite pathologies**: The view that a test suite has ongoing maintenance cost and should be pruned; recurring problems (brittleness, flakiness, slowness) that degrade it.
- **Test churn**: The overhead of updating tests whenever implementation details change; high churn signals over-specification.
- **Test double**: The umbrella term for any stand-in object (dummy, stub, fake, spy, mock).
- **Test-after / test-during / test-first**: Writing tests after code exists / interleaved with code / strictly before code.
- **Test naming scheme**: A project's consistent convention for naming tests as behavioral claims.
- **Test runner**: The tool discovering, executing, and reporting on tests.
- **Test strategy**: A team's deliberate, documented decisions about test types, proportions, boundaries, and conventions.
- **Test utilities**: Shared helpers (factories, builders, fixture loaders) reducing suite-wide duplication.
- **Testing layers / testing pyramid**: The unit/integration/end-to-end categories of tests, and the heuristic model for their relative proportions.
- **Triangulation**: Adding examples to force a generalization out of a fake, rather than assuming it.
- **Two hats (Kent Beck)**: The behavior hat (add functionality) and the refactoring hat (improve structure) — never worn simultaneously.
- **Unit test**: A test exercising a single unit of behavior in isolation from real external dependencies.
- **Well-understood domain**: A problem space with clear, stable, example-expressible expected behavior — ideal for TDD.
- **YAGNI (You Aren't Gonna Need It)**: Don't write code for functionality not yet demanded by a failing test.
