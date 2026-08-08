# L10 — The Whole World, In Budget: Blockout, Lighting, Optimization, and Judgment

> **The level is a budget, not an art project**: every triangle, shadow, and draw call you add is a withdrawal — ship when the balance is still positive.

**Tier:** Master  ·  **Lesson handle:** Blockout, light, populate, and optimize a small playable level to a stated frame-time budget — making and defending choices about baked vs real-time lighting, culling, LOD, and batching, and profiling to prove you actually hit the target.

---

## Intuition

Imagine you are staging a theatre production. The audience will only ever see what fits inside the proscenium arch — everything beyond it is invisible waste. Inside that arch you have a lighting budget: you can afford eight spotlights running at full power, or sixteen running at half power, or one enormous theatrical rig that fills the stage with pre-recorded light from a film shoot (so it costs almost nothing at show time, because all the computation happened last week during rehearsal).

Everything on stage needs to look good from the seats, not from a ladder six inches away. So you use oversized printed backdrops for the distant countryside — level of detail in real life. And you group every prop in each scene together backstage so stagehands can wheel entire sets on and off in seconds — that is batching.

The director's job is not to pick the most beautiful choice for each decision in isolation. It is to make every choice *in relation to everything else* so the show runs on time, looks coherent, and does not burn the building down. You are that director.

A 3D level is no different. The GPU is your crew. Frame time is the show's running time per night. Profiling is your tech rehearsal. Shipping is opening night. The only wrong answer is a show that does not run.

---

## What's Actually Happening

### The Frame-Time Budget

A game running at 60 fps has exactly 16.67 milliseconds per frame. At 30 fps you get 33.33 ms. That is the entire frame-time budget — for physics, audio, scripts, rendering, swap, and every other system. The rendering portion is typically the tightest constraint, so experienced developers set a *render time target* before they do anything else. A common choice for a mid-fidelity PC game targeting 60 fps is 8–10 ms for rendering, leaving headroom for other systems and for the fact that real hardware has variance.

Every technique in this lesson is a tool for fitting your visual ambition inside that number.

### Scene Composition and Spatial Layout

The scene graph is a tree (or directed acyclic graph in some engines). Every node carries a transform — position, rotation, scale — and possibly mesh, light, collider, and script components. The GPU does not see this tree; it sees a flat list of draw calls. The engine's job is to convert the tree into that list as cheaply as possible. Your job as a level designer is to build the tree so that conversion is fast and the draw list is short.

**Spatial hierarchy matters.** Group objects that always move together under a shared parent so a single transform update cascades. Group objects that are spatially co-located so the culling system can cheaply test the group's bounding volume before deciding to draw any member. A flat scene with ten thousand individually rooted objects is legal but expensive to traverse every frame.

**Modularity scales.** Build your world from a vocabulary of reusable modular pieces — wall tiles, corner caps, door frames, pillar bases — rather than bespoke one-off meshes. This is not just an art pipeline concern; it is a performance concern, because identical meshes sharing a material can be batched or GPU-instanced into a single draw call regardless of how many times they appear.

### Greyboxing / Blockout

Greyboxing (also called blockout or whiteboxing) is the practice of building a level entirely from untextured placeholder geometry before committing to final art. You use cubes, ramps, cylinders — primitives that communicate *space and scale* without communicating *appearance*.

Why do this first? Because spatial layout is the hardest thing to change late. A corridor that is six metres wide plays completely differently from one that is four metres wide. A ceiling at three metres versus five metres changes the feel of a room in ways that no texture swap can fix. Blockout lets you iterate on these decisions in minutes rather than days, with a character controller (from L09) walking through the space as your primary test.

A good blockout pass answers:
- Can the player navigate from start to finish without confusion?
- Do the sightlines and engagement distances match the intended gameplay?
- Are the verticality and cover placement right?
- Does the scale feel right relative to the player capsule?

Only when a blockout is *fun to walk through* should you begin replacing cubes with final geometry.

### Organizing the Scene Graph at Scale

When a level has thousands of objects, an unorganized scene graph becomes a maintenance problem and a performance problem simultaneously. Standard practice:

**Logical grouping by type.** Keep all static geometry in one subtree, all dynamic objects in another, all lights in a third. This is not just tidiness — many engines let you apply culling and batching rules per-group.

**Static vs. dynamic flags.** Marking an object as *static* tells the engine it will never move at runtime. This unlocks baked lighting, static batching, and pre-computed occlusion. Marking everything dynamic because it is "safer" is one of the most common beginner performance mistakes. A barrel that you *could* knock over but statistically never do is a dynamic object. A decorative vase on a shelf that never moves should be static.

**Naming conventions.** `SM_WallTile_A_01`, `LIGHT_SunKey`, `ENV_Foliage_Tree_Large`. Spending thirty seconds on naming saves hours of profiling confusion when you are staring at a flame-graph at midnight trying to figure out which object is blowing your draw call budget.

**Prefabs / scenes as composition units.** Modern engines (Unity, Godot, Unreal's level instances) let you define self-contained subscenes or prefabs and nest them inside a parent level. A "market stall" prefab bundles its geometry, lights, collision, and scripts. You place it ten times and get ten instances. This is composition at the design level, and it maps directly to instancing at the GPU level.

### Lighting Strategy: The Core Tradeoff

Lighting is the most visually impactful system in your scene and frequently the most expensive. There are two philosophically different approaches, and most real projects use a mixture.

**Baked global illumination (GI).** You run a lightmapper — Lightmap baking in Unity, Lumen with static light baking in Unreal, or a third-party tool like Bakery — *before* the game ships. The lightmapper traces many rays per texel of a lightmap texture, computing indirect bounces, soft shadows, ambient occlusion, and colour bleeding. The result is stored in textures that are sampled cheaply at runtime. Cost at runtime: essentially zero for shadows and GI. Cost at bake time: seconds to hours depending on scene complexity and quality settings.

Trade-offs of baked lighting:
- Looks excellent even on low-end hardware.
- Cannot respond to dynamic changes — a door that opens and closes cannot realistically change the light in the adjacent room.
- Requires lightmap UVs on every static mesh (a second UV channel with no overlapping, no wrapping).
- Long iteration times: you change the sun angle and wait twenty minutes to see the result.
- Memory cost: lightmap textures can be large.

**Real-time lighting.** Lights evaluated every frame using rasterization-based approximations (shadow maps, screen-space ambient occlusion) or ray tracing (hardware RT on modern GPUs). Responds to every dynamic change. Expensive — a single shadow-casting directional light may cost 1–3 ms on its own.

**The hybrid approach used by most shipped games.** One or two real-time lights with shadows for the dominant directional light (sun or moon). All other lights are baked, or are point/spot lights with shadows *disabled* and approximate range-based falloff only. Light probes placed throughout the scene capture baked indirect lighting and apply it to dynamic objects (characters, physics props) that cannot sample lightmaps. Reflection probes capture a 360° cubemap of the environment at a point in space and provide specular reflections for nearby surfaces.

**Baked vs. real-time decision rule of thumb:**
- Outdoor daylight scenes with a moving sun → consider fully real-time or a precomputed sky + baked GI hybrid.
- Indoor levels with static architecture and a fixed time of day → bake everything, use real-time only for dynamic gameplay lights (muzzle flash, torch the player carries).
- Levels with day/night cycles → real-time sun, baked everything else, or a mix of baked time-of-day snapshots blended at runtime.

### Performance Budgeting

Before you profile, you need a budget. Pick specific numbers and write them down. A sample budget for a mid-fidelity 60 fps PC game:

| Category | Budget |
|---|---|
| Total render time | 10 ms |
| Draw calls | 800–1200 |
| Triangle count (on-screen) | 500k–1.5M |
| Shadow map passes | 1 directional + 0–2 spot |
| Lightmap texture memory | 64 MB |
| Total GPU memory | 2 GB |

These numbers are not universal truths — they are *commitments* you make so you can evaluate every subsequent choice against them. A mobile game has a tenth of these budgets. A high-end cinematic game has five times them.

### Draw Calls, Batching, and Instancing

A draw call is a command the CPU sends to the GPU: "draw this mesh with this material at this transform." There is overhead for each call — state changes, validation, command buffer encoding. On modern APIs (Vulkan, Metal, DirectX 12) this overhead is lower than on older APIs, but it never reaches zero.

**Static batching.** At build or load time, the engine merges multiple static meshes that share a material into a single combined mesh. One draw call instead of N. Trade-off: the combined mesh lives entirely in GPU memory with no instancing savings; if you use the same brick tile a hundred times, you pay for a hundred copies of its geometry in memory.

**GPU instancing.** Instead of batching geometry, you send the mesh *once* and tell the GPU: "draw this mesh at these 100 transforms." The GPU runs the vertex shader once per instance. Draw call cost: one, regardless of instance count. Memory cost: one copy of the mesh. This is the right choice when you have many copies of the same mesh. Most engines support this automatically when the conditions are met (same mesh, same material, same material property values — or with instanced property blocks for per-instance colour variation).

**Dynamic batching.** For small meshes that are not static (skinned characters, physics objects), the CPU can merge them every frame before submission. This has CPU-side cost proportional to vertex count and is generally avoided for meshes above a few hundred vertices. Modern engines often recommend replacing dynamic batching with GPU instancing or SRP Batcher (Unity) / Nanite (Unreal) instead.

**The SRP Batcher (Unity) and similar systems.** Rather than merging geometry, these systems reduce the cost of *material setup* by caching GPU state per shader variant. Objects using the same shader submit with minimal per-draw overhead even if they use different material property values. This is complementary to instancing, not a replacement.

**Unreal's Nanite.** A virtualized micropolygon geometry system that streams and rasterizes geometry at the pixel level rather than per triangle. It largely sidesteps the triangle budget for *static, opaque geometry* — but is not free, has memory implications, and does not help with transparency, dynamic objects, or mobile targets. Knowing Nanite exists is important; understanding what it does *not* fix is what separates a skilled engineer from someone who cargo-cults settings.

### Level of Detail (LOD)

A stone column one hundred metres away occupies perhaps forty pixels on screen. Drawing it with forty thousand triangles is waste. LOD is the practice of substituting a simpler mesh (LOD1, LOD2, LOD3...) as the object moves away from the camera, with the transition triggered by screen-space size (pixel coverage) rather than world-space distance.

**Setting LOD transitions.** The transition distance should be tuned so the switch is imperceptible at normal play speeds. A good heuristic: the LOD1 mesh should be visually indistinguishable from LOD0 at the distance where the switch triggers. Test by standing at the switch point and comparing, not by flying past at debug speed.

**LOD generation.** Most 3D DCC tools (Blender, Maya, 3ds Max) and many engines can generate LODs automatically via mesh simplification. Automatic LODs are a useful starting point but often need artist review for high-profile hero props — the simplifier may collapse details that read strongly at medium range.

**Imposter / billboard LODs.** At extreme distance, replace the full 3D mesh with a flat quad (or octahedral shell of quads) displaying a pre-rendered image of the object from multiple angles. Trees and rocks at vista range are the canonical use case. The transition distance is generally far enough that the pop is invisible in motion.

**LOD and lighting.** If your mesh uses baked lightmaps, each LOD needs its own UV2 layout and a bake pass. This is a workflow overhead cost — plan for it.

### Frustum and Occlusion Culling

**Frustum culling.** The engine computes the view frustum — the pyramid-shaped volume in front of the camera — and skips any object whose bounding volume does not intersect it. This is fast and handled automatically by every serious engine. You rarely need to think about it explicitly, but you can influence it by keeping bounding volumes tight (no bloated AABB from mesh pivot errors) and by grouping objects so the frustum test prunes entire subtrees cheaply.

**Occlusion culling.** Frustum culling does not help when you are standing in a city looking at a wall — everything behind the wall is still inside the frustum. Occlusion culling skips objects the camera cannot see because something opaque is in front of them.

Two main flavours:

*Pre-computed occlusion (PVS-based).* At bake time, the engine divides the level into cells and pre-computes which objects are potentially visible from each cell. At runtime, looking up the current cell's PVS is near-free. Works only for static scenes; any dynamic layout change invalidates the data. Unity's Umbra-based occlusion baking and Unreal's precomputed visibility volumes use this approach.

*GPU-driven occlusion (HZB, hierarchical Z-buffer).* The depth buffer from the previous frame is mip-chained into a hierarchy. The current frame's object bounding boxes are tested against this hierarchy on the GPU to predict occlusion. Highly scalable, handles dynamic scenes, but has a one-frame lag (objects behind fast-moving occluders can appear for one frame). Unreal uses this by default for its Nanite pipeline and in the base renderer.

**Occlusion culling and open outdoor levels.** Pre-computed occlusion is hard to apply to open worlds with distant horizons. The standard solution is distance-based culling (cull objects beyond a max draw distance) combined with LOD aggressively switching to imposter/invisible at long range, plus terrain LOD systems that sample heightmaps at decreasing resolution.

### Level Streaming

A single large level loaded all at once may exceed memory budgets or cause unacceptable load times. Level streaming divides the world into zones (sublevels, tiles, chunks) that load and unload based on player proximity.

**Additive loading.** The persistent level holds gameplay systems, player spawn, and global state. Sublevels for geometry and lighting load additively into the same runtime space. The player sees a seamless world; the engine is streaming in and out. Unreal's World Composition and Unity's Addressables with additive scene loading both enable this pattern.

**Loading triggers.** Place load/unload triggers conservatively — load a sublevel when the player is still one "travel corridor" away from needing it. Unloading should be delayed by several seconds after the player leaves the trigger to prevent rapid load/unload oscillation if the player lingers near a boundary.

**Streaming and lighting.** Each streamed sublevel may have its own baked lightmap data. The engine must integrate the incoming lightmaps correctly, which can cause light seam artifacts at sublevel boundaries. Mitigate with overlapping lightmap seam compensation or by designing the level so join boundaries fall in naturally dark or transition areas.

### Navigation Meshes and Pathfinding

From L09 you know how the player moves. NPC enemies and companions also move, but they cannot use a physics-based character controller in isolation — they need a *navigation mesh* (navmesh) to understand which regions of the level are traversable.

**What a navmesh is.** A simplified polygon mesh that covers all walkable surfaces in the level. Generated by the engine's navmesh baker, which voxelizes the scene geometry and carves out non-walkable areas (steep slopes, gaps, ledges). The result is a navigation graph over which pathfinding algorithms (A* is canonical, but most engines ship more sophisticated variants) can find optimal paths.

**Navmesh parameters that matter:**
- *Agent radius* — determines how close to a wall or obstacle the navmesh extends. Set this to your NPC capsule radius or you will get agents walking through corners.
- *Agent height* — carved from any geometry below this height, preventing agents from pathfinding through low doorways.
- *Max slope* — walkable incline angle. Match your player controller's max slope from L09 for consistency.
- *Step height* — largest vertical step an agent can ascend without a ramp.

These four numbers are the entire bake configuration, and they should trace directly back to the character controller's capsule from L09:

```json
{
  "agentRadius": 0.4,
  "agentHeight": 1.8,
  "maxSlopeDegrees": 45,
  "stepHeight": 0.3
}
```

*Mismatch these against the player capsule's radius and slope limit and NPCs will path through corners the player cannot fit through.*

**Off-mesh links.** Connections the baker cannot infer automatically — jumping across a gap, climbing a ladder, teleporting through a portal. Added manually or procedurally. Without them, NPCs will not use shortcuts the player can freely take.

**Dynamic navmesh updates.** When a door opens or a physics object blocks a corridor, the navmesh needs to update locally. Most engines support local re-baking of a dirty region at runtime, but this has a CPU cost. Minimize dynamic updates by keeping most level geometry static.

**Navmesh and streaming.** Each streamed sublevel needs its own navmesh data. At streaming boundaries, adjacent navmesh tiles must stitch together so agents can path across the boundary. Test this explicitly — boundary stitching failures are a classic shipping bug.

### Profiling to Find the Real Bottleneck

A scene that runs at 45 fps when you want 60 is losing roughly 5.5 ms somewhere. The worst thing you can do is guess. The second worst thing is "optimize" the wrong system and gain zero fps.

**The profiling methodology:**
1. Run the game on the *target hardware* (or the lowest-spec target hardware you support). Desktop profiling on your developer machine does not count.
2. Use the engine's built-in profiler (Unity Profiler, Unreal Insights, Godot's profiler) to get a flamegraph of per-frame time.
3. Identify whether you are *CPU-bound* or *GPU-bound*. This distinction determines which techniques matter. A scene that is GPU-bound will not improve from reducing C# script overhead. A scene that is CPU-bound will not improve from switching to a cheaper shader.
4. If CPU-bound, identify the hot path: is it transform updates? Physics? Culling? Script callbacks? AI?
5. If GPU-bound, identify the hot pass: is it shadow map rendering? The G-buffer fill pass? Post-processing? Resolve with GPU-specific profiling tools (RenderDoc, PIX, Xcode GPU Capture, NSight Graphics).

**GPU-bound heuristics.** If your frame time is consistently near your budget but frame *variance* is low, you are likely GPU-bound. If frame time is stable but suddenly spikes when you look at a specific area, that area has a localized bottleneck (a complex shader, a shadow caster cluster, a particle system).

**CPU-bound heuristics.** If the GPU is frequently idle while the CPU is working (visible in GPU profiler as "CPU stall" bubbles), you are CPU-bound. Common CPU culprits: too many draw calls (CPU overhead per call), too many scripts running per frame, overly broad physics queries.

```mermaid
flowchart TD
    A["Frame time over budget"] --> B{"Is the GPU idle,<br/>waiting on the CPU?"}
    B -->|Yes| C["CPU-bound —<br/>profile transforms, physics, culling, scripts"]
    B -->|No, GPU stays busy| D["GPU-bound —<br/>profile shadow maps, G-buffer fill, post-process"]
    C --> E["Fix the hot path, re-measure"]
    D --> F["Fix the hot pass, re-measure"]
```

*The first branch in any profiling session — CPU-bound and GPU-bound fixes do not overlap, so guessing which one you have wastes the whole session.*

**Do not optimize blindly.** Profile, form a hypothesis ("I think this particle system is the GPU bottleneck"), test the hypothesis (disable the particle system and measure), confirm the gain, then fix the root cause. Repeat.

### Cross-Engine Tradeoffs and Choosing the Right Technique

There is no single right answer to "baked or real-time?" or "static batch or GPU instance?" The right answer is the one that fits your target hardware, your team's iteration time, and your visual goals. Here is a decision framework:

**Bake when:**
- Lighting is architecturally static (interior levels, fixed-time-of-day exteriors).
- You are targeting lower-end hardware (mobile, last-gen consoles, integrated graphics).
- Visual quality and predictability matter more than iteration speed.
- You have a dedicated lighting artist who manages bake times.

**Go real-time when:**
- The environment changes at runtime (day/night, destructible geometry, opening structures).
- Iteration speed is critical and you are still in early development.
- You are on high-end hardware with GPU ray tracing available (Lumen, RTGI in Unreal 5 on PS5/Series X/RTX class PC).
- Your scene is primarily outdoor and open, where baked indirect lighting is harder to maintain.

**GPU instance when:**
- You have many identical meshes (trees, barrels, soldiers, floor tiles).
- The mesh is medium-to-large (above ~100 vertices, where dynamic batching's CPU cost is prohibitive).
- You need per-instance variation (colour, damage state) — most engines support instanced property buffers.

**Static batch when:**
- You have many *different* meshes sharing a single atlas material.
- Objects are small and numerous (rubble, debris, tiny props).
- You want a simple one-time setup with no per-frame CPU cost.

**LOD always, everywhere.** There is no scenario where hero assets at full complexity should be visible at arbitrary distance. Even AAA games with massive budgets use aggressive LOD chains — they just have more LOD levels and push the transitions further.

---

## The Workflow (copy this)

This is the complete workflow from empty scene to playable, optimized level. Follow these phases in order.

**Phase 0 — Define the budget (before you open the engine)**

Write down:
- Target fps and frame-time budget (e.g., 60 fps, 8 ms render time)
- Target hardware specification (e.g., GTX 1060, 8 GB RAM)
- Maximum draw call budget (e.g., 1000)
- Maximum on-screen triangle budget (e.g., 1M)
- Lighting strategy decision: baked, real-time, or hybrid? (Pick now. Reversing this decision mid-production is expensive.)

**Phase 1 — Blockout**

1. Create a new empty scene. Add only a ground plane, basic lighting (one directional light, ambient), and your character controller from L09.
2. Using only engine primitives (cubes, ramps, cylinders), rough in the spatial layout. Focus on: play area shape, key navigational waypoints, verticality, chokepoints.
3. Play-test the blockout. Walk through it. If it is not fun or clear to navigate at this stage, iterate now.
4. Confirm scale is correct: doorways should be 2–2.2 m tall, ceilings at least 2.5 m for indoor spaces, corridors at least 1.5 m (wider for two agents side by side).
5. Do not proceed until the blockout plays correctly.

**Phase 2 — Replace blockout geometry with final art**

1. Import modular art assets. Replace blockout pieces section by section, not all at once — you want to catch scale and fit issues early.
2. Mark everything that will never move at runtime as *static* (tick the Static flag in Unity, set Mobility to Static in Unreal, mark as static body in Godot).
3. Set up material atlases where possible: a single texture sheet used by many different mesh types means they can share a material and therefore batch or instance together.
4. Assign LODs to all hero meshes. At minimum: LOD0 (full), LOD1 (~50% triangles), LOD2 (~10% triangles), LOD3 (imposter or culled).

**Phase 3 — Lighting setup**

1. Place your dominant directional light (sun/moon). Set shadows to cascade shadow maps with 3–4 cascades for outdoor, or 1–2 for tight indoor.
2. Add fill lights (sky light, ambient probe, or HDRI sky) to approximate indirect sky contribution.
3. If baking: set all non-dominant lights to baked. Configure lightmap resolution per mesh (higher for hero surfaces visible up close, lower for distant or small props). Bake a low-quality preview pass.
4. Place reflection probes at key specular highlight locations: shiny floor areas, wet surfaces, metallic props.
5. Place light probes (or use automatic probe volume placement) throughout the navigable space so dynamic objects receive correct indirect lighting.
6. Iterate: walk through the baked scene and identify areas that look flat, over-lit, or incorrect. Adjust emissive surfaces, probe placement, or lightmap resolution. Bake again.

**Phase 4 — Navmesh and gameplay systems**

1. Bake the navmesh. Inspect it for gaps at ledges, missing coverage under archways, and incorrect slope culling.
2. Add off-mesh links for jumps, ladders, or any traversal the baker missed.
3. Place NPC spawn points and test pathfinding between key locations. Verify agents do not clip geometry or get stuck.
4. Add gameplay objects: collectibles, triggers, interactive props. Integrate with your gameplay systems from earlier rungs.

**Phase 5 — Profile and optimize**

1. Run the game on target hardware. Open the built-in profiler. Note the baseline frame time.
2. Check draw call count. If over budget, identify which objects contribute most. Group candidates for static batching or GPU instancing.
3. Check GPU timing per pass. Identify the most expensive pass (shadow maps? geometry? post-process?). Reduce the most expensive pass first.
4. Enable occlusion culling if not already active. Measure the improvement. If the scene is mostly open and occlusion culling gains less than 5%, the overhead may not be worth it — assess per-scene.
5. Verify LOD transitions are working correctly in the profiler's LOD visualization mode. Adjust transition distances until on-screen triangle count stays inside budget.
6. If CPU-bound on draw calls, convert eligible objects to GPU instances or static batches. Re-measure.
7. Repeat until frame time is inside budget. Record your final numbers.

**Phase 6 — Polish and final validation**

1. Do a full walkthrough looking for: light leaks (indirect light bleeding through thin walls), UV seams visible at medium range, navmesh gaps, LOD pop visible at normal walking speed.
2. Stress-test: place the camera at the worst-case viewpoint (maximum visible geometry, multiple shadow-casting lights in frame) and confirm the frame time still holds.
3. Document your budget usage: draw calls used / budget, frame time used / budget, lightmap memory used / budget.

---

## Produce the Artifact

To deliver this lesson's handle, you need to be able to sit down with another engineer or a tech lead and *walk them through* a level you built, answering specific technical questions about every choice you made. Here is the self-check.

**Step 1 — Build the level.**

Using whatever engine you are currently working in (Unity, Unreal, Godot), create a small playable level. Suggested scope: an interior space of three to five interconnected rooms, or an outdoor courtyard with surrounding walls. One navigable character. At least one NPC with pathfinding.

State your frame-time budget before you start. Write it on a sticky note.

**Step 2 — Make and document your lighting decision.**

Write one paragraph explaining: did you bake, go real-time, or use a hybrid? *Why?* What would the alternative have cost you in either runtime performance or iteration time?

**Step 3 — Implement at least two performance techniques.**

Implement at least two from this list:
- GPU instancing (replicate an object at least 10 times and verify it issues one draw call, not N)
- Static batching of a group of small props sharing an atlas material
- LOD chain on your most complex mesh (at least LOD0 and LOD1)
- Occlusion culling bake (verify objects behind an opaque wall are culled from the draw call list)

For each technique, record: what was the draw call count or frame time before, and what is it after?

**Step 4 — Profile and prove your budget.**

Run the profiler. Take a screenshot of the profiler output showing you are inside your stated frame-time budget. Identify the single most expensive GPU pass in your scene. Write one sentence explaining why it is the most expensive and whether you chose to accept that cost or optimize it further.

**Step 5 — Defend a tradeoff under questioning.**

Ask yourself (or have someone ask you): "Why didn't you use fully real-time lighting?" or "Why isn't the entire scene GPU-instanced?" Answer honestly. A good answer acknowledges the tradeoff explicitly: "I used baked lighting because this scene has a fixed time of day and the target hardware is mid-range; real-time GI on this hardware would cost about 4 ms more per frame, which I cannot afford. The cost is that the door in room two does not cast a dynamic shadow when it opens — I decided that was an acceptable visual compromise given the gameplay context."

That kind of answer is what separates a senior developer from a junior one. Juniors optimize everything they know how to optimize. Seniors optimize what the profiler says to optimize and leave the rest alone.

---

## Pitfalls

**1. Lighting everything as dynamic "because it's easier to iterate."**
Dynamic lights with shadows are expensive. Three shadow-casting point lights in a small indoor room can cost 4–6 ms on mid-range hardware, blowing your entire render budget on lighting alone.
*Fix:* Make a lighting strategy decision in Phase 0. Use dynamic shadows only for the one or two dominant lights in your scene. Convert everything else to baked or unshadowed real-time.

**2. Not flagging static objects as static.**
Geometry that could batch or participate in baked GI will not, because the engine thinks it might move. This is the most common reason a "simple" scene has thousands of draw calls.
*Fix:* After finalizing level geometry, audit the scene for any object with the Static flag (or Mobility = Static in Unreal) set incorrectly. In Unity, the Scene view's Draw Mode > Baked Global Illumination will show which objects are not contributing to the bake.

**3. Skipping the blockout phase.**
Jumping straight to placing final art means spatial errors are expensive to fix — you have to redo art, lightmaps, navmesh, and collision for every revision.
*Fix:* Never skip blockout. Even if it feels slow, spending one day in blockout saves a week of rework.

**4. Optimizing before profiling.**
Instancing everything, baking everything, adding LODs to every pebble — then discovering the actual bottleneck is a single 2048×2048 post-process effect that costs 7 ms.
*Fix:* Profile first. Always. Optimization effort is only valuable when it is applied to the actual bottleneck.

**5. Setting LOD screen-size thresholds by feel rather than measurement.**
LOD transitions set too aggressively (switching too close to the camera) cause visible pop. Set too conservatively (switching too far), they provide no benefit and you pay full triangle cost everywhere.
*Fix:* Use the engine's LOD visualization mode. Stand at the exact transition distance. If you can see the mesh quality change while standing still, push the transition further. Measure the triangle count at your typical play distance — if it is more than 20× the pixel coverage of the object, the LOD is not aggressive enough.

**6. Ignoring the CPU side of draw calls.**
Batching and instancing reduce GPU work but the CPU still has to submit the instanced draw call, update instance buffers, and handle culling logic. On CPU-bound scenes, reducing draw calls sometimes only slightly improves frame time because the CPU was not doing much per-call anyway.
*Fix:* Distinguish CPU-bound from GPU-bound before deciding which technique to apply. GPU instancing is a GPU win; reducing script overhead is a CPU win. They are different tools.

**7. Baking the navmesh once and shipping.**
After art replacement, doors are added, and physics props are positioned, the navmesh from the blockout phase may be completely incorrect — missing walkable areas, including areas that are now blocked, lacking off-mesh links for new traversal opportunities.
*Fix:* Re-bake the navmesh after every significant geometry change. Set up a navmesh review checklist: walk an NPC from every spawn point to every goal and watch for pathfinding failures.

**8. Testing only on developer hardware.**
A scene that runs at 80 fps on an RTX 4070 may run at 22 fps on an integrated GPU. Developers with fast machines systematically under-optimize because they never see the problem.
*Fix:* Profile on the lowest-spec hardware you intend to support, or use GPU profiling tools to artificially downscale performance (most engine profilers allow GPU timing capture at reduced clock rates, or you can limit frame rate and observe frame time distribution).

**9. Light leaks through thin geometry.**
A wall that is 10 cm thick may allow baked indirect light to bleed through to the other side, creating unrealistic bright patches in dark rooms.
*Fix:* Increase wall thickness to at least 30–40 cm in areas where indirect light would be dramatic on the other side. Alternatively, use light blockers or "blocking volumes" supported by some lightmappers. Check for leaks by baking at medium quality and walking the perimeter of every enclosed space.

**10. Treating level streaming as a late-stage optimization.**
Adding streaming after the level is built often requires restructuring the entire scene graph, re-assigning assets to sublevels, and re-baking lighting per-sublevel. This can be weeks of rework.
*Fix:* If the level will be large enough to require streaming (rough rule: more than one minute of continuous player travel from one end to the other), design the sublevel boundaries into the scene graph from the start of Phase 2.

---

## Terms Used

- **Frame-time budget** — the total time available per frame, in milliseconds, determined by the target frame rate (e.g., 16.67 ms at 60 fps). Rendering must complete within a portion of this budget.
- **Greybox / blockout / whiteboxing** — early-stage level construction using untextured primitive geometry to establish spatial layout, scale, and gameplay flow before committing to final art.
- **Scene graph** — the hierarchical tree structure that organizes all objects in a scene, where each node carries a transform and zero or more components.
- **Static flag** — an engine-level marker indicating an object will not move at runtime, enabling baked lighting, static batching, and pre-computed occlusion.
- **Baked global illumination (GI)** — indirect lighting computed offline by a lightmapper and stored in lightmap textures; costs near-zero at runtime but cannot respond to dynamic changes.
- **Lightmap** — a texture that stores pre-computed lighting information (shadow, indirect light, ambient occlusion) for a specific surface. Requires a non-overlapping, non-wrapping UV2 channel.
- **Light probe** — a point in space that captures ambient lighting from all directions as spherical harmonics coefficients; applied to dynamic objects that cannot sample lightmaps.
- **Reflection probe** — a point in space that captures a 360° cubemap of the environment; used to provide approximate specular reflections for nearby surfaces.
- **Draw call** — a command sent from the CPU to the GPU to render a mesh with a specific material. Each call has overhead; minimizing draw call count is a key CPU-side optimization.
- **Static batching** — merging multiple static meshes that share a material into a single combined mesh submitted as one draw call; saves draw call overhead at the cost of increased geometry memory.
- **GPU instancing** — submitting a single mesh with an array of per-instance transform data; the GPU renders N copies in one draw call, saving both CPU overhead and geometry memory.
- **Level of detail (LOD)** — the practice of substituting progressively simpler mesh representations as a mesh moves further from the camera, triggered by on-screen pixel coverage.
- **Imposter / billboard LOD** — a flat quad (or octahedral quad shell) displaying a pre-rendered image of an object, used as the lowest LOD level at extreme distance.
- **Frustum culling** — skipping the rendering of any object whose bounding volume does not intersect the camera's view frustum.
- **Occlusion culling** — skipping the rendering of objects that are inside the frustum but hidden behind opaque geometry.
- **PVS (Potentially Visible Set)** — a pre-computed per-cell table of which objects are potentially visible from each cell in the level, used for cheap runtime occlusion culling.
- **Hierarchical Z-buffer (HZB)** — a mip-chain of the depth buffer used for GPU-driven occlusion testing in the current frame.
- **Level streaming** — dividing a large world into sublevels that load and unload at runtime based on player proximity, reducing peak memory and load times.
- **Navigation mesh (navmesh)** — a polygon mesh covering all walkable surfaces in a level, used by pathfinding algorithms to route NPC agents.
- **Off-mesh link** — an explicitly authored connection in a navmesh that represents traversal the baker cannot infer automatically, such as jumping over a gap or climbing a ladder.
- **A\*** — a graph search algorithm that finds the shortest path between two nodes by combining actual cost from the start and a heuristic estimate to the goal; the foundation of most game pathfinding.
- **Cascade shadow maps (CSM)** — a technique that divides a directional light's shadow coverage into multiple frustum-fitting shadow maps at different ranges, improving shadow quality near the camera while maintaining coverage at distance.
- **CPU-bound** — a state where the CPU is the performance bottleneck; the GPU is waiting on the CPU between frames.
- **GPU-bound** — a state where the GPU is the performance bottleneck; the CPU is waiting on the GPU between frames.
- **Lumen** — Unreal Engine 5's fully dynamic global illumination and reflections system, which uses a combination of software and hardware ray tracing to compute indirect lighting in real time.
- **Nanite** — Unreal Engine 5's virtualized micropolygon geometry system that streams and rasterizes static geometry at the pixel level, largely removing the traditional triangle budget constraint for static opaque meshes.
- **SRP Batcher** — Unity's Scriptable Render Pipeline optimization that reduces per-draw CPU overhead by caching GPU state per shader variant rather than merging geometry.

---

## Going Deeper

**Things to practice before you consider this rung complete:**

- Build the same small level twice: once with fully baked lighting, once with real-time lighting. Profile both on the same hardware. Write down the frame-time difference. This single exercise will permanently calibrate your lighting strategy intuitions.
- Import a hero mesh (something with 20,000+ triangles) and manually build a three-level LOD chain in your DCC tool of choice (Blender is free and capable). Import all three LODs and verify the engine is selecting the correct one at each distance using the LOD debug view.
- Profile a scene that runs too slowly. Do not touch any code until you have identified, in the profiler, the single largest source of frame-time waste. Then fix only that. Measure again. Repeat until you hit budget. The discipline of profiling-before-fixing is the real skill being trained here.
- Read the source documentation for occlusion culling in your target engine. The Unreal documentation on Visibility and Occlusion Culling and Unity's documentation on Occlusion Culling are both detailed and accurate. Understand the specific algorithm your engine uses.
- Experiment with navmesh parameters: reduce agent radius below your NPC capsule radius and observe agents walking through corners. Increase max slope and watch agents try to path up terrain that their physics cannot actually climb. These failure modes appear in shipped games; now you know how to diagnose them.

**Recommended resources:**
- *Real-Time Rendering* (Akenine-Möller, Haines, Hoffman) — the definitive technical reference for rendering algorithms underlying everything in this lesson. Chapter coverage of shadows, global illumination, and culling is excellent.
- Engine-specific "rendering features" documentation pages (Unreal Engine Documentation → Rendering and Graphics; Unity Documentation → Lighting section). These stay current in ways a textbook cannot.
- GPU Gems 1–3 (freely available at developer.nvidia.com) — dated in some respects but still canonical on shadow techniques, GI approximations, and GPU culling.
- RenderDoc and Unreal Insights tutorial videos from game developers on YouTube — watching someone profile a real scene and trace a bottleneck to its source is the fastest way to internalize the profiling methodology.

**On becoming your own coach.**

You have reached the top rung. There is no L11. What that actually means is: from here forward, you no longer learn by following a ladder. You learn by *building things that ship and studying why they did or did not work*.

The master's practice in 3D game development is the post-mortem. After every project or significant level, sit down and answer three questions: What was the hardest technical problem I hit? Did I solve it the right way, or did I paper over it? What would I do differently with what I know now?

Collect those answers somewhere. Over years, they become a personal decision library — a set of calibrated intuitions built from real experience on real hardware. The techniques in this guide are a starting vocabulary. Your post-mortems are the grammar you are assembling by speaking it in production.

The discipline that separates engineers who plateau at "competent" from those who keep growing is the same one that runs through every rung of this ladder: state your assumptions, measure the result, and update your model. A frame-time budget is just a numerical form of that principle. A profiler is the measurement tool. And a shipped level — imperfect, within budget, playable by a human who never thinks about any of this — is the proof that your model was good enough this time.

Build it. Ship it. Learn what you got wrong. Build the next one better.
