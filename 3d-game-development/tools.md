# 3D Game Development: Tools

> The staff engineer's instrument panel for a domain where the bug is usually invisible until you draw it — the gizmo, the frame capture, and the profiler are how you make space, transforms, and the GPU confess.

Most bugs in this domain are not in your logic — they are in a number you cannot see. A transform is off by a rotation you never printed; a normal points the wrong way; a matrix is multiplied in the wrong order; a texture is sampled in the wrong color space. The engine renders something, so nothing throws. The whole discipline of tooling here is about **making the invisible visible**: turning a silent wrong-orientation into a drawn arrow, a silent wrong-matrix into a captured draw call, a silent 12ms spike into a labelled bar on a timeline. If you are reading numbers off `console.log` in 3D, you are debugging blind. Learn the instruments.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| **Scene view + gizmos / debug-draw** | "Where is this thing actually, and which way is it facing?" | Anything spatial: transforms, normals, raycasts, spawn offsets, view cones (see [concepts L3](./lessons/L03-dot-cross-and-the-geometry-of-vectors.md)) |
| **Inspector / entity panel** | "What are this object's TRS, parent, and component values right now?" | Wrong position/scale/rotation, broken parenting, a value that doesn't match what your code thinks it set |
| **Transform-hierarchy / scene-graph view** | "Who is parented to whom, and in what order does world placement compose?" | Objects moving with the wrong parent, unexpected offsets, [local-vs-world](./lessons/L04-transforms-and-local-vs-world-space.md) confusion |
| **GPU frame debugger (RenderDoc-class capture)** | "What did the GPU actually draw, in what order, with which matrices, textures, and shaders?" | Nothing renders, renders black/pink, z-fighting, culling, wrong texture, wrong MVP — the ground truth of the pipeline |
| **CPU/GPU profiler + frame timeline** | "Where did my 16.6ms go, and is the CPU or GPU the wall?" | Frame-rate drops, hitches, "it's slow" — before you optimize anything ([L10](./lessons/L10-composing-and-shipping-a-3d-level.md)) |
| **Draw-call / batching stats overlay** | "How many draw calls, tris, and set-passes per frame, and what's batching?" | Draw-call-bound scenes, instancing/batching not kicking in |
| **Asset import inspector** | "How did this mesh/texture get interpreted — scale, axis, pivot, color space?" | Ant-sized or giant imports, 90° tilts, washed-out or too-dark textures ([L8](./lessons/L08-meshes-materials-textures-lighting-and-importing-assets.md)) |
| **Wireframe / overdraw / normals visualization modes** | "What is the geometry and shading actually doing?" | Invisible or inside-out meshes, transparency overdraw, bad normals |
| **Shader/material graph inspector** | "What is this surface computing, per-pixel?" | Black materials, wrong lighting response, color-space mistakes in maps |

## Core tools, deeply

### Scene view, gizmos, and debug-draw

**What it is.** The editor viewport plus the ability to draw temporary lines, rays, spheres, and axes into the world from your own code — the engine-provided immediate-mode debug drawing every engine exposes under some name.

**How a staff engineer actually uses it.** The tutorial usage is "look at your scene." The staff usage is *drawing your assumptions*. When a projectile flies the wrong way, you don't log the direction vector — you draw it as a ray from the muzzle and watch it point somewhere you didn't expect. When an enemy's field-of-view check misfires, you draw the forward vector and the cone edges so the dot-product logic from L3 becomes a picture. When parenting is wrong, you draw each object's right/up/forward basis and instantly see that "forward" isn't where you thought. The move is to **convert every spatial hypothesis into a drawn primitive** before you touch the math, because your eyes catch a wrong-facing arrow in half a second where you'd stare at three floats for ten minutes.

**One power move.** Draw the object's local basis (three colored axis lines) at its origin, every frame. Once you can *see* an object's forward and up, half of all transform, rotation, and look-at bugs become obvious on sight — you watch the axes tumble at the exact frame they go wrong.

**Blind spot.** Gizmos live on the CPU side, before the GPU pipeline. They tell you what your game logic *intends* — they cannot tell you what the GPU actually rasterized. If your debug ray looks perfect but the mesh still renders wrong, the fault is downstream, in the view/projection/shader stage, where only a frame capture can see.

### The GPU frame debugger (RenderDoc-class capture)

**What it is.** A tool that captures a single frame's entire stream of GPU commands and lets you step through every draw call, inspecting the bound matrices, vertex buffers, textures, render targets, depth buffer, and shader inputs/outputs at each stage.

**How a staff engineer actually uses it.** This is the ground-truth instrument of the domain and the one juniors avoid because it looks intimidating. When "nothing renders," a staff engineer captures a frame and walks the pipeline stage by stage asking a fixed sequence: *Was the draw call even issued? Did vertices reach the vertex shader? Did the MVP matrix transform them into the frustum, or did they land in clip space off-screen? Did the triangle survive backface culling, or is winding order flipped? Did it pass the depth test, or is it behind something? Did the pixel shader run, and did it sample the right texture?* Each stage answers yes/no and cuts the problem in half. This is the [MVP chain from L7](./lessons/L07-cameras-and-projection.md) made literally inspectable — you can read the numbers going into the projection matrix and see whether the perspective divide put your vertex where you expected.

**One power move.** When a mesh is invisible, inspect the transformed vertex positions right after the vertex shader. If they're outside the [−1, 1] normalized-device range, it's a transform/matrix bug (wrong MVP, wrong order, object behind camera). If they're inside NDC but nothing draws, it's backface culling (flipped winding) or the depth test. That single check splits "invisible mesh" into two completely different investigations.

**Blind spot.** It captures one frame in isolation. It cannot tell you *why* the CPU fed it those matrices, and it says nothing about behavior over time — a race between frames, an accumulating drift, a value that's right on frame 1 and wrong by frame 300. For that you need debug-draw over time or the profiler's frame history.

### The CPU/GPU profiler and frame timeline

**What it is.** A timeline that breaks each frame into labelled spans across the CPU and GPU, showing where wall-clock time is spent, plus per-frame history so you can catch spikes.

**How a staff engineer actually uses it.** The cardinal rule is **measure before you optimize**, and the first question is never "what's slow" but "**am I CPU-bound or GPU-bound?**" — because they have opposite fixes. If the CPU frame is long and the GPU is idle, your problem is too many draw calls, too much script/physics/animation work, or main-thread stalls, and reducing texture resolution will do nothing. If the GPU is the wall while the CPU waits, your problem is fill rate, overdraw, shadow resolution, or shader cost, and batching your draw calls will do nothing. A staff engineer reads that split *first* and refuses to touch code until the profiler names the bottleneck — this is the discipline L10 calls "budget, not guessing."

**One power move.** Capture the spike, not the average. A game that runs at a smooth 60 with one 40ms hitch every few seconds is a *worse* experience than a steady 45, and averages hide it entirely. Sort the frame history by worst frame time and open *that* frame — hitches (asset loads, GC, shader compilation, physics spikes) live in the tail, never the mean.

**Blind spot.** The profiler tells you *where* time goes, never *why* it's necessary or how to remove it. A 6ms shadow pass is just a fact; whether that geometry could have been baked, culled, or LOD'd is a judgment call the profiler can't make for you.

### The asset import inspector

**What it is.** The per-asset settings panel that governs how a mesh or texture is interpreted on the way in — scale factor, axis conversion, pivot handling, and crucially the color-space flag on textures.

**How a staff engineer actually uses it.** They treat import as a **checkpoint, not a default**, because this is where L1's units-and-handedness and L8's sRGB-vs-linear traps are sprung. Every FBX gets its scale and axis checked on arrival, because FBX has a long history of 1-vs-100 scale and up-axis flips (which is why a staff engineer prefers glTF 2.0 as the reliable path). Every texture gets its color space verified against its role: albedo and emissive as sRGB; normal, roughness, metallic, and AO as linear. Getting that flag wrong produces "the lighting looks subtly off" bugs that people chase for hours in the shader when the real fault was a checkbox at import.

**One power move.** When a model imports tilted 90° or mirrored, fix it at the *import* setting, not by rotating/scaling the object in the scene. A scene-level correction bakes a lie into every instance and every child transform, and it breaks the moment someone re-imports. Correct it once, at the source.

**Blind spot.** The import inspector shows you settings, not consequences. A normal map imported as sRGB looks *fine* in the thumbnail — the damage only appears under lighting, in the rendered result, which is why you confirm import correctness by looking at the lit object, not the asset preview.

### Wireframe, overdraw, and normals visualization

**What it is.** Rendering debug modes that replace normal shading with a diagnostic view — wireframe to see topology, overdraw to see transparent layering, normals to see which way surfaces face.

**How a staff engineer actually uses it.** These are the fast answer to a specific class of "the mesh is there but wrong." Wireframe reveals an inside-out or missing mesh. The normals view instantly exposes the classic flipped-normal bug where a surface is lit as if it faces away — connecting directly to L3's cross-product surface normals and L8's shading. Overdraw mode turns transparency performance problems into a heatmap: stacked particles and foliage glow red where the GPU is shading the same pixel a dozen times.

**One power move.** Reach for the normals visualization the instant lighting looks wrong on *part* of a mesh, before you suspect the light or the material. A surface that's dark from one side and lit from the other is a normals/winding problem nine times out of ten, and the viz mode confirms it in one glance instead of a shader spelunk.

**Blind spot.** These modes show geometry and surface orientation, not the lighting math. A mesh with perfect normals can still shade wrong because of a bad material, a color-space mistake, or a missing light — for that you drop into the material/shader inspector.

## Choosing under pressure

**"Nothing is on screen."** Debug-draw *first* to confirm the object exists where you think in world space (cheap, 10 seconds). If the gizmo is right but the pixels are absent, go straight to the **frame debugger** and walk the pipeline: was the draw issued → did the MVP land it in NDC → did it survive culling → did it pass depth. Do not touch the material until the capture tells you which stage dropped it.

**"It renders, but it's in the wrong place / facing the wrong way."** This is a transform problem, so stay CPU-side: **inspector** for the raw TRS values, **hierarchy view** for parenting, **debug-draw the basis axes** to see the actual orientation. The frame debugger is overkill here — the fault is in your transforms, not the GPU.

**"It's slow / it hitches."** **Profiler first, always**, and the first read is CPU-bound vs GPU-bound before anything else. Only after the profiler names the wall do you open the **draw-call stats** (if CPU/draw-bound) or the **overdraw/shader** views (if GPU/fill-bound). Optimizing before this split is how you spend a day speeding up the half that was never the problem.

**"The imported asset looks wrong."** **Import inspector** before you touch the scene: check scale, axis, pivot, and every texture's color-space flag. Correct at the source, then verify by looking at the *lit* object, not the asset thumbnail.

## Setup that pays rent

The incident is not the time to add instrumentation. Wire these in while things are calm, so that when something breaks you're reading data instead of scrambling to produce it.

- **A permanent debug-draw layer you can toggle.** Basis axes on selected objects, raycast visualization, collision-capsule and ground-check rendering for the [character controller](./lessons/L09-character-controllers-and-moving-through-the-world.md). When movement breaks, you flip it on and *see* the grounded-state ray instead of adding print statements mid-incident.
- **An always-available stats overlay.** Frame time (with a min/max, not just average), draw calls, triangle count, and the CPU-vs-GPU split, bound to a hotkey. You want to notice the draw-call count creeping up over weeks of development, not discover it in a shipping panic.
- **A frame-time budget written down and a profiler marker discipline.** Decide the budget (16.6ms for 60fps) *before* you have a problem, and wrap your major systems in named profiler markers as you build them, so a captured frame reads as labelled spans instead of anonymous time. Retrofitting markers during a hitch investigation wastes the exact hour you don't have.
- **glTF as the default import path and an import checklist.** Standardize on the format with the fewest scale/axis surprises, and make "check scale, axis, pivot, and texture color space" a ritual on every asset, so L8's traps are caught at the door instead of three bug-reports later.
- **A reference "known-good" object in every scene.** A simple lit cube of known size at the origin with correct materials. When a new asset imports wrong or a material renders black, you compare against the thing you *know* is right, and the comparison localizes the fault in seconds.

## See also

- [Debugging at Staff Level](./debug.md) — the playbook that uses these instruments
- [Concepts ladder](./concepts.md) — the ideas these tools make visible
- [Dictionary](./dictionary.md) — every term, defined
