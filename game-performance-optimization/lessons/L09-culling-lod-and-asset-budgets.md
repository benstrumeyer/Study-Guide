# L09 — The Cheapest Work Is The Work You Never Do

> **The invisible art of subtraction**: A world that runs at 60 fps is not a world where everything is fast — it is a world where almost nothing is drawn at all.

**Tier:** Expert  ·  **Lesson handle:** On demand, devise and apply a culling-plus-LOD strategy for a large scene — cut what's off-screen or hidden, swap distant objects to cheaper versions, right-size assets — and show frame time staying near budget as scene size grows.

---

## Intuition

Picture a restaurant kitchen during Friday dinner rush. The head chef does not cook every item on the entire menu before customers arrive. She cooks only what was ordered, only for the tables that are currently seated, and she prepares appetizers differently from mains — simpler plating, less garnish — when the kitchen is slammed. The moment a table clears, it stops consuming any kitchen capacity at all.

Your GPU is that kitchen. The scene is the menu. The frame budget — roughly 16 ms at 60 fps, or 8 ms at 120 fps — is the total cooking time you are allowed before the next ticket arrives. The strategies in this lesson are all about refusing orders: refusing to render what the camera cannot see, refusing to render at full fidelity what is forty meters away, and refusing to load into memory what the player will not encounter for the next thirty seconds.

The deeper principle is asymmetric leverage. On the CPU side you already learned (L08) that the cost of a cache miss is enormous relative to a cache hit. Here the leverage is even more extreme: the cost of *not* issuing a draw call is essentially zero. Every draw call you eliminate frees GPU time, reduces memory bandwidth, and often reduces CPU work as well. You are not squeezing cycles out of code you must run — you are cancelling code you do not need to run at all.

The challenge is doing this invisibly. The player should never notice a pop, a seam, or a suddenly-materializing building. Expert-level culling and LOD work is the art of making heroic engineering look like magic.

---

## What's Actually Happening

### The Render Pipeline and Where Waste Lives

At a high level, each frame asks the GPU to execute a sequence of draw calls. Each draw call says: "here is a mesh, here is a material, here are some transform constants — rasterize it." The GPU then runs vertex shaders, rasterizes triangles into fragments, runs fragment shaders, and writes results to the framebuffer.

Waste enters at multiple points:

- **Off-screen geometry** — vertices processed, but the resulting triangles are outside the viewport clip rectangle and discarded after vertex shading. You paid for vertex work you could not use.
- **Occluded geometry** — triangles that are on-screen but entirely hidden behind other opaque surfaces. You paid for both vertex and fragment work that was immediately overwritten in the depth buffer.
- **Overdraw** — a pixel is shaded multiple times because several surfaces stack at that pixel. Each layer after the first is partially or wholly wasted.
- **Excessive triangle density** — a distant tree rendered with 40,000 triangles when it occupies 12 pixels on screen. Almost every triangle is sub-pixel, so the rasterizer does enormous work to produce near-zero visible benefit.
- **Oversized textures** — sampling a 4096×4096 albedo map for a surface that covers 64×64 screen pixels. The GPU fetches texture cache lines that are almost entirely discarded by the mip-filter.
- **Unneeded assets in memory** — textures and meshes that are resident in VRAM for a zone the player left twenty minutes ago.

Every culling and LOD technique attacks one or more of these waste categories. Let us go through them one by one.

```mermaid
flowchart TD
    A["Object bounding volume"] --> B{"Inside view frustum?"}
    B -->|No| Z["Skip: no draw call"]
    B -->|Yes| C{"Occluded by other geometry?"}
    C -->|Yes| Z
    C -->|No| D{"Screen coverage"}
    D -->|"> 10%"| E["Render LOD0"]
    D -->|"3-10%"| F["Render LOD1"]
    D -->|"< 3%"| G["Render billboard/impostor"]
```

*Each visible object still passes through three cheap decisions before it costs a single fragment shader invocation.*

---

### Frustum Culling

The camera's view is defined by a **view frustum**: a pyramid-shaped volume with a near plane, a far plane, and four side planes. Anything entirely outside that volume is invisible, no matter what. Frustum culling is the process of checking each object's bounding volume against the six frustum planes and skipping the draw call entirely if they do not intersect.

**Why bounding volumes?** Testing every triangle of every mesh against the frustum would cost more than just submitting the draw call. Instead, you wrap each object in a cheap proxy — typically an **axis-aligned bounding box (AABB)** or a **bounding sphere** — and test that proxy. If the proxy is entirely outside even one frustum plane, the whole object is skipped. Bounding sphere tests are one dot product and one comparison per plane; they are extremely fast.

Most engines do frustum culling on the CPU, in bulk, before building the draw call list for the GPU. Unity's Burst-compiled culling jobs, Unreal's parallel task graph, and Godot's scene tree visibility checks all happen here. You rarely write this yourself — but you must understand it to feed the engine the right bounding data and to organize your scene so culling is effective.

**Hierarchical structures make it scalable.** If your scene has 100,000 objects, testing all 100,000 against the frustum every frame is still expensive. The solution is spatial partitioning: divide space into a tree (octree, BVH, or portal graph) so you can prune entire subtrees with a single plane test. When the frustum does not intersect a subtree's bounding volume, every object in that subtree is skipped without individual testing. This brings culling cost from O(N) to roughly O(log N) for well-organized scenes.

**Draw distance / far plane** is the bluntest frustum tool: simply set the camera's far plane closer, and everything beyond it is frustum-culled automatically. It is aggressive — players notice fog or pop — but it is a legitimate lever for lower-end hardware targets or for dense urban levels where long sightlines are architecturally blocked anyway.

---

### Occlusion Culling

Frustum culling eliminates objects outside the view. But in a dense scene — a city block, a cave, an interior — many objects inside the frustum are completely hidden behind other opaque geometry. Rendering them anyway is pure waste.

**Occlusion culling** attempts to determine, before sending draw calls, which objects are fully hidden (occluded) by other geometry. This is harder than frustum culling because you need depth information to know what hides what.

**Software rasterization (CPU-side occlusion)**: A common approach renders a tiny, low-resolution depth buffer (sometimes 256×144 or similar) on the CPU using only the large, opaque "occluder" meshes — buildings, terrain, big walls. Then each candidate object's bounding box is tested against this coarse depth buffer. If the bounding box is entirely behind the coarse depth, the object is culled. Tools like Umbra (used in Unity and historically in several AAA engines) and Intel's open-source ISPC rasterizer implement this approach. The key insight is that occluders must be hand-tagged or automatically selected as "large enough to block significant geometry."

**GPU-side queries (hardware occlusion culling)**: The GPU exposes occlusion queries — you render a bounding box, and ask the GPU "did any pixels pass the depth test?" If zero pixels passed, the object is occluded and you skip its real draw call next frame. The weakness is **GPU readback latency**: the answer arrives one or more frames after the query, so you are culling based on slightly stale information. This causes one-frame ghost draws when objects rapidly appear from behind cover. Many engines use a two-frame lag and accept the occasional artifact, or combine it with CPU-side prediction.

**Portal and cell-based culling**: In architecture-heavy interiors (corridors, rooms), the world is divided into convex cells connected by portals (doorways, windows). The renderer traces the camera through portals, collecting the visible set of cells and the clipped portal rectangle. Anything in a non-visible cell is trivially culled. This is how Quake and early id Tech engines achieved fast indoor rendering long before modern hardware. Godot's **PortalWorld** system and older Unity portals use this approach. It requires either manual authoring of portals or a precomputation step.

**Pre-computed visibility (PVS / PVSets)**: You divide the world into small regions, run an offline bake that determines "from this region, which other regions are potentially visible," and store the result. At runtime, the camera looks up its current region and culls everything outside the potentially-visible set. This is fast but inflexible — dynamic scenes with moving large occluders cannot update the PVS at runtime. Unreal's precomputed visibility, Source engine's VIS compile, and Valve's BSP-based visibility all use variants of this.

The practical takeaway: **use the engine's built-in occlusion system, understand its tradeoffs, and author your scene to help it.** Dense, open worlds with no natural occluders (a flat desert) are the worst case; cities, caves, and interiors are the best.

---

### Level of Detail (LOD)

Even objects that pass frustum and occlusion culling should not all render at full quality. An NPC standing two meters from the camera warrants your highest-polygon mesh. The same NPC at eighty meters contributes about thirty pixels of screen coverage — your highest-polygon mesh is pure waste.

**LOD** is the practice of maintaining multiple versions of an asset at descending quality levels and switching between them based on distance (or screen coverage). The classic notation is LOD0 (highest), LOD1, LOD2, ... LODN (lowest or culled entirely).

**Mesh decimation**: Each LOD level is a simplified version of the mesh. You generate these with automated tools — Unreal's built-in LOD generator, Blender's Decimate modifier, or dedicated tools like Simplygon or InstaLOD — that collapse edges or remove triangles while preserving silhouette as much as possible. A character LOD0 might have 15,000 triangles; LOD1 has 6,000; LOD2 has 2,000; LOD3 is a billboard.

**Screen-size thresholds**: The switch point is typically expressed as a fraction of screen height occupied by the object's bounding sphere. When an object covers less than, say, 10% of screen height, switch to LOD1. Less than 3%, switch to LOD2. When it covers a single pixel, cull it entirely. Unreal Engine uses "screen size" fractions directly in its Static Mesh LOD settings. Unity's LOD Group component uses similar normalized screen-height values. This is preferable to raw distance because it naturally adapts to field-of-view changes and resolution differences.

```json
{
  "meshName": "Oak_Tree",
  "lodLevels": [
    { "level": "LOD0", "screenHeightPercent": 0.10, "triangleCount": 8000 },
    { "level": "LOD1", "screenHeightPercent": 0.03, "triangleCount": 2000 },
    { "level": "LOD2", "screenHeightPercent": 0.01, "triangleCount": 500 },
    { "level": "billboard", "screenHeightPercent": 0.0, "triangleCount": 2 }
  ]
}
```

**Transition artifacts — the "pop"**: A hard switch between LOD levels creates a visible pop: the mesh suddenly changes shape mid-scene. Several techniques mitigate this:

- **Dithered LOD transitions (cross-fade)**: Both LOD levels are rendered simultaneously during the transition window, but each is dithered (rendered with a screen-space dot pattern) so they blend visually. Gradually the old LOD's dots disappear and the new LOD's dots fill in. This looks smooth but doubles draw calls in the transition zone. Unity's LOD cross-fade and Unreal's dithered LOD both use this.
- **Continuous LOD (CLOD/GEOMORPHING)**: The mesh transitions smoothly by interpolating vertex positions between LOD levels, avoiding discrete pops entirely. This is elegant but requires significant authoring and runtime overhead, and is less common in modern pipelines where GPU fragment shaders tend to be the bottleneck rather than triangle count.
- **Nanite (Unreal 5)**: Unreal's virtualized geometry system goes further — it discards the concept of authored LOD levels entirely and streams clusters of triangles at whatever granularity the current view requires. Triangle count is determined per-frame by the renderer. This is a significant architectural shift, but it requires specific hardware capability and does not eliminate the need to think about polygon budgets for lower-end targets.

---

### Impostors and Billboards

At extreme distances, even LOD3 meshes can be more expensive than necessary. The cheapest approximation of a distant 3D object is a **billboard**: a single quad (two triangles) textured with a pre-rendered image of the object. The quad always faces the camera (or rotates in a few fixed directions). One draw call, two triangles, and a texture lookup replaces hundreds of triangles and a complex shader.

**Cylindrical billboards** rotate to face the camera only around the Y axis — used for trees in forests, where you want them to look cylindrical rather than flat. **Spherical billboards** rotate on all axes.

**Impostors** are an evolution of the billboard: a set of pre-rendered images taken from multiple viewing angles (8, 16, or 32 directions), stored in an atlas. At runtime, the renderer picks the closest matching angle — or blends two adjacent frames — giving the illusion of 3D rotation without 3D geometry. Shader-based impostor systems can blend two angular frames together for smoother transitions. Unity's SpeedTree integration, Unreal's grass and foliage system, and third-party impostor bakers like Amplify Impostor all use this pattern.

The tradeoff: impostors look flat up close and require a baking step. They are ideal for background vegetation, distant mountains, crowds, and anything beyond the "hero distance" where players are unlikely to closely inspect objects.

---

### Mip-Mapping

Even if every polygon is right-sized, texture waste is severe if you do not address it. When a surface covers only 16×16 screen pixels, sampling a 2048×2048 texture produces aliasing (shimmering noise as the camera moves) and terrible cache performance — the GPU fetches a huge cache region to sample one pixel, then does it again for the next pixel in a completely different part of memory.

**Mip-mapping** pre-generates a chain of progressively halved copies of a texture: the original (level 0), then 1024×1024 (level 1), 512×512 (level 2), and so on down to 1×1. The GPU's sampler hardware automatically selects the mip level whose texel density most closely matches screen coverage. If a surface covers 32×32 pixels, it samples from the level-5 mip (32×32 texels), avoiding both aliasing and cache pollution.

Storage cost is only 33% additional texture memory (1 + 1/4 + 1/16 + ... ≈ 4/3). The GPU hardware does this selection with trivial overhead. Not mip-mapping textures is almost always a mistake: you pay the storage cost but lose the GPU efficiency gains.

**Anisotropic filtering** is a related setting that improves mip selection for surfaces seen at a steep angle (a floor seen in perspective). At 1x it uses the same mip for all sample directions; at 16x it samples across up to 16 mip levels along the anisotropy axis, eliminating diagonal blur. It costs some bandwidth but significantly improves visual quality on floors and terrain. At 4x–8x it is essentially free on modern hardware.

---

### Texture Compression and Resolution Budgets

Uncompressed RGBA textures at 2048×2048 occupy 16 MB each. A scene with twenty such textures is 320 MB — a significant chunk of VRAM on midrange hardware.

**Block compression formats** divide the texture into 4×4 pixel blocks and encode each block with a fixed number of bytes, regardless of content. Common formats:

- **BCn (DXT/S3TC) on PC/console**: BC1 (DXT1) for opaque RGB textures at about 0.5 bytes/texel (8:1 compression). BC3 (DXT5) for RGBA with full alpha at 1 byte/texel (4:1). BC7 for high-quality RGBA at 1 byte/texel. BC5 for normal maps (stores RG, reconstructs B in shader).
- **ASTC on mobile (Android/iOS)**: Adaptive Scalable Texture Compression supports variable block sizes from 4×4 to 12×12, offering a continuous quality/size tradeoff. At 6×6 you get roughly 3.56 bits/texel. Preferred for mobile targets.
- **ETC2 on older OpenGL ES**: Still common on Android; roughly similar quality to BC1/BC3.

The visual cost of block compression is mild banding artifacts in smooth gradients and some detail loss in high-frequency textures. In practice it is imperceptible for diffuse/albedo maps with good authoring. Normal maps are more sensitive — use BC5 or ASTC rather than BC1 for normals.

**Resolution budget rules of thumb**: The maximum useful texture resolution is determined by the maximum screen area the surface will cover at its closest relevant viewing distance. A hero character seen at two meters occupies perhaps 30% of a 1080p screen — that is roughly 600 pixels of height. A 2048×2048 texture is plausible. A crate that the player will never examine closely and occupies at most 150 pixels can get a 512×512 texture. A distant building that is never closer than 100 meters might need only 256×256.

The practical discipline: audit textures by sorting assets by VRAM consumption, then ask for each large texture "what is the closest the player can get to this surface?" If the answer is "never within arm's reach," halve the resolution. Halving a 2048 texture to 1024 frees 75% of its VRAM (because area scales as the square).

---

### Mesh Polygon Budgets

Polygon budgets are the triangle analog of texture resolution budgets. The question is always: "how many pixels of screen area does this object cover at its closest viewing distance, and how many triangles do I need to represent that silhouette faithfully at that coverage?"

Sub-pixel triangles are not just wasted CPU/GPU time — on modern hardware they can actually be *slower* than large triangles due to rasterizer granularity. When a triangle is smaller than a 2×2 pixel quad (the minimum rasterizer unit), the hardware may still shade all four pixels and discard three. This is called **quad overdraw** or **wasted quads**, and it means extremely dense meshes at distance are actively harmful beyond just the vertex shading cost.

The general guidance:

- **Hero assets** (player character, protagonist vehicle, held weapons): 8,000–20,000 triangles in LOD0 is reasonable for a modern console/PC game. Mobile targets may be 2,000–6,000.
- **Background characters / NPCs**: 4,000–10,000 LOD0. LOD1 at 1,500–3,000. LOD2 at 500.
- **Props**: Scale down aggressively. A rock the player can walk past at two meters: 200–800 triangles. The same rock at a viewable distance of 20 meters: a billboard.
- **Terrain**: Use a tessellated or quadtree-based terrain that adjusts triangle density dynamically with camera proximity. Avoid flat terrain meshes with uniform density.

**Mesh decimation tools**: Simplygon (industry standard, commercial), InstaLOD, Blender's Decimate modifier, and the built-in LOD generation in Unreal and Unity all work by collapsing edges weighted by visual importance (surface curvature, UV seam preservation, normal variance). Run them, then visually inspect at the target distance — the tool output almost always needs tuning around fingers, face loops, and mechanical silhouettes.

---

### Audio and Non-Geometry Asset Budgets

Memory budgets extend beyond VRAM. Audio assets live in RAM (or in compressed form in audio memory pools), and they can be surprisingly large. An uncompressed 44.1 kHz stereo WAV at one minute occupies about 10 MB. A game with 500 sound effects can easily push 500 MB if not managed.

**Compression**: Vorbis/OGG and ADPCM are the workhorses. Vorbis compresses speech and music at high quality to about 1/10th the uncompressed size. ADPCM is simpler and faster to decode, making it suitable for short, frequently-triggered sound effects where CPU decode cost matters.

**Streaming vs. in-memory**: Long assets (background music, ambient tracks, cinematic dialogue) should be streamed from disk rather than held in memory. Short, frequently-triggered assets (footsteps, gunshots, UI clicks) should be in memory and decoded ahead of time to avoid decode hitches. The tradeoff is always memory vs. disk I/O latency.

**Voice limits**: Even if audio is well-compressed, playing too many simultaneous voices increases CPU decode cost. Most engines enforce a maximum voice count (Unity's Audio Source limit, Unreal's concurrency settings). Set these budgets deliberately rather than accepting defaults.

---

### Asset Streaming

In a large open world, you cannot load every asset at once. Asset streaming is the practice of loading assets just before they are needed and unloading assets that are no longer relevant, with the goal of keeping total memory use within budget at all times.

The core challenge is **latency**: loading assets from disk takes time — tens to hundreds of milliseconds for large textures. If the player moves faster than the streamer can load, you get visible pop or the engine hitches waiting for assets.

**Mitigating streaming latency**:

- **Virtual texturing (sparse textures)**: The GPU sees one large "virtual" texture. Only the tiles corresponding to the surfaces currently visible are actually loaded into physical VRAM. When the camera moves, new tiles are loaded from disk and old tiles are evicted. This allows arbitrarily large texture sets with bounded VRAM, at the cost of some complexity and occasional tile-load artifacts.
- **Priority-based streaming**: Assets are queued by distance to the camera and view direction — close, on-screen assets load first. Assets outside the frustum or beyond a distance threshold are low priority or unloaded.
- **Prefetching by prediction**: If the level layout is linear or the camera is on a known path, the engine can begin loading assets for the next area before the player arrives. This turns reactive streaming into proactive streaming, eliminating most hitches at the cost of some wasted loads for players who backtrack.
- **Chunking / sector loading**: The world is divided into sectors. When the player crosses a sector boundary, loading of the next sector begins. Sectors must be large enough that loading completes before the player reaches the sector's content.

Texture streaming is the most common form: mipmaps are loaded one level at a time, with lower-resolution mips loaded first. The player sees a slightly blurry version of the surface until the higher mips arrive. Unreal's texture streaming system, Unity's async asset loading via Addressables, and Godot's background loading all implement variants of this.

---

### Putting It Together: How Frame Time Scales With Scene Complexity

Without any of these techniques, frame time scales roughly linearly with triangle count and roughly linearly with total texture bandwidth. Double the scene content, double the frame time. This is clearly unsustainable for open worlds.

With culling and LOD in place, you aim for **sublinear scaling**: doubling the world area does not double frame time, because most of what was added is either off-screen, occluded, or rendering at LOD2 or LOD3. The active pixel cost of a scene — the number of fragments actually shaded in a frame — stays relatively bounded regardless of world size, as long as camera sightlines are managed and LOD cutoffs are set aggressively.

The practical test is to profile frame time as you teleport the camera to increasingly complex vantage points — dense city centers, overlooks with sweeping views — and verify that it degrades gracefully. A well-culled scene should show its most expensive frame within 20–30% of its cheapest frame. A poorly-culled scene might be 10x slower at worst-case vantage points than at best-case ones.

---

## The Workflow (copy this)

Use this procedure when bringing performance under control in a large scene.

**1. Establish a budget.**
Pick your target framerate and hardware tier. At 60 fps you have ~16.7 ms. Reserve ~4 ms for CPU frame setup, audio, and game logic. The remaining ~12 ms is your render budget. At 30 fps, double these figures. Write this number down; all subsequent decisions reference it.

**2. Profile at worst-case vantage points.**
Identify the two or three camera positions that produce the highest frame time. Use your engine's GPU profiler (RenderDoc, Unreal Insights, Unity Frame Debugger + GPU profiler, or platform-specific tools). Capture: draw call count, triangle count, fill rate / fragment shader time, and texture fetch bandwidth.

**3. Audit the draw call list.**
Most profilers let you inspect each draw call. Sort by cost. Look for objects with high triangle count that appear distant or behind cover. These are your first culling and LOD targets.

**4. Enable and verify frustum culling.**
Ensure your engine's frustum culling is active and that all objects have correct bounding volumes. Test by rotating the camera away from the scene and watching draw call count drop sharply. If it does not, investigate missing bounding data or disabled culling flags.

**5. Enable occlusion culling.**
In dense scenes, enable the engine's occlusion system. Tag large, opaque, static objects as occluders. Bake any precomputed visibility if needed. Re-profile: draw call count at worst-case vantage points should drop.

**6. Audit LOD configurations.**
For each high-cost object, verify LOD transition distances and triangle counts at each level. Use the engine's LOD visualization mode (Unreal's LOD coloring, Unity's LOD Group visualization). Look for:
- Objects near their LOD0 threshold that are still far from the camera.
- LOD levels with triangle counts that are too similar (too small a reduction).
- Missing LOD2/LOD3 levels.

Tighten transition thresholds and add more aggressive lower LODs.

**7. Add impostors for background content.**
Vegetation, distant buildings, and decorative props beyond 50–100 meters are candidates for billboard or impostor replacement. Bake impostors, swap them in at the appropriate LOD level, and verify visual quality.

**8. Audit texture memory.**
Sort all loaded textures by VRAM size. For each large texture, ask: "does the player ever get close enough to this surface to justify this resolution?" Halve oversized textures. Verify compression formats are enabled (BC7 or ASTC, not uncompressed). Enable mip-mapping everywhere.

**9. Configure streaming.**
For open worlds, enable texture streaming and asset streaming. Set maximum VRAM budgets. Test by moving rapidly through the world while watching VRAM usage — it should stay within budget, and any pop should occur at acceptable distances.

**10. Re-profile and iterate.**
Return to the worst-case vantage points. Measure again. Repeat steps 4–9 until frame time is within budget. Track triangle count, draw calls, and fill rate separately — each responds to different interventions.

---

## Produce the Artifact

Here is how to demonstrate the lesson handle end-to-end. Use any engine that exposes profiling data. The goal is a written or narrated breakdown you could present to a teammate or interviewer.

**Set up a stress-test scene.**
Create (or open) a large scene with at least 500–1000 distinct objects of varying size and distance. A forest, a city block, or a procedurally scattered terrain all work. Do not enable any culling or LOD yet. Profile and record:
- Worst-case frame time (ms)
- Draw call count
- Triangle count per frame

**Layer in your strategy, measuring after each step.**

*Step A — Frustum culling:* Enable it and rotate the camera to show only 25% of the scene. Record the drop in draw calls and frame time. The ratio of draw calls (on vs. off screen) tells you how much of your scene is outside the frustum on an average frame.

*Step B — Occlusion culling:* Enable it. If your scene has significant interior space or occluding structures, you should see a further reduction. If the scene is all open space, gains may be modest — note this in your write-up, because it is a real-world tradeoff: occlusion culling is most valuable in architecturally complex environments.

*Step C — LOD:* Configure three LOD levels for your highest-triangle objects. Fly the camera to the position where it faces the most geometry. Verify through a LOD visualization mode that distant objects are showing LOD1 or LOD2. Record the triangle count before and after.

*Step D — Impostors/billboards:* Replace the farthest 30% of objects with billboards (or enable the engine's impostor LOD level). Record draw call count and frame time. Billboards are cheap enough that hundreds can replace dozens of draw calls with significant savings.

*Step E — Texture audit:* Find the two largest textures in the scene. Halve their resolution if oversized. Verify BC/ASTC compression is enabled. Record VRAM delta.

**Write your findings in a table:**

| Pass | Frame Time (ms) | Draw Calls | Triangles | Notes |
|---|---|---|---|---|
| Baseline (no culling/LOD) | ? | ? | ? | |
| + Frustum culling | ? | ? | ? | |
| + Occlusion culling | ? | ? | ? | |
| + LOD | ? | ? | ? | |
| + Impostors | ? | ? | ? | |
| + Texture budget | ? | ? | ? | |

The complete artifact is this table plus a one-paragraph narrative explaining *why* each step helped as much (or as little) as it did, and what the limiting factor is in your specific scene. That narrative is where engineering judgment lives — any junior developer can toggle settings; the expert can explain the mechanism.

---

## Pitfalls

**1. Setting LOD transition distances too conservatively.**
You set LOD0 out to 100 meters "to be safe." At 80 meters your 15,000-triangle character is contributing thirty screen pixels and costing enormous vertex processing.
*Fix:* Measure screen coverage at your transition distances using your engine's LOD visualization. If LOD0 covers less than 5% of screen height, it is almost certainly time to transition. Be aggressive — if you cannot see the quality difference from that distance, neither can your player.

**2. Forgetting to tag occluders.**
The occlusion system is active, but most of your geometry is tagged as "occludee only." The engine has nothing to test against, so occlusion culling does almost nothing.
*Fix:* Identify the five to ten largest, most opaque, most centrally-located static meshes (buildings, cliff faces, ground planes). Mark them as occluders explicitly. Even a few good occluders dramatically expand what can be culled behind them.

**3. Relying on frustum culling in an open landscape.**
You enabled frustum culling and assumed the problem was solved, but frame time in your open-world grassland is still high. The camera can see almost everything at all times.
*Fix:* In open environments, distance culling (setting aggressive far plane or per-object max draw distance) and aggressive LOD with billboard LOD levels are your primary tools. Occlusion culling offers little help when there are no occluders.

**4. Impostor baking at the wrong scale.**
Your impostors are baked at a resolution that looks fine in the tool but is blurry in-game, or you baked them with incorrect lighting and they stand out from the environment.
*Fix:* Bake impostors at double the resolution you think you need, then compress. Use the same lighting conditions as your baked lightmaps. Test by moving the camera to the transition distance and inspecting visually at that distance — not at developer camera distance.

**5. Texture compression on normal maps produces artifacts.**
You compressed your normal maps with BC1 (designed for color, not normals), and surfaces show banding and incorrect lighting.
*Fix:* Use BC5 (two-channel, stores X and Y, reconstruct Z in shader) for normal maps on PC/console. Use ASTC with the "normal map" mode on mobile. Never BC1-compress a normal map.

**6. Streaming stalls causing frame hitches.**
Your streaming is configured, but every time the player runs forward, there is a 50 ms hitch as new assets load.
*Fix:* Load asynchronously on a background thread and use a larger look-ahead radius. Reduce per-asset load size by streaming texture mips (low mips load instantly; high mips stream in over a few frames). Accept a brief low-mip appearance rather than a hitch.

**7. LOD pops visible in motion.**
Your LOD transitions are abrupt — players can see the mesh change shape.
*Fix:* Enable dithered or cross-fade transitions. Reduce the difference in silhouette between adjacent LOD levels by focusing decimation on interior triangles rather than outline-defining edges. Alternatively, shrink the transition range so the pop happens at a smaller on-screen size where it is less noticeable.

**8. Polygon budget applied uniformly instead of by viewing context.**
You gave every environmental prop the same polygon budget. A hero prop the player interacts with looks identical to a background fill prop.
*Fix:* Tier your budget by object role: hero props get 3x the polygon budget of background fill. Animate LOD transitions so interactive objects stay at high quality within arm's reach.

---

## Terms Used

- **Frustum**: The pyramid-shaped volume defining what the camera can see, bounded by near plane, far plane, and four side planes.
- **Frustum culling**: Skipping draw calls for objects whose bounding volume falls entirely outside the view frustum.
- **AABB (axis-aligned bounding box)**: A box aligned to world axes that encloses a mesh; used as a cheap proxy for frustum and occlusion tests.
- **Bounding sphere**: A sphere enclosing a mesh; even cheaper to test than an AABB.
- **Occlusion culling**: Skipping draw calls for objects entirely hidden behind other opaque geometry.
- **Occluder**: A mesh tagged as a blocker — used by the occlusion system to determine what it can hide.
- **PVS (Potentially Visible Set)**: A precomputed table mapping scene regions to the set of other regions visible from each.
- **Portal culling**: Culling based on a graph of convex cells (rooms) connected by portals (doorways); traces the camera through portals to find the visible cell set.
- **Draw distance / far plane**: The maximum camera distance at which objects are rendered; objects beyond it are frustum-culled.
- **LOD (Level of Detail)**: A system of multiple mesh representations at descending quality, switched by distance or screen coverage.
- **LOD transition / LOD pop**: The visible artifact when switching between LOD levels; mitigated by cross-fade or dithered transitions.
- **Screen coverage / screen size threshold**: The fraction of screen height or area covered by an object's bounding sphere; the basis for LOD switching decisions.
- **Mesh decimation**: The algorithmic process of reducing triangle count while preserving silhouette; used to generate lower LOD levels.
- **Billboard**: A single quad that always faces the camera, textured with a pre-rendered image of an object; the cheapest LOD level.
- **Impostor**: A multi-angle billboard system; stores pre-rendered images from multiple viewing angles and selects the closest match at runtime.
- **Mip-map**: A pre-generated chain of progressively halved texture copies; the GPU samples the appropriate level based on surface screen coverage.
- **Anisotropic filtering**: A texture filtering mode that improves quality for surfaces seen at steep angles by sampling across multiple mip levels along the anisotropy axis.
- **Block compression (BCn / ASTC / ETC2)**: GPU texture formats that encode 4×4 pixel blocks at a fixed compressed size; dramatically reduces VRAM and bandwidth without a decode step.
- **BC1 / DXT1**: Block-compressed RGB format, ~0.5 bytes/texel; suitable for opaque color maps.
- **BC5**: Two-channel block-compressed format; preferred for normal maps.
- **BC7**: High-quality RGBA block-compressed format, 1 byte/texel.
- **ASTC**: Adaptive Scalable Texture Compression; variable block sizes for mobile targets.
- **Polygon budget**: A target maximum triangle count for a mesh or category of meshes.
- **Quad overdraw**: A rasterizer inefficiency where sub-pixel triangles cause the GPU to shade a 2×2 pixel quad for each triangle, wasting shader invocations.
- **Texture streaming**: Loading only the currently-needed texture mip levels into VRAM, evicting others as the camera moves.
- **Virtual texturing**: A system where the GPU sees one large logical texture, but only the currently visible tiles are physically resident in VRAM.
- **Asset streaming**: Asynchronous loading and unloading of assets (meshes, textures, audio) as the player moves through the world.
- **Impostor baking**: The offline process of rendering an object from many angles and storing the results in a texture atlas for runtime use.

---

## Going Deeper

**Before moving to L10**, solidify these skills:

- **Implement one full culling audit** on a scene you own. Go through every step of the workflow above. Write down the numbers at each stage.
- **Manually set LOD levels** on at least five objects with different roles (hero prop, background fill, vegetation, architectural element, character). Compare screen coverage at transition points.
- **Read your engine's profiler** deeply enough to distinguish vertex processing time from fragment shading time from draw call overhead. Each limits a different set of interventions.
- **Profile VRAM** during a full level playthrough. Identify the peak and the assets that contributed to it.
- **Experiment with the far plane**: cut it in half on your scene and observe. You will immediately understand why artists push back on aggressive draw distances, and you will understand the visual cost of buying performance that way.

**Recommended further reading**:
- Unreal Engine documentation on "Level of Detail" and "Hierarchical Level of Detail (HLOD)" — HLOD auto-merges distant objects into a single draw call, a powerful extension of LOD thinking.
- The GPU Gems and GPU Pro series chapters on occlusion culling and impostor techniques.
- The "Rendering Optimization" chapters in *Real-Time Rendering* (Akenine-Möller, Haines, Hoffman) — the academic foundation for everything in this lesson.
- Intel's "Masked Software Occlusion Culling" open-source library — reading the code is instructive even if you never deploy it.

---

You now have the full toolkit for *not* rendering things. Frustum culling eliminates the invisible; occlusion culling eliminates the hidden; LOD ensures that what does render is never more expensive than its screen contribution warrants; texture and polygon budgets prevent any single asset from consuming more than its fair share of the frame; and streaming ensures the memory footprint stays bounded even as the world grows without limit.

All of this is reactive engineering — you measured what was expensive, and you cut the work that did not contribute visible value. That mindset — measuring first, cutting precisely, verifying the cut did not cost you quality — is the foundational principle of the optimization discipline. That is exactly what **L10** will name and formalize: not a new technique, but a way of operating that lets you apply all the techniques from L01 through L09 systematically, without guessing, without regressing quality, and without the panic of a looming ship date. Every optimization you have learned becomes ten times more powerful when it is part of a repeatable process.
