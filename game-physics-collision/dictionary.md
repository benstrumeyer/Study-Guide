# Game Physics & Collision — Simulating Motion and Contact — Dictionary

A plain-English reference for every term you will encounter climbing from a moving sprite to a production-grade physics simulation.

---

**AABB (Axis-Aligned Bounding Box)**
A rectangle (2D) or box (3D) whose sides are always parallel to the world axes — it never rotates. Because each axis can be tested independently, overlap checks reduce to three simple interval comparisons, making AABBs the cheapest useful bounding volume.

**AABB Tree**
See *Bounding Volume Hierarchy (BVH)*.

**Accumulator Pattern**
A technique for running the physics simulation at a fixed timestep while the game renders at a variable rate. Elapsed real time is added to an accumulator; the simulation is stepped in fixed-size chunks until the accumulator is depleted, and the leftover time is carried to the next frame.

**Anchored / Pinned Point**
A particle in a Verlet or PBD simulation whose position is held fixed regardless of constraint solving. Anchors let you hang ropes from ceilings, fix cloth corners, and similar.

**Angular Impulse**
An instantaneous change in angular momentum (and therefore angular velocity) applied to a rigid body. The rotational equivalent of a linear impulse.

**Angular Velocity**
The rate at which a rigid body rotates, measured in radians per second (or degrees per second). It is a scalar in 2D and a vector (spin axis + magnitude) in 3D.

**Axis of Least Penetration**
When using SAT or similar overlap tests, the separating axis along which the measured penetration depth is smallest. This axis gives the most efficient direction to push the objects apart, and its direction becomes the collision normal for the response.

**Baumgarte Stabilization**
A positional-correction method that feeds a fraction of the measured penetration depth back into the velocity constraint each frame, nudging interpenetrating bodies apart over several steps. The fraction (bias factor) must be tuned: too small and bodies sink, too large and they jitter.

**Body (Physics Body)**
The simulated object that carries mass, position, orientation, velocity, and angular velocity. May be *dynamic* (fully simulated), *kinematic* (moved by code, not forces), or *static* (immovable).

**Bounciness**
Informal term for the *coefficient of restitution*. See that entry.

**Broad Phase**
The first, cheap stage of collision detection. Its job is to quickly eliminate pairs of objects that are obviously too far apart to be touching, producing a short candidate list for the narrow phase. Common approaches: spatial grids, sweep-and-prune, quadtrees, octrees, and BVHs.

**Bounding Volume**
A simple shape (sphere, AABB, OBB, capsule) that encloses a complex object and is used as a fast proxy for collision tests. A positive result is cheap; the exact shape is only tested when the bounding volume says "maybe."

**Bounding Volume Hierarchy (BVH)**
A tree where each node contains a bounding volume that encloses all geometry below it. Collision and raycast queries traverse the tree, pruning entire branches when the bounding volume reports no overlap. BVHs are the dominant broad-phase and scene-query structure in mature engines (Box2D's dynamic tree, PhysX, Jolt, Bullet all use variants).

**Bullet Physics**
An open-source rigid-body and soft-body physics library (C++) widely used in games and robotics. It provides discrete and continuous collision detection, constraint solving, and soft-body simulation.

**Box2D**
A popular open-source 2D rigid-body physics library by Erin Catto. It uses a sequential-impulse solver, and its broad-phase is a dynamic AABB tree. Godot's 2D physics, many indie games, and several larger titles use it directly or as inspiration.

**Capsule**
A bounding volume formed by a cylinder capped with hemispheres. Widely used for character controllers because it slides against walls and floors smoothly and is cheap to test against planes and spheres.

**Center of Mass**
The weighted average position of all mass in a body. Forces applied at the center of mass produce pure translation; forces applied elsewhere also produce torque (rotation).

**Character Controller**
A kinematic body used to move a player or NPC. It is not simulated by the physics solver; instead, code moves it explicitly each frame and calls a *collide-and-slide* routine to prevent overlapping geometry. This gives designers fine control over feel at the cost of not interacting physically with dynamic objects.

**Coefficient of Restitution (e)**
A dimensionless number from 0 to 1 that describes how much kinetic energy is preserved after a collision along the normal. e = 0 is a perfectly inelastic collision (objects stick together); e = 1 is perfectly elastic (no energy loss). Real materials fall somewhere between.

**Collide-and-Slide**
The movement algorithm used by most character controllers. The character attempts its full desired move; if a collision is detected, the remaining motion vector is projected onto the collision surface (slide), and the move is retried. This is repeated up to a small iteration limit.

**Collision Island**
A group of bodies that are connected by active contacts or joints. Solvers often process islands independently, and sleeping is applied per-island: when all bodies in an island are at rest, the entire island can be put to sleep to save CPU.

**Collision Layer / Mask**
A bitmask system (used in Unity, Godot, Unreal, etc.) that controls which categories of objects are tested against each other. Layers define what an object is; masks define what it collides with.

**Collision Manifold**
The full description of a contact between two shapes: the collision normal, penetration depth, and one or more contact points. A manifold with multiple contact points (e.g., two polygons sharing an edge) allows a solver to compute stable resting contacts.

**Collision Normal**
A unit vector pointing from one colliding body toward the other, perpendicular to the contact surface. The impulse during a collision response is applied along this vector.

**Compound Shape / Compound Collider**
A collision shape built from multiple primitives attached to a single body. Used to approximate complex geometry while keeping all sub-shapes convex and cheap to test.

**Conservative Advancement**
A CCD technique that moves objects forward in time by the maximum safe step (estimated from velocities and geometry), advancing until the gap closes to zero. It is more expensive than swept tests but handles arbitrary shapes.

**Contact Point**
A specific point on the collision surface where two bodies are touching. Multiple contact points together form the contact manifold, which is needed for stable stacking and resting contacts.

**Continuous Collision Detection (CCD)**
A family of techniques that test for collision over the entire path an object sweeps through space during a frame, rather than just at the endpoints. CCD prevents fast-moving objects from tunneling through thin geometry.

**Convergence (Iterative Solvers)**
The property of an iterative process approaching the correct answer as iterations increase. In constraint solvers, more iterations produce more accurate results at higher CPU cost; the solver "converges" when additional iterations produce negligible change.

**Convex Shape**
A shape where a line segment connecting any two points inside the shape stays entirely inside the shape. Convex shapes are the fundamental unit of most collision algorithms because they are cheap to test and allow algorithms like SAT and GJK.

**Coordinate Convention**
The agreed-upon handedness and axis orientation for a coordinate system. Common conventions: Y-up right-handed (OpenGL, Godot, Box2D), Y-up left-handed (Unity 3D), Z-up right-handed (Unreal, Blender). Mixing conventions is a common source of physics bugs.

**Coyote Time**
A game-feel hack: the player retains the ability to jump for a short window (typically 100–150 ms) after walking off a ledge. Not a physics concept per se, but a standard part of character controller implementation.

**Cross Product**
A vector operation that takes two 3D vectors and produces a third vector perpendicular to both. Used extensively in 3D collision geometry (e.g., generating face normals, computing edge-edge axes for SAT, finding contact tangents).

**Damping (Linear / Angular)**
A drag-like force that reduces velocity proportionally to the current speed, modeling air resistance or internal friction. Applied each frame as a velocity scale-down (e.g., v *= 0.99) rather than as a real force. Also called *drag coefficient* or *linear damping*.

**Delta Time (dt)**
The elapsed real time (in seconds) between two consecutive frames or simulation ticks. Multiplying velocity by dt gives the correct displacement regardless of frame rate, achieving frame-rate independence.

**Determinism**
The property that a simulation produces bit-identical results given the same inputs and initial conditions, across runs and platforms. Requires: fixed timestep, fixed iteration order, and reproducible arithmetic (floating-point is platform-dependent; fixed-point avoids this).

**Discrete Collision Detection**
Testing for collision only at the endpoints of each frame's motion. Fast and simple, but objects moving faster than their own size per frame can pass through geometry without a collision being detected (*tunneling*).

**Distance Constraint**
A rule that two particles must remain a fixed distance apart. Enforced each iteration by moving both particles along their connecting line until the distance matches the target. The basis of Verlet/PBD ropes and cloth.

**Dot Product**
A scalar operation on two vectors that measures how much they point in the same direction. Heavily used in physics: projecting vectors onto axes (SAT), computing relative velocity along a normal, checking if an angle exceeds a slope limit.

**Dynamic Body**
A physics body that is fully simulated: forces act on it, it collides with other bodies, and the solver updates its position, velocity, orientation, and angular velocity each tick.

**Dynamic Rigid Body**
A dynamic body that is treated as a rigid object — it does not deform. The most common type in game physics engines.

**EPA (Expanding Polytope Algorithm)**
An algorithm that, given a GJK simplex confirming two convex shapes overlap, expands the simplex outward to find the minimum translation vector (penetration depth and normal). It is the standard complement to GJK for computing contact information.

**Euler Integration (Explicit / Forward)**
The simplest numerical integration method: update velocity using acceleration from the current frame, then update position using the current (old) velocity. It is first-order accurate and adds a small amount of energy each step, which accumulates into instability for oscillating systems (springs, orbits).

**Fixed-Point Arithmetic**
Representing numbers as scaled integers instead of floating-point. Fixed-point arithmetic is deterministic across platforms and compilers (unlike IEEE 754 floats, which can vary by FPU mode or compiler optimization), making it a common choice for lockstep-networked game simulations.

**Fixed Timestep**
Running the physics simulation in equal-sized time slices (e.g., 1/60 s or 1/120 s) regardless of how fast the game renders. This makes the simulation stable, reproducible, and deterministic. The standard approach for any non-trivial physics simulation.

**Force**
A vector quantity that causes a change in momentum. In a single-body simulation, force divided by mass gives acceleration (F = ma). Forces are accumulated per frame and then cleared after integration.

**Frame-Rate Independence**
The property that a simulation behaves consistently regardless of the render frame rate. Achieved by multiplying displacements by delta time, or — more robustly — by decoupling the physics timestep from the render timestep.

**Friction (Coulomb)**
A tangential force at a contact that resists sliding. Static friction prevents motion below a threshold force; kinetic (sliding) friction applies once sliding begins, scaled by the normal force and a coefficient. Implemented in impulse-based solvers as a clamped tangential impulse.

**Game Loop**
The central loop of a game: process input, update game state (including physics), then render. It runs continuously, typically targeting 30, 60, or higher frames per second.

**GJK (Gilbert–Johnson–Keerthi Algorithm)**
An iterative algorithm that determines whether two convex shapes overlap by finding the point in their Minkowski difference closest to the origin. It returns a yes/no answer and a simplex; EPA is then used to extract penetration depth and normal.

**Gravity**
In game physics, gravity is modeled as a constant downward acceleration (e.g., −9.81 m/s² in Y or Z, depending on convention) added to every dynamic body each frame. It is the most common continuous force in a simulation.

**Ground Snapping**
A character-controller technique that pins the character to sloped or stepped ground when they are in contact with it, preventing them from floating off ramps or jittering on stairs.

**Hitscan**
A shooting model where a weapon's bullet is resolved as an instantaneous raycast rather than a simulated projectile. Fast and predictable, but cannot model bullet drop or flight time. Common in FPS games.

**Impulse**
An instantaneous change in momentum (and therefore velocity) applied directly to a body. Used for jump initiation, collision response, and any effect where a continuous force would be inappropriate. Impulse = mass × Δvelocity.

**Inertia Tensor**
The rotational analog of mass: it describes how resistant a body is to angular acceleration about each axis. In 2D it is a scalar (moment of inertia); in 3D it is a 3×3 matrix. Uniform shapes (spheres, boxes, cylinders) have analytical formulas.

**Integration**
Numerically advancing the state of a simulation (position, velocity) forward in time using derivatives (velocity, acceleration). The choice of integration method affects accuracy, stability, and energy conservation.

**Interpenetration**
When two simulated bodies overlap in space — the physics engine has failed to keep them separated. Small amounts are tolerated and corrected with positional correction; large interpenetration usually indicates a bug or a timestep that is too large.

**Inverse Mass**
Stored as 1/mass instead of mass directly. This simplifies impulse calculations (multiply by inverse mass rather than divide) and lets you represent infinite-mass / immovable bodies with an inverse mass of 0.

**Iterative Relaxation**
Solving a system of constraints by repeatedly applying each constraint in turn, cycling until the result is acceptably accurate. Used in PBD/Verlet cloth and ropes, and in sequential-impulse rigid-body solvers.

**Joint / Constraint (Rigid Body)**
A rule that restricts the relative motion of two bodies — e.g., a hinge allows rotation on one axis only, a distance joint keeps two bodies a fixed length apart, a motor drives rotation at a target speed. Joints are solved as velocity or position constraints by the physics solver.

**Jitter**
Rapid, undesired small oscillations in a simulation — a resting object that should be still instead bounces slightly each frame. Usually caused by restitution applied at low relative velocities, insufficient positional correction, or too-large a timestep. Remedied by velocity thresholds (restitution bias) and sleeping.

**Jolt Physics**
A modern open-source 3D rigid-body physics library (C++) designed for high performance on multi-core CPUs. Used in Horizon Forbidden West and other AAA titles, and increasingly adopted as an alternative to Bullet/PhysX in engines like Godot (4.x).

**Kinematics**
The branch of mechanics that describes motion (position, velocity, acceleration) without considering the forces that cause it. In game physics, a "kinematic body" moves according to scripted or controller-driven rules, not solver forces.

**Kinematic Body / Kinematic Controller**
A physics body that is moved by explicit code (target position or velocity set by a controller) and is not affected by forces or the constraint solver. It can push dynamic bodies but is not pushed by them. Used for player characters, moving platforms, and scripted objects.

**Lockstep Networking**
A multiplayer architecture where every peer runs the exact same deterministic simulation and exchanges only inputs. All peers' simulations stay in sync without sending state, so determinism is a hard requirement.

**Mass**
A scalar measure of how much matter an object contains, and thus how resistant it is to acceleration. Higher mass means more force is required to produce the same acceleration (F = ma).

**Minimum Translation Vector (MTV)**
The shortest vector that, when applied to one of two overlapping shapes, moves them to just barely touching without overlap. Its direction is the collision normal; its magnitude is the penetration depth.

**Moment of Inertia**
The scalar (2D) or tensor (3D) equivalent of mass for rotation. It depends on how mass is distributed relative to the rotation axis: a hollow cylinder has a higher moment of inertia than a solid one of the same mass.

**Narrow Phase**
The second, precise stage of collision detection. For each candidate pair produced by the broad phase, the narrow phase runs an exact overlap test and, if touching, computes the collision manifold (normal, depth, contact points).

**Net Force**
The vector sum of all forces acting on a body in a given frame. Dividing by mass yields the acceleration for that frame.

**Newton's First Law (Inertia)**
An object at rest stays at rest, and an object in motion continues at constant velocity, unless acted upon by a net external force.

**Newton's Second Law (F = ma)**
The net force on an object equals its mass times its acceleration. This is the core equation of dynamics in game physics.

**Newton's Third Law (Action-Reaction)**
For every force, there is an equal and opposite reaction force. In collision response, the impulse applied to body A is equal and opposite to the impulse applied to body B.

**Normal (Collision Normal)**
See *Collision Normal*.

**Numerical Integration**
See *Integration*.

**OBB (Oriented Bounding Box)**
A box whose orientation can be arbitrary — unlike an AABB, it rotates with the object. OBBs fit rotating objects more tightly than AABBs but require more axes to test in SAT (face normals plus edge-edge cross products in 3D).

**Octree**
The 3D equivalent of a quadtree: space is subdivided into eight child cells at each level. Used as a broad-phase spatial index for static geometry or dynamic objects in 3D scenes.

**Penetration Depth**
The scalar magnitude of interpenetration along the collision normal — how far the two shapes need to be moved apart to stop overlapping. Together with the collision normal it forms the MTV.

**Particle**
In Verlet/PBD simulations, a point mass with only a position (and implicitly a velocity derived from previous position). Particles connected by distance constraints form ropes, cloth, and ragdolls.

**PBD (Position-Based Dynamics)**
A simulation framework where constraints are enforced by directly moving particle positions each iteration, rather than by computing forces. It is unconditionally stable (does not blow up with large timesteps), making it popular for cloth, hair, and soft bodies in games (PhysX Flex, Nvidia FleX, Unity DOTS cloth).

**Penetration**
See *Interpenetration*.

**PhysX**
Nvidia's proprietary rigid-body physics SDK, used in Unity, Unreal Engine, and many other commercial engines. It provides discrete and CCD collision detection, a sequential-impulse solver, vehicle simulation, and GPU-accelerated particle and soft-body simulation.

**Positional Correction**
Any technique that directly adjusts body positions after the velocity/impulse solve to reduce accumulated penetration. The two main approaches are Baumgarte stabilization (blended into the velocity constraint) and post-solve position projection (used in PBD and some impulse solvers).

**Position-Based Dynamics**
See *PBD*.

**Projection (onto an Axis)**
Finding the interval [min, max] that a shape occupies when all its points are projected onto a given axis. Used in SAT to determine whether two shapes are separated on that axis.

**Quadtree**
A spatial data structure that recursively subdivides 2D space into four quadrants. Used as a broad-phase spatial index to quickly find which objects occupy a given region.

**Ragdoll**
A physically simulated character made of rigid bodies connected by joints (usually hinges, cones, and ball sockets) that approximate the skeleton. When control is released (on death, knockback, etc.) the character falls and drags realistically.

**Raycast**
A query that tests what a ray (origin + direction) hits in the physics world. Returns the first collision, its point, normal, and the hit body. Used for hitscan weapons, line-of-sight checks, ground probes, and character footsteps.

**Restitution**
See *Coefficient of Restitution*.

**Rigid Body**
A simulated object that does not deform: distances between all its constituent points remain fixed. The standard model for solid objects in game physics.

**Rollback Networking**
A multiplayer architecture where each peer runs ahead with its best guess of other players' inputs, then rolls back and re-simulates when the real inputs arrive. Requires deterministic simulation and the ability to save/restore simulation state.

**Rope (Simulated)**
A chain of particles connected by distance constraints. Simulated with Verlet integration or PBD. The number of constraint iterations per frame controls stiffness; more iterations approximate an inextensible rope.

**SAT (Separating Axis Theorem)**
A theorem stating that two convex shapes do not overlap if and only if there exists an axis along which their projections do not overlap. To test collision, candidate axes are tested (face normals in 2D; face normals plus edge-edge cross products in 3D); the shape with the smallest penetration on the axis of least penetration gives the MTV.

**Semi-Implicit (Symplectic) Euler**
A modified Euler integration that updates velocity using current-frame acceleration, then updates position using the *new* velocity (rather than the old one). This small change makes the integrator energy-conserving for linear systems, dramatically improving stability for springs and orbits compared to explicit Euler.

**Sensor / Trigger**
A collision shape that detects overlaps but does not generate an impulse response — objects pass through it. Used to detect entering a zone, picking up items, triggering cutscenes, etc.

**Sequential Impulse Solver**
A constraint solver that processes contact and joint constraints one at a time in sequence, applying an impulse to satisfy each constraint, and iterates over the full set multiple times. Simple, robust, and parallelizable per island. Used by Box2D, Bullet, PhysX, and Jolt in various forms.

**Shapecast / Swept Test**
Like a raycast, but the query shape is a volume (sphere, capsule, box) rather than an infinitely thin ray. The shape is swept along a path and the first geometry it would touch is returned. Used by character controllers to detect obstacles before moving and by CCD to prevent tunneling.

**Simulation Tick**
One execution of the physics update: integrate forces → advance velocities → advance positions → detect and resolve collisions → apply positional correction. Synonym: *physics step* or *substep*.

**Slab Test**
The standard algorithm for ray vs. AABB intersection. The ray is intersected with the pair of parallel planes ("slabs") for each axis; the intersection of all three slab intervals gives the entry and exit distances.

**Sleeping**
An optimization where dynamic bodies that have been at rest below a velocity and angular-velocity threshold for several frames are put to sleep. Sleeping bodies are excluded from integration and collision detection until woken by a collision or nearby event.

**Slope Limit**
A character-controller parameter that defines the maximum surface angle the character can walk up. Surfaces steeper than the limit are treated as walls for movement purposes.

**Slop (Allowed Penetration)**
A small penetration depth that the solver ignores, below which no positional correction is applied. Prevents jitter from continuous tiny corrections when bodies are resting against each other.

**Soft Body**
A body that deforms during simulation — cloth, ropes, jelly, flesh. Implemented via PBD, mass-spring systems, or finite-element methods. More expensive than rigid bodies.

**Spatial Grid (Uniform Grid)**
A broad-phase structure that divides space into equal-sized cells. Each object is registered in the cells it overlaps; collision candidates are pairs that share a cell. Fast to update for uniformly-sized, uniformly-distributed objects; degrades when object sizes vary widely.

**Spiral of Death**
A failure mode in variable-timestep physics: a slow frame causes a large dt, which causes a large physics step, which takes longer, producing an even larger dt, until the simulation locks up. Fixed by clamping the maximum delta time consumed per frame.

**Spring**
A force that pulls two points toward each other proportionally to their distance beyond a rest length (Hooke's Law: F = −k × extension). Springs are simple but require small timesteps or implicit integration to remain stable; distance constraints are preferred for inextensible links in game physics.

**State Interpolation / Extrapolation**
When the physics tick rate and render rate are decoupled, the rendered position of a body is blended between the previous and current physics state (interpolation with one-tick lag) or predicted beyond the latest tick (extrapolation). Interpolation is smoother; extrapolation is lower latency.

**Static Body**
A body with infinite mass that never moves in response to forces or collisions. Used for terrain, walls, and any immovable world geometry. Internally represented with inverse mass = 0.

**Step Offset**
A character-controller parameter defining the maximum height of a step the character can automatically climb without jumping.

**Sub-Stepping**
Dividing a single simulation frame into multiple smaller fixed steps. Used when a system is too stiff or fast-moving for the standard step size to remain stable, at the cost of proportionally more CPU time.

**Support Function**
A function that, given a direction vector, returns the point on a convex shape furthest in that direction. GJK and EPA are built on support functions and work for any convex shape that has one (spheres, boxes, convex hulls, Minkowski sums).

**Sweep-and-Prune (Sort-and-Sweep)**
A broad-phase algorithm that maintains sorted lists of AABB interval start and end points on each axis. Only pairs whose intervals overlap on all axes are candidates. Efficient when the list is mostly sorted from the previous frame (insertion sort is nearly O(n) for small changes).

**Symplectic Euler**
See *Semi-Implicit Euler*.

**Timestep**
The duration of one physics simulation step. The fixed timestep is chosen to balance stability and performance; typical values are 1/60 s (60 Hz) or 1/120 s (120 Hz). Substep systems use smaller values for stiff simulations.

**Torque**
A rotational force — the tendency of a force to cause angular acceleration about a center of mass. Torque = r × F, where r is the offset from the center of mass to the force application point.

**Trigger**
See *Sensor / Trigger*.

**Tunneling**
The failure mode where a fast-moving object passes through thin geometry in a single frame without a collision being detected. Caused by discrete collision detection. Solved by CCD techniques (swept tests, conservative advancement, speculative contacts).

**Unity Physics / PhysX (Unity)**
Unity uses Nvidia PhysX as its default 3D physics backend. Unity also offers a DOTS-based deterministic physics package (Unity Physics) built on Havok or a custom solver, used for networked and data-oriented simulations.

**Unreal Engine Chaos**
The physics engine built into Unreal Engine 5. It provides rigid-body simulation, destruction, cloth, and vehicles, and is designed to support deterministic simulation for networked play.

**Variable Timestep**
Using the actual elapsed time (dt) each frame rather than a fixed step. Simple to implement but produces non-deterministic, potentially unstable simulations when dt fluctuates. Acceptable for simple particle effects; unsuitable for constraint-heavy or networked simulations.

**Velocity**
A vector quantity describing the rate of change of position: direction of motion plus speed. In game physics, velocity is integrated each tick to advance position.

**Velocity Verlet**
A variant of Verlet integration that stores velocity explicitly alongside position, improving accuracy when forces vary with time. Equivalent to semi-implicit Euler under constant forces, but more accurate otherwise.

**Verlet Integration**
A numerical integration scheme that derives the current velocity implicitly from the difference between the current and previous positions, rather than storing velocity as a separate variable. Very stable for constraint-based systems and naturally damps energy slightly. Foundation of most Verlet/PBD cloth and rope simulations.

**Warm Starting**
Seeding an iterative constraint solver at the start of a frame with the impulses computed during the previous frame. Because contacts change slowly, these are good initial guesses that reduce the number of iterations needed to reach a stable solution.

**World Units**
The unit system used inside the physics simulation (meters, centimeters, game-specific). Distinct from screen pixels. Physics engines are tuned for objects in the range of roughly 0.1–10 meters; objects that are far larger or smaller (or that use unrealistic unit scales) can produce unstable simulations.
