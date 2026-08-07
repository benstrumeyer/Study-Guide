# Boundaries Under Change

> A boundary is a bet about what will change together. When requirements move and the boundary doesn't, you keep paying the cost and stop getting the benefit — and the fix is usually to undo the split, not to defend it.

**Tier:** Expert
**Lesson handle:** `boundaries-under-change`

## TL;DR

- A boundary that was correct on the day you drew it can become wrong without you doing anything — requirements move, the split stays put, and you're stuck paying rent on a decision the world already voted against.
- The worst state isn't "no boundary" or "good boundary" — it's a *stale* boundary, where you still pay every cost from [L01](./L01-cost-of-a-boundary.md) (the import edge, the indirection, the name to keep honest) and get none of the benefit that justified it.
- Four concrete symptoms to memorize, because they show up long before you consciously notice anything is wrong: pass-through props, a hook with five-plus arguments, a circular import, and the quiet one — you can't touch module A without also opening module B.
- Circular imports aren't a syntax problem, they're a boundary problem wearing a stack trace: two modules that were cut apart are still, in truth, one thing, and JS/TS module init order will eventually hand you `undefined` for it.
- Merging two modules back together is not admitting defeat. An existing split is *evidence that someone, at some point, thought it was a good idea* — nothing more binding than that.
- Ben's four screens unreachable from `App.tsx`, and the one-line `PerfectPhaseDetailScreen.tsx` importing a component that no longer exists, are boundaries that outlived the thing that used to call them. Nobody deleted the wall after the room behind it was demolished.
- This lesson is not "prefer merging." Churn has its own cost. Reverse a boundary because it's producing bugs or blocking a specific change you need to make — not because it merely offends you on aesthetic grounds.

## Intuition

Think about a load-bearing wall in a house you're renovating.

The wall was put up for a reason — maybe it held up the floor above, maybe it separated the kitchen from a room that used to be a nursery. Whoever built it had a fact about the house in mind. Ten years later the floor plan above has changed, the nursery is now a home office, and the wall is still there — except now it's not load-bearing anymore, it's just in the way. You still pay for it: it eats floor space, it blocks the light, you still have to walk around it every day. But it isn't holding anything up. The fact that justified it is gone, and the wall doesn't know that.

Software boundaries decay the same way, except worse, because nobody can *see* the wall. A module boundary is invisible until you try to change something and discover you can't move one file without moving three others, or the import graph refuses to resolve because two files each need something from the other. At that point the boundary isn't neutral — it's actively taxing you for a decision that used to be right.

The renovation instinct is the right one here too: you don't defend a wall because a contractor once had a reason to put it there. You ask whether the reason still holds. If it doesn't, you take the wall out — and that's not failure, that's the second half of the same competent renovation.

## What's actually happening

### The boundary was a hypothesis, and hypotheses expire

Every split you make — a hook pulled out of a screen, a service split off from a component, a shared utility factored out of two call sites — is a bet about the future: *these two things will change independently, and this shape will make that easier.* [L01](./L01-cost-of-a-boundary.md) already told you cost is certain and benefit is conditional. This lesson is about what happens after the condition stops holding.

Requirements don't announce that they've invalidated your bet. A boundary that was right in March can be wrong in September because:

- A feature that used to belong entirely in the child now needs something from the parent's context, so data starts flowing sideways.
- Two "clearly separate" concerns turn out to need to be updated in lockstep every single time (this is [L03](./L03-one-reason-to-change.md)'s "changes together" test, applied after the fact instead of before).
- The thing that used to call your module gets deleted, rewritten, or replaced, and nobody tells the module.

None of these show up as a compiler error. They show up as friction, and the friction has a small, memorizable vocabulary.

### The four symptoms

**1. Pass-through props.** A prop enters a component, is not used by that component, and exists solely to be handed to a grandchild. One layer of pass-through is sometimes fine — React's composition model expects some of it. But when you find `onPhaseSelect`, `videoRef`, and `isRecording` all threading through a component that reads none of them, that component is sitting in the wrong position on the tree. The boundary between "owns this state" and "renders with this state" has drifted away from the actual component hierarchy. The fix usually isn't a new abstraction — it's moving the component, or lifting the state to where it's actually consumed, so the prop travels one hop instead of three.

**2. The five-argument hook.** A hook that takes `(videoRef, phaseState, onSave, currentTime, isPaused)` isn't badly named, it's *badly scoped*. A hook signature is an interface, and an interface with five unrelated positional parameters is telling you the hook doesn't own enough state to be self-contained — it's a bag of glue code standing between two things that actually want to talk to each other directly. Compare this to `usePhaseMarking.ts` in Ben's codebase (133 lines) — a hook that owns its own state and exposes a handful of *actions*, not five raw dependencies threaded in from outside. When a hook's argument list grows every time a caller needs one more thing, the hook is being asked to mediate a relationship it doesn't actually own.

**3. Circular imports.** This is the sharpest symptom because JavaScript and TypeScript will not stop you at the boundary — they'll let you write the cycle, and then hand you a bug at runtime. Say `services/poseAnalysisService.ts` imports a type from `services/frameExtractionService.ts`, and `frameExtractionService.ts` imports a constant from `poseAnalysisService.ts`:

```ts
// frameExtractionService.ts
import { DEFAULT_CONFIDENCE_THRESHOLD } from './poseAnalysisService';

export const frameCache = new Map<string, ExtractedFrame>();

export function extractFrame(videoUri: string, timestamp: number) {
  // uses DEFAULT_CONFIDENCE_THRESHOLD to decide whether to re-extract
}
```

```ts
// poseAnalysisService.ts
import { frameCache } from './frameExtractionService';

export const DEFAULT_CONFIDENCE_THRESHOLD = 0.6;

export function analyzePose(frameId: string) {
  return frameCache.get(frameId); // may be undefined — not because the frame is missing,
                                   // but because module init hadn't finished when this ran
}
```

Depending on which file gets imported first by the module graph, one of these two exported bindings can be `undefined` at the moment the *other* module's top-level code runs — because ES module (and CommonJS) circular resolution returns a partially-initialized module object. You'll see `DEFAULT_CONFIDENCE_THRESHOLD is undefined` in a stack trace and go looking for a null check, when the actual defect is upstream: **these two files were cut from one thing, and the cut line was in the wrong place.** The fix is never "add an optional chain here" — it's "merge these back, or extract the one shared piece (the threshold constant, or the cache) into a third module that both of you import and neither of you writes to."

**4. Never changing A without opening B.** This is the quiet one because it produces no error, no lint warning, no stack trace — just a pattern in your own behavior that you have to notice on purpose. If every time you touch `VideoCoachScreen.tsx` you also open `usePhaseMarking.ts`, and every time you touch `usePhaseMarking.ts` you also open `VideoCoachScreen.tsx`, the boundary between them isn't doing its job. It's the runtime version of [L03](./L03-one-reason-to-change.md)'s git-log audit — except you don't need history for it, you can catch it live, in the moment you reach for the second file.

```mermaid
flowchart LR
    subgraph Healthy["Healthy boundary"]
        A1[Module A] -.->|"stable, narrow interface"| B1[Module B]
    end
    subgraph Eroded["Eroded boundary"]
        A2[Module A] <-->|"bidirectional, growing surface"| B2[Module B]
        A2 -.->|"every edit to A"| B2
        B2 -.->|"forces an edit to B"| A2
    end
```
*A healthy boundary has traffic in one direction across a narrow interface; an eroded one has traffic both ways, growing.*

### Why merging back is not defeat

There's a reflex to treat an existing split as sunk authority — someone designed it, so reversing it feels like criticizing that person's judgment (even when that person is you, six months ago). Resist this. An existing boundary is evidence of exactly one thing: *at the time it was drawn, someone believed it would pay for itself.* That's not a verdict, it's a hypothesis with a timestamp. Code review, PRs, and design docs get archived as artifacts of intent — they were never meant to be permanent proof that a shape must stay.

Concretely: if `usePhaseMarking.ts` and `useContextCollection.ts` — currently two clean hooks — started needing to read each other's state on every call, the correct move is not to invent a shared context provider to route data between them. It's to ask whether they're actually one hook now, and if so, merge them, then re-split later if the reasons that justified separating them originally return. Merging is reversible in exactly the way splitting was: you can always split again once there's a second real caller (see [L07](./L07-premature-abstraction.md)) or a real seam to test (see [L06](./L06-extract-for-a-seam.md)).

### Ben's screens: boundaries that outlived their caller

Four screens in Ben's app are unreachable from `App.tsx` — dead code, not deleted. And `PerfectPhaseDetailScreen.tsx` is a single line, importing a component that doesn't exist:

```ts
// PerfectPhaseDetailScreen.tsx — the entire file
import { PerfectPhaseDetail } from '../components/PerfectPhaseDetail';
```

This isn't a bug in the sense of "wrong logic." It's a boundary that used to have two live ends — a navigator that routed to this screen, and a component this screen rendered — and one end (the navigator route) was removed while the other end (the file) stayed behind. The file is a wall left standing after the room it enclosed was torn out. It costs exactly what [L01](./L01-cost-of-a-boundary.md) said every boundary costs: an import-graph edge (to a component that isn't there, so it's actually a *broken* edge), a name someone has to reason about ("wait, is this screen used?"), and two halves that have now drifted so far apart one of them doesn't compile.

The lesson these four files teach isn't "delete dead code" (that's a hygiene lesson, and it's real, but it's smaller than this one). The lesson is: **a boundary's validity is tied to both things it connects, and when either end changes, the boundary needs to be re-evaluated, not left to fossilize.** Nobody re-evaluated these when the router changed. That's the actual failure — not the dead file, the missing check-in.

### Merging back, concretely

Say `VideoCoachScreen.tsx` and a hypothetical `useCameraLifecycle.ts` have drifted into the "never change one without opening the other" pattern — the hook was extracted early (correctly, per [L08](./L08-god-component.md)'s ordering: pure rules, then hooks, then presentation) but camera lifecycle and phase-marking state turned out to be more entangled than expected, so every camera-lifecycle change now needs a phase-marking read, and vice versa.

Before:

```ts
// useCameraLifecycle.ts
export function useCameraLifecycle(
  isRecording: boolean,
  currentPhase: Phase | null,
  onPhaseComplete: (phase: Phase) => void,
  cameraRef: RefObject<Camera>,
  recordingStartTime: number | null,
) {
  // five arguments, three of which belong to phase-marking, not the camera
}
```

After — merge the phase-aware parts back into the screen (or into `usePhaseMarking`, wherever the state actually lives now), and leave `useCameraLifecycle` owning only what a camera needs to own:

```ts
// useCameraLifecycle.ts
export function useCameraLifecycle(cameraRef: RefObject<Camera>) {
  // owns camera start/stop/permissions — nothing about phases
}
```

```ts
// VideoCoachScreen.tsx
const camera = useCameraLifecycle(cameraRef);
const phaseMarking = usePhaseMarking(camera.isRecording, camera.recordingStartTime);
```

The five-argument hook is gone not because you added an abstraction, but because you removed one — you let the camera hook own only camera concerns, and let the screen do the composing that the hook was doing badly.

## The workflow (copy this)

1. **Watch for the four symptoms as you work**, not on a schedule. Pass-through props, a hook signature that's grown a parameter every few weeks, a circular-import error, or noticing you opened a second file you didn't plan to touch.
2. **When you see one, ask what changed** — not "was this always bad," but "what requirement moved that made this boundary stop fitting." If nothing changed and it was always awkward, that's a different lesson ([L02](./L02-naming-is-the-test.md), [L08](./L08-god-component.md)); this lesson is specifically about drift.
3. **Check whether both ends of the boundary still exist and still agree on the contract.** For a circular import: which module actually owns the shared thing? Extract it to a third file, or pick a direction and make one side own it. For a dead-caller boundary (Ben's four screens): does anything still call this? If not, the boundary isn't wrong, it's orphaned — delete the callee, don't "fix" it.
4. **Merge before you redesign.** The cheapest reversal is collapsing the two pieces back into one file and seeing what falls out. Don't reach for a new intermediate abstraction (a context, a mediator, an event bus) to patch a boundary that's fighting you — that adds a fifth thing to maintain on top of the two that already don't fit.
5. **Re-split later only when a new, specific reason appears** — a second real caller, a seam you need for a test, a concern that's grown enough lines to be its own story. Don't pre-emptively re-draw the same line "to be safe."
6. **If you decide to leave the boundary as-is, say why**, even just to yourself in a commit message: "leaving `useCameraLifecycle` five-argument for now, splitting further would require redesigning phase state too, not doing that today." That sentence is what turns "I didn't get to it" into "I made a call."

## When this is wrong

Churn has a cost too, and this lesson can be misused to justify reversing every boundary that merely feels inelegant.

- **Don't reverse a split just because it's imperfect.** A hook with four arguments that's stable, well-named, and hasn't grown in three months is not a five-argument hook in training — it might just be a hook that legitimately needs four things. The symptom is *growth and friction*, not argument count in isolation.
- **Don't merge modules mid-feature just because you noticed drift.** If you're three days into a deadline and you spot a stale boundary that isn't currently causing a bug, write it down and come back — reversing structure under time pressure produces the same "locally correct, globally wrong" accretion that created [L08](./L08-god-component.md)'s god component in the first place, just in the merge direction.
- **A circular import that TypeScript resolves cleanly and that never manifests as runtime `undefined`** (e.g., two files that only import *types*, which get erased before runtime) is a lint annoyance, not this lesson's failure mode. Don't spend an afternoon untangling something that was never going to break.
- **If the "quiet symptom" — never changing A without B — is because A and B are legitimately one concern that you split for file-length reasons alone**, the fix might not be "merge back" so much as "admit they were never two things," which is a slightly different diagnosis (closer to [L02](./L02-naming-is-the-test.md): you found a line range, not a boundary) but the remedy converges on the same action.
- **Reverse what's actually producing bugs or blocking a change you need to make right now** — not every boundary you'd draw differently in hindsight. Hindsight is not evidence of decay; recurring friction is.

## Produce the artifact

Pick one file pair in Ben's codebase (or any codebase you're in) where you already suspect drift — a good candidate is anything between `VideoCoachScreen.tsx` and one of its extracted hooks, or the `frameExtractionService.ts` / `poseAnalysisService.ts` pair, given they already share a caching pattern per [L07](./L07-premature-abstraction.md).

1. Open both files side by side.
2. For one week (or retroactively, via `git log -p` on both files), note every commit that touched *both* files in the same change.
3. For each such commit, write one line: what changed, and which file it "really" belonged to.
4. If more than half the joint commits say "really belonged to the same file," that's your evidence — draft the merge (even just in a scratch branch) and see how much of the plumbing between them disappears.
5. If the joint commits are actually unrelated reasons (one is a bug fix, one is a feature), the boundary is probably fine and you've got coincidental co-location, not decay — leave it.

## Pitfalls

- **Treating a circular-import fix as "add `// eslint-disable` and move on."** The lint rule is reporting a real structural fact. Silencing it doesn't remove the module-init-order hazard, it just hides the warning that would have told a teammate about it.
- **Fixing the symptom instead of the boundary.** Adding an optional-chain (`frameCache?.get(frameId)`) around the circular-import `undefined` makes the crash go away without fixing the reason it can be `undefined` — the next refactor re-triggers it in a new place.
- **Confusing "this boundary is old" with "this boundary is stale."** Age isn't the signal. A ten-year-old boundary that nobody's had a reason to reconsider because nothing around it changed is fine. Staleness is about the *world moving and the split not moving with it*, not about elapsed time.
- **Deleting the dead screen without checking why it went dead.** `PerfectPhaseDetailScreen.tsx` importing a nonexistent component might mean "this feature was cut," in which case delete the screen and its route. It might instead mean "this component was renamed and one caller was missed," in which case the fix is a one-line import path, not a deletion. Check before you act — the two failure modes look identical from the stack trace alone.
- **Re-splitting immediately after merging, out of anxiety.** If you merge two files and it feels good for a week, don't second-guess it back apart preemptively. Wait for the next real reason.

## Common misconception

> "If I made a boundary once, un-making it is admitting I was wrong."

No — it's admitting the *world* changed, which it does constantly and without asking permission. The engineers worth learning from reverse decisions in both directions regularly, and treat each reversal as evidence the codebase is being actively maintained, not evidence of a mistake. The actual mistake is the boundary nobody re-checks — like a screen still wired into a route table years after the feature was cut.

> "A five-argument hook just needs better types (an options object)."

An options object hides the count, it doesn't reduce the coupling. `useCameraLifecycle({ isRecording, currentPhase, onPhaseComplete, cameraRef, recordingStartTime })` has exactly the same five-way dependency as the positional version — you've made the call site tidier and the actual problem (the hook doesn't own enough to stand alone) completely invisible to the next person who has to add a sixth thing.

## Check yourself

<details><summary>You find a circular import between two service files. What's your first diagnostic question?</summary>

Not "how do I break the cycle" — first ask "what's the one thing both files need, and which of them should actually own it?" Usually one file is importing something that conceptually belongs to a third, smaller module (a constant, a type, a cache) that neither original file should own alone. Extract that piece first; the cycle usually resolves itself once the shared thing has its own home.

</details>

<details><summary>A teammate says "this hook takes six arguments, let's wrap them in a config object." What's the risk in doing only that?</summary>

You reduce the visual noise at the call site without reducing the coupling. The hook still depends on six independent things owned elsewhere; the object just launders that fact past a code reviewer's eye. If the goal is to actually fix the boundary, the object needs to be a smaller number of things the hook could plausibly own itself — not a stapled-together description of everything it currently touches.

</details>

<details><summary>You notice you've opened `VideoCoachScreen.tsx` and `usePhaseMarking.ts` together for the last four PRs. Is that proof the boundary is wrong?</summary>

It's strong evidence, not proof — check what each of those four changes actually was. If all four were "add a new phase type, which needed a new case in the screen's render and a new state value in the hook," that's real coupling: the boundary should probably move or merge. If the four changes were coincidentally unrelated (a styling tweak in the screen, a bug fix in the hook, twice each, by chance), it's noise. The tell from [L03](./L03-one-reason-to-change.md) applies here too — bucket by *why*, not by *which files*.

</details>

<details><summary>Why is a dead, unreachable screen file a "boundary" problem rather than just dead code?</summary>

Because the file itself might be fine — the defect is that nothing re-evaluated the boundary between "router" and "screen" when the router changed. Treating it as pure hygiene (just delete it) fixes the symptom but not the process gap: nobody has a habit of checking, when a route disappears, whether its screen and any hooks/services it uniquely used should go with it. The fix worth internalizing is the check, not just the deletion.

</details>

<details><summary>Your linter allows the circular import (types-only, erased at compile time). Do you still need to fix it?</summary>

Not urgently. A type-only cycle can't produce the runtime `undefined` failure this lesson describes, because there's no value binding involved at module-init time — TypeScript strips it before anything runs. It's worth a mental note (it can turn into a value-level cycle later if someone adds a runtime export to either file), but it's not the emergency a value-level cycle is.

</details>

<details><summary>When is reversing a boundary itself a mistake?</summary>

When the churn costs more than the drift did — reversing mid-deadline, reversing something that isn't currently causing a bug or blocking a change, or reversing purely because it looks inelegant in hindsight rather than because it's measurably fighting you. The bar is "producing bugs or blocking a change," not "I'd draw it differently today."

</details>

## Terms used

See [../dictionary.md](../dictionary.md) for: boundary, coupling, seam, module-init order, circular import, pass-through props.

## Going deeper

- [L01 — A Boundary Is Not Free](./L01-cost-of-a-boundary.md) — the cost side of the ledger this lesson is closing out.
- [L03 — One Reason to Change](./L03-one-reason-to-change.md) — the "changes together" audit, applied here after the fact instead of at design time.
- [L07 — Premature Abstraction](./L07-premature-abstraction.md) — the sibling failure mode: a boundary that was wrong from the start, not one that decayed.
- [L08 — The God Component](./L08-god-component.md) — the split-in-order recipe this lesson's merge-back sometimes has to partially undo.
- [L10 — Designing for a Team](./L10-designing-for-a-team.md) — what it costs a team, not just you, when stale boundaries aren't re-checked.
- [../../refactoring/_index.md](../../refactoring/_index.md) — the general discipline of reversible structural change, of which boundary reversal is one instance.
- [../../debugging/_index.md](../../debugging/_index.md) — for the circular-import-as-runtime-bug case specifically: treating a structural defect as a debugging problem first, then a design problem.
