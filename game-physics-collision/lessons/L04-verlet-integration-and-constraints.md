# L04 — Verlet Integration, Particles and Sticks, and Position-Based Constraints

> **Forget velocity — let position remember everything:** Verlet integration derives motion from where things *were*, and position-based constraints fix what went wrong by nudging points directly into place.

**Tier:** Novice  ·  **Lesson handle:** Build a rope or a small cloth sheet from particles connected by distance constraints, integrated with Verlet and solved by several relaxation passes per tick, with one or more points pinned in place.

---

## Intuition

Imagine you are threading beads onto a piece of elastic cord and then pinning one end to a corkboard. The beads hang, swing, and settle. Now imagine cutting the elastic and replacing it with a rigid wooden stick — the beads can still rotate around the stick's ends, but the distance between them cannot change. That is the mental model for this entire lesson.

In the previous lesson (L03) you stored both **position** and **velocity** for each particle and used semi-implicit Euler to step them forward. Verlet integration throws velocity away entirely. Instead it keeps the *previous* position alongside the *current* position and computes tomorrow's position using those two snapshots. The velocity is implicit — it is "baked into" the gap between where the particle is now and where it was a moment ago. If you have ever watched a ball in a video played frame-by-frame, you already understand this intuitively: the distance the ball moved between two frames encodes its speed.

The bead-and-stick picture goes by the formal name **Position-Based Dynamics** (PBD). It was popularised in a 2006 paper by Müller et al. and subsequently became the dominant approach for ropes, cloth, and ragdolls in real-time games — Unity's cloth component, Unreal's Chaos cloth, and dozens of custom game engines all draw on PBD ideas. The reason it won out over its predecessor (stiff springs) is stability: a stiff spring that is slightly too stiff will explode when the timestep is too large; a distance constraint solved directly on the positions will not. It finds the correct answer geometrically rather than by pushing forces through a differential equation.

The key insight to carry into every section below: **constraints do not apply forces — they move points**. When you discover that two beads are 10% farther apart than the stick allows, you slide each one 5% closer along the line joining them. Done. No force, no acceleration, no velocity update. The velocity is updated implicitly when you look at how far the point moved compared to last frame.

---

## What's Actually Happening

### Verlet Integration from First Principles

Start with the Taylor expansion of position around time *t*:

```
x(t + dt) = x(t) + v(t)·dt + ½·a(t)·dt²  + O(dt³)
x(t - dt) = x(t) - v(t)·dt + ½·a(t)·dt²  + O(dt³)
```

Add both equations together:

```
x(t + dt) + x(t - dt) = 2·x(t) + a(t)·dt²
```

Rearrange to get next position:

```
x(t + dt) = 2·x(t) - x(t - dt) + a(t)·dt²
```

Velocity has dropped out completely. You only need the current position `x_now`, the previous position `x_prev`, and the current acceleration `a` (which is just `force / mass`, or simply `gravity` for a particle with no other forces). Third-order error terms cancel, giving Verlet second-order accuracy in time — the same as symplectic Euler but with a different numerical character. In practice this means it conserves energy more faithfully over long simulations, which is why it has been used in molecular dynamics for decades.

### The Particle State

Each particle in your system stores:

| Field | Type | Meaning |
|---|---|---|
| `pos` | Vec2 or Vec3 | Current position |
| `prev_pos` | Vec2 or Vec3 | Position one timestep ago |
| `pinned` | bool | If true, never move this particle |

That is it. No velocity field. The implicit velocity at any moment is:

```
velocity ≈ (pos - prev_pos) / dt
```

You will never need to write that line in the main loop — it lives inside the Verlet update formula — but understanding it matters for applying damping and for debugging.

### The Verlet Step

Each tick, for every unpinned particle:

```
acceleration = gravity   // (0, -9.8) in world units, or whatever forces apply

temp    = pos
pos     = pos + (pos - prev_pos) + acceleration * dt * dt
prev_pos = temp
```

The three-line pattern is: save current, move current by its own momentum plus forces, store old current as new previous. Pinned particles skip this entirely — `pos` never changes.

One subtlety: damping. Real ropes lose energy to air resistance and internal friction. With semi-implicit Euler you damp by scaling velocity before the position update. With Verlet you damp by shrinking the `(pos - prev_pos)` term before adding it:

```
velocity_estimate = (pos - prev_pos) * damping_factor   // e.g., 0.99
pos = pos + velocity_estimate + acceleration * dt * dt
```

A `damping_factor` of 1.0 is no damping; 0.98 is light; 0.9 is heavy. Keep it between 0.95 and 1.0 for ropes and cloth that still feel alive.

### Distance Constraints and Iterative Relaxation

A **distance constraint** between particle A and particle B says: "the distance between A and B must equal rest length L." After the Verlet step runs, this constraint will almost certainly be violated — gravity pulled something down, the particles drifted. The fix is to **project** A and B back toward each other (or push them apart) until the constraint is satisfied.

The geometric recipe:

```
delta       = B.pos - A.pos
current_len = length(delta)
error       = current_len - rest_length        // positive = too far, negative = too close

// Correction vector: move along the axis between A and B
correction  = delta * (error / current_len) * 0.5

// Apply equally to both (assuming equal mass)
if not A.pinned:  A.pos += correction
if not B.pinned:  B.pos -= correction
```

When A is pinned, the whole correction falls on B (multiply correction by 1.0 instead of 0.5). More generally, the weight each particle receives is proportional to its inverse mass — a heavy particle moves less than a light one.

This is **one pass** of one constraint. Solve it perfectly and you may break a neighboring constraint. Solve that neighbor and you may re-break the first. The solution is iteration: run through every constraint several times per tick. Each pass improves things. After enough passes the system converges to a state where all constraints are approximately satisfied simultaneously. In practice:

- **2–4 passes**: enough for a small rope under slow, smooth motion.
- **8–12 passes**: cloth or a rope under fast motion or high gravity.
- **20+ passes**: ragdolls or stiff cloth where accuracy matters.

The convergence is not guaranteed to be exact — it is an iterative approximation — but for real-time simulation it is more than good enough, and it degrades gracefully: too few passes means the rope looks slightly stretchy rather than exploding.

### Why Constraints Beat Stiff Springs

You might wonder: why not just connect the beads with very stiff springs and use Euler integration? The problem is that stiff springs create a mathematically ill-conditioned system. A spring with stiffness constant `k` and the standard spring force `F = -k * extension` will, if `k` is large enough, oscillate at a frequency that the fixed timestep (say 1/60 s) cannot resolve. The energy builds up instead of being absorbed and the simulation blows up. You can reduce the timestep or use an implicit integrator, but both are expensive.

Constraints bypass the issue entirely. They are not forces — they are geometric projections. There is no stiffness constant that can be set too high. The constraint either satisfies `|AB| = L` or it is iterated closer. The only parameter is iteration count, and making it too low just means mild stretchiness, not instability.

### The Particle-and-Stick Model

A rope is a chain of particles. Each adjacent pair is connected by one distance constraint whose rest length equals the desired segment length. If you have N+1 particles you have N sticks.

```
[P0]---[P1]---[P2]--- ... ---[PN]
```

Pin P0 (or PN, or both). Run Verlet on all unpinned particles. Then iterate constraints. The rope hangs naturally, swings with momentum, and cannot stretch beyond its rest length.

A **cloth sheet** is a 2D grid of particles. In the simplest form each particle is connected to its four axis-aligned neighbors by structural constraints. For better resistance to shearing you also add diagonal constraints. For better resistance to bending you add "skip-one" constraints (connecting particles two steps apart). A 10×10 grid gives 100 particles, roughly 180 structural constraints, 162 shear constraints, and 180 skip constraints — still trivially fast to solve at 60 Hz.

```
[P00]--[P01]--[P02]
  |  \  |  \  |
[P10]--[P11]--[P12]
  |  \  |  \  |
[P20]--[P21]--[P22]
```

### Anchoring and Pinning

Pinned particles have `pinned = true`. During the Verlet step they are skipped. During constraint solving, when one endpoint is pinned, the full correction is applied to the free endpoint. You can have zero pins (a free-floating rope — it will fall and drift), one pin (a hanging rope or flag), or two pins (a rope bridge, or a cloth draped over a frame). You can also change `pinned` at runtime — letting go of an end causes the rope to fall naturally.

### Ragdolls and Angle Constraints

A simple ragdoll is a collection of rigid body parts represented as short, thick sticks. Each joint is a shared particle (or a pair of particles constrained to be coincident). By adding **angle constraints** — which limit how far apart two adjacent sticks can deviate from each other — you get elbows and knees that bend only within biological limits. Angle constraints are more complex to derive than distance constraints, but they follow the same philosophy: compute the violation, then nudge positions to reduce it. This lesson stays with distance constraints, but knowing ragdolls are the same idea one rung up is valuable context.

### Collision During Constraint Solving

Verlet + PBD integrates naturally with collision response: collision is just another constraint. "The particle must not be below the floor" becomes: after the Verlet step, if `pos.y < floor_y`, set `pos.y = floor_y` and optionally adjust `prev_pos.y` to bleed off the vertical component of implicit velocity (friction and bounce). You will explore collision constraints formally in L05, but it is worth knowing now that the constraint-based framework makes collision easy to bolt on.

---

## The Workflow (copy this)

Use this sequence every frame, without exception:

**1. Apply external forces to produce acceleration**

For each unpinned particle, compute `acceleration = gravity + any_other_forces`. For a basic rope or cloth, gravity `(0, -9.8)` or `(0, 0, -9.8)` is all you need.

**2. Verlet integrate all unpinned particles**

```
for each unpinned particle P:
    temp     = P.pos
    P.pos    = P.pos + (P.pos - P.prev_pos) * damping + P.acceleration * dt * dt
    P.prev_pos = temp
```

Do this before constraint solving, not after.

**3. Solve constraints N times (relaxation loop)**

```
for iteration in 0..N:
    for each constraint C (A, B, rest_length):
        delta   = B.pos - A.pos
        dist    = length(delta)
        if dist == 0: continue   // avoid divide-by-zero
        error   = (dist - C.rest_length) / dist
        if not A.pinned: A.pos += delta * 0.5 * error
        if not B.pinned: B.pos -= delta * 0.5 * error
```

`N` is typically 5–10 for a rope and 10–20 for cloth. Start with 10 and tune.

**4. Apply collision constraints (optional at this rung)**

If you have a floor, check each particle and clamp its position above the floor. Adjust `prev_pos` to simulate friction or bounce.

**5. Render**

Draw each particle as a small circle. Draw each constraint (stick) as a line between `A.pos` and `B.pos`. For cloth, draw filled triangles or quads between adjacent particles.

**6. Keep dt fixed**

Use the fixed-timestep accumulator from L03. Verlet requires a consistent `dt` — if `dt` varies, the implicit velocity `(pos - prev_pos)` no longer represents the right time interval and the simulation drifts. If you must change `dt`, rescale: `P.prev_pos = P.pos - (P.pos - P.prev_pos) * (new_dt / old_dt)`.

---

## Produce the Artifact

Your deliverable: a working simulation of either a **rope** (chain of particles) or a **small cloth sheet** (grid of particles), drawn to the screen, with at least one pinned particle, integrating with Verlet and solving distance constraints with several relaxation passes per tick.

### Step 1 — Choose your environment

Any language and framework works: a JavaScript canvas sketch, a Python pygame window, Godot's `_process` loop in GDScript, a Unity `MonoBehaviour` in C#, a Love2D project in Lua. The logic is identical across all of them. Pick whatever you are most comfortable drawing lines and dots in.

### Step 2 — Define the data structures

```
struct Particle:
    pos:      Vec2
    prev_pos: Vec2
    pinned:   bool

struct Constraint:
    a:           int   // index into particles array
    b:           int
    rest_length: float
```

Use arrays or lists. For a rope of 15 particles you will have 14 constraints.

### Step 3 — Initialize a rope

```
num_particles = 15
segment_len   = 20.0   // pixels or world units

particles = []
for i in 0..num_particles:
    p = Particle()
    p.pos      = Vec2(300 + i * segment_len, 100)
    p.prev_pos = p.pos   // start at rest
    p.pinned   = (i == 0)  // pin the left end
    particles.append(p)

constraints = []
for i in 0..num_particles - 1:
    c = Constraint()
    c.a = i
    c.b = i + 1
    c.rest_length = segment_len
    constraints.append(c)
```

### Step 4 — Write the update function

```
gravity  = Vec2(0, 500)   // downward, in pixels/s²
damping  = 0.99
dt       = 1.0 / 60.0
iterations = 10

function update():
    // Verlet integrate
    for each P in particles:
        if P.pinned: continue
        vel       = (P.pos - P.prev_pos) * damping
        temp      = P.pos
        P.pos     = P.pos + vel + gravity * dt * dt
        P.prev_pos = temp

    // Relax constraints
    for iter in 0..iterations:
        for each C in constraints:
            A = particles[C.a]
            B = particles[C.b]
            delta = B.pos - A.pos
            dist  = length(delta)
            if dist < 0.0001: continue
            error = (dist - C.rest_length) / dist
            correction = delta * error * 0.5
            if not A.pinned: A.pos += correction
            if not B.pinned: B.pos -= correction
```

### Step 5 — Render

```
function draw():
    for each C in constraints:
        draw_line(particles[C.a].pos, particles[C.b].pos, color=WHITE)
    for each P in particles:
        draw_circle(P.pos, radius=4, color=RED if P.pinned else YELLOW)
```

### Step 6 — Verify the rope behaves correctly

Run the simulation. You should see:
- The rope hangs in a catenary curve (a gentle U-shape, not a straight diagonal).
- When you grab the free end (move it by setting `pos` and `prev_pos` together to preserve implicit velocity) and release it, it swings and settles.
- Increasing the iteration count makes the rope stiffer and less stretchy.
- Decreasing it makes it look rubbery or noodle-like.

### Step 7 — Extend to cloth (optional upgrade)

Replace the chain with a grid. Add four constraints per interior particle (up, down, left, right). Optionally add diagonal constraints (upper-left, upper-right, lower-left, lower-right). Pin the top row. Watch the cloth drape.

```
rows = 10
cols = 10
spacing = 20.0

// Build particles
for row in 0..rows:
    for col in 0..cols:
        p = Particle()
        p.pos = Vec2(col * spacing + 200, row * spacing + 50)
        p.prev_pos = p.pos
        p.pinned = (row == 0)   // pin entire top row
        particles.append(p)

// Horizontal constraints
for row in 0..rows:
    for col in 0..cols-1:
        a = row * cols + col
        b = row * cols + col + 1
        add_constraint(a, b, spacing)

// Vertical constraints
for row in 0..rows-1:
    for col in 0..cols:
        a = row * cols + col
        b = (row+1) * cols + col
        add_constraint(a, b, spacing)
```

A 10×10 cloth with 10 relaxation iterations runs comfortably at 60 Hz on any modern machine.

### Self-check questions

Answer these without looking at your code:

1. What two fields does a Verlet particle store instead of position + velocity?
2. What happens to the rope if you set `iterations = 1`? Why?
3. If A is pinned and B is free, what fraction of the constraint correction does B receive?
4. What does increasing `damping` (toward 1.0) do? What does decreasing it do?
5. How would you let go of a pinned particle at runtime?

If you can answer all five confidently, you own the lesson handle.

---

## Pitfalls

**1. Forgetting to save `prev_pos` before overwriting `pos`**

The classic three-line Verlet pattern is: save `temp = pos`, compute new `pos`, then set `prev_pos = temp`. If you write `prev_pos = pos` first (before updating `pos`), you lose the previous frame's data and the particles teleport.

*Fix:* Always follow the order: `temp = pos` → update `pos` → `prev_pos = temp`. A helper function that encapsulates this in one place eliminates the mistake permanently.

---

**2. Initialising `prev_pos` differently from `pos`**

If a particle starts with `prev_pos` equal to anything other than `pos`, it will appear to have a nonzero initial velocity — it will immediately shoot off in the implied direction. This is especially sneaky when you construct particles in a loop and forget to set `prev_pos`.

*Fix:* Always set `prev_pos = pos` at spawn time. If you want to give a particle an initial velocity `v`, set `prev_pos = pos - v * dt`.

---

**3. Using a variable timestep with Verlet**

Semi-implicit Euler handles variable `dt` cleanly — velocity just scales. Verlet does not, because the implicit velocity `(pos - prev_pos)` represents a displacement over exactly one `dt`. If `dt` changes, the velocity implied by the position delta is wrong and energy is injected or drained.

*Fix:* Always use a fixed timestep with a remainder accumulator (L03 pattern). If for some reason `dt` must change, rescale: `prev_pos = pos - (pos - prev_pos) * (new_dt / old_dt)`.

---

**4. Divide-by-zero when two particles coincide**

The constraint correction divides by `length(delta)`. If two particles land on exactly the same position (which can happen when initialising a collapsed rope or after a bad teleport), `length(delta) == 0` and you get NaN that propagates to every particle.

*Fix:* Guard with `if dist < epsilon: continue` or `if dist < epsilon: dist = epsilon`. The epsilon can be very small (0.0001 in pixel-space) — you just need to avoid the exact zero.

---

**5. Applying the full correction to both particles when one is pinned**

The standard equal-mass correction applies `0.5 * correction` to each end. When one end is pinned, you skip the pinned particle but still apply only `0.5 * correction` to the free end — giving you half the fix when you need the full fix.

*Fix:* When one particle is pinned, apply `1.0 * correction` (the full amount) to the free particle. In the general case with different masses, the weight each particle receives is `inverse_mass_A / (inverse_mass_A + inverse_mass_B)` for B and the reciprocal for A; a pinned particle has infinite mass (inverse mass of 0), so it takes 0 of the correction and the free particle takes all of it.

---

**6. Too few relaxation iterations causing a rubbery rope**

A rope under strong gravity or fast acceleration needs enough iterations to propagate corrections from the pin point down to the tail. With only 1–2 iterations, corrections starting at the top do not reach the bottom in one tick, and the rope stretches noticeably.

*Fix:* Increase iteration count. A rough rule: you need at least as many iterations as you have segments for the correction to propagate fully in one tick. For a 15-segment rope, 10–15 iterations is a good starting point. Profile first — for small simulations, even 50 iterations is cheap.

---

**7. Solving constraints in a fixed order causing directional bias**

If you always iterate constraints in the same order (say, top-to-bottom for a rope), corrections tend to propagate better downward than upward. The rope looks lopsided under certain forces.

*Fix:* Alternate between forward and backward passes each tick, or shuffle the constraint order each frame. Alternating passes is a classic technique — it is called **Gauss-Seidel with alternating sweeps** and visibly reduces directional artifacts.

---

**8. Thinking of constraints as springs**

It is tempting to model a constraint as a very stiff spring with high `k`. This works just well enough to be misleading, then fails catastrophically when `k` is too high or `dt` changes slightly.

*Fix:* Commit to the projection model. The correction is purely geometric: compute the error in position space, move positions to eliminate it. There is no spring constant. If you want softness (compliant constraints), you can add a stiffness scalar `s ∈ (0,1]` and multiply the correction by it, but start with full stiffness (`s = 1.0`) until you understand the stable range.

---

## Terms Used

- **Verlet integration** — A second-order numerical integration method that computes the next position from the current and previous positions, eliminating the need to explicitly store velocity. Derived from adding the forward and backward Taylor expansions of position.

- **Position-Based Dynamics (PBD)** — A simulation framework introduced by Müller et al. in 2006 in which the state of each particle is its position (not velocity), forces are applied to compute a predicted position, and constraints are satisfied by directly adjusting positions.

- **Implicit velocity** — The velocity encoded by the difference `(pos - prev_pos) / dt` in a Verlet simulation. Not stored explicitly; derived from the two position snapshots whenever needed.

- **Distance constraint** — A rule stating that the distance between two particles must equal a specified rest length. Enforced by projecting both particles along the axis between them until the rule is satisfied.

- **Rest length** — The target distance a constraint wants to maintain between its two particles. Named by analogy with a spring's natural length.

- **Iterative relaxation (Gauss-Seidel)** — The technique of solving a system of constraints one at a time, repeatedly, until the combined effect converges to an approximate solution. Each pass reduces residual error; more passes give better convergence.

- **Pinned particle** — A particle with infinite effective mass whose position is held fixed throughout the simulation. Skipped during integration; contributes zero to constraint corrections.

- **Damping factor** — A scalar (between 0 and 1) multiplied against the implicit velocity before the Verlet position update, simulating energy loss from friction or air resistance.

- **Particle-and-stick model** — A representation of deformable objects (ropes, cloth, ragdolls) as a set of point masses (particles) connected by inextensible links (constraints). The sticks are not rigid rods — they are constraints that resist changes in length.

- **Catenary** — The curve a hanging rope or chain forms under gravity when pinned at both ends (or one end). A useful visual test: if your simulated rope hangs in a catenary rather than a straight line, the physics are plausible.

- **Structural constraint** — In cloth simulation, a constraint between directly adjacent particles (horizontally or vertically). Resists stretching.

- **Shear constraint** — In cloth simulation, a constraint between diagonally adjacent particles. Resists in-plane shearing deformation.

- **Bend constraint** — In cloth simulation, a constraint connecting particles two steps apart (skipping one neighbor). Resists out-of-plane bending; gives cloth stiffness against folding.

- **Inverse mass** — The quantity `1/mass` used in constraint weighting. A pinned particle has inverse mass of 0 (infinite mass). Heavier particles receive a smaller share of the constraint correction.

- **Constraint stiffness** — An optional scalar multiplied against the correction, reducing how aggressively a constraint is enforced. A stiffness of 1.0 is full enforcement; less than 1.0 allows some softness. Not to be confused with a spring constant — it lives in position space, not force space.

---

## Going Deeper

**Before the next rung, practice these:**

- Build the rope first. Get it hanging, swinging, and settling correctly. Then try pinning both ends and watching it form a bridge shape.
- Add mouse interaction: when the mouse button is held, move the nearest unpinned particle to the mouse position by setting both `pos` and `prev_pos` to the cursor location (so you do not inject spurious velocity). Release and watch it swing.
- Experiment with `iterations`. Drop it to 1 — watch the rope stretch. Raise it to 30 — watch it become almost rigid. Note that high iteration count for a long rope is how you approximate an inextensible constraint without paying for a direct solver.
- Try adding a second pinned point mid-rope by changing a middle particle's `pinned` to `true` at runtime. Watch the rope hang in two arcs.
- Extend to cloth. Add a wind force (a horizontal acceleration applied only to unpinned particles) and watch the cloth billow.
- Read about the **Extended Position-Based Dynamics (XPBD)** paper by Macklin et al. (2016). It extends PBD by making constraint stiffness physically meaningful and timestep-independent — it is the foundation of modern game-engine cloth (Chaos in Unreal, Jolt Physics, etc.).

**Resources worth your time:**

- Jakobsen, Thomas. "Advanced Character Physics." IO Interactive (2001). Freely available online. The original article that popularised Verlet + constraints for game character simulation. Short, readable, and historically significant.
- Müller et al., "Position Based Dynamics," *Journal of Visual Communication and Image Representation* 18(2):109–118, 2007. The formal paper. Dense but accessible after this lesson.
- *Game Physics Pearls* (Chapter on PBD) — a practical, code-heavy treatment.
- Any "rope physics tutorial" in JavaScript/canvas — there are dozens on Codepen and YouTube, and comparing your implementation to others is a great debugging tool.

**Bridging to L05:**

You now have a system of particles that move coherently and satisfy length constraints. What you do not have is any awareness of the world around them. A rope that swings through a solid wall does not notice the wall. A cloth particle that falls below the floor keeps falling. L05 — Collision Detection with Simple Shapes — addresses exactly this. You will learn to detect when two geometric primitives (circles, AABBs, line segments) overlap and compute the penetration vector needed to separate them. From there, a collision response is just another constraint: "the particle must not be inside this shape," enforced in the same iterative relaxation loop you built today. The infrastructure you just wrote is ready for it. All you need is the geometry.
