# 3D Game Development — Math, Transforms, and Worlds in Space
## The CONCEPTS Ladder

This ladder maps the terrain from zero to mastery across the core math and spatial reasoning that underpins every 3D game engine. Each rung names an idea cluster, pairs it with a proof artifact — the "handle" — that makes the concept concrete and verifiable, and points to the matching lesson. The rungs build on each other strictly: vocabulary from rung 1 is used in rung 2's prose, the products from rung 3 drive rung 4's transforms, and so on. You cannot skip rungs without gaps that will show up as bugs, confusion, or cargo-culted code later.

---

## Rung 1 · [Beginner] Coordinate Systems and Spatial Intuition

**Concept cluster:** 3D Cartesian space, x/y/z axes, origin, left-handed vs right-handed coordinate systems, up-axis conventions (Y-up vs Z-up), forward-axis conventions, units and scale, points vs the empty space around them, the right-hand rule.

Every 3D engine operates inside an agreed-upon coordinate system — a set of three mutually perpendicular axes meeting at an origin point. Which direction each axis points, and whether the axes form a right-handed or left-handed system, is an engine-level convention that varies: Unity uses a left-handed, Y-up system where +Z is forward; Unreal uses a left-handed, Z-up system where +X is forward; Godot 4 uses a right-handed, Y-up system where -Z is forward. Getting this wrong is the single most common reason assets import with a 90-degree tilt or a mirror flip, and it is also why the same mouse-look code produces inverted results in different engines.

Beyond handedness, you need a feel for units and scale. A unit in Unity is conventionally one metre; Unreal's unit is one centimetre. A character capsule that is 1.8 units tall in Unity should be 180 units tall in Unreal — and importing an FBX without a scale correction can leave characters the size of ants or skyscrapers. Building this spatial intuition — knowing roughly where a point at (3, 1.8, −5) sits relative to the origin — is the perceptual foundation the rest of the ladder rests on. See **L1**.

**Handle:** Sketch and label the coordinate axes for Unity, Unreal, and Godot, state each engine's handedness, up-axis, forward-axis, and base unit, and locate a given (x, y, z) point relative to the origin.

---

## Rung 2 · [Beginner] Vectors as Positions and Directions

**Concept cluster:** vector as an ordered triple, position vectors vs direction vectors, vector addition and subtraction, scalar multiplication, magnitude/length, the zero vector, unit vectors, normalization, displacement (B minus A is the direction from A to B), velocity as direction times speed.

A vector is simply an ordered triple of numbers — (x, y, z) — but it plays two distinct roles depending on context. As a position vector it locates a point in the coordinate space from rung 1. As a direction vector it encodes an orientation and, optionally, a magnitude (speed, force, extent). The same arithmetic operations work in both contexts: subtracting two position vectors gives you the displacement from one to the other; multiplying a direction vector by a scalar scales its magnitude. Normalizing a vector (dividing each component by its length) strips the magnitude and leaves a pure direction of length 1 — a unit vector — which is the form most rotation and facing calculations expect.

The single most important applied formula at this rung is `position += direction * speed * deltaTime`, which moves an object each frame in a direction at a constant speed regardless of frame rate. Unpacking this line — understanding that direction is a unit vector, that speed is a scalar, that deltaTime is the elapsed seconds since the last frame, and that the addition is component-wise — prepares you to read and write almost any movement code in any engine. See **L2**.

**Handle:** Given two points, compute by hand the vector from one to the other, its length, and its normalized direction, then narrate in plain English what `position += direction * speed * deltaTime` does each frame.

---

## Rung 3 · [Novice] Dot, Cross, and the Geometry of Vectors

**Concept cluster:** dot product and its link to cosine and angle, sign of the dot product (in front vs behind, facing tests, field-of-view cones), projection of one vector onto another, cross product and perpendicularity, right-hand rule for cross-product direction, surface normals, computing a normal from three points, the right/up/forward orthonormal basis.

The dot product of two vectors A and B equals |A||B|cos(θ), where θ is the angle between them. In practice you usually work with normalized vectors so the magnitudes drop out and the dot product equals cos(θ) directly. This makes the sign alone useful: a positive dot product means the vectors point in roughly the same hemisphere (the target is in front of you), zero means they are perpendicular, and negative means they point away from each other (behind you). Comparing the dot product against cos(halfFOV) lets you test whether a target is inside a view cone without any trigonometry at runtime — a pattern used in every AI visibility check and spotlight calculation.

The cross product takes two non-parallel vectors and produces a third vector perpendicular to both, with direction given by the right-hand rule. Its most important uses in 3D game development are computing surface normals — the perpendicular to a triangle that tells lighting which way the surface faces — and building the right/up/forward orthonormal basis that is central to cameras, character orientation, and custom coordinate frames. Understanding both products is what turns rung 2's raw number-triples into geometric reasoning. See **L3**.

**Handle:** Use a dot product to decide whether a target is in front of the player and inside a view cone, and use a cross product to build a vector perpendicular to two others (a surface normal).

---

## Rung 4 · [Novice] Transforms and Local-vs-World Space

**Concept cluster:** transform as translation + rotation + scale (TRS), the Transform component, position/rotation/scale properties, local space vs world space, parent-child hierarchy, the scene graph / transform hierarchy, converting a point between spaces, pivots and origins, why scale-then-rotate-then-translate order matters, an object's own forward/right/up basis vectors.

Every object in a 3D scene carries a transform that encodes three things: where it is (translation), which way it faces (rotation), and how big it is (scale). These three operations are always applied in a specific order — scale first, then rotate, then translate (TRS) — because the order is not commutative: scaling a rotated object produces a different result than rotating a scaled object. Applying them in the wrong order is a common source of shear distortion.

The critical insight at this rung is the difference between local space and world space. An object's local space is defined relative to its own origin and orientation; world space is the shared coordinate system of the entire scene. When you nest a 'hand' object under an 'arm' object in the scene hierarchy, the hand's local transform describes where it is relative to the arm — so when the arm rotates, the hand moves with it automatically. This is the scene graph, and it is the organizing structure of every major 3D engine. Converting a point from local to world space (and back) is a routine operation that every engine exposes, and understanding it removes the mystery from tool-relative calculations, weapon spawn offsets, and camera attachment. See **L4**.

**Handle:** Parent a 'hand' object under a moving, rotating 'arm', predict the hand's world position when the parent turns, and convert a point from local space to world space and back in an engine of your choice.

---

## Rung 5 · [Intermediate] Matrices and Composing Transforms

**Concept cluster:** matrix as a packaged linear transform, the 4x4 transformation matrix, homogeneous coordinates and the w component, columns as transformed basis vectors plus translation, matrix-vector multiply, matrix multiplication as composition, non-commutativity (order matters), the model/world matrix, the inverse matrix as undo, identity matrix, row-major vs column-major and pre- vs post-multiply conventions.

A 4×4 matrix is a compact way to represent any combination of translation, rotation, and scale as a single mathematical object. The trick that makes translation fit into a linear matrix (which would normally only handle rotation and scale) is homogeneous coordinates: points are represented as (x, y, z, 1) and directions as (x, y, z, 0), adding a fourth component w. With this extension, the four columns of the matrix encode where the x-axis, y-axis, and z-axis of the local frame land in world space, plus the translation offset — the entire TRS transform in one structure.

Multiplying two matrices composes their transforms: `Parent * Child` produces a matrix that first applies the child's local transform and then the parent's — this is how the scene graph hierarchy from rung 4 is actually computed at runtime. Matrix multiplication is not commutative, so `A * B ≠ B * A` in general, which is why the MVP ordering (Model, View, Projection — covered on rung 7) must be precise. Confusingly, DirectX and OpenGL use opposite row/column conventions, and some engines pre-multiply (v * M) while others post-multiply (M * v) — the math is equivalent but the convention must be consistent throughout a codebase. See **L5**.

**Handle:** Explain how a single 4x4 matrix encodes an object's full TRS, how multiplying parent-by-child matrices produces world placement, and identify why `M * v` differs from `v * M` across different engines and graphics APIs.

---

## Rung 6 · [Intermediate] Rotations and Quaternions

**Concept cluster:** Euler angles (yaw/pitch/roll) and their intuition, gimbal lock, rotation-order dependence, axis-angle representation, quaternions as a four-component rotation, why quaternions avoid gimbal lock, unit/normalized quaternions, composing rotations by quaternion multiplication, slerp for smooth interpolation, look-rotation toward a target, when to use Euler in tooling vs quaternions at runtime.

Euler angles — yaw, pitch, and roll — are the most human-readable way to specify a rotation, and every engine exposes them in the inspector for exactly that reason. But they carry a hidden danger: gimbal lock. When two of the three rotation axes align, the system loses a degree of freedom, causing sudden snapping or locked rotation during interpolation or when all three angles are applied programmatically. The problem is structural and cannot be fixed by changing the numbers; it is a consequence of representing 3D orientation as three sequential single-axis rotations.

Quaternions solve this by representing rotation as a unit four-vector (x, y, z, w) encoding an axis-angle rotation in a numerically stable form. Two quaternions can be composed by multiplication (again, order matters), and spherical linear interpolation (slerp) between two quaternions produces the shortest smooth arc rotation without artifacts. In practice: use Euler angles in the editor and for authoring data, convert to quaternions at runtime, and never directly lerp or add Euler angles to animate rotation. The `LookRotation` function — available in Unity, Godot, and equivalents in Unreal — computes the quaternion that rotates an object to face a target direction and is the building block of camera tracking, enemy facing, and projectile orientation. See **L6**.

**Handle:** Build a smooth turn-to-face-the-target behavior using look-rotation plus slerp, and explain to a teammate why directly assigning Euler angles caused their object to hit gimbal lock.

---

## Rung 7 · [Advanced] Cameras and Projection

**Concept cluster:** the camera as an inverse transform (view matrix), building a view from eye/look-at/up, perspective vs orthographic projection, field of view, aspect ratio, near and far clip planes, the view frustum, clip space and normalized device coordinates (NDC), the perspective divide, viewport/screen mapping, depth precision and z-fighting, the full model-view-projection (MVP) chain.

The camera is not a special object in the math — it is an ordinary transform whose inverse is used as the view matrix. The view matrix transforms the world so the camera sits at the origin looking down the -Z axis (in OpenGL convention) or +Z (in DirectX); every object in the scene is effectively repositioned relative to the camera before projection. The `LookAt` construction — given an eye position, a target point, and a world-up vector — produces this view matrix from intuitive parameters.

Projection then maps the 3D scene onto a 2D rectangle. Perspective projection shrinks distant objects (via the perspective divide: x and y are divided by the camera-space z), producing the realistic foreshortening a human eye expects. Orthographic projection uses no such divide, keeping all objects the same size regardless of depth — the right choice for 2D-style games, UI rendering, and top-down strategy views. The frustum — the truncated pyramid of visible space bounded by the near plane, far plane, and four side planes — determines what is drawn; fragments outside it are clipped. Depth precision within the frustum is non-linear and skewed toward the near plane, so placing the near clip plane too close and the far plane too far apart causes z-fighting (two surfaces at similar depths flickering). The full chain for every vertex is: local space → (model matrix) → world space → (view matrix) → camera space → (projection matrix) → clip space → (perspective divide) → NDC → (viewport transform) → screen pixels. See **L7**.

**Handle:** Trace a single vertex from local space all the way to a screen pixel through model → view → projection → NDC → viewport, and choose and justify perspective vs orthographic plus FOV and clip-plane settings for a specific game.

---

## Rung 8 · [Advanced] Meshes, Materials, Textures, Lighting, and Importing Assets

**Concept cluster:** mesh as vertices/edges/triangles, vertex attributes (position, normal, UV, tangent, vertex color), index buffers, UV unwrapping and texture mapping, materials and shaders, the PBR workflow (albedo/metallic/roughness/normal/AO maps), texture types and sRGB vs linear color, light types (directional/point/spot/area), ambient and image-based lighting, real-time vs baked lighting and shadow maps, importing models (glTF/FBX/OBJ) and scale/orientation/pivot/unit pitfalls.

A mesh is a collection of triangles defined by vertices. Each vertex carries attributes beyond just position: a surface normal (used for lighting), UV coordinates (a 2D mapping into a texture), a tangent vector (used for normal-map shading), and optionally vertex colors. An index buffer allows vertices to be reused across adjacent triangles, keeping GPU memory compact. UV unwrapping is the process of flattening the 3D surface onto a 2D texture atlas so paint applied in 2D appears correctly in 3D.

The physically-based rendering (PBR) workflow, standard across Unreal, Unity HDRP/URP, Godot 4, and most real-time engines, describes surface appearance with a small set of maps: albedo (base color, in sRGB), metallic (0 = dielectric, 1 = metal), roughness (0 = mirror, 1 = fully diffuse), normal (a tangent-space normal map, always in linear color), and ambient occlusion (AO). A critical and frequently broken detail is color space: albedo and emission textures should be imported as sRGB; normal, roughness, metallic, and AO maps must be imported as linear, or the shading will be visibly wrong. Lighting combines light type (directional for sun/moon, point for bulbs, spot for torches, area for windows) with ambient and image-based lighting (IBL) from an environment HDR. Real-time shadows come from shadow maps — depth renders from the light's perspective — while baked global illumination pre-computes indirect light bounces into lightmaps for static geometry. Importing glTF 2.0 is the most reliable cross-tool path today; FBX is common but carries a history of scale (1 vs 100), axis-flip, and pivot-offset issues that must be checked on every import. See **L8**.

**Handle:** Import a textured model into an engine with correct scale and orientation, hook up a PBR material from its albedo/normal/metallic-roughness maps, and light it with a directional key light plus ambient so it reads as a believable solid object.

---

## Rung 9 · [Expert] Character Controllers and Moving Through the World

**Concept cluster:** sampling input and mapping it to motion, frame-rate-independent movement with deltaTime, kinematic character controller vs rigidbody/physics-driven movement, capsule colliders and collision response, ground detection and grounded state, gravity and jumping, slope limits and step offset, move-and-slide, separating intended velocity from resolved motion, first/third-person camera-follow rigs, root motion vs scripted motion.

Putting a controllable character into the world requires bridging two concerns that are easy to conflate: the intended motion (what the player asked for) and the resolved motion (what the physics or collision system allows after accounting for the environment). The simplest reliable architecture is a kinematic character controller — a capsule collider with an engine-provided `MoveAndSlide` or `Move` method that handles collision response without applying physics forces to the character. This gives you precise, predictable movement that does not jitter against walls or launch the character off slopes because of accumulated physics torque.

Frame-rate independence is non-negotiable: every velocity or displacement applied per-frame must be multiplied by `deltaTime` (elapsed seconds). Gravity accumulates as a velocity component over frames (`verticalVelocity -= gravity * deltaTime`) and is zeroed when the controller detects ground contact. Jump is simply a positive impulse to `verticalVelocity`. Slopes are handled by the controller's slope-limit and step-offset parameters — angles below the limit are walkable, above it the character slides. The camera-follow rig tracks the character's position with a small lag (lerp on position, slerp on orientation) to feel smooth. The choice between a kinematic controller and a full physics rigidbody is a deliberate architectural decision: rigidbodies give you free realistic response to forces and collisions (good for vehicles, ragdolls) but sacrifice precision and predictability (bad for a hero character that must reliably land on a one-tile platform). See **L9**.

**Handle:** Build a grounded third-person character controller that walks, handles slopes and steps, jumps under gravity, and is tracked by a smoothed follow camera — and justify your choice of a kinematic controller versus rigidbody physics.

---

## Rung 10 · [Master] Composing and Shipping a 3D Level

**Concept cluster:** scene composition and spatial layout, greybox/blockout, organizing the scene graph at scale, lighting strategy (baked global illumination vs real-time, light and reflection probes), performance budgeting, draw calls and batching/instancing, level of detail (LOD), frustum and occlusion culling, level streaming, navigation meshes and pathfinding, profiling to find the real bottleneck, cross-engine tradeoffs and choosing the right technique.

A level is where every prior rung converges: the spatial intuition from rung 1 informs layout; the transform hierarchy from rung 4 organizes the scene graph; the camera math from rung 7 determines what the player sees; the assets from rung 8 supply the visual language; and the character controller from rung 9 is what actually navigates the space. The process starts with a greybox (blockout) — simple placeholder geometry that establishes spatial relationships, sightlines, and gameplay flow before any final art is placed. This separates layout decisions from art decisions, which is important because moving geometry after lightmaps have been baked is expensive.

Performance at this rung is about budget, not guessing. A target frame time (e.g., 16.6 ms for 60 fps) is the budget; the profiler tells you where time is actually going. Common culprits: too many draw calls (mitigated by GPU instancing for repeated meshes and static batching for non-moving geometry), overdraw (many layers of transparent geometry), shadow map resolution and cascade count, and real-time lighting on geometry that could be baked. LOD systems swap high-resolution meshes for low-resolution versions at distance, reducing vertex processing. Occlusion culling (manually placed or auto-generated) skips rendering geometry hidden behind walls. For open worlds, level streaming loads and unloads scene sections as the player moves, keeping memory flat. Navigation meshes (navmeshes) baked over walkable geometry give pathfinding agents a graph to traverse. The staff-level judgment here is choosing which technique to apply and being able to defend that choice with profiler data — not applying every optimization blindly, but knowing which lever moves which needle. See **L10**.

**Handle:** Blockout, light, populate, and optimize a small playable level to a stated frame-time budget — making and defending choices about baked vs real-time lighting, culling, LOD, and batching, and profiling to prove you actually hit the target.
