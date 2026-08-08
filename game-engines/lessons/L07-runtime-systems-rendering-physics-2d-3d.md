# L07 — Under the Hood: How Engines Draw and Simulate

> **The renderer and the physics engine are the engine's heartbeat**: every frame, one paints a picture of your world and the other asks what changed.

**Tier:** Advanced  ·  **Lesson handle:** Given a project's visual and physics needs, name which engine's runtime strengths fit best and justify it qualitatively — with no fabricated benchmarks.

---

## Intuition

Imagine a movie studio. The art department builds every set, prop, and costume — that was the asset pipeline (L06). Now the movie is actually being filmed, and two departments run at once.

The **director of photography** (the renderer) positions lights, chooses camera lenses, decides which surfaces bounce light where, and ultimately produces the frame you see on screen. Every 1/60th of a second they shoot a fresh frame, and if they're slow the movie stutters.

The **stunt coordinator** (the physics engine) tracks where every object is, whether anything is colliding, and what forces are in play. They feed that information to the director of photography so the scene looks correct, and to your game logic so a boulder can knock a player over.

Both departments run in tight loops, racing against the clock of your target frame rate. The engine's job is to give both departments powerful tools — and to keep them from getting in each other's way.

Now imagine three competing studios. Unreal Engine is the blockbuster studio: enormous budget, every department staffed to the gills, capable of photorealistic epics, but slow to spin up and costly to run. Unity is the mid-size indie studio: flexible, cross-platform, willing to shoot a music video or an animated short with equal enthusiasm. Godot is the scrappy independent collective: lean, transparent, fiercely good at certain niches, owned by nobody and accountable to everyone.

All three do rendering and physics. What they do differently — and how well they do it for your specific project — is the entire subject of this lesson.

---

## What's Actually Happening

### The Rendering Pipeline in Plain English

Every frame your GPU must answer the question: *given a 3D scene, produce a 2D image for the screen.* The sequence of steps it follows is called the **render pipeline** (sometimes **graphics pipeline**).

At the highest level, the classical steps are:

1. **Geometry submission.** The CPU tells the GPU which meshes to draw and where they are. This is expensive if done naively for thousands of objects — hence batching and instancing.
2. **Vertex shading.** For each vertex in every mesh, a small GPU program (vertex shader) transforms its 3D position into 2D screen space. It also forwards per-vertex data — normals, UVs, tangents — to the next stage.
3. **Rasterization.** The GPU fills in the triangles, converting the wireframe skeleton into pixels (technically *fragments*). Each pixel carries interpolated data from its three surrounding vertices.
4. **Fragment (pixel) shading.** For each pixel, another GPU program runs. This is where materials live — the fragment shader decides the final color of that pixel, reading from textures, computing lighting, applying effects.
5. **Depth and stencil testing.** Hidden pixels are discarded (depth test) and special effects like reflections or outlines use the stencil buffer.
6. **Output.** The finished image goes to the screen — or to an off-screen buffer for post-processing.

Modern engines abstract most of this away. You write a **material** (which compiles to shader code) and configure **lights**, and the engine handles the pipeline orchestration. But knowing the stages matters when you hit performance problems or visual artifacts, because symptoms map directly onto stages.

```mermaid
flowchart TD
    A[Geometry submission] --> B[Vertex shading]
    B --> C[Rasterization]
    C --> D[Fragment shading]
    D --> E["Depth/stencil testing"]
    E --> F[Output to screen or buffer]
```
*The classical stages of the GPU render pipeline, run once per frame.*

### Forward vs. Deferred Rendering

One of the biggest architectural choices in a render pipeline is when lighting calculations happen.

**Forward rendering** shades each object once, computing all lights' contributions during that object's fragment shader pass. It's simple, memory-efficient, and great for transparent objects. The problem: with many lights and many objects, the cost grows as (lights × objects). Forward rendering is the right choice for mobile, VR, stylized games, and anything where you control the light count.

**Deferred rendering** splits the work. It first draws all geometry to a set of off-screen textures called the **G-buffer** — storing normals, albedo, roughness, depth, and so on for every visible pixel. Then, in a second pass, it computes lighting for every light against every visible pixel. Cost grows as (lights + objects) rather than (lights × objects), so many lights become cheap. The catch: it uses significantly more GPU memory, it handles transparency awkwardly, and it doesn't work well on low-power hardware.

Most modern AAA engines use deferred rendering by default for their high-fidelity modes, with a forward path available for transparency and special cases. Many mid-range games use a hybrid.

### Physically-Based Rendering (PBR)

Up until roughly a decade ago, game artists had to hand-tune material properties that had no grounding in real-world physics. A surface could be shiny or matte, but the numbers were arbitrary.

**Physically-Based Rendering** replaced that with a model grounded in how light actually interacts with matter. The core insight: surfaces are either **metallic** (reflecting the environment in a tinted way) or **dielectric** (reflecting a small amount of light directly and absorbing or scattering the rest). Two or three texture maps encode these properties:

- **Albedo** (or base color): the intrinsic color of the surface, separate from lighting.
- **Roughness** (or smoothness): how sharp or blurry reflections are. A perfectly smooth surface is a mirror; a perfectly rough one is chalk.
- **Metallic**: whether the surface behaves as a conductor of electricity (metal) or an insulator (everything else).
- **Normal map**: fakes small surface geometry detail without adding real polygons.

When an artist uses PBR correctly, a material looks believable under any lighting condition — day, night, indoors, outdoors — without needing to retune per-scene. This is why modern games can ship assets that feel consistent across wildly different environments.

All three major engines (Unity, Unreal, Godot) use PBR as their standard material model. The terminology differs slightly (Unreal calls its PBR system the "physically-based material" model; Unity calls its equivalent "Standard" or "Lit"), but the underlying physics are equivalent.

```json
{
  "material": "CrateWood",
  "shader": "Universal Render Pipeline/Lit",
  "albedo": "wood_basecolor.png",
  "normalMap": "wood_normal.png",
  "metallic": 0.0,
  "roughness": 0.65
}
```

### Global Illumination: The Holy Grail

Direct lighting — light travelling straight from a source to a surface — is straightforward to compute. **Global illumination (GI)** is the hard part: light bouncing between surfaces, filling shadows with soft ambient color, making the underside of a table bright if a white floor nearby is reflecting light.

GI makes scenes feel real. Without it, shadowed areas go completely black, which is visually wrong and jarring.

There are three broad strategies for GI in real-time games:

**Baked GI.** Run an offline light baking process (minutes to hours) that computes bounced light and stores it in static textures called **lightmaps** or spherical harmonic volumes. At runtime, the cost is nearly zero — you're just sampling a pre-computed texture. The catch: baked GI only works for static geometry. Moving characters, doors, crates — anything dynamic — don't participate in baked GI correctly. All three major engines support baked GI.

**Screen-Space GI (SSGI) and Screen-Space Reflections (SSR).** Use what's already on screen — the G-buffer — to approximate bounced light and reflections. This is cheap and purely dynamic, but it breaks when the contributing surface isn't on screen (a light source just off camera doesn't reflect, causing a jarring pop) and has view-angle artifacts. Good as a supplement, not a primary GI solution.

**Real-time GI.** Fully dynamic global illumination, updating every frame. This is the hardest problem in real-time graphics. Two approaches have reached production quality:

Unreal Engine's **Lumen** uses a combination of signed distance field tracing and screen-space techniques to deliver real-time GI that updates dynamically. It handles moving lights, day-night cycles, and fully destructible geometry changing the lighting. It is hardware-intensive and scales down automatically for lower-end hardware, but its full-fidelity mode requires modern GPUs.

Unity's **Adaptive Probe Volumes** (part of HDRP) use a grid of probes that capture ambient lighting and update dynamically, though they are not as fully dynamic as Lumen — large sudden light changes can show probe update latency. Unity also offers **Screen Space Global Illumination** in HDRP as a supplement.

Godot's **Forward+** renderer (Vulkan-based) includes support for screen-space ambient occlusion and reflections. Godot 4 added significant GI improvements including a **VoxelGI** system and a **LightmapGI** workflow, plus an **SDFGI** (Signed Distance Field Global Illumination) system for dynamic GI at medium quality. SDFGI is Godot's closest analog to Lumen — less sophisticated but real-time and free.

### Unreal's Nanite: Virtualised Geometry

Nanite is Unreal Engine's virtualized geometry system, introduced in Unreal Engine 5. The classic problem in 3D games: highly detailed meshes have millions of polygons but you can't render millions of polygons for hundreds of objects every frame. The solution before Nanite was **LODs** (Level of Detail) — swap in lower-poly versions of a mesh as it moves farther away, hand-authored by artists.

Nanite eliminates this LOD workflow for static geometry. It treats mesh data like a texture — streaming in only the detail the screen actually needs, at the resolution of roughly one polygon per pixel. A sculpture with ten million polygons looks indistinguishable from a two-million polygon version when viewed from a distance, because Nanite only actually renders the triangles the camera can see at sufficient size.

This has a meaningful practical consequence: Unreal artists can sculpt at true photogrammetry or film-quality detail and drop it directly into the scene without creating LODs. It reshapes the art production pipeline.

Nanite has constraints: it only works on static, opaque meshes. Skinned meshes (animated characters), transparent materials, and some deformation-based effects fall outside Nanite's scope. But for architectural visualization, open-world terrain, and environment art, it is a genuine leap.

No equivalent system exists in Unity or Godot at the time of writing. Both use traditional LOD workflows for their high-fidelity targets.

### Unity's Render Pipeline Architecture: URP and HDRP

Unity made a major architectural pivot in recent years by replacing its older built-in render pipeline with a framework called the **Scriptable Render Pipeline (SRP)**. Instead of one fixed renderer, Unity provides two pre-built SRP implementations — and you can write your own.

**Universal Render Pipeline (URP)** is Unity's mid-range renderer, targeting mobile, console, and mid-tier PC. It is forward-rendering based, highly optimized for draw call batching, and tunable down to run on weak hardware. Its shader model is less capable than HDRP's, but the performance ceiling is much higher in the "runs everywhere" sense. Most Unity indie and AA games target URP.

**High Definition Render Pipeline (HDRP)** is Unity's AAA-tier renderer, targeting high-end PC and current-generation consoles. It is deferred-capable, supports volumetric lighting, hair shaders, subsurface scattering, screen-space effects, and most of the features expected in a AAA title. The tradeoff: it does not run on mobile, it requires more GPU memory, and it is significantly harder to configure and optimize.

A critical practical constraint: **you choose at project creation and migration between them is painful.** Shaders and materials are not cross-compatible. If you start on URP and later try to move to HDRP (or vice versa), you will need to re-author many of your materials. This is not a decision to make lightly.

Godot 4 uses a Vulkan-based **Forward+** renderer as its primary path (equivalent to URP in capability tier, suitable for mid-to-high range PC and console) and a **Mobile** renderer for lower-end devices. There is no built-in equivalent to HDRP's top-end feature set, though Godot's renderer is actively developed and the gap has been narrowing.

### Physics Engines

The renderer handles what you see. The physics engine handles what happens.

At runtime, the physics engine maintains a **world** of rigid bodies, colliders, constraints, and forces. Every fixed timestep (often 50 or 60 Hz, independent of the render frame rate) it:

1. Detects intersections between colliders (**collision detection**, often in two phases: a cheap broadphase using bounding boxes, then a precise narrowphase using actual shapes).
2. Resolves penetrations and computes impulses (**collision response**).
3. Integrates forces and velocities to move bodies (**integration**).
4. Handles **joints** and **constraints** (hinges, springs, cloth, ragdolls).
5. Wakes and sleeps bodies (bodies that haven't moved for a while are "slept" to save CPU).

**Unity** uses **PhysX** (by NVIDIA) as its default 3D physics engine — the same engine used in many AAA games and Unreal Engine. Unity's **Data-Oriented Technology Stack (DOTS)** adds a parallel, multithreaded physics layer via **Unity Physics** (pure C#) and **Havok Physics** (Havok's commercial solver, licensed through Unity) for jobs that need more scale or determinism. For 2D physics, Unity uses **Box2D**, the classic open-source 2D physics library.

**Unreal Engine** uses **Chaos Physics**, Epic's own physics engine introduced to replace PhysX. Chaos handles rigid bodies, cloth simulation (Chaos Cloth), hair physics (Chaos Hair), and destruction (Chaos Destruction — fracturing geometry in real time). It is deeply integrated with Unreal's asset pipeline. Prior to Chaos becoming stable, Unreal used PhysX; some legacy content or plugins may still reference PhysX behaviors.

**Godot** uses **GodotPhysics** — its own built-in physics engine — as the default for both 2D and 3D. GodotPhysics prioritizes simplicity and determinism over raw performance. For projects that need more power, Godot supports integrating **Jolt Physics** via a plugin; Jolt is a high-performance open-source physics engine that is gaining significant adoption in the indie space. Godot's 2D physics is also first-class and uses the same architecture as its 3D counterpart, sharing collision layers, masks, and signal (event) systems.

### Colliders and Their Tradeoffs

Regardless of engine, physics collision works through **colliders** — simplified shapes attached to objects:

- **Primitive colliders** (sphere, box, capsule, cylinder) are the fastest to compute. Capsules are the standard for characters: they slide along surfaces without catching on edges.
- **Convex mesh colliders** fit a convex hull around a mesh. More accurate than primitives, still fast (no concave collision detection needed).
- **Concave (or triangle mesh) colliders** match the mesh exactly. Very expensive and typically only valid for static geometry (most engines forbid concave colliders on moving bodies).

The practical rule: *use the simplest collider that games-correctly.* A character controller with a triangle mesh collider of a humanoid is wildly over-precise and will catch on every tiny surface irregularity. A capsule slides cleanly.

### First-Class 2D

One of Godot's most distinctive qualities is that **2D is not an afterthought**. Godot has a completely separate 2D physics engine, 2D coordinate system, 2D scene tree, and 2D renderer — they share the same conceptual model as the 3D counterparts but operate independently. A 2D Node2D is not a 3D Node3D with one axis flattened; it's a different thing with pixel-space coordinates, a canvas, and a fully different transform pipeline.

This matters because 2D games have different needs: sprites are often pixel art and need nearest-neighbor filtering or pixel-perfect alignment; coordinates in pixels rather than meters; collision shapes that don't need 3D collision detection. Godot embraces this fully.

Unity's 2D support arrived later in Unity's life and is built on top of the 3D engine — a 2D scene is really a 3D scene viewed from the front with a flat camera. This isn't bad; many excellent 2D Unity games ship every year. But pixel-perfect rendering, tilemaps, and 2D lighting required Unity to bolt features on over multiple releases, and some 2D workflows feel less ergonomic than their 3D counterparts.

Unreal Engine's 2D story is the weakest of the three. Unreal has a **Paper2D** plugin for 2D sprites and tilemaps, but it has been described as legacy and under-maintained. Teams that need a polished 2D experience and want Unreal's ecosystem are often better served by using Unreal for 3D worlds with stylized rendering than for true 2D games.

If your project is primarily 2D — platformer, top-down RPG, pixel art game, visual novel — Godot is the strongest default choice among the three engines, and Unity is a reasonable runner-up.

### 2D vs. 3D: The Structural Implications

Choosing 2D vs. 3D affects more than art style:

**Collision and physics** have completely different computational costs and accuracy requirements. 3D collision detection is more expensive and introduces problems (tunneling at high speed, character controller edge-catching) that don't exist in the same form in 2D.

**Camera work** in 2D is straightforward translation and zoom. In 3D you deal with field of view, clipping planes, frustum culling, gimbal lock in rotation, and the need to manage the camera rig as its own subsystem.

**Asset authoring** for 3D requires modeling, UV unwrapping, PBR texturing, and rigging for animation. A 2D game can ship competitive art with a fraction of that toolchain.

**Pathfinding and AI** in 3D requires navigation meshes; in 2D a simple grid or polygonal navmesh suffices.

A hybrid approach — 3D world with 2D UI, or 3D environment with 2D characters (the "2.5D" style) — is entirely supported in all three engines but adds the complexity of managing two coordinate systems.

---

## The Workflow (copy this)

This is a decision procedure for choosing and configuring an engine's runtime systems for a new project.

**Step 1: Classify your project's dimension and visual target.**
Pick from this matrix:

- Pure 2D (pixel art, sprites, flat UI) → Godot first, Unity second
- 2D with physics richness (destructible terrain, soft bodies in 2D) → Unity (Box2D ecosystem is mature)
- 3D stylized (cartoon, cel-shaded, low-poly) → Godot or Unity URP
- 3D mid-fidelity (AA game, realistic but not cinematic) → Unity URP or Unreal with scalable settings
- 3D AAA-photorealistic (open world, cinematic lighting, film-quality) → Unreal Engine; evaluate Lumen/Nanite compatibility
- 3D architectural visualization or VR showcase → Unreal Engine HDRP or Unreal natively

**Step 2: Identify your lighting requirements.**
- Fully static scenes (no day-night, no moving lights) → baked GI works fine in any engine
- Dynamic lights but limited count → forward rendering, any engine
- Many dynamic lights, large open world → deferred, Unreal's Lumen is strongest; Unity HDRP deferred for mid-tier
- Real-time GI on modest hardware → Godot SDFGI for medium quality; Unreal Lumen with scalability settings

**Step 3: Identify your physics requirements.**
- Basic collisions, character controller, simple joints → any engine, default physics
- Large numbers of rigid bodies (city full of debris, physics puzzler) → Unity DOTS/Havok or Unreal Chaos
- Destruction (shattering geometry) → Unreal Chaos Destruction
- Cloth and soft bodies → Unreal Chaos Cloth (most production-ready); Unity has Cloth component (limited)
- 2D physics with fine control → Godot or Unity Box2D
- Deterministic physics for multiplayer lockstep → look explicitly for deterministic solver; Jolt+Godot or Unity Physics in deterministic mode

**Step 4: Audit your platform targets.**
- Mobile-only or mobile-primary → Unity URP or Godot Mobile renderer; Unreal can target mobile but is heavier
- Console and PC → all three support major consoles; verify each platform's license terms
- WebGL/web export → Godot has strong web export; Unity WebGL is mature; Unreal WebGL is experimental/limited
- VR → Unity and Unreal have deep VR ecosystems; Godot VR support is growing but younger

**Step 5: Prototype the hardest visual/physics element first.**
Don't commit an engine to a project based on marketing materials. Spend a weekend proving that the hardest element works: can you get the dynamic lighting you need? Does the physics simulation feel right? Can you hit your target frame rate on your lowest-spec target device?

---

## Produce the Artifact

The lesson handle is: *Given a project's visual and physics needs, name which engine's runtime strengths fit best and justify it qualitatively — with no fabricated benchmarks.*

Practice this with three hypothetical projects. For each, speak out loud or write down your recommendation and its rationale. The justification must reference actual engine capabilities, not preferences or hearsay.

---

**Project A: "Hollow Depths"** — A 2D action-platformer with pixel art aesthetics, fluid physics (water, sticky goo), and a planned mobile port (iOS and Android).

Work through it: The project is 2D and needs first-class 2D physics (fluid interaction, sticky surfaces — which need custom physics behavior). A mobile port means you need a renderer that scales down aggressively. Unreal is a poor fit: Paper2D is aging and mobile weight is high. Unity is viable: Box2D, good mobile URP, and Unity's 2D tools are mature. Godot is also strong: native 2D physics, the Mobile renderer, and lean export sizes. Godot's GDScript makes rapid iteration easy for a small team. If the team is small and values engine transparency, Godot. If the team is bigger and needs the Unity asset store ecosystem or existing C# expertise, Unity.

Your output: "For Hollow Depths, I'd recommend Godot as the primary candidate. It has first-class 2D physics, a separate Mobile renderer that targets iOS/Android efficiently, and lean export sizes. Unity is a strong alternative if the team has existing C# expertise or needs the Asset Store. Unreal is a poor fit because Paper2D is limited and Unreal's mobile weight would hurt export performance."

---

**Project B: "Ironhaven"** — An open-world sci-fi RPG for PC and current-gen consoles, targeting cinematic lighting (dynamic day-night cycle, interior and exterior environments) and large environment geometry (massive ruins, detailed cityscapes).

Work through it: Open world, cinematic, dynamic lighting, and large geometry are Unreal Engine's core strengths. Lumen handles the dynamic GI needed for a day-night cycle. Nanite handles detailed ruins and cityscapes without manual LOD authoring. The PC and current-gen console targets match where Unreal's full feature set applies. Unity HDRP could achieve similar visual quality but Nanite's geometry streaming is a genuine differentiator for scale. Godot could achieve respectable results but lacks the production-proven tooling at this scale and fidelity.

Your output: "For Ironhaven, Unreal Engine is the strongest fit. Lumen provides production-ready real-time GI for the day-night cycle without baking. Nanite removes the manual LOD authoring burden for dense cityscapes and ruins. The open-world scale and cinematic lighting target are Unreal's home territory. Unity HDRP is a viable alternative but the art pipeline would require more manual LOD work. Godot would require significant custom tooling to hit this fidelity target at scale."

---

**Project C: "Glyph Garden"** — A relaxing mobile puzzle game with stylized 3D graphics, no physics simulation (objects snap to grid, no rigid body simulation), and a web export for browsers.

Work through it: No physics simulation means the physics engine choice is almost irrelevant — just needs trigger volumes for tap detection. Stylized 3D on mobile and web means you want a forward renderer with a low GPU budget. Unreal's footprint on mobile and its experimental WebGL support make it a poor choice. Unity URP is excellent for stylized mobile 3D and has a mature WebGL exporter. Godot's Forward+ renderer runs well on mid-range mobile and Godot's web export is notably clean. Both Unity and Godot are strong; Godot's lighter runtime makes the web export smaller, which matters for browser load times.

Your output: "For Glyph Garden, Godot or Unity URP are both good fits. The absence of physics simulation means that's not a differentiating factor. Godot's web export produces smaller bundles and its Mobile renderer is lean. Unity URP has a more mature mobile optimization workflow and wider ecosystem support. Unreal is a poor fit due to heavy mobile runtime and limited WebGL maturity."

---

Once you can run through this reasoning fluently for unfamiliar project descriptions — pulling up engine-specific capabilities by name and articulating the tradeoffs — you have the lesson handle.

---

## Pitfalls

1. **Choosing an engine based on visual output demos without checking platform targets.**
A Unreal Engine demo reel showing photorealistic forests is impressive, but that reel runs on a beefy desktop GPU. If your game must run on mid-range Android phones, that render pipeline is not available to you on that hardware without significant downscaling.
*Fix:* Always identify your lowest-spec target device before evaluating engine visuals. Test on that device, not your development machine.

2. **Treating the physics engine as a black box and then fighting it.**
Physics engines make assumptions: objects shouldn't be extremely small or extremely large (floating-point precision breaks), they shouldn't move so fast they tunnel through colliders, and they expect the physics timestep to be fixed. Violating any of these produces bizarre behavior that is hard to debug.
*Fix:* Read the physics guidelines for your engine early. Use the recommended unit scale (1 unit = 1 meter is universal advice). Enable continuous collision detection for fast-moving objects. Never move a rigidbody via its Transform directly; use forces or velocity.

3. **Mixing render pipelines in Unity mid-project.**
Unity's URP and HDRP are not compatible. A material authored for HDRP will render as solid pink in URP, and vice versa. Teams sometimes start in URP and then decide they want HDRP features, triggering a painful material re-authoring pass.
*Fix:* Decide your pipeline at project creation. If in doubt, URP is the safer default because it can run on more platforms. You can achieve strong visuals in URP with careful material and lighting work.

4. **Using concave mesh colliders on moving objects.**
This is either forbidden or extremely expensive in most engines. A character with a triangle-mesh collider of their exact silhouette will catch on every surface irregularity and slow the physics solver.
*Fix:* Use capsules for characters, convex hulls for complex props, and reserve triangle-mesh (concave) colliders for static world geometry.

5. **Assuming baked GI will just work for a dynamic world.**
Baked lightmaps look beautiful — until a door opens, a light turns off, or an object moves. Baked lighting doesn't update. Scenes with baked GI and moving lights look broken because the shadows don't update.
*Fix:* Design your lighting approach to match the scene's dynamism. Fully static scenes: bake. Scenes with some dynamic elements: bake statics, add dynamic lights for moving objects with a low light count. Fully dynamic open worlds: use real-time GI (Lumen, SDFGI) or accept probe-based approximations for dynamic objects.

6. **Ignoring the fixed physics timestep.**
The physics engine updates at a fixed rate (commonly 50 Hz in Unity and Godot, configurable). The render rate may be 30, 60, 90, or 144 Hz. Input that arrives between physics steps won't be processed until the next step. Visual interpolation of physics objects between steps is a separate mechanism.
*Fix:* Apply physics-driven movement in `FixedUpdate` (Unity) or `_physics_process` (Godot), not in the frame-rate-dependent update. For visual smoothness, enable physics interpolation.

7. **Fabricating benchmarks when recommending engines to collaborators.**
"Unreal is 40% faster than Unity at rendering" or "Godot physics runs at twice the FPS" — these claims depend entirely on the specific game, hardware, renderer settings, scene complexity, and how optimization was done. No single number is meaningful.
*Fix:* Make qualitative claims. "Unreal's Nanite removes manual LOD overhead for dense geometry." "Godot's web export produces leaner bundles than Unity's WebGL export in typical projects." These can be defended. Raw performance numbers cannot be generalized.

---

## Terms Used

- **Render pipeline (graphics pipeline):** The sequence of GPU stages that transform 3D scene data into a 2D image: geometry submission, vertex shading, rasterization, fragment shading, output.
- **Vertex shader:** A GPU program that runs once per vertex, transforming its 3D position into screen space.
- **Fragment shader (pixel shader):** A GPU program that runs once per screen pixel, computing its final color from material data, textures, and lighting.
- **Rasterization:** The process of converting triangle geometry into discrete pixels for the fragment shader to process.
- **Forward rendering:** Lighting computed per object during its draw call; cost grows with (lights × objects).
- **Deferred rendering:** Geometry data written to a G-buffer first; lighting computed in a second pass against all visible pixels; cost grows with (lights + objects).
- **G-buffer (Geometry buffer):** A set of off-screen textures storing per-pixel surface properties (normal, albedo, roughness, depth) used by deferred rendering.
- **PBR (Physically-Based Rendering):** A material and lighting model grounded in real-world physics of light interaction, using albedo, roughness, and metallic properties.
- **Albedo:** The intrinsic color of a surface, independent of lighting.
- **Roughness:** How sharp (low roughness) or diffuse (high roughness) specular reflections are.
- **Metallic:** Whether a surface behaves as an electrical conductor (metal) or insulator (dielectric) for light interaction purposes.
- **Normal map:** A texture encoding surface micro-geometry as direction vectors, faking detail without adding real polygons.
- **Global illumination (GI):** Lighting that accounts for light bouncing between surfaces, not just direct light from sources.
- **Baked GI / lightmaps:** Pre-computed GI stored as textures; zero runtime cost but only valid for static geometry.
- **Lumen:** Unreal Engine 5's real-time global illumination and reflection system using SDF and screen-space techniques.
- **Nanite:** Unreal Engine 5's virtualized geometry system that streams mesh detail at the resolution of visible screen pixels, eliminating manual LOD for static opaque meshes.
- **SDFGI (Signed Distance Field Global Illumination):** Godot 4's dynamic GI system using signed distance fields; medium quality, real-time.
- **LOD (Level of Detail):** Pre-authored lower-polygon versions of a mesh swapped in as the camera moves farther away.
- **URP (Universal Render Pipeline):** Unity's cross-platform forward renderer targeting mobile, console, and mid-tier PC.
- **HDRP (High Definition Render Pipeline):** Unity's high-fidelity deferred-capable renderer targeting high-end PC and current-gen consoles.
- **SRP (Scriptable Render Pipeline):** Unity's framework for creating custom or selecting built-in render pipelines.
- **Forward+ renderer:** Godot 4's primary Vulkan-based renderer; forward rendering with clustered lighting for better many-light handling.
- **Collider:** A simplified shape attached to a game object used for collision detection and physics response.
- **Broadphase / Narrowphase:** Two-stage collision detection: broadphase uses cheap bounding volumes to find candidate pairs; narrowphase tests the actual shapes precisely.
- **Rigid body:** A physics body that simulates mass, velocity, and forces but doesn't deform.
- **Physics timestep (fixed timestep):** The fixed interval at which the physics simulation updates, independent of the render frame rate.
- **Continuous collision detection (CCD):** A physics mode that checks for collisions between physics steps, preventing fast-moving objects from tunneling through thin geometry.
- **PhysX:** NVIDIA's physics engine, used by Unity (default 3D) and previously by Unreal.
- **Chaos Physics:** Epic's own physics engine in Unreal Engine 5, replacing PhysX; includes Chaos Destruction, Chaos Cloth, Chaos Hair.
- **Box2D:** An open-source 2D physics engine used by Unity for 2D physics.
- **GodotPhysics:** Godot's built-in physics engine for both 2D and 3D, prioritizing simplicity and determinism.
- **Jolt Physics:** A high-performance open-source physics engine; available to Godot via plugin.
- **Ragdoll:** A physics-driven character where bones become rigid bodies connected by constraints, producing procedural death/fall animations.
- **Navmesh (Navigation Mesh):** A polygon mesh representing walkable surfaces used by AI pathfinding.
- **Screen-space effects (SSGI, SSR, SSAO):** Visual effects computed using only what's visible on screen; fast but break when source geometry is off-screen.
- **VoxelGI:** Godot 4's baked or semi-dynamic GI using a voxel grid to capture lighting in a volume.
- **DOTS (Data-Oriented Technology Stack):** Unity's multithreaded, cache-efficient architecture using ECS and the job system, used by Unity Physics for high-scale simulation.
- **Lightmap:** A pre-baked texture storing static lighting information for surfaces, applied at runtime with near-zero cost.
- **Skinned mesh:** A mesh whose vertices are weighted to a skeleton of bones; used for characters and other animated objects. Excluded from Nanite's coverage.

---

## Going Deeper

**Before the next rung, practice these things:**

- Open one project in your engine of choice and change its render pipeline settings (or renderer if in Godot). Observe what breaks and why. This makes the pipeline choice tangible, not abstract.
- Create a scene with three light sources: one baked, one dynamic, one mixed (if your engine supports it). Play the scene and notice what updates in real time and what doesn't. This concretizes the baked-vs-dynamic GI distinction better than any explanation.
- Set up a basic physics scenario: a ball rolling down a ramp, hitting a stack of boxes. Then try replacing the ball's collider with a triangle mesh collider and notice the performance difference in the physics debug view. Then put it back.
- For Unreal users: enable Lumen and Nanite on a scene and look at the viewport stats. See which numbers change when you move a light vs. toggle a Nanite mesh. This gives you intuition for the cost model.
- Read the official documentation section on your engine's render pipeline options. Each engine's docs have a "choosing a render path" or "renderer comparison" section. This is the authoritative source for current capabilities.

**Bridging to L08:**

You now understand what the engine is doing every frame — drawing pixels and simulating physics. The next question is: how do you ship this to players? That means build pipelines, platform certification, distribution stores, licensing costs, and the business context that determines which engine a studio or indie developer can actually afford to run. L08 — Build, Deploy, and the Business Side — covers how to take your game from a local build to players' hands, and what the engines' licensing and royalty models actually mean for your project's viability.
