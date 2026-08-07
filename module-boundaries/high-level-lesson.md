---
title: Module Boundaries — High-Level Lesson
---

# Module Boundaries: Where to Cut, and Why You Already Know Half of This

## Orientation

You asked for this one in your own words: "we need to figure out how to structure the modules too, i don't know anything about that. when to split etc." Before we go anywhere, I want to correct the premise, because it's wrong in a way that matters for how you should read the next ten parts.

I went through `SnowboardingExplained` — both the mobile app and the web app — before writing this. Here's what I found. Your `backend/mobile/src/services/` folder has six singleton classes, and they are not six copies of the same idea. `globalCameraManager` is a Map-based registry driving animated presets. `voice` is pub/sub with an unsubscribe closure. `frameExtractionService` and `poseAnalysisService` both do cache-aside with on-disk backing, and the pose one adds exponential backoff retry on top. `videoMetadataService` is a pure-function module that happens to be wrapped in a class. That's four genuinely different architectural patterns, chosen correctly for four genuinely different problems, sitting in one folder. Nobody who "doesn't know anything about" module structure produces that. Your instinct for service-level boundaries — for the stuff that lives outside components, that owns state or coordinates I/O or manages a lifecycle — is sound. It's not beginner-sound. It's the kind of judgment that usually only shows up after someone has been burned by getting it wrong a few times.

Your web app's `PlaybackEngine.ts` is even more telling: 1,086 lines, deliberately outside React, running its own requestAnimationFrame loop with an event union for state transitions, because a 60Hz update loop and React's render cycle are hostile to each other and you knew that going in. You also have sixteen well-named custom hooks in that app. That is not "I don't know how to structure modules." That is someone who structures modules well when the module in question isn't a component.

Here's the actual gap, and it's specific: `VideoCoachScreen.tsx` is 1,678 lines, and it's long not because it does one thing at great length but because camera lifecycle, phase-marking logic, and playback control are three different concerns wound through the same file, each reaching into state the others also touch. Meanwhile, in the same codebase, `usePhaseMarking.ts` (133 lines) and `useContextCollection.ts` (132 lines) show you extracting a hook cleanly the moment you could see the seam. So the honest diagnosis isn't "you don't know boundaries." It's "you draw them well for services and hooks, and you don't yet have a reliable method for finding them inside a growing component before the component becomes unmanageable." That's a narrower, more solvable problem than the one you described, and it's the one this guide actually teaches.

There's a second thread worth naming up front. You've flagged API design and data models as areas you're weak in. Those are boundary problems wearing different clothes — an API is a boundary between a client and a server; a data model is a boundary between "what the domain actually is" and "what a row or a type says it is." The same reasoning you'll build here — name the thing precisely, ask what changes together, ask what the real interface is — transfers directly. I'll point at the connection where it's honest, not as a sales pitch but because the mental move really is the same move.

One structural note before we start: this file is not a rulebook. Every heuristic I give you gets its counter-case in the same breath, because a rule without its exception is how people end up with 200 four-line files that all import each other in a circle. The goal is that by the end, you can look at a screen like `VideoCoachScreen.tsx` and know not just "this is too big" — you already know that — but exactly where the real seams are, which of them are worth cutting today, and which ones you should leave alone until the pain shows up on its own.

We'll go rung by rung, beginner to master, the same order as the lesson ladder. Full lessons live at `./lessons/L01-cost-of-a-boundary.md` through `./lessons/L10-designing-for-a-team.md` if you want to go deeper than a spoken pass allows on any one of them. At the end there's a decision checklist you can actually run in your head while staring at a file.

---

## Part 1 — A Boundary Is Not Free

Start here, because it's the thing that gets skipped: every time you split a file, you are not doing a neutral, obviously-good act of tidying. You are making a trade, and one side of that trade is certain while the other is only probable.

The certain side is the cost, and it has four parts. First, you create an edge in the import graph — one more line connecting two files, one more thing that can break when either side changes shape. Second, you add indirection: someone reading the caller now has to also open the extracted file to understand what's happening, instead of just reading top to bottom. Third, the extracted piece needs a name, and that name has to stay honest — the day it stops describing what's actually inside is the day it starts lying to every future reader. Fourth, and this is the one people forget, you now have two files that can drift apart. They started as one coherent idea; nothing enforces that they stay coherent once they're separated.

The benefit — easier testing, clearer ownership, reuse, whatever you're hoping for — is real but conditional. It only pays off if the split actually lines up with how the code changes in the future, and you don't know that for certain at split time. You're placing a bet.

So "it's cleaner" is not a reason to split something. Cleaner is a feeling, and feelings are not free of the four costs above. The reason has to be sharper than that: this thing needs to be testable in isolation, or this thing is reused by a second caller that already exists, or this thing changes for a different reason than its neighbor and the coupled edits are already causing pain.

Here's a small, concrete case from your own code where the trade is basically free. `videoMetadataService` is a class, but if you look inside, there's no instance state — it's six pure functions (extract duration, extract resolution, that kind of thing) wrapped in a singleton for no reason that earns its keep. Converting that to a set of named exports costs you nothing: no state to manage, no lifecycle, nothing downstream that cares whether it's called through an instance or called directly. You'd watch every call site keep working, because the class wrapper was never doing anything except adding one hop between caller and function.

Contrast that with `VideoCoachScreen.tsx`. Nobody woke up one day and decided to write a 1,678-line file. It got there through a long sequence of individually reasonable decisions — each one, at the time, cheaper than the alternative of setting up a new file, a new import, a new prop or context to carry state across. That's the shape early splits take when they're not made: not one bad decision, but many good local ones that compound. This is the case where "it's a small file, don't bother" is wrong — a file that's growing by two hundred lines a month is not on a linear trajectory, it's compounding, and disciplined waiting eventually produces exactly what you have now.

The practical move is to treat early splits as small, cheap, reversible bets rather than permanent architecture. Extract a narrow thing, watch whether the seam holds over the next few weeks of real changes, and if it doesn't, merge it back — that's not a failure, that's the bet not paying off, and you'll see in Part 9 that reversing a boundary is a completely normal and often correct move for senior engineers to make.

```mermaid
flowchart LR
    A[One file] -->|split| B[File A] & C[File B]
    B -.import edge, certain cost.-> C
    C -.two names to keep honest.-> B
```
*A split is one certain cost (the edge, the two names to maintain) against one uncertain future benefit.*

More detail, with the `videoMetadataService` walkthrough in full: `./lessons/L01-cost-of-a-boundary.md`.

---

## Part 2 — Naming Is the Test

Here's a diagnostic that costs nothing and catches almost every bad split before you make it: try to name the thing you're about to extract. If you can produce a precise name — one that tells a reader what's inside without opening the file — you've probably found a real boundary. If the best you can do is `utils.ts`, `helpers.ts`, or a folder called `common/`, you haven't found a boundary. You've found a line range that happened to be sitting next to other line ranges, and you're calling it a module because it needed a file to live in.

`usePhaseMarking` is the good case, already sitting in your codebase. The name tells you the job — this hook marks phases — and it predicts the contents: state for the current phase, a function to advance it, probably some validation about what marks are legal when. You could describe what's inside without opening it, and when you do open it, you're not surprised.

`utils.ts` is the bad case, and it's bad specifically because it removes a signal you need. A precise name creates friction the moment something doesn't belong — if `phaseValidation.ts` starts accumulating a date-formatting helper, that friction is obvious and immediate, because "date formatting" doesn't belong in a name about phase validation. `utils.ts` has no such friction. Everything belongs in `utils.ts`, which means nothing does, which means the file will keep absorbing whatever nobody wanted to name properly, forever, until it's the least-understood, most-imported file in the project.

The move is: name the thing before you cut it, and don't stop at the first name that comes to mind. Keep sitting with it until the sentence describing its purpose has no "and" in it. "Handles phase marking and video export" is two modules pretending to be one, and the tell is right there in the word "and." If you can't remove the "and" no matter how you phrase it, you probably have two things, not one thing with two jobs.

Practically, in a codebase this size, it's worth grepping for `utils`, `helpers`, `common`, and `shared` and, for each hit, writing one sentence: "this module exists to ___." If the sentence is easy and specific, fine — leave it. If the sentence is hard to write, or comes out vague, that file is worth a second look, not because vague names are always wrong but because they're usually the first symptom you can see from the outside.

The counter-case matters here, because this heuristic has a real exception: genuinely miscellaneous, dependency-free helpers are fine to group. A small `format.ts` with a currency formatter, a date formatter, and a truncate-string function is not a smell — none of those three things has any business being colocated with the feature that happens to call them, and there's no more precise name than "formatting helpers" that would actually be true. The smell isn't the grouping, it's the grouping plus imports — the moment a "helpers" file starts pulling in feature-specific types or reaching into other modules' internals, it's stopped being a dumping ground for the miscellaneous and started being a dumping ground for things someone didn't want to think about.

Full lesson, with the grep-and-sentence exercise spelled out: `./lessons/L02-naming-is-the-test.md`.

---

## Part 3 — One Reason to Change

You've heard "single responsibility" phrased as a vague virtue — a module should do one thing. That phrasing is nearly useless in practice because "one thing" is a matter of how you squint. The operational version is sharper: look at how a file actually gets edited over time, and ask *why* each edit happened, not what it touched.

This reframes the whole question. "Looks similar" is a static judgment about code you're reading right now. "Changes together" is a claim about the future — about what's likely to happen the next time a requirement shifts — and that's the thing you actually care about when you're deciding where to draw a line.

Your own `poseAnalysisService` is a good example of two things that look different but belong together. Exponential backoff retry logic and on-disk cache management don't look alike on the page — one's about timing and failure handling, the other's about storage and invalidation. But they move as a pair, because they're both answers to the same underlying question: "what do we do when getting the pose data is unreliable or slow?" A retry policy and a cache policy for the same flaky, expensive operation are one concern, described from two angles. Splitting them apart because they look unrelated line-by-line would break a real boundary, not create one.

The reverse case is what tells you a boundary is missing. If you notice that you can never touch file A without also opening file B — not "sometimes," but as a pattern — that's not two well-separated modules, that's one concern that got filed under two names. The split is fictional; the coupling is real, it's just been made invisible by the file boundary instead of removed by it. The other tell is the one you already know from `VideoCoachScreen.tsx`: scrolling past a thousand unrelated lines to find the twenty you need to change. That's not evidence of "one thing done at length," it's evidence of several things sharing a file that have never needed to change together and are only tangled because nobody separated them.

The concrete exercise, if you want to actually run this rather than eyeball it: `git log --follow -p` on a suspect file, and bucket the last twenty or so commits by their real motivation — not "touched the camera code" but "fixed a bug in phase transition timing," "added a new export format," "adjusted playback speed controls." If those buckets cluster into two or three clearly different reasons, you've found your seams, and they're not guesses — they're derived from what actually happened to the file.

The important caveat: this only works with enough history to be signal rather than noise. Six commits on a two-week-old file is not a pattern, it's a coin flip, and splitting based on that is just as much a guess as splitting on vibes — you're inventing a seam from history that hasn't accumulated enough weight to mean anything yet. Give young code time to show its actual shape before you use its git log as evidence.

Full lesson, with the `git log --follow` walkthrough on `VideoCoachScreen.tsx`: `./lessons/L03-one-reason-to-change.md`.

---

## Part 4 — The Four Shapes

Every piece of frontend logic you write falls into one of four shapes, and the shape decision is not a style preference — it's the architecture decision, made whether you notice it or not. Two questions sort it: does this thing render anything, and does its state need to outlive the component that first asked for it?

Logic with no rendering is a hook. UI with no independent logic is a component. Something that manages data fetching, navigation, and composes several components together is a screen. Something stateful that needs to keep running or keep its state when the component that created it unmounts — a timer, a socket connection, a media engine — is a service.

`PlaybackEngine.ts` is the cleanest illustration you have of the fourth shape done right. It lives outside React entirely: 1,086 lines running its own requestAnimationFrame loop, communicating through an event union instead of props or context. That's not an accident or an over-engineering flourish — a 60Hz update loop fighting React's render cycle is a genuinely bad idea, because React wants to batch and defer, and a playback engine wants to tick on a fixed schedule regardless of what the component tree is doing. Recognizing "this needs to outlive and out-tick the component" and answering with a service, not a hook wrapping some `useEffect` gymnastics, is the correct call, and it's worth noticing that you made it correctly on the web side.

The reason this matters more than it sounds is that getting the shape wrong produces specific, recognizable pathologies, not just vague messiness. Logic that should have been a hook but got embedded directly in a component becomes untestable without mounting the whole component tree. State that should have lived in a service but got put in component state resets the moment the user navigates away and back, which is confusing to debug because the code "looks stateful" but behaves like it forgot everything. A service that should have been scoped to a screen but got written as a true global singleton becomes impossible to reset between test runs or between users in a session. And a "component" that renders nothing and takes zero props that vary is really a service or a hook wearing a component's clothes because that's the shape everyone reaches for by default.

The genuinely hard part of this heuristic is the middle: providers, higher-order components, and platform bridges straddle these categories on purpose, and trying to force them into one bucket usually produces something more awkward than just accepting the straddle. A context provider renders (so it looks like a component) but its entire purpose is to hold and propagate state (so it acts like a service). That's not a failure of the four-shapes model, it's a case where the model correctly tells you the thing is hybrid by nature, and you shouldn't fight that by artificially splitting the provider from its logic just to make each half fit one shape cleanly.

The other place this heuristic misfires is the opposite direction: a twelve-line `useToggle` sitting inside a ninety-line screen doesn't need to become its own hook file just because "logic without rendering is a hook" is technically true. Extraction is a tool for managing complexity, and twelve lines inside ninety isn't complex — pulling it out adds the Part 1 costs (an edge, a name, a file to open) for a benefit that doesn't exist yet. Shape identification tells you what kind of thing you're building; it doesn't obligate you to give every shape its own file the instant it exists.

```mermaid
flowchart TD
    Q1{Does it render?}
    Q1 -->|No| Q2{Outlives the component?}
    Q1 -->|Yes| Q3{Owns data fetching + composition?}
    Q2 -->|Yes| Service[Service: PlaybackEngine.ts]
    Q2 -->|No| Hook[Hook: usePhaseMarking]
    Q3 -->|Yes| Screen[Screen: VideoCoachScreen]
    Q3 -->|No| Component[Component: presentation only]
```
*Two questions — render? outlive? — sort any piece of logic into one of four shapes.*

Full lesson, with the pathology list expanded and more straddling examples: `./lessons/L04-four-shapes.md`.

---

## Part 5 — Colocation

Once you know the shape of a thing, the next question is where it physically lives, and the honest answer for most feature work is: next to the other files that change when it changes, not next to files that merely look similar.

Layer folders — a top-level `components/`, a top-level `hooks/`, a top-level `services/` — organize around a question almost nobody actually asks in day-to-day work: "show me all the components in this app." What you actually ask, constantly, is "show me everything about phase marking" — because that's the unit every real change starts from. You're not touching "components" as a category, you're touching phase marking, and phase marking happens to need a component, a hook, and maybe a piece of a service. Feature folders answer the question you actually have; layer folders answer a question that's mostly academic.

Colocation has a second benefit that's easy to undersell: it makes coupling visible in the direction that matters. When a feature folder's files import from outside the folder, that's an outward-reaching import, and it's legible — you can look at the top of the file and see exactly what this feature depends on beyond itself. When something from outside imports into the folder, that's an inward-reaching import, and it tells you what the folder's public surface actually is, deliberately, rather than by accident. Layer folders don't give you either signal, because everything in `components/` imports from `services/` and vice versa as a matter of course — the folder structure itself carries no information about what's actually coupled to what.

A useful exercise on a real feature: list every file you'd need to open to change phase marking end to end — the hook, the component that renders the phase indicator, the validation rules, the type that describes a phase, maybe a piece of the screen that wires it up. If that list spans four different top-level directories, that's worth noticing, and the fix worth trying is moving those files into one `phase-marking/` folder and seeing whether anything actually breaks. Usually nothing does, because the imports were already the real relationships — you're just making the folder structure admit what was already true.

Two honest exceptions keep this from being a blanket rule. First, some things genuinely are the unit of reuse across every feature — a design system's button and input primitives, a shared HTTP client, a logger. Those belong in a layer folder precisely because their whole value is being the same thing everywhere, not being colocated with any one feature; forcing them into a feature folder would be optimizing for a question nobody's asking, in the other direction. Second, mid-project reorganizations are expensive in a way that's easy to underestimate from a whiteboard: they burn a day of someone's time, and they collide with every branch that's open at the time, because everyone else's diffs assume the old paths. In practice, "new code goes into `features/`, old code stays where it is until it's touched anyway" is often the correct, if slightly ugly, compromise — better than either a big-bang migration or leaving the layer structure in place out of inertia.

Full lesson, with the file-listing exercise and a before/after folder tree: `./lessons/L05-colocation.md`.

---

## Part 6 — Extract for a Seam

Here's the most defensible reason to pull something out of a larger file, and it's more specific than "it would be cleaner": you want to test it, and testing it in place isn't possible or isn't clean, because in place means dragging along a screen, a navigation context, a camera permission, and half a dozen other things that have nothing to do with the actual logic you're trying to verify.

A test is really just a second caller — one that shows up on demand, calls the thing with specific inputs, and checks the output, exactly like any other caller would, except it's available right now instead of waiting for a user to trigger the path in the app. If a piece of logic is genuinely hard to get a second caller in front of, that's informative, and the reason is usually that the logic isn't actually isolated — it's reaching into things it doesn't conceptually need.

There's a diagnostic hiding inside this: look at how long the mock list gets when you try to write the test. A short mock list means the logic's real dependencies are few, and extraction will be clean. A long mock list — mock the camera, mock navigation, mock three different context providers — is a map of accidental coupling. Each entry on that list is a dependency the logic doesn't conceptually need but currently can't run without, because it's tangled with things that happen to be nearby rather than things it actually requires.

The clean version of this move, plausible for a file like `VideoCoachScreen.tsx`: something like a `canMarkPhase` function — deciding whether the current phase transition is legal given the current state — is a rule, not glue. Pulled out of the screen into its own module, it takes its inputs as arguments (current phase, requested phase, whatever context the rule actually needs) instead of reaching into component state or a ref. Once it takes its world as arguments, you can call it from a test with five different phase combinations in about ten lines, no camera, no navigation, no screen mount required.

The causal order matters more than it sounds like it should. You didn't decide "this deserves its own file" and then, separately, decide to write a test for it. You wanted the test — you wanted a fast, isolated way to check that phase transitions behave correctly — and *wanting the test* is what showed you where the line actually was. That's a different, more reliable process than staring at a long file and guessing where it "feels" like it should split. The desire for a seam finds the seam; the seam doesn't announce itself first.

The failure mode of this heuristic is real and worth naming plainly: it's tempting to use "testability" as license to shatter a cohesive piece of UI into a pile of pure functions, each individually testable, each passing its own little test, that together mean nothing and require reading four files to understand what the screen actually does. Ten green tests on ten fragments is not the same as confidence that phase marking works, and sometimes an integration test that exercises the whole flow catches more real bugs than the sum of the unit tests on its pieces, precisely because it's testing the seams between the fragments rather than the fragments themselves. Apply this move to rules — ordering logic, validation, state machines, anything with branches and edge cases worth enumerating — not to glue code whose only job is wiring one thing to another.

Full lesson, with the `canMarkPhase` extraction worked through in more detail: `./lessons/L06-extract-for-a-seam.md`.

---

## Part 7 — Premature Abstraction

The rule of three gets repeated so often it's become background noise, but the part that actually matters is usually left out: the second caller has to actually exist, right now, in real code you can point to. Not "I can imagine needing this elsewhere" — an actual second call site, today.

The reason DRY gets misapplied so often is that people apply it to characters instead of knowledge. Two functions that happen to have identical bodies are not necessarily duplicating the same idea — they might be encoding two different business facts that currently look the same by coincidence. If you merge them because the code is identical, you've created a module that serves two masters, and the moment those two facts diverge even slightly, you watch the shared module grow a boolean parameter to handle the difference, then a second boolean for the next divergence, then an options object once two booleans stopped being manageable, and eventually you're reading a function whose signature is longer than either of the two original bodies were.

The other failure mode is subtler and worse: a shared module with exactly one real consumer is worse than the duplication it replaced, not just equal to it. It looks reusable — the name, the location, the exported API all say "generic, shared thing" — but it's shaped entirely by one caller's needs. That's dangerous specifically because the wrong change becomes the easy change: someone editing it for the one real consumer has every reason to believe they're editing shared infrastructure, and no signal telling them they're actually one-and-only-one-caller away from just editing that caller's own logic. It's also harder to delete than duplicated code, because "shared module" reads as a designed thing that other code might secretly depend on, whereas duplicated code reads, correctly, as something you can freely change in one place without fear.

You've actually gotten this one right already, and it's worth pointing at directly: `frameExtractionService` and `poseAnalysisService` share a pattern — cache-aside, check disk before recomputing — but you didn't extract a shared base class or a generic `CacheAsideService` for them to both inherit from. That restraint was correct. The two share a *pattern*, not a *fact*. If you'd built the shared base class, the first time frame extraction needed a different cache invalidation strategy than pose analysis — and given that one has retry logic layered on top, that's likely — you'd be threading a special case through a class built to look general, for the sake of two callers who never actually needed to be coupled.

The clean way to check whether an existing shared module has drifted into the one-consumer trap: if you suspect it, inline it back into its single real caller and look at both sides. If both simplify — the shared module's abstraction disappears and the caller reads more directly — that's confirmation the abstraction wasn't earning its keep. If inlining makes things messier, the abstraction was real.

None of this means "always wait for three." Some things genuinely deserve design up front because retrofitting them later is prohibitively expensive across a whole codebase: authentication, logging, an error taxonomy, a wire format for an API. Getting those wrong isn't "duplicated code you can clean up later," it's an inconsistency baked into every call site that used the old shape, and unwinding that later touches far more files than designing it well the first time would have. The rule of three is about business logic and feature code, where the cost of waiting is low and the cost of guessing wrong is a boolean creeping into a shared function. It's not a blanket argument against ever thinking ahead.

Full lesson, with the inline-and-compare exercise spelled out: `./lessons/L07-premature-abstraction.md`.

---

## Part 8 — The God Component

This is the direct one: `VideoCoachScreen.tsx`, 1,678 lines. I want to be precise about what the actual problem is, because "it's too long" is true but not useful — length is a symptom, and treating the symptom without finding the disease just produces four shorter files with the same tangle spread across them.

Files like this don't happen through one bad decision. They happen because, at every individual moment along the way, reaching for state that's already sitting in the file is cheaper than the alternative — setting up a new hook, threading a prop, wiring a context. Each of those decisions was locally correct. The camera needs a piece of state; there's already a `useState` two lines up that's almost right for it; using it is faster than designing a clean interface. Do that consistently for months and you get exactly what you have: not one wrong call, but hundreds of individually reasonable ones that never had a reason to stop compounding.

The way to find the real seams — not guessed seams, actual ones — is to graph every `useState` in the file against every `useEffect` that reads or writes it. Do this literally, even just as a scratch list: for each piece of state, which effects touch it. When you look at the resulting graph, it will not be one connected blob. It'll usually be three clumps, each a genuinely separate concern — camera lifecycle state and the effects that manage it, phase-marking state and its effects, playback state and its effects — connected by a small number of bridges, places where, say, phase marking needs to know the current playback position, or camera readiness needs to gate whether phase marking is even possible. Those bridges are not incidental — they're the only real interface you need to design. Everything else in each clump can move together into its own hook without needing to negotiate with the other clumps at all.

The other visible tell, alongside the state graph, is prop drilling — if you find yourself passing the same three or four values down through two or three layers of local sub-components just so a deeply nested piece of UI can read them, that's the same signal from a different angle: state that's declared in the wrong place relative to where it's actually used.

Once you've found the clumps, the order of extraction matters, and it's not "components first." Pure rules first — things like `canMarkPhase`, decision logic with no side effects, the kind of thing Part 6 already showed you how to pull out and test. Then hooks — package each clump's state and effects into `useCameraLifecycle`, `usePhaseMarking` (which, again, you've already built once), `usePlaybackControl`. Then presentation — components that just receive the hook's outputs as props and render them, no logic of their own. What's left in the screen file at the end is composition: call the three hooks, wire their outputs into the presentational pieces, handle the couple of bridge cases where one hook's state needs to inform another. Each of those steps is independently shippable — you can extract the rules, ship that, extract one hook, ship that, without needing the whole restructuring done before any of it is safe to merge.

```mermaid
graph TD
    subgraph Camera clump
        C1[cameraReady] --- C2[useEffect: init camera]
        C1 --- C3[useEffect: cleanup]
    end
    subgraph Phase clump
        P1[currentPhase] --- P2[useEffect: validate transition]
        P1 --- P3[useEffect: persist mark]
    end
    subgraph Playback clump
        L1[playbackPosition] --- L2[useEffect: sync scrubber]
    end
    C1 -.bridge.-> P2
    L1 -.bridge.-> P3
```
*State-to-effect graphing surfaces three loosely connected clumps and a small number of real bridges between them.*

The counter-case is important, because not every long file is a god component: some files are long because they encode one genuinely linear process — a multi-step wizard, a form with many interdependent fields, a state machine with many named transitions. A thousand-line wizard component where every section is a distinct step in one sequential flow isn't tangled, it's just long, and splitting it by step number rather than by concern can produce five files that are each individually meaningless without the other four, which is worse than one long file that at least reads top to bottom in the order the user experiences it. The question isn't "is this file long," it's "does this file contain multiple concerns that don't need each other, or one concern that's inherently sequential and long." `VideoCoachScreen.tsx` is the first kind — camera, phases, and playback don't inherently need to share a file. A genuine step-by-step wizard is the second kind, and length there is just honest.

Full lesson, with the extraction order carried through a fuller worked example: `./lessons/L08-god-component.md`.

---

## Part 9 — Boundaries Under Change

Every boundary you draw is drawn against the requirements as they exist the day you draw it. Requirements move. The boundary, left alone, doesn't move with them — and that mismatch is how a good split becomes a bad one without anyone doing anything wrong at the moment it happens. This is the part people find hardest to accept: a boundary can be entirely correct when drawn and entirely wrong six months later, through nobody's fault, just through the ordinary drift of what the product needs to do.

The worst version of this isn't "the boundary is a little awkward now." It's the state where you're still paying the full cost from Part 1 — the import edge, the indirection, the two names to keep honest — while the benefit that justified paying it has quietly evaporated, because the thing that used to change independently now always changes together with its neighbor, or the reuse that justified the extraction never happened because the second consumer was cut from the roadmap.

There's a specific set of symptoms worth memorizing, because they're diagnosable without archaeology into why the boundary was drawn in the first place. Pass-through props — a value that a component receives purely to hand to a child, touching nothing in between — mean the boundary sits at the wrong position in the tree; the component in the middle is carrying something that isn't its concern. A hook that's grown to take five arguments is a hook that started narrow and has had responsibility pushed onto it from outside faster than its own scope grew to match — it owns too little for what it's now being asked to coordinate. Circular imports are the sharpest symptom of all: two modules importing from each other, usually surfacing at runtime as a mysterious `undefined` at module-init time rather than a clean compile error, and they mean a boundary got cut through the middle of something that was never actually two things — it was one thing, cut wrong, and now the two halves each need something from the other to function. And the quiet one, easy to miss because nothing breaks: noticing you never change file A without also opening file B, the same tell from Part 3, now applied retroactively to a boundary that already exists rather than one you're considering.

Merging a split back together is the fix for all of these, and I want to be direct about the reframe: this is not admitting defeat. An existing boundary is not evidence that it's correct — it's evidence that someone, at some point, thought it was correct given what they knew then. That's a much weaker claim than people treat it as. Code you inherit, including code you inherited from your own past self three months ago, carries no special authority just for existing. If the symptoms above are present, the fact that "someone built it this way on purpose" is not a reason to leave it.

Your own codebase has both textbook cases sitting in it right now. Four screens are unreachable from `App.tsx` — built, presumably for a reason that made sense at the time, then routed around when the plan changed, left in place rather than deleted. And `PerfectPhaseDetailScreen.tsx` is a single line, a broken import of a component that no longer exists. These are boundaries — a screen, a route, a component reference — that outlived the thing they were built to serve. Nobody needs to reconstruct exactly what happened; the fix is the same either way: delete what nothing calls, and stop paying rent on modules that stopped earning their keep.

The honest limit on "just merge it back whenever the symptoms show up": churn has its own cost, separate from the cost of a wrong boundary, and it's not free to keep re-drawing lines. The right trigger for reversing a split is that it's currently producing bugs — the circular import causing real `undefined` crashes, the five-argument hook being a genuine source of misuse — or currently blocking a change you need to make. It is not "this boundary isn't as elegant as it could be." Inelegant-but-stable is a fine place for code to sit; actively-causing-problems is the bar for spending the churn.

Full lesson, with the `App.tsx` reachability audit and the broken-import case walked through: `./lessons/L09-boundaries-under-change.md`.

---

## Part 10 — Designing for a Team

The last rung isn't about drawing an individual boundary well — it's about what your accumulated boundaries teach the next person who opens the codebase, including a future version of you who's forgotten the context.

Structure is the one form of documentation nobody can skip past. A comment can go unread; a README can go stale and ignored; but the actual shape of the code — where things live, how they're named, what pattern a new file is expected to follow — is what every contributor has to engage with just to get their change in, whether they read a single word of prose or not. Your six services, applying four consistent patterns for four genuinely different problems, teach a seventh author what's expected without a design doc: singleton for stateful coordination, cache-aside for expensive derived data, pub/sub for cross-cutting notifications, plain functions when there's no state at all. That consistency is doing real work, silently, every time someone adds a new service and has three good precedents to pattern-match against instead of guessing.

The inverse is sitting in the same codebase, and it's worth being plain about what it teaches, not just that it exists: `twrnc` used in nine files and `StyleSheet.create` in twenty-three isn't chaos exactly — both approaches work fine on their own — but the coexistence teaches every future contributor that either choice is acceptable, which guarantees the split keeps widening indefinitely, because there's no signal anywhere telling the ninth `StyleSheet` author or the tenth `twrnc` author that they should have picked the other one. Inconsistency doesn't stay flat; it teaches inconsistency, and inconsistency compounds the same way a growing file does.

The practical target, once you're thinking about a team (even a future team, even future-you) rather than just today's change, is making the right structural choice the easy one rather than trying to enforce the right choice after the fact. A barrel file that only re-exports the intended public surface makes "import from the barrel" the path of least resistance and "reach into an internal file directly" the path that visibly stands out in a diff. A template folder for a new feature — even just a copy-pasteable skeleton with the expected hook, component, and rules-module layout already sketched — makes the four-shapes decision from Part 4 something a new contributor inherits rather than reinvents. One lint rule targeted at the boundary that's actually load-bearing for your app — say, banning cross-feature imports that bypass the barrel — does more than ten lint rules spread thin across style preferences nobody's violating anyway. Everything else — which of two acceptable phrasings a docstring uses, whether a file is 80 lines or 140 — is better left to prose or just left alone, because enforcing it costs review time and buys very little.

This reframes what "reviewing well" means for structural changes specifically: the skill isn't scrutinizing every choice equally, it's knowing which decisions are actually expensive to reverse later and spending your attention there. File location is cheap — moving a file is a mechanical operation, git tracks it, nobody's blocked by it — and isn't worth a comment thread. A module's public surface, whether something is built as a true singleton versus scoped per-instance, and how many real consumers a shared module has are all expensive, because reversing them later means touching every call site rather than running one move command. When you're the one reviewing, or the one writing, the question worth asking explicitly is "what future change would this boundary make hard" — and if you can't answer that, it's worth pausing before merging the structural decision as if it were settled. Pair that with always naming the alternative you'd have accepted instead — not as a formality, but because stating the alternative out loud is usually what reveals whether you actually preferred this shape or just reached for the first one that compiled.

The honest limit here is real and worth taking seriously: conventions that get imposed without buy-in get routed around, quietly, by people who find the imposed pattern more friction than help for their actual work — and once people are routing around a rule, you have all the cost of the rule and none of the benefit. And on a genuinely small project — you, alone, for a few weeks — there's no coordination cost to optimize away in the first place, so investing in barrels and templates and lint rules is solving a problem that doesn't exist yet. This rung is about structure as communication between people (including future-you on a much larger project); it stops paying for itself the moment there's no one left to communicate with.

Full lesson, with the barrel-file and template-folder setup spelled out concretely: `./lessons/L10-designing-for-a-team.md`.

---

## The Decision Checklist

This is the part meant to run in your head while you're actually looking at a file, not read once and forgotten. Six questions, roughly in the order you'd actually hit them.

**Can I name it precisely, with no "and" in the description?** If not, you've found a line range, not a boundary (Part 2). Keep sitting with the name before you cut anything.

**Does a second, real caller exist — a second consumer, or a test I actually want to write today?** If the honest answer is "not yet, but it might," that's premature abstraction (Part 7) or an untested guess about future need. Wait for the second caller to actually show up.

**What shape is this — hook, component, screen, or service?** Ask the two questions: does it render, does it need to outlive the component that spawned it. Getting the shape wrong is what produces untestable logic, state that forgets itself on navigation, or components that take no meaningful props (Part 4).

**Do the things I'm about to separate actually change for different reasons — checked against real history, not vibes?** If they've always changed together, the split you're about to make is fictional, and you're about to create a permanent coordinated-edit pattern between two files instead of removing it (Part 3).

**What would this boundary make hard later, and is that cost one I'm willing to accept?** Every split is certain cost for probable benefit (Part 1). If you can't articulate what future change gets harder, you haven't actually thought the trade through — you've just followed an instinct that it would be cleaner.

**Is an existing boundary actively causing a bug or blocking a needed change right now — not merely inelegant?** If yes, merging it back is a legitimate, ordinary move, not a failure (Part 9). If it's just inelegant and nothing's broken or blocked, leave it; churn has its own cost.

Run those six against `VideoCoachScreen.tsx` today, in order, and you'll land somewhere close to what Part 8 already laid out: pull the pure rules out first because you want to test them and can name them precisely; turn the three state-and-effect clumps into three hooks because that's their real shape; leave the screen itself as composition. That's not a special case — it's this checklist, applied to the one file in your codebase that most needs it.

---

**See also:** for the component-decomposition mechanics once you've found a seam, `../react/_index.md`; for how these same boundary questions play out at the scope of typed data rather than files, `../data-modeling/_index.md`; for the API-shape half of the same underlying skill, `../api-design-beyond-rest/_index.md`; for restructuring an existing tangle safely once you've decided where the seam is, `../refactoring/_index.md`.
