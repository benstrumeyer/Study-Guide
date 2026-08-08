Game Physics Collision. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/game-physics-collision/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/game-physics-collision/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/game-physics-collision/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/game-physics-collision/high-level-lesson.md)
5. [Game Loop And Moving A Thing](https://github.com/benstrumeyer/Study-Guide/blob/main/game-physics-collision/lessons/L01-game-loop-and-moving-a-thing.md)
6. [Forces Acceleration And Euler](https://github.com/benstrumeyer/Study-Guide/blob/main/game-physics-collision/lessons/L02-forces-acceleration-and-euler.md)
7. [Semi Implicit Euler And Fixed Timestep](https://github.com/benstrumeyer/Study-Guide/blob/main/game-physics-collision/lessons/L03-semi-implicit-euler-and-fixed-timestep.md)
8. [Verlet Integration And Constraints](https://github.com/benstrumeyer/Study-Guide/blob/main/game-physics-collision/lessons/L04-verlet-integration-and-constraints.md)
9. [Collision Detection Simple Shapes](https://github.com/benstrumeyer/Study-Guide/blob/main/game-physics-collision/lessons/L05-collision-detection-simple-shapes.md)
10. [Broad Phase Narrow Phase And Raycasts](https://github.com/benstrumeyer/Study-Guide/blob/main/game-physics-collision/lessons/L06-broad-phase-narrow-phase-and-raycasts.md)
11. [Sat And Convex Collision](https://github.com/benstrumeyer/Study-Guide/blob/main/game-physics-collision/lessons/L07-sat-and-convex-collision.md)
12. [Collision Response Restitution Friction](https://github.com/benstrumeyer/Study-Guide/blob/main/game-physics-collision/lessons/L08-collision-response-restitution-friction.md)
13. [Character Controllers Vs Rigid Bodies](https://github.com/benstrumeyer/Study-Guide/blob/main/game-physics-collision/lessons/L09-character-controllers-vs-rigid-bodies.md)
14. [Stable Deterministic Simulation At Scale](https://github.com/benstrumeyer/Study-Guide/blob/main/game-physics-collision/lessons/L10-stable-deterministic-simulation-at-scale.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/game-physics-collision/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/game-physics-collision/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/game-physics-collision/dictionary.md)


Part 1. Index.

Game Physics & Collision, Simulating Motion and Contact.
From floaty movement to believable physics: integration, collision detection, and response.

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: The Game Loop, Delta Time, and Your First Moving Object
L02: Newton's Laws, Gravity, and Integrating Motion with Explicit Euler
L03: Why Naive Euler Explodes, and How a Fixed Timestep Tames It
L04: Verlet Integration, Particles and Sticks, and Position Based Constraints
L05: AABBs, Circles, and Spheres, Detecting Overlap and Measuring Penetration
L06: Culling the Pairs: Broad vs Narrow Phase, Spatial Partitioning, and Raycasts
L07: The Separating Axis Theorem, Oriented Boxes, Polygons, and Contact Manifolds
L08: Resolving Contacts: Impulses, Bounce, Friction, and Stable Stacking
L09: Kinematic Controllers, Collide and Slide, and Choosing Engine Physics vs Rolling Your Own
L10: Determinism, CCD, Sleeping, and Tuning Physics for Production


Part 2. Rubric.

Game Physics & Collision, Simulating Motion and Contact: Self Assessment Rubric.

Rate yourself by what you can do on demand, not what you've read about, watched a talk on, or vaguely remember. Work down the table and find the highest rung where every capability described feels solid and automatic, where you could sit down right now with a blank file and produce it correctly without looking anything up. That rung is your frontier. Everything above it is your next target.


Part 3. Concepts.

Game Physics & Collision, Simulating Motion and Contact.

The CONCEPTS Ladder.

This ladder maps the terrain from zero to mastery across ten rungs. Each rung names the idea cluster you must own at that level, pairs it with a concrete proof artifact, the "handle", that demonstrates you actually own it, and points to the matching lesson where you work through the material. The rungs are ordered by logical dependency: each one builds on the vocabulary and intuitions established below it. You cannot skip rungs because the concepts stack; a gap at rung 3 will silently corrupt your understanding of everything from rung 5 onward.

Rung 1 Beginner The Game Loop and Moving a Thing.

Concept cluster: The game loop (update then render); the simulation tick and frames; delta time (dt) as seconds per frame; position and velocity as 2D/3D vectors; updating position by velocity dt; frame rate independence; world units vs screen pixels and coordinate conventions; the distinction between kinematics (describing motion) and dynamics (the forces that cause it).

The game loop is the heartbeat of every real time simulation. Each iteration the world is updated by one "tick" and then drawn to the screen. The critical insight at this rung is that the amount of real time that elapsed since the last tick, delta time, dt, measured in seconds, must be multiplied into any positional change. Without this, an object moving 5 units per tick on a 30 fps machine covers half the ground of one running at 60 fps; it will also cover wildly different distances depending on load spikes. Frame rate independence is not an optimization, it is the minimum bar for a simulation that behaves consistently across hardware.

Equally important is the vocabulary: position and velocity are vectors (not scalars), coordinates have a defined handedness and origin, and world units are chosen so that aligns with physical constants like gravity later. Kinematics, the pure description of how position changes, is separated from dynamics, the study of why. This rung is entirely kinematic; forces and causes begin on rung 2. See L1.

Handle: Make an object glide across the screen at a constant real world speed (e.g. 200 units/sec) that looks identical whether the game runs at 30, 60, or 144 fps.

Rung 2 Beginner Forces, Acceleration, and Explicit Euler.

Concept cluster: Newton's three laws; mass; force as a vector; acceleration = force / mass (F = ma); gravity modeled as constant downward acceleration; accumulating multiple forces into a net force per frame; explicit (forward) Euler integration, update velocity from acceleration, then position from velocity; impulses (instantaneous velocity changes, like a jump) vs continuous forces; linear drag/damping.

Forces are the mechanism by which the physical world reaches in and changes velocity. This rung introduces the full chain: you accumulate forces each tick (gravity, a wind push, a spring pull) into a net force, divide by mass to get acceleration, and integrate twice, acceleration into velocity, velocity into position, to get where the object moves. This process is called explicit (or forward) Euler integration: you use the state at the start of the tick to project forward.

The distinction between a continuous force and an impulse matters immediately in practice. A jump is not a force that runs for several frames, it is a single instantaneous velocity change applied once. Linear drag (damping proportional to velocity, often implemented as ) prevents unbounded acceleration and gives you the first tool for tuning feel. The pathology of explicit Euler, energy gain under certain conditions, is visible with stiff springs even at this rung and is the motivating problem for rung 3. See L2.

Handle: Implement a projectile (or a jump arc) that accelerates under gravity and slows under linear drag using explicit Euler, with a jump implemented as an instantaneous upward impulse.

Rung 3 Novice Stable Stepping: Semi Implicit Euler and the Fixed Timestep.

Concept cluster: Why explicit Euler injects energy and destabilizes springs/orbits; semi implicit (symplectic) Euler, integrate velocity first, then use the new velocity for position; the fixed timestep and why variable dt breaks repeatability and stability; the accumulator pattern (consume real time in fixed size chunks); decoupling simulation rate from render rate; interpolating/extrapolating rendered state between physics ticks; the "spiral of death" and how to clamp it.

Explicit Euler's energy injection flaw is not just theoretical: a spring simulated with a large variable dt will visibly grow in amplitude and eventually explode. The fix is surprisingly small: update velocity before position, using the new velocity for the positional step. This variant, semi implicit or symplectic Euler, is energy conserving for linear systems and stable for the kinds of forces typical games use, at a cost of zero additional computation.

The fixed timestep is the other half of stability. Running the physics loop at a fixed step (commonly 50 Hz or 60 Hz) decouples simulation quality from render frame rate. The accumulator pattern lets real elapsed time pile up and be consumed in fixed size bites: if 25 ms of real time elapsed and your tick is 16.67 ms, you run one tick and carry 8.33 ms forward. The rendered state is then linearly interpolated between the previous and current physics state, producing smooth visuals even when ticks don't align with frames. The "spiral of death", where a slow frame triggers more ticks, which slow the frame further, is tamed by clamping the maximum time consumed per frame. These patterns are the bedrock of every serious simulation and a direct prerequisite for the determinism explored at rung 10. See L3.

Handle: Refactor the rung 2 simulation to run on a fixed timestep with an accumulator and semi implicit Euler, rendering with interpolation between ticks, so a bouncing or spring system stays stable and looks smooth at any frame rate.

Rung 4 Novice Verlet Integration and Constraints.

Concept cluster: Verlet integration, derive velocity implicitly from the previous position rather than storing it; position based dynamics (PBD) as a mental model; the particle and stick representation; distance constraints solved by iterative relaxation (project points to satisfy a length); convergence and iteration count; pinning/anchoring points; building ropes, cloth, and simple ragdolls; why constraints are far more stable than stiff springs for inextensible links.

Verlet integration is a compact and surprisingly stable integrator that never explicitly stores velocity. Instead, it stores the previous position. Velocity is implicitly encoded in the difference between the current and previous positions, which means it is automatically degraded by position corrections without any special handling, an enormous advantage when positions are being directly manipulated by constraint solvers.

Position based dynamics (PBD) builds on this: model a rope or cloth as a list of particles, connected by distance constraints. Each constraint says two particles must be exactly L units apart. Iterative relaxation, nudging each pair of particles slightly closer to satisfying the constraint, then repeating for several passes, converges to a solution that is far more stable than trying to use stiff spring forces. Pinning one or more particles (zeroing their inverse mass) produces anchored behavior. PBD and Verlet together are the practical engine behind cloth, rope, hair, and soft body effects in many shipped games and engines (including Unity's cloth and early Fortnite character physics). With motion now stable and constrainable, the ladder turns to the detection of contact, beginning on rung 5. See L4.

Handle: Build a rope or a small cloth sheet from particles connected by distance constraints, integrated with Verlet and solved by several relaxation passes per tick, with one or more points pinned in place.

Rung 5 Intermediate Collision Detection with Simple Shapes.

Concept cluster: Bounding volumes and why we approximate shapes; axis aligned bounding box (AABB) overlap test (interval overlap on each axis); circle/sphere overlap via center distance vs sum of radii; point in shape containment; mixed tests (circle vs AABB, closest point on box); the collision normal and penetration depth; the minimum translation vector (MTV) for these shapes; discrete detection and the tunneling problem when objects move fast.

Detecting collision begins with the simplest approximations: AABBs and circles/spheres. Two AABBs overlap if and only if their extents overlap on every axis, the test is six comparisons. Two circles overlap if the distance between their centers is less than the sum of their radii, or equivalently, if the squared distance is less than the squared sum of radii (avoiding a square root). These tests are not just toys; AABBs and spheres are the primary broad phase and bounding volumes in nearly every production engine.

More important than the boolean result is what comes out: the collision normal (the direction along which objects should be pushed apart) and the penetration depth (how far they overlap). Together these form the minimum translation vector, which is what a response solver will consume. Mixed tests, closest point on an AABB to a circle center, for instance, extend the vocabulary without changing the output contract. The tunneling problem, where a fast moving object passes entirely through a thin surface in one tick, is first visible here; its solution is deferred to rung 10's continuous collision detection. The O(n²) pair checking problem you hit when checking all objects against each other is what rung 6 solves. See L5.

Handle: Detect overlap between two AABBs and between two circles/spheres, and for each colliding pair compute the collision normal and penetration depth, then separate the objects along that normal.

Rung 6 Intermediate Broad Phase, Narrow Phase, and Spatial Queries.

Concept cluster: The O(n²) pair checking problem; splitting collision into broad phase (cheap candidate culling) and narrow phase (exact tests); uniform spatial grids; quadtrees/octrees; sweep and prune (sort and sweep on AABB intervals); bounding volume hierarchies (BVH) / AABB trees; collision layers and masks; raycasting, ray vs AABB (slab test), ray vs sphere, ray vs plane; raycasts for line of sight, hitscan shooting, and ground/wall probes.

With n objects, naive pairwise checking is O(n²), a scene with 1000 objects requires half a million tests per tick. The standard architecture splits collision into two phases. The broad phase quickly eliminates pairs that cannot possibly be touching using cheap bounding volume tests and spatial data structures; the narrow phase applies exact (and expensive) geometry tests only to the surviving candidate pairs.

Uniform grids are simplest: assign each object to grid cells and only test pairs sharing a cell. Quadtrees (2D) and octrees (3D) adapt to non uniform density. Sweep and prune sorts AABB extents on each axis and only reports pairs where all axes overlap, exploiting temporal coherence to update incrementally. BVH/AABB trees are the dominant structure in mature engines (Bullet, PhysX, Jolt, Box2D 3.x) because they handle dynamic insertion and removal efficiently. Raycasting is a spatial query that belongs to this rung: the slab test for ray vs AABB (Smits/Amy Williams method) is a few multiply adds, and it drives hitscan shooting, line of sight tests, ground probes for character controllers, and sensor sweeps. Collision layers and masks are the engine level complement: they let designers filter which object categories can collide or be queried, cutting both broad phase work and design complexity. See L6.

Handle: Implement a broad phase (uniform grid or sweep and prune) that culls non neighboring pairs before narrow phase tests, plus a ray vs AABB test used for a hitscan shot or a ground check.

Rung 7 Advanced Convex Collision and the Separating Axis Theorem.

Concept cluster: Convex vs concave shapes and why concave is decomposed into convex pieces; the separating axis theorem (SAT), if any axis separates the projections, there's no collision; which axes to test (face normals in 2D, face normals plus edge edge cross products in 3D); projecting a shape onto an axis (support/extent); oriented bounding boxes (OBB) and convex polygons; finding the axis of least penetration as the MTV; building a contact manifold (contact points, normal, depth); GJK and EPA as the alternative approach (awareness, not mastery).

Real game shapes are not always axis aligned. A rotated crate, a hexagonal tile, a swept capsule, all require tests beyond AABB/sphere. The separating axis theorem provides the foundation: two convex shapes are not intersecting if and only if there exists an axis on which their projections do not overlap. In 2D, candidates are the face normals of both polygons. In 3D, they include face normals plus all edge edge cross products, up to 15 axes for two boxes. Each projection amounts to finding the shape's support (the extremal point along a direction), which can be done cheaply for common convex types.

Crucially, the axis with the smallest overlap is the axis of least penetration and gives the collision normal and depth directly, the minimum translation vector. Extracting a full contact manifold (not just a single point but a set of contact points, typically a line segment in 2D or a polygon in 3D) requires clipping, but the payoff is stable multi point contact needed for resting objects. GJK (Gilbert, Johnson, Keerthi) and EPA (Expanding Polytope Algorithm) are the alternative approach favored by some engines (PhysX, Bullet for GJK based narrowphase) and worth knowing conceptually; they handle all convex shapes without enumerating axes but are harder to implement from scratch. The contact manifold produced here is the exact input the impulse solver on rung 8 needs. See L7.

Handle: Implement SAT for two convex polygons (or two OBBs) that returns whether they collide, the collision normal, the penetration depth, and one or more contact points forming a manifold.

Rung 8 Advanced Collision Response: Impulses, Restitution, and Friction.

Concept cluster: Impulse based contact resolution; relative velocity at the contact projected onto the normal; coefficient of restitution (bounciness) and the normal impulse formula; inverse mass and (introductory) rotational inertia / angular response; Coulomb friction with static and kinetic limits as a tangential impulse; positional correction for sinking (Baumgarte stabilization and allowed penetration "slop"); resting contact, jitter, and why a single pass isn't enough; sequential impulse solvers, iteration, and warm starting (intro).

Detecting a collision is only half the job; reacting to it is where physical plausibility lives. Impulse based response works by computing an instantaneous velocity change (impulse) that pushes two bodies apart so that their relative velocity along the contact normal becomes non penetrating. The impulse magnitude depends on the coefficient of restitution (0 = perfectly inelastic, 1 = perfectly elastic), the masses of both bodies, and, once rotation is in play, their rotational inertias and the moment arm from the contact point to each center of mass.

Friction is handled as a tangential impulse clamped by a Coulomb cone: static friction holds up to; beyond that the object slides with kinetic friction mu k. These are approximations but match player intuition well. Sinking, objects slowly interpenetrating at rest, requires positional correction: Baumgarte stabilization injects a small corrective velocity proportional to penetration depth each tick, with a "slop" threshold below which correction is suppressed to kill jitter. A single pass through all contacts is rarely enough for stacked objects; a sequential impulse (SI) solver iterates multiple times, and warm starting (seeding each iteration with the solution from the previous tick) dramatically improves convergence. Box2D, Jolt, and similar engines all use variants of this approach. See L8.

Handle: Resolve a stack of boxes/circles with an impulse solver so they bounce with a tunable restitution, slide and stick under friction, sink no further than a small slop, and come to rest without jitter.

Rung 9 Expert Character Controllers, Rigid Bodies, and Engine vs Custom.

Concept cluster: Dynamic rigid bodies vs kinematic character controllers and why platformer/FPS movement is usually faked; collide and slide movement (move, detect, project the remaining motion along the surface, repeat); swept tests / shapecasts to avoid tunneling; slope limits, step offset, ground snapping, and coyote time style feel hacks; triggers/sensors vs solid colliders; using mature engine physics (Box2D, PhysX, Jolt, Bullet) and engine integrations (Unity, Unreal, Godot) vs custom; authoring colliders and compound shapes; the control vs effort vs correctness tradeoff.

A physically simulated rigid body makes a poor protagonist. Full dynamics means the player can be pushed sideways by friction, spin uncontrollably when hitting a step edge, and jitter when standing on a slope. Games have long solved this by using a kinematic character controller: an object the physics engine moves only when told to, so the game code keeps full authority over the trajectory.

Collide and slide is the canonical algorithm: attempt the desired move, detect any obstacles hit, project the remaining velocity onto the obstacle surface (removing the component that would penetrate), and attempt the remainder, repeat two or three times per tick. Swept shapes (capsule or box shapecasts) rather than single point rays catch obstacles the character would pass through at speed. Slope limit, step offset, and ground snapping are the critical feel knobs: slopes steeper than the limit slide the player; steps shorter than the offset are climbed transparently; snapping keeps the character on sloped ground during descent without a "floating off a ledge" gap. These are hacks in the best engineering sense, deliberate approximations chosen for player feel over physical accuracy. The engine vs custom decision is the core judgment of this rung: for most projects the physics engine bundled in Unity (PhysX/custom), Unreal (Chaos), or Godot (Jolt or Godot Physics) is the right choice; building custom physics is warranted only when engine constraints (determinism requirements, unusual shape types, specialized performance needs) make it necessary and when the team has the expertise to maintain it. See L9.

Handle: Build a collide and slide kinematic character controller that walks into walls without sticking, climbs slopes up to a limit, steps over small ledges, and snaps to the ground, and write a short, defensible rule for when you would reach for engine physics instead of custom code.

Rung 10 Master Stable, Deterministic Simulation at Scale.

Concept cluster: What determinism requires (fixed timestep, fixed iteration/order, reproducible arithmetic) and why cross platform floating point is a hazard; fixed point and other strategies for reproducibility; lockstep and rollback networking as consumers of determinism; continuous collision detection (CCD) and conservative advancement to stop tunneling; sub stepping for fast or stiff systems; sleeping bodies and contact islands for performance; solver tuning (iteration counts, gravity, slop, restitution thresholds, warm starting); diagnosing the classic failure modes, jitter, sinking, explosions, tunneling, drift, and the tradeoffs behind each fix.

A simulation that works on your machine in isolation is far from done. Staff level physics craft requires that it work stably under adversarial inputs, scale to hundreds of bodies without frame budget overruns, and, for networked games, produce the same sequence of states on every machine given the same inputs.

Determinism is the hardest constraint. IEEE 754 floating point is deterministic per operation, but order of operations, compiler optimizations, and SIMD rounding modes can diverge across platforms and compiler versions. Strategies range from careful code discipline (fixed operator order, disabling fast math) to fixed point arithmetic (integers scaled to represent fractional values, fully cross platform but awkward for trigonometry). Lockstep networking (all peers run identical simulations in lock step and only exchange inputs) and rollback netcode (authoritative state is re simulated when late inputs arrive) both depend on this determinism as a hard prerequisite. Continuous collision detection (CCD) solves the tunneling problem: rather than checking position at the end of the tick, it sweeps the shape along its trajectory and finds the first time of impact (TOI), then sub steps to handle it. This is expensive and reserved for fast or small bodies. Sleeping, marking bodies whose velocity falls below a threshold as inactive and skipping their integration, can cut CPU cost by 80% or more in scenes with many resting objects; contact islands group connected bodies so an active object only wakes its island, not the entire scene. Solver tuning is ultimately empirical: iteration count, slop tolerance, restitution threshold, and warm starting weight all trade against each other and against the specific behavior the game demands. Mastery at this rung means you can look at a simulation artifact, jitter in a stack, a bullet tunneling, an orbit drifting, diagnose which mechanism is responsible, and choose the fix that costs the least in correctness, performance, and maintenance burden. See L10.

Handle: Take a custom or engine backed simulation and harden it: lock it to a fixed step with a defined iteration order, enable CCD on fast bodies, add sleeping/islands, and demonstrate that a given input sequence produces an identical result across repeated runs (and ideally across machines), while diagnosing any jitter, explosion, or tunneling that appears.


Part 4. High Level Lesson.

Game Physics & Collision, Simulating Motion and Contact.

This is a ten level course on how games make things move and touch each other believably: from a sprite gliding across the screen, to gravity and jumps, to stable numerical integration, to ropes and cloth, to detecting collisions, to scaling that detection to thousands of objects, to handling arbitrary rotated shapes, to making things bounce and slide and stack, to building player controllers that feel good instead of obeying physics literally, and finally to making a whole simulation deterministic and stable at production scale. By the end you can explain, and largely implement, everything a Box2D/PhysX/Jolt class physics engine does internally, and you'll have the judgment to know when to write your own code versus reach for one of those engines.

Each level stacks on the level below, the vocabulary and intuitions genuinely compound. A shaky grasp of delta time at Level 1 will quietly corrupt your understanding of accumulator loops at Level 3; a shaky grasp of impulses at Level 8 will make character controllers at Level 9 feel like magic instead of engineering.

How to use this lesson: Read it top to bottom once for the shape of the whole arc, then come back level by level and try to produce each level's "Prove it" artifact yourself before reading how it's done. Ask questions out loud as you go, voice interruptions are the point of this format. Treat the Glossary as a quick reference you can ask about at any time.

The 10 Level Map.

Level 1, The Game Loop and Moving a Thing.

Capability: You can explain the game loop, demonstrate the "moves faster at higher framerate" bug, and fix it, producing an object that glides at a constant real world speed regardless of whether the game runs at 30, 60, or 300 fps.

Concept cluster: the game loop (update then render); the simulation tick/frame; delta time (dt) as seconds per frame; position and velocity as vectors; updating position by velocity no dt; frame rate independence; world units vs. screen pixels and coordinate conventions; kinematics vs. dynamics.

Teaching

A game is an infinite loop: each pass is a frame, and each frame does update (advance simulation state) then render (paint it). The update always comes first, you compute truth, then you draw perception. Each call to update is a tick.

The single most important number in real time simulation is delta time (dt): the number of real seconds elapsed since the last tick. At 60 fps, dt ≈ 0.0167s; at 30 fps, dt ≈ 0.0333s; at 144 fps, dt ≈ 0.0069s. The fundamental kinematic update equation is:

This one line is frame rate independence: an object at 200 units/sec covers exactly 200 units in one real second whether that second contained 30 ticks or 300, because each tick's distance is scaled by however much real time that tick actually represents. The classic beginner bug is writing, the object then moves N units per frame, so it runs 2x too fast at 2x the frame rate. A frequently paired bug: getting dt in milliseconds and forgetting to divide by 1000, causing the object to teleport.

Position and velocity are vectors, in 2D, adding component wise, scaling by a scalar. Velocity's magnitude is speed; its direction is direction of travel. Don't confuse a scalar "speed" with a vector "velocity", if you want direction plus speed from user input, normalize the input direction to a unit vector first, then multiply by speed.

Your simulation runs in world units (meters, tiles, whatever you choose, pick one and keep 1 unit ≈ 1 meter for later compatibility with gravity constants), completely separate from screen pixels; the renderer's job is translating world coordinates to pixels via a camera transform. Watch your coordinate convention, some frameworks have y pointing down (Canvas, many 2D engines), others up (OpenGL style, most 3D engines), mixing conventions is a classic bug source.

Finally: this whole level is kinematics, describing motion without asking what causes it. You set a velocity directly and the object moves. Dynamics, where forces cause acceleration which causes velocity change, begins at Level 2. In engine terms, a "kinematic body" is moved directly by code; a "dynamic body"/"rigidbody" is moved by the solver applying forces.

A practical corollary that shows up constantly: always clamp dt to a maximum (e.g., 0.05s) before using it, so that a lag spike, alt tab, or breakpoint doesn't cause velocity no dt to teleport the object across the map.

Prove it: Make an object glide across the screen at a constant real world speed (e.g. 200 units/sec) that looks identical whether the game runs at 30, 60, or 144 fps.

Level 2, Forces, Acceleration, and Explicit Euler.

Capability: Given a list of forces, sum them, divide by mass to get acceleration, and step velocity then position forward each frame with explicit Euler. Produce a convincing gravity arc, distinguish continuous forces from instantaneous impulses, and add drag so objects reach a terminal velocity.

Concept cluster: Newton's three laws; mass; force as a vector; acceleration = force/mass (F=ma); gravity as constant downward acceleration; accumulating forces into a net force per frame; explicit (forward) Euler integration; impulses vs. continuous forces; linear drag/damping.

Teaching

Newton's First Law (inertia): an object with no net force keeps its velocity unchanged, this is why, absent code that acts on it, velocity persists. Second Law (F=ma): force doesn't touch position directly, it changes acceleration, which changes velocity, which changes position. That's the chain: force becomes acceleration becomes velocity becomes position, and it's why heavier objects (more mass) need proportionally more force for the same acceleration. In code you compute, and since you divide by mass every frame, it's common to store inverse mass (1/mass) instead, both for speed and because an infinite mass (static) object can then simply have inverse mass = 0, cleanly preventing any force from moving it. Third Law (action/reaction): forces come in equal and opposite pairs, though in games we usually only simulate the side we care about (gravity pulls you down; we don't bother simulating you pulling the Earth up).

Each tick, you zero a force accumulator, then every system that wants to push the body (gravity, wind, thrust, springs) adds its contribution, this composability (systems don't need to know about each other) is the backbone of every physics engine. Gravity is modeled as a constant downward acceleration (real world ≈9.8 m/s², but games routinely tune this stronger, 30 50 m/s², for snappier jump feel; the unit choice matters enormously, since 9.8 pixels/s² is imperceptible). You can apply it either as a force scaled by mass (which cancels out when you divide by mass again) or directly as acceleration, most engines do the latter.

Explicit (forward) Euler integration is the two line update:

"Explicit" means the new state depends only on current state values, no equation solving needed, but this means you're always approximating the next instant with a straight line extrapolated from stale information, which becomes important in Level 3.

Impulses are instantaneous velocity changes, the limit of a huge force applied for a vanishing time, used for jumps, bullet impacts, explosions. Critically, a jump button should apply once on press (not every frame while held), applying it as a continuous force instead makes the character float rather than arc. Linear drag/damping opposes motion proportional to velocity (, or equivalently ), giving objects a terminal velocity instead of unbounded acceleration.

The pathology that motivates the next level: if you build a spring or pendulum with explicit Euler and run it long enough, it visibly gains energy and eventually explodes. You can observe this now; explaining and fixing it is Level 3's job.

Prove it: Implement a projectile (or jump arc) that accelerates under gravity and slows under linear drag using explicit Euler, with a jump implemented as an instantaneous upward impulse.

Level 3, Stable Stepping: Semi Implicit Euler and the Fixed Timestep.

Capability: Explain precisely why explicit Euler injects energy into oscillating systems, fix it with a one line reordering (semi implicit/symplectic Euler), and implement a fixed timestep accumulator loop that decouples simulation from render rate and renders via interpolation.

Concept cluster: why explicit Euler destabilizes springs/orbits; semi implicit (symplectic) Euler; the fixed timestep and why variable dt breaks stability/repeatability; the accumulator pattern; decoupling simulation rate from render rate; interpolating rendered state between ticks; the "spiral of death" and clamping it.

Teaching

Explicit Euler integrates position using the old velocity, always slightly stale. For a spring (force depends on position, which is about to change), this staleness is systematically biased in the direction that adds energy each step. Mathematically, the update behaves like multiplying state by a matrix whose eigenvalues exceed magnitude 1, guaranteed growth, not noise. How fast it explodes scales with for spring stiffness k; a stiff spring (k=1000) at 60fps (dt≈0.0167) gives k dt²≈0.26, visible energy gain. You could shrink dt to compensate, but that's expensive and treats the symptom.

The fix is one word swapped:

This is semi implicit (symplectic) Euler. It's not more locally accurate than explicit Euler (both are first order) but it's dramatically more stable for oscillatory systems, energy bounces around a fixed level instead of drifting away, because the integrator approximately preserves a mathematical structure (the "symplectic" structure) tied to energy conservation in these systems. Stability and accuracy are different axes; for real time games, stability usually wins.

Separately, using the raw variable render frame dt directly in physics creates real problems: (1) non reproducibility, the same inputs on two frame rates give different outcomes, fatal for lockstep networking and even for debugging; (2) every integrator has a stability envelope, and a lag spike can push dt outside it; (3) many physics operations (collision response, constraint solving) assume a specific granularity, not "whatever time happened to elapse"; (4) tunneling gets worse with large, unpredictable steps.

The fix is the fixed timestep: physics always advances by the same FIXED DT (commonly 1/60 or 1/120s), regardless of render rate. Since render calls arrive at irregular intervals, you need the accumulator pattern:

Real time banks up in the accumulator and gets paid out in fixed size installments; leftover time carries to next frame. Because the render frame usually lands between two physics ticks, you must render an interpolated blend (alpha fraction between previous and current state), rendering the raw current state directly causes visible jitter ("temporal aliasing") whenever tick rate and render rate don't align. An extrapolation alternative projects forward using current velocity instead, trading a tick of latency for potential misprediction artifacts; interpolation is the safer default.

The spiral of death: if physics is slow enough that a tick takes longer than FIXED DT, the accumulator falls behind, more ticks queue up, each subsequent frame gets even slower, and the game locks up. The fix is to clamp the frame time fed into the accumulator (e.g., cap at 0.25s), the simulation runs in slow motion during extreme hitches instead of freezing entirely, which is the deliberately chosen lesser evil.

A useful stability rule of thumb for semi implicit Euler on a spring of stiffness k.

Prove it: Refactor the Level 2 simulation to run on a fixed timestep with an accumulator and semi implicit Euler, rendering with interpolation between ticks, so a bouncing/spring system stays stable and smooth at any frame rate.

Level 4, Verlet Integration and Constraints.

Capability: Implement Verlet integration (no explicit velocity field), represent a rope or cloth as particles connected by distance constraints, and solve those constraints by iterative relaxation to build a stable rope or cloth sheet with pinned anchors.

Concept cluster: Verlet integration (derive velocity implicitly from previous position); position based dynamics (PBD); particle and stick representation; distance constraints solved by iterative relaxation; convergence and iteration count; pinning/anchoring; ropes/cloth/simple ragdolls; why constraints beat stiff springs for inextensible links.

Teaching

Adding the forward and backward Taylor expansions of position around time t and rearranging eliminates velocity entirely:

This is Verlet integration. Each particle stores only pos and prev pos (plus a pinned flag), no velocity. Velocity is implicit, and you never write that line explicitly in the main loop; it's baked into the formula. The per tick update is a three line pattern (order matters, save then update then store):

Damping (a factor slightly below 1, e.g. 0.98) simulates energy loss by shrinking the implicit velocity term before adding it. Verlet gives second order accuracy in time, same order as semi implicit Euler, but with different numerical character, it conserves energy well over long runs, which is why it's used in molecular dynamics.

This representation makes position based dynamics (PBD), modeling ropes/cloth as particles connected by distance constraints, completely natural. A distance constraint says particle A and B must be exactly rest length apart; each tick you project both toward (or apart from) each other to reduce the violation:

If one endpoint is pinned, the other takes the full correction (not half), weighting is by inverse mass, and a pinned point has inverse mass 0. One pass of one constraint can break a neighboring constraint, so you run iterative relaxation (Gauss Seidel style), several passes per tick (2 4 for a calm rope, 8 20+ for cloth or fast motion/ragdolls), each pass improving things until the system converges to an approximately satisfied state. Too few iterations just makes the rope look stretchy/rubbery rather than exploding, a graceful failure mode, unlike stiff springs.

Why constraints beat stiff springs for inextensible links: a spring's stiffness constant k combined with a fixed timestep can hit the same instability as Level 3's explosion problem, if k is large enough relative to dt, oscillation frequency outruns what the timestep can resolve, and you either shrink dt (expensive) or use costly implicit integration. Constraints sidestep this: they're a geometric projection, not a force, there's no stiffness constant that's "too high"; the only tuning knob is iteration count, and too few iterations degrades gracefully into stretchiness.

A rope is a chain of particles with one distance constraint between each adjacent pair; pin one end (or both, for a bridge) and it hangs in a realistic catenary curve. A cloth sheet is a 2D grid: structural constraints connect direct neighbors (resist stretching), shear constraints connect diagonal neighbors (resist in plane shear), and bend constraints connect particles two apart (resist folding/bending). A simple ragdoll extends this idea with angle constraints limiting how far adjacent "sticks" (body parts) can rotate relative to each other, approximating joint limits (elbows, knees).

Collision fits naturally into this framework too, "the particle must not be below the floor" is just another constraint (clamp pos.y and optionally bleed velocity from prev pos for bounce/friction), full collision detection is Level 5's subject, but this constraint based approach is why PBD scales so well to soft bodies in shipped engines (Unity cloth, Unreal Chaos cloth).

A critical gotcha: Verlet requires a fixed timestep. Unlike semi implicit Euler, where velocity scales cleanly with variable dt, Verlet's implicit velocity represents displacement over exactly one dt, if dt changes, that implied velocity is simply wrong, injecting or draining energy. If dt must change, rescale.

Prove it: Build a rope or small cloth sheet from particles connected by distance constraints, integrated with Verlet and solved by several relaxation passes per tick, with one or more points pinned.

Level 5, Collision Detection with Simple Shapes.

Capability: Write AABB vs AABB and circle vs circle overlap tests from scratch, extract the collision normal and penetration depth from each, separate colliding objects along that normal, and explain tunneling.

Concept cluster: bounding volumes and why we approximate shapes; AABB overlap test (interval overlap per axis); circle/sphere overlap via center distance vs. sum of radii; point in shape containment; mixed tests (circle vs. AABB, closest point on box); collision normal and penetration depth; the minimum translation vector (MTV); discrete detection and the tunneling problem.

Teaching

Every collision system approximates complex shapes with a simple bounding volume because exact tests (ten thousand triangle mesh vs. mesh) are too expensive to run every pair every frame. The axis aligned bounding box (AABB), a box whose faces never rotate, always parallel to world axes, and the circle/sphere are the two workhorses, because both are cheap to test, reasonably tight fitting, and trivial to recompute when the object moves.

AABB overlap exploits the fact that two axis aligned boxes intersect iff they overlap on every axis independently, this is really SAT (Level 7) applied to the simplest possible case. For each axis, intervals and overlap iff. Test each axis; if any axis shows no overlap, stop immediately (early out), the boxes can't be touching regardless of the other axes.

Circle/sphere overlap: distance between centers sum of radii. Always compare squared distance to squared radius sum to avoid an unnecessary square root, meaningful when this runs millions of times per second.

Detecting overlap is only half the job, the response system needs the collision normal (direction to push apart) and penetration depth (how far). For circles, the normal is trivially the normalized vector between centers (exact, since circles are symmetric); penetration depth is. For AABBs, compute the overlap amount on each axis; the axis with the smallest overlap gives both the penetration depth and the (always axis aligned) normal direction, pointed from A toward B by checking which side the centers are on. Together, normal + depth constitute the minimum translation vector (MTV), the shortest push that separates the shapes.

The mixed circle vs AABB test finds the closest point on the box to the circle's center by clamping the center's coordinates to the box extents, then checks whether that closest point is within the circle's radius. There's a tricky sub case when the circle's center is inside the box, you instead find the nearest face and use that face's outward normal, with penetration depth = radius + distance to that face.

Once you have normal and depth, separation: if both bodies are dynamic, split the correction half and half in opposite directions; if one is static, move only the dynamic one the full depth. This positional correction is called MTV application or position projection.

Point in shape containment (is point P inside this AABB / this circle) is the simpler cousin of these tests, used for mouse picking and trigger zones.

The tunneling problem: discrete collision detection only checks positions at frame endpoints. A fast object (a bullet) can completely cross a thin wall within a single tick without either endpoint showing overlap. Practical mitigations at this level: cap maximum velocity so nothing moves more than its own size per frame; later levels introduce sweep tests / continuous collision detection (CCD) and sub stepping as more rigorous fixes.

The obvious next problem this level leaves open: checking every object against every other is O(n²), with 1000 objects that's 500,000 tests per tick. That's Level 6.

Prove it: Detect overlap between two AABBs and between two circles/spheres, and for each colliding pair compute the collision normal and penetration depth, then separate the objects along that normal.

Level 6, Broad Phase, Narrow Phase, and Spatial Queries.

Capability: Implement a broad phase culling structure (uniform grid or sweep and prune) that reduces all pairs checking to a short candidate list, plus a ray vs AABB slab test usable for a hitscan shot or ground probe.

Concept cluster: the O(n²) pair checking problem; broad phase (cheap culling) vs. narrow phase (exact tests); uniform spatial grids; quadtrees/octrees; sweep and prune; bounding volume hierarchies (BVH)/AABB trees; collision layers and masks; raycasting (ray vs AABB slab test, ray vs sphere, ray vs plane); raycasts for line of sight, hitscan, ground probes.

Teaching

Naive pairwise checking of n objects costs n(n 1)/2 tests, 500 objects gives 125,000 pairs, 5,000 objects gives 12.5 million; at 60Hz this is simply not viable. The standard architecture splits collision into two phases: the broad phase cheaply and approximately culls the vast majority of pairs that obviously can't be touching (it may produce false positives but must never produce false negatives, missing a real overlap is catastrophic, since it means invisible/undetected contact); the narrow phase then runs the exact tests from Level 5 on the surviving short candidate list only.

Three broad phase families, in order of typical complexity:

Uniform spatial grid: divide the world into equal cells (sized 2x your largest object); insert each object's AABB into every cell it overlaps; only test pairs sharing a cell. Cell size is the critical tuning knob, too small and large objects get inserted into (and duplicate tested across) many cells; too large and you lose culling benefit and fall back toward O(n²). For unbounded worlds, hash cell coordinates into a fixed size table (a spatial hash) rather than allocating a literal array. Strong for roughly uniform sized, roughly uniformly distributed objects; weak when sizes vary wildly.

Sweep and prune (sort and sweep): sort AABB interval endpoints (open/close events) along each axis; walk the sorted list maintaining an "active set," emitting a candidate pair whenever a new interval opens while others are still active; intersect the candidate sets from all three axes. Its big win is incremental updates, because objects rarely move far frame to frame, the sorted list stays nearly sorted, and insertion sort on a nearly sorted list is close to O(n). Excellent for many slowly moving objects; a single object spanning the whole world (or a full re sort after teleportation/spawning) hurts it.

Bounding Volume Hierarchy (BVH) / dynamic AABB tree: a tree where every internal node's AABB encloses all its children; traversal prunes entire subtrees whose bounding box the query object/ray misses, giving O(log n) queries. This is the dominant structure in mature engines (Box2D's dynamic tree, PhysX, Jolt, Bullet) because it also serves raycasting and handles dynamic insertion/removal well. The practical trick that makes dynamic BVHs cheap to maintain is fattening: expand each leaf's stored AABB by a small margin so small movements are absorbed without triggering a re insertion, only re insert when the real AABB escapes its fattened box. Quadtrees (2D) / octrees (3D) are the simpler, older alternative, fixed hierarchical subdivision rather than tight object fit bounds.

Collision layers and masks are a semantic (not spatial) filter layered on top: each object has a layer ("what am I") and a mask ("what do I test against"); a pair is testable only if masks and layers intersect appropriately. This is how you cheaply prevent a bullet from colliding with other bullets, or a character's own hitbox from testing against its own projectiles.

Raycasting is a spatial query, not a body vs body test: a ray (origin + direction) asks "what's the first thing I hit?", used for hitscan shooting, line of sight, camera collision, and ground probes for character controllers. The standard primitive is ray vs AABB via the slab method (Kay Kajiya / Smits): treat the box as the intersection of three pairs of parallel planes ("slabs"); for each axis compute entry/exit t values, swap if the ray direction is negative on that axis, then of all per axis entries and of all per axis exits. The ray hits iff and and t enter is within max range. Handle carefully (parallel to slab case) to avoid undefined division behavior. Ray vs sphere projects the sphere center to origin vector onto the ray direction and does perpendicular distance vs radius math; ray vs plane solves for t directly (foundational for triangle intersection via Möller Trumbore). Raycasts themselves route through the broad phase first (skip subtrees/cells the ray misses) before running exact tests on survivors.

A full production pipeline: update AABBs becomes broad phase (with layer/mask filtering) becomes narrow phase (produces contact manifolds) becomes constraint solver (Level 8 onward).

Prove it: Implement a broad phase (uniform grid or sweep and prune) that culls non neighboring pairs before narrow phase tests, plus a ray vs AABB test used for a hitscan shot or a ground check.

Level 7, Convex Collision and the Separating Axis Theorem.

Capability: State and implement the Separating Axis Theorem (SAT) for two convex polygons or OBBs, returning collision status, normal, penetration depth, and a multi point contact manifold, plus know when GJK/EPA is the better tool.

Concept cluster: convex vs. concave shapes and why concave gets decomposed; the Separating Axis Theorem; which axes to test (face normals in 2D; face normals + edge edge cross products in 3D); projecting a shape onto an axis (support/extent); oriented bounding boxes (OBBs) and convex polygons; axis of least penetration as the MTV; building a contact manifold (points, normal, depth); GJK and EPA as the alternative approach.

Teaching

A shape is convex if a line segment between any two interior points stays entirely inside it; a concave shape has a dent where that fails. Convexity matters because for convex shapes the set of axes worth testing is small and enumerable; concave shapes fold back on themselves and defeat that enumeration. The standard fix for concave geometry is convex decomposition, split into convex pieces (often via a library like V HACD) as an offline/import time step, then run SAT pairwise between pieces.

The Separating Axis Theorem: two convex shapes do NOT intersect if and only if there exists at least one axis along which their projections ("shadows," in the flashlight analogy) don't overlap. The genuinely useful part is that you don't need to test every possible direction, only a finite candidate set. In 2D that's the face normals of both shapes (5+5=10 axes for two pentagons). In 3D it's face normals of both shapes plus the cross product of every edge direction of A with every edge direction of B (for two OBBs: 3+3+3 no 3 = 15 axes total, very manageable; for arbitrary meshes with many edges this blows up fast, which is why SAT is reserved for simple shapes).

Projecting a shape onto axis n means finding of across all its vertices, a 1D interval. Overlap on that axis is; negative means separated (stop immediately, no collision). The axis with the smallest positive overlap across all tested axes is the axis of least penetration, it gives both the collision normal (after orienting it to point from A toward B, checked via the sign of ) and the penetration depth directly, i.e., the MTV. For an OBB you don't iterate vertices, you use a closed form projected radius formula summing each local axis's contribution, giving constant time projection regardless of complexity.

A single contact point is often not enough: two flat boxes resting on each other need multiple points (an edge or face's worth) or a single point resolution will let torque spin one object off the other in one frame. Building the full contact manifold uses a reference/incident edge clipping approach (Sutherland Hodgman style): find the shape's edge whose normal best matches the collision normal (reference edge), find the other shape's edge most anti aligned to that normal (incident edge), clip the incident edge against the reference edge's neighboring side planes, and keep the surviving points that are on the interior side. This is what produces stable multi point resting contacts (e.g. two points for a box resting on a floor) instead of jittery single point contacts.

GJK (Gilbert Johnson Keerthi) is the alternative approach for shapes with many vertices or smooth curves, where enumerating all SAT axes becomes too expensive. It works on the Minkowski difference, the shapes overlap iff this set contains the origin, and iteratively builds/shrinks a simplex to find whether the origin is inside. GJK alone only answers yes/no; EPA (Expanding Polytope Algorithm) follows it to expand the simplex outward and extract penetration depth and normal, filling the same role SAT's overlap minimization does. Engines like Bullet and PhysX favor GJK+EPA for general convex meshes; SAT remains preferred for OBBs and low vertex polygons because it directly produces the manifold with no separate expansion pass. You don't need to implement GJK/EPA at this level, knowing when each tool is the right one is the actual skill.

Prove it: Implement SAT for two convex polygons (or two OBBs) that returns whether they collide, the collision normal, the penetration depth, and one or more contact points forming a manifold.

Level 8, Collision Response: Impulses, Restitution, and Friction.

Capability: Given a contact manifold, compute an impulse that resolves relative velocity along the normal (scaled by restitution), add Coulomb friction as a clamped tangential impulse, correct sinking with Baumgarte stabilization and slop, and iterate a sequential impulse solver (with warm starting) so a stack of boxes settles quietly.

Concept cluster: impulse based contact resolution; relative velocity at contact projected onto the normal; coefficient of restitution and the normal impulse formula; inverse mass and rotational inertia/angular response; Coulomb friction (static/kinetic limits) as a tangential impulse; positional correction (Baumgarte, allowed slop); resting contact and jitter; sequential impulse solvers, iteration, warm starting.

Teaching

You now have (from Level 7) a contact manifold: normal n (pointing from B toward A by convention), penetration depth, and one or more contact points. Response is arithmetic on this bundle.

Because bodies may be rotating, the velocity at the contact point isn't just the center of mass velocity, it includes a rotational contribution: where r is the vector from center of mass to the contact point. The relative velocity at contact is, and the closing speed tells you whether they're approaching (negative) or already separating (≥0, skip, no impulse needed).

The coefficient of restitution e (0 = perfectly inelastic/no bounce, 1 = perfectly elastic) defines the target. Solving Newton's second law in impulse form for the impulse magnitude J (applied as to A, to B) gives, in 2D with rotation:

The rotational inertia terms in the denominator capture that a body with high moment of inertia (I, the rotational analog of mass, depending on shape and mass distribution: for a disk, for a rectangle) resists spinning from an off center hit, while a body with low I spins readily, this is why a bat striking a ball off center imparts spin. Clamp J ≥ 0, a negative computed impulse would pull bodies together, which is physically wrong (contact forces only push).

Friction is a second, tangential impulse computed after (or alongside) the normal one. The tangent direction t is the relative velocity component perpendicular to the normal; the friction impulse is clamped by Coulomb's law: kinetic friction magnitude ≤. If the object is nearly stopped, you instead try applying the exact impulse that would zero tangential velocity and check whether it falls within the (usually slightly larger) static friction cone, if so, it sticks fully; if not, it falls back to sliding kinetic friction. This static/kinetic split is what lets objects on a slope either hold still or slide, matching intuition.

Numerical drift means bodies slowly interpenetrate even with a correct velocity solver. Baumgarte stabilization fixes this by injecting a small position correction proportional to penetration depth each tick:

Two tuning knobs matter enormously: slop (a small tolerated penetration, e.g. 0.5 1% of object size, below which no correction fires, without it, resting contacts jitter constantly from continuous micro corrections) and the Baumgarte factor (fraction of remaining error corrected per frame, typically 0.1 0.3, too high causes visible "popping," too low lets objects visibly sink). A gentler alternative, used by Box2D, is split impulse/pseudo velocity correction, which nudges position without polluting real kinetic energy.

Resting contact and jitter: a box sitting on a floor technically re collides every single frame. Naively, each tiny downward velocity from gravity triggers a bounce back impulse, and the box vibrates forever. The fix is a restitution threshold: if is below some small speed (e.g. 1 m/s), treat for that contact regardless of its configured restitution, this converts near rest collisions to fully inelastic ones so gravity, not the solver, keeps the box down.

A single resolution pass isn't enough once contacts are coupled, resolving the bottom box of a stack changes what the box above needs, and so on. Sequential impulse (SI) solving (a form of projected Gauss Seidel) iterates the whole contact list multiple times per frame (5 20 typical; Box2D defaults to 8), re reading current velocities each pass so corrections propagate through the whole stack. Warm starting, caching each contact's accumulated impulse from the previous frame and applying it immediately before iterating, exploits the fact that resting contacts barely change frame to frame, cutting the iterations needed for a settled stack from 20 down to 3 4. Warm started accumulated impulses must still be clamped  using the "apply delta against the cached total, then re clamp" pattern, and must be matched to the same contact pair across frames via a persistent contact cache/ID, a stale match causes velocity spikes.

Box on floor contacts specifically need two contact points (the manifold work from Level 7), or the unbalanced torque from a single point will make resting boxes rock and spin instead of settling flat.

Prove it: Resolve a stack of boxes/circles with an impulse solver so they bounce with a tunable restitution, slide and stick under friction, sink no further than a small slop, and come to rest without jitter.

Level 9, Character Controllers, Rigid Bodies, and Engine vs. Custom.

Capability: Explain why player characters are almost never raw dynamic rigid bodies; implement a kinematic collide and slide controller with slope limits, step offset, and ground snapping; and articulate a defensible rule for engine physics vs. custom code.

Concept cluster: dynamic rigid bodies vs. kinematic character controllers and why platformer/FPS movement is faked; collide and slide (move, detect, project remaining motion, repeat); swept tests/shapecasts to avoid tunneling; slope limits, step offset, ground snapping, coyote time; triggers/sensors vs. solid colliders; mature engine physics vs. custom; compound shapes; the control vs effort vs correctness tradeoff.

Teaching

A dynamic body is a participant: the solver applies forces/impulses and decides where it ends up, it can be pushed sideways, spun by friction, jittered on a slope edge. A kinematic body is an authority: you move it directly (by setting velocity or position), and the physics world reports collisions to you, but nothing forces its trajectory. Static bodies never move. Player characters are almost always kinematic because a dynamic body's unpredictability, getting knocked around, spinning at odd angles, jittering at rest, is exactly what makes games feel broken. Mario's deceleration is tuned for feel, not derived from friction coefficients.

Because a kinematic body isn't pushed out of walls automatically, you implement that yourself: collide and slide. The loop: (1) compute desired displacement = velocity no dt; (2) sweep the collider ("shapecast") along it and find the first contact; (3) if nothing's hit, move fully; (4) if something's hit, move to just short of contact (a small separation epsilon, 0.001 units, to avoid degenerate zero distance contacts on the next query); (5) project the remaining displacement onto the hit surface plane, removing the into surface component  so only the tangential "slide" component survives; (6) repeat from step 2 with the new remaining vector, capped at 3 5 iterations (concave corners can otherwise cause the projection to chase itself in circles).

Why a shapecast/swept test and not just a raycast: a raycast only checks a single point's path, but the character has volume, its edges could clip geometry even if the center line is clear. A capsule is the near universal character collider shape because its rounded ends slide smoothly over edges without catching, and its constant radius profile keeps the sweep math well conditioned.

Slope limits: test, surfaces steeper than the limit are either treated as walls (collide and slide naturally redirects horizontally) or trigger a downhill slide velocity, which feels more natural in modern action games. Step offset: without special handling, a small stair or ledge registers as a wall because the capsule's bottom hits its vertical face. The fix probes downward from slightly above the obstacle at the character's leading edge; if walkable ground is found within stepHeight (typically 30 50cm for a human), the character is lifted onto it before the horizontal sweep continues, but you must also shapecast upward first to confirm no ceiling blocks the lift, or you'll shove the character into geometry above. Ground snapping: walking over the peak of a hill would otherwise leave the character briefly airborne as gravity "catches up", ugly. If the character was grounded last frame and has no upward velocity, probe down a short snap distance and stick to any walkable surface found, guarded carefully so it doesn't fight jump code (usually disabled for a few frames after a jump begins). Coyote time, a 100 200ms grace window after walking off a ledge during which jump still registers, isn't physically real but reliably feels better, because players press jump slightly late constantly.

Triggers/sensors are colliders with physical response disabled, they fire overlap events but exert no force, used for pickups, damage zones, cutscene triggers. For a kinematic controller you typically run your own overlap query after movement completes, rather than relying on automatic callbacks, for predictability. A related gotcha: kinematic bodies (like moving platforms) don't automatically push other kinematic bodies (the player), you must detect standing on a moving platform and manually add the platform's velocity to the character's displacement.

Engine vs. custom is the core judgment call at this level. Mature libraries, Unity's CharacterController (PhysX backed), Unreal's CharacterMovementComponent, Godot's CharacterBody3D/move and slide (Jolt backed in Godot 4), Jolt's CharacterVirtual, have solved the edge cases (concave corner jitter, tunneling at speed, step/slope interplay) that take weeks to discover yourself. Reach for the engine's controller when your movement fits its standard model (walk/run/jump/slope/steps/simple platforms); write custom when movement is genuinely nonstandard (wall running, swimming, arbitrary gravity, grappling hooks), the engine's abstractions actively fight your design, or you need guarantees (e.g. determinism for lockstep, discussed next level) the engine layer can't promise. Custom isn't inherently more correct, it's more work, and that work is exactly the edge cases the mature libraries already paid for.

Prove it: Build a collide and slide kinematic character controller that walks into walls without sticking, climbs slopes up to a limit, steps over small ledges, and snaps to the ground, and write a short, defensible rule for when you would reach for engine physics instead of custom code.

Level 10, Stable, Deterministic Simulation at Scale.

Capability: State what determinism requires and why cross platform floating point is a hazard; connect this to lockstep/rollback networking; stop tunneling with CCD; recover performance at scale with sleeping and islands; tune solver parameters; and diagnose the classic failure modes (jitter, sinking, explosions, tunneling, drift).

Concept cluster: what determinism requires (fixed timestep, fixed iteration/order, reproducible arithmetic); why cross platform floating point is a hazard; fixed point and other reproducibility strategies; lockstep and rollback networking as consumers of determinism; continuous collision detection (CCD) and conservative advancement; sub stepping; sleeping bodies and contact islands; solver tuning (iterations, gravity, slop, restitution thresholds, warm starting); diagnosing classic failure modes.

Teaching

Determinism means: same initial state + same inputs + same code becomes same output, every time, ideally across machines. It requires three things together: a fixed timestep (Level 3's accumulator, varying dt solves a "different equation" every frame), a fixed and consistent order of operations (contacts must be processed in a stable order, e.g. sorted by body ID pair, because a Gauss Seidel style solver's result depends on the order constraints are applied; a hash map based broad phase with unstable iteration order silently breaks this), and reproducible arithmetic.

Reproducible arithmetic is the hard part. IEEE 754 floating point is deterministic per operation, but real toolchains diverge: x87's 80 bit extended precision registers vs. 64 bit SSE2; compiler reordering under (floating point addition isn't associative at the bit level, so ≠ in general); fused multiply add rounding once instead of twice; SIMD vs. scalar code paths; and math libraries (sin, sqrt, atan2) that aren't required to be bit identical across platforms. Mitigations, roughly in order of effort: force SSE2 and disable x87 extended precision; disable fast math / use strict float semantics; use fixed point arithmetic (integers scaled by a power of two, perfectly reproducible across all platforms, at the cost of managing overflow and losing dynamic range, standard in competitive fighting games and RTS titles that need byte identical replays); or accept non determinism and use authoritative state synchronization instead of lockstep. Same machine/same platform determinism (replays, save states) is much easier than true cross platform determinism, often just locking FIXED DT and iteration order suffices.

This isn't academic: it's the load bearing requirement for two networking architectures. Lockstep has every peer simulate identically and exchange only inputs, bandwidth stays proportional to input size regardless of world size (this is how Age of Empires/Starcraft style RTS games work), but a single divergent float forks the simulations silently, which is why lockstep games periodically hash and compare state to detect desyncs. Rollback (GGPO style) networking predicts remote inputs, simulates ahead speculatively, and rewinds+replays when real inputs arrive and differ, requiring both determinism (so replay matches what would have happened) and the ability to save/restore full simulation state cheaply, bounding how many frames you can roll back.

Tunneling, a fast object passing through thin geometry between discrete checks, is addressed with continuous collision detection (CCD). Swept tests analytically compute the exact time of impact for simple shapes (e.g. a swept sphere against a triangle) across the whole step interval. Conservative advancement is the general purpose approach for arbitrary convex bodies: advance both bodies by a computed safe upper bound, recompute, repeat until the gap closes, "conservative" meaning the bound is always safe, never skipping past a collision, though it can stall on nearly parallel face face configurations. Speculative contacts (used in Box2D 2.3+ and Unity 2D) are a cheaper approximation: generate a one sided contact constraint for any pair whose swept bounding volumes overlap, even before actual contact, firing only if real interpenetration would occur, much cheaper than true CCD, with some false positives, and less bulletproof for very thin walls at extreme speed. CCD should be enabled selectively, the rule of thumb is whenever an object's per frame travel distance could exceed its own minimum dimension, because it's meaningfully more expensive than discrete checks. Sub stepping (running physics at a multiple of the main tick rate, e.g. 4 16x, for especially stiff systems like vehicle suspension or cloth) is a related tool for stability rather than tunneling specifically.

Sleeping puts bodies below a velocity/angular velocity threshold, for several consecutive frames, into an inactive state excluded from integration and solving, this can cut CPU cost by 80%+ in scenes with many resting objects. Crucially, sleeping must operate at the level of contact islands (connected components of the body/contact/joint graph), you cannot sleep a body in isolation, because a stack of ten boxes sleeping unevenly would let the awake ones drift; the whole island sleeps together and wakes together when any member is disturbed. Tuning knobs: sleep velocity threshold (too high sleeps visibly moving bodies; too low never sleeps due to constant micro jitter) and a sleep countdown (require N consecutive below threshold frames, typically 20 60, before actually sleeping, to avoid toggling).

Solver tuning is where craft becomes empirical: iteration count trades accuracy for cost (8 velocity iterations is a common default; tall stable stacks may need 20+); the Baumgarte position correction factor trades pop artifacts against slow sinking; slop trades jitter against visible sinking; restitution threshold trades infinite micro bounce against balls that don't bounce at all; warm starting trades a small bookkeeping cost for dramatically fewer iterations needed on resting contacts; and gravity itself must match your world's unit scale (using "10" for nice round numbers, or getting centimeters vs. meters wrong by 100x, both produce visibly wrong feeling simulations).

Mastery here is diagnostic: given a jittering stack, a body sinking into the floor, an exploding simulation, or drift over a long session, you should be able to name the likely mechanism (bad timestep, solver divergence, floating point issue, tunneling edge case, bad coefficient) and pick a fix with an honest accounting of what it costs in stability, performance, and feel, because nothing here is ever fully finished; production physics is a permanent set of tradeoffs, not a solved problem.

Prove it: Take a custom or engine backed simulation and harden it: lock it to a fixed step with a defined iteration order, enable CCD on fast bodies, add sleeping/islands, and demonstrate that a given input sequence produces an identical result across repeated runs (and ideally across machines), while diagnosing any jitter, explosion, or tunneling that appears.

Glossary.

AABB (Axis Aligned Bounding Box), A box whose faces are always parallel to world axes; overlap reduces to per axis interval checks.

AABB Tree, See Bounding Volume Hierarchy.

Accumulator Pattern, Banks real elapsed time and pays it out to the physics sim in fixed size chunks; leftover carries to next frame.

Anchored / Pinned Point, A Verlet/PBD particle whose position is held fixed regardless of constraint solving.

Angular Impulse / Angular Velocity, Instantaneous change in angular momentum; rate of rotation (rad/s).

Axis of Least Penetration, The SAT axis with smallest overlap; becomes the collision normal.

Baumgarte Stabilization, Positional correction technique feeding a fraction of penetration depth back as corrective velocity each frame.

Body (dynamic / kinematic / static), Fully simulated / moved directly by code / never moves.

Bounding Volume / Bounding Volume Hierarchy (BVH), A simple shape approximating an object for cheap tests / a tree of nested bounding volumes enabling O(log n) pruning.

Broad Phase / Narrow Phase, Cheap candidate culling / exact overlap tests on survivors.

Capsule, Cylinder capped with hemispheres; the standard character collider shape.

Center of Mass, Weighted average position of a body's mass; forces here cause pure translation, elsewhere they add torque.

Character Controller, A kinematic body moved by code with collide and slide, not by the solver.

Coefficient of Restitution (e), 0 (perfectly inelastic) to 1 (perfectly elastic) bounciness ratio.

Collide and Slide, Move, detect first contact, project remaining motion onto the surface, repeat.

Collision Island / Layer / Mask, Group of bodies connected by active contacts (unit of sleeping) / bitmask categories for filtering which pairs test against each other.

Collision Manifold / Normal, Full contact description (normal, depth, points) / unit vector perpendicular to contact, pointing the separation direction.

Compound Shape, Multiple convex primitives combined on one body.

Conservative Advancement, CCD technique advancing bodies by safe maximum steps until contact.

Contact Point, A specific touching location; multiple points form a manifold for stable resting contact.

Continuous Collision Detection (CCD), Testing over the full swept path, not just endpoints, to prevent tunneling.

Convergence, Iterative solvers approaching the correct answer as iterations increase.

Convex Shape, Any interior line segment stays inside the shape; foundation of SAT/GJK.

Coordinate Convention, Axis handedness/orientation (y up vs y down, etc.); mixing conventions is a common bug source.

Coyote Time, Grace window after walking off a ledge during which jump still works.

Cross Product / Dot Product, Vector op producing a perpendicular vector (used for SAT axes, torque) / scalar measuring directional alignment (used for projections, velocity along a normal).

Damping (Linear/Angular), Drag like velocity reduction proportional to speed.

Delta Time (dt), Elapsed real seconds between ticks; the multiplier for frame rate independence.

Determinism, Same inputs always produce bit identical results; requires fixed timestep, fixed order, reproducible arithmetic.

Discrete Collision Detection, Testing only at frame endpoints; vulnerable to tunneling.

Distance Constraint, Rule that two particles stay a fixed distance apart, enforced by projection.

Dynamic Body / Rigid Body, Fully solver simulated object / a body treated as non deforming.

EPA (Expanding Polytope Algorithm), Follows GJK to extract penetration depth/normal from an overlap.

Euler Integration (Explicit), Update velocity from acceleration, then position from OLD velocity; systematically adds energy to oscillators.

Fixed Point Arithmetic / Fixed Timestep, Scaled integer numbers, deterministic across platforms / constant duration physics steps regardless of render rate.

Force / Net Force / Force Accumulator, Vector causing momentum change / vector sum of all forces this frame / per body vector zeroed and refilled each tick.

Frame Rate Independence, Simulation outcome doesn't depend on render fps.

Friction (Coulomb), Tangential resistance to sliding; static holds below a threshold, kinetic applies while sliding.

Game Loop, update then render loop driving the whole simulation.

GJK (Gilbert, Johnson, Keerthi), Iterative overlap test operating on the Minkowski difference.

Gravity, Constant downward acceleration applied every frame.

Ground Snapping, Keeps a character glued to sloped/stepped ground rather than floating off it.

Hitscan, Instant resolution shooting via raycast rather than a simulated projectile.

Impulse, Instantaneous momentum (velocity) change; Impulse = mass no Δvelocity.

Inertia Tensor / Moment of Inertia, Rotational analog of mass (3x3 matrix in 3D, scalar in 2D).

Integration, Numerically advancing state forward in time via derivatives.

Interpenetration, Overlap that shouldn't exist; small amounts corrected, large amounts indicate a bug.

Inverse Mass, 1/mass, stored to replace division with multiplication; 0 represents infinite/static mass.

Iterative Relaxation, Repeatedly applying each constraint until the system converges.

Joint / Constraint (Rigid Body), A rule restricting relative motion between two bodies (hinge, distance, motor).

Jitter, Rapid undesired oscillation, usually from restitution at low speed, weak correction, or oversized timestep.

Kinematics / Kinematic Body, Motion description without forces / a body moved directly by code, not solver forces.

Lockstep Networking, All peers simulate identically, exchanging only inputs; requires determinism.

Mass, Resistance to acceleration; F=ma.

Minimum Translation Vector (MTV), Shortest vector separating two overlapping shapes; direction=normal, length=penetration depth.

Narrow Phase, See Broad Phase.

Newton's Three Laws, Inertia; F=ma; action reaction.

OBB (Oriented Bounding Box), A box that rotates with its object, unlike an AABB.

Octree / Quadtree, 3D/2D hierarchical spatial subdivision structures.

Penetration Depth, Magnitude of overlap along the collision normal.

Particle, A point mass with only position (Verlet: implicit velocity via prev position).

PBD (Position Based Dynamics), Constraints enforced by directly moving positions, unconditionally stable.

PhysX / Bullet / Box2D / Jolt Physics, NVIDIA's rigid body SDK (Unity/Unreal) / open source rigid+soft body library / Erin Catto's 2D sequential impulse engine / modern high performance 3D library (Godot 4, Horizon Forbidden West).

Positional Correction, Adjusting positions post solve to reduce accumulated penetration (Baumgarte or split impulse).

Projection (onto an axis), The min,max interval a shape occupies when projected onto a direction; core of SAT.

Ragdoll, Rigid bodies connected by joints approximating a skeleton, active when control is released.

Raycast, Query for what a ray first hits; used for hitscan, line of sight, ground probes.

Rollback Networking, Predicts inputs, simulates ahead, rewinds+replays on misprediction; requires determinism + saveable state.

SAT (Separating Axis Theorem), Two convex shapes don't overlap iff some axis separates their projections.

Semi Implicit (Symplectic) Euler, Update velocity first, then position using the NEW velocity; far more stable than explicit Euler.

Sensor / Trigger, A collider that detects overlap without generating physical response.

Sequential Impulse Solver, Processes contacts one at a time, iterating multiple passes to converge on stacked/coupled contacts.

Shapecast / Swept Test, Sweeping a volume (not just a point) along a path to find first contact.

Simulation Tick, One physics update: integrate becomes advance becomes detect/resolve collisions becomes correct.

Slab Test, Ray vs AABB via treating the box as intersecting pairs of parallel planes.

Sleeping, Excluding at rest bodies from integration/collision until disturbed; operates per contact island.

Slope Limit / Step Offset, Max walkable surface angle / max obstacle height a character auto climbs.

Slop (Allowed Penetration), Small tolerated overlap below which no correction fires, preventing jitter.

Soft Body, A deforming body (cloth, rope, jelly); implemented via PBD, springs, or FEM.

Spatial Grid / Spatial Hash, Broad phase structure dividing space into cells, optionally hashed for unbounded worlds.

Spiral of Death, Slow physics causing longer frames causing more physics work, until the game locks up; fixed by clamping max frame time.

Spring, Force pulling two points together proportional to extension beyond rest length (Hooke's Law); requires small steps or implicit integration to stay stable.

State Interpolation / Extrapolation, Blending or projecting rendered position between/beyond physics ticks.

Static Body, Infinite mass, never moving body (inverse mass 0).

Sub Stepping, Dividing one frame into multiple smaller fixed steps for stiff/fast systems.

Support Function, Given a direction, returns the shape's extremal point in that direction; basis of GJK/EPA.

Sweep and Prune (Sort and Sweep), Broad phase sorting AABB interval endpoints and sweeping for overlaps, efficient incrementally.

Tunneling, Fast object passing through thin geometry undetected between discrete checks.

Velocity / Velocity Verlet, Rate of change of position / Verlet variant that stores velocity explicitly for better accuracy under varying forces.

Verlet Integration, Derives velocity implicitly from current/previous position difference; very stable for constraints.

Warm Starting, Seeding an iterative solver with the previous frame's impulses to speed convergence.

World Units, The simulation's internal unit system, distinct from screen pixels.


Part 5. Game Loop And Moving A Thing.

L01, The Game Loop, Delta Time, and Your First Moving Object.
Motion is just arithmetic applied repeatedly: give something a position and a velocity, multiply by time, and it moves.

Tier: Beginner Lesson handle: Make an object glide across the screen at a constant real world speed (e.g. 200 units/sec) that looks identical whether the game runs at 30, 60, or 144 fps.

Intuition.

Imagine you are driving on a highway at 60 miles per hour. Your speedometer does not care whether you measure your progress every second, every ten seconds, or every minute. The arithmetic just scales: in one second you cover 1/60th of a mile; in ten seconds, 10/60ths of a mile; in a minute, a whole mile. The speed stays constant regardless of how frequently you check the odometer.

A game object moving across the screen works exactly the same way. The object has a speed, say 200 game units per second. The game checks in on it many times a second, each check separated by a tiny slice of time. If you multiply the speed by that slice, you get the distance covered in exactly that slice. Add that distance to the position, and the position is correct. Do this again and again, sixty times a second or a hundred and forty four times a second, and the object traces an identical path at an identical real world speed, because you are always multiplying by the actual elapsed time rather than assuming every check is the same size.

That tiny slice of elapsed time is called delta time (written dt). It is the single most important number in real time simulation. Everything in this entire guide, forces, collisions, constraints, rigid bodies, is built on top of this one foundational idea: multiply by dt to make quantities independent of frame rate.

What's Actually Happening.

The game loop.

A game, at its core, is an infinite loop. It runs until you quit. Each pass through the loop is called a frame, and on every frame the engine does two things, in this order:
Update, advance the simulation by one time step. Move things, apply physics, handle input, run game logic.
Render, paint the current state of the simulation to the screen.

The update always comes first. You calculate where everything is, then you draw it. This separation matters: update is about truth; render is about perception. In some architectures they even run on different threads, but for now think of them as two sequential phases.

That is the whole loop. Everything else, physics engines, animation systems, networking, is code that runs inside update.

Frames and the simulation tick.

Each call to update is called a tick (or sometimes a step). The simulation is a series of discrete snapshots in time. Between frames the CPU does its work and the GPU draws the last snapshot, then the cycle repeats. The game's universe does not flow continuously; it jumps from snapshot to snapshot so fast that the human eye perceives motion.

Most monitors refresh at 60 Hz, meaning they redraw 60 times per second. Many games target this as a "locked" frame rate. High refresh monitors run at 120, 144, or 240 Hz. If you drop below 30 frames per second, motion starts to feel noticeably choppy. At 60 fps the average frame takes about 16.67 milliseconds. At 144 fps it is about 6.94 milliseconds. At 30 fps it is about 33.33 milliseconds.

Your simulation must produce the same real world outcome at all of these rates. That is where delta time comes in.

Delta time.

Delta time is the number of seconds that elapsed since the previous frame was processed. Your platform or engine gives you this number. You must pass it into every piece of simulation logic that involves motion or change over time.

At 60 fps, (seconds).
At 30 fps, (seconds).
At 144 fps, (seconds).

Notice: if you run at 30 fps instead of 60 fps, each dt is twice as large. So when you multiply velocity by dt, each tick moves the object twice as far, but there are half as many ticks. The total distance per second remains the same. That is the arithmetic that saves you.

Position and velocity as 2D vectors.

A position is a point in space: where the object is right now. In 2D, it is a pair of numbers, an x coordinate and a y coordinate. In 3D it adds a z coordinate. We write this as a vector: or.

A velocity is a rate of change of position, how fast and in what direction the position is changing. Like position it is a vector: in 2D. The magnitude (length) of the velocity vector is the speed, measured in units per second.

For example:
means "moving 200 units per second in the positive x direction", straight right.
means "moving 150 units per second in the negative y direction", either up or down, depending on your coordinate system.
is roughly 200 units/sec diagonally, because.

The position update equation.

The fundamental kinematic update is:

Or written for each component separately:

That is it. That is the entirety of what this lesson is about. Everything else in physics simulation is elaborating on what goes into velocity (and later, acceleration) and how dt should be handled. But this one liner is the engine of motion.

Frame rate independence.

"Frame rate independent" means: the simulation outcome does not depend on how many frames per second the game runs. An object moving at 200 units/sec should travel exactly 200 units in one real world second whether the game ticks 30 times or 300 times in that second.

Let's verify the arithmetic for 60 fps over one second:
Each frame:
Each frame the object moves:
Over 60 frames: yes

At 30 fps:
Each frame:
Each frame the object moves:
Over 30 frames: yes

The multiplication by dt is the key. If instead you had written, hard coding 60, then at 30 fps the object would only move half as far per second. This bug is extremely common in beginner code.

World units vs. screen pixels and coordinate conventions.

Your game simulation operates in world space, measured in world units. A "world unit" can mean anything: centimeters, meters, feet, tiles, whatever makes sense for your game. What matters is that you pick a consistent scale and stick to it.

The renderer is responsible for translating world space positions into screen pixels. This translation involves a camera transform. For a simple 2D game you might decide "1 world unit = 16 pixels." A character at world position would be drawn at screen pixel. The physics simulation never knows or cares about pixels; it only works in world units.

Coordinate conventions vary by engine and framework, and this trips up beginners constantly:
Screen space in most 2D frameworks (HTML Canvas, SDL, SFML, pygame) has the y axis pointing downward: the top left of the screen is, and y increases as you go down. This is the legacy of CRT scanlines.
World space in many physics and math conventions (and 3D engines) has y pointing upward, matching the standard Cartesian plane.
Unity 2D uses y up world space; Godot historically used y down in 2D (with a note that Godot 4 still defaults to y down in 2D).
3D engines typically use either y up (Unity, Godot, three.js) or z up (Blender, Unreal Engine by default) world space.

For this lesson, just be aware that "negative y = down" in some environments and "positive y = down" in others. Decide which convention your chosen environment uses, write it at the top of your code as a comment, and never fight the convention. When we discuss collision detection and physics in later rungs we will always be explicit about which axis is "up."

Kinematics vs. dynamics, a vital distinction.

This lesson teaches kinematics: the description of motion without asking what causes it. We set a velocity, and the object moves. We do not ask where the velocity came from.

Dynamics is the study of what causes motion: forces. In a dynamics simulation, instead of directly setting velocity, you apply forces (gravity, friction, a rocket thrust), which cause acceleration, which changes velocity, which changes position. Dynamics is the subject of L02 onward.

The distinction matters because:
Kinematic motion is completely predictable and easy to control. It is great for moving platforms, projectiles on a predetermined path, UI elements sliding in and out.
Dynamic motion emerges from forces and is harder to control precisely but feels more physically realistic.

In many game engines this distinction is formalized: a "kinematic body" is one you move directly by setting its velocity or position; a "dynamic body" or "rigidbody" is one governed by forces. Even in a full physics engine you will sometimes want kinematic motion.

By the end of this lesson you are writing kinematic code. Starting with L02, you will add the force layer on top.

The Workflow (copy this).

Here is the workflow you will use every time you build or debug a moving object in a game:

1. Define your coordinate system and scale.
Decide: which direction is positive x? positive y? What does 1 world unit represent? Write this as a comment at the top of your simulation file. Example.

2. Give the object a position (a 2D or 3D vector).
Start it somewhere reasonable. or, just not off screen.

3. Give the object a velocity (a 2D or 3D vector in units/sec).
means "200 units per second to the right." Make it something you can verify visually: if 1 unit = 1 pixel and your screen is 800 pixels wide, a velocity of 200 px/sec should cross the screen in 4 seconds.

4. Obtain delta time from your platform or engine each frame.
Unity:
Godot 4 (GDScript): delta is passed automatically to and.
pygame: compute it from or, divide by 1000 to convert milliseconds to seconds.
HTML Canvas / JavaScript requestAnimationFrame: compute where timestamp is the argument passed to your callback.
SFML (C++):

5. Apply the update equation every frame, inside your update function.

6. Pass the updated position to the renderer.
Draw your object at. The renderer converts world coordinates to screen coordinates; keep that logic separate from the simulation.

7. Visually verify frame rate independence.
Run your game at a deliberately low frame rate (many engines have a "max FPS" cap) and at the default rate. The object should reach the same position at the same real world time. If slowing the frame rate makes the object move slower, you have a dt bug.

Produce the Artifact.

Your goal: a moving object that crosses the screen at 200 units/sec, indistinguishable at 30 fps vs. 60 fps vs. 144 fps.

Below is illustrative pseudocode that you should translate into your engine or language of choice. The concepts and structure are universal.

Pseudocode (engine agnostic).

Unity specific example (C ).

Note: In a real Unity project with a Rigidbody2D you would set velocity on the rigidbody component instead, so the physics engine integrates it. But for a pure kinematic demonstration, just to understand the concept, modifying transform.position directly is illustrative and correct.

Godot 4 (GDScript) example.

In Godot, is called once per rendered frame; delta is already in seconds. This is the natural place for kinematic movement. (Physics driven objects would instead use with a CharacterBody2D or RigidBody2D, a distinction we will revisit in L03.)

HTML Canvas / JavaScript example.

Note the safeDt clamp. When a browser tab is hidden or the computer wakes from sleep, requestAnimationFrame can deliver a very large dt (several seconds). Clamping prevents the object from teleporting. A common maximum is (representing a worst case of 20 fps), though the right value depends on your game.

Self check: verifying frame rate independence.
Add a counter that accumulates elapsed time. After exactly 4.0 seconds of real time, your object (starting at x=50, velocity x=200) should be at x ≈ 850 (50 + 200 no 4). Print the position to a console and confirm.
In your engine, find the setting to limit frame rate (Unity, Godot: ). Repeat the test. The result after 4 real seconds should still be x ≈ 850.
If you have access to a 144 Hz monitor, run it unlocked. Same result, same position.

If all three match within a small floating point rounding error (a few thousandths of a unit), you have frame rate independence. If the 30 fps run ends up at x ≈ 450, you are missing dt, you are adding velocity directly without scaling by elapsed time.

Pitfalls.

1. Forgetting to multiply by dt entirely.

The most common beginner mistake. Code like moves the object by 200 units per frame instead of 200 units per second. At 60 fps the object covers 12,000 units per second, 60 times too fast. At 30 fps it covers 6,000 units per second. The speed is not only wrong, it is frame rate dependent.

Fix: Always write. Make dt a named variable so it is obvious when it is missing. Some teams enforce a code review rule: if you see without, it is automatically a bug.

2. Using dt in milliseconds instead of seconds.

Many platforms report time in milliseconds (pygame's, JavaScript, SDL's SDL GetTicks). If you forget to divide by 1000, your dt is 60 instead of 0.016, and your object teleports across the screen instantly.

Fix: Convert to seconds immediately when you receive the value. Put this conversion in one place and never use the raw millisecond value in physics calculations.

3. Computing dt incorrectly across frames.

The right pattern is: save the time at the end of each frame; at the start of the next frame, subtract the saved time from the current time. If you accidentally compute the time between two measurement points inside the same frame, dt will be nearly zero.

Fix: Store lastFrameTime before sleeping or rendering. Compute at the very top of the loop, then update.

4. Not clamping dt for large spikes.

When a game pauses (breakpoint, tab switch, system dialog), real time elapses but the game loop is not running. When the loop resumes, dt can be many seconds. Applying will launch the object far off screen, potentially breaking collision logic, teleporting through walls, or causing numerical instability.

Fix: Clamp dt to a reasonable maximum before use. The threshold is game dependent; 50 ms (0.05 s, representing 20 fps) is a common default. Anything larger than that gets clamped. The simulation will appear to slow down in extreme lag spikes rather than diverge.

5. Mixing world units and screen pixels in the same calculation.

If your velocity is in pixels/sec but your position is stored in world units, the object moves at a rate that depends on your pixel to unit scale factor. This causes objects to move at different speeds when you change the camera zoom.

Fix: Keep the physics simulation entirely in world units. The renderer alone converts world coordinates to screen pixels. A simple linear transform is all you need.

6. Applying physics in LateUpdate (Unity) or forgetting to use physics process (Godot).

In Unity, Update runs every rendered frame; FixedUpdate runs at a fixed timestep set in Project Settings (default 50 Hz). For most kinematic demos either works, but mixing them can cause jitter. In Godot, physics process is the equivalent of FixedUpdate. Moving a physics body using process (per rendered frame) instead of physics process (per physics tick) creates subtle inconsistencies when the game is under load.

Fix: For kinematic objects that do not interact with the physics engine, Update / process with dt is fine. For objects that participate in collision detection via the physics engine, use the engine's fixed timestep callback (FixedUpdate / physics process). We discuss this trade off more in L03.

7. Confusing speed (scalar) and velocity (vector).

"The player moves at 200 speed" is ambiguous. Speed is a magnitude; it has no direction. Velocity is speed with direction. If you intend "200 units/sec to the right," say, not. Applying a scalar as if it were a vector component (e.g. setting and ) will make the object move diagonally at units/sec, not 200.

Fix: Always represent intended motion as a velocity vector. If the player can move in any direction based on input, compute a unit direction vector (length 1) from the input, then multiply by speed to get velocity.

Terms Used.
Game loop, The continuously running while loop that drives a real time game. Each iteration processes one frame: update the simulation state, then render it.
Frame, One complete iteration of the game loop. At 60 fps there are 60 frames per second.
Tick (simulation tick / step), One call to the update function; one discrete advance of the simulation. The terms "frame" and "tick" are sometimes used interchangeably, but in engines with a fixed timestep physics step, a "tick" may happen at a different rate than a "frame."
Delta time (dt), The elapsed time (in seconds) between the start of the previous frame and the start of the current frame. The key multiplier for frame rate independence.
Frame rate independence, The property that simulation outcomes (positions, velocities, outcomes of collisions) are the same regardless of how many frames per second the game runs.
Position, A vector representing the location of an object in world space. In 2D. In 3D.
Velocity, A vector representing the rate of change of position, measured in world units per second. Its magnitude is speed; its direction is the direction of motion.
Speed, The scalar magnitude of the velocity vector. Always non negative.
Vector, An ordered set of numbers (components) representing a quantity that has both magnitude and direction. In game physics, used for positions, velocities, accelerations, and forces.
World space / world units, The coordinate system in which the simulation lives. Distinct from screen pixels; the renderer converts between the two.
Screen space / screen pixels, The coordinate system of the display, measured in pixels. Typically has the origin at the top left corner with y increasing downward in 2D frameworks.
Camera transform, The mathematical operation that converts world space coordinates to screen space coordinates. Usually involves translation (offsetting by camera position) and scaling (zoom level / pixels per unit).
Kinematics, The branch of mechanics that describes motion (position, velocity, acceleration) without considering the forces that cause it.
Dynamics, The branch of mechanics that explains motion in terms of forces and masses. Newton's laws live here.
Kinematic body, In game engines, an object whose motion you control directly (by setting position or velocity) rather than via forces. Useful for platforms, scripted characters, UI elements.
Dynamic body / rigidbody, An object whose motion is governed by the physics engine applying forces. Handles gravity, collision responses, and constraint solving automatically.
Unit direction vector (normalized vector), A vector whose magnitude is exactly 1. Represents direction without encoding any speed information. Multiply by a speed scalar to get a velocity vector.
Fixed timestep, A mode where the simulation always steps by the same dt regardless of rendering frame rate. Used by physics engines for numerical stability. Distinct from variable dt used in simple kinematic simulations.
dt clamping, Capping dt to a maximum value to prevent large time step spikes from destabilizing the simulation.

Going Deeper.

Before you move to L02, get the following comfortable, not just read, but done:

Practice tasks:
Implement the moving object artifact in whichever environment you will use throughout this guide (Unity, Godot, a bare HTML Canvas, pygame, or a C++ window with SFML). Run it, confirm it moves, then artificially cap the frame rate at 30 fps and verify the real world speed is unchanged.
Change the velocity to. Verify that the object moves diagonally and that its apparent speed looks about the same as the purely horizontal case. Compute by hand or in a REPL to confirm it is ≈ 200.
Add a wrapping mechanic: when the object exits the right edge, it reappears from the left; when it exits the bottom, it reappears from the top. This forces you to think clearly about your coordinate system and screen bounds, a habit that pays off in every future lesson.
Pause the game loop for five seconds (sleep in a test script, or note the position, alt tab away for five seconds, then come back) and observe what happens to dt and position. Add a clamp and observe that the simulation gracefully pauses rather than teleporting.
Remove from your update line intentionally. Observe how the behavior changes at different frame rates. This is the most educational thing you can do: seeing the bug in action makes it unforgettable.

Concepts to read more about (optional but valuable at this stage):
IEEE 754 floating point representation, why very small or very large dt values accumulate error over time, and why the 32 bit float used in most game engines has limited precision for large world coordinates.
requestAnimationFrame vs. setInterval in JavaScript, why requestAnimationFrame is preferred for game loops in the browser.
Unity's Time class, Time.deltaTime, Time.fixedDeltaTime, Time.timeScale (useful for slow motion effects), and Time.unscaledDeltaTime (which ignores timeScale).
Godot's Engine.max fps and physics ticks per second, how to decouple the rendering rate from the physics step rate.

You now have the foundation: a game loop, a delta time, and an object that moves at a consistent real world speed. Everything else in simulation, and in this guide, is a layer on top of this.

But notice what we cannot do yet. If you want the object to speed up from a standing start, or fall under gravity, or bounce off a wall with realistic behavior, you cannot just change the position directly. You need to model the cause of velocity change: force and acceleration. Acceleration is to velocity what velocity is to position, it is the rate of change. And the machinery that connects force to acceleration to velocity to position is the Euler integration method, the simplest numerical integrator in existence.

That is exactly where L02 begins: you will add gravity to your object, watch it fall, and learn why naively applying Euler integration is both incredibly useful and, in certain conditions, subtly wrong.


Part 6. Forces Acceleration And Euler.

L02, Newton's Laws, Gravity, and Integrating Motion with Explicit Euler.
The universe charges interest every frame: understanding how forces accumulate into acceleration, and how to integrate that acceleration into believable motion.

Tier: Beginner Lesson handle: Implement a projectile (or a jump arc) that accelerates under gravity and slows under linear drag using explicit Euler, with a jump implemented as an instantaneous upward impulse.

Intuition.

Imagine you are standing on a frozen lake holding a bowling ball. You push the ball away from you. Two things happen simultaneously: the ball slides across the ice in one direction, and you slide in the opposite direction. Nobody told the universe to do that, it just did, because forces always come in pairs and momentum is always conserved.

Now imagine the ice isn't perfectly frictionless. Every second the ball rolls, the surface grabs it just a little. Its speed bleeds away gradually, not all at once. The friction is a continuous force opposing motion. You could model it as a tiny backward push applied every single frame of the ball's journey.

Finally, imagine you drop the ball from your hand. Gravity doesn't wait for you to press a button, it starts pulling immediately, accelerating the ball downward 9.8 meters per second for every second it falls. After one second it's doing 9.8 m/s downward. After two seconds, 19.6 m/s. That relentless accumulation is what makes falling feel heavy and inevitable.

All of game physics is built on those three pictures: forces come in pairs (Newton's Third), objects resist changes to their motion proportional to their mass (Newton's Second, F = ma), and an object in motion stays in motion unless acted on by a force (Newton's First). Your job as a physics programmer is to simulate these ideas one small timestep at a time.

Explicit Euler integration is the simplest way to do that bookkeeping. Think of it as updating a spreadsheet once per frame: row one is your forces, row two is your acceleration derived from those forces, row three is your velocity updated by that acceleration, row four is your position updated by that velocity. Every frame you fill in the next row. The result isn't perfect, the spreadsheet accumulates small rounding errors, but for a beginner lesson about jumping and falling, it is entirely sufficient.

What's Actually Happening.

Newton's Three Laws (in plain English).

First Law, Inertia. An object that isn't being pushed keeps doing whatever it's already doing. If your spaceship is drifting at 200 m/s to the right in a vacuum, it will keep drifting at exactly 200 m/s to the right forever, unless a rocket fires or something hits it. In code terms, if no forces act this frame, velocity does not change.

Second Law, F = ma. When a force does act, it doesn't directly change position. It changes acceleration. Acceleration then changes velocity. Velocity then changes position. There are two hops between force and position. This is the fundamental chain: force becomes acceleration becomes velocity becomes position. The heavier the object (more mass), the more force you need to produce the same acceleration. A shopping cart and a freight train can have the same net force applied to them but the freight train barely notices. Rearranging F = ma gives us a = F / m, which is what we actually compute in code.

Third Law, Action and Reaction. Every force has an equal and opposite counterpart. When gravity pulls your player down, the player's mass is technically pulling the planet up by the same amount, but the planet is so massive that its resulting acceleration is unmeasurably tiny. In game physics we almost always model only the forces that matter to the objects we care about and ignore reaction forces on the environment. This is fine and correct for nearly every game.

Mass.

Mass is a scalar (a single number, not a vector). It measures how much an object resists being accelerated. A mass of 1 kg needs 1 N of force to reach 1 m/s² of acceleration. A mass of 10 kg needs 10 N to reach the same acceleration. In game code, mass lives as a property on each body. Choosing the right mass values is partly physics and partly feel, a realistic human might be 70 kg but you might dial that up or down until the jumping arc looks satisfying.

One convenient pattern is to store inverse mass (1 / mass) instead of mass directly. Division is slower than multiplication, and you divide by mass every single frame. Pre computing the reciprocal once is a free win. An object with infinite mass (a static wall, a floor) gets inverse mass of zero, which neatly prevents any force from accelerating it.

Force as a Vector.

A force isn't just a magnitude, it has a direction. Gravity pulls downward. A rocket thrust pushes in whatever direction the rocket nozzle points. A wind gust pushes sideways. In 2D, a force is a two component vector (Fx, Fy). In 3D it's three components (Fx, Fy, Fz). The direction encodes where the push is going, and the magnitude (the length of the vector) encodes how hard.

When multiple forces act on an object in the same frame, gravity pulling down, a wind pushing right, an explosion pushing diagonally, you simply add all those force vectors together to get the net force. Vector addition is component wise: just add each component separately. The resulting single vector is the net force, which you then divide by mass to get the net acceleration.

This pattern, zeroing the force accumulator at the start of each frame, adding each force source, then deriving acceleration, is called the force accumulator pattern. It is the backbone of every physics engine you will ever work with.

Most engines expose this pattern directly as an API rather than making you build it. Unity's Rigidbody.AddForce is the accumulator in practice, every call this frame adds into the same internal total, which the engine integrates once in FixedUpdate:

Note the ForceMode.Impulse argument on the jump call, it tells Unity to apply that vector as an instantaneous velocity change rather than a continuous force, which is exactly the force vs impulse distinction covered below.

Gravity as a Constant Downward Acceleration.

Gravity on Earth produces a downward acceleration of approximately 9.8 m/s² for every object regardless of mass (famously demonstrated by dropping a feather and a hammer on the Moon). This means you can model it in two equivalent ways:
As a force. Divide by mass when computing acceleration and the mass cancels out perfectly.
Directly as an acceleration. Skip the force step entirely and just add it to the acceleration each frame.

Most game engines use option 2 internally, they expose a global gravity vector and add it to every body's acceleration each frame without multiplying by mass first. Either way the math works out identically. In your hand rolled physics code, option 2 is simpler.

Real gravity is 9.8 m/s², but "real" rarely means "fun." Platform games typically use much stronger gravity (30, 50 m/s² in world units) to make jumps snappier. The unit choice matters: if your world is measured in pixels rather than meters, 9.8 pixels/s² is imperceptibly slow. Scale gravity to match your coordinate system and desired feel, not the physics textbook.

Accumulating Forces into Net Force Per Frame.

The key discipline: every physics body maintains a force accumulator vector, initialized to zero at the start of each physics update. Every system that wants to push the body, gravity, springs, player input, wind, explosions, adds its force contribution to this accumulator. At the end of the accumulation phase, you divide by mass to get acceleration. You then integrate (see below). Then you zero the accumulator again before the next frame.

This means forces from different systems don't need to know about each other. The wind system just calls. The gravity system calls. The engine adds them all up. Clean, composable, correct.

Explicit (Forward) Euler Integration.

Integration here means: given a rate of change and a starting value, compute the new value after a small time step. Velocity is the rate of change of position. Acceleration is the rate of change of velocity. So:

That's it. Two lines. You use the current acceleration to update velocity, then the updated velocity to update position. This is "forward" Euler because you're stepping forward from where you are now.

The word "explicit" means the new state depends only on the current state, you don't need to solve an equation involving the future state to advance the simulation. That makes it simple to implement but introduces a subtle stability problem we will discuss in the Pitfalls section.

The crucial mental model: each frame, you're approximating a curve with a straight line. If you're moving at 5 m/s right now, Euler assumes you'll keep moving at exactly 5 m/s for the next delta time seconds, then recalculate. If delta time is small, that straight line approximation hugs the real curve closely. If delta time is large, say, your game hitches and a frame takes 0.5 seconds, that approximation can be wildly wrong. This is the core limitation of explicit Euler, and it motivates the better integrators you'll study in L03.

Impulses: Instantaneous Velocity Changes.

A force is applied continuously over time. Push a ball for one second and it gains one second's worth of acceleration. An impulse is a force applied for an infinitesimally short time, the mathematical limit of a very large force applied for a very short duration. The practical result: an impulse changes velocity instantly, in a single frame, without going through the force accumulator at all.

Jumps are the canonical game example. When the player presses the jump button, you don't apply an upward force and wait for it to build velocity over several frames. You immediately set or add to the vertical velocity:

The impulse bypasses the mass/force machinery and directly modifies velocity. This gives you immediate, responsive feel. If you want mass to matter (heavier characters jump lower), you scale the impulse, which is exactly the same dimensional analysis as F = ma.

Other impulse examples: a bullet hitting an enemy, a trampoline bounce, a grenade explosion's knockback. Any time you want an "instant kick" rather than a gradual push, reach for an impulse.

Linear Drag (Damping).

Drag is a force that opposes motion. In the real world, aerodynamic drag is proportional to velocity squared, which is accurate but more complex to implement. Linear drag (also called linear damping) approximates it as proportional to velocity directly:

The negative sign is critical, drag always opposes the direction of motion. If you're moving right, drag pushes left. If you're moving up, drag pushes down.

A drag coefficient of 0 means no drag (objects coast forever). Higher values bleed speed faster. Typical game values depend heavily on your scale, but something in the range 0.5 to 5.0 is common for ground based movement, and much lower (0.01 to 0.1) for aerial physics where you want flight to feel floaty.

You can also implement drag as a simple damping multiplier instead of a force:

This achieves exponential decay of velocity and sidesteps the force accumulator entirely. It's a common shortcut in game code. The two approaches are not identical mathematically, but for small delta time and typical drag values they're close enough that most games use whichever is simpler to tune.

The Workflow (copy this).

Here is the explicit per frame sequence for a physics body using force accumulation and explicit Euler:

1. Zero the force accumulator.

2. Apply all continuous forces.

3. Compute acceleration from net force.

4. Integrate velocity (explicit Euler).

5. Apply any impulses (instantaneous velocity changes).

6. Integrate position (explicit Euler).

7. Resolve constraints (collisions, floor clamping, etc.), covered in later rungs.

8. Render the body at its new position.

Note that impulses in step 5 come after velocity integration but before position integration. This matters: an impulse applied in the middle of position integration correctly affects the position update this frame, giving responsive, zero delay feel for jumps.

Some implementations apply impulses in step 4 (before position integration), some in step 5. The difference is tiny for short impulses like a jump and large for sustained interactions. The order above is conventional for game physics.

Produce the Artifact.

Your goal: implement a 2D object (a ball, a character capsule, whatever you like) that:
Accelerates downward under gravity every frame.
Slows horizontally under linear drag.
Can receive an upward impulse on a key press (the jump).
Draws its position to the screen so you can see the arc.

You should be able to do this in any environment: raw HTML Canvas with JavaScript, Pygame, Godot's physics process, a Unity FixedUpdate, or even a terminal that prints position values. Choose the one you can run right now.

Step 1: Define constants.

Start with these values. You will tune them after you see the first arc.

Step 2: Initialize state.

Give the object an initial horizontal velocity so you can watch the drag slow it down over time.

Step 3: Implement the update function.

Step 4: Run it and observe.

Run the simulation. You should see:
The object move right while immediately curving downward under gravity.
Horizontal speed gradually decaying from the drag.
Pressing jump sends the object upward, then gravity curves it back down into a parabolic arc.
The arc looks roughly like a thrown ball, faster at the peak of horizontal motion, slower at the peak of vertical motion.

Step 5: Tune it.

Change the constants one at a time and re run:
Double GRAVITY. The arc becomes snappier and heavier, the object falls faster.
Set DRAG COEFFICIENT to 0. The object coasts horizontally forever.
Set JUMP IMPULSE to 5. The jump is weak and puny. Set it to 25, feels like super jump.
Try MASS = 10 with the same forces. Because gravity is modeled as, the acceleration stays the same, this is correct, all masses fall at the same rate under gravity. Now reduce JUMP IMPULSE and notice the jump is weaker per unit of impulse relative to the heavier body.

Step 6: Verify the parabola.

At the peak of a jump arc with no horizontal drag, the vertical velocity should be exactly zero, the object momentarily stops going up before gravity pulls it back down. Add a debug print:

Watch vy start positive (upward), decrease each frame as gravity acts, hit zero at the peak, then go negative (downward). If you see this pattern, your integration is correct.

You have now produced the lesson artifact. Gravity pulls, drag damps, and a jump impulse launches the arc.

Pitfalls.

1. Applying gravity as a constant velocity addition rather than acceleration.

Writing directly is fine, it's equivalent to where GRAVITY encodes both the constant and the mass cancellation. The mistake is writing without multiplying by delta time. That means the gravity effect is framerate dependent: at 60 fps you subtract 9.8 every 16ms, at 30 fps every 33ms. The object falls twice as fast at lower framerates.

Fix: Always multiply force/acceleration contributions by delta time when integrating. Every term that changes velocity or position must be scaled by the timestep.

2. Forgetting to zero the force accumulator each frame.

If you keep adding to net force without resetting it, forces accumulate across frames. Gravity doubles every frame, then quadruples, then the object accelerates to infinity in a few seconds.

Fix: Zero net force at the very start of each physics update, before any force is added.

3. Integrating position with the old velocity instead of the updated velocity.

In explicit Euler, the order is: update velocity first, then use the updated velocity to update position. If you accidentally swap the lines:

You get "symplectic Euler" (which is actually more stable, we'll cover that in L03), but it's not what you intended and the energy behavior is different. Know which variant you're implementing.

Fix: In explicit Euler, velocity is updated before position. Update velocity, then position.

4. Using a variable delta time directly with explicit Euler for game affecting physics.

If your game stutters and delta time spikes to 0.5 seconds, explicit Euler wildly overshoots. An object moving at 10 m/s would teleport 5 meters in a single frame, potentially clipping through walls or launching off the screen.

Fix: Cap delta time to a maximum value (e.g. 0.05 seconds) for now. In L03 you'll learn the fixed timestep pattern, which solves this more rigorously.

5. Applying a jump as a continuous force instead of an impulse.

Beginners sometimes write inside the update loop as long as the jump key is held. This makes the character float upward as long as you hold the button rather than producing a ballistic arc.

Fix: Jump is a one frame event. Detect key just pressed (not key held), apply the impulse once to velocity, and do nothing further. Gravity then takes over and naturally curves the arc downward.

6. Drag coefficient too large, causing velocity reversal.

If your drag coefficient is very large and delta time is not tiny, the drag force can exceed the current velocity, causing the object to start moving backward. A box drifting right shouldn't snap left because drag overcorrected.

Fix: Clamp the drag force so it can never exceed the current speed. Alternatively use the multiplicative damping form: and ensure.

7. Mass of zero causing division by zero.

If you accidentally set an object's mass to zero and try to compute, your program crashes or produces NaN (not a number), which then propagates to position and makes the object disappear or teleport.

Fix: Store inverse mass, not mass. Objects that should be immovable get. Objects that should exist must always have. Add an assertion if needed.

8. Treating the y axis as pointing down when applying gravity.

In some frameworks (HTML Canvas, many 2D engines), y increases downward. In others (OpenGL, Godot 3D, most 3D engines), y increases upward. If your framework has y down and you apply, you are applying upward acceleration, your object will float away.

Fix: Before implementing physics, establish your coordinate convention explicitly. If y down: gravity is. If y up: gravity is. Comment it in the code.

Terms Used.
Newton's First Law (Inertia): An object in motion stays in motion at constant velocity unless acted upon by a net external force. If net force is zero, velocity does not change.
Newton's Second Law: The net force on an object equals its mass times its acceleration (F = ma). Rearranged for code: acceleration = net force / mass.
Newton's Third Law: Every force has an equal and opposite reaction force. In game physics, this is usually only modeled for the objects we care about; the environment's reaction is typically discarded.
Mass: A scalar property of a body that measures its resistance to acceleration. Units: kilograms (or arbitrary game units). Higher mass becomes same force becomes less acceleration.
Inverse mass (1/m): The reciprocal of mass, stored to replace division with multiplication. A body with inverse mass = 0 is effectively infinitely heavy (immovable).
Force: A vector quantity with magnitude and direction, measured in Newtons. Forces cause acceleration, not directly position or velocity change.
Net force: The vector sum of all forces acting on a body in a given frame. The single force that, if applied alone, would produce the same acceleration.
Force accumulator: A per body vector initialized to zero each frame. All force applying systems add their contribution here. Cleared at the start of the next frame.
Acceleration: The rate of change of velocity. A vector, measured in m/s². Derived each frame as net force / mass.
Velocity: The rate of change of position. A vector, measured in m/s. Updated by integrating acceleration over time.
Position: Where the body is in world space. Updated by integrating velocity over time.
Integration (in physics simulation): Numerically advancing the state of a body through time by approximating the continuous equations of motion with small discrete steps.
Explicit (Forward) Euler integration: The simplest integration scheme. Velocity updates using current acceleration, position updates using the newly updated velocity. Simple but can be unstable at large timesteps.
delta time (dt): The elapsed time in seconds since the last frame. All integration steps must be scaled by this value for framerate independence.
Gravity: A constant downward acceleration (approximately 9.8 m/s² on Earth). Modeled in games as either a force (mass no g) or a direct acceleration added each frame.
Impulse: An instantaneous change in velocity, applied directly rather than accumulated over frames. Physically, the limit of a large force over a vanishingly short time. Used for jumps, bounces, and explosions.
Linear drag (linear damping): A resistance force proportional to velocity (not velocity squared). Opposes the direction of motion. Causes exponential decay of speed toward zero.
Damping coefficient / drag coefficient: A scalar that controls the strength of linear drag. Larger value = faster speed decay.
Parabolic arc: The curved trajectory a projectile follows under constant gravity and no drag. In pure ballistic motion (no air resistance), this is a perfect parabola.
Symplectic Euler (semi implicit Euler): An integrator closely related to explicit Euler, discussed in L03. Updates position using the already updated velocity rather than the pre update velocity. More energy stable than explicit Euler.

Going Deeper.

Before moving to L03, make sure you can answer these from memory without looking at the lesson:
What is the three link chain that connects force to position?
Why does explicit Euler multiply every integration term by delta time?
What is the difference between a force and an impulse? Give a real game example of each.
Why does a 70 kg object and a 7 kg object fall at the same rate under gravity despite having different masses? Trace the math.

Exercises to reinforce the rung:
Add a horizontal wind force that changes direction sinusoidally over time. Watch the object drift left and right as the wind shifts.
Implement "variable gravity", gravity is stronger when the player is moving downward than when moving upward. This is a common platformer trick (see Super Mario Bros.) that makes jumps feel snappier. Implement it by checking velocity.y sign before applying gravity.
Add a second body with mass 10 times larger. Give both the same JUMP IMPULSE. Notice the heavier body jumps lower. Now scale jump impulse by mass  and notice they jump equally high again. This is the correct physics.
Remove drag and watch the horizontal velocity remain perfectly constant across a hundred frames. Any change you see is either floating point accumulation (tiny, expected) or a bug in your integration.

Reading: If you want the mathematical foundation, the Wikipedia article on the Euler method includes a worked example with error analysis that is worth twenty minutes of your time. Erin Catto's "Game Physics" slides from GDC (freely available online) are the canonical game industry primer and cover integration with excellent intuition.

Bridging to L03: You just learned that explicit Euler is simple and works, but it has a dirty secret. Energy is not conserved. A spring simulated with explicit Euler slowly gains energy over time until it explodes. A pendulum gains a fraction of a percent of energy per frame, and after thousands of frames it swings wider than it physically should. For a jumping game this barely matters, but for anything with springy joints, cloth, or soft bodies, explicit Euler is unacceptable. L03 teaches you two fixes: semi implicit Euler (a trivial one line change that conserves energy far better) and the fixed timestep loop (which decouples physics from rendering and makes your simulation reproducible and stable regardless of framerate). Both are standard practice in every shipping physics engine, by the end of L03 your simulation will be ready for real collision response work.


Part 7. Semi Implicit Euler And Fixed Timestep.

L03, Why Naive Euler Explodes, and How a Fixed Timestep Tames It.
The hidden energy thief: Explicit Euler doesn't conserve energy, it quietly adds energy on every step, and that slow leak eventually turns a peaceful spring into an explosion. Semi implicit Euler plugs the leak, and a fixed timestep makes everything reproducible and fair.

Tier: Novice Lesson handle: Refactor the rung 2 simulation to run on a fixed timestep with an accumulator and semi implicit Euler, rendering with interpolation between ticks, so a bouncing/spring system stays stable and looks smooth at any frame rate.

Intuition.

Imagine you're filling a bathtub. Every second, you check how full it is, note the current flow rate, and calculate how much water came in during that second. Then you update your ledger. Simple enough.

Now imagine the flow rate changes during that second, the tap was being turned. You measured the rate at the start of the second and assumed it stayed constant. That's explicit Euler. For calm water at a steady trickle, the error is tiny. But if the flow rate is reactive, say the tap responds to water pressure, which is what a spring does, then your approximation is always slightly wrong in the direction that makes the pressure higher than it should be. Next second, even higher. The tub overflows. That's the energy explosion.

Semi implicit Euler is a tiny change in ordering: before you calculate the new water level, you first update your estimate of the current flow rate, and then use that updated rate. You're still approximating, but you're approximating from a slightly better position. The error no longer systematically adds energy, instead it distributes the error in a way that roughly conserves it. Tub stays full without overflowing.

The fixed timestep is a different fix to a different problem. Suppose every second you check the tub, but sometimes you're distracted and it's been 0.3 seconds, sometimes 2.1 seconds. Your flow rate formula was calibrated to one second steps. A 2.1 second step isn't just a bigger version of a 1 second step, it's a different operation entirely, and for a nonlinear system like a spring it produces different (wrong) results. You'd need a consistent drum beat, a fixed metronome tick, to keep the physics honest.

The accumulator pattern is the scheduling trick that makes the fixed tick work even when your frame rate is wobbly. Real time dribbles in at irregular intervals; the accumulator banks it up and pays it out in exact fixed size installments. Any left over change (the partial tick you couldn't fill yet) is noted and used to blend the last two physics states for rendering, so motion looks smooth even though it's computed in discrete jumps.

What's Actually Happening.

The Energy Problem with Explicit Euler.

In L02 you learned explicit Euler:

The key word is velocity OLD. You advance the position using the velocity that existed before this step. For a spring, where force depends on position, which you're about to change, this means you're always using slightly stale information.

The mathematical consequence: explicit Euler for a simple spring (F = k x) is equivalent to multiplying the state by a matrix whose eigenvalues have magnitude greater than one. Eigenvalue magnitude 1 means the system grows over time. That growth is not noise, not floating point drift, it is a systematic, guaranteed energy injection baked into the method.

How fast does it blow up? It depends on. A stiff spring with k = 1000 and dt = 0.016 (60 fps) gives k dt² ≈ 0.26, which means you'll see the spring slowly gain amplitude. Reduce dt to 0.001 and the product is 0.001, stable. This is why game developers sometimes "fix" explicit Euler by just running it at a very small timestep. It works, but it's expensive, and you're treating symptoms rather than the cause.

Semi Implicit (Symplectic) Euler.

The fix is embarrassingly small:

One word changed: velocity OLD became velocity NEW. You integrate velocity first, then immediately use the new velocity to advance position.

Why does this work? Symplectic Euler is a first order symplectic integrator. "Symplectic" is a term from geometric mechanics that means the integrator preserves a particular mathematical structure of the equations of motion, the one responsible for energy conservation. It doesn't conserve energy exactly (you'll see very slow oscillation in total energy over long runs), but the oscillation is bounded. Energy doesn't leak in or leak out; it wobbles. For a game, that's perfectly fine. Springs bounce forever without growing. Orbits stay orbits.

This is worth pausing on. Semi implicit Euler is not more accurate than explicit Euler in the sense of having lower local error per step, both are first order methods. But it is far more stable for oscillatory systems. Stability and accuracy are different axes. You can have a method that's locally very accurate but globally unstable (it explodes). You want both, but for real time games, stability usually wins over accuracy.

The Variable dt Problem.

Your rung 2 code probably passes dt directly from the frame time: the time the last frame took to render. This feels natural, it lets physics "keep up" with whatever frame rate you're running at. But it creates several problems:

Problem 1, Reproducibility. The same inputs on two machines with different frame rates will produce different physics outcomes. If you're using deterministic lockstep networking, this is catastrophic. Even for single player, it makes debugging almost impossible: the bug you saw yesterday at 60 fps doesn't repro today at 144 fps.

Problem 2, Stability depends on dt. Every numerical integrator has a stability envelope, a range of dt values it can handle. Outside that range, results become garbage or explosive. A frame rate hitch (e.g., a garbage collection pause) can spike dt briefly to 0.3 seconds, which for a stiff spring with symplectic Euler is still enough to blow the simulation. The larger the spike, the more likely the destabilization.

Problem 3, Non linear scaling. Many physics phenomena don't scale linearly with time. Collision resolution, constraint solving, impulse application, all of these assume a specific timestep granularity. A dt of 0.1 is not "five times worse" than 0.02; it's qualitatively different physics.

Problem 4, Tunneling. A fast moving object with a variable dt simulation can pass clean through a thin wall in a single step if that step happened to be a long one. Fixed step physics limits the maximum distance an object can travel per step.

The Fixed Timestep.

The solution is to divorce physics time from render time. Physics runs on its own fixed tick, say, 60 Hz or 120 Hz, regardless of how fast the GPU is painting frames. The fixed tick is chosen to be small enough that the integrator stays stable for all the objects in your simulation.

Simple, but now you have a mismatch: the graphics subsystem might call your update 144 times per second, or 30 times per second, or with wildly irregular intervals. You need something to mediate.

The Accumulator Pattern.

The accumulator is a small variable that tracks "unspent" real time:

Walk through it slowly. Suppose FIXED DT is 16.67 ms (60 Hz physics). Your game is running at 144 fps, so frames are about 6.9 ms apart. The accumulator collects real time. After the first frame: accumulator = 6.9 ms, not enough for a physics tick, so no tick runs. After the second frame: accumulator = 13.8 ms, still not enough. After the third frame: accumulator = 20.7 ms, enough! One tick runs (consuming 16.67 ms), leaving 4.0 ms in the accumulator. And so on. Physics ticks happen roughly every 2 3 render frames.

The accumulator drains real time in fixed size ticks, then interpolates the leftover fraction for rendering.

Now the slow case. Game drops to 20 fps: frames are 50 ms apart. After one frame: accumulator = 50 ms. The while loop runs three times (consuming 16.67 3 = 50.0 ms), leaving nearly zero. Physics runs three ticks in one render frame. That's fine, it just means the CPU is doing a bit more physics work that frame.

The Spiral of Death (and How to Stop It).

The spiral of death is what happens when physics is so slow that catching up takes longer than the frame itself, causing the next frame to be even longer, requiring even more catch up work, until the game freezes.

Example: physics tick takes 8 ms. Frame takes 30 ms. Accumulator = 30 ms becomes three ticks run becomes 24 ms of physics work becomes frame now takes 54 ms becomes accumulator = 54 ms becomes three more ticks becomes 78 ms becomes.

The fix is simple: cap the frame time you add to the accumulator. If a frame takes more than, say, 250 ms, clamp it to 250 ms. The simulation will slow down (run in slow motion) rather than spiral. Slow motion is recoverable; a spiral is not.

This is a deliberate design choice: on extreme slowdowns, physics time slows down rather than death spiraling. Players notice slowdown; they don't recover from a frozen game.

Decoupling Simulation Rate from Render Rate.

After the accumulator loop, your physics state represents the world at the start of the next (not yet run) tick. There's alpha worth of a tick of real time that hasn't been simulated yet. The rendered frame will be displayed slightly ahead of where physics currently is.

If you render the current state directly, motion will appear subtly jerky, a symptom called temporal aliasing. The physics is fine, but the rendering samples it at uneven intervals relative to the physics grid.

The fix is to keep track of two states: the state at the end of the most recent completed tick (current state) and the state at the end of the tick before that (previous state). Then render a linearly interpolated blend:

This produces a rendered position that is alpha of the way between two physics ticks, which is exactly where time is right now relative to the physics grid. The result is visually smooth motion at any frame rate, even if physics is ticking at a much lower rate than the display.

Note: you are rendering a position that is in the past by up to one physics tick (at most FIXED DT seconds behind real time). For 60 Hz physics that's 16.67 ms. For most games, imperceptible. For competitive shooters, it matters and more sophisticated techniques (extrapolation, input prediction) are used, but that's well beyond this rung.

Extrapolation as an Alternative.

Some implementations extrapolate forward instead of interpolating backward:

This renders at a position ahead of the last tick rather than between the last two. It removes the one tick latency but can create visible artifacts if the prediction is wrong (e.g., a ball passes through a wall for one frame). For most game types, interpolation is safer and more common.

Saving Previous State.

To interpolate you need to save the previous state before advancing. This is typically a shallow copy of position and velocity (and rotation, angular velocity, etc.) at the start of each physics tick:

For a simple particle this is two floats (or vectors). For complex objects with many joints and constraints, this can be more, but the principle is the same.

The Workflow (copy this).
Define your fixed timestep constant. Start with. You can tune this later; just make it a named constant, not a magic number.
Add an accumulator variable. Initialize it to at simulation start. It lives at the same scope as your simulation state (not inside the frame loop).
Capture frame time at the top of each frame. Subtract the current time from the last frame timestamp. Store in frame time. Cap it.
Bank the time.
Drain the accumulator with fixed ticks. In a loop: save previous state, run one physics tick using semi implicit Euler and FIXED DT, then subtract FIXED DT from the accumulator.
Inside the physics tick, use semi implicit Euler. Compute acceleration from all forces, update velocity first, then update position using the new velocity.
Compute alpha. This is a float in 0, 1).
Interpolate for rendering. Use alpha to blend previous state and current state for every rendered property (position, rotation, etc.).
Render the interpolated state. Never render current state directly, always the blend.
Verify stability. Test your spring/bouncer at several frame rates (30 fps, 60 fps, 144 fps, uncapped). The physics behavior should be identical across all of them. The motion should look smooth in all cases.

Produce the Artifact.

Your rung 2 simulation had a particle or body on a spring, integrated with explicit Euler, using the raw frame delta for dt. Here is the full refactor, step by step.

Step 1, Restructure your state.

You need to track two copies of your simulation state:

Initialize both previous and current to your starting conditions.

Step 2, Rewrite the physics tick as a pure function.

Extract your integration into a function that takes a state and a fixed dt and returns (or mutates into) the next state:

Notice: new position uses new velocity. That's the entire difference from explicit Euler.

Step 3, Rewrite the frame loop.

Step 4, Stress test it.

Test 1, Frame rate independence. Lock your frame rate to 30 fps, then 144 fps, then uncapped. Observe the spring over 10 seconds. The amplitude and frequency should be visually identical.

Test 2, Stability under load. Increase spring stiffness (spring k) to 500 or 1000. With explicit Euler and a 60 fps dt, this would explode almost immediately. With semi implicit Euler and a 60 Hz fixed tick, it should stay stable (though it'll oscillate very fast).

Test 3, Spike simulation. Manually set for one frame (pretend a hitch happened). The accumulator should drain cleanly (running multiple ticks), and after the spike the simulation should continue normally, not explode.

Test 4, Smoothness check. Disable interpolation (render current.position directly) and compare to rendering the interpolated position. At high physics rate and low render rate, the direct render version will stutter visibly; the interpolated version will appear smooth.

If all four tests pass, you have produced the artifact for this rung.

Pitfalls.
Using velocity OLD in the position update.
The most common mistake. After refactoring from explicit to semi implicit Euler, forgetting to change to means you've changed nothing. Copy the integrator template from this lesson verbatim and verify the order.
Fix: Always write the velocity update before the position update in your code, and make sure the position update references the variable you just wrote to, not the variable you read from.
Not capping frame time before adding to the accumulator.
If your game pauses (e.g., you alt tab, the OS suspends the process, or a load screen blocks for two seconds), frame time can be enormous. The accumulator will demand hundreds of physics ticks, each potentially taking milliseconds, locking the game for seconds and then rendering a state that's been physics advanced by the full two second gap.
Fix: (or whatever your chosen max is). Accept that physics slows down during extreme hitches rather than trying to catch up.
Rendering current state directly without interpolation.
This produces jitter at any frame rate that doesn't divide evenly into the physics rate. It's subtle at 60 fps physics / 60 fps render, but obvious at 120 fps render with 60 fps physics.
Fix: Always compute alpha and lerp between previous state and current state before drawing. If you temporarily skip this for debugging, leave a large comment so you remember to restore it.
Forgetting to copy previous state inside the accumulator loop, not outside.
If you copy before the while loop (a common instinct), previous will always hold the state from before any ticks ran this frame, not the state from the tick immediately before the last tick. With many ticks per frame, the interpolation will jump erratically.
Fix: The copy must be the very first line inside the while loop body, executed once per tick.
Applying forces with the wrong timestep.
If you have "impulse" code that was written assuming a variable dt, e.g., triggered by a keypress, and now dt is fixed, you might accidentally scale the impulse by FIXED DT when you intended a true instantaneous impulse. Instantaneous impulses (jumps, explosions) should be added directly to velocity without multiplying by dt at all.
Fix: Distinguish between continuous forces (F applied over time, scaled by dt) and impulses (instantaneous velocity changes, not scaled by dt). Apply impulses as directly, outside the force accumulation step.
Storing alpha as a global and using it somewhere other than the renderer.
Alpha only has meaning for visual interpolation. If you accidentally use it to scale physics calculations or game logic, you'll introduce frame rate dependent behavior through the back door.
Fix: Keep alpha scoped to the rendering code. If other systems need a "how close are we to the next tick" signal, think carefully about whether they should be part of physics (run inside the tick) or part of rendering (run with alpha).
Choosing FIXED DT that's too large for your stiffest spring.
Semi implicit Euler is stable for spring like systems when. If you crank spring stiffness without reducing FIXED DT, even symplectic Euler will explode.
Fix: Use the rule of thumb: for a spring of stiffness k, your physics timestep should satisfy. For k=1000, that means dt 0.045, so a 60 Hz tick (dt=0.0167) gives plenty of margin. For k=10000, you'd need dt 0.014, which means 120 Hz physics at minimum.

Terms Used.
Explicit Euler: A first order numerical integrator that advances position using the velocity from the beginning of the timestep. Systematically injects energy into oscillatory systems.
Semi implicit Euler / Symplectic Euler: A first order integrator where velocity is updated first, then position is updated using the new velocity. Exactly as cheap as explicit Euler but qualitatively more stable for oscillatory systems because it approximately conserves the symplectic structure of Hamiltonian mechanics.
Symplectic: Describes a mathematical structure (a 2 form on phase space) that is preserved by the equations of motion of conservative physical systems. Symplectic integrators preserve this structure approximately, leading to bounded energy oscillation rather than energy drift.
Fixed timestep (FIXED DT): A constant interval used for all physics integration steps, independent of render frame time. Ensures reproducibility and controlled stability.
Accumulator: A variable that banks real elapsed time and pays it out to the physics simulation in fixed size chunks. Lives between frames.
Spiral of death: A feedback loop where slow physics causes long frames, which cause more physics work, causing even longer frames, until the game freezes. Clamped by bounding the frame time fed into the accumulator.
Alpha (interpolation factor): The fractional amount of an unspent tick remaining in the accumulator after draining. Ranges from 0 to 1. Used to blend previous and current physics state for rendering.
Temporal aliasing: Visual jitter caused by sampling a physics state at irregular intervals relative to the display refresh, typically from rendering the raw physics state rather than interpolating between ticks.
Interpolation: Blending between two known states using a fraction alpha. Used here to produce a smooth rendered position between two physics ticks.
Extrapolation: Estimating a position beyond the last known state, typically by projecting with current velocity. Alternative to interpolation; trades latency for potential visual artifacts.
Previous state: A saved copy of the physics state at the beginning of the most recently completed tick. Required for interpolation.
Impulse: An instantaneous change in velocity, not scaled by timestep. Distinct from a force (which is acceleration over time and is scaled by dt).
Stability (numerical): A property of an integrator by which errors stay bounded over time. Distinct from accuracy (how small the per step error is). An integrator can be stable but inaccurate, or accurate but unstable.
Eigenvalue: In the context of linear integrators, the eigenvalues of the update matrix determine long term behavior. Magnitude 1 means the system grows (unstable). Magnitude = 1 means bounded oscillation (marginally stable). Magnitude 1 means the system decays.
Energy drift: A slow, systematic gain or loss of total mechanical energy caused by a non symplectic integrator. Semi implicit Euler replaces drift with bounded oscillation.

Going Deeper.

Before moving to rung 4, solidify this rung by practicing:
Tune your fixed timestep. Try FIXED DT = 1/30, 1/60, 1/120, 1/240 with the same spring. Observe how stiffness tolerance changes. Note the computational cost.
Compare integrators head to head. Run explicit Euler and semi implicit Euler with identical initial conditions and the same FIXED DT. Log total energy (0.5 mass v² + 0.5 k x²) each tick. Plot it. You'll see explicit Euler's energy climbing and semi implicit Euler's oscillating around a constant.
Read the Glenn Fiedler classic. The article "Fix Your Timestep!" (gafchromatic.com, circa 2006) introduced the accumulator pattern to a generation of game developers. It's short, clear, and worth reading. The article also covers a more sophisticated integrator (RK4) that you'll encounter at higher rungs.
Implement multiple objects. Add 10 or 20 spring connected particles. Observe that stability holds for each independently, and that the accumulator overhead doesn't scale with object count.
Try a bouncing ball with restitution. When the ball hits the ground, flip velocity and scale by a restitution coefficient (e.g., 0.8). Notice how the fixed timestep makes this cleanly repeatable, no "lucky" or "unlucky" frame times that change bounce height.

The next rung, L04, introduces Verlet integration and positional constraints. Where this lesson treated velocity as the primary integrated quantity (with position derived from it), Verlet methods flip the emphasis: they integrate position directly, with velocity being a derived quantity, or eliminated entirely. This turns out to make certain constraints (distance constraints between particles, cloth simulation, ragdolls) dramatically easier to express. You'll also meet the idea of constraint projection: instead of computing forces that satisfy a constraint, you just move the positions until the constraint is satisfied and let the solver figure out the implied forces. That shift of perspective, from force based to position based, is one of the most consequential conceptual moves in real time physics, and Verlet is where it begins.


Part 8. Verlet Integration And Constraints.

L04, Verlet Integration, Particles and Sticks, and Position Based Constraints.
Forget velocity, let position remember everything: Verlet integration derives motion from where things were, and position based constraints fix what went wrong by nudging points directly into place.

Tier: Novice Lesson handle: Build a rope or a small cloth sheet from particles connected by distance constraints, integrated with Verlet and solved by several relaxation passes per tick, with one or more points pinned in place.

Intuition.

Imagine you are threading beads onto a piece of elastic cord and then pinning one end to a corkboard. The beads hang, swing, and settle. Now imagine cutting the elastic and replacing it with a rigid wooden stick, the beads can still rotate around the stick's ends, but the distance between them cannot change. That is the mental model for this entire lesson.

In the previous lesson (L03) you stored both position and velocity for each particle and used semi implicit Euler to step them forward. Verlet integration throws velocity away entirely. Instead it keeps the previous position alongside the current position and computes tomorrow's position using those two snapshots. The velocity is implicit, it is "baked into" the gap between where the particle is now and where it was a moment ago. If you have ever watched a ball in a video played frame by frame, you already understand this intuitively: the distance the ball moved between two frames encodes its speed.

The bead and stick picture goes by the formal name Position Based Dynamics (PBD). It was popularised in a 2006 paper by Müller et al. and subsequently became the dominant approach for ropes, cloth, and ragdolls in real time games, Unity's cloth component, Unreal's Chaos cloth, and dozens of custom game engines all draw on PBD ideas. The reason it won out over its predecessor (stiff springs) is stability: a stiff spring that is slightly too stiff will explode when the timestep is too large; a distance constraint solved directly on the positions will not. It finds the correct answer geometrically rather than by pushing forces through a differential equation.

The key insight to carry into every section below: constraints do not apply forces, they move points. When you discover that two beads are 10% farther apart than the stick allows, you slide each one 5% closer along the line joining them. Done. No force, no acceleration, no velocity update. The velocity is updated implicitly when you look at how far the point moved compared to last frame.

What's Actually Happening.

Verlet Integration from First Principles.

Start with the Taylor expansion of position around time t:

Add both equations together:

Rearrange to get next position:

Velocity has dropped out completely. You only need the current position x now, the previous position x prev, and the current acceleration a (which is just, or simply gravity for a particle with no other forces). Third order error terms cancel, giving Verlet second order accuracy in time, the same as symplectic Euler but with a different numerical character. In practice this means it conserves energy more faithfully over long simulations, which is why it has been used in molecular dynamics for decades.

The Particle State.

Each particle in your system stores:

That is it. No velocity field. The implicit velocity at any moment is:

You will never need to write that line in the main loop, it lives inside the Verlet update formula, but understanding it matters for applying damping and for debugging.

The Verlet Step.

Each tick, for every unpinned particle:

The three line pattern is: save current, move current by its own momentum plus forces, store old current as new previous. Pinned particles skip this entirely, pos never changes.

One subtlety: damping. Real ropes lose energy to air resistance and internal friction. With semi implicit Euler you damp by scaling velocity before the position update. With Verlet you damp by shrinking the term before adding it:

A damping factor of 1.0 is no damping; 0.98 is light; 0.9 is heavy. Keep it between 0.95 and 1.0 for ropes and cloth that still feel alive.

Distance Constraints and Iterative Relaxation.

A distance constraint between particle A and particle B says: "the distance between A and B must equal rest length L." After the Verlet step runs, this constraint will almost certainly be violated, gravity pulled something down, the particles drifted. The fix is to project A and B back toward each other (or push them apart) until the constraint is satisfied.

The geometric recipe:

When A is pinned, the whole correction falls on B (multiply correction by 1.0 instead of 0.5). More generally, the weight each particle receives is proportional to its inverse mass, a heavy particle moves less than a light one.

This is one pass of one constraint. Solve it perfectly and you may break a neighboring constraint. Solve that neighbor and you may re break the first. The solution is iteration: run through every constraint several times per tick. Each pass improves things. After enough passes the system converges to a state where all constraints are approximately satisfied simultaneously. In practice:
2, 4 passes: enough for a small rope under slow, smooth motion.
8, 12 passes: cloth or a rope under fast motion or high gravity.
20+ passes: ragdolls or stiff cloth where accuracy matters.

The convergence is not guaranteed to be exact, it is an iterative approximation, but for real time simulation it is more than good enough, and it degrades gracefully: too few passes means the rope looks slightly stretchy rather than exploding.

Why Constraints Beat Stiff Springs.

You might wonder: why not just connect the beads with very stiff springs and use Euler integration? The problem is that stiff springs create a mathematically ill conditioned system. A spring with stiffness constant k and the standard spring force will, if k is large enough, oscillate at a frequency that the fixed timestep (say 1/60 s) cannot resolve. The energy builds up instead of being absorbed and the simulation blows up. You can reduce the timestep or use an implicit integrator, but both are expensive.

Constraints bypass the issue entirely. They are not forces, they are geometric projections. There is no stiffness constant that can be set too high. The constraint either satisfies or it is iterated closer. The only parameter is iteration count, and making it too low just means mild stretchiness, not instability.

The Particle and Stick Model.

A rope is a chain of particles. Each adjacent pair is connected by one distance constraint whose rest length equals the desired segment length. If you have N+1 particles you have N sticks.

Pin P0 (or PN, or both). Run Verlet on all unpinned particles. Then iterate constraints. The rope hangs naturally, swings with momentum, and cannot stretch beyond its rest length.

A cloth sheet is a 2D grid of particles. In the simplest form each particle is connected to its four axis aligned neighbors by structural constraints. For better resistance to shearing you also add diagonal constraints. For better resistance to bending you add "skip one" constraints (connecting particles two steps apart). A 10 no 10 grid gives 100 particles, roughly 180 structural constraints, 162 shear constraints, and 180 skip constraints, still trivially fast to solve at 60 Hz.

Anchoring and Pinning.

Pinned particles have. During the Verlet step they are skipped. During constraint solving, when one endpoint is pinned, the full correction is applied to the free endpoint. You can have zero pins (a free floating rope, it will fall and drift), one pin (a hanging rope or flag), or two pins (a rope bridge, or a cloth draped over a frame). You can also change pinned at runtime, letting go of an end causes the rope to fall naturally.

Ragdolls and Angle Constraints.

A simple ragdoll is a collection of rigid body parts represented as short, thick sticks. Each joint is a shared particle (or a pair of particles constrained to be coincident). By adding angle constraints, which limit how far apart two adjacent sticks can deviate from each other, you get elbows and knees that bend only within biological limits. Angle constraints are more complex to derive than distance constraints, but they follow the same philosophy: compute the violation, then nudge positions to reduce it. This lesson stays with distance constraints, but knowing ragdolls are the same idea one rung up is valuable context.

Collision During Constraint Solving.

Verlet + PBD integrates naturally with collision response: collision is just another constraint. "The particle must not be below the floor" becomes: after the Verlet step, if, set and optionally adjust prev pos.y to bleed off the vertical component of implicit velocity (friction and bounce). You will explore collision constraints formally in L05, but it is worth knowing now that the constraint based framework makes collision easy to bolt on.

The Workflow (copy this).

Use this sequence every frame, without exception:

1. Apply external forces to produce acceleration

For each unpinned particle, compute. For a basic rope or cloth, gravity or is all you need.

2. Verlet integrate all unpinned particles

Do this before constraint solving, not after.

3. Solve constraints N times (relaxation loop)

N is typically 5, 10 for a rope and 10, 20 for cloth. Start with 10 and tune.

4. Apply collision constraints (optional at this rung)

If you have a floor, check each particle and clamp its position above the floor. Adjust prev pos to simulate friction or bounce.

5. Render

Draw each particle as a small circle. Draw each constraint (stick) as a line between A.pos and B.pos. For cloth, draw filled triangles or quads between adjacent particles.

6. Keep dt fixed

Use the fixed timestep accumulator from L03. Verlet requires a consistent dt, if dt varies, the implicit velocity no longer represents the right time interval and the simulation drifts. If you must change dt, rescale.

Produce the Artifact.

Your deliverable: a working simulation of either a rope (chain of particles) or a small cloth sheet (grid of particles), drawn to the screen, with at least one pinned particle, integrating with Verlet and solving distance constraints with several relaxation passes per tick.

Step 1, Choose your environment.

Any language and framework works: a JavaScript canvas sketch, a Python pygame window, Godot's process loop in GDScript, a Unity MonoBehaviour in C, a Love2D project in Lua. The logic is identical across all of them. Pick whatever you are most comfortable drawing lines and dots in.

Step 2, Define the data structures.

Use arrays or lists. For a rope of 15 particles you will have 14 constraints.

Step 3, Initialize a rope.

Step 4, Write the update function.

Step 5, Render.

Step 6, Verify the rope behaves correctly.

Run the simulation. You should see:
The rope hangs in a catenary curve (a gentle U shape, not a straight diagonal).
When you grab the free end (move it by setting pos and prev pos together to preserve implicit velocity) and release it, it swings and settles.
Increasing the iteration count makes the rope stiffer and less stretchy.
Decreasing it makes it look rubbery or noodle like.

Step 7, Extend to cloth (optional upgrade).

Replace the chain with a grid. Add four constraints per interior particle (up, down, left, right). Optionally add diagonal constraints (upper left, upper right, lower left, lower right). Pin the top row. Watch the cloth drape.

A 10 no 10 cloth with 10 relaxation iterations runs comfortably at 60 Hz on any modern machine.

Self check questions.

Answer these without looking at your code:
What two fields does a Verlet particle store instead of position + velocity?
What happens to the rope if you set? Why?
If A is pinned and B is free, what fraction of the constraint correction does B receive?
What does increasing damping (toward 1.0) do? What does decreasing it do?
How would you let go of a pinned particle at runtime?

If you can answer all five confidently, you own the lesson handle.

Pitfalls.

1. Forgetting to save prev pos before overwriting pos

The classic three line Verlet pattern is: save, compute new pos, then set. If you write first (before updating pos), you lose the previous frame's data and the particles teleport.

Fix: Always follow the order: becomes update pos becomes. A helper function that encapsulates this in one place eliminates the mistake permanently.

2. Initialising prev pos differently from pos

If a particle starts with prev pos equal to anything other than pos, it will appear to have a nonzero initial velocity, it will immediately shoot off in the implied direction. This is especially sneaky when you construct particles in a loop and forget to set prev pos.

Fix: Always set at spawn time. If you want to give a particle an initial velocity v, set.

3. Using a variable timestep with Verlet

Semi implicit Euler handles variable dt cleanly, velocity just scales. Verlet does not, because the implicit velocity represents a displacement over exactly one dt. If dt changes, the velocity implied by the position delta is wrong and energy is injected or drained.

Fix: Always use a fixed timestep with a remainder accumulator (L03 pattern). If for some reason dt must change, rescale.

4. Divide by zero when two particles coincide

The constraint correction divides by. If two particles land on exactly the same position (which can happen when initialising a collapsed rope or after a bad teleport), and you get NaN that propagates to every particle.

Fix: Guard with or. The epsilon can be very small (0.0001 in pixel space), you just need to avoid the exact zero.

5. Applying the full correction to both particles when one is pinned

The standard equal mass correction applies to each end. When one end is pinned, you skip the pinned particle but still apply only to the free end, giving you half the fix when you need the full fix.

Fix: When one particle is pinned, apply (the full amount) to the free particle. In the general case with different masses, the weight each particle receives is for B and the reciprocal for A; a pinned particle has infinite mass (inverse mass of 0), so it takes 0 of the correction and the free particle takes all of it.

6. Too few relaxation iterations causing a rubbery rope

A rope under strong gravity or fast acceleration needs enough iterations to propagate corrections from the pin point down to the tail. With only 1, 2 iterations, corrections starting at the top do not reach the bottom in one tick, and the rope stretches noticeably.

Fix: Increase iteration count. A rough rule: you need at least as many iterations as you have segments for the correction to propagate fully in one tick. For a 15 segment rope, 10, 15 iterations is a good starting point. Profile first, for small simulations, even 50 iterations is cheap.

7. Solving constraints in a fixed order causing directional bias

If you always iterate constraints in the same order (say, top to bottom for a rope), corrections tend to propagate better downward than upward. The rope looks lopsided under certain forces.

Fix: Alternate between forward and backward passes each tick, or shuffle the constraint order each frame. Alternating passes is a classic technique, it is called Gauss Seidel with alternating sweeps and visibly reduces directional artifacts.

8. Thinking of constraints as springs

It is tempting to model a constraint as a very stiff spring with high k. This works just well enough to be misleading, then fails catastrophically when k is too high or dt changes slightly.

Fix: Commit to the projection model. The correction is purely geometric: compute the error in position space, move positions to eliminate it. There is no spring constant. If you want softness (compliant constraints), you can add a stiffness scalar and multiply the correction by it, but start with full stiffness  until you understand the stable range.

Terms Used.
Verlet integration, A second order numerical integration method that computes the next position from the current and previous positions, eliminating the need to explicitly store velocity. Derived from adding the forward and backward Taylor expansions of position.
Position Based Dynamics (PBD), A simulation framework introduced by Müller et al. in 2006 in which the state of each particle is its position (not velocity), forces are applied to compute a predicted position, and constraints are satisfied by directly adjusting positions.
Implicit velocity, The velocity encoded by the difference in a Verlet simulation. Not stored explicitly; derived from the two position snapshots whenever needed.
Distance constraint, A rule stating that the distance between two particles must equal a specified rest length. Enforced by projecting both particles along the axis between them until the rule is satisfied.
Rest length, The target distance a constraint wants to maintain between its two particles. Named by analogy with a spring's natural length.
Iterative relaxation (Gauss Seidel), The technique of solving a system of constraints one at a time, repeatedly, until the combined effect converges to an approximate solution. Each pass reduces residual error; more passes give better convergence.
Pinned particle, A particle with infinite effective mass whose position is held fixed throughout the simulation. Skipped during integration; contributes zero to constraint corrections.
Damping factor, A scalar (between 0 and 1) multiplied against the implicit velocity before the Verlet position update, simulating energy loss from friction or air resistance.
Particle and stick model, A representation of deformable objects (ropes, cloth, ragdolls) as a set of point masses (particles) connected by inextensible links (constraints). The sticks are not rigid rods, they are constraints that resist changes in length.
Catenary, The curve a hanging rope or chain forms under gravity when pinned at both ends (or one end). A useful visual test: if your simulated rope hangs in a catenary rather than a straight line, the physics are plausible.
Structural constraint, In cloth simulation, a constraint between directly adjacent particles (horizontally or vertically). Resists stretching.
Shear constraint, In cloth simulation, a constraint between diagonally adjacent particles. Resists in plane shearing deformation.
Bend constraint, In cloth simulation, a constraint connecting particles two steps apart (skipping one neighbor). Resists out of plane bending; gives cloth stiffness against folding.
Inverse mass, The quantity used in constraint weighting. A pinned particle has inverse mass of 0 (infinite mass). Heavier particles receive a smaller share of the constraint correction.
Constraint stiffness, An optional scalar multiplied against the correction, reducing how aggressively a constraint is enforced. A stiffness of 1.0 is full enforcement; less than 1.0 allows some softness. Not to be confused with a spring constant, it lives in position space, not force space.

Going Deeper.

Before the next rung, practice these:
Build the rope first. Get it hanging, swinging, and settling correctly. Then try pinning both ends and watching it form a bridge shape.
Add mouse interaction: when the mouse button is held, move the nearest unpinned particle to the mouse position by setting both pos and prev pos to the cursor location (so you do not inject spurious velocity). Release and watch it swing.
Experiment with iterations. Drop it to 1, watch the rope stretch. Raise it to 30, watch it become almost rigid. Note that high iteration count for a long rope is how you approximate an inextensible constraint without paying for a direct solver.
Try adding a second pinned point mid rope by changing a middle particle's pinned to true at runtime. Watch the rope hang in two arcs.
Extend to cloth. Add a wind force (a horizontal acceleration applied only to unpinned particles) and watch the cloth billow.
Read about the Extended Position Based Dynamics (XPBD) paper by Macklin et al. (2016). It extends PBD by making constraint stiffness physically meaningful and timestep independent, it is the foundation of modern game engine cloth (Chaos in Unreal, Jolt Physics, etc.).

Resources worth your time:
Jakobsen, Thomas. "Advanced Character Physics." IO Interactive (2001). Freely available online. The original article that popularised Verlet + constraints for game character simulation. Short, readable, and historically significant.
Müller et al., "Position Based Dynamics," Journal of Visual Communication and Image Representation 18(2):109, 118, 2007. The formal paper. Dense but accessible after this lesson.
Game Physics Pearls (Chapter on PBD), a practical, code heavy treatment.
Any "rope physics tutorial" in JavaScript/canvas, there are dozens on Codepen and YouTube, and comparing your implementation to others is a great debugging tool.

Bridging to L05:

You now have a system of particles that move coherently and satisfy length constraints. What you do not have is any awareness of the world around them. A rope that swings through a solid wall does not notice the wall. A cloth particle that falls below the floor keeps falling. L05, Collision Detection with Simple Shapes, addresses exactly this. You will learn to detect when two geometric primitives (circles, AABBs, line segments) overlap and compute the penetration vector needed to separate them. From there, a collision response is just another constraint: "the particle must not be inside this shape," enforced in the same iterative relaxation loop you built today. The infrastructure you just wrote is ready for it. All you need is the geometry.


Part 9. Collision Detection Simple Shapes.

L05, AABBs, Circles, and Spheres, Detecting Overlap and Measuring Penetration.
Shapes lie, but boxes and circles never do: every collision system in existence approximates your beautiful geometry with something simpler, and knowing exactly how that approximation works is the skill that separates physics programmers from physics users.

Tier: Intermediate Lesson handle: Detect overlap between two AABBs and between two circles/spheres, and for each colliding pair compute the collision normal and penetration depth, then separate the objects along that normal.

Intuition.

Imagine you are moving furniture through a narrow hallway. You don't carefully measure the curved arm of the sofa against the curved door frame. You grab two cardboard boxes, one that fits around the sofa, one that fits around the door frame, and you check whether the boxes would overlap. If the boxes don't overlap, the sofa gets through fine. If the boxes do overlap, you know contact is possible and you do the more careful measurement.

That is almost exactly what every game engine in existence does at the collision detection stage. Your character model might be a beautifully sculpted mesh with ten thousand triangles, but when the engine wants to know whether you're touching a wall, it wraps you in a box, or a sphere, and tests that instead. The box is wrong in the details. The sofa's arm sticks out a little past the box. But the box is so much cheaper to test that you can afford to run it for every pair of objects in the scene sixty times per second, and that is a bargain worth taking.

This lesson is about those cheap shapes: the axis aligned bounding box (AABB) and the circle/sphere. You will learn not just how to detect that two shapes overlap, but how to measure exactly how much they overlap and in which direction, the penetration depth and the collision normal. Those two numbers are what you hand to the response system (covered in later rungs) to push objects apart, bounce them, or trigger a game event.

Think of penetration depth as how far two soap bubbles have sunk into each other, and the collision normal as the direction you would push to pop them apart with the minimum effort.

What's Actually Happening.

Why We Approximate with Bounding Volumes.

The word "bounding" just means "contains." A bounding volume is any simple shape that fully contains your object. The key desiderata are:
Cheap overlap test. Two comparisons, two subtractions, not ten thousand triangle triangle tests.
Tight fit. The tighter the volume hugs your object, the fewer false positive collisions you produce. A loose bounding box causes you to reject a jump that should have cleared a ledge.
Fast update. When the object moves or rotates, recomputing the bounding volume should cost almost nothing.

The AABB and the sphere are the two volume types that satisfy all three criteria with minimal code. They are the bedrock of every collision system. Oriented bounding boxes (OBBs), capsules, convex hulls, and triangle meshes come later and build on these ideas.

Axis Aligned Bounding Box (AABB).

"Axis aligned" means the box's faces are always parallel to the world coordinate axes. It cannot rotate. That constraint is what makes the math trivial.

An AABB in 2D is defined by two points: its minimum corner and its maximum corner. In 3D you add min.z and max.z. You can equivalently represent it as a center point plus half extents:

Both representations are common. Half extents representation is slightly more convenient when computing overlaps and normals, so many engines use it internally. I'll use both here so you're comfortable reading either form.

The overlap test for two AABBs exploits a beautiful property: two axis aligned boxes overlap if and only if they overlap on every axis simultaneously. This is the separating axis theorem (SAT) applied to the simplest possible case.

Consider the x axis only. Box A occupies the interval. Box B occupies. These two intervals overlap if and only if:

If either of those fails, there is a gap between the boxes along x, and they cannot possibly be colliding, regardless of what's happening on y or z. Now repeat for every axis. If all axes show overlap, the boxes intersect. If any axis shows no overlap, they are separated.

In 2D that's two axis checks. In 3D it's three. That's the entire algorithm. Here it is as pseudocode:

The early out is intentional: as soon as you find a separating axis, you stop. On average, many pairs are separated, so the early out fires quickly.

Circle and Sphere Overlap.

A circle in 2D (or sphere in 3D) is defined by a center point and a radius. The overlap test is even simpler than AABB.

Two circles overlap if the distance between their centers is less than the sum of their radii:

One critical implementation detail: avoid the square root. length involves a square root, which is slower than multiplication. Compare squared quantities instead:

In a tight physics loop you may be running this check millions of times per second. Eliminating even one square root per pair is meaningful.

The Collision Normal.

Detecting overlap is only half the job. The response system needs to know: in which direction should the objects be pushed apart? That direction is the collision normal, a unit vector pointing from one object's center to the other's (or more precisely, pointing in the direction of minimum separation).

For circles/spheres, the collision normal is trivially the normalized vector from center A to center B:

This is exact. Circles are perfectly symmetric, so any direction you push along the line connecting centers is geometrically valid, and the line connecting centers is the direction of minimum separation by definition.

If the two circles are exactly concentric (delta is the zero vector), the distance is zero and the normal is undefined. In practice this is rare and you handle it by choosing an arbitrary fallback normal like or.

For AABBs, the collision normal is whichever axis has the smallest overlap, the axis along which the least work is required to separate them. This is the minimum translation vector (MTV) axis.

Compute the overlap on each axis:

Each of these values is positive when there's overlap (you verified overlap already). The smallest value is the penetration depth, and the axis it belongs to is the collision normal axis.

Then you need to point the normal in the right direction (from A toward B along that axis):

In 3D you extend this to three comparisons. The collision normal for an AABB pair is always axis aligned, always one of, or. This is a consequence of the axis aligned constraint and it greatly simplifies response.

Penetration Depth.

Penetration depth is how far the two objects are overlapping, the minimum distance you must move them apart (total) to end the overlap. It is always positive when a collision exists.

For circles/spheres:

This is the sum of radii minus the actual distance. When they just touch, it's zero. When they overlap, it's positive.

For AABBs it's the smallest axis overlap you computed above, the value of overlapX or overlapY (or Z) on whichever axis you chose as the normal.

Separating the Objects Along the Normal.

Once you have the normal and the penetration depth, separating the objects is straightforward. If both objects are dynamic (both can move), you typically split the correction proportionally, each moves half the penetration depth in opposite directions:

If one object is static (a wall, the floor), you move only the dynamic object the full penetration depth:

This positional correction is called position projection or positional correction. It is the minimum translation vector (MTV) in action. After applying it, the objects are exactly touching at their surfaces, zero penetration, zero separation. Whether that's what you want depends on the response method, but as a clean up pass it's always correct.

Point in Shape Containment.

A simpler but related test: is a given point P inside a shape?

Point in AABB:

Point in circle/sphere:

Point containment is used in picking (is the mouse cursor inside an object?), zone triggers (is the player inside a region?), and as a building block for more complex tests.

Mixed Test: Circle vs. AABB.

The mixed test is more interesting than either pure test. You want to know whether a circle overlaps with an axis aligned box. This is extremely common: a ball bouncing off a wall tile, a circular character colliding with a rectangular platform.

The key insight is: find the closest point on the box to the circle's center, then check if that closest point is within the circle's radius.

The closest point on an AABB to a point P is computed by clamping P's coordinates to the box's extents:

Then:

If the circle's center is inside the box, and, the circle is fully inside the box, definitely overlapping.

For the normal and penetration depth in the circle vs AABB case, there are two sub cases:

Sub case A: Circle center is outside the box. The normal points from closest toward the circle center. The penetration depth is.

Sub case B: Circle center is inside the box. This is the tricky case. You need to find which box face is closest to the center and use that face's normal. Compute the distance from the center to each face:

The smallest distance tells you which face is nearest. The normal points outward through that face, and the penetration depth is.

This is a complete, correct circle vs AABB test and is what most 2D platformers use internally under the hood.

The Tunneling Problem.

Everything above assumes that at the moment you run the detection, the objects' positions reflect their current state accurately. But what if an object is moving very fast?

Imagine a bullet. Each frame it moves several meters. Its AABB at frame N and at frame N+1 do not overlap a thin wall, but the bullet clearly passed through the wall mid frame. Neither snapshot captured the transit. This is tunneling (also called ghost collision or bullet through paper).

Discrete collision detection, testing positions at fixed time snapshots, is inherently vulnerable to this. The faster an object relative to the size of what it's hitting, the worse the problem.

There are three practical responses:
Limit velocity. Enforce a maximum speed such that no object can travel more than its own diameter in one frame. Simple, effective for most games. A character running at 10 m/s through a wall 0.5 m thick: if your frame is 1/60 s, the character moves 0.167 m per frame, less than the wall's thickness. Safe.
Sweep testing / continuous collision detection (CCD). Instead of testing point A and point B, you sweep the bounding volume along its path and find the time of first contact. This is geometrically more expensive and is what the next rungs address. Many engines expose CCD as a flag on rigidbodies (Unity's, Godot's continuous cd property) exactly because it's expensive and only needed for fast moving objects.
Substep simulation. Run multiple smaller physics steps per frame. If a frame is 16 ms, run four steps of 4 ms each. Objects effectively move slower relative to each frame, reducing tunneling without changing the detection algorithm. This has a CPU cost proportional to the number of substeps.

For now, be aware of tunneling and apply the velocity cap approach. The deeper tools come in later rungs.

The Workflow (copy this).

Here is the complete workflow for detecting, measuring, and resolving simple shape collisions. Follow these steps in order every physics tick.

Step 1, Represent your shapes.
Make sure each collidable object stores its bounding shape in a consistent format.
AABB: store as or. Pick one and be consistent.
Circle/sphere: store as.
When the object moves (from Verlet or any integrator), update the bounding shape's position to match.

Step 2, Detect overlap.
For each pair of objects:
AABB vs. AABB: run the interval overlap test on each axis. Early out on the first separating axis found.
Circle vs. circle: compare squared distance to squared sum of radii.
Circle vs. AABB: clamp circle center to box, compare squared distance to squared radius.
If no overlap detected, skip the rest for this pair.

Step 3, Compute the collision normal.
Circle vs. circle.
AABB vs. AABB: find the axis with the smallest overlap; point the normal from A toward B along that axis.
Circle vs. AABB: if center is outside box; if center is inside box, use the nearest face's outward normal.

Step 4, Compute penetration depth.
Circle vs. circle.
AABB vs. AABB: the smallest axis overlap value.
Circle vs. AABB: (or if inside).

Step 5, Separate the objects.
Both dynamic: push each object in opposite directions along the normal.
One static: push only the dynamic object penetrationDepth in the direction that removes overlap.

Step 6, Record the contact for response.
Store the normal and penetration depth in a contact structure. The velocity response (impulse calculation, friction, restitution) will use these in the next step of your physics pipeline. If you're using a simple Verlet setup, you may also zero the velocity component along the normal to prevent sticking or jitter.

Produce the Artifact.

Your lesson handle is: detect overlap between two AABBs and between two circles/spheres, and for each colliding pair compute the collision normal and penetration depth, then separate the objects along that normal.

Work through this self check in whichever language you prefer. Try to do it from memory, then consult the lesson only to verify.

Exercise A, AABB vs. AABB.

Set up these two boxes:
Do they overlap? Check both axes.
X: A.max.x=5 = B.min.x=3? Yes. B.max.x=8 = A.min.x=1? Yes. Overlap on X.
Y: A.max.y=6 = B.min.y=4? Yes. B.max.y=9 = A.min.y=2? Yes. Overlap on Y.
Result: overlapping.
Compute overlaps per axis.
overlapX = min(5,8) max(1,3) = 5 3 = 2
overlapY = min(6,9) max(2,4) = 6 4 = 2
Which axis has smaller overlap? They're equal, pick X as a tiebreaker (or Y; either is valid).
Collision normal: A.center.x = 3, B.center.x = 5.5. B is to the right of A. Normal = (1, 0).
Penetration depth = 2.
Separation (assume both dynamic):
correction = (1,0) (2/2) = (1,0)
A.position = (1,0) becomes A shifts left by 1
B.position += (1,0) becomes B shifts right by 1

Now try it with the boxes only barely overlapping (move B so its min.x = 4.9). Verify you get a much smaller penetration depth and the same normal direction.

Exercise B, Circle vs. Circle.
Sum of radii = 3 + 2 = 5.
Distance = 4. Since 4 5, overlapping.
Normal = normalize((4,0) (0,0)) = normalize((4,0)) = (1, 0).
Penetration depth = 5 4 = 1.
Separation (both dynamic): move each 0.5 units along the normal.
A moves to ( 0.5, 0), B moves to (4.5, 0). Now distance = 5 = sum of radii. Touching, not overlapping.

Now try with. Distance = 6 5. No overlap. No further computation needed.

Exercise C, Implement it in Code.

Write these functions in your language of choice (JavaScript, Python, C++, Rust, GDScript, whatever you use):

Call them from a simple loop over an array of objects. Print collisions to the console. Manually verify at least three cases: no overlap, barely overlapping, heavily overlapping. Measure that after applying the MTV separation, the objects are no longer overlapping.

This implementation exercise is the real artifact. If you can write these from memory and they pass your manual tests, you own this rung.

Pitfalls.

1. Forgetting to square the radii comparison for circles.
You compute distSquared but compare it to rSum instead of. Result: collisions fire only when objects are much closer than they should be.
Fix: Always pair squared distance with squared radius sum. If you want the actual distance, compute it separately and explicitly from.

2. Using wrong signs for the AABB normal.
You pick X as the collision axis but flip the normal direction. Now the MTV pushes A into B instead of out of it.
Fix: Derive the sign from the centers, not from the overlap value. If, the normal pointing from A toward B on the X axis is. Write a unit test: after applying the MTV, assert.

3. Updating the bounding box at the wrong time.
You move the object's logical position but forget to update its AABB, so the physics sees a "ghost" bounding box from the previous frame.
Fix: Make update bounding box part of the same function or immediately follow every position change. Never access an AABB without having recomputed it after the last move.

4. Applying the MTV twice.
You apply the positional correction in step 5, then your response code applies another correction before you've re run detection. Objects suddenly teleport.
Fix: Keep track of whether a correction has already been applied in this tick. Either apply the MTV in detection or in response, not both. Most engines separate the "find contacts" pass from the "resolve contacts" pass and apply corrections once at the end.

5. Not handling the zero distance case for circles.
Two circles with the same center produce. is a division by zero or produces a NaN normal.
Fix: Check before normalizing. If true, emit an arbitrary fallback normal like and log a warning. In practice, if two objects start in exactly the same place, something upstream has gone wrong.

6. Applying equal correction to a static and dynamic object.
You split the penetration depth 50/50 but one of the objects is a wall that should never move.
Fix: Check each object's is static flag. Move only the dynamic object. Or use a mass based split: the correction for each object is, so an infinitely massive static object absorbs zero correction.

7. Confusing the collision normal direction.
The normal convention varies by engine. Some engines define it as pointing from A to B (into B), others as pointing from B to A (away from contact, out of A). If you mix conventions, your response math will push objects the wrong way.
Fix: Pick a convention and document it. A common one: "the normal always points from the first object to the second." Write it in a comment at the top of your collision module and never deviate.

8. Ignoring floating point rounding in border cases.
Two boxes that "should" be touching with zero overlap are detected as overlapping with overlap = 1e 7 due to floating point precision. You apply a tiny MTV every frame, causing a faint visible shake.
Fix: Add a small slop tolerance. Only treat the pair as overlapping if (tune the threshold to your units). Many engines call this the "contact slop" or "penetration slop."

Terms Used.
Axis aligned bounding box (AABB): A rectangular bounding volume whose faces are always parallel to the world axes. Cannot rotate independently of the world. Defined by corners or by.
Bounding volume: A simple shape (box, sphere, capsule) that fully contains an object, used to approximate it for cheap collision tests.
Center / half extents representation: An alternative to for AABBs.
Circle (2D) / Sphere (3D): A bounding volume defined by a center point and a radius. The set of all points within that radius of the center.
Closest point on box: The point on an AABB's surface (or interior) nearest to a given query point. Computed by clamping the query point's coordinates to the box's extents.
Collision normal: A unit vector indicating the direction along which two objects should be pushed apart. Points from the first object toward the second (or from the contact surface outward).
Continuous collision detection (CCD): A detection method that tests the entire swept volume of an object's path between frames, not just its position at frame endpoints. Prevents tunneling.
Discrete collision detection: Testing object positions only at fixed time snapshots. Fast but vulnerable to tunneling for fast moving objects.
Early out: An optimization that stops computation as soon as the result is determined. In AABB testing, returning false immediately on the first separating axis found.
Interval overlap test: The check whether two 1D intervals and intersect. They do if.
Minimum translation vector (MTV): The shortest vector that, when applied to one (or both) objects, resolves the overlap. Its length is the penetration depth; its direction is the collision normal.
Penetration depth: The scalar magnitude of the overlap, how far the two shapes have interpenetrated. The length of the MTV.
Point in shape containment: A test that determines whether a given point lies inside a shape. Used in picking, zone triggers, and as a sub step of mixed shape tests.
Positional correction / position projection: The act of moving objects apart by applying the MTV, resolving interpenetration at the position level before or after velocity response.
Separating axis theorem (SAT): A theorem stating that two convex shapes do not overlap if and only if there exists an axis along which their projections do not overlap. For AABBs, only the coordinate axes need to be checked.
Squared distance comparison: An optimization that avoids computing a square root by comparing distSquared to instead of dist to radiusSum.
Tunneling: The failure mode where a fast moving object passes entirely through a thin obstacle in a single frame, never registering a collision because neither endpoint position shows overlap.

Going Deeper.

Practice before moving on:
Implement testAABB and testCircle in a real language. Add a third function testCircleAABB that handles the mixed case including the center inside box sub case.
Build a minimal demo: ten randomly placed AABBs and circles, each with a random velocity. Each frame: integrate position (Verlet or Euler), run all pair tests, apply MTV corrections. Watch objects push apart instead of interpenetrate. This is a physics engine in embryonic form.
Stress test the edge cases manually: touching exactly (penetration = 0), zero radius circles, identical positions, very large and very small shapes mixed.
Read how your engine of choice represents bounding shapes under the hood. In Unity, Bounds is the AABB struct (center + extents). In Godot, AABB and Rect2 serve the same role. In Bullet Physics, btBoxShape and btSphereShape wrap these tests.
Think about how many pair tests you need for N objects. For N=100, that's 4,950 pairs. For N=1000, it's 499,500. Already unwieldy. This is the problem that the next rung solves.

Everything in this lesson dealt with individual pairs of objects. You pick two objects, test them, resolve them. But a real game can have hundreds or thousands of collidable objects. Testing every pair against every other pair is an O(N²) algorithm that becomes catastrophically slow well before you reach any interesting scene complexity.

The next rung, L06: Broad Phase, Narrow Phase, and Spatial Queries, is entirely about solving that scaling problem. You will learn how spatial data structures (grids, quadtrees, bounding volume hierarchies) let you discard most candidate pairs before you ever run the expensive per pair tests you learned here. The AABB test you just mastered is, in fact, what the broad phase uses as its cheap first filter. You now understand the inner loop; the next rung teaches you how to avoid running it unnecessarily.


Part 10. Broad Phase Narrow Phase And Raycasts.

L06, Culling the Pairs: Broad vs Narrow Phase, Spatial Partitioning, and Raycasts.
The phone book problem: checking every object against every other object is catastrophic at scale, so you stop doing it.

Tier: Intermediate Lesson handle: Implement a broad phase (uniform grid or sweep and prune) that culls non neighboring pairs before narrow phase tests, plus a ray vs AABB test used for a hitscan shot or a ground check.

Intuition.

Picture a party with two hundred guests. The host wants to find every pair of guests who know each other. One approach: walk every guest up to every other guest and ask. That is 200 no 199 ÷ 2 = 19,900 introductions. Now double the guest list to 400. Suddenly you have nearly 80,000 introductions. The cost grows with the square of the number of guests, this is what programmers mean by O(n²).

Your physics engine faces the same combinatorial explosion. With 500 objects in a scene, naively checking every pair costs about 125,000 tests per frame. At 60 frames per second. Most of those pairs are nowhere near each other, a coin in the top left corner can never touch a boulder in the bottom right corner this frame, but the naive loop doesn't know that, so it tests them anyway.

The solution the game industry settled on decades ago is exactly what a good party host does: arrange the room into tables. You only need to check pairs sitting at the same table or adjacent tables. Guests (objects) that are physically far apart are never introduced at all.

This "arranging into tables" is the broad phase. Its only job is to quickly produce a short list of candidate pairs, pairs that might be touching. The broad phase is allowed to be optimistic (it can include some pairs that turn out not to touch), but it must not be pessimistic (it must never exclude a pair that actually does touch).

Once you have that short list, you run your exact overlap tests from L05, SAT, GJK, circle tests, whatever you like, on those candidates only. That is the narrow phase.

Think of it as a two stage filter:
Broad phase, cheap, approximate, high recall. Gets you from 125,000 pairs down to, say, 200 candidates.
Narrow phase, expensive, exact, zero false negatives. Runs on those 200 candidates and produces the real contacts.

The ratio can be extraordinary. In a typical open world game, the broad phase might discard 99.9% of the pairs before the narrow phase ever runs.

Broad phase and layer filtering discard the vast majority of pairs before any exact test runs.

What's Actually Happening.

The O(n²) problem in cold numbers.

Let's be concrete. Each frame you have n dynamic bodies. A naive double loop:

produces n(n−1)/2 tests. Here is how that scales:

A narrow phase test for even a simple shape takes microseconds. Twelve million of them per frame at 60 Hz is simply not possible on consumer hardware. The broad phase is not an optimisation, it is a requirement for any non trivial scene.

Bounding Volumes as Cheap Proxies.

Before picking a broad phase algorithm, you need a shape that is cheap to test for overlap. The universal choice is the Axis Aligned Bounding Box (AABB), a rectangle (2D) or box (3D) whose sides are parallel to the world axes. You already built AABBs in L05. The key properties that make them ideal for broad phase work:
Cheap overlap test: two AABBs overlap if and only if they overlap on every axis. Two 3D boxes: check x intervals, check y intervals, check z intervals. Nine subtractions and six comparisons.
Trivial to compute: just take the min and max of all vertex coordinates.
Conservative: an AABB always contains its object, so if two AABBs do not overlap, the objects definitely do not overlap. No false negatives.

In 3D, bounding spheres are similarly cheap (one distance squared test), but they tend to have more false positives for non spherical objects, so AABBs dominate in practice.

Broad Phase Algorithm 1: Uniform Spatial Grid.

The simplest real broad phase is the uniform grid (also called a spatial hash grid or spatial partition grid). Divide the world into a regular grid of cells. Each cell is sized to be slightly larger than the largest object you expect. Each frame:
Clear the grid (or use a dirty flag scheme).
For each object, compute which cell(s) its AABB overlaps. Insert the object's ID into those cells.
For each cell, check every pair of objects that are in that cell against each other.

Because only nearby objects land in the same cell, you automatically cull distant pairs.

Choosing cell size is the critical tuning knob. Too small: large objects span many cells and get inserted many times, bloating memory and re checking pairs that share multiple cells. Too large: many objects pile into each cell and you lose the culling benefit. A common rule of thumb is to make cells roughly twice the diameter of the average dynamic object.

Implementation note, the spatial hash: For large or infinite worlds you can't allocate a grid array for the whole world. Instead, hash the (col, row) or (col, row, layer) cell coordinates into a fixed size hash table. A fast hash like modulo table size works well in practice. Collisions in the hash table mean slightly more pair candidates, a false positive, which is acceptable since the narrow phase filters them.

Strengths: Simple to implement, cache friendly, works well when objects are roughly uniform in size.

Weaknesses: Falls apart when objects vary wildly in size (a pebble and a stadium). Requires global rebuild or incremental update each frame. Poor fit for very sparse worlds with clustered objects.

Broad Phase Algorithm 2: Sweep and Prune (Sort and Sweep).

Sweep and prune (SAP), also called sort and sweep, exploits a mathematical fact: two AABBs can only overlap in 3D if they overlap on all three axes simultaneously. If you can quickly find pairs that overlap on the x axis, then filter by y, then by z, you have your candidates.

The algorithm in one axis:
For each object, emit two events: an open event at its AABB's min x, and a close event at its AABB's max x.
Sort all events by their x position.
Walk the sorted list, maintaining an "active set" of objects whose intervals have opened but not yet closed.
Every time an open event is seen, the new object potentially overlaps all objects currently in the active set on the x axis.
Every time a close event is seen, remove the object from the active set.

After this sweep, you have pairs that overlap on x. Repeat for y and z, then intersect the three pair lists. What remains are your candidates.

In 3D, the three axis intersection is often done by maintaining per axis pair sets and keeping a running count: a pair is a candidate iff it appears in all three axis sweeps (count == 3).

Incremental SAP: The big win with SAP is that it is extremely cache friendly for incremental updates. Objects usually don't move far between frames, so the sorted list stays nearly sorted. A single pass of insertion sort on a nearly sorted list is O(n + k) where k is the number of swaps, which is tiny when velocities are small. This makes incremental SAP one of the best performing broad phases for scenes with many slowly moving objects.

Strengths: Excellent for scenes with many objects, especially when they move slowly. No cell size tuning. Naturally handles heterogeneous object sizes.

Weaknesses: One large object spanning the entire world still generates many pairs. Harder to parallelize than grid methods. Full re sort is O(n log n) when object order scrambles (e.g., teleportation or spawning).

Broad Phase Algorithm 3: Bounding Volume Hierarchies (BVH) and AABB Trees.

A Bounding Volume Hierarchy is a tree where each leaf node holds one object's AABB, and each internal node holds an AABB that tightly encloses all of its children. To find candidates for a given object, traverse the tree: if the object's AABB doesn't intersect a node's AABB, skip that entire subtree.

The beauty is that a single traversal prunes huge swaths of the scene in logarithmic time (for a balanced tree, O(log n) per query). BVHs are the dominant structure for:
Static geometry (the level mesh, terrain): build once offline, query many times.
Raycasting: follow the ray through the tree, skipping branches whose bounding boxes the ray misses.
Broad phase self collision: traverse two trees simultaneously, pruning whenever their bounding boxes don't overlap.

Dynamic BVH (AABB Tree): For dynamic objects, the BVH needs to be updated as objects move. Rebuilding the whole tree each frame is expensive. The practical solution, used in Box2D and Bullet, is a dynamic AABB tree that inserts and removes leaves incrementally, using rotations to rebalance, and fattening each leaf's AABB by a small margin (a few centimetres) so the leaf doesn't need to be re inserted just because the object moved a little. Only when the object's real AABB escapes its fattened leaf AABB does the tree update.

Fattening is a subtle but important detail. Without it, a fast moving object causes constant tree churn. With it, small movements are absorbed cheaply, and the margin is small enough that it doesn't cause many extra narrow phase tests.

Quadtrees and Octrees: These are hierarchical grids, a square/cube that subdivides into four/eight equal children when a region becomes too crowded. They are conceptually simpler than BVHs but less efficient in practice because they use fixed subdivisions rather than object tight bounds. You'll see them in older engines, tutorials, and situations where the simplicity is worth the cost.

Collision Layers and Masks.

Most engines layer a filtering step on top of the broad phase: collision layers and masks. Each object belongs to one or more layers (e.g., "player", "enemy", "projectile", "environment"). Each object also carries a mask specifying which layers it should test against.

Before (or after) the broad phase emits a candidate pair, the engine checks: does object A's mask include object B's layer, or vice versa? If not, skip.

This is a bit field operation:

Layers and masks are not a spatial optimization, they're a semantic one. They prevent the "bullet tests against other bullets" case without any spatial knowledge. Engines typically do this check as early as possible (even in the broad phase event loop) to avoid wasted work.

In Unity Physics, this maps to the Layer Collision Matrix in Project Settings. In Godot, every CollisionObject has collision layer and collision mask as bit fields. In Unreal, collision channels and responses serve the same role.

Raycasting.

A ray is a half line: an origin point and a direction vector, extending to infinity (or capped at a max distance). Raycasting is the process of finding what the ray first hits (or all things it hits) in the scene.

Raycasts are everywhere in games:
Hitscan shooting: "Did my bullet hit anything?" Fire a ray from the gun barrel, find the first object it intersects.
Ground probes: "Is my character standing on something?" Cast a ray straight down from the character's feet.
Line of sight / vision checks: "Can the enemy see the player?" Cast a ray between two points; if it hits a wall, blocked.
Camera collision: "Is there a wall between the camera and the player?" Cast a ray, pull the camera to the hit point.

Raycasting into the broad phase works the same way: the ray is first tested against the BVH or grid to find candidate objects, then exact ray vs shape tests are done on candidates.

Ray vs. AABB, The Slab Test.

The most important raycast primitive is ray vs. AABB, because it's used both as a broad phase step and as a final hit test for AABB shaped geometry.

The slab method (also called the Kay Kajiya method) works by treating the AABB as the intersection of three pairs of infinite parallel planes (slabs):
x slab: planes at x = min.x and x = max.x
y slab: planes at y = min.y and y = max.y
z slab: planes at z = min.z and z = max.z

A point is inside the AABB if and only if it is inside all three slabs simultaneously.

For a ray, find the t values where the ray enters and exits each slab:

Because direction.x could be negative, swap t enter and t exit if needed so t enter ≤ t exit:

Repeat for y and z slabs. Then:

The ray hits the AABB if and only if AND (the box isn't entirely behind the ray origin) AND (the box isn't beyond the ray's maximum reach).

The hit point is.

Handling division by zero: When, the ray is parallel to the x slabs. If the origin is outside the x slab, there's no hit (return no intersection early). If it's inside, the x contribution is irrelevant (set t enter x = infinity, t exit x = +infinity). Many implementations use IEEE floating point's behavior: and, which makes the comparisons work out correctly without an explicit branch, but verify this on your target platform.

Ray vs. Sphere.

The sphere test is elegant and worth knowing:
Let.
Project L onto the ray direction: (assuming direction is unit length).
If, the sphere center is behind the origin. Check if (origin is inside sphere); otherwise no hit.
Compute. This is the squared perpendicular distance from the sphere center to the ray line.
If, the ray misses.
The two intersection distances are (entry) and (exit). The nearer one (that is ≥ 0) is the hit.

Ray vs. Plane.

A plane is defined by a normal n and a distance d from the origin. The ray hits the plane when:

If, the ray is parallel to the plane (no hit, or infinitely many hits if it lies on the plane). Otherwise the hit is valid if. The hit point is.

This is the foundation for triangle intersection (Möller Trumbore algorithm), which you can think of as ray vs plane followed by a barycentric coordinate check to confirm the hit is inside the triangle.

How Engines Wire It All Together.

A full collision pipeline in a modern physics engine (Box2D, Bullet, PhysX, Jolt, etc.) looks roughly like:
Update AABBs, recompute bounding boxes from current transforms.
Broad phase, run the chosen algorithm (dynamic AABB tree in Bullet, SAP in older Box2D, AABB tree in Jolt and Box2D v3), produce candidate pair list. Apply layer/mask filters.
Narrow phase, run exact shape tests on candidates, compute contact manifolds (contact points, normals, penetration depths).
Constraint solver, resolve overlaps and apply impulses (L07 onwards).

Raycasting is a separate query path that also goes through the broad phase (the BVH or grid) before doing per shape exact tests.

The Workflow (copy this).

Follow this sequence every time you build or debug a collision pipeline:
Wrap every collidable object in an AABB. Compute min and max from the object's shape each frame (or incrementally). This is your currency for the broad phase.
Choose your broad phase algorithm based on scene characteristics:
Roughly same sized objects, grid friendly world becomes uniform grid or spatial hash.
Many objects, slow movement becomes incremental SAP.
Mixed sizes, complex queries, raycasting becomes dynamic AABB tree / BVH.
Tiny project or prototype becomes skip it (just keep n small) or use a library.
Insert every AABB into the broad phase. For a grid, compute which cells the AABB covers and insert the object ID. For SAP, emit open/close events and sort. For a BVH, insert leaf nodes.
Collect candidate pairs from the broad phase. Apply layer/mask bit tests. This is your narrow phase input list.
Run narrow phase tests on candidates only. Use the exact shape tests from L05 (circle circle, AABB AABB, etc.). Record actual contacts.
For raycasts: query the broad phase structure (skip cells or subtrees whose AABBs the ray misses), then do exact ray vs shape tests on the remaining candidates. Return the closest hit.
Debug by visualising AABBs and the broad phase grid/tree. Most engines have a debug draw mode for this. If broad phase candidate counts are unexpectedly high, your cell size or tree is poorly tuned.
Profile separately. Use your engine's performance tools to measure broad phase time vs. narrow phase time. If narrow phase dominates, your broad phase is under culling. If broad phase dominates, revisit your data structure choice or insertion strategy.

Produce the Artifact.

Work through this in your language/engine of choice. The artifact has two parts.

Part A, Broad Phase (Uniform Grid or Sweep and Prune).

Option A1: Uniform Spatial Grid

Test it: place 200 objects randomly. Print. It should be far less than. If it's not, your CELL SIZE is too large.

Option A2: Sweep and Prune (1 axis, 2D)

For a 3D engine, add a third axis filter.

Part B, Ray vs. AABB (Slab Test).

Self check, hitscan shot:
Place an AABB enemy at position (10, 0, 0) with half extents (1, 2, 0.5).
Fire a ray from origin (0, 0, 0) in direction (1, 0, 0).
Expected result, (hitting the left face).
Fire a ray in direction (0, 1, 0) (straight up). Expected.

Self check, ground probe:
Place a floor AABB from ( 100, 1, 100) to (100, 0, 100).
Fire a ray from (5, 10, 5) in direction (0, 1, 0), max distance 20.
Expected, (hit at y=0), (floor normal pointing up).

Connect Part A and Part B: run the broad phase to collect candidate objects, then call ray vs aabb on each candidate's bounding box. Return the closest hit.

Pitfalls.
Not deduplicating pairs in the grid broad phase. An object near a cell boundary is inserted into multiple cells. Without deduplication, you'll generate duplicate pairs, wasting narrow phase work and, worse, applying collision responses twice.
Fix: Use a set for candidate pairs, keyed on. Or track a "frame stamp" per pair in a hash map and skip pairs already seen this frame.
Setting CELL SIZE too large. A cell that can hold every object in the scene offers zero culling, you're back to O(n²).
Fix: Profile candidate count. If it's still near n(n−1)/2, halve the cell size (and accept more cells and possible memory growth).
Forgetting that SAP candidates must still pass the y (and z) axis test. The one axis sweep gives pairs overlapping on x only. An object at (0, 0) and one at (0, 1000) can both have x interval 0, 5 and appear as a candidate.
Fix: After the x sweep, filter by y overlap. After y, filter by z. Only pairs that pass all axes are real candidates.
Dividing by zero in the slab test without care. If exactly, may or may not produce IEEE infinity on your platform/language, causing silent errors.
Fix: Test explicitly: if, check whether is inside; if not, return no hit; if yes, skip that axis's slab contribution.
Returning the wrong t value for the ground check. The slab test returns t min, the entry point. For a ground check fired downward, you want the point where the ray first touches the floor, which is the entry. But if you fire a ray from inside a collider (e.g., the character's feet are slightly embedded), t min can be negative.
Fix: Clamp t min to 0 after the test, or start the ray from slightly above the character's feet. Many engines fire ground probes from a "probe origin" offset upward by a skin width.
Confusing collision layer with collision mask. Layer is "what am I?" Mask is "what do I interact with?" Setting both to the same value works for objects that collide with their own type, but "projectile should not collide with other projectiles" requires the mask to exclude the projectile layer.
Fix: Draw a simple collision matrix on paper for your object categories. Fill it before writing the bit values.
Rebuilding the entire broad phase from scratch every frame when an incremental update would do. A full BVH rebuild is O(n log n). For scenes with 10,000+ objects, this is measurable.
Fix: Use a dynamic BVH with fattened leaf AABBs (only re insert leaves whose real AABB escapes its fattened AABB), or use incremental SAP with insertion sort on an already sorted list.
Testing ray vs. shape in world space when the shape is stored in local space. A common engine mistake when writing custom ray tests.
Fix: Transform the ray into the object's local space (multiply origin and direction by the inverse transform), run the test in local space, then transform the hit point and normal back. The normal transforms by the inverse transpose of the rotation matrix (for non uniform scales).

Terms Used.
Broad phase: The first pass of collision detection. Quickly culls object pairs that are too far apart to possibly overlap, producing a short candidate list.
Narrow phase: The second pass. Runs exact overlap tests (from L05: circle, AABB, SAT, GJK) only on the candidate pairs the broad phase produced.
O(n²): "Order n squared." Describes algorithms whose cost grows proportional to the square of the input size. For n objects, naively checking all pairs is O(n²).
Uniform spatial grid / spatial hash: Broad phase structure that divides the world into equal sized cells and groups objects by which cells their AABBs occupy. Pairs are only tested if they share a cell.
Spatial hash: A hash map version of the uniform grid for large or infinite worlds, where cell coordinates are hashed to a fixed size table.
Sweep and prune (SAP) / sort and sweep: Broad phase algorithm that sorts AABB interval endpoints on one or more axes and uses the sorted order to find overlapping intervals without testing all pairs.
Active set (in SAP): The running set of objects whose x interval has opened (AABB min x passed) but not yet closed (AABB max x not yet reached) during the SAP sweep.
Bounding Volume Hierarchy (BVH): A tree where each node's AABB encloses all AABBs in its subtree. Enables O(log n) candidate lookup by pruning subtrees whose bounding box doesn't overlap the query object or ray.
Dynamic AABB tree: A BVH designed for objects that move, using incremental leaf re insertion and fattened bounding boxes to minimise per frame rebuild cost.
Fattening (BVH): Expanding each leaf's stored AABB by a fixed margin so small object movements don't trigger re insertion into the tree.
Quadtree / Octree: Hierarchical grid that recursively subdivides space into 4 (2D) or 8 (3D) equal children. Simpler than a BVH but less tight fitting.
Collision layer: A bit flag indicating what category an object belongs to (e.g., "player", "enemy", "terrain").
Collision mask: A bit field indicating which layers an object should be tested against.
Ray: A half line defined by an origin point and a direction vector, extending to a maximum distance.
Raycast: A query that finds the first (or all) object(s) a ray intersects in the scene.
Hitscan: A raycast used to resolve instant travel projectile hits (bullets, lasers), "did the shot hit anything this frame?"
Ground probe: A downward raycast from a character's position used to detect floors, slopes, and drop offs.
Line of sight check: A raycast between two points used to determine whether vision is blocked by geometry.
Slab test (Kay Kajiya): Ray vs AABB algorithm that treats the box as the intersection of axis aligned slab pairs and computes entry/exit t values per axis.
t value: The scalar parameter along a ray. t=0 is the origin; t=1 is one direction length away.
Hit normal: The surface normal of the geometry at the ray's hit point, pointing outward. Used to reflect projectiles, orient decals, determine slope angle, etc.
Candidate pair: A pair of objects that the broad phase believes might be touching, and therefore passes to the narrow phase for an exact test.
False positive (broad phase): A candidate pair that the narrow phase proves is not actually overlapping. Acceptable as long as not excessive.
False negative (broad phase): A real overlap the broad phase missed and never sent to the narrow phase. Never acceptable, results in tunnelling and ghost collisions.
Insertion sort: A sort algorithm efficient on nearly sorted data, used for incremental SAP updates. O(n + k) where k is the number of out of order elements.

Going Deeper.

Before moving to L07, solidify this rung:
Implement the uniform grid broad phase for a 2D scene with 300 randomly placed AABBs. Measure how many candidate pairs it produces vs. the naive n² count. Visualise the grid with debug lines.
Implement the slab test and test it with a ground probe beneath a moving character. Draw the ray and hit normal. Verify the normal flips correctly when firing from below a floor.
Try both broad phase algorithms (grid and SAP) on the same scene. Profile them. Note when one is faster.
Read the Box2D v3 source  or the Jolt Physics BroadPhaseLayer documentation to see how production engines structure this. Notice how they handle AABB fattening and incremental updates.
Experiment with collision layers and masks in your engine. Create three object types (player, enemy, bullet) and configure them so bullets don't hit each other but hit both players and enemies, and enemies and players collide with each other and with the environment.

Bridging to L07, Convex Collision and the Separating Axis Theorem:

Everything you have built so far, AABBs, circles, and your new broad phase, handles axis aligned or rotationally symmetric shapes. The moment your game introduces a rotated rectangle, a hexagonal tile, a car body, or any polygon that doesn't align to the world axes, your current narrow phase tests break. L07 introduces the Separating Axis Theorem (SAT), which is the mathematical foundation for exact overlap detection between any two convex shapes, regardless of orientation. You will see how SAT generalises the axis aligned AABB overlap test you already know, in fact, the AABB test is a degenerate case of SAT, and how to find not just whether two shapes overlap but how much and in which direction, giving you the data you need to push shapes apart correctly.


Part 11. Sat And Convex Collision.

L07, The Separating Axis Theorem, Oriented Boxes, Polygons, and Contact Manifolds.
The flashlight test: if you can shine a light from any angle and cast a gap between two shadows, the objects are not touching, and SAT is just a rigorous way to check every possible angle at once.

Tier: Advanced Lesson handle: Implement SAT for two convex polygons (or two OBBs) that returns whether they collide, the collision normal, the penetration depth, and one or more contact points forming a manifold.

Intuition.

Imagine you have two weirdly shaped cookie cutters lying flat on a table. You want to know if they overlap. Here is the trick a mathematician named Hermann Minkowski basically handed us: pick up a flashlight and shine it straight down from directly above. Each cookie cutter casts a shadow on the table. If the shadows overlap in every possible direction you could hold the flashlight, the cutters must be touching or intersecting. If you can find even one direction where the shadows have a gap between them, the cutters are separated, no matter how complicated their outlines are.

That one direction where the gap exists is called a separating axis. The Separating Axis Theorem (SAT) says:
Two convex shapes do NOT intersect if and only if there exists at least one axis along which their projections (shadows) are separated.

The word "convex" is doing enormous work in that sentence, and we will unpack it. But the practical consequence is magical: instead of checking every possible shape to shape overlap in complex geometric detail, you reduce the problem to checking a small, finite list of candidate axes, doing some dot products, and looking for a gap. If every axis you test shows overlap, the shapes are intersecting, and the axis with the smallest overlap tells you both the direction to push them apart (the collision normal) and how far (the penetration depth).

The flashlight framing also reveals the failure mode: it only works for convex shapes. If your cookie cutter has a bite taken out of it, a concave dent, then the shadow still collapses, but the shadow overlapping does not actually mean the shapes are touching in the dent region. SAT cannot see inside dents. The fix, as we will see, is to break concave shapes into convex pieces first.

What's Actually Happening.

Convex Versus Concave, and Why It Matters.

A shape is convex if, for any two points inside the shape, the straight line between them also lies entirely inside the shape. A circle is convex. A square is convex. A regular hexagon is convex. A star shape is not, you can draw a line between two points on opposite arms and it passes through empty space in the middle.

Why does convexity matter for collision? Because with convex shapes, the set of axes you need to test is finite and enumerable, one per edge (in 2D), or one per face plus cross products of edge pairs (in 3D). With concave shapes, the geometry folds back on itself and you can no longer enumerate a useful finite axis set.

The standard solution for concave shapes is convex decomposition: split the concave mesh into several convex pieces, then run SAT on every pair of convex pieces between the two bodies. This is expensive to compute at runtime and is therefore almost always done as a pre processing step, the physics authoring pipeline in Unity, Unreal, Godot, and others will decompose concave meshes into convex hulls when you import an asset or mark a collider as "convex hull decomposed." Libraries like V HACD (Volumetric Hierarchical Approximate Convex Decomposition) are commonly used under the hood.

For this lesson, assume all your shapes are already convex. That is the hard, interesting case; concave is just running it multiple times.

The Axes You Must Test.

This is the part that trips people up. You do not need to test every possible axis, only the axes that could potentially be separating axes. For convex polytopes, those are:

In 2D (convex polygons):
The face normals of shape A (one per edge)
The face normals of shape B (one per edge)

That is it. For two pentagons, you test 5 + 5 = 10 axes.

In 3D (convex polyhedra):
The face normals of shape A (one per face)
The face normals of shape B (one per face)
The cross product of each edge direction from A with each edge direction from B

The cross product axes are the tricky part. For two cubes with 12 edges each, that is up to 12 no 12 = 144 potential cross products, though many are parallel or zero and can be skipped. In practice, for an OBB (oriented bounding box), which has only 3 unique face normals per box, you get 3 + 3 + 3 no 3 = 15 axes to test, completely manageable.

Why these axes? It comes from convex geometry: if a separating plane exists, it must be parallel to a face of one of the shapes or to the cross product of two edges. Any other orientation of separating plane can be slid or rotated until it aligns with one of these candidate orientations without reducing the gap. This is proven rigorously in computational geometry textbooks; take it as a given here.

One special case: if two candidate axes are nearly parallel, you can skip the duplicate without loss of correctness. Always normalize your axes and check for near zero cross products before adding them to the test list.

Projecting a Shape onto an Axis.

Given an axis (a unit vector n), projecting a shape onto it means finding the range min, max of the dot product across all vertices of the shape.

The result is a 1D interval on the number line. If the intervals of the two shapes overlap, that axis does not separate them. If they do not overlap, you have found a separating axis, stop immediately and report no collision.

The overlap amount on an axis is:

If, the shapes are separated on this axis. If, they overlap by that amount. The axis with the smallest positive overlap across all tested axes is the minimum translation vector (MTV) axis, the direction that requires the least movement to separate the shapes.

Support Functions and Convex Hulls.

For shapes defined as vertex lists, the inner loop above is O(n) per vertex count. For common shapes, circles, capsules, spheres, you can compute the projection analytically. A sphere of radius r centered at position c projects onto axis n as. This is why physics engines represent complex objects as combinations of primitive shapes wherever possible.

The general concept of "find the vertex farthest along axis n" is called the support function (or support mapping). It is the heart of the more advanced GJK algorithm discussed briefly at the end of this lesson.

Oriented Bounding Boxes (OBBs).

An axis aligned bounding box (AABB, from L05) uses world space X/Y/Z axes. An oriented bounding box (OBB) stores its own local axes, typically the three columns of a rotation matrix, and its half extents (half widths along each local axis).

OBBs are one of the most common convex shapes in game physics because:
They fit box shaped objects exactly rather than over approximating as an AABB.
SAT with two OBBs requires exactly 15 axis tests in 3D (3 + 3 + 9 cross products), which is fast enough to be a narrow phase test rather than just a broad phase one.
In 2D, two OBBs require 4 axis tests.

To project an OBB onto an axis n, you do not iterate vertices. You use the analytical formula:

That projected radius formula is the key insight: you sum up how much each local axis contributes to the shadow on n. This is a constant time projection regardless of box complexity, and it falls directly out of the definition of the OBB.

Finding the Minimum Translation Vector.

As you test each axis, track the axis where the overlap is smallest (but still positive). When all axes pass the overlap test, that minimum overlap axis becomes the collision normal and the overlap amount becomes the penetration depth.

SAT tests each candidate axis in turn and exits the moment it finds a gap.

One subtlety: the normal must point from shape A toward shape B. After finding the minimum axis, check:

This ensures the normal points in the right direction for the response step. Without this, you might push the bodies the wrong way.

Building the Contact Manifold.

A contact manifold is the full description of how two shapes are touching: not just "are they overlapping" but "where exactly are they touching, along what normal, and how deep." A manifold can have one or two contact points (in 2D) or up to four contact points (in 3D, for a face face contact between boxes).

Why do you need multiple contact points? Imagine two flat boxes resting on each other. The contact is an entire edge or face. If you compute only one contact point, a torque might spin one box off the other in a single frame because only one point of contact is being resolved. Two or four contact points form a stable contact region that produces physically plausible stacking and resting contact.

The clipping algorithm for convex polygons (Sutherland Hodgman style):
Identify the reference edge: the edge of the shape whose normal is closest to the collision normal. This is the edge (or face in 3D) most "head on" to the collision.
Identify the incident edge: the edge of the other shape closest to the reference edge.
Clip the incident edge against the side planes of the reference edge's neighboring faces.
Keep only the clipped points that are on or inside the reference face.
The surviving points become your contact manifold.

In code this looks like:

The clipping is what produces a physically stable manifold. Without it, you get single point contacts for every edge edge or face face situation, leading to jittering and objects that spin and tip when they should rest stably.

For OBBs specifically, the reference/incident edge logic extends naturally to 3D faces. Instead of clipping a line segment, you clip a convex polygon against the four side planes of the reference face. The implementation is more code but structurally identical.

GJK and EPA: The Alternative Approach.

SAT is excellent for shapes with a small number of faces. For high vertex count convex meshes, iterating every edge pair becomes expensive, a mesh with 50 edges per shape requires 50 + 50 + 50 no 50 = 2600 axis tests in 3D. The Gilbert Johnson Keerthi (GJK) algorithm is the standard alternative for arbitrary convex shapes.

GJK works on the Minkowski difference of two shapes: the set of all vectors where A is a point in shape A and B is a point in shape B. If the Minkowski difference contains the origin, the shapes overlap. GJK is an iterative algorithm that finds the point in the Minkowski difference closest to the origin by building and shrinking a simplex (triangle in 2D, tetrahedron in 3D).

GJK answers "are they colliding?" but not "how much?" For penetration depth, you follow GJK with the Expanding Polytope Algorithm (EPA), which inflates the simplex found by GJK to find the closest point on the Minkowski difference boundary to the origin, giving you the penetration depth and normal.

GJK + EPA is used by Bullet, PhysX, and Box2D's newer versions for complex convex shapes. SAT is preferred for simple shapes (OBBs, convex polygons with few vertices) because it is conceptually simpler, requires no iteration, and produces the manifold and MTV directly without a separate EPA pass.

You do not need to implement GJK/EPA for this rung. Knowing they exist, and knowing that SAT is the right tool for OBBs and low vertex polygons while GJK+EPA scales better to arbitrary convex meshes, is the judgment you need.

The Workflow (copy this).

Goal: Implement a function that returns.

Step 1, Gather candidate axes.

Normalize all axes. Skip near zero or near duplicate axes.

Step 2, Project and test each axis.

Step 3, Orient the normal.

Step 4, Build the contact manifold.

Step 5, Return.

Produce the Artifact.

Your self check is to implement the above and test it against at least three scenarios:

Scenario 1, Separated boxes, no collision.
Two unit squares, one centered at (0, 0) and one at (3, 0). Expected.

Scenario 2, Overlapping boxes, face face contact.
Two unit squares, one at (0, 0) and one at (0.5, 0) (half overlapping horizontally). Expected, normal pointing along X, two contact points forming a vertical edge.

Scenario 3, Rotated box vs axis aligned box.
A square at (0, 0) and a square rotated 45 degrees at (1.2, 0). This tests whether your axis gathering handles rotated edge normals correctly. At 45 degrees, the rotated box's edges point at 45° and 135°, so the normals are at 45° increments. You should detect either contact or separation depending on exact positions.

Scenario 4, Edge to edge contact.
Two diamonds (squares rotated 45°) touching tip to tip. The contact manifold should be a single point at the touching tips.

For each scenario, print or assert the full return value. If your normals are flipping direction unpredictably or your depths are negative, revisit Step 3 (normal orientation) and the sign convention in your overlap formula.

Implementation checklist:
Edge normals are computed as outward facing (not inward)
All axes are normalized before use
Early exit on first separating axis found
Normal is oriented from A toward B
Contact points are computed by clipping, not just midpoints
Clipped points below the reference face are discarded

Pitfalls.

1. Inward facing normals.
If you take the perpendicular of an edge going counterclockwise, you get an inward normal for a CCW polygon. The direction of the normal does not affect whether you detect a separating axis (only the overlap amount matters), but it will break your contact manifold and normal orientation.
Fix: Consistently define polygon winding (CCW or CW) and compute outward normals accordingly. Test by checking that, outward normals point away from the center.

2. Missing edge edge cross product axes in 3D.
In 3D, testing only face normals is not sufficient. Two boxes edge to edge can be separated along an axis that is the cross product of their respective edge directions, even though neither face normal separates them.
Fix: In 3D, always add cross products of every unique edge direction from A with every unique edge direction from B. For OBBs this is 3 no 3 = 9 extra axes.

3. Degenerate cross product axes.
When two edge directions are nearly parallel, their cross product is nearly zero. Using a zero or near zero vector as an axis produces meaningless projections.
Fix: After computing each cross product, check its length. If, skip that axis entirely.

4. Not flipping the normal toward B.
The SAT overlap detection is symmetric, it does not care which body is A and which is B. But the response step needs the normal to consistently point from A toward B to know which direction to apply the impulse.
Fix: After selecting the best axis, always check and negate if negative.

5. Single point manifolds for face face contacts.
If you only return the deepest vertex of the incident shape as the contact point, stacking becomes unstable. Two boxes on top of each other will rock and spin because only one corner is resolved per frame.
Fix: Implement the full reference/incident edge clipping. For 2D, this is about 30 lines of code. It is absolutely worth doing.

6. Forgetting to handle tunneling at high speeds.
SAT is a discrete test, it checks overlap at the current frame's positions. A very fast moving small object can pass through a thin wall in a single frame.
Fix: This is the continuous collision detection (CCD) problem. SAT alone does not solve it. Use swept shape tests or CCD as a post pass for fast moving objects. This is a known limitation of discrete narrow phase algorithms.

7. Testing too many axes for complex meshes.
For a mesh with 100 edges, you get 200 axes in 2D and 100 + 100 + 10000 = 10200 in 3D. This is too slow for per frame narrow phase.
Fix: Use SAT only for simple shapes (OBBs, convex polygons with 20 vertices). For complex convex meshes, use GJK + EPA. For complex concave meshes, decompose to convex pieces first.

8. Confusing SAT's axes with collision response normals.
SAT gives you the axis of minimum overlap as the MTV direction. In simple cases, this is also the contact normal you feed to the impulse solver. But for curved surfaces or very thin edge contacts, the "true" contact normal and the MTV axis can diverge slightly.
Fix: For convex polygons, the MTV axis is the correct contact normal. For rounded shapes combined with SAT, you may need to blend or choose normals more carefully. In most game physics engines this edge case is handled by the manifold clipping step.

Terms Used.
Convex shape, a shape where any line segment connecting two interior points lies entirely inside the shape. No dents or holes.
Concave shape, a shape with at least one dent or fold inward, violating the convexity condition.
Convex decomposition, the process of splitting a concave shape into a set of convex pieces that together cover the original shape.
Separating Axis Theorem (SAT), the theorem stating that two convex shapes are non intersecting if and only if there exists at least one axis whose projections of the two shapes do not overlap.
Separating axis, an axis (direction vector) along which the projections of two shapes are disjoint. Its existence proves no collision.
Projection, the shadow cast by a shape onto an axis; computed as the interval min dot product, max dot product across all vertices.
Face normal, the unit vector perpendicular to a face (edge in 2D, polygon face in 3D), pointing outward from the shape's interior.
Support function, given a direction n, returns the point on the shape farthest in that direction. Used in GJK and implicitly in SAT projections.
Oriented Bounding Box (OBB), a box aligned with a body's local coordinate axes rather than world axes. Defined by a center, three local axes (rotation matrix columns), and three half extents.
Half extent, half the width of an OBB along one of its local axes.
Minimum Translation Vector (MTV), the shortest displacement that would separate two overlapping shapes. Its direction is the collision normal; its magnitude is the penetration depth.
Penetration depth, how far two shapes overlap along the MTV axis.
Collision normal, the unit vector defining the direction of the contact. Points from shape A toward shape B by convention.
Contact manifold, the complete description of a contact: one or more contact points, the shared normal, and the penetration depth at each point.
Contact point, a specific world space location where the two shapes touch or overlap.
Reference edge / face, the edge or face of one shape whose normal most closely aligns with the collision normal. Used as the clipping reference in manifold generation.
Incident edge / face, the edge or face of the other shape that is most anti aligned to the collision normal. Gets clipped against the reference face planes.
Sutherland Hodgman clipping, an algorithm that clips a polygon against a half plane, used to find the contact polygon from the incident face intersection.
GJK (Gilbert Johnson Keerthi), an iterative algorithm that determines whether two convex shapes intersect by operating on their Minkowski difference simplex.
EPA (Expanding Polytope Algorithm), an algorithm that follows GJK to compute penetration depth and contact normal for intersecting convex shapes.
Minkowski difference, the set. Contains the origin if and only if A and B intersect.
Simplex, a geometric figure: line segment (1D), triangle (2D), tetrahedron (3D). Used in GJK as the iterative search structure.
V HACD, Volumetric Hierarchical Approximate Convex Decomposition; a common library for automatically decomposing concave meshes into convex pieces.
Winding order, the convention (clockwise or counter clockwise) used when listing polygon vertices, determining the direction of computed edge normals.
CCD (Continuous Collision Detection), techniques that detect collisions between frames, preventing tunneling of fast moving objects. SAT alone does not provide CCD.

Going Deeper.

Before moving to the next rung, make sure you have genuinely internalized these by practicing:

Build it twice. Implement SAT for 2D convex polygons first. Once that works reliably, implement OBB vs OBB in 3D. The 3D version forces you to understand the edge edge cross product axes in a way that 2D never tests.

Stress test your manifold. Create a scene where a box sits on a flat floor. If your manifold is correct, the box will not rock or vibrate. If you have a single point manifold, it will spin. This is the most viscerally satisfying test of a correct implementation.

Read the Box2D source (Erin Catto). The b2CollidePolygons function in Box2D v2 is one of the cleanest, most commented implementations of polygon SAT with full manifold generation in the public domain. Reading it is an education in itself, Catto's comments explain every subtle decision.

Study the GJK visualizer. Casey Muratori's "Implementing GJK" (available as a recorded lecture) includes a step through visualization that makes GJK click in a way that text descriptions rarely do. Even if you never implement GJK, understanding its geometric intuition makes you a stronger collision programmer.

Try concave decomposition. Take a concave polygon (star, L shape), decompose it by hand into convex pieces, and run SAT on each piece pair. Watch how the union of all piece collisions composes back into the correct overall collision. This makes convex decomposition feel real rather than abstract.

With SAT giving you accurate collision detection, contact normals, penetration depths, and manifolds, you have everything you need to know that two shapes are colliding and where they are colliding. What you do not yet have is the physics of what happens next: how do the objects bounce, how do they slow each other down through friction, how do you resolve multiple simultaneous contacts without objects sinking into the floor?

That is the domain of collision response, the topic of L08. Armed with a contact manifold from SAT, you will apply impulses: instantaneous velocity changes computed from the relative velocity at the contact point, the masses and inertia tensors of the bodies, and a coefficient of restitution (bounciness). You will also add tangential friction impulses that resist sliding. The manifold you just learned to compute is the exact input that the impulse solver consumes. Every data field, the contact normal, the contact points, the penetration depth, has a direct role in the impulse equations. The work you did in this lesson is not bookkeeping; it is the foundation that makes physically plausible response possible.


Part 12. Collision Response Restitution Friction.

L08, Resolving Contacts: Impulses, Bounce, Friction, and Stable Stacking.
Every collision is a negotiation: two objects arrive carrying momentum, and a tiny burst of force, delivered in a single instant, must send them away in a way that matches how the real world looks and feels.

Tier: Advanced Lesson handle: Resolve a stack of boxes/circles with an impulse solver so they bounce with a tunable restitution, slide and stick under friction, sink no further than a small slop, and come to rest without jitter.

Intuition.

Think about dropping a rubber ball onto a hardwood floor. The ball hits, squashes, stores elastic energy in that squash, then releases it. What comes out depends on how much energy was stored versus how much was lost to heat: a superball returns nearly all of it (high restitution), a lump of clay returns almost none (low restitution).

Now imagine dropping a wooden crate onto that same floor. It thuds and stays. It doesn't bounce, but there's also no friction puzzle yet, it just stopped. Now tilt the floor until the crate begins to slide. Below some critical angle it stays put (static friction is enough), above that angle it starts moving (kinetic friction can't keep up). Once sliding, the friction force is roughly constant, proportional to how hard the crate presses down.

These two phenomena, normal bounce and tangential friction, are separate physical processes happening simultaneously during a contact. The impulse based solver we're building in this lesson handles both. It applies two instantaneous velocity changes per contact, per frame: one along the contact normal (bounce) and one along the contact tangent (friction), computed in exactly the right ratio so the physics looks right without requiring sub millisecond timesteps.

The third thing we need is positional correction. No matter how good our velocity solver is, numerical integration drift means objects slowly sink into each other. We'll add a small push apart step, Baumgarte stabilization, that bleeds the penetration out over a few frames without making the correction so violent it looks like a teleport.

Put all three together and you can stack a tower of boxes, drop a bouncy ball into it, and watch the tower collapse convincingly.

What's Actually Happening.

The Contact Manifold.

At the end of L07 (SAT collision detection) you already have:
A contact normal n, the direction object B should push object A away. Unit vector pointing from B toward A by convention (so the resolution pushes A in the +n direction).
A penetration depth d, how far the shapes overlap along n.
One or more contact points, the location(s) on the boundary where the shapes touch.

That bundle is the contact manifold. Everything that follows is just arithmetic on those three pieces.

Relative Velocity at the Contact.

Before doing anything, we need to know how fast the two objects are approaching each other specifically at the contact point. Each body may also be rotating, so a point on the rim of a spinning wheel has velocity that the center of mass velocity alone doesn't capture.

For body A and body B, the velocity of the contact point on each body is:

where r A is the vector from A's center of mass to the contact point, omega A is A's angular velocity (a scalar in 2D, a 3 vector in 3D), and cross is the cross product (in 2D, where perp rotates r 90 degrees).

The relative velocity at contact is:

And the closing speed, how fast they approach along the normal, is:

If v n is negative, the bodies are moving toward each other (approaching). If it's positive or zero, they're already separating, no impulse needed.

The Normal Impulse and Restitution.

When two objects collide, momentum is conserved. The impulse J (a force integrated over a tiny time, units of kg m/s) is applied in the direction of the contact normal: to A and to B.

The coefficient of restitution e captures how bouncy the contact is. It's defined by:

A perfectly elastic collision has (full bounce, no energy lost). A perfectly inelastic collision has (the components of velocity along the normal equalize, objects don't bounce). Real materials live somewhere in between: hard steel on hard steel is around 0.7, a rubber ball on wood around 0.6, a sandbag on concrete near 0.

To derive the impulse magnitude, apply Newton's second law in impulse form. After applying impulse to A:

(and the negatives of those to B). Substitute into the restitution condition and solve for J:

The denominator is the effective inverse mass at the contact. In the denominator's last two terms, the rotational inertia I resists angular acceleration. A body with a large moment of inertia (heavy flywheel) barely spins from an off center hit; a body with a tiny moment of inertia (thin rod struck at the tip) spins readily. This is why a bat striking a ball at different points feels different, same impact force, different angular response.

In 2D the rotational inertia terms simplify nicely. Defining (the scalar cross product in 2D):

For a static body (ground, wall), set and. It never accelerates from the impulse. For a kinematic body (moving platform), you can give it a velocity that contributes to v rel but still zero inv m.

Apply the impulse:

Clamp J ≥ 0. If the computed J is negative it would pull the objects together, that's wrong, so clamp it. This corresponds to the physical fact that contact forces are compressive (push only, not pull).

Friction: The Tangential Impulse.

After computing the normal impulse, compute a tangential impulse for friction. The tangent direction t is the component of the relative velocity perpendicular to the normal:

If v t is essentially zero there's no sliding, skip friction. Otherwise, compute the friction impulse magnitude assuming kinetic friction (Coulomb's law):

The effective inv mass tangential is computed the same way as the normal one but using t instead of n.

Now apply Coulomb's law. The kinetic friction force magnitude is. Clamp:

This clamp is doing two things. The limit says that friction can't push a slowly sliding object faster than stopping it, it can at most bring the sliding speed to zero. The symmetric clamp handles both sliding directions.

For static friction, if the object is nearly stopped ( v t below a threshold), try applying a friction impulse that exactly kills the tangential velocity:

If, you're within the static friction cone, apply it fully (the object sticks). Otherwise, fall back to kinetic friction. In practice many engines use for simplicity; the distinction mainly matters for careful stacking simulations.

Apply the tangential impulse the same way as the normal one, in the t direction.

Moments of Inertia: A Brief Aside.

You don't need to derive I from scratch every frame. For common shapes:
Solid circle/disk of mass m, radius r:
Solid rectangle of mass m, half widths a, b:
Hollow circle (ring):
Point mass: (never spin from contact, but also skip rotational terms to avoid divide by zero)

If you don't want rotation at all (top down game with sliding boxes), set inv I = 0. The angular response terms vanish and you have a pure translational solver.

Positional Correction: Baumgarte Stabilization.

Even a perfect velocity solver can't fix penetration that's already there. And because integration is approximate, a little penetration accumulates every frame even in stacking scenarios. Without correction, objects slowly sink through floors over time.

The naive fix, project objects apart along the normal by the full penetration depth every frame, causes jitter because the velocity you just set re creates some penetration each step, and the correction overcorrects.

Baumgarte stabilization bleeds the correction out gradually:

Two tuning knobs:
Slop (typically 0.005, 0.02 units): a small allowed penetration that you don't correct. Without slop, the correction fires every frame even for perfectly resting contacts, producing a constant jitter.
Baumgarte factor (typically 0.1, 0.3): fraction of the error you correct each frame. 0.2 means you remove 20% of the remaining penetration per frame, converging exponentially.

Alternative: pseudo velocity / split impulse correction, instead of moving positions directly, inject a correction velocity that only affects positions this frame and doesn't pollute the main velocity. This avoids the energy injection that Baumgarte can cause (where aggressive correction adds kinetic energy). Box2D uses split impulses for its positional correction and Baumgarte style correction as a fallback. For a simple solver, Baumgarte is fine to start.

Resting Contact and Jitter.

A box sitting on a floor is in permanent contact. Every frame the floor "detects" a collision and applies an impulse to stop the box from sinking. If done naively:
Frame 1: box has tiny downward velocity from gravity. Normal impulse applied, velocity reversed slightly upward. Box rises.
Frame 2: box falls back, penetrates slightly. Correction pushes it up.
Repeat: the box bounces microscopically forever.

The fixes:
Restitution threshold: if is below a small threshold (say 1.0 m/s), treat for this contact. No bounce for slow moving contacts. This turns resting collision into an inelastic one so the box doesn't get kicked upward.
Slop: don't correct tiny penetrations. Gravity will keep the box pressed down; you don't need to push it up.
Velocity bias for penetration: instead of correcting position directly in the velocity pass, add a small target closing velocity  to the impulse calculation. The solver naturally drives the contact toward that bias velocity.

Why One Pass Isn't Enough: Sequential Impulse Solvers.

A single contact between two free floating bodies can be resolved in one pass. But a chain of contacts, a stack of four boxes, for example, is coupled. Resolving the bottom contact perturbs the velocities involved in the second contact, which changes what the third contact needs, and so on. If you process each contact once in a fixed order, you'll get inconsistency: the top of the stack might pass through the box beneath it because the bottom impulse wasn't yet propagated up.

Sequential impulse (SI) solving addresses this by iterating the impulse pass multiple times (typically 5, 20 iterations per frame). Each pass re reads the current velocities (including any changes from other contacts) and computes a correction. After enough iterations the system converges: all contacts are satisfied simultaneously to within numerical tolerance.

The number of iterations is a quality/performance knob. Fewer iterations = cheaper but stiffer stacks might wobble. More iterations = more stable but costs CPU. Most 2D game physics engines use 8, 10 iterations. Bullet Physics and similar 3D engines use 10 iterations by default.

Warm Starting.

Cold starting the solver from zero every frame wastes the iterations solving the same contacts that were solved last frame. Warm starting caches the accumulated impulse from the previous frame for each contact and applies it immediately at the start of this frame's solver pass. The iterations then only need to compute the small delta.

This is why contact caches (contact IDs, persistent manifolds) matter. The engine matches "this contact is the same box and floor pair as last frame" and retrieves the cached impulse. For a stack of eight boxes, warm starting can reduce the needed iterations from 20 down to 3, 4 for resting contacts with no significant perturbation.

Implementation sketch:

At the start of each solve, apply and immediately. Then the iterative pass accumulates deltas. At the end, store the updated accumulated impulses for next frame.

One subtlety: accumulated impulses must be clamped even during warm start, and. The clamped delta approach ("apply delta, then clamp total, compute actual delta applied") keeps the accumulated value within bounds each iteration.

The Workflow (copy this).

Use this checklist each time you implement or debug a contact resolution step:
Gather the manifold from your SAT/GJK detector: normal n, penetration depth d, contact point(s). Confirm n points from B toward A.
Compute contact arms.
Compute relative velocity at contact.
Check closing speed. If, skip, objects already separating.
Precompute effective inverse mass for the normal direction.
Apply restitution threshold: if (tune this), use.
Compute and clamp normal impulse J. Apply to both bodies (velocities and angular velocities).
Compute relative velocity again (post normal impulse) or reuse pre impulse velocity for friction (both are defensible; pre impulse is common).
Compute tangential direction from v rel. If sliding speed is negligible, skip friction.
Compute tangential impulse, clamp to Coulomb cone. Apply.
Positional correction (after all velocity impulses): compute Baumgarte correction. Apply to positions directly. Only correct if.
Iterate steps 3, 11 (not 11 in most formulations, position correction is done once after all velocity iterations) for n iterations passes.
Warm start next frame: store accumulated impulses indexed by contact ID.

Produce the Artifact.

Your goal: a small simulation, even just a canvas demo or a headless test, where:
Two or more boxes or circles are stacked vertically.
A bouncy object (ball, e = 0.7) is dropped onto the stack.
The ball bounces off the top box, the top box slides off the one below, everything eventually comes to rest.
You can tune e, mu k, slop, and iterations at runtime.

Minimal pseudocode skeleton.

Self check list.

Run the simulation and verify:
Ball drops and bounces, visible bounce height decreases each bounce (energy is lost per e).
Ball at rest, eventually settles with zero bounce (restitution threshold kicking in).
Sloped surface, boxes slide at a realistic angle, not immediately and not never.
High mu test, object on slope doesn't slide at all below the static limit.
Stack stability, four boxes stacked, no perturbation: they sit still over 10 seconds without sinking or exploding.
Iteration effect, drop to 1 iteration: the stack should wobble or collapse. At 10 it should be stable.
Warm start effect, log the number of non converged contacts each frame. With warm start, resting contacts should converge in 1, 2 iterations.

Pitfalls.

1. Applying the full closing velocity instead of the velocity delta

Calculating and applying it every iteration is correct only if v n is the current velocity (re read each iteration). If you cache v n from before the loop and re apply the full impulse on every iteration, you'll send objects flying.

Fix: Read v n fresh from current body velocities each iteration. Use the clamped accumulation pattern, compute the delta against the cached accumulated value so each iteration only applies the remaining correction, not the whole thing again.

2. Forgetting to clamp the normal impulse to non negative

Without clamping, when the bodies separate (v n 0) and the iterative pass runs anyway, the computed J can be negative, pulling the bodies back together. Stacks explode randomly.

Fix: Always clamp. Apply only the delta  as the actual impulse this iteration.

3. Coulomb cone radius using the raw J of this iteration instead of accumulated

Friction limit is. If you use the just computed delta J instead of the accumulated normal impulse, the friction limit will be too small early in the iteration sequence, causing sliding even on high friction surfaces.

Fix: Use c.acc n (the accumulated total) for the cone limit, not the current iteration's delta.

4. Applying Baumgarte inside the velocity iteration loop

If you correct positions inside the iteration loop, you disturb penetration depth mid solve, causing the loop to chase a moving target and either diverge or produce tunneling.

Fix: Positional correction runs once, after all velocity iterations are complete.

5. Restitution applied to slow resting contacts

Even with perfect slop, a box sitting on the floor has a tiny downward velocity from gravity each frame. If, the solver applies a tiny upward impulse every frame, enough for micro jitter.

Fix: Restitution threshold. Common threshold: 1, 2 m/s (in game units). Tune to your gravity and scale.

6. Warm start with stale contact IDs

If contact IDs aren't properly matched frame to frame (e.g., after reordering or adding/removing bodies), warm start applies the wrong cached impulse, causing sudden velocity spikes.

Fix: Use a persistent manifold keyed on the pair of body IDs (and optionally feature IDs for polytopes). Invalidate cached impulses when the pair hasn't been in contact this frame.

7. Using a single contact point for a box on floor contact

Boxes resting flat on a floor have two contact points (the two bottom corners). Using only one causes the box to tip, one contact gets all the impulse and the torque isn't balanced.

Fix: Generate both contact points from the SAT manifold clipping (covered in L07's edge edge clipping). Sum the impulses for both contacts. This is what makes box stacking stable.

8. Skipping angular terms for non circular shapes

If you only apply to velocity and forget, off center hits won't spin the body. Boxes struck at a corner will slide without rotating, looks immediately wrong.

Fix: Always include the angular impulse term. For bodies you explicitly don't want to rotate (fixed orientation crates in a top down game), set intentionally.

9. Slop too large

Setting slop to 0.1 in a simulation where your boxes are 1.0 units wide means 10% overlap is tolerated, boxes will visibly intersect at rest.

Fix: Slop should be a fraction of your typical collision geometry size, not a fixed constant. Start at 0.5, 1% of the smallest body's size.

10. Not separating static friction and kinetic friction decisions

Using kinetic friction for a nearly stopped object means it never fully stops, friction reduces sliding speed but kinetic friction can't set it to exactly zero. The object creeps forever.

Fix: When, try applying the exact stopping impulse and check if it falls within the static cone. If yes, apply it fully. This lets objects truly come to rest.

Terms Used.
Contact manifold: the full description of a contact, normal direction, penetration depth, and contact point(s).
Contact normal (n): unit vector pointing from body B toward body A (the direction the resolution pushes A away).
Penetration depth (d): how far the shapes overlap along the contact normal.
Contact arm (r A, r B): vector from a body's center of mass to the contact point. Used in angular impulse calculations.
Relative velocity at contact: the velocity of the contact point on body A minus the velocity of the contact point on body B, accounting for rotation.
Closing speed (v n): the component of relative velocity along the contact normal. Negative means approaching.
Impulse (J): a change in momentum delivered instantaneously. Units: kg m/s. Equivalent to a force applied for an infinitesimally short time. Applied as.
Coefficient of restitution (e): ratio of post collision to pre collision closing speed along the normal. Range 0, 1. 0 = no bounce, 1 = perfectly elastic.
Effective inverse mass (at contact): the combined resistance of both bodies to acceleration at the contact point, including rotational contributions. Appears in the denominator of the impulse formula.
Moment of inertia (I): rotational equivalent of mass. Resists angular acceleration. Depends on mass distribution and shape.
Inverse mass: used instead of mass directly so static bodies (inv m = 0) naturally have infinite mass without special casing.
Coefficient of kinetic friction (mu k): ratio of tangential friction force to normal force during sliding. Typically 0.1, 0.8.
Coefficient of static friction (mu s): same ratio, but for the maximum friction before sliding begins. Usually slightly larger than mu k.
Coulomb friction cone: the constraint that the friction impulse magnitude cannot exceed. Named after Charles Augustin de Coulomb.
Tangent direction (t): unit vector perpendicular to the contact normal, pointing in the direction of relative sliding.
Baumgarte stabilization: a positional correction technique that adds a small corrective velocity bias proportional to penetration depth, bleeding the overlap out over several frames.
Slop (allowed penetration): a small tolerance below which penetration is not corrected, preventing constant micro jitter on resting contacts.
Restitution threshold: a minimum closing speed below which restitution is treated as zero, preventing micro bouncing on resting contacts.
Sequential impulse (SI) solver: an iterative constraint solver that processes each contact constraint in sequence, multiple times per frame, until all contacts are mutually satisfied.
Iteration count: how many times the SI solver loops through all contacts per frame. More iterations = more stable, more CPU cost.
Warm starting: initializing the solver's accumulated impulses from the previous frame's solution, reducing the number of iterations needed to converge.
Accumulated impulse: the running total of impulse applied to a contact over all iterations this frame. Used for clamping and warm starting.
Persistent manifold: a data structure that tracks a contact between the same pair of bodies across multiple frames, enabling warm starting and stable manifold behavior.
Static body: a body with and. Receives no velocity change from impulses. Used for ground, walls.
Kinematic body: like a static body (inv m = 0) but with a user controlled velocity that contributes to relative velocity calculations. Used for moving platforms.
Split impulse: an alternative to Baumgarte where positional correction is applied as a separate "pseudo velocity" that doesn't affect kinetic energy, only positions.
Resting contact: a contact where the bodies are touching but not meaningfully separating, gravity keeps them together. Requires special handling to avoid jitter.
Contact cache: storage of contact data (accumulated impulses, contact point features) indexed by body pair ID, used for warm starting.

Going Deeper.

Before moving to L09, practice these things:
Tune the parameters: Take your stack demo and deliberately break it, set iterations to 1, slop to 0, baumgarte to 1.0, then bring it back from chaos by adjusting each knob individually. Understanding why each parameter breaks the simulation is worth more than reading about it.
Add an angular impulse visualization: Draw the spin rate as a dial on each body. Drop a circle onto a flat surface off center and watch it spin. Then check: does it satisfy the impulse math? Compute the expected omega manually and compare.
Implement persistent manifolds: Take your current solver that generates a fresh contact manifold each frame and add a cache that matches contacts across frames by body pair. Observe the stability improvement on a 5 box stack.
Experiment with friction anisotropy: Set mu k very high and a box on a slope. It should stick even on a steep slope. Then set it low and watch it slide even on a gentle slope. Try ice  vs rubber on concrete.
Study Box2D's b2ContactSolver.cpp (open source): it's the clearest reference implementation of sequential impulse with warm starting, split impulse correction, and all the edge cases. Read it after doing your own first, not before, otherwise it's overwhelming.
Read Erin Catto's GDC slides: Catto's presentations "Iterative Dynamics with Temporal Coherence" (GDC 2005) and "Understanding Constraints" (GDC 2014) are the primary sources for the approach taught in this lesson. They are freely available and concise.

Everything in this lesson, the bounce formula, the friction cone, the Baumgarte trick, the iteration loop, is the beating heart of what every major game physics engine does internally. Unity's PhysX integration, Godot's Jolt backend, and Box2D itself are all doing this same loop, tuned for their specific performance and stability targets.

In L09, Character Controllers, Rigid Bodies, and Engine vs Custom, we zoom out from the constraint level to the system level: how do you build a character that climbs stairs and slides down slopes using these same primitives, when do you use a physics engine's built in rigid body versus rolling your own, and what are the real tradeoffs between box2D, Jolt, and PhysX for different game genres? The foundation you've built here, manifolds, impulses, iteration, is exactly what you need to read an engine's documentation and know which knobs actually matter.


Part 13. Character Controllers Vs Rigid Bodies.

L09, Kinematic Controllers, Collide and Slide, and Choosing Engine Physics vs Rolling Your Own.
The dirty secret of game movement: almost no video game character actually obeys the laws of physics, and that's exactly why they feel good.

Tier: Expert Lesson handle: Build a collide and slide kinematic character controller that walks into walls without sticking, climbs slopes up to a limit, steps over small ledges, and snaps to the ground, and write a short, defensible rule for when you'd reach for engine physics instead of custom code.

Intuition.

Imagine two very different ways to move a shopping cart through a supermarket.

The first way: you release the cart at the top of an aisle, and it rolls wherever physics takes it, bumping off shelves, spinning when it clips a corner, picking up speed on the slope near the dairy section, careening into a display of soup cans. This is a rigid body. It is subject to forces, angular momentum, friction coefficients, and restitution. The cart does what the math says. It is often spectacular and occasionally catastrophic.

The second way: you grip the cart firmly, push it exactly where you intend, steer around obstacles, and if you hit a shelf, you slide along it rather than bouncing off wildly. You decide how fast it goes. You decide when it stops. You are a kinematic character controller. You fake the physics just enough to feel believable, but you are fundamentally in control.

Almost every platformer, shooter, and action game in history uses the second approach for player movement. Mario doesn't actually obey Newtonian friction, he decelerates at a rate tuned to feel satisfying. Master Chief doesn't bounce when he walks into a wall, he just stops lateral movement while keeping forward momentum. Kratos doesn't tip over when hit by a small pebble, his capsule slides through it cleanly.

The reason for this is simple: real physics is unpredictable, and games need predictable, responsive, tunable movement. A rigid body player can get knocked sideways by debris, can tip over, can clip through the floor at high speeds, can jitter when resting on geometry. Any one of those makes a game feel broken. A kinematic controller sidesteps these problems by treating the player as a query machine rather than a physics object: "here is where I want to go, what geometry is in the way?"

This lesson teaches you the theory and practice of kinematic character controllers. By the end, you'll understand collide and slide from first principles, know which engine features correspond to which implementation choices, and have a clear framework for deciding when to trust a mature physics library versus when to write your own.

What's Actually Happening.

Dynamic Rigid Bodies vs Kinematic Bodies: The Core Distinction.

In a physics simulation, every simulated object has a simulation type. The mainstream types are:
Dynamic (or "full physics"): The solver applies forces and torques, integrates velocity, resolves collisions by computing impulses, and moves the object. The object can be pushed, can spin, can fall over. You influence it with forces and impulses, not by setting its position directly.
Kinematic: The object exists in the physics world and generates collision contacts with dynamic objects, but it is not subject to forces from the solver. You move it by setting its velocity or position directly each frame. The physics engine still reports what it would hit, but it doesn't decide where the object goes.
Static: Never moves. Used for level geometry.

The key insight is that a kinematic body is an authority over its own position. It says "I am going here" and the world responds. A dynamic body is a participant, it makes requests through forces, and the solver arbitrates. This distinction is the entire reason kinematic controllers feel better for player movement: you are never at the mercy of a solver that might decide a staircase edge should bounce you backward.

But this means you have to implement collision response yourself. The solver won't push you out of walls. It won't smooth your path around corners. You have to query the world, find what's in the way, and navigate around it. That algorithm is called collide and slide.

Collide and Slide: The Algorithm.

Collide and slide is the kinematic controller's answer to "how do I move through space without clipping through geometry?"

Here is the core loop in plain English:
You have a desired velocity for this frame. This is a vector, a direction and a magnitude.
Cast your collider along that vector (a "shapecast" or "swept test"). Find the first thing you would hit.
If nothing is hit, move there. Done.
If something is hit, move to just before the impact point (stopping a small epsilon before contact to avoid numerical overlap).
Now you still have some displacement left, the part you didn't travel yet. Project this remaining displacement onto the surface you just hit. Specifically, remove the component that points into the surface. This is the "slide" part, you redirect your leftover motion to run along the wall.
Repeat from step 2 with the new remaining displacement. Iterate up to some fixed maximum (usually 3, 5 iterations) to prevent infinite loops in concave corners.

Why does step 5 work? Because the component of your velocity pointing into the surface is the part that would cause interpenetration. Removing it leaves only the tangential component, the part that slides along the surface. If you walk at a 45 degree angle into a wall and the wall faces you head on, you'll redirect to move along the wall at a 45 degree angle. If you walk directly into a wall, all your velocity is removed and you stop. If you walk nearly parallel to a wall, almost all velocity is preserved and you glide along it.

The epsilon gap matters. Moving exactly to the contact point means your next shapecast starts from a position already touching geometry, which creates degenerate contacts. Always move to to maintain a small separation. A value around in world units works for most games.

Iteration limit matters. In a concave corner (think: walking into the inside corner where two walls meet), each iteration generates a new surface normal, and the projections can chase each other in circles. After 3, 5 iterations, discard any remaining displacement. Players almost never notice, because the remaining displacement after multiple bounces is tiny.

Here is collide and slide in pseudocode:

Each iteration shortens the remaining displacement until it is exhausted or the loop hits its cap.

This is the skeleton. The rest of a character controller is all the special cases you add on top.

Swept Tests: Why Raycasts Aren't Enough.

You might wonder: why not just cast a ray and stop there? The problem is tunneling, at high speeds, a point can pass completely through thin geometry in a single frame because the ray starts on one side and ends on the other without hitting anything.

A ray only checks your exact center or a single point. But your character has volume. A capsule or box can partially overlap geometry even when the center is fine. The solution is a shapecast (also called a sweep test): you move the entire collider shape along a vector and find the first position where it would contact geometry.

Shapecasts are more expensive than raycasts, but they are essential for correctness. A capsule shapecast for a character controller is very well optimized in mature physics libraries, it's a standard operation. For most game characters, the runtime cost is negligible.

The capsule is almost universally preferred over a box for character colliders. A rounded bottom lets the character slide onto surfaces without catching on sharp edges. A rounded top lets the character squeeze under slightly too short overhangs. The constant radius profile makes the shapecast math well conditioned and fast. The main exception is when you specifically need a box (blocky robots, vehicles) but even then many studios use capsule approximations.

Slope Limits.

Not every surface should be walkable. A 15 degree ramp is fine. A 70 degree cliff face should not register as "ground", the player should slide off or be stopped at the base.

Slope limiting works by examining the normal of any surface the character contacts from below:

is the cosine of the angle between the surface and horizontal. If your slope limit is 45 degrees. Any surface whose normal has an upward component of at least 0.707 is walkable.

When the player tries to move onto a non walkable slope, you have two main choices:
Block them: treat the slope like a wall. Collide and slide will naturally redirect them along the slope's surface plane, but only horizontally, they won't climb it.
Slide them: apply a downhill force or velocity component along unwalkable slopes, so the player slides down rather than standing still against a cliff face.

The "slide" behavior is more physically plausible and usually preferred in modern action games. You detect the steep slope contact, compute the downhill direction along that slope's surface, and add velocity in that direction.

Step Offset: Climbing Low Obstacles.

Stairs and small ledges create a problem for collide and slide. If the player walks toward a 15 cm step, the bottom of their capsule hits the vertical face of the step and the collide and slide algorithm pushes them sideways or backward. They can't climb it, even though it's trivially navigable.

The traditional solution is a step offset or step height: a distance below which the controller treats vertical barriers as if they don't exist for horizontal movement, instead lifting the character up and over them.

The implementation is a two phase movement:
Before horizontal movement, cast a short ray or sphere downward from the character's feet. This establishes current floor contact.
Move the character horizontally (with collide and slide).
After horizontal movement, cast downward again by. If you find ground within that range, move the character down onto it.

For climbing steps specifically, you can probe the step's top surface: cast a ray from slightly ahead of the character at the step's "step offset height", pointing downward. If that ray hits something walkable at the right elevation, warp the character upward to that surface before the horizontal sweep. This two step probe then lift is what Godot's move and slide and Unity's CharacterController implement internally.

A typical step offset is 30, 50 cm for a human sized character. Above that threshold, the geometry should be treated as a wall.

Ground Snapping and Coyote Time.

When a character walks over the peak of a hill, the math says their trajectory should carry them momentarily off the ground as they tip over the edge. Physically correct, but it looks like the character is floating or bouncing. The fix is ground snapping: if the character was on the ground last frame, probe downward by a short distance (snapDistance, maybe 20, 30 cm) and if you find ground, move the character to it rather than leaving them airborne.

Ground snapping applies only when:
The character was grounded on the previous frame
The character has no upward velocity (they're not jumping)
The ground found is within the snap distance and has a walkable slope

Without these guards, ground snapping will fight with your jump code and the character will snap back down when they jump off a ledge.

Coyote time is a related feel hack, famous from the Coyote and Road Runner cartoons where the coyote runs off a cliff and takes a moment to realize it. In game terms: after the player walks off an edge, give them a small grace window (typically 100, 200 ms) during which they can still trigger a jump as if they were grounded. This feels dramatically more responsive because players press jump slightly late all the time.

Neither ground snapping nor coyote time is physically correct. Both make games feel significantly better. The lesson is that the gap between "physically correct" and "feels good" is wide, and closing that gap is the actual craft of character controller work.

Triggers and Sensors vs Solid Colliders.

Not everything in the physics world should stop the player. Pickup items, damage zones, water volumes, and conversation triggers all need to detect overlap without generating a blocking response.

Physics engines handle this with trigger volumes (Unity/Unreal terminology) or sensors (Box2D, Jolt, Bullet terminology). A trigger is a collider with its physical response disabled, it generates overlap events (enter/stay/exit) but applies no forces or constraints. The character passes through it, and the game receives a callback to run its logic.

For a kinematic character controller, you typically do your own overlap queries after movement is complete: query the physics world for any trigger volumes intersecting your final bounding shape and process the results. This is simpler and more predictable than relying on automatic callbacks, because you control when the query runs and can correlate it directly with this frame's position.

Solid colliders are everything else: walls, floors, ceilings, platforms, destructible geometry. They participate in your shapecast chain and stop the character.

A subtle gotcha: moving platforms. A platform with a kinematic body that moves underneath the player doesn't push the player, kinematic bodies don't exert forces on other kinematic bodies by default in most engines. You have to handle this explicitly by detecting when the player is standing on a moving platform and adding the platform's velocity to the player's velocity before your movement step. Unity's CharacterController doesn't do this for you, famously. Godot's move and slide (v4) provides get platform velocity to make it easier, but you still have to apply it.

Using Mature Engine Physics: When to Trust the Library.

Building a full featured character controller from scratch takes weeks and is full of edge cases. The mainstream physics libraries, Box2D (2D), PhysX (NVIDIA, used in Unity and Unreal), Bullet, and Jolt Physics (open source, modern, gaining fast adoption in Godot 4 and custom engines), have invested enormous effort into robust, fast, well tested implementations.

Unity's CharacterController is a built in kinematic capsule with Move and a configurable slope limit, step offset, skin width, and automatic grounded detection. It runs in PhysX's kinematic mode. The shapecast and depenetration logic is mature. You write the velocity logic; Unity handles the geometry queries.

Unreal Engine provides both UCharacterMovementComponent (a high level kinematic controller with networking, full movement mode state machine, wall walking, and root motion) and the ability to write a custom UPawnMovementComponent. The built in component is enormous, many thousands of lines, and covers edge cases you'd never think of, including replication lag compensation and predictive movement correction for multiplayer.

Godot 4 has CharacterBody2D / CharacterBody3D with move and slide built in. The implementation is in C++ (GDExtension level), performs multiple iterations of swept movement, and exposes get floor normal, is on floor, is on wall, and get platform velocity. It's a well designed mid level abstraction: you control velocity, the engine handles the geometry.

Box2D (for 2D) doesn't have a built in character controller, but its (added in Box2D v3) and existing give you all the primitives you need. The Catto era blog posts on platformer physics are still canonical reading for this.

Jolt Physics has a CharacterVirtual class (as opposed to Character, which is dynamic). CharacterVirtual is fully kinematic, no rigid body in the simulation, just shapecast queries, and supports customizable slope handling, step climbing, and ground detection. This is the approach Godot 4 uses internally for its character body implementation.

Bullet has btKinematicCharacterController, which works but is widely regarded as having quirky behavior on slopes and ramps. Many studios using Bullet roll their own controller on top of Bullet's collision queries.

Custom vs Engine: The Honest Tradeoff.

The rule of thumb at expert level: use the engine's controller if your movement fits its model, and reach for custom code when the engine's abstractions fight your design. Running up walls, grappling hooks that swing you on a rope, swimming physics, magnet boots on arbitrary surfaces, these are cases where trying to coerce a standard character controller produces more pain than writing targeted shapecast code from scratch.

Custom isn't necessarily more correct. It is more work, and that work surfaces in edge cases. The first time your custom controller clips through a thin door at a high framerate (because you forgot to subdivide the movement for fast speeds), or jitters forever in an inside corner (because you forgot the iteration limit), or lets the player ride inside moving geometry (because you didn't handle the platform velocity offset), you'll understand why mature libraries are mature.

The Workflow (copy this).

Here is the systematic workflow for building a kinematic character controller from scratch (or auditing an existing one):

Phase 1: Establish the Collider
Choose a capsule collider sized to your character. Radius should be narrow enough to fit through intended corridors; height should be the character's standing height. Add a small skinWidth (2, 5% of radius), this is an inner shell kept clear of geometry to prevent numerical contact jitter.
Place the capsule origin at the character's feet (some engines center it; adjust accordingly). Consistent foot origin makes floor detection math trivial.
Test the collider in your scene. Stand it in narrow passages, doorways, and corners. Make sure it fits everywhere the character should go.

Phase 2: Implement Bare Collide and Slide
Write the core loop: shapecast along desired displacement, move to, project remaining displacement onto the contact normal, repeat up to 4 iterations.
Test: walk into a flat wall. The character should stop. Walk at 45 degrees to a wall. The character should slide along it.
Test: walk into a corner. The character should stop (both normals cancel the motion). Confirm it doesn't jitter.

Phase 3: Add Vertical Movement and Gravity
Separate horizontal and vertical velocity. Apply gravity to vertical velocity every frame.
Run collide and slide with the combined velocity vector.
Detect floor contact: if the character is in contact with a surface whose normal satisfies the slope limit, mark and zero vertVelocity. Otherwise, gravity accumulates.
Test: drop the character from height onto a flat floor. It should land cleanly. Drop it onto a slope. It should land and slide down if the slope is steep.

Phase 4: Slope Limiting
For each surface contact in your slide loop, test.
Unwalkable surfaces: treat as walls for horizontal movement (don't project upward), optionally add a downhill slide velocity.
Test: place a steep ramp. The character should not be able to climb it. Place a gentle ramp. The character should walk up it smoothly.

Phase 5: Step Offset
Before the main collide and slide pass, probe downward from stepHeight above the character's current feet position in the direction of movement. If you find a walkable surface within stepHeight, elevate the character to that surface before running the main pass.
After the main pass, probe downward by. Snap to any walkable surface found.
Test: walk toward a step half the stepHeight. The character should climb it smoothly. Walk toward a wall taller than stepHeight. The character should stop.

Phase 6: Ground Snapping and Jump
Implement ground snapping: if isGrounded last frame and, cast down by snapDistance and stick to ground if found.
Implement jump: set, clear isGrounded. Disable ground snapping for the first few frames of a jump to prevent immediate re snap.
Implement coyote time: track timeSinceLastGrounded. Allow jumping if.
Test: walk off an edge. The character should snap over gentle terrain but fall off sharp drops. Jump from the edge slightly late. It should still work during the coyote window.

Phase 7: Moving Platforms
In your floor contact detection, if the floor surface belongs to a moving kinematic body, record its velocity as platformVelocity.
Add platformVelocity to your character's displacement each frame while grounded on a moving platform.
When the character leaves the platform (not grounded), preserve the platform's velocity as an initial velocity boost (optional but feels good for launch pads).
Test: place a simple horizontal sliding platform. The character should ride it without slipping backward.

Phase 8: Audit and Polish
Fast movement test: set velocity very high (10x normal). Confirm no tunneling through thin walls.
Jitter test: walk into concave corners and hold the stick. Confirm no jitter or infinite oscillation.
Slope edge test: walk along the transition between walkable and unwalkable slope. Confirm smooth behavior.
Document your constants (stepHeight, snapDistance, slopeLimit, coyoteTime, maxIterations) in one place with units.

Produce the Artifact.

The lesson handle requires you to produce two things: a working collide and slide controller meeting specific requirements, and a written decision rule for engine vs custom physics. Here is how to self check both.

Part A: The Controller.

Stand up a minimal scene in your engine of choice (Unity, Godot, Unreal, a custom engine, even a 2D canvas with a physics library). Your controller must pass these tests:

Test 1, Wall without sticking. Walk the character directly into a flat wall. Hold the input. The character must stop and not jitter, oscillate, or slowly creep through. Walk at 30 degrees to the wall. The character must slide along the wall at roughly 30 degrees. This confirms collide and slide is working.

Test 2, Slope climbing. Build a ramp at 30 degrees. Set. Walk up the ramp. The character must climb it. Build a ramp at 60 degrees. The character must not be able to climb it, it should treat the steep ramp as a wall, and if you've implemented downhill sliding, should slide down.

Test 3, Step offset. Place a box obstacle one third the step height tall and one slightly taller than the step height. Walk into both. The character must step over the short one smoothly and be blocked by the tall one.

Test 4, Ground snapping. Build a rounded hill. Walk the character over the peak at walking speed. The character should not leave the ground. Build a sharp cliff edge. Walk off it. The character should fall naturally (snapping shouldn't catch on an edge that's genuinely a drop).

Test 5, Coyote time. Walk the character off an edge, wait about 150 ms (longer than your coyote window), then press jump. You should not jump. Walk off an edge and immediately press jump within the window. You should jump. (Implement a simple coyote timer with a visible debug readout to verify.)

If all five tests pass, your controller is correct at the basic level. Real production controllers have dozens more cases, but these five cover the structural requirements.

Part B: The Decision Rule.

Write a single paragraph, your rule for when to use engine physics vs custom. Here is an example of the kind of reasoning you should be able to articulate:
"I use the engine's character controller (Unity CharacterController, Godot CharacterBody3D, Unreal CharacterMovementComponent) when my movement needs are covered by: walk, run, jump, slope limit, step climbing, and simple platform riding. I write custom collide and slide when any of the following are true: the character needs to move on non standard surfaces (walls, ceilings, arbitrary meshes), the movement logic is too intertwined with game mechanics to separate cleanly from the physics callback layer, the engine's controller is fighting my design more than helping it, or I need deterministic behavior for lockstep networking that the engine layer can't guarantee. In all cases I prefer to build on top of the engine's shapecast/sweep primitives rather than writing my own broad phase collision detection, that layer is expensive to get right and engine implementations are battle tested."

Your rule should state the threshold clearly, name specific conditions on each side, and show that you've considered the cost of custom work. It doesn't have to match this example, it should match your actual judgment, informed by this lesson.

Pitfalls.

1. Forgetting the separation epsilon on the move.
Moving all the way to (the exact contact point) means the next shapecast begins at a position touching geometry. Degenerate contacts cause NaN normals, missed collisions, and jitter.
Fix: Always move to (try in world units) and ensure your skinWidth also contributes a persistent gap.

2. No iteration limit on the slide loop.
In a concave corner, each slide iteration creates a new contact, and the remaining displacement can chase normals in circles forever, causing a frame hitch or hang.
Fix: Cap iterations at 3, 5. The remaining displacement after that many bounces is typically sub millimeter and safe to discard.

3. Ground snapping fighting the jump.
The player jumps; ground snapping immediately detects the floor beneath them and snaps them back. The jump appears not to work.
Fix: Disable ground snapping for 2, 3 frames after a jump begins (use a jumpBufferTimer). Also only snap when.

4. Step offset lifting the character into ceilings.
The step probe detects a ledge above and lifts the character upward, into a ceiling, causing an immediate contact above.
Fix: Before completing the step lift, shapecast upward by the step delta to confirm no ceiling blocks the ascent. If blocked, abort the step lift.

5. Moving platforms that don't move the player.
Kinematic bodies don't push other kinematics in most physics engines. The player stands on a moving platform and stays in world space while the platform slides out from under them.
Fix: When grounded, check if the floor surface belongs to a moving kinematic body. Record its velocity and add it to the character's displacement before the movement pass.

6. Slope limit using the wrong reference vector.
Testing the slope against a global Y axis works fine for a flat world. In a game with tilted surfaces (caves, planets, arbitrary gravity), the "up" axis needs to match your gravity direction.
Fix: Use the gravity vector's negation as the "up" reference for all slope calculations. For arbitrary gravity games, this is the direction your character considers "down."

7. Tunneling at high speeds.
At very high velocities, the character moves far enough in one frame that the shapecast's start to end vector skips past thin geometry entirely.
Fix: Subdivide the movement: if the desired displacement exceeds some threshold (e.g., the collider's radius), split it into multiple sub steps of safer size, running collide and slide on each.

8. Treating a trigger as a solid collider.
A pickup item or damage zone accidentally has its solid collision enabled, causing the character to bump into invisible geometry or be blocked mid air.
Fix: Explicitly tag all trigger volumes in your engine's collision layer/filter system so your shapecast query excludes them. Do a separate overlap query for triggers after movement is complete.

9. Capsule origin ambiguity.
Some engines center the capsule at the transform origin; others use the feet. Mixing up this assumption causes step detection, snapping, and jump calculations to be offset by half the character height.
Fix: Document your capsule convention ( or ) and use a single helper function (getFeetPosition, getCenterPosition) everywhere rather than manually offsetting in different places.

10. Not testing edge transitions between walkable and unwalkable slopes.
The boundary between a 40 degree and a 50 degree slope (when your limit is 45) is a common source of jitter, the character repeatedly detects walkable ground, steps up slightly, detects unwalkable slope, slides down, and oscillates.
Fix: Add a small hysteresis band around the slope limit (e.g., use 42 degrees to become grounded, 48 degrees to become ungrounded). This stabilizes the transition.

Terms Used.
Dynamic rigid body: A physics object fully governed by the solver. Forces and impulses move it; collisions generate automatic response.
Kinematic body: A physics object that moves by explicit velocity or position assignment. Participates in collision detection but is not moved by solver forces.
Static body / static collider: A physics object that never moves. Used for level geometry. No integration step needed.
Collide and slide: A character movement algorithm that repeatedly shapecasts in the desired direction, stops at contacts, and projects the remaining displacement onto the contact surface to redirect motion.
Shapecast / sweep test: Moving an entire collision shape along a vector and finding the first geometric contact. More expensive than a raycast but essential for volumetric characters.
Tunneling: The failure mode where a fast moving object passes completely through thin geometry in a single frame because start and end positions are on opposite sides.
Slope limit (slope angle): The maximum surface angle a character is permitted to walk on, measured from horizontal. Surfaces steeper than this limit are treated as walls or cause sliding.
Step offset / step height: The maximum height of an obstacle the character can step over automatically without being blocked by the vertical face of the obstacle.
Ground snapping: Keeping the character stuck to the ground surface over uneven terrain by probing downward and moving to the found surface each frame, preventing unwanted floating.
Coyote time: A grace period after the player walks off a ledge during which they can still jump as if still on the ground. Named for the cartoon coyote.
Trigger volume / sensor: A collider with solid response disabled. Generates overlap events (enter, stay, exit) but does not block movement.
Skin width: A small gap maintained between the character collider and surrounding geometry to prevent numerical contact jitter. The collider is effectively a slightly smaller inner shape, with the skin as a margin.
Separation epsilon: A small distance the character is pulled back from exact contact when a shapecast hit is found, ensuring the next query doesn't start from inside geometry.
Platform velocity: The velocity of a moving kinematic platform currently beneath the character. Must be manually added to the character's displacement to avoid the character slipping.
Depenetration: The process of pushing a collider out of a geometry overlap. Used as a fallback when small overlaps occur despite separation epsilons.
PhysX: NVIDIA's real time physics engine, used internally by Unity and Unreal Engine. Provides highly optimized sweep, overlap, and raycast queries.
Jolt Physics: Open source, modern physics library notable for determinism and performance. Used by Godot 4 and an increasing number of custom engines.
Box2D: The canonical open source 2D rigid body physics library by Erin Catto.
Hysteresis: A deliberate band around a threshold (like slope limit) where the system doesn't immediately switch back when a boundary is crossed, preventing rapid oscillation.
Concave corner: A corner that points inward relative to the character's approach, like the inside corner of two walls meeting. Difficult for collide and slide because each surface redirects motion into the other.
Walkable surface: Any surface with an angle from horizontal less than or equal to the configured slope limit.
CharacterVirtual (Jolt): Jolt Physics's fully kinematic character class that performs shapecast queries without a rigid body in the simulation, providing predictable, jitter free movement.

Going Deeper.

Before moving to the next rung, practice these:
Implement the full controller in your target engine. Don't just read about it, build it from scratch in a test scene. Every edge case you find while building is a concept you'll remember for years.
Read the source code of a mature controller. Godot 4's CharacterBody3D implementation is available on GitHub and is readable C++. Erin Catto's GDC 2005 talk "Iterative Dynamics" and the Box2D platformer samples are excellent 2D references.
Experiment with the feel parameters. Coyote time, ground snap distance, step height, gravity scale, change them independently and observe the result. Build intuition for what each knob does to the player experience.
Add a second agent. Make an NPC that also uses collide and slide. Two kinematic characters walking into each other is a common failure mode (they don't push each other). Decide how you handle it: one sided yield? Shared push? This is a real production problem.
Read about move and slide internals in Godot's source. The implementation handles many edge cases you'll want to understand, including up direction relative movement and constant speed along slopes.
Try Jolt Physics's CharacterVirtual if you're in a custom engine context. The design is clean and the approach generalizes well.
Profile your shapecast calls. In a scene with many active characters, the aggregate cost of sweep queries becomes significant. Learn about broad phase filtering, layer masks, and query count budgeting.

The craft of a character controller is never fully done. There are always edge cases hiding in specific geometry configurations, always feel parameters that could be tuned better for a specific game, always new movement modes that stress the assumptions the controller was built around.

Which brings us directly to where we are going next. This entire lesson assumed a character operating in a single player or lightly populated environment, evaluated frame by frame in isolation. But real games often simulate dozens or hundreds of physics objects simultaneously, boxes, ragdolls, vehicles, projectiles, enemies, all interacting at once, and doing so over long play sessions across many gameplay states. The question shifts from "how do I move one body correctly?" to "how do I keep an entire simulation stable, consistent, and deterministic at scale?" That is the challenge of L10: Stable, Deterministic Simulation at Scale, and every tradeoff we've deferred by faking physics in a kinematic controller will become central again when we ask what happens to all the dynamic bodies that the player is nudging, launching, and colliding with.


Part 14. Stable Deterministic Simulation At Scale.

L10, Determinism, CCD, Sleeping, and Tuning Physics for Production.
The final rung is about trust: a physics simulation only earns the right to ship when it produces the same world every time you hand it the same inputs, and when it keeps doing that under pressure, across machines, and at any framerate.

Tier: Master Lesson handle: Take a custom or engine backed simulation and harden it: lock it to a fixed step with a defined iteration order, enable CCD on fast bodies, add sleeping/islands, and demonstrate that a given input sequence produces an identical result across repeated runs (and ideally across machines), while diagnosing any jitter, explosion, or tunneling that appears.

Intuition.

Imagine you are a conductor leading an orchestra. You have a hundred musicians (rigid bodies), each playing a complex part. If you beat time inconsistently, sometimes fast, sometimes slow, sometimes skipping a beat, the musicians drift out of sync. The violins finish a phrase before the brass, and by the third movement the performance is unrecognizable. Every concert sounds different even from the same score.

Now impose a strict tempo: a metronome that clicks at exactly 60 beats per minute, every time, no exceptions. You rehearse the same way. You perform the same way. The recording sounds identical to the live show. A video copy of the recording sounds identical to the original. That is what a fixed timestep, deterministic physics simulation feels like. The metronome is your physics tick. The musicians are your constraint solvers. The concert is your game.

The complications at the Master level are:
Keeping the metronome perfectly in sync even when the frame rate lurches.
Making sure fast moving musicians do not teleport through the walls between beats (tunneling).
Letting sleeping musicians rest quietly without being woken for every tiny vibration (sleeping and islands).
Tuning the ensemble so that the brass does not blow the roof off and the strings do not sink into the floor (solver tuning).
Getting the recording to sound identical on a different sound system in a different country (cross platform determinism).

What's Actually Happening.

Fixed Timestep, The Metronome.

Every physics tutorial eventually says "use a fixed timestep." Almost none explain why with enough depth to let you make good choices. Here is the full picture.

A physics integrator is a difference equation. It says: given the state of the world at time t, compute the state at time t + dt. That equation was derived assuming dt is a constant, a specific real number baked into the numerical approximation. When you vary dt (feeding the raw frame delta), you are solving a different equation every frame. The solution drifts. A spring that is stable at dt = 16 ms can become unstable at dt = 32 ms, because the implicit error in the approximation scales with dt. More subtly, even if the simulation stays numerically stable, it produces a different trajectory for every sequence of frame timings. You cannot reproduce a bug. You cannot replay a match. You cannot trust a networked game.

The canonical fix, described well by Glenn Fiedler's "Fix Your Timestep" article (which has been standard reading in game physics for over a decade), is the accumulator loop:

The physics world advances in locked, uniform steps. The renderer interpolates between the last two physics states for smooth display. Frame rate and physics rate decouple completely. A 144 Hz display and a 30 Hz display will see different frame counts but identical physics trajectories, as long as the input sequence is the same.

The choice of FIXED DT is a real engineering decision. 60 Hz (≈16.67 ms) is conventional for action games. 120 Hz is used in high fidelity vehicle or character simulations. Lower rates (30 Hz) appear in turn based or strategy games where responsiveness matters less. The tradeoff: lower rates are cheaper but increase the error in constraint solving and collision detection.

One hazard: the spiral of death. If a single physics step takes longer than FIXED DT to compute, the accumulator grows. The loop runs more steps. Each step takes more time. The accumulator grows faster. The game freezes in an infinite loop. The fix is to clamp the accumulator (cap it at, say, 5 no FIXED DT) and accept that the simulation temporarily runs slower than real time rather than locking up. Most engines do this silently.

Reproducible Arithmetic, Why Floating Point Is Dangerous.

Two machines running the same code can produce different floating point results. This is not a bug in either machine. It is the IEEE 754 standard interacting with:
Extended precision registers. x87 FPU on x86 uses 80 bit internal precision. The same computation done with 80 bit internal vs 64 bit produces a different last bit. When that bit propagates through ten iterations of a constraint solver, the results diverge.
Compiler reordering. and can produce different results in floating point because addition is not associative at the bit level. Compilers may reorder for performance unless you tell them not to.
SIMD vs scalar paths. A physics step compiled with AVX may compute a dot product differently than the scalar fallback on a CPU that lacks AVX.
fused multiply add (FMA). computed with FMA uses one rounding step. Computed as two separate operations, it rounds twice. Different CPUs, different toolchains.
Different operating systems, different math libraries. sinf, sqrt, atan2 are not required by any standard to be bit identical across platforms.

The practical consequence: if your networked game relies on both clients simulating the same physics and comparing results (lockstep networking, more below), a single divergent float will cause the simulations to fork. Within seconds they are in completely different states.

Mitigations in practice:
Force SSE2 / disable x87. On MSVC. On GCC. This eliminates extended precision registers.
Disable fast math. on MSVC, no on GCC/Clang. Prevents reordering and FMA fusion that breaks associativity.
Fixed point arithmetic. Use integers scaled by a power of two (e.g., 1 unit = 65536 internal units). Integer arithmetic is perfectly reproducible across all platforms. The cost: you must manage overflow, you lose the dynamic range of floats, and every operation requires careful scale tracking. Fixed point is standard in competitive fighting games (Street Fighter, Marvel vs. Capcom), competitive RTS games (Starcraft), and any game that must guarantee byte identical replays.
Softfloat libraries. Implement IEEE 754 in software so the bit pattern is identical everywhere. Very slow; used when absolute bit identity matters more than performance.
Deterministic math libraries. Some studios maintain a deterministic math library: det sin, det sqrt, etc., implemented as lookup tables or carefully bounded polynomial approximations that are identical on any platform.

For many games, perfect cross platform determinism is not required. Same platform determinism (replay systems, save states, testing) is much easier, just ensure FIXED DT and iteration order are locked.

Iteration Order, The Hidden Source of Divergence.

Even with identical floating point results, a simulation can diverge if the order in which constraints are solved changes. Solvers like Gauss Seidel iterate over contacts in a list. If that list is rebuilt every frame (bodies added and removed, hash based data structures), the order can change unpredictably. Later contacts see the results of earlier constraint solves; changing the order changes the result.

Requirements for a deterministic solver:
Deterministic body ID assignment. Bodies get IDs in the order they are created; never reuse IDs in a way that changes the position of existing bodies in sorted order.
Sorted contact lists. Before the solver loop, sort contacts by a stable key (pair of body IDs, contact manifold index). This is slightly more expensive but guarantees order.
Deterministic broad phase. BVH traversal, spatial hashing, any non deterministic ordering here poisons the contact list.
Fixed iteration count. Don't exit the solver loop early based on an error threshold (the threshold comparison itself may not be deterministic). Always run exactly N iterations.

Lockstep and Rollback Networking.

Determinism is not academically interesting. It is the foundation of two dominant networking architectures.

Lockstep: Every peer simulates every frame. At each tick, each peer sends only its inputs (not its state). Every peer applies the same inputs in the same order and arrives at the same state, because the simulation is deterministic. No state is transmitted after initialization. Bandwidth is proportional to input size, not world size. This is what Age of Empires, Starcraft, and most RTS games use. The catch: if any peer diverges (floating point difference, a bug, a de synced random number generator), the games fork silently. Most lockstep implementations include a periodic hash of critical state and disconnect clients whose hash differs.

Only inputs cross the wire, the hash exchange is what catches a silent divergence before it compounds.

Rollback (GGPO style): Each peer predicts what remote inputs will be (typically: "same as last frame"). It simulates ahead with those predictions. When real remote inputs arrive, it compares them to the prediction. If they differ, it rolls back the simulation to the last confirmed state, replays with the real inputs, and fast forwards to the present. This requires saving the full simulation state at every tick (or at least frequently enough to bound rollback depth, typically 8, 10 frames). It also requires the simulation to be deterministic so that rollback + replay produces the same result as if the correct inputs had been used originally. Rollback gives better perceived latency for fighting games (Street Fighter V, Guilty Gear Strive) and any peer to peer game where input delay is noticeable.

Both architectures live or die on two things: determinism and fast simulation. If your physics step is not deterministic, neither architecture is possible. If your physics step is too slow to simulate 8 frames at once during rollback, you get stutter.

Continuous Collision Detection (CCD) and Conservative Advancement.

Discrete collision detection asks: "Are these two shapes overlapping right now?" It runs once per step. A fast moving bullet at the beginning of a step might be in front of a wall, and at the end of the step it might be behind the wall, but it never overlapped during the check. This is tunneling, and it is one of the most visually jarring physics failures.

Swept tests (speculative CCD): For simple shapes, you can compute the exact time of impact analytically. A swept sphere against a triangle computes the earliest moment the sphere's surface touches the triangle, across the full time interval 0, dt. You integrate only to that time, resolve the collision, then continue. This is exact for sphere vs primitive but expensive for arbitrary convex vs convex.

Conservative advancement: A general purpose CCD algorithm for convex bodies, used in Bullet Physics and others. The idea: given two convex bodies moving linearly across a step, find an upper bound on how far they can move without intersecting. Advance both by that bound. Recompute. Repeat until the gap between them is below a threshold or they touch. "Conservative" means the bound is always safe, you never skip past a collision. Convergence is fast for typical cases (a few iterations) but can stall for nearly parallel face face configurations.

Speculative contacts: A cheaper alternative (used in Unity's 2D physics and Box2D since version 2.3) that does not find the exact time of impact. Instead, it generates a contact constraint speculatively for any pair of bodies whose swept bounding volumes overlap, even if they are not yet touching. The constraint is one sided: it only fires if the bodies would actually interpenetrate. This prevents tunneling in practice with much less computation than full CCD, though it can produce false positives (contact forces where none were needed) and does not handle very thin walls with very fast objects as reliably as swept tests.

When to enable CCD: Not on every body. CCD is significantly more expensive than discrete checks. The general rule: enable it on objects whose velocity in a single frame could exceed their own minimum dimension. A bullet with radius 2 cm moving at 900 m/s at 60 Hz travels 15 m per frame, CCD is essential. A wooden crate moving at 2 m/s, CCD is wasteful. Most engines let you set a velocity threshold above which CCD activates for a body.

Sub stepping.

Even with CCD, very stiff systems (car suspension, cloth, ropes) can become unstable at normal timesteps. A spring with stiffness k and damping ratio that is stable at 60 Hz might oscillate or explode at 30 Hz. The fix is sub stepping: run the physics at a multiple of the simulation rate.

If your main tick is 60 Hz and you sub step 4 times, the physics runs at 240 Hz internally. This dramatically improves stability for stiff constraints at the cost of 4 no more solver work per frame. Unity's DOTS Physics and Unreal's Chaos offer sub step controls. Godot exposes a physics ticks per second setting. For cloth, ragdolls, and vehicle suspension, sub stepping at 120, 300 Hz is common even when the main simulation runs at 60 Hz.

Sleeping Bodies and Contact Islands.

A real rigid body left on a table does not jitter forever. It loses energy, comes to rest, and stays there until something disturbs it. Physics engines simulate this with sleeping: a body that has been below velocity and angular velocity thresholds for some number of consecutive frames is put to sleep. A sleeping body is excluded from integration and constraint solving entirely. It costs almost nothing per frame.

The critical insight: you cannot put a body to sleep in isolation. A stack of ten boxes must all sleep together, or the bottom box's sleep might allow the upper boxes to drift. The mechanism is contact islands (also called "simulation islands" or "groups"). The engine builds a graph: nodes are bodies, edges are contacts and joints. A connected component of this graph is an island. An entire island sleeps only when every body in it is below threshold. When any body in the island is disturbed (hit by a projectile, velocity threshold exceeded), the entire island wakes up.

Island management is one of the most impactful performance wins in a large simulation. A scene with 10,000 sleeping boxes and 20 active ones does almost no work for the sleeping boxes. The cost of island management itself, building and traversing the contact graph, must be profiled; naive adjacency list rebuilding can cost more than the solver savings it enables.

Practical details:
Sleep velocity threshold. Set too high: bodies sleep while still visibly moving. Set too low: bodies jitter forever just below threshold. A common heuristic: threshold ≈ 0.05, 0.1 m/s linear, 0.05, 0.1 rad/s angular.
Sleep countdown. Require N consecutive frames below threshold before sleeping (typically 20, 60 frames). Prevents micro jitter from toggling sleep constantly.
Wakeup radius. Some engines propagate wakeup through the island and also wake nearby bodies that are not directly in contact, preventing the weird visual of a sleeping object not reacting to a nearby explosion.

Solver Tuning.

The constraint solver (typically an iterative impulse solver or a sequential impulse solver) has several knobs that dramatically affect simulation quality. These are the levers you pull when a simulation "feels wrong" but is not obviously broken.

Iteration count. The solver runs N passes over all contacts per step. More passes = more accurate constraints, slower per step. Box2D's default is 8 velocity iterations and 3 position iterations. Unreal's Chaos and PhysX use similar ranges. For a stack of 20 boxes to be perfectly stable, you may need 20+ iterations (one per box in the stack, roughly). For a flat floor with scattered objects, 8 is usually fine. Tuning: start at the engine default, increase if you see sinking or jitter in tall stacks, decrease if your frame budget is tight.

Position correction (Baumgarte stabilization). Constraint solvers let bodies overlap slightly, then push them apart over multiple frames using a position correction term. The Baumgarte parameter β controls how aggressively overlap is corrected. High β: fast correction, but prone to "pop" artifacts (objects suddenly snap apart). Low β: slow, smooth correction, but bodies gradually sink into floors (drift). The standard range is 0.1, 0.3. Engines expose this as a "position correction factor" or "slop coefficient."

Slop (penetration allowance). A small allowed overlap (typically 1, 4 mm in world units) below which no correction force is applied. This prevents constant micro corrections from introducing jitter. Objects resting on a floor are always penetrating by some tiny amount; slop lets them rest quietly. If you see objects vibrating on a floor, increase slop. If objects visibly sink into floors, decrease it.

Restitution threshold. Restitution (bounciness) is only applied when the relative velocity at the contact exceeds a threshold. Below the threshold, the contact is treated as non bouncy, preventing micro bounces from objects that "should" be at rest. If coins keep bouncing forever on a table, your restitution threshold is too low. If thrown balls do not bounce at all, it is too high.

Gravity. Obvious, but often wrong. If you are working in meters, gravity should be approximately 9.81 m/s². Many tutorials set it to 10 for "nice numbers." This makes all dynamic objects feel slightly floaty. More subtly, if your world scale is wrong (you are working in centimeters but treating units as meters), gravity is off by a factor of 100 and the simulation will either feel like the moon or collapse instantly.

Warm starting. The solver can carry over the impulses computed in the previous frame as the initial guess for the current frame. Because contacts between resting objects are similar from frame to frame, the solver converges in far fewer iterations. Without warm starting, a stack of boxes requires many more iterations per frame to stay stable. With warm starting, 4, 8 iterations is often enough for the same stack. The cost: you must cache contact impulses and invalidate them when contacts change.

The Workflow (copy this).

This is the production hardening process, in order. Each step builds on the last.

1. Lock the timestep.
Replace any variable delta physics call with an accumulator loop. Choose FIXED DT based on your target simulation rate. Add a spiral of death cap on the accumulator. Verify by logging the number of physics steps per frame, it should almost always be 1, occasionally 2, never more.

2. Determinize the simulation.
Assign stable, sorted body IDs.
Sort contacts by body ID pair before each solver pass.
Replace hash based data structures in the broad phase with sorted arrays or stable order trees.
Set a fixed iteration count; remove early exit convergence checks.
If cross platform determinism is needed: disable fast math, force SSE2, audit your math library for non reproducible functions.

3. Establish a determinism test.
Write a test that: (a) seeds the simulation with a fixed world, (b) plays back a recorded input sequence, (c) hashes the state (positions, velocities, orientations of all bodies) at every physics tick, (d) asserts that the hash sequence is identical on every run. Run this in CI. A single failed assertion tells you exactly which tick diverged.

4. Enable CCD on fast bodies.
Identify bodies whose maximum realistic velocity, multiplied by FIXED DT, exceeds their minimum dimension. Enable swept CCD or speculative contacts on those bodies. Verify with a high velocity test: fire a bullet speed object at a thin wall and confirm it never passes through.

5. Add sub stepping where needed.
Profile your stiff systems (springs, ropes, cloth, vehicles). If they are unstable or require very high iteration counts to remain stable, add sub steps until stability is comfortable. A good starting point for vehicles: 4 sub steps. For cloth: 8, 16 sub steps.

6. Tune sleeping and islands.
Enable sleeping if your engine supports it. Set velocity thresholds based on your world scale. Stress test with a large pile of objects: drop 500 crates from height, wait for them to settle, profile. A correctly sleeping pile should have near zero physics CPU after settling.

7. Tune solver parameters.
Set iteration count based on the tallest stable stack you need.
Adjust slop to eliminate floor jitter without visible sinking.
Set restitution threshold to match material feel.
Enable warm starting.
Verify gravity matches your world scale.

8. Run the failure mode suite.
Deliberately trigger each classic failure mode (described in Pitfalls below) and confirm your tuning resolves it, or document why the tradeoff is acceptable.

Produce the Artifact.

Here is how to actually deliver the lesson handle: a hardened, demonstrably deterministic simulation.

Part 1: The determinism harness.

Write a small test scaffold around your simulation (custom or engine backed). It needs to:
Create a reproducible world: same bodies, same positions, same properties, same seed.
Replay a fixed input sequence: a list of forces, impulses, or joint targets applied at specific ticks.
Record the state hash at every physics tick: a simple hash of all body positions and orientations (pack them into a byte array, run FNV 1a or xxHash).
Run the simulation twice (or ten times) from the same starting conditions, same inputs.
Assert the hash sequences are identical.

If this test fails, you have a non determinism bug. The typical culprits are: non sorted contact lists, a hash map with unstable iteration order, a branch conditioned on an uninitialized float, or a platform specific math function. Binary search the input sequence to find the first divergent tick, then add logging at that tick to find the diverging body.

For cross platform testing, run the same harness on two different machines (ideally different OS or CPU vendor) and compare hash logs. If they differ, you have a floating point portability problem. The fix path: disable fast math, force SSE2, and audit transcendentals.

Part 2: CCD demonstration.

Set up a test scene: a wall of zero thickness (or one grid unit thick), and a body launched at it with a velocity that would carry it completely through the wall in a single tick. Run once with CCD disabled: the body passes through. Enable CCD: the body stops at the wall. Screenshot or log the body's position to prove it.

Part 3: Sleeping demonstration.

Drop 200 bodies into a pile. Record CPU time per physics tick as the simulation runs. Plot it: it should spike at drop, then gradually fall as bodies sleep, eventually flattening near zero. Log the number of awake bodies per tick to confirm the count drops as bodies settle.

Part 4: Jitter, explosion, tunneling diagnosis.

Deliberately misconfigure your simulation to trigger each failure mode (see Pitfalls), observe the symptom, apply the fix, and document the before/after. This builds the diagnostic intuition you will use for the rest of your career.

Pitfalls.

1. Variable timestep fed directly to the integrator.
Symptom: simulation behavior changes with frame rate, unstable at low FPS, unnaturally slow at high FPS.
Fix: Implement the accumulator loop. Physics never receives a raw frame delta.

2. Non deterministic contact ordering.
Symptom: identical input sequences produce different results on different runs. Replay systems fail randomly. Network lockstep desyncs.
Fix: Sort all contact pairs by a stable body ID key before every solver pass. Audit all containers in the broad phase for stable iteration order.

3. Tunneling with fast moving bodies.
Symptom: bullets, fast projectiles, and thin walls, objects pass through solid geometry. Often only visible at certain frame rates or on faster machines.
Fix: Enable CCD (swept or speculative) on bodies whose velocity no dt minimum dimension. Do not enable globally, it is expensive.

4. Solver explosion.
Symptom: objects suddenly launch at enormous velocity, usually after being stacked or constrained. Often happens when objects deeply penetrate and the position correction impulse overcorrects.
Fix: Increase slop to reduce micro corrections. Reduce Baumgarte β. Increase iteration count so impulses converge smoothly. Check for objects spawned inside other objects (zero distance contacts produce infinite correction forces).

5. Sinking into floors.
Symptom: objects slowly drift downward through static geometry over time, especially in tall stacks.
Fix: Increase position iteration count. Enable warm starting so the solver starts from a good guess. Slightly increase penetration allowance and Baumgarte β so corrections are applied more aggressively.

6. Infinite jitter on resting surfaces.
Symptom: objects at rest vibrate continuously, costing CPU and looking wrong.
Fix: Increase slop (small penetrations do not trigger corrections). Increase sleep velocity threshold. Increase restitution threshold so tiny velocities are not bounced. Check that gravity is applied at the right scale.

7. Spiral of death.
Symptom: game freezes or slows to 1 FPS when a spike occurs, then takes minutes to "catch up."
Fix: Cap the accumulator at a small multiple of FIXED DT (e.g., 5 no FIXED DT). Accept simulation slow motion briefly rather than freezing.

8. Sleeping bodies not waking on impact.
Symptom: a sleeping pile does not respond to a thrown projectile. Objects appear to pass through sleeping bodies.
Fix: Ensure sleeping is implemented at the island level, not per body. A collision with any body in an island must wake the entire island. Also check that CCD is not disabled for dynamic vs sleeping pairs.

9. Cross platform determinism failure with fast math enabled.
Symptom: determinism test passes on one machine, fails on another (different OS, different CPU brand).
Fix: Disable / enable. Force SSE2 floating point mode. Audit transcendental math calls; replace with deterministic alternatives or lookup tables if bit identity is required.

10. Sub step count too low for stiff springs.
Symptom: vehicle suspensions or cloth simulations explode or oscillate wildly at normal timesteps.
Fix: Increase sub step count. A good heuristic: the number of sub steps should be at least dt no sqrt(k/m) / π, where k is spring stiffness and m is mass (this is the stability criterion for explicit Euler on a spring). In practice: 4, 16 sub steps resolves most vehicle and cloth instability.

Terms Used.
Fixed timestep: A physics update interval that is always the same duration, independent of frame rate.
Accumulator loop: The pattern of accumulating frame time and consuming it in fixed size physics steps.
Spiral of death: The failure mode where slow physics steps cause the accumulator to grow faster than it is consumed.
Determinism: The property that the same initial state + same inputs + same code always produces the same output.
Lockstep networking: A multiplayer architecture where all peers simulate the same deterministic world from the same inputs, transmitting only inputs.
Rollback networking (GGPO): A multiplayer architecture that predicts remote inputs, speculatively simulates ahead, and rolls back + replays when the prediction is wrong.
Tunneling: A collision failure where a fast moving body passes through geometry between discrete collision checks.
Continuous collision detection (CCD): Collision detection that operates over the full time interval of a step, finding the earliest contact, rather than only checking at the endpoint.
Swept test: CCD that analytically computes the time of first contact for a moving shape against static or moving geometry.
Conservative advancement: An iterative CCD algorithm for convex bodies that advances them by safe increments until contact is found.
Speculative contacts: A CCD approximation that generates contact constraints for pairs whose swept bounds overlap, even before they touch.
Sub stepping: Running multiple physics steps per frame at a smaller timestep, improving stability for stiff systems.
Sleeping: The optimization of excluding bodies below a velocity threshold from integration and solving.
Contact island / simulation island: A connected component of the contact graph; bodies and constraints linked by contacts or joints. The unit of sleeping.
Constraint solver: The algorithm that resolves contact and joint constraints by computing and applying impulses.
Gauss Seidel / Sequential impulse: An iterative solver that applies one constraint at a time, using updated values immediately in subsequent constraints.
Warm starting: Initializing the solver's impulse guess from the previous frame's solution, dramatically improving convergence.
Baumgarte stabilization: A technique that corrects constraint drift by adding a position correction velocity term scaled by a factor β.
Slop (penetration allowance): A small allowed overlap below which no position correction is applied, preventing jitter from micro contacts.
Restitution threshold: A minimum relative velocity below which restitution (bounce) is not applied.
Iteration count: The number of passes the solver makes over all contacts per step; more iterations = more accuracy, more cost.
Fast math /: A compiler flag that allows reordering and FMA fusion of floating point operations for performance, breaking reproducibility.
SSE2: An x86 instruction set that forces 64 bit floating point arithmetic, eliminating x87 extended precision registers.
Fixed point arithmetic: Representing real numbers as scaled integers (e.g., 1 unit = 65536 internal units). Perfectly reproducible across all platforms.
Desyncs: In lockstep networking, the moment two peers' simulations diverge due to non determinism.

Going Deeper.

You have reached the top of the ladder. The view from here is broad, and the work is never finished. Here is how to keep growing as your own coach.

Practice:
Implement the determinism harness in your own simulation and run it in CI. Every time a test fails, trace it to a root cause. Build a log of your root causes, you will start to recognize the patterns.
Contribute to or study an open source physics engine. Box2D (2D), Jolt Physics (3D), and Bullet Physics (3D) are all open, well commented, and used in production. Jolt in particular has excellent documentation on its island management, CCD, and determinism guarantees.
Build a two peer lockstep demo. Even a simple one, two bouncing balls, same inputs on two windows, will surface every determinism problem immediately and permanently.
Profile sleeping in a large scene. Instrument your engine to count awake bodies per tick and graph it over time. The shape of that graph tells you whether your sleep tuning is correct.
Deliberately break things. Turn off warm starting and observe how many more iterations you need. Crank up Baumgarte and watch objects pop. Set restitution threshold to zero and watch resting objects bounce forever. Knowing what each knob does when taken to extremes makes you much faster at diagnosis.

Read:
Glenn Fiedler's "Game Physics" series (gafferongames.com), the "Fix Your Timestep" and "Networked Physics" articles are essential.
Erin Catto's GDC slides on Box2D's constraint solver and warm starting (2006, 2014, all public on his site) are the clearest explanation of sequential impulse solvers that exists.
The Bullet Physics manual and Jolt Physics documentation for production grade approaches to CCD, sleeping, and solver tuning.
"Game Physics Engine Development" by Ian Millington for a ground up implementation perspective.
GGPO's documentation and the GDC talks on rollback networking (Tony Cannon's "I Got 99 Problems But Synchronization Ain't One" is a good starting point).

The final bridge: you are now the solver.

You started this guide by asking what makes a ball bounce. You understood why springs don't explode (when they don't), how friction emerges from constraints, how collision response is just an impulse calculation, and how joints and ragdolls hang together. You have now reached the point where the engine's failures are legible to you. You can look at a jittering stack and name the parameter to adjust. You can watch a bullet pass through a wall and know which flag to flip. You can read a desync log and reason about which operation lost determinism and why.

That literacy is the thing. Physics engines are not magic boxes. They are deterministic mathematical systems, when you make them so, that trade off accuracy, performance, and stability in measurable ways. Every decision you make going forward is a deliberate tradeoff, not a guess.

The next horizon is research grade topics: position based dynamics (XPBD), which trades constraint accuracy for unconditional stability; SPH and grid based fluid simulation; GPU parallel solvers that break the sequential impulse model entirely; machine learning assisted physics for animation; and the intersection of physics simulation with differentiable computation for inverse design. None of those frontiers are magic either. They are just the next set of tradeoffs. You now have the foundation to read the papers, understand the mechanism, and make the decisions. Go build something.


Part 15. Debug.

Game Physics & Collision: Debugging at Staff Level.
Physics doesn't crash, it lies. The playbook for when the stack breathes, the bullet ghosts through the wall, and it only happens on the other guy's machine.

Most subsystems fail loudly: a null pointer, a stack trace, a red test. Physics fails plausibly. A stack that's slowly disassembling looks like a design choice for ten seconds. A body sinking half a unit into the floor looks fine until someone stands on it. A simulation that diverges across two machines runs perfectly on both. This is what makes physics debugging its own discipline, the failures are visual, analog, single tick, and often invisible in the thing you're allowed to see (the art). This playbook is how a staff engineer corners them anyway.

It assumes the concepts ladder vocabulary and the instrument panel in tools.md. The two documents are a pair: this one is what to look for, that one is what to look with.

How this layer fails.

Physics and collision bugs cluster into a small number of characteristic failure modes. Naming them precisely is half the battle, because each mode points at a different rung and a different fix, and the whole trap of this domain is that they look alike on screen.
Explosion (blow up). A body's velocity or position rockets to absurd values in a tick or two, coordinates in the millions, NaNs propagating outward. Causes: an energy injecting integrator (explicit Euler on a stiff spring, rung 2/3), a deep penetration case where the response applies an enormous correction, a divide by zero mass, or two constraints fighting. The signature is sudden and exponential.
Jitter (buzz / vibration). Bodies at rest visibly shake, hum, or flicker between two positions. Causes: solver non convergence (too few iterations, no warm starting, rung 8), an unstable contact manifold (flickering point count), or Baumgarte correction fighting gravity each tick. The signature is sustained, small amplitude, and at rest, energy neither grows nor dies, it oscillates.
Sinking (mushy contact). Bodies slowly interpenetrate, a box settles a bit into the floor, a stack compresses. Causes: too little positional correction, too much slop, or a solver that can't keep up with the load. The signature is penetration that grows then stabilizes at a wrong resting depth. It is the exact trade off partner of jitter, overcorrect and you buzz, undercorrect and you sink.
Tunneling (pass through). A fast or thin object passes entirely through a surface in one tick because discrete detection only samples the end of tick position (rung 5). The signature is the faster it moves, the more it leaks, and it's invisible to contact debugging because the contact was never generated.
Sticking / catching. A character or body snags on a surface it should slide along, hangs on a seam between two floor tiles, catches on an inside corner. Causes: a wrong or flipped normal, an internal edge in a mesh reporting a contact, or a collide and slide loop (rung 9) that doesn't project the remaining motion correctly. The signature is motion arrested at a specific geometric feature.
Drift / non determinism. Two runs from identical inputs diverge, the same replay ends differently, or two machines desync in a lockstep game (rung 10). Causes: cross platform float differences, iteration order tied to memory layout or hash ordering, an uninitialized read, or wall clock coupling. The signature is reproducible only in aggregate, perfect on each machine, different between them.
Ghost / phantom contacts. Bodies react to collisions that shouldn't exist, bumping over invisible seams, jittering on flat ground. Usually internal mesh edges or stale contacts in the cache firing when they shouldn't.

The staff skill is pattern matching the visual to the mode in the first three seconds, because the mode dictates which rung you open and which tool you reach for. Explosion becomes integrator/response. Jitter becomes solver. Sinking becomes correction constants. Tunneling becomes CCD. Sticking becomes normals. Drift becomes determinism discipline.

The triage sequence.

The first fifteen minutes decide whether you spend an hour or a day. The order below is deliberate, each step either localizes the bug or rules out an entire class, cheapest and most common cause first.

First: is the geometry what you think it is? Turn on the collider overlay before any theorizing. A staggering fraction of "physics bugs" are authoring bugs, a collider scaled wrong, offset from its sprite, a stray box in a compound shape, a mesh with flipped winding. This check costs ten seconds and pre empties the most common bucket. You do it first because if the shapes are wrong, every downstream analysis of forces and solvers is wasted effort chasing a phantom. Never debug the math until you've confirmed the geometry.

Second: can you reproduce it on demand? If the bug is intermittent, stop trying to understand it and capture it into a deterministic replay. An unreproducible physics bug is nearly unsolvable, the events are single tick and unrepeatable by hand. Converting it to a fixture you can replay a hundred times is worth more than any amount of staring. This is second because the rest of the sequence (stepping, bisection) requires reproducibility to function.

Third: what did the tick before the failure look like? Physics disasters are one tick events; the visible explosion is the echo of a corruption that happened the tick before. Reproduce, scrub to just before the failure, and single step into it watching the manifold and state probes. The root cause announces itself one tick early, a penetration that spikes, a normal that flips, a velocity that jumps before the position does. You look here third because you now can (you have a repro), and because this is where the actual causal event lives, as opposed to its downstream symptom.

Then: match the mode and branch. With geometry confirmed, a repro in hand, and the failing tick isolated, you pattern match to the failure taxonomy above and dive the specific rung. Jitter sends you to solver telemetry; explosion to the integrator and response math; tunneling to swept tests; drift to the headless state diff.

The discipline is resisting the urge to jump to step four first. The instinct under pressure is to theorize about the solver immediately. But most of the time the geometry check (step one) or the "it's a one tick early event" insight (step three) ends the investigation before you ever open the solver, and skipping to the math means debugging a problem that was never in the math.

Localizing the fault.

The core question in any hard physics bug is where in this pipeline did the state first go wrong, and the pipeline is long: authoring becomes broad phase becomes narrow phase (manifold + normal) becomes solver becomes integrator becomes next tick's state. Bisection is how you cut that search space in half.

Bisect the pipeline stages. The state flows through fixed stages each tick. Instrument the boundaries: is the manifold correct coming out of narrow phase but the velocity wrong after the solver? Then the bug is in the solver, and you've eliminated four other stages. Is the manifold itself wrong? Then it's narrow phase or upstream, and the solver is innocent. Print or assert the state at each stage boundary for the one failing tick and you halve the pipeline with each check.

Bisect time. Once you can reproduce, binary search the tick axis. Replay to tick 5000, is the invariant already broken? To 2500? You corner the exact tick the state first violates an invariant (a penetration exceeds sane bounds, energy jumps, a velocity goes non finite) in a handful of replays. This is dramatically faster than watching a live run, and it hands the frame stepper an exact target.

Bisect the scene. If a scene with 300 bodies misbehaves, halve it. Does the bug survive with 150? With 10? With 2? Physics bugs often reduce to a specific pair or a specific configuration, two bodies with an extreme mass ratio, one collider with a bad edge. Deleting bodies until the bug vanishes localizes it to the last few you removed. The endgame is a minimal reproduction: the smallest scene that still fails, which usually makes the cause self evident.

Bisect the parameters. Set restitution to zero, does the bounce bug survive? Set friction to zero, does the sticking survive? Freeze rotation, does the spin out survive? Each parameter you neutralize either kills the bug (localizing it to that mechanism) or doesn't (exonerating it). This is how you separate a friction bug from a normal bug from a restitution bug when they all look like "it moves wrong."

Bisect platforms/builds (for drift). Non determinism is localized by diffing tick by tick state hashes between the two divergent contexts, two machines, two build configs, debug vs release. The first tick where the hashes differ is the exact operation that diverged, converting a vague "they desync eventually" into "these two floats differ after this specific computation on this tick."

The meta move: every bisection replaces a vague question ("why is physics wrong") with a sharp one ("why does the solver produce this velocity from this correct manifold on this tick"). Sharp questions have findable answers.

The hard bugs.

These are the classic nightmares, the ones that eat days. Each gets its own cornering strategy.

The heisenbug that vanishes under the debugger. The stack explodes at full speed but is perfectly stable when you pause and step. This almost always means the bug is timing coupled: a variable dt leaking into the fixed step, a spiral of death catch up burst, a race between the render and physics threads, or wall clock coupled input. The corner: don't fight it in the stepper. Go to the timestep instrumentation and watch ticks per frame and per tick dt at full speed. The bug lives in the time slicing layer, not the physics math, the physics is a correct function being fed a wrong dt or being run a wrong number of times. Reproduce it by artificially injecting frame spikes rather than trying to catch it live.

The cross platform desync. Lockstep or rollback netcode drifts apart even though each machine is internally deterministic (rung 10). The cause is almost always floating point: different SIMD rounding, style reordering, a transcendental function (sin/sqrt) implemented differently in two math libraries, or iteration order tied to pointer/hash ordering that differs across allocators. The corner: headless harness, hash full state every tick on both platforms, diff the hash streams, find the first divergent tick, and narrow to the exact operation. The fix is either arithmetic discipline (fixed operator order, disable fast math, a shared math library) or fixed point for the parts that must be bit exact. This bug is unsolvable without the state diff tooling, brute force staring never finds it.

The deep penetration wrong axis explosion. Two bodies interpenetrate deeply in one tick (often after a small tunneling event or a teleport), and SAT picks the axis of least penetration, which, when overlap is deep, is the wrong axis, producing a normal that shoves the bodies apart sideways with enormous velocity. It reads as a random launch. The corner: the manifold visualizer at the failing tick shows a normal pointing in a clearly wrong direction with a huge penetration depth. The real fix is upstream, prevent the deep penetration (CCD/swept tests, or clamp max correction velocity so a deep case can't launch), rather than trusting SAT's axis pick when overlap is pathological.

The jitter sink tuning trap. You fix jitter by cranking positional correction; now things sink less but buzz more. You fix sinking by adding slop; now they sink. You oscillate between the two forever tuning slop, Baumgarte factor, and iteration count blind. The corner: stop tuning constants and read solver telemetry (residual, warm start hit rate). Jitter with a high residual means non convergence, the fix is more iterations or working warm starting, not correction constants. Jitter with a low residual but flickering contact points means the manifold is unstable, the fix is upstream in contact generation/caching. The trap is treating a convergence problem or a manifold problem as a tuning problem; the telemetry tells you which of the three you actually have.

The internal edge ghost catch. A character sliding across a floor made of many collider tiles catches or bumps on the seams between tiles, an internal edge that shouldn't produce a collision reports a contact with a normal pointing up the seam. It reads as "the character trips on flat ground." The corner: contact visualizer shows a spurious contact with a normal perpendicular to the motion at the exact tile boundary. This is a known hard problem (internal edge / ghost collision); the fixes are mesh level (merge the tiles, mark internal edges) or contact level (reject contacts whose normal contradicts the surface the body is already resting on). Recognizing it as an internal edge rather than a solver bug is the whole game, you'll never fix it in the solver.

False trails.

Some symptoms in this domain reliably point people at the wrong cause. Knowing them saves days.
"It's floaty, so the gravity value is wrong." Almost never. Floaty movement is far more often a variable dt leaking into the fixed step (jump height changes with frame rate) or render interpolation smoothing motion incorrectly. Check the timestep instrumentation before you touch the gravity constant, retuning gravity to fix a dt bug just masks it at one frame rate and breaks it at another.
"It jitters, so the solver needs more iterations." Sometimes. But jitter from an unstable manifold (flickering contact points) or stale contact IDs (dead warm starting) will not improve with more iterations at all, you'll burn frame budget for nothing. Read the residual first: only a high residual justifies more iterations.
"It tunnels, so detection is broken." Detection is working exactly as designed, discrete detection samples end of tick position, and the object simply wasn't overlapping at either sampled instant. Nothing is broken; you're asking discrete detection to catch a continuous event. The fix is CCD/swept tests, not "fixing" the AABB test. People waste hours auditing correct detection code.
"It explodes, so there's a bug in my collision math." The math is often fine; it's being fed a pathological input, a deep penetration, a NaN from an earlier tick, a zero or near zero mass producing an infinite inverse mass. The explosion propagates from an earlier corruption. Bisect time to find where the first non finite value appeared; it's usually several ticks upstream of where the visible blow up happens, in a different body entirely.
"It only breaks in the release build, so the optimizer has a bug." Extraordinarily rare. Far more likely: the release build runs faster (different frame timing exposing a dt bug), fast math reordering changed float results (a determinism issue), or an uninitialized value that debug builds happened to zero. The optimizer is almost never wrong; the code was relying on debug build accidents.
"The character sticks, so collide and slide is broken." Check the normal first. Sticking is usually a wrong or flipped normal, or an internal edge ghost contact, the slide algorithm is correctly projecting motion along a wrong surface direction. Fix the normal and the slide starts working; rewrite the slide loop and you've changed nothing.

The through line: physics symptoms are downstream echoes, and the naive reading blames the stage where the symptom is visible rather than the stage where the state actually went wrong. Always trace upstream.

When to stop debugging.

Root causing a physics bug can take days, and sometimes the responsible move is to stop and stabilize first. A staff engineer makes this call deliberately, not by exhaustion.

Mitigate first when the failure is bounded and rare. An occasional ragdoll launch that a clamp on maximum velocity would tame, or a rare deep penetration explosion that a max correction velocity cap would contain, these can be fenced off immediately even before you understand them. A velocity/position sanity clamp that catches a body before it reaches 1e18 turns a game crashing explosion into a barely visible hiccup. That's not a hack to be ashamed of; it's a guardrail that buys you time to root cause calmly while players stop hitting the crash. The judgment: if a cheap invariant enforcing clamp bounds the blast radius without distorting normal play, ship it now and investigate after.

Rollback first when it's a regression under time pressure. If the stack was stable last build and buzzes this build, and a release is imminent, revert the physics touching change first and root cause on a branch. Physics tuning is deeply coupled, a "harmless" refactor that reordered a solver loop can perturb determinism or convergence invisibly. When you can't afford the investigation window, the golden hash regression test (if you built one) tells you exactly which change perturbed the simulation, and reverting that is faster and safer than forward fixing under a deadline.

Preserve evidence while you stabilize. The cardinal rule: capture before you clamp. Before you add the guardrail or revert, save the deterministic replay of the failure and the state hash sequence. The moment you clamp velocities, the bug may never reproduce again, you've fixed the symptom and destroyed your only repro. So the correct order is: reproduce it, record the replay, snapshot the failing tick state, then apply the mitigation. Now you have a permanent fixture to root cause against on your own schedule, and a regression test that fails if the underlying bug ever resurfaces without the clamp. Mitigating without preserving is how a bug goes dormant for six months and returns in a context where the clamp doesn't save you.

Know when "good enough" is the answer. Not every jitter needs elimination; some resting buzz below the threshold of visibility is fine, and chasing it to zero can cost more than it's worth and destabilize other cases. Staff judgment includes recognizing when the simulation is plausible enough for the game it serves, a stylized platformer does not need the contact stability of a robotics simulator, and spending the saved effort where it moves the product. The goal is a game that feels right, not a physically perfect simulation.

See also.
Tools: the instrument panel, the debug draw, replay, stepper, and telemetry tools this playbook drives
The concepts ladder, the ten rungs whose failure modes this document catalogs
L08: Collision Response, Restitution, and Friction, the solver behind jitter and sinking
L10: Stable, Deterministic Simulation at Scale, determinism, CCD, and the classic failure mode diagnostics./debugging/ index.md, the general systematic debugging discipline these moves specialize./multiplayer game networking/ index.md, where determinism drift becomes desync, and why it matters./floating point/ index.md, the arithmetic details behind cross platform non determinism


Part 16. Tools.

Game Physics & Collision: Tools.
The staff engineer's instrument panel for seeing the invisible: contacts, integration error, timestep drift, and the numbers behind the wobble.

Physics is the one subsystem where the bug is almost never in the line of code you're staring at, it's in a normal pointing the wrong way, a penetration depth you never printed, or a dt that quietly doubled last Tuesday. The whole discipline of debugging simulation is really the discipline of rendering the state the simulation refuses to show you. This page is the instrument panel: what to reach for, how a staff engineer actually drives each tool, the one power move per tool, and, most importantly, the blind spot each one has, because trusting a tool past its blind spot is how you burn a day.

Everything here assumes the vocabulary from the concepts ladder: normals and penetration depth (rung 5), the contact manifold (rung 7), the impulse solver and slop (rung 8), the fixed timestep and accumulator (rung 3), and determinism (rung 10). If a term is fuzzy, the dictionary is the fast lookup.

The toolbox at a glance.

Core tools, deeply.

Debug draw (the collider overlay).

What it is. A rendering pass that draws the physics representation of the world, collider outlines, AABBs, sphere/capsule wireframes, broad phase cells, on top of (or instead of) the art. It is the single highest leverage tool in this domain, and the one beginners skip because "the game looks fine."

How a staff engineer actually uses it. Not as a one off. You wire a persistent toggle early and leave the hooks in the shipped build behind a flag, because the collider and the sprite drifting apart is the most common class of "physics bug" that isn't a physics bug at all, it's an authoring bug. The move is to stop trusting the art entirely and only reason about the debug shapes. When a character catches on an invisible corner, you don't theorize about the solver; you turn on the overlay and 80% of the time you see a collider that's a few units bigger than the sprite, an origin offset, or a compound shape with a stray box left in from a copy paste.

One power move. Color code shapes by state: sleeping bodies one color, awake another, actively in contact a third. Now "why won't this body react" and "why won't this stack sleep" become a glance instead of an investigation, you see the body that refuses to sleep flickering awake against its neighbor.

Blind spot. Debug draw shows you geometry and position, never forces or velocity. A shape can be drawn perfectly and still be exploding because of a normal or an impulse you can't see. It also renders end of tick state by default, so it cannot show you the sub tick sweep where a fast body tunneled, the shape was never drawn inside the wall.

The contact / manifold visualizer.

What it is. A specialized debug draw that renders the output of the narrow phase: each contact point as a dot, the collision normal as an arrow from that point, and (if you instrument it) the penetration depth as a label or a scaled line. This is where you see the MTV from rung 5 and the manifold from rung 7.

How a staff engineer actually uses it. The normal arrow is the thing. A staggering share of response bugs, objects that shoot sideways, climb walls, or get sucked into surfaces, are a normal pointing the wrong direction or along the wrong axis (SAT returned an edge axis instead of a face axis). You watch the arrow at the instant of the bad behavior. A normal that points along a surface instead of out of it, or one that flips direction frame to frame, is a smoking gun that sends you straight into the narrow phase code rather than the solver. Second: you watch the number of contact points. A resting box that should have a two point (2D) or four point (3D) manifold but is reporting a single flickering point will jitter no matter how good your solver is, the bug is upstream, in manifold generation or contact caching.

One power move. Persist contact points for a few frames (a short trail) instead of clearing them every tick. Contact identity is what warm starting depends on; if the visualized points teleport around a resting face every tick rather than staying put, your contact IDs aren't stable, warm starting is doing nothing, and that is your jitter, a conclusion you'd never reach from a single frame snapshot.

Blind spot. It shows you the contact the engine found. It says nothing about the contact it missed, the tunneling case, or the deep penetration case where SAT picked the wrong (shallowest) axis and produced a plausible looking but wrong normal. A confident, stable, wrong arrow looks exactly like a correct one.

Deterministic replay and the input recorder.

What it is. A harness that records the exact input stream (and seed, and starting state) and can re drive the simulation to produce a bit identical run. It converts a heisenbug into a fixture.

How a staff engineer actually uses it. This is the tool that separates people who fix intermittent physics bugs from people who pray about them. The instant someone reports "sometimes the ragdoll launches into orbit," the goal is not to understand the launch, it's to capture one. You record continuously in the background (a ring buffer of the last N seconds of input is cheap), and when the bad event happens you dump the buffer. Now you have a seed you can replay a hundred times, step through, and bisect against. Determinism (rung 10) isn't just a networking feature, it's the debugging superpower that makes every other tool on this page repeatable.

One power move. Bisect in the replay, not in the code. Once you can reproduce, binary search the time axis: replay to frame 5000, is the state already corrupt? To 2500? You corner the exact tick the invariant first breaks, often in three or four replays, and only then open the debugger, pointed at one specific tick instead of a live, unreproducible mess.

Blind spot. Replay is only as deterministic as your simulation. If the bug is non determinism, cross platform float drift, iteration order tied to pointer addresses or hash ordering, an uninitialized read, then replay on the same machine may reproduce perfectly while the actual field bug lives in the divergence between machines, which a single machine replay is structurally blind to. When replay "can't reproduce" a field desync, that failure to reproduce is itself the finding.

The frame stepper / time scrubber.

What it is. Manual control over the simulation clock: pause, single tick advance, and ideally scrub backward through recorded states. It turns a real time event you can't perceive into a slideshow you can inspect.

How a staff engineer actually uses it. Physics disasters happen in one tick, a body is fine, then it's at coordinates of 1e18. At 60 Hz you will never see the transition. You reproduce (via replay), scrub to just before the blow up, and single step into it, watching the manifold visualizer and the state probes tick by tick. The failure almost always announces itself one tick early: a penetration depth that suddenly spikes, a normal that flips, a velocity that jumps an order of magnitude before the position does. That one tick early signal is the actual root cause; the explosion is just its echo.

One power move. Pair the stepper with a conditional pause, auto break the sim the tick any body's speed, penetration, or position crosses a sane threshold. Instead of hunting for the bad frame, the simulation freezes itself on it and hands you the crime scene intact.

Blind spot. Stepping changes timing. Anything coupled to wall clock time rather than sim time (a threaded job, an async asset load, a frame rate dependent input smoother) behaves differently under the stepper than at speed, so a bug that only manifests under real time scheduling can vanish the moment you pause, which is itself a clue that the bug is in the timing layer, not the physics.

Timestep / accumulator instrumentation.

What it is. A readout of the loop from rung 3: how many fixed ticks ran this render frame, the leftover accumulator, the raw frame dt, and any clamping that fired. Often just an on screen graph.

How a staff engineer actually uses it. When someone says "it's floaty" or "jumps are higher on the fast PC," this graph is the first thing up. You're looking for two pathologies. One: dt being fed variably into what should be a fixed step, the tell is jump height or projectile range changing with frame rate, and the graph shows a wandering per tick dt instead of a flat line. Two: the spiral of death, one slow frame triggers several catch up ticks, which slow the next frame further; the graph shows ticks per frame climbing (2, 3, 5, 8.) until the clamp saves you or the game stalls. Seeing ticks per frame directly turns a vague "it stutters under load" into "we're running 6 physics ticks per render frame and blowing the budget."

One power move. Log the accumulator leftover and the interpolation alpha together. Micro stutter on a perfectly steady frame rate is usually not the physics at all, it's the render interpolation between ticks being wrong (extrapolating instead of interpolating, or using the wrong alpha), and seeing a healthy fixed dt next to a jittery alpha tells you to stop debugging the solver and go fix the renderer's tween.

Blind spot. It tells you how time was diced, never whether the integrator using those slices is correct. A perfectly flat fixed dt will still let an explicit Euler stiff spring explode (rung 2's pathology). Clean timestep telemetry can coexist with a fundamentally unstable integration scheme.

Energy and momentum probes.

What it is. A running readout of conserved (or near conserved) quantities, total kinetic + potential energy of a closed subsystem, total linear/angular momentum. Cheap to compute, brutally diagnostic.

How a staff engineer actually uses it. Slow motion bugs, a stack that heats up and disassembles over sixty seconds, an orbit that spirals out over minutes, a pendulum that gains amplitude, are invisible frame to frame and obvious on an energy plot. A monotonically rising energy line in a system with no energy input is the signature of an integration or solver defect injecting energy (classic explicit Euler symptom, or an over eager Baumgarte correction from rung 8 pushing bodies apart with more velocity than the penetration warrants). A falling line where it shouldn't means excess damping. The staff move is to treat these curves as invariants you assert on, the same way you'd assert on a checksum.

One power move. Wire an energy/momentum assertion into your headless test suite: run a known closed scenario (two bodies bouncing elastically, restitution 1, no friction) for 10,000 ticks and fail the build if total energy drifts beyond a tolerance. This catches a whole class of integrator and solver regressions that no unit test on a single tick ever would.

Blind spot. Energy is a global aggregate. It tells you the system is bleeding or gaining energy but not which body, which contact, or which line is responsible, a rising curve narrows what kind of bug you have, not where it is. And with restitution 1 or friction present, energy should decrease, so the probe only cleanly diagnoses the conservative sub cases you deliberately construct.

Solver telemetry.

What it is. Instrumentation of the sequential impulse solver from rung 8: iterations run, the residual (how far from satisfied the constraints still are after the last iteration), warm start hit rate, and per contact accumulated impulse.

How a staff engineer actually uses it. Jitter and sponginess at rest are solver convergence stories, and this telemetry tells you which. A residual that's still large after your iteration cap means the solver ran out of budget before satisfying the stack, the fix is more iterations or better warm starting, not a different algorithm. A warm start hit rate near zero means contact IDs aren't stable across ticks (tying back to the manifold visualizer finding), so every tick starts cold and the stack visibly settles then sags each frame. A staff engineer reads these numbers before touching solver constants, because tuning slop and Baumgarte blind is how you trade jitter for sinking and back forever.

One power move. Plot residual vs iteration for a single hard frame. If it's dropping fast then flattening, you're near convergence and a couple more iterations finish the job cheaply. If it's flat from iteration one, more iterations won't help, you have a modeling problem (an over constrained configuration, a mass ratio that's too extreme, a bad contact) and you should go fix that instead of cranking the iteration count and burning frame budget for nothing.

Blind spot. Convergence telemetry assumes the inputs to the solver are correct. A solver can converge beautifully to a wrong answer if the manifold, normal, or masses fed to it are wrong. Green solver numbers do not mean correct physics, only self consistent physics.

CPU profiler and broad phase counters.

What it is. A sampling/instrumenting profiler plus domain specific counters: broad phase pair count, narrow phase test count, active vs sleeping body count, contacts per island.

How a staff engineer actually uses it. Physics performance is dominated by pair explosion (rung 6's O(n²) monster), not by the arithmetic in any one test. So the first number a staff engineer looks at is not a flame graph, it's the candidate pair count out of the broad phase. If narrow phase time is high, the question is almost never "is my SAT slow"; it's "why is the broad phase handing narrow phase 50,000 pairs." A broad phase that's degenerated (everything in one grid cell, a sweep and prune with a bad axis, a BVH that's gone stale) shows up as a pair count wildly out of proportion to the visible clustering.

One power move. Track the ratio of narrow phase tests to actual collisions. A healthy broad phase culls hard, most candidate pairs should survive to narrow phase and collide. A ratio where you run 50,000 narrow tests to find 200 real contacts means the broad phase isn't culling and that's your perf bug, independent of how fast any single test is.

Blind spot. The profiler tells you where time goes, not where correctness went. It will happily show you a fast, smooth 0.8 ms physics frame that is producing subtly wrong results. And sampling profilers miss the rare catastrophic frame, the one tick that ran CCD on 400 bodies and spiked, because it's a statistical outlier the sampler steps right over; you need per frame max time tracking, not averages, to catch spikes.

The headless / batch harness.

What it is. The simulation running with no renderer, no window, driven by scripted input at controlled speed, usable in CI, runnable thousands of times, comparable run to run and machine to machine.

How a staff engineer actually uses it. This is where determinism (rung 10) stops being a claim and becomes a test. You run a scenario headless on two build configs, two platforms, or the same platform twice, and diff the state hash tick by tick. The first tick where the hashes diverge is the exact location of your non determinism, a far more precise instrument than any live playtest. It's also the home for the energy invariant assertions and the "does this input still produce this result" regression suite that guards against solver tuning changes silently altering game feel.

One power move. Hash the full simulation state every tick and store the hash sequence as a golden file. Now any change, a refactor, a compiler upgrade, a "harmless" reordering of a loop, that perturbs the simulation shows up as a golden file diff at the exact tick it first bites, turning invisible determinism regressions into ordinary failing tests.

Blind spot. Headless removes the renderer, the real input timing, and often the threading of the shipping build, so it cannot catch bugs that live in exactly those layers (render interpolation, wall clock coupled input, race conditions between the render and physics threads). A scenario that's perfectly deterministic headless can still desync in the real game if the coupling to the outside world is where the non determinism enters.

Choosing under pressure.

"Objects are jittering / vibrating at rest." Contact visualizer first, count and stability of contact points. Stable multi point manifold? Go to solver telemetry (residual, warm start hit rate). Flickering single point? It's manifold generation or contact IDs, upstream of the solver. Only touch slop/Baumgarte constants after you've confirmed the solver is actually converging on a good manifold. See L08.

"It explodes / launches to infinity." Deterministic replay to capture it, then frame stepper with a conditional break on a sanity threshold to freeze the tick before the blow up. Read the manifold and velocity probes on that one tick. The one tick early signal (a spiking penetration, a flipped normal, a huge impulse) is the root cause. Suspect a deep penetration wrong axis pick (rung 7) or an energy injecting correction (rung 8).

"Feels different / breaks at different frame rates." Timestep instrumentation first, is a variable dt leaking into the fixed step, or is ticks per frame spiraling? Then the accumulator/alpha readout to split "physics is wrong" from "render interpolation is wrong." See L03.

"Fast objects pass through walls." This is tunneling, and no amount of contact visualization helps because the contact was never generated, the shape was never drawn inside the wall. Confirm with the stepper (scrub the trajectory across the surface tick by tick to see the position jump the wall), then it's a CCD / swept test question, not a detection tuning question. See L10.

"It dies at N objects." Profiler and broad phase counters. Look at candidate pair count and the narrow tests to real collisions ratio before the flame graph. The bug is almost always a degenerate broad phase, not slow narrow phase math. See L06.

Setup that pays rent.

The staff move is that the incident is not the time to add instrumentation. Physics bugs are single tick, unreproducible, and invisible in the art, the exact profile of bug you cannot debug reactively. So you build the instrument panel before you need it, and you leave it in.
Wire debug draw on day one, behind a persistent toggle, and never remove it. Collider overlay, AABBs, broad phase cells, contact points with normal arrows, and sleep state coloring. This one investment pre solves the largest category of "physics bugs" (which are authoring bugs) at a glance. Leave the hooks in the shipping build behind a flag, the bug you can reproduce on the QA machine but not yours needs the overlay there.
Record input continuously into a ring buffer from the start. Determinism plus a background recorder means every field bug arrives with a reproduction attached. Retrofitting a recorder after the intermittent bug report is how you spend a week failing to reproduce. Design the sim to be replay driven from the beginning; it's nearly free early and nearly impossible to bolt on late.
Compute energy/momentum probes and full state hashes even when nothing's wrong. Cheap to compute, and they turn slow drift and determinism regressions into CI failures at the tick they first appear instead of playtest mysteries months later. The golden hash test is the single best guard against a solver tuning change silently wrecking game feel.
Expose timestep, accumulator, and solver telemetry as an always available on screen graph. Ticks per frame, per tick dt, interpolation alpha, iterations, residual. When the "floaty on the fast PC" report comes in, you want to read the answer, not start instrumenting from scratch mid incident.
Stand up the headless harness before you need cross platform determinism. Because the day you discover a network desync is the worst possible day to start building the tick by tick state diff tool that finds it. Have it ready, seeded, and hashing.

The pattern across all five: the tools that find physics bugs must exist before the physics bug, because the bug itself is a one frame event that leaves no trace in the thing you can see. Build the panel while it's calm.

See also.
Debugging at staff level, the playbook that drives these instruments
The concepts ladder, the ten rungs these tools serve
The dictionary, fast lookup for any term above./profiling benchmarking/ index.md, the general discipline behind the CPU profiler and broad phase counter work./game performance optimization/ index.md, frame budget and scaling concerns when physics is the bottleneck./game engines/ index.md, what the mature engines' built in physics debuggers give you for free


Part 17. Dictionary.

Game Physics & Collision, Simulating Motion and Contact, Dictionary.

A plain English reference for every term you will encounter climbing from a moving sprite to a production grade physics simulation.

AABB (Axis Aligned Bounding Box)
A rectangle (2D) or box (3D) whose sides are always parallel to the world axes, it never rotates. Because each axis can be tested independently, overlap checks reduce to three simple interval comparisons, making AABBs the cheapest useful bounding volume.

AABB Tree
See Bounding Volume Hierarchy (BVH).

Accumulator Pattern
A technique for running the physics simulation at a fixed timestep while the game renders at a variable rate. Elapsed real time is added to an accumulator; the simulation is stepped in fixed size chunks until the accumulator is depleted, and the leftover time is carried to the next frame.

Anchored / Pinned Point
A particle in a Verlet or PBD simulation whose position is held fixed regardless of constraint solving. Anchors let you hang ropes from ceilings, fix cloth corners, and similar.

Angular Impulse
An instantaneous change in angular momentum (and therefore angular velocity) applied to a rigid body. The rotational equivalent of a linear impulse.

Angular Velocity
The rate at which a rigid body rotates, measured in radians per second (or degrees per second). It is a scalar in 2D and a vector (spin axis + magnitude) in 3D.

Axis of Least Penetration
When using SAT or similar overlap tests, the separating axis along which the measured penetration depth is smallest. This axis gives the most efficient direction to push the objects apart, and its direction becomes the collision normal for the response.

Baumgarte Stabilization
A positional correction method that feeds a fraction of the measured penetration depth back into the velocity constraint each frame, nudging interpenetrating bodies apart over several steps. The fraction (bias factor) must be tuned: too small and bodies sink, too large and they jitter.

Body (Physics Body)
The simulated object that carries mass, position, orientation, velocity, and angular velocity. May be dynamic (fully simulated), kinematic (moved by code, not forces), or static (immovable).

Bounciness
Informal term for the coefficient of restitution. See that entry.

Broad Phase
The first, cheap stage of collision detection. Its job is to quickly eliminate pairs of objects that are obviously too far apart to be touching, producing a short candidate list for the narrow phase. Common approaches: spatial grids, sweep and prune, quadtrees, octrees, and BVHs.

Bounding Volume
A simple shape (sphere, AABB, OBB, capsule) that encloses a complex object and is used as a fast proxy for collision tests. A positive result is cheap; the exact shape is only tested when the bounding volume says "maybe."

Bounding Volume Hierarchy (BVH)
A tree where each node contains a bounding volume that encloses all geometry below it. Collision and raycast queries traverse the tree, pruning entire branches when the bounding volume reports no overlap. BVHs are the dominant broad phase and scene query structure in mature engines (Box2D's dynamic tree, PhysX, Jolt, Bullet all use variants).

Bullet Physics
An open source rigid body and soft body physics library (C++) widely used in games and robotics. It provides discrete and continuous collision detection, constraint solving, and soft body simulation.

Box2D
A popular open source 2D rigid body physics library by Erin Catto. It uses a sequential impulse solver, and its broad phase is a dynamic AABB tree. Godot's 2D physics, many indie games, and several larger titles use it directly or as inspiration.

Capsule
A bounding volume formed by a cylinder capped with hemispheres. Widely used for character controllers because it slides against walls and floors smoothly and is cheap to test against planes and spheres.

Center of Mass
The weighted average position of all mass in a body. Forces applied at the center of mass produce pure translation; forces applied elsewhere also produce torque (rotation).

Character Controller
A kinematic body used to move a player or NPC. It is not simulated by the physics solver; instead, code moves it explicitly each frame and calls a collide and slide routine to prevent overlapping geometry. This gives designers fine control over feel at the cost of not interacting physically with dynamic objects.

Coefficient of Restitution (e)
A dimensionless number from 0 to 1 that describes how much kinetic energy is preserved after a collision along the normal. e = 0 is a perfectly inelastic collision (objects stick together); e = 1 is perfectly elastic (no energy loss). Real materials fall somewhere between.

Collide and Slide
The movement algorithm used by most character controllers. The character attempts its full desired move; if a collision is detected, the remaining motion vector is projected onto the collision surface (slide), and the move is retried. This is repeated up to a small iteration limit.

Collision Island
A group of bodies that are connected by active contacts or joints. Solvers often process islands independently, and sleeping is applied per island: when all bodies in an island are at rest, the entire island can be put to sleep to save CPU.

Collision Layer / Mask
A bitmask system (used in Unity, Godot, Unreal, etc.) that controls which categories of objects are tested against each other. Layers define what an object is; masks define what it collides with.

Collision Manifold
The full description of a contact between two shapes: the collision normal, penetration depth, and one or more contact points. A manifold with multiple contact points (e.g., two polygons sharing an edge) allows a solver to compute stable resting contacts.

Collision Normal
A unit vector pointing from one colliding body toward the other, perpendicular to the contact surface. The impulse during a collision response is applied along this vector.

Compound Shape / Compound Collider
A collision shape built from multiple primitives attached to a single body. Used to approximate complex geometry while keeping all sub shapes convex and cheap to test.

Conservative Advancement
A CCD technique that moves objects forward in time by the maximum safe step (estimated from velocities and geometry), advancing until the gap closes to zero. It is more expensive than swept tests but handles arbitrary shapes.

Contact Point
A specific point on the collision surface where two bodies are touching. Multiple contact points together form the contact manifold, which is needed for stable stacking and resting contacts.

Continuous Collision Detection (CCD)
A family of techniques that test for collision over the entire path an object sweeps through space during a frame, rather than just at the endpoints. CCD prevents fast moving objects from tunneling through thin geometry.

Convergence (Iterative Solvers)
The property of an iterative process approaching the correct answer as iterations increase. In constraint solvers, more iterations produce more accurate results at higher CPU cost; the solver "converges" when additional iterations produce negligible change.

Convex Shape
A shape where a line segment connecting any two points inside the shape stays entirely inside the shape. Convex shapes are the fundamental unit of most collision algorithms because they are cheap to test and allow algorithms like SAT and GJK.

Coordinate Convention
The agreed upon handedness and axis orientation for a coordinate system. Common conventions: Y up right handed (OpenGL, Godot, Box2D), Y up left handed (Unity 3D), Z up right handed (Unreal, Blender). Mixing conventions is a common source of physics bugs.

Coyote Time
A game feel hack: the player retains the ability to jump for a short window (typically 100, 150 ms) after walking off a ledge. Not a physics concept per se, but a standard part of character controller implementation.

Cross Product
A vector operation that takes two 3D vectors and produces a third vector perpendicular to both. Used extensively in 3D collision geometry (e.g., generating face normals, computing edge edge axes for SAT, finding contact tangents).

Damping (Linear / Angular)
A drag like force that reduces velocity proportionally to the current speed, modeling air resistance or internal friction. Applied each frame as a velocity scale down (e.g., v = 0.99) rather than as a real force. Also called drag coefficient or linear damping.

Delta Time (dt)
The elapsed real time (in seconds) between two consecutive frames or simulation ticks. Multiplying velocity by dt gives the correct displacement regardless of frame rate, achieving frame rate independence.

Determinism
The property that a simulation produces bit identical results given the same inputs and initial conditions, across runs and platforms. Requires: fixed timestep, fixed iteration order, and reproducible arithmetic (floating point is platform dependent; fixed point avoids this).

Discrete Collision Detection
Testing for collision only at the endpoints of each frame's motion. Fast and simple, but objects moving faster than their own size per frame can pass through geometry without a collision being detected (tunneling).

Distance Constraint
A rule that two particles must remain a fixed distance apart. Enforced each iteration by moving both particles along their connecting line until the distance matches the target. The basis of Verlet/PBD ropes and cloth.

Dot Product
A scalar operation on two vectors that measures how much they point in the same direction. Heavily used in physics: projecting vectors onto axes (SAT), computing relative velocity along a normal, checking if an angle exceeds a slope limit.

Dynamic Body
A physics body that is fully simulated: forces act on it, it collides with other bodies, and the solver updates its position, velocity, orientation, and angular velocity each tick.

Dynamic Rigid Body
A dynamic body that is treated as a rigid object, it does not deform. The most common type in game physics engines.

EPA (Expanding Polytope Algorithm)
An algorithm that, given a GJK simplex confirming two convex shapes overlap, expands the simplex outward to find the minimum translation vector (penetration depth and normal). It is the standard complement to GJK for computing contact information.

Euler Integration (Explicit / Forward)
The simplest numerical integration method: update velocity using acceleration from the current frame, then update position using the current (old) velocity. It is first order accurate and adds a small amount of energy each step, which accumulates into instability for oscillating systems (springs, orbits).

Fixed Point Arithmetic
Representing numbers as scaled integers instead of floating point. Fixed point arithmetic is deterministic across platforms and compilers (unlike IEEE 754 floats, which can vary by FPU mode or compiler optimization), making it a common choice for lockstep networked game simulations.

Fixed Timestep
Running the physics simulation in equal sized time slices (e.g., 1/60 s or 1/120 s) regardless of how fast the game renders. This makes the simulation stable, reproducible, and deterministic. The standard approach for any non trivial physics simulation.

Force
A vector quantity that causes a change in momentum. In a single body simulation, force divided by mass gives acceleration (F = ma). Forces are accumulated per frame and then cleared after integration.

Frame Rate Independence
The property that a simulation behaves consistently regardless of the render frame rate. Achieved by multiplying displacements by delta time, or, more robustly, by decoupling the physics timestep from the render timestep.

Friction (Coulomb)
A tangential force at a contact that resists sliding. Static friction prevents motion below a threshold force; kinetic (sliding) friction applies once sliding begins, scaled by the normal force and a coefficient. Implemented in impulse based solvers as a clamped tangential impulse.

Game Loop
The central loop of a game: process input, update game state (including physics), then render. It runs continuously, typically targeting 30, 60, or higher frames per second.

GJK (Gilbert, Johnson, Keerthi Algorithm)
An iterative algorithm that determines whether two convex shapes overlap by finding the point in their Minkowski difference closest to the origin. It returns a yes/no answer and a simplex; EPA is then used to extract penetration depth and normal.

Gravity
In game physics, gravity is modeled as a constant downward acceleration (e.g., −9.81 m/s² in Y or Z, depending on convention) added to every dynamic body each frame. It is the most common continuous force in a simulation.

Ground Snapping
A character controller technique that pins the character to sloped or stepped ground when they are in contact with it, preventing them from floating off ramps or jittering on stairs.

Hitscan
A shooting model where a weapon's bullet is resolved as an instantaneous raycast rather than a simulated projectile. Fast and predictable, but cannot model bullet drop or flight time. Common in FPS games.

Impulse
An instantaneous change in momentum (and therefore velocity) applied directly to a body. Used for jump initiation, collision response, and any effect where a continuous force would be inappropriate. Impulse = mass no Δvelocity.

Inertia Tensor
The rotational analog of mass: it describes how resistant a body is to angular acceleration about each axis. In 2D it is a scalar (moment of inertia); in 3D it is a 3 no 3 matrix. Uniform shapes (spheres, boxes, cylinders) have analytical formulas.

Integration
Numerically advancing the state of a simulation (position, velocity) forward in time using derivatives (velocity, acceleration). The choice of integration method affects accuracy, stability, and energy conservation.

Interpenetration
When two simulated bodies overlap in space, the physics engine has failed to keep them separated. Small amounts are tolerated and corrected with positional correction; large interpenetration usually indicates a bug or a timestep that is too large.

Inverse Mass
Stored as 1/mass instead of mass directly. This simplifies impulse calculations (multiply by inverse mass rather than divide) and lets you represent infinite mass / immovable bodies with an inverse mass of 0.

Iterative Relaxation
Solving a system of constraints by repeatedly applying each constraint in turn, cycling until the result is acceptably accurate. Used in PBD/Verlet cloth and ropes, and in sequential impulse rigid body solvers.

Joint / Constraint (Rigid Body)
A rule that restricts the relative motion of two bodies, e.g., a hinge allows rotation on one axis only, a distance joint keeps two bodies a fixed length apart, a motor drives rotation at a target speed. Joints are solved as velocity or position constraints by the physics solver.

Jitter
Rapid, undesired small oscillations in a simulation, a resting object that should be still instead bounces slightly each frame. Usually caused by restitution applied at low relative velocities, insufficient positional correction, or too large a timestep. Remedied by velocity thresholds (restitution bias) and sleeping.

Jolt Physics
A modern open source 3D rigid body physics library (C++) designed for high performance on multi core CPUs. Used in Horizon Forbidden West and other AAA titles, and increasingly adopted as an alternative to Bullet/PhysX in engines like Godot (4.x).

Kinematics
The branch of mechanics that describes motion (position, velocity, acceleration) without considering the forces that cause it. In game physics, a "kinematic body" moves according to scripted or controller driven rules, not solver forces.

Kinematic Body / Kinematic Controller
A physics body that is moved by explicit code (target position or velocity set by a controller) and is not affected by forces or the constraint solver. It can push dynamic bodies but is not pushed by them. Used for player characters, moving platforms, and scripted objects.

Lockstep Networking
A multiplayer architecture where every peer runs the exact same deterministic simulation and exchanges only inputs. All peers' simulations stay in sync without sending state, so determinism is a hard requirement.

Mass
A scalar measure of how much matter an object contains, and thus how resistant it is to acceleration. Higher mass means more force is required to produce the same acceleration (F = ma).

Minimum Translation Vector (MTV)
The shortest vector that, when applied to one of two overlapping shapes, moves them to just barely touching without overlap. Its direction is the collision normal; its magnitude is the penetration depth.

Moment of Inertia
The scalar (2D) or tensor (3D) equivalent of mass for rotation. It depends on how mass is distributed relative to the rotation axis: a hollow cylinder has a higher moment of inertia than a solid one of the same mass.

Narrow Phase
The second, precise stage of collision detection. For each candidate pair produced by the broad phase, the narrow phase runs an exact overlap test and, if touching, computes the collision manifold (normal, depth, contact points).

Net Force
The vector sum of all forces acting on a body in a given frame. Dividing by mass yields the acceleration for that frame.

Newton's First Law (Inertia)
An object at rest stays at rest, and an object in motion continues at constant velocity, unless acted upon by a net external force.

Newton's Second Law (F = ma)
The net force on an object equals its mass times its acceleration. This is the core equation of dynamics in game physics.

Newton's Third Law (Action Reaction)
For every force, there is an equal and opposite reaction force. In collision response, the impulse applied to body A is equal and opposite to the impulse applied to body B.

Normal (Collision Normal)
See Collision Normal.

Numerical Integration
See Integration.

OBB (Oriented Bounding Box)
A box whose orientation can be arbitrary, unlike an AABB, it rotates with the object. OBBs fit rotating objects more tightly than AABBs but require more axes to test in SAT (face normals plus edge edge cross products in 3D).

Octree
The 3D equivalent of a quadtree: space is subdivided into eight child cells at each level. Used as a broad phase spatial index for static geometry or dynamic objects in 3D scenes.

Penetration Depth
The scalar magnitude of interpenetration along the collision normal, how far the two shapes need to be moved apart to stop overlapping. Together with the collision normal it forms the MTV.

Particle
In Verlet/PBD simulations, a point mass with only a position (and implicitly a velocity derived from previous position). Particles connected by distance constraints form ropes, cloth, and ragdolls.

PBD (Position Based Dynamics)
A simulation framework where constraints are enforced by directly moving particle positions each iteration, rather than by computing forces. It is unconditionally stable (does not blow up with large timesteps), making it popular for cloth, hair, and soft bodies in games (PhysX Flex, Nvidia FleX, Unity DOTS cloth).

Penetration
See Interpenetration.

PhysX
Nvidia's proprietary rigid body physics SDK, used in Unity, Unreal Engine, and many other commercial engines. It provides discrete and CCD collision detection, a sequential impulse solver, vehicle simulation, and GPU accelerated particle and soft body simulation.

Positional Correction
Any technique that directly adjusts body positions after the velocity/impulse solve to reduce accumulated penetration. The two main approaches are Baumgarte stabilization (blended into the velocity constraint) and post solve position projection (used in PBD and some impulse solvers).

Position Based Dynamics
See PBD.

Projection (onto an Axis)
Finding the interval min, max that a shape occupies when all its points are projected onto a given axis. Used in SAT to determine whether two shapes are separated on that axis.

Quadtree
A spatial data structure that recursively subdivides 2D space into four quadrants. Used as a broad phase spatial index to quickly find which objects occupy a given region.

Ragdoll
A physically simulated character made of rigid bodies connected by joints (usually hinges, cones, and ball sockets) that approximate the skeleton. When control is released (on death, knockback, etc.) the character falls and drags realistically.

Raycast
A query that tests what a ray (origin + direction) hits in the physics world. Returns the first collision, its point, normal, and the hit body. Used for hitscan weapons, line of sight checks, ground probes, and character footsteps.

Restitution
See Coefficient of Restitution.

Rigid Body
A simulated object that does not deform: distances between all its constituent points remain fixed. The standard model for solid objects in game physics.

Rollback Networking
A multiplayer architecture where each peer runs ahead with its best guess of other players' inputs, then rolls back and re simulates when the real inputs arrive. Requires deterministic simulation and the ability to save/restore simulation state.

Rope (Simulated)
A chain of particles connected by distance constraints. Simulated with Verlet integration or PBD. The number of constraint iterations per frame controls stiffness; more iterations approximate an inextensible rope.

SAT (Separating Axis Theorem)
A theorem stating that two convex shapes do not overlap if and only if there exists an axis along which their projections do not overlap. To test collision, candidate axes are tested (face normals in 2D; face normals plus edge edge cross products in 3D); the shape with the smallest penetration on the axis of least penetration gives the MTV.

Semi Implicit (Symplectic) Euler
A modified Euler integration that updates velocity using current frame acceleration, then updates position using the new velocity (rather than the old one). This small change makes the integrator energy conserving for linear systems, dramatically improving stability for springs and orbits compared to explicit Euler.

Sensor / Trigger
A collision shape that detects overlaps but does not generate an impulse response, objects pass through it. Used to detect entering a zone, picking up items, triggering cutscenes, etc.

Sequential Impulse Solver
A constraint solver that processes contact and joint constraints one at a time in sequence, applying an impulse to satisfy each constraint, and iterates over the full set multiple times. Simple, robust, and parallelizable per island. Used by Box2D, Bullet, PhysX, and Jolt in various forms.

Shapecast / Swept Test
Like a raycast, but the query shape is a volume (sphere, capsule, box) rather than an infinitely thin ray. The shape is swept along a path and the first geometry it would touch is returned. Used by character controllers to detect obstacles before moving and by CCD to prevent tunneling.

Simulation Tick
One execution of the physics update: integrate forces becomes advance velocities becomes advance positions becomes detect and resolve collisions becomes apply positional correction. Synonym: physics step or substep.

Slab Test
The standard algorithm for ray vs. AABB intersection. The ray is intersected with the pair of parallel planes ("slabs") for each axis; the intersection of all three slab intervals gives the entry and exit distances.

Sleeping
An optimization where dynamic bodies that have been at rest below a velocity and angular velocity threshold for several frames are put to sleep. Sleeping bodies are excluded from integration and collision detection until woken by a collision or nearby event.

Slope Limit
A character controller parameter that defines the maximum surface angle the character can walk up. Surfaces steeper than the limit are treated as walls for movement purposes.

Slop (Allowed Penetration)
A small penetration depth that the solver ignores, below which no positional correction is applied. Prevents jitter from continuous tiny corrections when bodies are resting against each other.

Soft Body
A body that deforms during simulation, cloth, ropes, jelly, flesh. Implemented via PBD, mass spring systems, or finite element methods. More expensive than rigid bodies.

Spatial Grid (Uniform Grid)
A broad phase structure that divides space into equal sized cells. Each object is registered in the cells it overlaps; collision candidates are pairs that share a cell. Fast to update for uniformly sized, uniformly distributed objects; degrades when object sizes vary widely.

Spiral of Death
A failure mode in variable timestep physics: a slow frame causes a large dt, which causes a large physics step, which takes longer, producing an even larger dt, until the simulation locks up. Fixed by clamping the maximum delta time consumed per frame.

Spring
A force that pulls two points toward each other proportionally to their distance beyond a rest length (Hooke's Law: F = −k no extension). Springs are simple but require small timesteps or implicit integration to remain stable; distance constraints are preferred for inextensible links in game physics.

State Interpolation / Extrapolation
When the physics tick rate and render rate are decoupled, the rendered position of a body is blended between the previous and current physics state (interpolation with one tick lag) or predicted beyond the latest tick (extrapolation). Interpolation is smoother; extrapolation is lower latency.

Static Body
A body with infinite mass that never moves in response to forces or collisions. Used for terrain, walls, and any immovable world geometry. Internally represented with inverse mass = 0.

Step Offset
A character controller parameter defining the maximum height of a step the character can automatically climb without jumping.

Sub Stepping
Dividing a single simulation frame into multiple smaller fixed steps. Used when a system is too stiff or fast moving for the standard step size to remain stable, at the cost of proportionally more CPU time.

Support Function
A function that, given a direction vector, returns the point on a convex shape furthest in that direction. GJK and EPA are built on support functions and work for any convex shape that has one (spheres, boxes, convex hulls, Minkowski sums).

Sweep and Prune (Sort and Sweep)
A broad phase algorithm that maintains sorted lists of AABB interval start and end points on each axis. Only pairs whose intervals overlap on all axes are candidates. Efficient when the list is mostly sorted from the previous frame (insertion sort is nearly O(n) for small changes).

Symplectic Euler
See Semi Implicit Euler.

Timestep
The duration of one physics simulation step. The fixed timestep is chosen to balance stability and performance; typical values are 1/60 s (60 Hz) or 1/120 s (120 Hz). Substep systems use smaller values for stiff simulations.

Torque
A rotational force, the tendency of a force to cause angular acceleration about a center of mass. Torque = r no F, where r is the offset from the center of mass to the force application point.

Trigger
See Sensor / Trigger.

Tunneling
The failure mode where a fast moving object passes through thin geometry in a single frame without a collision being detected. Caused by discrete collision detection. Solved by CCD techniques (swept tests, conservative advancement, speculative contacts).

Unity Physics / PhysX (Unity)
Unity uses Nvidia PhysX as its default 3D physics backend. Unity also offers a DOTS based deterministic physics package (Unity Physics) built on Havok or a custom solver, used for networked and data oriented simulations.

Unreal Engine Chaos
The physics engine built into Unreal Engine 5. It provides rigid body simulation, destruction, cloth, and vehicles, and is designed to support deterministic simulation for networked play.

Variable Timestep
Using the actual elapsed time (dt) each frame rather than a fixed step. Simple to implement but produces non deterministic, potentially unstable simulations when dt fluctuates. Acceptable for simple particle effects; unsuitable for constraint heavy or networked simulations.

Velocity
A vector quantity describing the rate of change of position: direction of motion plus speed. In game physics, velocity is integrated each tick to advance position.

Velocity Verlet
A variant of Verlet integration that stores velocity explicitly alongside position, improving accuracy when forces vary with time. Equivalent to semi implicit Euler under constant forces, but more accurate otherwise.

Verlet Integration
A numerical integration scheme that derives the current velocity implicitly from the difference between the current and previous positions, rather than storing velocity as a separate variable. Very stable for constraint based systems and naturally damps energy slightly. Foundation of most Verlet/PBD cloth and rope simulations.

Warm Starting
Seeding an iterative constraint solver at the start of a frame with the impulses computed during the previous frame. Because contacts change slowly, these are good initial guesses that reduce the number of iterations needed to reach a stable solution.

World Units
The unit system used inside the physics simulation (meters, centimeters, game specific). Distinct from screen pixels. Physics engines are tuned for objects in the range of roughly 0.1, 10 meters; objects that are far larger or smaller (or that use unrealistic unit scales) can produce unstable simulations.
