# Game Physics & Collision — Simulating Motion and Contact

This is a ten-level course on how games make things move and touch each other believably: from a sprite gliding across the screen, to gravity and jumps, to stable numerical integration, to ropes and cloth, to detecting collisions, to scaling that detection to thousands of objects, to handling arbitrary rotated shapes, to making things bounce and slide and stack, to building player controllers that feel good instead of obeying physics literally, and finally to making a whole simulation deterministic and stable at production scale. By the end you can explain, and largely implement, everything a Box2D/PhysX/Jolt-class physics engine does internally, and you'll have the judgment to know when to write your own code versus reach for one of those engines.

Each level stacks on the level below — the vocabulary and intuitions genuinely compound. A shaky grasp of delta time at Level 1 will quietly corrupt your understanding of accumulator loops at Level 3; a shaky grasp of impulses at Level 8 will make character controllers at Level 9 feel like magic instead of engineering.

**How to use this lesson:** Read it top to bottom once for the shape of the whole arc, then come back level by level and try to produce each level's "Prove it" artifact yourself before reading how it's done. Ask questions out loud as you go — voice interruptions are the point of this format. Treat the Glossary as a quick-reference you can ask about at any time.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Move an object at a constant speed that's identical regardless of frame rate |
| 2 | Beginner | Apply forces, gravity, and impulses via explicit Euler integration |
| 3 | Novice | Stabilize integration with semi-implicit Euler and a fixed timestep |
| 4 | Novice | Simulate ropes/cloth with Verlet integration and position-based constraints |
| 5 | Intermediate | Detect and resolve overlap between AABBs and circles/spheres |
| 6 | Intermediate | Scale collision detection with broad/narrow phase and run raycasts |
| 7 | Advanced | Detect collision between arbitrary convex shapes with SAT and build contact manifolds |
| 8 | Advanced | Resolve contacts with impulses, restitution, friction, and stable stacking |
| 9 | Expert | Build kinematic character controllers; judge engine vs custom physics |
| 10 | Master | Make simulation deterministic, tunneling-free, and performant at scale |

---

## Level 1 — The Game Loop and Moving a Thing

**Capability:** You can explain the game loop, demonstrate the "moves faster at higher framerate" bug, and fix it — producing an object that glides at a constant real-world speed regardless of whether the game runs at 30, 60, or 300 fps.

**Concept cluster:** the game loop (update then render); the simulation tick/frame; delta time (dt) as seconds-per-frame; position and velocity as vectors; updating position by velocity × dt; frame-rate independence; world units vs. screen pixels and coordinate conventions; kinematics vs. dynamics.

**Teaching**

A game is an infinite loop: each pass is a **frame**, and each frame does **update** (advance simulation state) then **render** (paint it). The update always comes first — you compute truth, then you draw perception. Each call to update is a **tick**.

The single most important number in real-time simulation is **delta time (dt)**: the number of real seconds elapsed since the last tick. At 60 fps, dt ≈ 0.0167s; at 30 fps, dt ≈ 0.0333s; at 144 fps, dt ≈ 0.0069s. The fundamental kinematic update equation is:

```
position = position + velocity * dt
```

This one line is **frame-rate independence**: an object at 200 units/sec covers exactly 200 units in one real second whether that second contained 30 ticks or 300 — because each tick's distance is scaled by however much real time that tick actually represents. The classic beginner bug is writing `position += velocity` (no `* dt`) — the object then moves N units *per frame*, so it runs 2x too fast at 2x the frame rate. A frequently paired bug: getting dt in milliseconds and forgetting to divide by 1000, causing the object to teleport.

Position and velocity are **vectors** — `(x, y)` in 2D, adding component-wise, scaling by a scalar. Velocity's magnitude is speed; its direction is direction of travel. Don't confuse a scalar "speed" with a vector "velocity" — if you want direction-plus-speed from user input, normalize the input direction to a unit vector first, then multiply by speed.

Your simulation runs in **world units** (meters, tiles, whatever you choose — pick one and keep 1 unit ≈ 1 meter for later compatibility with gravity constants), completely separate from **screen pixels**; the renderer's job is translating world coordinates to pixels via a camera transform. Watch your **coordinate convention** — some frameworks have y pointing down (Canvas, many 2D engines), others up (OpenGL-style, most 3D engines) — mixing conventions is a classic bug source.

Finally: this whole level is **kinematics** — describing motion without asking what causes it. You set a velocity directly and the object moves. **Dynamics** — where forces cause acceleration which causes velocity change — begins at Level 2. In engine terms, a "kinematic body" is moved directly by code; a "dynamic body"/"rigidbody" is moved by the solver applying forces.

A practical corollary that shows up constantly: always clamp dt to a maximum (e.g., 0.05s) before using it, so that a lag spike, alt-tab, or breakpoint doesn't cause velocity × dt to teleport the object across the map.

**Prove it:** Make an object glide across the screen at a constant real-world speed (e.g. 200 units/sec) that looks identical whether the game runs at 30, 60, or 144 fps.

---

## Level 2 — Forces, Acceleration, and Explicit Euler

**Capability:** Given a list of forces, sum them, divide by mass to get acceleration, and step velocity then position forward each frame with explicit Euler. Produce a convincing gravity arc, distinguish continuous forces from instantaneous impulses, and add drag so objects reach a terminal velocity.

**Concept cluster:** Newton's three laws; mass; force as a vector; acceleration = force/mass (F=ma); gravity as constant downward acceleration; accumulating forces into a net force per frame; explicit (forward) Euler integration; impulses vs. continuous forces; linear drag/damping.

**Teaching**

**Newton's First Law (inertia):** an object with no net force keeps its velocity unchanged — this is why, absent code that acts on it, velocity persists. **Second Law (F=ma):** force doesn't touch position directly — it changes acceleration, which changes velocity, which changes position. That's the chain: force → acceleration → velocity → position, and it's why heavier objects (more mass) need proportionally more force for the same acceleration. In code you compute `acceleration = net_force / mass` — and since you divide by mass every frame, it's common to store **inverse mass** (1/mass) instead, both for speed and because an infinite-mass (static) object can then simply have inverse mass = 0, cleanly preventing any force from moving it. **Third Law (action/reaction):** forces come in equal-and-opposite pairs, though in games we usually only simulate the side we care about (gravity pulls you down; we don't bother simulating you pulling the Earth up).

Each tick, you zero a **force accumulator**, then every system that wants to push the body (gravity, wind, thrust, springs) adds its contribution — this composability (systems don't need to know about each other) is the backbone of every physics engine. **Gravity** is modeled as a constant downward acceleration (real-world ≈9.8 m/s², but games routinely tune this stronger — 30-50 m/s² — for snappier jump feel; the unit choice matters enormously, since 9.8 pixels/s² is imperceptible). You can apply it either as a force scaled by mass (which cancels out when you divide by mass again) or directly as acceleration — most engines do the latter.

**Explicit (forward) Euler integration** is the two-line update:
```
velocity = velocity + acceleration * dt
position = position + velocity_OLD * dt   // uses velocity from BEFORE this update
```
"Explicit" means the new state depends only on current-state values — no equation-solving needed — but this means you're always approximating the next instant with a straight line extrapolated from stale information, which becomes important in Level 3.

**Impulses** are instantaneous velocity changes — the limit of a huge force applied for a vanishing time — used for jumps, bullet impacts, explosions. Critically, a jump button should apply `velocity.y += JUMP_IMPULSE` once on press (not every frame while held) — applying it as a continuous force instead makes the character float rather than arc. **Linear drag/damping** opposes motion proportional to velocity (`drag_force = -velocity * drag_coefficient`, or equivalently `velocity *= (1 - drag*dt)`), giving objects a terminal velocity instead of unbounded acceleration.

The pathology that motivates the next level: if you build a spring or pendulum with explicit Euler and run it long enough, it visibly gains energy and eventually explodes. You can observe this now; explaining and fixing it is Level 3's job.

**Prove it:** Implement a projectile (or jump arc) that accelerates under gravity and slows under linear drag using explicit Euler, with a jump implemented as an instantaneous upward impulse.

---

## Level 3 — Stable Stepping: Semi-Implicit Euler and the Fixed Timestep

**Capability:** Explain precisely why explicit Euler injects energy into oscillating systems, fix it with a one-line reordering (semi-implicit/symplectic Euler), and implement a fixed-timestep accumulator loop that decouples simulation from render rate and renders via interpolation.

**Concept cluster:** why explicit Euler destabilizes springs/orbits; semi-implicit (symplectic) Euler; the fixed timestep and why variable dt breaks stability/repeatability; the accumulator pattern; decoupling simulation rate from render rate; interpolating rendered state between ticks; the "spiral of death" and clamping it.

**Teaching**

Explicit Euler integrates position using the *old* velocity — always slightly stale. For a spring (force depends on position, which is about to change), this staleness is systematically biased in the direction that *adds* energy each step. Mathematically, the update behaves like multiplying state by a matrix whose eigenvalues exceed magnitude 1 — guaranteed growth, not noise. How fast it explodes scales with `k * dt²` for spring stiffness k; a stiff spring (k=1000) at 60fps (dt≈0.0167) gives k·dt²≈0.26 — visible energy gain. You could shrink dt to compensate, but that's expensive and treats the symptom.

The fix is one word swapped:
```
velocity = velocity + acceleration * dt          // same as explicit Euler
position = position + velocity_NEW * dt          // <-- use the JUST-updated velocity
```
This is **semi-implicit (symplectic) Euler**. It's not more locally *accurate* than explicit Euler (both are first-order) but it's dramatically more *stable* for oscillatory systems — energy bounces around a fixed level instead of drifting away, because the integrator approximately preserves a mathematical structure (the "symplectic" structure) tied to energy conservation in these systems. Stability and accuracy are different axes; for real-time games, stability usually wins.

Separately, using the raw variable render-frame dt directly in physics creates real problems: (1) non-reproducibility — the same inputs on two frame rates give different outcomes, fatal for lockstep networking and even for debugging; (2) every integrator has a stability envelope, and a lag spike can push dt outside it; (3) many physics operations (collision response, constraint solving) assume a specific granularity, not "whatever time happened to elapse"; (4) tunneling gets worse with large, unpredictable steps.

The fix is the **fixed timestep**: physics always advances by the same `FIXED_DT` (commonly 1/60 or 1/120s), regardless of render rate. Since render calls arrive at irregular intervals, you need the **accumulator pattern**:
```
accumulator += frame_time   // capped, see below
while accumulator >= FIXED_DT:
    previous_state = copy(current_state)
    current_state = physics_tick(current_state, FIXED_DT)
    accumulator -= FIXED_DT
alpha = accumulator / FIXED_DT
render(lerp(previous_state, current_state, alpha))
```
Real time banks up in the accumulator and gets paid out in fixed-size installments; leftover time carries to next frame. Because the render frame usually lands *between* two physics ticks, you must render an **interpolated** blend (`alpha` fraction between previous and current state) — rendering the raw current state directly causes visible jitter ("temporal aliasing") whenever tick rate and render rate don't align. An **extrapolation** alternative projects forward using current velocity instead, trading a tick of latency for potential misprediction artifacts; interpolation is the safer default.

The **spiral of death**: if physics is slow enough that a tick takes longer than FIXED_DT, the accumulator falls behind, more ticks queue up, each subsequent frame gets even slower, and the game locks up. The fix is to clamp the frame_time fed into the accumulator (e.g., cap at 0.25s) — the simulation runs in slow motion during extreme hitches instead of freezing entirely, which is the deliberately chosen lesser evil.

A useful stability rule of thumb for semi-implicit Euler on a spring of stiffness k: `dt < sqrt(2/k)`.

**Prove it:** Refactor the Level-2 simulation to run on a fixed timestep with an accumulator and semi-implicit Euler, rendering with interpolation between ticks, so a bouncing/spring system stays stable and smooth at any frame rate.

---

## Level 4 — Verlet Integration and Constraints

**Capability:** Implement Verlet integration (no explicit velocity field), represent a rope or cloth as particles connected by distance constraints, and solve those constraints by iterative relaxation to build a stable rope or cloth sheet with pinned anchors.

**Concept cluster:** Verlet integration (derive velocity implicitly from previous position); position-based dynamics (PBD); particle-and-stick representation; distance constraints solved by iterative relaxation; convergence and iteration count; pinning/anchoring; ropes/cloth/simple ragdolls; why constraints beat stiff springs for inextensible links.

**Teaching**

Adding the forward and backward Taylor expansions of position around time t and rearranging eliminates velocity entirely:
```
x(t+dt) = 2*x(t) - x(t-dt) + a(t)*dt²
```
This is **Verlet integration**. Each particle stores only `pos` and `prev_pos` (plus a `pinned` flag) — no velocity. Velocity is *implicit*: `velocity ≈ (pos - prev_pos) / dt`, and you never write that line explicitly in the main loop; it's baked into the formula. The per-tick update is a three-line pattern (order matters — save-then-update-then-store):
```
temp = pos
pos = pos + (pos - prev_pos) * damping + acceleration * dt * dt
prev_pos = temp
```
Damping (a factor slightly below 1, e.g. 0.98) simulates energy loss by shrinking the implicit-velocity term before adding it. Verlet gives second-order accuracy in time, same order as semi-implicit Euler, but with different numerical character — it conserves energy well over long runs, which is why it's used in molecular dynamics.

This representation makes **position-based dynamics (PBD)** — modeling ropes/cloth as particles connected by **distance constraints** — completely natural. A distance constraint says particle A and B must be exactly `rest_length` apart; each tick you project both toward (or apart from) each other to reduce the violation:
```
delta = B.pos - A.pos; dist = length(delta)
error = (dist - rest_length) / dist
correction = delta * error * 0.5
A.pos += correction (if not pinned); B.pos -= correction (if not pinned)
```
If one endpoint is pinned, the *other* takes the *full* correction (not half) — weighting is by inverse mass, and a pinned point has inverse mass 0. One pass of one constraint can break a neighboring constraint, so you run **iterative relaxation** (Gauss-Seidel style) — several passes per tick (2-4 for a calm rope, 8-20+ for cloth or fast motion/ragdolls) — each pass improving things until the system converges to an approximately-satisfied state. Too few iterations just makes the rope look stretchy/rubbery rather than exploding — a graceful failure mode, unlike stiff springs.

Why constraints beat stiff springs for inextensible links: a spring's stiffness constant `k` combined with a fixed timestep can hit the same instability as Level 3's explosion problem — if `k` is large enough relative to dt, oscillation frequency outruns what the timestep can resolve, and you either shrink dt (expensive) or use costly implicit integration. Constraints sidestep this: they're a geometric projection, not a force — there's no stiffness constant that's "too high"; the only tuning knob is iteration count, and too few iterations degrades gracefully into stretchiness.

A **rope** is a chain of particles with one distance constraint between each adjacent pair; pin one end (or both, for a bridge) and it hangs in a realistic **catenary** curve. A **cloth sheet** is a 2D grid: structural constraints connect direct neighbors (resist stretching), shear constraints connect diagonal neighbors (resist in-plane shear), and bend constraints connect particles two apart (resist folding/bending). A simple **ragdoll** extends this idea with angle constraints limiting how far adjacent "sticks" (body parts) can rotate relative to each other, approximating joint limits (elbows, knees).

Collision fits naturally into this framework too — "the particle must not be below the floor" is just another constraint (clamp `pos.y` and optionally bleed velocity from `prev_pos` for bounce/friction) — full collision detection is Level 5's subject, but this constraint-based approach is why PBD scales so well to soft bodies in shipped engines (Unity cloth, Unreal Chaos cloth).

A critical gotcha: Verlet requires a **fixed timestep**. Unlike semi-implicit Euler, where velocity scales cleanly with variable dt, Verlet's implicit velocity `(pos - prev_pos)` represents displacement over exactly one dt — if dt changes, that implied velocity is simply wrong, injecting or draining energy. If dt must change, rescale: `prev_pos = pos - (pos - prev_pos) * (new_dt / old_dt)`.

**Prove it:** Build a rope or small cloth sheet from particles connected by distance constraints, integrated with Verlet and solved by several relaxation passes per tick, with one or more points pinned.

---

## Level 5 — Collision Detection with Simple Shapes

**Capability:** Write AABB-vs-AABB and circle-vs-circle overlap tests from scratch, extract the collision normal and penetration depth from each, separate colliding objects along that normal, and explain tunneling.

**Concept cluster:** bounding volumes and why we approximate shapes; AABB overlap test (interval overlap per axis); circle/sphere overlap via center distance vs. sum of radii; point-in-shape containment; mixed tests (circle vs. AABB, closest-point-on-box); collision normal and penetration depth; the minimum translation vector (MTV); discrete detection and the tunneling problem.

**Teaching**

Every collision system approximates complex shapes with a simple **bounding volume** because exact tests (ten-thousand-triangle mesh vs. mesh) are too expensive to run every pair every frame. The **axis-aligned bounding box (AABB)** — a box whose faces never rotate, always parallel to world axes — and the **circle/sphere** are the two workhorses, because both are cheap to test, reasonably tight-fitting, and trivial to recompute when the object moves.

**AABB overlap** exploits the fact that two axis-aligned boxes intersect *iff* they overlap on every axis independently — this is really SAT (Level 7) applied to the simplest possible case. For each axis, intervals `[A.min, A.max]` and `[B.min, B.max]` overlap iff `A.min <= B.max AND B.min <= A.max`. Test each axis; if any axis shows no overlap, stop immediately (early-out) — the boxes can't be touching regardless of the other axes.

**Circle/sphere overlap**: distance between centers < sum of radii. Always compare *squared* distance to squared radius sum to avoid an unnecessary square root — meaningful when this runs millions of times per second.

Detecting overlap is only half the job — the response system needs the **collision normal** (direction to push apart) and **penetration depth** (how far). For circles, the normal is trivially the normalized vector between centers (exact, since circles are symmetric); penetration depth is `(rA+rB) - distance`. For AABBs, compute the overlap amount on each axis; the axis with the *smallest* overlap gives both the penetration depth and the (always axis-aligned) normal direction — pointed from A toward B by checking which side the centers are on. Together, normal + depth constitute the **minimum translation vector (MTV)** — the shortest push that separates the shapes.

The mixed **circle-vs-AABB** test finds the closest point on the box to the circle's center by clamping the center's coordinates to the box extents, then checks whether that closest point is within the circle's radius. There's a tricky sub-case when the circle's center is *inside* the box — you instead find the nearest face and use that face's outward normal, with penetration depth = radius + distance to that face.

Once you have normal and depth, **separation**: if both bodies are dynamic, split the correction half-and-half in opposite directions; if one is static, move only the dynamic one the full depth. This positional correction is called MTV application or position projection.

**Point-in-shape containment** (is point P inside this AABB / this circle) is the simpler cousin of these tests, used for mouse picking and trigger zones.

The **tunneling problem**: discrete collision detection only checks positions at frame endpoints. A fast object (a bullet) can completely cross a thin wall within a single tick without either endpoint showing overlap. Practical mitigations at this level: cap maximum velocity so nothing moves more than its own size per frame; later levels introduce sweep tests / continuous collision detection (CCD) and sub-stepping as more rigorous fixes.

The obvious next problem this level leaves open: checking every object against every other is O(n²) — with 1000 objects that's ~500,000 tests per tick. That's Level 6.

**Prove it:** Detect overlap between two AABBs and between two circles/spheres, and for each colliding pair compute the collision normal and penetration depth, then separate the objects along that normal.

---

## Level 6 — Broad Phase, Narrow Phase, and Spatial Queries

**Capability:** Implement a broad-phase culling structure (uniform grid or sweep-and-prune) that reduces all-pairs checking to a short candidate list, plus a ray-vs-AABB slab test usable for a hitscan shot or ground probe.

**Concept cluster:** the O(n²) pair-checking problem; broad phase (cheap culling) vs. narrow phase (exact tests); uniform spatial grids; quadtrees/octrees; sweep-and-prune; bounding-volume hierarchies (BVH)/AABB trees; collision layers and masks; raycasting (ray-vs-AABB slab test, ray-vs-sphere, ray-vs-plane); raycasts for line-of-sight, hitscan, ground probes.

**Teaching**

Naive pairwise checking of n objects costs n(n-1)/2 tests — 500 objects gives ~125,000 pairs, 5,000 objects gives ~12.5 million; at 60Hz this is simply not viable. The standard architecture splits collision into two phases: the **broad phase** cheaply and approximately culls the vast majority of pairs that obviously can't be touching (it may produce false positives but must never produce false negatives — missing a real overlap is catastrophic, since it means invisible/undetected contact); the **narrow phase** then runs the exact tests from Level 5 on the surviving short candidate list only.

Three broad-phase families, in order of typical complexity:

**Uniform spatial grid**: divide the world into equal cells (sized ~2x your largest object); insert each object's AABB into every cell it overlaps; only test pairs sharing a cell. Cell size is the critical tuning knob — too small and large objects get inserted into (and duplicate-tested across) many cells; too large and you lose culling benefit and fall back toward O(n²). For unbounded worlds, hash cell coordinates into a fixed-size table (a **spatial hash**) rather than allocating a literal array. Strong for roughly uniform-sized, roughly uniformly-distributed objects; weak when sizes vary wildly.

**Sweep-and-prune (sort-and-sweep)**: sort AABB interval endpoints (open/close events) along each axis; walk the sorted list maintaining an "active set," emitting a candidate pair whenever a new interval opens while others are still active; intersect the candidate sets from all three axes. Its big win is **incremental** updates — because objects rarely move far frame to frame, the sorted list stays nearly sorted, and insertion sort on a nearly-sorted list is close to O(n). Excellent for many slowly-moving objects; a single object spanning the whole world (or a full re-sort after teleportation/spawning) hurts it.

**Bounding Volume Hierarchy (BVH) / dynamic AABB tree**: a tree where every internal node's AABB encloses all its children; traversal prunes entire subtrees whose bounding box the query object/ray misses, giving O(log n) queries. This is the dominant structure in mature engines (Box2D's dynamic tree, PhysX, Jolt, Bullet) because it also serves raycasting and handles dynamic insertion/removal well. The practical trick that makes dynamic BVHs cheap to maintain is **fattening**: expand each leaf's stored AABB by a small margin so small movements are absorbed without triggering a re-insertion — only re-insert when the real AABB escapes its fattened box. Quadtrees (2D) / octrees (3D) are the simpler, older alternative — fixed hierarchical subdivision rather than tight object-fit bounds.

**Collision layers and masks** are a semantic (not spatial) filter layered on top: each object has a layer ("what am I") and a mask ("what do I test against"); a pair is testable only if masks and layers intersect appropriately (`(A.layer & B.mask) != 0 OR (B.layer & A.mask) != 0`). This is how you cheaply prevent a bullet from colliding with other bullets, or a character's own hitbox from testing against its own projectiles.

**Raycasting** is a spatial query, not a body-vs-body test: a ray (origin + direction) asks "what's the first thing I hit?" — used for hitscan shooting, line-of-sight, camera collision, and ground probes for character controllers. The standard primitive is **ray-vs-AABB via the slab method** (Kay-Kajiya / Smits): treat the box as the intersection of three pairs of parallel planes ("slabs"); for each axis compute entry/exit t-values, swap if the ray direction is negative on that axis, then `t_enter = max` of all per-axis entries and `t_exit = min` of all per-axis exits. The ray hits iff `t_enter <= t_exit` and `t_exit >= 0` and `t_enter` is within max range. Handle `direction[axis] == 0` carefully (parallel-to-slab case) to avoid undefined division behavior. Ray-vs-sphere projects the sphere-center-to-origin vector onto the ray direction and does perpendicular-distance-vs-radius math; ray-vs-plane solves `dot(n, origin + t*dir) = d` for t directly (foundational for triangle intersection via Möller-Trumbore). Raycasts themselves route through the broad phase first (skip subtrees/cells the ray misses) before running exact tests on survivors.

A full production pipeline: update AABBs → broad phase (with layer/mask filtering) → narrow phase (produces contact manifolds) → constraint solver (Level 8 onward).

**Prove it:** Implement a broad phase (uniform grid or sweep-and-prune) that culls non-neighboring pairs before narrow-phase tests, plus a ray-vs-AABB test used for a hitscan shot or a ground check.

---

## Level 7 — Convex Collision and the Separating Axis Theorem

**Capability:** State and implement the Separating Axis Theorem (SAT) for two convex polygons or OBBs — returning collision status, normal, penetration depth, and a multi-point contact manifold — plus know when GJK/EPA is the better tool.

**Concept cluster:** convex vs. concave shapes and why concave gets decomposed; the Separating Axis Theorem; which axes to test (face normals in 2D; face normals + edge-edge cross products in 3D); projecting a shape onto an axis (support/extent); oriented bounding boxes (OBBs) and convex polygons; axis of least penetration as the MTV; building a contact manifold (points, normal, depth); GJK and EPA as the alternative approach.

**Teaching**

A shape is **convex** if a line segment between any two interior points stays entirely inside it; a **concave** shape has a dent where that fails. Convexity matters because for convex shapes the set of axes worth testing is small and enumerable; concave shapes fold back on themselves and defeat that enumeration. The standard fix for concave geometry is **convex decomposition** — split into convex pieces (often via a library like V-HACD) as an offline/import-time step, then run SAT pairwise between pieces.

The **Separating Axis Theorem**: two convex shapes do NOT intersect if and only if there exists at least one axis along which their projections ("shadows," in the flashlight analogy) don't overlap. The genuinely useful part is that you don't need to test every possible direction — only a finite candidate set. In 2D that's the face normals of both shapes (5+5=10 axes for two pentagons). In 3D it's face normals of both shapes *plus* the cross product of every edge direction of A with every edge direction of B (for two OBBs: 3+3+3×3 = 15 axes total — very manageable; for arbitrary meshes with many edges this blows up fast, which is why SAT is reserved for simple shapes).

**Projecting** a shape onto axis n means finding `[min, max]` of `dot(vertex, n)` across all its vertices — a 1D interval. Overlap on that axis is `min(maxA,maxB) - max(minA,minB)`; negative means separated (stop immediately, no collision). The axis with the *smallest positive* overlap across all tested axes is the **axis of least penetration** — it gives both the collision normal (after orienting it to point from A toward B, checked via the sign of `dot(center_B - center_A, axis)`) and the penetration depth directly, i.e., the MTV. For an **OBB** you don't iterate vertices — you use a closed-form projected-radius formula summing each local axis's contribution, giving constant-time projection regardless of complexity.

A single contact point is often not enough: two flat boxes resting on each other need multiple points (an edge or face's worth) or a single-point resolution will let torque spin one object off the other in one frame. Building the full **contact manifold** uses a reference/incident-edge clipping approach (Sutherland-Hodgman style): find the shape's edge whose normal best matches the collision normal (**reference edge**), find the other shape's edge most anti-aligned to that normal (**incident edge**), clip the incident edge against the reference edge's neighboring side planes, and keep the surviving points that are on the interior side. This is what produces stable multi-point resting contacts (e.g. two points for a box resting on a floor) instead of jittery single-point contacts.

**GJK (Gilbert-Johnson-Keerthi)** is the alternative approach for shapes with many vertices or smooth curves, where enumerating all SAT axes becomes too expensive. It works on the **Minkowski difference** `{a - b : a∈A, b∈B}` — the shapes overlap iff this set contains the origin — and iteratively builds/shrinks a simplex to find whether the origin is inside. GJK alone only answers yes/no; **EPA (Expanding Polytope Algorithm)** follows it to expand the simplex outward and extract penetration depth and normal, filling the same role SAT's overlap-minimization does. Engines like Bullet and PhysX favor GJK+EPA for general convex meshes; SAT remains preferred for OBBs and low-vertex polygons because it directly produces the manifold with no separate expansion pass. You don't need to implement GJK/EPA at this level — knowing when each tool is the right one is the actual skill.

**Prove it:** Implement SAT for two convex polygons (or two OBBs) that returns whether they collide, the collision normal, the penetration depth, and one or more contact points forming a manifold.

---

## Level 8 — Collision Response: Impulses, Restitution, and Friction

**Capability:** Given a contact manifold, compute an impulse that resolves relative velocity along the normal (scaled by restitution), add Coulomb friction as a clamped tangential impulse, correct sinking with Baumgarte stabilization and slop, and iterate a sequential-impulse solver (with warm starting) so a stack of boxes settles quietly.

**Concept cluster:** impulse-based contact resolution; relative velocity at contact projected onto the normal; coefficient of restitution and the normal impulse formula; inverse mass and rotational inertia/angular response; Coulomb friction (static/kinetic limits) as a tangential impulse; positional correction (Baumgarte, allowed slop); resting contact and jitter; sequential-impulse solvers, iteration, warm starting.

**Teaching**

You now have (from Level 7) a **contact manifold**: normal `n` (pointing from B toward A by convention), penetration depth, and one or more contact points. Response is arithmetic on this bundle.

Because bodies may be rotating, the velocity *at the contact point* isn't just the center-of-mass velocity — it includes a rotational contribution: `v_contact = v + cross(omega, r)` where `r` is the vector from center of mass to the contact point. The **relative velocity** at contact is `v_A_contact - v_B_contact`, and the **closing speed** `v_n = dot(v_rel, n)` tells you whether they're approaching (negative) or already separating (≥0, skip — no impulse needed).

The **coefficient of restitution** `e` (0 = perfectly inelastic/no bounce, 1 = perfectly elastic) defines the target: `v_n_after = -e * v_n_before`. Solving Newton's second law in impulse form for the impulse magnitude `J` (applied as `+J*n` to A, `-J*n` to B) gives, in 2D with rotation:
```
effective_inv_mass = inv_m_A + inv_m_B + (rn_A²)/I_A + (rn_B²)/I_B    // rn = cross(r, n)
J = -(1 + e) * v_n / effective_inv_mass
```
The rotational-inertia terms in the denominator capture that a body with high **moment of inertia** (I — the rotational analog of mass, depending on shape and mass distribution: `I = 0.5*m*r²` for a disk, `m*(a²+b²)/3` for a rectangle) resists spinning from an off-center hit, while a body with low I spins readily — this is why a bat striking a ball off-center imparts spin. **Clamp J ≥ 0** — a negative computed impulse would pull bodies together, which is physically wrong (contact forces only push).

**Friction** is a second, tangential impulse computed after (or alongside) the normal one. The tangent direction `t` is the relative velocity component perpendicular to the normal; the friction impulse is clamped by **Coulomb's law**: kinetic friction magnitude ≤ `mu_k * J_normal`. If the object is nearly stopped, you instead try applying the exact impulse that would zero tangential velocity and check whether it falls within the (usually slightly larger) static friction cone `mu_s * J_normal` — if so, it sticks fully; if not, it falls back to sliding kinetic friction. This static/kinetic split is what lets objects on a slope either hold still or slide, matching intuition.

Numerical drift means bodies slowly interpenetrate even with a correct velocity solver. **Baumgarte stabilization** fixes this by injecting a small position correction proportional to penetration depth each tick:
```
correction_magnitude = max(penetration - slop, 0) * baumgarte_factor / (inv_m_A + inv_m_B)
```
Two tuning knobs matter enormously: **slop** (a small tolerated penetration, e.g. 0.5-1% of object size, below which no correction fires — without it, resting contacts jitter constantly from continuous micro-corrections) and the **Baumgarte factor** (fraction of remaining error corrected per frame, typically 0.1-0.3 — too high causes visible "popping," too low lets objects visibly sink). A gentler alternative, used by Box2D, is **split-impulse/pseudo-velocity** correction, which nudges position without polluting real kinetic energy.

**Resting contact and jitter**: a box sitting on a floor technically re-collides every single frame. Naively, each tiny downward velocity from gravity triggers a bounce-back impulse, and the box vibrates forever. The fix is a **restitution threshold**: if `|v_n|` is below some small speed (e.g. 1 m/s), treat `e=0` for that contact regardless of its configured restitution — this converts near-rest collisions to fully inelastic ones so gravity, not the solver, keeps the box down.

A single resolution pass isn't enough once contacts are coupled — resolving the bottom box of a stack changes what the box above needs, and so on. **Sequential impulse (SI) solving** (a form of projected Gauss-Seidel) iterates the whole contact list multiple times per frame (5-20 typical; Box2D defaults to 8), re-reading current velocities each pass so corrections propagate through the whole stack. **Warm starting** — caching each contact's accumulated impulse from the previous frame and applying it immediately before iterating — exploits the fact that resting contacts barely change frame to frame, cutting the iterations needed for a settled stack from ~20 down to 3-4. Warm-started accumulated impulses must still be clamped (`acc_n ≥ 0`, `|acc_t| ≤ mu * acc_n`) using the "apply delta against the cached total, then re-clamp" pattern, and must be matched to the *same* contact pair across frames via a persistent contact cache/ID — a stale match causes velocity spikes.

Box-on-floor contacts specifically need **two contact points** (the manifold work from Level 7), or the unbalanced torque from a single point will make resting boxes rock and spin instead of settling flat.

**Prove it:** Resolve a stack of boxes/circles with an impulse solver so they bounce with a tunable restitution, slide and stick under friction, sink no further than a small slop, and come to rest without jitter.

---

## Level 9 — Character Controllers, Rigid Bodies, and Engine vs. Custom

**Capability:** Explain why player characters are almost never raw dynamic rigid bodies; implement a kinematic collide-and-slide controller with slope limits, step offset, and ground snapping; and articulate a defensible rule for engine physics vs. custom code.

**Concept cluster:** dynamic rigid bodies vs. kinematic character controllers and why platformer/FPS movement is faked; collide-and-slide (move, detect, project remaining motion, repeat); swept tests/shapecasts to avoid tunneling; slope limits, step offset, ground snapping, coyote time; triggers/sensors vs. solid colliders; mature engine physics vs. custom; compound shapes; the control-vs-effort-vs-correctness tradeoff.

**Teaching**

A **dynamic body** is a *participant*: the solver applies forces/impulses and decides where it ends up — it can be pushed sideways, spun by friction, jittered on a slope edge. A **kinematic body** is an *authority*: you move it directly (by setting velocity or position), and the physics world reports collisions to you, but nothing forces its trajectory. **Static bodies** never move. Player characters are almost always kinematic because a dynamic body's unpredictability — getting knocked around, spinning at odd angles, jittering at rest — is exactly what makes games feel broken. Mario's deceleration is tuned for feel, not derived from friction coefficients.

Because a kinematic body isn't pushed out of walls automatically, you implement that yourself: **collide-and-slide**. The loop: (1) compute desired displacement = velocity × dt; (2) sweep the collider ("shapecast") along it and find the first contact; (3) if nothing's hit, move fully; (4) if something's hit, move to just short of contact (a small **separation epsilon**, ~0.001 units, to avoid degenerate zero-distance contacts on the next query); (5) project the *remaining* displacement onto the hit surface plane — removing the into-surface component (`remaining -= dot(remaining, normal) * normal`) so only the tangential "slide" component survives; (6) repeat from step 2 with the new remaining vector, capped at 3-5 iterations (concave corners can otherwise cause the projection to chase itself in circles).

Why a **shapecast/swept test** and not just a raycast: a raycast only checks a single point's path, but the character has volume — its edges could clip geometry even if the center line is clear. A **capsule** is the near-universal character-collider shape because its rounded ends slide smoothly over edges without catching, and its constant-radius profile keeps the sweep math well-conditioned.

**Slope limits**: test `dot(surface_normal, world_up) >= cos(max_slope_angle)` — surfaces steeper than the limit are either treated as walls (collide-and-slide naturally redirects horizontally) or trigger a downhill slide velocity, which feels more natural in modern action games. **Step offset**: without special handling, a small stair or ledge registers as a wall because the capsule's bottom hits its vertical face. The fix probes downward from slightly above the obstacle at the character's leading edge; if walkable ground is found within `stepHeight` (typically 30-50cm for a human), the character is lifted onto it before the horizontal sweep continues — but you must also shapecast *upward* first to confirm no ceiling blocks the lift, or you'll shove the character into geometry above. **Ground snapping**: walking over the peak of a hill would otherwise leave the character briefly airborne as gravity "catches up" — ugly. If the character was grounded last frame and has no upward velocity, probe down a short **snap distance** and stick to any walkable surface found — guarded carefully so it doesn't fight jump code (usually disabled for a few frames after a jump begins). **Coyote time** — a 100-200ms grace window after walking off a ledge during which jump still registers — isn't physically real but reliably feels better, because players press jump slightly late constantly.

**Triggers/sensors** are colliders with physical response disabled — they fire overlap events but exert no force, used for pickups, damage zones, cutscene triggers. For a kinematic controller you typically run your own overlap query *after* movement completes, rather than relying on automatic callbacks, for predictability. A related gotcha: kinematic bodies (like moving platforms) don't automatically push other kinematic bodies (the player) — you must detect standing-on-a-moving-platform and manually add the platform's velocity to the character's displacement.

**Engine vs. custom** is the core judgment call at this level. Mature libraries — Unity's `CharacterController` (PhysX-backed), Unreal's `CharacterMovementComponent`, Godot's `CharacterBody3D`/`move_and_slide()` (Jolt-backed in Godot 4), Jolt's `CharacterVirtual` — have solved the edge cases (concave-corner jitter, tunneling at speed, step/slope interplay) that take weeks to discover yourself. Reach for the engine's controller when your movement fits its standard model (walk/run/jump/slope/steps/simple platforms); write custom when movement is genuinely nonstandard (wall-running, swimming, arbitrary-gravity, grappling hooks), the engine's abstractions actively fight your design, or you need guarantees (e.g. determinism for lockstep, discussed next level) the engine layer can't promise. Custom isn't inherently more correct — it's more work, and that work is exactly the edge cases the mature libraries already paid for.

**Prove it:** Build a collide-and-slide kinematic character controller that walks into walls without sticking, climbs slopes up to a limit, steps over small ledges, and snaps to the ground — and write a short, defensible rule for when you would reach for engine physics instead of custom code.

---

## Level 10 — Stable, Deterministic Simulation at Scale

**Capability:** State what determinism requires and why cross-platform floating point is a hazard; connect this to lockstep/rollback networking; stop tunneling with CCD; recover performance at scale with sleeping and islands; tune solver parameters; and diagnose the classic failure modes (jitter, sinking, explosions, tunneling, drift).

**Concept cluster:** what determinism requires (fixed timestep, fixed iteration/order, reproducible arithmetic); why cross-platform floating point is a hazard; fixed-point and other reproducibility strategies; lockstep and rollback networking as consumers of determinism; continuous collision detection (CCD) and conservative advancement; sub-stepping; sleeping bodies and contact islands; solver tuning (iterations, gravity, slop, restitution thresholds, warm starting); diagnosing classic failure modes.

**Teaching**

**Determinism** means: same initial state + same inputs + same code ⇒ same output, every time, ideally across machines. It requires three things together: a fixed timestep (Level 3's accumulator — varying dt solves a "different equation" every frame), a fixed and consistent *order* of operations (contacts must be processed in a stable order — e.g. sorted by body-ID pair — because a Gauss-Seidel-style solver's result depends on the order constraints are applied; a hash-map-based broad phase with unstable iteration order silently breaks this), and reproducible arithmetic.

**Reproducible arithmetic is the hard part.** IEEE 754 floating point is deterministic *per operation*, but real toolchains diverge: x87's 80-bit extended-precision registers vs. 64-bit SSE2; compiler reordering under `-ffast-math` (floating-point addition isn't associative at the bit level, so `a+b+c` ≠ `a+c+b` in general); fused-multiply-add rounding once instead of twice; SIMD vs. scalar code paths; and math libraries (`sin`, `sqrt`, `atan2`) that aren't required to be bit-identical across platforms. Mitigations, roughly in order of effort: force SSE2 and disable x87 extended precision; disable fast-math / use strict float semantics; use **fixed-point arithmetic** (integers scaled by a power of two — perfectly reproducible across all platforms, at the cost of managing overflow and losing dynamic range — standard in competitive fighting games and RTS titles that need byte-identical replays); or accept non-determinism and use authoritative-state synchronization instead of lockstep. Same-machine/same-platform determinism (replays, save-states) is much easier than true cross-platform determinism — often just locking FIXED_DT and iteration order suffices.

This isn't academic: it's the load-bearing requirement for two networking architectures. **Lockstep** has every peer simulate identically and exchange only inputs — bandwidth stays proportional to input size regardless of world size (this is how Age of Empires/Starcraft-style RTS games work), but a single divergent float forks the simulations silently, which is why lockstep games periodically hash and compare state to detect **desyncs**. **Rollback (GGPO-style)** networking predicts remote inputs, simulates ahead speculatively, and rewinds+replays when real inputs arrive and differ — requiring both determinism (so replay matches what would have happened) and the ability to save/restore full simulation state cheaply, bounding how many frames you can roll back.

**Tunneling** — a fast object passing through thin geometry between discrete checks — is addressed with **continuous collision detection (CCD)**. **Swept tests** analytically compute the exact time-of-impact for simple shapes (e.g. a swept sphere against a triangle) across the whole step interval. **Conservative advancement** is the general-purpose approach for arbitrary convex bodies: advance both bodies by a computed safe upper bound, recompute, repeat until the gap closes — "conservative" meaning the bound is always safe, never skipping past a collision, though it can stall on nearly-parallel face-face configurations. **Speculative contacts** (used in Box2D 2.3+ and Unity 2D) are a cheaper approximation: generate a one-sided contact constraint for any pair whose swept bounding volumes overlap, even before actual contact, firing only if real interpenetration would occur — much cheaper than true CCD, with some false positives, and less bulletproof for very thin walls at extreme speed. CCD should be enabled selectively — the rule of thumb is whenever an object's per-frame travel distance could exceed its own minimum dimension — because it's meaningfully more expensive than discrete checks. **Sub-stepping** (running physics at a multiple of the main tick rate, e.g. 4-16x, for especially stiff systems like vehicle suspension or cloth) is a related tool for stability rather than tunneling specifically.

**Sleeping** puts bodies below a velocity/angular-velocity threshold, for several consecutive frames, into an inactive state excluded from integration and solving — this can cut CPU cost by 80%+ in scenes with many resting objects. Crucially, sleeping must operate at the level of **contact islands** (connected components of the body/contact/joint graph) — you cannot sleep a body in isolation, because a stack of ten boxes sleeping unevenly would let the awake ones drift; the whole island sleeps together and wakes together when any member is disturbed. Tuning knobs: sleep velocity threshold (too high sleeps visibly-moving bodies; too low never sleeps due to constant micro-jitter) and a sleep countdown (require N consecutive below-threshold frames, typically 20-60, before actually sleeping, to avoid toggling).

**Solver tuning** is where craft becomes empirical: iteration count trades accuracy for cost (8 velocity iterations is a common default; tall stable stacks may need 20+); the Baumgarte position-correction factor trades pop-artifacts against slow sinking; slop trades jitter against visible sinking; restitution threshold trades infinite micro-bounce against balls that don't bounce at all; warm starting trades a small bookkeeping cost for dramatically fewer iterations needed on resting contacts; and gravity itself must match your world's unit scale (using "10" for nice round numbers, or getting centimeters vs. meters wrong by 100x, both produce visibly wrong-feeling simulations).

Mastery here is diagnostic: given a jittering stack, a body sinking into the floor, an exploding simulation, or drift over a long session, you should be able to name the likely mechanism (bad timestep, solver divergence, floating-point issue, tunneling edge case, bad coefficient) and pick a fix with an honest accounting of what it costs in stability, performance, and feel — because nothing here is ever fully finished; production physics is a permanent set of tradeoffs, not a solved problem.

**Prove it:** Take a custom or engine-backed simulation and harden it: lock it to a fixed step with a defined iteration order, enable CCD on fast bodies, add sleeping/islands, and demonstrate that a given input sequence produces an identical result across repeated runs (and ideally across machines) — while diagnosing any jitter, explosion, or tunneling that appears.

---

## Glossary

**AABB (Axis-Aligned Bounding Box)** — A box whose faces are always parallel to world axes; overlap reduces to per-axis interval checks.

**AABB Tree** — See Bounding Volume Hierarchy.

**Accumulator Pattern** — Banks real elapsed time and pays it out to the physics sim in fixed-size chunks; leftover carries to next frame.

**Anchored / Pinned Point** — A Verlet/PBD particle whose position is held fixed regardless of constraint solving.

**Angular Impulse / Angular Velocity** — Instantaneous change in angular momentum; rate of rotation (rad/s).

**Axis of Least Penetration** — The SAT axis with smallest overlap; becomes the collision normal.

**Baumgarte Stabilization** — Positional correction technique feeding a fraction of penetration depth back as corrective velocity each frame.

**Body (dynamic / kinematic / static)** — Fully simulated / moved directly by code / never moves.

**Bounding Volume / Bounding Volume Hierarchy (BVH)** — A simple shape approximating an object for cheap tests / a tree of nested bounding volumes enabling O(log n) pruning.

**Broad Phase / Narrow Phase** — Cheap candidate culling / exact overlap tests on survivors.

**Capsule** — Cylinder capped with hemispheres; the standard character-collider shape.

**Center of Mass** — Weighted average position of a body's mass; forces here cause pure translation, elsewhere they add torque.

**Character Controller** — A kinematic body moved by code with collide-and-slide, not by the solver.

**Coefficient of Restitution (e)** — 0 (perfectly inelastic) to 1 (perfectly elastic) bounciness ratio.

**Collide-and-Slide** — Move, detect first contact, project remaining motion onto the surface, repeat.

**Collision Island / Layer / Mask** — Group of bodies connected by active contacts (unit of sleeping) / bitmask categories for filtering which pairs test against each other.

**Collision Manifold / Normal** — Full contact description (normal, depth, points) / unit vector perpendicular to contact, pointing the separation direction.

**Compound Shape** — Multiple convex primitives combined on one body.

**Conservative Advancement** — CCD technique advancing bodies by safe maximum steps until contact.

**Contact Point** — A specific touching location; multiple points form a manifold for stable resting contact.

**Continuous Collision Detection (CCD)** — Testing over the full swept path, not just endpoints, to prevent tunneling.

**Convergence** — Iterative solvers approaching the correct answer as iterations increase.

**Convex Shape** — Any interior line segment stays inside the shape; foundation of SAT/GJK.

**Coordinate Convention** — Axis handedness/orientation (y-up vs y-down, etc.); mixing conventions is a common bug source.

**Coyote Time** — Grace window after walking off a ledge during which jump still works.

**Cross Product / Dot Product** — Vector op producing a perpendicular vector (used for SAT axes, torque) / scalar measuring directional alignment (used for projections, velocity along a normal).

**Damping (Linear/Angular)** — Drag-like velocity reduction proportional to speed.

**Delta Time (dt)** — Elapsed real seconds between ticks; the multiplier for frame-rate independence.

**Determinism** — Same inputs always produce bit-identical results; requires fixed timestep, fixed order, reproducible arithmetic.

**Discrete Collision Detection** — Testing only at frame endpoints; vulnerable to tunneling.

**Distance Constraint** — Rule that two particles stay a fixed distance apart, enforced by projection.

**Dynamic Body / Rigid Body** — Fully solver-simulated object / a body treated as non-deforming.

**EPA (Expanding Polytope Algorithm)** — Follows GJK to extract penetration depth/normal from an overlap.

**Euler Integration (Explicit)** — Update velocity from acceleration, then position from OLD velocity; systematically adds energy to oscillators.

**Fixed-Point Arithmetic / Fixed Timestep** — Scaled-integer numbers, deterministic across platforms / constant-duration physics steps regardless of render rate.

**Force / Net Force / Force Accumulator** — Vector causing momentum change / vector sum of all forces this frame / per-body vector zeroed and refilled each tick.

**Frame-Rate Independence** — Simulation outcome doesn't depend on render fps.

**Friction (Coulomb)** — Tangential resistance to sliding; static holds below a threshold, kinetic applies while sliding.

**Game Loop** — update-then-render loop driving the whole simulation.

**GJK (Gilbert–Johnson–Keerthi)** — Iterative overlap test operating on the Minkowski difference.

**Gravity** — Constant downward acceleration applied every frame.

**Ground Snapping** — Keeps a character glued to sloped/stepped ground rather than floating off it.

**Hitscan** — Instant-resolution shooting via raycast rather than a simulated projectile.

**Impulse** — Instantaneous momentum (velocity) change; Impulse = mass × Δvelocity.

**Inertia Tensor / Moment of Inertia** — Rotational analog of mass (3x3 matrix in 3D, scalar in 2D).

**Integration** — Numerically advancing state forward in time via derivatives.

**Interpenetration** — Overlap that shouldn't exist; small amounts corrected, large amounts indicate a bug.

**Inverse Mass** — 1/mass, stored to replace division with multiplication; 0 represents infinite/static mass.

**Iterative Relaxation** — Repeatedly applying each constraint until the system converges.

**Joint / Constraint (Rigid Body)** — A rule restricting relative motion between two bodies (hinge, distance, motor).

**Jitter** — Rapid undesired oscillation, usually from restitution at low speed, weak correction, or oversized timestep.

**Kinematics / Kinematic Body** — Motion description without forces / a body moved directly by code, not solver forces.

**Lockstep Networking** — All peers simulate identically, exchanging only inputs; requires determinism.

**Mass** — Resistance to acceleration; F=ma.

**Minimum Translation Vector (MTV)** — Shortest vector separating two overlapping shapes; direction=normal, length=penetration depth.

**Narrow Phase** — See Broad Phase.

**Newton's Three Laws** — Inertia; F=ma; action-reaction.

**OBB (Oriented Bounding Box)** — A box that rotates with its object, unlike an AABB.

**Octree / Quadtree** — 3D/2D hierarchical spatial subdivision structures.

**Penetration Depth** — Magnitude of overlap along the collision normal.

**Particle** — A point mass with only position (Verlet: implicit velocity via prev position).

**PBD (Position-Based Dynamics)** — Constraints enforced by directly moving positions, unconditionally stable.

**PhysX / Bullet / Box2D / Jolt Physics** — NVIDIA's rigid-body SDK (Unity/Unreal) / open-source rigid+soft body library / Erin Catto's 2D sequential-impulse engine / modern high-performance 3D library (Godot 4, Horizon Forbidden West).

**Positional Correction** — Adjusting positions post-solve to reduce accumulated penetration (Baumgarte or split-impulse).

**Projection (onto an axis)** — The [min,max] interval a shape occupies when projected onto a direction; core of SAT.

**Ragdoll** — Rigid bodies connected by joints approximating a skeleton, active when control is released.

**Raycast** — Query for what a ray first hits; used for hitscan, line-of-sight, ground probes.

**Rollback Networking** — Predicts inputs, simulates ahead, rewinds+replays on misprediction; requires determinism + saveable state.

**SAT (Separating Axis Theorem)** — Two convex shapes don't overlap iff some axis separates their projections.

**Semi-Implicit (Symplectic) Euler** — Update velocity first, then position using the NEW velocity; far more stable than explicit Euler.

**Sensor / Trigger** — A collider that detects overlap without generating physical response.

**Sequential Impulse Solver** — Processes contacts one at a time, iterating multiple passes to converge on stacked/coupled contacts.

**Shapecast / Swept Test** — Sweeping a volume (not just a point) along a path to find first contact.

**Simulation Tick** — One physics update: integrate → advance → detect/resolve collisions → correct.

**Slab Test** — Ray-vs-AABB via treating the box as intersecting pairs of parallel planes.

**Sleeping** — Excluding at-rest bodies from integration/collision until disturbed; operates per contact-island.

**Slope Limit / Step Offset** — Max walkable surface angle / max obstacle height a character auto-climbs.

**Slop (Allowed Penetration)** — Small tolerated overlap below which no correction fires, preventing jitter.

**Soft Body** — A deforming body (cloth, rope, jelly); implemented via PBD, springs, or FEM.

**Spatial Grid / Spatial Hash** — Broad-phase structure dividing space into cells, optionally hashed for unbounded worlds.

**Spiral of Death** — Slow physics causing longer frames causing more physics work, until the game locks up; fixed by clamping max frame time.

**Spring** — Force pulling two points together proportional to extension beyond rest length (Hooke's Law); requires small steps or implicit integration to stay stable.

**State Interpolation / Extrapolation** — Blending or projecting rendered position between/beyond physics ticks.

**Static Body** — Infinite-mass, never-moving body (inverse mass 0).

**Sub-Stepping** — Dividing one frame into multiple smaller fixed steps for stiff/fast systems.

**Support Function** — Given a direction, returns the shape's extremal point in that direction; basis of GJK/EPA.

**Sweep-and-Prune (Sort-and-Sweep)** — Broad phase sorting AABB interval endpoints and sweeping for overlaps, efficient incrementally.

**Tunneling** — Fast object passing through thin geometry undetected between discrete checks.

**Velocity / Velocity Verlet** — Rate of change of position / Verlet variant that stores velocity explicitly for better accuracy under varying forces.

**Verlet Integration** — Derives velocity implicitly from current/previous position difference; very stable for constraints.

**Warm Starting** — Seeding an iterative solver with the previous frame's impulses to speed convergence.

**World Units** — The simulation's internal unit system, distinct from screen pixels.
