# Test-Driven Development: Debugging at Staff Level

> When the TDD *practice* itself goes wrong — brittle tests, flaky reds, green suites over broken systems, loops too slow to keep — this is how a staff engineer diagnoses the failure mode, localizes it, and stabilizes the suite without ripping out the discipline.

Most "debugging" pages are about a program misbehaving. This one is about the *practice* misbehaving. In TDD, the thing that breaks is rarely the code under test — it's the loop around it. The tests go brittle and every refactor turns into a rewrite. A test flakes and the team learns to ignore red. The suite goes green while production burns because every collaborator was mocked. The inner loop creeps past a few seconds and people quietly stop writing tests first. A staff engineer treats all of these as bugs with root causes and fixes, not as the inevitable friction of "doing testing." This page is the playbook for cornering them.

---

## How this layer fails — a taxonomy

The characteristic failure modes of TDD are specific, and naming them is half the cure:

- **Brittle / over-specified tests.** Tests that break on changes that did not change behavior — a rename, an extracted function, a reordered call. The usual root cause is interaction-based assertions (checking *how* the code works instead of *what* it produces) or mocks wired to the implementation's internal structure (see [L05](./lessons/L05-tests-as-specification.md), [L07](./lessons/L07-test-doubles-mockist-classicist.md)). The symptom: test-churn far outruns behavior-change.

- **The green-but-broken suite.** Every test passes; the integrated system is broken. Classic mockist failure — the unit's collaborators were all replaced with doubles that agreed to a contract the real objects never signed (see [L07](./lessons/L07-test-doubles-mockist-classicist.md)). The suite verified a conversation that only happens in the test.

- **Flaky tests.** Pass sometimes, fail others, same code. Almost always a hidden dependency on time, order, shared state, or concurrency — a wall-clock read, an unseeded random source, a fixture leaking between tests, or an async result raced against its assertion (see [L06](./lessons/L06-designing-for-testability.md)).

- **The vacuous green.** A test that passes but asserts nothing meaningful — a matcher that's always true, a test that never actually runs, an assertion on a value that can't fail. This is the failure the red step exists to prevent: a test never *watched* to fail may be catching nothing (see [L01](./lessons/L01-red-green-refactor-the-loop.md)).

- **The slow loop.** The inner cycle creeps from sub-second to several seconds to a minute. Nothing is "broken," but the discipline dies quietly, because a loop that slow can't stay a reflex. This is the most dangerous failure because it has no red bar — it just erodes the habit.

- **Wrong-sized steps.** The tangle a colleague's TDD produces is often steps that are too big (writing a whole implementation, then a test that rubber-stamps it) or too small (grinding through trivia while the design goes unexamined). Either way the loop stops producing design feedback (see [L03](./lessons/L03-smallest-change-to-pass.md), [L09](./lessons/L09-tdd-as-design-discipline.md)).

- **Boundary mismatch.** Tests written at a boundary that doesn't match where the code actually changes. Every real change crosses the test boundary sideways, so a small behavior tweak shatters a dozen tests that had no business knowing about it.

---

## The triage sequence — the first fifteen minutes

When the suite is misbehaving, the order you look at things matters, because each check rules out a whole class of cause and the cheap checks eliminate the most noise:

**First: is the failure real, or is the test lying?** Before anything else, confirm the test is actually asserting what it claims and actually running. Force it to fail deliberately (break the code it checks) and confirm it goes red for the expected reason. This is the red step applied to an existing test, and it takes thirty seconds. You look here first because a vacuous or never-run test sends you debugging code that was never broken — the most wasteful possible detour.

**Second: is it deterministic?** Run the failing test in isolation, then run it ten times. If it passes alone but fails in the suite, you have a state-leak or ordering dependency. If it fails intermittently even alone, you have a time/random/concurrency dependency. You check this second because flakiness masquerades as every other bug — chasing a "logic error" that's really a shared fixture wastes hours, and the isolation run rules it out in a minute.

**Third: did behavior change, or only structure?** If the test broke during a refactor, ask whether the *behavior* it asserts actually changed. If not, the test was over-specified — it was asserting on structure (a call, an internal shape) that a legitimate refactor is entitled to alter. You check this third because the fix for a brittle test (re-assert at a stabler boundary) is completely different from the fix for a real regression (correct the code), and confusing them makes you either weaken a good test or "fix" code that was right.

**Only then: debug the code under test.** If the test is honest, deterministic, and asserts genuinely-changed behavior, *now* you have a real regression and you debug it like any other bug — with the failing test as your reproduction. The order matters because three cheaper explanations sit in front of "the code is wrong," and each is more common than a genuine logic error in code that had a passing test five minutes ago.

---

## Localizing the fault — cutting the search space

The core question is always: *is the fault in the code, in the test, or in the seam between them?* The bisection strategies here are about cutting that space in half fast:

- **Bisect by isolation.** Run the failing test completely alone. Pass alone but fail in the suite ⇒ the fault is cross-test contamination (shared state, order dependence), not the unit — halve the space by looking at what other tests mutate. Fail alone too ⇒ the fault is in the unit-or-its-double, and you've eliminated the whole rest of the suite.

- **Bisect by real-vs-double.** Swap one test double for the real collaborator (or vice versa). If a green mockist test goes red against the real object, the bug lives in the *contract* — the double and the real thing disagree, and the double was hiding it. If a red test goes green with a real collaborator, your mock's scripted expectations were wrong, not the code. This single swap partitions "wrong code" from "wrong test-fiction" cleanly.

- **Bisect by history.** When a test that used to pass now fails, walk the change history of the code *and* the test between the last green and now. The break is a behavior change on one side or an assertion change on the other; finding which side moved tells you immediately whether to fix the code or the test.

- **Bisect the step.** When you're mid-loop and can't get to green, you've almost certainly taken too big a step. Revert to the last green, then re-approach the same behavior in a smaller increment — often a hardcoded fake first, then triangulate (see [L03](./lessons/L03-smallest-change-to-pass.md)). Shrinking the step shrinks the search space to something you can hold in your head.

- **Bisect the assertion.** When a test fails with an opaque message, split its single failing assertion into the several narrower claims it implies and re-run. The one that goes red names the exact facet that broke, turning "something's wrong" into "the currency field is null."

---

## The hard bugs

**The order-dependent flake.** A test passes in isolation and fails in the suite (or vice versa), because an earlier test left global state — a mutated singleton, an unrolled-back database row, a cached value — that this test silently depends on. *How a staff engineer corners it:* run tests in a randomized order to force the dependency into the open, then bisect the suite to find the polluting test. The real fix is a seam — isolate the shared resource behind an injected, per-test instance (see [L06](./lessons/L06-designing-for-testability.md)) — never a sprinkle of cleanup that papers over the leak.

**The clock/timezone heisenbug.** A test that passes all day and fails at 23:59, or passes everywhere except the CI machine in another timezone, or fails once a year on a leap day. The unit read the wall clock directly. *How a staff engineer corners it:* the diagnosis is usually instant once they see the symptom shape (fails at boundaries of time), and the fix is structural — inject a controllable clock so the test owns time completely. They treat any direct wall-clock read in testable code as a latent flake, not a working line.

**The async race.** An assertion that runs before the asynchronous work it checks has finished, so it passes when the machine is fast and fails when it's loaded — the definition of a heisenbug, since adding logging can change the timing and hide it. *How a staff engineer corners it:* they never fix this with an arbitrary delay (which just moves the race); they make the test *await the actual completion signal* — the resolved result, the settled state — so the assertion and the work are causally ordered rather than hopefully ordered.

**The mock that drifts from reality.** A mockist test stays green for months while the real collaborator's behavior changed underneath it — a renamed field, a new required argument, a changed error shape. The mock is frozen at the contract's old shape; the suite is confidently testing a fiction (see [L07](./lessons/L07-test-doubles-mockist-classicist.md)). *How a staff engineer corners it:* they catch this class structurally, not by luck — a contract test or a periodic real-collaborator integration run that fails the moment the double and the real thing diverge. The lesson they internalize is that a green mockist suite is a claim about a contract, and contracts need their own verification.

**The over-specified test that fossilizes the design.** Not a failure that shows up as red — it shows up as *friction*: every attempt to refactor triggers a cascade of test rewrites, so the design ossifies because changing it is too expensive (see [L09](./lessons/L09-tdd-as-design-discipline.md)). *How a staff engineer corners it:* they diagnose it by watching the ratio of test-churn to behavior-change — when a structural refactor that changed no behavior forced twenty test edits, the tests are asserting on structure. The fix is to re-express those tests as state-based assertions at a stabler boundary, so the tests constrain *what* the unit does and leave *how* free to move.

---

## False trails — symptoms that point at the wrong cause

- **"The test is wrong" (when the code is).** The first instinct when a unit is painful to test is to blame the test. Nearly always, hard-to-test code is badly-coupled code and the test is just the messenger (see [L06](./lessons/L06-designing-for-testability.md)). Rewriting the test to accommodate the coupling entrenches the real problem. Suspect the design first.

- **"It's a logic bug" (when it's a flake).** An intermittent failure invites a hunt through the business logic. If the failure isn't reproducible in isolation, the logic is probably fine and the fault is time, order, or shared state. Chasing logic on a nondeterministic failure is the single biggest time sink in this domain — which is exactly why the triage sequence checks determinism before it checks logic.

- **"Coverage is high, so we're safe."** A green suite at high coverage feels like proof of correctness and is nothing of the kind — coverage measures execution, not verification, and you can cover every line with assertions that check nothing (see [L09](./lessons/L09-tdd-as-design-discipline.md) and [./tools.md](./tools.md)). The high number points you away from the very gap that's about to bite you. When something slips through a "well-covered" module, mutation testing, not more coverage, finds why.

- **"The refactor broke it" (when the test was brittle).** When a behavior-preserving refactor turns the suite red, the tempting read is that the refactor was unsafe. Often the code is correct and the *tests* were over-specified — asserting on internals the refactor legitimately changed. Reflexively reverting the refactor protects a bad test at the cost of a good design change.

- **"Add a wait and it passes."** For an async failure, inserting a delay makes the red go away and feels like a fix. It isn't — it's a slower race that will fail again under load or on a slower machine, and it taxes every run in between. The green it produces is the most misleading signal in the async playbook.

---

## When to stop debugging — stabilize first, root-cause later

A staff engineer knows that root-causing and stabilizing are different jobs, and that when the suite's health is blocking the team, stabilizing comes first:

- **Stop root-causing and quarantine when a flake is blocking everyone.** If one nondeterministic test is turning the whole pipeline red and eroding trust in the suite, the immediate move is to quarantine it — pull it out of the blocking gate under an explicit, tracked marker — so the team's red bar means something again. This is mitigate-first: the flake still has to be fixed, but not while it holds the whole team hostage. The discipline is that quarantine is a loan, not a write-off — it comes with a ticket and a deadline, or it becomes permanent rot (see [L10](./lessons/L10-owning-the-teams-test-practice.md)).

- **Stop refactoring and revert to green when you're stuck red.** If you've been red for more than a few minutes trying to make a change work, stop. Revert to the last green state and re-approach in smaller steps. Grinding while red — changing structure and behavior at once — is exactly the state where you can't tell which move broke things (see [L04](./lessons/L04-refactoring-under-green.md)). Green is the stable ground you retreat to; getting back to it *is* the stabilization.

- **Preserve the evidence while you stabilize.** When you quarantine a flake, capture the failing output — the seed, the timing, the order, the stack — into the tracking ticket *before* you make the red go away, because a flake you can't reproduce later is a flake you can't fix. When you revert to green, keep the failing attempt on a branch or in a stash rather than discarding it, so the reproduction survives the retreat. The mitigation must never destroy the only copy of the bug.

- **Know that the north star is confidence and changeability, not a green bar.** The point of all this is a suite you can trust and code you can change without fear — not ritual purity and not a coverage number (see [L10](./lessons/L10-owning-the-teams-test-practice.md)). A staff engineer stabilizes when instability is costing the team more than the unfixed root cause is, and they say so out loud rather than debugging on principle while the team waits.

---

## See also

- [./tools.md](./tools.md) — the instruments referenced throughout: runner, doubles, coverage, mutation testing, fixtures
- [./concepts.md](./concepts.md) — the concepts ladder, including the failure modes named at each rung
- [../writing-good-tests/_index.md](../writing-good-tests/_index.md) — how to write tests that don't become the bugs above
- [../testing-strategy/_index.md](../testing-strategy/_index.md) — choosing the layer (unit/integration/e2e) that catches what mocks hide
- [../debugging/_index.md](../debugging/_index.md) — the general systematic-debugging discipline this playbook specializes
