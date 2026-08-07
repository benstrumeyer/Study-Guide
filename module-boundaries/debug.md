# Module Boundaries: Debug

You asked for this in your own words: "we need to figure out how to structure the modules too, i don't know anything about that. when to split etc." That framing undersells what's actually going on. You already know when to split — `frameExtractionService` and `poseAnalysisService` in `SnowboardingExplained/backend/mobile/src/services/` are a cache-aside pattern applied correctly twice, once with exponential backoff added because the network call underneath actually needed it. `voice` is pub/sub with a real unsubscribe closure. `globalCameraManager` is a Map-based registry with animated presets. Four different patterns, each matched to what it manages. That's not beginner instinct.

The gap is components. `VideoCoachScreen.tsx` is 1,678 lines, and the problem isn't the count — it's that camera lifecycle, phase marking, and playback are three concerns sharing one file, one set of `useState` calls, one render tree. You've extracted hooks before — `usePhaseMarking.ts` (133 lines) and `useContextCollection.ts` (132) prove you can see a seam when it's in front of you. The screen file is the one place you didn't, or didn't yet.

This doc is the playbook for *when structure has already gone wrong* — not "here's how to design modules from scratch," but "here's how to read a codebase (yours) and tell which tangles are costing you money and which are just untidy." Pair it with `./concepts.md` for the vocabulary and the [lessons](#see-also) for the reasoning in depth. This file is the fast-reference triage pass.

## Symptom taxonomy

Each entry: what it looks like in code (SIGNATURE), and the first move — not the full fix, just where to put your cursor.

### Circular imports

**SIGNATURE:** Module A imports from B, B imports from A (possibly through one or two hops). Manifests as `undefined` at module-init time — a class or function that should exist is `undefined` when another module tries to use it during import, because the import graph hasn't finished resolving. Bundlers sometimes silently break the cycle in a way that "works," which is worse, because it works until someone reorders an import and it stops.

**First move:** Don't try to fix the cycle by moving code around at random. Draw the two-node graph (A→B, B→A) and ask what each import is actually *for*. Usually one direction is real (A genuinely needs a value from B) and the other is a type import or a single shared constant that both A and B could get from a third, lower-level module. Extract that shared thing to its own file. You're not merging A and B — you're admitting a third module already existed and just wasn't given a name.

### A prop that exists only to be passed down

**SIGNATURE:** `<Screen>` receives `onPhaseSelect` and does nothing with it except hand it to `<Timeline>`, three components down, unchanged. Grep for a prop name; if every intermediate component's only reference to it is in its own prop-destructure and its own JSX spread, it's pass-through.

**First move:** This is not a component problem, it's a *position* problem — the state or callback lives too high in the tree for where it's actually used. Two fixes, pick based on how many siblings need it: if only the leaf needs it, move the state down to where `<Timeline>` lives and lift only the derived result back up. If multiple distant siblings need it, that's what context or a shared hook is for — but don't reach for context to avoid thinking about where the state should actually live; context hides the pass-through, it doesn't remove it.

### A hook needing five arguments

**SIGNATURE:** `usePhaseMarking(videoRef, currentTime, phases, onPhaseChange, isRecording)`. Every call site has to reconstruct the same five things in the same order, and adding a sixth is a breaking change everywhere.

**First move:** Count how many of those five are read together and how many are written together. If two or three of them are always sourced from the same place (e.g., `videoRef` and `currentTime` both come from a `usePlaybackState()` you don't have yet), that's the hook you're missing — extract it, and let the five-argument hook take the smaller object instead of five scalars. If they're five genuinely independent knobs, the hook is trying to own too much and the fix is splitting the hook, not the argument list.

### A "shared" module with one consumer

**SIGNATURE:** `utils/videoHelpers.ts` exports six functions, five of which are called from exactly one place. This is a false generalization — someone (maybe past-you) guessed reuse that never arrived.

**First move:** Inline the single-consumer functions back into their one caller. This isn't giving up — see `./lessons/L07-premature-abstraction.md`. A module built for reuse that never got a second consumer is *worse* than duplication: it makes changing the one real caller's behavior require navigating an indirection that buys nothing, and when a second, superficially similar need shows up later, people reach for the existing "shared" function instead of asking if it fits, and it half-fits, and now it has a boolean parameter.

### A utils folder nobody can safely change

**SIGNATURE:** `utils/` or `helpers/` has grown to 15+ files with no organizing principle, imported from everywhere, and every edit to it requires re-checking every caller because you can't tell from the name what a function assumes about its inputs.

**First move:** Don't reorganize the whole folder at once. Pick the single most-imported file in it, and for every export, write one sentence: "this exists to ___." If the sentence has an "and" or is generic ("this handles common formatting stuff"), that export is a dumping-ground citizen — move it to whichever single feature actually owns the concept it encodes. `./lessons/L02-naming-is-the-test.md` is the full argument. You're not banning utils folders — genuine, dependency-free, miscellaneous helpers (a `formatDuration(ms)`) are fine to co-locate. The smell is a *dumping ground with imports*, not the folder's existence.

### Two files that must always be edited together

**SIGNATURE:** Every PR that touches `VideoCoachScreen.tsx`'s phase-marking logic also touches `PhaseTimeline.tsx`'s rendering, and vice versa, even though they're in different directories with no explicit dependency forcing that.

**First move:** `git log --follow -p` both files and look at whether the coupled commits are encoding one *idea* (phase-marking behavior) that happens to be split across a logic file and a display file for no structural reason — in which case colocate them (`./lessons/L05-colocation.md`) — or whether they're coupled because the display file is quietly duplicating logic decisions the logic file should own outright (in which case the display file needs to shrink to "given this data, render it," and stop making its own judgment calls).

### A component that cannot be tested without mounting half the app

**SIGNATURE:** Testing `VideoCoachScreen`'s phase-marking rule ("can the user mark a phase right now") requires rendering the camera, the video player, and mocking permissions, navigation, and the file system — for a decision that's actually a pure function of a few booleans and timestamps.

**First move:** This is the clearest signal in the whole taxonomy that a seam exists but wasn't cut. Find the decision buried in the JSX or the event handler, name it (`canMarkPhase`), and pull it into a function that takes its inputs as arguments instead of reading them off refs and closures. `./lessons/L06-extract-for-a-seam.md` walks this exact extraction. The long mock list you were about to write is not a testing problem — it's a map of coupling the code shouldn't have.

### Dead files nobody deleted

**SIGNATURE:** Four screens in `SnowboardingExplained` are unreachable from `App.tsx` — no route, no import chain leads to them. `PerfectPhaseDetailScreen.tsx` is a single line importing a component that doesn't exist; it hasn't run in a long time and nobody noticed because nothing calls it.

**First move:** Confirm unreachability (grep the export/import graph, don't trust memory), then delete — don't comment out, don't move to an `_archive/` folder, just delete. Git history holds it if it's ever needed. A screen that no route reaches is not "structure," it's debris that costs future-you a `git blame` and a moment of "wait, is this used?" every time it's encountered. See `./lessons/L09-boundaries-under-change.md` — these are boundaries that outlived their one caller.

## Triage: which smell actually costs you

Not everything above is worth fixing today. Rank by *how often you're forced to touch it* and *what happens when you're wrong about it*:

- **Fix now:** circular imports (breaks at runtime, not just ugly), the untestable component if you're about to change the logic it hides, dead files if they're actively confusing a teammate or your future self during a search.
- **Fix on next touch:** pass-through props, the five-argument hook, "always edited together" pairs — these cost a little every time, but a working feature isn't worth pausing to restructure.
- **Fix only if you're already there:** single-consumer shared modules, a messy utils folder — these are static costs (mild confusion) not compounding ones, unless the folder is actively growing.

The taxonomy is a checklist for noticing, not a queue you have to clear. `PerfectPhaseDetailScreen.tsx` being broken cost nothing for however long it sat there — nobody imported it, nobody ran it. It's worth ten minutes to delete, not worth stopping a feature for.

## Finding the real seams

When a file is long and tangled and you know *something* should split but not what:

**State clusters.** List every `useState` (and `useRef` that holds meaningful state) in the file. For each, list every `useEffect` and handler that reads or writes it. Draw it as a graph. It will not be one connected blob — it'll be two or three clumps with a couple of edges crossing between them. Each clump is a candidate module; the crossing edges are the interface you have to design on purpose, not the whole file's worth of ad-hoc access.

**Effect groupings.** Effects that fire together, or that exist to sync one piece of state into another, usually belong to the same clump as the state they touch — this generally falls out of the state-cluster graph above, but check it separately when a file has effects with no state dependency at all (those are usually the camera/lifecycle clump — subscribing and unsubscribing from a device, independent of anything else).

**Prop-drilling paths.** Trace any prop from where it's set to where it's finally used. A path through more than one component that doesn't touch the prop is the pass-through symptom above, and it usually tells you the true owner is lower in the tree than the current state lives.

**Git-churn correlation.** `git log --follow -p <file>` for the last ~20 commits, bucket by *why* (not what lines changed — why did the commit happen: new camera feature, phase-marking bugfix, playback tweak). If the buckets map cleanly onto the state clusters you already found, that's confirmation, not new information — it tells you the split is a real fault line, not an aesthetic guess. If the file is young (fewer than ~10-15 real commits), skip this step; that little history is noise and will suggest seams that aren't there yet. Full reasoning in `./lessons/L03-one-reason-to-change.md`.

## Splitting safely

**Extract-and-delegate.** Move the code to its new home, then have the old location import it back and re-export it (or call it) under the old name. Nothing downstream breaks in the same commit that does the move. Update call sites in a second, separate commit (or several).

**Keep the old export as a re-export during migration.** If sixteen files import `formatClipDuration` from `utils/videoHelpers`, and you're moving it to `features/phase-marking/format.ts`, leave `export { formatClipDuration } from '../features/phase-marking/format'` in the old file until every caller is updated. This turns a big-bang breaking change into a set of independent, revertible commits — which matters more than it sounds like it should, because a broken import in a 1,678-line screen file is exactly the kind of thing that's hard to spot in review.

**One commit per move.** Resist bundling "extract `canMarkPhase`" with "also rename this variable" or "also fix this unrelated bug." A pure move is trivially diffable and trivially revertible. A move tangled with other changes is neither.

**Sequence matters for a god component specifically:** pure rules first (no React, no refs — these are the cheapest and safest to pull out), then hooks (stateful, but still not rendering), then presentation (the JSX), leaving the original screen as a composition of the pieces you just made. Each step should be independently shippable — you should be able to stop after step one and still have a working, slightly-improved screen.

## Merging back

Sometimes the fix for a boundary problem is deleting the boundary, not adding another one. Signs it's time:

- You never touch module A without also opening module B in the same sitting, every time, for months — not a one-off.
- A hook takes five arguments and every call site supplies the same five things sourced from the same place — the "shared" hook has no actual second shape of caller.
- A "shared" module has one consumer and has had one consumer since it was created.

**How to do it without losing history:** use `git mv` (or your platform's move-with-history) to bring the file back adjacent to its one caller before merging the code, so `git log --follow` still traces it. Merge the logic in a commit that says what it's doing and why ("merging X back into Y — X had one consumer, was never designed for a second, and the indirection cost more than it returned"). This is not a confession of failure. An existing split is evidence that someone — often you, six months ago, with information you didn't have yet — thought it would earn its keep. It didn't. That's a normal outcome, not a mistake to feel bad about. `./lessons/L09-boundaries-under-change.md` has the full argument, including the case where merging back is *wrong* — if the churn is expensive (a shared auth or logging module, say) reverse only what's actually causing bugs or blocking changes, not everything that's merely inelegant.

## False alarms

**Long files that are fine.** A 900-line file that implements one linear process — a wizard, a big-but-simple form, a state-transition table with many cases — is long because the domain is long, not because it's tangled. `PlaybackEngine.ts` in your web app is 1,086 lines and lives entirely outside React on purpose, with its own rAF loop and event union, because a 60Hz update loop is hostile to component re-renders. That's not a file waiting to be split; that's a boundary drawn correctly around "this needs its own execution model." The tell that distinguishes this from a god component: does the graph in "Finding the real seams" come back as one connected clump, or three? One clump, however large, is usually fine.

**Duplication that should stay duplicated.** Two functions that look identical today but encode different business facts (a discount-eligibility check for two products that happen to both be "20%" right now) will diverge the moment either product's rules change, and a shared abstraction built now will need a parameter to handle the divergence, then another. `frameExtractionService` and `poseAnalysisService` share a cache-aside *pattern*, not a business rule — and you correctly didn't extract a shared base class for it. That restraint is worth noticing; it's the harder skill, not the default one. `./lessons/L07-premature-abstraction.md` covers when this reasoning flips (auth, wire formats, error taxonomies are worth designing up front, because retrofitting them later is genuinely expensive, unlike inlining a helper).

**Styling split two ways is not, on its own, an emergency.** `twrnc` in 9 files and `StyleSheet.create` in 23 is a real inconsistency worth a lint rule or a one-time pass eventually, but it's not costing you bugs today — it's costing whoever's onboarded next a moment of "which one do I use." Worth fixing when you're touching a file anyway or onboarding someone; not worth a dedicated sprint.

## The 1,678-line case study

Walking `VideoCoachScreen.tsx` with the method above, in order.

**Name its concerns.** Reading the file's `useState` declarations and effects sorts into three clumps: camera lifecycle (device access, recording start/stop, permissions), phase marking (which phase is active, when a mark is legal, the running phase list), and playback (scrubbing, current time, play/pause). A few pieces of state — `isRecording`, `currentTime` — get read by more than one clump, which is exactly the bridge you'd expect at the border of three real concerns, not evidence they're one concern.

**Propose the seams (in the same order you'd extract them):**

1. **Pure rule, first:** `canMarkPhase(currentTime, phases, isRecording)` — no refs, no React, just a decision. This is the "component that can't be tested without mounting half the app" symptom from the taxonomy, solved by `./lessons/L06-extract-for-a-seam.md`'s method: write the test you want, let it show you the function boundary.
2. **Hooks, second:** a `usePlaybackState(videoRef)` hook to own `currentTime`/scrubbing (mirroring the pattern already proven in `usePhaseMarking.ts` and `useContextCollection.ts` — this isn't a new technique for you, it's the existing one applied to the clump that hasn't gotten it yet), and a `useCameraLifecycle()` hook to own device/permission/recording state.
3. **Presentation, third:** once the logic and state live in hooks, `VideoCoachScreen` itself should shrink to composition — rendering a camera view, a timeline, a playback control, each fed by the hook outputs, with the screen doing layout and wiring, not decisions.

```mermaid
graph TD
    subgraph before["Before: VideoCoachScreen.tsx (1,678 lines)"]
        A[camera state + effects]
        B[phase-marking state + effects]
        C[playback state + effects]
        A -.tangled.- B
        B -.tangled.- C
        A -.tangled.- C
    end
```
*Three clumps sharing one file, one render tree, one set of effects — the bridges (isRecording, currentTime) are real, the tangling around them isn't.*

```mermaid
graph TD
    Screen[VideoCoachScreen: composition only]
    Screen --> UCL[useCameraLifecycle]
    Screen --> UPM[usePhaseMarking existing]
    Screen --> UPS[usePlaybackState]
    UPM --> Rule[canMarkPhase - pure function]
    Screen --> View[JSX: camera view, timeline, controls]
```
*Same three concerns, now three call sites and one pure rule the screen composes rather than performs.*

**Each step ships independently:** extracting `canMarkPhase` alone makes the file shorter and testable without touching playback or camera code. Adding `usePlaybackState` is a second, separate PR. You don't need a redesign session or a rewrite branch — the "Splitting safely" section above (extract-and-delegate, one commit per move) applies directly here. The reason this file reached 1,678 lines wasn't one bad decision; it was two years of locally-correct ones — reaching for state that's already in the file is always cheaper in the moment than plumbing it somewhere else, per `./lessons/L08-god-component.md`. The fix is the same shape in reverse: small, locally-correct extractions, not a single act of architecture.

## See also

- [Concepts](../module-boundaries/concepts.md) — vocabulary for shapes, coupling, and cohesion used throughout this doc
- [L01 — A Boundary Is Not Free](./lessons/L01-cost-of-a-boundary.md)
- [L02 — Naming Is the Test](./lessons/L02-naming-is-the-test.md)
- [L03 — One Reason to Change](./lessons/L03-one-reason-to-change.md)
- [L04 — The Four Shapes](./lessons/L04-four-shapes.md)
- [L05 — Colocation](./lessons/L05-colocation.md)
- [L06 — Extract for a Seam](./lessons/L06-extract-for-a-seam.md)
- [L07 — Premature Abstraction](./lessons/L07-premature-abstraction.md)
- [L08 — The God Component](./lessons/L08-god-component.md)
- [L09 — Boundaries Under Change](./lessons/L09-boundaries-under-change.md)
- [L10 — Designing for a Team](./lessons/L10-designing-for-a-team.md)
- [Refactoring](../refactoring/_index.md) — the mechanics of moving code safely once you've picked a seam
- [Reading Codebases](../reading-codebases/_index.md) — how to build the state/effect graph in an unfamiliar file
- [Code Review](../code-review/_index.md) — spotting these symptoms in someone else's diff before they compound
