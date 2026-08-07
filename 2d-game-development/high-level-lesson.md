# 2D Game Development — Sprites, Tiles, and Physics in a Plane

This is a ten-level mini-course that takes you from "I've never made a game" to "I can reason like a staff engineer about engine choice, deterministic simulation, and shipping." Each level builds strictly on the ones before it — you cannot skip a rung without leaving a gap that will collapse later. By the end you will be able to: draw and animate sprites, move a character with correct physics feel, build tile-based levels with real collision, frame the world with a well-tuned camera, make every interaction feel satisfying, architect a codebase that survives growth, and make informed engine/shipping decisions for a real project.

**How to use this lesson:** Read it top to bottom once, then use it as a reference to quiz yourself — for each level, can you explain the concept cluster in your own words and describe the hands-on "Prove it" artifact without notes? Ask me to go deeper on any concept, drill you with questions, or explain a term from the glossary at the end.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Understand the 2D coordinate plane (y-down) and the game loop (clear→draw→present); draw one static sprite that redraws every frame. |
| 2 | Beginner | Load a sprite sheet, slice frames by grid, and draw one with position/rotation/scale/anchor control. |
| 3 | Novice | Drive frame-by-frame animation on its own clock (time accumulator), loop/one-shot/ping-pong modes, flip for direction, animation state machine. |
| 4 | Novice | Move a character with delta-time-scaled velocity, normalized diagonal movement, acceleration/friction, tied to animation state. |
| 5 | Intermediate | Author a tile-based level with layered data (background/collision/foreground/objects) and convert world↔grid coordinates fluently. |
| 6 | Intermediate | Implement AABB collision detection+response against tiles, plus non-blocking trigger zones. |
| 7 | Advanced | Build a camera with smooth follow, dead zone, clamping, and multi-layer parallax. |
| 8 | Advanced | Layer juice — tweening, hit-stop, screen shake, particles, audio, HUD — into a single satisfying damage moment. |
| 9 | Expert | Restructure a growing prototype into scenes, composition/ECS entities, events, data-driven config, save/load, and object pooling. |
| 10 | Master | Justify an engine choice with real tradeoffs and architect a fixed-timestep, interpolated, deterministic simulation loop for shipping. |

---

## Level 1 · [Beginner] The Plane and the Loop

**Concept cluster:** the 2D coordinate system, origin/axes, y-down screen convention, pixels/resolution, the game loop (update then render), clear-draw-present, what a "frame" is, drawing a single sprite to a render target.

**Teaching:** A 2D game world is a flat grid: every object has an (x, y) address measured in pixels from an **origin**, almost always the top-left corner of the window (a historical accident inherited from CRT electron-beam scanning, top-left to bottom-right). This is the opposite of school-math Cartesian space — **y increases downward**. Internalize it early: "move down the screen" means increasing y, and a jump arc is y decreasing then increasing.

A **pixel** is the smallest addressable dot on a display; **resolution** (e.g. 1920×1080) is the size of your render target in pixels. You never draw straight to the physical screen — you draw into a **render target** (a Canvas, a Pygame Surface, a Godot Viewport), an in-memory grid of pixels, and the system later copies that to the display. Many games pick a small fixed **logical resolution** (e.g. 320×180) and scale it up, so all your coordinate math stays simple regardless of the player's actual monitor.

A **frame** is one full cycle: process input → update → render. Frames-per-second (FPS) is how many times that cycle completes per second; at 60 FPS you have roughly a 16.7ms budget per frame. The **game loop** is an infinite loop with three mandatory phases in strict order: (1) **process input** — drain the OS event queue so the window doesn't appear frozen; (2) **update** — advance game state (no drawing happens here — keeping update and render cleanly separated is the single most important structural habit at this level); (3) **render**, which has its own three-step sub-ritual: **clear** (wipe the target to a background color, or you get ghosting/smearing from the previous frame), **draw** (issue drawing commands — nothing touches the physical screen yet), and **present/swap/flip** (copy the finished buffer to the display; **double buffering** means one buffer displays while you draw the next, so the player never sees a half-drawn frame).

```mermaid
flowchart TD
    A[Process Input] --> B[Update Game State]
    B --> C[Render]
    C --> C1[Clear]
    C1 --> C2[Draw]
    C2 --> C3[Present / Swap Buffers]
    C3 --> A
```
**Update and render never mix — and clear→draw→present always runs in that exact order, every frame.**

Drawing a **sprite** is the atomic operation everything else builds on: pick an image, pick an (x, y). Most engines let you specify an **anchor/pivot** for where that coordinate lands on the image (default is often top-left, some default to center) — get this wrong and your sprite looks "offset" from where you expected.

**Prove it:** Open any engine or canvas, set up a running loop, and draw one static image at an exact pixel coordinate that redraws correctly every frame. Verify: the loop runs at a stable capped rate, clearing works (no ghosting), the sprite lands at (0,0), at screen-center, and at bottom-right exactly where math predicts.

---

## Level 2 · [Beginner] Sprites and Sprite Sheets

**Concept cluster:** sprite as positioned/transformed texture slice; image loading and asset management; sprite sheets and texture atlases; grid slicing and cell indexing; transform trio (position/rotation/scale); pivot/anchor points; alpha transparency and premultiplied alpha; draw order/z-index; blend modes.

**Teaching:** A sprite is not a picture — it is a picture pinned to the plane with a **transform**. Loading an image involves a **texture upload**: the CPU reads and decodes the file into RAM, then copies it to GPU memory as a **texture**; a **texture cache** ensures the same file isn't uploaded twice (avoiding wasted VRAM). A **sprite sheet** packs many same-sized frames into one grid so the GPU binds one texture instead of many — texture switches ("texture breaks") are expensive, forcing a batch flush. A **texture atlas** generalizes this to non-uniform packed frames described by an accompanying JSON/XML metadata file (from tools like TexturePacker or Aseprite export).

Slicing math: given frame index N in a sheet with `columns` columns, `col = N % columns`, `row = N / columns` (integer division), then the source rectangle is `(col*frameWidth, row*frameHeight, frameWidth, frameHeight)`.

Every drawable carries a **transform**: **position** (the pivot's world coordinate), **rotation** (angle around the pivot — screen-space clockwise is common but engine-dependent), and **scale** (multiplier on size; negative values flip — `scale.x = -1` is the standard trick for a single sprite to face both directions). The **pivot/anchor** answers "which point of the image lands on the position I specified?" — expressed as a normalized 0–1 coordinate within the sprite (0,0=top-left, 0.5,0.5=center, 0.5,1.0=bottom-center, ideal for characters standing on ground). Get the pivot wrong and rotation/scale operations orbit or stretch from the wrong point — one of the most common beginner bugs.

**Alpha transparency** is a per-pixel opacity channel (0=invisible, 255=opaque) that makes non-rectangular sprites possible; this is why sprites are PNG, not JPEG (which discards alpha and adds compression artifacts on hard edges). A **tint** multiplies a color over every pixel (white = no change) — cheap on the GPU, used for damage flashes, team colors, fading. **Blend modes** control how a sprite's pixels combine with what's beneath: **Normal/Alpha** (default composite), **Additive** (only brightens — fire, glows, magic), **Multiply** (only darkens — shadows), **Screen** (softer brightening, for bloom).

**Draw order/z-index** determines what paints over what when sprites overlap — higher z draws later, appears on top. Many top-down games use **y-sort**: objects lower on screen (higher y) draw later, so characters standing "in front" visually occlude those "behind," faking depth with zero 3D geometry.

**Prove it:** Load a sprite sheet, slice it into frames by grid, and draw a chosen frame at a world position with explicit rotation, scale, and anchor point — verify by testing pivot (0,0) vs (0.5,0.5) vs (0.5,1.0) and observing where rotation orbits from.

---

## Level 3 · [Novice] Bringing Sprites to Life

**Concept cluster:** frame-by-frame animation as a sprite-sheet cell sequence; animation clips/named sequences; animation FPS vs render FPS; time accumulator pattern; loop/one-shot/ping-pong playback; horizontal flipping for facing; animation state machines (idle/walk/jump/fall); state transition triggers; animation events/callbacks at specific frames; brief contrast with skeletal/cutout animation.

**Teaching:** An **animation clip** is a named list of frame indices plus a playback rate: `clip "walk": frames [4,5,6,7,8,9], fps: 8, loop: true`. The core problem this level solves: if you naively advance one animation frame per render-loop iteration, your animation speed is tied to render rate — a 120fps machine plays it twice as fast as 60fps. The fix is the **time accumulator**: add `dt` (delta time) to a `frame_timer` each update; when it reaches `1/animation_fps`, subtract that duration and advance the frame index. Two subtleties matter enormously: use a **`while` loop, not `if`**, to drain the accumulator (so a frame-hitch of 0.3s correctly advances multiple animation frames rather than losing time), and **subtract** the frame duration rather than zeroing the timer (preserving the fractional remainder prevents long-run drift/stutter).

**Loop modes:** **loop** (wrap to frame 0 via modulo — walk cycles), **one-shot** (hold on the last frame, set a `finished` flag — deaths, landings), **ping-pong** (bounce forward then backward — idle breathing, hovering).

**Horizontal flip** mirrors the sprite via a renderer flag (`flip_h`), essentially free on the GPU — no need for separate left/right art. Track a `facing` variable (RIGHT/LEFT) updated only when horizontal velocity is nonzero, so the character keeps facing the last direction when it stops ("last direction wins" — a small detail that prevents characters from feeling glitchy).

An **animation state machine** maps discrete states (idle, walk, jump, fall) to clips, with transition rules driven by game variables (e.g. `on_ground and abs(velocity_x) < 1 → IDLE`). On any transition you must reset `current_frame_index` and `frame_timer` to 0 — forgetting this makes a new animation start mid-sequence, visually popping.

**Animation events/callbacks** attach triggers to specific frames (footstep sound on frame 3, damage dealt on frame 5 of an attack) so gameplay logic stays synchronized with the visual without polling frame indices manually.

Frame-by-frame animation (hand-drawn per-pose images) is the oldest and still most common indie technique. **Skeletal animation** (Spine, DragonBones) instead rigs body-part images to a bone hierarchy for smooth interpolated motion from fewer images, at the cost of tooling complexity. **Cutout animation** is a middle ground — separate part images moved/rotated without a formal bone system.

**Prove it:** Build a looping walk-cycle animation that plays at a fixed FPS independent of render rate, and flip the sprite to face left/right based on movement direction. Verify by artificially capping frame rate low and confirming the animation's wall-clock speed doesn't change.

---

## Level 4 · [Novice] Input, Movement, and Delta Time

**Concept cluster:** input polling vs. event-driven input; keyboard/gamepad/pointer input; delta time; frame-rate independence via `position += velocity * dt`; velocity in world-units/second; acceleration and friction/damping; input buffering; tying movement to animation state; normalizing diagonal velocity.

**Teaching:** **Delta time (dt)** is the elapsed wall-clock seconds since the last frame. The core kinematic equation you'll type forever: `position += velocity * dt`. This converts speed to a physical, frame-rate-independent quantity — a character moving 200 px/s covers the same distance in one second whether the machine renders 30 or 240 frames in that second. Without it (`position.x += 3` every frame), a fast machine makes the character move faster — the single most damaging beginner bug in game programming.

**Input polling** ("is this key held right now?") is for continuous actions like movement — checked every frame. **Input events** ("key just went down") fire once and are for one-shot actions like jump or pause; using an event for movement causes a single lurch-and-stop instead of continuous motion.

Building velocity from input: construct a direction vector from held keys, then `velocity = direction * speed`. The trap: if the player holds two directions (diagonal), the raw vector has magnitude √2 ≈ 1.414, making diagonal movement ~41% faster. **Normalization** scales the direction vector to length 1.0 before multiplying by speed, fixing this (guard against normalizing a zero vector, which divides by zero).

The simplest movement model is **instantaneous velocity** (snap to full speed on key-down, zero on release) — correct for tight action games and grid-based movement. **Acceleration + friction/damping** feels more physical: velocity ramps toward a target (`velocity.x += acceleration * dt`) and decays when idle, typically via multiplicative damping `velocity *= (1 - friction * dt)` (frame-rate independent, never overshoots zero, unlike subtracting a constant). Clamp velocity to a max speed so acceleration doesn't compound forever.

**Gamepad** analog sticks give continuous floats per axis; apply a **dead zone** (ignore small values near zero) before normalizing, to prevent stick drift. **Pointer/touch input** typically moves the character *toward* a target position rather than in a fixed direction.

**Input buffering** remembers a button press for a short window (~100–200ms) so slightly-early inputs (jumping just before landing) still register — implemented as a countdown timer that's consumed the moment the condition becomes true.

Tie animation state to **velocity**, not raw input — because the character may still be decelerating with no key held, and you want the walk animation to persist until velocity actually drops below a small `MOVEMENT_THRESHOLD` (this also avoids idle/walk flicker from floating-point near-zero velocity).

**Prove it:** Move a sprite with keyboard input at a constant real-world speed using delta time, normalize diagonal movement, and switch animation between idle/walk based on whether the character is moving. Verify: crossing an 800px window takes exactly 4 seconds at 200px/s speed, regardless of capped frame rate (test at 15fps and 120fps).

---

## Level 5 · [Intermediate] Tilemaps and Level Design

**Concept cluster:** the tile grid as spatial partition; tilesets as source atlas; tilemap layers (background/collision/foreground/object); world vs. grid coordinates and conversion; tile size as scaling constant; tilemap editors (Tiled is the open-source standard); autotiling/terrain rules; chunking for large maps; object layers for spawns/triggers; level data formats (TMX/JSON); separating collision data from visual tiles.

**Teaching:** A **tileset** is a single image cut into a uniform grid, indexed left-to-right, top-to-bottom. A **tilemap** is just a 2D array of integer tile IDs — each cell also frequently carries flip flags, animation-frame cycling, or arbitrary properties (`damage_per_second: 10` for lava). The efficiency win: one small tileset renders an enormous world, and any cell's world-space bounding box is known by cheap arithmetic (no per-object iteration needed for "what's at this position").

**Layers** separate concerns: a **background layer** (purely visual, no collision), a **collision layer** (the authoritative "can the player be here" data — often decoupled from visuals so art and physics can change independently), a **foreground layer** (renders in front of the player, for depth), and an **object layer** (not tiles at all — named points/shapes for spawn points, triggers, item placements, read by the engine at load time).

**World vs. grid coordinates**: grid coordinates are integer (col, row); world coordinates are continuous pixel floats. With tile size `T`: **world→grid** is `col = floor(world_x / T)` (must be `floor`, not `round` — 31.9px with T=32 is still column 0), and **grid→world** is `world_x = col * T` (top-left corner) or `+ T/2` for center. This conversion underlies every "what tile is the player touching" query, camera clamping, and pathfinding grid.

**Tile size** is chosen once early and rarely changed: 16×16 (chunky, console-classic, coarse collision), 32×32 (modern indie sweet spot), 48–64px (top-down RPGs with big characters).

**Tiled** (mapeditor.org) is the de facto external editor — free, open-source, exports **TMX** (XML) or **JSON**, with custom tile properties (`collides: true`) and object layers with named/typed entities. **Autotiling/terrain rules** automatically pick the correct edge/corner tile variant based on a neighbor **bitmask**, turning tedious manual edge-painting into a drag. **Chunking** divides very large maps into fixed-size regions so only nearby chunks load/render — needed once a level exceeds a few hundred tiles per side.

Engine-native tools (Godot's TileMap, Unity's Tilemap, Phaser's tilemap system) implement the identical model with different API names — `local_to_map`/`map_to_local`, `WorldToCell`/`CellToWorld`, etc.

**Prove it:** Author a small level in a tile editor (or engine tool) with background/collision/object layers, render it at runtime, and implement a function converting world pixel position ↔ grid cell (both directions). Verify by hand-computing a coordinate conversion and confirming it matches the visible tile.

---

## Level 6 · [Intermediate] Collision and Physics

**Concept cluster:** AABB and circle colliders as cheapest primitives; overlap tests; broad phase (spatial hash/quadtree/grid) before narrow phase; detection vs. response; penetration depth and minimum translation vector; swept collision to prevent tunneling; fixed timestep for determinism; rigidbody/static/kinematic body types; gravity as per-frame velocity addition; trigger/sensor colliders; physics engines (Box2D, Chipmunk) vs. custom solutions.

**Teaching:** Collision is always a two-step process, and keeping them mentally separate prevents spaghetti: **detection** ("do these overlap, by how much, which direction?") produces data; **response** ("push apart, fire an event, deal damage") uses that data. **AABB** (Axis-Aligned Bounding Box — never rotates) is the cheapest practical shape: overlap is four comparisons (`if a.maxX <= b.minX: false`, etc.). **Circle colliders** (center + radius) are even cheaper — compare squared distance to squared radii sum, no square root needed. **OBB** (rotating rectangles) require the more expensive Separating Axis Theorem; reach for these only when objects genuinely rotate.

At scale, testing every object pair is O(n²) — the **broad phase** (spatial hash/grid, sweep-and-prune, or bounding volume hierarchies) cheaply eliminates non-candidate pairs before the precise **narrow phase** test runs. For tile-based games, checking the handful of tiles near the player *is* your broad phase — no extra structure needed.

When AABBs overlap, compute the **Minimum Translation Vector (MTV)**: overlap on each axis, pick the **smaller** overlap as your separation axis and direction — this is what pushes the player out of a wall correctly. Two response families exist: **positional resolution** (directly move objects apart by penetration depth — simple, stable, right choice for platformer walls) vs. **impulse-based response** (adjust velocities using mass/restitution/friction — realistic, used by full physics engines, more complex).

**Tunneling**: a fast object can pass entirely through a thin wall within one frame because its endpoint never overlaps the wall. **Swept collision (CCD)** tests the path traveled, not just the endpoint. The pragmatic tile-based fix: cap max velocity below one tile width per frame so tunneling is structurally impossible.

**Fixed timestep**: run physics at a constant rate (e.g. 60Hz) independent of variable render rate, using an accumulator (`accumulator += frame_time; while accumulator >= FIXED_DT: physics_step(); accumulator -= FIXED_DT`), then interpolate rendered position between the last two physics states. This is the industry standard (Unity's `FixedUpdate`, Godot's `_physics_process`) — without it, simulation behavior varies by frame rate.

```mermaid
flowchart TD
    A[Frame starts: measure frame_time] --> B["accumulator += frame_time"]
    B --> C{"accumulator >= FIXED_DT?"}
    C -->|Yes| D[physics_step]
    D --> E["accumulator -= FIXED_DT"]
    E --> C
    C -->|No| F["alpha = accumulator / FIXED_DT"]
    F --> G[Render: interpolate between previous and current physics state]
```
**Physics always steps at a fixed rate; rendering just interpolates between the last two snapshots using leftover accumulator time.**

**Body types**: **static** (never moves, infinite mass — walls/floors), **dynamic/rigidbody** (fully simulated — forces, gravity, tumbling crates), **kinematic** (velocity set directly by your code, but engine still resolves overlaps — the standard choice for player characters, since fully-simulated players feel mushy). **Gravity** is just a constant downward acceleration applied each physics step (`velocity.y += GRAVITY * dt`); **asymmetric gravity** (stronger multiplier while falling than rising) is a common feel trick that snappies falls without changing jump height.

**Triggers/sensors** detect overlap without blocking movement or generating force — implemented as a boolean flag on the collider, used for pickups, checkpoints, hazard zones; track a `was_active` flag to turn continuous overlap into proper enter/exit events (firing once, not every frame).

Practical implementation for tile-collision: resolve **X and Y axes separately** (move+resolve X fully, then move+resolve Y fully) — combining both at once causes corner-catching artifacts. **Box2D** (dominant open-source library, underlies Unity 2D physics) and **Chipmunk2D** are the major off-the-shelf options; for simple tile-based platformers, hand-rolled AABB resolution is often the better call (deterministic, debuggable — Celeste famously does this) — reach for a full engine when you need joints, complex polygons, or realistic stacking.

**Prove it:** Implement AABB collision so the player stops correctly at solid tiles in all directions (floor, wall, landing in a gap), plus a trigger zone that fires a callback on overlap without impeding movement. Verify: player settles cleanly in corners, on_ground resets every frame, velocity.y zeroes on landing.

---

## Level 7 · [Advanced] Cameras and Parallax

**Concept cluster:** camera as viewport into world space; world vs. screen space transform; camera follow via lerp; dead zones; look-ahead; clamping to level boundaries; parallax scrolling and per-layer scroll factor; pixel-perfect rendering/integer scaling; resolution independence; screen shake with decay; split-screen basics.

**Teaching:** The camera is fundamentally a coordinate transform: `screen_position = world_position - camera_world_position`. Everything else is tuning how the camera's position updates each frame. The **viewport** is the screen rectangle the camera renders into; **zoom** scales how much world-space is visible within it.

Naive camera follow (`cam_x = player.x - viewport_width/2`) snaps rigidly and transmits every jitter to the screen. **Lerp-based follow** (`cam_x = lerp(cam_x, target_x, smoothing * dt)`) closes the gap exponentially each frame, producing a comfortable cinematic lag — **critically, you must multiply by delta_time** or the camera's responsiveness varies with frame rate. **Dead zones** define a rectangle around the player within which the camera doesn't react at all, absorbing small noisy movements; only when the player exits the dead zone does the camera start moving (often itself lerped toward the boundary rather than snapped). **Look-ahead** biases the camera in the player's direction of travel (`target_x += velocity_x * look_ahead_factor`), giving more visual runway — lerp the look-ahead offset itself so direction reversals don't whip the camera.

**Clamping** restricts camera position to level bounds (`clamp(cam_x, 0, level_width - viewport_width)`) so the world edge never reveals blank space — apply clamping **after** lerp/dead-zone logic as the final step, or the smoothing gets defeated at edges.

**Parallax scrolling** exploits the depth cue that distant things move less: each background layer gets a **scroll factor** between 0 (stationary/infinitely far) and 1 (moves 1:1 with world). Render position: `screen_x = layer_world_x - cam_x * scroll_factor`. Layers must be wide enough (or tiled) to cover the full range of parallax offset at both level edges, or gaps appear.

**Pixel-perfect rendering** matters for pixel-art aesthetics: render at a low logical resolution then scale up by an **integer** factor only (2×, 3×, 6×) — non-integer scaling causes sprites to sample at fractional pixel boundaries and shimmer/blur. Also **snap camera position to whole pixels** before rendering to prevent "pixel swimming." **Resolution independence** means designing UI/rendering to adapt to different aspect ratios via an explicit policy: letterboxing/pillarboxing (add black bars), expand-viewport (show more world), or scale-and-crop.

**Screen shake** displaces the camera by small offsets that decay over time. The mature approach is **trauma-based**: maintain a `trauma` value 0–1, shake intensity = `trauma²` or `trauma³` (so small hits are subtle, big hits explosive), decaying at a fixed rate per second; use **Perlin/simplex noise** rather than pure random for organic-feeling displacement rather than jitter. Apply shake as a final rendering offset on top of — never feeding back into — the underlying follow-logic camera position, or the follow logic will chase the shake and drift.

**Split-screen/multiple viewports** divide the window into sub-rectangles, each with its own camera; the hard part is routing UI/audio/input per-player, not the camera math itself.

**Prove it:** Implement smooth camera follow with a configurable dead zone, clamp the camera to level boundaries, and scroll two background layers at different scroll factors for parallax depth. Verify: sprinting across a wide level shows comfortable lag, never reveals blank space at edges, and background layers stay gap-free throughout.

---

## Level 8 · [Advanced] Juice, Feel, Particles, and HUD

**Concept cluster:** game feel ("juice") as layered micro-feedback; tweening/easing curves; squash and stretch; hit-stop; screen shake with decay; particle systems (emitters, spawn rate, velocity spread, lifetime, size/color over life, gravity); layered audio feedback; coyote time and input buffering; HUD in screen space with anchor-based layout; health bars/damage numbers as world-space overlays; accessibility-conscious feedback.

**Teaching:** Juice is not decorative polish — it's giving the player simultaneous **visual confirmation, physical sensation, and audio punctuation** for every significant event. The physiological basis: sound reaches the brainstem in ~8-10ms vs. ~50-100ms for visual cortex processing, so audio anchors the moment and the brain retrofits the visual to match. Juice is also a **vocabulary**: once a sword swing always produces a shake, the first time it *doesn't* (boss immunity) or produces *more* (critical hit) becomes meaningfully informative.

**Tweening** interpolates a value A→B over duration T using an **easing curve**: ease-in (slow→fast, builds momentum), ease-out (fast→slow, decelerates — coins settling), ease-in-out (smooth, intentional UI motion), elastic (overshoots and bounces — springy), bounce (simulates landing), back (pulls back before moving — windup). **Squash and stretch**, one of Disney's twelve animation principles, compresses an object along its impact axis and elongates along its travel axis while conserving apparent volume — e.g. scale to (1.3, 0.7) briefly on landing, then elastic-ease back to (1,1).

**Hit-stop** freezes or slows the game world for 2–12 frames at the moment of impact — a sword that stops abruptly on contact reads as hitting something with mass; one that doesn't slow looks weightless. Implementation detail that trips everyone: the restoration timer for a hit-stop must use **real/unscaled time**, not scaled game-time, or the "resume normal speed" timer itself gets slowed and the freeze never ends.

**Screen shake budgeting** uses a **trauma** value (0–1) rather than direct offsets: shake intensity = `trauma²` (squaring makes small hits subtle, big hits dramatic), trauma decays over time, events *add* to trauma rather than setting shake directly (giving free variation across hit severities), driven by Perlin/simplex noise for organic movement.

**Particle systems** are emitters spawning many independent short-lived sprites, each with randomized initial velocity/lifetime/color from configurable ranges, integrating velocity/fading alpha/shrinking size over their lifetime each frame. A typical hit burst: 8–20 particles, 200–400px/s outward velocity with spread, 0.2–0.4s lifetime, scale 1→0, color bright→transparent, small downward gravity so they arc. Keep burst counts modest (under ~50 on mobile) — restraint is both a performance and design virtue.

**Audio layering**: a punchy hit is usually 2–3 simultaneous sounds occupying different frequency ranges (a high transient crack, a low thump for weight, optionally an environmental tail); randomize pitch ±5-10% to avoid the "machine gun" repetition-fatigue effect.

**Coyote time** (named for Wile E. Coyote) grants a jump input for ~0.1–0.2s after walking off a ledge; **input/jump buffering** is the mirror — remembering a slightly-early press and executing it once the landing condition is met. Both share a philosophy: never punish the player for being slightly early or late.

**HUD/UI**: **screen-space UI** (health bar, score) is fixed to the viewport, unaffected by camera movement, rendered in a separate layer/canvas above the world. **World-space UI** (floating damage numbers, enemy health bars) is anchored to world positions and moves with the camera. **Anchoring** (relative 0–1 edge/corner positions, not hardcoded pixels) keeps HUD elements correctly placed across resolutions. A health bar that snaps instantly feels flat — **lagging/ghost fill** (a translucent second layer chasing the real value over 0.5–1s) or a simple tween-to-new-value with ease-out communicates loss (or elastic overshoot for healing) much more satisfyingly.

**Accessibility**: never rely on color alone (pair red health with shape/motion cues); provide a "Reduce Shake" toggle that scales shake to near-zero without removing other feedback; ensure sufficient contrast and readable fonts.

**Prove it:** Implement a damage moment combining a particle burst, a 3-frame hit-stop, screen shake, a tweened squash-and-stretch, a sound effect, and a HUD health bar that animates down. Verify by watching it fire 10–20 times: does it feel like a punch, not a touch? Is it legible with shake disabled?

---

## Level 9 · [Expert] Structuring a 2D Game

**Concept cluster:** scene/state systems and scene stacks; game state machine; OOP inheritance vs. composition vs. ECS; event buses/message systems; data-driven design with external config; asset pipeline and async loading; save/load via serialization; object pooling; sprite batching/draw-call reduction; frustum culling; profiling basics; separating simulation from presentation.

**Teaching:** Every prototype starts as one giant update loop with shared global state — fast to build, catastrophic to grow. The skill at this level is recognizing when structure has been earned and applying it without a full rewrite.

A **scene** (self-contained unit: main menu, gameplay, pause) owns its own `enter()/update()/draw()/exit()` lifecycle and knows nothing about other scenes' internals. A **scene stack** is more powerful than simple switching: `push` layers a new scene on top (pause menu over gameplay — the scene beneath isn't torn down, so resuming is exact), `pop` removes the top, `replace` (pop+push) is for level-to-level transitions where you don't want the old scene lingering underneath. The key discipline: **scenes never reach into each other directly** — they communicate through events.

Within a scene, individual entities often need finer state management via a **finite state machine (FSM)**: a fixed set of named states, explicit transition conditions, and enter/update/exit hooks per state. This beats a pile of boolean flags (`is_alerted`, `is_chasing`) which inevitably reach mutually-impossible combinations. When FSMs get too complex, the escalation path is a **Behavior Tree** or a **pushdown automaton** (stack-based FSM allowing "return to previous state").

**Inheritance hierarchies** (`GameObject → Actor → Character → Enemy → Boss`) feel natural at first but break down combinatorially — you can't cleanly express "flying AND boss AND melee" without duplication or awkward multiple inheritance. **Composition** solves this: an entity is a container of independently-attachable components (`MovementComponent`, `HealthComponent`, `SpriteComponent`) rather than a subclass — Unity's `MonoBehaviour` and Godot's node system are composition-flavored. **ECS (Entity-Component-System)** goes further: entities are bare IDs, components are pure data structs stored contiguously in typed arrays, and systems are functions iterating over entities with matching component sets — this cache-coherent layout massively outperforms OOP trees at high entity counts (bullet hell, city sims). Rule of thumb: **start with composition, graduate to ECS only when profiling confirms an entity-iteration bottleneck, never use deep inheritance.**

```mermaid
classDiagram
    class GameObject
    class Actor
    class Character
    class Enemy
    class Boss
    GameObject <|-- Actor
    Actor <|-- Character
    Character <|-- Enemy
    Enemy <|-- Boss

    class Entity
    class MovementComponent
    class HealthComponent
    class SpriteComponent
    Entity o-- MovementComponent
    Entity o-- HealthComponent
    Entity o-- SpriteComponent
```
**A deep inheritance chain can't express "flying AND boss AND melee" without duplication; composition attaches only the parts an entity needs.**

**Event systems / message buses** decouple producers from consumers: the player emits `"player_health_changed"` without knowing who's listening; the HUD subscribes without holding a direct player reference. Godot implements this as first-class **Signals**. The critical discipline: always **unsubscribe on cleanup** (pair every `subscribe` in `enter()` with `unsubscribe` in `exit()`), and don't over-use events — direct calls are fine for tightly, stably related systems.

**Data-driven design** separates behavior (code) from definitions (external JSON/config) — an enemy's speed/health/sprite/drops live in a data file a designer can tune without recompiling; adding a new enemy type becomes a data-only change.

**Save/load (serialization)** converts runtime state to a storable format and back. You serialize the *meaningful delta* from a fresh level load (player position, inventory, which enemies are dead) — not the whole world. Serialize stable IDs, never live object references (a reference is invalid on reload). Always include a `save_version` field and write migration functions from day one — a shape change without versioning breaks every existing save file.

**Object pooling** pre-allocates a fixed set of objects (bullets, particles) at startup, deactivating/reactivating rather than constructing/destroying — this eliminates garbage-collection spikes from high-frequency spawn/despawn (managed runtimes especially: JS, C#, Java). Size the pool from profiled peak concurrent usage × 1.5, and handle exhaustion gracefully (skip + debug warning, never crash).

**Sprite batching**: grouping draw calls that share a texture/state into one GPU command — texture atlases are the tool, since same-texture sprites can batch into a single call; tilemap renderers batch entire chunks similarly. **Culling** skips rendering (and optionally updating) off-screen objects — distinguish **render culling** from **simulation culling** (you may still want off-screen AI running, or you may want to freeze it — an explicit design choice either way).

**Separating simulation from presentation**: the simulation runs at a fixed timestep, knows nothing about rendering; the presentation layer reads simulation state each frame and interpolates. This enables testable logic, deterministic replay, and protects against the classic bug where some systems scale by delta-time and others don't.

**Profiling**: never optimize what you haven't measured. A profiler shows frame time, CPU vs. GPU time, and spikes; sort by **self-time** to find real hotspots. Common 2D culprits: texture-switching draw calls, AI running for off-screen entities, per-frame allocation (visible as GC spikes), and recomputed pathfinding.

**Prove it:** Refactor a growing prototype into discrete scenes with a clean state-machine transition, restructure the entity model around composition (or ECS), implement working save/load of core state, and pool a frequently-spawned object type. Verify: exiting to main menu doesn't leak the previous run's state; save file round-trips faithfully; profiler shows the pool eliminated allocation spikes.

---

## Level 10 · [Master] Engine Tradeoffs and Shipping

**Concept cluster:** engine selection tradeoffs (Unity 2D, Godot 4, Phaser, custom/framework); retained-mode vs. immediate-mode rendering; deterministic fixed-timestep simulation as foundation for replay/rollback netcode; render interpolation between physics states; platform portability (input abstraction, resolution/aspect ratio, touch/mouse/controller); build targets and certification; profiling at scale (overdraw, batching, CPU vs. GPU bound); live-content tooling/hot-reload; scope and cut discipline; accessibility and localization; release pipeline.

**Teaching:** Engine choice is a **risk-management decision**, not a purity contest — every engine is a bet its authors made about what matters most, and you inherit that bet. **Unity 2D** wraps Box2D physics, offers the largest ecosystem/Asset Store, mature mobile and console pipelines — at the cost of editor weight, C# indirection, and a licensing history that changed materially in 2023 (read the current EULA before committing revenue to it). **Godot 4** is MIT-licensed (no runtime fees, ever), 2D-first with a clean node/scene model and GDScript's fast Python-adjacent iteration — at the cost of a smaller third-party ecosystem and indirect (paid third-party) console porting. **Phaser 3** is JavaScript/TypeScript, browser-native, zero-install distribution — at the cost of single-threaded JS performance limits and no native desktop/mobile/console path without wrapper overhead (Electron, Capacitor). **Custom frameworks** (raylib, SDL2, Love2D, MonoGame) give maximal control at maximal time cost — appropriate for deeply constrained targets, exact memory control, or deliberate learning.

**Retained-mode rendering** (Unity's hierarchy, Godot's node tree, Phaser's display list) means you describe a persistent scene graph and the engine decides how/when to draw, batch, and cull — convenient until it makes a bad batching decision at high object counts. **Immediate-mode rendering** (Dear ImGui, raw OpenGL/Vulkan, Love2D's draw loop) issues every draw call fresh each frame — full clarity, full responsibility. Most engines blend both.

The **fixed-timestep loop** is the architecture that makes replay, rollback netcode, and frame-rate-independent smoothness simultaneously possible. Variable-timestep integration (`update(deltaTime)` naively) causes floating-point accumulation to diverge across machines — unacceptable for anything requiring determinism. The fix (Glenn Fiedler's "Fix Your Timestep"): an **accumulator** drains real elapsed time in fixed `FIXED_DT` chunks (`while accumulator >= FIXED_DT: simulateOneStep(); accumulator -= FIXED_DT`), and rendering **interpolates** between the previous and current simulation snapshot using `alpha = accumulator / FIXED_DT`. Clamp real delta to a max (~250ms) to avoid an "accumulator spiral of death" under heavy load.

**Determinism** (bit-identical output given identical input, on any machine) is required for replay systems, **rollback netcode** (predict inputs, simulate forward, rewind+replay on confirmed input — GGPO-style), and lockstep multiplayer. The enemies of determinism: floating-point arithmetic (not guaranteed identical across platforms/compilers — the practical fix is fixed-point math for the simulation layer), physics engines that aren't cross-platform deterministic by design (Box2D is only deterministic on identical binaries), unseeded/inconsistently-stepped RNGs (wrap your own seedable generator), and non-deterministic iteration order (hash-map randomization). The clean architecture keeps a strict boundary: **simulation layer** at fixed rate, deterministic, no rendering knowledge; **presentation layer** per-frame, interpolates, can be non-deterministic since it's purely visual.

**Platform practicalities**: pick a **virtual/logical resolution** and an explicit aspect-ratio policy (letterbox vs. expand-viewport vs. crop) rather than hardcoding pixels. Use **input abstraction** (named actions like Move/Jump mapped to physical inputs) rather than hardcoding "W key" — this enables remapping, controller support, and accessibility. **Build targets** each carry real ongoing cost: Web (low friction, but filesystem/audio-gesture/texture-size constraints), Desktop (macOS notarization requires a paid Apple cert), Mobile (iOS requires paid dev program + Xcode + review latency; Android is lower-friction but fragmented), Console (months-long certification, dev kits, typically handled by specialists — not a first-game target).

**Profiling at scale**: first determine CPU-bound vs. GPU-bound (fixing GPU overdraw when you're CPU-bound accomplishes nothing). **Overdraw** (drawing the same pixel multiple times via stacked transparency) costs fill-rate — mitigate via front-to-back sorting, restrained particle counts, atlasing. **Batching** and **GPU instancing** reduce draw-call CPU overhead when drawing many copies of similar geometry.

**Scope and cut discipline**: most unshipped games fail from scope creep, not technical failure. Use **MoSCoW** (Must/Should/Could/Won't have this version) and review it every milestone, moving items to Won't Have aggressively. A **vertical slice** (a complete, polished, representative slice) is a better milestone than "50% done" — it confronts every system at once and tells you early whether the core loop is fun. Define ship criteria (must-have features, target platforms, a performance floor, a content minimum, a quality bar) *before* writing code, and ship when the list is satisfied — not when it feels perfect.

**Accessibility** (colorblind modes, remappable controls, subtitle/caption systems, adjustable difficulty) and **localization** (externalized string tables, text-expansion-tolerant UI, right-to-left layout support) are layered options, not full redesigns, and cost little if planned from day one. The **release pipeline** (automated builds, semantic versioning, Steam/itch.io/app-store submission processes, changelogs) turns shipping from a one-time event into a repeatable process.

**Prove it:** Given a concrete game concept, team size, and target platforms, produce a written engine-selection justification with explicit tradeoffs for at least two options, and design a fixed-timestep-with-render-interpolation game loop architecture suitable for deterministic replay or rollback netcode, explaining what constraints that places on the simulation code.

---

## Glossary

**AABB (Axis-Aligned Bounding Box)** — A never-rotating rectangle collider; overlap tests are four comparisons, the cheapest practical shape.
**Acceleration** — Rate of change of velocity over time; lets movement ramp rather than snap.
**Alpha transparency** — Per-pixel opacity (0=invisible, 1=opaque) enabling non-rectangular sprites.
**Anchor point / Pivot** — The point within a sprite's bounds that lands on its position coordinate and around which rotation/scale apply.
**Animation clip** — A named sequence of frame indices, an fps, and a loop mode.
**Animation event/callback** — A trigger fired when animation playback reaches a specific frame.
**Animation state machine** — Maps named states (idle/walk/jump) to clips with transition rules.
**Aspect ratio** — Width:height ratio of a display; mismatches require a letterbox/expand/crop policy.
**Asset pipeline** — The workflow turning raw source files into engine-ready resources.
**Autotiling / Terrain rules** — Automatic selection of the correct tile variant based on neighboring cells, via a bitmask.
**Batching (sprite/draw-call)** — Grouping draw calls sharing a texture/state into one GPU command.
**Blend mode** — The compositing rule for a new pixel over existing ones: Normal, Additive, Multiply, Screen.
**Body types** — Static (never moves), Dynamic/Rigidbody (fully simulated), Kinematic (code-driven velocity, engine resolves overlap).
**Box2D / Chipmunk2D** — Dominant open-source 2D rigid-body physics libraries.
**Broad phase / Narrow phase** — Cheap culling of non-candidate collision pairs, then precise shape tests on survivors.
**Camera** — A world-space rectangle mapped to screen space; `screen_pos = world_pos - camera_pos`.
**Chunking** — Dividing a huge tilemap into independently loadable regions.
**Clear-draw-present** — The canonical render-phase sequence: wipe, draw, swap to display.
**Collision detection / response** — Determining overlap (and its data) vs. deciding what to do about it.
**Composition (over inheritance)** — Building entities from attachable components rather than class hierarchies.
**Coyote time** — Grace window (~100-150ms) after walking off an edge during which a jump still registers.
**Culling** — Skipping render/update work for off-screen objects.
**Data-driven design** — Storing tunable parameters in external files rather than hardcoding them.
**Dead zone** — Screen-space region where the camera (or an input axis) does not react to small movement.
**Delta time (dt)** — Elapsed seconds since the last frame; multiplying movement by it gives frame-rate independence.
**Deterministic simulation** — Identical output given identical input, regardless of platform/timing; required for replay/rollback.
**Draw call** — A GPU render instruction; minimizing count via batching reduces CPU overhead.
**ECS (Entity-Component-System)** — Entities as IDs, components as pure data, systems as processing functions; maximizes cache coherency.
**Event bus / Message bus / Signal** — Publish-subscribe mechanism decoupling producers from consumers.
**Fixed timestep** — Physics/simulation stepping at a constant interval regardless of render rate, via an accumulator.
**FSM (Finite State Machine)** — A fixed set of states with explicit transition rules; an entity is in exactly one at a time.
**Frame** — One full loop cycle: input → update → render.
**Frame-rate independence** — Ensuring behavior is identical regardless of render rate, via delta-time scaling.
**Friction / Damping** — A decay force opposing velocity, often `velocity *= (1 - friction*dt)`.
**Game feel / Juice** — The layered audiovisual/physical feedback that makes interactions feel satisfying.
**Game loop** — The infinite process/update/render cycle at a game's heart.
**Gravity** — Constant downward acceleration applied per physics step.
**Hit-stop / Freeze frame** — Briefly pausing/slowing the game at impact to sell weight.
**Input polling vs. events** — Continuous per-frame state checks vs. one-shot press/release notifications.
**Input buffering** — Remembering a slightly-early input so it still executes once the condition is met.
**Kinematics** — Motion described via position/velocity/acceleration without reference to forces.
**Lerp (linear interpolation)** — `result = a + (b-a)*t`; the basis of smooth camera follow and tweening.
**MTV (Minimum Translation Vector)** — The shortest push needed to separate two overlapping shapes.
**Normalization** — Scaling a vector to length 1.0, used to prevent faster diagonal movement.
**Object pooling** — Pre-allocating and reusing objects to avoid garbage-collection spikes.
**Overdraw** — The GPU redrawing the same pixel multiple times in one frame; a common 2D bottleneck.
**Parallax scrolling** — Multiple background layers scrolling at different scroll factors to fake depth.
**Particle system** — A simulation of many short-lived, independently parameterized sprites spawned by an emitter.
**Pixel-perfect rendering / Integer scaling** — Scaling by whole-number factors only, to avoid shimmer in pixel art.
**Rollback netcode** — Predicting inputs, simulating forward, and rewinding/replaying on confirmed input; requires determinism.
**Save/load (serialization)** — Converting runtime state to a storable format and back, using stable IDs and versioning.
**Scene / Scene stack** — A self-contained game mode with its own lifecycle; a stack allows layering (pause over gameplay).
**Screen shake** — Camera displacement communicating impact, ideally trauma-based and noise-driven.
**Squash and stretch** — Compressing along the impact axis, elongating along the travel axis, to imply mass.
**Swept collision / Tunneling** — Testing an object's swept path to prevent it passing through thin walls in one frame.
**Texture atlas / Sprite sheet** — One image packing many frames/sprites to minimize texture switches.
**Tilemap / Tileset** — A 2D array of tile IDs referencing a grid-sliced source image.
**Time accumulator** — A timer draining elapsed time in fixed chunks to drive frame-rate-independent animation/physics.
**Transform** — Position + rotation + scale describing an object's placement.
**Trigger / Sensor** — A collider that detects overlap without blocking movement.
**Tween / Easing curve** — Interpolating a value over time with a shaping curve (ease-in/out, elastic, bounce).
**Velocity** — Rate of change of position; in world-units per second for frame-rate-independent movement.
**World space vs. screen space** — Global game coordinates vs. the display's own coordinate system.
**Y-down convention** — Screen/game coordinate systems where y increases downward, opposite of school-math Cartesian space.
