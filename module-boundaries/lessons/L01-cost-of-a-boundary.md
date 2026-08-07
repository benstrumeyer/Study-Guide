# A Boundary Is Not Free

> Every split you make is a bet: a certain, ongoing cost against a probable, conditional benefit — so "it's cleaner" is never enough to justify one.

**Tier:** Beginner
**Lesson handle:** `module-boundaries/L01-cost-of-a-boundary`

## TL;DR

- A module boundary is not a design flourish, it's a transaction. You pay four costs the moment you draw the line, whether or not the split turns out to be a good one.
- The costs are: an import-graph edge that didn't exist before, indirection for every future reader, a name that now has to stay honest, and two files that can drift out of sync.
- The benefit — testability, reuse, clarity — is *probable*, conditional on the split matching how the code actually changes. The cost is *certain*, paid on every read from now on.
- "It's cleaner" describes a feeling, not a benefit. If you can't name which of the real benefits (a second caller, a seam for a test, an independent release boundary) you're buying, you're paying the cost for nothing.
- Some splits are free-ish: `videoMetadataService`'s six pure functions can become named exports with zero downstream cost, because the class boundary was never buying anything.
- Some splits are wrong to make *early*: a file that's cheap to read today is a bad site for a boundary, even if it will eventually be a good one.
- Waiting is not laziness. A component that grows 200 lines a week compounds nonlinearly, and reaching 1,678 lines is what happens when nobody drew a line — but the fix for that is not "split everything on day one," it's "split when the cost of *not* splitting has visibly overtaken the cost of the boundary."
- Keep early splits small and reversible. You are not committing to an architecture, you're placing a bet you can still fold.

## Intuition

Think about splitting a shared apartment into two units. The moment you put up the wall, you've paid for the wall — materials, labor, the square footage it eats. That cost doesn't care whether the split turns out to be a good idea. You pay it whether the two units end up happily independent, or whether six months later you're constantly walking through the hallway between them because the kitchen is on one side and the good wifi is on the other.

A module boundary is the same trade. The wall is the import statement. The hallway is the indirection — every time someone wants to understand the whole picture, they now have to walk from one file to the other and hold both in their head. The lease that has to match reality is the name — `poseAnalysisService` promises something specific, and the promise has to stay true as the code evolves. And the two units drifting apart is real: nothing stops one side from silently outgrowing the assumptions the other side made about it.

None of this means don't split. Walls are often exactly right — you separate the loud roommate from the person trying to sleep, and the wall pays for itself immediately. The point is that the wall costs something *on day one*, and the payoff arrives later, if at all. Good engineers who split reflexively are paying for walls before they know whether they need one.

## What's actually happening

There's a mechanical account of what a boundary costs, independent of any specific example. Say what it is precisely, because "it's messier" is a vibe and vibes don't help you decide.

### Cost 1: An edge in the import graph

Every module boundary is an edge from one file to another. That edge is not neutral — it's a constraint. The importing file now can't be understood, tested, or changed without also understanding what it imports. If `VideoCoachScreen.tsx` imports a new `usePlaybackControls` hook, that hook is now load-bearing: change its return shape and you must also change the screen, in lockstep, forever (or until someone removes the edge).

This is true even for a "clean" extraction. The edge exists whether the split was well-judged or not. Compare:

```ts
// Before: one file, no edge
function VideoCoachScreen() {
  const [phase, setPhase] = useState<Phase>('setup');
  const canMark = phase !== 'setup' && phase !== 'complete';
  // ...
}
```

```ts
// After: two files, one new edge
// rules/phaseMarking.ts
export function canMarkPhase(phase: Phase): boolean {
  return phase !== 'setup' && phase !== 'complete';
}

// VideoCoachScreen.tsx
import { canMarkPhase } from './rules/phaseMarking';
const canMark = canMarkPhase(phase);
```

The second version is very likely better — it's testable in isolation, and `canMarkPhase` is exactly the kind of rule Lesson 6 says is worth extracting. But notice what you now owe: `phaseMarking.ts` has to exist, has to be found, has to be kept in sync with what "markable" means as the product changes. That's not a defect in the extraction. It's the toll, paid regardless of whether the extraction was worth it.

### Cost 2: Indirection when reading

A single file reads top to bottom. Two files require the reader to hold a mental stack: "I'm in the screen, it calls `canMarkPhase`, let me go look at what that does, now back to the screen." Every boundary you add is one more frame on that stack for anyone trying to understand a change, forever, for as long as the boundary exists.

This is not hypothetical friction — it's the reason "just add a wrapper" style codebases become miserable to onboard into. A junior engineer opening `VideoCoachScreen.tsx` and finding it calls `usePhaseMarking()`, which calls `canMarkPhase()`, which reads from a `PhaseContext`, which is populated by an effect three files away, is now doing archaeology to answer "why can't I mark this phase?" One file with the same logic inline is worse in some ways and strictly better in this one: nothing to go find.

### Cost 3: A name that has to stay honest

The moment you extract something, you have to name it, and that name becomes a promise. `usePhaseMarking` promises: this hook is about marking phases. If six months from now it also handles undo, redo, and a keyboard shortcut for skipping to the next phase, the name is now lying, and lying names are how codebases stop being navigable by grep. Lesson 2 goes deep on this — the point here is narrower: naming is not a one-time cost you pay at extraction and forget. It's an ongoing maintenance obligation. Every PR that touches the extracted module has to ask "does this still fit under the name," and most PRs don't ask, which is how `utils.ts` happens.

### Cost 4: Two halves that will drift

Two files that used to be one can now change independently — and independence is exactly what makes coupling problems invisible until they aren't. If `frameExtractionService` and `poseAnalysisService` (Ben's two cache-aside services) had been merged into one file, a change to the cache-key format would be an obvious, single-file diff. Split, that same change requires someone to remember both files exist and both need the update. Right now, in Ben's code, that discipline is holding — the two services use the same cache-aside shape independently without a shared base class (Lesson 7 covers why that's the right call, not a missed opportunity). But "holding today" is not "free forever." Drift is not a bug in module boundaries; it is the built-in tax on having two of anything instead of one.

### None of these costs are hypothetical, and none of them are optional

This is the part that's easy to skip past: you pay all four costs *even when the split is a good idea*. A good boundary doesn't avoid these costs, it just earns them back. The question a boundary decision has to answer is not "does this look cleaner" — it's "is the benefit I'm buying bigger than these four specific, certain, ongoing costs." If you can't name the benefit precisely, you have already lost the trade, because you're paying a certain cost against an undefined one.

### What "the benefit" actually has to look like

To make the cost/benefit comparison honest, the benefit side needs equal precision. Vague benefits:

- "It's cleaner" — cleaner by what measure? If you can't say, this isn't a benefit, it's an aesthetic preference, and aesthetics don't pay rent.
- "It might be reused later" — Lesson 7 (Premature Abstraction) is entirely about why "might" doesn't count. A hypothetical second caller is not a second caller.
- "It separates concerns" — true of almost any split you could imagine drawing anywhere. Not a reason to draw *this* line instead of a different one.

Real, chargeable benefits:

- "I can now unit test `canMarkPhase` without mounting the screen or mocking navigation." Concrete, immediate, checkable.
- "This hook has one caller today and a second real caller I'm adding in this same PR." A verified second consumer, not a projected one.
- "This file changes on a different cadence and by different people than the rest of the screen." (Lesson 3 gives you the actual technique — reading git history — for verifying this instead of guessing it.)
- "This logic needs to run outside React's render cycle." That's `PlaybackEngine.ts` — 1,086 lines that deliberately live outside React because a 60Hz rAF loop and React's render cadence are hostile to each other. That's not "cleaner," that's a hard technical constraint that only a boundary can satisfy.

Notice the pattern: real benefits are checkable *today*, on the code as it exists, not projected onto a future you're guessing at.

## The workflow (copy this)

1. **Before splitting, write the benefit down as a single sentence**, in the form "I am buying ___." If the sentence is "I am buying a cleaner-looking file," stop — that's not on the list above.
2. **Name the edge you're creating.** Which file will import which? Say it out loud. If you can't decide the direction of the arrow, you haven't found a boundary, you've found two things that are still one thing.
3. **Check whether the benefit is available *today***, not hypothetically. A test you can write right now against the extracted piece. A second caller that exists in this same change. A rendering conflict you can point at in the running app.
4. **If yes, make the cut small.** Extract exactly the thing the benefit needs — the rule, the pure function, the hook — and nothing adjacent "while you're in there."
5. **If the split turns out to be free** (nothing outside the module reaches into its internals, no state, no side effects tying it to its old home), take the cheapest version of the boundary. A class with no instance state doesn't need to be a class — collapse it to exports and stop paying for a fake lifecycle.
6. **If the benefit is speculative, don't cut. Note it and wait.** The code sitting un-split for another few weeks costs you nothing extra beyond what it already costs; a bad boundary costs you the four taxes above, indefinitely, for a benefit that may never arrive.

## When this is wrong

This lesson's bias — "resist splitting until the benefit is concrete" — is exactly backwards for a file that is actively metastasizing. If a component is gaining roughly 200 lines a week because three unrelated features keep landing in it, "wait for a concrete benefit" is how you get to 1,678 lines, because the growth compounds: every new feature has more existing state to reach into, more existing effects to coordinate with, more surface area for the "just add one more `useState`" move that's always locally cheapest (this is the mechanism Lesson 8, The God Component, covers in full). At that growth rate, disciplined patience is indistinguishable from procrastination, and by the time the pain is undeniable, the untangling job is much larger than it would have been at 400 lines.

The resolution isn't "ignore this lesson when the file is growing." It's: the growth rate itself is the concrete, checkable signal this lesson asks for. "This file has gained 600 lines in three weeks across four unrelated feature branches" is exactly as checkable as "I have a second caller today" — it's just a different kind of evidence. The mistake to avoid isn't splitting early; it's splitting on vibes instead of on a specific, nameable thing you can point at, whether that thing is a seam (a test you want to write) or a symptom (a growth curve you can chart from git log).

The corollary that keeps this from tipping into "just split everything eagerly, growth might happen": keep early, uncertain splits *small and reversible*. Extracting one pure function that you're not yet sure deserves its own file is a two-minute revert if you're wrong. Extracting a whole subsystem into a package with its own types and a public API is not — that's the kind of bet Lesson 9 (Boundaries Under Change) covers, where a split that outlives its justification becomes actively expensive to unwind. Early splits should be sized so that being wrong is cheap.

## Produce the artifact

Take `videoMetadataService` and convert it from a class-wrapped singleton to named exports. This is the cleanest case of "the boundary was buying nothing" you'll find in your own code — six pure functions, no instance state, wrapped in a singleton pattern that exists but does no work.

Before:

```ts
class VideoMetadataService {
  async getDuration(uri: string): Promise<number> {
    /* ... */
  }
  async getResolution(uri: string): Promise<{ width: number; height: number }> {
    /* ... */
  }
  // ...four more methods, none touching `this`
}

export const videoMetadataService = new VideoMetadataService();
```

After:

```ts
export async function getDuration(uri: string): Promise<number> {
  /* ... */
}

export async function getResolution(
  uri: string
): Promise<{ width: number; height: number }> {
  /* ... */
}
// ...four more, same bodies
```

Callers change from `videoMetadataService.getDuration(uri)` to `getDuration(uri)` (or `import * as videoMetadata from './videoMetadataService'` if you want to keep the namespacing at the call site). Do the conversion and actually check what breaks. Nothing should — there's no instance state a caller could have been relying on, no `this` binding, no lifecycle. That's the tell: when a boundary is real, removing the wrapper around it causes damage. When it isn't, removing the wrapper is a no-op refactor, and the fact that it's a no-op is the proof the boundary was decorative. You're not paying to remove a boundary here — you're recovering a cost (the class's fake lifecycle, the `new` at the call site, the "is this stateful?" question every reader has to silently answer and discard) that was being paid for nothing.

## Pitfalls

- **Justifying a split after making it, instead of before.** If you find yourself explaining why a boundary is good *after* you've already drawn it, you've reasoned backward from a decision you made on feel. The workflow above asks you to write the benefit sentence first for a reason — it's much harder to write a fake justification in advance than to invent a real-sounding one in hindsight.
- **Counting "it feels more organized" as a benefit.** Organization is a side effect of correct boundaries, not a reason to draw one. Plenty of badly-organized code has zero drift problems, and plenty of "organized" code (see: four unreachable screens sitting dead in the repo) has just relocated the mess instead of resolving it.
- **Treating the cost as one-time.** The indirection cost isn't paid once at extraction — it's paid by every future reader, forever, until the boundary is merged back or the code is deleted. A split that saves you five minutes today and costs every future reader thirty seconds is a bad trade the moment the module is read more than ten times, and most modules are read far more than ten times.
- **Confusing "this class has methods" with "this needs to be a class."** A class implies state and lifecycle. If nothing in the module reads or writes `this` outside of constructor boilerplate, the class is theater — it's incurring the cost of an object identity (something can be `new`'d, something can hold a stale reference to an instance) without using any of what that identity buys.

## Common misconception

> "A smaller file is automatically a healthier file."

Size is a proxy, not the target. A 40-line file that exists purely to satisfy "nothing should be more than 40 lines" pays the full boundary tax — a new edge, new indirection, a name to maintain, a second thing that can drift — while buying nothing back, because nobody asked for a seam there. Meanwhile a genuinely cohesive 400-line file (one linear wizard, one state machine, one component that really does one job end to end) can be far healthier than five 80-line files that only make sense read together. Lesson 8 draws the exact line between "long because tangled" and "long because it's one thing" — the short version here is: judge a boundary by what it buys, not by what it shrinks.

## Check yourself

<details>
<summary>You're about to extract a `useVideoPlayback` hook from `VideoCoachScreen.tsx`. What's the one sentence you need to be able to say before you do it?</summary>

"I am buying ___" — filled in with something checkable today: a test you can write against playback logic without mounting the screen, a second screen that also needs playback controls right now, or a concrete reason playback state needs to survive outside this component's lifecycle. If the sentence comes out as "it'll be cleaner," don't extract yet.
</summary>
</details>

<details>
<summary>Why does converting `videoMetadataService` from a class to named exports cost almost nothing, while extracting `canMarkPhase` from the screen is a real trade with real costs?</summary>

The class-to-exports conversion removes a boundary that was never buying anything — no state, no lifecycle, so nothing downstream can be relying on class-specific behavior. Extracting `canMarkPhase` *creates* a new boundary (an edge, indirection, a name, a second file that can drift) in exchange for a real, checkable benefit: the rule becomes testable without mounting the screen. One is removing dead weight; the other is a genuine, worthwhile purchase — but a purchase all the same.
</summary>
</details>

<details>
<summary>A teammate says "I split this into three files because it felt cleaner." What's your one follow-up question?</summary>

"What can you now do that you couldn't before?" — asking them to name the specific, checkable benefit (a test, a second caller, a lifecycle constraint) rather than accept "cleaner" as self-justifying.
</summary>
</details>

<details>
<summary>A component is gaining ~200 lines a week from three different feature teams landing work in it. Does this lesson say to wait for a concrete benefit before splitting it?</summary>

No — the growth rate itself is the concrete signal. Nonlinear growth (each new feature has more existing state and effects to coordinate with) means waiting compounds the eventual cost. The lesson's actual claim is "split on something you can point at," and a chartable growth curve counts just as much as a test you want to write — vibes are still the thing being ruled out, not urgency.
</summary>
</details>

<details>
<summary>Why does this lesson say early splits should be kept "small and reversible" rather than just "correct"?</summary>

Because you often can't know a split is correct until you live with it, and the whole point of this lesson is that the benefit is probable, not certain. A small split (one function, one file) is cheap to undo if the bet doesn't pay off. A large split (a new package, a new public API, a subsystem boundary) is expensive to undo, which means getting it wrong is expensive too — so the size of the bet should track your confidence, not your ambition.
</summary>
</details>

## Terms used

See [../dictionary.md](../dictionary.md) for: module boundary, coupling, cohesion, seam, drift.

## Going deeper

- [L02-naming-is-the-test.md](./L02-naming-is-the-test.md) — once you've decided a split is worth its cost, this is how you check whether you actually found a real boundary or just a line range.
- [L03-one-reason-to-change.md](./L03-one-reason-to-change.md) — a concrete technique (reading git history) for checking whether "these two things will drift together" is true, instead of guessing.
- [L06-extract-for-a-seam.md](./L06-extract-for-a-seam.md) — the sharpest version of "a real, checkable benefit": a test that needs the extraction to exist.
- [L07-premature-abstraction.md](./L07-premature-abstraction.md) — what happens when you pay the boundary cost for a benefit ("might be reused") that was never real.
- [L08-god-component.md](./L08-god-component.md) — the long-run cost of never paying this tax: how a 1,678-line screen accumulates one locally-correct decision at a time.
- [L09-boundaries-under-change.md](./L09-boundaries-under-change.md) — what to do when a boundary you correctly paid for stops earning its keep.
- For the general shape of this cost/benefit tension applied to bigger units of code (services, packages, repos), see [../../backend-architecture-tradeoffs/_index.md](../../backend-architecture-tradeoffs/_index.md) and [../../monorepos/_index.md](../../monorepos/_index.md).
