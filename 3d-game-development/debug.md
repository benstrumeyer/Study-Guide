# 3D Game Development: Debugging at Staff Level

> In this domain the program almost never crashes — it renders the *wrong thing*, silently. Staff-level debugging here is the discipline of turning "it looks wrong" into a specific stage of the pipeline, one bisection at a time, without staring at the symptom and guessing.

The defining feature of 3D bugs is that they don't throw. A wrong matrix, a flipped normal, a mis-ordered rotation, a texture in the wrong color space — the code runs cleanly and produces a plausible, wrong image. There is no stack trace pointing at line 42. So the entire game is **localization**: taking a visual symptom and narrowing it to one link in a long chain — CPU logic → transform → view/projection → rasterization → shading → the final pixel — where the fault lives. A staff engineer doesn't debug 3D by reading code harder. They debug it by making the pipeline confess which stage lied.

## How this layer fails

The characteristic failure modes of 3D game development, specific to this domain:

- **Convention mismatches.** Handedness (left vs right), up-axis (Y-up vs Z-up), forward-axis, base unit (metre vs centimetre), row-major vs column-major matrices, pre- vs post-multiply. Two systems that each work perfectly produce garbage at their seam. Symptom: 90° tilts, mirror flips, ant-or-skyscraper scale, inverted mouse-look. This is the [L1](./lessons/L01-coordinate-systems-and-spatial-intuition.md)/[L5](./lessons/L05-matrices-and-composing-transforms.md) tax and it's the single most common source of import and cross-engine pain.
- **Order-of-operations errors.** Matrix multiplication and rotation composition are not commutative. Scale-then-rotate-then-translate in the wrong order shears the object; multiplying MVP in the wrong order sends vertices to nowhere; composing quaternions backwards rotates in the wrong frame. The math is *right*, the sequence is wrong, and the result is silently broken.
- **Orientation and normal bugs.** Flipped winding order makes triangles vanish to backface culling; inverted normals make surfaces light as if lit from behind; a look-rotation built on the wrong up-vector rolls the camera. All from L3's cross-product geometry going one sign the wrong way.
- **Gimbal lock and rotation-representation bugs.** Driving rotation with Euler angles hits gimbal lock — sudden snapping when two axes align — or animates by lerping Euler values and tumbles through garbage orientations. The [L6](./lessons/L06-rotations-and-quaternions.md) failure: right idea, wrong representation at runtime.
- **Camera and projection bugs.** Near plane too close and far plane too far crush depth precision into z-fighting (flickering coplanar surfaces); wrong FOV or aspect ratio stretches everything; a view matrix that isn't the true inverse of the camera transform puts the whole world in the wrong place. Pure [L7](./lessons/L07-cameras-and-projection.md).
- **Color-space and material bugs.** A normal or roughness map imported as sRGB instead of linear, or albedo imported as linear instead of sRGB — lighting is subtly, persistently wrong and everyone blames the shader. From [L8](./lessons/L08-meshes-materials-textures-lighting-and-importing-assets.md).
- **Frame-rate dependence.** Motion, gravity, or rotation applied per-frame without multiplying by `deltaTime`. It "works" on the developer's machine and runs at double speed on a faster one. The [L9](./lessons/L09-character-controllers-and-moving-through-the-world.md) trap.
- **Performance failures.** Not wrongness but slowness: draw-call floods, overdraw, real-time lighting that should be baked, missing culling or LOD. The image is correct; the frame time isn't. [L10](./lessons/L10-composing-and-shipping-a-3d-level.md).

## The triage sequence

The first fifteen minutes decide whether you solve this in an hour or a day. The order is not arbitrary — each step is chosen to cut the largest, cheapest slice off the search space first.

1. **Reproduce it deterministically and name the symptom precisely.** "Invisible" vs "wrong place" vs "wrong orientation" vs "wrong shading" vs "wrong timing" are five completely different investigations. Force the exact repro (specific object, specific angle, specific frame) before touching anything — a bug you can't summon on command you can't verify you fixed.

2. **Split logic-side from GPU-side with one debug-draw.** Draw the object's world position and basis axes. If the gizmo is in the *right* place facing the *right* way, your CPU logic and transforms are correct and the fault is downstream in the render pipeline — skip straight to a frame capture. If the gizmo is *already wrong*, the fault is upstream in your transforms/hierarchy and the GPU is innocent. This single check halves the entire problem in thirty seconds, which is why it comes before anything expensive.

3. **Follow the branch the split pointed to.**
   - *Gizmo wrong (upstream):* open the inspector for raw TRS, the hierarchy view for parenting, and check convention/order — is this a handedness mismatch, a wrong multiply order, a local-vs-world confusion?
   - *Gizmo right, pixels wrong (downstream):* capture a frame and walk the pipeline — was the draw issued, did the MVP land the vertices in NDC, did they survive culling, did they pass depth, did the shader sample the right texture.

4. **If it's slowness, not wrongness, go to the profiler and read CPU-vs-GPU-bound before touching code.** Never optimize on a hunch; the two bounds have opposite fixes and guessing wastes the day.

The *why* of this order: step 1 stops you from fixing the wrong bug, step 2 is the cheapest possible bisection of a very long pipeline, and step 3 only runs the expensive tools (frame capture) on the half that step 2 proved guilty.

## Localizing the fault

Every hard 3D bug yields to bisection — the art is knowing where the cuts are.

- **Cut the pipeline in half at NDC.** The render pipeline is a chain, and its natural midpoint is the vertex-after-transform. Inspect the transformed vertex positions in a frame capture: inside the [−1, 1] device range means the transform math is fine and the bug is in rasterization/shading (the second half); outside it means the bug is in the MVP/matrix stage (the first half). One measurement, half the pipeline eliminated.

- **Bisect the transform stack by flattening the hierarchy.** When world placement is wrong under nested parents, un-parent the object to the scene root. If it's now correct, the bug is in the parent chain composition (an ancestor's transform or multiply order); if it's still wrong, the bug is in the object's own local transform. Re-parent one level at a time to find the exact link where placement goes bad.

- **Bisect conventions by substituting a known-good asset.** Drop your reference cube of known size and orientation into the same import path / same code path. If the cube comes through correct and your asset doesn't, the fault is in the *asset* (its export scale, axis, pivot); if the cube is *also* wrong, the fault is in your *code or import settings*. This separates "bad data" from "bad pipeline" cleanly.

- **Bisect rotation bugs by freezing degrees of freedom.** For a tumbling or snapping rotation, lock two of the three axes and drive only one. If a single axis is clean but combinations break, you've confirmed gimbal lock or a composition-order bug rather than a bad input value.

- **Bisect performance by halving the scene.** When the profiler says GPU-bound but not why, disable half the objects, or half the lights, or drop shadow resolution, and watch the frame time. Binary-search the scene down to the specific system (that one real-time light, that overdrawn particle system) carrying the cost, instead of optimizing everything uniformly.

## The hard bugs

The classic nightmares of this domain and how a staff engineer corners each.

**Z-fighting (the flicker that comes and goes).** Two surfaces at nearly identical depth flicker as the camera moves, because depth-buffer precision is non-linear and skewed toward the near plane — so two coplanar walls that resolve fine up close fight at distance. Juniors chase it as a material bug. A staff engineer recognizes it instantly as a *depth-precision* problem and attacks the frustum: push the near clip plane out (the biggest lever, since precision collapses near the camera), pull the far plane in, and eliminate genuinely coplanar geometry. The tell is that it's *view-dependent* — it changes with camera distance and angle, which no material bug does.

**Gimbal lock and the tumbling interpolation.** An object rotates smoothly, then near a certain orientation snaps or loses an axis, or an animated turn corkscrews through wrong poses. It's a heisenbug in the sense that it only manifests at specific angle combinations, so it hides in testing. The staff move is to stop debugging the *numbers* and change the *representation*: Euler angles at runtime are the disease. Author in Euler if you must, but convert to quaternions for all runtime composition and interpolation, and use slerp — never lerp or add Euler angles — for smooth turns. Cornering it means recognizing that no value tweak can fix a structural flaw in the representation.

**The convention-seam bug (works in engine A, wrong in engine B).** Identical math and assets produce a mirrored or tilted result across engines, or across the DirectX/OpenGL boundary, because of a handedness, up-axis, or matrix-convention mismatch at the seam. This is maddening because *each side is internally correct*. A staff engineer corners it by making the convention explicit and testing it in isolation: run a single known vector (say, "forward") through the suspect transform and check which way it comes out, rather than reasoning about the whole scene. The seam always shows up in the sign of one component.

**The frame-rate-dependent heisenbug.** Movement, gravity, or a timer behaves correctly on the dev machine and wrongly elsewhere — twice as fast, or jittery, or a jump that reaches different heights on different hardware. It vanishes exactly when you attach a profiler that changes the frame rate, which is what makes it a heisenbug. The staff engineer's reflex is to grep every per-frame update for a missing `deltaTime` *before* theorizing, because this class of bug has essentially one cause. Cornering it means testing at a deliberately capped and a deliberately uncapped frame rate and confirming the behavior is identical.

**The silent color-space corruption.** Lighting looks subtly flat, or too dark, or oddly tinted across the whole game, and no single object looks broken enough to blame. It's the worst kind of bug because there's no sharp symptom — a normal map read as sRGB (or albedo read as linear) shifts every lit surface a little. Staff engineers corner it by auditing at the *import* layer, not the shader: check each texture's color-space flag against its role (albedo/emissive → sRGB; normal/roughness/metallic/AO → linear). The tell is that the error is *systemic and uniform* rather than localized — everything is a bit off, which points at a pipeline-wide setting, not a per-object fault.

## False trails

Symptoms in this domain that reliably send people to the wrong cause:

- **"The mesh is invisible, so the mesh must be broken."** Far more often it's outside the frustum, behind the camera, culled by flipped winding, or failing the depth test — all *transform and pipeline* faults, not geometry faults. Check the transformed vertex positions before you re-export the model.
- **"The lighting is wrong, so it's the light or the shader."** Frequently it's *flipped normals* (a geometry/winding issue from L3) or a *color-space* import mistake. Look at the normals visualization and the import flags before you touch the material graph.
- **"It's slow, so I'll reduce texture resolution / poly count."** If you're *CPU-bound*, neither does anything — the wall is draw calls or script or physics on the main thread. The profiler's CPU-vs-GPU split must come first; optimizing the idle half is the most common wasted day in the domain.
- **"The object is in the wrong spot, so my position code is wrong."** Often the position is fine but it's being interpreted in the wrong *space* — local values read as world, or a parent transform you forgot is composing in. It's a space-conversion bug (L4), not an arithmetic bug.
- **"Physics is jittery, so the physics engine is buggy."** Usually it's a fixed-vs-variable timestep mismatch, a missing `deltaTime`, or fighting the solver by moving a kinematic body and a rigidbody against each other (L9) — an architecture choice, not an engine defect.
- **"The animation tumbles, so the animation data is corrupt."** Classic gimbal lock / Euler-interpolation signature. The data is fine; the runtime representation is the problem.

## When to stop debugging

Root-causing is a luxury of a stable build. A staff engineer knows the moment to stop hunting and start stabilizing — and does it without destroying the evidence.

**Stop and mitigate when the symptom is shipping-blocking and the root cause is deep.** A z-fighting flicker in a demo tomorrow gets a near-plane adjustment *now* — you stabilize the visible symptom and schedule the real frustum/depth rework for after. A hitch that only appears on one GPU vendor the night before a milestone gets its expensive effect disabled on that path, not a week of driver spelunking. The judgment call is *cost of the bug present* vs *cost of chasing it now*, and staff engineers are unsentimental about it.

**Rollback-first when a recent change broke a working build and you can't localize fast.** If the scene rendered correctly yesterday and doesn't today, revert to the last-good state and *bisect the changes* (this asset import, that shader edit, this transform refactor) rather than debugging the broken state directly. Restoring "working" is worth more than understanding "broken" when a team is blocked on you.

**Preserve the evidence while you stabilize.** This is the part juniors skip. Before you slap on the mitigation, **capture the failing frame** (a saved GPU capture is a complete, replayable record of the bug), **screenshot or screen-record the symptom** with the stats overlay visible, note the exact repro conditions, and if it's a regression, record the suspected commit range. A mitigation that hides the symptom also hides the bug — so you bank a reproducible artifact *first*, file it with the deferred ticket, and then stabilize. That way the real fix later starts from evidence instead of a memory of something that used to flicker.

The staff-level stance: your job in an incident is a stable build, not a solved mystery. Solve the mystery on your schedule, from the evidence you preserved — never on the critical path with everyone waiting.

## See also

- [Tools](./tools.md) — the instruments this playbook drives
- [Concepts ladder](./concepts.md) — the ideas behind every failure mode above
- [../game-physics-collision/_index.md](../game-physics-collision/_index.md) — the transform, matrix, and quaternion math under physics and collision
- [../game-graphics-rendering/_index.md](../game-graphics-rendering/_index.md) — deeper on the GPU pipeline, shaders, and rendering
- [../game-performance-optimization/_index.md](../game-performance-optimization/_index.md) — the profiling and budgeting discipline of the last rung
