# L07 — The Separating Axis Theorem, Oriented Boxes, Polygons, and Contact Manifolds

> **The flashlight test**: if you can shine a light from any angle and cast a gap between two shadows, the objects are not touching — and SAT is just a rigorous way to check every possible angle at once.

**Tier:** Advanced  ·  **Lesson handle:** Implement SAT for two convex polygons (or two OBBs) that returns whether they collide, the collision normal, the penetration depth, and one or more contact points forming a manifold.

---

## Intuition

Imagine you have two weirdly-shaped cookie cutters lying flat on a table. You want to know if they overlap. Here is the trick a mathematician named Hermann Minkowski basically handed us: pick up a flashlight and shine it straight down from directly above. Each cookie cutter casts a shadow on the table. If the shadows overlap in every possible direction you could hold the flashlight, the cutters must be touching or intersecting. If you can find even one direction where the shadows have a gap between them, the cutters are separated — no matter how complicated their outlines are.

That one direction where the gap exists is called a **separating axis**. The Separating Axis Theorem (SAT) says:

> Two convex shapes do NOT intersect if and only if there exists at least one axis along which their projections (shadows) are separated.

The word "convex" is doing enormous work in that sentence, and we will unpack it. But the practical consequence is magical: instead of checking every possible shape-to-shape overlap in complex geometric detail, you reduce the problem to checking a small, finite list of candidate axes, doing some dot products, and looking for a gap. If every axis you test shows overlap, the shapes are intersecting, and the axis with the smallest overlap tells you both the direction to push them apart (the collision normal) and how far (the penetration depth).

The flashlight framing also reveals the failure mode: it only works for convex shapes. If your cookie cutter has a bite taken out of it — a concave dent — then the shadow still collapses, but the shadow overlapping does not actually mean the shapes are touching in the dent region. SAT cannot see inside dents. The fix, as we will see, is to break concave shapes into convex pieces first.

---

## What's Actually Happening

### Convex Versus Concave — and Why It Matters

A shape is **convex** if, for any two points inside the shape, the straight line between them also lies entirely inside the shape. A circle is convex. A square is convex. A regular hexagon is convex. A star shape is not — you can draw a line between two points on opposite arms and it passes through empty space in the middle.

Why does convexity matter for collision? Because with convex shapes, the set of axes you need to test is finite and enumerable — one per edge (in 2D), or one per face plus cross products of edge pairs (in 3D). With concave shapes, the geometry folds back on itself and you can no longer enumerate a useful finite axis set.

The standard solution for concave shapes is **convex decomposition**: split the concave mesh into several convex pieces, then run SAT on every pair of convex pieces between the two bodies. This is expensive to compute at runtime and is therefore almost always done as a pre-processing step — the physics authoring pipeline in Unity, Unreal, Godot, and others will decompose concave meshes into convex hulls when you import an asset or mark a collider as "convex hull decomposed." Libraries like V-HACD (Volumetric Hierarchical Approximate Convex Decomposition) are commonly used under the hood.

For this lesson, assume all your shapes are already convex. That is the hard, interesting case; concave is just running it multiple times.

### The Axes You Must Test

This is the part that trips people up. You do not need to test every possible axis — only the axes that could potentially be separating axes. For convex polytopes, those are:

**In 2D (convex polygons):**
- The face normals of shape A (one per edge)
- The face normals of shape B (one per edge)

That is it. For two pentagons, you test 5 + 5 = 10 axes.

**In 3D (convex polyhedra):**
- The face normals of shape A (one per face)
- The face normals of shape B (one per face)
- The cross product of each edge direction from A with each edge direction from B

The cross-product axes are the tricky part. For two cubes with 12 edges each, that is up to 12 × 12 = 144 potential cross products, though many are parallel or zero and can be skipped. In practice, for an OBB (oriented bounding box), which has only 3 unique face normals per box, you get 3 + 3 + 3×3 = 15 axes to test — completely manageable.

**Why these axes?** It comes from convex geometry: if a separating plane exists, it must be parallel to a face of one of the shapes or to the cross product of two edges. Any other orientation of separating plane can be slid or rotated until it aligns with one of these candidate orientations without reducing the gap. This is proven rigorously in computational geometry textbooks; take it as a given here.

One special case: if two candidate axes are nearly parallel, you can skip the duplicate without loss of correctness. Always normalize your axes and check for near-zero cross products before adding them to the test list.

### Projecting a Shape onto an Axis

Given an axis (a unit vector **n**), projecting a shape onto it means finding the range [min, max] of the dot product `dot(vertex, n)` across all vertices of the shape.

```
function project(shape, axis):
    min_proj = +infinity
    max_proj = -infinity
    for each vertex v in shape:
        p = dot(v, axis)
        min_proj = min(min_proj, p)
        max_proj = max(max_proj, p)
    return (min_proj, max_proj)
```

The result is a 1D interval on the number line. If the intervals of the two shapes overlap, that axis does not separate them. If they do not overlap, you have found a separating axis — stop immediately and report no collision.

The **overlap amount** on an axis is:
```
overlap = min(maxA, maxB) - max(minA, minB)
```

If `overlap < 0`, the shapes are separated on this axis. If `overlap >= 0`, they overlap by that amount. The axis with the smallest positive overlap across all tested axes is the **minimum translation vector** (MTV) axis — the direction that requires the least movement to separate the shapes.

### Support Functions and Convex Hulls

For shapes defined as vertex lists, the inner loop above is O(n) per vertex count. For common shapes — circles, capsules, spheres — you can compute the projection analytically. A sphere of radius r centered at position c projects onto axis n as `[dot(c, n) - r, dot(c, n) + r]`. This is why physics engines represent complex objects as combinations of primitive shapes wherever possible.

The general concept of "find the vertex farthest along axis n" is called the **support function** (or support mapping). It is the heart of the more advanced GJK algorithm discussed briefly at the end of this lesson.

### Oriented Bounding Boxes (OBBs)

An **axis-aligned bounding box** (AABB, from L05) uses world-space X/Y/Z axes. An **oriented bounding box** (OBB) stores its own local axes — typically the three columns of a rotation matrix — and its half-extents (half-widths along each local axis).

OBBs are one of the most common convex shapes in game physics because:
- They fit box-shaped objects exactly rather than over-approximating as an AABB.
- SAT with two OBBs requires exactly 15 axis tests in 3D (3 + 3 + 9 cross products), which is fast enough to be a narrow-phase test rather than just a broad-phase one.
- In 2D, two OBBs require 4 axis tests.

To project an OBB onto an axis n, you do not iterate vertices. You use the analytical formula:

```
// OBB defined by center C, local axes (u, v, w), half-extents (eu, ev, ew)
projected_center = dot(C, n)
projected_radius = abs(dot(u, n)) * eu
                 + abs(dot(v, n)) * ev
                 + abs(dot(w, n)) * ew
min_proj = projected_center - projected_radius
max_proj = projected_center + projected_radius
```

That projected_radius formula is the key insight: you sum up how much each local axis contributes to the shadow on n. This is a constant-time projection regardless of box complexity, and it falls directly out of the definition of the OBB.

### Finding the Minimum Translation Vector

As you test each axis, track the axis where the overlap is smallest (but still positive). When all axes pass the overlap test, that minimum-overlap axis becomes the **collision normal** and the overlap amount becomes the **penetration depth**.

```mermaid
flowchart TD
    A["Gather candidate axes<br/>(face normals, edge cross products)"] --> B["Pick next untested axis n"]
    B --> C["Project A and B onto n"]
    C --> D{"Projections overlap?"}
    D -->|No| E["Not colliding<br/>(n is a separating axis)"]
    D -->|Yes| F{"More axes to test?"}
    F -->|Yes| B
    F -->|No| G["Colliding — axis with<br/>smallest overlap is the MTV"]
```
*SAT tests each candidate axis in turn and exits the moment it finds a gap.*

One subtlety: the normal must point from shape A toward shape B. After finding the minimum axis, check:
```
if dot(center_B - center_A, normal) < 0:
    normal = -normal
```

This ensures the normal points in the right direction for the response step. Without this, you might push the bodies the wrong way.

### Building the Contact Manifold

A **contact manifold** is the full description of how two shapes are touching: not just "are they overlapping" but "where exactly are they touching, along what normal, and how deep." A manifold can have one or two contact points (in 2D) or up to four contact points (in 3D, for a face-face contact between boxes).

Why do you need multiple contact points? Imagine two flat boxes resting on each other. The contact is an entire edge or face. If you compute only one contact point, a torque might spin one box off the other in a single frame because only one point of contact is being resolved. Two or four contact points form a stable contact region that produces physically plausible stacking and resting contact.

**The clipping algorithm for convex polygons (Sutherland-Hodgman style):**

1. Identify the **reference edge**: the edge of the shape whose normal is closest to the collision normal. This is the edge (or face in 3D) most "head-on" to the collision.
2. Identify the **incident edge**: the edge of the other shape closest to the reference edge.
3. Clip the incident edge against the side planes of the reference edge's neighboring faces.
4. Keep only the clipped points that are on or inside the reference face.
5. The surviving points become your contact manifold.

In code this looks like:

```
function find_contact_manifold(A, B, normal, depth):
    ref_edge = find_best_edge(A, normal)       // edge whose normal best matches collision normal
    inc_edge = find_best_edge(B, -normal)      // edge on B most anti-aligned to normal

    clipped = clip_segment_to_line(inc_edge, ref_edge.left_neighbor_normal)
    clipped = clip_segment_to_line(clipped,  ref_edge.right_neighbor_normal)

    // Discard points above the reference edge (separated side)
    contact_points = []
    for each point p in clipped:
        separation = dot(p - ref_edge.vertex, normal)
        if separation <= 0:
            contact_points.append(ContactPoint(p, normal, -separation))

    return contact_points
```

The clipping is what produces a physically stable manifold. Without it, you get single-point contacts for every edge-edge or face-face situation, leading to jittering and objects that spin and tip when they should rest stably.

**For OBBs specifically**, the reference/incident edge logic extends naturally to 3D faces. Instead of clipping a line segment, you clip a convex polygon against the four side planes of the reference face. The implementation is more code but structurally identical.

### GJK and EPA: The Alternative Approach

SAT is excellent for shapes with a small number of faces. For high-vertex-count convex meshes, iterating every edge pair becomes expensive — a mesh with 50 edges per shape requires 50 + 50 + 50×50 = 2600 axis tests in 3D. The **Gilbert-Johnson-Keerthi (GJK) algorithm** is the standard alternative for arbitrary convex shapes.

GJK works on the **Minkowski difference** of two shapes: the set of all vectors `A - B` where A is a point in shape A and B is a point in shape B. If the Minkowski difference contains the origin, the shapes overlap. GJK is an iterative algorithm that finds the point in the Minkowski difference closest to the origin by building and shrinking a simplex (triangle in 2D, tetrahedron in 3D).

GJK answers "are they colliding?" but not "how much?" For penetration depth, you follow GJK with the **Expanding Polytope Algorithm (EPA)**, which inflates the simplex found by GJK to find the closest point on the Minkowski difference boundary to the origin — giving you the penetration depth and normal.

GJK + EPA is used by Bullet, PhysX, and Box2D's newer versions for complex convex shapes. SAT is preferred for simple shapes (OBBs, convex polygons with few vertices) because it is conceptually simpler, requires no iteration, and produces the manifold and MTV directly without a separate EPA pass.

You do not need to implement GJK/EPA for this rung. Knowing they exist, and knowing that SAT is the right tool for OBBs and low-vertex polygons while GJK+EPA scales better to arbitrary convex meshes, is the judgment you need.

---

## The Workflow (copy this)

**Goal:** Implement a function `sat_collide(A, B)` that returns `{ colliding: bool, normal: vec2, depth: float, contacts: [vec2] }`.

**Step 1 — Gather candidate axes.**

```
axes = []
for each edge e in A:
    axes.append(perpendicular(e.direction))   // outward face normal
for each edge e in B:
    axes.append(perpendicular(e.direction))
// In 3D, add cross products of edge directions here
```

Normalize all axes. Skip near-zero or near-duplicate axes.

**Step 2 — Project and test each axis.**

```
min_overlap = +infinity
best_axis = null

for each axis n in axes:
    (minA, maxA) = project(A, n)
    (minB, maxB) = project(B, n)
    overlap = min(maxA, maxB) - max(minA, minB)
    if overlap < 0:
        return { colliding: false }   // separating axis found, early exit
    if overlap < min_overlap:
        min_overlap = overlap
        best_axis = n
```

**Step 3 — Orient the normal.**

```
if dot(center_of(B) - center_of(A), best_axis) < 0:
    best_axis = -best_axis
```

**Step 4 — Build the contact manifold.**

```
ref_edge = best_edge(A, best_axis)
inc_edge = best_edge(B, -best_axis)
contacts = clip_and_filter(ref_edge, inc_edge, best_axis)
```

**Step 5 — Return.**

```
return {
    colliding: true,
    normal: best_axis,
    depth: min_overlap,
    contacts: contacts
}
```

---

## Produce the Artifact

Your self-check is to implement the above and test it against at least three scenarios:

**Scenario 1 — Separated boxes, no collision.**
Two unit squares, one centered at (0, 0) and one at (3, 0). Expected: `colliding = false`.

**Scenario 2 — Overlapping boxes, face-face contact.**
Two unit squares, one at (0, 0) and one at (0.5, 0) (half-overlapping horizontally). Expected: `colliding = true`, `normal` pointing along X, `depth ≈ 0.5`, two contact points forming a vertical edge.

**Scenario 3 — Rotated box vs axis-aligned box.**
A square at (0, 0) and a square rotated 45 degrees at (1.2, 0). This tests whether your axis gathering handles rotated edge normals correctly. At 45 degrees, the rotated box's edges point at 45° and 135°, so the normals are at 45° increments. You should detect either contact or separation depending on exact positions.

**Scenario 4 — Edge-to-edge contact.**
Two diamonds (squares rotated 45°) touching tip-to-tip. The contact manifold should be a single point at the touching tips.

For each scenario, print or assert the full return value. If your normals are flipping direction unpredictably or your depths are negative, revisit Step 3 (normal orientation) and the sign convention in your overlap formula.

**Implementation checklist:**
- [ ] Edge normals are computed as outward-facing (not inward)
- [ ] All axes are normalized before use
- [ ] Early exit on first separating axis found
- [ ] Normal is oriented from A toward B
- [ ] Contact points are computed by clipping, not just midpoints
- [ ] Clipped points below the reference face are discarded

---

## Pitfalls

**1. Inward-facing normals.**
If you take the perpendicular of an edge going counterclockwise, you get an inward normal for a CCW polygon. The direction of the normal does not affect whether you detect a separating axis (only the overlap amount matters), but it will break your contact manifold and normal orientation.
*Fix:* Consistently define polygon winding (CCW or CW) and compute outward normals accordingly. Test by checking that `dot(normal, center_of_polygon - edge_midpoint) < 0` — outward normals point away from the center.

**2. Missing edge-edge cross product axes in 3D.**
In 3D, testing only face normals is not sufficient. Two boxes edge-to-edge can be separated along an axis that is the cross product of their respective edge directions, even though neither face normal separates them.
*Fix:* In 3D, always add cross products of every unique edge direction from A with every unique edge direction from B. For OBBs this is 3×3 = 9 extra axes.

**3. Degenerate cross product axes.**
When two edge directions are nearly parallel, their cross product is nearly zero. Using a zero or near-zero vector as an axis produces meaningless projections.
*Fix:* After computing each cross product, check its length. If `length(cross) < epsilon`, skip that axis entirely.

**4. Not flipping the normal toward B.**
The SAT overlap detection is symmetric — it does not care which body is A and which is B. But the response step needs the normal to consistently point from A toward B to know which direction to apply the impulse.
*Fix:* After selecting the best axis, always check `dot(centroid_B - centroid_A, best_axis)` and negate if negative.

**5. Single-point manifolds for face-face contacts.**
If you only return the deepest vertex of the incident shape as the contact point, stacking becomes unstable. Two boxes on top of each other will rock and spin because only one corner is resolved per frame.
*Fix:* Implement the full reference/incident edge clipping. For 2D, this is about 30 lines of code. It is absolutely worth doing.

**6. Forgetting to handle tunneling at high speeds.**
SAT is a discrete test — it checks overlap at the current frame's positions. A very fast-moving small object can pass through a thin wall in a single frame.
*Fix:* This is the continuous collision detection (CCD) problem. SAT alone does not solve it. Use swept-shape tests or CCD as a post-pass for fast-moving objects. This is a known limitation of discrete narrow-phase algorithms.

**7. Testing too many axes for complex meshes.**
For a mesh with 100 edges, you get 200 axes in 2D and 100 + 100 + 10000 = 10200 in 3D. This is too slow for per-frame narrow phase.
*Fix:* Use SAT only for simple shapes (OBBs, convex polygons with < ~20 vertices). For complex convex meshes, use GJK + EPA. For complex concave meshes, decompose to convex pieces first.

**8. Confusing SAT's axes with collision response normals.**
SAT gives you the axis of minimum overlap as the MTV direction. In simple cases, this is also the contact normal you feed to the impulse solver. But for curved surfaces or very thin edge contacts, the "true" contact normal and the MTV axis can diverge slightly.
*Fix:* For convex polygons, the MTV axis is the correct contact normal. For rounded shapes combined with SAT, you may need to blend or choose normals more carefully. In most game physics engines this edge case is handled by the manifold clipping step.

---

## Terms Used

- **Convex shape** — a shape where any line segment connecting two interior points lies entirely inside the shape. No dents or holes.
- **Concave shape** — a shape with at least one dent or fold inward, violating the convexity condition.
- **Convex decomposition** — the process of splitting a concave shape into a set of convex pieces that together cover the original shape.
- **Separating Axis Theorem (SAT)** — the theorem stating that two convex shapes are non-intersecting if and only if there exists at least one axis whose projections of the two shapes do not overlap.
- **Separating axis** — an axis (direction vector) along which the projections of two shapes are disjoint. Its existence proves no collision.
- **Projection** — the shadow cast by a shape onto an axis; computed as the interval [min dot product, max dot product] across all vertices.
- **Face normal** — the unit vector perpendicular to a face (edge in 2D, polygon face in 3D), pointing outward from the shape's interior.
- **Support function** — given a direction n, returns the point on the shape farthest in that direction. Used in GJK and implicitly in SAT projections.
- **Oriented Bounding Box (OBB)** — a box aligned with a body's local coordinate axes rather than world axes. Defined by a center, three local axes (rotation matrix columns), and three half-extents.
- **Half-extent** — half the width of an OBB along one of its local axes.
- **Minimum Translation Vector (MTV)** — the shortest displacement that would separate two overlapping shapes. Its direction is the collision normal; its magnitude is the penetration depth.
- **Penetration depth** — how far two shapes overlap along the MTV axis.
- **Collision normal** — the unit vector defining the direction of the contact. Points from shape A toward shape B by convention.
- **Contact manifold** — the complete description of a contact: one or more contact points, the shared normal, and the penetration depth at each point.
- **Contact point** — a specific world-space location where the two shapes touch or overlap.
- **Reference edge / face** — the edge or face of one shape whose normal most closely aligns with the collision normal. Used as the clipping reference in manifold generation.
- **Incident edge / face** — the edge or face of the other shape that is most anti-aligned to the collision normal. Gets clipped against the reference face planes.
- **Sutherland-Hodgman clipping** — an algorithm that clips a polygon against a half-plane, used to find the contact polygon from the incident face intersection.
- **GJK (Gilbert-Johnson-Keerthi)** — an iterative algorithm that determines whether two convex shapes intersect by operating on their Minkowski difference simplex.
- **EPA (Expanding Polytope Algorithm)** — an algorithm that follows GJK to compute penetration depth and contact normal for intersecting convex shapes.
- **Minkowski difference** — the set `{ a - b : a in A, b in B }`. Contains the origin if and only if A and B intersect.
- **Simplex** — a geometric figure: line segment (1D), triangle (2D), tetrahedron (3D). Used in GJK as the iterative search structure.
- **V-HACD** — Volumetric Hierarchical Approximate Convex Decomposition; a common library for automatically decomposing concave meshes into convex pieces.
- **Winding order** — the convention (clockwise or counter-clockwise) used when listing polygon vertices, determining the direction of computed edge normals.
- **CCD (Continuous Collision Detection)** — techniques that detect collisions between frames, preventing tunneling of fast-moving objects. SAT alone does not provide CCD.

---

## Going Deeper

Before moving to the next rung, make sure you have genuinely internalized these by practicing:

**Build it twice.** Implement SAT for 2D convex polygons first. Once that works reliably, implement OBB vs OBB in 3D. The 3D version forces you to understand the edge-edge cross product axes in a way that 2D never tests.

**Stress-test your manifold.** Create a scene where a box sits on a flat floor. If your manifold is correct, the box will not rock or vibrate. If you have a single-point manifold, it will spin. This is the most viscerally satisfying test of a correct implementation.

**Read the Box2D source (Erin Catto).** The `b2CollidePolygons` function in Box2D v2 is one of the cleanest, most commented implementations of polygon SAT with full manifold generation in the public domain. Reading it is an education in itself — Catto's comments explain every subtle decision.

**Study the GJK visualizer.** Casey Muratori's "Implementing GJK" (available as a recorded lecture) includes a step-through visualization that makes GJK click in a way that text descriptions rarely do. Even if you never implement GJK, understanding its geometric intuition makes you a stronger collision programmer.

**Try concave decomposition.** Take a concave polygon (star, L-shape), decompose it by hand into convex pieces, and run SAT on each piece pair. Watch how the union of all piece collisions composes back into the correct overall collision. This makes convex decomposition feel real rather than abstract.

---

With SAT giving you accurate collision detection, contact normals, penetration depths, and manifolds, you have everything you need to *know* that two shapes are colliding and *where* they are colliding. What you do not yet have is the physics of what happens next: how do the objects bounce, how do they slow each other down through friction, how do you resolve multiple simultaneous contacts without objects sinking into the floor?

That is the domain of **collision response** — the topic of L08. Armed with a contact manifold from SAT, you will apply impulses: instantaneous velocity changes computed from the relative velocity at the contact point, the masses and inertia tensors of the bodies, and a coefficient of restitution (bounciness). You will also add tangential friction impulses that resist sliding. The manifold you just learned to compute is the exact input that the impulse solver consumes. Every data field — the contact normal, the contact points, the penetration depth — has a direct role in the impulse equations. The work you did in this lesson is not bookkeeping; it is the foundation that makes physically plausible response possible.
