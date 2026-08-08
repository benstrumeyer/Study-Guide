# Lesson 8 — When TDD Helps and When It Hurts

> **The tool has edges**: TDD pays cleanly where behavior is well-defined and regression is expensive; it fights you during genuine exploration, UI polish, throwaway prototypes, and integration-heavy code where the risk lives in seams a unit test cannot reach.

**Tier:** Advanced  ·  **Lesson handle:** One feature split into three buckets — strict-TDD parts, spike-then-rederive parts, and integration-coverage parts — each call justified by where the risk actually lives.

---

## Intuition

A professional pastry chef measures flour to the gram and eyeballs the salt. Not because she is sloppy about the salt, but because she has learned — through many batches — that a gram or two of salt makes no detectable difference to the outcome, while the flour-to-butter ratio is load-bearing. Using the scale for both is not more rigorous; it is more exhausting, and it trains her attention away from the measurements that matter.

TDD is the scale. It is a precision instrument. It is worth reaching for when you are measuring something load-bearing: business logic, parsing, state machines, calculations where a small input change produces a wrong output that nobody notices until it has been in production for three months. For those ingredients, the ceremony of red-green-refactor pays for itself many times over because the cost of a regression is high and the shape of the correct behavior is knowable before you write the code.

But "using the scale for everything" describes a chef who weighs the vanilla extract, the pinch of cayenne, and the splash of cream — and who falls three hours behind the rest of the kitchen as a consequence. There is a version of TDD practiced as a kind of moral purity — you write the test first on every single thing, for every single file, without asking why — and that version is brittle in a different way. It breaks under the weight of its own ceremony when applied in domains where the design is not yet known, the output is subjective, the code will be thrown away, or the real failure modes live at boundaries between systems rather than inside any one unit.

Rung 8 is about the map. By now you can run the loop fluently. The next skill is knowing when to pick up the scale, when to just pinch the salt, and when to step back and do an exploratory taste before you measure anything at all.

---

## What's Actually Happening

TDD's core value proposition is this: by writing the test before the code, you clarify the expected behavior before you commit to an implementation, you get immediate feedback on every change, and you accumulate a safety net that makes future changes cheap. Those benefits are real. They are also not uniformly distributed across every kind of work a software developer does.

The value of test-first scales with two variables:

1. **How well-defined is the expected behavior before you start?** If you already know, before writing a single line, what inputs should produce what outputs — because the domain is understood, the spec is tight, or you are fixing a known defect — then the test is easy to write first and the loop flows naturally. If you do not know the design yet because you are exploring unfamiliar territory, writing tests first forces you to commit to a structure before you understand it, which produces tests that constrain rather than specify.

2. **How expensive is a regression?** A bug in a billing calculation that runs against every invoice is expensive. A layout quirk that shifts a button two pixels in a throwaway prototype is not. The safety net is worth weaving when the cost of falling is high.

When both variables are favorable — crisp behavior, high regression cost — TDD is nearly free safety. When both are unfavorable — design unknown, throwaway code — it is pure ceremony. The interesting cases are the mixed ones, and most real features contain both.

### Where it pays cleanly

**Business logic and domain calculations.** Shipping cost rules, discount tiers, date arithmetic, tax calculations, access-control policies — these have crisp inputs and outputs, often carry serious consequences if wrong, and live at the center of your application's value. They are also the most stable part of a codebase: the rules for how a discount is computed change less often than the UI that displays the result. Test-first here is low-friction and high-payoff. The test file becomes executable specification.

**Parsing and transformation.** Code that reads a file format, normalizes a data structure, validates an input, or converts between representations tends to have well-defined contracts. You can enumerate representative inputs and expected outputs before writing any logic. The loop flows naturally.

**State machines.** Any code whose behavior depends on the current state — a workflow engine, a connection lifecycle, a UI component that goes through discrete modes — can be fully characterized as a table of (current state, event) -> (next state, side effects). That table is a test suite waiting to be written. Test-first here is close to mechanical.

**Bug fixes — especially.** This is arguably the highest-leverage application of TDD in practice. When you encounter a defect in production, the first move is to write a failing test that reproduces it exactly. This discipline does three things at once: it proves you actually understand the bug (you cannot write a reproducing test against a bug you have only vaguely described to yourself), it gives you a green bar to aim for, and it guarantees the bug cannot silently return in the future — making it a regression test by construction. Developers who always reproduce bugs in tests before fixing them accumulate a body of evidence that the codebase does not regress on known defects. Developers who fix bugs without tests discover them again six months later and wonder why.

The act of writing the reproducing test is also diagnostically valuable. If you cannot write the test — if you cannot state the specific inputs and observable outputs of the defect — you probably do not understand it yet. The test-writing struggle is a signal to go back and investigate.

### Where strict test-first fights you

**Genuine exploration and spikes.** Sometimes you sit down to implement a feature and you genuinely do not know what the design should look like. You are not sure whether you need one class or three, whether to use a recursive approach or an iterative one, whether the domain concept you are modeling even maps cleanly onto your existing abstractions. This is not a failure of preparation; it is an honest state of not-yet-knowing that is common in unfamiliar domains, new architectural decisions, and genuinely novel problems.

In this state, writing tests first forces you to commit to a structure before you understand it. The tests you write become a cage built around a misunderstanding. You end up with tests that verify the wrong thing, at the wrong level, against the wrong abstractions — and when you finally understand the design, you have to discard both the code and the tests.

The appropriate tool for genuine exploration is a spike: a throwaway piece of code you write to learn, with no expectation that it will survive. You are not building the thing; you are finding out what the thing should look like. The spike is the chef tasting the sauce before she measures anything. Spikes are not failures of discipline — they are the disciplined application of the right tool to an information-gathering problem.

**UI layout and visual polish.** Pixel positions, font weights, spacing, color choices, animation easing — none of these have crisp, stable specifications you can write a unit assertion against. A test that asserts a button is 48 pixels wide will break every time your designer refines the design system. Visual correctness is better verified through human review, screenshot diffing at the integration level, or dedicated visual regression tools — not through unit-level assertions about computed styles. Trying to TDD your way through visual polish produces exactly the kind of test churn that makes suites expensive and teams hostile to testing in general.

**Throwaway prototypes.** When the explicit goal is "build this quickly to learn whether users want it, then throw it away," the regression safety net is not needed because there will be no future state to regress from. Adding a test suite to a prototype is not rigor — it is optimism about the prototype's survival rate. Most prototypes should die. Make them easy to kill.

**Integration-heavy code where the real risk lives at seams.** This is the subtlest one. Consider a piece of code that coordinates three external services: it calls an authentication API, then a data API, then writes a result to a database. A unit test for this code will stub all three collaborators and verify the orchestration logic. That unit test has real value — it confirms the sequencing, the error handling paths, the retry logic.

But the expensive risk in this code is not the orchestration logic. The expensive risk is that the authentication API returns a subtly different shape than you expected, or the database write fails silently under certain conditions, or the data API has a pagination behavior that only manifests on large result sets. Those are seam-bound risks — risks that live at the boundaries between your code and the outside world — and a unit test is structurally blind to them by design. Feeling safe because you have 100% unit test coverage on integration-heavy code is one of the more dangerous false comforts in software development.

For this category, the appropriate tool is an integration test that exercises the real (or realistically simulated) boundary. That might mean a test against a local database, a test using a sandbox environment for the external service, or a contract test that verifies your assumptions about the external API's shape. These tests are slower, harder to set up, and more brittle — and they are the only thing that actually catches the risk.

The mistake is substituting unit coverage for integration coverage and calling it tested.

### The spike-then-rederive move

When you legitimately need to spike — when you cannot write a test first because you do not yet know the design — there is a principled path forward: spike to learn, then delete the spike, then rederive the kept design test-first.

This is not as ceremonial as it sounds. The spike might be two hours of exploratory coding. You emerge from it understanding the shape of the solution: three components, these responsibilities, this data flow. You now know enough to write tests first. You delete the spike code — or at minimum do not promote it to production — and rebuild the solution using the loop, using what you learned. The resulting code is cleaner because you are not carrying the scaffolding you erected to find the design. The tests are meaningful because you are writing them against a design you understand.

The honest conversation about this move: it is not always worth the cost. If the spike was an afternoon of exploration and the resulting code is twenty lines, rederiving it test-first is a reasonable investment. If the spike was two weeks of difficult infrastructure work and the result is fifteen hundred lines of subtle, stateful code, deleting it and starting over is a significant investment that requires careful judgment about how much you trust your own understanding of the result. Nobody can tell you the threshold universally. What the discipline asks of you is that you make the decision consciously — not that you keep spike code untested because it feels wasteful to revisit it.

The anti-pattern to resist: keeping spike code because "it already works." Spike code that is promoted directly to production without test coverage carries a unique risk profile. It was written in exploration mode, which means its structure was optimized for learning rather than for maintenance. It has no regression net. Every change to it is unguarded. "Already works" describes a point in time; the question is whether it will continue to work after the next three changes.

### Risk-matching, not guilt-driven uniformity

The advanced version of TDD is not "always test first" and it is not "test first except when it's hard." It is: locate the risk, then aim the discipline at the risk.

This requires asking two questions about every piece of code you are about to write:

- **Are the inputs and outputs crisp enough to specify before I implement?** (Determines whether test-first is even tractable.)
- **Where does the expensive risk actually live — in the logic, or in the seams, or in the design itself?** (Determines which kind of test buys you the most safety.)

The anti-pattern is applying TDD uniformly out of habit — going through the motions on code where the loop adds no information — or abandoning it uniformly out of impatience — deciding a feature is "too complex" for tests when really the logic at the center of it is the exact place the loop would help most.

Both failure modes are comfortable. Uniform TDD feels virtuous. Uniform abandonment feels pragmatic. Neither is thinking.

### Test-first, test-after, test-during as a spectrum

These are not moral categories. They are different orderings of the same work, appropriate in different situations.

**Test-first** is the full discipline: the test leads, the code follows. It works best when behavior is well-understood and you are willing to let the test shape the interface. It provides the most design feedback.

**Test-during** (sometimes called "test alongside") means you write small increments of code and test as you go, alternating rather than strictly leading. This is common during genuine exploration once you understand enough to specify short segments. Less design-forcing than test-first, but more feedback than test-after.

**Test-after** means you write the code and then cover it with tests. It is often criticized, and often deserved — test-after tends to produce tests shaped around the implementation rather than around the behavior, making them more brittle. But test-after on code that genuinely could not have been specified in advance (because the design was discovered, not planned) is often the pragmatic choice. Writing tests after a spike that you are not rederiving is better than no tests.

The failure mode is using "we'll write tests after" as a social promise that is never kept, or writing after-the-fact tests that simply mirror the implementation so precisely that they provide no independent verification of the behavior.

---

## The Workflow (copy this)

When you pick up a new feature, run through this decomposition before writing any code:

1. **Write out the parts of the feature.** Not the implementation plan — the behavioral units. What distinct things does this feature need to do? What data does it transform? What external systems does it touch? What decisions does it make? Be concrete; a feature is usually three to six separable parts.

2. **For each part, ask: are the inputs and outputs crisp?** Could you, right now, write five representative input-output pairs without guessing? If yes, the part is a candidate for strict TDD. If no — if you would have to make up the structure as you go — it is a candidate for a spike.

3. **For each part, ask: where does the expensive risk live?** Is the risk in the logic (a wrong calculation, a wrong state transition, a wrong access-control decision)? Unit test it first. Is the risk in the seam (does the external service actually behave the way I expect)? Integration coverage. Is the risk in the design (I don't know what this should look like yet)? Spike first.

4. **Assign each part to a bucket:** strict-TDD, spike-then-rederive, or integration-coverage. Make the call explicit. Write it down.

5. **Justify each assignment.** One sentence per part: "I'm putting this in strict-TDD because the inputs and outputs are crisp and the regression cost is high." "I'm spiking this because I don't know the design yet." "I'm covering this with an integration test because the logic is trivial but the seam behavior is the real risk."

6. **Execute, respecting the buckets.** When you are in strict-TDD mode, run the loop. When you are in spike mode, embrace throwaway and do not get attached to the code. When you are in integration coverage mode, set up the boundary test infrastructure.

7. **Review the assignments after the feature lands.** Were your calls right? Did the spiked parts turn out to have crisp enough behavior to have been TDD'd? Did the strict-TDD parts turn out to depend on external behavior you should have integration-tested? This retrospective is how you calibrate your judgment over time.

```mermaid
flowchart TD
    A["Part of the feature"] --> B{"Inputs and outputs crisp?"}
    B -->|No| C["Spike-then-rederive"]
    B -->|Yes| D{"Where does the risk live?"}
    D -->|"In the logic"| E["Strict TDD"]
    D -->|"At the seam"| F["Integration coverage"]
```
*Two questions route each part of a feature to the testing discipline that actually matches its risk.*

---

## Produce the Artifact

For one feature you are currently working on or have recently completed, produce this table. If you do not have a real feature at hand, choose a concrete hypothetical (for example: "add a promotional discount calculation to a checkout flow with Stripe integration").

```
Feature: [Name of the feature]

| Part                             | Bucket                  | Risk Rationale                                                                                       |
|----------------------------------|-------------------------|------------------------------------------------------------------------------------------------------|
| [Describe part 1]                | Strict TDD              | Inputs/outputs crisp; regression cost high because [reason]; logic-bound risk.                       |
| [Describe part 2]                | Spike-then-rederive     | Design unknown; [what you don't know yet]; will delete spike and rederive once shape is clear.       |
| [Describe part 3]                | Integration coverage    | Logic is thin; real risk lives at the seam with [external system]; unit stubs would not catch [X].  |
| [Describe part 4]                | Strict TDD              | [Reason crisp]; [reason high cost].                                                                  |
| [Describe part 5]                | No formal test needed   | Throwaway / visual-only / [specific justification]; not promoting to long-lived production code.     |
```

Rules for filling this in honestly:

- Every "No formal test needed" entry must name a specific reason. "It's too hard" is not a reason. "It is visual-only output reviewed by the designer before ship" is a reason.
- Every "Spike-then-rederive" entry must name what you do not know yet. If you cannot name it, you may actually know enough to TDD it.
- Every "Integration coverage" entry must name the specific seam and what seam failure would look like. Vague "it touches an external service" does not count.
- Review the table with a colleague if possible. The act of explaining your calls out loud catches motivated reasoning quickly.

---

## Pitfalls

**Pitfall 1: Dogmatic test-first everywhere — The purity trap**

The tell: you find yourself spending a third of your time writing tests for infrastructure wiring, UI layout, and throwaway exploration code. Your suite is large and slowing down. When a design changes, you discard whole pages of tests. Team members feel like they are paying a test tax rather than getting test value.

Fix: Ask "what behavior am I specifying?" before writing a test. If the answer is "the wiring exists" or "the component renders" or "I am not sure yet," you are not in TDD territory. Reserve the loop for behavior with crisp, stable, valuable specifications.

**Pitfall 2: Abandoning TDD on logic because "this feature is different"**

The tell: you have a complex, high-stakes piece of business logic — discount rules, access control, billing calculations — and you skip the test-first loop because the feature feels complicated or urgent. You write the code, it seems to work in your manual testing, and you ship it. Three months later it has a subtle edge-case bug.

Fix: Complexity is an argument for TDD, not against it. The more an algorithm branches, the more valuable the safety net. Urgency almost never outweighs the cost of a production defect in load-bearing code. If the feature is too complicated to specify tests for, that is a signal the design needs to be broken into smaller, specifiable parts.

**Pitfall 3: Keeping spike code untested because it "already works"**

The tell: you write a spike to explore a design. It works. You check it in. It has no tests. The next developer to touch it — possibly you, in three months — changes something that breaks a behavior that was implicit, undocumented, and unspecified. The bug is subtle enough to pass code review and manual testing.

Fix: Decide consciously whether the spike is being promoted to long-lived code. If yes, either rederive it test-first or write thorough after-the-fact tests that cover the behaviors, not just the implementation paths. "It works right now" is not a testing strategy.

**Pitfall 4: Unit-testing integration risk and feeling safe**

The tell: you have a module that calls three external services. You write unit tests that stub all three collaborators and achieve high coverage. The tests pass in CI. In production, the authentication service returns a token in a different field than you assumed, and your code silently fails to authenticate, producing no error and incorrect behavior for real users.

Fix: After writing your unit tests for the orchestration logic, ask: "What would break if any of my stubs were wrong?" The answer tells you where you need integration coverage. Unit tests and integration tests cover different risk surfaces. One does not substitute for the other.

**Pitfall 5: Treating UI snapshot churn as TDD**

The tell: you have snapshot tests for your UI components. Every design change generates dozens of snapshot diffs. Developers update the snapshots reflexively without reviewing them. The suite gives the impression of coverage while providing no behavioral specification. Meanwhile, genuine behavioral bugs — a component that renders wrong data, a form that submits before validation — go uncaught because all the test energy is in snapshot maintenance.

Fix: Snapshot tests can be useful for catching unintended rendering changes, but they are not TDD. They do not specify behavior. Use them sparingly, review diffs carefully, and do not substitute them for behavioral tests on logic that is genuinely verifiable. For visual correctness, prefer human design review over automated assertion.

**Pitfall 6: Using "TDD doesn't fit here" as a blanket excuse**

The tell: a feature has both a pure-logic core (a calculation, a validation rule, a state machine) and some integration wiring around it. You correctly identify that the wiring is hard to unit-test and use that as an excuse to skip testing the logic core too. The feature ships with no tests at all.

Fix: Features are almost never uniformly untestable. Decompose. The calculation at the center can be extracted into a pure function and TDD'd even if the HTTP handler around it is hard to test in isolation. "The seams make this hard" is an argument for extracting the logic from the seams, not for skipping the loop on the logic.

---

## Terms Used

- **Spike** — A short, intentionally throwaway piece of exploratory code written to learn something (a design shape, an API behavior, a feasibility boundary) rather than to produce production software. Spikes are not meant to survive; they are meant to generate knowledge.

- **Spike-then-rederive** — A discipline in which you write a spike to learn the design, delete the spike, and then reimplement the same solution test-first using what you learned. Keeps the safety net while allowing genuine exploration.

- **Regression test** — A test written to verify that a previously observed behavior (often a defect) is preserved by future changes. A regression test that was written to reproduce a bug before fixing it proves that the bug cannot silently return.

- **Exploration** — A mode of development in which the goal is to learn rather than to build. Exploration is appropriate when you do not yet know the design and need to discover it through working code. The output of exploration is knowledge, not production software.

- **Prototype** — Code written to validate a product hypothesis, typically intended to be thrown away once the hypothesis is tested. Prototypes warrant different testing decisions than production code.

- **Integration risk** — The risk that two or more components fail to work correctly together, typically because the assumptions each makes about the other's behavior are wrong. Integration risk lives at seams and is structurally invisible to unit tests.

- **Seam-bound risk** — Risk that is localized to a boundary between components or systems, rather than to the internal logic of any single component. The term "seam" (from Michael Feathers' work on legacy code) refers to a place in the code where behavior can change without editing that place directly.

- **Test-first** — The discipline of writing a failing test before writing any implementation code. The strongest form of TDD; provides maximum design feedback.

- **Test-after** — Writing tests after implementation is complete. Loses the design-forcing effect of test-first but can still provide regression coverage. Test-after tests tend to mirror the implementation structure more closely and can be more brittle.

- **Test-during** — A middle approach: writing tests alongside the code in short alternating increments rather than strictly leading with the test. Common during exploration of partially-understood design.

- **Well-understood domain** — A problem area in which the expected behaviors are fully knowable before implementation begins, typically because the business rules are documented, the edge cases are enumerable, or the domain is mathematically defined. Well-understood domains are ideal for test-first.

- **Risk-matching** — The practice of applying testing techniques proportionally to where the expensive risk in a feature actually lives, rather than uniformly or based on habit. Risk-matching produces tests that provide genuine safety rather than coverage theater.

- **Integration test** — A test that exercises more than one real component together, typically including at least one real boundary (a database, an HTTP service, a file system). Integration tests are slower and more complex than unit tests but can catch seam-bound risks that unit tests cannot.

- **Unit test** — A test that exercises a single unit of behavior in isolation, with all collaborators replaced by test doubles. Fast and precise, but structurally blind to integration risk.

---

## Going Deeper

**Read:**
- Michael Feathers' "Working Effectively with Legacy Code" develops the concept of seams at length and gives practical techniques for introducing testability at boundaries — directly relevant to the integration-risk section of this lesson.
- Kent Beck's discussion of "do the simplest thing that could possibly work" applies to test selection as much as to implementation: the simplest test that catches the real risk is better than a comprehensive test suite aimed at the wrong surface.

**Practice:**
- The next time you encounter a bug in production or staging, make yourself write the failing reproducing test before touching the implementation. Notice what the test-writing step forces you to understand about the defect. Compare how confident you feel in the fix versus bugs you have fixed without this step.
- Take a recent feature you built. Decompose it in retrospect using the three-bucket table. Were there parts you strict-TDD'd that probably warranted only integration coverage? Parts you skipped that had crisp, high-stakes logic? The retrospective calibrates your judgment faster than any theoretical framework.
- Take a piece of code you are about to write that feels "too complex to test first." Spend fifteen minutes trying to extract the core logic into a pure function that takes only data and returns only data. You will often find that the "complexity" was in the wiring and the logic itself is straightforwardly specifiable.

**Bridge to Rung 9:**
Rung 9 asks a harder question: not just "where should I apply TDD?" but "how do I use the test as a design instrument?" This lesson builds the map — you can now locate where the loop pays. The next rung asks you to use the loop *deliberately*, outside-in or inside-out, to drive the architecture of a system, not just to verify units in isolation. The shift is from TDD as a testing practice to TDD as a decomposition method. The handle for Rung 9 is an outside-in implementation trace showing how the acceptance test drove the creation of each layer — the test doesn't just verify the design, it reveals it.
