# Game Architecture: Tools

> The staff engineer's instrument panel for reading a live game — the scene tree, the frame profiler, the entity inspector, the event tracer, and the save differ — and knowing which one answers the question you actually have.

Architecture in a game is not a diagram; it is a thing that runs sixty times a second and mutates its own state while you watch. You cannot reason about it from the source alone, because the source describes what *can* happen and the running frame shows what *is* happening. The tools below are how you close that gap. None of them are exotic — they ship with the engine or install in minutes — but the difference between a mid-level and a staff-level engineer is almost entirely in *which instrument they reach for first* and *what they refuse to trust it to tell them*.

This guide assumes the vocabulary from [concepts.md](./concepts.md): the game loop, entities and components, the scene graph, signals and events, ECS archetypes, state machines, and the authoritative-state idea from saves. If a term here feels like vocabulary you don't have, that is the ladder telling you which rung to revisit.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| **Remote scene / node inspector** (Godot Remote tree, Unity Hierarchy at runtime) | "What does the world actually contain right now, and how is it parented?" | Something is on-screen that shouldn't be, or a child isn't following its parent |
| **Frame profiler** (Unity Profiler, Godot profiler/monitors, Tracy) | "Where did this frame's 16 ms go, and which system spent it?" | Frame time is spiking, stuttering, or creeping up over a session |
| **Entity / component inspector** (live inspector, Unity Entities Hierarchy, flecs explorer) | "Which components does this entity have, and what are their values this frame?" | An entity behaves wrong and you need to see its data, not its class |
| **The frame-stepping debugger** | "What is the exact order of operations inside one tick?" | Order-dependent bugs: something reads state before it's written |
| **Event / signal tracer** (breakpoints on emit, logging middleware on the bus) | "Who fired this event, and who is listening?" | A reaction happens (or doesn't) and no direct call explains it |
| **Memory profiler / allocation tracker** | "What is allocating per-frame, and what never gets freed?" | GC hitches, slow leaks, load-time bloat |
| **Save-file inspector / differ** | "What is the authoritative state, and what changed between two saves?" | Load produces a wrong world; a migration dropped a field |
| **Deterministic replay / input log** | "Can I reproduce this exact sequence on demand?" | A heisenbug that vanishes when you attach a debugger |

---

## Core tools, deeply

### The remote scene / node inspector

**What it is.** A live view of the entity/scene-graph tree *as it exists in the running game*, not as it exists on disk. Godot draws a hard line here with its "Remote" scene tree (the running world) versus the "Local" tree (the saved scene); Unity's Hierarchy window shows the live tree while in Play mode. You can select a live node, watch its transform and properties tick, and often nudge values to see the effect.

**How a staff engineer actually uses it.** Not to browse — to *confirm a hypothesis about structure*. The tutorial usage is "look at your nodes." The real usage is: you suspect a spawned entity was parented to the wrong node (so it inherits the wrong world transform, per [L05](./lessons/L05-scene-graph-and-transforms.md)), or that an object you thought was destroyed is still alive and still ticking. You go straight to the live tree, find the node, and read its actual parent. Ninety percent of "why is this in the wrong place" and "why is this still happening after I killed it" bugs are visible in five seconds here.

**One power move.** When counts drift — the tree slowly accumulating nodes that should have been freed — sort or scan the live tree for the leaking type. A monotonically growing child count under one parent is a lifetime bug (an entity created every frame, freed never) made visible without a profiler.

**Blind spot.** It shows you *structure and current values*, never *history or causality*. It cannot tell you who created a node, who set that value, or what it was last frame. The instant you need "how did it get this way," you switch to the debugger or the event tracer.

### The frame profiler

**What it is.** A per-frame breakdown of where CPU (and often GPU) time went, sliced by system, function, or engine phase. Unity's Profiler and Godot's built-in profiler/monitors give you named timings per frame; Tracy (used widely in Rust/Bevy and C++ engines) gives microsecond-accurate named "zones" you instrument yourself.

**How a staff engineer actually uses it.** They read the profiler as a story about the game loop from [L01](./lessons/L01-the-game-loop.md). A frame is a budget — 16.6 ms at 60 Hz — and the profiler shows how that budget was spent across input, update, and render. The tutorial move is "find the slow function." The staff move is to first ask *is this a spike or a baseline?* A single 40 ms frame in an otherwise flat graph (a hitch) is a completely different bug from a graph that's been creeping upward all session (a leak or unbounded growth). You capture the timeline, find a representative bad frame, and drill only into *that* frame's tree — not an averaged view, which smears the culprit into noise.

**One power move.** Correlate the timeline spike with a game event. A GC/allocation spike that lands exactly when the wave spawner fires tells you the spawner is allocating, not that "the GC is slow." The profiler's value multiplies when you read it against *what the game was doing on that frame*, which is why you want the profiler and the event tracer open together.

**Blind spot.** It tells you *where* time went, never *why the code is shaped that way*. It will happily show you 8 ms in a movement system without hinting that the real fix is the cache-hostile memory layout from [L07](./lessons/L07-data-oriented-ecs.md). It measures the symptom; the architecture is the cause.

### The entity / component inspector

**What it is.** A view that shows an entity as *what it has* rather than *what it is* — its live list of components and their field values. In an entity-component engine this is the standard inspector on a selected object ([L04](./lessons/L04-entity-component-pattern.md)). In a true ECS it's a dedicated tool: Unity's Entities windows, or the flecs explorer, which lets you browse entities, the archetypes they belong to, and the queries that match them.

**How a staff engineer actually uses it.** In EC land, they use it to answer "is this behaving wrong because of its data or its logic?" — you read the `Health` value, the `Transform`, the component list, and immediately know whether a missing component (the `Movement` never attached) or a bad value (health went negative) is the cause. In ECS land, the crucial question is *archetype membership*: an entity that isn't being updated by a system is almost always an entity that doesn't match the system's query, i.e. it's in the wrong archetype because a component is missing or present unexpectedly. The inspector that shows archetype and query matches turns an invisible "why is this system skipping this entity" into an obvious "it doesn't have `Velocity`."

**One power move.** When a system silently does nothing, don't debug the system — inspect one entity you *expected* it to touch and check whether it actually matches the query. In ECS the bug is usually the query/archetype boundary, not the system body.

**Blind spot.** It shows the entity in isolation. It cannot tell you about *relationships* — that this entity's wrong position comes from its parent, or that two systems are fighting over the same component across frames. For cross-entity and cross-system causality you need the scene tree (structure) or the debugger (order).

### The frame-stepping debugger

**What it is.** Your ordinary breakpoint debugger, but used with the discipline that a game runs in ticks. The one capability that matters most is *advancing exactly one frame* — Unity's pause-then-step, or pausing the loop and single-stepping the update — so you can inspect state at a precise point in a precise tick.

**How a staff engineer actually uses it.** For *ordering* bugs, which are the signature failure of the update phase. If system A reads a value that system B is supposed to have written this frame, but B runs after A, you get a one-frame-stale read that looks like magic. The staff engineer sets a breakpoint, freezes one frame, and walks the update order to see who touched the value and when. This is the tool for "the fix works but only every other frame."

**One power move.** Conditional breakpoints keyed to the entity ID or the exact frame number. In a loop that runs 60 times a second over thousands of entities, an unconditional breakpoint is useless — you break instantly and drown. Breaking only when `entity == 4127` or on the frame the bug is known to occur turns the firehose into a single drop.

**Blind spot.** Attaching a debugger changes timing. Anything born of a race between threads (parallel ECS systems from [L07](./lessons/L07-data-oriented-ecs.md)) or between the fixed-update and render steps may vanish the moment you pause. That class of bug belongs to the replay log and logging, not the breakpoint.

### The event / signal tracer

**What it is.** Whatever lets you see the invisible edges of your event system from [L06](./lessons/L06-events-and-messaging.md): a breakpoint on the emit call, a list of a signal's current connections, or a thin logging shim wrapped around your event bus that records every publish with its payload and subscriber count.

**How a staff engineer actually uses it.** Decoupling buys you flexibility and charges you *traceability* — the whole point of an event is that the emitter doesn't know the listeners, which is exactly what makes "why did this fire / why didn't it" hard. The staff engineer treats a missing reaction as a subscription question first: is anyone actually listening? A signal with zero connections is the single most common "my event does nothing" bug. The second question is ordering and re-entrancy: immediate events fire synchronously mid-update and can trigger *more* events before the first finishes, while deferred/queued events land next frame. Knowing which mode a bus uses tells you whether a one-frame lag or a re-entrant cascade is even possible.

**One power move.** Instrument the bus itself, once, with a toggleable log of `event name → subscriber count → payload`. Built before you need it, this turns "event spaghetti" from an archaeology dig into a readable transcript of the frame. This is the highest-leverage piece of the "setup that pays rent" section below.

**Blind spot.** A tracer shows you the wiring, not whether the wiring *should* exist. It cannot tell you that two subscribers are reacting to the same event in a mutually inconsistent way, or that this should have been a direct call across a clear ownership boundary. That's a design judgment ([L10](./lessons/L10-architecture-at-scale.md)), not a readout.

### The memory profiler / allocation tracker

**What it is.** A view of what's being allocated (ideally per frame) and what's retained across frames. Unity's memory profiler and Tracy's allocation zones are typical; the key signal is *per-frame allocation* in a managed-memory engine, because steady garbage is what produces the periodic GC hitch.

**How a staff engineer actually uses it.** They separate two very different problems that look alike. A *hitch* is churn: something allocates every frame, the collector eventually runs, and you get a periodic spike. A *leak* is retention: something is created and never released, memory climbs monotonically, and eventually you crash or swap. The fixes are opposite — churn wants pooling and struct reuse; leaks want a lifetime/ownership fix, usually an entity or subscriber that's created and never freed. The profiler tells you which one you have by the *shape of the curve*: sawtooth is churn, staircase is a leak.

**One power move.** Snapshot memory at two points that *should* be identical — e.g. standing in the same room before and after one combat wave — and diff them. Anything present in the second snapshot that isn't in the first, when the world state is supposed to match, is your leak, named.

**Blind spot.** It shows bytes and types, not intent. It'll tell you ten thousand event-subscription objects are alive; it won't tell you they're alive because you subscribe on spawn and never unsubscribe on death. The "why" is a lifetime-ownership bug you reason about, not measure.

### The save-file inspector / differ

**What it is.** The save format is text or inspectable structured data (JSON, a resource, a documented binary), and you can read it and diff two versions. This is a tool in the sense that a save file is a *materialized snapshot of your authoritative state* ([L09](./lessons/L09-data-driven-and-saves.md)) — reading it is reading your data model's ground truth.

**How a staff engineer actually uses it.** A save file is the cleanest possible statement of "what does this game consider the minimal state needed to reconstruct the world." When load produces a wrong world, they diff the save against a known-good one and the wrong field jumps out. When a schema migration is suspect, they load an old save and diff the re-serialized result against the original to see exactly what the migration added, dropped, or defaulted. If your save is opaque binary with no version field, that opacity *is* the bug you'll hit later — visibility here is worth designing for.

**One power move.** Keep a corpus of old-version saves from every release and load-test them in CI on every build. Save-migration bugs are the ones that reach players you can't reach back — the tool's real power is regression prevention, not incident forensics.

**Blind spot.** It shows persisted state only. Everything *derived* — computed at load, rebuilt from the seed, reconstructed from other fields — is invisible in the file and can still be wrong. A correct save that loads into a wrong world means the bug is in rehydration, not serialization.

### Deterministic replay / input log

**What it is.** If your simulation is deterministic (same initial state + same input sequence → same result, the property from [L09](./lessons/L09-data-driven-and-saves.md)), then recording the seed and the per-frame input stream lets you replay any session exactly. Even where full determinism isn't practical, logging the input and key events gives you a reconstructable timeline.

**How a staff engineer actually uses it.** This is the antidote to the heisenbug — the bug that disappears when observed. Instead of trying to catch it live, you capture the input log from the session where it happened and replay it offline, as many times as you need, with instrumentation the live game couldn't afford. Determinism turns "it happened once and I can't reproduce it" into a unit-test-shaped artifact.

**One power move.** When a player reports an unreproducible bug, ship the ability to attach the input log to the report. A replayable log turns a support ticket into a fixable, re-runnable case — the single biggest force multiplier for bugs you'd otherwise never catch.

**Blind spot.** Determinism is fragile and easy to break — a single un-seeded random call, a float difference across platforms ([floating-point](../floating-point/_index.md) matters here), a system that reads wall-clock time — and a broken replay diverges silently and misleads you. The tool is only as trustworthy as the determinism discipline underneath it.

---

## Choosing under pressure

When the room is tense and you have one move, pick by the *shape* of the symptom, not the system you suspect.

- **"It's in the wrong place / it's following the wrong thing."** Remote scene/node inspector first. Read the live parent and transform. This is a scene-graph structure question and structure is exactly what the live tree shows.
- **"It's stuttering / the frame rate is dropping."** Frame profiler first, and immediately classify: spike or creep? A hitch and a slow leak share a symptom and have opposite fixes. Do not touch code until the curve shape has told you which one you're chasing.
- **"This entity behaves wrong."** Entity/component inspector first. Read its data and — in ECS — its archetype/query membership before you read any system's logic. The bug is usually missing/extra data or a query boundary, not the system body.
- **"A reaction fired that I can't explain (or didn't fire when it should)."** Event/signal tracer first. Check subscriber count before anything else; zero listeners and re-entrant cascades are the two dominant event bugs, and both are visible at the wiring.

The meta-move: **let the symptom's shape choose the instrument.** Reaching for the debugger on a stutter, or the profiler on a mis-parented sprite, is how good engineers waste the first twenty minutes.

---

## Setup that pays rent

The staff move is that the incident is not the time to add instrumentation. You configure these *before* you need them, so the day something breaks you're reading gauges instead of installing them.

- **An on-screen debug HUD, toggled by a hotkey.** Frame time (ms, not just FPS — FPS hides the spikes), entity/node count, and the current top-level state ([L08](./lessons/L08-state-and-state-machines.md)). This single overlay catches leaks (count creeping), hitches (ms spiking), and state bugs (stuck in the wrong state) at a glance, all session long, for near-zero cost.
- **A logging shim around the event bus.** One toggleable middleware that records every publish — name, payload, subscriber count. Build it once and event spaghetti becomes a readable transcript. Retrofitting this mid-incident means editing the very system you're trying to observe.
- **Named profiler zones around your major systems.** Don't wait for a profiler to show you an anonymous blob. Wrap movement, AI, physics, rendering, and spawning in named zones (Tracy-style, or the engine's marker API) so the timeline reads as *your architecture's system names*, not stack frames.
- **A version field in every save, and a corpus of old saves in CI.** Per [L09](./lessons/L09-data-driven-and-saves.md), the version field is non-negotiable, and the archived old-version saves are what let a migration test run on every build. Save-migration bugs reach players you cannot patch retroactively; this is the cheapest insurance in the whole engine.
- **Deterministic-simulation hygiene, if you can afford it.** A single seeded RNG, no wall-clock reads inside the sim, inputs captured per frame. Determinism you designed in from the start makes replays free; determinism bolted on after ship is a rewrite.
- **A frame-step and slow-motion toggle.** The ability to advance one tick, or run the loop at 1/10th speed, turns fast order-dependent bugs into observable ones. Build the hooks while the loop is small.

Every one of these is cheap to add on a calm day and impossible to add gracefully during a fire. Instrument first; the gauges are what let you debug at staff level when the next section's failures actually arrive.

---

## See also

- [Debugging at Staff Level](./debug.md) — the playbook that drives these instruments once something breaks
- [Concepts ladder](./concepts.md) — the terminology and rung structure these tools serve
- [Game Programming Patterns](../game-programming-patterns/_index.md) — the patterns (observer, state, component) whose runtime behavior you're inspecting
- [Game Performance Optimization](../game-performance-optimization/_index.md) — where the frame profiler and memory tools go deep
- [Game Engines](../game-engines/_index.md) — engine-specific inspector, profiler, and debugger details
