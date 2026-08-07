# The God Component

> A 1,678-line screen isn't a single bad decision — it's hundreds of good ones that never had to talk to each other.

**Tier:** Advanced
**Lesson handle:** Graph state against effects to find the real seams; split rules, then hooks, then presentation, in that order — each cut independently shippable.

## TL;DR

- No one writes a 1,678-line component on purpose. It arrives one `useState` at a time, each addition locally correct because the data it needed was already sitting right there in scope.
- Line count is a symptom you can see from the file explorer. Tangling is the disease, and you can't see it without doing the work below.
- The real seams are found by graphing every `useState` against the `useEffect`s (and handlers) that read or write it. Connected pieces are one concern; disconnected clusters are different concerns wearing the same file.
- Prop drilling — a value threaded through three layers of JSX to reach a leaf that's the only thing that cares — is the same signal from the outside: the file's *internal* structure already has more shape than its *external* API admits.
- Split order matters: pure rules first (cheapest, safest, most testable), then hooks (behavior with no opinion about pixels), then presentation last (thin, and now honest about what it's coordinating).
- Each step should compile, run, and be shippable on its own. If your plan requires steps 1 through 4 to land in the same PR before anything works, you don't have a split — you have a rewrite with extra ceremony.
- This lesson is about component boundaries specifically. You already do this well for services — [L07](./L07-premature-abstraction.md) covers where that same instinct overreaches.

## Intuition

Think about how a shared kitchen counter fills up. Nobody decides "let's cover this counter in nine unrelated objects." Someone puts down car keys because the door is right there. Someone else sets down mail because they walked past on the way to the fridge. A grocery bag lands because both hands were full. Each placement was the locally cheapest option at the moment it happened. Six months later the counter is a single flat surface holding a coherent kitchen-things pile, a coherent mail-things pile, and a coherent car-things pile — three unrelated collections, physically adjacent, sorted only by "nearest available flat surface at time of arrival."

`VideoCoachScreen.tsx` at 1,678 lines is that counter. Camera lifecycle state landed there because the camera ref was already in scope. Phase-marking state landed there because the timestamp from the camera was already in scope. Playback state landed there because — same reason. Every individual placement was the path of least resistance. The file is not disorganized; it's *organized by proximity*, which is exactly the wrong organizing principle once the surface gets big enough that "nearest" stops meaning "related."

The fix isn't to buy a bigger counter (a "cleaner" 1,678-line file with better comments). It's to notice that keys, mail, and groceries were never the same category, and to give each one a drawer that matches what it actually is.

## What's actually happening

### Why the file grows this way, mechanically

React's local `useState` is the cheapest possible way to remember something. It costs one line, no plumbing, no new file, no decision about ownership. Every time you're adding a feature to an already-large component, the marginal cost of reaching for state that's *already in the file* is close to zero, and the marginal cost of lifting state out, defining a hook's return shape, and wiring props is real and immediate. Locally, reaching into the existing pile always wins. This is true on day one when the file is 80 lines and still true on the day it crosses 1,678 — the local incentive never flips, which is exactly why nobody notices the moment it should have.

This is the mirror image of what you already do well. Look at `frameExtractionService` and `poseAnalysisService`: cache-aside pattern, on-disk backing, the latter with exponential backoff retry. Those services never got a chance to accumulate unrelated concerns because a class boundary makes "does this method belong on this class" a question you're forced to ask before you write the line — the file's shape resists sprawl. A React component's shape doesn't resist anything. `useState` doesn't ask what family the state belongs to. That's not a criticism of hooks; it's just the fact that explains why your service layer stayed clean while your screen layer didn't, without it being about ability at all.

### Finding the real seams: the state/effect graph

Here's the concrete technique. List every `useState` (and `useRef` that holds meaningful state, not just a DOM handle) in the file down one axis. List every `useEffect`, event handler, and callback down the other. Draw an edge wherever a handler reads or writes a piece of state. Do this for real — on paper, in a spreadsheet, or in a scratch markdown table. Don't do it from memory; memory is exactly what convinced you the file was one big continuous thing.

For a screen shaped like `VideoCoachScreen.tsx` — camera lifecycle, phase marking, playback — the honest graph looks like this:

```mermaid
graph LR
  subgraph Camera["Camera lifecycle cluster"]
    camReady[cameraReady]
    camPerm[hasPermission]
    onMount[useEffect: request permission]
    onReady[onCameraReady handler]
  end
  subgraph Phase["Phase marking cluster"]
    curPhase[currentPhase]
    marks[phaseMarks]
    markHandler[handleMarkPhase]
    validateEff[useEffect: validate phase order]
  end
  subgraph Playback["Playback cluster"]
    isPlaying[isPlaying]
    scrubPos[scrubPosition]
    playEff[useEffect: sync video position]
    seekHandler[handleSeek]
  end
  onMount --> camReady
  onReady --> camReady
  onReady --> camPerm
  markHandler --> curPhase
  markHandler --> marks
  validateEff --> marks
  playEff --> scrubPos
  playEff --> isPlaying
  seekHandler --> scrubPos
  camReady -.bridge.-> markHandler
  scrubPos -.bridge.-> markHandler
```
*Three clusters, two bridges — the bridges are the only interface you need to design.*

Two things fall out of doing this for real, on your own file, instead of trusting the mermaid diagram above (which is illustrative, not your actual code — draw your own from the real hooks):

1. **The graph is not connected.** It's three (or four, or five) dense clumps with a handful of thin edges between them. That's the signal a line-count metric can never give you: it tells you *where* the seams are, not just that the file is "too big."
2. **The bridges are small and specific.** In the sketch above, phase marking needs to know "is the camera ready" (a boolean) and "where is playback scrubbed to" (a position), nothing else about either cluster's internals. That's the entire interface you have to design when you split. Not "refactor the whole screen" — design two narrow contracts.

This is the same move as [L03's](./L03-one-reason-to-change.md) commit-history classification, applied to structure instead of time. There you ask "which lines change together historically"; here you ask "which state and effects are wired together right now." They usually agree, and when they don't, the graph is the more trustworthy signal because history can be noisy on a young file.

### Prop drilling is the same tell from outside the file

If `VideoCoachScreen` renders a deeply nested tree and passes `currentPhase` through two layers of purely-structural wrapper components to reach a leaf that's the only consumer, that's not a props problem to fix with `useContext`. It's the same signal as the disconnected graph, just visible from the render tree instead of the hook list: the data has a natural home closer to where it's consumed, and the intermediate layers are only touching it because they're in the path, not because they need it. Context would silence the symptom (no more visible drilling) without answering the actual question, which is *where does this state actually belong*. Fix the boundary, and the drilling usually disappears on its own because the state is now declared where it's used.

### A real cut, in order

Say the phase-marking cluster is the one you're extracting. Here's what "pure rules, then hooks, then presentation" looks like concretely, matching the technique from [L06](./L06-extract-for-a-seam.md):

**Step 1 — pure rules.** Anything in the cluster that's "given this data, is this allowed / what's next" with no `useState`, no timers, no refs, comes out first as plain functions:

```typescript
// phaseRules.ts — no React, no I/O, just decisions
export function canMarkPhase(
  currentPhase: Phase,
  timestamp: number,
  existingMarks: PhaseMark[],
): boolean {
  const last = existingMarks.at(-1);
  if (!last) return true;
  return timestamp > last.timestamp && phaseOrder(currentPhase) > phaseOrder(last.phase);
}

export function nextPhase(currentPhase: Phase): Phase | null {
  const order = PHASE_SEQUENCE;
  const idx = order.indexOf(currentPhase);
  return idx >= 0 && idx < order.length - 1 ? order[idx + 1] : null;
}
```

This step alone is shippable — nothing in the screen changes behavior, you've just moved logic that used to live inline in a handler into a tested, importable function. You can land this PR by itself.

**Step 2 — the hook.** Now the state and the effects that manage it move into their own hook, calling the pure rules instead of reimplementing them inline. `usePhaseMarking.ts` (133 lines, already in your codebase) is what this looks like when it's done — a hook that owns `currentPhase` and `phaseMarks`, exposes `markPhase(timestamp)` and `currentPhase`, and internally calls `canMarkPhase`/`nextPhase` from step 1:

```typescript
export function usePhaseMarking(videoDuration: number) {
  const [currentPhase, setCurrentPhase] = useState<Phase>('setup');
  const [phaseMarks, setPhaseMarks] = useState<PhaseMark[]>([]);

  const markPhase = useCallback((timestamp: number) => {
    if (!canMarkPhase(currentPhase, timestamp, phaseMarks)) return;
    setPhaseMarks(prev => [...prev, { phase: currentPhase, timestamp }]);
    const next = nextPhase(currentPhase);
    if (next) setCurrentPhase(next);
  }, [currentPhase, phaseMarks]);

  return { currentPhase, phaseMarks, markPhase };
}
```

The screen now calls `usePhaseMarking(duration)` and gets back three things instead of managing five pieces of state and two effects inline. Also shippable alone — the screen's render output is unchanged, only where the state lives has moved.

**Step 3 — presentation.** Only after the logic has somewhere real to live does it make sense to pull the JSX for phase markers into its own component, now that it's a thin consumer of the hook's return value rather than a place where logic and markup were interleaved. This step is the safest of the three and often the most tempting to do first — resist that; splitting presentation before the state has a home just moves the tangle into more files.

At the end of all three steps, `VideoCoachScreen.tsx` is holding `usePhaseMarking()`, `useCameraLifecycle()` (already extractable the same way), and a playback hook, and its own body is composition: layout, and wiring the return values of hooks into presentation components. That's the destination — not a shorter file for its own sake, but a file whose job has changed from "own everything" to "arrange three things that each own themselves."

## The workflow (copy this)

1. **List every `useState`/`useRef`(state-bearing) and every `useEffect`/handler/callback** in the god component. Don't skip this by "just knowing" the file — you're testing whether your mental model matches the code.
2. **Draw the edges.** For each effect/handler, note every state variable it reads or writes. Do this as a table if a diagram feels like overkill; the content matters, not the format.
3. **Find the clumps and the bridges.** You're looking for dense sub-graphs connected by a small number of edges. If everything touches everything, the component may genuinely be one linear process — see "When this is wrong" below before proceeding.
4. **Name each clump** using the test from [L02](./L02-naming-is-the-test.md). If you can't name a clump without "and," it's not one concern yet — keep looking or accept it's two clumps you haven't separated on the graph.
5. **Design the bridges first, before writing any extraction code.** The bridge in the example above was two values: a boolean and a position. Write down what each bridge actually needs to carry — this is the entire public interface of the split, and it should be small.
6. **Extract pure rules for the first clump.** No React. Write the functions, and if you're following [L06](./L06-extract-for-a-seam.md), let a test justify the cut. Ship this alone.
7. **Extract the hook**, calling the rules from step 6. The hook's state and effects should now be exactly the clump's edges from step 2, nothing more. Ship this alone.
8. **Extract presentation last**, now that it's thin. Ship this alone.
9. **Repeat for the next clump.** Each clump gets its own three-step pass; they don't have to happen in the same week.
10. **Check the screen's remaining body.** When you're done, it should read like a table of contents — hook calls and composed JSX — not like logic. If it still has a `useEffect` doing real work, you have another clump to find.

## When this is wrong

A file can be 1,678 lines and be doing the right thing. The test is the graph, not the length: if you build the state/effect graph and it comes back *fully connected* — every piece of state touched by nearly every effect, in a chain rather than clumps — you're looking at one linear process, not several concerns sharing a file. A wizard with twelve steps sharing a single `answers` object that every step reads and writes. A form where every field's validity depends on three other fields. A state machine's transition table, where the whole point is that everything is reachable from everything. In those cases, splitting by arbitrary boundary (say, "steps 1-4 in one file, 5-8 in another") doesn't reduce tangling — it relocates the same fully-connected graph into two files that now also need to synchronize with each other, which is strictly worse: you paid [L01's](./L01-cost-of-a-boundary.md) permanent costs — an edge, indirection, two names to keep straight — and bought back nothing, because the coupling was never optional in the first place.

The diagnostic move is the same one this lesson teaches: draw the graph before you conclude anything. A long file with a connected graph is long because the *problem* is long, not because the file needs a haircut. Length is a symptom you can act on wrongly in either direction — treating a naturally connected process like a bag of unrelated concerns is as much a mistake as treating three tangled concerns like one continuous thing. `VideoCoachScreen.tsx` earns the split because camera-ready, phase-marked, and scrub-position genuinely don't need each other most of the time. A wizard earns staying whole because every step's validity is a function of the same shared object, all the way through.

## Produce the artifact

Take `VideoCoachScreen.tsx` (or whichever file in your own codebase is currently the god component) and actually build the graph — don't extrapolate from the diagram above, which is illustrative only. Concretely:

1. Open the file and list every `useState` call and its name in one column.
2. List every `useEffect`, `onXxx` handler, and `useCallback` in a second column.
3. For each item in column two, note which items in column one it touches (read, write, or both).
4. Render it as a table or a quick mermaid graph like the one above, using your actual names.
5. Circle the clumps. Count the bridges — write down, in one sentence each, what each bridge actually carries.
6. Pick the smallest clump. Do step 6-8 of the workflow on it this week: pure rules extracted and tested, hook extracted, presentation extracted. Land three small PRs, not one big one.

You now have a real answer, for your own file, to "where do I split this" — grounded in what the code does, not in a line-count rule.

## Pitfalls

- **Splitting by file size instead of by graph.** Chopping the file in half at line 850 because that's the midpoint produces two files that both still need each other for everything, which is [L09's](./L09-boundaries-under-change.md) "boundary that costs without benefit" from day one.
- **Extracting presentation first.** It feels like the safe, obviously-correct move (it's "just JSX"), but if the state and logic underneath are still tangled, you've split markup off from a mess and left the mess exactly as tangled, now viewed through an extra layer of props.
- **Designing the bridge interface after writing the extraction**, instead of before. If you don't know in advance that phase marking only needs a boolean and a position from the other two clumps, you'll accidentally pass the whole camera object through, and the "split" component now depends on everything the god component did.
- **Treating every long file as a god component.** Run the graph test before proposing a split — see "When this is wrong."
- **Stopping after step 1.** Extracting pure rules and calling it done is real progress, but if the state and effects are still sitting in the screen, you've only removed the logic that was easiest to remove, not addressed the actual clumping.
- **Doing all three steps for all three clumps in one PR.** Each step for each clump is independently shippable; batching them back together defeats the entire point of ordering the split this way, which is to keep every intermediate state of the codebase working.

## Common misconception

> "The problem is the file is too long — I'll break it into three files of roughly equal size and it'll be fixed."

Length is what you can measure without reading the code; tangling is what actually costs you (bugs when touching one concern breaks another, tests that need the whole screen mounted to test one handler, onboarding time for the next person). A three-way even split guarantees nothing about whether those costs go away — it only guarantees three shorter files, which might each still be fully coupled to the other two. The graph is the only thing that tells you whether a split will actually reduce coupling or just relabel it.

> "If I extract a custom hook, I've fixed the god component."

One hook extracted from a 1,678-line file that still has four other tangled clumps in it is progress on one clump, not a fixed file. Check the remaining body against the workflow's step 10 before declaring victory.

## Check yourself

<details><summary>Your team lead says "just split VideoCoachScreen in half, one file for the top half of the JSX and one for the bottom." What's wrong with this instruction, and what would you propose instead?</summary>

Splitting by *position in the file* (top half / bottom half of JSX) has no relationship to the state/effect graph — the top and bottom halves of the render output can both depend on the same tangled state underneath. It would produce two files that still need to share most of their state via props or context, adding [L01's](./L01-cost-of-a-boundary.md) costs without reducing coupling. Propose building the state/effect graph first, finding the actual clumps, and splitting along those instead — even if that split doesn't correspond to a clean visual "top half, bottom half" in the JSX.
</details>

<details><summary>You build the graph for a 900-line "OnboardingWizard" component and it comes back as one long chain — every step's effect reads the shared `answers` object, and steps validate against each other. What should you conclude?</summary>

This is the "when this is wrong" case: a fully connected graph on a linear process (a wizard) means the length is a symptom of the problem being long, not of hidden unrelated concerns. Splitting it by step would relocate the same coupling into multiple files without removing it. Leave it as one file, or extract only the parts (if any) that turn out to be genuinely optional cross-step concerns — most wizards don't have any.
</details>

<details><summary>Why extract pure rules before the hook, rather than going straight from "tangled screen" to "extracted hook"?</summary>

Extracting the hook first without first pulling out the pure decision logic means the hook inherits whatever mixing of "deciding" and "remembering" already existed in the screen — you've moved the tangle, not resolved it. Pure rules extracted first are trivially testable with no React involved at all, and writing them forces you to state the actual decision (`canMarkPhase`) precisely, which is exactly the naming discipline from [L02](./L02-naming-is-the-test.md). The hook that follows then has a clean dependency to call instead of reimplementing the decision inline.
</details>

<details><summary>What's the concrete difference between prop drilling as a problem and prop drilling as a symptom?</summary>

As a problem, the instinct is to add `useContext` or a global store, which removes the visible drilling but doesn't move the data closer to where it's used or needed — the underlying ownership question is unanswered. As a symptom, prop drilling is telling you that a piece of state's current home (usually the god component) is not where it's consumed, and the fix is to find the natural owner via the same state/effect graph technique, not to build a wider pipe for the same value to travel through.
</details>

<details><summary>Why must each extraction step (rules, then hook, then presentation) be independently shippable, rather than landing all three as one PR?</summary>

Independent shippability means the codebase is never in a half-refactored state for longer than one review cycle, each step is small enough to review and revert on its own, and if step 2 turns out to be wrong (the hook's shape doesn't fit), you haven't also bundled in step 3's changes that now need to be untangled from the mistake. It's the same reversibility principle from [L01](./L01-cost-of-a-boundary.md) applied to the sequence of the split itself, not just to the decision to split.
</details>

## Terms used

See the [dictionary](../dictionary.md) for: boundary, coupling, cohesion, seam, extraction, hook, colocation.

## Going deeper

- [L06 — Extract for a Seam](./L06-extract-for-a-seam.md): the testing rationale behind pulling `canMarkPhase`-style rules out first.
- [L04 — The Four Shapes](./L04-four-shapes.md): the hook/component/screen/service taxonomy this lesson's split produces.
- [L09 — Boundaries Under Change](./L09-boundaries-under-change.md): what happens when a split like this one erodes later — pass-through props, circular imports, and when merging back is the right call.
- [../../refactoring/_index.md](../../refactoring/_index.md): general technique for restructuring working code without changing behavior.
- [../../react/_index.md](../../react/_index.md): hooks, rendering, and component design in more depth.
- [../../staff-level-thinking/_index.md](../../staff-level-thinking/_index.md): on judging which structural decisions are load-bearing versus cosmetic.
