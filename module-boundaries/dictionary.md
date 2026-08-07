# Dictionary — Module Boundaries

Terms grouped by category, alphabetical within group. Each entry: what it is, what it's for, the mistake people make with it. Grounded in your codebase where the evidence supports it — six services in `backend/mobile/src/services/`, the 1,678-line `VideoCoachScreen.tsx`, `PlaybackEngine.ts`, and the web app's 16 hooks.

See also: [rubric](./rubric.md) · [concepts](./concepts.md) · [tools](./tools.md) · [debug](./debug.md) · [high-level lesson](./high-level-lesson.md)

---

## Boundary Concepts

### API Surface
The subset of a module's exports that callers are meant to use — everything else is an implementation detail that happens to be reachable. A narrow surface is what makes internal refactors safe; a wide one (every helper exported "just in case") means any internal change might be someone's dependency. The mistake is treating "exported" and "public" as the same thing — TypeScript doesn't distinguish them, so you have to via naming and discipline (see [Public API Discipline](#public-api-discipline)).

### Barrel File / Barrel Export
An `index.ts` that re-exports a module's public surface so callers import from the folder, not its internals. It's for declaring intent — "this is the API, everything else can move" — not for convenience. The mistake is barreling everything indiscriminately, which silently promotes internals to public API and makes circular imports easy to create by accident (see [Circular Dependency](#circular-dependency)).

### Boundary
A deliberate seam between two pieces of code — a function call, a module import, a component prop — that lets each side change without the other noticing, as long as the interface holds. It exists to localize change, not to look organized. The mistake is treating boundary-drawing as free: every boundary is a permanent cost (an import edge, a name to keep honest, two halves that can drift) paid whether or not the benefit ever materializes. See [L01](./lessons/L01-cost-of-a-boundary.md).

### Contract
The behavior a boundary promises, independent of how either side is implemented — a function's input/output shape, a service's method signatures, a hook's return type. It's what makes a split safe: as long as the contract holds, both sides can be rewritten freely. The mistake is a leaky contract that mirrors one side's coincidental behavior (e.g., a service's internal caching quirk) instead of the actual thing the caller needs.

### Dependency Direction
Which way an import arrow points between two modules — the callee should not know the caller exists. Stable, low-level code (a rules module, a formatting util) should have no imports pointing back up to the UI that uses it. The mistake shows up as an import cycle: A imports B for one thing, B imports A for another, and now neither can be understood or tested alone (see [Circular Dependency](#circular-dependency)).

### Encapsulation
Hiding a module's internal state and decisions so callers depend on behavior, not implementation. `frameExtractionService` and `poseAnalysisService` both encapsulate their on-disk cache-aside logic — callers ask for a frame or a pose result and never see the cache. The mistake is exporting internal state alongside the API "for debugging" or "just in case," which erases the encapsulation the module exists to provide.

### Interface (vs Implementation)
The shape a boundary exposes versus the code that satisfies it — a hook's return type versus its internal `useEffect`s, a service's public methods versus its retry logic. Separating them is what lets `poseAnalysisService`'s exponential-backoff retry change without touching anyone who calls it. The mistake is designing the interface around today's implementation instead of the caller's actual need, which is why you end up with a five-argument hook (see [Five-Argument Hook](#five-argument-hook)).

### Module
Any unit with a boundary around it — a file, a folder with a barrel, a class, a hook. "Module" is a stance, not a file-system fact: `videoMetadataService` is a module (a boundary around six functions) whether or not it's wrapped in a class. The mistake is conflating "one file" with "one module" — a module can span several files (see [Feature Folder](#feature-folder)), and a single file can hold zero real modules if nothing in it is actually separable.

### Public vs Private Surface
The line between what a module promises to callers and what it can change without warning. TypeScript's `export` keyword marks "reachable," not "promised" — the actual public surface is a judgment call the module's author has to make explicit (naming convention, a barrel, a comment). The mistake is letting the compiler's notion of reachability stand in for a real decision, so every internal helper becomes load-bearing the moment someone outside the module imports it.

### Seam
A place in the code where you *could* insert a different implementation — a mock, a stub, a second real caller — without editing the code around it. It's the mechanism that makes testing possible without rewriting the thing under test. `canMarkPhase`, once pulled out of `VideoCoachScreen.tsx` as a pure function, is a seam; the same logic inline in an effect is not. See [L06](./lessons/L06-extract-for-a-seam.md).

### Vertical Slice vs Horizontal Layer
A vertical slice cuts through everything one feature needs (hook, component, service call); a horizontal layer groups by technical kind (`components/`, `hooks/`, `services/`) across all features. Vertical slices optimize for "what do I touch to change phase marking"; horizontal layers optimize for "show me every component," a question almost nobody asks day to day. The mistake is picking layers by default out of habit from other languages, then wondering why every feature change touches four folders. See [L05](./lessons/L05-colocation.md).

---

## Cohesion & Coupling

### Afferent Coupling
How many other modules depend on this one (incoming edges). High afferent coupling means a module is load-bearing — `frameExtractionService` likely has more callers than a one-off screen helper — and changing its contract has a wide blast radius. The mistake is treating all modules as equally safe to change; the ones with high afferent coupling need a stabler interface, not a friendlier one.

### Cohesion
How well the things inside one module belong together — do they change for the same reason, serve the same purpose. `poseAnalysisService`'s cache and its retry logic look unrelated but are highly cohesive: they always move together because both exist to make one unreliable operation feel reliable. The mistake is judging cohesion by surface similarity ("these are all API calls") instead of by shared reason to change — see [One Reason to Change](#module-cohesion-test-one-reason-to-change).

### Coincidental Cohesion
Things grouped only because they happened to land in the same file or PR, not because they share a purpose — a `utils.ts` with a date formatter, a debounce, and a validation regex. It's the weakest form of grouping and the one that decays fastest, because nothing about the name or shape resists adding a tenth unrelated function. The mistake is confusing "it's convenient to have these nearby" with "these belong together."

### Efferent Coupling
How many other modules this one depends on (outgoing edges). High efferent coupling in a component — reaching into five services and three contexts — is often the real signal behind a "long file" complaint; length is downstream of how much the file has to know about. The mistake is fixing efferent coupling by extracting sub-components that still all import the same five things, which moves the coupling without reducing it.

### Fan-in / Fan-out
Fan-in counts how many callers use a module (see [Afferent Coupling](#afferent-coupling)); fan-out counts how many things a module calls (see [Efferent Coupling](#efferent-coupling)). High fan-in with low fan-out (a small, well-used utility) is the healthiest shape; low fan-in with high fan-out (a screen that's the only caller of five different services) is exactly what `VideoCoachScreen.tsx` looks like before it's split. The mistake is optimizing fan-in without ever checking fan-out, which is how single-consumer "shared" modules get created (see [Single-Consumer Module](#single-consumer-module)).

### Feature Envy
Code in module A that mostly reads and manipulates module B's data — a classic sign the logic is in the wrong place. If a screen component contains a block of logic that only touches one service's return value and nothing from the screen itself, that logic envies the service and probably belongs closer to it (or in a hook wrapping it). The mistake is "fixing" feature envy by adding a getter instead of asking whether the logic should move.

### Functional Cohesion
The strongest form of cohesion: every part of the module exists to accomplish one specific job, and you can state that job in one sentence with no "and." `usePhaseMarking.ts` at 133 lines reads as functionally cohesive — it owns phase marking, full stop. The mistake is mistaking a long, precise sentence for a cohesive job description; if the sentence needs three clauses, you've described a screen, not a module (see [Naming as Boundary Test](#naming-as-boundary-test)).

### Shotgun Surgery
The symptom where one conceptual change requires touching many files because responsibility for that concept is scattered instead of grouped. Splitting styling between `twrnc` (9 files) and `StyleSheet.create` (23 files) doesn't by itself cause shotgun surgery, but it does mean a future "change how we do spacing" decision has to reckon with two systems instead of one. The mistake is treating shotgun surgery as an argument for more abstraction, when often the fix is consolidation, not indirection.

### Temporal Coupling
Two pieces of code that must run in a specific order but where nothing in the code enforces it — a service that must be initialized before it's used, a hook that must run before another reads its result. It's invisible until the order breaks, usually during a refactor that reorders effects or hooks. The mistake is documenting the order in a comment instead of making the dependency explicit (a return value, a parameter, an awaited promise).

### Tramp Data
Data (often via props) that passes through a component or function untouched, purely to reach something deeper. A few pass-through props are normal; a chain of five is a sign the prop's owner is at the wrong level of the tree — see [Pass-Through Props](#pass-through-props). The mistake is fixing it by reaching for global state everywhere, which trades a visible (if annoying) tramp chain for an invisible one.

---

## React Shapes — Component, Hook, Screen, Service

### Component
A unit whose primary job is rendering UI from props and (optionally) local state — it answers "does this render." A component that takes zero meaningful props and derives everything internally has usually absorbed logic that belongs in a hook. The mistake is judging component quality by length instead of by whether rendering is the only thing it's doing — a 40-line component tangled with fetch logic is worse than a 150-line one that's pure composition.

### Container/Presentational Split
An older convention: containers hold state and data-fetching, presentational components only render props. Hooks made the hard file-per-role split unnecessary — you can now keep one component and extract the stateful part into a hook instead — but the underlying question (is this rendering, or is this state/effects) is still exactly the one the [Four Shapes](#the-four-shapes) test asks. The mistake is reviving the old two-file convention when a hook extraction (see [Extract Hook](#extract-hook)) solves the same problem with less ceremony.

### Custom Hook
A unit whose job is logic that doesn't render — it answers "does this render? no" and "does it outlive the component? no." `usePhaseMarking.ts` (133 lines) and `useContextCollection.ts` (132 lines) are the model: each owns one job, named precisely, callable from any component that needs it. The mistake is extracting a hook for logic that's genuinely trivial (a 12-line `useToggle` inside a 90-line screen) — that's ceremony, not a boundary. See [L04](./lessons/L04-four-shapes.md).

### God Component
A component that has absorbed multiple unrelated concerns — data fetching, business rules, presentation, lifecycle management — because each one, added incrementally, was locally the cheapest place to put a line of code. `VideoCoachScreen.tsx` at 1,678 lines fits the pattern: camera lifecycle, phase marking, and playback are three different jobs tangled into one file. The mistake is treating the line count as the disease; it's a symptom, and a 1,678-line linear wizard with no tangled state is a different (and often fine) thing. See [L08](./lessons/L08-god-component.md).

### Headless Component
A component (or hook) that manages behavior and state but renders nothing itself, leaving presentation entirely to its caller — common for things like list virtualization or drag logic. It's a way to get a component's lifecycle integration without coupling it to one visual output. The mistake is calling something "headless" when it still smuggles in a few inline styles or a hardcoded layout assumption — that's not headless, just under-styled.

### Hook Composition
Building one hook out of several smaller hooks, each owning a narrower slice of the same feature, rather than one hook that does everything. It's how you scale a feature's logic without regrowing a god component in hook form. The mistake is composing hooks that each take three of the same five arguments — that's not composition, it's one job artificially cut into pieces that all need to know about each other (see [Five-Argument Hook](#five-argument-hook)).

### Presentational Component
A component whose output is a deterministic function of its props, with no data fetching and minimal internal state — easy to test, easy to reuse, easy to reason about. The mistake is chasing this purity past the point of value: forcing every leaf into a prop-only shape can produce components that pass individually but mean nothing composed together (see [L06](./lessons/L06-extract-for-a-seam.md) on over-extraction).

### Render Prop
A pre-hooks pattern for sharing stateful logic: a component takes a function as a child/prop and calls it with internal state. Hooks replaced most legitimate uses. The mistake, if you see this pattern in older code or a library, is assuming it needs modernizing on sight — a render prop that works and has one caller is not a boundary problem worth touching (see [L07](./lessons/L07-premature-abstraction.md)).

### Screen
A unit that composes hooks and components, owns navigation params, and orchestrates — it answers "does it render? yes" and "is its job mostly composition, not logic?" A screen that's grown its own business rules and stateful services inline (rather than delegating to hooks/services) is drifting toward [God Component](#god-component). `VideoCoachScreen.tsx` is a screen that took on jobs three other shapes should own. See [L04](./lessons/L04-four-shapes.md).

### Service
A unit that is stateful and outlives the component that first touched it — it answers "does it render? no" and "does it outlive the component? yes." Your six services in `backend/mobile/src/services/` are genuine services under this test: `globalCameraManager` (a Map-based registry with animated presets), `voice` (pub/sub with an unsubscribe closure), `frameExtractionService` and `poseAnalysisService` (cache-aside with on-disk backing, the latter adding exponential backoff), and `videoMetadataService` (pure functions, no state). The mistake is calling something a service just because it lives in `services/` — `videoMetadataService` earns the folder location but not the "stateful, outliving" test, which is why it's discussed separately (see [Wrapper Class With No State](#wrapper-class-with-no-state)).

### Service Class vs Module of Functions
Two ways to package a service: a class instantiated once, or a set of named exports called directly. The class buys you only if there's real instance state to protect (`globalCameraManager`'s Map, `voice`'s subscriber list). `videoMetadataService` has neither — it's six pure functions wearing a class for no functional reason, and converting it to named exports changes nothing downstream. See [L01](./lessons/L01-cost-of-a-boundary.md).

### Singleton
A module-level instance shared by every importer, guaranteeing one shared state across the app — appropriate when there really is one of the thing (one camera manager, one voice subscription bus). The mistake is defaulting to singleton for anything stateful without asking whether two independent instances would ever be useful (e.g., two screens each tracking their own playback state) — an un-resettable global singleton is one of the classic [Four Shapes](#the-four-shapes) pathologies.

### State Owner
Whichever component, hook, or service holds a piece of `useState` (or equivalent) as its source of truth. The state owner should be the lowest common ancestor of everything that reads or writes it — no higher, no lower. The mistake in a god component is that everything defaults to the top (see [Lift State Up](#lift-state-up)) because reaching for state already in the file is always cheaper in the moment than plumbing it elsewhere — see [L08](./lessons/L08-god-component.md).

### Stateful vs Stateless Split
Separating "what changes over time" from "what's computed from what changes" — the stateless part (pure rules, derived values) is what you extract first when breaking down a god component, because it needs no scaffolding to test. The mistake is trying to extract the stateful part first; it drags its `useEffect`s and dependencies with it and rarely simplifies anything on the first pass.

---

## Folder & File Organisation

### Colocation
Placing files that change together in the same folder, regardless of technical kind, so a feature change touches one place instead of four. It's the organizing principle behind [Feature Folder](#feature-folder) and the answer to "where does this new file go" more often than a technical-layer folder is. The mistake is applying it to genuine cross-cutting concerns — a design system, an HTTP client, a logger — where the layer itself *is* the reusable unit. See [L05](./lessons/L05-colocation.md).

### Feature Folder
A folder organized around a product concept (`phase-marking/`, `playback/`) containing whatever mix of components, hooks, and services that concept needs. It answers "show me everything about X" directly, which is the question almost every real change starts with. The mistake is assuming feature folders require a mid-project reorg to adopt — declaring "new code goes in `features/`" and leaving old layer folders alone is often the right ugly compromise, since a full reorg burns a day and conflicts every open branch.

### Flat Structure
No folder hierarchy beyond the minimum — every file at close to the same level. It works fine for small feature sets and becomes a liability exactly when file count outpaces your ability to remember what's there, which is a size threshold, not a virtue in itself. The mistake is over-nesting preemptively to avoid a flat structure that isn't actually causing problems yet.

### Layer Folder
A folder organized by technical kind — `components/`, `hooks/`, `services/`, `screens/` — used consistently across your services directory and, to a degree, across the mobile app's screens. It optimizes for "show me all components," a question that comes up rarely, at the cost of "show me everything about phase marking," which comes up constantly. The mistake is treating layer folders as simply wrong; they're the right shape for genuinely cross-cutting, low-churn code (a shared design-system folder, a shared HTTP client) where the folder-as-technical-kind actually matches how people search for it. See [L05](./lessons/L05-colocation.md).

### Module Boundary File
A file (often `index.ts`) whose sole job is declaring a folder's public surface — see [Barrel File / Barrel Export](#barrel-file--barrel-export). It's the folder-level equivalent of choosing what to `export` versus keep private inside one file. The mistake is treating it as boilerplate to auto-generate; a barrel that re-exports literally everything has made no decision at all.

### Shared/Common Folder
A folder meant for code used by multiple features — legitimate for a design system, cross-cutting types, or an HTTP client, and a smell everywhere else. The difference between a healthy `shared/` and a dumping ground is consumer count: two or more real callers earns the name; one caller "just in case others need it later" doesn't. See [Single-Consumer Module](#single-consumer-module).

### Utils Dumping Ground
A `utils.ts`, `helpers.ts`, or `common/` folder that accumulates unrelated functions because the vague name removes the resistance a precise name would have provided. Every addition is individually reasonable and the aggregate is meaningless — nobody can describe what the folder is *for* in one sentence. The fix isn't banning the word; a small, dependency-free `format.ts` with three date helpers is fine. The smell is a dumping ground with imports reaching in from everywhere and no shared reason to change. See [L02](./lessons/L02-naming-is-the-test.md).

---

## Abstraction & Reuse

### Abstraction
Hiding variation behind a stable interface so callers don't need to know which specific thing they're dealing with. It's valuable when the variation is real and ongoing (multiple pose backends behind one `poseAnalysisService` call); it's a cost with no offsetting benefit when there's only ever been one implementation. The mistake is building the abstraction before the second case exists — see [Premature Abstraction](#premature-abstraction).

### DRY (Don't Repeat Yourself)
The principle that one piece of *knowledge* should have one authoritative representation — it's about facts, not characters on screen. Two functions with identical bodies that encode two different business rules (a discount calculation and a tax calculation that happen to both be `x * 0.08` today) are not a DRY violation; merging them creates one module serving two masters that will diverge the moment either rule changes. See [L07](./lessons/L07-premature-abstraction.md).

### Duplication (Accidental vs Real)
Accidental duplication is code that looks the same today but represents different facts that will change independently — safe, even correct, to leave alone. Real duplication is the same fact expressed twice, which will drift and cause a bug when someone updates one copy and not the other. The mistake is reacting to the *visual* similarity instead of asking whether the two facts are actually one fact — see [Rule of Three](#rule-of-three).

### Generalization
Widening a module's interface (extra parameters, an options object, a broader type) so it can serve a second use case. It's a normal, healthy response to a second real caller — the danger is doing it speculatively for a caller that doesn't exist yet, which grows a boolean, then another, then an options object nobody can read. The mistake is confusing "flexible" with "good"; a general module with one caller is strictly worse than a specific one.

### Options Object Creep
The pattern where a shared function slowly grows a `{ mode?, strict?, skipValidation?, legacy? }` parameter because each new caller needs slightly different behavior and merging felt cheaper than splitting. It's the visible symptom of [Premature Abstraction](#premature-abstraction) mid-collapse. The mistake is treating each new flag as a small, local decision instead of noticing the pattern across the last three flags added.

### Premature Abstraction
Extracting a shared module before a second real caller exists, on the belief that one will show up. It's worse than the duplication it prevents, because a single-consumer "shared" module makes the wrong change easy (edit it for caller A, break caller B silently later) and is harder to delete than duplicated code would have been (people are reluctant to delete something with "shared" in the name). You've already avoided this once: `frameExtractionService` and `poseAnalysisService` share a cache-aside pattern, and no base class was extracted for it. See [L07](./lessons/L07-premature-abstraction.md).

### Rule of Three
The heuristic that a shared abstraction is justified once a *third* real caller needs the same behavior — two callers might be coincidence, three is a pattern. The rule only works if the second and third callers actually exist, not "will probably exist" — a shared module built for an imagined future caller is [Premature Abstraction](#premature-abstraction) with better marketing. The mistake is treating three as a magic number rather than a proxy for "confidently not coincidence."

### Shared Module
A module with two or more real, current consumers whose needs are genuinely the same fact, not superficially similar code. It earns its place in a `shared/` folder (see [Shared/Common Folder](#sharedcommon-folder)) by consumer count, not by good intentions. The mistake is creating one preemptively — see [Single-Consumer Module](#single-consumer-module).

### Single-Consumer Module
A "shared" module with exactly one caller — worse than the duplication it replaced, because it looks reusable (inviting more misuse) while actually just being one caller's logic wearing an extra layer of indirection. The fix is inlining it back into its one caller, which usually simplifies both the module and the caller. See [L07](./lessons/L07-premature-abstraction.md).

### Wrong Abstraction
An existing shared module whose interface no longer matches what any of its callers actually need, usually because it was generalized for the wrong axis of variation. It differs from premature abstraction in timing — the abstraction was arguably fine when built, but requirements moved and the interface didn't. The fix is the same either way: stop extending it with more parameters and either redesign or inline it back per-caller. See [L09](./lessons/L09-boundaries-under-change.md).

---

## Refactoring Moves

### Extract Component
Pulling a chunk of JSX and its immediately local state into its own component. It's the right move once you can name what the extracted piece *is* (not just what lines it spans) — see [Naming as Boundary Test](#naming-as-boundary-test). The mistake is extracting for line-count reasons alone, producing a component whose only caller is the one you just took it out of and whose name is just the old comment ("TopSection").

### Extract Hook
Pulling stateful, non-rendering logic out of a component into a `use*` function — the move that produced `usePhaseMarking.ts` and `useContextCollection.ts`. It's justified when the logic has its own lifecycle (effects, subscriptions) distinct from the component's rendering concerns. The mistake is extracting a hook for a single `useState` and its setter with no effects attached — that's not a boundary, it's a detour. See [L04](./lessons/L04-four-shapes.md).

### Extract Module
Pulling a pure function or small set of related functions into their own file, usually to create a [Seam](#seam) for testing. `canMarkPhase` moving out of `VideoCoachScreen.tsx` into its own rules module is the model: the motivation was wanting a test, and the test is what revealed the exact line to cut. The mistake is extracting for tidiness without a concrete reason to change or test the piece independently — see [L06](./lessons/L06-extract-for-a-seam.md).

### Inline
The reverse of extraction: folding a module back into its one caller. It is not a failure — an existing split is evidence that someone, at some point, thought it would pay off, and that's the only claim it ever made. Inlining a single-consumer helper typically simplifies both files at once. See [L09](./lessons/L09-boundaries-under-change.md).

### Introduce Parameter Object
Replacing a long, growing parameter list with one object — useful when the parameters are genuinely one cohesive concept (a `PlaybackOptions` bag). The mistake is using it to paper over a [Five-Argument Hook](#five-argument-hook) instead of asking why the hook needs five independent things in the first place; sometimes the object hides that the hook owns too little to be self-sufficient.

### Lift State Up
Moving a piece of state from a component to its parent so multiple children can share it. It's the standard fix for two siblings needing the same value — and the standard *cause* of prop drilling when lifted too far (see [Pass-Through Props](#pass-through-props)). The mistake is defaulting to "lift it to the top" instead of "lift it to the lowest common ancestor," which is how god components accumulate state that belongs three levels down.

### Move File
Relocating a file without changing its content — the cheapest refactor there is, and one worth not overthinking. File location is a low-stakes decision (see [Code Review Load-Bearing Decisions](#code-review-load-bearing-decisions)); spending review time debating folder placement instead of public surface or consumer count is a common misallocation of attention.

### Pull Up / Push Down
Moving shared logic up to a common ancestor (pull up) or moving specific logic down into the caller that actually needs it (push down) — the two directions available whenever a shared module's interface stops fitting all its callers. Push down is usually the safer default when only one caller has actually diverged; pull up risks re-creating the abstraction you're trying to fix. See [Wrong Abstraction](#wrong-abstraction).

### Rename for Precision
Changing a module's name to match what it actually does, often the cheapest way to discover it's doing too much — if you can't find a precise name, you've found a line range, not a boundary. This move alone, done honestly, surfaces most of the vague-name smells in a codebase without touching a single line of logic. See [L02](./lessons/L02-naming-is-the-test.md).

### Split by Responsibility
The general move behind extracting a god component: separate pure rules, then hooks, then presentation, leaving the original file as thin composition — each step independently shippable rather than one big rewrite. Order matters because pure rules are the cheapest to test and verify first, and hooks are easier to extract once the rules they call are already isolated. See [L08](./lessons/L08-god-component.md).

### Strangler Pattern
Building the new boundary alongside the old one and migrating callers incrementally, rather than rewriting in place — most associated with service/system migrations but the same shape applies to splitting a god component: extract one seam, ship it, extract the next. See [backend-architecture-patterns](../backend-architecture-patterns/_index.md) for the fuller version of this pattern at a system level.

---

## Smells & Symptoms

### Broken Import
An import statement pointing at something that no longer exists — the sharpest possible signal that a boundary outlived its reason to exist. `PerfectPhaseDetailScreen.tsx` is a single line importing a component that isn't there; nobody deleted the screen when its dependency vanished. The mistake is treating a broken import as a bug to patch rather than a boundary to evaluate for deletion — see [Dead Code](#dead-code-unreachable).

### Circular Dependency
Module A imports from module B, and B imports from A — usually surfacing at runtime as an `undefined` value from one side because JS/TS module initialization order isn't what either author assumed. It's caused by cutting a boundary in the wrong place, where the "two" halves actually needed each other's internals. The mistake is fixing it with a lazy import or `require` inside a function — that silences the symptom without fixing the misplaced cut. See [L09](./lessons/L09-boundaries-under-change.md).

### Dead Code (Unreachable)
Code that still compiles and type-checks but is no longer reachable from any live entry point — four screens unreachable from `App.tsx` fit this exactly. It's not neutral: it still shows up in searches, still gets "maintained" by well-meaning refactors, and still costs a reader time figuring out it doesn't matter. The mistake is leaving it because deleting feels riskier than ignoring it — checked into version control, deletion is reversible.

### Five-Argument Hook
A hook whose signature has grown to four or five parameters because it doesn't own enough of its own state or dependencies to be self-sufficient — every caller has to hand it context it should be able to get itself. It's one of the clearest tells that a boundary was cut in the wrong place: the hook is too thin, and its callers are doing the coordination work it should be doing. See [L09](./lessons/L09-boundaries-under-change.md).

### God Object
The general term for any single module — class, file, service — that has absorbed too many unrelated responsibilities, of which [God Component](#god-component) is the React-specific case. The diagnostic is the same regardless of shape: graph what changes together, look for disconnected clumps in one file.

### Indirection Without Value
A layer (a wrapper function, a re-export, a thin service class) that exists between a caller and the real logic but adds no behavior of its own — you can always trace through it, but tracing through it costs a reader something for no return. `videoMetadataService`'s class wrapper around six pure functions is a mild example. The mistake is assuming any indirection is "for flexibility later"; if nothing today uses that flexibility, it's a reading tax with no offsetting benefit.

### Leaky Abstraction
A boundary whose implementation details show through the interface anyway — a service method that only makes sense if you know it's backed by a specific cache eviction policy, an API client whose error types mirror one backend's quirks instead of a normalized shape. It's the boundary-level version of a promise the module can't actually keep. This is where [API design as boundary design](#api-design-as-boundary-design) and your self-identified weak spot in API design and data models meet — the same skill, different label.

### Mixed Styling Strategy
Two competing solutions to the same problem coexisting without a stated reason — `twrnc` in 9 files and `StyleSheet.create` in 23 in the mobile app. Neither approach is wrong on its own; the smell is that nothing in the codebase says which one new code should use, so the split can only widen. This is a structural symptom, not a styling opinion — the fix is a stated convention, not necessarily a migration. See [Consistency Debt](#consistency-debt) and [L10](./lessons/L10-designing-for-a-team.md).

### Pass-Through Props
A prop threaded through a component that never reads it, purely to reach a descendant several levels down. A couple of these are normal; a chain of four or five is a strong signal that the prop's true owner sits at the wrong position in the tree — the fix is usually [Lift State Up](#lift-state-up) done in the other direction (push the owner down) or context, chosen deliberately rather than reflexively. See [L09](./lessons/L09-boundaries-under-change.md).

### Prop Drilling
The general pattern that produces [Pass-Through Props](#pass-through-props) at scale — a value needed deep in the tree gets threaded through every intermediate layer. Context and state libraries both "solve" it by hiding the wiring, which trades a visible-but-annoying problem for an invisible one; the actual fix is asking whether the state is owned at the right level in the first place.

### Scroll Fatigue
The reading cost of a file long enough that understanding any one piece requires holding unrelated context in your head while scrolling past it — the practical, felt version of low cohesion. It's a real signal worth acting on, but it's not the same diagnosis as tangled state: a 1,200-line linear wizard can produce scroll fatigue without a single tangled dependency, and splitting it by screen-section wouldn't fix anything real. See [L08](./lessons/L08-god-component.md).

### Vague Name
A module name that describes where code landed, not what it does — `utils`, `helpers`, `common`, `shared`, `misc`. The name is diagnostic, not decorative: if you genuinely cannot write "this module exists to ___" without an "and," you've found a line range instead of a boundary. See [L02](./lessons/L02-naming-is-the-test.md).

### Zombie Module
A module that's still imported somewhere, so it survives dead-code detection, but whose only remaining callers are themselves dead — `PerfectPhaseDetailScreen.tsx` and whatever it's the only route to are both zombies together. The tell is a broken or clearly-stale import that nobody has hit at runtime in a long time. See [Dead Code (Unreachable)](#dead-code-unreachable).

---

## Team Conventions

### API Design as Boundary Design
Every API endpoint, service method, or hook signature is a boundary decision wearing a different name — the same judgment (name it precisely, don't generalize before a second caller, keep the contract stable) applies whether the boundary is a REST route or a `use*` hook. If API design and data models are an area you're less confident in, that's largely this same skill practiced on a different surface — see [api-design-beyond-rest](../api-design-beyond-rest/_index.md) and [data-modeling](../data-modeling/_index.md) for it applied directly.

### Code Review Load-Bearing Decisions
Not every choice in a diff deserves review attention — file location is cheap and reversible; public surface, singleton-ness, and shared-module consumer count are expensive to reverse later and deserve the scrutiny. A review that spends its comments on where a file lives while waving through a new "shared" module with one caller has its priorities backwards. See [L10](./lessons/L10-designing-for-a-team.md) and [code-review](../code-review/_index.md).

### Consistency Debt
The accumulated cost of a codebase having two (or more) accepted ways to do the same thing — like `twrnc` vs `StyleSheet.create` — where each new file has to pick one, and each pick is individually defensible but the aggregate teaches new contributors that either is fine, which guarantees the split never closes on its own. The fix isn't necessarily migrating everything at once; it's picking one for new code and saying so.

### Convention Over Configuration
Making the right structural choice the *default* one, so contributors don't have to re-derive a boundary decision every time — a template folder for new features, a barrel that's the only way in, a lint rule on the one boundary that actually matters. It's a force multiplier for a team; on a two-person project the coordination cost it's solving mostly doesn't exist yet, so imposing it early is often pure overhead. See [L10](./lessons/L10-designing-for-a-team.md).

### Data Model as Boundary
The shape of your data (what fields exist, what's nullable, what's normalized vs denormalized) is itself a boundary between every consumer of that data — changing it is exactly as expensive as changing a service's public interface, often more so because it's harder to grep for every place that assumes the old shape. See [data-modeling](../data-modeling/_index.md).

### Lint Rule as Boundary Enforcement
An automated rule (no imports from `internal/`, no default exports from a barrel, no importing a screen from another screen) that turns a convention into something the compiler or CI catches instead of something a reviewer has to remember to say. It's worth the setup cost for the one or two boundaries that actually matter to your architecture — trying to enforce everything this way just produces a lint config nobody trusts. See [L10](./lessons/L10-designing-for-a-team.md).

### Onboarding by Structure
The idea that a codebase's folder and module structure teaches new contributors the house style without anyone writing it down — six consistently-shaped services teach a seventh author the pattern for free; a codebase with no consistent shape teaches nothing, so every new module reinvents its own conventions. Structure is the one piece of documentation nobody can skip, because you have to touch it to add code. See [L10](./lessons/L10-designing-for-a-team.md).

### Public API Discipline
The practice of deciding, deliberately, what a module exposes rather than letting `export` decide by default — the difference between a barrel that's a real interface and one that's just "everything in this folder." It's the team-scale version of [Public vs Private Surface](#public-vs-private-surface), and it's what makes it safe for one person to refactor a module's internals without a wide search for who might be depending on them.

### Template Folder
A reference example — a fully-built feature folder, a canonical hook — that new features are copied from rather than invented from scratch. It's the cheapest way to make the right shape the path of least resistance, and it only stays useful if it's kept current; a stale template teaches yesterday's convention. See [L10](./lessons/L10-designing-for-a-team.md).

### Two-Way Door Decision
A structural choice that's cheap to reverse (a folder location, a component name) versus a one-way door (a wire format, an auth boundary, a published API) that's expensive or impossible to undo cleanly. Knowing which kind of door you're walking through changes how much deliberation it deserves — spending a design doc on a two-way door wastes the doc; making a one-way door casually is how you end up defending an early mistake for years. See [design-docs-adrs](../design-docs-adrs/_index.md) and [staff-level-thinking](../staff-level-thinking/_index.md).

---

## Patterns Named From Your Code

### Cache-Aside Pattern
A caching strategy where the caller checks a cache first, and on a miss, computes the value and writes it to the cache before returning — the shape shared by `frameExtractionService` and `poseAnalysisService`, both with on-disk backing. It's a pattern, not a class hierarchy; recognizing two modules share it is not, by itself, a reason to extract a common base (see [Premature Abstraction](#premature-abstraction)) unless a third real consumer of the *shared behavior itself* shows up.

### Event Union
A discriminated union type covering every event a module can emit, used by callers via exhaustive `switch`/pattern matching so the compiler catches an unhandled case. `PlaybackEngine.ts` uses one to communicate playback state changes to whatever's listening, without that listener needing to be a React component. It's the type-system half of what makes a service safe to consume from multiple places — see [Contract](#contract).

### Exponential Backoff
A retry strategy where each failed attempt waits longer than the last before retrying, used by `poseAnalysisService` around its unreliable operation. It's a behavior that belongs entirely inside the service's boundary — callers ask for a result and get one (eventually) or an error; they don't need to know retries happened at all. Surfacing backoff details to callers would be a [Leaky Abstraction](#leaky-abstraction).

### Map-Based Registry
A pattern where a `Map` (or similar keyed store) tracks live instances of something — `globalCameraManager` uses one, keyed presumably by camera identity, holding animated presets per entry. It's the right shape when there can legitimately be more than one of a thing and the module needs to look any of them up by key, as opposed to a plain singleton value holding exactly one.

### Observer / Pub-Sub Pattern
A pattern where subscribers register callbacks and get notified when something happens, decoupling the thing that changes from the things that react to it — `voice` implements this with an unsubscribe closure, meaning each subscriber gets back a specific function to cleanly remove itself later. It's the standard shape for "many things care about one event stream" and its main failure mode is a forgotten unsubscribe, which is exactly what the closure-returning design guards against.

### rAF Loop / Outside-React State
A pattern where state that needs frame-rate updates (60Hz) lives and updates entirely outside React's render cycle, using `requestAnimationFrame` directly, and only surfaces to components through an explicit, throttled bridge. `PlaybackEngine.ts` (1,086 lines) is built this way deliberately — routing a 60Hz update through React state would either throttle needlessly or thrash renders. It's the sharpest example in your codebase of "not everything should be a component," and the honest justification is measurable: React's render cycle is the wrong tool for that update rate, not a stylistic preference.

### Wrapper Class With No State
A class with a constructor, methods, and zero instance fields — every method could be a named export and nothing would change for any caller. `videoMetadataService` is this: six pure functions wrapped in a class. It's the cleanest possible case of [L01](./lessons/L01-cost-of-a-boundary.md)'s claim that a boundary is a bet paid whether or not it wins — this one isn't costing much, but it isn't buying anything either, which is the tell that the class wrapper was reflex, not a decision.

---

## Related Guides

- [frontend-architecture-tradeoffs](../frontend-architecture-tradeoffs/_index.md) — the broader tradeoff space this guide's boundary decisions live inside
- [refactoring](../refactoring/_index.md) — the general mechanics of the moves listed above
- [domain-driven-design](../domain-driven-design/_index.md) — bounded contexts, the system-level analog of a module boundary
- [api-design-beyond-rest](../api-design-beyond-rest/_index.md) and [data-modeling](../data-modeling/_index.md) — boundary design applied to APIs and data, your named weak areas
- [testing-strategy](../testing-strategy/_index.md) and [writing-good-tests](../writing-good-tests/_index.md) — what a seam (see [L06](./lessons/L06-extract-for-a-seam.md)) is actually for
- [code-review](../code-review/_index.md) — where load-bearing vs cheap decisions get argued about in practice
- [staff-level-thinking](../staff-level-thinking/_index.md) — reversibility and two-way-door reasoning applied more broadly
