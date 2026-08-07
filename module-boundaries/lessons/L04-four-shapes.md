# The Four Shapes

> A module has one of four shapes — hook, component, screen, or service — and you get the shape from two questions, not from taste.

**Tier:** Intermediate
**Lesson handle:** `module-boundaries/four-shapes`

## TL;DR

- Every unit of frontend code answers two questions: does it render, and does it outlive the component that created it. The four combinations are hook, component, screen, and service — there is no fifth shape hiding in your codebase.
- The shape decision is not a style choice made after the logic is written — it *is* the architecture decision. Get it wrong and the symptom shows up later as a bug, not as an aesthetic complaint.
- Your `services/` folder already proves you can do this: `globalCameraManager`, `voice`, `frameExtractionService`, `poseAnalysisService`, and `videoMetadataService` are four different answers to "does this outlive the component," chosen correctly each time.
- `VideoCoachScreen.tsx` at 1,678 lines is the same skill applied nowhere — camera lifecycle (service-shaped), phase marking (hook-shaped, and you've already extracted it once), and playback UI (component-shaped) are all living in one file answering "screen" by default.
- `PlaybackEngine.ts` is the model case for the opposite mistake — the temptation to make everything a hook. A 60Hz playback loop is hostile to React's render cycle, so it lives outside React entirely, with its own event union and its own imperative API.
- The two questions don't dissolve every ambiguity. Providers, HOCs, and platform bridges genuinely straddle shapes, and that's fine — the framework has seams too.

## Intuition

Think of the four shapes as four different answers to "where does this thing keep living, and does it have a face."

A **hook** is a brain with no body — pure computation and state, wired into React's lifecycle, but it renders nothing itself. A **component** is a body with no long-term memory of its own — it renders, it might hold a `useState` for a dropdown being open, but if you swap out its parent it doesn't care and doesn't survive. A **screen** is a room, not a person — it doesn't do original thinking, it just puts the furniture (components) in the right place and calls out to the hallway (navigation) and the utility closet (data fetching). A **service** is the utility company — it exists whether or not anyone's home, it has its own state that nobody's render cycle owns, and if the building burns down and comes back, it's still running.

You already model this instinct correctly for four different utilities in `services/`. The lesson isn't "learn a new instinct" — it's "notice that the instinct exists and turn it on for components too."

## What's actually happening

### The two questions

**Question 1: Does it render?**
If a module returns JSX, it's UI-shaped — component or screen. If it returns data, functions, or nothing, it's logic-shaped — hook or service.

**Question 2: Does it outlive the component that created it?**
If its state resets when the component unmounts, it lives inside React's tree — hook or component. If its state persists across mounts/unmounts, navigation, or the App's entire component tree getting torn down and rebuilt, it lives outside React's tree — service (or the module-outside-React pattern `PlaybackEngine.ts` uses).

|                | **Doesn't outlive component** | **Outlives component** |
|----------------|-------------------------------|-------------------------|
| **Doesn't render** | Hook | Service |
| **Renders**        | Component | Screen* |

*Screen is the odd one — it renders, and its state is *usually* scoped to the component, but its defining trait isn't lifetime, it's composition: it's the thing navigation points at, and its job is assembling other shapes rather than owning novel logic. That's why it gets a fourth box instead of falling cleanly into "component."

### Case 1: Hook — logic without UI, scoped to component lifetime

`usePhaseMarking.ts` (133 lines) and `useContextCollection.ts` (132 lines) are textbook hooks. They don't render. Their state — whatever "phase marking is in progress" or "we're collecting context" means internally — resets the moment the owning component unmounts, and that's correct: nobody needs "was I marking a phase" to survive navigating away from the coaching screen.

```typescript
// usePhaseMarking.ts — logic without UI, scoped to the component
export function usePhaseMarking(videoId: string) {
  const [markedPhases, setMarkedPhases] = useState<Phase[]>([]);
  const [activePhase, setActivePhase] = useState<PhaseType | null>(null);

  const markPhase = useCallback((type: PhaseType, timestampMs: number) => {
    if (!canMarkPhase(type, markedPhases, timestampMs)) return;
    setMarkedPhases(prev => [...prev, { type, timestampMs }]);
    setActivePhase(null);
  }, [markedPhases]);

  return { markedPhases, activePhase, markPhase, setActivePhase };
}
```

The test for "should this be a hook" is not "does it use `useState`" — services can wrap state too. It's "should this state die when the component that owns it goes away." If yes, hook.

### Case 2: Component — UI without logic

A component's job is to answer "what does this look like given these props," and nothing else. The pathological failure mode here is subtle because it looks virtuous: a component with zero props. If a "component" takes no props and no children, it isn't rendering a variable thing — it's a fixed fragment of JSX that happens to live in its own file, and it usually means presentation and data-fetching got welded together instead of split.

```typescript
// Smells like a service pretending to be presentational
function PhaseSummaryCard() {
  const phases = usePhaseStore(s => s.markedPhases); // reaching into global state directly
  return <View>{phases.map(p => <PhaseRow key={p.type} phase={p} />)}</View>;
}

// Actually a component: it renders a variable thing, and nothing else
function PhaseSummaryCard({ phases }: { phases: Phase[] }) {
  return <View>{phases.map(p => <PhaseRow key={p.type} phase={p} />)}</View>;
}
```

Neither version is "wrong" in isolation — plenty of real components read from a store directly and that's a legitimate pattern. The tell isn't the store read, it's that the first version can't be unit-tested with a plain prop, can't be reused with a different phase list, and can't be understood without knowing what `usePhaseStore` does. Pushing the data fetch up one level and leaving the component pure is usually the more testable shape, and it's testable for the reason [L06](./L06-extract-for-a-seam.md) explains: pure props are a second caller you get for free.

### Case 3: Screen — data + navigation + composition

A screen's job is to be the thing your router points at. It fetches or receives the data the page needs, it wires up navigation (`onPress={() => navigation.navigate(...)}`), and it composes components and hooks into a layout. It should not contain novel business logic — if you find a validation rule or a state machine living directly in a screen's body, that's logic that hasn't been given a hook yet.

`VideoCoachScreen.tsx` is 1,678 lines because it's carrying logic that belongs to two other shapes, disguised as "screen work" because it's all technically composition if you squint:

```typescript
// Inside VideoCoachScreen.tsx (illustrative shape of the actual problem)
export function VideoCoachScreen({ route }: Props) {
  // --- this block is service-shaped: camera hardware outlives this screen ---
  const [cameraReady, setCameraReady] = useState(false);
  useEffect(() => {
    globalCameraManager.acquire(cameraId);
    return () => globalCameraManager.release(cameraId);
  }, [cameraId]);

  // --- this block is hook-shaped: it's exactly what usePhaseMarking already models ---
  const [markedPhases, setMarkedPhases] = useState<Phase[]>([]);
  const canMark = (type: PhaseType, ts: number) => { /* 40 lines of rules */ };

  // --- this block is actually screen work: composing children, wiring nav ---
  return (
    <View>
      <CameraPreview ready={cameraReady} />
      <PhaseTimeline phases={markedPhases} onMark={canMark} />
      <PlaybackControls onDone={() => navigation.goBack()} />
    </View>
  );
}
```

Only the last block is doing a screen's actual job. The other two are hook- and service-shaped logic that never got asked "does this outlive the component" and defaulted to "lives in the screen" because that was the file already open. [L08](./L08-god-component.md) covers how to find and cut these seams in a file this size; this lesson is about recognizing the shape mismatch that produces them in the first place.

### Case 4: Service — stateful, outlives React entirely

Your six services in `services/` are four genuinely different mechanisms unified by one property: none of them care whether a component is mounted.

- `globalCameraManager` — a Map-based registry with animated presets. The camera hardware doesn't get released just because a screen unmounted; it's a shared resource with its own acquire/release lifecycle.
- `voice` — pub/sub with an unsubscribe closure. Voice events can arrive whether or not anything is currently listening; components subscribe and unsubscribe, but the event source lives independently.
- `frameExtractionService` / `poseAnalysisService` — cache-aside with on-disk backing, the latter adding exponential backoff retry. Extracted frames and pose results are worth keeping around after the screen that requested them is gone — that's the entire argument for a cache.
- `videoMetadataService` — this one's instructive because it's a *miscalibrated* service: six pure functions with no instance state, wrapped in a singleton class for no reason. It answers "no" to "does it outlive a component" as clearly as "no" to "does it render" — it's not actually service-shaped, it's a module of functions that happens to sit in the services folder. ([L01](./L01-cost-of-a-boundary.md) covers converting it to named exports; the point here is just recognizing that "lives in `services/`" and "is service-shaped" are not the same claim.)

`PlaybackEngine.ts` (1,086 lines, `backend/web`) is the shape taken to its logical extreme: it's not in `services/`, it's not a singleton, but it answers the two questions the same way. It renders nothing — it drives a `<video>` element and emits events, it doesn't return JSX. And its update loop runs on `requestAnimationFrame` at up to 60Hz, which needs to survive far more than one component's lifetime — it needs to survive React not being in the loop *at all* for each tick, because asking React to re-render 60 times a second to update a scrubber position is asking the wrong tool to do the job.

```typescript
// PlaybackEngine.ts — the model case: logic that must outlive and outpace React
type PlaybackEvent =
  | { type: 'timeupdate'; currentTime: number }
  | { type: 'seek'; to: number }
  | { type: 'ended' };

class PlaybackEngine {
  private listeners = new Set<(e: PlaybackEvent) => void>();
  private rafId: number | null = null;

  private tick = () => {
    this.emit({ type: 'timeupdate', currentTime: this.video.currentTime });
    this.rafId = requestAnimationFrame(this.tick);
  };

  on(fn: (e: PlaybackEvent) => void) {
    this.listeners.add(fn);
    return () => this.listeners.delete(fn);
  }

  private emit(e: PlaybackEvent) {
    this.listeners.forEach(fn => fn(e));
  }
}
```

A thin hook (`usePlaybackEngine`) subscribes a component to this engine's events and unsubscribes on unmount — the hook is component-lifetime-scoped, the engine is not, and that split is the whole lesson in one file. If the engine's state lived in a `useState` inside a component, every tick would trigger a re-render of everything downstream of that state, which is the performance failure mode "does it outlive the component" is actually protecting you from — the second-order cost of getting this wrong isn't philosophical, it's dropped frames.

```mermaid
flowchart TD
    Q1{Does it render?}
    Q1 -->|No| Q2a{Outlives the component?}
    Q1 -->|Yes| Q2b{Outlives the component?}
    Q2a -->|No| Hook[Hook<br/>usePhaseMarking]
    Q2a -->|Yes| Service[Service / engine<br/>PlaybackEngine, poseAnalysisService]
    Q2b -->|No| Component[Component<br/>PhaseSummaryCard]
    Q2b -->|Usually no, but composes everything| Screen[Screen<br/>VideoCoachScreen]
```
*Two yes/no questions produce all four shapes — screen is the composition role, not a lifetime answer.*

### Pathologies of getting the shape wrong

- **Untestable logic** — business rules living inside a screen or component body can only be tested by rendering the whole tree and simulating interaction, when they wanted to be a hook or a plain function all along.
- **State that resets on navigation** — a value that should be a service (in-progress upload, active recording, cross-screen selection) gets put in `useState` on a screen, and it evaporates the moment the user backs out and back in.
- **Un-resettable global singletons** — the inverse mistake: something that's really scoped to one flow (a wizard's current step, a form's draft state) gets put in a service, and now it doesn't reset when it should, so the second time through the flow starts polluted by the first.
- **A "component" that takes zero props** — covered above; it's a data-fetch and a render fused together, hiding a hook that wants to exist.

## The workflow (copy this)

1. For the module you're about to write (or the tangle you're staring at), ask Question 1: does it return JSX? If no, skip to step 3.
2. If it renders and it's the thing navigation points at, or its main job is arranging other pieces rather than owning logic — it's a screen. If it renders and its job is "given these inputs, look like this" — it's a component.
3. If it doesn't render, ask Question 2: if the owning component unmounted right now, should this state/behavior still exist? If no — hook. If yes — service (or a standalone class/module outside React, for `PlaybackEngine`-style cases where render-cycle timing itself is the problem).
4. Say the shape out loud before writing the file: "this is a hook because it holds phase-marking state that shouldn't survive leaving the screen." If you can't finish that sentence, you don't know the shape yet — don't write the file.
5. When refactoring an existing tangle (like a screen doing four jobs), tag each chunk of logic with its shape *before* moving anything. Moving code and deciding its shape in the same step is how you get a hook with a screen's responsibilities.

## When this is wrong

The two questions assume a clean binary, and real frontend code has three categories of module that legitimately straddle them:

- **Providers** render (they wrap `children` in JSX) but their entire purpose is holding state that outlives any single consuming component — a provider answers "yes" to both render and outlive, which isn't one of the four boxes. Treat a provider as its own fifth pattern: component-shaped on the outside, service-shaped on the inside, and don't force it into "screen" just because it's not a hook.
- **HOCs** (higher-order components) are functions that take a component and return a component — they don't fit "does it render" cleanly because they render *conditionally on their argument*. Judge the wrapped behavior, not the wrapper: a HOC that injects auth state is doing service-consumption work wearing a component's clothing.
- **Platform bridges** (a native module wrapper, a WebSocket manager that also exposes a React context) are services that deliberately expose a thin component or hook face for ergonomics. `globalCameraManager` half-qualifies here — it's unambiguously a service, but if it grew a `<CameraProvider>` wrapper for context injection, that wrapper would be the straddling part, not the manager itself.

And there's a case where asking the two questions at all is overhead: a 12-line `useToggle` sitting in a 90-line screen. Yes, it's hook-shaped by the letter of the rule — it holds boolean state that resets with the screen. But extracting it into its own file adds an import, a name to keep accurate, and a context-switch to read it, for logic that fits in three lines inline. The shape questions are for deciding *what kind of module to write when you're already writing a module* — they're not a mandate to extract everything that technically qualifies. [L01](./L01-cost-of-a-boundary.md) is the fuller argument for why the split itself needs to earn its cost before the shape decision even matters.

## Produce the artifact

Open `VideoCoachScreen.tsx`. Don't move any code yet — just annotate. Scroll through and, next to each logical block (each `useState`/`useEffect` pair, each inline function), write a one-word margin comment: `hook`, `component`, `service`, or `screen`. You will likely find:

- Camera acquire/release effects tagged `service` (they answer to `globalCameraManager`, or should).
- Phase-marking state and its validation function tagged `hook` (this one you've already extracted once as `usePhaseMarking` — check whether the screen still has a duplicate or partial copy of that logic sitting alongside the extracted hook, which is a common half-finished-migration state).
- The actual JSX return and its direct children tagged `screen`.
- Any inline `<View>` fragment defined as a local function with no props tagged `component` — and note it as a candidate for promotion to its own file, or for gaining the props it's currently missing.

You don't have to extract anything from this pass. The artifact is the annotated map — it's the input [L08](./L08-god-component.md) needs to do the actual split in order.

## Pitfalls

- **Treating "uses `useState`" as the hook test.** Services use state too (a `Map` of active cameras is state). The test is lifetime, not syntax.
- **Treating "returns JSX" as disqualifying it from holding logic.** Screens are allowed to hold *some* local state (is this modal open) — the disqualifying thing is logic that would still make sense with a different screen wrapped around it, which is a sign it wants to be a hook.
- **Extracting a hook that takes five unrelated pieces of screen state as arguments.** If a "hook" needs `videoId`, `cameraReady`, `activePhase`, `userId`, and `mode` to function, it isn't a cleanly hook-shaped unit — it's screen logic that got moved without being simplified. [L09](./L09-boundaries-under-change.md) names this exact symptom.
- **Assuming shape is permanent.** A hook can outgrow component-lifetime and need to become a service (a "current recording" that should survive a screen navigation you didn't anticipate at first). That's not a design failure, it's new information.

## Common misconception

> "Hooks are for logic, components are for UI — so if I have both, I should just always use a hook for the logic part and never let a component hold any state."

This overcorrects. A component holding `useState` for whether its own dropdown is open is not secretly hook logic — it's the component's own presentational state, and pulling it into a hook (`useDropdownState`) for a single consumer is the premature abstraction [L07](./L07-premature-abstraction.md) warns about. The shape questions exist to catch logic that's misplaced by *lifetime*, not to ban components from ever calling `useState`.

> "A service is just a class with `export const instance = new Thing()` at the bottom — if I use that pattern, I've made a service."

`videoMetadataService` disproves this from inside your own codebase: it's the singleton pattern with none of the property (independent lifetime) that pattern exists to provide. The pattern is not the shape. The shape is the answer to the two questions; the pattern is just one way to implement the "service" answer, and it's the wrong implementation when the answer to "does it outlive a component" was actually no all along.

## Check yourself

<details><summary>Your screen has a `useState` holding a list of items fetched on mount, and a `useEffect` that refetches when a filter prop changes. Is any of that logic misplaced, or is this correctly screen-shaped?</summary>

This is correctly screen-shaped as long as the fetch-and-filter logic itself is a single, non-reusable concern. If a second screen needs the same fetch-and-filter behavior, or if the filtering logic grows real rules (not just "call the API with this param"), it's a signal to extract a `useFilteredList`-style hook — not because the current file is wrong, but because a second caller has appeared. See [L06](./L06-extract-for-a-seam.md).
</details>

<details><summary>Why can't `PlaybackEngine.ts`'s core loop just be a `useEffect` with `requestAnimationFrame` inside a hook?</summary>

It could be — plenty of RAF loops live inside hooks and that's fine at lower frequencies or shorter lifetimes. The reason this one specifically doesn't is that its events need to reach multiple independent consumers (scrubber position, buffered-range indicator, a mini-map thumbnail) without forcing all of them to re-render on every 60Hz tick, and because the engine's play/pause/seek state needs to survive the owning component being torn down and remounted (route change, error boundary reset) without losing playback position. A hook resets with its component; this engine is a resource the component borrows, not one it owns.
</details>

<details><summary>You find a component in `frameExtractionService`'s call sites that takes no props and internally calls `frameExtractionService.getFrame(currentVideoId)` using a value from a global store. Is this a violation of "component," and if so, what shape is it actually?</summary>

It's a shape mismatch, not necessarily a bug. It's doing two jobs — fetching (service-consumption, which is data-shaped logic) and rendering (component-shaped). The fix isn't automatically "add a prop" — sometimes the right move is extracting a small hook (`useCurrentFrame()`) that owns the store read and the service call, leaving the component itself taking a `frame` prop and rendering it. That gives you a hook, a component, and a composition point, instead of one module doing all three jobs at once.
</details>

<details><summary>Is `usePhaseMarking` correctly a hook, or should its validation logic (`canMarkPhase`) be pulled out further?</summary>

`usePhaseMarking` is correctly a hook — its state resets appropriately with the screen. Whether `canMarkPhase` should be pulled out *of the hook* into a standalone pure function is a separate, smaller decision, and it's the subject of [L06](./L06-extract-for-a-seam.md): pull it out only when you want a second caller (a test, or a second screen) for the rule in isolation, not because "pure functions belong in their own file" as a blanket policy.
</details>

<details><summary>A provider component wraps the whole app, holds `useState` for the current user session, and never unmounts in practice. Hook, component, service, or something else?</summary>

Something else — providers are named explicitly in "When this is wrong" as a fifth pattern. It renders (it wraps `children`), which makes "hook" wrong, but its state genuinely outlives any component below it in the tree, which makes plain "component" incomplete too. Call it what it is: a service wearing a component's interface for React's sake, and judge the state-management half by service standards (does it need to be a singleton, does it reset correctly on logout) rather than component standards.
</details>

## Terms used

See [../dictionary.md](../dictionary.md) for definitions of: hook, component, screen, service, singleton, pub/sub, cache-aside, rAF loop, HOC, provider.

## Going deeper

- [L01 — A Boundary Is Not Free](./L01-cost-of-a-boundary.md) — before you commit to any shape, confirm the split itself is worth its ongoing cost.
- [L06 — Extract for a Seam](./L06-extract-for-a-seam.md) — the test-driven case for pulling logic out of a screen into its own hook or pure function.
- [L07 — Premature Abstraction](./L07-premature-abstraction.md) — why a single-consumer "service" or "shared hook" is often worse than leaving the logic where it is.
- [L08 — The God Component](./L08-god-component.md) — the systematic method for splitting a 1,678-line screen once you've tagged its shapes.
- [L09 — Boundaries Under Change](./L09-boundaries-under-change.md) — what it looks like when a shape decision that was right on day one stops being right.
- [../../react/_index.md](../../react/_index.md) — for the render-cycle mechanics behind why `PlaybackEngine.ts` needed to live outside React.
- [../../frontend-architecture-tradeoffs/_index.md](../../frontend-architecture-tradeoffs/_index.md) — for how shape decisions compound into a codebase's overall architecture.
