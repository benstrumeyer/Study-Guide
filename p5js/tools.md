---
title: "p5.js — Creative Coding: Tools"
tags: [p5js, creative-coding, javascript, tools]
---

# p5.js — Creative Coding: Tools

> Your instrument panel for a running sketch: the handful of tools that turn "it looks wrong" into "here is the frame, the value, and the line that produced it."

A p5.js sketch is a strange thing to instrument. There is no server log, no stack trace waiting in a file, no test suite that fails loudly. There is a canvas repainting sixty times a second and a `draw()` loop that has already moved on by the time you notice something is off. The tools below are the ones that give you leverage on that moving target. None of them are p5-specific gadgets — they are the browser's own instruments, plus two or three habits of thought — but a staff-level creative coder reaches for them in a different order and with different intent than the tutorial does.

The through-line: **you cannot debug what you cannot freeze.** Every tool here is, at bottom, a way to stop time, sample a value, or replay a frame so you can look at it with human eyes instead of guessing at 60 fps.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| `console.log` + `frameCount` gating | "What is this value *right now*, and is it drifting over frames?" | First instinct for any wrong number, NaN, or off-screen shape. Gate it so it prints once, not 60×/sec. |
| DevTools Performance panel (flame chart) | "Where is my frame budget going, and what stalls it?" | Any time the sketch drops below target frame rate or stutters. This is rung 10's core instrument. |
| `noLoop()` / `redraw()` / `frameRate(0)` | "What does exactly *this* frame contain, held still?" | When motion is too fast to see, or you need to inspect one deterministic frame. |
| DevTools Memory / heap snapshot | "Am I allocating garbage every frame? Is something leaking?" | When frame rate degrades *over time* rather than being bad from frame one. |
| The `randomSeed()` / `noiseSeed()` pair | "Can I make this bug happen the same way twice?" | The moment a bug is intermittent. Reproducibility is a debugging tool, not just an art tool. |
| `p5.Vector` logging + on-canvas debug draw | "Where is this thing actually pointing / positioned in world space?" | Vector math, transforms, particle physics — anything where the number lies but the arrow tells the truth. |
| Browser DevTools Sources (breakpoints) | "What is the full state at the exact line where it breaks?" | When `console.log` archaeology gets slow and you need to freeze the whole scope at once. |
| `loadPixels()` inspection / off-screen `createGraphics` probe | "What is actually in this pixel buffer?" | Pixel manipulation, image sampling, blend modes, anything where the buffer's contents are suspect. |

---

## Core tools, deeply

### `console.log`, but disciplined

The tutorial move is to sprinkle `console.log(x)` and watch the console fill with a thousand identical lines a second until the tab chokes. The staff move is to treat logging as **sampling**, not streaming. You gate it on `frameCount` so it fires on a schedule you control: log once at frame 1 to see initial state, log every 60th frame to watch a slow drift, or log only when a value crosses a boundary you care about (the frame a particle's `y` first exceeds the canvas height, the frame velocity first goes NaN). A single well-placed conditional log that fires ten times over ten seconds tells you more than a firehose that fires ten thousand times and drowns the signal.

The deeper habit: log *deltas and invariants*, not raw values. "Position is 340" is weak. "Position jumped 87px in one frame when every other frame moved 4px" is a diagnosis. Log the thing that should be constant and watch for the frame it isn't.

**Power move:** `console.table()` for arrays of particles or objects. When you have a hundred particles and one is misbehaving, dumping the array as a table (gated to a single frame with `noLoop()` or a `frameCount` check) lets you scan every particle's position, velocity, and age in an aligned grid and spot the outlier row instantly — the one with the negative lifespan or the velocity of nine thousand.

**Blind spot:** logging tells you a value but destroys your sense of *timing and rate*. A number in the console has no frame budget attached. It cannot tell you that reading that value cost you 8ms, or that the real problem is you're computing it 400 times per frame instead of once. For anything performance-shaped, the log lies by omission — you need the Performance panel.

### The DevTools Performance panel

This is the single most under-used tool by people who write beautiful p5 sketches that mysteriously chug. The tutorial never mentions it. A staff engineer records a few seconds of the running sketch and reads the flame chart like an X-ray: each frame is a bar, and inside each bar you see exactly which functions ate the milliseconds. You are hunting for two shapes. First, the **fat frame** — one `draw()` call that towers over its neighbors, usually a per-frame allocation or an accidental nested loop over pixels. Second, the **staircase** — frames that get steadily wider over time, the signature of a leak or an unbounded array you forgot to cull.

You do not use it to admire a good frame. You use it to find the one function that owns your budget. At 60 fps you have ~16.7ms per frame for *everything* — your draw calls, the browser's compositing, garbage collection. The panel shows you how much of that you're actually spending and where.

**Power move:** record while you deliberately stress the sketch — spawn ten times the particles, drag the mouse frantically, resize the canvas — then find the function whose bar grows fastest under load. That's your scaling bottleneck, and it's almost never the function you'd have guessed. It's usually something innocent-looking that runs once per element per frame.

**Blind spot:** the profiler tells you *where* time goes but never *why the design demands it*. It will happily show you that `updatePixels()` costs 6ms and let you optimize around it, when the real answer was to cache that render to a `createGraphics` buffer and not recompute it every frame at all. The flame chart measures the world as built; it cannot imagine the sketch rearchitected.

### `noLoop()` / `redraw()` — freezing time

The `draw()` loop is a liability when you're debugging because the evidence repaints before you can read it. `noLoop()` stops the loop dead so the canvas holds a single frame; `redraw()` advances it exactly one frame on demand. Wire `redraw()` to a key press and you get a manual frame-stepper — space-bar through your animation one frame at a time and watch a bug develop in slow motion, the way a film editor scrubs a reel. This is how you catch the *specific frame* where a shape teleports or a value spikes, which is nine-tenths of the diagnosis.

**Power move:** combine frame-stepping with `randomSeed()`. Seed the sketch so the "random" sequence is fixed, then step frame by frame — now the bug is both slowed down *and* perfectly reproducible, so you can step to frame 47, add a log, reload, and land on the identical frame 47 with fresh instrumentation. You've turned a live animation into a deterministic replay you can interrogate.

**Blind spot:** freezing time changes the physics. Anything that depends on `deltaTime` or real elapsed time behaves differently when stepped manually — a frame-stepped sketch runs at whatever wall-clock rate you press the key, so timing bugs that only appear at true 60fps can vanish under the microscope. Freeze to inspect state, not to reproduce timing races.

### The Memory panel and heap snapshots

Reach for this when the tell is *degradation over time*: the sketch is smooth for thirty seconds, then gradually grinds. That temporal signature almost always means allocation — you're minting new objects every frame (a fresh `createVector()` inside a tight loop, a new array each `draw()`) and the garbage collector is falling behind, or worse, something is holding references and never releasing. Take a heap snapshot early, run the sketch, take another, and diff them. Growing object counts that should be stable are your leak.

**Power move:** the comparison view between two snapshots, filtered to your own class names. If your `Particle` count climbs to 4,000 when your emitter should hold it at 300, you have a culling bug — you're spawning but never removing dead particles from the array. The snapshot diff names the exact class and count; you don't have to guess.

**Blind spot:** it sees objects, not *canvas pixels or GPU state*. A WEBGL sketch can leak textures or framebuffers that the JS heap snapshot barely reflects. And it says nothing about whether the allocation *matters* — allocating is only a problem if it's on the hot path, and the snapshot can't tell you the difference between a harmless setup allocation and a per-frame catastrophe.

### Seeds as a debugging instrument

`randomSeed()` and `noiseSeed()` are taught as art tools — "make your generative piece reproducible so you can iterate." Their sharper use is as a **debugging primitive.** The worst p5 bugs are intermittent: a particle occasionally spawns with a velocity that flings it off-screen, a flow field occasionally knots up. Intermittent means unreproducible, and unreproducible means you're debugging by superstition. Pinning the seed converts "it sometimes does the thing" into "it does the thing every run at frame N," and a reproducible bug is a nearly-solved bug.

**Power move:** when you hit an intermittent bug in the wild (unseeded), log the seed you were running so you can pin *that exact bad run* afterward. Generate a random seed at startup, log it, feed it to `randomSeed()` — now every session is secretly reproducible, and when something breaks you have the magic number to replay it.

**Blind spot:** seeding only controls p5's own generators. It does nothing for non-determinism that enters through `mouseX`, real `deltaTime`, `millis()`, webcam frames, audio input, or async image loads. A bug that rides in on any of those inputs will laugh at your fixed seed — reproducibility there means recording and replaying the *input*, not the seed.

### On-canvas debug drawing

The most p5-native tool of all: when a number won't tell you what's wrong, **draw the number.** Vector math and transforms are where intuition fails hardest — a velocity of `(-3, 5)` means nothing to your eyes, but a red line drawn from the particle along that vector means everything. Draw velocity vectors as arrows, draw bounding boxes, draw the origin as a dot after every `translate`, draw the noise field as a grid of short lines showing each cell's angle. You are converting invisible state into pixels your visual cortex can debug at a glance.

**Power move:** a toggle-able debug layer bound to a key. Press `d` and every particle sprouts its velocity arrow and ID, the coordinate origin lights up, frame rate prints in the corner. Press it again and you're back to the clean art. Build this early; it becomes the lens you see the whole sketch through, and it costs nothing when toggled off.

**Blind spot:** debug draws are subject to the *same transform stack* they're trying to reveal. If your bug is a mismatched `push()`/`pop()`, your debug arrow gets drawn under the same broken matrix and lies right along with everything else. When the transform stack itself is suspect, drop your debug draw *outside* all transforms, in raw screen coordinates, or it inherits the very corruption you're hunting.

---

## Choosing under pressure

**"A shape is off-screen / invisible / in the wrong place."** Freeze first: `noLoop()` so it stops moving. Then check the cheap, common causes in order — is `background()` painting over it, is it drawn before a fill-covering rect, are the coordinates NaN (log them), is it outside the canvas, is there an unmatched transform pushing it into another zip code? Draw the origin as a dot to see where "0,0" actually is after your transforms. Ninety percent of vanished-shape bugs are one of: NaN coordinate, transform stack imbalance, or draw-order occlusion.

**"It's chugging / dropping frames."** Do not optimize by intuition — record the Performance panel first. Find the fat function. Only then decide whether the fix is caching to `createGraphics`, cutting per-frame allocation, or reducing element count. Guessing at the bottleneck is how you spend an afternoon optimizing the function that wasn't the problem.

**"It gets slower the longer it runs."** That temporal signature points straight at memory — take two heap snapshots and diff them. Look for an array that grows without bound (missing cull) or objects that should be transient surviving across frames. Don't touch the Performance panel first here; degradation-over-time is a memory shape, not a per-frame-cost shape.

**"It only breaks sometimes."** Reproducibility is job one. Pin `randomSeed()` and `noiseSeed()`, and if the non-determinism comes from input, record the input sequence. You cannot fix what you can't reproduce, so your first move isn't a fix — it's converting the intermittent bug into a deterministic one.

---

## Setup that pays rent

The staff move is that **the incident is not the time to add your instruments.** By the time the sketch is misbehaving in front of you, wiring up debug scaffolding costs you your momentum and your train of thought. Build the panel before you need it.

- **A debug-draw toggle, from day one.** Bind a key to a boolean that turns on velocity arrows, origin dots, bounding boxes, entity IDs, and a live frame-rate/particle-count readout in a corner. Cheap when off, invaluable when on. This is the single highest-leverage habit in the whole discipline — most creative-coding debugging *is* on-canvas debugging, and you want the lens already ground.

- **Seed logging at startup.** Generate a seed, log it, feed it to `randomSeed()`/`noiseSeed()`. Now every run is quietly reproducible and every wild bug comes with a replay ticket. This costs three lines and buys you out of superstition debugging forever.

- **A frame-rate readout you never remove.** A tiny always-on `frameRate()` display in the corner turns "feels a bit sluggish" into a number you can watch degrade in real time. You want the trend visible before it becomes a complaint.

- **`createGraphics` seams around expensive draws — planned, not retrofitted.** Structure the sketch so that anything static or slow-changing (a background field, a rendered image reinterpretation, cached geometry) already lives on its own off-screen buffer. Retrofitting this under performance pressure means untangling draw order; designing it in means the optimization is a one-line change when the profiler finally points at it.

- **Instance mode before you think you need it.** Global mode is fine until the day you embed a second sketch, or a testing harness, or a parameter panel, and the global namespace bites. Reaching for instance mode is far cheaper as an architectural decision at the start than as a desperate refactor at rung 10. See [L10: performance, architecture, and scaling a sketch](./lessons/L10-performance-architecture-and-scaling-a-sketch.md) for the full argument.

- **A tunable parameter surface.** Even a crude set of variables you can nudge (or a lightweight on-screen control panel) lets you bisect a visual bug by *turning features off* until it disappears — the fastest way to localize which subsystem is lying. Building the knobs before the incident means you can twist them the moment something looks wrong.

---

See also: [Concepts ladder](./concepts.md) · [Debugging at staff level](./debug.md)
