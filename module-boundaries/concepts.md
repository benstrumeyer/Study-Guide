# Concepts — Module Boundaries

Every boundary you draw costs something. An import line, a layer of indirection, a name that must stay accurate, and two halves that will drift apart the moment one of them changes without the other. That cost is real and permanent; the benefit is speculative and conditional. So the question is never "should I split this file" — it is "does this particular split pay for its own upkeep, given what I know about how this code changes." A guide that answers with a line count has answered the wrong question. This one answers with the reasoning.

You already do this well in one half of your codebase and badly in the other, and the split is instructive. `SnowboardingExplained/backend/mobile/src/services/` contains six singletons applying four genuinely distinct patterns — a Map-based registry with animated presets (`globalCameraManager`), pub/sub with an unsubscribe closure (`voice`), cache-aside over disk with exponential-backoff retry (`frameExtractionService`, `poseAnalysisService`), and a pure-function module (`videoMetadataService`). Nobody arrives at four correct patterns by accident. Your instinct for non-React boundaries is sound. Then `VideoCoachScreen.tsx` is 1,678 lines with camera lifecycle, phase marking, and playback braided together — while `usePhaseMarking.ts` (133 lines) and `useContextCollection.ts` (132) prove you extract cleanly the moment you can *see* the seam. The gap is not skill. It is that React hides its seams better than a service layer does.

**Companion guides:** [refactoring](../refactoring/_index.md) for the mechanics of moving code safely, [frontend-architecture-tradeoffs](../frontend-architecture-tradeoffs/_index.md) for the layer above this one, [testing-strategy](../testing-strategy/_index.md) because testability is the sharpest boundary detector you have, and [data-modeling](../data-modeling/_index.md) plus [api-design-beyond-rest](../api-design-beyond-rest/_index.md) — both of which are boundary problems wearing different hats. Start at [Rung 1](./lessons/L01-cost-of-a-boundary.md); the [rubric](./rubric.md) tells you where you actually are.

---

## Rung 1 — [Beginner] A boundary is not free

**Cluster:** The permanent costs of a split — import graph edges, indirection when reading, name maintenance, and drift between the two halves. The asymmetry between cost (certain, ongoing) and benefit (probable, conditional). Why "it's cleaner" is not a reason, and what a reason actually looks like.

**Handle:** Open `videoMetadataService.ts`. It is a class wrapping six pure functions with no instance state. Count what the class buys you: nothing. It costs you a `new`-or-singleton decision, a `this.` on every call, and a shape that implies state where none exists. Convert it to named exports and notice that nothing downstream cares. That is a boundary you were paying for and not using.

The cost of a boundary is easiest to feel when you read code you did not write yesterday. A single file lets you answer "what happens when the user taps record" by scrolling. Two files make you jump, hold a mental stack, and trust that the name on the other side is still accurate. Multiply by six files and you have bought yourself a treasure hunt. That cost is not eliminated by good naming — good naming only makes it survivable. The benefit side has to be equally concrete: this half is now independently testable, or two callers genuinely need it, or the two halves change on different schedules for different reasons. "Separation of concerns" said abstractly is not a benefit, it is a slogan you can apply to any two lines of code.

Where this rung is wrong: sometimes you should split before you can justify it, because the cost of *not* splitting compounds nonlinearly. If a file is growing by 200 lines a week and you already can't hold it in your head, the disciplined "wait for a second caller" answer will let it reach 1,678 lines. The honest framing is that early splits are a bet, and bets should be small and reversible — extract one hook, not a folder structure.

```mermaid
graph LR
  A["one file<br/>read: scroll"] -->|split| B["file A"]
  A -->|split| C["file B"]
  B -.->|import + jump| C
  C -.->|"name must stay true"| B
```
*Every split trades scrolling for jumping, plus a name you now have to maintain.*

---

## Rung 2 — [Novice] Naming is the test

**Cluster:** Naming as a design instrument rather than a labelling chore. The rule that if you cannot name the extracted thing precisely, you have not found a boundary — you have found a line range. Why `utils.ts`, `helpers.ts`, and `common/` are confessions. Naming by what a thing *is for*, not what it *contains*.

**Handle:** Grep your mobile and web trees for `utils`, `helpers`, `common`, `shared`, and `misc`. For each file, try to write one sentence: "this module exists to ___." Any file where the sentence needs an "and" is two modules. Any file where you can't write the sentence at all should be dissolved back into its callers.

`usePhaseMarking` is a good name because it names a job, and the name predicts the contents: it will hold the marks, expose a way to add and remove them, and know what a phase is. Compare it to a hypothetical `useVideoStuff` — the name tells you nothing, which means the boundary encodes nothing, which means anything can be added to it without ever feeling wrong. That is the real failure mode of a bad name: it removes the resistance that would otherwise tell you the module is drifting. A precise name is a wall. A vague name is a fog.

The practical technique is to name before you cut. Sit with the file and say out loud what you're about to pull out. If the sentence is "the camera stuff," keep sitting. If it becomes "everything that decides which camera preset is active and animates between them," you have `useCameraPreset` and you can now see exactly which lines belong to it — and, importantly, which adjacent lines do *not*, which is the part naming buys you that line-counting never will.

Where this rung is wrong: some genuinely miscellaneous code exists, and forcing a grand name onto it is worse than admitting it. A `formatDuration`/`clamp`/`lerp` file is fine as `math.ts` or `format.ts` — small, pure, dependency-free, and everyone knows what's in it. The confession-flavour of `utils.ts` comes from it being a *dumping ground with imports*, not from it being small and generic.

---

## Rung 3 — [Novice] One reason to change

**Cluster:** The single-responsibility idea reduced to something operationally usable. Spotting a file that changes for two unrelated reasons by looking at its actual edit history. "Changes together" as a stronger signal than "looks similar." Coupling and cohesion without the vocabulary lecture.

**Handle:** Run `git log --follow -p` on `VideoCoachScreen.tsx` and classify the last twenty commits by *why*: camera behaviour, phase-marking behaviour, playback behaviour, styling. If those four buckets are all non-empty, you have four reasons to change in one file, and the buckets are your seams — already discovered for you by history, without you having to guess.

The reason "one reason to change" beats "one thing per file" is that it points at the future rather than the present. Two functions that look similar today might diverge tomorrow because they answer to different stakeholders — a retry policy and a cache policy both look like "resilience" until the product decides retries should surface a toast and caching should not. Conversely, two chunks that look nothing alike belong together if every change to one forces a change to the other. `poseAnalysisService`'s backoff logic and its disk cache look different, but they change together whenever the analysis API's failure semantics change, and splitting them would create two files that can only be edited as a pair. That pairing is the actual thing to avoid.

The tell for a wrong split is the coordinated edit: you change file A, and you *always* have to open file B. If that happens three times, the boundary between them is fictional and you should merge (see Rung 9). The tell for a missing split is the opposite — you open a file to change one thing and have to scroll past a thousand lines of unrelated concerns, or worse, you fear touching it because you don't know what else lives there.

Where this rung is wrong: history is a weak signal on young code. A file with six commits tells you nothing about its change axes, and applying this rung to a two-week-old feature produces splits based on noise. On new code you're back to reasoning from intent — which is less reliable, and is exactly why early boundaries should be cheap to reverse.

---

## Rung 4 — [Intermediate] The four shapes in a React codebase

**Cluster:** Logic without UI is a hook. UI without logic is a component. Data plus navigation plus composition is a screen. Stateful, long-lived, and indifferent to React is a service. Picking the shape *first*, and the specific pathologies of picking wrong.

**Handle:** Take the three concerns in `VideoCoachScreen.tsx` and assign each a shape before writing a line. Camera lifecycle: does it outlive the screen? If a preset should survive navigation, it is a service (you already built `globalCameraManager` for exactly this). Phase marking: state plus rules, no UI — a hook, and you already have it. Playback: does it need a frame loop? Then it is a service with an event surface, the way `PlaybackEngine.ts` is in the web app.

`PlaybackEngine.ts` is the strongest boundary in your codebase and it is worth naming why. It is 1,086 lines, it lives deliberately outside React, it owns its own rAF loop, and it talks to the world through an event union rather than props. That is the "service" shape chosen correctly: the thing is stateful, its lifetime is not a component's lifetime, and its update frequency (60Hz) is hostile to React's rendering model. Had it been a hook, every frame would have been a render. The shape decision *is* the architecture decision — the file organisation just follows it.

The pathologies are predictable. Logic put in a component becomes untestable without a renderer (Rung 6). A hook that should have been a service dies and resurrects with the component, losing state you needed — you will feel this the first time a preset resets on navigation. A service that should have been a hook becomes a global singleton nobody can reset between tests, and now your tests have ordering dependencies. And a "component" that fetches, navigates, and composes is a screen pretending to be reusable; the giveaway is that it takes zero props and can only be rendered in one place.

```mermaid
graph TD
  Q1{"Does it render?"}
  Q1 -->|no| Q2{"Outlives the component?"}
  Q1 -->|yes| Q3{"Owns data or navigation?"}
  Q2 -->|yes| S["service<br/>PlaybackEngine, globalCameraManager"]
  Q2 -->|no| H["hook<br/>usePhaseMarking"]
  Q3 -->|yes| SC["screen"]
  Q3 -->|no| C["component"]
```
*Two questions decide the shape; file layout is downstream of the answer.*

Where this rung is wrong: the four shapes are a starting grammar, not a taxonomy of everything. Context providers, render-prop wrappers, HOCs for navigation, and platform-bridge modules all sit awkwardly across the lines, and forcing them into a shape produces worse code than letting them be what they are. Also, small screens legitimately hold their own logic — extracting a 12-line `useToggle` out of a 90-line screen is ceremony.

---

## Rung 5 — [Intermediate] Colocation

**Cluster:** Files that change together live together. Why organising by technical layer (`components/`, `utils/`, `types/`, `styles/`) degrades as the codebase grows, why feature-shaped folders usually win, and the specific situations where the layer split is genuinely right.

**Handle:** Pick one feature in the mobile app — phase marking is the cleanest — and list every file you'd have to open to change it. If they span four top-level directories, try physically moving them into `src/features/phase-marking/` and see what breaks. If the answer is "only import paths," the feature was already cohesive and the folder structure was lying about it.

The argument against layer folders is not aesthetic, it is about the cost of a change. A layer structure optimises for "show me all the components," which is a question nobody asks. A feature structure optimises for "show me everything about phase marking," which is the question every change starts with. As the codebase grows, layer folders grow linearly in width while the distance between co-changing files grows too — you end up with `components/PhaseMarker.tsx`, `hooks/usePhaseMarking.ts`, `types/phase.ts`, and `utils/phaseGeometry.ts`, four directories deep in a tree, all edited in the same commit, forever.

Colocation also enforces honesty about coupling. When phase-marking files live in one folder, an import that reaches *out* of that folder is visible, and an import that reaches *in* from elsewhere is a signal that the folder's public surface needs to be deliberate rather than accidental. That is where an `index.ts` barrel earns its keep — not as ceremony, but as the one place that says "these three things are the API; everything else here is mine."

```mermaid
graph LR
  subgraph "by layer — one change, four folders"
    L1[components/] --- L2[hooks/]
    L2 --- L3[types/]
    L3 --- L4[utils/]
  end
  subgraph "by feature — one change, one folder"
    F["features/phase-marking/<br/>PhaseMarker.tsx<br/>usePhaseMarking.ts<br/>types.ts<br/>index.ts"]
  end
```
*The same four files, arranged for browsing versus arranged for changing.*

Where this rung is wrong: layer folders are correct when the layer really is the unit of reuse. A design system's `components/` is right, because a button genuinely serves every feature and belongs to none. Truly generic infrastructure — an HTTP client, a logger, a date formatter — belongs in a layer folder for the same reason. The failure is applying feature-folders to shared code, which produces a `features/` directory where every feature imports from three others. And there is a real transitional cost: reorganising a working tree mid-project burns a day, breaks everyone's muscle memory, and makes every open branch conflict. Sometimes the right call is "new code goes in features/, old code stays put," even though the mixed tree looks ugly.

Related: [monorepos](../monorepos/_index.md) is this same argument one altitude up, where the boundary is a package rather than a folder.

---

## Rung 6 — [Intermediate] Extract for a seam

**Cluster:** The most defensible reason to split is that you need a place to test. How untestable logic reveals boundaries nothing else would show you. Why "I can't test this without mounting a screen and a camera" is the strongest extraction signal available.

**Handle:** Try to write a test for the phase-ordering rules currently living inside `VideoCoachScreen.tsx`. Notice how much you have to stand up to get there — a renderer, navigation context, a camera permission mock. Every mock in that list is naming a dependency the logic does not actually need. Delete the mocks by moving the logic out; the resulting module boundary is the one the test asked for.

Testability is a boundary detector because a test is just another caller, and a second caller is exactly what proves a boundary is real (Rung 7). The difference is that the test caller is available today, deliberately, on demand. When you cannot test something without an enormous fixture, the fixture is a map of the accidental coupling — the logic has been made to depend on things it does not conceptually need, and each of those dependencies is a wall you can knock down.

```ts
// before: the rule is trapped inside the screen
// ...somewhere in VideoCoachScreen.tsx, line ~900
const canMarkPhase = (t: number) =>
  marks.every(m => Math.abs(m.time - t) > MIN_GAP) &&
  t > 0 && t < duration;

// after: a module with one job and an obvious test
// features/phase-marking/rules.ts
export interface PhaseMark { id: string; time: number }

export function canMarkPhase(
  marks: readonly PhaseMark[],
  t: number,
  duration: number,
  minGap = 0.25,
): boolean {
  if (t <= 0 || t >= duration) return false;
  return marks.every(m => Math.abs(m.time - t) > minGap);
}
```

The extracted version takes its world as arguments, which is what made it testable and also what made it a module. Note the direction of causation: you did not extract it and then discover it was testable. You wanted the test, and the test told you where the line was.

Where this rung is wrong: not everything needs a test, and "extract so I can test it" can be used to justify shattering a cohesive component into a dozen pure functions that are individually verified and collectively meaningless. Integration-level tests that drive the real screen often catch more real bugs than the unit tests these extractions enable. Use this rung on logic with *rules* — ordering, validation, state machines, arithmetic — not on glue.

Related: [writing-good-tests](../writing-good-tests/_index.md) and [testing-strategy](../testing-strategy/_index.md).

---

## Rung 7 — [Advanced] Premature abstraction

**Cluster:** The rule of three and why the second caller must actually exist rather than be forecast. How a shared module with one consumer becomes a liability. The DRY misreading — duplication of *text* versus duplication of *knowledge* — that causes most bad abstractions.

**Handle:** Find something in your tree that is shared, generic, and configurable, and count its real callers. If the answer is one, inline it back into that caller and watch how much simpler both files get. This is a subtractive exercise, and it is the one most engineers never practise.

DRY is about knowledge, not characters. Two functions with identical bodies that encode two different business facts are not duplication; they are a coincidence, and merging them creates a module that must serve two masters. You'll know it happened because the merged function grows a boolean parameter, then a second one, then an options object, and each new flag is a place where one caller's needs were bolted onto the other's. The abstraction is now more complex than the duplication it replaced, and it is *harder to delete*, because two features depend on it.

```ts
// the shape of a premature abstraction, three flags deep
export function processFrames(
  frames: Frame[],
  opts: { extract?: boolean; analyze?: boolean; cache?: boolean; retry?: boolean },
): Promise<Result> { /* four branches, no caller uses more than two */ }
```

The reason a single-consumer shared module is worse than duplication is that it makes the wrong change easy. Copied code invites you to edit one copy and leave the other — which is sometimes exactly right, because the two copies were diverging anyway. Shared code forces every change through one door, and when the two callers genuinely need different behaviour, the door grows a parameter. Your services avoided this well: `frameExtractionService` and `poseAnalysisService` both do cache-aside, and you did *not* extract a `CacheAsideService` base class. They share a pattern, not a piece of knowledge. That was the right call.

Where this rung is wrong: some abstractions must be built before the second caller, because retrofitting them is prohibitively expensive. Auth, logging, error taxonomies, and anything touching a wire format are worth designing up front — the third caller arrives after the format is frozen, and "we'll generalise later" means "we'll have three incompatible shapes forever." The rule of three is for behaviour you control and can cheaply change, which is most but not all of an app.

Related: [refactoring](../refactoring/_index.md), [software-engineering-fundamentals](../software-engineering-fundamentals/_index.md).

---

## Rung 8 — [Advanced] The god component

**Cluster:** How a file reaches 1,678 lines one defensible decision at a time. Finding real seams by looking at state clusters, effect groupings, and prop-drilling paths. Splitting incrementally, under green tests, without a big-bang rewrite.

**Handle:** In `VideoCoachScreen.tsx`, list every `useState` and every `useEffect`, and draw lines between the state each effect reads or writes. The graph will not be connected — it will be three clumps with a couple of bridges. The clumps are your modules; the bridges are the interface you have to design. Extract the smallest clump first, ship it, then do the next one.

Nobody writes a 1,678-line file. They write a 300-line screen, then add a camera preset because it needs the camera ref that's already here, then add phase marks because they need the playback position that's already here, then add a save flow because it needs both. Each step is locally correct — reaching for state that already exists is *cheaper* than plumbing it somewhere new. The file grows precisely because it is convenient, and the growth is invisible until someone reads it cold.

State-and-effect clustering finds the seams because React's real dependency graph is written in those hooks, not in your mental model. Two `useState` calls that no single effect or handler touches together are, in fact, independent features sharing a file. Prop drilling is the other tell: a prop that a component takes only to hand to a child is telling you the child needs a different data source — a context, a hook, or the service that owns the value.

```mermaid
graph TD
  subgraph camera
    cs1[cameraRef] --- ce1[permission effect]
    cs1 --- ce2[preset effect]
  end
  subgraph "phase marking"
    ps1[marks] --- pe1[persist effect]
    ps2[activePhase] --- pe1
  end
  subgraph playback
    bs1[position] --- be1[tick effect]
    bs2[isPlaying] --- be1
  end
  ce2 -.->|"reads position"| bs1
```
*Three state clusters, one dotted bridge — the bridge is the only interface you have to design.*

Do it incrementally and in this order: extract pure rules first (no React, safest), then hooks (behaviour, testable), then presentational components (visual, most likely to churn), leaving the screen as composition. Each step should be shippable on its own. A big-bang rewrite of a 1,678-line screen means a week-long branch, an unreviewable diff, and a class of regressions nobody can attribute.

Where this rung is wrong: some large files are fine. A file that is long because it contains one long linear process — a wizard, a big form, a state machine's transition table — has one reason to change and splitting it just distributes the process across files where you can no longer read it in order. Length is a symptom, not the disease. Check for tangled concerns before you check for lines.

Related: [refactoring](../refactoring/_index.md), [reading-codebases](../reading-codebases/_index.md).

---

## Rung 9 — [Expert] Boundaries under change

**Cluster:** How a boundary erodes over time. What a leaky one feels like — pass-through props, a hook that needs five arguments, circular imports, a module you can't change without opening its caller. When to merge two modules back, and why deleting a boundary is a legitimate, senior move.

**Handle:** Find any hook or module in your tree that takes four or more arguments. For each argument, ask whether the module *uses* it or merely *forwards* it. Every forwarded argument is the boundary telling you it is in the wrong place — it is sitting between two things that need to talk directly.

Boundaries erode because requirements move and the split does not. A hook extracted for one caller acquires a second caller with slightly different needs, so it grows a parameter; then a third, so it grows a callback; then the callers start needing to know the order in which its effects run, which means the encapsulation is already gone even though the file separation remains. That is the worst state: the cost of the boundary is still being paid, and none of the benefit is left.

The felt symptoms are specific and worth memorising. Pass-through props mean the boundary is in the wrong position on the tree. A five-argument hook means it does not own enough to be a unit. A circular import means the two modules are one module that has been cut in the wrong place — and unlike the others, this one the compiler will tell you about, usually as a mysterious `undefined` at module-init time rather than an honest error. And the quiet one: if you have never been able to change module A without opening module B, they were never two things.

Merging is the fix and it should not feel like defeat. Good engineers reverse boundary decisions routinely, because a boundary is a hypothesis about how code will change, and hypotheses about the future are wrong at a normal, healthy rate. The mistake is treating an existing split as evidence that the split was correct — it is only evidence that someone once thought so. Your four unreachable screens and the one-line broken `PerfectPhaseDetailScreen.tsx` are the extreme version of this: boundaries that outlived not just their justification but their callers, kept because deleting felt riskier than leaving. It is not. Delete them; git remembers.

Where this rung is wrong: churn has a cost too. A boundary that is 80% right and stable is better than a quarterly re-litigation that keeps everyone re-learning the tree. Reverse a boundary when it is actively producing bugs or blocking a change, not when it is merely inelegant. And on a team, a boundary that other people have built habits around is more expensive to move than the code alone suggests — which is Rung 10's problem.

Related: [design-docs-adrs](../design-docs-adrs/_index.md) for recording why a boundary exists, so the next person can tell an intentional one from an accident.

---

## Rung 10 — [Master] Designing for a team

**Cluster:** Module structure as a communication mechanism. Making the right thing the easy thing. Folder conventions that survive people who did not write them. Reviewing someone else's boundary decision without bikeshedding.

**Handle:** Write the shortest possible `ARCHITECTURE.md` for one of your repos: where a new feature goes, what belongs in a service versus a hook, and one worked example. Then hand a small feature to someone else — a contractor, a future you, an agent — and see whether they put it in the right place. Every place they got wrong is a place the structure failed to communicate, not a place they failed to read your mind.

Structure is the highest-leverage documentation you have because it is the only kind people cannot skip. If services live in `services/` and every one is a singleton with a clear lifecycle, the seventh service will follow the pattern without anyone being told — your six existing services are already doing that work. The corollary is that inconsistency teaches too: mobile styling split between `twrnc` in 9 files and `StyleSheet.create` in 23 tells every newcomer that either is fine, which guarantees the split persists and widens. Pick one, write down why in a line, and convert opportunistically. The value is not the CSS; it is removing a decision from every future file.

Making the right thing easy is the design goal. If dropping a file in the correct folder is more work than dropping it in the wrong one, the wrong one wins under deadline, every time. Barrels that export a feature's public surface, a template folder, a lint rule that forbids importing across feature internals — these are not bureaucracy, they are the difference between a convention that holds and one that is aspirational. But keep the enforcement proportional: a lint rule for the boundary that actually matters, prose for everything else.

Reviewing boundaries well is mostly about knowing which ones are load-bearing. Where a file lives is cheap to change later and not worth a comment. What a module's public surface is, whether a service is a singleton, and whether a shared module has one consumer or three are expensive to change later and worth pushing on. The useful review question is not "should this be split" but "what change would this make hard?" — it is answerable, it is about the code rather than taste, and it gives the author something to respond to. And when you push back on a boundary, say what you would accept; a review comment that only says "this feels wrong" is a bikeshed with extra steps.

Where this rung is wrong: conventions imposed on a team that did not agree to them decay into a tax people route around, and the routing-around is worse than the original inconsistency. Structure changes need buy-in proportional to their blast radius. Also, a two-person project does not need this rung at all — the coordination cost you are optimising away does not exist yet, and the ceremony is pure overhead.

Related: [code-review](../code-review/_index.md), [engineering-communication](../engineering-communication/_index.md), [staff-level-thinking](../staff-level-thinking/_index.md).
