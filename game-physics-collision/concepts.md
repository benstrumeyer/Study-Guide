# Game Physics & Collision — Simulating Motion and Contact
## The CONCEPTS Ladder

This ladder maps the terrain from zero to mastery across ten rungs. Each rung names the idea cluster you must own at that level, pairs it with a concrete proof artifact — the "handle" — that demonstrates you actually own it, and points to the matching lesson where you work through the material. The rungs are ordered by logical dependency: each one builds on the vocabulary and intuitions established below it. You cannot skip rungs because the concepts stack; a gap at rung 3 will silently corrupt your understanding of everything from rung 5 onward.

---

## Rung 1 · [Beginner] The Game Loop and Moving a Thing

**Concept cluster:** The game loop (update then render); the simulation tick and frames; delta time (dt) as seconds-per-frame; position and velocity as 2D/3D vectors; updating position by velocity * dt; frame-rate independence; world units vs screen pixels and coordinate conventions; the distinction between kinematics (describing motion) and dynamics (the forces that cause it).

The game loop is the heartbeat of every real-time simulation. Each iteration the world is updated by one "tick" and then drawn to the screen. The critical insight at this rung is that the amount of real time that elapsed since the last tick — delta time, `dt`, measured in seconds — must be multiplied into any positional change. Without this, an object moving 5 units per tick on a 30 fps machine covers half the ground of one running at 60 fps; it will also cover wildly different distances depending on load spikes. Frame-rate independence is not an optimization — it is the minimum bar for a simulation that behaves consistently across hardware.

Equally important is the vocabulary: position and velocity are vectors (not scalars), coordinates have a defined handedness and origin, and world units are chosen so that `1 unit ≈ 1 meter` aligns with physical constants like gravity later. Kinematics — the pure description of how position changes — is separated from dynamics — the study of why. This rung is entirely kinematic; forces and causes begin on rung 2. See **L1**.

**Handle:** Make an object glide across the screen at a constant real-world speed (e.g. 200 units/sec) that looks identical whether the game runs at 30, 60, or 144 fps.

---

## Rung 2 · [Beginner] Forces, Acceleration, and Explicit Euler

**Concept cluster:** Newton's three laws; mass; force as a vector; acceleration = force / mass (F = ma); gravity modeled as constant downward acceleration; accumulating multiple forces into a net force per frame; explicit (forward) Euler integration — update velocity from acceleration, then position from velocity; impulses (instantaneous velocity changes, like a jump) vs continuous forces; linear drag/damping.

Forces are the mechanism by which the physical world reaches in and changes velocity. This rung introduces the full chain: you accumulate forces each tick (gravity, a wind push, a spring pull) into a net force, divide by mass to get acceleration, and integrate twice — acceleration into velocity, velocity into position — to get where the object moves. This process is called explicit (or forward) Euler integration: you use the state at the start of the tick to project forward.

The distinction between a continuous force and an impulse matters immediately in practice. A jump is not a force that runs for several frames — it is a single instantaneous velocity change applied once. Linear drag (damping proportional to velocity, often implemented as `velocity *= (1 - drag * dt)`) prevents unbounded acceleration and gives you the first tool for tuning feel. The pathology of explicit Euler — energy gain under certain conditions — is visible with stiff springs even at this rung and is the motivating problem for rung 3. See **L2**.

**Handle:** Implement a projectile (or a jump arc) that accelerates under gravity and slows under linear drag using explicit Euler, with a jump implemented as an instantaneous upward impulse.

---

## Rung 3 · [Novice] Stable Stepping: Semi-Implicit Euler and the Fixed Timestep

**Concept cluster:** Why explicit Euler injects energy and destabilizes springs/orbits; semi-implicit (symplectic) Euler — integrate velocity first, then use the new velocity for position; the fixed timestep and why variable dt breaks repeatability and stability; the accumulator pattern (consume real time in fixed-size chunks); decoupling simulation rate from render rate; interpolating/extrapolating rendered state between physics ticks; the "spiral of death" and how to clamp it.

Explicit Euler's energy-injection flaw is not just theoretical: a spring simulated with a large variable dt will visibly grow in amplitude and eventually explode. The fix is surprisingly small: update velocity before position, using the new velocity for the positional step. This variant — semi-implicit or symplectic Euler — is energy-conserving for linear systems and stable for the kinds of forces typical games use, at a cost of zero additional computation.

The fixed timestep is the other half of stability. Running the physics loop at a fixed step (commonly 50 Hz or 60 Hz) decouples simulation quality from render frame rate. The accumulator pattern lets real elapsed time pile up and be consumed in fixed-size bites: if 25 ms of real time elapsed and your tick is 16.67 ms, you run one tick and carry 8.33 ms forward. The rendered state is then linearly interpolated between the previous and current physics state, producing smooth visuals even when ticks don't align with frames. The "spiral of death" — where a slow frame triggers more ticks, which slow the frame further — is tamed by clamping the maximum time consumed per frame. These patterns are the bedrock of every serious simulation and a direct prerequisite for the determinism explored at rung 10. See **L3**.

**Handle:** Refactor the rung-2 simulation to run on a fixed timestep with an accumulator and semi-implicit Euler, rendering with interpolation between ticks, so a bouncing or spring system stays stable and looks smooth at any frame rate.

---

## Rung 4 · [Novice] Verlet Integration and Constraints

**Concept cluster:** Verlet integration — derive velocity implicitly from the previous position rather than storing it; position-based dynamics (PBD) as a mental model; the particle-and-stick representation; distance constraints solved by iterative relaxation (project points to satisfy a length); convergence and iteration count; pinning/anchoring points; building ropes, cloth, and simple ragdolls; why constraints are far more stable than stiff springs for inextensible links.

Verlet integration is a compact and surprisingly stable integrator that never explicitly stores velocity. Instead, it stores the previous position: `x_new = 2*x - x_old + a*dt²`. Velocity is implicitly encoded in the difference between the current and previous positions, which means it is automatically degraded by position corrections without any special handling — an enormous advantage when positions are being directly manipulated by constraint solvers.

Position-based dynamics (PBD) builds on this: model a rope or cloth as a list of particles, connected by distance constraints. Each constraint says two particles must be exactly `L` units apart. Iterative relaxation — nudging each pair of particles slightly closer to satisfying the constraint, then repeating for several passes — converges to a solution that is far more stable than trying to use stiff spring forces. Pinning one or more particles (zeroing their inverse mass) produces anchored behavior. PBD and Verlet together are the practical engine behind cloth, rope, hair, and soft-body effects in many shipped games and engines (including Unity's cloth and early Fortnite character physics). With motion now stable and constrainable, the ladder turns to the detection of contact, beginning on rung 5. See **L4**.

**Handle:** Build a rope or a small cloth sheet from particles connected by distance constraints, integrated with Verlet and solved by several relaxation passes per tick, with one or more points pinned in place.

---

## Rung 5 · [Intermediate] Collision Detection with Simple Shapes

**Concept cluster:** Bounding volumes and why we approximate shapes; axis-aligned bounding box (AABB) overlap test (interval overlap on each axis); circle/sphere overlap via center distance vs sum of radii; point-in-shape containment; mixed tests (circle vs AABB, closest-point-on-box); the collision normal and penetration depth; the minimum translation vector (MTV) for these shapes; discrete detection and the tunneling problem when objects move fast.

Detecting collision begins with the simplest approximations: AABBs and circles/spheres. Two AABBs overlap if and only if their extents overlap on every axis — the test is six comparisons. Two circles overlap if the distance between their centers is less than the sum of their radii — or equivalently, if the squared distance is less than the squared sum of radii (avoiding a square root). These tests are not just toys; AABBs and spheres are the primary broad-phase and bounding volumes in nearly every production engine.

More important than the boolean result is what comes out: the collision normal (the direction along which objects should be pushed apart) and the penetration depth (how far they overlap). Together these form the minimum translation vector, which is what a response solver will consume. Mixed tests — closest point on an AABB to a circle center, for instance — extend the vocabulary without changing the output contract. The tunneling problem, where a fast-moving object passes entirely through a thin surface in one tick, is first visible here; its solution is deferred to rung 10's continuous collision detection. The O(n²) pair-checking problem you hit when checking all objects against each other is what rung 6 solves. See **L5**.

**Handle:** Detect overlap between two AABBs and between two circles/spheres, and for each colliding pair compute the collision normal and penetration depth, then separate the objects along that normal.

---

## Rung 6 · [Intermediate] Broad Phase, Narrow Phase, and Spatial Queries

**Concept cluster:** The O(n²) pair-checking problem; splitting collision into broad phase (cheap candidate culling) and narrow phase (exact tests); uniform spatial grids; quadtrees/octrees; sweep-and-prune (sort-and-sweep on AABB intervals); bounding-volume hierarchies (BVH) / AABB trees; collision layers and masks; raycasting — ray vs AABB (slab test), ray vs sphere, ray vs plane; raycasts for line-of-sight, hitscan shooting, and ground/wall probes.

With n objects, naive pairwise checking is O(n²) — a scene with 1000 objects requires half a million tests per tick. The standard architecture splits collision into two phases. The broad phase quickly eliminates pairs that cannot possibly be touching using cheap bounding-volume tests and spatial data structures; the narrow phase applies exact (and expensive) geometry tests only to the surviving candidate pairs.

Uniform grids are simplest: assign each object to grid cells and only test pairs sharing a cell. Quadtrees (2D) and octrees (3D) adapt to non-uniform density. Sweep-and-prune sorts AABB extents on each axis and only reports pairs where all axes overlap, exploiting temporal coherence to update incrementally. BVH/AABB trees are the dominant structure in mature engines (Bullet, PhysX, Jolt, Box2D 3.x) because they handle dynamic insertion and removal efficiently. Raycasting is a spatial query that belongs to this rung: the slab test for ray-vs-AABB (Smits/Amy Williams method) is a few multiply-adds, and it drives hitscan shooting, line-of-sight tests, ground probes for character controllers, and sensor sweeps. Collision layers and masks are the engine-level complement: they let designers filter which object categories can collide or be queried, cutting both broad-phase work and design complexity. See **L6**.

**Handle:** Implement a broad phase (uniform grid or sweep-and-prune) that culls non-neighboring pairs before narrow-phase tests, plus a ray-vs-AABB test used for a hitscan shot or a ground check.

---

## Rung 7 · [Advanced] Convex Collision and the Separating Axis Theorem

**Concept cluster:** Convex vs concave shapes and why concave is decomposed into convex pieces; the separating axis theorem (SAT) — if any axis separates the projections, there's no collision; which axes to test (face normals in 2D, face normals plus edge-edge cross products in 3D); projecting a shape onto an axis (support/extent); oriented bounding boxes (OBB) and convex polygons; finding the axis of least penetration as the MTV; building a contact manifold (contact points, normal, depth); GJK and EPA as the alternative approach (awareness, not mastery).

Real game shapes are not always axis-aligned. A rotated crate, a hexagonal tile, a swept capsule — all require tests beyond AABB/sphere. The separating axis theorem provides the foundation: two convex shapes are not intersecting if and only if there exists an axis on which their projections do not overlap. In 2D, candidates are the face normals of both polygons. In 3D, they include face normals plus all edge-edge cross products — up to 15 axes for two boxes. Each projection amounts to finding the shape's support (the extremal point along a direction), which can be done cheaply for common convex types.

Crucially, the axis with the smallest overlap is the axis of least penetration and gives the collision normal and depth directly — the minimum translation vector. Extracting a full contact manifold (not just a single point but a set of contact points, typically a line segment in 2D or a polygon in 3D) requires clipping, but the payoff is stable multi-point contact needed for resting objects. GJK (Gilbert–Johnson–Keerthi) and EPA (Expanding Polytope Algorithm) are the alternative approach favored by some engines (PhysX, Bullet for GJK-based narrowphase) and worth knowing conceptually; they handle all convex shapes without enumerating axes but are harder to implement from scratch. The contact manifold produced here is the exact input the impulse solver on rung 8 needs. See **L7**.

**Handle:** Implement SAT for two convex polygons (or two OBBs) that returns whether they collide, the collision normal, the penetration depth, and one or more contact points forming a manifold.

---

## Rung 8 · [Advanced] Collision Response: Impulses, Restitution, and Friction

**Concept cluster:** Impulse-based contact resolution; relative velocity at the contact projected onto the normal; coefficient of restitution (bounciness) and the normal impulse formula; inverse mass and (introductory) rotational inertia / angular response; Coulomb friction with static and kinetic limits as a tangential impulse; positional correction for sinking (Baumgarte stabilization and allowed penetration "slop"); resting contact, jitter, and why a single pass isn't enough; sequential-impulse solvers, iteration, and warm starting (intro).

Detecting a collision is only half the job; reacting to it is where physical plausibility lives. Impulse-based response works by computing an instantaneous velocity change (impulse) that pushes two bodies apart so that their relative velocity along the contact normal becomes non-penetrating. The impulse magnitude depends on the coefficient of restitution (0 = perfectly inelastic, 1 = perfectly elastic), the masses of both bodies, and — once rotation is in play — their rotational inertias and the moment arm from the contact point to each center of mass.

Friction is handled as a tangential impulse clamped by a Coulomb cone: static friction holds up to `mu_s * normal_force`; beyond that the object slides with kinetic friction `mu_k`. These are approximations but match player intuition well. Sinking — objects slowly interpenetrating at rest — requires positional correction: Baumgarte stabilization injects a small corrective velocity proportional to penetration depth each tick, with a "slop" threshold below which correction is suppressed to kill jitter. A single pass through all contacts is rarely enough for stacked objects; a sequential-impulse (SI) solver iterates multiple times, and warm starting (seeding each iteration with the solution from the previous tick) dramatically improves convergence. Box2D, Jolt, and similar engines all use variants of this approach. See **L8**.

**Handle:** Resolve a stack of boxes/circles with an impulse solver so they bounce with a tunable restitution, slide and stick under friction, sink no further than a small slop, and come to rest without jitter.

---

## Rung 9 · [Expert] Character Controllers, Rigid Bodies, and Engine vs Custom

**Concept cluster:** Dynamic rigid bodies vs kinematic character controllers and why platformer/FPS movement is usually faked; collide-and-slide movement (move, detect, project the remaining motion along the surface, repeat); swept tests / shapecasts to avoid tunneling; slope limits, step offset, ground snapping, and coyote-time-style feel hacks; triggers/sensors vs solid colliders; using mature engine physics (Box2D, PhysX, Jolt, Bullet) and engine integrations (Unity, Unreal, Godot) vs custom; authoring colliders and compound shapes; the control-vs-effort-vs-correctness tradeoff.

A physically simulated rigid body makes a poor protagonist. Full dynamics means the player can be pushed sideways by friction, spin uncontrollably when hitting a step edge, and jitter when standing on a slope. Games have long solved this by using a kinematic character controller: an object the physics engine moves only when told to, so the game code keeps full authority over the trajectory.

Collide-and-slide is the canonical algorithm: attempt the desired move, detect any obstacles hit, project the remaining velocity onto the obstacle surface (removing the component that would penetrate), and attempt the remainder — repeat two or three times per tick. Swept shapes (capsule or box shapecasts) rather than single-point rays catch obstacles the character would pass through at speed. Slope limit, step offset, and ground snapping are the critical feel knobs: slopes steeper than the limit slide the player; steps shorter than the offset are climbed transparently; snapping keeps the character on sloped ground during descent without a "floating off a ledge" gap. These are hacks in the best engineering sense — deliberate approximations chosen for player feel over physical accuracy. The engine-vs-custom decision is the core judgment of this rung: for most projects the physics engine bundled in Unity (PhysX/custom), Unreal (Chaos), or Godot (Jolt or Godot Physics) is the right choice; building custom physics is warranted only when engine constraints (determinism requirements, unusual shape types, specialized performance needs) make it necessary and when the team has the expertise to maintain it. See **L9**.

**Handle:** Build a collide-and-slide kinematic character controller that walks into walls without sticking, climbs slopes up to a limit, steps over small ledges, and snaps to the ground — and write a short, defensible rule for when you would reach for engine physics instead of custom code.

---

## Rung 10 · [Master] Stable, Deterministic Simulation at Scale

**Concept cluster:** What determinism requires (fixed timestep, fixed iteration/order, reproducible arithmetic) and why cross-platform floating-point is a hazard; fixed-point and other strategies for reproducibility; lockstep and rollback networking as consumers of determinism; continuous collision detection (CCD) and conservative advancement to stop tunneling; sub-stepping for fast or stiff systems; sleeping bodies and contact islands for performance; solver tuning (iteration counts, gravity, slop, restitution thresholds, warm starting); diagnosing the classic failure modes — jitter, sinking, explosions, tunneling, drift — and the tradeoffs behind each fix.

A simulation that works on your machine in isolation is far from done. Staff-level physics craft requires that it work stably under adversarial inputs, scale to hundreds of bodies without frame budget overruns, and — for networked games — produce the same sequence of states on every machine given the same inputs.

Determinism is the hardest constraint. IEEE 754 floating-point is deterministic per operation, but order of operations, compiler optimizations (`-ffast-math`), and SIMD rounding modes can diverge across platforms and compiler versions. Strategies range from careful code discipline (fixed operator order, disabling fast-math) to fixed-point arithmetic (integers scaled to represent fractional values, fully cross-platform but awkward for trigonometry). Lockstep networking (all peers run identical simulations in lock-step and only exchange inputs) and rollback netcode (authoritative state is re-simulated when late inputs arrive) both depend on this determinism as a hard prerequisite. Continuous collision detection (CCD) solves the tunneling problem: rather than checking position at the end of the tick, it sweeps the shape along its trajectory and finds the first time-of-impact (TOI), then sub-steps to handle it. This is expensive and reserved for fast or small bodies. Sleeping — marking bodies whose velocity falls below a threshold as inactive and skipping their integration — can cut CPU cost by 80% or more in scenes with many resting objects; contact islands group connected bodies so an active object only wakes its island, not the entire scene. Solver tuning is ultimately empirical: iteration count, slop tolerance, restitution threshold, and warm-starting weight all trade against each other and against the specific behavior the game demands. Mastery at this rung means you can look at a simulation artifact — jitter in a stack, a bullet tunneling, an orbit drifting — diagnose which mechanism is responsible, and choose the fix that costs the least in correctness, performance, and maintenance burden. See **L10**.

**Handle:** Take a custom or engine-backed simulation and harden it: lock it to a fixed step with a defined iteration order, enable CCD on fast bodies, add sleeping/islands, and demonstrate that a given input sequence produces an identical result across repeated runs (and ideally across machines) — while diagnosing any jitter, explosion, or tunneling that appears.
