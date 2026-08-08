# L09 — Kinematic Controllers, Collide-and-Slide, and Choosing Engine Physics vs Rolling Your Own

> **The dirty secret of game movement**: almost no video game character actually obeys the laws of physics — and that's exactly why they feel good.

**Tier:** Expert  ·  **Lesson handle:** Build a collide-and-slide kinematic character controller that walks into walls without sticking, climbs slopes up to a limit, steps over small ledges, and snaps to the ground — and write a short, defensible rule for when you'd reach for engine physics instead of custom code.

---

## Intuition

Imagine two very different ways to move a shopping cart through a supermarket.

The first way: you release the cart at the top of an aisle, and it rolls wherever physics takes it — bumping off shelves, spinning when it clips a corner, picking up speed on the slope near the dairy section, careening into a display of soup cans. This is a **rigid body**. It is subject to forces, angular momentum, friction coefficients, and restitution. The cart does what the math says. It is often spectacular and occasionally catastrophic.

The second way: you grip the cart firmly, push it exactly where you intend, steer around obstacles, and if you hit a shelf, you slide along it rather than bouncing off wildly. You decide how fast it goes. You decide when it stops. You are a **kinematic character controller**. You fake the physics just enough to feel believable, but you are fundamentally in control.

Almost every platformer, shooter, and action game in history uses the second approach for player movement. Mario doesn't actually obey Newtonian friction — he decelerates at a rate tuned to feel satisfying. Master Chief doesn't bounce when he walks into a wall — he just stops lateral movement while keeping forward momentum. Kratos doesn't tip over when hit by a small pebble — his capsule slides through it cleanly.

The reason for this is simple: **real physics is unpredictable, and games need predictable, responsive, tunable movement.** A rigid body player can get knocked sideways by debris, can tip over, can clip through the floor at high speeds, can jitter when resting on geometry. Any one of those makes a game feel broken. A kinematic controller sidesteps these problems by treating the player as a query machine rather than a physics object: "here is where I want to go — what geometry is in the way?"

This lesson teaches you the theory and practice of kinematic character controllers. By the end, you'll understand collide-and-slide from first principles, know which engine features correspond to which implementation choices, and have a clear framework for deciding when to trust a mature physics library versus when to write your own.

---

## What's Actually Happening

### Dynamic Rigid Bodies vs Kinematic Bodies: The Core Distinction

In a physics simulation, every simulated object has a **simulation type**. The mainstream types are:

- **Dynamic (or "full physics")**: The solver applies forces and torques, integrates velocity, resolves collisions by computing impulses, and moves the object. The object can be pushed, can spin, can fall over. You influence it with forces and impulses, not by setting its position directly.

- **Kinematic**: The object exists in the physics world and generates collision contacts with dynamic objects, but it is not subject to forces from the solver. You move it by setting its velocity or position directly each frame. The physics engine still reports what it would hit, but it doesn't decide where the object goes.

- **Static**: Never moves. Used for level geometry.

The key insight is that a kinematic body is an **authority** over its own position. It says "I am going here" and the world responds. A dynamic body is a **participant** — it makes requests through forces, and the solver arbitrates. This distinction is the entire reason kinematic controllers feel better for player movement: you are never at the mercy of a solver that might decide a staircase edge should bounce you backward.

But this means you have to implement collision response yourself. The solver won't push you out of walls. It won't smooth your path around corners. You have to query the world, find what's in the way, and navigate around it. That algorithm is called **collide-and-slide**.

### Collide-and-Slide: The Algorithm

Collide-and-slide is the kinematic controller's answer to "how do I move through space without clipping through geometry?"

Here is the core loop in plain English:

1. You have a desired velocity for this frame: `desiredDisplacement = velocity * deltaTime`. This is a vector — a direction and a magnitude.
2. Cast your collider along that vector (a "shapecast" or "swept test"). Find the first thing you would hit.
3. If nothing is hit, move there. Done.
4. If something is hit, move to just before the impact point (stopping a small epsilon before contact to avoid numerical overlap).
5. Now you still have some displacement left — the part you didn't travel yet. Project this remaining displacement onto the surface you just hit. Specifically, remove the component that points into the surface: `remaining = remaining - dot(remaining, surfaceNormal) * surfaceNormal`. This is the "slide" part — you redirect your leftover motion to run along the wall.
6. Repeat from step 2 with the new remaining displacement. Iterate up to some fixed maximum (usually 3–5 iterations) to prevent infinite loops in concave corners.

Why does step 5 work? Because the component of your velocity pointing into the surface is the part that would cause interpenetration. Removing it leaves only the tangential component — the part that slides along the surface. If you walk at a 45-degree angle into a wall and the wall faces you head-on, you'll redirect to move along the wall at a 45-degree angle. If you walk directly into a wall, all your velocity is removed and you stop. If you walk nearly parallel to a wall, almost all velocity is preserved and you glide along it.

**The epsilon gap matters.** Moving exactly to the contact point means your next shapecast starts from a position already touching geometry, which creates degenerate contacts. Always move to `hitFraction - epsilon` to maintain a small separation. A value around `0.001` in world units works for most games.

**Iteration limit matters.** In a concave corner (think: walking into the inside corner where two walls meet), each iteration generates a new surface normal, and the projections can chase each other in circles. After 3–5 iterations, discard any remaining displacement. Players almost never notice, because the remaining displacement after multiple bounces is tiny.

Here is collide-and-slide in pseudocode:

```
function moveAndSlide(startPos, velocity, deltaTime, maxIterations):
    position = startPos
    remaining = velocity * deltaTime

    for i in range(maxIterations):
        if length(remaining) < EPSILON:
            break

        hit = shapeCastCapsule(position, remaining, colliderShape)

        if not hit:
            position += remaining
            break

        # Move to just before the hit
        travelFraction = max(0, hit.fraction - SEPARATION_EPSILON)
        position += remaining * travelFraction

        # Project remaining displacement onto the surface plane
        remainingDistance = length(remaining) * (1.0 - travelFraction)
        remainingDir = normalize(remaining)
        remainingDir = remainingDir - dot(remainingDir, hit.normal) * hit.normal
        remaining = remainingDir * remainingDistance

    return position
```

```mermaid
flowchart TD
    A["remaining = velocity * dt"] --> B{"remaining ≈ 0, or<br/>max iterations reached?"}
    B -->|Yes| G["Stop: return final position"]
    B -->|No| C["Shapecast collider<br/>along remaining"]
    C --> D{"Hit found?"}
    D -->|No| E["Move the full<br/>remaining distance"]
    E --> G
    D -->|Yes| F["Move to hit.fraction - epsilon,<br/>project remaining onto surface"]
    F --> B
```
*Each iteration shortens the remaining displacement until it is exhausted or the loop hits its cap.*

This is the skeleton. The rest of a character controller is all the special cases you add on top.

### Swept Tests: Why Raycasts Aren't Enough

You might wonder: why not just cast a ray and stop there? The problem is **tunneling** — at high speeds, a point can pass completely through thin geometry in a single frame because the ray starts on one side and ends on the other without hitting anything.

A ray only checks your exact center or a single point. But your character has volume. A capsule or box can partially overlap geometry even when the center is fine. The solution is a **shapecast** (also called a sweep test): you move the entire collider shape along a vector and find the first position where it would contact geometry.

Shapecasts are more expensive than raycasts, but they are essential for correctness. A capsule shapecast for a character controller is very well-optimized in mature physics libraries — it's a standard operation. For most game characters, the runtime cost is negligible.

The capsule is almost universally preferred over a box for character colliders. A rounded bottom lets the character slide onto surfaces without catching on sharp edges. A rounded top lets the character squeeze under slightly-too-short overhangs. The constant-radius profile makes the shapecast math well-conditioned and fast. The main exception is when you specifically need a box (blocky robots, vehicles) but even then many studios use capsule approximations.

### Slope Limits

Not every surface should be walkable. A 15-degree ramp is fine. A 70-degree cliff face should not register as "ground" — the player should slide off or be stopped at the base.

Slope limiting works by examining the normal of any surface the character contacts from below:

```
isWalkable = dot(surfaceNormal, worldUp) >= cos(maxSlopeAngle)
```

`dot(normal, worldUp)` is the cosine of the angle between the surface and horizontal. If your slope limit is 45 degrees, `cos(45°) ≈ 0.707`. Any surface whose normal has an upward component of at least 0.707 is walkable.

When the player tries to move onto a non-walkable slope, you have two main choices:
- **Block them**: treat the slope like a wall. Collide-and-slide will naturally redirect them along the slope's surface plane, but only horizontally — they won't climb it.
- **Slide them**: apply a downhill force or velocity component along unwalkable slopes, so the player slides down rather than standing still against a cliff face.

The "slide" behavior is more physically plausible and usually preferred in modern action games. You detect the steep slope contact, compute the downhill direction along that slope's surface, and add velocity in that direction.

### Step Offset: Climbing Low Obstacles

Stairs and small ledges create a problem for collide-and-slide. If the player walks toward a 15 cm step, the bottom of their capsule hits the vertical face of the step and the collide-and-slide algorithm pushes them sideways or backward. They can't climb it, even though it's trivially navigable.

The traditional solution is a **step offset** or **step height**: a distance below which the controller treats vertical barriers as if they don't exist for horizontal movement, instead lifting the character up and over them.

The implementation is a two-phase movement:

1. Before horizontal movement, cast a short ray or sphere downward from the character's feet. This establishes current floor contact.
2. Move the character horizontally (with collide-and-slide).
3. After horizontal movement, cast downward again by `stepHeight + floorSnapDistance`. If you find ground within that range, move the character down onto it.

For climbing steps specifically, you can probe the step's top surface: cast a ray from slightly ahead of the character at the step's "step offset height", pointing downward. If that ray hits something walkable at the right elevation, warp the character upward to that surface before the horizontal sweep. This two-step probe-then-lift is what Godot's `move_and_slide` and Unity's `CharacterController` implement internally.

A typical step offset is 30–50 cm for a human-sized character. Above that threshold, the geometry should be treated as a wall.

### Ground Snapping and Coyote Time

When a character walks over the peak of a hill, the math says their trajectory should carry them momentarily off the ground as they tip over the edge. Physically correct — but it looks like the character is floating or bouncing. The fix is **ground snapping**: if the character was on the ground last frame, probe downward by a short distance (`snapDistance`, maybe 20–30 cm) and if you find ground, move the character to it rather than leaving them airborne.

Ground snapping applies only when:
- The character was grounded on the previous frame
- The character has no upward velocity (they're not jumping)
- The ground found is within the snap distance and has a walkable slope

Without these guards, ground snapping will fight with your jump code and the character will snap back down when they jump off a ledge.

**Coyote time** is a related feel hack, famous from the Coyote-and-Road-Runner cartoons where the coyote runs off a cliff and takes a moment to realize it. In game terms: after the player walks off an edge, give them a small grace window (typically 100–200 ms) during which they can still trigger a jump as if they were grounded. This feels dramatically more responsive because players press jump slightly late all the time.

Neither ground snapping nor coyote time is physically correct. Both make games feel significantly better. The lesson is that the gap between "physically correct" and "feels good" is wide, and closing that gap is the actual craft of character controller work.

### Triggers and Sensors vs Solid Colliders

Not everything in the physics world should stop the player. Pickup items, damage zones, water volumes, and conversation triggers all need to detect overlap without generating a blocking response.

Physics engines handle this with **trigger volumes** (Unity/Unreal terminology) or **sensors** (Box2D, Jolt, Bullet terminology). A trigger is a collider with its physical response disabled — it generates overlap events (enter/stay/exit) but applies no forces or constraints. The character passes through it, and the game receives a callback to run its logic.

For a kinematic character controller, you typically do your own overlap queries after movement is complete: query the physics world for any trigger volumes intersecting your final bounding shape and process the results. This is simpler and more predictable than relying on automatic callbacks, because you control when the query runs and can correlate it directly with this frame's position.

Solid colliders are everything else: walls, floors, ceilings, platforms, destructible geometry. They participate in your shapecast chain and stop the character.

A subtle gotcha: **moving platforms**. A platform with a kinematic body that moves underneath the player doesn't push the player — kinematic bodies don't exert forces on other kinematic bodies by default in most engines. You have to handle this explicitly by detecting when the player is standing on a moving platform and adding the platform's velocity to the player's velocity before your movement step. Unity's `CharacterController` doesn't do this for you, famously. Godot's `move_and_slide` (v4) provides `get_platform_velocity()` to make it easier, but you still have to apply it.

### Using Mature Engine Physics: When to Trust the Library

Building a full-featured character controller from scratch takes weeks and is full of edge cases. The mainstream physics libraries — Box2D (2D), PhysX (NVIDIA, used in Unity and Unreal), Bullet, and Jolt Physics (open source, modern, gaining fast adoption in Godot 4 and custom engines) — have invested enormous effort into robust, fast, well-tested implementations.

**Unity's CharacterController** is a built-in kinematic capsule with `Move()` and a configurable slope limit, step offset, skin width, and automatic grounded detection. It runs in PhysX's kinematic mode. The shapecast and depenetration logic is mature. You write the velocity logic; Unity handles the geometry queries.

**Unreal Engine** provides both `UCharacterMovementComponent` (a high-level kinematic controller with networking, full movement mode state machine, wall-walking, and root motion) and the ability to write a custom `UPawnMovementComponent`. The built-in component is enormous — many thousands of lines — and covers edge cases you'd never think of, including replication lag compensation and predictive movement correction for multiplayer.

**Godot 4** has `CharacterBody2D` / `CharacterBody3D` with `move_and_slide()` built in. The implementation is in C++ (GDExtension-level), performs multiple iterations of swept movement, and exposes `get_floor_normal()`, `is_on_floor()`, `is_on_wall()`, and `get_platform_velocity()`. It's a well-designed mid-level abstraction: you control velocity, the engine handles the geometry.

```gdscript
extends CharacterBody3D

func _physics_process(delta: float) -> void:
    velocity.y -= gravity * delta
    velocity.x = input_dir.x * speed
    velocity.z = input_dir.z * speed
    move_and_slide()   # collide-and-slide, slope limit, step, floor snap — all built in
    if is_on_floor():
        coyote_timer = coyote_time
```

**Box2D** (for 2D) doesn't have a built-in character controller, but its `b2World::ShapeCast()` (added in Box2D v3) and existing `b2World::LinearCast()` give you all the primitives you need. The Catto-era blog posts on platformer physics are still canonical reading for this.

**Jolt Physics** has a `CharacterVirtual` class (as opposed to `Character`, which is dynamic). `CharacterVirtual` is fully kinematic — no rigid body in the simulation, just shapecast queries — and supports customizable slope handling, step climbing, and ground detection. This is the approach Godot 4 uses internally for its character body implementation.

**Bullet** has `btKinematicCharacterController`, which works but is widely regarded as having quirky behavior on slopes and ramps. Many studios using Bullet roll their own controller on top of Bullet's collision queries.

### Custom vs Engine: The Honest Tradeoff

| Consideration | Use engine physics | Roll your own |
|---|---|---|
| Time budget | Tight | Flexible |
| Movement requirements | Standard: walk, jump, slope, steps | Highly nonstandard: wall-running, swimming, zero-G |
| Multiplayer | Networked game needing reconciliation | Purely local |
| Edge case coverage | Need it working immediately | Willing to find and fix edge cases |
| Performance at scale | Hundreds of physics bodies | Bespoke tight loop |
| Learning goals | Ship fast | Deep understanding |

The rule of thumb at expert level: **use the engine's controller if your movement fits its model, and reach for custom code when the engine's abstractions fight your design.** Running up walls, grappling hooks that swing you on a rope, swimming physics, magnet-boots on arbitrary surfaces — these are cases where trying to coerce a standard character controller produces more pain than writing targeted shapecast code from scratch.

Custom isn't necessarily more correct. It is more work, and that work surfaces in edge cases. The first time your custom controller clips through a thin door at a high framerate (because you forgot to subdivide the movement for fast speeds), or jitters forever in an inside corner (because you forgot the iteration limit), or lets the player ride inside moving geometry (because you didn't handle the platform velocity offset), you'll understand why mature libraries are mature.

---

## The Workflow (copy this)

Here is the systematic workflow for building a kinematic character controller from scratch (or auditing an existing one):

**Phase 1: Establish the Collider**

1. Choose a capsule collider sized to your character. Radius should be narrow enough to fit through intended corridors; height should be the character's standing height. Add a small `skinWidth` (2–5% of radius) — this is an inner shell kept clear of geometry to prevent numerical contact jitter.
2. Place the capsule origin at the character's feet (some engines center it; adjust accordingly). Consistent foot-origin makes floor detection math trivial.
3. Test the collider in your scene. Stand it in narrow passages, doorways, and corners. Make sure it fits everywhere the character should go.

**Phase 2: Implement Bare Collide-and-Slide**

4. Write the core loop: shapecast along desired displacement, move to `fraction - epsilon`, project remaining displacement onto the contact normal, repeat up to 4 iterations.
5. Test: walk into a flat wall. The character should stop. Walk at 45 degrees to a wall. The character should slide along it.
6. Test: walk into a corner. The character should stop (both normals cancel the motion). Confirm it doesn't jitter.

**Phase 3: Add Vertical Movement and Gravity**

7. Separate horizontal and vertical velocity. Apply gravity to vertical velocity every frame: `vertVelocity += gravity * deltaTime`.
8. Run collide-and-slide with the combined velocity vector.
9. Detect floor contact: if the character is in contact with a surface whose normal satisfies the slope limit, mark `isGrounded = true` and zero `vertVelocity`. Otherwise, gravity accumulates.
10. Test: drop the character from height onto a flat floor. It should land cleanly. Drop it onto a slope. It should land and slide down if the slope is steep.

**Phase 4: Slope Limiting**

11. For each surface contact in your slide loop, test `dot(normal, up) >= cos(maxSlopeAngle)`.
12. Unwalkable surfaces: treat as walls for horizontal movement (don't project upward), optionally add a downhill slide velocity.
13. Test: place a steep ramp. The character should not be able to climb it. Place a gentle ramp. The character should walk up it smoothly.

**Phase 5: Step Offset**

14. Before the main collide-and-slide pass, probe downward from `stepHeight` above the character's current feet position in the direction of movement. If you find a walkable surface within `stepHeight`, elevate the character to that surface before running the main pass.
15. After the main pass, probe downward by `stepHeight + snapDistance`. Snap to any walkable surface found.
16. Test: walk toward a step half the stepHeight. The character should climb it smoothly. Walk toward a wall taller than stepHeight. The character should stop.

**Phase 6: Ground Snapping and Jump**

17. Implement ground snapping: if `isGrounded` last frame and `vertVelocity <= 0`, cast down by `snapDistance` and stick to ground if found.
18. Implement jump: set `vertVelocity = jumpSpeed`, clear `isGrounded`. Disable ground snapping for the first few frames of a jump to prevent immediate re-snap.
19. Implement coyote time: track `timeSinceLastGrounded`. Allow jumping if `timeSinceLastGrounded < coyoteWindow`.
20. Test: walk off an edge. The character should snap over gentle terrain but fall off sharp drops. Jump from the edge slightly late. It should still work during the coyote window.

**Phase 7: Moving Platforms**

21. In your floor contact detection, if the floor surface belongs to a moving kinematic body, record its velocity as `platformVelocity`.
22. Add `platformVelocity` to your character's displacement each frame while grounded on a moving platform.
23. When the character leaves the platform (not grounded), preserve the platform's velocity as an initial velocity boost (optional but feels good for launch-pads).
24. Test: place a simple horizontal sliding platform. The character should ride it without slipping backward.

**Phase 8: Audit and Polish**

25. Fast-movement test: set velocity very high (10x normal). Confirm no tunneling through thin walls.
26. Jitter test: walk into concave corners and hold the stick. Confirm no jitter or infinite oscillation.
27. Slope edge test: walk along the transition between walkable and unwalkable slope. Confirm smooth behavior.
28. Document your constants (`stepHeight`, `snapDistance`, `slopeLimit`, `coyoteTime`, `maxIterations`) in one place with units.

---

## Produce the Artifact

The lesson handle requires you to produce two things: a working collide-and-slide controller meeting specific requirements, and a written decision rule for engine vs custom physics. Here is how to self-check both.

### Part A: The Controller

Stand up a minimal scene in your engine of choice (Unity, Godot, Unreal, a custom engine, even a 2D canvas with a physics library). Your controller must pass these tests:

**Test 1 — Wall without sticking.** Walk the character directly into a flat wall. Hold the input. The character must stop and not jitter, oscillate, or slowly creep through. Walk at 30 degrees to the wall. The character must slide along the wall at roughly 30 degrees. This confirms collide-and-slide is working.

**Test 2 — Slope climbing.** Build a ramp at 30 degrees. Set `maxSlopeAngle = 45`. Walk up the ramp. The character must climb it. Build a ramp at 60 degrees. The character must not be able to climb it — it should treat the steep ramp as a wall, and if you've implemented downhill sliding, should slide down.

**Test 3 — Step offset.** Place a box obstacle one-third the step height tall and one slightly taller than the step height. Walk into both. The character must step over the short one smoothly and be blocked by the tall one.

**Test 4 — Ground snapping.** Build a rounded hill. Walk the character over the peak at walking speed. The character should not leave the ground. Build a sharp cliff edge. Walk off it. The character should fall naturally (snapping shouldn't catch on an edge that's genuinely a drop).

**Test 5 — Coyote time.** Walk the character off an edge, wait about 150 ms (longer than your coyote window), then press jump. You should not jump. Walk off an edge and immediately press jump within the window. You should jump. (Implement a simple coyote timer with a visible debug readout to verify.)

If all five tests pass, your controller is correct at the basic level. Real production controllers have dozens more cases, but these five cover the structural requirements.

### Part B: The Decision Rule

Write a single paragraph — your rule for when to use engine physics vs custom. Here is an example of the kind of reasoning you should be able to articulate:

> "I use the engine's character controller (Unity CharacterController, Godot CharacterBody3D, Unreal CharacterMovementComponent) when my movement needs are covered by: walk, run, jump, slope limit, step climbing, and simple platform riding. I write custom collide-and-slide when any of the following are true: the character needs to move on non-standard surfaces (walls, ceilings, arbitrary meshes), the movement logic is too intertwined with game mechanics to separate cleanly from the physics callback layer, the engine's controller is fighting my design more than helping it, or I need deterministic behavior for lockstep networking that the engine layer can't guarantee. In all cases I prefer to build on top of the engine's shapecast/sweep primitives rather than writing my own broad-phase collision detection — that layer is expensive to get right and engine implementations are battle-tested."

Your rule should state the threshold clearly, name specific conditions on each side, and show that you've considered the cost of custom work. It doesn't have to match this example — it should match your actual judgment, informed by this lesson.

---

## Pitfalls

**1. Forgetting the separation epsilon on the move.**
Moving all the way to `hit.fraction = 1.0` (the exact contact point) means the next shapecast begins at a position touching geometry. Degenerate contacts cause NaN normals, missed collisions, and jitter.
*Fix:* Always move to `hit.fraction - EPSILON` (try `0.001` in world units) and ensure your skinWidth also contributes a persistent gap.

**2. No iteration limit on the slide loop.**
In a concave corner, each slide iteration creates a new contact, and the remaining displacement can chase normals in circles forever, causing a frame hitch or hang.
*Fix:* Cap iterations at 3–5. The remaining displacement after that many bounces is typically sub-millimeter and safe to discard.

**3. Ground snapping fighting the jump.**
The player jumps; ground snapping immediately detects the floor beneath them and snaps them back. The jump appears not to work.
*Fix:* Disable ground snapping for 2–3 frames after a jump begins (use a `jumpBufferTimer`). Also only snap when `vertVelocity <= 0`.

**4. Step offset lifting the character into ceilings.**
The step probe detects a ledge above and lifts the character upward — into a ceiling, causing an immediate contact above.
*Fix:* Before completing the step lift, shapecast upward by the step delta to confirm no ceiling blocks the ascent. If blocked, abort the step lift.

**5. Moving platforms that don't move the player.**
Kinematic bodies don't push other kinematics in most physics engines. The player stands on a moving platform and stays in world space while the platform slides out from under them.
*Fix:* When grounded, check if the floor surface belongs to a moving kinematic body. Record its velocity and add it to the character's displacement before the movement pass.

**6. Slope limit using the wrong reference vector.**
Testing the slope against a global Y-axis works fine for a flat world. In a game with tilted surfaces (caves, planets, arbitrary gravity), the "up" axis needs to match your gravity direction.
*Fix:* Use the gravity vector's negation as the "up" reference for all slope calculations. For arbitrary-gravity games, this is the direction your character considers "down."

**7. Tunneling at high speeds.**
At very high velocities, the character moves far enough in one frame that the shapecast's start-to-end vector skips past thin geometry entirely.
*Fix:* Subdivide the movement: if the desired displacement exceeds some threshold (e.g., the collider's radius), split it into multiple sub-steps of safer size, running collide-and-slide on each.

**8. Treating a trigger as a solid collider.**
A pickup item or damage zone accidentally has its solid collision enabled, causing the character to bump into invisible geometry or be blocked mid-air.
*Fix:* Explicitly tag all trigger volumes in your engine's collision layer/filter system so your shapecast query excludes them. Do a separate overlap query for triggers after movement is complete.

**9. Capsule origin ambiguity.**
Some engines center the capsule at the transform origin; others use the feet. Mixing up this assumption causes step detection, snapping, and jump calculations to be offset by half the character height.
*Fix:* Document your capsule convention (`origin = feet` or `origin = center`) and use a single helper function (`getFeetPosition()`, `getCenterPosition()`) everywhere rather than manually offsetting in different places.

**10. Not testing edge transitions between walkable and unwalkable slopes.**
The boundary between a 40-degree and a 50-degree slope (when your limit is 45) is a common source of jitter — the character repeatedly detects walkable ground, steps up slightly, detects unwalkable slope, slides down, and oscillates.
*Fix:* Add a small hysteresis band around the slope limit (e.g., use 42 degrees to become grounded, 48 degrees to become ungrounded). This stabilizes the transition.

---

## Terms Used

- **Dynamic rigid body**: A physics object fully governed by the solver. Forces and impulses move it; collisions generate automatic response.
- **Kinematic body**: A physics object that moves by explicit velocity or position assignment. Participates in collision detection but is not moved by solver forces.
- **Static body / static collider**: A physics object that never moves. Used for level geometry. No integration step needed.
- **Collide-and-slide**: A character movement algorithm that repeatedly shapecasts in the desired direction, stops at contacts, and projects the remaining displacement onto the contact surface to redirect motion.
- **Shapecast / sweep test**: Moving an entire collision shape along a vector and finding the first geometric contact. More expensive than a raycast but essential for volumetric characters.
- **Tunneling**: The failure mode where a fast-moving object passes completely through thin geometry in a single frame because start and end positions are on opposite sides.
- **Slope limit (slope angle)**: The maximum surface angle a character is permitted to walk on, measured from horizontal. Surfaces steeper than this limit are treated as walls or cause sliding.
- **Step offset / step height**: The maximum height of an obstacle the character can step over automatically without being blocked by the vertical face of the obstacle.
- **Ground snapping**: Keeping the character stuck to the ground surface over uneven terrain by probing downward and moving to the found surface each frame, preventing unwanted floating.
- **Coyote time**: A grace period after the player walks off a ledge during which they can still jump as if still on the ground. Named for the cartoon coyote.
- **Trigger volume / sensor**: A collider with solid response disabled. Generates overlap events (enter, stay, exit) but does not block movement.
- **Skin width**: A small gap maintained between the character collider and surrounding geometry to prevent numerical contact jitter. The collider is effectively a slightly smaller inner shape, with the skin as a margin.
- **Separation epsilon**: A small distance the character is pulled back from exact contact when a shapecast hit is found, ensuring the next query doesn't start from inside geometry.
- **Platform velocity**: The velocity of a moving kinematic platform currently beneath the character. Must be manually added to the character's displacement to avoid the character slipping.
- **Depenetration**: The process of pushing a collider out of a geometry overlap. Used as a fallback when small overlaps occur despite separation epsilons.
- **PhysX**: NVIDIA's real-time physics engine, used internally by Unity and Unreal Engine. Provides highly optimized sweep, overlap, and raycast queries.
- **Jolt Physics**: Open-source, modern physics library notable for determinism and performance. Used by Godot 4 and an increasing number of custom engines.
- **Box2D**: The canonical open-source 2D rigid body physics library by Erin Catto.
- **Hysteresis**: A deliberate band around a threshold (like slope limit) where the system doesn't immediately switch back when a boundary is crossed, preventing rapid oscillation.
- **Concave corner**: A corner that points inward relative to the character's approach — like the inside corner of two walls meeting. Difficult for collide-and-slide because each surface redirects motion into the other.
- **Walkable surface**: Any surface with an angle from horizontal less than or equal to the configured slope limit.
- **CharacterVirtual (Jolt)**: Jolt Physics's fully kinematic character class that performs shapecast queries without a rigid body in the simulation, providing predictable, jitter-free movement.

---

## Going Deeper

Before moving to the next rung, practice these:

- **Implement the full controller in your target engine.** Don't just read about it — build it from scratch in a test scene. Every edge case you find while building is a concept you'll remember for years.
- **Read the source code of a mature controller.** Godot 4's `CharacterBody3D` implementation is available on GitHub and is readable C++. Erin Catto's GDC 2005 talk "Iterative Dynamics" and the Box2D platformer samples are excellent 2D references.
- **Experiment with the feel parameters.** Coyote time, ground snap distance, step height, gravity scale — change them independently and observe the result. Build intuition for what each knob does to the player experience.
- **Add a second agent.** Make an NPC that also uses collide-and-slide. Two kinematic characters walking into each other is a common failure mode (they don't push each other). Decide how you handle it: one-sided yield? Shared push? This is a real production problem.
- **Read about `move_and_slide` internals in Godot's source.** The implementation handles many edge cases you'll want to understand, including up-direction relative movement and constant speed along slopes.
- **Try Jolt Physics's `CharacterVirtual`** if you're in a custom engine context. The design is clean and the approach generalizes well.
- **Profile your shapecast calls.** In a scene with many active characters, the aggregate cost of sweep queries becomes significant. Learn about broad-phase filtering, layer masks, and query-count budgeting.

The craft of a character controller is never fully done. There are always edge cases hiding in specific geometry configurations, always feel parameters that could be tuned better for a specific game, always new movement modes that stress the assumptions the controller was built around.

Which brings us directly to where we are going next. This entire lesson assumed a character operating in a single-player or lightly-populated environment, evaluated frame by frame in isolation. But real games often simulate dozens or hundreds of physics objects simultaneously — boxes, ragdolls, vehicles, projectiles, enemies, all interacting at once — and doing so over long play sessions across many gameplay states. The question shifts from "how do I move one body correctly?" to "how do I keep an entire simulation stable, consistent, and deterministic at scale?" That is the challenge of **L10: Stable, Deterministic Simulation at Scale** — and every tradeoff we've deferred by faking physics in a kinematic controller will become central again when we ask what happens to all the dynamic bodies that the player is nudging, launching, and colliding with.
