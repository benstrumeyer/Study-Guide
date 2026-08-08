# L02 — Newton's Laws, Gravity, and Integrating Motion with Explicit Euler

> **The universe charges interest every frame**: understanding how forces accumulate into acceleration, and how to integrate that acceleration into believable motion.

**Tier:** Beginner  ·  **Lesson handle:** Implement a projectile (or a jump arc) that accelerates under gravity and slows under linear drag using explicit Euler, with a jump implemented as an instantaneous upward impulse.

---

## Intuition

Imagine you are standing on a frozen lake holding a bowling ball. You push the ball away from you. Two things happen simultaneously: the ball slides across the ice in one direction, and you slide in the opposite direction. Nobody told the universe to do that — it just did, because forces always come in pairs and momentum is always conserved.

Now imagine the ice isn't perfectly frictionless. Every second the ball rolls, the surface grabs it just a little. Its speed bleeds away gradually, not all at once. The friction is a continuous force opposing motion. You could model it as a tiny backward push applied every single frame of the ball's journey.

Finally, imagine you drop the ball from your hand. Gravity doesn't wait for you to press a button — it starts pulling immediately, accelerating the ball downward 9.8 meters per second for every second it falls. After one second it's doing 9.8 m/s downward. After two seconds, 19.6 m/s. That relentless accumulation is what makes falling feel heavy and inevitable.

All of game physics is built on those three pictures: forces come in pairs (Newton's Third), objects resist changes to their motion proportional to their mass (Newton's Second — F = ma), and an object in motion stays in motion unless acted on by a force (Newton's First). Your job as a physics programmer is to simulate these ideas one small timestep at a time.

Explicit Euler integration is the simplest way to do that bookkeeping. Think of it as updating a spreadsheet once per frame: row one is your forces, row two is your acceleration derived from those forces, row three is your velocity updated by that acceleration, row four is your position updated by that velocity. Every frame you fill in the next row. The result isn't perfect — the spreadsheet accumulates small rounding errors — but for a beginner lesson about jumping and falling, it is entirely sufficient.

---

## What's Actually Happening

### Newton's Three Laws (in plain English)

**First Law — Inertia.** An object that isn't being pushed keeps doing whatever it's already doing. If your spaceship is drifting at 200 m/s to the right in a vacuum, it will keep drifting at exactly 200 m/s to the right forever, unless a rocket fires or something hits it. In code terms, if no forces act this frame, velocity does not change.

**Second Law — F = ma.** When a force does act, it doesn't directly change position. It changes *acceleration*. Acceleration then changes velocity. Velocity then changes position. There are two hops between force and position. This is the fundamental chain: force → acceleration → velocity → position. The heavier the object (more mass), the more force you need to produce the same acceleration. A shopping cart and a freight train can have the same net force applied to them but the freight train barely notices. Rearranging F = ma gives us a = F / m, which is what we actually compute in code.

**Third Law — Action and Reaction.** Every force has an equal and opposite counterpart. When gravity pulls your player down, the player's mass is technically pulling the planet up by the same amount — but the planet is so massive that its resulting acceleration is unmeasurably tiny. In game physics we almost always model only the forces that matter to the objects we care about and ignore reaction forces on the environment. This is fine and correct for nearly every game.

### Mass

Mass is a scalar (a single number, not a vector). It measures how much an object resists being accelerated. A mass of 1 kg needs 1 N of force to reach 1 m/s² of acceleration. A mass of 10 kg needs 10 N to reach the same acceleration. In game code, mass lives as a property on each body. Choosing the right mass values is partly physics and partly feel — a realistic human might be 70 kg but you might dial that up or down until the jumping arc looks satisfying.

One convenient pattern is to store *inverse mass* (1 / mass) instead of mass directly. Division is slower than multiplication, and you divide by mass every single frame. Pre-computing the reciprocal once is a free win. An object with infinite mass (a static wall, a floor) gets inverse mass of zero, which neatly prevents any force from accelerating it.

### Force as a Vector

A force isn't just a magnitude — it has a direction. Gravity pulls downward. A rocket thrust pushes in whatever direction the rocket nozzle points. A wind gust pushes sideways. In 2D, a force is a two-component vector (Fx, Fy). In 3D it's three components (Fx, Fy, Fz). The direction encodes where the push is going, and the magnitude (the length of the vector) encodes how hard.

When multiple forces act on an object in the same frame — gravity pulling down, a wind pushing right, an explosion pushing diagonally — you simply add all those force vectors together to get the net force. Vector addition is component-wise: just add each component separately. The resulting single vector is the net force, which you then divide by mass to get the net acceleration.

```
// Pseudocode — collecting forces for one frame
net_force = Vector2(0, 0)
net_force += Vector2(0, -mass * GRAVITY)  // gravity
net_force += wind_force                   // environmental wind
net_force += thrust_force                 // player-controlled thrust
// ... any other forces

acceleration = net_force / mass
```

This pattern — zeroing the force accumulator at the start of each frame, adding each force source, then deriving acceleration — is called the *force accumulator* pattern. It is the backbone of every physics engine you will ever work with.

Most engines expose this pattern directly as an API rather than making you build it. Unity's `Rigidbody.AddForce` is the accumulator in practice — every call this frame adds into the same internal total, which the engine integrates once in `FixedUpdate`:

```csharp
void FixedUpdate()
{
    rb.AddForce(Vector3.down * rb.mass * GRAVITY);      // gravity contribution
    rb.AddForce(-rb.linearVelocity * dragCoefficient);  // linear drag

    if (jumpPressed)
        rb.AddForce(Vector3.up * jumpImpulse, ForceMode.Impulse); // instantaneous
}
```

Note the `ForceMode.Impulse` argument on the jump call — it tells Unity to apply that vector as an instantaneous velocity change rather than a continuous force, which is exactly the force-vs-impulse distinction covered below.

### Gravity as a Constant Downward Acceleration

Gravity on Earth produces a downward acceleration of approximately 9.8 m/s² for every object regardless of mass (famously demonstrated by dropping a feather and a hammer on the Moon). This means you can model it in two equivalent ways:

1. As a force: `gravity_force = Vector2(0, -mass * 9.8)`. Divide by mass when computing acceleration and the mass cancels out perfectly.
2. Directly as an acceleration: `gravity_acceleration = Vector2(0, -9.8)`. Skip the force step entirely and just add it to the acceleration each frame.

Most game engines use option 2 internally — they expose a global gravity vector and add it to every body's acceleration each frame without multiplying by mass first. Either way the math works out identically. In your hand-rolled physics code, option 2 is simpler.

Real gravity is 9.8 m/s², but "real" rarely means "fun." Platform games typically use much stronger gravity (30–50 m/s² in world units) to make jumps snappier. The unit choice matters: if your world is measured in pixels rather than meters, 9.8 pixels/s² is imperceptibly slow. Scale gravity to match your coordinate system and desired feel, not the physics textbook.

### Accumulating Forces into Net Force Per Frame

The key discipline: every physics body maintains a *force accumulator* vector, initialized to zero at the start of each physics update. Every system that wants to push the body — gravity, springs, player input, wind, explosions — adds its force contribution to this accumulator. At the end of the accumulation phase, you divide by mass to get acceleration. You then integrate (see below). Then you zero the accumulator again before the next frame.

This means forces from different systems don't need to know about each other. The wind system just calls `body.add_force(wind_vector)`. The gravity system calls `body.add_force(gravity_vector)`. The engine adds them all up. Clean, composable, correct.

### Explicit (Forward) Euler Integration

Integration here means: given a rate of change and a starting value, compute the new value after a small time step. Velocity is the rate of change of position. Acceleration is the rate of change of velocity. So:

```
// Explicit Euler — the "forward" variant
velocity = velocity + acceleration * delta_time
position = position + velocity * delta_time
```

That's it. Two lines. You use the *current* acceleration to update velocity, then the *updated* velocity to update position. This is "forward" Euler because you're stepping forward from where you are now.

The word "explicit" means the new state depends only on the current state — you don't need to solve an equation involving the future state to advance the simulation. That makes it simple to implement but introduces a subtle stability problem we will discuss in the Pitfalls section.

The crucial mental model: each frame, you're approximating a curve with a straight line. If you're moving at 5 m/s right now, Euler assumes you'll keep moving at exactly 5 m/s for the next delta_time seconds, then recalculate. If delta_time is small, that straight-line approximation hugs the real curve closely. If delta_time is large — say, your game hitches and a frame takes 0.5 seconds — that approximation can be wildly wrong. This is the core limitation of explicit Euler, and it motivates the better integrators you'll study in L03.

### Impulses: Instantaneous Velocity Changes

A force is applied continuously over time. Push a ball for one second and it gains one second's worth of acceleration. An *impulse* is a force applied for an infinitesimally short time — the mathematical limit of a very large force applied for a very short duration. The practical result: an impulse changes velocity instantly, in a single frame, without going through the force accumulator at all.

Jumps are the canonical game example. When the player presses the jump button, you don't apply an upward force and wait for it to build velocity over several frames. You immediately set or add to the vertical velocity:

```
// Impulse-style jump
if jump_button_pressed:
    velocity.y += jump_impulse  // e.g. +15 m/s upward
```

The impulse bypasses the mass/force machinery and directly modifies velocity. This gives you immediate, responsive feel. If you want mass to matter (heavier characters jump lower), you scale the impulse: `jump_impulse = jump_impulse_base / mass` — which is exactly the same dimensional analysis as F = ma.

Other impulse examples: a bullet hitting an enemy, a trampoline bounce, a grenade explosion's knockback. Any time you want an "instant kick" rather than a gradual push, reach for an impulse.

### Linear Drag (Damping)

Drag is a force that opposes motion. In the real world, aerodynamic drag is proportional to velocity squared, which is accurate but more complex to implement. *Linear drag* (also called linear damping) approximates it as proportional to velocity directly:

```
drag_force = -velocity * drag_coefficient
```

The negative sign is critical — drag always opposes the direction of motion. If you're moving right, drag pushes left. If you're moving up, drag pushes down.

A drag coefficient of 0 means no drag (objects coast forever). Higher values bleed speed faster. Typical game values depend heavily on your scale, but something in the range 0.5 to 5.0 is common for ground-based movement, and much lower (0.01 to 0.1) for aerial physics where you want flight to feel floaty.

You can also implement drag as a simple damping multiplier instead of a force:

```
// Alternative: multiply velocity directly each frame
velocity = velocity * (1.0 - drag_coefficient * delta_time)
```

This achieves exponential decay of velocity and sidesteps the force accumulator entirely. It's a common shortcut in game code. The two approaches are not identical mathematically, but for small delta_time and typical drag values they're close enough that most games use whichever is simpler to tune.

---

## The Workflow (copy this)

Here is the explicit per-frame sequence for a physics body using force accumulation and explicit Euler:

**1. Zero the force accumulator.**
```
body.net_force = Vector2(0, 0)
```

**2. Apply all continuous forces.**
```
// Gravity (as a force)
body.net_force += Vector2(0, -body.mass * GRAVITY)

// Linear drag
body.net_force += -body.velocity * DRAG_COEFFICIENT
```

**3. Compute acceleration from net force.**
```
acceleration = body.net_force * body.inverse_mass
// (same as net_force / mass, but using pre-stored inverse)
```

**4. Integrate velocity (explicit Euler).**
```
body.velocity += acceleration * delta_time
```

**5. Apply any impulses (instantaneous velocity changes).**
```
// Jumps, bounces, explosions — added directly to velocity
// If the jump button was pressed this frame:
if jump_triggered:
    body.velocity.y += JUMP_IMPULSE
```

**6. Integrate position (explicit Euler).**
```
body.position += body.velocity * delta_time
```

**7. Resolve constraints (collisions, floor clamping, etc.) — covered in later rungs.**

**8. Render the body at its new position.**

Note that impulses in step 5 come after velocity integration but before position integration. This matters: an impulse applied in the middle of position integration correctly affects the position update this frame, giving responsive, zero-delay feel for jumps.

Some implementations apply impulses in step 4 (before position integration), some in step 5. The difference is tiny for short impulses like a jump and large for sustained interactions. The order above is conventional for game physics.

---

## Produce the Artifact

Your goal: implement a 2D object (a ball, a character capsule, whatever you like) that:

- Accelerates downward under gravity every frame.
- Slows horizontally under linear drag.
- Can receive an upward impulse on a key press (the jump).
- Draws its position to the screen so you can see the arc.

You should be able to do this in any environment: raw HTML Canvas with JavaScript, Pygame, Godot's `_physics_process`, a Unity `FixedUpdate`, or even a terminal that prints position values. Choose the one you can run right now.

### Step 1: Define constants

```
GRAVITY         = 30.0      // m/s² downward (tune for feel)
DRAG_COEFFICIENT = 0.5      // linear drag on horizontal velocity
JUMP_IMPULSE    = 15.0      // m/s upward on jump keypress
MASS            = 1.0
INVERSE_MASS    = 1.0 / MASS
```

Start with these values. You will tune them after you see the first arc.

### Step 2: Initialize state

```
position = Vector2(screen_center_x, ground_y)
velocity = Vector2(5.0, 0)  // start moving right at 5 m/s
```

Give the object an initial horizontal velocity so you can watch the drag slow it down over time.

### Step 3: Implement the update function

```
function update(delta_time):
    // Step 2: accumulate forces
    net_force = Vector2(0, 0)
    net_force.y -= MASS * GRAVITY           // gravity
    net_force.x -= velocity.x * DRAG_COEFFICIENT  // horizontal drag

    // Step 3: derive acceleration
    acceleration = net_force * INVERSE_MASS

    // Step 4: integrate velocity
    velocity += acceleration * delta_time

    // Step 5: jump impulse
    if jump_key_just_pressed():
        velocity.y += JUMP_IMPULSE

    // Step 6: integrate position
    position += velocity * delta_time

    // Clamp to floor so the object doesn't fall forever
    if position.y <= ground_y:
        position.y = ground_y
        velocity.y = 0.0  // simple floor response — no bounce yet
```

### Step 4: Run it and observe

Run the simulation. You should see:

- The object move right while immediately curving downward under gravity.
- Horizontal speed gradually decaying from the drag.
- Pressing jump sends the object upward, then gravity curves it back down into a parabolic arc.
- The arc looks roughly like a thrown ball — faster at the peak of horizontal motion, slower at the peak of vertical motion.

### Step 5: Tune it

Change the constants one at a time and re-run:

- Double GRAVITY. The arc becomes snappier and heavier — the object falls faster.
- Set DRAG_COEFFICIENT to 0. The object coasts horizontally forever.
- Set JUMP_IMPULSE to 5. The jump is weak and puny. Set it to 25 — feels like super-jump.
- Try MASS = 10 with the same forces. Because gravity is modeled as `MASS * GRAVITY`, the acceleration stays the same — this is correct, all masses fall at the same rate under gravity. Now reduce JUMP_IMPULSE and notice the jump is weaker per unit of impulse relative to the heavier body.

### Step 6: Verify the parabola

At the peak of a jump arc with no horizontal drag, the vertical velocity should be exactly zero — the object momentarily stops going up before gravity pulls it back down. Add a debug print:

```
print("vy:", velocity.y, "  px:", position.x, "  py:", position.y)
```

Watch `vy` start positive (upward), decrease each frame as gravity acts, hit zero at the peak, then go negative (downward). If you see this pattern, your integration is correct.

You have now produced the lesson artifact. Gravity pulls, drag damps, and a jump impulse launches the arc.

---

## Pitfalls

**1. Applying gravity as a constant velocity addition rather than acceleration.**

Writing `velocity.y -= 9.8 * delta_time` directly is fine — it's equivalent to `velocity.y -= GRAVITY * delta_time` where GRAVITY encodes both the constant and the mass cancellation. The mistake is writing `velocity.y -= 9.8` *without* multiplying by delta_time. That means the gravity effect is framerate-dependent: at 60 fps you subtract 9.8 every 16ms, at 30 fps every 33ms. The object falls twice as fast at lower framerates.

*Fix:* Always multiply force/acceleration contributions by delta_time when integrating. Every term that changes velocity or position must be scaled by the timestep.

**2. Forgetting to zero the force accumulator each frame.**

If you keep adding to net_force without resetting it, forces accumulate across frames. Gravity doubles every frame, then quadruples, then the object accelerates to infinity in a few seconds.

*Fix:* Zero net_force at the very start of each physics update, before any force is added.

**3. Integrating position with the *old* velocity instead of the updated velocity.**

In explicit Euler, the order is: update velocity first, then use the updated velocity to update position. If you accidentally swap the lines:

```
// WRONG ORDER
position += velocity * delta_time  // uses old velocity
velocity += acceleration * delta_time
```

You get "symplectic Euler" (which is actually more stable — we'll cover that in L03), but it's not what you intended and the energy behavior is different. Know which variant you're implementing.

*Fix:* In explicit Euler, velocity is updated before position. Update velocity, then position.

**4. Using a variable delta_time directly with explicit Euler for game-affecting physics.**

If your game stutters and delta_time spikes to 0.5 seconds, explicit Euler wildly overshoots. An object moving at 10 m/s would teleport 5 meters in a single frame, potentially clipping through walls or launching off the screen.

*Fix:* Cap delta_time to a maximum value (e.g. 0.05 seconds) for now. In L03 you'll learn the fixed-timestep pattern, which solves this more rigorously.

**5. Applying a jump as a continuous force instead of an impulse.**

Beginners sometimes write `net_force.y += JUMP_FORCE` inside the update loop as long as the jump key is held. This makes the character float upward as long as you hold the button rather than producing a ballistic arc.

*Fix:* Jump is a one-frame event. Detect key-just-pressed (not key-held), apply the impulse once to velocity, and do nothing further. Gravity then takes over and naturally curves the arc downward.

**6. Drag coefficient too large, causing velocity reversal.**

If your drag coefficient is very large and delta_time is not tiny, the drag force can exceed the current velocity, causing the object to start moving backward. A box drifting right shouldn't snap left because drag overcorrected.

*Fix:* Clamp the drag force so it can never exceed the current speed. Alternatively use the multiplicative damping form: `velocity *= (1.0 - drag * delta_time)` and ensure `drag * delta_time < 1.0`.

**7. Mass of zero causing division by zero.**

If you accidentally set an object's mass to zero and try to compute `acceleration = net_force / mass`, your program crashes or produces NaN (not-a-number), which then propagates to position and makes the object disappear or teleport.

*Fix:* Store inverse mass, not mass. Objects that should be immovable get `inverse_mass = 0`. Objects that should exist must always have `mass > 0`. Add an assertion if needed.

**8. Treating the y-axis as pointing down when applying gravity.**

In some frameworks (HTML Canvas, many 2D engines), y increases downward. In others (OpenGL, Godot 3D, most 3D engines), y increases upward. If your framework has y-down and you apply `velocity.y -= GRAVITY * delta_time`, you are applying *upward* acceleration — your object will float away.

*Fix:* Before implementing physics, establish your coordinate convention explicitly. If y-down: gravity is `velocity.y += GRAVITY * delta_time`. If y-up: gravity is `velocity.y -= GRAVITY * delta_time`. Comment it in the code.

---

## Terms Used

- **Newton's First Law (Inertia):** An object in motion stays in motion at constant velocity unless acted upon by a net external force. If net force is zero, velocity does not change.

- **Newton's Second Law:** The net force on an object equals its mass times its acceleration (F = ma). Rearranged for code: acceleration = net_force / mass.

- **Newton's Third Law:** Every force has an equal and opposite reaction force. In game physics, this is usually only modeled for the objects we care about; the environment's reaction is typically discarded.

- **Mass:** A scalar property of a body that measures its resistance to acceleration. Units: kilograms (or arbitrary game units). Higher mass → same force → less acceleration.

- **Inverse mass (1/m):** The reciprocal of mass, stored to replace division with multiplication. A body with inverse mass = 0 is effectively infinitely heavy (immovable).

- **Force:** A vector quantity with magnitude and direction, measured in Newtons. Forces cause acceleration, not directly position or velocity change.

- **Net force:** The vector sum of all forces acting on a body in a given frame. The single force that, if applied alone, would produce the same acceleration.

- **Force accumulator:** A per-body vector initialized to zero each frame. All force-applying systems add their contribution here. Cleared at the start of the next frame.

- **Acceleration:** The rate of change of velocity. A vector, measured in m/s². Derived each frame as net_force / mass.

- **Velocity:** The rate of change of position. A vector, measured in m/s. Updated by integrating acceleration over time.

- **Position:** Where the body is in world space. Updated by integrating velocity over time.

- **Integration (in physics simulation):** Numerically advancing the state of a body through time by approximating the continuous equations of motion with small discrete steps.

- **Explicit (Forward) Euler integration:** The simplest integration scheme. Velocity updates using current acceleration, position updates using the newly-updated velocity. Simple but can be unstable at large timesteps.

- **delta_time (dt):** The elapsed time in seconds since the last frame. All integration steps must be scaled by this value for framerate independence.

- **Gravity:** A constant downward acceleration (approximately 9.8 m/s² on Earth). Modeled in games as either a force (mass × g) or a direct acceleration added each frame.

- **Impulse:** An instantaneous change in velocity, applied directly rather than accumulated over frames. Physically, the limit of a large force over a vanishingly short time. Used for jumps, bounces, and explosions.

- **Linear drag (linear damping):** A resistance force proportional to velocity (not velocity squared). Opposes the direction of motion. Causes exponential decay of speed toward zero.

- **Damping coefficient / drag coefficient:** A scalar that controls the strength of linear drag. Larger value = faster speed decay.

- **Parabolic arc:** The curved trajectory a projectile follows under constant gravity and no drag. In pure ballistic motion (no air resistance), this is a perfect parabola.

- **Symplectic Euler (semi-implicit Euler):** An integrator closely related to explicit Euler, discussed in L03. Updates position using the *already-updated* velocity rather than the pre-update velocity. More energy-stable than explicit Euler.

---

## Going Deeper

Before moving to L03, make sure you can answer these from memory without looking at the lesson:

- What is the three-link chain that connects force to position?
- Why does explicit Euler multiply every integration term by delta_time?
- What is the difference between a force and an impulse? Give a real game example of each.
- Why does a 70 kg object and a 7 kg object fall at the same rate under gravity despite having different masses? Trace the math.

**Exercises to reinforce the rung:**

1. Add a horizontal wind force that changes direction sinusoidally over time (`wind_x = sin(time) * WIND_STRENGTH`). Watch the object drift left and right as the wind shifts.

2. Implement "variable gravity" — gravity is stronger when the player is moving downward than when moving upward. This is a common platformer trick (see Super Mario Bros.) that makes jumps feel snappier. Implement it by checking `velocity.y` sign before applying gravity.

3. Add a second body with mass 10 times larger. Give both the same JUMP_IMPULSE. Notice the heavier body jumps lower. Now scale jump impulse by mass (`JUMP_IMPULSE * mass`) and notice they jump equally high again. This is the correct physics.

4. Remove drag and watch the horizontal velocity remain perfectly constant across a hundred frames. Any change you see is either floating point accumulation (tiny, expected) or a bug in your integration.

**Reading:** If you want the mathematical foundation, the Wikipedia article on the Euler method includes a worked example with error analysis that is worth twenty minutes of your time. Erin Catto's "Game Physics" slides from GDC (freely available online) are the canonical game-industry primer and cover integration with excellent intuition.

**Bridging to L03:** You just learned that explicit Euler is simple and works — but it has a dirty secret. Energy is not conserved. A spring simulated with explicit Euler slowly gains energy over time until it explodes. A pendulum gains a fraction of a percent of energy per frame, and after thousands of frames it swings wider than it physically should. For a jumping game this barely matters, but for anything with springy joints, cloth, or soft bodies, explicit Euler is unacceptable. L03 teaches you two fixes: semi-implicit Euler (a trivial one-line change that conserves energy far better) and the fixed-timestep loop (which decouples physics from rendering and makes your simulation reproducible and stable regardless of framerate). Both are standard practice in every shipping physics engine — by the end of L03 your simulation will be ready for real collision response work.
