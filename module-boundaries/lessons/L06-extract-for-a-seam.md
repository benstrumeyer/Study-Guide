# Extract for a Seam

> The most defensible reason to pull code out of a file is that doing so gives you a second, on-demand caller — a test — and the shape of the test tells you where the cut actually goes.

**Tier:** Intermediate
**Lesson handle:** module-boundaries/L06-extract-for-a-seam

## TL;DR

- A test is not "proof you care about quality" — it is a second caller, available right now, on demand, that doesn't require the rest of the app to be running.
- If you can't write that second caller without dragging in five mocks, the mocks are not a testing problem, they're a boundary problem: each mock names something the logic doesn't conceptually need but is structurally stuck to.
- The causal order matters: you don't extract a module and then discover you can test it. You want the test, reach for it, and the resistance you feel *is* the seam — extract along the line the resistance draws.
- This works for rules — ordering logic, validation, state machines, "can this transition happen" questions. It works badly for glue and orchestration, which exist to coordinate side effects, not to compute answers.
- The failure mode is real and common: shattering one cohesive piece of UI into a dozen pure functions that each pass a unit test and, assembled, still don't behave correctly, because the bug was never in any one function — it was in how they compose.
- Ben's own code has the clean instance of this already done for him, half by accident: `usePhaseMarking.ts` sits at 133 lines next to a 1,678-line screen precisely because someone (him) needed to reason about phase-marking logic without the camera and playback noise around it.

## Intuition

Picture a long hallway of one continuous room — no doors, just paint changes on the wall marking "kitchen," "living room," "office." You can walk from the stove to your desk without opening anything, which feels efficient right up until you want to renovate just the kitchen. Now every contractor has to walk through your living room to get there, and every plumbing test means turning off water to the whole house.

A test is a doorway you install *before* you need it for renovation — you install it because you want to stand in just the kitchen and turn the faucet on without the rest of the house reacting. The moment you try to install that doorway and find the wall is load-bearing — pipes, wiring, and ductwork all crossing the same six feet — you've learned something you didn't know from staring at the paint. That resistance is information. It's telling you where the actual room boundary is, which may not be where the paint changed.

This is different from "adding tests to existing code" as a chore. You're not testing to catch regressions in code you already trust the shape of. You're testing *in order to find the shape* — the test is a probe, and where it snags is data.

## What's actually happening

### A test is a caller, and callers are how you discover coupling

Every function or component has exactly one caller in a working app: whatever invokes it in the real control flow. That's usually not enough to tell you anything about its boundary — of course `VideoCoachScreen` gets called by React Navigation with real props; that tells you nothing about which of its internals are separable.

A test is a *second* caller, with different needs. It wants to invoke the same logic without:
- a running camera
- a real filesystem
- a phase-marking session already in progress
- twelve other pieces of screen state

To write that second caller, you have to answer a very concrete question: what does this logic actually need to run? Not "what's currently accessible from this scope" — what does it *need*. Those two things drift apart quietly inside a large file, because "currently accessible" is free and "what it needs" requires you to think.

Say `VideoCoachScreen.tsx` has logic buried in it that decides whether the user is allowed to mark the current phase — something like: not already marking, has a valid rep count, hasn't already marked this phase in this rep, camera is actually recording. As long as this logic lives inline in the screen, it reads all of those off screen-scoped state and props, and it's untestable except by driving the whole screen.

### Worked example: `canMarkPhase`

Here's the shape of what's likely tangled into `VideoCoachScreen.tsx` today — reconstructed from what a "can the user tap this button" gate for phase marking looks like when it lives inline:

```tsx
// Inside VideoCoachScreen.tsx, buried in the render body or an inline handler
function handleMarkPhasePress() {
  if (isMarking) return;
  if (currentRep == null || currentRep < 1) return;
  if (markedPhasesForRep.includes(activePhase)) return;
  if (!cameraRef.current?.isRecording) return;
  if (activePhase === 'setup' && !hasCalibrated) return;

  setMarkedPhasesForRep((prev) => [...prev, activePhase]);
  recordPhaseTimestamp(activePhase, Date.now());
}
```

To test "does calibration gate the setup phase correctly," you'd need `cameraRef`, `isMarking`, `currentRep`, `markedPhasesForRep`, `hasCalibrated`, and `activePhase` all live and coherent, plus a rendered screen to call the handler on. That's not a unit test, that's an integration test wearing a unit test's clothes — and it's slow and brittle for a question that's actually pure logic.

Pull the *decision* out, leaving the *plumbing* behind:

```ts
// rules/canMarkPhase.ts
export interface PhaseMarkingState {
  isMarking: boolean;
  currentRep: number | null;
  markedPhasesForRep: Phase[];
  isCameraRecording: boolean;
  hasCalibrated: boolean;
}

export function canMarkPhase(state: PhaseMarkingState, phase: Phase): boolean {
  if (state.isMarking) return false;
  if (state.currentRep == null || state.currentRep < 1) return false;
  if (state.markedPhasesForRep.includes(phase)) return false;
  if (!state.isCameraRecording) return false;
  if (phase === 'setup' && !state.hasCalibrated) return false;
  return true;
}
```

```ts
// rules/canMarkPhase.test.ts
describe('canMarkPhase', () => {
  const base: PhaseMarkingState = {
    isMarking: false,
    currentRep: 1,
    markedPhasesForRep: [],
    isCameraRecording: true,
    hasCalibrated: true,
  };

  it('blocks setup phase before calibration', () => {
    expect(canMarkPhase({ ...base, hasCalibrated: false }, 'setup')).toBe(false);
  });

  it('allows a non-setup phase before calibration', () => {
    expect(canMarkPhase({ ...base, hasCalibrated: false }, 'catch')).toBe(true);
  });

  it('blocks re-marking the same phase twice in a rep', () => {
    expect(canMarkPhase({ ...base, markedPhasesForRep: ['catch'] }, 'catch')).toBe(false);
  });
});
```

Notice what happened to the call site:

```tsx
// Back in VideoCoachScreen.tsx
function handleMarkPhasePress() {
  const state: PhaseMarkingState = {
    isMarking,
    currentRep,
    markedPhasesForRep,
    isCameraRecording: cameraRef.current?.isRecording ?? false,
    hasCalibrated,
  };
  if (!canMarkPhase(state, activePhase)) return;

  setMarkedPhasesForRep((prev) => [...prev, activePhase]);
  recordPhaseTimestamp(activePhase, Date.now());
}
```

The screen still owns the state and still does the plumbing — reading refs, calling setters, recording timestamps. What moved out is the *decision*, and the decision is what needed the test. Nothing here required a hook, a new file layer, or a redesign of the screen. It required one function whose argument list is exactly what the decision needs, no more.

### The mock list is a coupling map

If, trying to write that test, you find yourself needing to mock `cameraRef.current`, a navigation object, a Redux store, and an async storage call just to check "does calibration gate setup" — stop and read that list as data. Each entry is a dependency the *logic* doesn't conceptually need but the *code* structurally requires, because it was written inline against whatever was in scope rather than against what the question demands.

This is the diagnostic value of TDD applied backward onto existing code: you don't have to believe in test-first development as a religion to use "trying to write the test is hard" as a boundary-finding tool. The friction of mocking is proportional to how much irrelevant machinery got tangled into the decision.

Compare this to `poseAnalysisService`, which already has a natural seam because it was built as a service from the start: its retry-with-backoff logic can be tested by injecting a network call that fails N times, because the module was designed with "the network call" as a passed-in dependency rather than an ambiently-reached-for global. Nobody had to *extract* a seam there — it was placed at construction time. `canMarkPhase` is the same idea applied after the fact: after noticing the file grew a decision buried in ambient state, you give that decision its own argument list.

### Causation, not correlation

The order matters and is easy to get backward. The move is:

1. You want to test something specific — "does the app correctly refuse a duplicate phase mark."
2. You try to write that test against the current code.
3. You hit resistance — you can't isolate the behavior without dragging in unrelated state.
4. The *shape of that resistance* — which arguments you kept needing — tells you the argument list of the extracted function.
5. You extract exactly that, no more.

If you instead extract first ("this looks like it should be its own module") and then write a test to justify it, you'll often extract along the wrong line — usually along a *visual* seam (a comment block, a blank line, a `// --- phase marking ---` header) rather than a *dependency* seam. The visual seam and the dependency seam frequently don't match, and only trying to write the second caller forces them into alignment, because the test doesn't care about your comments — it only cares about the function signature you're forced to give it.

### Why "rules" specifically, and not glue

This lesson's evidence lives in a specific category: ordering logic, validation, state machines, eligibility checks — code whose job is to answer a question given a state, with no side effects. `canMarkPhase` is exactly this shape: `(state, input) => boolean`. So is a state-machine transition function (`(currentState, event) => nextState`), a validator (`(formValues) => Errors`), or a sort/priority comparator.

Glue code — the code that reads a ref, calls a setter, calls `recordPhaseTimestamp`, navigates somewhere — is not a good extraction target under this lesson's reasoning, because a test of glue is mostly a test that you called things in the right order, which a type checker and a careful read already cover reasonably well, and which an integration test covers better than a pile of mocks ever will. Don't apply "extract for a seam" to glue; save it for the part of the file that's actually making a decision.

```mermaid
flowchart LR
    subgraph before["Before: decision buried in the screen"]
        A["VideoCoachScreen.tsx"] --> B["reads: isMarking, currentRep,\nmarkedPhasesForRep, cameraRef,\nhasCalibrated"]
        B --> C["decides: can mark?"]
        C --> D["does: setState, recordPhaseTimestamp"]
    end
```

```mermaid
flowchart LR
    subgraph after["After: decision has its own argument list"]
        E["VideoCoachScreen.tsx\n(assembles state, does I/O)"] -->|"PhaseMarkingState"| F["canMarkPhase.ts\n(pure decision)"]
        F -->|"boolean"| E
        G["canMarkPhase.test.ts\n(second caller)"] --> F
    end
```
*The screen still does the plumbing; the decision gets a name, an argument list, and a second caller.*

## The workflow (copy this)

1. **Name the question, not the file.** Not "let's extract phase-marking stuff" — "I want to know: does this specific input pass the gate." A vague extraction target produces a vague seam.
2. **Write the test first, against the code as it is, even knowing it won't compile or will need absurd mocks.** The absurdity is the data point. Let it fail loudly on "I need X to construct this."
3. **List every mock or setup line the test needed.** This list is the candidate argument list for the extracted function — not a wish list, an observed one.
4. **Extract the smallest function whose signature is exactly that list.** Resist the urge to fold in one more thing "while you're in there." The signature you were forced into by the test is the honest one; don't decorate it.
5. **Move the call site to assemble the argument object and call the pure function**, leaving all the plumbing (refs, setters, side effects) where it was.
6. **Run the original integration path once** (tap the button in the running app, or run the existing screen-level test if one exists) to confirm the extraction didn't change behavior — the pure function should produce the same answer the inline code did.
7. **If the mock list didn't shrink to something reasonable, stop.** That's a sign the logic isn't actually separable yet — there's a second decision tangled with the first one, and you need to find and name that one too before extracting anything (see [L08](./L08-god-component.md) on finding real seams by graphing state against effects).

## When this is wrong

This reasoning has a specific, well-known failure mode: **death by a thousand pure functions**. It happens when someone takes a genuinely cohesive piece of UI or interaction — a form, a wizard step, a drag gesture — and, in the name of testability, carves it into eight tiny pure functions, each unit-tested and green, none of which means anything on its own, and whose *composition* is where the actual bug always was.

Concretely: if a bug in phase marking turns out to be "the calibration check runs before the camera ref is attached, so the very first frame always fails the gate regardless of what `canMarkPhase` returns," no amount of unit-testing `canMarkPhase` in isolation will ever catch it, because the function is correct — the *sequencing* around it is wrong. That's an integration bug, and an integration test (render the screen, simulate camera-ready, tap the button, assert the phase got marked) catches it in one shot where twelve unit tests would all stay green while production stayed broken.

The tell that you've over-applied this lesson: you have a directory of extracted "rules" modules, each with its own test file, and you still can't answer "does phase marking actually work end to end" without running the app. If the unit tests all pass and you still don't trust the feature, you extracted the wrong thing, or you extracted correctly but stopped testing one level too low. The fix isn't to delete the unit tests — `canMarkPhase` genuinely benefits from one, because "which combination of five booleans returns true" is exactly the kind of case-explosion a unit test handles cheaply. The fix is to also keep (or add) one integration-level test that exercises the composition, and to stop looking for more functions to extract once the remaining code is glue.

The other honest limit: don't apply this to code that has no interesting cases. A function with one branch and no edge cases doesn't need a seam; a test for it would just restate the function. Extract for a seam when the *decision* has combinatorics worth pinning down — multiple booleans, an ordering dependency, a state machine with more than two states — not because "everything should be tested."

## Produce the artifact

If you have access to `VideoCoachScreen.tsx`:

1. Find the phase-marking gate condition — the `if` chain (or equivalent) that decides whether a mark is allowed right now. It's likely inline in a handler, possibly spread across more than one `if` block.
2. Try to write a test for just the calibration-gates-setup case, using the code as it stands. Notice exactly what you have to fake to make it run.
3. Create `rules/canMarkPhase.ts` (or colocate it next to `usePhaseMarking.ts` if that reads better in your folder structure — see [L05](./L05-colocation.md)) with a signature built from the mock list you just produced, not from guessing.
4. Move the call site to build the state object and call the new function; leave `setMarkedPhasesForRep` and `recordPhaseTimestamp` exactly where they are.
5. Write 3-5 case tests against `canMarkPhase` covering the actual boolean combinations that matter (already-marking, already-marked-this-phase, uncalibrated-setup, camera-not-recording).
6. Confirm the button still behaves correctly in the running app for at least the calibration case.

## Pitfalls

- **Extracting the whole handler, side effects included.** If `setMarkedPhasesForRep` and `recordPhaseTimestamp` come along for the ride, you've moved glue, not a decision — and now you need a mock for state setters in your "pure function" test, which defeats the purpose.
- **Widening the argument to "just pass the whole screen state object."** This looks like it satisfies "give it what it needs" but actually re-introduces every irrelevant field, because now the function's real dependencies are hidden inside a big object instead of named in a signature. The signature should be a deliberate, small interface (`PhaseMarkingState`), not `Pick<ScreenState, ...>` grabbing everything on hand.
- **Testing implementation details instead of the question.** A test that asserts "the function checks `isMarking` before `currentRep`" instead of "the function returns false when already marking" is coupled to order-of-checks, not to behavior, and will break on refactors that shouldn't matter.
- **Treating a green test suite as proof the extraction was worth it.** The value was in what the *attempt* to test told you about coupling. If the test passed trivially on the first try with no mocking friction at all, the code probably didn't need extracting in the first place — you may have found a boundary that already existed.
- **Doing this to a two-line conditional.** A single `if (isMarking) return;` guard doesn't have combinatorics worth pinning to a rules module. Save the ceremony for decisions with real branching.

## Common misconception

> "I should write tests for VideoCoachScreen to improve coverage, and that will show me what to extract."

Backward. Testing the screen as a whole (rendering it, mocking the camera, simulating taps) is a legitimate and useful integration test, but it won't tell you anything about internal boundaries — a screen-level test can pass with `canMarkPhase` fully tangled into the handler. The seam-finding value comes specifically from trying to test the *smallest plausible unit* and feeling where it snags, not from testing the biggest unit and getting green.

> "More extracted functions means more testable code means better code."

A pile of pure functions that each pass in isolation but whose composition has never been exercised is often worse than one longer function you can read top to bottom, because the bug moved from "visible in one place" to "invisible in the gaps between five places." Extraction earns its keep when the extracted piece has decision complexity worth isolating — not as a default posture toward all code.

## Check yourself

<details><summary>You're trying to test a discount-calculation function buried in a checkout component, and you need to mock a router, a cart context, and an analytics client to get it to run. What does that tell you?</summary>

The router, cart context, and analytics client are not conceptually part of "calculate the discount" — they're structurally attached because the calculation was written inline against whatever the component had in scope. That mock list is your candidate argument list in reverse: it tells you the calculation should take something like `(cartItems, discountRules, membershipTier)` as arguments, with none of router/context/analytics anywhere near it. Extract a pure `calculateDiscount(cartItems, rules, tier)` and let the component supply those values from its own context.

</details>

<details><summary>Why is causation ("you wanted the test, the test showed you the line") emphasized over just "extract cohesive-looking code"?</summary>

Because "looks cohesive" is a judgment made from the outside, based on proximity and visual grouping (comments, blank lines, similar naming), and it frequently doesn't match where the actual data dependencies run. Trying to write a second caller forces you to be honest about what the code needs versus what's merely nearby, because a compiler or test runner won't accept "this feels related" as an argument — it needs actual values. The resistance you hit is real, structural information; a visual read of "this looks like a chunk" is a guess.

</details>

<details><summary>Give an example of logic where extracting for a seam is clearly the wrong move, and say what test would catch the bug that unit tests would miss.</summary>

A multi-step onboarding wizard where step 3 depends on data collected in step 1 and step 2 being present in a specific shape by the time step 3 renders. Carving each step's render logic into isolated pure functions and unit-testing each in isolation will pass every test while missing a bug where step 2 writes its data under the wrong key, so step 3 silently receives `undefined`. Only a test that drives the wizard through steps 1→2→3 and asserts on step 3's rendered output (an integration test) catches that, because the bug lives in the handoff between units, not inside any one unit.

</details>

<details><summary>You extract a rules function, write its tests, and they all pass instantly with zero mocking needed. What might that mean?</summary>

It can mean two different things, and it's worth checking which: either the logic was already well-isolated (the seam already existed, you just gave it a name and a test — a fine outcome), or you extracted too shallow a slice and left the real coupling behind in the caller, meaning you haven't actually reduced anything, you've just added a small pure wrapper around code that's still tangled. Check by looking at how much the call site still has to assemble before it can call your function — if it still has to reach into five pieces of ambient state to build the argument object, the coupling didn't go away, it just moved one function up.

</details>

<details><summary>Your API design and data-model instincts are a named weak spot. How does "extract for a seam" bear on that?</summary>

A rules function's argument list *is* a small, forced data model — `PhaseMarkingState` above is a miniature API surface you were pressured into designing correctly because a test demanded a concrete shape instead of "whatever's in scope." Practicing this extraction repeatedly is practicing writing small, deliberate interfaces under pressure, which is the same muscle that's weak at the larger scale of API and data-model design — just exercised at a size small enough that a wrong shape costs you a five-minute rewrite instead of a migration.

</details>

## Terms used

- [Boundary](../dictionary.md) — the line drawn by an extraction; here, drawn by what a test needs.
- [Seam](../dictionary.md) — a point where behavior can be substituted or observed independently, per this lesson typically a function's argument list.
- [Coupling](../dictionary.md) — what a long mock list is measuring, indirectly.
- [Pure function](../dictionary.md) — a function whose output depends only on its arguments, with no side effects; the shape `canMarkPhase` was extracted into.
- [Glue code](../dictionary.md) — orchestration code that sequences side effects; a poor extraction target under this lesson.

## Going deeper

- [L05 — Colocation](./L05-colocation.md): once you've extracted `canMarkPhase`, where the resulting file should physically live.
- [L08 — The God Component](./L08-god-component.md): the systematic version of this — graphing all of a screen's state against its effects to find every seam at once, not just the one a single test surfaced.
- [L07 — Premature Abstraction](./L07-premature-abstraction.md): the opposite failure — extracting to share code with an imagined second consumer instead of extracting because a real test needed the seam.
- [../../testing-strategy/_index.md](../../testing-strategy/_index.md): where unit vs. integration tradeoffs get their own full treatment, including when integration tests are the better first investment.
- [../../writing-good-tests/_index.md](../../writing-good-tests/_index.md): more on reading a hard-to-write test as a design signal rather than a chore.
- [../../refactoring/_index.md](../../refactoring/_index.md): the general discipline of changing structure without changing behavior, which step 6 of the workflow above leans on.
