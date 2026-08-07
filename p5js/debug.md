---
title: "p5.js — Creative Coding: Debugging at Staff Level"
tags: [p5js, creative-coding, javascript, debugging]
---

# p5.js — Creative Coding: Debugging at Staff Level

> How to diagnose a sketch that's wrong on the canvas — where the bug repaints sixty times a second, there's no stack trace, and "it looks off" is often your only symptom.

Debugging p5.js is unlike debugging a backend service in one decisive way: **the failure is usually visual, not exceptional.** Your code doesn't throw — it just draws the wrong thing. There's no red stack trace, no failing assertion, no log line screaming at you. A shape is in the wrong place, the motion stutters, the colors are muddy, the whole thing crawls. The bug is a picture, and pictures don't come with line numbers. The staff-level skill is converting that visual wrongness back into a specific value, a specific frame, and a specific line — and knowing the characteristic ways this particular layer betrays you so you look in the right place first.

---

## How this layer fails

Creative-coding bugs cluster into a handful of shapes that recur across every sketch you'll ever write. Learn the taxonomy and half your diagnoses become pattern-matching.

**Transform-stack imbalance.** Every `push()` must have its `pop()`. Miss one and the coordinate system drifts a little more each frame — shapes creep, rotate, or fly off cumulatively because the matrix never resets. The tell is a bug that *worsens over frames* rather than being wrong from frame one. This is the single most common intermediate-level bug and it's covered head-on in [L05: transforms, push, pop, matrix](./lessons/L05-transforms-push-pop-matrix.md).

**The NaN cascade.** One bad arithmetic operation — a divide by zero, a `sqrt` of a negative, an `atan2` on a zero vector, `normalize()` on `(0,0)` — produces `NaN`, and NaN is contagious: it propagates through every subsequent calculation and every affected shape silently vanishes (p5 draws nothing at a NaN coordinate rather than erroring). You see a shape disappear with no error in the console. The disappearance *is* the error message.

**Draw-order occlusion.** The painter's algorithm means later draws cover earlier ones. Your shape is there, correctly positioned, perfectly fine — and being painted over by a `background()` call or a fill-covering rectangle drawn afterward. Nothing is broken except the ordering. This masquerades as a "missing" shape and wastes hours if you go hunting in the geometry.

**The accumulation/clear confusion.** Forgetting `background()` in `draw()` (so frames stack into trails) or calling it when you wanted trails — the classic rung-1 confusion that never fully goes away. Symptoms: unwanted smearing, or conversely, a trail effect that won't render because you're clearing every frame.

**Per-frame allocation rot.** Minting objects inside `draw()` — a fresh `createVector()` per particle per frame, a new array every loop — feeds the garbage collector until it stutters. The sketch starts smooth and degrades. This is a *performance* failure with a *temporal* signature, and it's the heart of [L10](./lessons/L10-performance-architecture-and-scaling-a-sketch.md).

**Unbounded growth.** The array of particles/agents/shapes that spawns but never culls. Frame rate bleeds out as the array climbs into the thousands. Cousin of allocation rot; the fix is a cull pass, not an optimization.

**Radians/degrees mismatch.** You reason in degrees, p5 defaults to radians (or you set `angleMode` in one place and forget it in another). Rotations are wildly wrong — a "45-degree" turn spins 2578 degrees. The geometry is correct; the *units* are lying.

**Async asset races.** An image or sound used in `setup()` or `draw()` before it finished loading — because you called `loadImage()` outside `preload()`. Intermittent blank draws or errors that depend on network timing. Covered in [L08: images, pixels, and offscreen buffers](./lessons/L08-images-pixels-and-offscreen-buffers.md).

---

## The triage sequence

When a sketch is visually wrong, resist the urge to start editing geometry. Run this ordered sweep — it's ordered by *cost to check* and *likelihood*, so you eliminate the cheap common causes before the expensive rare ones.

**First: freeze it.** `noLoop()`, or drop the frame rate to a crawl. You cannot diagnose a moving target. Get the wrong frame to hold still so your eyes can actually read it. This costs one line and buys you the ability to think.

**Second: check the console for NaN and errors — even though you assume there are none.** A NaN doesn't throw, but if you log the suspect coordinates you'll see it immediately, and a vanished shape plus a NaN log is an instant diagnosis. Rule out the silent contagion before you theorize.

**Third: interrogate draw order and the clear.** Is `background()` where it should be? Is something painting over your shape afterward? Comment out later draws one at a time — if your shape reappears, you had an occlusion bug, not a geometry bug. This is seconds of work and catches an enormous fraction of "missing shape" reports.

**Fourth: audit the transform stack.** Count your `push()` and `pop()` calls — they must balance. If the bug worsens each frame, this is almost certainly your culprit. Temporarily drawing the origin as a dot after each transform block shows you exactly where the coordinate system has wandered.

**Fifth — and only now — suspect the math.** Log the actual values feeding the misbehaving shape: the vector, the angle, the mapped range. By this point you've eliminated the framework-shaped bugs (order, clear, transforms, NaN) and what remains is genuinely your arithmetic.

The *why* of this order: the first four checks are cheap, near-instant, and catch the bugs that are specific to p5's execution model — the ones a general JS debugger wouldn't prime you to look for. The math check is last because it's the most expensive to reason through and the least likely once the framework-level causes are ruled out. Beginners invert this order, start with the math, and burn an hour on geometry when the real bug was a missing `pop()`.

---

## Localizing the fault

The core question in any hard sketch bug is *which subsystem is lying*, and your job is to cut that search space in half with each move.

**Comment-out bisection on draw order.** The fastest cut. Systematically comment out halves of your `draw()` body. If the bug survives with the back half gone, it's in the front half — recurse. Because p5 draws are largely independent statements, this bisection is unusually clean; you can binary-search a hundred-line `draw()` down to the offending block in a handful of reloads.

**Freeze-and-step to bisect in *time*.** Some bugs aren't about *where* in the code but *when* in the animation. Bind `redraw()` to a key, pin the seed for determinism, and step frame by frame. The frame where a value spikes or a shape teleports localizes the bug to whatever transition happens at that moment — the edge collision, the particle spawn, the state change. You've bisected the timeline instead of the code.

**Isolate the subsystem in a scratch sketch.** When a particle system misbehaves inside a busy composition, rebuild *just the particle system* in an empty sketch. If the bug reproduces, it's in that subsystem and you've stripped away all the confounding neighbors. If it doesn't, the bug lives in the *interaction* between subsystems — often a shared transform or a global variable one system is mutating out from under another.

**Bisect the population.** With a hundred agents and one misbehaving, don't inspect all hundred. Halve the count. Still broken? The bug's in the surviving half — or it's not population-dependent at all, which is itself a strong clue (it's in the shared setup, not per-agent logic). `console.table()` the whole array in one frozen frame and scan for the outlier row.

**Toggle features via your parameter panel.** If you built the knobs (see [tools](./tools.md)), turn subsystems off one at a time until the bug vanishes. The last thing you turned off owns the bug. This is bisection over *features* rather than code lines, and it's the fastest cut when the sketch is large.

---

## The hard bugs

**The intermittent spawn / one-in-a-thousand glitch.** A particle occasionally flings off-screen; a flow field occasionally knots. Intermittent means input-dependent or seed-dependent, and the nightmare is that you can't reproduce it to study it. **How you corner it:** pin `randomSeed()`/`noiseSeed()` and, if that doesn't reproduce it, the non-determinism is entering through live input (`mouseX`, `deltaTime`, audio, webcam) — so log every spawn's initial values and add a guard that freezes the sketch (`noLoop()`) the instant a value exits its expected range. Now the bug catches *itself* and holds the frame for you to inspect. You've built a trap instead of hunting.

**The transform leak.** A missing `pop()` deep in a nested helper, so the whole scene drifts imperceptibly each frame — imperceptible until a minute in when everything's visibly askew. **How you corner it:** it *accumulates*, so freeze at frame 1 (looks fine) and frame 500 (visibly wrong) and confirm the drift is progressive — that signature alone says "stack imbalance." Then draw the origin as a dot at the top and bottom of every transform block; the dot that's in the wrong place after a block names the unbalanced pair.

**The GC stutter / allocation heisenbug.** The sketch runs at a buttery 60fps in isolation but stutters when you profile it or when the tab's been open a while — because garbage collection fires irregularly, so the stutter moves around and vanishes when you look too hard. **How you corner it:** don't chase individual stutters; take two heap snapshots minutes apart and diff object counts. Growing counts of transient objects (vectors, arrays) that should be stable name the allocation site. The fix is to hoist allocation out of `draw()` — reuse vectors, preallocate arrays. See [L06: vectors and particle systems](./lessons/L06-vectors-and-particle-systems.md) and [L10](./lessons/L10-performance-architecture-and-scaling-a-sketch.md).

**The pixel-buffer desync.** You manipulate `pixels[]` but forget the `loadPixels()`/`updatePixels()` bracket, or you mix direct pixel writes with `get()`/`set()` and the buffer and the canvas disagree about reality. **How you corner it:** the canvas shows stale or partial data with no error. Isolate the pixel operation into an off-screen `createGraphics` buffer you draw to the corner of the screen at 1:1, so you can *see the buffer's actual contents* separately from the composited result. The discrepancy between what the buffer holds and what the canvas shows localizes the missing sync call. See [L08](./lessons/L08-images-pixels-and-offscreen-buffers.md).

**The frame-rate-dependent physics bug.** Motion tuned at 60fps that behaves differently on a 30fps machine or a 144Hz monitor — bounces too hard, drifts too slow — because the code advances state per-frame instead of per-unit-time. **How you corner it:** it's a heisenbug of *hardware*, not code, so it hides on your dev machine. The tell is "works for me, wrong for them." Reproduce by throttling the frame rate deliberately and confirming the behavior changes; the fix is to scale motion by `deltaTime` so a frame's worth of movement is proportional to elapsed time, not frame count. This is the discipline established back at [L03: variables, motion, and frame state](./lessons/L03-variables-motion-and-frame-state.md).

---

## False trails

Some symptoms in this domain reliably point people at the wrong cause. Knowing them saves you from confident wrong turns.

**"The shape is gone, so my coordinates are wrong."** Usually false. A missing shape is far more often NaN contamination, draw-order occlusion, or a transform pushing it off-canvas than it is a genuinely miscomputed position. Check those three before you touch the coordinate math — the geometry is innocent most of the time.

**"It's slow, so I need to optimize my draw calls."** Often false. Degradation *over time* is a memory/culling problem, not a per-frame-cost problem, and optimizing individual draw calls does nothing for a leaking array. Read the *shape* of the slowdown first: bad-from-frame-one is a cost problem; gets-worse-over-time is a growth problem. They have opposite fixes.

**"The rotation is wrong, so my trig is wrong."** Frequently it's a units mismatch — radians vs degrees, or an `angleMode` set in one place and assumed elsewhere. Your trig is probably fine; your *units* are lying. Check the angle mode before you re-derive the math.

**"It works in the editor but breaks when I deploy it."** Rarely a code bug — usually an asset-loading race (an image referenced before `preload()` finished) or a path/CORS issue with how assets load from the deployed origin versus the editor. Chasing the render logic wastes the afternoon; check that assets actually arrived.

**"The particle count is fine, so it's not a memory issue."** The count you *see* isn't the count in the *heap*. Dead objects you've spliced from your own array can still be retained if something else references them, and off-screen WEBGL resources leak invisibly to a casual count. Trust the heap snapshot diff, not your array's `.length`.

---

## When to stop debugging

A staff engineer knows that root-causing and stabilizing are different jobs, and that doing them in the wrong order costs you. For a personal sketch, root-cause freely — the stakes are low and the learning is the point. But the moment a sketch is *shipped* — an installation running at an event, an embedded piece on a live page, a generative tool people depend on — the calculus flips: **stabilize first, root-cause second.**

**Mitigate-first triggers:** if the sketch is live and degrading (the GC stutter creeping in over a long-running installation, an array leaking toward a crash), your first move is not the diagnosis — it's the stopgap. Add a hard cap on the particle array so it can't grow unbounded, or wire a periodic soft reset that clears accumulated state on a timer, buying uptime while you investigate offline. A running-but-imperfect installation beats a perfect one you took down to debug in front of an audience.

**Rollback-first triggers:** if a bug appeared after a change and you can't localize it fast, revert to the last-known-good version rather than debugging live. Creative code is especially prone to this because "good" is subjective and visual — you'll know the good version when you see it, and getting back to it is often faster than reasoning forward from the broken one.

**Preserving evidence while you stabilize:** the trap is that stabilizing *destroys the repro*. Before you reset or roll back, capture what you'll need to root-cause later — **log and save the seed** (the single most valuable artifact; it lets you replay the exact bad run offline), `saveCanvas()` the broken frame so you have the visual symptom on record, and note the frame count and any input state at the moment of failure. A seed plus a saved frame plus a frame number is a complete bug report you can reproduce at leisure. Reset the live sketch, walk away with the evidence, and do the real diagnosis where no one's watching the canvas.

---

## See also

- [Tools — your instrument panel](./tools.md)
- [Concepts ladder — the route up](./concepts.md)
- [three.js](../three-js/_index.md) — when the sketch outgrows 2D and needs a real 3D/WEBGL pipeline
- [Web performance](../web-performance/_index.md) — frame budget, the render loop, and profiling at the browser level
- [Debugging](../debugging/_index.md) — the general discipline this guide specializes for the canvas
