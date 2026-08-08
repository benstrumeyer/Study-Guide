# L10 — The Frame as an Engineered Budget: Diagnosing, Trading Off, and Shipping at Framerate

> **Every frame is a spending plan**: you have a fixed time allowance, a set of limited hardware resources, and a list of things you want to draw — and your job is to make the numbers balance every single frame, at runtime, forever.

**Tier:** Master  ·  **Lesson handle:** Take a frame that misses its target budget, reason out whether it is CPU- or GPU-bound and which resource is the bottleneck, then propose targeted fixes and name what each one costs.

---

## Intuition

Imagine you own a restaurant that must serve every table in exactly sixteen minutes or your customers walk out. You have one head chef (the GPU), one front-of-house manager (the CPU), a finite amount of kitchen counter space (VRAM bandwidth), and a dining room with a limited number of seats (fill-rate). Every dish on the menu has a different prep time and counter footprint.

Some nights the kitchen is the bottleneck — the chef is buried in complex orders and the manager is standing around idle waiting for plates. Other nights the manager is the bottleneck — calling tickets, updating the reservation system, briefing waitstaff — and the chef is standing at the pass drumming his fingers. Making the restaurant faster when the chef is swamped means simplifying dishes or adding a sous-chef. Making it faster when the manager is swamped means reducing paperwork, batching table updates, or hiring an expediter.

The single most important insight in performance work is that you have to diagnose *which side* is slow before you pick a remedy. Throwing a faster chef at a manager bottleneck wastes money and fixes nothing. The same principle governs every frame your game renders.

The frame budget is the restaurant's sixteen-minute promise. Break it, and your game stutters. Every technique in this lesson — batching, instancing, LOD, culling, the whole catalogue — is just a different way of either speeding up the slow side or moving work from the slow side to the fast side.

---

## What's Actually Happening

### The Clock and the Budget

Modern displays refresh at a fixed rate. At 60 Hz, the monitor requests a new image every **16.67 milliseconds**. At 30 Hz the window widens to 33.33 ms; at 120 Hz it shrinks to 8.33 ms; at 144 Hz it's 6.94 ms. Miss the deadline and the display shows the previous frame again — a dropped frame, a stutter, a broken promise.

That window is your budget. In practice you don't get all of it: the OS takes a small slice for its own work, your engine's update loop burns some, audio mixing may take a few hundred microseconds, and you want a safety margin so that a momentary spike doesn't cause a drop. A realistic working budget for a 60-FPS target is roughly **12–14 ms of GPU time** and **8–10 ms of CPU render-thread time**, depending on how much logic runs per frame.

The CPU and GPU run in parallel, pipelined, so the bottleneck is whichever one takes *longer* — they don't simply add together. If your CPU takes 5 ms to build command lists and your GPU takes 14 ms to execute them, your frame costs 14 ms because the CPU finishes and then waits. Speeding up the CPU below 5 ms buys you nothing. This is why measuring both sides separately is essential.

### The CPU Side: Commands, Not Pixels

The CPU's render job is to figure out *what to draw* and *how to tell the GPU about it*. This involves:

1. **Scene traversal and culling** — walking the scene graph, computing which objects are visible, skipping those that aren't.
2. **State sorting** — grouping draw calls by material, shader, or render target to minimize redundant GPU state changes.
3. **Draw call submission** — for each object, calling the graphics API (D3D12, Vulkan, Metal, OpenGL) to record a command that says "draw these triangles with this shader and these parameters."
4. **Command list submission** — handing the recorded commands to the GPU driver, which validates and translates them into hardware microcode.

**Draw call overhead** is the CPU cost of step 3 and 4. In older APIs (OpenGL, D3D11) each draw call could cost 10–100 microseconds of CPU time in the driver because the driver validated state, tracked resource lifetime, and compiled shaders on the fly. A scene with 10,000 draw calls per frame easily consumed 10–100 ms of CPU time — far over budget at 60 FPS. This was so painful that it drove the industry toward lower-overhead APIs (Vulkan, D3D12, Metal), multithreaded command recording, and aggressive draw call reduction techniques.

Even with modern APIs, draw call count matters because CPU cache misses, memory allocation, and sheer instruction count add up. As a rough rule of thumb for mobile hardware you want to stay under a few hundred draw calls per frame; on mid-range PC, a few thousand is manageable; on high-end PC with a low-overhead API and multithreaded submission, tens of thousands becomes feasible — but you still pay for every one.

### The GPU Side: A Pipeline Full of Possible Bottlenecks

The GPU is not one machine — it's a pipeline of stages, and any stage can be the limiting factor:

**Vertex-bound:** The geometry stage — fetching vertex data, running vertex shaders, running tessellation — is saturating. Too many vertices in the scene, or vertex shaders that do too much work, or poor vertex buffer layouts that hurt cache.

**Fragment/pixel-bound (fill-rate-bound):** The rasterization and fragment shading stage is saturating. You're writing too many pixels per frame. This becomes critical when you have many large triangles, heavy post-processing, or high-resolution rendering. Overdraw makes this dramatically worse.

**Bandwidth-bound:** The GPU's memory bus is the bottleneck. Textures being sampled, render targets being read and written, vertex buffers being fetched — the total data movement exceeds what the memory controller can sustain. Bandwidth is often the silent killer because the GPU looks "busy" but is actually stalled waiting for memory.

**Compute-bound:** The arithmetic units (shader cores) are the limiter. Heavy math in shaders — complex lighting models, lots of branching, long dependency chains — can saturate the ALUs even when geometry and bandwidth are fine.

**Texture sampler-bound:** Texture lookups are a separate unit from arithmetic. Shaders that sample many textures per pixel, especially with poor cache locality (random access patterns, very large textures), can saturate the texture units while leaving arithmetic units idle.

These categories are not mutually exclusive. A single frame can have different bottlenecks in different passes. The shadow pass might be bandwidth-bound; the G-buffer pass might be fill-rate-bound; the lighting pass might be compute-bound. Each pass deserves its own diagnosis.

### CPU-Bound vs. GPU-Bound: The Decisive Test

To determine which side is your bottleneck, use a profiler that shows CPU and GPU timelines simultaneously (RenderDoc, PIX, Xcode Instruments, Unity's Frame Debugger + Profiler, Unreal's Stat GPU command, Godot's RenderingServer profiler). Look for:

- **GPU idle time** (GPU waiting for CPU to submit commands): CPU-bound.
- **CPU idle time** (CPU waiting for GPU to finish before issuing the next frame): GPU-bound.
- **Both busy, frame still slow**: You have a pipeline bubble — the two sides are pipelined badly, or your sync points (readbacks, barriers) are forcing unnecessary waits.

A quick-and-dirty field test: halve your resolution. If the frame gets dramatically faster, you were fill-rate or bandwidth bound on the GPU. If it barely changes, the bottleneck is elsewhere — draw call overhead, vertex processing, or CPU logic.

Similarly, temporarily remove all objects from the scene. If the frame is still slow, the overhead is structural (state setup, post-processing, UI, logic). If it's now fast, the scene content itself is the problem.

```mermaid
flowchart TD
    A["Frame over budget"] --> B{"GPU time vs<br/>CPU render-thread time?"}
    B -->|"GPU time larger"| C["GPU-bound"]
    B -->|"CPU time larger"| D["CPU-bound"]
    B -->|"Both busy, still slow"| E["Pipeline bubble:<br/>check sync points and barriers"]
    C --> F{"Halve resolution:<br/>faster?"}
    F -->|"Yes"| G["Fill-rate or bandwidth bound"]
    F -->|"No"| H{"Swap shader for<br/>constant color: faster?"}
    H -->|"Yes"| I["ALU bound"]
    H -->|"No"| J["Vertex bound<br/>(try a lower LOD)"]
    D --> K{"Draw calls in<br/>the thousands?"}
    K -->|"Yes"| L["Draw call overhead:<br/>batch or instance"]
    K -->|"No"| M["Culling or state-sorting<br/>overhead on CPU"]
```
*The CPU-vs-GPU diagnostic procedure from the paragraphs above, as a single decision tree.*

### Batching: Fewer Commands, Same Pixels

**Batching** means combining multiple objects into a single draw call. Instead of submitting 1,000 separate draw calls for 1,000 grass tufts, you merge all their geometry into one vertex buffer and submit it once. The GPU draws the same pixels; the CPU avoids 999 expensive API calls.

The constraint is that everything in a batch must share the same render state — the same shader, the same textures (or the same texture atlas), the same blend mode, the same render target. This is why material design decisions early in production ripple through into performance later: a world where every prop has a unique material is a world that resists batching.

**Static batching** (Unity's term, but the concept is universal): at build time, merge all geometry that will never move. The merged mesh has more vertices than any individual piece, but it submits as one draw call. The tradeoff is higher memory use (the merged geometry lives in VRAM alongside the originals if you're not careful) and the loss of per-object culling granularity — if any piece of the batch is visible, the whole batch gets drawn.

**Dynamic batching**: at runtime, merge small geometry that shares a material. The CPU cost of merging must be less than the draw call overhead it eliminates. For very small meshes (a handful of vertices) on platforms with expensive draw calls, dynamic batching is a win. For larger meshes or modern APIs where draw call overhead is low, the CPU cost of merging per-frame can exceed the benefit.

### Instancing: One Mesh, Many Transforms

**GPU instancing** is batching's more powerful sibling for repeated geometry. You submit one draw call and tell the GPU "draw this mesh N times." Each instance gets a small per-instance data buffer (transform, color tint, material parameters) that the GPU reads during the vertex shader. The GPU can execute thousands of instances in a single draw call with extremely low overhead.

```hlsl
// One entry per instanced object, read by the vertex shader via SV_InstanceID
struct InstanceData {
    float4x4 modelMatrix;  // world transform for this instance
    float4   colorTint;    // per-instance color variation
    float    lodBias;      // per-instance LOD offset
};
```

Instancing is ideal for: trees, grass, rocks, particle systems, crowds of similar characters, bullet casings, decorative props, building facade repetition. It requires all instances to share the same mesh and the same shader — though the per-instance data can vary colors, transforms, and shader parameters within limits.

The cost: you must sort and cull instances on the CPU (or GPU, using GPU-driven rendering), and every instance draws the same LOD unless you use a system that selects per-instance LOD. On modern hardware with GPU-driven rendering (indirect draw calls where the GPU itself generates the draw commands from a visibility buffer), you can instance millions of objects efficiently without touching the CPU per-frame.

### Overdraw: Paying Twice for the Same Pixel

**Overdraw** is when you shade a pixel multiple times in one frame because objects overlap. A fragment shader runs for every fragment that passes depth testing (or before, in forward rendering without early-Z). If a distant mountain is rendered first, then a building covers it, then a character covers the building, you've shaded that pixel three times and used only the last result.

Overdraw multiplies fill-rate cost. A scene with 2x overdraw costs twice the fragment work. Transparent objects are the worst offenders because they can't rely on depth culling — they must be blended, so they always run the fragment shader even if something is drawn on top of them later. (You drew this with multi-pass transparency in L09 — now you see exactly why it's expensive.)

Mitigations:
- **Sorting opaque front-to-back**: GPU hardware early-Z (or Hi-Z) rejects fragments that fail depth before running the expensive fragment shader. This only works for opaque geometry sorted from closest to farthest.
- **Prepass / depth prepass**: Render all geometry with a trivial depth-only shader first, then render again with full shading but with the depth test set to EQUAL. Every fragment that ran the expensive shader is guaranteed to survive — zero overdraw for the shading pass.
- **Reducing transparent layers**: Limit how many alpha-blended layers can overlap. Techniques like Order-Independent Transparency (OIT) and Alpha-to-Coverage can help, but the fundamental issue is that transparency is expensive and should be used sparingly in fill-rate-constrained scenes.

### Culling: Not Drawing What Nobody Can See

**Frustum culling** is the most basic form: if an object's bounding volume doesn't intersect the camera's view frustum, don't submit it. Every engine does this. The cost is bounding-volume intersection tests on the CPU for every object in the scene; for large scenes this can become non-trivial if done naively.

**Occlusion culling** goes further: if an object is inside the frustum but hidden behind another object, skip it. This is harder. Software occlusion culling pre-rasterizes occluders (large solid objects like buildings and terrain) at low resolution on the CPU, then tests other objects' bounding boxes against this depth buffer. **Hardware occlusion queries** ask the GPU "did any pixel pass depth for this bounding box?" and skip the object next frame if the answer is zero — but the GPU's answer arrives a frame or two late, causing latency issues. Modern techniques (Hierarchical-Z culling on the GPU, two-phase occlusion in GPU-driven rendering) handle this entirely on the GPU, avoiding the readback latency.

The cost of culling is the culling work itself. For a scene with ten objects, frustum culling is overkill. For a scene with one hundred thousand objects, it's essential. Profile the culling pass itself — in extremely large open-world scenes, even the traversal of the spatial data structure (octree, BVH, portal system) can become a CPU bottleneck.

### Level of Detail: Right Size for the Distance

A character model with 50,000 triangles looks identical to one with 800 triangles when viewed from 100 meters away, because it covers only a handful of pixels at that distance. **LOD** (Level of Detail) is the practice of substituting lower-polygon (or lower-complexity) versions of objects as they move farther from the camera.

LOD reduces vertex-bound and bandwidth costs. It also reduces draw call overhead slightly if you collapse very distant objects into impostor sprites (billboards that look like the 3D object from a distance). The tradeoff is authoring cost (you need multiple LOD meshes per asset) and **LOD popping** — a visible discontinuity when the LOD switches. Smooth LOD transitions (alpha dithering between LOD levels, geomorphing) reduce popping at the cost of additional complexity.

**Nanite** (Unreal Engine 5's virtualized geometry system) is the most aggressive industrialization of this idea: it streams and rasterizes micro-triangles so that every on-screen object is always at the right polygon density for its on-screen size, automatically, without hand-authored LOD meshes. This shifts the bottleneck away from vertex count and toward visibility determination and the streaming system.

### Bandwidth and Memory Layout

GPU memory bandwidth is finite. A modern desktop GPU has several hundred GB/s of VRAM bandwidth, which sounds enormous until you consider that a 4K render target at 60 FPS with MSAA and multiple G-buffers can consume a significant fraction of it.

**Texture compression** (BC1–BC7 on desktop, ASTC on mobile/Apple Silicon, ETC2 on mobile) stores textures in a GPU-native compressed format that can be sampled without decompressing to full resolution first. This reduces VRAM use and, critically, reduces bandwidth per sample. A scene that's bandwidth-bound often gains several FPS simply from ensuring all textures use compressed formats.

**Mip-mapping** matters for bandwidth too. Sampling a 4K texture for a surface that covers 16 pixels reads a huge texture footprint, causing cache misses and bandwidth waste. The GPU's LOD bias for texture sampling selects the mip level whose texel density matches the screen-space density — but this only helps if mips exist and if the UV layout doesn't cause excessive anisotropic filtering work.

**Render target formats**: an RGBA16F render target uses twice the bandwidth of an RGBA8 one. A depth buffer in D32 format uses more bandwidth than D24. Choosing the minimum precision that your pipeline requires — and packing multiple values into fewer channels — is a meaningful bandwidth optimization.

### 2D vs. 3D Engine Tradeoffs

A 2D engine operates in a fundamentally different cost model. Geometry is trivial — usually two triangles per sprite. The bottleneck is almost always fill-rate (many sprites, many pixels) or draw call overhead (many small textures forcing many state changes) rather than vertex processing or vertex bandwidth.

In 2D, the canonical optimization is **sprite atlasing** — packing many sprites into a single large texture sheet so that multiple sprites can be drawn in one draw call without changing the bound texture. This is batching applied to 2D sprites.

**Z-ordering in 2D** is handled differently from 3D depth testing. In most 2D engines, the painter's algorithm is used: draw back-to-front. This produces correct blending for transparent sprites but creates overdraw proportional to scene complexity. Some 2D engines expose depth testing for opaque sprites as an optimization, but the API simplicity of painter's order makes it the default.

3D engines trade in all the hardware described above — depth buffers, vertex shaders, rasterization with perspective-correct interpolation — and the optimization space is much larger and more situational.

A game targeting a 2015-era mobile device has a completely different budget from one targeting a modern high-end PC. Mobile GPUs often lack the unified shader architecture of desktop GPUs; they almost universally use **tile-based deferred rendering (TBDR)**, where the GPU rasterizes an entire tile into on-chip memory before writing to DRAM, making per-tile blending nearly free but making certain operations (like reading from a render target that's still in flight) extremely expensive. Techniques like deferred shading that are standard on desktop can be architecture-hostile on mobile.

Choosing techniques for your target hardware means understanding:
- How many draw calls can the target API sustain per frame on the target CPU?
- What is the GPU's fill-rate, bandwidth, and ALU throughput?
- Is the GPU tile-based (mobile) or immediate-mode (desktop)?
- What compressed texture formats does the GPU support?
- How much VRAM does the device have?

A studio shipping across PC, console, and mobile typically maintains separate rendering paths for each tier, or uses a scalability system that enables and disables features based on hardware capability detection at startup.

### Profiling and Frame Capture: The Practice

Knowing *that* the frame is slow requires only a frame counter. Knowing *why* requires a profiler. The minimal toolkit:

**GPU frame capture tools** — RenderDoc (open-source, cross-platform), PIX for Windows (D3D12, DXGI), Apple Metal Debugger, Nsight Graphics (NVIDIA), AMD Radeon GPU Profiler. These tools let you capture a single frame, inspect every draw call, see the GPU timeline with per-pass timings, examine shader performance counters, and look at any texture or buffer mid-frame.

**CPU profilers** — the engine's built-in profiler (Unity's Profiler, Unreal's Unreal Insights, Godot's built-in profiler), or platform CPU profilers (VTune, Superluminal). Look at the render thread specifically, not just the main thread.

**The profiling loop:**
1. Measure frame time end-to-end (CPU and GPU separately).
2. Determine which side is the bottleneck.
3. On that side, identify the most expensive pass or draw call.
4. Understand *why* it's expensive (too many vertices? Too many pixels? Too many samples? Too many draw calls?).
5. Apply a targeted fix.
6. Measure again. Confirm the fix helped. Look for the new bottleneck.

A common mistake is profiling in debug builds or with development features enabled. Always profile the closest build to your shipping configuration — debug overlays, validation layers, and editor overhead can distort measurements dramatically.

---

## The Workflow (copy this)

Use this procedure every time you encounter a frame that misses its budget:

1. **Capture the frame** with your GPU profiler of choice (RenderDoc, PIX, Metal Debugger, or engine-native). Do this in a release or profile build, not a debug build.

2. **Read the GPU timeline first.** Look for the total GPU frame time. Is it over budget? Which pass is the largest? Common culprits: shadow map passes, G-buffer passes, lighting passes, post-process chains.

3. **Read the CPU render thread timeline.** How long does the render thread take to build and submit commands? Is it longer than the GPU time, or shorter?

4. **Determine the bottleneck side:**
   - If GPU time > CPU time → GPU-bound. Fixing CPU overhead won't help.
   - If CPU time > GPU time → CPU-bound. Fixing GPU shaders won't help.
   - If they're close and both over budget → both are contributing; usually start with the GPU since GPU improvements also reduce GPU wait time that was stalling the CPU.

5. **If GPU-bound, drill into the worst pass:**
   - Halve the resolution of that pass. Does it get proportionally faster? → Fill-rate or bandwidth bound.
   - Comment out expensive shader code (temporarily replace with a constant color). Does it get faster? → ALU bound in that shader.
   - Reduce mesh complexity by halving vertex count (use a lower LOD). Does it get faster? → Vertex bound.
   - Check texture sampler counts and texture sizes. If reducing texture resolution helps, bandwidth bound.

6. **If CPU-bound, drill into the render thread:**
   - Count draw calls. Is it in the thousands or tens of thousands? → Draw call overhead.
   - Look at culling time. Is the scene traversal taking significant time? → Spatial data structure or LOD switching overhead.
   - Look at state sorting. Are materials sorted, or is the engine doing redundant state changes?

7. **Choose a fix that targets the specific bottleneck** (see the table in the Produce the Artifact section below).

8. **Implement one fix at a time.** Measure after each. It's easy to mask one bottleneck by fixing another and think you've solved it, when actually you've just moved the problem.

9. **Document the before and after** timing for each pass affected. Keep a performance log. Regressions sneak in from future feature additions, and a log lets you pinpoint when a regression was introduced.

10. **Re-profile after merging new features.** Performance work has to be continuous, not a crunch-time scramble.

---

## Produce the Artifact

Here is a worked scenario. Walk through it yourself, cover the answer, form your own reasoning, then check. Repeat with your own game's frames.

---

**Scenario:** You're making a third-person open-world game targeting 60 FPS on a mid-range PC. Your profiler shows:

- Total frame time: **21 ms** (7 ms over budget)
- GPU frame time: **19 ms**
- CPU render thread time: **8 ms**
- GPU timeline breakdown:
  - Shadow map passes (4 cascades): **6.2 ms**
  - G-buffer pass: **4.8 ms**
  - Deferred lighting pass: **2.1 ms**
  - Post-processing chain (bloom, tonemap, SSAO): **4.9 ms**
  - UI: **0.4 ms**
  - Misc overhead: **0.6 ms**
- Draw call count: 3,200
- Average scene overdraw: 2.4x

**Step 1: Identify the bottleneck side.**
GPU time (19 ms) > CPU time (8 ms) → GPU-bound. The CPU has headroom; optimizing draw calls will not help unless doing so also reduces GPU work (e.g., culling objects earlier to avoid shadow map rendering).

**Step 2: Identify the worst GPU passes.**
Shadow map passes: 6.2 ms. Post-processing: 4.9 ms. G-buffer: 4.8 ms. These three account for 15.9 of 19 ms.

**Step 3: Diagnose each.**

*Shadow maps (6.2 ms):* Four cascades means four shadow map renders of the scene. This is typically vertex-bound (you're rendering the scene geometry multiple times) and bandwidth-bound (writing large shadow maps). Ask: Do you need 4 cascades at full resolution? A common technique is to reduce the resolution of the two farthest cascades (cascade 2 and 3 at half resolution) and to use PCF filtering that can tolerate softer shadows at range. Alternatively, reduce the shadow draw distance or cull more aggressively — objects beyond a certain distance don't contribute to the nearest two cascades.

*Post-processing (4.9 ms):* This is almost certainly fill-rate and bandwidth — you're running fullscreen passes over millions of pixels. SSAO is a known heavy hitter: it samples many depth-buffer values per pixel. Options: reduce SSAO radius or sample count; use half-resolution SSAO with an upscale step (a well-known tradeoff — the result looks nearly identical at a fraction of the cost); ensure bloom is done at a reduced internal resolution.

*G-buffer pass (4.8 ms):* 2.4x overdraw means you're shading ~2.4 pixels on average for every pixel on screen. With a depth prepass you could reduce this to near 1.0x overdraw, potentially cutting G-buffer time nearly in half. The cost: you add a depth prepass (~1–2 ms on this scene's geometry), but save ~2–3 ms in the G-buffer pass — net positive.

**Step 4: Propose targeted fixes with costs.**

| Fix | Expected Savings | Cost / Risk |
|---|---|---|
| Half-res cascades 2+3 for shadows | ~1.5–2 ms on shadow passes | Slightly softer far shadows; low art/engineering risk |
| Reduce shadow draw distance by 20% | ~0.8–1.2 ms on shadow passes | Artists must accept shorter shadow range |
| Half-resolution SSAO with upscale | ~1.2–1.8 ms on post-process | Small quality loss at edges; moderate engineering effort |
| Depth prepass → reduce G-buffer overdraw | ~1.5–2 ms on G-buffer, costs ~1 ms extra | Net ~0.5–1 ms saved; requires pipeline change |
| Reduce bloom downscale iterations | ~0.3–0.5 ms | Slightly less bloom spread |

**Step 5: Expected outcome.**
Combining the shadow fixes (~2 ms) and half-res SSAO (~1.5 ms) brings the GPU total to roughly 15.5 ms — under the 16.7 ms budget. The depth prepass is worth adding if you want headroom for future features.

**The lesson handle delivered:** you have identified that this frame is GPU-bound, named the three dominant passes, diagnosed each by type (vertex/fill-rate/bandwidth), and proposed specific fixes with their expected savings and their costs or risks. You did not guess, and you did not apply random optimizations hoping something would stick.

---

## Pitfalls

1. **Optimizing the wrong side.** You spent a day reducing draw calls from 3,200 to 800. The frame is still 19 ms. You were GPU-bound all along; CPU draw call overhead was not the bottleneck.
   *Fix:* Always measure CPU and GPU times separately before choosing an optimization direction. Confirm the bottleneck before acting.

2. **Measuring in a debug build.** Your profiler shows 40 ms frames. In the shipping build it's 14 ms. You made decisions based on noise.
   *Fix:* Profile in profile or release builds. Development features (validation layers, GPU debugging hooks, extra logging) add significant overhead that will not exist for your players.

3. **Fixing one bottleneck to reveal another and calling it done.** You cut shadow time from 6 ms to 2 ms. The frame is now 17 ms — still over budget. You assume the scene is "basically fixed."
   *Fix:* After every fix, re-profile fully. The next bottleneck is always waiting. Performance work is iterative.

4. **Batching everything at the cost of culling granularity.** You merged your entire city into one static batch. Draw calls dropped from 2,000 to 3. But now the entire city is always drawn, even when the camera only sees one block.
   *Fix:* Balance batch size against culling granularity. A good rule is to batch within a spatial cell (one city block, one building), not globally. This lets you cull whole cells while still batching within them.

5. **Ignoring mobile GPU architecture.** You port your deferred shading pipeline to mobile and performance collapses. Deferred shading reads from G-buffer render targets mid-frame, which forces tile-based GPUs to flush tiles to DRAM and reload them — exactly the operation their architecture penalizes most.
   *Fix:* Use forward+ or tiled forward rendering on mobile, or use the render pass API features (Vulkan's subpass, Metal's memoryless render targets) that let the G-buffer live in on-chip tile memory without ever writing to DRAM.

6. **Profiling with V-Sync enabled.** Your GPU time shows 16.67 ms flat every frame — because V-Sync is throttling it. You can't tell if you have 5 ms or 15 ms of GPU work.
   *Fix:* Disable V-Sync when profiling. Measure raw GPU time, not wall-clock time.

7. **Not tracking over time.** You ship at 60 FPS, add a fog pass in a later patch, frame drops to 58 FPS, nobody notices until players complain six months later.
   *Fix:* Add automated performance tests or at least a frame-time overlay to your regular build pipeline. Regressions are easiest to fix when caught at the commit that introduced them.

8. **Applying LOD without measuring vertex contribution.** Your scene has a 20,000-triangle hero character. You add LODs and save almost nothing. The character covers most of the screen so the high LOD is always selected anyway.
   *Fix:* LOD helps most for objects that appear many times and at varying distances. A single hero character that is always large on screen gains little from LOD. Spend the LOD budget on repeated foliage, buildings, and crowd NPCs.

---

## Terms Used

- **Frame budget:** The maximum time available to produce one rendered frame, determined by the target framerate (e.g., 16.67 ms for 60 FPS).
- **Draw call:** A single command submitted from the CPU to the GPU instructing it to render a mesh with specified shaders and render state.
- **Draw call overhead:** The CPU-side cost of preparing and submitting each draw call; significant in older graphics APIs, reduced but not eliminated in modern ones.
- **CPU-bound:** The frame is limited by how fast the CPU can produce and submit rendering commands; the GPU is idle waiting.
- **GPU-bound:** The frame is limited by how fast the GPU can execute rendering work; the CPU is idle waiting.
- **Batching:** Combining multiple objects into fewer draw calls to reduce CPU overhead; requires shared render state across the combined objects.
- **Static batching:** Merging geometry at build time for objects that never move, eliminating per-object draw calls.
- **Dynamic batching:** Merging small geometry at runtime for objects that move but share a material; only beneficial when the merge cost is less than the draw call overhead saved.
- **GPU instancing:** A single draw call that renders the same mesh multiple times with per-instance data (transforms, colors), processed entirely on the GPU.
- **Overdraw:** Shading a pixel more than once per frame because multiple geometry layers overlap on screen; wastes fill-rate.
- **Fill-rate:** The number of pixels (or fragments) a GPU can shade per second; the limiting resource when rendering many large-screen-coverage objects.
- **Vertex-bound:** The GPU's geometry processing stage is the bottleneck; too many vertices or too much work per vertex.
- **Bandwidth-bound:** The GPU's memory bandwidth is the bottleneck; texture sampling, render target reads/writes, or vertex fetches exceed the memory controller's throughput.
- **Frustum culling:** Skipping objects whose bounding volume is entirely outside the camera's view frustum; every engine performs this.
- **Occlusion culling:** Skipping objects that are inside the frustum but hidden behind other objects; more expensive to compute than frustum culling.
- **Hi-Z / Hierarchical-Z:** A hardware or software technique that builds a pyramid of minimum/maximum depth values to reject entire tiles of geometry quickly during rasterization or occlusion culling.
- **LOD (Level of Detail):** Substituting a lower-complexity version of a mesh or material when it is far from the camera and covers few screen pixels.
- **Depth prepass:** A preliminary render pass that writes only to the depth buffer using a trivial shader; subsequent passes use EQUAL depth testing to eliminate overdraw at the cost of drawing geometry twice.
- **Sprite atlas / texture atlas:** A single large texture containing many smaller images; enables batching of 2D sprites that would otherwise require separate texture binds.
- **Tile-based deferred rendering (TBDR):** A GPU architecture used in mobile chips (Arm Mali, Apple GPU, Qualcomm Adreno in TBDR mode) where geometry for each screen tile is accumulated and shaded in on-chip memory before writing to DRAM, reducing memory bandwidth at the cost of architecture-specific constraints.
- **GPU-driven rendering:** A technique where the GPU itself determines what to draw and generates its own draw commands via compute shaders and indirect draw calls, reducing CPU involvement to near zero per frame.
- **RenderDoc:** A free, open-source GPU frame capture and analysis tool supporting D3D11, D3D12, Vulkan, OpenGL, and OpenGL ES.
- **PIX:** Microsoft's GPU performance analysis tool for D3D12 and Xbox.
- **Indirect draw:** A draw call where the draw parameters (vertex count, instance count, first index, etc.) are stored in a GPU buffer rather than passed directly from the CPU; enables GPU-driven rendering.
- **Bandwidth (memory bandwidth):** The rate at which data can be moved between the GPU's shader cores and its memory (VRAM); measured in GB/s.
- **Mip-map:** A pre-computed sequence of progressively lower-resolution versions of a texture; the GPU selects the appropriate mip level based on how many screen pixels the textured surface covers, reducing bandwidth and aliasing.
- **SSAO (Screen-Space Ambient Occlusion):** A post-process technique that approximates ambient occlusion by sampling the depth buffer in a radius around each pixel; relatively expensive due to many depth reads.
- **PCF (Percentage Closer Filtering):** A technique for soft shadow edges that samples the shadow map multiple times per pixel and averages the results; more samples produce softer shadows at higher cost.

---

## Going Deeper

**Practice routines that compound over months:**

- **Weekly frame capture habit:** On whatever project you're working on, capture one frame per week and spend thirty minutes reading the GPU timeline. You will rapidly develop intuition for normal versus abnormal pass timings for your type of game.

- **Vary one variable at a time:** Pick a single parameter — shadow cascade count, SSAO sample count, overdraw by disabling the depth prepass — measure, note, restore. Build a personal reference table of what each setting costs on your hardware.

- **Port a technique to a second platform.** Take something that works well on PC and make it work on a mobile device (even an emulator). The constraints are so different that you are forced to reason about architecture rather than just numbers.

- **Read hardware vendor optimization guides.** AMD's GPUOpen has published articles on GCN/RDNA architecture; NVIDIA has developer blog posts on Turing and Ada optimizations; Apple has WWDC talks on Metal performance on their GPU architecture; Arm has the Mali GPU Best Practices document. Each is specific to one architecture, but reading all of them builds a general model of how GPUs work and where they hurt.

- **Study GPU-driven rendering.** The industry is moving toward systems where the GPU generates its own work (indirect draws, mesh shaders, GPU culling). Learnable from: Ubisoft's presentations on Far Cry 5's GPU culling, id Software's DOOM Eternal rendering, and Unreal Engine 5's Nanite. These are the techniques shaping the next decade of rendering.

- **Contribute to an open-source engine.** Reading Godot's or Bevy's rendering code with a performance question in mind — "where does this engine submit draw calls, and how does it sort them?" — teaches architecture faster than any tutorial.

**Books and structured resources:**

- *Real-Time Rendering* (Akenine-Möller, Haines, Hoffman) — the canonical reference, thoroughly updated through its fourth edition; every chapter eventually matters for performance.
- *GPU Gems* series (freely available on NVIDIA's developer site) — older but rich in technique articles, each with performance analysis.
- GDC Vault — years of performance-focused talks from AAA studios, searchable and mostly free.
- Advances in Real-Time Rendering SIGGRAPH course notes — annual compilation of cutting-edge techniques with measured results.

---

You've reached the top of the ladder. The ten rungs have taken you from a triangle on a screen to a full engineered system — rasterization, shaders, textures, lighting, shadows, transparency, and now budget management. But this is not a ceiling. It is a foundation.

The best rendering engineers don't stop at mastery of the current stack; they track the hardware generation ahead of them, read the research papers before the techniques ship in engines, and build the intuition to evaluate a new technique — mesh shaders, ray tracing, neural rendering, variable rate shading — and ask immediately: *where does this fit in my budget, who is it right for, and what does it cost to be wrong?*

Your new job title is not "person who knows rendering." It is "rendering engineer who can measure, reason, trade, and ship." Every frame is a budget. Every decision is a tradeoff. The budget is always the same sixteen milliseconds. The only thing that changes is how wisely you spend it.

Now go capture a frame and find something to fix.
