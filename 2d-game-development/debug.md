# 2D Game Development: Debugging at Staff Level

> Almost every 2D-game bug is a correct number landing on the wrong frame, or a collider that isn't where its art is. This is the playbook for cornering both — fast, in order, without chasing ghosts.

Debugging a 2D game is different from debugging a web service in one decisive way: the bug is usually *visible*, running, sixty times a second, right in front of you — you just can't see it at speed. The whole discipline is about slowing the world down, drawing the invisible number onto the thing it belongs to, and cutting the search space until the wrong frame, pixel, or collider is cornered. This guide assumes you've wired the panel from [tools.md](./tools.md); here we use it under fire.

The failure taxonomy below is specific to *this* layer — the plane, the loop, the clock, the grid, the colliders, the camera (Rungs 1–7) and the architecture that holds them (Rungs 9–10). None of it is generic "check your logs" advice, because in a game the log is the least useful instrument you own.

---

## How this layer fails

2D games fail in a small number of characteristic shapes. Learn the shapes and half your diagnosis is done before you touch a tool.

**Frame-rate coupling.** The oldest and most common failure: behavior that's tied to *frame count* instead of *wall-clock time*. Movement that's 5 px/frame runs at double speed on a 120 Hz monitor; an animation advanced one cell per loop plays twice as fast at 120 fps as at 60 (Rungs 3–4). The tell is "it's wrong on the other machine" or "it got faster when I upgraded my GPU." The root is a missing delta-time multiply or an animation stepped by loop iterations rather than by an accumulator against a clock.

**The sprite-is-not-the-collider gap.** Art has whitespace and off-center anchors; the collision body is a separate rectangle that is routinely the wrong size or offset a few pixels from the visible sprite (Rung 2, Rung 6). Symptom: "I walk through walls" or "I snag on empty air." The pixels lie; the collider is the truth, and it's usually a couple pixels or one anchor setting away from correct.

**Tunneling.** A fast object moves so far in one frame that it's on the near side of a thin wall this frame and the far side next frame, with no frame in between where it overlaps — so the collision check never fires (Rung 6). Symptom: slow objects collide fine, fast ones phase through. This is a *sampling* failure, not a geometry failure, and no amount of enlarging the collider fixes it reliably — the cure is swept collision.

**Coordinate-space confusion.** World space, screen space, and grid-cell space are three different coordinate systems, and mixing them is a top source of "it draws in the wrong place" bugs (Rungs 1, 5, 7). Forgetting to subtract the camera offset draws world objects at raw world coordinates; using world pixels where the tilemap wants grid cells indexes the wrong tile; the y-down convention (Rung 1) inverts anything ported from math-class Cartesian thinking.

**Timestep and accumulator bugs.** Once you separate a fixed physics timestep from a variable render rate (Rungs 6, 10), a new failure class appears: the "spiral of death," where a slow frame requires multiple physics steps to catch up, which makes the next frame slower, which requires more steps. Also here: render interpolation done wrong, producing jitter or objects that visibly lag their true physics position.

**Ordering bugs.** The update order of systems within a frame is load-bearing and invisible. Reading input after movement, resolving collision before applying velocity, moving the camera before the player it follows, drawing the HUD before the world (Rungs 6, 7, 9) — each produces a subtle one-frame lag or visual glitch that looks like a physics bug but is really a sequencing bug.

**Allocation and GC hitching.** Spawning and destroying objects at high frequency — bullets, particles, damage numbers — churns memory and triggers garbage-collection pauses that spike frame time (Rung 9). Symptom: smooth gameplay with periodic hitches synced to bursts of spawning. The fix is architectural (object pooling), not a micro-optimization.

**Rendering-order and blend bugs.** Wrong z-index paints a sprite behind what it should be in front of; a wrong blend mode makes a sprite invisible or washed out; non-integer camera scale makes pixel art shimmer and atlas frames bleed at their seams (Rungs 2, 7). These *look* like the object isn't being drawn when it's being drawn perfectly, just wrong.

**State-machine desync.** Animation state and gameplay state drift apart: the character shows the "idle" clip while physically moving, or an attack's hitbox is active on different frames than the attack animation shows (Rungs 3, 8). The visual and the simulation disagree about what the entity is doing.

---

## The triage sequence — the first fifteen minutes

Order matters because each step either fixes the bug or *cheaply rules out a whole class*, narrowing what the next step has to consider. Don't skip ahead to the exciting hypothesis; the boring checks are boring because they're usually right.

**First: reproduce it and pin the frame rate.** Before anything, get the bug to happen reliably, and *cap your frame rate low* (or uncap it high) while you do. This one move instantly confirms or eliminates the single largest bug class — frame-rate coupling. If the bug changes character when the frame rate changes, you're done theorizing: it's a delta-time or accumulator problem (Rungs 3–4), go straight to the movement/animation timing. If it's identical at 30 and 120 fps, you've ruled out timing coupling and saved yourself an hour.

**Second: turn on the debug draws.** Flip the single hotkey (from tools.md) that shows colliders, velocity vectors, state labels, and the camera dead zone. Look at the running bug with the invisible numbers now visible. For anything involving contact or movement, *see the real colliders* — the sprite-is-not-the-collider gap and coordinate-space confusion both usually resolve themselves the instant the true boxes and vectors are on screen. This is second, not first, because it costs nothing and answers the two most common questions ("where's the collider really?" and "what's the velocity really?") without any thinking.

**Third: check the data, then the frame time.** If it's a level/spawn/trigger bug, open the tilemap and verify the actual tile IDs, layers, and object properties (Rung 5) — the bug is often in the data, not the code, and you'd waste the whole session in the debugger otherwise. If it's a stutter or slowdown, read the frame-time graph for the *pattern* (every spawn? periodic? at chunk boundaries?) before opening the profiler. Only after these three steps — timing ruled in or out, colliders and vectors visualized, data and frame-time pattern checked — do you form a specific hypothesis and reach for the frame stepper or profiler to confirm it.

Why this order: it moves from the cheapest, highest-yield checks (which machine, which frame rate) through the highest-visibility checks (draw the invisible), to the data, and only then to deep tools. Each step eliminates a failure family from the taxonomy above, so by minute fifteen you're not staring at all nine shapes — you're down to one or two.

---

## Localizing the fault — cutting the search space in half

The plane, the loop, and the clock each give you a natural axis to bisect along. Pick the axis the symptom points at.

**Bisect in time with the frame stepper.** For any single-frame or transition bug (flicker, tunneling, hit-stop length, animation-event timing), pause and step. Step up to the frame *before* failure and read every overlay; step once and read again. You are binary-searching the timeline: the fault lives in the transition between the last good frame and the first bad one. For tunneling specifically, this immediately distinguishes "overlapped and resolved wrong" (a response bug) from "never overlapped at all" (a sampling bug needing swept collision) — the presence or absence of an overlapping frame is the whole diagnosis.

**Bisect in space with coordinate reasoning.** For "it draws in the wrong place," ask which of the three coordinate spaces is wrong. Draw the object's *world* position as text on the object and its *screen* position separately; if world is right and screen is wrong, the camera transform is the culprit (Rung 7). If you're indexing a tilemap, print both the world pixel and the computed grid cell (Rung 5) — a mismatch localizes to your world-to-grid conversion, not the tile data. This turns a vague "wrong position" into "the bug is in exactly one of three well-defined transforms."

**Bisect the entity set.** For performance or a bug that only appears "sometimes with lots of stuff on screen," halve the entity count. Does the hitch survive with half the bullets? Half again. You're binary-searching for the threshold where the profiler's "physics: slow" becomes "physics: fine," which localizes to either a per-entity cost (scales linearly, points at object pooling or per-entity waste) or a pair-wise cost (scales quadratically, points at a missing broad phase, Rung 6).

**Bisect the update order.** For suspected ordering bugs (one-frame lag, camera judder), the search space is the list of systems in your update loop. Log or comment the order and move the suspect system by one slot — moving camera-follow to *after* player movement, for instance. If a one-slot move fixes or changes the bug, you've localized to a sequencing dependency, not a math error.

**Bisect by isolation.** Reproduce the bug in the smallest possible scene — one entity, one wall, no camera, no particles. If it survives in isolation, the fault is in that entity's own logic; if it only appears in the full scene, it's an *interaction* (ordering, shared state, a global manager, Rung 9). This is the single most powerful cut available and it's underused because building the tiny scene feels like a detour — it isn't.

---

## The hard bugs

These are the ones that eat days. Each has a signature and a way a staff engineer corners it.

**The heisenbug that vanishes when observed.** You add a print statement or the debugger's pause, and the bug disappears — because the print slowed the frame enough to change the delta time, or the pause let a coincidental timing resolve. The tell is that the bug is timing-dependent and your *observation* perturbs the timing. Corner it with **deterministic replay** (Rung 10): record the input stream until it happens once, then replay the exact input into a fixed-timestep simulation where your observation no longer changes the outcome. You've converted a timing-fragile bug into a stable fixture you can step through at will. If replay itself won't reproduce it, that's a *finding*: your simulation has hidden non-determinism (unseeded randomness, wall-clock reads, float or iteration-order differences), and that non-determinism may *be* the bug.

**The frame-perfect input clip.** The jump that only tunnels through the ceiling if pressed on the exact frame the player hits the corner; the input that only registers one frame in fifty. Impossible to reproduce by hand at speed. Corner it with rolling **input recording** always-on in dev builds: capture the moment when it finally happens, then replay + frame-step through the collision to watch the swept path and the resolution frame by frame. The bug that took twenty minutes to trigger by hand now reproduces on demand in one keystroke.

**Prod-only / platform-only rendering bugs.** Looks perfect in the editor and on your desktop; shimmers, tears, or shows seams on a different display, a different resolution, or the web build. The cause is almost always the render pipeline meeting reality: non-integer camera scale on a resolution you didn't test making pixel art sample at fractional boundaries and atlas frames bleed (Rungs 2, 7), or a blend/precision difference on the target platform. Corner it by reproducing the *exact* target resolution and scale factor locally, then a **GPU frame capture** (or the browser's rendering tools on web) to see the real draw calls and sampling. The fix is usually a pipeline setting — integer scaling, atlas padding/extrusion, a fixed logical resolution — not game code.

**The GC sawtooth hitch.** Gameplay is smooth, then hitches on a rhythm that matches bursts of spawning bullets, particles, or damage numbers (Rung 9). The frame-time histogram shows a flat line with periodic tall spikes — the sawtooth signature of a garbage collector reclaiming the churn of short-lived objects. Corner it by correlating the spikes with spawn events (they'll line up exactly), confirming allocation in the profiler's memory view, and fixing it *architecturally* with object pooling — pre-allocate, deactivate instead of destroy, reactivate from the pool. Chasing it as a per-frame optimization is wasted effort; it's a memory-lifecycle problem.

**The spiral of death.** With a fixed physics timestep catching up to a variable render rate (Rungs 6, 10), one slow frame demands several physics steps to catch up, which makes that frame slower, which demands more steps next time — the game locks up in a widening spiral. The tell is a game that runs fine until a momentary hitch and then never recovers, spinning faster and faster behind. Corner it by clamping the maximum number of physics steps per frame (accepting slow-motion over a death spiral) and by finding what caused the *first* slow frame — the spiral is a secondary effect; the primary is whatever hitched. This is a design flaw in the loop, not a bug in the game logic.

**The invisible-but-drawn sprite.** A sprite that should be on screen isn't — and it's not a logic bug, the object exists and its draw call is being issued. Corner it with a **frame capture**: you'll typically find it *is* drawn, but behind an opaque layer (z-order, Rung 2), with alpha zero, in the wrong blend mode, or just outside the viewport because of a coordinate-space error (Rung 7). The capture collapses "why isn't it drawing" into "it's drawing here, wrong, for this reason."

---

## False trails

Symptoms in this domain that reliably point people at the wrong cause. Knowing them saves the wasted hour.

**"It passes through walls, so my collision math is broken."** Usually the collision math is fine and the *collider is the wrong size or offset from the art* (turn on debug draw and look), or the object is *tunneling* (a sampling problem needing swept collision, not a bigger box or a fixed formula). People rewrite correct AABB code for hours when the box was just two pixels too small.

**"It's slow, so I need to optimize my rendering / reduce draw calls."** Only if you're GPU-bound. The profiler routinely reveals a "slow" 2D game is *CPU-bound* — dominated by game logic or physics, not drawing — and every hour spent batching sprites does nothing. Never optimize before the profiler tells you which world you're in; the intuition "it's a graphics thing" is wrong as often as it's right.

**"It runs differently on the other machine, so it's a hardware/driver problem."** Almost always it's *frame-rate coupling* in your own code (Rungs 3–4), not the hardware. The other machine just has a different frame rate, which exposes your missing delta-time multiply. Cap your own frame rate to match and it'll reproduce locally in seconds.

**"The animation is wrong, so the animation system is buggy."** Frequently the animation system is fine and *game state and animation state have desynced* (Rung 3, Rung 8) — the state machine is playing the correct clip for the state it's in, but the state is wrong. Debug the state transition, not the playback.

**"The stutter is a performance problem, so I'll go optimize."** A periodic hitch on a smooth baseline is usually not a throughput problem at all — it's *GC from allocation* or a *streaming/chunk-load spike* (Rungs 5, 9). Optimizing steady-state frame cost won't touch it; the fix is pooling or async loading. Read the histogram *shape* first: steady-slow is a throughput problem, spiky-on-events is a lifecycle problem.

**"The object is in the wrong place, so my position code is wrong."** Often the position is correct in *world* space and the bug is the *camera transform* or a *coordinate-space mixup* (Rungs 1, 5, 7). Print world and screen coordinates separately before touching the movement code — the position math is frequently innocent.

---

## When to stop debugging

Root-causing is a luxury of calm. When a game is broken in front of players — a playtest, a demo, a launch build, a live event — the staff engineer's job flips from *understand it* to *stabilize it*, and knowing when to flip is itself the skill.

**Mitigate-first triggers.** Stop root-causing and stabilize when: the bug blocks a live playtest or demo and every minute of downtime is expensive; the crash or soft-lock corrupts save data or ejects players; or you've spent your triage budget and the bug is intermittent enough that you can't reliably reproduce it under pressure. In all three, the correct next move is to *stop the bleeding*, not to satisfy your curiosity.

**Rollback-first triggers.** If the bug appeared after a specific change and you have version control, the fastest mitigation is almost always to revert to the last known-good build and root-cause the reverted change *offline*, on your own clock. A shipping game with a broken build should roll back before it debugs — a bisect over commits ("when did this start?") is a far cheaper localization than a bisect over code, and it gives you a working build *now*. This is the same instinct as reverting a bad deploy in any production system.

**Cheap mitigations that buy time.** Clamp the physics step count to trade a spiral of death for survivable slow-motion. Cap the frame rate to dodge a high-refresh coupling bug until you can fix the delta-time math. Disable the one particle system or effect that's GC-hitching. Guard the crash path with a bounds check that keeps the game running degraded rather than dead. None of these are *fixes* — they're tourniquets, and applying a tourniquet while you still have a patient is not defeat, it's triage.

**Preserve the evidence while you stabilize.** The failure of mitigation is that it often *destroys the reproduction* — you revert, and now you can't study the bug. So before you stabilize: **capture the input replay** of the failing session (this is exactly why you keep rolling recording on, from tools.md), **screenshot or record the debug-overlay state** at the moment of failure, **save the frame-time graph or profiler capture** if it's performance, and **note the exact build/commit** that exhibited it. Then roll back or mitigate with a clean conscience, because you've preserved everything you need to root-cause it later on your own schedule. The discipline is: stabilize the *game* fast, but never lose the *bug* in the process — a mitigated bug with its evidence saved is a solved-tomorrow bug; a mitigated bug with no evidence is a bug that will return with no leads.

The judgment underneath all of it: your job in the moment is the player's experience, not your understanding. Understanding can wait for a quiet afternoon and a deterministic replay. A broken demo cannot.

## See also
- [Tools](./tools.md) — the instrument panel these moves depend on
- [Concepts ladder](./concepts.md) — the ten rungs whose failure modes this playbook covers
- [Game physics & collision](../game-physics-collision/_index.md) — deeper on tunneling, swept collision, and fixed timesteps
- [Game performance optimization](../game-performance-optimization/_index.md) — CPU-vs-GPU bounding, batching, and GC hitching at scale
- [3D game development](../3d-game-development/_index.md) — where these same instincts extend into a third axis
