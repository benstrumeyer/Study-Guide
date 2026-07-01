# L06 — Turning Without Tears: Euler Angles, Gimbal Lock, and Quaternions

> **The rotation rabbit hole is deeper than it looks**: three numbers feel like enough, but they hide a mechanical trap that has broken animations, spacecraft, and careers — quaternions are how we escape it.

**Tier:** Intermediate  ·  **Lesson handle:** Build a smooth turn-to-face-the-target behavior using look-rotation plus slerp, and explain to a teammate why directly assigning Euler angles caused their object to hit gimbal lock.

---

## Intuition

Imagine you are a ship's navigator in the age of exploration. Your captain asks: "Which way are we pointing?" You answer with three numbers: how far we've tilted nose-up or nose-down (pitch), how far we've swung left or right (yaw), and how far we've rolled around our own spine (roll). Simple. Elegant. Everyone understands it.

Now the captain says: "Turn to face due north." You start rotating. First you yaw, then you pitch to correct for a wave, and suddenly — nothing happens when you try to roll. You spin the roll wheel furiously, but the ship just keeps doing the same motion as when you pitched. You have lost a degree of freedom. The wheel that used to control roll has collapsed on top of the pitch mechanism. The compass can no longer describe where "north" is. You are stuck.

That disaster is gimbal lock, and it killed Apollo 13's backup navigation system for a few terrifying minutes in 1970 (the crew had to avoid certain orientations to preserve their guidance computer). It is also why, if you ever open a flight-sim bug report, you will find gimbal lock complaints stretching back decades.

Quaternions are the fix. They are weird-looking — four numbers instead of three, with imaginary components straight out of a mathematics textbook — but their weirdness is precisely what makes them immune to the trap. Once you understand what they are storing and why, the strangeness becomes reassuring rather than alarming.

The guitar analogy for this lesson: Euler angles are like reading tablature — six strings, six fret numbers, everyone understands the notation. But tablature cannot represent the subtle timing of a chord strum, or whether a note rings out or is muted. Quaternions are like reading full notation with duration markings: more symbols, real meaning underneath every symbol.

---

## What's Actually Happening

### Euler Angles: Three Numbers, Three Problems

An Euler angle representation stores a rotation as three separate values, each describing a spin around one of the world's (or the object's) cardinal axes:

- **Yaw** — spin around the vertical axis (Y in most engines). Turn your head left and right.
- **Pitch** — spin around the side-to-side axis (X). Nod up and down.
- **Roll** — spin around the forward axis (Z). Tilt your head toward your shoulder.

These feel natural because human bodies experience all three. Pilots name them. Sailors name them. The intuition is real.

The trouble is that Euler angles do not store a rotation; they store a *recipe*. The recipe says "apply yaw, then pitch, then roll" — or some other fixed order. That ordering matters enormously.

**Rotation order dependence** is the first problem. Rotating 90° around X and then 90° around Y gives a completely different final orientation than rotating 90° around Y and then 90° around X. Matrix multiplication is not commutative, and because each Euler rotation is secretly a matrix, the sequence of axes you choose changes the result. Unity uses ZXY by default. Unreal uses ZYX. Blender uses XYZ on one mode and ZXY on another depending on the context. When you import a model from one tool into another, orientation bugs frequently trace straight back to a rotation-order mismatch.

**Gimbal lock** is the second problem, and it is more fundamental. Here is the mechanical picture. Imagine three nested rings, like a gyroscope. The outer ring controls yaw. The middle ring, which sits inside the outer, controls pitch. The inner ring controls roll. Each ring has an axis it spins around.

Now pitch the middle ring exactly 90° upward. Look what happened: the inner ring's spin axis has rotated to be parallel to the outer ring's spin axis. Both the inner (roll) and outer (yaw) rings now rotate around the *same* direction in world space. One degree of freedom has disappeared. No matter how you combine yaw and roll inputs, you cannot produce every possible orientation — some directions in space have become unreachable without first un-pitching.

This is not a rounding error or a software bug. It is a mathematical property of representing 3D rotations with three sequential angles. It happens every time two axes align, which means it happens in any game where objects can face arbitrary directions — aircraft, spacecraft, camera rigs, free-look third-person controllers, anything.

**Interpolation artifacts** are the third problem. If you want to smoothly animate between two Euler orientations, you might linearly interpolate each component: yaw goes from 10° to 350° and travels the wrong way around (270° of motion instead of 80°), roll flips through 180° unexpectedly, and the object takes a nauseating curved path through space when a straight path was intended.

### Axis-Angle: A Better Mental Model

Before jumping to quaternions, it helps to understand axis-angle representation, because quaternions *are* a compact encoding of axis-angle.

Any rotation in 3D space — no matter how complex it looks — can be expressed as a single spin of some angle θ around some axis **n** (a unit vector). Euler proved this in 1775. It is called Euler's rotation theorem, and it is the key insight. You do not need three separate angles; you need one axis and one angle.

Axis-angle is intuitive: "rotate 45° around the vector pointing up-and-forward." It has no gimbal lock because it does not decompose into sequential rotations; the spin is atomic. It does have trouble with interpolation and composition (combining two axis-angle rotations into one is not straightforward), which is where quaternions step in.

### Quaternions: What They Actually Are

A quaternion is a four-component number: `q = (w, x, y, z)` or equivalently `q = w + xi + yj + zk`, where i, j, k are imaginary units with the strange property that `i² = j² = k² = ijk = -1`. William Rowan Hamilton discovered them in 1843 by carving his defining equations into a bridge in Dublin, which is the most dramatic act of mathematical notation in history.

For game development, you do not need to internalize the full algebra. What you need is this:

A **unit quaternion** (one where `w² + x² + y² + z² = 1`) encodes a rotation as:

```
w = cos(θ / 2)
x = sin(θ / 2) * axis.x
y = sin(θ / 2) * axis.y
z = sin(θ / 2) * axis.z
```

where θ is the angle of rotation and `axis` is the normalized axis you are spinning around. That's it. A quaternion is just axis-angle packed into four components using half-angles and trig. The half-angle is what makes the math work out cleanly for composition and interpolation, but you do not need to derive it — you just need to trust the encoding.

**Why no gimbal lock?** Because there are no sequential axes. A quaternion encodes the final orientation in one shot. There is no "first apply yaw, then pitch, then roll" — the four numbers describe the end state directly. Two axes cannot collapse onto each other because there is no mechanism for that collapse to happen.

**Why four numbers for three degrees of freedom?** Rotations in 3D are three-dimensional, but the quaternion representation lives in four dimensions with the constraint that its length equals 1. That extra dimension and that constraint together give the math its nice properties. The "wasted" component is the price of stability.

**The double-cover quirk.** Quaternion `q` and quaternion `-q` (negate all four components) represent the *same* rotation. This can confuse interpolation: if you slerp between `q1` and `q2` and your answer unexpectedly takes the long way around, you probably need to negate one of them so they are on the same "hemisphere" (their dot product should be positive). Every engine that exposes quaternion slerp handles this for you in most cases, but it is worth knowing when debugging strange animation curves.

### Composing Rotations by Quaternion Multiplication

To apply rotation B after rotation A — equivalent to matrix multiplication in the matrix lesson — you multiply quaternions: `result = B * A`. Note the order: the rightmost quaternion is applied first, matching matrix convention (the standard in OpenGL-style math). Unity and Godot follow this convention. The formula for quaternion multiplication is a direct extension of Hamilton's algebra, but all engines implement it as a library function; you rarely write it by hand.

The important properties:

- Multiplication is **not commutative**: `A * B ≠ B * A` for most rotations.
- Multiplication is **associative**: `(A * B) * C = A * (B * C)`.
- The **identity** quaternion is `(1, 0, 0, 0)` — no rotation at all.
- The **inverse** of a unit quaternion is its conjugate: `(w, -x, -y, -z)`. Multiplying a quaternion by its conjugate gives the identity.

### Slerp: Smooth Rotation Interpolation

Linear interpolation of quaternion components (lerp) does not produce constant-speed angular motion, because it moves through 4D space in a straight line and a straight line in 4D does not correspond to a smooth spin in 3D. It is also not length-preserving, so the result may not remain a unit quaternion.

**Slerp** — Spherical Linear Interpolation — moves along the great circle of the 4D unit sphere between two quaternions. The result:

- Is always a unit quaternion.
- Has constant angular velocity (the object turns at the same speed throughout).
- Takes the shortest path between two orientations (assuming you handle the double-cover negation).
- Degrades gracefully to lerp when the two quaternions are very close (some implementations do this explicitly for numerical stability).

The formula is:

```
slerp(q1, q2, t) = q1 * (q1_inverse * q2)^t
```

where `t` ranges from 0 (pure q1) to 1 (pure q2). Engines expose this as a single function call: `Quaternion.Slerp(from, to, t)` in Unity, `q1.slerp(q2, t)` in Godot, `FQuat::Slerp(q1, q2, t)` in Unreal. The t parameter controls blending speed — if you multiply by `Time.deltaTime` and a speed factor, the object turns smoothly each frame.

### Look-Rotation: Facing a Target

"Look at this target" is one of the most common rotation tasks in games. The math underneath:

1. Compute the direction from the object to the target: `direction = normalize(target - object.position)`.
2. Determine what "up" means for your object (usually world up, `(0, 1, 0)`).
3. Use the direction and up to construct the rotation that points the object's "forward" vector toward the target.

Every engine provides a built-in function. In Unity: `Quaternion.LookRotation(direction, worldUp)`. In Godot: `Transform3D.looking_at(target, up)` or the lower-level basis construction. In Unreal: `FRotationMatrix::MakeFromX(direction).ToQuat()` (Unreal's forward is X). These functions do the cross-product math to build a complete orthonormal frame from your two hint vectors.

**The edge case**: if `direction` is parallel to `up` — the target is directly above or below — the cross product is zero and the result is undefined. Engines handle this with fallback behavior; you should detect and avoid these cases in code (clamp the pitch, choose an alternative up vector, etc.).

### Normalizing Quaternions

Floating-point arithmetic accumulates tiny errors over many frames. If you multiply quaternions repeatedly without renormalizing, the length drifts away from 1, and your rotation slowly becomes a shear or scale. The fix is cheap: after any chain of multiplications, call `normalize()` on the result. Most engine methods return normalized quaternions automatically, but if you are doing custom quaternion math in a tight loop, normalize periodically — every 10–100 frames depending on precision needs.

### When to Use Euler Angles vs. Quaternions

Despite their problems, Euler angles are not useless:

**Use Euler angles in the inspector / tooling.** Every human who has ever shipped a 3D game edits rotations in Euler angles in the editor. They are readable. They are writable. Engines convert to/from quaternions internally for display and editing. This is correct and fine — the conversion is safe as long as you are not interpolating or accumulating in Euler space.

**Use Euler angles for simple, locked axes.** If your object only ever yaws (a top-down game character, a turntable), there is no gimbal lock because you are only using one axis. Direct angle manipulation is perfectly valid.

**Use Euler angles for UI displays.** Showing the player "you are facing 42° north" requires Euler output. Convert from your runtime quaternion just for display.

**Use quaternions at runtime for everything else.** Any blending, any look-at, any animation, any compound rotation, any frame-to-frame accumulation — quaternions. The moment you start doing math on angles directly in a free-rotation context, you have invited gimbal lock and interpolation bugs to the party.

### Converting Between Representations

Every engine provides these conversions:

- **Euler → Quaternion**: `Quaternion.Euler(x, y, z)` in Unity. The rotation order is baked in; read your engine's documentation to know which order it uses.
- **Quaternion → Euler**: `quaternion.eulerAngles` in Unity. The result is not the same Euler triple you started with if you have been composing rotations; it is one valid Euler decomposition of the current orientation. Comparing Euler angles before and after a round-trip is meaningless.
- **Axis-Angle → Quaternion**: `Quaternion.AngleAxis(angle, axis)` in Unity, `Quaternion(axis, angle)` in Godot.
- **Quaternion → Matrix**: standard operation, available in all engines and math libraries.
- **Matrix → Quaternion**: also standard, required when importing rotations stored as matrices (e.g., from skinning data).

---

## The Workflow (copy this)

Here is the standard pattern for building a smooth turn-to-face behavior. The language is pseudocode with Unity-style naming; translate to your engine as needed.

```
// Called every frame in Update() or _process(delta)

function updateFacing(self, target, turnSpeed, deltaTime):

    // Step 1: Direction to target
    direction = normalize(target.position - self.position)

    // Step 2: Guard the degenerate case (target directly above/below)
    if dot(direction, Vector3.up) > 0.999:
        return  // or choose an alternate up vector

    // Step 3: Compute the desired orientation
    targetRotation = LookRotation(direction, Vector3.up)

    // Step 4: Slerp toward it at a fixed angular speed
    //   turnSpeed is in degrees or radians per second — keep it engine-consistent
    t = clamp(turnSpeed * deltaTime, 0.0, 1.0)
    self.rotation = Slerp(self.rotation, targetRotation, t)
```

**Why clamp t?** If `turnSpeed * deltaTime` ever exceeds 1.0, slerp overshoots. Clamping to [0, 1] keeps the rotation bounded.

**Why not assign `targetRotation` directly?** Because the object would snap instantly. Slerp creates the smooth blend. The smaller `t` is, the slower the turn; the larger, the faster. A value of `1.0` snaps immediately (sometimes useful for cut-scene cameras).

**Frame-rate independence.** The `t = turnSpeed * deltaTime` formulation is *not* truly frame-rate independent — it is an exponential decay approach that approaches but never fully reaches the target. For true constant-speed turning, compute the angle remaining and cap it:

```
function updateFacingConstantSpeed(self, target, degreesPerSecond, deltaTime):
    direction = normalize(target.position - self.position)
    targetRotation = LookRotation(direction, Vector3.up)

    // Angle between current and desired
    remaining = angleBetween(self.rotation, targetRotation)  // in degrees

    // How much can we turn this frame?
    step = min(degreesPerSecond * deltaTime, remaining)

    // Fraction of the remaining angle to cover
    if remaining < 0.001:
        return  // already facing target
    t = step / remaining

    self.rotation = Slerp(self.rotation, targetRotation, t)
```

This version turns at exactly `degreesPerSecond` until it snaps to the target.

**In Unity specifically:**
```csharp
// Constant-speed look-at in Unity
void Update()
{
    Vector3 dir = (target.position - transform.position).normalized;
    if (dir == Vector3.zero) return;

    Quaternion targetRot = Quaternion.LookRotation(dir, Vector3.up);
    transform.rotation = Quaternion.RotateTowards(
        transform.rotation,
        targetRot,
        turnSpeedDegrees * Time.deltaTime
    );
}
```

`Quaternion.RotateTowards` is Unity's built-in constant-speed slerp that stops exactly at the target without overshooting.

**In Godot 4:**
```gdscript
func _process(delta: float) -> void:
    var dir: Vector3 = (target.global_position - global_position).normalized()
    if dir.length_squared() < 0.001:
        return
    var target_basis: Basis = Basis.looking_at(dir, Vector3.UP)
    basis = basis.slerp(target_basis, clamp(turn_speed * delta, 0.0, 1.0))
```

Godot 4 works with `Basis` (the rotation part of a Transform3D) for most character rotation; `slerp` on Basis performs quaternion slerp internally.

---

## Produce the Artifact

This is your self-check. After working through the lesson, you should be able to do both of the following without looking anything up.

### Part 1: Build the smooth turn-to-face behavior

Open your engine. Create a scene with:

- A character (a simple capsule or box is fine).
- A target object (a sphere placed a few units away).
- A script on the character.

Implement the constant-speed look-at pattern from the workflow above. Verify:

1. The character smoothly turns to face the sphere.
2. Move the sphere in the editor at runtime — the character follows it.
3. Increase and decrease the turn speed; confirm the character turns faster and slower.
4. Place the sphere directly above the character and confirm your degenerate-case guard prevents a crash or wild spin.

Now add a toggle: press a key to switch between slerp-based smooth turning and direct Euler-angle assignment:

```
// "Bad" version — assigns Euler angles directly, ignoring quaternions
self.eulerAngles = Vector3(0, atan2(direction.x, direction.z) * RAD_TO_DEG, 0)
```

The bad version only works here because we are only rotating on the Y axis. To fully demonstrate the Euler problem, try pitching the character: add a vertical offset to the target and attempt to calculate pitch and yaw separately as Euler angles, then compose them. You will immediately see the interpolation problems and potentially gimbal lock if you push pitch toward ±90°.

### Part 2: Explain gimbal lock to a teammate

Your teammate reports: "My turret rotates fine when facing forward, but when I pitched it up to aim at a flying enemy, the left/right rotation went completely wrong — it started rolling instead of yawing."

Write (or say aloud) a two-paragraph explanation covering:

1. What gimbal lock is, using the nested-rings analogy, and why it happens specifically when pitch approaches 90°.
2. What they should change in their code (stop assigning Euler angles for the turret's facing; use LookRotation to a target point and store the result as a quaternion), and why this solves the problem at a mechanical level.

If you can explain it clearly enough that your teammate could fix their turret without looking at your code, you have internalized the material.

---

## Pitfalls

**1. Reading quaternion components as if they were angles.**
`q.x`, `q.y`, `q.z`, `q.w` are not angles. They are the four components of a 4D unit vector. `q.x = 0.5` does not mean "rotated 0.5 degrees around X." Treating them like angles produces nonsense. Always use conversion functions (`ToEulerAngles`, `AngleAxis`, etc.) to get human-readable numbers.

*Fix:* Never manually inspect or assign individual quaternion components unless you are implementing a math library. Use the engine's rotation methods.

**2. Accumulating rotations in Euler space.**
Every frame doing `euler.y += yawSpeed * dt` seems harmless for a simple turret. The moment a second axis (pitch) is involved, accumulated Euler angles cause flipping and gimbal lock because you are not composing rotations correctly.

*Fix:* Store orientation as a quaternion. Apply incremental rotations as `q = Quaternion.AngleAxis(yawSpeed * dt, Vector3.up) * q` — multiply a small delta quaternion into the current one each frame.

**3. Forgetting to normalize after repeated multiplications.**
After thousands of frames of `q = deltaQ * q`, floating-point drift makes `q` slightly non-unit. The resulting rotation slowly warps.

*Fix:* Call `q = q.normalized` periodically. Once every few frames is enough. If your engine's built-in methods already return normalized quaternions, you only need to worry about this in custom math code.

**4. Slerp taking the long way around.**
`Slerp(q1, q2, t)` should travel the short arc, but if `q1` and `q2` are on opposite hemispheres of the 4D sphere (their dot product is negative), slerp goes the long way (270° instead of 90°, for example).

*Fix:* Before slerping, check `if (dot(q1, q2) < 0) q2 = -q2`. Most engine slerp implementations do this automatically, but when writing custom slerp or using raw math libraries, add this guard.

**5. Comparing Euler angles after quaternion round-trips.**
You set a rotation to `(0, 90, 0)`. Later you read `.eulerAngles` and get `(0, 90, 0)`. So far so good. After a quaternion multiplication, you read `.eulerAngles` and get `(180, 0, 180)`. You assume something is wrong. Nothing is wrong — both Euler triples represent the same orientation. The decomposition is not unique.

*Fix:* Never use Euler angle comparison to check whether two orientations are the same. Use `Quaternion.Angle(q1, q2) < threshold` or `Dot(q1, q2) > threshold` (both are engine-standard).

**6. Using the wrong "up" in LookRotation when the object can roll.**
For a ground character, `Vector3.up` (world up) is correct. For an aircraft that rolls and banks, world up is wrong — the up hint should be relative to the aircraft's current orientation, or you should use a different rotation construction method entirely.

*Fix:* Choose your up hint deliberately. For ground-locked objects, world up. For free-flying objects, use `transform.up` as the hint, or compute up from the desired bank angle separately.

**7. Applying slerp in world space when you want local rotation.**
If your object is parented, `self.rotation` might be world rotation. A LookRotation in world space applied to a parented object can produce unexpected results because the parent's rotation is already applied.

*Fix:* Use `localRotation` / `local_rotation` when you want to rotate relative to the parent. Use world rotation only when the look direction is defined in world space and the object is at the root level (or you account for the parent transform).

---

## Terms Used

- **Euler angles** — A representation of 3D rotation as three sequential angular rotations around fixed or object-relative axes, conventionally named yaw, pitch, and roll.
- **Yaw** — Rotation around the vertical (typically Y) axis. Turning left and right.
- **Pitch** — Rotation around the side-to-side (typically X) axis. Tilting up and down.
- **Roll** — Rotation around the forward (typically Z) axis. Banking left and right.
- **Rotation order** — The sequence in which the three Euler rotations are applied (e.g., ZXY, YXZ). Changing the order changes the result.
- **Gimbal lock** — The loss of one rotational degree of freedom that occurs when two rotation axes align, preventing the system from representing all possible orientations.
- **Axis-angle** — A rotation representation storing a unit axis vector and a scalar angle; any 3D rotation can be expressed this way (Euler's rotation theorem).
- **Quaternion** — A four-component number `(w, x, y, z)` used to represent 3D rotations; specifically, a unit quaternion encodes axis-angle as `w = cos(θ/2)`, `(x,y,z) = sin(θ/2) * axis`.
- **Unit quaternion** — A quaternion whose magnitude equals 1; the only kind that correctly represents a pure rotation.
- **Normalization** — Dividing a vector or quaternion by its magnitude to produce a unit-length result.
- **Quaternion multiplication** — The operation for composing two rotations; not commutative, applied right-to-left by convention.
- **Conjugate** — The quaternion `(w, -x, -y, -z)`; for a unit quaternion, equals its inverse.
- **Slerp** — Spherical Linear Interpolation; moves along the great circle of the quaternion unit sphere at constant angular speed, producing smooth, shortest-path blending between two orientations.
- **Lerp** — Linear interpolation; straight-line blend between values; does not produce constant-speed angular motion on quaternions and is not length-preserving.
- **Double cover** — The property that `q` and `-q` represent the same rotation; must be accounted for when slerping to avoid taking the long arc.
- **LookRotation** — A function that constructs the quaternion representing the orientation that points an object's forward vector toward a specified direction, given a world-up hint.
- **Look-at** — The general concept of orienting an object to face a target; implemented using LookRotation.
- **RotateTowards** — Unity's constant-speed slerp that stops exactly at the target orientation without overshooting; a convenience wrapper around slerp with angle capping.
- **Basis** — In Godot, the 3×3 rotation (and scale) portion of a transform; slerp on Basis performs quaternion slerp internally.
- **Degenerate case** — A configuration where a mathematical operation is undefined or unstable; in LookRotation, when the direction vector is parallel to the up vector.
- **Exponential decay blending** — The slerp pattern `q = slerp(q, target, t)` applied each frame; approaches but never fully reaches the target, giving a smooth ease-out effect.

---

## Going Deeper

### Before the next rung, practice these things

**1. Experiment with rotation orders.** In your engine's editor, set a 3D object to various Euler angle combinations. Export it to another format (FBX, glTF) and re-import. Observe whether the rotation survived faithfully. Look up what rotation order your exporter used and whether the importer agrees.

**2. Visualize quaternion components.** Add a debug display to your scene that prints `q.w`, `q.x`, `q.y`, `q.z` every frame as you rotate an object. Watch how all four components change continuously even for a simple yaw spin. Notice that w is close to 1 for small rotations (since `cos(0/2) = 1`) and approaches 0 as the rotation approaches 180°.

**3. Reproduce gimbal lock manually.** Create an object with three nested pivot GameObjects (Outer/Middle/Inner). Assign yaw to Outer, pitch to Middle, and roll to Inner as separate single-axis Euler rotations. Animate pitch toward 90° and watch roll stop working. This makes gimbal lock viscerally clear.

**4. Implement AngleAxis blending.** Using `Quaternion.AngleAxis`, create a rotation that spins an object 1° per frame around a diagonal axis like `normalize(1, 1, 0)`. Confirm after thousands of frames that the object is still rotating cleanly — no drift without normalization, no drift after you add periodic normalization.

**5. Read about interpolation in animation.** Look up how your engine's animation system interpolates rotation keyframes. Most use quaternion slerp between keyframes, but some legacy formats store Euler curves and interpolate in Euler space, causing the artifacts described in this lesson.

### Bridging to L07: Cameras and Projection

You now know how to represent and blend orientations without hitting gimbal lock — which is especially important for one particular object in every 3D scene: the camera. The camera's orientation determines what portion of the 3D world is mapped onto the 2D screen, and if the camera can point in any direction (free-look, orbit, first-person), its rotation must be managed with exactly the techniques you have just learned.

But orientation is only half of what a camera does. The other half is *projection*: the mathematical transformation that collapses the 3D world into a 2D image. Should objects shrink with distance (perspective projection, the way human eyes work), or should they stay the same size regardless of distance (orthographic projection, the way engineering drawings work)? How wide is the camera's field of view? How close and how far can the camera see? These questions define the *frustum* — the camera's viewing volume — and the matrix that describes it is the next major transform you need to understand.

L07 picks up immediately from this bridge: you will build a first-person camera controller (using quaternion-based mouse look to avoid gimbal lock), then examine the perspective and orthographic projection matrices, and learn why the near clip plane must never be zero.

WROTE 3d-game-development/lessons/L06-rotations-and-quaternions.md
