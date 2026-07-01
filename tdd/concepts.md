---
tags: [tdd, testing, design, refactoring, concepts-ladder]
---

# Test-Driven Development — Building the Habit, Then Knowing When to Break It: Concepts Ladder

Test-Driven Development inverts the usual order of work: you write a test that describes the behavior you want *before* the code that provides it. On the surface this is a tight three-step rhythm — write a failing test (red), make it pass with the least code possible (green), then improve the structure while the tests hold you safe (refactor). Underneath, it is a design technique. Being forced to call code that does not exist yet makes you confront its interface, its dependencies, and its seams at the cheapest possible moment. This ladder starts with the bare loop a beginner can run on a string-formatting kata and climbs to a master's judgment about test boundaries, schools of thought, and when the discipline earns its keep versus when it gets in the way.

---

## Rung 1 — [Beginner] The Red-Green-Refactor Loop

**Cluster: the cycle, and why red comes first**

The whole of TDD pivots on a counterintuitive move: you write the test first and you make sure it fails before you make it pass. The reason is trust. A test you have never watched fail might be asserting nothing — a typo'd matcher, a test that never runs, an assertion that is vacuously true. Watching it go red for the *reason you expected* is what certifies that the test can actually catch the bug it is meant to catch. Only then do you write code, and only the minimum needed to flip red to green. The refactor step comes last, when you have a passing test to catch any mistake you make while tidying.

This rung is about internalizing the rhythm before worrying about doing it well. The steps are small on purpose: a single failing assertion, the least code to satisfy it, a quick cleanup, repeat. The contrast worth holding onto is test-first versus test-after. Test-after verifies code you have already committed to; test-first lets the test shape the code, and it guarantees the test has been seen to fail. Both produce tests, but only one uses the test as a design and trust tool.

**Handle:** Run one full red-green-refactor cycle on a trivial function (e.g. `add(a, b)`): write the failing assertion, watch it fail for the right reason, make it pass, then explain aloud why failing first mattered.

---

## Rung 2 — [Beginner] Writing the Test First

**Cluster: using code before it exists**

Writing the test first means typing an assertion that references a function, method, or object that does not exist yet — and being comfortable with that. You write the call you *wish* you could make, with the arguments you wish it took and the result you wish it returned, and you let the runner or compiler tell you exactly what is missing. This is the moment TDD becomes a design act: you are the first user of an API that has not been built, so you get to feel its ergonomics before a single line commits you to them. An awkward setup in the test is the first sign of an awkward interface.

The skill here is keeping the test honest and small. One test should pin down one behavior, so that when it fails its name and its single assertion tell you precisely what broke. Beginners tend to either write nothing (paralysis at the blank file) or write the whole implementation in their head and then a test that rubber-stamps it. The test-first stance is the middle path: describe one concrete example of the behavior you want, then go build toward it.

**Handle:** Pick a behavior you have not implemented and write its test first — referencing the not-yet-existing function — then describe how the act of writing the call shaped the signature you chose.

---

## Rung 3 — [Novice] The Smallest Change to Pass

**Cluster: minimum code, triangulation, fake-it vs obvious**

Once a test is red, your only job is to make it green with the least code possible — even if that means returning a hardcoded constant. This feels absurd the first time ("but I *know* the real answer is `a + b`"), and that discomfort is the point: it keeps you from racing ahead and writing untested, speculative code. The technique that turns a hardcoded fake into real logic is *triangulation* — you add a second example, then maybe a third, and each new test forces the implementation to generalize because the previous shortcut no longer satisfies all the cases.

There are two honest ways out of red. "Fake it till you make it" starts with a constant and triangulates toward the general case, useful when you are unsure of the algorithm. "Obvious implementation" skips straight to the real code when it is genuinely obvious and low-risk. The mark of skill is choosing between them by your confidence level, not by ego — and noticing the moment you have written code no test asked for, which is code you cannot yet trust.

**Handle:** Take a red test, make it pass with a deliberate fake (a constant), then add tests that triangulate the fake into general logic — and label each step as fake-it or obvious-implementation.

---

## Rung 4 — [Novice] Refactoring Under Green

**Cluster: changing shape without changing behavior**

The third step is the one beginners skip and experts treat as sacred. With every test green, you now have a safety net that lets you change the *structure* of the code without changing its *behavior* — renaming for clarity, extracting a function, removing duplication, collapsing a special case. The discipline is to make one small structural move, re-run the suite, confirm it is still green, and only then make the next move. The green bar is what licenses the change: without tests, every refactor is a gamble that you did not break something invisible.

The two failure modes are mirror images. One is never refactoring — leaving the just-barely-passing code in place, so the codebase accretes the scar tissue of a hundred minimal changes. The other is refactoring while red, changing structure and behavior at the same time so that when something breaks you cannot tell which move caused it. The rule that prevents both is simple: refactor only on green, and keep behavior changes and structure changes in separate steps.

**Handle:** Drive a small feature to green, then refactor it (extract a function, remove a duplication) re-running tests after each move, and show that behavior never changed because the tests never went red.

---

## Rung 5 — [Intermediate] Tests as Specification

**Cluster: tests that document intent**

At this rung the test suite stops being a pile of checks and becomes a readable specification of what the system does. The lever is naming: a test called `transfers_fail_when_source_account_is_overdrawn` tells a future reader the rule without their needing to read the implementation. Driven well, a test file reads top-to-bottom as a list of the behaviors the unit guarantees, each one added by a test that introduced exactly one new requirement. This is "living documentation" — documentation that cannot rot, because if the behavior changes the test goes red.

The deeper skill is asserting on *what* the code does, not *how* it does it. A test that checks the returned value (state-based) survives any refactor that preserves that value. A test that checks which internal methods were called (interaction-based) is tied to the implementation's collaborators and breaks when you rearrange them — sometimes appropriately, often not. Knowing which kind of assertion you are writing, and why, is what separates a specification from a snapshot of the current code's guts.

**Handle:** Write a small feature as a sequence of behavior-named tests so the file reads as a spec, and for each test state whether it asserts on state or on interaction and why that was the right choice.

---

## Rung 6 — [Intermediate] Designing for Testability

**Cluster: seams, dependency injection, isolating time and randomness**

The first time a unit is genuinely hard to test, the instinct is to blame the test. The intermediate insight is that hard-to-test code is almost always badly-coupled code, and the test is just the messenger. The cure is *seams* — points where you can substitute a different implementation without rewriting the unit. The most common seam is dependency injection: instead of a class reaching out and constructing its own database client, clock, or HTTP caller, it accepts those collaborators as parameters, so a test can pass in a controllable substitute.

The usual obstacles are predictable: hidden global state, calling `new` on a concrete dependency inside a constructor, static singletons, and reaching directly for nondeterministic sources like the wall clock or a random generator. Each has a standard move — inject a clock object instead of calling "now" directly, inject a random source you can seed, pass the dependency in rather than building it inside. Designing the unit's boundary *first* — deciding what it depends on and how those dependencies arrive — and then letting the test confirm that boundary is reachable, is the habit this rung builds.

**Handle:** Take a unit that is hard to test because it constructs its own dependency or reads the clock directly, introduce a seam (inject the dependency / inject a clock), and show the test that was impossible before and is now trivial.

---

## Rung 7 — [Advanced] Test Doubles and the Mockist/Classicist Split

**Cluster: the family of doubles; London vs Detroit**

"Mock" is the word everyone overloads, but the family of test doubles has distinct members: a *dummy* is a placeholder passed but never used; a *stub* returns canned answers; a *fake* is a working but simplified implementation (an in-memory database); a *spy* records how it was called for later inspection; a *mock* is pre-programmed with expectations and fails the test if they are not met. Using the right word — and the right double — keeps tests honest about what they are actually verifying.

This rung also names the long-running schism. The *classicist* (Detroit / Chicago) school prefers real collaborators wherever practical and asserts on the resulting state, treating a "unit" as a behavior rather than a single class. The *mockist* (London) school isolates the unit under test by replacing its collaborators with mocks and asserts on the interactions between them. The tradeoff is real and symmetric: mockist tests localize failures sharply and support outside-in design, but they couple to implementation and can stay green while the integrated system is broken; classicist tests tolerate refactoring and catch integration bugs but give coarser failure messages and can require more setup. The advanced practitioner picks per situation and can defend it.

**Handle:** Test the same small collaboration twice — once classicist (real collaborator, assert on state) and once mockist (mock the collaborator, assert on interactions) — and write down what each version catches and what each misses.

---

## Rung 8 — [Advanced] When TDD Helps and When It Hurts

**Cluster: the honest map of fit**

Mastery includes knowing the tool's edges. Test-first pays off cleanly where behavior has clear inputs and outputs: business logic, parsing, calculations, state machines, and especially bug fixes — where writing the failing test that reproduces the bug *first* both proves you understand the bug and guarantees it stays fixed. In well-understood domains the loop adds little friction and a lot of safety.

Strict test-first fights you in other places. Genuine exploration — a spike where you do not yet know the design — is faster to learn by writing throwaway code than by testing your way through unknowns; the disciplined move is to spike to learn, then *delete* the spike and re-derive the kept design test-first. UI layout and visual polish resist unit-level assertions. Throwaway prototypes do not need a regression net. And integration-heavy code often hides its real risk in the seams between components, where a unit test is structurally blind and an integration test earns its keep. The skill is matching the technique to the risk, not applying it uniformly out of habit or guilt.

**Handle:** Take one feature and split it into the parts you would TDD strictly (clear input/output logic), the parts you would spike-then-rederive, and the parts you would cover with integration tests instead — justifying each call.

---

## Rung 9 — [Expert] TDD as a Design Discipline

**Cluster: outside-in vs inside-out; managing the suite as an asset**

At the expert rung TDD is less a testing routine than a way of growing a design. *Outside-in* (London-style) starts at the top — the entry point or acceptance test — and discovers the collaborators it needs by mocking them into existence, working downward and letting each mock define the next interface to build. *Inside-out* (classicist) grows a vocabulary of small, fully-tested pieces and composes them upward into the feature. Running both decompositions on the same problem reveals different things: outside-in surfaces the API and the collaboration shape early; inside-out surfaces the domain primitives and tends to produce more reusable parts.

The other half of expertise is treating the suite as an asset with maintenance cost, not a pile that only grows. Over-specified tests ossify the design and turn every refactor into a test-rewrite; mock-heavy tests break on changes that did not break behavior; coverage chased as a target stops measuring confidence and starts measuring itself (Goodhart's law). The expert prunes, watches the ratio of test-churn to behavior-change, and can diagnose *why* a colleague's TDD attempt produced a tangle — usually steps the wrong size, or testing at a boundary that does not match where the code actually changes.

**Handle:** Take one feature and sketch both an outside-in (mock-driven, top-down) and an inside-out (compose-up) decomposition, then name one over-specified or brittle test in an existing suite and rewrite it to assert behavior at a stabler boundary.

---

## Rung 10 — [Master] Owning a Team's Test-Design Practice

**Cluster: strategy, boundaries, evidence, and conventions that outlast you**

The master sets the strategy a team tests by and defends it without dogma. That means deciding which layers get strict test-first discipline and which get integration coverage, drawing the stable boundaries so that internal refactors do not cascade into mass test rewrites, and writing down the mocking conventions so five engineers do not invent five incompatible styles. The north star is explicit: the point of all this is *confidence and changeability*, not a coverage percentage and not ritual purity — and the master can say that to both a skeptic who thinks TDD is theater and a zealot who treats it as religion.

This requires holding the honest state of the evidence. TDD's history runs through the early Extreme Programming community, and the empirical research on it is genuinely mixed and confounded — the strongest defensible claims are about design feedback, smaller change steps, and earlier defect discovery, not universal speedups or fewer bugs in every context. A master advocates from that reasoned position rather than folklore, and then does the unglamorous work that makes the discipline stick: building the seams, fixtures, fakes, and test utilities that make the right thing the easy thing, and documenting the conventions so the practice survives any one person leaving.

**Handle:** Write a one-page test-design strategy for a real codebase — which layers are test-first, where the stable boundaries are, the mocking conventions, the flake policy, and a candid statement of what TDD does and does not buy this team.
