# L03 — Two Products That Unlock Angles, Facing, and Normals

> **Two operations, infinite uses**: the dot product tells you how much two vectors agree; the cross product builds a third vector that is perpendicular to both.

**Tier:** Novice  ·  **Lesson handle:** Use a dot product to decide whether a target is in front of the player and inside a view cone, and use a cross product to build a vector perpendicular to two others (a surface normal).

---

## Intuition

Picture yourself standing in a field, holding a flashlight. You point it straight ahead. Your friend is somewhere around you. You want to know two things:

1. Is your friend in front of you or behind you?
2. Is your friend close enough to the center of the flashlight beam to actually be illuminated — or are they off to the side, in the dark fringe?

The **dot product** answers both questions with one number. It takes your forward direction and the direction toward your friend, then spits out a single value that encodes exactly how "aligned" those two directions are. If the value is positive, they're on the same side. If it's near 1.0, they're almost perfectly aligned. If it's zero, they're perpendicular. If it's negative, they're pointing away from each other.

Now imagine you're laying a flat tile on the ground. The tile has two edges — call them edge A and edge B. You need a third direction that sticks straight up, perpendicular to the tile's surface. You can't find that direction by adding A and B, and you can't find it with a dot product. You need the **cross product**. It takes two vectors and manufactures a brand-new vector that is exactly 90 degrees away from both of them — the surface normal.

These two operations — dot and cross — come up in virtually every 3D game system: lighting, collision, AI perception, physics, animation, camera control, mesh generation. You cannot write serious 3D code without them. The good news is that once you own the intuition, the math flows naturally.

---

## What's Actually Happening

### The Dot Product: Cosine in Disguise

Given two vectors **A** and **B**, the dot product is defined two ways, and understanding both is the key to using it correctly.

**Definition 1 — Component form** (how a computer computes it):

```
A · B = Ax*Bx + Ay*By + Az*Bz
```

Multiply corresponding components, add them up. That's it.

**Definition 2 — Geometric form** (what it means):

```
A · B = |A| * |B| * cos(θ)
```

Where `|A|` is the length (magnitude) of A, `|B|` is the length of B, and `θ` (theta) is the angle between them.

The computer uses Definition 1 because it is cheap: three multiplications and two additions. You use Definition 2 because it tells you what the result means.

The bridge between the two is cosine. Think back to the unit circle. Cosine of 0° is 1. Cosine of 90° is 0. Cosine of 180° is -1. So:

- If **A** and **B** point in the exact same direction: `cos(0°) = 1`, dot product is positive and at its maximum.
- If **A** and **B** are perpendicular: `cos(90°) = 0`, dot product is zero.
- If **A** and **B** point in opposite directions: `cos(180°) = -1`, dot product is negative and at its minimum.

This is why the sign of the dot product is so useful. Positive means "same half of the sphere." Negative means "opposite half." Zero means "perpendicular."

### Why Normalize First (Usually)

When both vectors are unit length (magnitude = 1), the formula simplifies to:

```
A · B = cos(θ)
```

Because `|A| = 1` and `|B| = 1`, so `|A| * |B| = 1`, and the whole thing collapses to just cosine. This is incredibly convenient. You can read the dot product directly as the cosine of the angle, then use `arccos` if you need the actual angle in degrees.

When vectors are not unit length, the dot product is scaled by both magnitudes, which muddles the interpretation. A very long vector dotted with a short vector gives a different number than two medium vectors at the same angle. That's sometimes useful (projection, which we'll cover in a moment), but for facing tests you almost always normalize first.

Engines give you a normalize function that divides a vector by its own length:

```
normalize(V) = V / |V|
```

In Unity (C#): `Vector3.Normalize(v)` or `v.normalized`  
In Unreal (C++/Blueprints): `FVector::GetUnsafeNormal()` or `GetNormalized()`  
In Godot (GDScript): `v.normalized()`  
In GLSL/HLSL shaders: `normalize(v)`

Always normalize your direction vectors before a facing test unless you have a deliberate reason not to.

### The Sign of the Dot Product: In Front vs. Behind

This is the most common use of dot product in game AI and camera systems. Call your forward direction `F` (unit vector) and the direction from you to a target `T` (unit vector).

```
result = dot(F, T)
```

- `result > 0`: target is in the forward hemisphere — **in front**
- `result < 0`: target is in the rear hemisphere — **behind**
- `result = 0`: target is exactly to the side

This is your "is the enemy in front of me?" check. It is a single dot product — roughly five floating-point operations. Massively cheaper than computing the full angle.

### View-Cone Tests: Turning the Dot Product Into an Angle Gate

Now for the flashlight beam. You don't just want "in front" — you want "within 45 degrees of my forward." The insight is that a cone defined by half-angle θ corresponds exactly to a dot product threshold.

If you want to accept targets within 45 degrees of forward:

```
threshold = cos(45°) ≈ 0.707
result = dot(forward, toTarget)
if result >= threshold:
    // target is inside the 45-degree cone
```

Why does this work? Because `dot(F, T) = cos(angle_between)` when both are normalized. So `dot >= cos(45°)` means `angle_between <= 45°`. The cosine function is monotonically decreasing from 0° to 180°, so smaller angles give larger cosine values. That means a higher threshold = a narrower cone.

Typical field-of-view setups in games:

| Half-angle | cos value | Description |
|---|---|---|
| 90° | 0.0 | Full hemisphere in front |
| 60° | 0.5 | Wide peripheral vision |
| 45° | ~0.707 | Common game "alert" cone |
| 30° | ~0.866 | Narrow spotlight or sniper cone |

You compute the threshold once at load time (or cache it on the enemy), not per frame. `cos()` is relatively expensive; the dot product comparison is cheap.

### Projection: Shadow of One Vector Onto Another

A second use of the dot product is projection — finding how much of vector **B** lies along the direction of vector **A**.

```
projection_length = dot(B, normalize(A))
projection_vector = normalize(A) * projection_length
```

Imagine you have a velocity vector and you want to separate it into the component moving along a ramp and the component pressing into the ramp. You project velocity onto the ramp's direction to get the along-ramp part, then subtract to get the perpendicular part (which you can then handle with normal forces). This is the core of a dozen physics and character-controller tricks.

The dot product of **B** with a unit vector gives you the scalar projection — the signed length of B's shadow along that direction. Multiply that scalar by the unit vector to get the vector projection.

### The Cross Product: Manufacturing Perpendicularity

The cross product is a fundamentally different beast. It only exists in 3D (and a degenerate 7D version most of us will never need). It takes two vectors and produces a third vector that is perpendicular to both.

**Definition — Component form**:

```
A × B = (Ay*Bz - Az*By,
         Az*Bx - Ax*Bz,
         Ax*By - Ay*Bx)
```

This looks scary but it is a deterministic formula. Every engine has it built in:

In Unity (C#): `Vector3.Cross(a, b)`  
In Unreal (C++): `FVector::CrossProduct(a, b)`  
In Godot (GDScript): `a.cross(b)`  
In GLSL/HLSL: `cross(a, b)`

You rarely need to memorize the component formula. You need to understand what it does and which direction it points.

### The Right-Hand Rule

The cross product direction is determined by the **right-hand rule**. Here is how to remember it:

1. Point your right hand's fingers in the direction of **A** (the first vector).
2. Curl them toward **B** (the second vector), taking the short way around.
3. Your thumb points in the direction of **A × B**.

If you swap the order — compute **B × A** instead — the result flips to the opposite direction. Cross product is **anti-commutative**:

```
A × B = -(B × A)
```

This matters enormously for surface normals: you need consistent vertex winding order to get consistent normal directions.

### The Magnitude of the Cross Product

```
|A × B| = |A| * |B| * sin(θ)
```

Note that this involves **sine**, not cosine. The magnitude of the cross product is zero when the vectors are parallel (sin(0°) = 0) and maximum when they are perpendicular (sin(90°) = 1). This is the geometric area of the parallelogram spanned by A and B.

Most of the time you normalize the cross product immediately to get a pure direction (the surface normal). But the raw magnitude is useful in physics — it gives you torque magnitude, for instance.

### Surface Normals: What They Are and Why They Matter

A **surface normal** is a unit vector that points directly "outward" from a surface — perpendicular to the surface face. Every triangle in a mesh has one, and lighting math uses it constantly.

Given a triangle with vertices P0, P1, P2 (in order), compute two edge vectors:

```
edge1 = P1 - P0
edge2 = P2 - P0
```

Then the face normal is:

```
normal = normalize(cross(edge1, edge2))
```

The direction you get depends on the winding order of the vertices. Most 3D APIs (OpenGL, DirectX, Metal, Vulkan) use a consistent convention: vertices listed counter-clockwise (when viewed from outside) produce an outward-facing normal. This is called **CCW winding** and is the default in most engines.

If your normals are flipped (faces appear dark from the wrong side, or backface culling removes the wrong faces), you either have incorrect winding order or you need to negate the normal.

### The Orthonormal Basis: Right, Up, Forward

One of the most important concepts in 3D game development is the **orthonormal basis** — a set of three mutually perpendicular unit vectors. Every object's local coordinate system is one.

The classic trio is:

- **Forward** — the direction the object faces (often -Z in OpenGL-style, +Z in some engines)
- **Right** — to the right of forward
- **Up** — perpendicular to both

If you know two of them, you can always compute the third with a cross product:

```
right   = normalize(cross(forward, up))
up_corrected = normalize(cross(right, forward))
```

That second line is necessary because your initial `up` guess might not be exactly perpendicular to `forward` — for example, if forward is nearly vertical. This re-orthogonalization step is everywhere in camera and character systems. It's called **Gram-Schmidt orthogonalization** and it ensures all three vectors are truly perpendicular.

You will use this pattern when:
- Building a camera's view matrix from a position, target, and world-up vector
- Computing a character's local right vector from their movement direction
- Constructing a tangent space for normal mapping on a mesh
- Aligning a procedurally spawned object to a surface

---

## The Workflow (copy this)

### For a dot-product facing/cone test:

1. Get the player's forward vector (already stored on the transform, or compute it from their rotation).
2. Compute the vector from the player to the target: `toTarget = target.position - player.position`.
3. Normalize both vectors. Confirm they are unit length.
4. Compute `d = dot(forward, toTargetNorm)`.
5. Check sign: `d > 0` means in front.
6. For a cone test, precompute `threshold = cos(halfAngleDegrees * PI / 180)`, then check `d >= threshold`.

### For computing a surface normal from a triangle:

1. Obtain three vertices of the triangle: P0, P1, P2 in consistent winding order.
2. Compute `edge1 = P1 - P0` and `edge2 = P2 - P0`.
3. Compute `rawNormal = cross(edge1, edge2)`.
4. Normalize: `normal = normalize(rawNormal)`.
5. Verify the normal points in the expected direction (away from the surface's interior). If not, swap the order of P1 and P2.

### For building a local basis from a forward direction:

1. Start with a `forward` unit vector (where the object points).
2. Pick a world-up hint: `worldUp = (0, 1, 0)`. (If forward is nearly parallel to worldUp, use `(1, 0, 0)` instead.)
3. Compute `right = normalize(cross(forward, worldUp))`.
4. Compute `up = normalize(cross(right, forward))`.
5. You now have three orthonormal basis vectors.

---

## Produce the Artifact

Here is how you demonstrate this rung's lesson handle. Walk through both halves:

### Half 1 — View-cone test

Set up this scenario mentally (or in actual code):

- Player is at origin `(0, 0, 0)`, facing along `+Z`: `forward = (0, 0, 1)`.
- Target A is at `(0, 0, 5)` — directly ahead.
- Target B is at `(5, 0, 0)` — directly to the right.
- Target C is at `(3, 0, 3)` — ahead and to the right at 45 degrees.
- Target D is at `(0, 0, -3)` — directly behind.

For each target, compute the direction vector from player to target, normalize it, and compute the dot product with `forward`.

**Target A** — direction `(0,0,5)`, normalized `(0,0,1)`. `dot((0,0,1), (0,0,1)) = 0*0 + 0*0 + 1*1 = 1.0`. In front, perfectly aligned. Inside any non-zero cone.

**Target B** — direction `(5,0,0)`, normalized `(1,0,0)`. `dot((0,0,1), (1,0,0)) = 0`. Exactly perpendicular. Not in front, not behind. Outside a 90-degree half-angle cone.

**Target C** — direction `(3,0,3)`, normalized `(0.707, 0, 0.707)`. `dot((0,0,1), (0.707,0,0.707)) = 0*0.707 + 0*0 + 1*0.707 = 0.707`. This equals `cos(45°)`. It's exactly on the boundary of a 45-degree cone. Inside a 60-degree cone.

**Target D** — direction `(0,0,-3)`, normalized `(0,0,-1)`. `dot((0,0,1), (0,0,-1)) = -1`. Behind the player. Outside any forward-facing cone.

Now apply the cone test with half-angle 45 degrees. `threshold = cos(45°) ≈ 0.707`.

| Target | Dot | In front? | Inside 45° cone? |
|---|---|---|---|
| A | 1.0 | Yes | Yes |
| B | 0.0 | No | No |
| C | 0.707 | Yes | Yes (on the edge) |
| D | -1.0 | No | No |

This is your view-cone check working end to end.

### Half 2 — Surface normal via cross product

Take a triangle with vertices:
- P0 = `(0, 0, 0)`
- P1 = `(1, 0, 0)`
- P2 = `(0, 1, 0)`

This is a triangle lying flat in the XY plane (the horizontal ground plane). The expected outward normal is `(0, 0, 1)` — pointing straight up.

Compute edge vectors:
```
edge1 = P1 - P0 = (1, 0, 0)
edge2 = P2 - P0 = (0, 1, 0)
```

Compute the cross product `edge1 × edge2`:
```
x = edge1.y * edge2.z - edge1.z * edge2.y = 0*0 - 0*1 = 0
y = edge1.z * edge2.x - edge1.x * edge2.z = 0*0 - 1*0 = 0
z = edge1.x * edge2.y - edge1.y * edge2.x = 1*1 - 0*0 = 1
```

Raw normal = `(0, 0, 1)`. This already has magnitude 1, so `normalize((0,0,1)) = (0,0,1)`.

The normal points straight up, exactly as expected. You've computed a surface normal correctly.

Now try it with the winding flipped — swap P1 and P2:
- edge1 = P2 - P0 = `(0, 1, 0)`
- edge2 = P1 - P0 = `(1, 0, 0)`

Cross product:
```
x = 1*0 - 0*0 = 0
y = 0*1 - 0*0 = 0
z = 0*0 - 1*1 = -1
```

Normal = `(0, 0, -1)`. Pointing down. The winding order flipped the normal. This is why consistent winding matters.

You can now perform both artifacts on demand. That is this rung.

---

## Pitfalls

1. **Forgetting to normalize before a dot-product angle test.** If your vectors are not unit length, `dot(A, B)` is scaled by `|A| * |B|`. A target very far away would give a huge toTarget vector and a huge dot product, completely breaking your threshold comparison.

   *Fix:* Always call `normalize()` on both input vectors before a facing or cone test. If you're working in a hot loop and one direction never changes (like player forward), cache the normalized version and only normalize the per-target direction each iteration.

2. **Confusing the full angle with the half-angle in cone tests.** A "90-degree field of view" is 45 degrees on each side of forward. If you use `cos(90°) = 0` as your threshold, you're testing a 180-degree view. If you use `cos(45°) ≈ 0.707`, you're testing a 90-degree total view cone — 45 degrees each side.

   *Fix:* Always think in half-angles when setting up a cone threshold. Half-angle = half the total cone width.

3. **Using the wrong order in cross product and getting a flipped normal.** `A × B` and `B × A` point in opposite directions. If your normals are all pointing inward instead of outward, you have the arguments reversed.

   *Fix:* Apply the right-hand rule before coding to determine the correct order. Then test by checking whether your computed normal points away from the mesh's interior. If not, swap the argument order.

4. **Taking the cross product of two parallel (or nearly parallel) vectors.** If `A` and `B` point in the same (or opposite) direction, `sin(θ) ≈ 0`, and the cross product is the zero vector or near-zero. Normalizing a zero vector is undefined (division by zero).

   *Fix:* Before normalizing a cross product, check that its magnitude is above a small epsilon (say 0.0001). If it's near zero, the two input vectors were nearly parallel and you need to choose a different pair. In practice this comes up when trying to build a local basis when forward is nearly parallel to world-up — handle it by detecting this case and using a different world-up hint.

5. **Computing `arccos(dot)` when you don't need the actual angle.** `arccos` is slow. If you only need to decide "inside cone or not," comparing the dot product directly to `cos(threshold)` is sufficient and much faster. Never compute `arccos` just to compare the angle to a threshold.

   *Fix:* Reserve `arccos` for when you actually need the angle value — for example, to display "target is 37 degrees off-center" in a debug UI. For all gating decisions, compare the raw dot product.

6. **Recomputing `cos(threshold)` every frame.** The cone half-angle rarely changes. Computing `cos()` every frame is wasteful.

   *Fix:* Precompute the cosine threshold at initialization or when the angle changes, store it as a float, and use the stored value in your per-frame comparisons.

7. **Confusing dot product with component-wise multiplication.** `dot(A, B)` returns one number. `A * B` in many math libraries returns a new vector with each component multiplied (a Hadamard product). These are entirely different operations.

   *Fix:* Use the explicit dot function (`Vector3.Dot`, `dot()`, etc.) rather than the `*` operator when you intend the scalar dot product. Read your engine's API docs if you're unsure what `*` does for vector types.

---

## Terms Used

- **Dot product** — An operation on two vectors that returns a single scalar. Computed as the sum of the products of corresponding components: `Ax*Bx + Ay*By + Az*Bz`. Equals `|A| * |B| * cos(θ)`.
- **Cosine (cos)** — A trigonometric function. For a unit circle, the cosine of an angle is the x-coordinate of the point at that angle. Ranges from -1 to 1. Relevant range: cos(0°) = 1, cos(90°) = 0, cos(180°) = -1.
- **Unit vector** — A vector with magnitude (length) exactly 1. Also called a normalized vector. Used to represent pure direction without scale.
- **Normalize** — To divide a vector by its own magnitude, producing a unit vector with the same direction but length 1.
- **Magnitude** — The length of a vector, computed as `sqrt(x² + y² + z²)`.
- **Scalar projection** — The signed length of B's shadow cast along A's direction. Computed as `dot(B, normalize(A))`.
- **Vector projection** — The vector component of B that lies along A's direction. Computed as `normalize(A) * dot(B, normalize(A))`.
- **Half-angle** — Half of a cone's total angular width. A 90-degree field of view has a 45-degree half-angle.
- **Threshold** — In a cone test, the precomputed `cos(half-angle)` value used to gate targets.
- **Cross product** — An operation on two 3D vectors that returns a third vector perpendicular to both. Anti-commutative: `A × B = -(B × A)`.
- **Right-hand rule** — A mnemonic for determining the direction of a cross product: align fingers of the right hand with A, curl toward B, thumb points in the direction of A × B.
- **Anti-commutative** — A property where swapping the operands negates the result: `A × B = -(B × A)`.
- **Surface normal** — A unit vector perpendicular to a surface, pointing outward. Fundamental to lighting calculations and collision response.
- **Face normal** — A surface normal computed for a specific polygon face, derived from its edges via the cross product.
- **Winding order** — The sequence in which a triangle's vertices are listed. Determines which side the cross-product normal points toward. Typically counter-clockwise (CCW) for front-facing polygons.
- **Orthonormal basis** — A set of three mutually perpendicular unit vectors that together define a complete 3D coordinate frame. Every object's local space is described by one.
- **Right / Up / Forward** — The three canonical axes of an orthonormal basis, corresponding to the local X, Y, Z (or equivalent) directions of an object.
- **Gram-Schmidt orthogonalization** — The process of re-deriving one or more basis vectors via cross products to ensure they remain exactly perpendicular, correcting for floating-point drift.
- **Sine (sin)** — A trigonometric function. The magnitude of the cross product involves sin(θ). sin(0°) = 0, sin(90°) = 1.
- **Parallelogram area** — The magnitude of `A × B` equals the area of the parallelogram formed by A and B. A geometric interpretation of the cross product.
- **CCW winding** — Counter-clockwise winding order for polygon vertices as seen from outside the surface. The convention used by most 3D APIs to define front-facing polygons.

---

## Going Deeper

Before climbing to the next rung, practice these exercises:

**Exercise 1 — Directional audio.** Implement a simple headphone-pan function: given a player's right vector and a direction toward a sound source, compute the dot product. Map the result from [-1, 1] to a left-right pan value. This forces you to think about what the dot product encodes for directions other than forward.

**Exercise 2 — FOV visualizer.** In your engine of choice, draw debug lines in the scene representing the boundaries of a view cone. Each boundary is a direction rotated `halfAngle` degrees from forward in the horizontal plane. Then place several objects and print whether each one passes the dot-product cone test.

**Exercise 3 — Tri-normal from a mesh.** Pick any triangle mesh, iterate its triangles, compute a face normal for each via cross product, and visualize the normals as small arrows coming out of each face center. Look for any faces where the arrow points inward instead of outward — these have flipped winding.

**Exercise 4 — Basis builder.** Write a function that takes a single normalized forward vector and returns a full right/up/forward basis. Handle the edge case where forward is nearly `(0, 1, 0)` or `(0, -1, 0)`.

**Exercise 5 — Projection-based sliding.** Take a character velocity and a surface normal. Project the velocity onto the normal to get the "into-surface" component. Subtract it from the velocity to get the "along-surface" component. This is the foundation of a slide controller.

The concepts in this lesson are not isolated utilities — they are atoms that combine into every technique you will learn from here forward. Lighting is dot products and normals. Collision response is projections. Camera math is cross products and orthonormal bases. Frustum culling is cone tests.

**The bridge to L04.** Right now you know how to describe directions and measure angles between them. But the vectors and normals you compute exist in some coordinate space — and 3D game development is constantly translating between spaces: object space, world space, camera space, clip space. A character's "forward" in their own local frame is a completely different vector than their "forward" in the world frame. The machinery that converts between these spaces is the **transform** — specifically, the matrix. In L04 you'll learn how transforms work, what local space and world space actually mean, and why the cross products and dot products you just learned behave differently depending on which space you evaluate them in.