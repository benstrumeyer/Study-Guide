# 3D Game Development — Math, Transforms, and Worlds in Space

This is a self-contained mini-course on the math and spatial reasoning underneath every 3D game engine — Unity, Unreal, Godot, or anything else built on the same foundations. It runs from "what is a coordinate" to "how do you ship an optimized playable level," and each level strictly depends on the ones before it: vectors need coordinates, matrices need vectors, quaternions replace a broken piece of matrices, cameras use all of the above, materials and lighting dress the geometry those cameras see, character controllers move a body through that geometry, and a shipped level is all of it working together under a performance budget. By the end you'll be able to reason about why an imported model is sideways, write and debug camera-relative movement, understand why a matrix is one object instead of three, avoid gimbal lock, trace a vertex from a mesh to a screen pixel, wire up a physically-based material, build a character controller that feels good, and defend performance tradeoffs with profiler data instead of guesses.

**How to use this lesson:** Read it top to bottom once — it's built as a ladder, and later levels assume earlier vocabulary. Then use it as a spoken-review companion: ask to be quizzed on any level's "Prove it" task, or ask "explain X again a different way" for anything that didn't stick. The Glossary at the end is a fast lookup for any term you forget mid-conversation.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Read/place 3D coordinates; know each engine's handedness, up-axis, forward-axis, and unit convention |
| 2 | Beginner | Treat a vector as position or direction; add/subtract/scale/normalize; explain frame-rate-independent movement |
| 3 | Novice | Use dot product for facing/FOV tests; use cross product for surface normals and orthonormal bases |
| 4 | Novice | Reason about TRS, local vs. world space, and parent-child hierarchies |
| 5 | Intermediate | Explain how a 4×4 matrix encodes TRS and composes transforms via multiplication |
| 6 | Intermediate | Avoid gimbal lock; use quaternions and slerp for rotation and look-rotation |
| 7 | Advanced | Trace a vertex through model→view→projection→NDC→viewport; choose perspective vs. orthographic |
| 8 | Advanced | Understand meshes, PBR materials, lighting types, and asset-import pitfalls |
| 9 | Expert | Build a grounded character controller: input, gravity, slopes, steps, camera follow |
| 10 | Master | Compose and ship a level within a frame-time budget: lighting strategy, culling, LOD, batching, profiling |

---

## Level 1 · [Beginner] Coordinate Systems and Spatial Intuition

**Capability:** Picture 3D space as three perpendicular axes meeting at an origin; place or read any (x,y,z) point without hesitation; know why coordinate conventions differ across engines and diagnose a broken import by naming the mismatch before opening any settings panel.

**Concept cluster:** 3D Cartesian space, x/y/z axes, origin, left-handed vs right-handed systems, up-axis conventions, forward-axis conventions, units and scale, points vs. empty space, the right-hand rule.

**Teaching**

Every 3D engine's world is an infinite empty space measured by three mutually perpendicular axes (x, y, z) meeting at an **origin** (0,0,0). A **coordinate triplet** like (3, 1.8, -5) is a point's address: how far to travel along each axis from the origin. The axes themselves are directions, not lengths — they extend infinitely both ways, and the arrowhead just marks "positive."

Numbers alone are meaningless without a **base unit**. Unity and Godot both treat 1 unit as 1 meter; Unreal treats 1 unit as 1 centimeter. Importing a 1.8m-tall character into Unreal without a 100x scale correction renders them as 1.8cm — a tiny doll. This single mismatch is one of the most common import bugs in the industry.

The subtler property is **handedness**. Hold your right hand, point fingers along +X, curl toward +Y — your thumb gives +Z in a **right-handed system**. Do the same with your left hand for a **left-handed system**. This isn't cosmetic: it determines which way cross products point, and therefore which way normals and rotations resolve. Unity (left-handed, Y-up, +Z forward) and Unreal (left-handed, Z-up, +X forward) both use left-handed conventions but orient them differently; Godot 4 (right-handed, Y-up, **-Z** forward) matches OpenGL. Mirroring one axis flips a system's handedness entirely — this is exactly the OpenGL/DirectX relationship (a z-flip apart).

Memorize this table cold:

| Engine | Handedness | Up | Forward | Right | Unit |
|---|---|---|---|---|---|
| Unity | Left | +Y | +Z | +X | 1 m |
| Unreal | Left | +Z | +X | +Y | 1 cm |
| Godot 4 | Right | +Y | -Z | +X | 1 m |

The Godot trap for ex-Unity developers: forward is *negative* Z, not positive. Writing `Vector3(0,0,1) * speed` in Godot moves an object *backward*. Always use engine-provided constants (`Vector3.forward`, `Vector3.FORWARD`) instead of hand-coding axis signs — they already encode the convention.

Points are addresses, not objects — a coordinate has zero size. The origin isn't physically special; it's just the agreed reference. In very large worlds, floating-point precision degrades far from the origin, which is why open-world games use **floating origin / origin rebasing** — periodically shifting the whole world so the camera stays near (0,0,0).

**Prove it:** Sketch and label the coordinate axes for Unity, Unreal, and Godot; state each engine's handedness, up-axis, forward-axis, and base unit; and locate a given (x,y,z) point relative to the origin in each.

---

## Level 2 · [Beginner] Vectors as Positions and Directions

**Capability:** Fluently treat a vector as either a point or an arrow depending on context; add, subtract, scale, and normalize; explain why `position += direction * speed * deltaTime` is frame-rate-independent.

**Concept cluster:** vector as ordered triple, position vectors vs. direction vectors, vector addition/subtraction, scalar multiplication, magnitude/length, the zero vector, unit vectors, normalization, displacement (B minus A), velocity as direction × speed.

**Teaching**

A **vector** is an ordered triple (x, y, z) — structurally identical to a point, but its *meaning* depends on interpretation. As a **position vector** it's a displacement from the origin to a location. As a **direction vector** it's a heading, optionally scaled by a magnitude (speed, force). The same three numbers, two completely different jobs.

**Addition** chains displacements component-wise: (1,2,3)+(4,5,6)=(5,7,9). **Subtraction** is directionally meaningful in a special way: `B - A` gives the vector pointing *from A to B* — this is the single most-used formula in game development (enemy-faces-player, missile-homes-toward-target, camera-looks-at-focus all start here). Order matters: `A - B` points the opposite way.

**Scalar multiplication** stretches, shrinks, or flips a vector: multiplying by a positive scalar scales length; a negative scalar reverses direction; zero collapses it to nothing. **Magnitude** (length) is the 3D Pythagorean theorem: `|v| = sqrt(x²+y²+z²)`. Because square roots are relatively expensive, engines expose a `length_squared`/`sqrMagnitude` for pure comparisons (e.g., "is the enemy closer than 10 units?") — compare against 100 instead of taking a root just to compare against 10.

**Normalization** divides a vector by its own magnitude, producing a **unit vector** (length exactly 1) that carries pure direction with no scale. The **zero vector** (0,0,0) cannot be normalized — dividing by zero magnitude silently produces `NaN` that propagates invisibly through downstream math. Always guard: check `length > epsilon` before normalizing, or use the engine's `safe_normalize`.

The load-bearing formula of the whole ladder: `velocity = direction * speed`, then `position += velocity * deltaTime`. Direction is a unit vector (which way); speed is a scalar (how fast); **deltaTime** is the elapsed seconds since last frame. Multiplying by deltaTime converts a per-second rate into this frame's actual displacement, so movement speed is identical at 30fps and 300fps — skip it and your game's speed depends on hardware.

Worked pattern: to move an object toward a target, compute `D = target - source` (displacement), get its length (the distance), normalize it (pure direction), then `step = normalized_D * speed * deltaTime`, and add that to position each frame.

**Prove it:** Given two points, compute by hand the vector from one to the other, its length, and its normalized direction, then narrate in plain English what `position += direction * speed * deltaTime` does each frame.

---

## Level 3 · [Novice] Dot, Cross, and the Geometry of Vectors

**Capability:** Compute and interpret dot and cross products on sight; implement a field-of-view check; compute a triangle's surface normal; think of an object's right/up/forward as one orthonormal basis.

**Concept cluster:** dot product and its link to cosine/angle, sign of the dot product (facing tests, FOV cones), projection, cross product and perpendicularity, right-hand rule for cross direction, surface normals from three points, the right/up/forward orthonormal basis.

**Teaching**

The **dot product** has two equivalent definitions. Computationally: `A·B = Ax*Bx + Ay*By + Az*Bz`. Geometrically: `A·B = |A|*|B|*cos(θ)`. When both vectors are normalized, magnitudes drop to 1 and the formula collapses to `A·B = cos(θ)` — the dot product *is* the cosine of the angle between them. Cos(0°)=1 (same direction), cos(90°)=0 (perpendicular), cos(180°)=-1 (opposite). This makes the **sign alone** a cheap facing test: positive means "in front," negative means "behind," zero means "exactly to the side" — five floating-point ops instead of an angle computation.

Extend this into a **view-cone / FOV test**: a cone of half-angle θ corresponds exactly to a dot-product threshold of `cos(θ)`. Precompute `threshold = cos(halfAngleDegrees)` once, then per-frame just check `dot(forward, toTargetNormalized) >= threshold`. Never call `arccos` just to compare against a threshold — that's slow and unnecessary; reserve `arccos` for when you need the actual angle value (e.g., a debug UI). A second dot-product use is **projection**: `dot(B, normalize(A))` gives the signed length of B's shadow along A — the basis of splitting a velocity into "along a ramp" and "into a ramp" components for slide physics.

The **cross product** produces a third vector perpendicular to both inputs: `A×B = (Ay*Bz-Az*By, Az*Bx-Ax*Bz, Ax*By-Ay*Bx)`. Its direction follows the **right-hand rule**: point fingers along A, curl toward B, thumb gives A×B. Cross product is **anti-commutative** — `A×B = -(B×A)` — so swapping operands flips the result. Its magnitude is `|A|*|B|*sin(θ)`, the area of the parallelogram the two vectors span; this is zero for parallel vectors (which breaks normalization — always guard against near-zero cross products).

The primary use of cross product is computing a **surface normal**: given triangle vertices P0, P1, P2, compute `edge1=P1-P0`, `edge2=P2-P0`, then `normal = normalize(cross(edge1, edge2))`. The result's direction depends on **winding order** — most APIs use counter-clockwise (CCW) winding for outward-facing normals; swap two vertices and the normal flips, which is exactly why inconsistent winding produces inverted lighting or wrong backface culling.

The second major use is building an **orthonormal basis** — the mutually perpendicular right/up/forward triad that defines any object's local orientation. Given a `forward` vector and a world-up hint, `right = normalize(cross(forward, worldUp))`, then re-derive `up = normalize(cross(right, forward))` to guarantee true perpendicularity (this correction step is called **Gram-Schmidt orthogonalization**, needed because your initial up-guess may not be exactly perpendicular to forward). This exact pattern builds camera view matrices, character orientation frames, and tangent spaces for normal mapping.

**Prove it:** Use a dot product to decide whether a target is in front of the player and inside a view cone, and use a cross product to build a vector perpendicular to two others (a surface normal).

---

## Level 4 · [Novice] Transforms and Local-vs-World Space

**Capability:** Describe any object's placement as a TRS transform; distinguish local from world space; predict child behavior under a rotating parent; convert points between spaces using engine helpers.

**Concept cluster:** transform as translation+rotation+scale (TRS), the Transform component, local vs. world space, parent-child hierarchy / scene graph, converting points between spaces, pivots, why scale-then-rotate-then-translate order matters, an object's own forward/right/up basis.

**Teaching**

Every object carries a **Transform**: translation (position), rotation (orientation), and scale (size) — abbreviated **TRS**. These are always composed in a fixed order — **scale, then rotate, then translate** — because the operations don't commute. Scale-then-rotate-then-translate gives a predictable result; any other order (e.g., translating first, then rotating) rotates the translation offset too, sweeping the object through a wrong arc or producing shear.

The central distinction of this level is **local space vs. world space**. Local space is defined relative to an object's parent (or itself, if it has none) — origin at the parent's position, axes aligned to the parent's orientation. World space is the scene's single fixed coordinate frame. `localPosition` (Unity) / `position` (Godot) express a point relative to the parent; `position` (Unity) / `global_position` (Godot) express it relative to the world. With no parent, local and world collapse to the same thing.

This distinction powers the **scene graph** (transform hierarchy): when object B is parented under A, B stores its transform relative to A, and B's world transform is computed by combining A's world transform with B's local transform. Move or rotate A, and B — and any of B's own children — follow automatically, recursively, with zero code. This is how a car's wheels stay attached when the car moves, and how a hand stays attached to a rotating arm.

Every object's **pivot point** (local origin) is where rotation and scale are centered. A door's pivot must sit at the hinge, not the geometric center, or "swing open" instead rotates the whole door orbiting some arbitrary point. Getting pivots wrong is one of the most common "my rotation does something weird" bugs, and it must be fixed in the DCC tool at export, not compensated for in-engine.

Converting between spaces uses dedicated engine functions rather than manual math: `TransformPoint`/`to_global` (local→world) and `InverseTransformPoint`/`to_local` (world→local). Critically, **points** get translated+rotated+scaled, but **directions** only get rotated (and scaled) — never translated, since a direction has no position. Using `TransformPoint` on a direction vector produces nonsense; use `TransformDirection` instead.

**Non-uniform scale** (different factors per axis, e.g. (2,1,1)) becomes dangerous in hierarchies: if a non-uniformly-scaled parent has a rotated child, the child visually **shears** into a parallelogram shape. Rule of thumb: keep non-uniform scale on leaf objects only, or bake it into the mesh at export.

Every object also exposes its own **forward/right/up** vectors in world space — these rotate as the object rotates, which is why `transform.position += transform.forward * speed * deltaTime` moves an object in the direction it's currently facing with zero trigonometry on your part.

**Prove it:** Parent a 'hand' object under a moving, rotating 'arm,' predict the hand's world position when the parent turns, and convert a point from local space to world space and back in an engine of your choice.

---

## Level 5 · [Intermediate] Matrices and Composing Transforms

**Capability:** Explain how a single 4×4 matrix encodes an object's full TRS; explain how multiplying parent-by-child matrices produces world placement; identify why `M*v` differs from `v*M` across engines.

**Concept cluster:** matrix as packaged linear transform, the 4×4 transformation matrix, homogeneous coordinates and the w component, columns as transformed basis vectors + translation, matrix-vector multiply, matrix multiplication as composition, non-commutativity, model/world matrix, inverse matrix as undo, identity matrix, row-major vs. column-major, pre- vs. post-multiply.

**Teaching**

L04 described TRS conceptually; a **4×4 matrix** is the single mathematical object that encodes all of it at once, appliable to any vertex in one multiplication, and composable with other transforms by simply multiplying matrices together. This solves a real performance problem: applying separate scale/rotate/translate steps to every vertex through every level of a hierarchy is expensive; pre-multiplying the whole chain into one matrix and applying it once per vertex is cheap.

The trick that lets translation — which is *not* a linear operation — fit into a matrix is **homogeneous coordinates**: represent a point as (x,y,z,1) and a direction as (x,y,z,0), adding a **w component**. For a TRS matrix, the bottom row is (0,0,0,1); when w=1, the translation column gets added in; when w=0 (a direction), it's multiplied away to nothing. This is not a special case in the math — it falls directly out of how matrix-vector multiplication works.

Reading a TRS matrix's four columns tells you everything about an object at a glance:
- Column 0 = local X-axis (right), scaled by X-scale
- Column 1 = local Y-axis (up), scaled by Y-scale
- Column 2 = local Z-axis (forward), scaled by Z-scale
- Column 3 = translation (where the origin sits)

This is why `transform.right/up/forward` in every engine are literally the normalized first three columns of the model matrix, and why debugging a wrong-facing object means looking at column 2.

**Matrix multiplication composes transforms**: if B is a child's local matrix and A is the parent's world matrix, `C = A * B` is the child's full local-to-world matrix — computed once, then applied to every vertex, instead of applying B then A separately per-vertex. Read `A * B` as "B first, then A" (rightmost applied first, matching column-vector convention). This is exactly how a scene-graph hierarchy is resolved at runtime, level by level, root to leaf.

Matrix multiplication is **not commutative**: `A*B ≠ B*A` in general — this isn't a quirk, it reflects reality (rotate-then-translate ≠ translate-then-rotate; try it standing in a room). This is why the strict scale→rotate→translate order from L04 matters, and why parent/child order in a hierarchy can't be swapped.

Every invertible matrix M has an **inverse** M⁻¹ where `M * M⁻¹ = Identity`. The inverse "undoes" a transform — critically, a camera's **view matrix** is just the inverse of the camera's own world matrix (this becomes central in L07). The **identity matrix** (1s on the diagonal, 0s elsewhere) represents "no transform at all" — multiplying anything by it leaves it unchanged.

The single most common real-world bug source at this level is the **row-major vs. column-major** and **pre-multiply (M*v) vs. post-multiply (v*M)** convention war. OpenGL/GLSL/GLM use column-major storage and pre-multiply; DirectX documentation and Unreal's C++ math traditionally use row-major and post-multiply. These aren't just naming differences — uploading data in the wrong convention transposes your matrix and produces a mirrored or sheared scene. The diagnostic: find one shader/math example where a model matrix multiplies a vertex, and check which side of the `*` the matrix is on.

**Prove it:** Explain how a single 4×4 matrix encodes an object's full TRS, how multiplying parent-by-child matrices produces world placement, and identify why `M * v` differs from `v * M` across different engines and graphics APIs.

---

## Level 6 · [Intermediate] Rotations and Quaternions

**Capability:** Explain Euler angles and exactly how/why gimbal lock arises; use quaternions and slerp as the runtime rotation representation; build a look-rotation toward a target; know when Euler is still fine to use.

**Concept cluster:** Euler angles (yaw/pitch/roll), gimbal lock, rotation-order dependence, axis-angle representation, quaternions as a four-component rotation, why quaternions avoid gimbal lock, unit/normalized quaternions, composing rotations by multiplication, slerp, look-rotation, Euler-in-tooling vs. quaternion-at-runtime.

**Teaching**

**Euler angles** — yaw (around vertical), pitch (around side-to-side), roll (around forward) — are the most human-readable rotation representation, and every engine's inspector exposes them for exactly that reason. But they store a *recipe*, not a rotation: "apply yaw, then pitch, then roll" in some fixed order (Unity uses ZXY, Unreal ZYX — the order itself changes the result, since each step is secretly a matrix multiplication and matrix multiplication doesn't commute).

**Gimbal lock** is the structural flaw: picture three nested gimbal rings (yaw outer, pitch middle, roll inner). Pitch the middle ring 90°, and the inner ring's spin axis rotates to become parallel with the outer ring's — two of your three rotational degrees of freedom have collapsed onto the same axis. No combination of yaw and roll input can now reach certain orientations without first un-pitching. This isn't a rounding error; it's a mathematical inevitability of representing 3D orientation as three sequential single-axis rotations, and it happens in any system where objects face arbitrary directions (turrets, cameras, free-look controllers). A related, milder symptom: linearly interpolating Euler angles produces wrong-direction spins and flips, because the shortest path in angle-space isn't the shortest path in orientation-space.

Euler's rotation theorem says any 3D rotation can be expressed as one spin of angle θ around one axis n (**axis-angle**) — no sequencing, hence no gimbal lock. A **quaternion** `q=(w,x,y,z)` is a compact, numerically stable encoding of exactly this: `w=cos(θ/2)`, `(x,y,z)=sin(θ/2)*axis`. A **unit quaternion** (magnitude 1) is the only kind that represents a valid rotation. Because the orientation is described in one shot rather than as a sequence of axis rotations, there's no mechanism for two axes to collapse onto each other — gimbal lock is structurally impossible.

Quaternions compose by multiplication (`result = B * A` applies A first, matching matrix convention), are non-commutative, are associative, have identity `(1,0,0,0)`, and their inverse is the conjugate `(w,-x,-y,-z)`. A quirk to know: `q` and `-q` represent the *same* rotation (**double cover**) — this can make interpolation take the "long way" unless you check that the dot product of the two quaternions is positive first (negate one if not).

**Slerp** (spherical linear interpolation) moves along the great circle of the 4D unit sphere between two quaternions — constant angular speed, always a valid unit quaternion, shortest path. Naive linear interpolation (lerp) of quaternion components does neither. `slerp(q1, q2, t)` with t from 0→1 is the standard smooth-rotation primitive in every engine (`Quaternion.Slerp` in Unity, `Basis.slerp` in Godot).

**Look-rotation** (`Quaternion.LookRotation(direction, worldUp)` and equivalents) constructs the quaternion that orients an object's forward vector toward a target, by internally doing the cross-product basis-building from L03. The degenerate case: if `direction` is parallel to `up` (target directly above/below), the cross product is zero and the result is undefined — guard against this explicitly.

The practical rule for when to use which representation: **use Euler in the editor/tooling** (human-readable, fine for display and simple locked-axis rotation like a turntable), **use quaternions at runtime** for anything involving blending, composition, or accumulation across frames. Never read or set individual quaternion components as if they were angles — always go through conversion functions.

**Prove it:** Build a smooth turn-to-face-the-target behavior using look-rotation plus slerp, and explain to a teammate why directly assigning Euler angles caused their object to hit gimbal lock.

---

## Level 7 · [Advanced] Cameras and Projection

**Capability:** Construct a view matrix from eye/look-at/up; explain perspective vs. orthographic projection and what FOV/aspect/clip-planes control; trace a vertex through the full MVP pipeline to a screen pixel; diagnose z-fighting.

**Concept cluster:** camera as inverse transform (view matrix), building a view from eye/look-at/up, perspective vs. orthographic projection, FOV, aspect ratio, near/far clip planes, the view frustum, clip space and NDC, the perspective divide, viewport/screen mapping, depth precision and z-fighting, the full MVP chain.

**Teaching**

The camera is not special math — it's an ordinary transform, and its **view matrix** is just the inverse of that transform (L05's "inverse as undo" pays off here). The view matrix repositions the entire world so the camera sits at the origin looking down a fixed axis (-Z in OpenGL convention). Because a camera's rotation is orthonormal, its inverse is cheap: just the transpose.

The **LookAt** construction builds this from three intuitive inputs — eye position, target/center point, and a world-up hint — using exactly the cross-product basis-building from L03: `forward = normalize(eye-center)`, `right = normalize(cross(up, forward))`, `camera_up = cross(forward, right)` (re-derived for exact orthogonality). If `eye == center`, or `up` is parallel to `forward` (looking straight up/down), the construction degenerates — guard both cases.

**Projection** then collapses 3D onto a 2D rectangle, and you choose between two fundamentally different flavors. **Perspective projection** divides X and Y by depth (Z) — the **perspective divide** — so distant objects shrink, matching human vision; this needs homogeneous coordinates again, storing depth into the output's w component so the actual division happens as a fixed hardware step after the vertex shader. **Orthographic projection** does no such division — a cube 100 units away looks identical in size to one 10 units away — right for 2D games, UI, isometric/strategy views, technical visualization, and shadow maps for directional lights (the sun is effectively infinitely far).

**Field of view (FOV)** is the angle of the visible cone — 60-75° feels natural for first/third-person; wider (90-110°) suits fast action with more peripheral awareness; narrow FOV (20-30°) creates telephoto compression; very wide (120°+) fish-eyes. **Aspect ratio** (viewport width/height) prevents squares from stretching into rectangles when the screen isn't square — must be recomputed on window resize. **Near** and **far clip planes** bound the frustum's depth range; geometry outside is clipped/discarded.

The **view frustum** — a truncated pyramid for perspective cameras — is what **frustum culling** tests bounding volumes against before even issuing a draw call, one of the cheapest and most impactful optimizations available.

After projection, vertices sit in **clip space** (tested against `-w ≤ x,y,z ≤ w`); the hardware then performs the **perspective divide** (dividing x,y,z by w) to produce **NDC** (normalized device coordinates, roughly [-1,1] in each axis). Finally the **viewport transform** maps NDC to actual screen pixels. The full per-vertex chain, worth memorizing outright: **local space → (Model matrix) → world space → (View matrix) → camera space → (Projection matrix) → clip space → (perspective divide) → NDC → (viewport transform) → screen pixels.** The combined `clip_position = P * V * M * local_position` is the **MVP matrix**, frequently precomputed once per object per frame and passed to the shader as a single uniform.

**Depth precision** is not distributed linearly — most of it is spent very close to the camera, almost none far away — so **the near/far ratio matters far more than either value alone**. A near=0.001, far=100000 setup (ratio 100,000,000:1) will produce severe **z-fighting** (flickering between near-coplanar surfaces the depth buffer can't distinguish). Rules of thumb: push the near plane as far out as gameplay allows, pull the far plane in with fog/streaming, keep the ratio under roughly 10,000:1 with a standard 24-bit depth buffer, and consider **reverse-Z** (flip the depth range so near=1.0, far=0.0, exploiting floating-point's extra precision near zero) for demanding scenes — this is current AAA best practice.

**Prove it:** Trace a single vertex from local space all the way to a screen pixel through model → view → projection → NDC → viewport, and choose and justify perspective vs. orthographic plus FOV and clip-plane settings for a specific game.

---

## Level 8 · [Advanced] Meshes, Materials, Textures, Lighting, and Importing Assets

**Capability:** Describe a mesh's vertex attributes; assemble a correct PBR material handling sRGB vs. linear; understand core light types and the baked-vs-real-time tradeoff; import a model with correct scale/orientation/pivot.

**Concept cluster:** mesh as vertices/edges/triangles, vertex attributes (position, normal, UV, tangent, vertex color), index buffers, UV unwrapping, materials and shaders, the PBR workflow (albedo/metallic/roughness/normal/AO), texture types and sRGB vs. linear, light types, ambient/IBL, real-time vs. baked lighting and shadow maps, importing models and scale/orientation/pivot pitfalls.

**Teaching**

A **mesh** is a shell of **triangles** built from **vertices** — GPUs are hardwired for triangles because three points are always planar, always convex, trivially rasterizable. Each vertex carries a bundle of attributes beyond position: a **normal** (unit vector, "outward," drives lighting), **UV coordinates** (2D [0,1]×[0,1] mapping into a texture — U left-right, V bottom-top in OpenGL convention, flipped in DirectX/Metal), a **tangent** (perpendicular to the normal, along the U direction, needed to build **tangent space** for decoding normal maps), and optionally **vertex color**. An **index buffer** lets adjacent triangles share vertices by reference instead of duplicating them, cutting memory and bandwidth substantially — virtually all real-time geometry is indexed.

A **material** describes how a surface responds to light; a **shader** is the program that implements it. The industry standard since roughly 2012-2014 is **PBR (physically-based rendering)**, specifically the **metallic-roughness workflow** used by glTF, Unity, Unreal, and Godot 4: **albedo/base color** (intrinsic color, no baked lighting or shadows), **metallic** (0=dielectric/non-metal, 1=metal — real materials are usually near one extreme or the other), **roughness** (0=mirror, 1=fully diffuse; controls specular highlight spread), **normal map** (RGB texture encoding tangent-space micro-surface tilts, adding perceived detail without new triangles), and **ambient occlusion (AO)** (baked pre-computed shadowing of ambient light in crevices — multiplied against *ambient* light only, never direct light, or shadows darken unrealistically).

The single most common import mistake is the **sRGB vs. linear color-space trap**. Monitors display in sRGB (gamma-encoded so perceptual brightness is even); lighting math must happen in linear space (where "half the light = half the brightness" is actually true). **Albedo and emissive textures are sRGB**; **normal, metallic, roughness, and AO maps are linear**. Get this backward and materials look washed out, too dark, or subtly wrong under every light — it's cheap to check and expensive to debug blind.

Engines provide a small vocabulary of **light types**: **directional** (parallel rays, no position, models the sun — almost always your key light), **point** (radiates equally in all directions, falls off with distance, expensive cubemap shadows), **spot** (a point light restricted to a cone, cheaper single shadow map), and **area** (radiates from a flat surface, physically closer to real soft lighting but expensive — approximated via techniques like linearly transformed cosines). A flat **ambient** color kills pure blackness cheaply but looks fake; **Image-Based Lighting (IBL)** — a pre-filtered HDR environment map providing both diffuse irradiance and specular reflection — is a dramatically better and now-standard approach.

**Baked lighting** pre-computes indirect bounces into **lightmap** textures offline, costing near-zero at runtime but frozen — moving a light or object at runtime doesn't update it. **Real-time lighting** costs more per frame but responds to change. **Shadow maps** (depth renders from the light's perspective, compared per-fragment during the main render) are how real-time shadows work; too-low resolution or wrong bias causes shadow acne (self-shadowing artifacts) or Peter Panning (shadows detached from feet).

**Importing assets** is a minefield of mismatched conventions. **glTF 2.0** is the modern, purpose-built standard — Y-up, right-handed, meters, PBR metallic-roughness baked into the spec — and is the most reliable path today. **FBX** is ubiquitous for animation/rigs but has no public spec and carries scale (1 vs. 100), axis-flip, and pivot-offset issues on every import. **OBJ** is a 1990s plain-text format with no animation and no standardized PBR material data. Recurring, checkable import pitfalls: **scale** (centimeter/meter mismatch, 100x too big or small), **axis orientation** (model lying on its side or rotated 90°), **pivot** (rotation origin far from the mesh, causing orbiting instead of spinning in place — fix in the DCC tool, not the engine), and **winding order** (negative scale applied without baking the transform flips normals, making half the mesh invisible to backface culling).

**Prove it:** Import a textured model into an engine with correct scale and orientation, hook up a PBR material from its albedo/normal/metallic-roughness maps, and light it with a directional key light plus ambient so it reads as a believable solid object.

---

## Level 9 · [Expert] Character Controllers and Moving Through the World

**Capability:** Build frame-rate-independent, grounded, camera-relative character movement with gravity, jumping, slopes, and steps; justify kinematic vs. rigidbody physics for a given game.

**Concept cluster:** sampling input and mapping to motion, frame-rate-independent movement, kinematic controller vs. rigidbody, capsule colliders and collision response, ground detection, gravity and jumping, slope limits and step offset, move-and-slide, intended vs. resolved motion, camera-follow rigs, root motion vs. scripted motion.

**Teaching**

Raw input (stick axes, key states) must first become a **camera-relative** world-space direction — flatten the camera's forward and right vectors onto the horizontal plane (drop Y, renormalize), then blend them by the input axes. Clamp the combined vector's magnitude to 1, or diagonal input (raw magnitude √2 ≈ 1.41) moves the character faster than cardinal input — an easy, common bug. As always, every velocity/displacement must be scaled by **deltaTime** for frame-rate independence; clamp deltaTime itself to a safe maximum (e.g. 0.1s) so a single frame-hitch can't launch a character through a wall.

The central architectural decision of this level is **kinematic controller vs. rigidbody physics**. A **rigidbody** hands the character to the physics solver — you apply forces/impulses and get realistic collision response "for free," but games want unrealistic things (instant stops, no-slide turns, feet glued to bumpy ground, tight controllable jump arcs) that fight the solver constantly, requiring hacks-on-hacks to tame. A **kinematic character controller** removes the character from the general simulation: you compute desired motion yourself and ask the physics engine only to *sweep* a shape along a vector and report what it hit. This is why virtually every shipped game's controller — Unity's `CharacterController`, Godot's `CharacterBody3D`, Unreal's `CharacterMovementComponent` — is kinematic: it gives precise, tunable, predictable game-feel at the cost of not automatically interacting with other physics objects (pushing a crate requires you to detect and apply that force explicitly).

The **capsule collider** (cylinder capped with hemispheres) is the standard character shape because its curves deflect smoothly off steps and corners (unlike a box, which snags), while its cylindrical section keeps consistent width through corridors (unlike a sphere, which floats at odd heights against corners).

On collision, the correct response is **sliding**, not stopping: project the remaining intended velocity onto the plane of the hit surface — `remaining = intended - dot(intended, N) * N` — so the character continues along the wall rather than halting dead (this is the same projection concept from L03).

**Ground detection** uses a short downward probe (raycast or shape-cast) from the capsule's base; a hit within a small snap threshold sets `isGrounded`, and its surface normal's angle against world-up gives the slope. **Coyote time** — a brief grace period where jump still registers just after walking off an edge — is standard, expected forgiveness in shipped platformers.

**Gravity** accumulates as velocity, not position: `verticalVelocity += gravity * deltaTime` each frame, producing correct ballistic acceleration. **Jump** sets vertical velocity to a computed impulse — solved backward from a target height via the kinematics equation `jumpImpulse = sqrt(-2 * gravity * jumpHeight)`. **Variable-height jumping** (tap vs. hold) is a deliberate "cheat": cut the vertical velocity short (e.g., halve it) when the jump button releases early. Always clamp fall speed to a terminal velocity to prevent tunneling through floors after long falls.

A **slope limit** (max walkable angle, typically 45-60°) is checked via `slopeAngle = acos(dot(surfaceNormal, worldUp))`; steeper surfaces are treated as walls, and the character slides off rather than standing. **Step offset** lets the controller silently lift the capsule over small vertical obstacles (stair nosings, thresholds) via an extra upward-then-horizontal-then-downward cast sequence, so level design doesn't need every edge chamfered.

Keep **intended velocity** (what the player asked for), **vertical velocity**, **external velocity** (knockback, wind, launch pads), and **resolved motion** (what actually happened after collision) as separate tracked components — mixing them causes bugs like a cinematic stun accidentally zeroing gravity.

The **follow camera** targets a position behind/above the character, smoothed toward that target via **exponential decay** (`t = 1 - exp(-smoothFactor*deltaTime)`) rather than naive per-frame lerp, which is frame-rate-dependent and inconsistent across hardware. **Camera collision avoidance** casts from the character pivot to the desired camera position and pulls the camera inward on a hit, easing back out once clear. **Root motion** (movement extracted from an animation's root bone) gives naturally matched footsteps at the cost of programmer/animator coordination; **scripted motion** (code-driven velocity, animation purely cosmetic) is simpler and more flexible. Most shipped games hybridize: root motion for walk/run cycles, scripted for jumping, falling, and physics response.

**Prove it:** Build a grounded third-person character controller that walks, handles slopes and steps, jumps under gravity, and is tracked by a smoothed follow camera — and justify your choice of a kinematic controller versus rigidbody physics.

---

## Level 10 · [Master] Composing and Shipping a 3D Level

**Capability:** Take a level from greybox blockout through lighting, culling, LOD, and batching to a playable build meeting a stated frame-time budget — and defend every significant choice with profiler data.

**Concept cluster:** scene composition and spatial layout, greybox/blockout, organizing the scene graph at scale, lighting strategy (baked vs. real-time, probes), performance budgeting, draw calls and batching/instancing, LOD, frustum and occlusion culling, level streaming, navmeshes and pathfinding, profiling to find the real bottleneck, cross-engine tradeoffs.

**Teaching**

A level is where every prior level converges: L1's spatial intuition informs layout, L4's hierarchy organizes the scene graph, L7's camera math determines what's seen, L8's assets supply the visual language, and L9's controller is what actually navigates the space.

Start with a **greybox / blockout** — untextured primitive geometry (cubes, ramps, cylinders) that establishes layout, sightlines, scale, and gameplay flow *before* final art. This matters because moving geometry after final art, baked lightmaps, and navmeshes exist is expensive; iterating on blockout is cheap. A blockout is done only once it's genuinely fun to walk through.

At scale, organize the **scene graph** deliberately: group objects by type (static geometry / dynamic objects / lights) so culling and batching rules apply per-group; mark anything that never moves as **static** to unlock baked lighting, static batching, and precomputed occlusion (marking everything dynamic "to be safe" is a classic beginner performance mistake); use modular, reusable pieces (wall tiles, corner caps) so identical meshes with a shared material can batch or instance regardless of repeat count.

**Lighting strategy** is the central tradeoff of this level. **Baked global illumination** traces indirect bounces offline into lightmaps — essentially free at runtime, but frozen (can't respond to a door opening) and requires a dedicated non-overlapping UV2 channel and bake-time iteration cost. **Real-time lighting** responds to every change but costs real per-frame time — a single shadow-casting light can cost 1-3ms alone. Most shipped games hybridize: one or two real-time shadow-casting lights (the dominant sun/moon), everything else baked or unshadowed, with **light probes** feeding baked indirect lighting to dynamic objects that can't sample lightmaps, and **reflection probes** supplying local specular reflections.

Before profiling anything, **set a frame-time budget** — for 60fps you have 16.67ms total, typically ~8-10ms allotted to rendering — and write down concrete numbers for draw calls, on-screen triangle count, shadow passes, and memory. These are commitments to evaluate every subsequent choice against, not universal truths.

**Draw calls** (each a CPU→GPU "render this mesh with this material" command) have per-call overhead. **Static batching** merges multiple static same-material meshes into one draw call at load time, at the cost of one full geometry copy per instance in memory. **GPU instancing** sends a mesh once plus an array of per-instance transforms — one draw call regardless of instance count, and only one copy of the geometry — the right tool for many repeats of the same mesh (trees, barrels, soldiers).

**LOD (level of detail)** substitutes progressively simpler meshes as screen-space size shrinks with distance, triggered by pixel coverage rather than raw distance; at extreme range, **imposter/billboard LODs** (flat pre-rendered quads) replace full geometry entirely. **Frustum culling** (skip anything outside the camera's view pyramid) is automatic in every serious engine; **occlusion culling** (skip anything hidden behind opaque geometry even if inside the frustum) requires either precomputed visibility sets (static scenes only) or GPU-driven hierarchical-Z-buffer techniques (handles dynamic scenes, one-frame lag). **Level streaming** divides a large world into sublevels that load/unload by player proximity, keeping memory bounded — but retrofit it late and you're redoing scene structure and lighting bakes per sublevel, so decide early if a level needs it.

**Navigation meshes (navmeshes)** — a simplified walkable-surface polygon graph generated by voxelizing scene geometry — let NPCs pathfind (typically via A*) where the player's physics-based controller can't apply. Match navmesh **agent radius/height/max slope/step height** to your actual NPC capsule and controller parameters, or agents will path through walls or attempt unclimbable terrain. **Off-mesh links** manually encode traversal the baker can't infer (jumps, ladders, teleports).

Never optimize by guessing. **Profile on target hardware**, distinguish **CPU-bound** (GPU idle, waiting on the CPU) from **GPU-bound** (CPU idle, waiting on the GPU) — the fix for one does nothing for the other — identify the single most expensive pass or hot path, fix only that, remeasure, and repeat. This discipline — state a budget, measure, attribute cost correctly, fix the actual bottleneck — is what separates senior engineering judgment from cargo-culting every optimization technique you've heard of onto every object in the scene, whether or not the profiler says it matters.

**Prove it:** Blockout, light, populate, and optimize a small playable level to a stated frame-time budget — making and defending choices about baked vs. real-time lighting, culling, LOD, and batching, and profiling to prove you actually hit the target.

---

## Glossary

**Albedo map** — Base color texture, no baked lighting, stored sRGB.
**Ambient lighting** — Constant directionless fill light approximating bounced light.
**Ambient occlusion (AO) map** — Grayscale map of how occluded each surface point is from ambient light; multiplied only against ambient, not direct light.
**Aspect ratio** — Viewport width/height; prevents stretching in the projection matrix.
**Axis** — One of the three perpendicular reference directions (x/y/z).
**Axis-angle** — A rotation as a unit axis plus an angle; the model quaternions compactly encode.
**Baked lighting** — Precomputed lighting stored in lightmaps; free at runtime, static.
**Basis vectors** — The vectors (right/up/forward) defining a coordinate frame's orientation.
**Batching (static)** — Merging multiple non-moving same-material meshes into one draw call.
**Blockout / greybox** — Placeholder geometry establishing layout before final art.
**Capsule collider** — Cylinder-with-hemisphere-caps shape; standard for character controllers.
**Cartesian coordinate system** — Position measured along fixed perpendicular axes from an origin.
**Character controller** — Component moving a character via explicit collision handling, not full physics simulation.
**Clip planes (near/far)** — Bounds of the frustum along depth; ratio between them drives depth precision.
**Clip space** — Coordinate space after projection, before the perspective divide.
**Collision response** — How overlapping colliders are resolved (stop, slide, bounce).
**Color space (sRGB vs. linear)** — sRGB for display/color textures; linear for lighting math and data textures.
**Coyote time** — Grace period after walking off an edge where jump still registers.
**Cross product** — Produces a vector perpendicular to two inputs; direction via right-hand rule; magnitude = parallelogram area.
**Culling (frustum/occlusion)** — Skipping objects outside the view volume, or hidden behind opaque geometry.
**deltaTime** — Elapsed seconds since the last frame; multiplying by it makes motion frame-rate-independent.
**Depth buffer (z-buffer)** — Per-pixel closest-fragment depth store enabling hidden-surface removal.
**Direction vector** — A vector interpreted as heading, not location.
**Displacement (B−A)** — The vector from A to B.
**Dot product** — `|A||B|cos(θ)`; sign and magnitude reveal alignment; used for facing tests and projection.
**Draw call** — A CPU command to render a batch of geometry with a material.
**Euler angles** — Yaw/pitch/roll rotation representation; simple but order-dependent and gimbal-lock-prone.
**FBX** — Autodesk 3D interchange format; common but unspecified, fragile on scale/axis/materials.
**Field of view (FOV)** — Angle of the camera's visible cone.
**Forward axis / vector** — The convention-dependent "facing" direction (Unity +Z, Unreal +X, Godot -Z).
**Frustum** — The truncated pyramid of visible space bounded by near/far/side planes.
**Gimbal lock** — Loss of a rotational degree of freedom when two Euler axes align.
**glTF 2.0** — Modern, PBR-native, Y-up right-handed meters 3D interchange format; most reliable import path.
**Gram-Schmidt orthogonalization** — Re-deriving basis vectors via cross products to enforce true perpendicularity.
**Gravity** — Downward acceleration accumulated into vertical velocity each frame.
**Grounded state** — Boolean flag controlling gravity, jump, and animation.
**Homogeneous coordinates** — (x,y,z,w) representation letting affine transforms be linear matrix ops; w=1 point, w=0 direction.
**Identity matrix** — The "do nothing" transform matrix.
**Index buffer** — GPU buffer of vertex indices, avoiding duplicate vertex storage.
**Kinematic character controller** — Code-driven movement using collision queries, not physics forces.
**Left/right-handed coordinate system** — Determined by which hand's curl-rule gives the correct cross-product direction.
**Level of detail (LOD)** — Swapping simpler meshes/textures at distance.
**Level streaming** — Loading/unloading world sections by player proximity.
**Local space** — Coordinates relative to an object's parent.
**Look-at / look-rotation** — Orienting an object's forward axis toward a target.
**Magnitude** — Vector length, `sqrt(x²+y²+z²)`.
**Material** — Shader parameters + texture references describing surface appearance.
**Matrix** — Rectangular number array; 4×4 is the standard 3D transform container.
**Mesh** — Vertices connected into triangles; pure shape, no material.
**Metallic map** — 0=dielectric, 1=metal PBR texture.
**Model/world matrix** — Local-to-world transform matrix.
**Move-and-slide** — Character movement that slides along collision surfaces instead of stopping.
**MVP** — Model-View-Projection combined transform to clip space.
**Navigation mesh (navmesh)** — Walkable-surface polygon graph for pathfinding.
**NDC** — Normalized device coordinates, post-perspective-divide, roughly [-1,1].
**Non-commutativity** — Order-dependence of matrix/quaternion multiplication.
**Normal map** — Tangent-space texture encoding fine surface detail; stored linear.
**Normalization** — Dividing a vector by its magnitude to get a unit vector.
**OBJ** — Plain-text geometry format; no animation, no standardized PBR.
**Occlusion culling** — Skipping objects hidden behind opaque geometry.
**Origin** — The (0,0,0) reference point.
**Orthographic projection** — No depth-based scaling; equal size regardless of distance.
**Orthonormal basis** — Three mutually perpendicular unit vectors defining a frame.
**Parent-child hierarchy** — Scene-graph relationship where child transforms are relative to parent.
**PBR** — Physically-based rendering material model (albedo/metallic/roughness/normal/AO).
**Perspective divide** — Dividing clip-space x/y/z by w; causes distant objects to shrink.
**Perspective projection** — Depth-based scaling simulating real vision.
**Pivot** — An object's local origin; center of rotation and scale.
**Point / point light** — A location in space / an omnidirectional light source.
**Position vector** — A vector interpreted as a location.
**Profiling** — Measuring actual CPU/GPU time to find real bottlenecks before optimizing.
**Projection matrix** — Transforms view space into clip space.
**Quaternion** — Four-component gimbal-lock-immune rotation representation.
**Right-hand rule** — Mnemonic for cross-product direction and right-handed systems.
**Rigidbody** — Physics-simulated object driven by forces/torques/collisions.
**Root motion** — Character movement driven by animation data rather than code.
**Rotation matrix** — Orthonormal matrix whose columns are rotated basis vectors.
**Roughness map** — 0=mirror, 1=fully diffuse PBR texture.
**Scalar** — A single number, used to scale a vector.
**Scale** — Transform component enlarging/shrinking along axes; shear risk when non-uniform + rotated.
**Scene graph** — Tree of parent-child transform relationships.
**Shader** — GPU program computing per-vertex or per-fragment output.
**Shadow map** — Depth render from a light's perspective, used to test fragment shadowing.
**Slerp** — Spherical linear interpolation; smooth constant-speed rotation blending.
**Slope limit / step offset** — Max walkable angle / max auto-steppable obstacle height.
**Space** — A specific coordinate frame (local, world, view, clip, screen).
**Spot light** — Cone-restricted point light.
**Surface normal** — Unit vector perpendicular to a surface, used in lighting.
**Tangent** — Vertex attribute defining tangent space for normal mapping.
**Texture / texture mapping** — 2D image sampled by a shader via UV coordinates.
**Transform** — TRS (translation/rotation/scale) describing an object's placement.
**Translation** — The positional component of a transform.
**TRS order** — Scale, then rotate, then translate.
**Unit vector** — A vector of magnitude exactly 1.
**Up axis** — The convention-dependent "skyward" axis (Y-up vs. Z-up).
**UV coordinates / unwrapping** — 2D texture-mapping coordinates and the process of flattening a mesh's surface onto them.
**Vector** — An ordered (x,y,z) tuple representing position or direction.
**Velocity** — Direction × speed.
**Vertex** — A mesh corner point carrying position, normal, UV, tangent, and optional color.
**View frustum** — See Frustum.
**View matrix** — World-to-camera-space transform; inverse of the camera's world matrix.
**Viewport** — The screen rectangle NDC maps onto.
**w component** — Fourth homogeneous coordinate; 1 for points, 0 for directions.
**World space** — The scene's single fixed coordinate frame.
**Yaw / Pitch / Roll** — Euler rotation components around vertical / lateral / forward axes.
**Z-fighting** — Flickering between near-coplanar surfaces due to insufficient depth-buffer precision.
**Zero vector** — (0,0,0); cannot be normalized.
