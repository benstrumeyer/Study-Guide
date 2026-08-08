# L05 — AABBs, Circles, and Spheres — Detecting Overlap and Measuring Penetration

> **Shapes lie, but boxes and circles never do**: every collision system in existence approximates your beautiful geometry with something simpler, and knowing exactly how that approximation works is the skill that separates physics programmers from physics users.

**Tier:** Intermediate  ·  **Lesson handle:** Detect overlap between two AABBs and between two circles/spheres, and for each colliding pair compute the collision normal and penetration depth, then separate the objects along that normal.

---

## Intuition

Imagine you are moving furniture through a narrow hallway. You don't carefully measure the curved arm of the sofa against the curved door frame. You grab two cardboard boxes — one that fits around the sofa, one that fits around the door frame — and you check whether the boxes would overlap. If the boxes don't overlap, the sofa gets through fine. If the boxes do overlap, you know contact is possible and you do the more careful measurement.

That is almost exactly what every game engine in existence does at the collision detection stage. Your character model might be a beautifully sculpted mesh with ten thousand triangles, but when the engine wants to know whether you're touching a wall, it wraps you in a box — or a sphere — and tests that instead. The box is wrong in the details. The sofa's arm sticks out a little past the box. But the box is so much cheaper to test that you can afford to run it for every pair of objects in the scene sixty times per second, and that is a bargain worth taking.

This lesson is about those cheap shapes: the axis-aligned bounding box (AABB) and the circle/sphere. You will learn not just how to detect that two shapes overlap, but how to measure exactly how much they overlap and in which direction — the penetration depth and the collision normal. Those two numbers are what you hand to the response system (covered in later rungs) to push objects apart, bounce them, or trigger a game event.

Think of penetration depth as how far two soap bubbles have sunk into each other, and the collision normal as the direction you would push to pop them apart with the minimum effort.

---

## What's Actually Happening

### Why We Approximate with Bounding Volumes

The word "bounding" just means "contains." A bounding volume is any simple shape that fully contains your object. The key desiderata are:

1. **Cheap overlap test.** Two comparisons, two subtractions — not ten thousand triangle-triangle tests.
2. **Tight fit.** The tighter the volume hugs your object, the fewer false-positive collisions you produce. A loose bounding box causes you to reject a jump that should have cleared a ledge.
3. **Fast update.** When the object moves or rotates, recomputing the bounding volume should cost almost nothing.

The AABB and the sphere are the two volume types that satisfy all three criteria with minimal code. They are the bedrock of every collision system. Oriented bounding boxes (OBBs), capsules, convex hulls, and triangle meshes come later and build on these ideas.

### Axis-Aligned Bounding Box (AABB)

"Axis-aligned" means the box's faces are always parallel to the world coordinate axes. It cannot rotate. That constraint is what makes the math trivial.

An AABB in 2D is defined by two points: its minimum corner `(min.x, min.y)` and its maximum corner `(max.x, max.y)`. In 3D you add `min.z` and `max.z`. You can equivalently represent it as a center point plus half-extents:

```
center = (min + max) / 2
halfExtents = (max - min) / 2
```

Both representations are common. Half-extents representation is slightly more convenient when computing overlaps and normals, so many engines use it internally. I'll use both here so you're comfortable reading either form.

**The overlap test for two AABBs** exploits a beautiful property: two axis-aligned boxes overlap if and only if they overlap on every axis simultaneously. This is the separating axis theorem (SAT) applied to the simplest possible case.

Consider the x-axis only. Box A occupies the interval `[A.min.x, A.max.x]`. Box B occupies `[B.min.x, B.max.x]`. These two intervals overlap if and only if:

```
A.min.x <= B.max.x  AND  B.min.x <= A.max.x
```

If either of those fails, there is a gap between the boxes along x, and they cannot possibly be colliding — regardless of what's happening on y or z. Now repeat for every axis. If all axes show overlap, the boxes intersect. If any axis shows no overlap, they are separated.

In 2D that's two axis checks. In 3D it's three. That's the entire algorithm. Here it is as pseudocode:

```
function aabb_overlap(A, B) -> bool:
    if A.max.x < B.min.x or B.max.x < A.min.x: return false
    if A.max.y < B.min.y or B.max.y < A.min.y: return false
    // 3D only:
    if A.max.z < B.min.z or B.max.z < A.min.z: return false
    return true
```

The early-out is intentional: as soon as you find a separating axis, you stop. On average, many pairs are separated, so the early-out fires quickly.

### Circle and Sphere Overlap

A circle in 2D (or sphere in 3D) is defined by a center point and a radius. The overlap test is even simpler than AABB.

Two circles overlap if the distance between their centers is less than the sum of their radii:

```
d = length(B.center - A.center)
overlapping = d < A.radius + B.radius
```

One critical implementation detail: **avoid the square root**. `length()` involves a square root, which is slower than multiplication. Compare squared quantities instead:

```
dx = B.center.x - A.center.x
dy = B.center.y - A.center.y
distSquared = dx*dx + dy*dy
radiusSum = A.radius + B.radius
overlapping = distSquared < radiusSum * radiusSum
```

In a tight physics loop you may be running this check millions of times per second. Eliminating even one square root per pair is meaningful.

### The Collision Normal

Detecting overlap is only half the job. The response system needs to know: in which direction should the objects be pushed apart? That direction is the **collision normal** — a unit vector pointing from one object's center to the other's (or more precisely, pointing in the direction of minimum separation).

**For circles/spheres**, the collision normal is trivially the normalized vector from center A to center B:

```
delta = B.center - A.center
normal = normalize(delta)   // unit vector pointing from A toward B
```

This is exact. Circles are perfectly symmetric, so any direction you push along the line connecting centers is geometrically valid, and the line connecting centers is the direction of minimum separation by definition.

If the two circles are exactly concentric (`delta` is the zero vector), the distance is zero and the normal is undefined. In practice this is rare and you handle it by choosing an arbitrary fallback normal like `(1, 0)` or `(0, 1)`.

**For AABBs**, the collision normal is whichever axis has the smallest overlap — the axis along which the least work is required to separate them. This is the minimum translation vector (MTV) axis.

Compute the overlap on each axis:

```
overlapX = min(A.max.x, B.max.x) - max(A.min.x, B.min.x)
overlapY = min(A.max.y, B.max.y) - max(A.min.y, B.min.y)
// 3D: overlapZ = min(A.max.z, B.max.z) - max(A.min.z, B.min.z)
```

Each of these values is positive when there's overlap (you verified overlap already). The smallest value is the penetration depth, and the axis it belongs to is the collision normal axis.

Then you need to point the normal in the right direction (from A toward B along that axis):

```
if overlapX <= overlapY:         // X axis has smallest overlap
    penetrationDepth = overlapX
    if A.center.x < B.center.x:
        normal = (1, 0)          // A is left of B, push B rightward
    else:
        normal = (-1, 0)         // A is right of B, push B leftward
else:                            // Y axis has smallest overlap
    penetrationDepth = overlapY
    if A.center.y < B.center.y:
        normal = (0, 1)
    else:
        normal = (0, -1)
```

In 3D you extend this to three comparisons. The collision normal for an AABB pair is always axis-aligned — always one of `(±1,0,0)`, `(0,±1,0)`, or `(0,0,±1)`. This is a consequence of the axis-aligned constraint and it greatly simplifies response.

### Penetration Depth

Penetration depth is how far the two objects are overlapping — the minimum distance you must move them apart (total) to end the overlap. It is always positive when a collision exists.

For circles/spheres:

```
penetrationDepth = (A.radius + B.radius) - distance(A.center, B.center)
```

This is the sum of radii minus the actual distance. When they just touch, it's zero. When they overlap, it's positive.

For AABBs it's the smallest axis overlap you computed above — the value of `overlapX` or `overlapY` (or Z) on whichever axis you chose as the normal.

### Separating the Objects Along the Normal

Once you have the normal and the penetration depth, separating the objects is straightforward. If both objects are dynamic (both can move), you typically split the correction proportionally — each moves half the penetration depth in opposite directions:

```
correction = normal * (penetrationDepth / 2)
A.position -= correction    // push A away from B
B.position += correction    // push B away from A
```

If one object is static (a wall, the floor), you move only the dynamic object the full penetration depth:

```
dynamicObject.position -= normal * penetrationDepth  // for collision normal pointing from A to B, push A
```

This positional correction is called **position projection** or **positional correction**. It is the minimum translation vector (MTV) in action. After applying it, the objects are exactly touching at their surfaces — zero penetration, zero separation. Whether that's what you want depends on the response method, but as a clean-up pass it's always correct.

### Point-in-Shape Containment

A simpler but related test: is a given point `P` inside a shape?

**Point in AABB:**
```
inside = (P.x >= A.min.x AND P.x <= A.max.x
      AND P.y >= A.min.y AND P.y <= A.max.y)
// 3D: add Z check
```

**Point in circle/sphere:**
```
inside = distSquared(P, circle.center) <= circle.radius * circle.radius
```

Point containment is used in picking (is the mouse cursor inside an object?), zone triggers (is the player inside a region?), and as a building block for more complex tests.

### Mixed Test: Circle vs. AABB

The mixed test is more interesting than either pure test. You want to know whether a circle overlaps with an axis-aligned box. This is extremely common: a ball bouncing off a wall tile, a circular character colliding with a rectangular platform.

The key insight is: **find the closest point on the box to the circle's center, then check if that closest point is within the circle's radius.**

The closest point on an AABB to a point P is computed by clamping P's coordinates to the box's extents:

```
closest.x = clamp(P.x, box.min.x, box.max.x)
closest.y = clamp(P.y, box.min.y, box.max.y)
// 3D: closest.z = clamp(P.z, box.min.z, box.max.z)
```

Then:
```
delta = P - closest           // vector from closest box point to circle center
distSquared = dot(delta, delta)
overlapping = distSquared < circle.radius * circle.radius
```

If the circle's center is inside the box, `closest == P`, `delta == (0,0)`, and `distSquared == 0` — the circle is fully inside the box, definitely overlapping.

For the normal and penetration depth in the circle-vs-AABB case, there are two sub-cases:

**Sub-case A: Circle center is outside the box.** The normal points from `closest` toward the circle center: `normal = normalize(delta)`. The penetration depth is `circle.radius - length(delta)`.

**Sub-case B: Circle center is inside the box.** This is the tricky case. You need to find which box face is closest to the center and use that face's normal. Compute the distance from the center to each face:

```
distLeft   = P.x - box.min.x
distRight  = box.max.x - P.x
distBottom = P.y - box.min.y
distTop    = box.max.y - P.y
```

The smallest distance tells you which face is nearest. The normal points outward through that face, and the penetration depth is `circle.radius + smallest_face_distance`.

This is a complete, correct circle-vs-AABB test and is what most 2D platformers use internally under the hood.

### The Tunneling Problem

Everything above assumes that at the moment you run the detection, the objects' positions reflect their current state accurately. But what if an object is moving very fast?

Imagine a bullet. Each frame it moves several meters. Its AABB at frame N and at frame N+1 do not overlap a thin wall — but the bullet clearly passed through the wall mid-frame. Neither snapshot captured the transit. This is **tunneling** (also called **ghost collision** or **bullet-through-paper**).

Discrete collision detection — testing positions at fixed time snapshots — is inherently vulnerable to this. The faster an object relative to the size of what it's hitting, the worse the problem.

There are three practical responses:

1. **Limit velocity.** Enforce a maximum speed such that no object can travel more than its own diameter in one frame. Simple, effective for most games. A character running at 10 m/s through a wall 0.5 m thick: if your frame is 1/60 s, the character moves 0.167 m per frame — less than the wall's thickness. Safe.

2. **Sweep testing / continuous collision detection (CCD).** Instead of testing point A and point B, you sweep the bounding volume along its path and find the time of first contact. This is geometrically more expensive and is what the next rungs address. Many engines expose CCD as a flag on rigidbodies (Unity's `Collision Detection Mode: Continuous`, Godot's `continuous_cd` property) exactly because it's expensive and only needed for fast-moving objects.

3. **Substep simulation.** Run multiple smaller physics steps per frame. If a frame is 16 ms, run four steps of 4 ms each. Objects effectively move slower relative to each frame, reducing tunneling without changing the detection algorithm. This has a CPU cost proportional to the number of substeps.

For now, be aware of tunneling and apply the velocity-cap approach. The deeper tools come in later rungs.

---

## The Workflow (copy this)

Here is the complete workflow for detecting, measuring, and resolving simple-shape collisions. Follow these steps in order every physics tick.

**Step 1 — Represent your shapes.**
Make sure each collidable object stores its bounding shape in a consistent format.
- AABB: store as `(min, max)` or `(center, halfExtents)`. Pick one and be consistent.
- Circle/sphere: store as `(center, radius)`.
- When the object moves (from Verlet or any integrator), update the bounding shape's position to match.

**Step 2 — Detect overlap.**
For each pair of objects:
- AABB vs. AABB: run the interval overlap test on each axis. Early-out on the first separating axis found.
- Circle vs. circle: compare squared distance to squared sum of radii.
- Circle vs. AABB: clamp circle center to box, compare squared distance to squared radius.
- If no overlap detected, skip the rest for this pair.

**Step 3 — Compute the collision normal.**
- Circle vs. circle: `normalize(B.center - A.center)`.
- AABB vs. AABB: find the axis with the smallest overlap; point the normal from A toward B along that axis.
- Circle vs. AABB: if center is outside box, `normalize(center - closest)`; if center is inside box, use the nearest face's outward normal.

**Step 4 — Compute penetration depth.**
- Circle vs. circle: `(rA + rB) - distance(centerA, centerB)`.
- AABB vs. AABB: the smallest axis overlap value.
- Circle vs. AABB: `radius - distance(center, closest)` (or `radius + face_distance` if inside).

**Step 5 — Separate the objects.**
- Both dynamic: push each object `penetrationDepth / 2` in opposite directions along the normal.
- One static: push only the dynamic object `penetrationDepth` in the direction that removes overlap.

**Step 6 — Record the contact for response.**
Store the normal and penetration depth in a contact structure. The velocity response (impulse calculation, friction, restitution) will use these in the next step of your physics pipeline. If you're using a simple Verlet setup, you may also zero the velocity component along the normal to prevent sticking or jitter.

```typescript
interface Contact {
  pair: [objectIdA: number, objectIdB: number];
  normal: { x: number; y: number };  // unit vector, points A toward B
  depth: number;                     // penetration depth, always > 0
}

const contact: Contact = { pair: [12, 47], normal: { x: 1, y: 0 }, depth: 1.5 };
```

---

## Produce the Artifact

Your lesson handle is: **detect overlap between two AABBs and between two circles/spheres, and for each colliding pair compute the collision normal and penetration depth, then separate the objects along that normal.**

Work through this self-check in whichever language you prefer. Try to do it from memory, then consult the lesson only to verify.

### Exercise A — AABB vs. AABB

Set up these two boxes:
```
A: min=(1, 2), max=(5, 6)
B: min=(3, 4), max=(8, 9)
```

1. Do they overlap? Check both axes.
   - X: A.max.x=5 >= B.min.x=3? Yes. B.max.x=8 >= A.min.x=1? Yes. Overlap on X.
   - Y: A.max.y=6 >= B.min.y=4? Yes. B.max.y=9 >= A.min.y=2? Yes. Overlap on Y.
   - Result: **overlapping.**

2. Compute overlaps per axis.
   - overlapX = min(5,8) - max(1,3) = 5 - 3 = **2**
   - overlapY = min(6,9) - max(2,4) = 6 - 4 = **2**

3. Which axis has smaller overlap? They're equal — pick X as a tiebreaker (or Y; either is valid).

4. Collision normal: A.center.x = 3, B.center.x = 5.5. B is to the right of A. Normal = **(1, 0)**.

5. Penetration depth = **2**.

6. Separation (assume both dynamic):
   - correction = (1,0) * (2/2) = (1,0)
   - A.position -= (1,0) → A shifts left by 1
   - B.position += (1,0) → B shifts right by 1

Now try it with the boxes only barely overlapping (move B so its min.x = 4.9). Verify you get a much smaller penetration depth and the same normal direction.

### Exercise B — Circle vs. Circle

```
A: center=(0, 0), radius=3
B: center=(4, 0), radius=2
```

1. Sum of radii = 3 + 2 = 5.
2. Distance = 4. Since 4 < 5, **overlapping**.
3. Normal = normalize((4,0) - (0,0)) = normalize((4,0)) = **(1, 0)**.
4. Penetration depth = 5 - 4 = **1**.
5. Separation (both dynamic): move each 0.5 units along the normal.
   - A moves to (-0.5, 0), B moves to (4.5, 0). Now distance = 5 = sum of radii. Touching, not overlapping.

Now try with `B.center = (6, 0)`. Distance = 6 > 5. **No overlap.** No further computation needed.

### Exercise C — Implement it in Code

Write these functions in your language of choice (JavaScript, Python, C++, Rust, GDScript — whatever you use):

```
// Returns null if no collision, otherwise {normal, depth}
function testAABB(A, B):
    ...

function testCircles(A, B):
    ...
```

Call them from a simple loop over an array of objects. Print collisions to the console. Manually verify at least three cases: no overlap, barely overlapping, heavily overlapping. Measure that after applying the MTV separation, the objects are no longer overlapping.

This implementation exercise is the real artifact. If you can write these from memory and they pass your manual tests, you own this rung.

---

## Pitfalls

**1. Forgetting to square the radii comparison for circles.**
You compute `distSquared` but compare it to `rSum` instead of `rSum * rSum`. Result: collisions fire only when objects are much closer than they should be.
*Fix:* Always pair squared distance with squared radius sum: `distSquared < rSum * rSum`. If you want the actual distance, compute it separately and explicitly from `sqrt(distSquared)`.

**2. Using wrong signs for the AABB normal.**
You pick X as the collision axis but flip the normal direction. Now the MTV pushes A into B instead of out of it.
*Fix:* Derive the sign from the centers, not from the overlap value. If `A.center.x < B.center.x`, the normal pointing from A toward B on the X axis is `(+1, 0)`. Write a unit test: after applying the MTV, assert `aabb_overlap(A, B) == false`.

**3. Updating the bounding box at the wrong time.**
You move the object's logical position but forget to update its AABB, so the physics sees a "ghost" bounding box from the previous frame.
*Fix:* Make `update_bounding_box()` part of the same function or immediately follow every position change. Never access an AABB without having recomputed it after the last move.

**4. Applying the MTV twice.**
You apply the positional correction in step 5, then your response code applies another correction before you've re-run detection. Objects suddenly teleport.
*Fix:* Keep track of whether a correction has already been applied in this tick. Either apply the MTV in detection or in response — not both. Most engines separate the "find contacts" pass from the "resolve contacts" pass and apply corrections once at the end.

**5. Not handling the zero-distance case for circles.**
Two circles with the same center produce `delta = (0, 0)`. `normalize(delta)` is a division by zero or produces a NaN normal.
*Fix:* Check `distSquared < epsilon` before normalizing. If true, emit an arbitrary fallback normal like `(1, 0)` and log a warning. In practice, if two objects start in exactly the same place, something upstream has gone wrong.

**6. Applying equal correction to a static and dynamic object.**
You split the penetration depth 50/50 but one of the objects is a wall that should never move.
*Fix:* Check each object's `is_static` flag. Move only the dynamic object. Or use a mass-based split: the correction for each object is `(otherMass / totalMass) * penetrationDepth`, so an infinitely massive static object absorbs zero correction.

**7. Confusing the collision normal direction.**
The normal convention varies by engine. Some engines define it as pointing from A to B (into B), others as pointing from B to A (away from contact, out of A). If you mix conventions, your response math will push objects the wrong way.
*Fix:* Pick a convention and document it. A common one: "the normal always points from the first object to the second." Write it in a comment at the top of your collision module and never deviate.

**8. Ignoring floating-point rounding in border cases.**
Two boxes that "should" be touching with zero overlap are detected as overlapping with overlap = 1e-7 due to floating-point precision. You apply a tiny MTV every frame, causing a faint visible shake.
*Fix:* Add a small slop tolerance. Only treat the pair as overlapping if `penetrationDepth > 0.001` (tune the threshold to your units). Many engines call this the "contact slop" or "penetration slop."

---

## Terms Used

- **Axis-aligned bounding box (AABB):** A rectangular bounding volume whose faces are always parallel to the world axes. Cannot rotate independently of the world. Defined by `(min, max)` corners or by `(center, halfExtents)`.

- **Bounding volume:** A simple shape (box, sphere, capsule) that fully contains an object, used to approximate it for cheap collision tests.

- **Center / half-extents representation:** An alternative to `(min, max)` for AABBs. `center = (min + max) / 2`, `halfExtents = (max - min) / 2`.

- **Circle (2D) / Sphere (3D):** A bounding volume defined by a center point and a radius. The set of all points within that radius of the center.

- **Closest point on box:** The point on an AABB's surface (or interior) nearest to a given query point. Computed by clamping the query point's coordinates to the box's extents.

- **Collision normal:** A unit vector indicating the direction along which two objects should be pushed apart. Points from the first object toward the second (or from the contact surface outward).

- **Continuous collision detection (CCD):** A detection method that tests the entire swept volume of an object's path between frames, not just its position at frame endpoints. Prevents tunneling.

- **Discrete collision detection:** Testing object positions only at fixed time snapshots. Fast but vulnerable to tunneling for fast-moving objects.

- **Early-out:** An optimization that stops computation as soon as the result is determined. In AABB testing, returning false immediately on the first separating axis found.

- **Interval overlap test:** The check whether two 1D intervals `[a1, a2]` and `[b1, b2]` intersect. They do if `a1 <= b2 AND b1 <= a2`.

- **Minimum translation vector (MTV):** The shortest vector that, when applied to one (or both) objects, resolves the overlap. Its length is the penetration depth; its direction is the collision normal.

- **Penetration depth:** The scalar magnitude of the overlap — how far the two shapes have interpenetrated. The length of the MTV.

- **Point-in-shape containment:** A test that determines whether a given point lies inside a shape. Used in picking, zone triggers, and as a sub-step of mixed-shape tests.

- **Positional correction / position projection:** The act of moving objects apart by applying the MTV, resolving interpenetration at the position level before or after velocity response.

- **Separating axis theorem (SAT):** A theorem stating that two convex shapes do not overlap if and only if there exists an axis along which their projections do not overlap. For AABBs, only the coordinate axes need to be checked.

- **Squared distance comparison:** An optimization that avoids computing a square root by comparing `distSquared` to `radiusSum * radiusSum` instead of `dist` to `radiusSum`.

- **Tunneling:** The failure mode where a fast-moving object passes entirely through a thin obstacle in a single frame, never registering a collision because neither endpoint position shows overlap.

---

## Going Deeper

**Practice before moving on:**

1. Implement `testAABB` and `testCircle` in a real language. Add a third function `testCircleAABB` that handles the mixed case including the center-inside-box sub-case.

2. Build a minimal demo: ten randomly placed AABBs and circles, each with a random velocity. Each frame: integrate position (Verlet or Euler), run all pair tests, apply MTV corrections. Watch objects push apart instead of interpenetrate. This is a physics engine in embryonic form.

3. Stress-test the edge cases manually: touching exactly (penetration = 0), zero-radius circles, identical positions, very large and very small shapes mixed.

4. Read how your engine of choice represents bounding shapes under the hood. In Unity, `Bounds` is the AABB struct (center + extents). In Godot, `AABB` and `Rect2` serve the same role. In Bullet Physics, `btBoxShape` and `btSphereShape` wrap these tests.

5. Think about how many pair tests you need for N objects. For N=100, that's 4,950 pairs. For N=1000, it's 499,500. Already unwieldy. This is the problem that the next rung solves.

---

Everything in this lesson dealt with individual pairs of objects. You pick two objects, test them, resolve them. But a real game can have hundreds or thousands of collidable objects. Testing every pair against every other pair is an O(N²) algorithm that becomes catastrophically slow well before you reach any interesting scene complexity.

The next rung — **L06: Broad Phase, Narrow Phase, and Spatial Queries** — is entirely about solving that scaling problem. You will learn how spatial data structures (grids, quadtrees, bounding volume hierarchies) let you discard most candidate pairs before you ever run the expensive per-pair tests you learned here. The AABB test you just mastered is, in fact, what the broad phase uses as its cheap first filter. You now understand the inner loop; the next rung teaches you how to avoid running it unnecessarily.
