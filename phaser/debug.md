# Phaser.js: Debugging at Staff Level

> A browser game fails differently from a web app — it fails sixty times a second, on a GPU you can't see, in a loop that never stops. This is how a staff engineer corners those bugs instead of flailing at them.

Most Phaser bugs are not logic bugs in the ordinary sense. They are *timing* bugs (something checked before the frame that would make it true), *identity* bugs (a body, texture, or scene that isn't the one you think), or *pressure* bugs (fine at ten objects, catastrophic at ten thousand). Knowing which of those three families you're in is most of the fight — each has a different first move, and reaching for the wrong one burns the afternoon.

This playbook assumes the vocabulary of [the concepts ladder](./concepts.md) and the instruments in [tools.md](./tools.md). It is about *sequence and judgment*: what you look at first, why that order, and when you stop looking and stabilize instead.

---

## How this layer fails

Phaser has a characteristic bestiary. Learn to recognize the species on sight, because each points at a different part of the stack.

- **The green box / missing sprite.** An asset didn't load, or loaded under a key you didn't ask for. Almost always a *path* or *key* problem, and disproportionately a deployment-only one (case-sensitive host, changed base URL). Presents identically to a dozen unrelated rendering problems, which is what makes it a time sink.

- **The silent collider.** A collision that simply doesn't happen. The bodies look overlapped, the code reads right, nothing collides. The cause is almost never physics math — it's *registration order* (collider added before the sprites existed), *missing body* (`add.sprite` instead of `physics.add.sprite`, so there's no body at all), or a *stale static body* (scaled or moved without `refreshBody()`, so the engine's cached geometry is the old size).

- **The pass-before-true check.** You read a state that hasn't been computed yet. The signature case is checking `body.blocked.down` in `create()`, or before any collider is registered — it is always false there, because it's only populated *after* the physics world resolves a frame (see [L05](./lessons/L05-arcade-physics-movement-collision.md)). This whole family is "I asked the question one step too early."

- **The multi-fire.** One player action, N responses. Jump re-triggers every frame because you polled `isDown` instead of gating on a just-pressed transition. A coin's collect callback runs twice and the second call gets an already-destroyed object. A HUD scene got `launch`ed twice so every event fires in duplicate. The root is always "an edge treated as a level, or a thing stacked on itself."

- **The GC sawtooth.** Smooth, then a hitch; smooth, then a hitch — on a metronome. You're allocating garbage every frame (new vectors, new arrays, string building in `update`) and the collector periodically stops the world to reclaim it. A *performance* symptom whose *cause* is memory.

- **The draw-call wall.** Frame rate tanks but the CPU profiler looks nearly idle. Too many distinct textures forcing the WebGL renderer to break its batches — a GPU-bound problem that CPU tools are almost blind to. The trap is that it *looks* like your code is fine, so you optimize code that was never the constraint.

- **The scene ghost.** A scene you "closed" keeps running — updating, holding input, firing timers — because you `sleep`ped it instead of `stop`ping it, or because its `shutdown` never tore down the listeners and tweens it created. Spooky action at a distance: the symptom shows up far from the scene that's actually causing it.

- **The audio-that-won't-start.** Sound is silent until the first user gesture and then works, because browsers gate audio behind an interaction unlock. Reads as "audio is broken" when it's actually "audio is waiting," and it reproduces differently depending on whether you clicked before it ran.

---

## The triage sequence — the first fifteen minutes

The order below is not arbitrary. Each step is cheaper than the next and eliminates a whole family of causes, so you never open a heavy tool for a bug a light check would have caught.

**First: reproduce it deliberately, and classify the family.** Before any tool, get the bug to happen on command and decide which bestiary species it is. Is it *visual* (missing/wrong sprite), *physical* (collision/movement), *behavioral* (fires wrong number of times), or *performance* (frame rate)? This single classification chooses everything downstream — a green box and a GC sawtooth share no diagnostic steps. Guessing the family wrong is the most expensive mistake in the whole sequence, so spend the thirty seconds to be sure.

**Second: read the FPS shape.** Even for a non-performance bug, glance at the frame rate first, because it's free and it disambiguates a huge fork: a bug at a steady 60 fps is a *logic* bug (close the profiler, go read state), while the same symptom at 30 or spiking is a *performance* bug (open the profiler). Engineers routinely "optimize" a game pinned at a perfect 60 whose real problem is a physics logic error that merely *feels* like lag. The FPS number kills that mistake before it starts.

**Third: ask the game, don't guess.** With a global handle on the game, inspect the live world at the moment of the bug rather than reasoning about what the code *should* have produced. For a visual bug, list the loaded texture keys — present or not present splits the problem in half. For a physical bug, turn on Arcade `debug` and *watch the bodies*. For a behavioral bug, enumerate the active scenes and their order. The discipline here is: the running game holds the truth, and your mental model is the thing that's wrong — so interrogate the game, not your memory of the code.

The reason for this exact order: classification prevents you from running the wrong playbook entirely; the FPS check is a free fork between logic and performance; and interrogating the live state beats reading code because in a stateful, per-frame system the code is rarely lying about *what it does* — your model of *what state it runs against* is what's wrong.

---

## Localizing the fault — cutting the search space in half

A Phaser game has three axes you can bisect along. Pick the one the symptom lives on.

**Bisect along the frame timeline (for behavioral and timing bugs).** The game is a sequence of frames; the bug happens on *some* of them. Narrow which. Does it happen on the first frame (a `create`-time ordering problem — something checked before it was ready) or only after interaction (a state-transition problem)? A conditional breakpoint that trips only on the exact bad condition freezes the one frame that matters and hands you the entire world state at that instant, instead of a lossy log of the three fields you happened to print. You are cutting a sixty-per-second haystack down to the single frame with the needle.

**Bisect along the scene graph (for "wrong place" and duplicate bugs).** When input goes astray or something happens twice, the question is *which scene*. Disable scenes or check them one at a time: does the bug survive with the HUD overlay removed? With the menu scene not launched? Phaser delivers input top-down through the active-scene stack, so a duplicate or mis-ordered scene is a binary you can flip. Removing half the scene stack and seeing whether the symptom persists halves the search in one move.

**Bisect along object count (for performance bugs).** Cut the number of live objects in half — spawn half the enemies, half the particles — and measure. If frame time roughly halves, you're object-count-bound and the fix is pooling, culling, or fewer objects ([L09](./lessons/L09-matter-physics-and-performance.md)). If frame time barely moves, the cost is fixed per-frame overhead somewhere else and object count is a red herring. This one measurement tells you whether you're fighting scale or fighting a constant, which are opposite fixes.

**Bisect along the render path (for the draw-call wall).** When the CPU is idle but the frame rate is dead, the axis is *textures*. Temporarily render everything from a single texture (or drastically fewer) and watch the frame rate. If it recovers, you were breaking WebGL batches with too many distinct textures, and the fix is atlasing — not code. This isolates GPU-bound from CPU-bound in one experiment, which no amount of CPU profiling would have told you.

---

## The hard bugs

These are the ones that eat days. Each has a shape, and a way to corner it.

### The heisenbug that logging hides

You add a `console.log` to catch an intermittent glitch and it stops happening — or the log floods sixty times a second and drowns the one frame that matters. The cause is usually a two-or-three-frame window where a value is briefly wrong, invisible to both a naked-eye look and a firehose of logs.

**How to corner it:** stop logging and switch to *capture*. Use a conditional breakpoint that trips only on the precise bad state, or record a short profiler window that *contains* the glitch and inspect it after the fact. You want a recording you can scrub, not a live value you can only catch mid-flight. The bug lives in change-over-time, so you need an instrument that preserves time — the profiler timeline — not one that samples an instant.

### The frame-order trap

Something works or fails depending on *when in the frame* it's checked. The archetype: `body.blocked.down` is false in `create()` and true in `update()`, because the physics world only computes it during the frame step. Read the concepts on the `preload`/`create`/`update` lifecycle ([L01](./lessons/L01-boot-the-canvas-game-loop.md)) and internalize that `create` runs once, before any physics has resolved, and `update` runs after each frame's simulation.

**How to corner it:** when a physics or input state is "always false" or "always the initial value," suspect you're reading it in the wrong lifecycle phase before believing the value is genuinely wrong. Move the read into `update` (post-simulation) and see if it comes alive. This bug masquerades as a broken engine; it's nearly always a mis-timed question.

### The leak across scene restarts

The game runs fine, then gets slower every time the player restarts the level, until it's a slideshow. Each scene life leaves behind listeners on global emitters, timers, and tweens that its `shutdown` never removed, so they pile up and keep firing — many copies of the same handler, all live.

**How to corner it:** heap-snapshot before and after several restarts and diff for survivors, filtering for your own entity classes — zero is the only correct count after shutdown. The snapshot's retainer path names the exact reference chain (usually a still-registered event handler) keeping the corpses alive. Then adopt the discipline that every subscription and timer a scene or entity creates is torn down when it dies. This is a design bug you diagnose with the memory profiler and fix with teardown discipline, per [L08](./lessons/L08-asset-loading-and-state-architecture.md).

### The deployment-only green box

Everything renders locally and then a sprite is a green box on the deployed site. The asset 404'd because a path that was case-insensitive on your machine is case-sensitive on the host, or a relative path broke under a different base URL — and the loader failed silently.

**How to corner it:** this bug is *designed away, not debugged*. If you wired a loud load-error handler into your preloader (as [tools.md](./tools.md) insists), the console already names the failing file the instant the preloader runs, and there is no mystery. If you didn't, the fix under fire is to add that handler *first*, redeploy, and let it tell you which key died — because guessing among forty assets by eye is hopeless.

### The GC sawtooth

Metronomic hitching: smooth, hitch, smooth, hitch. The performance profiler shows periodic long frames whose stack is dominated by garbage collection, not your code.

**How to corner it:** treat the GC block in the flame chart as the signature, then hunt per-frame allocation in your `update` paths — new vector objects, new arrays, string concatenation for score text every frame, particles or bullets created and destroyed instead of pooled. The fix is to stop allocating on the hot path: pool and recycle objects, reuse vectors, update text only when it changes ([L09](./lessons/L09-matter-physics-and-performance.md)). The tell that distinguishes this from every other performance bug is the *regularity* — a random drop is something else; a metronome is garbage.

---

## False trails

These symptoms reliably send people at the wrong cause. Recognizing the trap saves the detour.

- **"The physics engine is broken" → it's your reading time.** A physics state stuck at its initial value almost never means the engine is wrong; it means you asked before the frame that would set it. Check the lifecycle phase before you distrust the engine.

- **"It's lag" → it's a logic bug at a perfect 60.** A game that *feels* sluggish is not necessarily dropping frames. Check the FPS shape first; if it's a steady 60, close the profiler — your bug is in the logic, and every minute in the profiler is wasted.

- **"The collider math is off" → the collider was never registered, or there's no body.** Missed collisions are overwhelmingly registration and identity problems, not geometry. Confirm both objects have bodies and the collider call actually ran *after* they existed, before you touch sizes and offsets.

- **"The CPU is the bottleneck" → the GPU is, and the CPU looks idle.** When frame rate is dead but the flame chart is calm, you are draw-call bound, and optimizing your JavaScript will do nothing. Test by collapsing textures, not by profiling code.

- **"The asset is corrupt / the code is wrong" → it's the audio unlock gesture.** Silent audio that starts working after the first click is not broken audio; it's the browser's autoplay gate. Don't go rewriting the sound manager — check whether a user interaction has happened yet ([L07](./lessons/L07-tilemaps-cameras-audio.md)).

- **"The wrong sprite is drawing on top" → it's depth, not position.** Z-ordering problems look like layout problems. If something's behind when it should be in front, it's the display-list depth, not the coordinates — inspect `setDepth`, not `x`/`y` ([L02](./lessons/L02-first-sprite-display-list.md)).

---

## When to stop debugging

Root-causing is not always the job. Sometimes the job is to make the game playable again *now* and understand it later. Staff-level judgment is knowing when you've crossed that line — and preserving the evidence as you stabilize so the later investigation is still possible.

**Stop and mitigate when the bug is in production and the cause is unclear.** If players are hitting a crash, a leak that degrades a long session, or a broken level, and you're more than a few minutes from a confident diagnosis, ship the safe move — roll back to the last good build, disable the offending feature behind a flag, or cap the thing that's exploding (fewer particles, disabled Matter mini-level) — and *then* investigate against a copy. A game that's playable-but-degraded beats a perfect diagnosis nobody's around to enjoy.

**Stop when you're guessing instead of measuring.** The moment you catch yourself changing values hoping one sticks, you've left debugging and entered superstition. Step back to the triage sequence: re-classify the family, re-check the FPS shape, re-interrogate the live state. If the tools genuinely can't see the bug, that's a signal to *add* instrumentation (a load-error handler, a state ring buffer, a debug toggle) rather than to keep poking — the fix is more visibility, not more guesses.

**Preserve evidence while you stabilize.** Rolling back is not the same as forgetting. Before you revert, capture what the failing build showed you — a saved profiler recording of the janky window, a heap snapshot of the leaked build, the exact reproduction steps, the console output with the failing asset key. The stabilized game will no longer show the bug, so the recordings you took while it was broken are the only evidence you'll have. The staff move is to stabilize *and* walk away holding the proof, so the root-cause pass later has something to work from instead of a bug that "went away."

The judgment underneath all of this: root cause is a means, not the goal. The goal is a game people can play. Chase the cause hard while the chase is cheap and the stakes are low; stabilize decisively when the stakes rise and the cause stays hidden — and never throw away the evidence on your way out.

---

## See also

- [Tools](./tools.md) — the instrument panel this playbook drives.
- [Concepts ladder](./concepts.md) — the loop, bodies, scenes, and lifecycle every bug here lives inside.
- [Game performance optimization](../game-performance-optimization/_index.md) — deeper on the GC sawtooth, draw-call wall, and pooling.
- [Game physics and collision](../game-physics-collision/_index.md) — why AABB bodies and the frame-order trap behave as they do.
- [Debugging](../debugging/_index.md) — the general discipline that this specializes for games.
