# L02 — Arrows in Space: The One Idea Behind Position, Velocity, and Direction

> **One abstraction rules them all**: a vector is just an ordered list of numbers — but the moment you decide what those numbers *mean*, it becomes a position, a direction, a velocity, or a force.

**Tier:** Beginner  ·  **Lesson handle:** Given two points, compute by hand the vector from one to the other, its length, and its normalized direction, then narrate in plain English what `position += direction * speed * deltaTime` does each frame.

---

## Intuition

Imagine you are dropped into a city you have never visited. Someone hands you two pieces of paper. The first says: **"You are at 3rd Avenue and 7th Street."** The second says: **"Walk two blocks east and one block north."**

The first piece of paper is a *position* — it tells you where something *is* in the world. You could mark it with a pin on a map. The second piece of paper is a *direction* (with a distance baked in) — it tells you how to *move* from wherever you happen to be. It does not care where you started. You could hand that same note to a thousand people standing in a thousand different spots and each of them would follow it identically: two east, one north.

In 3D game development, both of these ideas live inside the same data structure: a **vector**. A vector is nothing more than an ordered collection of numbers, one per spatial dimension. In 3D that means three numbers: x, y, and z. What makes a vector a *position* or a *direction* is not the structure — it is the *interpretation* you bring to it.

That is the whole lesson in one breath. Everything that follows is just unpacking it with enough precision that you can actually use it.

---

## What's Actually Happening

### The Vector as an Ordered Triple

A vector in 3D space is written as **(x, y, z)** — three real numbers in a specific order. The order matters because x means something different from y, and y means something different from z. If you swap them, you describe a completely different point or direction.

In code you will see it written as:

```
Vector3(1.0, 4.5, -2.0)   // Godot / general pseudocode
new Vector3(1f, 4.5f, -2f) // Unity C#
FVector(1.f, 4.5f, -2.f)   // Unreal C++
```

Despite the syntactic differences, every engine is doing the same thing: storing three floating-point numbers together and providing operations that treat them as a geometric unit.

### Position Vectors

When you use a vector to represent a *location*, you are measuring the displacement from the world's origin point — the spot where x, y, and z are all zero. A position vector like **(3, 0, -5)** says: "start at the origin, go 3 units along the x-axis, 0 units along y, and -5 units along z (which, depending on the engine's convention, might mean 5 units toward the camera or 5 units southward)."

Every game object has a position vector. It is usually stored in a component called `Transform`. When you read `transform.position` in Unity or `global_position` in Godot, you are reading that vector. The renderer uses it to decide where to draw the object's geometry on screen.

An important caveat: position vectors only make full geometric sense as displacements from some agreed-upon origin. If you have two position vectors and you add them together raw, the result is usually meaningless as a position — it is as if you told someone "your location plus my location equals this third location." That is not how geography works. You can, however, subtract two positions to get the *displacement between them*, which leads us to direction vectors.

### Direction Vectors

When you use a vector to represent a *direction*, you are pointing along an arrow that starts at the origin and stretches toward (x, y, z). What matters is the *angle* that arrow makes with the axes — not how long the arrow is.

For example, **(1, 0, 0)** points along the positive x-axis. **(2, 0, 0)** points along the exact same direction. **(0.5, 0, 0)** also points along the same direction. All three are equivalent as directions — they differ only in *length* (which we call magnitude). When you care only about the direction and not the length, you normalize the vector so its length becomes exactly 1. More on that shortly.

Common direction vectors you will encounter constantly:

- **Forward / backward** — often (0, 0, 1) or (0, 0, -1) depending on the engine's convention
- **Up / down** — (0, 1, 0) or (0, -1, 0)
- **Right / left** — (1, 0, 0) or (-1, 0, 0)

These "cardinal" directions are so common that every engine exposes them as named constants: `Vector3.up`, `Vector3.forward`, `Vector3.right`, and their negatives. Learn these early. You will use them every day.

### Vector Addition and Subtraction

**Addition** combines two vectors component-by-component:

```
A = (1, 2, 3)
B = (4, 5, 6)
A + B = (1+4, 2+5, 3+6) = (5, 7, 9)
```

Geometrically, if you draw A as an arrow from the origin to (1, 2, 3), then draw B starting at the tip of A, the tip of B lands at (5, 7, 9). You are *chaining* displacements. This is exactly what happens when you apply velocity to a position: the new position is the old position plus a displacement.

**Subtraction** works the same way component-by-component, but it is directionally meaningful in a special way:

```
A = (1, 2, 3)
B = (4, 5, 6)
B - A = (4-1, 5-2, 6-3) = (3, 3, 3)
```

The result **(3, 3, 3)** is the vector that points from A to B. Read that sentence again slowly: **B minus A gives you the direction from A to B.** This is one of the most-used formulas in game development. Every time you want an enemy to face a player, a missile to home toward a target, or a camera to orbit a focus point, you compute `target - source` to get the arrow pointing from source to target.

The order matters. `A - B` gives you the direction *from B to A* — the opposite arrow.

### Scalar Multiplication

A *scalar* is just a single ordinary number (as opposed to a vector, which is a list of numbers). Multiplying a vector by a scalar stretches or shrinks it:

```
A = (1, 2, 3)
A * 3 = (3, 6, 9)     // three times as long, same direction
A * 0.5 = (0.5, 1, 1.5) // half as long, same direction
A * -1 = (-1, -2, -3) // same length, opposite direction
```

Multiplying by a positive scalar scales the length. Multiplying by a negative scalar *flips* the direction. Multiplying by zero collapses the vector to the zero vector.

This is how you encode *speed*. A direction vector (usually a unit vector, length = 1) tells you *which way* to go. A scalar speed value tells you *how fast*. Multiply them and you get a velocity vector whose length equals the speed and whose orientation matches the direction.

### Magnitude (Length)

The magnitude of a vector is its geometric length — how long the arrow is if you drew it in space. It is computed using the 3D extension of the Pythagorean theorem:

```
v = (x, y, z)
|v| = sqrt(x² + y² + z²)
```

For example:

```
v = (3, 4, 0)
|v| = sqrt(9 + 16 + 0) = sqrt(25) = 5
```

You may recognize (3, 4, 5) as a Pythagorean triple — which it is, just in the xy-plane. In 3D the formula adds the z-component too.

In code:

```
// Godot
var length = v.length()

// Unity
float length = v.magnitude;

// Unreal
float length = v.Size();
```

One important performance note: computing magnitude involves a square root, which is relatively expensive on a CPU compared to simple arithmetic. If you only need to *compare* two magnitudes — for example, "is the enemy closer than 10 units?" — you can compare the squared magnitudes instead and skip the square root:

```
// Instead of: enemy.length() < 10.0
// Use:        enemy.length_squared() < 100.0
```

Most engines expose `length_squared()` or `sqrMagnitude` for exactly this reason. Get into the habit of using it for comparisons and only calling the full `length()` when you actually need the real number.

### The Zero Vector

The zero vector is **(0, 0, 0)** — all components are zero. As a position it represents the origin. As a direction it represents... nothing. It has no direction. It has no length. And this causes a notorious crash.

If you try to normalize the zero vector, you divide by its magnitude, which is zero, and you get a division-by-zero. In many engines this silently produces a vector filled with `NaN` (Not a Number), which then propagates through your calculations, causing objects to disappear, fly to infinity, or produce entirely invisible bugs.

Always check for the zero vector before normalizing. A small guard like:

```
if v.length() > 0.0001:
    v = v.normalized()
```

will save you hours of debugging. Some engines provide a `safe_normalize()` method that does this guard internally and returns a default vector (usually `Vector3.zero`) when the input is zero.

### Unit Vectors and Normalization

A **unit vector** is a vector with magnitude exactly equal to 1. It carries *only* directional information — no length information at all. Unit vectors are also called *normalized vectors*.

To *normalize* a vector means to divide every component by the vector's magnitude, producing a new vector that points the same direction but has length 1:

```
v = (3, 4, 0)
|v| = 5
v_normalized = (3/5, 4/5, 0/5) = (0.6, 0.8, 0.0)
```

Verify: sqrt(0.6² + 0.8² + 0²) = sqrt(0.36 + 0.64) = sqrt(1.0) = 1.0. ✓

In code:

```
// Godot
var dir = v.normalized()

// Unity
Vector3 dir = v.normalized;

// Unreal
FVector dir = v.GetSafeNormal();
```

You will normalize constantly. Any time you compute a direction (for example, `target - source`) and then want to apply a specific speed to it, you normalize first:

```
direction = (target - source).normalized()
velocity = direction * speed
```

Without normalization, the velocity's speed would scale with the distance between source and target, which is almost never what you want.

### Displacement: B Minus A

Let us lock in the displacement formula with a concrete scenario.

A player character stands at position `P = (2, 0, 8)`. An enemy stands at position `E = (5, 0, 3)`. You want the enemy to run toward the player.

Step 1: Compute the displacement vector from enemy to player.

```
D = P - E = (2-5, 0-0, 8-3) = (-3, 0, 5)
```

This vector points from the enemy toward the player. It is not normalized — its length is sqrt(9 + 0 + 25) = sqrt(34) ≈ 5.83 units, which is the actual distance between them.

Step 2: Normalize to get pure direction.

```
|D| ≈ 5.83
D_hat = D / |D| ≈ (-0.514, 0, 0.857)
```

Step 3: Apply speed.

```
enemy_velocity = D_hat * enemy_speed
```

Now every frame you add this velocity to the enemy's position, and the enemy moves toward the player at a consistent speed regardless of how far away the player is.

### Velocity as Direction Times Speed

The formula `velocity = direction * speed` deserves a paragraph of its own because it is the conceptual heart of movement in games.

A velocity vector encodes *two* things simultaneously: *how fast* (its magnitude) and *which way* (its orientation). When you write `velocity = direction * speed`, you are building a velocity whose direction matches the unit vector `direction` and whose speed (magnitude) equals the scalar `speed`.

Then every frame you apply that velocity to the position:

```
position += velocity * deltaTime
```

Or equivalently, expanding `velocity`:

```
position += direction * speed * deltaTime
```

The `deltaTime` (also called `delta` in Godot, or sometimes `Time.deltaTime` in Unity) is the elapsed time since the last frame, measured in seconds. It is typically a tiny number like 0.016 (which corresponds to 60 frames per second). Multiplying by `deltaTime` converts a *per-second* rate into the *actual displacement for this frame*. Without it, your movement speed would depend on how fast the hardware runs the game loop — objects would move faster on a 144 Hz monitor than on a 30 Hz one. With `deltaTime`, you get consistent real-world-time motion regardless of framerate.

---

## The Workflow (copy this)

Use this checklist any time you need to work with vectors by hand or debug a vector calculation in code.

1. **Identify what each vector represents.** Is it a position (a point in the world) or a direction (a heading)? Write it down explicitly. Confusing the two is the single most common source of vector bugs.

2. **Compute the displacement vector.** If you want to go from point A to point B, compute `D = B - A`. Check: does the sign make sense? If A is to the left of B, then `D.x` should be positive (or negative, depending on your axis convention — but it should be consistent with "B is to the right of A").

3. **Compute the magnitude.** `|D| = sqrt(D.x² + D.y² + D.z²)`. This is also the distance from A to B. Write the number down.

4. **Normalize.** Divide each component by the magnitude: `D_hat = D / |D|`. Verify by squaring all three components and adding — you should get (approximately) 1.0.

5. **Apply speed and time.** If you want to move at `speed` units per second: `displacement_this_frame = D_hat * speed * deltaTime`. Add this to your position.

6. **Sanity-check the result.** Did the position move in the direction you expected? Is the step size reasonable (not too large, not tiny)? If something is wildly wrong, print the intermediate vectors and check each step.

---

## Produce the Artifact

Work through this by hand — pencil and paper is fine, or a calculator. Do not skip steps.

**Setup:**
- Point A: **(1, 2, 3)**
- Point B: **(4, 6, 3)**
- Speed: **5 units per second**
- DeltaTime: **0.016 seconds** (one frame at ~60 fps)

**Step 1 — The vector from A to B.**

Subtract A from B:

```
V = B - A = (4-1, 6-2, 3-3) = (3, 4, 0)
```

**Step 2 — Its length.**

```
|V| = sqrt(3² + 4² + 0²) = sqrt(9 + 16 + 0) = sqrt(25) = 5
```

The distance from A to B is exactly 5 units.

**Step 3 — The normalized direction.**

```
V_hat = V / |V| = (3/5, 4/5, 0/5) = (0.6, 0.8, 0.0)
```

Verify: `sqrt(0.36 + 0.64 + 0.0) = sqrt(1.0) = 1.0` ✓

**Step 4 — The displacement this frame.**

```
step = V_hat * speed * deltaTime
     = (0.6, 0.8, 0.0) * 5 * 0.016
     = (0.6, 0.8, 0.0) * 0.08
     = (0.048, 0.064, 0.0)
```

**Step 5 — New position (starting from A).**

```
new_position = A + step = (1 + 0.048, 2 + 0.064, 3 + 0.0) = (1.048, 2.064, 3.0)
```

**Now narrate what just happened in plain English:**

"There is an object sitting at position (1, 2, 3). I want it to move toward the point (4, 6, 3). I find the arrow pointing from the object to the target — it goes 3 units along x, 4 units along y, and 0 along z. That arrow is 5 units long. I shrink it to length 1 to get a pure direction: (0.6, 0.8, 0.0). Every frame, I take that direction, scale it by the speed (5 units/second), then scale again by the time since last frame (0.016 seconds), giving me the tiny step the object should take this frame — about 0.048 units along x and 0.064 units along y. I add that step to the current position. Next frame, I do the same thing from the new position. Over many frames the object smoothly travels toward (4, 6, 3) at a steady 5 units per second."

That narration — not just the numbers, but the English sentence — is the artifact. You should be able to produce it from scratch after two or three practice runs. If any part of the narration comes out fuzzy, go back and reread the section of this lesson that covers that piece.

---

## Pitfalls

1. **Subtracting in the wrong order to get the direction.**
   Writing `A - B` when you want the direction from A to B. The result points backward — from B toward A instead.
   *Fix:* Say it aloud every time: "I want to go FROM here TO there, so I write `there - here`." The destination minus the source.

2. **Forgetting to normalize before applying speed.**
   If you skip normalization, the speed of your moving object scales with the distance to the target. An enemy 100 units away moves 10x faster than one 10 units away.
   *Fix:* Always normalize before multiplying by a speed scalar, unless you specifically want the magnitude to carry meaning (for example, spring physics or interpolation weights — but those are advanced cases).

3. **Normalizing the zero vector.**
   If source and target are at the same point, `B - A` is `(0, 0, 0)`. Normalizing it divides by zero and produces `NaN`, which silently corrupts all downstream calculations.
   *Fix:* Check the length before normalizing. If `|v| < 0.0001`, skip the normalization and treat the object as "already at the destination." Most engines provide `safe_normalize()` for this.

4. **Adding two position vectors and treating the result as a position.**
   `(3, 0, 0) + (5, 0, 0) = (8, 0, 0)` looks fine numerically, but it usually does not mean anything geometrically unless one of those vectors is actually a displacement, not a position.
   *Fix:* Keep positions and directions mentally labeled. You add a *displacement* to a *position* to get a new *position*. You subtract two *positions* to get a *displacement*. You add two *displacements* to get a combined *displacement*. Mixing position + position is almost always a bug.

5. **Using magnitude for comparisons in a hot loop.**
   Computing `v.length()` in a tight loop — e.g., checking every enemy's distance every frame — wastes CPU time on square roots.
   *Fix:* Compare `v.length_squared()` against `threshold²`. The comparison is equivalent and costs no square root.

6. **Ignoring deltaTime for movement.**
   Applying velocity without multiplying by deltaTime makes your game's speed framerate-dependent. On a 120 Hz display the player moves twice as fast as on 60 Hz.
   *Fix:* Always multiply by deltaTime when you convert a per-second rate into a per-frame displacement. The formula is always `position += velocity * deltaTime`.

7. **Confusing local and world space vectors.**
   A direction like `(0, 0, 1)` means "forward" in world space, but the same vector in a rotated object's local space points in a completely different world direction. Rotating a player 90 degrees does not change their local forward vector — it changes where that local forward *maps to* in the world.
   *Fix:* This distinction is covered in depth starting at Rung 4 (Transforms and Coordinate Spaces). For now, just be aware it exists. If your movement suddenly goes sideways when your object rotates, this is almost certainly why.

---

## Terms Used

- **Vector** — An ordered collection of numbers (in 3D: three numbers, x, y, and z) that together describe either a position in space or a direction and magnitude of displacement. The same structure; the interpretation differs by context.
- **Ordered triple** — The three-component form of a 3D vector written as (x, y, z); the order is fixed and meaningful.
- **Position vector** — A vector interpreted as the displacement from the world origin to a specific point in space; describes *where* something is.
- **Direction vector** — A vector interpreted as a heading or orientation; describes *which way* something is pointing or moving, not where it is.
- **Vector addition** — Component-wise addition of two vectors: `(a,b,c) + (d,e,f) = (a+d, b+e, c+f)`. Geometrically chains two displacements end-to-end.
- **Vector subtraction** — Component-wise subtraction. `B - A` produces the displacement vector pointing from A to B.
- **Scalar** — A single ordinary number (not a vector). Used to scale a vector's length.
- **Scalar multiplication** — Multiplying every component of a vector by a scalar: `k * (x,y,z) = (kx, ky, kz)`. Stretches, shrinks, or reverses the vector.
- **Magnitude (length)** — The geometric length of a vector: `sqrt(x² + y² + z²)`. How long the arrow is.
- **Squared magnitude** — `x² + y² + z²` — the magnitude before the square root. Cheaper to compute; used for distance comparisons.
- **Zero vector** — The vector `(0, 0, 0)`. Represents the origin as a position or "no displacement" as a direction. Cannot be normalized.
- **Unit vector** — A vector with magnitude exactly 1.0. Carries only directional information; no length information.
- **Normalization** — The act of dividing a vector by its own magnitude to produce a unit vector with the same direction.
- **Displacement** — The vector that represents the change in position from one point to another; computed as `destination - source`.
- **Velocity** — A vector whose direction indicates heading and whose magnitude indicates speed; typically expressed in units per second.
- **Speed** — A scalar (single number) representing how fast something moves, with no directional information.
- **DeltaTime** — The elapsed real-world time (in seconds) since the previous frame. Multiplying velocity by deltaTime converts a per-second rate into the correct per-frame displacement.
- **NaN** — "Not a Number." A floating-point error value produced by operations like division by zero. Once a NaN appears in a vector, it propagates through all subsequent calculations invisibly.

---

## Going Deeper

**Before the next rung, practice these:**

1. Pick any two arbitrary 3D points — make up numbers. Compute the vector between them, its length, and its normalized form by hand. Repeat until it feels mechanical.

2. Open any game engine (Unity, Godot, Unreal, or even a tiny JavaScript canvas sketch) and implement the following: one object (the "agent") moves toward another object (the "target") at a fixed speed using `position += direction * speed * deltaTime`. Pause and print the intermediate vectors each frame for the first few frames and confirm they match what you'd compute by hand.

3. Add a zero-vector guard to your normalization step and verify that when the agent reaches the target (distance < 0.01), it stops cleanly rather than flying off to infinity.

4. Experiment with negative scalar multiplication. Make the agent move *away* from the target by negating the direction. Notice how `direction * -1` reverses the arrow without changing the concept — just a sign flip.

5. Try replacing the magic `speed` scalar with a value that grows over time (acceleration). Watch how the movement changes. You are now one small step from understanding physics simulation.

**Bridging to L03 — Dot, Cross, and the Geometry of Vectors:**

Everything in this lesson treated vectors as arrows you can *stretch*, *flip*, and *combine*. The next rung asks a deeper question: **what is the relationship between two arrows?** Are they pointing in roughly the same direction? Are they perpendicular? Are they exactly opposite?

The **dot product** and **cross product** are two operations that answer these geometric questions with a single number (or a new vector). The dot product measures alignment — it tells you how much two directions agree with each other. The cross product finds the axis that is perpendicular to both input vectors — the foundation of surface normals, rotation axes, and lighting calculations.

Once you own the dot and cross products, you can compute angles between vectors, determine whether a point is "in front of" or "behind" a surface, and build the scaffolding for 3D lighting and physics. That is where Rung 3 takes you.
