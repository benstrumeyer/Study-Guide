# L05 — Why A Thousand Tiny Objects Can Crush The Frame

> **The waiter problem**: every object you ask the GPU to draw is a separate trip to the kitchen — batching is how you stop running back and forth a thousand times a meal.

**Tier:** Intermediate  ·  **Lesson handle:** On demand, read the draw-call/batch count for a scene, explain why it's high, and reduce it through instancing, atlasing, or merging materials — then show the before/after on both the counter and the frame time.

---

## Intuition

Picture a restaurant. You are the CPU, the kitchen is the GPU, and every dish that needs cooking is a mesh that needs rendering. Each time you want something cooked, you walk to the kitchen, hand the chef a ticket explaining exactly how to cook it (which pan, which seasoning, what temperature), wait for the chef to read the ticket and set up the stove, and only then does the actual cooking begin.

Now imagine your game has 800 bushes, each one its own separate dish. You make 800 trips. The chef spends more time reading tickets and resetting the stove between dishes than actually cooking. The dining room waits. The frame misses its budget.

A draw call is that trip to the kitchen. The ticket is the render state — the shader program, the textures, the blend mode, the depth settings. Every time any part of the ticket changes, the chef has to re-read it. Re-reading is expensive not because it is intellectually hard but because it means synchronizing two completely different processors running at very different speeds, draining pipeline buffers, and stalling.

Batching is the insight that if twenty bushes are all "the same dish" — same shader, same texture, same settings — you can hand the kitchen one ticket and say "make twenty of these." The stove stays hot, the setup happens once, the actual drawing happens twenty times in sequence without interruption. That's a 20x reduction in overhead for the same visual output.

GPU instancing goes one step further: instead of twenty separate draw calls collapsed into one, you hand the GPU a single call plus a buffer of twenty transformation matrices, and the GPU's own parallelism renders all twenty simultaneously with almost no extra cost.

This is the whole lesson compressed into one metaphor. The rest is just learning to read the receipt and understand which dishes are costing you the most trips.

---

## What's Actually Happening

### The CPU-GPU Pipeline and Why State Changes Hurt

Your game runs on two processors that are fundamentally different animals. The CPU is a fast, flexible, sequential thinker — it runs your game logic, scripts, physics, and AI. The GPU is an enormous parallel number-cruncher — it runs thousands of tiny shader programs simultaneously to color pixels and transform vertices.

For the GPU to draw anything, the CPU has to first configure it. That configuration is called the render state. It includes (at minimum):

- Which vertex and index buffers to read geometry from
- Which shader program to run
- Which textures to bind to which slots
- Which blend mode to use (opaque, alpha-blend, additive, etc.)
- Which depth and stencil settings to apply
- Which render target to write into

Changing any of these between draws requires the CPU to issue commands to the GPU driver, which may have to flush the GPU command buffer, drain in-flight work, and reprogram parts of the graphics pipeline. On modern APIs (Vulkan, Metal, DirectX 12) the programmer manages this explicitly and can batch commands efficiently. On older APIs (OpenGL, DirectX 11) the driver does more work invisibly, which is convenient but can be slow and unpredictable.

The critical insight: the draw call itself — the instruction to "draw these triangles now" — is not expensive. It is the state change preceding it that costs. If every draw call uses identical state, you can issue hundreds at negligible cost. If every draw call changes the shader, the texture, and the blend mode, each one carries a full pipeline reconfiguration penalty.

### What Counts as a Draw Call

One draw call corresponds to one call to an API like `glDrawElements`, `DrawIndexedPrimitive`, or `vkCmdDrawIndexed`. Each call draws one mesh (or one subset of a mesh) with the current render state.

In practice, every unique combination of (mesh + material) visible to the camera that cannot be collapsed with another generates at least one draw call. Often more, because:

- A mesh with three material slots generates three draw calls (one per material region)
- A skinned character with a complex shader may add several extra passes for shadows, outlines, or deferred lighting
- A transparent object usually cannot be batched with opaque objects because it needs a different blend state and draw order

Your profiler will show you the raw number. Unity calls the stat "Batches" (after engine-level batching has been applied) and separately shows "SetPass Calls" (state changes that required the GPU pipeline to be reconfigured). Unreal calls it "Draw Calls" in the GPU Visualizer. Godot shows it in the debugger viewport overlay. Whatever the label, the number you care about is: how many times did the CPU have to talk to the GPU this frame?

### Budget and Platform Reality

There is no universal safe draw call number, but the community has accumulated rough guidance based on real platform constraints:

- **Mobile (phones and tablets):** GPU drivers are slower, memory bandwidth is lower, thermal throttling is a real risk. Staying under 100–200 draw calls per frame is a common target. Some aggressive mobile titles target under 50.
- **PC and console:** Modern drivers and APIs are far more efficient. 1,000–2,000 draw calls is survivable if the individual draws are cheap, but this is not a license to ignore the problem. Many high-quality PC titles keep scene batches under 500 and rely on instancing to push density higher.
- **WebGL/WebGPU:** Browser overhead on top of driver overhead makes every call more expensive than native. Treat it closer to mobile.

These are not hard limits — they are starting points for investigation. If your frame is over budget, draw calls are one of the first things to check. If your draw call count is low but your frame is slow, the bottleneck is somewhere else (vertex count, fill rate, shader complexity, CPU work — all covered in adjacent rungs).

### Batching: Collapsing Multiple Draws Into One

The core mechanism of batching is: combine the geometry of multiple objects into a single vertex buffer and issue one draw call covering all of it.

The requirements for two objects to be batchable are strict:
1. They must use the **same material** (same shader, same textures, same shader parameters)
2. They must be in the **same render pass** (both opaque, or both in the same transparent layer — not mixed)
3. For static batching specifically, they must be marked as **static** (immovable) at bake time

Static batching (as Unity calls it, though the concept appears in every engine) pre-combines the world-space geometry of all static objects sharing a material into one large mesh at build or scene-load time. At runtime, that mesh is drawn in one call. The tradeoff: memory increases because the combined mesh is stored in addition to the originals, and static objects cannot move at runtime.

Dynamic batching (combining on-the-fly each frame) is available but has tight constraints. Unity's dynamic batching only works for meshes below ~900 vertices (the exact limit depends on the vertex attribute count and has changed across versions). Godot has similar constraints. Dynamic batching has CPU overhead because the geometry has to be combined in software every frame. For large or complex geometry, it is often slower than just drawing the objects separately. Use it knowingly, not as a default.

### GPU Instancing: One Call, Many Copies

GPU instancing is the premium tier of batching. Instead of combining geometry into one big mesh, you keep one copy of the geometry and issue a single draw call with an "instance count." The GPU runs the vertex shader once per vertex per instance, with each instance receiving its own transform matrix (and optionally its own color, texture index, or any per-instance data you want).

The requirements are simpler than static batching:
1. All instances must use the **same mesh**
2. All instances must use the **same material** (but per-instance properties can vary if the shader supports it)
3. The material/shader must have instancing enabled

The payoff is significant: 1,000 trees that are all the same mesh and material can render in one draw call (or a handful, depending on how the engine groups them). The GPU is doing all the parallelism for you.

Instancing does not help if every object uses a different mesh. You can't instance a knight and a barrel together. It also does not help if objects use different material parameter values (different colors, different textures) unless the shader is written to read per-instance buffers — which is possible and worth doing, but requires shader work.

```csharp
// Unity: one call renders every tree with the same mesh and material.
material.enableInstancing = true;

Matrix4x4[] transforms = new Matrix4x4[treeCount]; // one per instance
// ... fill transforms with each tree's position/rotation/scale ...

Graphics.DrawMeshInstanced(treeMesh, submeshIndex: 0, material, transforms, treeCount);
```

### Texture Atlasing: Collapsing the Material Boundary

The deepest reason draw calls explode in a real scene is usually not geometry — it's materials. Each unique texture or unique shader variation creates a batch boundary. Objects that share geometry but use different textures cannot be combined.

Texture atlasing solves this by combining multiple small textures into one large texture. Instead of ten 256×256 textures for ten props, you have one 1024×1024 atlas containing all ten props' textures arranged in a grid (or packed efficiently by a sprite packer). Every prop now uses the same texture, which means they all share the same material, which means they can batch.

The UV coordinates of each mesh are adjusted to point to their region within the atlas rather than to a standalone texture. This UV adjustment is typically done by the atlas packer tool, not manually.

Atlasing constraints and costs:
- The atlas must fit in GPU memory as a single texture. Typically 2048×2048 or 4096×4096 is the practical limit on mobile, larger on PC/console.
- All textures in the atlas must use the same format and compression settings.
- Mipmapping at the atlas level can bleed neighboring regions into each other at distance; atlases often use padding (a few pixels of empty space between regions) to prevent this.
- Runtime-generated or dynamic textures cannot be atlased with static ones.
- If objects in the atlas are never on screen together, atlasing wastes memory on textures you're not using.

Sprites in a 2D game are the canonical use case — a sprite atlas is exactly this idea applied to a game with hundreds of UI icons or character animation frames.

### Material and Shader as Batch Boundaries

Any two objects that differ in their material settings cannot be batched. This is worth stating plainly because it catches people off guard. If you have 50 instances of the same rock mesh, but each was given its own material instance with a slightly different color tint, those 50 rocks cannot batch — even if the underlying shader is the same. You've given each one a unique identity at the material level.

The fix depends on the engine and shader:
- Use a shader that reads per-instance color from a per-instance vertex attribute or instance buffer, so all 50 rocks share one material but differ in color at the shader level.
- Or accept the batching loss and decide whether the visual variety is worth the draw call cost.

Shader variants (a shader compiled with different preprocessor flags enabled) are also batch boundaries. In Unity, enabling a keyword on one material and not on another produces two incompatible shader variants, even if the base shader is the same file.

### Overdraw and Fill Rate

A draw call controls how many times the GPU visits a pixel, not just how many vertices it processes. Overdraw is when the GPU writes to the same pixel multiple times in one frame.

In an opaque scene, depth testing discards fragments behind already-drawn geometry, so overdraw is limited. In a transparent scene, every transparent layer must be drawn from back to front (because blending depends on what's already in the framebuffer), and depth testing cannot discard them early. Heavy use of particle systems, UI, fog volumes, or translucent foliage can cause the GPU to shade every pixel four, six, or ten times per frame.

Fill rate is the GPU's capacity to process pixels per second. On a high-resolution display with a complex shader, fill rate becomes the bottleneck before vertex count does. You see this when frame time increases with resolution but not with polygon count.

Signs of a fill rate problem:
- Frame time scales roughly with resolution (reducing resolution improves it significantly)
- The GPU profiler shows the fragment shader stage as the hot stage
- Particle systems and transparent geometry are heavy in the scene

Reducing overdraw means: render opaque geometry first (it blocks later draws via depth test), minimize transparent layer depth, simplify particle shaders, reduce particle density, and consider whether full-screen post-processing passes can be combined.

### Vertex Cost vs. Fragment Cost

Every triangle passes through two shader stages: the vertex shader (transforms each vertex from object space to screen space) and the fragment shader (determines the color of each pixel covered). These stages have different bottlenecks.

Vertex cost scales with polygon count. A mesh with 100,000 polygons versus one with 10,000 will cost roughly 10x in the vertex stage. This matters for hero assets and characters but is rarely the bottleneck in a typical game scene — GPUs are exceptionally fast at vertex processing.

Fragment cost scales with the number of pixels covered times the complexity of the shader. A simple unlit shader on a small object costs almost nothing. A complex PBR shader with multiple texture reads and a parallax offset calculation on a full-screen quad costs the entire screen's worth of fragments.

The draw-call problem lives mostly in the CPU-GPU communication overhead, not in the raw vertex or fragment work. But understanding vertex vs. fragment cost helps you distinguish: if reducing draw calls does not fix your frame time, the problem is inside the shaders, not in the call overhead.

### Transparency and Blending Cost

Transparent rendering is expensive for two reasons:

1. **No depth-test culling:** Transparent objects cannot be discarded by depth testing because they may need to blend with what's behind them. Every transparent fragment the GPU generates must be processed.

2. **Sort order dependency:** Alpha-blended transparency requires drawing from back to front so blending is mathematically correct. This sort must happen on the CPU every frame for dynamic transparent objects, which is CPU work; and the sorted order prevents instancing because objects with different depths must be interleaved.

Additive blending (used for fire, sparks, glow effects) avoids the sort order problem because it is order-independent (A + B = B + A), but still carries the no-depth-culling cost.

Where possible:
- Prefer alpha-test (clip) over alpha-blend for foliage and fences. Alpha-test is a binary discard at the fragment level; it works with depth testing and can be batched with opaque passes.
- Minimize the number of layered transparent objects.
- Collapse multiple transparent layers (like a UI with many overlapping semi-transparent panels) using render textures where it makes sense.

---

## The Workflow (copy this)

This is the exact sequence to diagnose and fix a draw call problem.

**Step 1: Establish baseline metrics.**

Open your engine's built-in stats overlay before touching anything. In Unity (Game view), click the Stats button. In Unreal, type `stat scenerendering` in the console. In Godot, use the Debugger > Monitors panel or enable viewport statistics. Record:
- Batches (or Draw Calls)
- SetPass Calls (or equivalent state-change count)
- Frame time in milliseconds (or FPS)

Write these down. They are your before numbers.

**Step 2: Identify the contributors.**

In Unity, use the Frame Debugger (Window > Analysis > Frame Debugger). It shows every draw call in sequence — you can click through them and see exactly which object triggered each one, what material it uses, and why batching broke (Unity will tell you: "not batched because mesh has too many vertices" or "not batched because materials differ"). This tool is the single most useful thing Unity has for draw call debugging.

In Unreal, use the GPU Visualizer (Ctrl+Shift+,) and look at the Scene Rendering breakdown. The `r.ShowFlag.DrawCallCounts` console variable and the Stat Unit / Stat SceneRendering overlays give counts per pass.

In Godot, the Rendering Debugger visible overlay and the remote profiler in the editor show individual draw calls.

Look for: many draw calls from the same type of object (a field of grass, a batch of props, a crowd of characters). That cluster is your target.

**Step 3: Check what's preventing batching.**

Ask for each cluster: are all these objects using the same material? If not, why not? Is it an inadvertent material instance per-object? Is it a different texture per object? Is the mesh marked static? Is it over the dynamic batching vertex limit?

**Step 4: Choose the right reduction technique.**

- Same mesh, same shader, many instances → **GPU Instancing** (fastest, lowest memory cost)
- Same shader, different textures → **Texture Atlas** to unify the textures, then instancing
- Static scene geometry, different meshes, same material → **Static Batching**
- Small meshes scattered in a dynamic scene → **Dynamic Batching** (but check the CPU overhead is worth it)
- Too many material slots per mesh → **Reduce submeshes**, consolidate material regions in your modeling tool

**Step 5: Apply and re-measure.**

After each change, record the same numbers from Step 1 again. Don't make five changes at once — you won't know which one helped. One change, measure, note the delta, move to the next.

**Step 6: Verify visual correctness.**

Batching and atlasing can introduce visual regressions: UV bleeding from atlas padding issues, sorting artifacts from changed draw order, lost per-instance properties. Walk the scene visually before calling it done.

---

## Produce the Artifact

Here is how to deliver the lesson handle in a real project or an interview setting.

**Scenario:** You inherit a scene. Your task is to open it, read the draw call count, explain why it is high, reduce it, and show before/after numbers on both the counter and frame time.

**Delivering it:**

Open the scene. Immediately run the engine with stats visible. Record: draw calls = X, frame time = Y ms.

Open the Frame Debugger (or equivalent). Spend two minutes scanning it for clusters. Pick the largest cluster — the one type of object contributing the most calls. Say aloud: "I see 340 draw calls from grass. Each grass blade is a separate object with its own material instance. They share the same mesh and the same base shader, so instancing is the right fix."

Enable instancing on the material. Enable "Enable GPU Instancing" in the material properties (Unity), or use a Niagara GPU particles system for the grass (Unreal), or enable instance rendering in the MultiMeshInstance in Godot. Re-measure: draw calls = X', frame time = Y' ms.

Report: "Draw calls dropped from X to X', a reduction of N%. Frame time dropped from Y ms to Y' ms, which is a Z ms savings."

If instancing alone is not enough, look at the next cluster. If it is a variety of props each with their own small texture, say: "These props all use the same PBR shader but different albedo textures. I'll atlas them." Pack the textures into one atlas (use the engine's Sprite Atlas or Texture Packer), re-assign UVs, update the material. Re-measure and report again.

The before/after on the counter and frame time is the proof. Numbers that move in the right direction, with a coherent explanation of why each change worked, is what delivers the lesson handle.

---

## Pitfalls

1. **Assuming draw calls are always the bottleneck.**
You open the profiler, see 1,200 draw calls, and immediately spend a week atlasing everything. Then you re-measure and frame time barely moved.
*Fix:* Always check the profiler first (as taught in L04). If the GPU is not the bottleneck, or if the GPU bottleneck is in the shader stage not the draw dispatch stage, reducing draw calls will not help. Confirm the diagnosis before the fix.

2. **Creating a texture atlas that is too large to fit in GPU memory.**
You combine 200 textures into a 16384×16384 atlas. The GPU has to page it in and out of VRAM constantly, which is slower than drawing with many smaller textures.
*Fix:* Keep atlases to a size that fits comfortably in your target platform's VRAM budget. On mobile, 2048×2048 or 4096×4096 is a realistic ceiling. Split by usage group (one atlas for vegetation, one for props, one for characters) rather than one giant atlas for everything.

3. **Dynamic batching objects that are too large.**
You enable dynamic batching expecting it to collapse 50 barrels per frame, but the barrel mesh is 2,000 vertices. Dynamic batching ignores it silently, and you wonder why draw calls are unchanged.
*Fix:* Check the vertex count limit for your engine's dynamic batching implementation. In Unity it is roughly 300 vertices for a mesh with a single UV channel (the limit decreases as vertex attribute count increases). For large geometry, use static batching or instancing instead.

4. **Accidentally giving each object a unique material instance.**
You drag a material onto 100 rocks in the scene. Each drag creates a separate material instance. Or your code calls `renderer.material` (in Unity) instead of `renderer.sharedMaterial`, which creates a per-object material clone at runtime.
*Fix:* In Unity, always use `renderer.sharedMaterial` unless you genuinely need per-object material mutation. Check the Scene view for material instance counts. In the Frame Debugger you will see "not batched: material differs" as the reason — that tells you to look for accidental instancing.

5. **Over-batching transparent objects.**
You combine all your transparent objects into one draw call expecting a win. Now they render in the wrong order and alpha blending produces visual garbage.
*Fix:* Transparent objects must be sorted back-to-front before drawing. Batching disrupts that sort. Do not batch transparent objects unless you are using an order-independent blending technique (like OIT — Order Independent Transparency) or additive blending, which is sort-order-agnostic.

6. **Atlasing textures that have very different mipmap needs.**
You put a tiny detail texture and a large hero texture in the same atlas. At distance, the mipmap level for the atlas is chosen based on the largest object using it, which means the detail texture gets too high a mipmap level and wastes bandwidth.
*Fix:* Group textures into atlases by display size similarity. Objects that always appear at roughly the same scale belong in the same atlas; objects that span wildly different scales should be in separate atlases.

7. **Counting draw calls without distinguishing shadow passes.**
Your shadow-casting lights double or triple your draw call count because every shadow caster is re-rendered per shadow map. You fix the main pass but ignore shadow passes, and the count is still high.
*Fix:* Look at both the shadow pass draw calls and the main pass separately in your profiler. For the shadow pass, reduce the number of dynamic shadow-casting lights, shrink shadow distance, or use static baked shadows for objects that don't move.

8. **Forgetting to test on the actual target platform.**
Your optimization looks great on a dev PC with a modern GPU. You ship to mobile and it's still slow.
*Fix:* Always profile on the target hardware. Mobile GPUs have different bottleneck profiles — they are more fill-rate and bandwidth limited, and their drivers are slower at handling state changes. An optimization that helps on PC may not move the needle on mobile, and vice versa.

---

## Terms Used

- **Draw call:** A single command from the CPU to the GPU to draw a set of triangles using the current render state. The unit of work that batching aims to reduce.
- **Render state:** The full configuration of the GPU pipeline at the moment of a draw call: shader, textures, blend mode, depth mode, and render target. Changing render state is expensive because it requires driver work and pipeline reconfiguration.
- **State change (SetPass call):** A render state change that forces the GPU driver to reconfigure the pipeline. These are the actual expensive events; draw calls that share state can follow each other cheaply.
- **Batching:** Combining multiple objects into a single draw call by merging their geometry or issuing one call for multiple identical meshes.
- **Static batching:** Pre-baking the combined geometry of all static (non-moving) objects that share a material into a single mesh at build/load time. Reduces draw calls at zero runtime CPU cost; increases memory.
- **Dynamic batching:** Combining small meshes at runtime each frame into a single draw call. Has CPU overhead; limited by vertex count per mesh.
- **GPU instancing:** Drawing many copies of the same mesh in a single draw call by passing per-instance data (transform matrices, colors, etc.) in a buffer. The GPU parallelizes the work across all instances.
- **Material:** The combination of a shader program and its input parameters (textures, colors, floats). Objects must share the same material to be batched.
- **Shader variant:** A version of a shader compiled with specific preprocessor keywords enabled. Two objects using different variants of the same shader file cannot batch together.
- **Texture atlas:** A single large texture containing multiple smaller textures packed together, allowing objects that would otherwise use different textures to share a single material.
- **UV coordinates:** Per-vertex 2D coordinates that map from model space to texture space, telling the shader which part of a texture to sample. Atlas packing adjusts UVs to point to sub-regions of the atlas.
- **Overdraw:** Rendering the same pixel multiple times in a frame. Worst in transparent layers, where depth testing cannot discard hidden fragments early.
- **Fill rate:** The GPU's capacity to process pixel-sized fragments per second. The bottleneck when shader complexity or overdraw is high relative to GPU power.
- **Vertex shader:** The GPU shader stage that transforms each vertex (position, normal, UV) from object space to clip space. Scales with polygon count.
- **Fragment shader (pixel shader):** The GPU shader stage that determines the final color of each pixel covered by a triangle. Scales with pixels covered times shader complexity.
- **Alpha-blend transparency:** A blending mode where the fragment's color is mixed with the existing framebuffer color based on an alpha value. Requires back-to-front sort order and prevents depth-test culling.
- **Alpha-test (clip):** A discard mode where fragments below an alpha threshold are thrown away entirely. Works with depth testing, can batch with opaque passes, no sort order needed.
- **Additive blending:** A blend mode where the fragment's color is added to the framebuffer (no mix, no sort order dependency). Common for fire, sparks, and glow.
- **Submesh:** A region of a mesh assigned to a different material. Each submesh generates its own draw call. Reducing submeshes per mesh reduces draw calls.
- **Frame Debugger (Unity):** A Unity editor tool that captures and replays a frame's draw calls one by one, showing which object triggered each call and why batching was or was not applied.
- **GPU Visualizer (Unreal):** An Unreal editor tool that breaks down GPU time per rendering pass and shows draw call counts per category.
- **Depth test:** The GPU check that discards a fragment if something closer has already been written to that pixel. Enables opaque overdraw elimination.

---

## Going Deeper

**Practice before you move on:**

1. Open any scene you have available (in Unity, Unreal, Godot, or any engine you use). Record the baseline draw call count. Find the single object type contributing the most draw calls. Apply one of the three techniques from the lesson handle (instancing, atlasing, or material consolidation) and record the before/after. Do this in a real project, not a toy scene — the friction of real data is the whole point.

2. In the Frame Debugger (or equivalent), step through every draw call in a frame and categorize them: shadow passes, opaque, transparent, UI, post-processing. Build a mental model of where your calls are going before you try to cut them.

3. Take a prop with three material slots. In your modeling tool (Blender, Maya, whatever you use), consolidate it to one material slot, combine the textures into an atlas manually, and bring it into the engine. Observe the draw call change. This manual step teaches you what atlas tools do automatically and when they cannot help.

4. Deliberately break batching — give 10 identical objects 10 different material instances — then watch the draw call count rise. Understand the mechanism from both directions.

**Recommended reading:**

Look up your engine's official documentation on GPU instancing and its batching system. Unity's "Draw Call Batching" manual page and Unreal's "Instanced Static Meshes" documentation are both well-written and accurate about limits and tradeoffs. Read them with the skeptical eye of someone who has now done this work themselves — you will notice details you would have skipped before.

---

**What comes next — bridging to L06:**

You have now reduced how many times the CPU talks to the GPU per frame. But there is a parallel problem happening on the CPU side: every frame, your game is creating and destroying objects in memory. Each new particle, each pooled projectile, each dynamic string built for a UI label — these are allocations. And in a language with automatic memory management (like C# in Unity or GDScript in Godot), allocations accumulate into garbage. When the garbage collector runs, it can pause your game for several milliseconds — long enough to drop frames, stutter the animation, and spike the profiler in ways that look unrelated to garbage at first glance.

L06 is about allocations and garbage collection: what triggers them, how to spot them in the profiler (hint: you will see sudden unexplained frame spikes that appear on no particular pattern), and how to eliminate them through object pooling, struct-vs-class choices, and careful API use. The draw call work you just did has made your renderer efficient; now we make the CPU equally clean.
