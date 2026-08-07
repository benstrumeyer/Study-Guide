# Game Development Fundamentals — The Loop, Input, and First Playable

This is a standalone mini-course on the single idea that every video game is built on: the game loop. It starts from "what even is a game, mechanically" and climbs ten levels to "diagnose a jitter bug and know when to break your own architecture rules." By the end you will be able to: explain why games are fundamentally different from ordinary programs; write a real game loop with correct input/update/render ordering; place objects correctly in screen space; read player input without the classic "flies instead of jumps" bug; make movement frame-rate independent with delta time; decouple simulation from rendering with a fixed timestep and interpolation; understand what a renderer actually consumes (sprites, meshes, textures, draw calls); make an informed engine-vs-from-scratch decision; ship a genuine "first playable"; and reason about the frame as a finite time budget the way a staff engineer does.

The ten levels build strictly on each other — each rung assumes you've internalized the one before. Concepts are not repeated wholesale; later levels reference earlier ones by name.

## How to use this lesson

Read it top to bottom once, out loud if you're using voice mode. At the end of each level, try explaining the "Prove it" line back in your own words before moving on — that's the real comprehension check, not just recognizing the words. Ask questions anytime; the glossary at the end is there for quick lookups mid-conversation.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Explain why a game is a loop (flipbook analogy) and name the three jobs of every frame |
| 2 | Beginner | Write a minimal loop in pseudocode; explain why input→update→render order matters |
| 3 | Novice | Compute where a sprite lands given a coordinate convention; explain why you clear the screen |
| 4 | Novice | Distinguish "held" from "just pressed"; make an action fire once per press, not once per frame |
| 5 | Intermediate | Convert "pixels per frame" to "pixels per second" using delta time |
| 6 | Intermediate | Write a fixed-timestep accumulator loop with render interpolation |
| 7 | Advanced | Explain sprite sheets/atlases and the difference between a 2D sprite and a 3D mesh+texture |
| 8 | Advanced | Map five engine subsystems to hand-built equivalents; argue honestly for rolling your own |
| 9 | Expert | Define a complete start→play→lose→restart loop as a state machine; cut features to ship |
| 10 | Master | Diagnose a jitter bug to its timing root cause; justify sim/presentation separation; know when to break it |

---

## Level 1 — A Game Is a Loop

**Capability:** Explain, using a flipbook analogy, why a game is fundamentally a loop that redraws the screen many times per second, and name the three jobs every frame performs.

**Concepts in this level:** frame, frames per second (FPS), the main loop, real-time vs turn-based, persistence of vision / illusion of motion, game vs static program, world state.

**Teaching**

Picture a flipbook: thirty index cards, each with a stick figure a little further along in a stride. Flip them fast and your brain fuses the still images into a walking figure. That fusion is real physiology — **persistence of vision** (loosely: your retina and visual cortex smear rapidly-changing still images into perceived continuous motion) — and it is exactly the trick every video game runs. A game does not "show motion"; it draws still image after still image, fast enough that you perceive motion.

The screen itself has no memory. Once a frame is displayed, the monitor does not remember what was there a moment ago — if you want an object to appear to have moved, you must redraw it, at its new position, every single frame. This is the core reason a game must be a **loop**: unlike a word processor or web server that sits idle until an event arrives (**event-driven architecture**), a game's world has to keep advancing — rain falls, enemies patrol, timers tick — whether or not the player does anything. That's what makes a game **real-time**: it advances continuously with the passage of clock time.

**Turn-based** games (chess, many RPGs) look like an exception but aren't really. The *simulation rules* only advance on a player or AI action, but the *render loop* still runs constantly — the board must still be drawn every frame, a piece-slide animation still runs in real time, hover highlights still respond instantly. The distinction is between **simulation tick rate** (how often rules advance) and **render rate** (how often the screen redraws); turn-based games gate the former, not the latter. You'll formalize this simulation/render split fully at Level 6 and again at the master level.

Every single frame — in any game, real-time or turn-based — carries out exactly three jobs, always in this order:

1. **Input** — read what the player is doing (and how much time has passed) right now.
2. **Update** — advance the **world state**: every number describing the game at this instant (positions, health, score, timers, AI decisions).
3. **Render** — draw the current world state to the screen.

Then it does it again. And again — 30, 60, or 144 times a second depending on hardware and target. **FPS** (frames per second) measures this rate; 60 FPS is the common bar for "smooth," 30 FPS for "acceptable" in slower-paced genres, and 120+ matters for competitive feel more than for visible smoothness. If a frame takes too long, FPS drops and the loop falls behind real time — a problem you'll spend the rest of this course learning to manage.

The Update/Render separation is not cosmetic. It means logic can change without touching visuals and vice versa, and it's the seed of the deepest architectural idea in the whole guide (decoupling simulation from presentation), which you'll meet properly in Levels 6 and 10.

**Prove it:** Explain, using the flipbook analogy, why a game is fundamentally a loop that redraws the screen many times per second, and name the three jobs every frame performs.

---

## Level 2 — Your First Loop

**Capability:** Write pseudocode for a minimal game loop that reads input, updates a moving object's position, then draws it once per frame, and explain why the order matters.

**Concepts in this level:** main loop structure (`while running`), the three phases in order, process-input / update / render separation, exiting the loop, blocking vs non-blocking input, order of operations within a frame, pseudocode.

**Teaching**

The loop from Level 1, made concrete:

```
running = true
while running:
    input = read_input()          // non-blocking — returns immediately
    if input.quit:
        running = false
    player.x += input.right * 5   // move 5 pixels per frame (naive, on purpose)
    clear_screen()
    draw(player)
```

The order — **process input → update → render** — is not a style choice; it's the only order that produces correct behavior. Update needs *this* frame's input, so input must come first. Render needs to draw the *current* state, so it must come after update — otherwise every object on screen is one frame stale. Try any other ordering (render-then-update, update-then-input) and you get a game that visibly lags or reacts to ghost input.

**Blocking vs non-blocking input** is the other load-bearing idea here. Blocking input (like Python's `input()`) halts the entire program until the player types something — fine for a form, catastrophic for a real-time loop, because nothing else (rendering, audio, physics) can run while it waits. Every real game framework's input API is **non-blocking**: you ask "what's happened since I last checked?" and get an immediate answer, empty or not, and the loop keeps spinning.

Practically, `process_input()` drains an OS **event queue** once per frame — never zero times (you'd double up on lag next frame) and never twice (you'd steal events meant for the next frame). It translates raw events into a stored `input_state` your update phase reads; it does not move anything itself. `render()` is the mirror image: strictly read-only against world state — clear the screen, draw everything at its current position, then call `present()`/`flip()` to swap the drawn buffer onto the display (most frameworks use **double buffering**: you draw into an invisible back buffer while the front buffer is shown, then swap, so the player never sees a half-drawn frame).

The naive `player.x += 5` line is a deliberately planted bug: it moves the player five pixels *per frame*, not per second, so the same code runs at wildly different real-world speeds on different hardware. You will fix this properly with delta time in Level 5 — for now, just notice that the loop doesn't know or care how long a frame took.

Exiting the loop cleanly means flipping the `running` flag to false from wherever the quit condition is detected (an Escape keypress, a window-close event) and letting the current iteration finish naturally, rather than force-killing the process mid-frame and leaving resources (files, audio streams) dirty.

**Prove it:** Write pseudocode for a minimal game loop that reads input, updates a moving object's position, then draws it once per frame, and explain why the order matters.

---

## Level 3 — Where Things Live

**Capability:** Given an origin and axis convention, compute where a sprite at (x, y) lands on screen, and explain why you clear the screen at the start of every frame before drawing.

**Concepts in this level:** coordinate system, origin, x/y axes, screen/window space, y-down vs y-up convention, pixels, position as numbers, drawing primitives (rect/sprite at x,y), framebuffer/canvas, clearing the screen each frame.

**Teaching**

Every object in your game lives at a **coordinate** — a pair of numbers, (x, y), measured from a reference point called the **origin**. In most 2D frameworks (HTML Canvas, Pygame, SDL, most 2D engines), the origin sits at the **top-left corner** of the window, x increases rightward, and — critically — y increases **downward**. This is the **y-down convention**, inherited from how raster displays scan pixels top-to-bottom, and it is the opposite of math-class **y-up** convention where y increases upward. 3D engines are mixed (Unity 3D and Unreal are y-up; Godot 2D is y-down, Godot 3D is y-up) — always verify your specific engine before assuming, because getting this backward flips your motion vertically.

A **pixel** is the smallest addressable unit of the display — a color value in a grid. The **framebuffer** (or **canvas** in web contexts) is the block of memory holding those color values for the whole window; drawing calls write into it, and "presenting" the frame sends it to the display. Positions are just numbers your update step writes and your render step reads — they can be fractional (accumulate physics in floats, round only at draw time) and can fall outside the window entirely (the renderer **clips** anything off-screen, which is exactly how scrolling and off-screen spawning work).

**Why clear the screen every frame:** the framebuffer is not automatically wiped between frames — whatever you drew last frame is still sitting there. If you draw a moving sprite at its new position without first clearing, both the old and new pixels remain visible: a smear or "ghost trail" across the whole path the object traveled. The fix is universal: at the very start of the render phase, fill the entire framebuffer with a background color (`screen.fill(BLACK)`), *then* draw everything fresh for this frame. This is fast (filling a screen-sized buffer costs a fraction of a millisecond on modern hardware) and it's what makes later techniques — scrolling cameras, post-processing — behave sanely, because every frame starts from a known-clean state.

Drawing itself uses **primitives** — rectangle, circle, line, point, or a full sprite/image — each specified by a position (typically its top-left corner, called the **anchor**, though some engines let you anchor to center) plus size. To center a 48×48 sprite on a 640×480 window: screen center is (320, 240); shift the sprite's top-left by half its size in each dimension, landing at (296, 216). Draw order matters too: objects are layered **back-to-front** (the **painter's algorithm** — background, then midground, then player, then UI last) so nearer things correctly occlude farther things.

One more seed for later: **screen space** (pixels, tied to the window) and **world space** (the game's own coordinate system, possibly much larger than the visible window) are identical right now because nothing scrolls yet. Once a camera exists, world space gets mapped into screen space through a viewport — file that away.

**Prove it:** Given an origin and axis convention, compute where a sprite at (x, y) lands on screen, and explain why you clear the screen at the start of every frame before drawing.

---

## Level 4 — Reading the Player

**Capability:** Distinguish "key is held down" from "key was just pressed this frame," and show, in pseudocode, how to make a character jump only on the press — not on every frame the key is held.

**Concepts in this level:** input devices, polling vs event-driven input, key states (just-pressed / held / just-released), edge vs level triggering, mapping keys to actions, reading input state during update, basic input buffering.

**Teaching**

A key, at the hardware level, behaves like a light switch, not a doorbell: it is either physically down or not, sampled repeatedly by the OS and your engine. This is **level-triggered** signaling. But most gameplay actions — jump, fire — need **edge-triggered** behavior: fire exactly once at the *moment* the key transitions from up to down, not continuously while it's held. If you jump on "key is held," the player launches upward every single frame the spacebar is down — sixty jump impulses a second, which reads as flying, not jumping.

The fix is to track two consecutive frames of raw state and derive the edge yourself:

```
just_pressed[key]  = (not was_down_last_frame) and is_down_now
held[key]          = is_down_now
just_released[key] = was_down_last_frame and (not is_down_now)
```

**Held** (true every frame the key is physically down) drives continuous actions — walking, aiming, holding a charge. **Just-pressed**/**just-released** (true for exactly one frame, the transition) drive discrete, one-shot actions — jump, fire a single shot, open a menu. A correct jump check reads `if just_pressed["space"]: character.jump()` — this fires exactly once no matter how long the key stays down, because `just_pressed` immediately reverts to false on the second frame of the hold (last-frame state is now also `true`, so `not was_down_last_frame` is `false`).

**Polling** (actively asking "is this key down right now?" every frame) and **event-driven input** (the OS pushes discrete key-down/key-up notifications you react to) are the two API styles. Modern engines blend them: OS events update an internal polled state table once per frame, and your game code queries derived state (`held`, `just_pressed`) from that table — convenient for continuous checks, without missing anything the OS delivered. Use event-driven callbacks specifically for text input, where every keystroke in order matters.

Never hardcode physical keys throughout your logic. Build an **action map** — a table binding physical inputs to named actions (`"jump": [KEY_SPACE, GAMEPAD_A]`) — so remapping or adding a second device is a one-line table edit, not a hunt through scattered `if key == SPACE` checks.

**Input buffering** is worth planting now even though you won't fully implement it yet: a player who presses jump a fraction of a second *before* landing gets no response if you check `just_pressed` only on the exact landing frame — the press event is already gone. The fix is to remember the press for a short window (100–200ms) and fire the action the instant it becomes valid (e.g., the moment the character touches ground). Correct edge detection is necessary but not sufficient for controls that feel crisp; buffering is the next layer.

**Prove it:** Distinguish "key is held down" from "key was just pressed this frame" and show, in pseudocode, how to make a character jump only on the press — not on every frame the key is held.

---

## Level 5 — Delta Time

**Capability:** Take a "move 5 pixels per frame" object and rewrite it to use delta time so it travels at the same real-world speed at 30 FPS and at 144 FPS.

**Concepts in this level:** delta time (dt), frame-rate independence, units (pixels per second vs pixels per frame), scaling movement by dt, variable timestep, measuring elapsed time between frames, large-dt spikes, why hardcoded per-frame speeds break.

**Teaching**

Recall the planted bug from Level 2: `player.x += 5` moves the player 5 pixels **per frame**. At 30 FPS that's 150 px/s; at 144 FPS it's 720 px/s — nearly five times faster on the same code, because "frame" is not a fixed duration. It depends on hardware, OS scheduling, and whatever else the machine is doing.

**Delta time** (**dt**) is the fix: the number of real, wall-clock seconds the previous frame took, measured with a monotonic high-resolution timer (never a clock that can jump backward — NTP syncs and daylight-saving adjustments make ordinary system clocks unsafe for this).

```
dt = time_since_last_frame()   // e.g., 0.0167 s at 60 FPS
player.x += 300 * dt           // 300 px/s * seconds = pixels this frame
```

The unit shift is the whole idea: stop thinking in **pixels per frame** (broken — depends on hardware) and start thinking in **pixels per second** (fixed — a second is always a second). Verify the arithmetic: at 30 FPS, dt ≈ 0.0333s, so `150 * 0.0333 ≈ 5.0 px` that frame; at 144 FPS, dt ≈ 0.00694s, so `150 * 0.00694 ≈ 1.04 px` that frame. Different per-frame displacement, identical per-second speed (150 px/s either way). This is called a **variable timestep** approach — the step size varies with however long the frame actually took — and it's the right default for most 2D games.

The failure mode to know: if a frame takes an unusually long time (the game loses focus, a GC pause hits, a shader compiles), dt spikes — maybe to several seconds if the player alt-tabbed away. Multiplying speed by a huge dt teleports objects through walls in a single step. The standard fix is **capping delta time**: `dt = min(raw_dt, MAX_DT)`, with 100ms a common default. This means the game "slows down" visibly during a hitch rather than skipping — a small honest tradeoff instead of a broken one. Clamp too aggressively (e.g., at exactly one 60fps frame) and machines slower than 60fps get artificially slowed further, so the cap should cover realistic worst-case hiccups, not double as a minimum-framerate guarantee.

Delta time must be applied to *every* time-varying quantity, not just position — cooldowns, animation counters, timers all need `* dt` too, or they silently stay frame-rate dependent while movement looks fixed. Multiplying dt in twice (once into a `velocity` variable, again when applying displacement) is a common bug that makes objects nearly motionless. Keep dt in seconds throughout, keep positions as floats (truncating to int mid-physics loses fractional movement that should accumulate), and never pass dt into `render()` — it's an input to simulation, not to drawing.

Variable timestep is not the end of the story: because dt differs every frame, physics simulation and floating-point arithmetic can behave slightly differently step to step, undermining determinism and stability. That tension is exactly what motivates the **fixed timestep** in Level 6.

**Prove it:** Take a "move 5 pixels per frame" object and rewrite it to use delta time so it travels at the same real-world speed at 30 FPS and at 144 FPS.

---

## Level 6 — Fix Your Timestep

**Capability:** Write pseudocode for a fixed-timestep loop with an accumulator that runs update at a constant rate while rendering as fast as the machine allows, and explain what the render-time interpolation is for.

**Concepts in this level:** fixed timestep, accumulator pattern, decoupling update rate from render rate, interpolation between simulation steps, determinism, the spiral of death and capping it, why physics prefers fixed steps.

**Teaching**

Delta time solved frame-rate-*dependent speed*, but it didn't solve frame-rate-*dependent physics*. Numerical integration methods (Euler, Verlet, etc.) are tuned assuming a consistent step size; feed the same collision solver a step of 16ms one frame and 100ms the next, and you get different bounce heights, different contact resolution, even objects **tunneling** through thin walls because they covered too much distance in one oversized step. Determinism — same inputs always producing the same output — becomes essentially impossible with a variable step, which breaks replays and any form of networked lockstep.

The fix is a **fixed timestep**: run the simulation at a constant step size (say 1/60 s) no matter what the render rate is doing, using the **accumulator pattern**:

```
accumulator += dt
while accumulator >= FIXED_STEP:
    previous_state = current_state
    update(FIXED_STEP)
    accumulator -= FIXED_STEP
alpha = accumulator / FIXED_STEP
render(interpolate(previous_state, current_state, alpha))
```

Real elapsed time is poured into a bucket (`accumulator`) every frame; the simulation drains it in fixed-size gulps, running zero, one, or several steps depending on how much time actually passed. A fast machine (8ms frames) may not accumulate a full step every frame; a slow one (50ms frames) may run several steps in one frame to catch up. Either way, the *simulation itself* only ever sees `FIXED_STEP` — physics tuned for that step size behaves identically regardless of hardware. This is the architectural spine — **separation of simulation and presentation** — that recurs through the rest of the guide.

Because the simulation now runs at a different (usually lower) rate than the display, the last *committed* simulation state is always slightly behind the current instant when it's time to render. Rendering the raw committed state produces visible stutter — objects appear to hop in discrete steps rather than glide. **Render interpolation** fixes this: keep two state snapshots, `previous_state` (before the last step) and `current_state` (after it), compute `alpha = accumulator / FIXED_STEP` (a fraction between 0 and 1 representing how far past the last completed tick real time has advanced), and render a **linear interpolation** (`lerp`) between the two. This is not prediction — both endpoints are already-computed, deterministic states; it's purely a visual smoothing of already-known data. Only continuous spatial quantities (position, orientation) should be interpolated — discrete state (score, health) should snap, not float between values.

The dangerous failure mode is the **spiral of death**: if a single update step takes longer than `FIXED_STEP` to compute, the accumulator falls further behind every frame, forcing more and more catch-up steps, which take even longer, cascading toward a freeze. The standard defense is capping the raw frame time before it's added to the accumulator — `frame_time = min(raw_elapsed, MAX_FRAME_TIME)`, commonly ~250ms — which trades a temporary, visible slow-motion effect during a hitch for guaranteed recovery instead of a hang.

In production engines this is not hand-rolled: Unity's `FixedUpdate()` runs on a configurable fixed timestep (default 50Hz) with the accumulator built in and per-rigidbody interpolation settings; Godot separates `_physics_process(delta)` (fixed) from `_process(delta)` (variable) the same way. The pattern is universal even when the engine hides the plumbing.

**Prove it:** Write pseudocode for a fixed-timestep loop with an accumulator that runs update at a constant rate while rendering as fast as the machine allows, and explain what the render-time interpolation is for.

---

## Level 7 — What the Renderer Eats

**Capability:** Explain what a sprite sheet is and why packing art into one texture helps performance, and describe the difference between a 2D sprite and a 3D object built from a mesh plus a texture.

**Concepts in this level:** sprite, sprite sheet / texture atlas, texture, mesh (vertices and triangles), UV mapping (lightly), animation frames, asset loading, the asset pipeline, draw calls (intro), 2D sprites vs 3D mesh+texture.

**Teaching**

Until now "render" has been a black box drawing rectangles. Real art has to be fed to it in specific shapes the GPU can consume. The two fundamental shapes are **textures** and **meshes**.

A **texture** is a grid of color data uploaded to GPU memory — conceptually a photograph the GPU can sample from during rendering. It's not the same as your source PNG: GPUs use block-compressed formats (DXT/BC/ASTC/ETC2) designed for random access, compressing small fixed blocks independently so any block decodes instantly, unlike a JPEG's sequential-decode compression. Textures also carry **mipmaps** — progressively half-sized pre-generated copies — so distant objects sample a smaller mip instead of the GPU trying to average hundreds of full-res texels, which prevents shimmering/aliasing at a distance for roughly 33% extra memory.

A **sprite**, in 2D, is essentially a rectangle (a two-triangle quad) that says "draw this region of this texture, here, at this position." "Which region" is specified through **UV mapping**: every vertex carries a (U, V) coordinate in the 0.0–1.0 range regardless of the texture's actual pixel size — U horizontal, V vertical — and the GPU interpolates those coordinates across each triangle to know which texture pixels paint which screen pixels. **Animation** in 2D is just cycling through a sequence of **animation frames**, each a different sub-region (UV rectangle) of the same texture, advanced at a chosen rate (e.g., 12 fps) — the "flipbook" model.

The central performance idea of this level: pack many sprites into one big image, called a **sprite sheet** or **texture atlas**, rather than loading each as its own separate texture. This matters for two concrete reasons. First, **draw call overhead**: every time the renderer switches to a different texture mid-frame, it must issue a state change to the GPU, which carries real CPU-side and driver overhead — 200 separate textures could mean up to 200 texture switches per frame, 12,000 per second at 60fps. When sprites share one atlas, the renderer can **batch** them — combine their geometry into a single draw call — collapsing potentially hundreds of draw calls into a handful. Second, **memory overhead**: many small textures each pay a minimum GPU allocation/alignment cost that a single larger atlas avoids. Tools like TexturePacker, Unity's Sprite Atlas, or Godot's built-in atlas import automate the packing and produce a data file describing each sprite's UV rectangle within the sheet. The practical rule: group sprites that appear on screen *together* into the same atlas, so you're not loading unrelated art (e.g., title-screen assets) just because one sprite from that group is visible.

A **mesh** is how 3D shape is represented: a set of **vertices** (points in 3D space, each optionally carrying a normal vector for lighting and a UV coordinate) connected into **triangles** — the only primitive shape a GPU actually rasterizes; everything else (quads, circles) is decomposed into triangles first. Meshes live on the GPU as a **vertex buffer** (the vertex records) and an **index buffer** (integer indices grouped by three, defining each triangle, allowing vertices to be shared between adjacent triangles). An artist "unwraps" a 3D surface into flat UV space (imagine unfolding a cardboard box) so a 2D texture image can be painted to match it and wrapped back onto the model at render time.

This gives you the clean distinction the capability asks for: **a 2D sprite is a flat quad where the artwork itself does the work of shape** — silhouette comes from transparent pixels in the image, not from geometry. **A 3D object splits shape and appearance into two separate pieces**: the mesh (real geometry — bumps, curves, contours that can be lit from any angle and viewed from any direction) and the texture (a 2D image wrapped onto that geometry via UV coordinates). That's why 3D objects look correct under changing light or viewpoint and 2D sprites don't, without special tricks.

Finally, a **draw call** is the CPU-to-GPU command "render this geometry with this texture/shader/transform now"; each one carries overhead, so "fewer draw calls" is a durable performance heuristic, and sharing textures (atlasing) is the main lever for achieving it in 2D. The **asset pipeline** is the toolchain converting raw source files (PSDs, FBX models, WAVs) into these GPU-ready runtime formats — offline compression and atlas-packing at build time, fast load-and-upload at runtime. Load assets once at startup, never inside the loop — loading a texture from disk every frame will crater your frame rate instantly.

**Prove it:** Explain what a sprite sheet is and why packing art into one texture helps performance, and describe the difference between a 2D sprite and a 3D object built from a mesh plus a texture.

---

## Level 8 — Engine or From Scratch

**Capability:** List five subsystems a mainstream engine hands you for free, map each to something you built or faked by hand in earlier levels, and give an honest case for when rolling your own loop is the right call.

**Concepts in this level:** game engine, engine-provided subsystems (loop, renderer, input, asset pipeline, scene/entity system, physics, editor, build/export), Unity/Unreal/Godot at a high level, framework middle ground (SDL, raylib, MonoGame), control-vs-velocity tradeoff, licensing considerations.

**Teaching**

A **game engine** is the set of subsystems you've been building by hand through Levels 1–7, pre-written and integrated. Naming the mapping explicitly is the point of this level:

1. **The game loop** (Level 1–2, 6) — an engine gives you a managed tick cycle (Unity's `Update`/`FixedUpdate`, Godot's `_process`/`_physics_process`) that also handles edge cases your hand-rolled loop probably ignored: app backgrounding, vsync negotiation, decoupled fixed/variable rates.
2. **The renderer** (Level 7) — a full scene graph, material system, lighting, shadows, post-processing, and multi-platform GPU API abstraction, built on the exact vertex/texture/draw-call pipeline you traced by hand.
3. **The input system** (Level 4) — cross-device abstraction, action maps with rebinding, gamepad deadzone normalization — the production version of the raw key-polling and edge-detection you wrote yourself.
4. **The asset pipeline** (Level 7) — automatic offline import, compression, mip generation, and incremental rebuilds, versus the naive "load the raw PNG at runtime" most from-scratch projects settle for (and pay for later in load times and platform incompatibility).
5. **The scene/entity system** — a principled way to organize many interacting objects (Godot's node tree, Unity's GameObject+Component model, or a full Entity-Component-System) with serialization and prefab instantiation built in, versus a hand-managed flat list of objects that turns to spaghetti past a handful of interacting types.

Bonus subsystems worth naming: **physics** (a full rigid-body simulation — collision broadphase/narrowphase, contact resolution, constraint solving — that is a multi-year project to build from scratch; Godot 4 and newer Unity use Jolt, Unreal uses Chaos); an **editor** (visual scene editing, property inspectors, timeline tools — infrastructure you use every day of development, not part of the shipped game); and **build/export** (packaging for Windows/macOS/Linux/iOS/Android/web from one codebase, each with its own signing and compression requirements).

Placing engines on a spectrum: **full engines** (Unity, Unreal, Godot) give you everything above; **frameworks** (SDL, raylib, MonoGame) give you a window, input, and basic drawing/audio but leave loop design, asset management, and scene organization to you — a middle ground between from-scratch and full engine; **from scratch** (raw language + OS/graphics APIs) gives you total transparency and control at real time cost.

The honest tradeoff is **control vs velocity**, across several axes: *time to first playable* strongly favors an engine (a moving character on 3D terrain in an hour vs. an hour that gets you a cleared framebuffer from scratch); *debugging depth* favors from-scratch (every bug is yours to inspect; engine-internal bugs are opaque unless the engine ships source, as Godot and Unreal do but Unity largely doesn't); *performance ceiling* is nuanced — a narrow from-scratch build can outperform an engine for its specific workload by not carrying unused systems, but rarely beats a decade of engine-level GPU tuning overall; *long-term ownership* favors from-scratch — an engine is owned by someone else, and their business decisions become your risk (Unity's 2023 Runtime Fee episode, later walked back, is the sharp cautionary example). **Licensing** is a real, concrete factor: Godot is MIT-licensed with no fees or royalties; Unity uses seat-based/revenue-threshold pricing; Unreal takes a royalty (historically 5%) above a revenue threshold — verify current terms before committing a commercial project, as these details change.

**When rolling your own is the right call, honestly:** learning (exactly what this guide has had you doing); extreme performance or unusual hardware (embedded targets, custom arcade cabinets) that don't fit mainstream engine assumptions; non-game software that borrows loop architecture (data-viz tools, simulators) where pulling in a full engine is overkill; a game whose core mechanic *is* the engine (Minecraft's voxel-chunk streaming and generation were so intertwined that no existing engine fit); and narrow research/prototyping where an engine's own systems would get in the way of testing one specific mechanic. For the overwhelming majority of shipping teams, though, an engine is the right call — and having built every subsystem by hand means you now make that call with real technical grounding rather than picking whichever engine you heard about first, or fighting an engine's intended architecture (e.g., dumping everything into one static class instead of using its component model) once you're in it.

**Prove it:** List five subsystems a mainstream engine hands you for free, map each to something you built or faked by hand in earlier rungs, and give an honest case for when rolling your own loop is the right call.

---

## Level 9 — First Playable

**Capability:** Define the smallest complete loop (start → play → lose → restart) for a tiny game, sketch it as a state machine, and name the three features you would cut to ship it this week.

**Concepts in this level:** scope / MVP, game states (menu, playing, paused, game over), state machine, win/lose conditions, game feel / juice basics, packaging and exporting a build, playtesting, the "first playable" bar, cutting features.

**Teaching**

Understanding the loop is not the same as shipping a game. Most developers who never finish anything don't lack skill — they build horizontally (more enemy types, more levels) before closing the loop vertically. A loop is closed when a player can: (1) start the game intentionally, (2) understand the goal, (3) try and either succeed or fail, (4) see a meaningful response, (5) choose to try again. A **first playable** is the smallest thing that satisfies all five — a defined start, a win or lose condition, and a restart.

The skeleton beneath every game, however elaborate, is the same small set of **game states** managed by a **state machine**: Menu → Playing → Game Over → (back to Playing, or Menu), with Paused optionally sitting alongside Playing. A **state machine** is a system that is in exactly one named state at a time with defined **transitions** (events that move it to another state) between them. The simplest honest implementation is an enum plus a branch:

```
current_state = MENU
function update(dt):
    if current_state == MENU: update_menu(dt)
    elif current_state == PLAYING: update_gameplay(dt)
    elif current_state == PAUSED: update_pause(dt)
    elif current_state == GAME_OVER: update_game_over(dt)
```

This is not a toy pattern — it scales further than it looks, and representing states explicitly (rather than a tangle of boolean flags like `if game_started and not game_over and not paused`) is what makes adding a state later (a tutorial, a level-transition screen) tractable instead of an audit of every existing condition.

**Win/lose conditions** must be expressible as one-liners before you start building gameplay around them — "player health reaches zero," "player reaches the flag." If you can't state them in one sentence, your scope is too large; narrow it first. The check lives inside the Playing state's update and simply transitions state when true.

**Game feel** ("juice") is the layer of audiovisual feedback — a sound on every significant event, a red flash on taking damage, screen shake on impact, a score counter that visibly ticks up, a brief pause ("hitlag/hitpause," 3–12 frames) before a death — that makes intent-to-result feel connected rather than clinical. None of this requires deep engineering; it requires the decision to add a small, deliberate amount of it. A useful minimum-viable-juice list: sound on every significant event, a visible damage response, a live-updating score, and a beat (even 200ms) of acknowledgment before transitioning to Game Over so the loss actually lands.

**Scope discipline** is the other half of shipping. The **MVP** is not "the smallest technically playable version" — it's the smallest version that is *emotionally complete*: someone who's never seen the game, watched silently for five minutes, knows what to do, feels something on success or failure, and voluntarily tries again. Reliable cut heuristics: cut anything that doesn't touch the core loop; cut anything that requires a whole other unbuilt system first; cut anything that's been "almost done" for over a week (a signal it's harder than estimated); cut anything you're personally excited about but can't justify to a player. Naming three concrete cuts, with reasons, before you run out of time is what separates finishers from permanent works-in-progress.

**Packaging/exporting** means producing a build someone without your dev environment can run — Godot's Project→Export, Unity's Build Settings, or a bundler for a web/JS game — and getting it in front of at least one outsider (itch.io is the easiest first host). **Playtesting** means watching someone play in silence, resisting every urge to explain — hesitation, immediate deaths, and whether they try again after losing are your most useful signals, more useful than asked-for opinions.

**Prove it:** Define the smallest complete loop (start → play → lose → restart) for a tiny game, sketch it as a state machine, and name the three features you would cut to ship it this week.

---

## Level 10 — The Frame as a Budget

**Capability:** Diagnose a described "movement gets jittery at high frame rate" bug down to its timing cause, then justify an architecture that keeps simulation deterministic while presentation stays smooth, and explain when you would deliberately break that rule.

**Concepts in this level:** separation of simulation and presentation, determinism and reproducibility, the frame as a fixed time budget, profiling basics, input latency, when to break the fixed-timestep rules, implications for replay and networking, diagnosing timing bugs, mentoring others.

**Teaching**

At the master level, the loop stops being code you write and becomes a lens you reason with. A 60 FPS target is a fixed **frame budget** of ~16.67ms, divided among input sampling, simulation, physics, AI, audio, rendering, and OS overhead — and the only way to know where that budget actually goes is **profiling** (measuring, never guessing).

**Diagnosing the classic bug:** "smooth at 60Hz, jittery/snapping at 144Hz" is the signature of a **fixed-timestep simulation without render interpolation** (Level 6's core mechanism, now the diagnostic key). The sim commits state at, say, 60 ticks/second; the renderer samples that committed state directly at 144Hz — 2.4 renders per tick. Between ticks the position is frozen; at each tick boundary it jumps. At 60Hz render and sim are in lockstep so the jump is invisible; at any higher render rate the jumps become visible snapping. It is not a physics bug — it's a *sampling and presentation* bug. The fix is exactly the accumulator + interpolation architecture from Level 6: `alpha = accumulator / fixed_dt`, lerp between `previous_state` and `current_state`, render the blend. Two other frame-rate-dependent failure signatures worth recognizing: formulas like `velocity *= (1 - drag * dt)` that should be exponential (`pow(1 - drag, dt)`) and instead compound differently at different tick rates; and floating-point rounding that differs subtly at different dt magnitudes, invisible over a second but visible after minutes of accumulation.

**Why fixed timestep buys determinism:** identical inputs to a fixed-dt sim always produce identical output, because the sim never sees wall-clock time, only fixed ticks. This is the direct precondition for two systems: **replay** (record the input stream tagged by tick number; re-feed it to reproduce the exact run — used for ghost cars, training-mode playback, and dedicated-server verification) and **deterministic lockstep networking** (every peer runs the identical sim; only inputs cross the network, not state — tiny bandwidth, but every peer must wait for the slowest peer's input each tick, which is the latency cost).

**Profiling discipline:** CPU and GPU work happen in parallel, not serially — the frame finishes when the *slower* of the two finishes, so know which one you're bound by before optimizing (optimizing CPU logic when you're GPU-bound accomplishes nothing). The "present wait" at frame end (blocking for vsync) looks like idle time in a profiler but is time already spent, not recoverable. Sample many frames, not one; check both CPU and GPU traces; fix the first bottleneck, re-profile, then fix the next; and never make budget decisions from debug-build numbers — debug overhead can be 3–10x release cost.

**Input latency** is an inherent, bounded cost of the accumulator architecture: input sampled at render time is only *processed* at the next sim tick, so in the worst case a press waits up to a full `fixed_dt` before the sim reacts, plus render/display latency on top. This is why competitive/reaction-time-critical games run higher sim tick rates (CS2-style servers running 64Hz or higher) — lower `fixed_dt` bounds the worst-case wait more tightly.

**When to deliberately break the fixed-timestep rule** — this is the staff-level judgment call the level is really testing: (1) simple games with no networking/replay need (jam entries, casual mobile) — the accumulator's complexity buys nothing; a correctly-dt-scaled variable timestep is the right, simpler call. (2) Physics needing **sub-stepping** for stability (fast objects tunneling through thin walls) — you nest a higher-frequency physics loop inside the game-tick loop; this is applying the rule at two levels, not breaking it. (3) Cross-platform bitwise determinism being practically unreachable (x86 vs ARM float behavior differs) — the resolution is either fixed-point arithmetic (integer math, deterministic by construction) or accepting non-determinism and using **rollback netcode** (GGPO-style: each client predicts ahead and re-simulates on disagreement, which doesn't require bitwise-identical floats across peers the way lockstep does) instead of lockstep. (4) VR/latency-critical rendering, where the render loop must never block — some VR runtimes synthesize frames via **asynchronous spacewarp/timewarp** when the sim misses a deadline, inverting the usual priority so render delivery matters more than sim fidelity. (5) Purely visual systems (particles, ambient effects, UI animation) that carry no gameplay consequence don't belong in the deterministic sim at all — keeping them on render/real time keeps the sim snapshot small and cheap.

**Mentoring:** the two-trains framing lands well with juniors resisting this restructuring — "simulation and rendering are two trains on separate schedules; the renderer's job is just to read the last two known positions and draw where things probably are right now" — because it reframes what looks like unnecessary complexity as two clean, separable responsibilities. In review, the standing checklist is: does this multiply correctly by dt; is previous state snapshotted before mutation; is there a spiral-of-death cap; and is input sampled inside or outside the tick, deliberately.

**Prove it:** Diagnose a described "movement gets jittery at high frame rate" bug down to its timing cause, then justify an architecture that keeps simulation deterministic while presentation stays smooth, and explain when you would deliberately break that rule.

---

## Glossary

**Accumulator** — Running total of unspent real time; filled by elapsed time each frame, drained in fixed-size simulation steps.

**Action mapping** — Binding a physical input to a named action ("jump") so remapping and multi-device support don't require touching game logic.

**Alpha (blend factor)** — `accumulator / fixed_dt`, in [0,1); the interpolation weight between previous and current simulation state.

**Anchor / pivot** — The point within a sprite that its (x,y) position refers to; commonly top-left, sometimes center.

**Asset / asset loading / asset pipeline** — A runtime-loaded data file; the process of turning it into GPU/engine-ready form; the toolchain that does this conversion offline.

**Blocking vs non-blocking input** — Blocking halts execution until input arrives (fine for turn-based/forms, fatal for real-time loops); non-blocking returns immediately regardless.

**Canvas / framebuffer** — The drawable pixel-grid surface a frame is assembled into before being shown.

**Clearing the screen** — Overwriting the whole framebuffer with a background color each frame so last frame's pixels don't bleed through ("ghost trail").

**Coordinate system / origin / x-axis / y-axis** — The (x,y) numbering scheme for position; origin is where both are zero.

**Deterministic lockstep** — Multiplayer model where all peers run an identical simulation from shared inputs only; requires a fixed timestep.

**Delta time (dt)** — Real seconds elapsed since the last frame; the unit conversion that makes motion frame-rate independent.

**Double buffering** — Drawing into an invisible back buffer while the front buffer displays, then swapping, to avoid showing half-drawn frames.

**Draw call** — A CPU→GPU command to render specific geometry/texture/shader state; minimizing the count per frame is a core performance lever.

**Edge-triggered / level-triggered** — Edge fires only on a state transition (just-pressed); level is true continuously while a condition holds (held).

**Entity / scene / state machine** — A discrete game object; an organized collection of entities representing a level or mode; a system in exactly one named state with defined transitions.

**Fixed timestep / variable timestep** — Simulation always advances by an identical increment regardless of frame time, vs. advancing by whatever dt was just measured.

**Frame / FPS / frame budget** — One full input→update→render cycle; how many complete per second; the total ms available per frame at a target rate.

**Game engine** — A pre-built, integrated bundle of loop, renderer, input, asset pipeline, entity system, physics, editor, and export tooling (Unity, Unreal, Godot).

**Game feel / juice** — The audiovisual feedback layer (screenshake, hit-flash, sound, hitlag) that makes interaction feel responsive.

**Interpolation (render-time) / extrapolation** — Blending between two known past simulation states for smooth rendering, vs. predicting forward from current velocity (simpler, less correct on sudden changes).

**Mesh / vertex / triangle / index buffer** — 3D geometry defined by connected points grouped into the GPU's only native primitive (the triangle), stored as position + index data.

**MVP (Minimum Viable Product)** — The smallest version of a game that is emotionally, not just technically, complete.

**Painter's algorithm** — Drawing back-to-front so nearer objects correctly cover farther ones.

**Persistence of vision** — The perceptual effect by which rapid still images fuse into perceived motion.

**Playtesting** — Silently observing someone else play to find friction, rather than asking for opinions.

**Present / flip** — The call that swaps the drawn buffer to the display, making the frame visible.

**Real-time vs turn-based** — World advances continuously regardless of player action, vs. rules advance only on player/AI action (render loop still runs continuously in both).

**Screen space / world space** — Pixel coordinates tied to the window, vs. the game's own (possibly larger) coordinate system mapped into screen space via a camera/viewport.

**Spiral of death** — Runaway feedback where slow update steps force more catch-up steps, extending the frame further, cascading toward a freeze; prevented by capping frame time.

**Sprite / sprite sheet (texture atlas) / UV mapping** — A textured quad representing a 2D object; many sprites packed into one shared texture for batching; the (0–1 normalized) coordinates mapping mesh/quad surface to texture pixels.

**State (game state) / transition** — A discrete mode (Menu, Playing, Paused, Game Over); the event that moves between states.

**Texture / mipmap / block compression** — GPU-resident image data sampled by shaders; pre-shrunk copies for distant sampling; GPU-native compressed formats enabling constant-time random-block decode.

**Win/lose condition** — The explicit boolean rule determining success or failure.

**World state** — The complete set of variables describing the game at one instant; what update mutates and render reads.
