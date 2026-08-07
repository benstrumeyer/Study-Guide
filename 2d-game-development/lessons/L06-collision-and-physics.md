# L06 — What Happens When Things Touch

> **Collision is a promise the game makes to the player**: when two things overlap, the world has to decide what that means.

**Tier:** Intermediate  ·  **Lesson handle:** Implement axis-aligned box collision so the player stops at solid tiles, plus a trigger zone that fires an event on overlap without blocking movement.

---

## Intuition

Picture a crowded subway car. Two people walk toward each other from opposite ends. If they are strangers with good manners, they step aside — they detect each other, then respond by changing course. That two-part sequence — noticing, then reacting — is the entire architecture of collision in games.

Now imagine one of those people is a ghost riding the same train. They walk through everyone without reacting. The detection still happens (the game still asks "do these two objects overlap?"), but the response is different: nothing blocks, nothing deflects. Maybe a little bell rings because the ghost crossed an invisible checkpoint. That checkpoint is a **trigger** or **sensor** — it detects without responding with force.

Everything in this lesson is a variation on that same two-step: detect, then respond. The interesting engineering is in how you make that fast enough to run sixty times per second for hundreds of objects, and how you make the response feel right so the player never gets stuck in a wall or falls through a floor.

---

## What's Actually Happening

### The Two Steps: Detection and Response

Game collision is cleanly divided into two problems that you should keep mentally separate:

**Collision detection** answers a boolean question: do these two shapes currently overlap, and if so, by how much and in which direction? It produces data — a position, a normal vector, a penetration depth.

**Collision response** uses that data to decide what to do about it: push the objects apart, apply forces, play a sound, trigger a cutscene, end the level. Detection is math. Response is game design.

Beginners often mash them together, which causes spaghetti. Keep them separate and your physics code will stay clean.

---

### Shape Primitives: AABB and Circle

Nearly all 2D collision uses two primitive shapes or combinations of them.

**AABB — Axis-Aligned Bounding Box** is a rectangle whose sides are always parallel to the world X and Y axes. "Axis-aligned" is the key constraint: it never rotates. This sounds limiting but it is a superpower. Testing whether two AABBs overlap is four comparisons and a couple of subtractions — about as fast as collision math gets. The vast majority of platformer tiles, character hitboxes, and UI hit-areas are AABBs.

An AABB is fully described by two numbers per axis: a minimum and a maximum, or equivalently a center position plus half-extents. In code you might see it as `(x, y, width, height)` or `(minX, minY, maxX, maxY)` — same thing, different bookkeeping convenience.

**Circle colliders** are described by a center point and a radius. Circle-vs-circle overlap is the single cheapest test in 2D: compute the distance between centers, compare it to the sum of radii. No expensive square root required if you compare squared distances. Circle colliders are great for projectiles, explosions, and any roughly round object. They also rotate for free because a circle looks the same from every angle.

**OBB — Oriented Bounding Box** adds rotation back to rectangles. Testing OBB overlap uses the Separating Axis Theorem (SAT), which is more expensive and more complex. You mostly reach for OBBs when objects physically rotate — a spinning log, a falling crate. For most platformer work, AABBs are sufficient.

---

### The Overlap Test in Detail

Two AABBs overlap if and only if they overlap on **both** axes simultaneously. On a single axis, two intervals `[aMin, aMax]` and `[bMin, bMax]` overlap when `aMin < bMax` and `bMin < aMax`. Flip either condition and they are separated.

```
-- Pseudocode: AABB overlap test
function aabb_overlap(a, b):
    if a.maxX <= b.minX: return false   -- a is to the left of b
    if b.maxX <= a.minX: return false   -- b is to the left of a
    if a.maxY <= b.minY: return false   -- a is above b (in screen coords)
    if b.maxY <= a.minY: return false   -- b is above a
    return true
```

Four comparisons. That is your inner loop for the entire physics pass.

For circles:

```
-- Pseudocode: circle overlap test
function circles_overlap(c1, c2):
    dx = c1.x - c2.x
    dy = c1.y - c2.y
    dist_sq = dx*dx + dy*dy
    radii_sum = c1.radius + c2.radius
    return dist_sq < radii_sum * radii_sum
```

No square root needed — you compare squared quantities throughout.

---

### Broad Phase vs. Narrow Phase

If your game has 500 objects, naively testing every pair is 500 × 499 / 2 ≈ 125,000 tests per frame. At 60 fps that is 7.5 million overlap tests per second — for a simple game this is fine, but it scales with the square of object count, which becomes a problem fast.

The industry solution is a two-phase pipeline:

**Broad phase** quickly eliminates pairs that are obviously not touching. Common approaches:
- **Spatial hash / grid**: divide the world into a grid of cells. Each object registers in the cells it overlaps. You only test objects in the same cell. For a tile-based game this is almost free — you just check the tiles surrounding the player.
- **Sweep and prune (SAP)**: sort objects by their left edge along one axis, then scan for overlaps. Very cache-friendly.
- **Bounding volume hierarchies (BVH)**: a tree structure that lets you cull entire branches. Used in more complex engines.

**Narrow phase** runs the precise shape test on the surviving candidate pairs from the broad phase.

```mermaid
flowchart TD
    A["All object pairs (N objects)"] --> B["Broad phase\nspatial hash / SAP / BVH"]
    B --> C["Candidate pairs\n(cheap culling)"]
    C --> D["Narrow phase\nprecise AABB / circle / SAT test"]
    D --> E["Confirmed overlaps"]
    E --> F["Collision response"]
```

**The broad phase's only job is to cheaply throw out pairs that obviously aren't touching, so the expensive narrow-phase math only runs on the few pairs that might actually collide.**

For a tile-based game at beginner-to-intermediate level you almost never need to think about broad phase explicitly — checking "which tiles are near the player" is already a spatial hash, just an obvious one. Build your tile collision by querying the few tiles in a small neighborhood of the player. Problem solved without a general spatial structure.

---

### Penetration Depth and the Collision Normal

When an overlap test says "yes, these two objects are inside each other," you need two more pieces of information to push them apart:

- **Penetration depth**: how far are they overlapping? This is the minimum distance you'd need to move them to separate them.
- **Collision normal**: in which direction should you push? Convention is a unit vector pointing from one object toward the other (or from the contact surface outward).

For two AABBs, you compute overlap on each axis and pick the axis with the **smallest overlap** — that's the minimum translation direction, and the overlap amount on that axis is the penetration depth. This is called the Minimum Translation Vector (MTV).

```
-- Pseudocode: MTV for two AABBs
function aabb_mtv(a, b):
    overlapX = min(a.maxX, b.maxX) - max(a.minX, b.minX)
    overlapY = min(a.maxY, b.maxY) - max(a.minY, b.minY)

    if overlapX < overlapY:
        -- Separate along X
        if a.centerX < b.centerX:
            return normal=(-1,0), depth=overlapX
        else:
            return normal=(1,0), depth=overlapX
    else:
        -- Separate along Y
        if a.centerY < b.centerY:
            return normal=(0,-1), depth=overlapY
        else:
            return normal=(0,1), depth=overlapY
```

This is the core of positional resolution for tile-based platformers.

---

### Collision Response: Positional Resolution vs. Impulse-Based

Once you know the MTV, you have two broad families of response:

**Positional resolution (projection)**: directly move the objects apart by the penetration depth along the normal. Simple, stable, predictable. This is what you want for a tile-based platformer. You move the player out of the wall, cancel the velocity component into the wall, and done.

**Impulse-based response**: compute how the collision changes the velocity of each object based on their masses, velocities, and material properties (coefficient of restitution for bounciness, friction for tangential slowing). This is what rigid body physics engines do. It preserves momentum and produces realistic-feeling reactions. The downside is more complexity and potential for instability if you get the math wrong.

For a player stopping at a solid wall, positional resolution is almost always the right choice. For a pinball bouncing between bumpers, impulse-based is better. Most games mix both depending on the object type.

---

### Swept Collision and Tunneling

Here is the nasty surprise that bites almost every beginner eventually: if an object moves fast enough in a single frame, it can pass completely through a thin wall without the overlap test ever returning true. At frame N the object is on the left of the wall; at frame N+1 it is on the right. It was never inside the wall.

This is called **tunneling**, and it is why bullets in naive implementations pass through walls.

The fix is **swept collision** (also called **continuous collision detection** or CCD). Instead of testing where the object is, you test the *path* the object swept through during the frame — a shape swept along its velocity vector. For a circle moving along a line, the swept shape is a capsule (rectangle capped with semicircles). For an AABB, the swept shape is a larger AABB or a more complex shape.

The classic simplification for tile-based games: limit your object's maximum speed per frame to less than the width of the thinnest wall (usually one tile). If your tile is 16 pixels wide and your player moves at most 8 pixels per frame, tunneling is impossible by construction. This is why many platformers cap object velocity and why it is a valid engineering decision rather than a lazy hack.

For projectiles that genuinely need to move fast, you cast a ray or a swept shape from the starting position to the ending position and find the first intersection. Most engines expose this as a `raycast` or `shapecast` API.

---

### Fixed Timestep for Physics

Your game loop can run at variable speed — frame time fluctuates with GPU load, OS interrupts, etc. If you run physics at variable timestep, your simulation becomes non-deterministic. A character falls faster on a slow machine. Springs oscillate differently at 30 fps vs 144 fps. This is bad.

The solution is a **fixed timestep** for physics. Common pattern:

```
-- Pseudocode: fixed timestep loop
FIXED_DT = 1/60   -- simulate at 60 Hz
accumulator = 0

each game loop frame:
    frame_time = time_since_last_frame()
    accumulator += frame_time

    while accumulator >= FIXED_DT:
        physics_step(FIXED_DT)
        accumulator -= FIXED_DT

    interpolation_alpha = accumulator / FIXED_DT
    render(interpolation_alpha)  -- render between last and current state
```

The physics always advances in fixed 1/60 second chunks. If a frame took 50 ms, physics runs three steps. If it took 10 ms, physics runs zero or one. The render pass interpolates between the previous and current physics state to avoid visible judder.

This is the de facto standard. Unity's `FixedUpdate`, Godot's `_physics_process`, and every professional physics library use it.

---

### Body Types: Rigidbody, Static, and Kinematic

Physics engines distinguish three categories of body:

**Static bodies** never move. They have infinite mass. Walls, floors, and tiles are static. The engine doesn't simulate forces on them — they just exist and block things. Efficient because the engine can preprocess them.

**Dynamic (rigidbody) bodies** are fully simulated. The engine applies gravity, accumulates forces, integrates velocity, and resolves collisions by adjusting position and velocity. Crates, barrels, coins — anything that should tumble around naturally.

**Kinematic bodies** are a middle ground. They move, but the engine does not apply forces to them — *you* control their velocity directly (typically by setting it in code). However, they push dynamic bodies and the engine does handle overlap resolution. Player characters are almost always kinematic. A moving platform is kinematic. The reason: physics-simulated players feel mushy and unpredictable. You want total control over player movement while still getting proper collision response.

In Unity 2D: `Rigidbody2D` with `bodyType` set to `Static`, `Dynamic`, or `Kinematic`. In Godot 4: `StaticBody2D`, `RigidBody2D`, `CharacterBody2D` (the modern kinematic). In Phaser with Matter.js: you set `isStatic: true` on static fixtures and control player bodies directly.

| Body type | Moves? | Forces applied by engine? | Who sets velocity | Typical use |
|---|---|---|---|---|
| Static | No | No | N/A | Walls, floors, tiles |
| Dynamic (rigidbody) | Yes | Yes (gravity, forces, collisions) | Engine | Crates, barrels, coins |
| Kinematic | Yes | No | Your code | Player character, moving platform |

**Static bodies never move, dynamic bodies are fully simulated, and kinematic bodies move under your direct control while still colliding correctly — which is why players are almost always kinematic.**

---

### Gravity

Gravity in a 2D game is just a constant downward acceleration applied every physics step.

```
-- Pseudocode: applying gravity
each physics_step(dt):
    if body.is_dynamic or body.is_kinematic_with_gravity:
        body.velocity.y += GRAVITY * dt
    body.position += body.velocity * dt
    resolve_collisions(body)
```

`GRAVITY` is typically around 9.8 m/s² in physics-unit games, but most pixel-art games tune it by feel — a value that makes jumps feel snappy and not floaty. The unit doesn't matter as long as it's consistent.

A common trick: increase gravity multiplier when the player is falling (past the apex of a jump) to make the fall snappier without changing how high the jump goes. This is called **asymmetric gravity** and is used in most modern platformers.

---

### Triggers / Sensors vs. Solid Colliders

A **trigger** (Godot/Unity terminology) or **sensor** (Box2D terminology) is a collider that participates in overlap detection but generates zero collision response. Objects pass through freely. What you get instead is a callback or event: "these two things are overlapping."

Use cases: checkpoints, damage zones, dialogue triggers, pickup radii, line-of-sight areas, boss arenas, audio zones.

The implementation is usually a boolean flag on the collider: `is_trigger = true` or `sensor = true`. The physics engine still tracks overlaps but skips the separation step.

In Godot: `Area2D` with a `CollisionShape2D` child. You connect the `body_entered` signal. In Unity 2D: add a `Collider2D`, check "Is Trigger", connect `OnTriggerEnter2D`. In Phaser/Matter: set `isSensor: true` on the body and listen for the `collisionstart` event filtered by body pair.

```mermaid
stateDiagram-v2
    [*] --> Inactive
    Inactive --> Active: overlap begins\non_enter() fires
    Active --> Active: still overlapping\n(no event)
    Active --> Inactive: overlap ends\non_exit() fires
```

**A trigger's `was_active` flag turns every-frame overlap checks into a clean one-shot enter/exit event instead of firing 60 times a second.**

---

### Physics Engines and Engine Layers

You rarely write physics from scratch. The landscape:

**Box2D** is the dominant open-source 2D rigid-body physics library, written by Erin Catto. It has been the backbone of Unity 2D physics, Cocos2d, and many others. Version 3 (2024) was a major rewrite with improved performance and stability. The API gives you bodies, fixtures (shapes attached to bodies), and a world that steps forward in time.

**Chipmunk2D** is the other major contender — lighter weight than Box2D, good C API, historically popular on mobile and in Cocos2d-x.

**Engine wrappers** sit on top of these:
- **Unity 2D Physics** wraps Box2D (v2.x historically, transitioning to newer). You interact through `Rigidbody2D`, `Collider2D`, `Physics2D.Raycast`, etc.
- **Godot Physics (2D)** is Godot's own engine, designed to integrate tightly with the node system. It is not Box2D, and it intentionally trades some simulation fidelity for predictability and ease of use with kinematic characters.
- **Phaser — Arcade Physics** is a simplified, AABB-only physics system with no rotation. It is extremely fast and beginner-friendly. Great for tile-based platformers.
- **Phaser — Matter.js** is a full rigid-body physics integration. More capability, more complexity. Use it when you need rotation, joints, or complex shapes.

**When to roll your own**: for simple tile-based platformers, a custom AABB resolver is often better than plugging in a full physics engine. It is deterministic, debuggable, and tunable. Many shipped indie platformers (Celeste is the famous example) use hand-rolled collision rather than a library. The moment you need joints, realistic stacking, or complex polygon shapes, a library pays for itself. Use the engine's built-in physics when you're in Unity or Godot — the integration is so deep that fighting it is rarely worth it.

---

## The Workflow (copy this)

This is a general procedure for adding AABB tile collision to a game that already has a tilemap (from L05):

**1. Define your tile data**
Mark each tile type as solid or not. The simplest approach: a set or array of "solid tile IDs." A dictionary works well: `SOLID_TILES = {1, 5, 7, ...}`.

**2. Give the player an AABB**
Store `player.x, player.y, player.width, player.height`. Convention: `x, y` is the top-left corner, or the center — pick one and be consistent everywhere. Center is usually easier for collision math.

**3. Apply movement and gravity first, then resolve**
Each physics step:
- Apply gravity to `player.velocity.y`
- Compute candidate new position: `newX = player.x + player.velocity.x * dt`, `newY = player.y + player.velocity.y * dt`
- Do NOT move the player yet — compute the candidate position first

**4. Broad phase: find nearby solid tiles**
Convert the player's candidate bounding box to tile coordinates and enumerate tiles in that rectangle. Only check those tiles. For a 16×16 tile grid, the player touches at most 4 tiles at any moment — this is trivially fast.

```
-- Pseudocode: enumerate candidate tiles
tileMinX = floor((player.left) / TILE_SIZE)
tileMaxX = floor((player.right) / TILE_SIZE)
tileMinY = floor((player.top) / TILE_SIZE)
tileMaxY = floor((player.bottom) / TILE_SIZE)

for ty in tileMinY..tileMaxY:
    for tx in tileMinX..tileMaxX:
        tile = tilemap.get(tx, ty)
        if tile is solid:
            resolve_collision(player, tile_aabb(tx, ty))
```

**5. Resolve X and Y separately**
This is a critical implementation detail. Move the player along X first, resolve all X collisions. Then move along Y, resolve all Y collisions. If you move in both axes simultaneously and resolve at once, you get corner-catching artifacts where the player sticks to wall corners unexpectedly.

```
-- Pseudocode: separated axis resolution
player.x += player.velocity.x * dt
for each solid tile overlapping player:
    mtv = aabb_mtv(player, tile)
    if mtv.normal is horizontal:
        player.x += mtv.depth * mtv.normal.x
        player.velocity.x = 0

player.y += player.velocity.y * dt
for each solid tile overlapping player:
    mtv = aabb_mtv(player, tile)
    if mtv.normal is vertical:
        player.y += mtv.depth * mtv.normal.y
        player.velocity.y = 0
        if mtv.normal.y < 0: player.on_ground = true
```

**6. Track ground state**
When you resolve a downward collision (normal pointing up, i.e. `normal.y == -1`), set `player.on_ground = true`. Reset it to `false` at the start of each physics step. This gives you a reliable "is grounded" flag for jump logic.

**7. Add the trigger zone**
A trigger is just an AABB you test for overlap but do NOT call the resolution step on. If it overlaps, fire your event.

```
-- Pseudocode: trigger check
function check_triggers(player):
    for each trigger in trigger_list:
        if aabb_overlap(player, trigger):
            if not trigger.was_active:
                trigger.on_enter(player)
                trigger.was_active = true
        else:
            if trigger.was_active:
                trigger.on_exit(player)
                trigger.was_active = false
```

The `was_active` flag turns "overlapping this frame" into proper enter/stay/exit events.

---

## Produce the Artifact

Here is how to verify you have delivered the lesson handle:

**Part A — Solid tile collision**

1. Set up a small test level with at least: a floor of solid tiles, a one-tile-wide wall, and a gap the player can fall into and land at the bottom.
2. Run the game. Confirm:
   - Player lands on the floor and does not sink through it.
   - Player slides along the wall instead of getting stuck.
   - Player falls correctly into the gap and lands at the lower floor.
   - Player can walk to the edge of a tile and stop (no sliding off into the air when standing at an edge — this comes from the ground detection flag keeping velocity.y from accumulating while grounded).
3. Edge test: push the player into a corner formed by two solid tiles. The player should settle cleanly into the corner, not jitter or get launched.
4. Speed test: temporarily set player speed very high. At some point you may see tunneling through thin walls. Note the threshold. Add a velocity cap (`velocity = min(velocity, MAX_SPEED)`) to prevent it.

**Part B — Trigger zone**

1. Place a rectangular trigger zone in your test level that the player can walk through.
2. Wire up a simple callback: when the player enters the zone, print "ENTERED ZONE" to the console. When the player leaves, print "LEFT ZONE."
3. Verify:
   - The message fires exactly once on entry, not every frame.
   - Movement is not impeded at all — the player walks through freely.
   - The exit message fires when the player leaves.
4. Optional stretch: make the trigger zone visible in a debug mode (draw a semi-transparent rectangle) and invisible in release mode.

If both parts work, you own the lesson handle. You understand the full detect-then-respond pipeline.

---

## Pitfalls

**1. Resolving combined X+Y movement at once instead of separately.**
The player slides into a corner and gets stuck, or teleports unexpectedly when hitting a corner diagonally.
*Fix:* Always resolve X-axis collisions completely, then resolve Y-axis collisions separately in a second pass. This is the standard solution for tile-based platformers and eliminates corner artifacts.

**2. Forgetting to reset `on_ground` each frame.**
The player floats briefly after walking off a ledge because `on_ground` is still true from the previous frame.
*Fix:* Set `on_ground = false` at the very start of each physics step, before any collision is resolved. Only the current frame's resolution sets it back to true.

**3. Accumulating velocity.y while grounded.**
After standing on the floor for a few seconds, velocity.y has built up to a large negative number. When the player walks off a ledge, they instantly fall at high speed.
*Fix:* When a downward collision resolves (tile below the player), set `velocity.y = 0` immediately. Grounding zeroes out the downward velocity.

**4. Placing the player origin at the top-left and forgetting to account for size.**
Collision math is done against the origin point only, so the player's sprite visually overlaps tiles that never register as collisions.
*Fix:* Always work with the full AABB (`min` and `max` corners), not just one point. Decide on a consistent convention (center origin or top-left) and apply it uniformly to every AABB operation.

**5. Testing overlaps after the full velocity has been applied rather than per-axis.**
Combining position update and collision resolution in a single pass causes order-dependent bugs.
*Fix:* Structure your step as: integrate X → resolve X → integrate Y → resolve Y. Keep integration and resolution interleaved per axis, not batched.

**6. Making triggers that fire every frame instead of once on entry.**
A trigger prints its message or deals damage 60 times per second instead of once.
*Fix:* Track `was_active` state on each trigger. Fire the event only when the overlap state transitions from false to true (entered) or true to false (exited). This is the standard enter/stay/exit pattern used by all major engines.

**7. Using float equality to detect which axis the collision normal is on.**
`if mtv.normal.x == 1.0` fails due to floating-point representation.
*Fix:* Use a small epsilon (`abs(mtv.normal.x) > 0.5`) or better yet, return an axis enum (`AXIS_X` or `AXIS_Y`) from your MTV function instead of a floating-point normal.

**8. Applying the wrong sign to the MTV.**
The player is pushed through the wall instead of away from it.
*Fix:* Double-check your normal convention. The normal should point from the obstacle toward the player (i.e., the direction you want to push the player). Visualize it: draw a small arrow from the tile surface toward the player's center. That arrow is the normal.

**9. Ignoring tunneling until a bullet goes through a wall in playtesting.**
Hard to diagnose after the fact.
*Fix:* Cap the maximum velocity of any object to less than the minimum solid object size (usually one tile). Establish this cap early as a hard rule in your physics constants.

**10. Coupling physics and rendering in the same timestep.**
Physics runs at variable frame rate, so the simulation behaves differently on fast and slow machines.
*Fix:* Implement the fixed timestep accumulator pattern described above. Physics always steps at a fixed interval; rendering interpolates. This is non-negotiable for anything shipped.

---

## Terms Used

- **AABB (Axis-Aligned Bounding Box)**: a rectangle whose sides are always parallel to the world axes; never rotates; described by minimum and maximum coordinates on each axis.
- **Circle collider**: a collision shape defined by a center point and a radius; the cheapest shape to test.
- **OBB (Oriented Bounding Box)**: a rectangle that can rotate; more expensive than AABB; tested using the Separating Axis Theorem.
- **Collision detection**: the computational process of determining whether two shapes currently overlap and computing the overlap data (normal, depth).
- **Collision response**: the follow-on step that uses detection data to push objects apart, apply forces, or fire game events.
- **Broad phase**: a fast, cheap culling step that eliminates object pairs that are obviously not touching before running precise tests.
- **Narrow phase**: the precise shape-to-shape overlap test run on candidate pairs surviving the broad phase.
- **Penetration depth**: how far two overlapping shapes are currently inside each other; the minimum distance to separate them.
- **Collision normal**: a unit vector pointing in the direction you should push to separate two overlapping objects.
- **MTV (Minimum Translation Vector)**: the shortest vector that moves two overlapping shapes apart; composed of a normal direction and a penetration depth.
- **Swept collision / CCD (Continuous Collision Detection)**: testing the path an object sweeps through during a frame rather than just its position at frame end; prevents tunneling.
- **Tunneling**: when a fast-moving object passes completely through a thin obstacle in one frame, missing all overlap tests.
- **Fixed timestep**: a physics integration pattern where the simulation always advances in constant-size time chunks, independent of rendering frame rate.
- **Static body**: a physics body that never moves and has infinite effective mass; walls and floors.
- **Dynamic (rigidbody) body**: a physics body fully simulated by the engine; forces, gravity, and collisions all affect its velocity and position.
- **Kinematic body**: a physics body whose velocity is set directly by code; the engine handles overlap resolution but not force integration; standard for player characters.
- **Gravity**: a constant downward acceleration applied each physics step; tuned by feel in most 2D games.
- **Trigger / Sensor**: a collider that detects overlaps but generates no collision response; passes through freely and fires an event.
- **Positional resolution (projection)**: a collision response that directly moves objects apart by the penetration depth; simple and stable.
- **Impulse-based response**: a collision response that adjusts object velocities based on mass, restitution, and friction; more physically realistic.
- **Box2D**: the dominant open-source 2D rigid-body physics library by Erin Catto; underlies Unity 2D physics and others.
- **Chipmunk2D**: a lightweight alternative to Box2D, popular on mobile and in older frameworks.
- **Arcade Physics (Phaser)**: a simplified, AABB-only physics layer in Phaser; very fast and beginner-friendly.
- **Matter.js (Phaser)**: a full rigid-body physics integration in Phaser; supports rotation, joints, and arbitrary polygons.
- **Separating Axis Theorem (SAT)**: a general algorithm for testing convex shape overlap by checking if any axis exists along which the shapes do not overlap; used for OBBs and polygons.
- **`on_ground` flag**: a boolean reset each frame and set when downward collision is resolved; used to gate jump logic.
- **Asymmetric gravity**: applying a larger gravity multiplier during the falling phase of a jump than during the rising phase; makes platformer jumps feel snappier.

---

## Going Deeper

**Before moving to the next rung, practice these:**

- Build the two-part artifact (solid tile collision + trigger zone) from scratch in whatever engine or language you are using. Do not copy-paste from a tutorial; write the MTV and resolution functions yourself. The act of debugging the wrong-sign normal or the stuck-in-corner issue is irreplaceable.
- Add a one-way platform: a tile the player can jump up through but land on from above. The trick is to only resolve the collision when the player is moving downward and the player's bottom edge was above the tile's top edge at the start of the frame. Implement this as an extension of your solid collision system.
- Add a simple moving platform using a kinematic body. Ride it. Notice any issues with the player sliding off — research "platform riding" techniques (giving the player the platform's velocity delta when grounded on it).
- If you are in Phaser, compare Arcade Physics to Matter.js for the same scene. Note the difference in complexity and stability.
- Read Erin Catto's GDC slides on Box2D and rigid-body physics — they are freely available and written for game developers, not physicists. Even if you never write your own physics engine, understanding the constraints solver gives you better intuition for tuning engine parameters.
- Experiment with gravity multipliers. Write two constants: `GRAVITY_RISE` and `GRAVITY_FALL`, apply them based on `velocity.y` sign, and feel the difference in jump arc. This is a design skill as much as a technical one.

**Bridge to L07 — Cameras and Parallax:**

You now have a player who moves through a tiled world and is stopped by solid geometry, activates triggers when crossing zones, and obeys physics. The world exists — but the camera is probably just locked to the player, which means the player always appears in the center of the screen and the world scrolls rigidly with them. That works for a prototype, but it is not how shipped games feel. The next lesson is about making the camera itself a designed object: how it follows the player with lag and deadzones, how it stays within world bounds, how background layers scroll at different speeds to create the illusion of depth, and how camera cuts and zones tell the player where to look. Everything in L07 assumes the physics foundation you have now — the camera reads the player position that your collision system produces. A player who tunnels through floors or jitters due to a variable timestep will produce a jittering camera. Fix the physics now and the camera work is clean.

---

*L06 of 10 — 2D Game Development: Sprites, Tiles, and Physics in a Plane*
