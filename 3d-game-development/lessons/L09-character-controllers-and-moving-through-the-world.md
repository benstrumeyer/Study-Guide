# L09 — Putting a Player in the World: Input, Collision, Gravity, and the Follow Camera

> **The gap between a moving cube and a playable character**: everything between "translate the transform" and "it actually feels like a game" lives in this lesson.

**Tier:** Expert  ·  **Lesson handle:** Build a grounded third-person character controller that walks, handles slopes and steps, jumps under gravity, and is tracked by a smoothed follow camera — and justify your choice of a kinematic controller versus rigidbody physics.

---

## Intuition

Imagine you are trying to move through a crowded subway station. You have a destination in mind — you want to walk north ten metres. You know how fast you want to go. But the station is full of pillars, turnstiles, other people, and a staircase that rises at an angle. You cannot simply teleport to your destination. You have to negotiate with the environment every single step of the way.

Your brain handles this negotiation invisibly. You feel your foot hit the edge of a step and you lift it a little higher. You lean slightly to squeeze past a pillar. You notice the floor is slightly downhill and you slow your pace. None of this is consciously computed — it just happens through the physics of your body in contact with the world.

A character controller does the same job in software. Every frame, the player says "I want to move in this direction at this speed." The controller takes that *intended* motion, tests it against the geometry of the world, and returns the *resolved* motion — the movement that actually happened after pillars, floors, slopes, and ceilings had their say. The gap between what the player asked for and what the physics gave back is where all the interesting design decisions live.

There is a second negotiation happening at the same time: the camera must follow the character without clipping into walls, snapping violently, or lagging so far behind that the player cannot see what they are running toward. The camera is its own system, with its own constraints, its own smoothing, and its own collision avoidance — and it has to stay in sync with a body that is doing unpredictable things every frame.

Getting both of these right is the difference between a game that feels like pushing a shopping cart through mud and one that feels like an extension of the player's own body.

---

## What's Actually Happening

### Sampling Input and Turning It Into a Direction

Every frame, the game runtime polls whatever input devices are connected — keyboard, gamepad, touch — and produces a set of numbers. For a typical gamepad left stick, you get two floats between -1.0 and 1.0: one for horizontal axis, one for vertical axis. For a keyboard, you typically combine binary key states into the same range. This is the raw material.

The first job is turning those two numbers into a movement direction in 3D world space. If the camera is pointing roughly north and the player pushes "forward," the character should move north — not along the world Z axis, not along the character's local Z axis, but relative to where the camera is currently looking. This is called **camera-relative input**, and it is the default expectation in almost every third-person game released in the last twenty years. You take the camera's forward and right vectors, flatten them onto the horizontal plane (discard the Y component, then renormalize), and use the input axes to blend between them.

```
// Pseudocode — camera-relative input direction
camForward = normalize(camera.forward with Y set to 0)
camRight   = normalize(camera.right   with Y set to 0)

inputDir = (camForward * verticalAxis) + (camRight * horizontalAxis)
if length(inputDir) > 1.0:
    inputDir = normalize(inputDir)   // prevent diagonal speed boost
```

The normalize-if-longer-than-one step is important. On a keyboard, holding forward and right simultaneously produces a raw vector of (1, 1), which is 41% longer than a pure cardinal direction. Without clamping, the character moves diagonally faster than it moves straight, which feels wrong and can break physics assumptions.

### Frame-Rate-Independent Movement with deltaTime

Here is a scenario: your game runs at 60 frames per second on a fast machine and 30 fps on a slow one. If you move the character 0.1 units per frame, the fast-machine player moves twice as far in the same real-world second. They are playing a different game.

The fix is **deltaTime** — the elapsed wall-clock time since the last frame, typically in seconds. Instead of "move 0.1 units per frame," you write "move 5 units per second," and multiply by deltaTime to get the per-frame displacement:

```
displacement = speed * deltaTime * direction
```

At 60 fps, deltaTime ≈ 0.0167 s, so displacement per frame ≈ 0.083 units.
At 30 fps, deltaTime ≈ 0.0333 s, so displacement per frame ≈ 0.167 units.

Both players travel the same 5 units per second of real time. This is non-negotiable. Any game that skips deltaTime scaling will behave differently at different frame rates, which is both unfair and hard to debug.

One subtlety: extremely large deltaTime values (caused by a frame spike — loading a zone, garbage collection, a hitch) can launch characters through thin walls or launch physics objects into space. Most controllers clamp deltaTime to a maximum safe value (often around 0.1 seconds) so a single bad frame cannot cause a physics explosion.

### Kinematic Controller vs Rigidbody Physics — The Core Tradeoff

This is the most consequential design decision in the whole system, and it deserves a full treatment.

**Rigidbody (physics-driven) movement** means you let the physics engine own the character. You apply forces or impulses, and the engine's solver integrates velocity, handles collisions, applies friction, and resolves interpenetration. The character is a first-class physics object — it can be knocked over, rolled down a hill, and bounced off a spring pad purely from the physics equations.

The appeal is that you get realistic collision response "for free," and the character interacts naturally with other physics objects. The problem is that games are not physics simulations. Players expect to stop instantly on a dime, turn 180 degrees without sliding, feel their feet stay glued to the ground while running over gentle bumps, and jump with a tight, responsive arc rather than a ballistic parabola. All of these feel great but are physically unrealistic. Making a rigidbody character behave this way requires fighting the physics engine constantly — tuning friction coefficients, zeroing angular velocity every frame to prevent toppling, applying compensating forces to cancel unwanted sliding. It becomes a hacks-on-hacks situation that is hard to tune and brittle to change.

**Kinematic character controller** means you remove the character from the normal physics simulation. You compute the desired movement yourself, then ask the physics engine to do one specific job: "sweep this capsule along this vector and tell me what it hit, adjusting the final position for any collisions." The physics engine handles the geometry — it knows about meshes, colliders, and intersection — but the controller decides what velocity to use, how to respond to slopes, and how gravity accumulates. You write the game-feel rules directly in code, rather than hoping the physics engine's general-purpose solver produces the behavior you want.

This is why almost every character controller in shipping games is kinematic. Unity's `CharacterController`, Godot's `CharacterBody3D`, Unreal's `CharacterMovementComponent` — all are kinematic. They use the physics engine's collision queries as a service, not as the primary simulation driver.

The kinematic approach has its own price: the character does not automatically interact with physics objects. If the player runs into a crate, the crate will not be pushed unless you explicitly detect that collision and apply a force to the crate yourself. For most games this is acceptable; for physics-puzzle games it might not be.

A hybrid approach exists: let the physics engine drive the character but constrain it heavily (freeze rotation, set drag, use continuous collision detection). This can work for specific genres like platformers with lots of physics interaction, but it adds complexity and needs careful tuning. Know the tradeoff before committing.

### The Capsule Collider and Why It's the Right Shape

A box is a terrible shape for a character collider. At the corners, a box snagging on a piece of geometry will stop the character dead even when the geometry is clearly passable — a slight bump that should let you slide by instead catches the corner and halts movement. You would need to manually round all your world geometry to prevent this.

A sphere is better but introduces a new problem: the player floats at head height when standing in a corner because the sphere's contact point is at the equator.

A **capsule** — a cylinder with hemispherical caps — combines the advantages of both. The curved surface at the bottom hemisphere deflects smoothly off steps and minor bumps. The straight cylinder section maintains consistent width for doorframes and narrow corridors. The curved top hemisphere deflects off ceilings and overhangs gracefully. This is why every major engine defaults to a capsule for character colliders, and it is why you should not argue against it until you have very specific evidence that your game requires something else.

The capsule has two parameters that matter:
- **Radius** — how wide the character is. Too small and the character clips through thin walls; too large and the character can't fit through doorways.
- **Height** — total height of the capsule including the two hemispheres. Usually slightly shorter than the visible character mesh to give a few centimetres of forgiveness at head height.

### Collision Response: Slide, Don't Stop

When the controller sweeps the capsule and hits a wall, the naive response is to stop. This feels terrible. The correct response is **sliding**: decompose the intended motion into a component perpendicular to the wall (which is blocked) and a component parallel to the wall (which is allowed). The character slides along the surface rather than stopping dead.

This is implemented by computing the surface normal at the hit point, then projecting the remaining intended velocity onto the plane defined by that normal:

```
// After a collision with surface normal N:
remainingVelocity = intendedVelocity - dot(intendedVelocity, N) * N
```

This one operation — project onto the surface plane — gives you smooth sliding along walls, floors, and ceilings. Do it iteratively (two or three sub-steps per frame) and you handle corners and re-entrant geometry correctly.

### Ground Detection and Grounded State

Before the controller can apply gravity, handle slopes, allow jumping, or play the right animation, it needs to know: is the character on the ground right now?

The standard approach is a **ground probe** — a short downward raycast or sphere cast from the bottom of the capsule. If the probe hits a surface within a small threshold distance (the "snap distance," often 0.1 to 0.3 units), the character is considered grounded. The hit normal tells you the slope angle of the surface you are standing on.

Grounded state is a boolean that controls several systems:
- While grounded: gravity is not accumulated (or is applied only as a small constant snap force to keep the character glued to the ground), air-control is not applied, and the jump action is available.
- While airborne: gravity accumulates each frame, movement control is reduced (air-control factor), and the jump action is unavailable.

The transition from grounded to airborne needs a small grace period — sometimes called **coyote time** — where the character is considered still grounded for a few frames after walking off an edge. This makes platformers feel much more forgiving without being obviously lenient. The player pushed jump just a frame too late? They still get the jump. This is standard practice in shipped games.

### Gravity and Jumping

Gravity is an acceleration, not a velocity. Each frame, you increase the character's vertical velocity by the gravity constant multiplied by deltaTime:

```
verticalVelocity += gravity * deltaTime
```

Where `gravity` is typically a negative number (downward in Y-up conventions). This produces the correct ballistic arc — the character accelerates as it falls, just as in real life.

When the character jumps, you set `verticalVelocity` to a computed jump impulse (a positive number). The easiest way to calculate what that number should be is to work backward from the desired jump height using kinematic equations:

```
// v^2 = u^2 + 2*a*s, where final v = 0 at peak
// u = sqrt(-2 * gravity * desiredHeight)
jumpImpulse = sqrt(-2.0 * gravity * jumpHeight)
```

This gives you a jump that reliably reaches exactly `jumpHeight` units regardless of the gravity constant you choose to use.

**Variable-height jumping** (tap the button for a small jump, hold it for a high jump) is implemented by cutting the vertical velocity short when the jump button is released:

```
if jumpButtonReleased and verticalVelocity > 0:
    verticalVelocity *= jumpCutFactor   // e.g. 0.5, halves the upward velocity
```

This is how virtually every platformer since Super Mario 64 handles jump height control. It is a deliberate cheat — real physics do not work this way — but it feels vastly more responsive and controllable than a fixed ballistic arc.

```mermaid
stateDiagram-v2
    [*] --> Grounded
    Grounded --> Jumping: jump pressed
    Grounded --> Airborne: walked off edge, coyote time expired
    Jumping --> Airborne: peak reached, velocity.y goes negative
    Airborne --> Grounded: ground probe hits within snap distance
```

*The character is in exactly one of these states each frame, and that state alone decides whether gravity accumulates, whether jump is available, and which animation plays.*

**Clamp the fall speed**: without a terminal-velocity cap, a character that falls for a long time will accumulate a very large downward velocity. When they land, the large velocity times the first frame's deltaTime can penetrate the floor before the physics engine catches it. Cap vertical velocity at a maximum fall speed (e.g., -50 m/s) to prevent tunneling.

### Slope Limits and Step Offset

Not every surface the character touches is walkable. A 90-degree wall is obviously not. A 15-degree grassy hill is. The question is where you draw the line, and what happens when the character hits a surface past that line.

**Slope limit** is a maximum angle (measured from the horizontal) above which a surface is considered unwalkable. Typical values are 45–60 degrees. When the controller's ground probe hits a surface whose normal exceeds the slope limit, the surface is treated as a wall rather than a floor — the character slides off it rather than standing on it.

Implementing slope limits correctly requires checking the angle of the surface normal against the world up vector:

```
slopeAngle = acos(dot(surfaceNormal, worldUp))  // in radians, convert to degrees
isWalkable = slopeAngle < maxSlopeAngle
```

**Step offset** handles the other edge case: small vertical obstacles like stair nosings, doorframe thresholds, or slightly raised floor tiles. Without step offset, the character would stop dead at a 5 cm ledge even though a human would step over it without noticing. The controller handles this by trying to lift the capsule slightly over small obstacles during the horizontal sweep. The typical implementation does an additional upward cast of `stepHeight` distance, then a horizontal sweep at that lifted height, then drops back down to the surface. This is invisible to the player — the character just glides over small steps — but it makes environment design dramatically easier because level artists do not have to chamfer every single stair nosing.

### Separating Intended Velocity from Resolved Motion

This conceptual separation is worth making explicit. Your controller will maintain several velocity components:

1. **Horizontal intended velocity** — what the player asked for, computed from input and speed.
2. **Vertical velocity** — maintained separately, accumulates gravity, is set on jump.
3. **External velocity** — knockback, wind, conveyors, launch pads. Added to intended velocity but may decay over time.
4. **Resolved velocity** — what the controller actually moved, after all collision response.

Keeping these separate makes many features simpler to implement:
- Disabling horizontal input (cinematic moment, stun effect) does not accidentally zero gravity.
- Adding a launch pad impulse is just setting vertical velocity to a large positive number.
- Debugging is easier because you can log each component independently.

The controller combines these components into a total desired displacement per frame, sweeps the capsule, and returns the resolved displacement. The resolved displacement may be logged or used to drive animation (specifically: how fast did the character actually move this frame, accounting for walls).

### Root Motion vs Scripted Motion

When you have character animations — walk cycles, run cycles, a jump animation — there is a choice about where the movement comes from.

**Scripted motion** means the controller's code decides position every frame, and the animation plays purely as visual decoration. The walk cycle plays, but its feet are just cosmetic — the controller's velocity numbers are the ground truth for where the character is. This is simple and predictable.

**Root motion** means the animation itself encodes movement data in a special root bone. At runtime, the engine extracts that root bone's velocity and uses it to drive the character position. The animator's data is the ground truth — if the animator made the walk cycle cover 2 metres per cycle, the character covers exactly 2 metres per cycle in-game. Root motion produces extremely natural foot-plant quality and eliminates sliding but requires tight coordination between animators and programmers, and limits how dynamically you can change speed.

Most games use a hybrid: root motion for the horizontal cycle of a walk or run animation (for foot-planting quality), scripted control for everything else — jumping, falling, transitioning, responding to physics events. At the expert level, be aware of this distinction and make a deliberate choice.

### The Follow Camera: Lag, Smoothing, and Collision Avoidance

The follow camera has its own job: stay at a position behind and above the character, rotate when the player moves the right stick or mouse, and never show the world's backside of a wall.

**The target position** is computed relative to the character:

```
targetCameraPos = character.position
                + character.up * heightOffset
                + (-cameraForward * distance)
```

Where `cameraForward` is the direction the camera is currently looking, and `distance` is the desired follow distance.

**Smoothing** — lerping the camera's actual position toward the target position rather than snapping — removes jarring motion when the character moves suddenly:

```
camera.position = lerp(camera.position, targetCameraPos, smoothFactor * deltaTime)
```

The `smoothFactor` controls lag: large values make the camera snappy; small values make it floaty. Be careful: simple lerp-based smoothing is frame-rate dependent (the smoothing amount changes at different frame rates). For frame-rate independence, use an exponential decay formula:

```
t = 1.0 - exp(-smoothFactor * deltaTime)
camera.position = lerp(camera.position, targetCameraPos, t)
```

This is a subtle but important correctness fix. Exponential decay gives identical smoothing behavior regardless of whether the game runs at 30 fps or 120 fps.

**Camera collision avoidance** prevents the camera from clipping inside walls. The canonical approach: cast a ray (or a small sphere cast) from the character's pivot point to the desired camera position. If the cast hits something, pull the camera forward to the hit point (minus a small buffer). When the obstruction clears, ease the camera back to the full distance. This creates the familiar "camera zooms in when you stand near a wall" behavior that players expect in every third-person game.

---

## The Workflow (copy this)

1. **Set up the capsule collider.** Place a capsule collider on your player object. Size it to fit the character's body — slightly narrower than the visible mesh to give natural forgiveness. Note the capsule center height; you'll use it to place the ground probe.

2. **Build the input module.** Read horizontal and vertical axis values from your input system. Convert them to a camera-relative world-space direction using the camera's flattened forward and right vectors. Clamp the magnitude to 1. Store this as `inputDirection`.

3. **Implement the velocity accumulator.** Keep a `Vector3 velocity` in your controller. Each frame: (a) set the horizontal components from `inputDirection * moveSpeed`, (b) accumulate `velocity.y += gravity * deltaTime`, (c) clamp `velocity.y` at a maximum fall speed.

4. **Implement ground detection.** Cast a short ray or sphere cast downward from the capsule bottom. If the hit distance is within your snap threshold and the surface angle is below the slope limit, set `isGrounded = true` and zero out (or cancel) downward velocity accumulation.

5. **Add jumping.** In the update loop, if `isGrounded` and the jump button was pressed this frame: set `velocity.y = jumpImpulse`. Implement jump cut on release. Optionally implement a short coyote-time timer.

6. **Apply the kinematic move.** Pass `velocity * deltaTime` to the engine's character controller move function (or your own capsule sweep). This gives you back the resolved displacement and any collision flags (hit ceiling, hit wall, hit ground). Update `isGrounded` from the "touched ground" flag.

7. **Handle slopes and steps.** Configure slope limit and step offset on the controller. For slopes beyond the limit, convert the surface to a wall in your sliding math — project velocity onto the slope's tangent rather than letting the character walk up it.

8. **Orient the character to face movement direction.** Each frame, if `inputDirection` is non-zero, rotate the character's transform to face that direction. Use `Slerp` (spherical interpolation) between the current forward and the target forward, scaled by a turn speed and deltaTime. This gives you organic turning rather than instant snap.

9. **Build the follow camera.** Create a camera pivot parented to nothing (world space). Each frame: (a) rotate the pivot around the world Y axis by mouse/stick X input; (b) rotate it around its local X axis by mouse/stick Y input, clamped to prevent flipping; (c) compute the desired camera position as pivot position minus (pivot forward * followDistance) plus a height offset; (d) sphere-cast from pivot to desired position, pull in on hit; (e) lerp (exponential decay) toward the final target position.

10. **Connect animation.** Pass the resolved horizontal speed (length of horizontal velocity after collision resolution) to your animation system as a blend parameter. Drive walk/run blend trees from this value. If using root motion for walk cycle, disable the Y-component extraction (you want scripted gravity, not animation-driven falling).

11. **Tune and iterate.** Adjust `moveSpeed`, `gravity`, `jumpHeight`, camera `followDistance`, `smoothFactor`, slope limit, step offset. Test on slopes, near walls, through doorways, on stairs. Most of your iteration time will be here, not in the initial implementation.

---

## Produce the Artifact

Here is how to verify that your character controller meets the lesson handle. Work through each check in order — each one exercises a different part of the system.

**Check 1 — Basic locomotion.** Press forward. The character should move in the direction the camera is facing, not in world forward. Rotate the camera 90 degrees and press forward again. The character should now move in the new camera-forward direction. If the character always moves world-Z forward regardless of camera, your camera-relative input conversion is broken.

**Check 2 — Frame-rate independence.** If your engine supports changing fixed timestep or vsync settings, run at 30 fps and 60 fps and measure how far the character travels in 5 seconds of holding forward. The distance should be identical (within floating-point tolerance). If it differs, you have a deltaTime scaling bug.

**Check 3 — Slope handling.** Build a ramp at 30 degrees and another at 65 degrees. The character should walk up the 30-degree ramp normally. On the 65-degree ramp, the character should slide down to the base rather than walking up. The slide should be smooth, not jittery.

**Check 4 — Step offset.** Place a box in the world that is shorter than your step offset height (e.g., 0.2 units tall if step offset is 0.3). Walk into it. The character should step over it seamlessly. Now raise the box above the step offset height. The character should stop at the box as if it were a wall.

**Check 5 — Jumping under gravity.** Jump. The character should rise to a predictable peak height and then fall. Hold the jump button: the character should reach maximum jump height. Tap and release quickly: the character should reach a noticeably lower peak. This confirms jump-cut is working.

**Check 6 — Coyote time.** Walk off a ledge and press jump exactly one frame after the character's feet leave the edge. The character should still jump rather than falling. (This is subtle — it may require slow-motion debugging to observe clearly.)

**Check 7 — Camera wall avoidance.** Stand with your back to a wall and bring the camera close. The camera should zoom in toward the character rather than clipping into the wall geometry. Walk away: the camera should ease back to full follow distance.

**Check 8 — The justification.** Write two paragraphs (in your notes, or spoken aloud): one explaining why you chose a kinematic controller for this project, and one explaining what you would lose if you had used a rigidbody instead. Specifically name: (a) one behavior your game requires that a rigidbody would make harder, and (b) one behavior a rigidbody would give you "for free" that you had to implement manually in your kinematic controller. If you cannot write these paragraphs, reread the tradeoff section above.

---

## Pitfalls

1. **Moving the character with Transform.position instead of the controller's move function.**  
   *Fix:* Always use the controller's built-in move or translate method (e.g., `CharacterController.Move()` in Unity, `move_and_slide()` in Godot). Setting the transform position directly bypasses collision detection entirely — the capsule teleports rather than sweeping, and the character will ghost through thin walls.

2. **Forgetting to normalize the input direction before scaling by speed.**  
   *Fix:* Normalize `inputDirection` (or clamp its magnitude to 1) before multiplying by `moveSpeed`. Diagonal keyboard movement without normalization produces a diagonal speed that is sqrt(2) ≈ 1.41 times the cardinal speed, which is both unfair in competitive contexts and perceptible as a weird speed boost.

3. **Applying gravity even when grounded, accumulating a huge downward velocity.**  
   *Fix:* When `isGrounded` is true, reset vertical velocity to a small constant downward snap value (e.g., -2 m/s) rather than letting it accumulate across frames. Without this, any frame where the character is grounded still has a growing negative Y velocity that, on the first airborne frame, launches the character into a violent fall from accumulated momentum.

4. **Using a fixed deltaTime value instead of the actual frame deltaTime.**  
   *Fix:* Always use the engine's current-frame deltaTime — the actual elapsed time since the last frame, not a constant like `1/60`. Using a constant breaks frame-rate independence and will produce noticeably different movement speeds at different fps.

5. **Camera pivot parented to the character, causing camera to spin when character rotates.**  
   *Fix:* Keep the camera pivot in world space. Update its position each frame to follow the character (using lerp/smoothing), but never parent it to the character transform. If the pivot is a child of the character, rotating the character to face movement direction will also rotate the camera, which conflicts with the player's camera rotation input.

6. **Lerp-based camera smoothing that changes behavior at different frame rates.**  
   *Fix:* Replace `lerp(current, target, factor * deltaTime)` with exponential decay: `lerp(current, target, 1 - exp(-factor * deltaTime))`. The simple form gives different lag amounts at 30 fps versus 120 fps. The exponential form is frame-rate invariant.

7. **Not clamping vertical camera rotation, allowing the camera to flip upside down.**  
   *Fix:* Clamp the pitch angle to a range like -80 to +80 degrees. Without clamping, the player can rotate the camera all the way over the top of the character, flipping the forward direction and causing the horizontal input to reverse — which feels like a game-breaking bug to a player.

8. **Ignoring the slope limit on the ground probe, letting the player "wall-walk."**  
   *Fix:* Check the dot product of the ground probe's hit normal against the world up vector and compare to your slope limit before declaring `isGrounded = true`. Without this check, characters can stand on vertical walls as long as the capsule is touching them — which bypasses your entire jump/gravity system.

9. **Not separating horizontal velocity from vertical velocity in the velocity accumulator.**  
   *Fix:* Keep `verticalVelocity` as a separate float, not embedded in a single `Vector3 velocity`. When you want to zero horizontal movement (e.g., player releases input), you should not accidentally zero gravity. When you apply a jump, you should only affect vertical. Mixing them into one vector leads to subtle bugs where the player cannot jump from certain angles or where releasing input cancels falling.

10. **Tuning movement numbers at the wrong scale.**  
    *Fix:* Establish early whether your world is at 1 unit = 1 metre scale. Then derive all your numbers from that: a typical character walks at 5–7 m/s, runs at 8–12 m/s, jumps to a peak height of 1.5–2.5 m, and falls under roughly 9.8–20 m/s² gravity (games often use higher gravity than real life for snappier feel). If your scale is 1 unit = 1 cm, all these numbers are off by a factor of 100 and nothing will feel right.

---

## Terms Used

- **Camera-relative input** — Converting raw input axes into world-space directions relative to the camera's current orientation, so "forward" always means where the camera is looking.

- **deltaTime** — The elapsed wall-clock time between the current frame and the previous one, in seconds. Used to scale all time-dependent calculations so behavior is identical regardless of frame rate.

- **Kinematic character controller** — A character movement system that computes motion manually and uses the physics engine only for collision queries (sweeping the collider shape through the world), rather than letting the physics solver drive the character as a simulated body.

- **Rigidbody physics movement** — Moving a character by applying forces or impulses to a physics-simulated body and letting the physics engine's solver determine the resulting motion.

- **Capsule collider** — A collision shape consisting of a cylinder capped with hemispheres at each end. The standard shape for character controllers because its curved surfaces slide smoothly off corners and minor obstacles.

- **Sweep** — Moving a collider shape along a vector and detecting the first point at which it would intersect world geometry. The core operation of a kinematic character controller.

- **Slide (collision response)** — Projecting the remaining intended motion onto the plane of a hit surface so the character continues moving parallel to the surface rather than stopping.

- **Ground probe** — A short downward raycast or sphere cast used to determine whether the character is in contact with a walkable surface.

- **isGrounded** — A boolean state flag indicating whether the character is currently in contact with a walkable surface. Controls gravity accumulation, jump availability, and animation state.

- **Coyote time** — A short grace period after the character walks off an edge during which the jump action is still allowed, making platforming feel more forgiving.

- **Gravity accumulation** — Increasing vertical velocity by the gravity constant times deltaTime each frame, producing a falling acceleration effect.

- **Jump impulse** — An instantaneous upward vertical velocity applied when the player presses the jump button, computed to produce a desired peak height.

- **Jump cut** — Reducing upward vertical velocity partway through a jump when the jump button is released, enabling variable-height jumps.

- **Terminal velocity** — A capped maximum falling speed, preventing arbitrarily large downward velocity from building up during long falls and causing tunneling artifacts.

- **Slope limit** — A maximum surface angle (from horizontal) above which the controller treats a surface as a wall rather than a walkable floor.

- **Step offset** — A maximum obstacle height the controller will automatically step over during horizontal movement, enabling smooth navigation over stair nosings and threshold bumps.

- **Intended velocity** — The velocity the player wishes to move at, before collision resolution.

- **Resolved motion** — The actual movement that occurred after the controller swept the capsule and adjusted for all collisions encountered.

- **Root motion** — A technique where character animation data encodes position changes in a root bone, and the engine extracts that data to drive the character's world position.

- **Scripted motion** — Character position driven entirely by code-defined velocity and collision, with animation playing as visual-only decoration.

- **Camera pivot** — A world-space transform object that the camera is parented to (or that the camera tracks), used to rotate and position the camera independently of the character's orientation.

- **Exponential decay smoothing** — A frame-rate-independent smoothing formula `lerp(a, b, 1 - exp(-k * dt))` that produces consistent lag regardless of frame rate.

- **Camera collision avoidance** — Pulling the follow camera forward when a raycast or sphere cast from the character pivot to the desired camera position detects world geometry, preventing the camera from clipping inside walls.

- **Air control** — A reduced influence of player input on horizontal movement while airborne, modeling the lower steering ability a character has in the air versus on the ground.

- **External velocity** — Velocity applied to the character by the game world (knockback, launch pads, conveyors) rather than by player input, typically maintained as a separate component of the velocity accumulator.

---

## Going Deeper

**Before moving to L10:**

- Implement a first-person controller variant of the same system. The camera math is simpler (camera is parented to the character's head position, no follow lag needed), but the input feel differences are instructive. Notice how the same input code feels completely different when the camera is that close.

- Add a second locomotion state: a sprint that doubles move speed and a crouch that halves it and reduces the capsule height. Reducing the capsule height while crouching teaches you about maintaining the capsule center correctly so the character does not teleport vertically.

- Study Godot's `CharacterBody3D.move_and_slide()` documentation in detail, or Unity's `CharacterController.Move()` plus its `SimpleMove` variant. Read the actual parameter descriptions — slope limit, step offset, skin width — and test each one experimentally. You will understand why the defaults are set where they are.

- Watch a GDC talk on character movement from a shipped game (several are publicly available). Pay attention to how much time experienced engineers spend on edge cases: wall-running, ladder climbing, moving platforms, water buoyancy. Each one is a separate state in the same state machine you have been building.

- Implement a moving platform: a platform that translates on a path. The character should ride it — when the platform moves, the character should move with it. This forces you to think about the difference between the character's velocity in world space versus the velocity relative to the surface it is standing on. It is harder than it sounds.

---

You have now built the engine of a playable character — the thing that lets a human being reach into the screen and affect the world. But a character controller alone does not make a game. It makes a prototype test chamber: a flat plane, a box to jump onto, nothing that means anything.

L10 is where meaning enters. In the final rung, you take the character you can now move, the assets you learned to import in L08, the transforms and collision geometry you understand from the rungs below, and you compose them into an actual level — a space with intent, with a beginning and an end, with things to discover and obstacles to overcome. You will learn how levels are blocked out, how lighting sells a mood, how navigation and player guidance work without handholding, and what it means to ship a 3D environment that another human can walk through and understand. The character controller is the instrument. L10 is the first piece of music.

