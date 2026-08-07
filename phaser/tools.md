# Phaser.js: Tools

> The staff engineer's instrument panel for a browser game — what you reach for when the sprite won't move, the frame rate craters, or the collider silently does nothing.

A Phaser game is not a normal web app. It runs a loop sixty times a second, mutates hundreds of objects per frame, and leans on a GPU you can't easily see into. The tools below are the ones that turn "it feels wrong" into "here is the exact body, frame, or allocation that is wrong." Most of them are already sitting inside your browser — the staff move is knowing which panel answers which question, and wiring the game so those panels have something honest to show.

Everything here assumes the mental model from [the concepts ladder](./concepts.md): the game loop, the display list, physics bodies, scenes, and the registry. If a term is unfamiliar, [the dictionary](./dictionary.md) has it.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| Arcade Physics `debug: true` | "Where is the physics body, and is it the size I think?" | Any collision that fires wrong, feels fat, or doesn't fire at all |
| Browser DevTools — Console + live `game` object | "What is the actual state of this scene / object / registry right now?" | The moment behavior diverges from what the code says should happen |
| DevTools Performance profiler (flame chart) | "Which function is eating my frame budget?" | Frame rate drops, stutter, or a hitch on a specific action |
| DevTools Memory profiler (heap + allocation timeline) | "What am I allocating every frame, and what never gets freed?" | Slow degradation over minutes; GC pauses; a leak across scene restarts |
| The game loop's FPS reading | "Am I actually at 60, and is the drop steady or spiky?" | First number you check before profiling anything |
| Scene Manager introspection | "Which scenes are running, sleeping, or stacked, and in what order?" | Input goes to the wrong scene; a scene won't stop; duplicate updates |
| Texture Manager introspection | "Did this asset load, under this key, with these frames?" | Green boxes, missing sprites, `undefined frame` errors |
| Loader events (`progress` / `complete` / `fileprogress`) + load-error handling | "Did every asset arrive, and if not, which one 404'd?" | Anything that works locally but breaks on the deployed build |

---

## Core tools, deeply

### Arcade Physics `debug: true`

**What it is.** A single flag in your physics config (`physics.arcade.debug`) that draws a colored outline around every physics body and a line for each body's velocity, rendered on top of your actual sprites. It is the difference between debugging what the engine *sees* and guessing from what the *artwork* looks like.

**How a staff engineer actually uses it.** Not as a last resort — as the default state of a physics scene under development. The naïve usage is "turn it on when collision breaks." The real usage is: you keep it on the entire time you are tuning feel, because the single most common source of "the platformer feels off" is a physics body that doesn't match the visible sprite. A character with transparent padding gets a body wider than its art, so it catches on ledges and sticks to walls (see [L05's pitfalls](./lessons/L05-arcade-physics-movement-collision.md)). You cannot see that from the sprite. You can see it instantly from the debug rectangle. You watch the outline move, you call `body.setSize()` and `body.setOffset()` until the box hugs the visible character, and only then do you tune gravity and jump velocity.

**One power move.** When a collider "isn't working," turn on debug and *watch whether the two bodies' outlines actually touch at the moment of the missed collision*. Nine times out of ten they don't — the ground sprite's center is placed where you thought its top edge was, or a static body was scaled without `refreshBody()` so the outline is the old size. The outline tells you which of those it is in one glance, where reading the code could cost you an hour.

**Its blind spot.** Debug rendering shows you *geometry*, never *registration*. If you forgot to add the collider entirely, or added it before the sprites existed, the bodies will sit there looking perfectly overlapped and still pass through each other — the debug view has no way to show you "these two bodies have no relationship declared between them." For that you go to the console and check that your `collider` call actually ran.

### Browser DevTools — Console + the live `game` object

**What it is.** Your Phaser game is a plain JavaScript object graph. If you assign the game to a global (`window.game = new Phaser.Game(config)`), the entire live tree — every scene, every game object, the registry, the loop — is inspectable and *mutable* from the console while the game runs.

**How a staff engineer actually uses it.** The tutorial habit is `console.log` scattered through `update()`, which floods the console sixty times a second and tells you almost nothing. The staff habit is to treat the console as a live REPL against a running game. You pause on a breakpoint or just type against the global: read `game.scene.getScenes(true)` to see what's active, reach into a specific scene and read `scene.registry` to see shared state, poke `player.body.velocity` at the exact instant behavior goes wrong. You change a value live — bump gravity, reposition a sprite, re-run a method — and watch the effect without a rebuild. This collapses the edit-reload-reproduce loop from thirty seconds to zero.

**One power move.** For a bug that only happens on a specific frame or event, don't log — set a conditional breakpoint inside the handler (`velocity.y > 0 && blocked.down`), then when it trips, walk the live scene tree in the Scope pane. You get the entire world state frozen at the exact moment of the bug, not a lossy text snapshot of the three fields you thought to log.

**Its blind spot.** The console shows you a single instant beautifully and tells you nothing about *motion over time*. A value that is briefly wrong for two frames out of a hundred — the classic source of input and animation glitches — will almost never be the value sitting there when you happen to look. For anything that is about change-across-frames rather than state-at-an-instant, the console is the wrong instrument; the profiler timeline or a deliberately recorded ring buffer is right.

### DevTools Performance profiler (the flame chart)

**What it is.** A recording of exactly where CPU time went, frame by frame, rendered as a flame chart with a per-frame timeline above it. For a game, the frame timeline is the important half: it shows you which frames blew past the ~16.7 ms budget and, when you click one, the call tree that made it slow.

**How a staff engineer actually uses it.** You record a short window that *includes the stutter* — start recording, trigger the janky action (spawn the wave of enemies, fire the particle burst), stop. Then you find the tall frames in the timeline, not the tall bars in the aggregate flame chart. Aggregate view lies to you about games: a function that is cheap on average but catastrophic on one frame is exactly what causes a visible hitch, and the average hides it. You click the offending frame and read down: is the time in *your* `update`, in physics stepping, in the renderer's draw calls, or — the telltale one — in a garbage-collection block that isn't your code at all?

**One power move.** Look for the sawtooth. If the frame timeline shows a repeating pattern of many good frames punctuated by a periodic long one, and the long frame's stack is dominated by GC, you are allocating garbage every frame and the collector is periodically stopping the world to reclaim it. That single visual pattern points you straight at per-frame allocation (new vectors, new arrays, string concatenation in `update`) — the number-one cause of "smooth then hitch, smooth then hitch" in Phaser games, and the thing [L09](./lessons/L09-matter-physics-and-performance.md) teaches you to pool away.

**Its blind spot.** The profiler measures CPU work on the main thread. It is nearly silent about GPU-bound problems. If your bottleneck is too many draw calls or overdraw — hundreds of separate textures forcing the WebGL renderer to break its batches — the CPU flame chart can look almost idle while the frame rate still tanks. For that class of problem the profiler will mislead you into optimizing code that isn't the constraint; you need draw-call reasoning (fewer texture swaps, atlas your sprites) instead.

### DevTools Memory profiler (heap snapshots + allocation timeline)

**What it is.** Two related tools: a heap snapshot (everything alive right now, grouped by type) and an allocation timeline (what got allocated over a window and whether it survived). Together they answer "what am I leaking" and "what am I churning."

**How a staff engineer actually uses it.** For leaks — the classic being a game that gets slower every time you restart the level — you take a snapshot, restart the scene several times, take another snapshot, and compare. If sprites, textures, or event listeners from destroyed scenes are still alive in the second snapshot, you have retained references: a listener you added to a global emitter and never removed, a timer still firing, an object the registry still points at. For churn, you use the allocation timeline during steady gameplay and look for a constant drizzle of short-lived allocations, which is the memory-side signature of the same per-frame-garbage problem the performance profiler shows as GC sawtooth.

**One power move.** After a scene shutdown, snapshot and filter the heap for your own entity classes (the player/enemy classes from [L08](./lessons/L08-asset-loading-and-state-architecture.md)). Zero is the only correct count. Any survivors are the leak, and the snapshot's retainer path shows you the exact chain of references — usually a still-registered event handler — keeping them alive. This turns "the game leaks somewhere" into "this specific listener on this specific emitter."

**Its blind spot.** GPU memory — the textures actually resident in video memory — is largely invisible to the JS heap tools. You can have your JavaScript heap look pristine while you have loaded far too many large, un-atlased textures and are pressuring VRAM. The heap profiler will not warn you; you find that by auditing what you load in the [preloader](./lessons/L08-asset-loading-and-state-architecture.md), not by snapshotting the heap.

### The game loop's FPS reading

**What it is.** Phaser's loop tracks the actual measured frame rate it is achieving. Reading it (or dropping a small always-on text object that displays it during development) gives you the single most important number before you touch any deeper tool.

**How a staff engineer actually uses it.** As triage, not diagnosis. The FPS number does not tell you *why* — it tells you *whether*, and *what shape*. Is the game holding a steady 60 and only the physics feels wrong (a logic bug, not a performance bug — stop, close the profiler, go read the code)? Is it sitting at a flat 30 (you may be genuinely CPU- or GPU-bound and it's time to profile)? Or is it spiking — 60 mostly, dropping to 40 on specific actions (a per-action cost or an allocation spike — record the profiler *around that action*)? The shape of the number chooses your next tool.

**One power move.** Before optimizing anything, confirm the problem is even a frame-rate problem. Engineers routinely burn hours "optimizing" a game that is pinned at a perfect 60 and whose actual bug is a physics or input logic error that *feels* like lag. The FPS readout is the cheap check that saves that afternoon.

**Its blind spot.** A single averaged FPS number smooths over exactly the brief hitches that players notice most. A game can read "58 fps" and still have a visible quarter-second stutter every few seconds, because the average absorbs it. When the number looks fine but it *feels* janky, believe your eyes and go to the profiler's per-frame timeline, which does not average.

### Scene Manager introspection

**What it is.** The ability to ask the running game which scenes exist and what state each is in — active, sleeping, paused, stopped — and in what order they sit in the update and render pipeline.

**How a staff engineer actually uses it.** Scene bugs are among the most disorienting in Phaser because the code looks right and the symptom is spooky-action-at-a-distance: input goes to the wrong place, or something updates twice, or a "closed" scene keeps running. The move is to stop reasoning and *ask the game*. Enumerate the active scenes. Almost always the surprise is right there — a scene you thought you `stop`ped is merely `sleep`ing and still receiving input, or you `launch`ed a HUD overlay twice so it is stacked on itself and every event fires in duplicate (the parallel-scene pattern from [L06](./lessons/L06-scenes-and-cross-scene-state.md)). Seeing the actual live list of scenes and their order collapses a baffling bug into an obvious one.

**One power move.** When input or events feel doubled, check the active-scene list for duplicates *and* check the order. Phaser delivers input top-down through the scene stack; a scene sitting above where you expect will swallow pointer events before your gameplay scene ever sees them. The list plus the order together explain nearly every "my clicks stopped working after I added a menu" report.

**Its blind spot.** The manager tells you a scene's lifecycle *state*, not whether its internal `shutdown` actually cleaned up. A scene can be correctly stopped while the listeners, timers, and tweens it created during its life are still alive and firing, because `shutdown` didn't tear them down. That's a leak the scene list cannot show you — you catch it with the memory profiler, not here.

### Texture Manager introspection

**What it is.** The registry of every loaded texture and its frames, keyed by the string you loaded it under. It answers, definitively, whether an asset arrived and under what name.

**How a staff engineer actually uses it.** The green-box-instead-of-sprite symptom has exactly two families of cause: the texture didn't load, or you asked for it under the wrong key/frame. The tutorial reflex is to re-check the file path. The faster move is to ask the texture manager what keys it actually holds. If your key isn't in the list, it's a load failure (wrong path, 404, wrong loader method) — go to the loader. If your key *is* there but you still get a green box or an `undefined frame` error, it's a naming or frame-index mismatch — you loaded a spritesheet with the wrong `frameWidth`, or you're calling a frame that doesn't exist. Listing the keys tells you which of those two worlds you're in, which are debugged completely differently.

**One power move.** When a spritesheet animation shows garbled or half-frames, inspect the loaded frame count for that texture against what you expect from the sheet dimensions. A frame count that's off means your `frameWidth`/`frameHeight` don't evenly divide the image — the single most common spritesheet bug from [L04](./lessons/L04-spritesheets-and-animation.md), and one that produces confusing visual smearing rather than a clean error.

**Its blind spot.** The texture manager confirms a texture is *present and correctly framed*; it says nothing about whether it looks right on screen. Depth ordering, tint, alpha, origin, and scale are display-list concerns, not texture concerns. A perfectly loaded texture can be invisible because another object is drawn on top of it or its alpha is zero — for those you're back to inspecting the game object in the console, not the texture registry.

### Loader events and load-error handling

**What it is.** The loader emits progress and completion events (`progress`, `complete`, `fileprogress`) and, critically, signals when an individual file fails to load. Handling the failure signal is the difference between a game that tells you what broke and one that silently renders green boxes.

**How a staff engineer actually uses it.** The `progress` and `complete` events are what you wire a real loading bar to, as in [L08](./lessons/L08-asset-loading-and-state-architecture.md) — that's the visible half. The invisible, more important half is subscribing to the load-error signal and logging *which key and URL failed*. Most Phaser asset bugs are deployment bugs: everything resolves against your dev server and then a path that was case-insensitive locally 404s on a case-sensitive host, or a relative path breaks under a different base URL. Without an error handler the loader fails quietly and you're left staring at green boxes with no clue which of forty assets died. With one, the console names the exact file the instant the preloader runs.

**One power move.** Make asset failure *loud* in development — when a file fails to load, log it prominently, because a silently missing asset is the single most time-wasting bug in the pipeline: it presents identically to a dozen unrelated rendering problems, and it is invisible until you go looking. The incident is not the time to add that handler.

**Its blind spot.** Load events tell you a file *arrived*; they cannot tell you it was the *right* file or the right *format*. A truncated image, a texture atlas whose companion JSON is stale, or audio in a codec the browser silently refuses will all "complete" successfully and then fail at use. When the loader swears everything loaded but something's still wrong at render or playback time, the problem is content integrity, and you verify that by inspecting the loaded texture/audio itself, not the load events.

---

## Choosing under pressure

The domain has a handful of recurring "something is wrong" situations. Reaching for the right instrument first is most of the speed.

- **A sprite isn't there / is a green box.** Texture Manager first — is the key even loaded? If no, the loader (and its error handler) is your tool. If yes, it's a display-list or naming problem, and you go to the console to inspect the game object's depth, alpha, origin, and frame. Do *not* start with the profiler; this is never a performance problem.

- **Collision fires wrong, feels fat, or doesn't fire.** Arcade `debug: true` first, always. Watch whether the bodies' outlines actually meet. If the geometry is right and it still doesn't collide, *then* go to the console and verify the collider/overlap was actually registered, after both objects existed. Reading code is the last resort here, not the first.

- **The game stutters or the frame rate drops.** FPS reading first, to learn the *shape* — steady low, or spiky. Steady low points you at draw calls and object counts; spiky-on-action points you at the Performance profiler recorded *around the action*; spiky-periodic-with-GC points you at per-frame allocation and the Memory profiler. Let the shape route you; don't open the profiler blind.

- **Input, events, or updates happen twice / go to the wrong place.** Scene Manager introspection first. Enumerate the active scenes and their order before you suspect your own event code. The duplicate scene or the wrong stack order is almost always sitting right there in the list, and it explains the symptom faster than any breakpoint.

---

## Setup that pays rent

The staff move is that none of the above is added *during* the emergency. You instrument before you need it, so that when something breaks the instruments already have something honest to show.

- **Keep a global handle on the game.** Assigning the game instance to a global in development turns the entire live world into a console REPL. It costs one line and buys you live inspection of every scene, body, and registry value at any instant. Never ship it, but never develop without it.

- **Wire a load-error handler into your preloader from the very first asset.** The moment you have a preload step, subscribe to load failures and log the failing key and URL loudly. Asset 404s are the most common deployment-only bug and the most disguised; the handler you didn't write is the afternoon you'll lose. This is the purest example of "the incident is not the time to add logging."

- **Build a debug toggle, not a debug edit.** Drive Arcade Physics `debug` (and, for a Matter scene, its debug rendering) from a single config value or a key you can press, so you can flip body outlines on and off without a rebuild. You will want them off to judge how the game feels and on the instant collision misbehaves, dozens of times an hour. Make that a keypress, not a code change.

- **Keep an always-available FPS and object-count readout in dev.** A small text object showing measured FPS, and — cheaply — the count of active bodies or children in the scene, gives you a continuous baseline. Performance regressions are far easier to catch as "the number that was 60 is now 45 since I added the particle system" than to hunt for cold after the game already feels bad.

- **Decide your entity teardown discipline before the game grows.** The leak-across-restarts bug is designed in, not stumbled into: it comes from listeners, timers, and tweens created during a scene's life that its `shutdown` never removes. Establish, while the game is small, that every subscription and timer an entity or scene creates is torn down when it dies. Retrofitting that discipline into a large game under a leak deadline is miserable; baking it in early is free.

---

## See also

- [Debugging at staff level](./debug.md) — the playbook that puts these instruments to work under fire.
- [The concepts ladder](./concepts.md) — the game loop, display list, bodies, scenes, and registry these tools inspect.
- [Game performance optimization](../game-performance-optimization/_index.md) — the deeper theory behind the profiler and memory work.
- [Game physics and collision](../game-physics-collision/_index.md) — why AABB bodies behave the way the debug view shows.
- [Debugging](../debugging/_index.md) — the general discipline, of which this is the Phaser-specific application.
