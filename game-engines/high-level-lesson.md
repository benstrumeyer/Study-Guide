# Game Engines — Unity, Unreal, and Godot: A Complete Mini-Course

Game engines are bundles of pre-solved software problems — rendering, physics, audio, input, scene management, scripting, asset handling, and shipping — that let you build an interactive, real-time world without reinventing a decade of graphics and systems programming first. This lesson takes you from "what even is a game loop" to "I can defend a multi-year engine strategy for an organization," using Unity, Unreal Engine, and Godot as the three worked examples throughout. By the end you will be able to: explain why games need a fundamentally different execution model than ordinary software; name what an engine gives you and what each of the three major engines is actually like to use day-to-day; compose a scene, write behavior, and move an asset from disk to a reusable instance in any of the three; reason about rendering and physics tradeoffs qualitatively; understand what it takes to actually ship a build and what each engine's business terms look like; and — at the top — make and defend a constraint-driven engine choice, including the choice to use no engine at all, at both the project level and the multi-year organizational level.

The ten levels build strictly on each other: you can't reason about rendering pipelines (Level 7) before you know what a scene is (Level 4); you can't make a defensible engine choice (Level 9) before you understand what each engine actually costs to ship with (Level 8). Work top to bottom.

## How to use this lesson

Read it once straight through, then use it as a sparring partner: ask to be quizzed on any level's "Prove it" prompt, or describe a hypothetical game and ask which engine fits and why. The Glossary at the end has every term used above — refer back to it instead of asking "what does X mean" if you want to keep the conversation moving.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Explain the game loop and why engines exist at all |
| 2 | Beginner | Name every subsystem an engine bundles and what each does |
| 3 | Novice | Give a fair, non-tribal profile of Unity, Unreal, and Godot |
| 4 | Novice | Compose a scene in the editor using cross-engine vocabulary |
| 5 | Intermediate | Attach behavior to objects in each engine's programming model |
| 6 | Intermediate | Trace an asset from raw file to reusable, instanced object |
| 7 | Advanced | Reason about rendering, physics, and 2D vs 3D tradeoffs |
| 8 | Advanced | Explain build/deploy across platforms and each engine's licensing |
| 9 | Expert | Run a constraint-based decision process, including going engine-less |
| 10 | Master | Defend a multi-year engine strategy and coach others through it |

---

## Level 1 — The Game Loop and Why Engines Exist

**Capability:** Explain in plain English what a computer does dozens of times a second to keep a game alive, and why writing all of that yourself is a mountain, not a molehill.

**Concept cluster:** game loop, frame, FPS, input-update-render cycle, delta time, real-time interactivity, event-driven vs. game-loop architecture, the from-scratch problem.

### Teaching

Ordinary software is **event-driven**: a spreadsheet sits idle until you click something, then reacts once and goes back to sleep. A game cannot do this. Enemies must keep patrolling, water must keep rippling, physics must keep simulating gravity — the world must never freeze just because your hands are off the keyboard. This is the single fact that makes games a different category of software, and it is the reason a **game loop** exists: a cycle that runs continuously, typically 60+ times per second, doing the same three things every pass — **read input**, **update the world**, **render a frame**.

Each full pass through that loop is a **frame**; **frames per second (FPS)** is how many of those passes complete in one second. At 60 FPS you have about 16.7 milliseconds per frame to read input, run all game logic (AI, physics, animation, timers), and draw a picture — miss that budget and the frame rate drops, which players feel as sluggishness even if they can't name why. Higher FPS isn't automatically "better" — it's a fit-for-purpose question: a competitive shooter benefits enormously from 120+ FPS input latency; a slow atmospheric puzzle game can be gorgeous at 30.

The trickiest early concept is **delta time**: the loop doesn't always take exactly the same amount of time per frame (a heavy scene, a background OS task, anything can cause a slow frame), so if you move an object a fixed number of pixels every frame, the game runs at different real-world speeds depending on hardware performance. The fix is to multiply all continuous movement by delta time — the number of seconds since the last frame — so an object covers the same real-world distance per second whether the game runs at 30 FPS or 144 FPS. This is called **frame-rate independence**, and forgetting it is the single most common beginner bug across every engine. Unity exposes this as `Time.deltaTime`; Unreal passes a `DeltaTime` parameter into `Tick()`; Godot passes `delta` into `_process(delta)`. Different names, identical concept, non-negotiable discipline.

Why does any of this justify a whole industry of engines? Because before your character can take a single step, someone has to: open a window and initialize a graphics context (DirectX/Metal/Vulkan/OpenGL — each with its own conventions); write the actual loop with correct, portable timing; parse image and 3D model file formats and upload them to the GPU as textures and vertex buffers; write shaders and a basic lighting model; poll keyboards, mice, and gamepads across every OS, each of which does this differently; build a hierarchical scene graph; write a collision-detection and physics-response system; build an audio mixer; and build a packaging system for each target platform. Each of those bullets is a serious project by itself — physics alone is close to a career specialty. A game engine is the accumulated, battle-tested solution to all of it, handed to you so you can spend your time on the game itself rather than the infrastructure beneath it. Going engine-less is a legitimate choice in narrow circumstances (extreme performance needs, unusual hardware, deliberate learning), but for the overwhelming majority of projects, an engine is the correct starting point.

**Prove it:** Explain in plain English what a computer does dozens of times a second to keep a game alive, and why writing all of that yourself is a mountain rather than a molehill.

---

## Level 2 — What a Game Engine Actually Provides

**Capability:** List the major subsystems an engine bundles and give a one-sentence job description for each — rendering, physics, audio, input, scene, scripting, assets, build.

**Concept cluster:** rendering, physics, audio, input handling, scene system, scripting/runtime, asset pipeline, build and deploy, subsystem bundling, engine vs. framework vs. library.

### Teaching

Think of an engine as a fully-stocked commercial kitchen: the stoves, permits, and refrigeration are already installed so you can focus on the food, not the plumbing. Eight subsystems are always present:

**Rendering** converts a scene description — meshes, materials, lights, cameras — into pixels by talking to the GPU through an API (DirectX, Metal, Vulkan, OpenGL), running vertex and fragment **shaders**, and writing the result to a **framebuffer**. It handles lighting models, shadows, post-processing, particles, and both 3D and 2D drawing. **Physics** simulates rigid bodies, **colliders** (simplified shapes used for collision instead of exact meshes), gravity, joints, and **raycasts** (fire an invisible line into the world and ask what it hits) so you don't hand-solve differential equations. **Audio** decodes, mixes, spatializes (3D-positions), and outputs sound, typically through routable **buses** with effects like reverb. **Input** normalizes keyboard, mouse, gamepad, and touch signals across every platform into an **action map** — your code asks "is Jump pressed?" and never cares which physical device answered. The **scene system** organizes every object in the world into a hierarchical tree (a **scene graph**) that you can save, load, and query; children inherit parent transforms, which is how grouping and rigs work. **Scripting/runtime** is the high-level language layer where your actual game logic lives, bridging your code to the compiled engine core. The **asset pipeline** ingests raw art/audio files and converts them into platform-optimized runtime formats. **Build and deploy** packages everything — scripts, assets, engine runtime — into a runnable artifact for a specific target platform.

The architectural pattern behind the scene system in Unity and Unreal is **composition over inheritance**: instead of deep class hierarchies, objects are inert containers that gain capability by attaching small, focused **components** (a Rigidbody component adds physics, a MeshRenderer adds visibility). Godot instead makes the **Node** itself carry both data and behavior — no separate component layer.

A crucial three-way distinction: a **library** (e.g., SDL, Box2D) is code you call — you're in charge and you drive the loop. A **framework** (e.g., MonoGame, libGDX) inverts control somewhat, giving you cross-platform primitives and a main loop but leaving scene management, physics, and editor tooling to you. A full **engine** bundles all eight subsystems above plus an editor and build tools — you trade some control for enormous speed. The right level depends on how many of the eight subsystems you genuinely need: if it's six or more, reach for an engine; if it's one or two, a targeted library may be faster and leaner.

**Prove it:** List the major subsystems an engine bundles and give a one-sentence job description for each — rendering, physics, audio, input, scene, scripting, assets, build.

---

## Level 3 — Meet Unity, Unreal, and Godot

**Capability:** Sketch a fair one-paragraph profile of each engine covering its primary language, origin, reputation, and who it suits — without cheerleading or trashing any of them.

**Concept cluster:** Unity/C#, Unreal/C++/Blueprints, Godot/GDScript/C#, engine origins, open-source vs. proprietary, target audiences, licensing posture at a glance.

### Teaching

**Unity** was founded in Copenhagen in 2004 with the explicit goal of democratizing game development — one engine, many platforms, accessible to small teams. Its scripting language is **C#**, a mature, statically typed, general-purpose language whose skills transfer well beyond games; Unity's runtime uses Mono or the ahead-of-time **IL2CPP** backend (C# → C++ → native code) for mobile/console performance. Architecturally, Unity is **GameObject + Component**: a GameObject is a nearly-empty container, and behavior comes entirely from attached components, notably scripts inheriting from **MonoBehaviour**. Unity's strengths are breadth: dominant in mobile, a vast Asset Store, huge community, mature 2D tooling, and broad platform reach including consoles and WebGL. Its licensing has been genuinely turbulent — historically a free Personal tier plus paid tiers, and in September 2023 a controversial "Runtime Fee" (a per-install charge, initially proposed retroactively) that Unity substantially walked back after industry backlash. This episode is now the canonical example of vendor licensing risk in the industry — always verify current terms directly on Unity's site rather than trusting any secondhand account, including this one.

**Unreal Engine**, from Epic Games, first shipped publicly in 1998 as the technology behind Epic's own AAA titles, and that DNA — built by people who need to render the most visually complex scenes in real time — persists. Its native language is **C++**, layered with **Blueprints**, a fully-featured node-based visual scripting system (not a beginner toy — production games ship substantial Blueprint logic). Unreal Engine 5 introduced two landmark rendering technologies: **Nanite**, virtualized geometry that streams only the mesh detail a pixel can actually show, eliminating manual level-of-detail (LOD) authoring for static opaque geometry; and **Lumen**, fully dynamic real-time global illumination that removes the need for baked lighting. Both are technically ambitious and hardware-hungry. Unreal's source is available to registered developers on GitHub under Epic's custom EULA (not OSI-open-source, but genuinely readable and forkable). Licensing is royalty-based: free during development, a percentage of gross revenue above a threshold once shipped (historically 5%; verify current terms). Unreal suits teams targeting photorealistic 3D, AAA or near-AAA production, and projects where visual quality is the central differentiator — its learning curve, by contrast, genuinely humbles experienced programmers.

**Godot** was created by Juan Linietsky and Ariel Manzur in Argentina, open-sourced under the **MIT license** in 2014, and is now fostered by the nonprofit Godot Foundation rather than owned by any company. Its primary language is **GDScript**, a Python-inspired language purpose-built for describing node/scene behavior, with first-class C# support and GDExtension for native code. Godot's architecture is a **Node tree**: every object is a typed Node (MeshInstance3D, CharacterBody3D, Camera3D, etc.), and reusable groups of nodes are saved as **scenes**, which can be **instanced** inside other scenes. Godot 4 (2023) was a major rewrite that brought a Vulkan-based renderer, much stronger 3D, and language improvements. Godot's standout strength is **first-class 2D** — a genuinely separate 2D coordinate system, renderer, and physics engine rather than 3D-with-a-flat-camera. Because MIT imposes no royalties, fees, or revenue thresholds — ever, by construction, no company can retroactively change these terms — Godot is the default answer for developers who want to eliminate licensing risk entirely. Its tradeoff is a smaller ecosystem: fewer tutorials, fewer marketplace assets, historically thinner console support (often requiring third-party porting houses).

The single most important habit at this level is refusing tribal loyalty: every comparative claim should carry an implicit "...for this kind of project." And always distinguish "free to use" (Unity's tier, Unreal's pre-royalty period) from "MIT licensed" (Godot) — the former is a company's current policy and can change; the latter categorically cannot be revoked on code already released under it.

**Prove it:** Sketch a fair one-paragraph profile of each engine covering its primary language, origin, reputation, and who it suits — without cheerleading or trashing any of them.

---

## Level 4 — The Editor and Scene Workflow

**Capability:** Walk through composing a simple scene — ground, a player, a camera — using editor concepts that map cleanly across Unity, Unreal, and Godot.

**Concept cluster:** the editor, viewport, scene/level, hierarchy tree, GameObject vs. Actor vs. Node, Inspector/Details panel, play mode, scene composition, cross-engine naming map.

### Teaching

Every major editor is organized around the same three zones, whatever they're labeled. The **viewport** is the central 3D or 2D canvas where you navigate and place objects — Unity's Scene view, Unreal's Level Viewport, Godot's 3D/2D Viewport, all navigated almost identically (orbit, pan, zoom). The **hierarchy/tree** panel lists every entity in the scene as a nested tree — Unity's Hierarchy, Unreal's World Outliner, Godot's Scene Tree — click an entry to select it in the viewport and vice versa. The **Inspector/Details** panel shows every configurable property of the currently selected entity — position, components, script variables — and edits happen here, live, without recompiling.

The fundamental placeable entity differs by name but not by underlying idea: Unity's **GameObject** is a nearly-empty container that gains capability purely from attached **Components**; Unreal's **Actor** is similar but ships more pre-built (a `Pawn`/`Character` already has a movement component and collider); Godot's **Node** is the most granular of the three — there's a specific node type for each capability (MeshInstance3D just renders, CollisionShape3D just defines physics bounds), and you build entities as small sub-trees of nodes rather than attaching components to a blank container. The saved container that holds a collection of these entities is a **Scene** (`.unity`) in Unity, a **Level** (`.umap`) in Unreal, and a **Scene** (`.tscn`) in Godot — same concept, different filename convention. A crucial universal property is the **Transform** — position, rotation, scale — present on every spatial entity in all three engines (though coordinate conventions differ: Unity is left-handed Y-up, Unreal left-handed Z-up, Godot right-handed Y-up — a mismatch worth knowing exists even if you don't memorize the axes yet).

**Play Mode** (Unity), **Play-In-Editor/PIE** (Unreal), or simply pressing the Run button (Godot) launches a live simulation right inside the editor — no separate build step. The near-universal gotcha: edits made *while* in play mode are discarded the moment you stop, because play mode is for testing, not authoring. Every newcomer loses a perfectly-tuned crate position to this at least once.

**Cross-engine naming map** (memorize this table — it removes 90% of the "wait, what's this called in Unity" confusion):

| Concept | Unity | Unreal | Godot |
|---|---|---|---|
| World container | Scene | Level | Scene |
| Fundamental entity | GameObject | Actor | Node |
| Capability attachment | Components | Components | Child Nodes |
| Reusable template | Prefab | Blueprint asset | Instanced/Packed Scene |
| Hierarchy panel | Hierarchy | World Outliner | Scene Tree |
| Properties panel | Inspector | Details | Inspector |
| Live test run | Play Mode | PIE | Run Scene |

Composing a minimal scene is nearly identical across all three: add a ground plane at the origin, add a player placeholder (a capsule) positioned so it sits *on* the ground (its vertical position should be roughly half its height, not zero, or it clips through), confirm a camera is present and aimed at the scene, add a directional light (an empty scene is pitch black — Unreal's blank "Empty Level" template genuinely has nothing, not even a light), then press play and observe.

**Prove it:** Walk through composing a simple scene — ground, a player, a camera — using editor concepts that map cleanly across Unity, Unreal, and Godot.

---

## Level 5 — Scripting and the Programming Model

**Capability:** Conceptually attach a "move when a key is pressed" behavior in each engine, naming the right base class or node and the correct lifecycle hook.

**Concept cluster:** Unity's component model and MonoBehaviour, Unreal's Actor/Component plus Blueprints, Godot's node-attached scripts, lifecycle callbacks, C# vs. C++ vs. GDScript tradeoffs, visual vs. text scripting.

### Teaching

Behavior gets attached to objects differently in each engine, but every path shares the same shape: an **init hook** that runs once, and a **per-frame hook** that runs every loop iteration — the game loop from Level 1, made tangible.

In **Unity**, you write a C# class inheriting from **MonoBehaviour** and attach it as a component. `Start()` runs once on the object's first active frame (after all `Awake()` calls across every object have already run — use `Awake()` only for self-initialization, `Start()` for anything referencing other objects); `Update()` runs every frame; `FixedUpdate()` runs on physics' fixed timestep and is where Rigidbody movement belongs; `LateUpdate()` runs after all Updates (useful for cameras that follow a player without jitter). Public fields on a MonoBehaviour become tweakable Inspector sliders automatically.

In **Unreal**, you extend `AActor` (or a subclass like `ACharacter`) in C++ for full control, or build the same logic visually in **Blueprints** — a node-graph where "execution wires" show control flow and "data wires" show data flow. `BeginPlay()` is the init hook; `Tick(float DeltaTime)` is the per-frame hook, but it must be explicitly enabled (`PrimaryActorTick.bCanEverTick = true` in the constructor) or it silently never fires. Blueprints and C++ interoperate constantly in production: a C++ class exposes functions/properties via `UFUNCTION`/`UPROPERTY` macros, and a Blueprint subclass extends it graphically — this hybrid (systems in C++, gameplay logic in Blueprint) is the industry norm at scale.

In **Godot**, you attach a script directly to a Node and declare which node type it extends (`extends CharacterBody3D`). `_ready()` fires once the node and all its children have entered the scene tree; `_process(delta)` fires every frame; `_physics_process(delta)` fires at the fixed physics rate and is where physics-driven movement belongs (using `_process` for physics movement produces jittery, incorrect collision). `move_and_slide()` is a CharacterBody built-in that applies the node's velocity and handles collision response for you.

Side by side: init hook is `Start()` / `BeginPlay()` / `_ready()`; per-frame hook is `Update()` / `Tick(DeltaTime)` / `_process(delta)`; physics hook is `FixedUpdate()` / an internal Unreal substep / `_physics_process(delta)`; delta-time variable is `Time.deltaTime` / `DeltaTime` / `delta`.

**Language tradeoffs, honestly stated:** C# (Unity, and Godot via .NET) is managed and garbage-collected, has excellent tooling, and is approachable for developers from web/app backgrounds. GDScript is even more approachable — dynamically typed, Python-like, zero compile step, fastest iteration of the three — but its ecosystem outside Godot is effectively zero. C++ (Unreal) gives maximum performance and full engine-source access at the cost of compile times and a genuinely steep learning curve. **Visual scripting** (Blueprints) lowers the barrier for designers and non-programmers and shines for rapid prototyping and visualizing branchy event flow, but struggles at scale: version control on binary graph files is painful, refactoring tooling is far less mature than text IDEs, and interpreted bytecode loses to native code in tight inner loops. The pragmatic studio pattern: text language for systems and anything performance-sensitive, visual scripting for the outer layer where designers need autonomy. (Godot removed its own VisualScript system in version 4, judging GDScript approachable enough that a node-graph added maintenance burden without enough benefit.)

**Prove it:** Conceptually attach a 'move when a key is pressed' behavior in each engine, naming the right base class or node and the correct lifecycle hook.

---

## Level 6 — The Asset Pipeline

**Capability:** Trace one art asset from a raw file on disk to a reusable, instanced object placed many times in a scene, in each engine's specific terms.

**Concept cluster:** importing assets, common formats (PNG, glTF/FBX, WAV/OGG), import settings and reimport, Unity prefabs, Godot scene instancing, Unreal asset/Blueprint assets, references and meta files, asset store/marketplace ecosystems.

### Teaching

Think of a car factory: raw steel (the raw file) gets stamped into door panels (imported assets), stored as a blueprint (a reusable template), and stamped out as many cars (instances) as needed — each sharing the template but carrying its own overrides.

**Raw files** — PNG/JPEG/TGA textures, FBX/glTF/OBJ meshes, WAV/OGG/MP3 audio — are source material, not runtime assets: a 4096×4096 PNG is a huge, uncompressed grid the GPU can't sample efficiently. **Import** is the engine reading that raw file and producing an internal, optimized representation: textures get GPU-native compression (DXT/BC on desktop, ASTC on mobile, ETC2 on Android) and mip maps; meshes become vertex/index buffers; audio gets transcoded. This conversion is non-destructive — the raw file stays untouched on disk, and the engine caches its converted version (Unity's `Library/`, Unreal's DerivedDataCache, Godot's `.godot/imported/`). **Import settings** are the knobs controlling this — compression format, scale factor, mip-map generation, audio load type — and changing them triggers a reimport. Getting import settings right is one of the highest-leverage optimizations available: an uncompressed 4K texture can eat 64MB of VRAM; the same texture compressed to BC1 uses roughly 5.5MB with minimal visible loss.

Every engine needs to remember your import choices. Unity generates a `.meta` sidecar file per asset holding a stable GUID plus import settings — **these must be committed to version control**, or a teammate's machine assigns new GUIDs and breaks every reference. Godot stores similar metadata in `.import` files. Unreal converts everything into its own `.uasset` binary format inside `Content/`, with the original source file kept outside that folder as reference-only.

An imported asset alone is inert — you need a **reusable template** combining mesh, materials, scripts, and config into one placeable unit. Unity's is the **Prefab**: a saved GameObject hierarchy; dragging it into a scene creates a linked **Prefab Instance** — edit the source Prefab and every instance updates, while individual instances can carry **Overrides** for one-off differences. Godot's equivalent is simply a **Scene** (`.tscn`) — everything is a scene, so you **instance** one scene inside another (`preload(...).instantiate()`), and **Inherited Scenes** give you Prefab-Variant-like specialization. Unreal's is a **Blueprint Class** built from an imported **StaticMesh** (rigid, non-animating) or **SkeletalMesh** (animated, skinned) asset — drag it into a Level as many times as needed, and editing the Blueprint updates every placed instance after compiling. Under the hood, all three use **GPU instancing** so fifty copies of one template share a single GPU mesh upload rather than duplicating memory per copy.

Format-wise, **glTF** (Khronos Group, the "JPEG of 3D") is the modern open, compact standard with well-defined units and PBR materials baked in; **FBX** is Autodesk's older proprietary format, ubiquitous but prone to scale/axis surprises because there's no universal unit standard across exporting tools (Blender vs. Maya vs. Unity's own 1-unit-= 1-meter assumption). Prefer glTF when you have the choice. Each engine also has a marketplace — Unity's Asset Store (huge, oldest), Unreal's Fab/Marketplace (large, Unreal-native `.uasset` packs), Godot's Asset Library (smaller, skews toward scripts/plugins reflecting the community-driven ecosystem) — which accelerate projects but require the same import-settings scrutiny as anything you make yourself.

**Prove it:** Trace one art asset from a raw file on disk to a reusable, instanced object placed many times in a scene, in each engine's specific terms.

---

## Level 7 — Runtime Systems: Rendering, Physics, and 2D vs. 3D

**Capability:** Given a project's visual and physics needs, name which engine's runtime strengths fit best and justify it qualitatively — with no fabricated benchmarks.

**Concept cluster:** render pipelines and rasterization, PBR, real-time global illumination, Unreal Nanite/Lumen, Unity URP/HDRP, Godot Forward+/Vulkan, physics engines and colliders, first-class 2D vs. AAA 3D fidelity, qualitative tradeoffs.

### Teaching

Every frame the GPU answers "given a 3D scene, produce a 2D image," following a **render pipeline**: geometry submission → vertex shading (transforms 3D points to screen space) → **rasterization** (fills triangles into pixels/fragments) → fragment shading (computes final per-pixel color from materials/textures/lighting) → depth/stencil testing → output. Two competing architectures decide *when* lighting gets computed: **forward rendering** shades each object once per light during its own draw call — simple, cheap in memory, handles transparency well, but cost scales as (lights × objects), making it the right choice for mobile, VR, and light-count-controlled games. **Deferred rendering** first writes surface data (normals, albedo, roughness, depth) into an off-screen **G-buffer**, then computes lighting once per pixel against every light in a second pass — cost scales as (lights + objects), so many lights become cheap, at the price of more GPU memory and awkward transparency.

**Physically-Based Rendering (PBR)** is now the universal material standard across all three engines: surfaces are described by physically grounded properties — **albedo** (intrinsic color), **roughness** (how blurry reflections are), **metallic** (conductor vs. dielectric) — rather than arbitrary artist knobs, so materials look consistent under any lighting condition. **Global illumination (GI)** — light bouncing between surfaces, filling shadows with soft ambient color — is the hard remaining problem. **Baked GI** (offline-computed lightmaps) is near-zero runtime cost but only valid for static geometry. **Real-time GI** is the frontier: Unreal's **Lumen** traces through simplified scene representations (distance fields, surface caches) for fully dynamic GI and reflections that respond instantly to moving lights — genuinely cutting-edge, genuinely GPU-hungry. Godot 4's **SDFGI** is its closest analog — medium quality, real-time, and free. Unity's HDRP uses probe-based and screen-space approaches that are less fully dynamic than Lumen. Unreal's **Nanite** solves a different problem: virtualized geometry that streams only the mesh detail a given pixel can actually show, eliminating the traditional hand-authored **LOD (Level of Detail)** workflow for static opaque meshes — a sculpture with ten million polygons renders as if it were two million, because only the visible detail is ever drawn. No Unity or Godot equivalent exists as of this writing; both still rely on traditional LOD.

Unity's render architecture is the **Scriptable Render Pipeline (SRP)** framework offering two built-in implementations you choose between at project creation: **URP (Universal Render Pipeline)**, forward-based and tuned for mobile through mid-tier PC; and **HDRP (High Definition Render Pipeline)**, deferred-capable and AAA-targeted. Critically, **URP and HDRP materials are not cross-compatible** — migrating between them mid-project means re-authoring materials, so this decision should be made once, early, and not revisited lightly. Godot 4's primary path is **Forward+**, Vulkan-based, roughly comparable in tier to URP, with a Mobile renderer for weaker hardware.

**Physics** follows a parallel three-way split. Unity defaults to **PhysX** (NVIDIA) for 3D and **Box2D** for 2D, with a DOTS-based Unity Physics and Havok integration available for high-scale simulation. Unreal uses **Chaos Physics**, Epic's in-house solver, which also handles destruction, cloth, and hair simulation. Godot ships its own built-in **GodotPhysics** (both 2D and 3D), with **Jolt Physics** available as a high-performance community plugin. All physics engines share the same fixed-timestep loop: broadphase collision detection (cheap bounding-box checks) → narrowphase (precise shape checks) → impulse resolution → integration → joint/constraint solving, running at a fixed rate (commonly 50-60 Hz) independent of render frame rate — which is exactly why physics-driven movement must happen in the fixed-update hook, not the per-frame one. **Colliders** are always simplified stand-ins for the visual mesh: primitives (sphere/box/capsule — capsules are the standard for characters because they slide cleanly along surfaces) are cheapest; convex hulls are more accurate but still fast; concave/triangle-mesh colliders match the visual mesh exactly but are expensive and reserved for static, non-moving geometry.

The **2D vs. 3D** axis is where the three engines diverge most concretely for a working developer. Godot treats 2D as fully first-class — a separate 2D coordinate system, physics engine, and renderer, not 3D-with-a-flattened-axis — making it arguably the strongest 2D choice among the three. Unity's 2D support is mature and widely used (Box2D, tilemaps, sprite tooling) but was built on top of its 3D engine over time. Unreal's 2D story (Paper2D) is the weakest of the three and considered legacy; Unreal is fundamentally a 3D-first engine, and fighting that for a 2D game rarely pays off. Choosing 2D vs. 3D cascades into camera complexity, collision cost, art-pipeline depth (3D needs modeling/rigging/UV work that 2D can skip), and pathfinding approach (navmeshes vs. simple grids).

The discipline at this level is refusing to fabricate benchmarks ("Unreal is 40% faster") — such numbers depend entirely on scene, hardware, and settings and generalize to nothing. Defensible claims are qualitative and tied to named capabilities: "Nanite removes manual LOD overhead for dense static geometry," "Godot's web export produces leaner bundles than Unity's WebGL in typical projects."

**Prove it:** Given a project's visual and physics needs, name which engine's runtime strengths fit best and justify it qualitatively — with no fabricated benchmarks.

---

## Level 8 — Build, Deploy, and the Business Side

**Capability:** Outline what it takes to ship the same game to PC, mobile, and web in each engine, and summarize each engine's licensing posture in plain terms with an explicit "this changes — verify it" caveat.

**Concept cluster:** build targets, export templates, platform SDKs and console porting, build size/optimization, licensing/pricing models, the changes-over-time caveat.

### Teaching

Hitting "Build" triggers a multi-stage pipeline: asset compilation (platform-specific texture/audio transcoding), script compilation (Unity's C# → CIL → IL2CPP native code or Mono bytecode; Unreal's C++ → native, Blueprints → VM bytecode; Godot's GDScript interpreted at runtime, C# ahead-of-time compiled), linking/packaging into the platform's expected artifact format, and code signing/notarization (macOS/iOS require Apple's certificate and notarization process; Android requires a keystore).

Engines don't bundle every platform runtime by default — they distribute **export templates** (Godot's term) or install separate platform modules (Unity via Unity Hub, Unreal via the Epic Games Launcher) that you fetch before building for a new target. Desktop and web are relatively open targets. **Mobile** requires SDKs that are free but must be installed and configured (Android SDK/NDK; iOS requires an actual Mac running Xcode — non-negotiable, Apple's toolchain only runs on macOS). **Console** (PlayStation, Xbox, Switch) is the most gated: you must be an approved developer under NDA with the platform holder, receive a confidential SDK, and go through a certification process (Sony's TRC, Microsoft's TCR, Nintendo's Lotcheck) covering save-data behavior, controller mapping, and suspend/resume handling — budget four to six months minimum, and expect at least one failed-then-resubmitted certification cycle. Unity and Unreal have long-established console pipelines; Godot's console support has historically routed through third-party porting houses (e.g., W4 Games) because distributing console SDKs through an open-source project would violate platform-holder NDAs.

**Build size** matters because mobile users abandon large downloads and web games lose players during long load screens. The main levers are texture/audio compression, stripping unused code (Unity's managed stripping via IL2CPP), and streaming assets on demand rather than bundling everything upfront (Unity's Addressables). Godot tends to produce the smallest builds of the three because its own runtime is lean.

**Licensing, stated plainly, with the mandatory caveat that all of this changes and must be verified against each vendor's current official pages before any business decision:** Unity operates as a seat/subscription-based commercial vendor with a free tier below certain revenue thresholds — its 2023 "Runtime Fee" controversy (a proposed per-install charge, initially retroactive to already-shipped games) triggered major industry backlash and was substantially walked back, but it permanently demonstrated that a proprietary vendor's terms can shift with little warning. Unreal Engine is free during development with a royalty owed on gross revenue above a threshold once shipped (historically around 5%, with revenue through the Epic Games Store often exempted) — no subscription, you pay nothing until you're making money, then a cut scales with success. Unreal's full C++ source is available to registered developers on GitHub under Epic's EULA, letting you debug and patch engine internals but not redistribute a modified engine as a competing product. Godot is MIT-licensed: zero royalties, zero fees, zero revenue thresholds, forever, by construction — no company can retroactively change these terms on code already released, because the license doesn't route through a company's ongoing goodwill at all. The tradeoff for that permanence is a currently smaller ecosystem and thinner enterprise/console tooling, though the gap is closing.

The meta-lesson for cost-over-a-project's-life: at small scale, all three engines are practically free. The cost curves diverge sharply as revenue scales, and legal flexibility (source access, redistribution rights, freedom from a company's pricing goodwill) matters more the deeper a project or studio goes.

**Prove it:** Outline what it takes to ship the same game to PC, mobile, and web in each engine, and summarize each engine's licensing posture in plain terms with an explicit "this changes — verify it" caveat.

---

## Level 9 — Choosing an Engine — and When to Use None

**Capability:** Produce a defensible engine recommendation for a given project brief — including the honest case for going engine-less — with each reason tied to a specific constraint.

**Concept cluster:** decision framework (team skills, genre, platform, budget, timeline, hiring/ecosystem, licensing risk), engine-less options (MonoGame, libGDX, Bevy, SDL, raw graphics APIs), prototyping vs. shipping, matching tool to constraints.

### Teaching

Engine selection is a constraint-matching exercise, not a preference contest — the expert move is extracting the brief's binding constraints and checking which tool's defaults line up versus fight you. Seven constraints, roughly in the order they should be applied as filters:

**(1) Team skills** — often the most binding constraint of all: a team fluent in C# ships faster in Unity even if another engine is theoretically better suited to the genre, because familiarity compounds. **(2) Genre and technical requirements** — a 2D platformer, a photorealistic open-world RPG, and a turn-based grid strategy game have wildly different dominant technical challenges, and the engine should be chosen against the *dominant* challenge, not a feature checklist. **(3) Target platforms** — mobile favors Unity's mature pipeline; console requires an established certification path (Unity and Unreal both have one; Godot's is maturing but often needs a porting partner); web favors Godot or Unity, with Unreal's web export historically the most fragile of the three. **(4) Budget and timeline** — a short runway pushes toward a full engine to avoid from-scratch infrastructure work; licensing costs differ sharply at scale (Godot free at any revenue; Unreal's royalty only bites after real commercial success; Unity's subscription applies once you cross its revenue threshold). **(5) Hiring and ecosystem** — Unity has the largest generalist hiring pool; Unreal's pool is smaller but more specialized and well-compensated; Godot's is growing fast but still thin for commercial production roles; custom-framework work is hardest of all to staff. **(6) Licensing and long-term risk** — the 2023 Unity episode is the concrete proof that proprietary terms can change with real financial teeth; Godot's MIT/nonprofit structure eliminates this specific risk category (though it carries different risks, covered at Level 10). **(7) Prototyping vs. shipping** — these favor different qualities (iteration speed and hot-reload for prototyping; build reliability, profiling, and platform compliance for shipping), and sometimes the honest answer is to prototype in one tool and plan for a deliberate transition.

**Going engine-less is a legitimate, non-macho option** in specific patterns: the "game" is really a simulation, tool, or data visualization where a scene-authoring workflow is irrelevant overhead; the core mechanic needs deep control over one specific system (a bespoke renderer, unusual netcode) that fighting a general-purpose engine would cost more to bend than to build fresh; the team is small and the game is genuinely simple (a solo 2D puzzle game may ship faster in a thin framework than by learning a full engine's asset pipeline and editor); or the team explicitly wants to own its stack long-term as a competitive investment. The concrete engine-less options, roughly bottom-to-top in abstraction: **raw graphics APIs** (OpenGL/Vulkan/Metal/DirectX) — you are building an engine, appropriate only for engine developers and graphics researchers; **SDL** — a C library giving you a window, a graphics context, input, and basic 2D blitting, everything above that is your problem; **MonoGame** — a C# framework (descended from Microsoft's XNA) providing a game loop, sprite batching, and a content pipeline but no scene graph, physics, or editor (Stardew Valley and Celeste shipped on it); **libGDX** — the Java/Kotlin equivalent, well-tested and mature especially on Android; **Bevy** — a Rust, ECS-architected, data-driven engine/framework, younger and still evolving with breaking changes between versions, suited to Rust developers or teams wanting deep ECS exposure.

The honest cost of going engine-less: you are rebuilding from Level 2 yourself. Teams that go framework-first frequently spend the first several months building systems (asset pipelines, collision, audio mixing) that an engine would have shipped for free — and often produce a worse version of those systems than the engine would have. The correct framing when recommending "none of the above": name the specific systems the framework doesn't provide and honestly estimate the build cost for each, compared against the actual overhead of the engine you're avoiding.

A defensible recommendation always has this shape: a one-sentence verdict, a bulleted list of reasons each tied to one of the seven constraints above (never a vague "it's just better"), an honest paragraph of risks/caveats, and a note on what new information would flip the recommendation. Stress-test your own conclusion by asking what would happen if the team-skill constraint flipped, if the timeline doubled, or if the genre's technical demands shifted — a fragile recommendation should say so explicitly.

**Prove it:** Produce a defensible engine recommendation for a given project brief — including the honest case for going engine-less — with each reason tied to a specific constraint.

---

## Level 10 — Engine Strategy at Staff Level

**Capability:** Defend an engine strategy for an organization over a multi-year horizon — accounting for lock-in, custom tooling, hiring, licensing-change risk, and exit cost — and coach another engineer through the same decision.

**Concept cluster:** engine as a multi-year bet, source access and forking, extending engines with custom tooling, migration cost and vendor lock-in, ecosystem/hiring risk, the 2023 Unity controversy as a lock-in lesson, in-house custom engines, coaching others.

### Teaching

At staff level the question changes from "which engine is best for this project" to "which engine is best for this *organization*, over a horizon we can't fully see." Adopting an engine is a bet on the vendor's roadmap, on license terms *as they exist today, not as promised*, on the talent market, on the third-party plugin ecosystem, and on your own accumulating custom tooling.

**Lock-in has four distinct layers**, each with a different cost profile: **(1) asset/scene format lock-in** — your content lives in the engine's proprietary format, and conversion to another engine can cost more than the license savings ever would for a large asset library; **(2) code/scripting lock-in** — the language may be portable (C# works elsewhere) but the engine API calls woven through every script are not, and migrating means replacing every `GetComponent<T>()` or `BeginPlay()` call with its equivalent elsewhere; **(3) workflow/tooling lock-in** — your team's entire mental model of how scenes, assets, and debugging work is engine-shaped, and retraining costs confidence and velocity, not just time; **(4) institutional-knowledge lock-in** — years of undocumented engine-quirk workarounds live in senior engineers' heads and simply do not transfer, which is often the largest hidden cost of all.

**The 2023 Unity runtime-fee controversy** is the canonical staff-level case study. Unity announced a per-install fee — initially proposed retroactively against already-shipped games — and the backlash was severe enough that Unity substantially reversed it within days. The lasting lessons: license terms are not a social contract, no matter how much goodwill a vendor has built (read the change-notice provisions in your EULA); retroactive application of new terms to already-shipped work is a red flag that a financially pressured vendor may attempt regardless of how it lands; exit cost became suddenly real and visible (Godot's downloads and GitHub stars spiked as studios ran real feasibility studies, and the ones best positioned to actually move had kept thin engine integration — clear API boundaries, assets stored in interchange formats like FBX/glTF alongside engine-native ones, documented migration plans even if never expected to be used); and a vendor's financial health is a leading indicator worth tracking the same way you'd track a critical cloud provider's. Unreal's funding (via Fortnite and the Epic Games Store) and Godot's foundation-backed MIT model carry different risk shapes — no structure is risk-free, only differently shaped.

**Source access** — Unreal's full C++ source on GitHub, Unity's Enterprise-tier source access, Godot's fully public MIT source — matters for debugging engine-internal issues, optimizing a bottleneck the engine's default implementation exposes, and, at the extreme, **forking**: maintaining a patched copy against every upstream release. Forking is a serious ongoing commitment (someone must resolve merge conflicts between your patches and every new release) and is the right call only when your changes are so domain-specific upstream would never accept them, or your timeline can't wait for upstream's release cycle — changes upstream *would* accept should simply be contributed back, which gets you free maintenance instead.

**Custom editor tooling** (Unity editor scripts/EditorWindows, Unreal editor modules/Slate widgets, Godot EditorPlugins) is one of the most underappreciated lock-in sources: it's exactly the tooling that doesn't migrate, because it's written against engine-internal APIs with no analog elsewhere. When estimating migration cost, teams routinely forget to inventory this and end up surprised that eight months of internal tooling costs more to rebuild than the actual game-logic port. The mitigating discipline: build custom tools with the thinnest possible adapter layer to the engine, keeping the actual business logic engine-agnostic, so a migration can port the logic and rewrite only the thin adapter.

**A real migration-cost estimate** sums: asset inventory (per-type conversion quality and manual fixup time), the code API surface (clustered by subsystem, weighted by how different the target engine's equivalent API is), custom tooling rebuild cost, pipeline/CI rebuild cost, a retraining productivity dip (a competent engineer moving to an unfamiliar engine is roughly half as productive for the first three months), and a 30-50% risk buffer for the "we had no idea this was so tightly coupled" surprises every migration surfaces. For a mature project this routinely lands at six to eighteen months of a full engineering team's time — not a reason to never migrate, but a reason to be very deliberate before framing migration as the solution to a vendor-trust problem.

**Ecosystem and hiring risk** compound this: a critical third-party plugin's vendor could stop supporting your engine version at any time, and you inherit the maintenance or replacement cost; the size and depth of the hireable talent pool differs sharply by engine (Unity's is largest, Unreal's smaller but senior-skewed, Godot's growing but still thin for commercial roles), which matters both when hiring and when a specialist leaves.

**In-house custom engines** are occasionally the right call — when core performance requirements no off-the-shelf engine meets (thousands of deterministic simulated agents), when the rendering need is so domain-specific that adapting a general renderer costs more than a bespoke one, or when the target platform is too constrained for general-purpose overhead — but they are a trap when the motivation is prestige rather than a written, specific technical justification, or when the studio's actual business (making games) ends up competing with its own engine team for the same engineers. Most studios are not id Software, Epic, or Naughty Dog, and a bespoke renderer embedded inside an existing engine's extension points is almost always the better pattern than throwing away everything the engine already does correctly.

A defensible multi-year strategy document has four sections: the recommended engine and horizon (specific, not vague); the assumptions it rests on; a risk register naming what could invalidate it and how you'd detect that early; and — critically — **exit criteria**: concrete, named conditions under which the organization should revisit the decision. A recommendation without exit criteria is stubbornness dressed as confidence. Coaching another engineer through this same reasoning means asking, not lecturing — "what does this engine give us for free, and what would we build ourselves? What does the license say happens if we succeed? What's the single hardest thing to move if we had to leave in three years? What happens if the vendor has a bad year?" — and reflecting their answers back rather than handing over your own conclusion, because the goal is transferring the reflex to ask "and what could change?" before every future commitment, not transferring this one answer.

**Prove it:** Defend an engine strategy for an organization over a multi-year horizon — accounting for lock-in, custom tooling, hiring, licensing-change risk, and exit cost — and coach another engineer through the same decision.

---

## Glossary

**Actor** (Unreal) — The fundamental placeable object type in Unreal; holds Components; equivalent to Unity's GameObject and Godot's Node.

**Albedo** — The intrinsic base color of a PBR surface, independent of lighting.

**Asset pipeline** — The chain from raw source file → import → internal engine format → reusable template → scene instance.

**Asset store / marketplace** — An engine's storefront for pre-made assets and plugins: Unity Asset Store, Unreal's Fab, Godot Asset Library.

**BeginPlay** (Unreal) — Init lifecycle callback on an Actor; analogous to Unity's `Start()` and Godot's `_ready()`.

**Bevy** — An open-source, ECS-architected Rust game engine/framework; an engine-less option for Rust developers.

**Blueprint** (Unreal) — Unreal's node-based visual scripting system; compiles to bytecode, fully featured, interoperates with C++.

**Chaos Physics** — Unreal Engine's in-house physics solver, replacing PhysX.

**Collider** — A simplified geometric shape used for collision detection, distinct from the visual mesh.

**Component** — A modular unit of behavior/data attached to a game object (Unity, Unreal); Godot uses the Node itself instead.

**Custom engine / in-house engine** — A game engine built from scratch by a studio (id Tech, Decima, Frostbite, Source); high investment, justified rarely.

**Delta time** — Seconds elapsed since the last frame; used to scale movement for frame-rate independence.

**Deferred rendering** — Lighting computed in a second pass over a G-buffer; cost scales with (lights + objects).

**ECS (Entity Component System)** — An architecture where entities are bare IDs, components are data, and systems process entities by component combination; used by Unity DOTS, Unreal Mass Entity, and Bevy.

**Export template** (Godot) — A pre-compiled platform-specific runtime binary, downloaded separately and paired with a project at export time.

**FBX** — Autodesk's proprietary 3D interchange format; ubiquitous but prone to scale/axis issues.

**Forward rendering** — Lighting computed per-object during its own draw call; cost scales with (lights × objects).

**FPS (Frames per second)** — The number of complete game-loop passes rendered per second.

**Frame** — One complete pass through the game loop: input, update, render.

**Game loop** — The continuously running cycle — read input, update world, render — that underlies every real-time game.

**GameObject** (Unity) — Unity's fundamental scene entity; a container gaining capability from attached Components.

**GDExtension** — Godot's native (C/C++) extension system for performance-critical plugins.

**GDScript** — Godot's built-in, Python-inspired scripting language.

**Global illumination (GI)** — Lighting that accounts for light bouncing between surfaces; baked (static, near-zero cost) or real-time (dynamic, GPU-expensive — Lumen, SDFGI).

**glTF/GLB** — An open, compact 3D format from Khronos Group, increasingly preferred over FBX.

**HDRP (High Definition Render Pipeline)** — Unity's AAA-tier, deferred-capable render pipeline for high-end PC/console.

**IL2CPP** — Unity's backend compiling C# IL bytecode to C++ then native code, for performance and platform compatibility.

**Instancing (scene instancing)** — Placing a saved scene/prefab/Blueprint as a reusable copy; edits to the source propagate to all instances.

**Level** (Unreal) — Unreal's term for a saved scene (`.umap`).

**libGDX** — A Java/Kotlin cross-platform game framework; an engine-less option.

**Lock-in** — The degree to which switching away from a dependency is costly; comes in asset, code, workflow, and institutional-knowledge layers.

**Lumen** (Unreal 5) — Fully dynamic real-time global illumination and reflections system.

**MIT license** — A permissive open-source license (Godot's) allowing commercial use, modification, and redistribution with no royalties, fees, or revocability.

**MonoBehaviour** (Unity) — The base C# class Unity scripts inherit from to participate in the component lifecycle.

**MonoGame** — A C#/.NET game framework descended from XNA; an engine-less option (used by Stardew Valley, Celeste).

**Nanite** (Unreal 5) — Virtualized geometry system streaming only visible mesh detail, eliminating manual LOD authoring for static opaque meshes.

**Node** (Godot) — Godot's fundamental building block; every scene is a tree of typed Nodes.

**PBR (Physically-Based Rendering)** — A material model (albedo, roughness, metallic) grounded in real light-surface physics.

**PhysX** — NVIDIA's physics engine; Unity's default 3D physics backend.

**Prefab** (Unity) — A reusable, saved GameObject hierarchy; instances stay linked to the source.

**Raycast** — A query firing an invisible line through the physics world, returning what it intersects.

**Render pipeline** — The GPU stage sequence transforming 3D scene data into a 2D image.

**Rigid body** — A physics object with mass and velocity that doesn't deform.

**Royalty model** — A licensing arrangement (Unreal's) charging a percentage of revenue above a threshold.

**Runtime fee** — A per-install licensing charge; the model Unity controversially proposed in 2023.

**Scene** — A saved, loadable collection of game objects and their state; called Level in Unreal.

**Scene graph / hierarchy** — The tree structure organizing all objects in a scene, with parent-child transform inheritance.

**Shader** — A GPU program computing per-vertex transforms or per-pixel colors.

**Source access** — Whether a developer can read/modify an engine's own source code (full for Godot, GitHub-available for Unreal, Enterprise-only for Unity).

**Transform** — Position, rotation, and scale data present on every spatial entity across all three engines.

**Universal Render Pipeline (URP)** — Unity's cross-platform, forward-based, mid-tier render pipeline.

**Vendor lock-in** — Lock-in specifically from a commercial vendor's proprietary formats, APIs, or legal terms.

**Vulkan** — A low-overhead cross-platform GPU API; Godot 4's primary render backend.
