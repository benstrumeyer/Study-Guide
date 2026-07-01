# Game Engines — Unity, Unreal, and Godot Compared — Dictionary

Plain-English definitions for every key term a learner encounters across the 10-rung ladder on Unity, Unreal Engine, and Godot — from the game loop to staff-level engine strategy.

---

## A

**Actor** (Unreal Engine) — The fundamental placeable object type in Unreal Engine, equivalent to Unity's GameObject and Godot's Node. Actors live in a Level and hold Components that give them appearance, behavior, and physics. Everything you place in an Unreal Level — a light, a camera, a character — is an Actor or a subclass of one.

**Animation system** — The engine subsystem that manages skeletal rigs, animation clips, blend trees, and state machines. Unity uses the Animator and Animation components; Unreal uses Animation Blueprints and the Sequencer; Godot uses AnimationPlayer and AnimationTree nodes. All three engines can import animation data from FBX or glTF files.

**Asset** — Any external file or resource a game uses: textures, 3D models, audio clips, fonts, shaders, animations, data tables, and more. Assets are imported into a project, processed by the asset pipeline, and referenced by scenes and scripts at runtime.

**Asset pipeline** — The full process of ingesting external files into a game engine: importing, converting to an internal or GPU-friendly format, applying settings, and making the result available to scenes and scripts. Unity processes assets automatically on import and stores settings in .meta sidecar files; Unreal "cooks" assets during build; Godot imports and stores settings in hidden .import files.

**Asset store / marketplace ecosystem** — An online catalog of pre-made assets, scripts, shaders, and plugins usable with a specific engine. Unity has the Unity Asset Store; Unreal has Fab (formerly Unreal Marketplace); Godot has the Godot Asset Library. Large ecosystems reduce from-scratch development and are a significant competitive moat for established engines.

**Audio engine / audio subsystem** — The engine module that loads, decodes, mixes, spatializes (3D positional audio), and outputs sound. Engines typically expose a high-level API over an underlying audio library. Unity supports FMOD and Wwise via plugins, as well as a built-in system; Unreal has MetaSounds and integrates FMOD/Wwise; Godot has a built-in audio bus system.

---

## B

**BeginPlay** (Unreal Engine) — The Unreal lifecycle callback fired on an Actor when the game session starts or when the Actor is spawned mid-game. The correct place to run initialization that depends on the world being fully loaded. Analogous to Unity's Start() and Godot's _ready().

**Bevy** — An open-source, data-driven game engine written in Rust using a pure Entity Component System (ECS) architecture. Bevy has no built-in visual editor and is a lower-level choice than Unity, Unreal, or Godot. It exemplifies the "framework or engine-adjacent" tier: powerful and flexible, but requiring more manual assembly. A reasonable engine-less option for Rust developers comfortable with ECS patterns.

**Blueprint** (Unreal Engine) — Unreal's node-based visual scripting system. Blueprints compile to bytecode at runtime and let designers or non-programmers author game logic without writing C++. They interoperate with C++ classes: a C++ base class can expose functions and properties that Blueprint subclasses extend. Blueprints are powerful enough to ship complete games, though complex Blueprints can become hard to read and maintain.

**Blueprint asset** (Unreal Engine) — A Blueprint that lives as a standalone asset on disk rather than being attached to an Actor in a scene. Blueprint assets function similarly to Unity's Prefabs: they define a reusable, configurable object type that can be placed in multiple Levels. Data-only Blueprint assets (Blueprint subclasses with no added code) are a common pattern for defining item or character variants.

**Build** — The process of compiling and packaging a game project into a distributable executable for a target platform. A build strips editor-only code, compresses assets, links platform libraries, and produces files a player, platform store, or console certification process expects. Building is distinct from running in play mode: a build is what ships.

**Build size / optimization** — The total disk footprint of a shipped game. Common optimization techniques include GPU texture compression (DXT/BC, ASTC, ETC2), audio transcoding (OGG, ADPCM), stripping unused engine modules and assets, and splitting content into downloadable packs. All three engines provide tools to analyze and reduce build size.

**Build target** — The platform a build is compiled and packaged for: Windows, macOS, Linux, Android, iOS, web (via WebAssembly/WebGL), or consoles (PlayStation, Xbox, Nintendo Switch). Each target may require its own SDK, code-signing certificate, and optimization pass.

---

## C

**C#** — A statically typed, garbage-collected language from Microsoft used as the primary scripting language in Unity. C# compiles to IL bytecode and runs on Unity's Mono or IL2CPP runtimes. Godot also supports C# as an alternative to GDScript. C# offers strong IDE support, a mature ecosystem, and is easier to learn than C++ while being more performant than interpreted languages.

**C++** — A compiled, statically typed systems language and the primary language of Unreal Engine. C++ in Unreal gives maximum performance, direct engine access, and the ability to extend the engine itself. The tradeoffs are long compile times, manual memory management in some contexts, and a steeper learning curve than C# or GDScript.

**Collider** — A simplified invisible shape (box, sphere, capsule, convex hull, or mesh) attached to a game object that the physics engine uses to detect collisions and overlaps. Colliders are cheaper than exact polygon-level collision and allow physics to run efficiently even on complex geometry.

**Component** — A modular unit of behavior or data attached to a game object. In Unity, components are C# classes attached to GameObjects (Rigidbody, Camera, AudioSource, MonoBehaviour scripts). In Unreal, components are UObject subclasses attached to Actors (StaticMeshComponent, CameraComponent, etc.). In Godot, the Node itself is the composable unit rather than a separate component attached to an entity.

**Component model** — The architectural pattern where game objects are assembled from interchangeable, single-purpose components rather than built via deep class inheritance hierarchies. Encourages reuse, reduces coupling, and makes complex behavior easier to reason about. Unity's GameObject+MonoBehaviour is the canonical example; Unreal's Actor+Component follows the same idea; Godot uses a Node tree as its variant.

**Console porting** — Adapting a game to run on closed proprietary platforms (PlayStation, Xbox, Nintendo Switch) that require licensed SDKs, devkit hardware, platform-specific code paths, and first-party certification before publication. Engines abstract some of this, but significant platform-specific work usually remains. Unity and Unreal have more mature console support and relationships with first parties than Godot.

**Cross-engine naming conventions** — The mapping between equivalent concepts across the three engines. Key equivalences: Unity's **Scene** = Unreal's **Level** = Godot's **Scene (file)**; Unity's **GameObject** = Unreal's **Actor** = Godot's **Node**; Unity's **Inspector** = Unreal's **Details panel** = Godot's **Inspector dock**; Unity's **Hierarchy** = Unreal's **Outliner** = Godot's **Scene dock**; Unity's **Prefab** = Unreal's **Blueprint asset** = Godot's **instanced scene**. Understanding this map removes confusion when reading cross-engine documentation.

**Custom engine / in-house engine** — A game engine built entirely from scratch by a studio for its own titles. Examples include id Tech (id Software), Decima (Guerrilla Games), Frostbite (EA DICE), and Source (Valve). Custom engines allow maximum optimization for a specific genre or hardware platform at the cost of enormous upfront investment, ongoing maintenance, and a small hiring pool of engine-experienced developers.

---

## D

**Decision framework (engine choice)** — A structured set of criteria for picking an engine: team's existing language skills, game genre and scale, target platforms, budget and licensing risk, timeline, community and ecosystem size, long-term hiring considerations, and source access needs. No single engine wins on all criteria; the right choice depends on the project's specific constraints. At staff level, the decision also accounts for multi-year maintenance risk and migration cost.

**Delta time** — The elapsed time in seconds since the last frame. Multiplying movement, animation, or interpolation values by delta time makes behavior frame-rate-independent: an object moves at the same real-world speed whether the game runs at 30 or 120 FPS. Ignoring delta time causes behavior that speeds up or slows down with frame rate. Unity: Time.deltaTime; Unreal: DeltaSeconds parameter in Tick(); Godot: delta parameter in _process().

**Details panel** (Unreal Engine) — Unreal's editor panel that displays the properties and components of the currently selected Actor or asset. Equivalent to Unity's Inspector and Godot's Inspector dock. Values changed in the Details panel are immediately reflected in the viewport.

---

## E

**Ecosystem risk** — The risk that an engine's surrounding community, plugin/asset marketplace, third-party tool support, and available hiring pool shrink over time—making the engine harder to use and maintain. A large ecosystem (Unity, Unreal) reduces this risk but does not eliminate it. Engine-level decisions at staff level weigh ecosystem health alongside technical merit.

**Editor** — The graphical desktop application bundled with a game engine for building scenes, importing assets, writing scripts, configuring settings, and previewing the game. Unity, Unreal, and Godot each ship an integrated editor. The editor is a development tool; it is never shipped to players. The quality, speed, and extensibility of the editor heavily influence team productivity.

**Engine as a multi-year bet** — The staff-level framing that engine choice is not a one-project decision. Switching engines mid-production is expensive (asset re-import, API rewrites, tool re-learning), so the choice commits a team—and potentially a studio—to years of dependency on that engine's vendor, pricing model, performance roadmap, and ecosystem. Evaluating this long-term dimension is a mark of senior engineering judgment.

**Engine vs. framework vs. library** — Three levels of abstraction. A **library** (e.g., SDL, stb_image) provides one isolated capability; you integrate it and wire everything else yourself. A **framework** (e.g., MonoGame, libGDX) provides more structure—cross-platform abstraction, a main loop, basic rendering—but leaves key decisions (scene management, physics, editor tooling) to you. A full **engine** (Unity, Unreal, Godot) bundles rendering, physics, audio, input, scripting, an editor, an asset pipeline, and a build system—trading control for speed. The right level of abstraction depends on project needs, team skill, and how much custom control matters.

**Event-driven vs. game-loop architecture** — Ordinary GUI applications (web apps, desktop tools) wake up when an event arrives (user click, network response) and sleep otherwise. Games run continuously: the game loop runs at full speed every frame regardless of input, updating physics, AI, animations, and audio whether or not the player is pressing anything. This continuous execution model is what makes games fundamentally different from typical applications and why a specialized engine is valuable.

**Export template** (Godot) — A pre-compiled Godot runtime binary for a specific platform, downloaded separately from the editor. When exporting a Godot project, the export template is bundled with game data to produce a standalone executable. This is Godot's equivalent of Unity installing a build module or Unreal cooking content for a target platform.

---

## F

**FBX** — A proprietary Autodesk 3D file format widely used to transfer meshes, skeletal rigs, and animations between 3D modeling tools (Blender, Maya, 3ds Max) and game engines. All three major engines import FBX. FBX is binary and closed; glTF is increasingly preferred for new workflows.

**Fixed update / fixed timestep** — A separate update loop that runs at a fixed, configurable rate (commonly 50 or 60 Hz) decoupled from the rendering frame rate. Physics calculations run here to keep simulations deterministic and stable; a frame that renders slowly does not compress or stretch physics time. Unity: FixedUpdate(); Unreal: physics runs on its own fixed substep internally; Godot: _physics_process().

**Forward+ renderer** (Godot) — Godot 4's default render path, extending traditional forward rendering with tiled light culling that handles many lights efficiently. Targets the Vulkan graphics API. Godot also offers a mobile-friendly Compatibility renderer (OpenGL ES 3.0) and an experimental deferred rendering path for future high-fidelity use cases.

**Frame** — One complete pass through the game loop: reading input, updating all game state, and drawing one image to the screen. The rapid sequence of frames creates the illusion of fluid motion. At 60 FPS, each frame has approximately 16.7 ms to complete all work before the next frame begins.

**Frames per second (FPS)** — The number of frames the engine completes each second. Higher FPS (60, 120, 144) produces smoother motion; below 30 FPS motion feels choppy and input response suffers. FPS is constrained by CPU logic cost, GPU rendering cost, and hardware capability. Target FPS varies by platform and genre.

**From-scratch problem** — The enormous cost of building a playable game without any engine or framework: a developer must implement a renderer, physics solver, audio mixer, input system, scene management, file I/O, platform abstraction, and build tooling before writing a single line of game-specific code. Game engines exist specifically to solve this problem so teams can focus on game logic rather than infrastructure.

---

## G

**Game loop** — The central repeating cycle of a running game: (1) read input from all devices, (2) update game world state (move objects, run AI, simulate physics, play audio), (3) render the updated scene to screen, then repeat until the game exits. Every system in a game engine is structured around, or feeds into, this loop.

**GameObject** (Unity) — Unity's fundamental scene entity. A GameObject is a named container that holds Components (Transform, Renderer, Collider, MonoBehaviour scripts, etc.) giving it position, appearance, and behavior. By itself a GameObject does nothing; all capability comes from its attached components. Analogous to Unreal's Actor and Godot's Node.

**GDScript** — Godot's built-in, Python-inspired scripting language. GDScript is tightly integrated with Godot's type system and node API, requires no separate compilation step during development, and is designed for readability and rapid iteration. It is the primary scripting option for most Godot projects. C# is available as a strongly typed alternative with better IDE tooling but requires the Mono module and has a slightly larger footprint.

**glTF** — An open, royalty-free 3D file format from the Khronos Group, designed as the "JPEG of 3D." It stores meshes, materials (PBR properties), textures, animations, and scene hierarchies in a compact binary (.glb) or JSON+binary (.gltf) form. All three major engines support glTF import. It is increasingly preferred over FBX for new pipelines due to its openness and well-defined spec.

**Global illumination (GI)** — Lighting simulation that accounts for light bouncing off surfaces to illuminate areas not directly hit by a light source (indirect light, color bleeding, inter-object reflections). Full real-time GI is GPU-intensive; engines use approximations: baked lightmaps (offline computation stored in textures), screen-space effects, probes, or ray-traced solutions. Unreal Lumen and Unity HDRP ray tracing are current real-time approaches.

**Godot Engine** — A free, open-source, MIT-licensed game engine initiated by Juan Linietsky and Ariel Manzur in 2014 and now community-maintained. Known for its lightweight editor, node-tree scene architecture, first-class 2D support, GDScript language, welcoming indie ecosystem, and zero licensing cost. Godot 4 (released 2023) introduced a Vulkan-backed renderer (Forward+ and Deferred), a rewritten physics system, and major GDScript improvements. Its open-source nature and zero-cost licensing make it a popular alternative for developers concerned about vendor lock-in.

---

## H

**HDRP (High Definition Render Pipeline)** (Unity) — Unity's high-fidelity render pipeline targeting modern desktop and console hardware. HDRP supports physically accurate materials, volumetric lighting, real-time ray tracing, screen-space effects, and advanced post-processing. It requires higher-end hardware than URP and involves more complex setup, but enables visual quality closer to Unreal's output. Not suitable for mobile.

**Hierarchy tree** — The tree-structured list in the editor showing every object in the current scene and their parent-child relationships. Child objects inherit their parent's transform (position, rotation, scale), so parenting is used to group, attach accessories, or keep UI elements relative to a character. Unity: Hierarchy panel; Unreal: Outliner; Godot: Scene dock.

---

## I

**Import settings** — Per-asset configuration applied when an asset is ingested into the engine. Examples: texture compression format, max resolution, mip-map generation, audio sample rate, mesh normals recalculation. Import settings are stored alongside the asset (Unity: .meta files; Godot: .import files; Unreal: inside the .uasset). Changing settings triggers a reimport of the asset.

**In-house engine** — See *Custom engine / in-house engine*.

**Input handling** — The engine subsystem that reads raw signals from keyboards, mice, gamepads, touchscreens, accelerometers, and other devices, normalizes them across platforms, and exposes them to scripts via an API. Modern engines use an action-mapping layer (Unity Input System, Unreal Enhanced Input, Godot Input Map) that binds hardware events to named actions, so game code does not hardcode specific keys.

**Input-update-render cycle** — Another name for the three core phases of the game loop: (1) sample input devices, (2) update all game objects and systems using that input, (3) render the resulting scene. Understanding this sequence clarifies why reading input and reacting to it appear to have one frame of latency.

**Inspector** (Unity) — The Unity editor panel that displays the serialized properties and components of the currently selected GameObject or asset. Developers tweak values here during development and play mode to iterate rapidly without recompiling. Unreal equivalent: Details panel; Godot equivalent: Inspector dock.

**Instancing (scene instancing)** (Godot) — Placing a saved scene file inside another scene as a reusable, self-contained unit. Changes to the source scene propagate to all instances; individual instances can override specific properties. Godot's equivalent of Unity's Prefab system. Instancing encourages a compositional design where complex objects are assembled from smaller, independently editable scene files.

---

## L

**Level** (Unreal Engine) — Unreal's term for a discrete playable environment: a collection of Actors, geometry, lighting, streaming volumes, and settings loaded as a unit. Equivalent to Unity's Scene and Godot's scene file. Unreal supports World Partition and level streaming for open-world games that load and unload regions dynamically.

**libGDX** — An open-source Java/Kotlin game framework (not a full engine). It provides cross-platform abstraction over OpenGL, 2D and 3D rendering, audio, and input, but no visual editor or built-in scene management. A popular engine-less option for Java developers who want cross-platform reach without the overhead of a full engine.

**Licensing / pricing model** — The legal and financial terms under which an engine may be used commercially. Models include: fully free and open-source with a permissive license (Godot: MIT), royalty-based (Unreal charges a percentage of revenue above a threshold), and subscription or per-seat (Unity has used multiple models over time, including a 2023 runtime-fee proposal it later revised). Engine pricing terms can change after you start a project. Always verify current terms on the vendor's official site before committing to an engine for commercial work.

**Lifecycle callbacks** — Functions the engine calls automatically at defined moments in an object's existence: creation, each rendered frame, each physics tick, collision events, destruction. The set of callbacks differs by engine: Unity uses Awake(), Start(), Update(), FixedUpdate(), LateUpdate(), OnDestroy(); Unreal uses BeginPlay(), Tick(), EndPlay(); Godot uses _ready(), _process(), _physics_process(), _exit_tree(). Understanding the execution order of these callbacks is essential for predictable game behavior.

**Lumen** (Unreal Engine 5) — Unreal's fully dynamic global illumination and reflections system. Lumen traces rays through simplified scene representations (mesh distance fields and a surface cache) to compute real-time indirect lighting and reflections without pre-baked lightmaps. It enables lighting that responds instantly to time-of-day changes or moving objects. Lumen has significant GPU cost and targets mid-to-high-end desktop and console hardware.

---

## M

**Meta file** (Unity) — A small sidecar file (filename.ext.meta) Unity generates alongside every imported asset. It stores the asset's stable GUID (used for internal cross-references) and its import settings. Meta files must be committed to version control alongside assets; losing them breaks all references to those assets across the project.

**MonoBehaviour** (Unity) — The base C# class that Unity scripts inherit from to participate in the engine's lifecycle and component system. A MonoBehaviour can be added to a GameObject in the editor or at runtime; Unity will call its lifecycle methods (Awake, Start, Update, etc.) automatically. Writing custom gameplay behavior in Unity almost always means writing a MonoBehaviour subclass.

**MonoGame** — An open-source C# framework descended from Microsoft's XNA. MonoGame provides platform abstraction, a 2D sprite rendering API, and input/audio helpers, but no visual editor, scene system, or physics. A popular engine-less option for developers who prefer C# with minimal framework overhead and full control. Several released indie games (Stardew Valley, Celeste) were built with XNA/MonoGame.

---

## N

**Nanite** (Unreal Engine 5) — Unreal's virtualized geometry system. Nanite automatically streams, clusters, and renders only the triangle detail each screen pixel requires, enabling near-film-quality polygon counts in real time without manually authored Level of Detail (LOD) meshes. Targets static opaque geometry on modern DirectX 12 / Vulkan hardware. Not suitable for all object types (translucent objects, deformable meshes, and some foliage workflows require non-Nanite paths).

**Node** (Godot) — The fundamental building block of every Godot scene. Every object in a Godot scene is a Node or a subclass (Sprite2D, CollisionShape3D, CharacterBody3D, AudioStreamPlayer, etc.). Nodes form a tree; scripts are attached directly to Nodes and access the tree through typed node references. Analogous in concept to Unity's GameObject+Component pair—in Godot the Node type itself carries the capability that Unity would split into a GameObject (container) plus one or more Components (behaviors).

---

## O

**OGG** — An open-source audio container format using the Vorbis codec. OGG files are substantially smaller than WAV at acceptable quality and are commonly used for music and long ambient audio in games. All three major engines support OGG natively.

**Open-source vs. proprietary engine** — Open-source engines (Godot: MIT license) publish their full source code, allowing anyone to inspect, modify, contribute, and fork without restriction. Proprietary engines (Unity, Unreal in commercial builds) restrict source access. Unreal provides its full C++ source to registered developers via GitHub under a custom license that is not OSI open-source. Open source reduces vendor lock-in risk and allows deep debugging; proprietary engines may offer more polished tooling, larger commercial support, or stronger console partnerships.

---

## P

**Physically-based rendering (PBR)** — A rendering approach in which materials are described by physical properties—base color, metalness (is the surface a conductor or dielectric?), roughness (how microscopically smooth?)—rather than arbitrary artistic parameters. PBR materials respond correctly to any lighting environment and look consistent across lighting conditions. All three major engines use PBR as their standard shading model.

**Physics engine** — The subsystem that simulates rigid body dynamics, collision detection and response, joints/constraints, raycasts, and overlap queries. Unity defaults to PhysX (with Havok and a DOTS physics option); Unreal Engine uses its in-house Chaos solver; Godot has a built-in solver with Jolt available as a high-performance alternative.

**Platform SDK** — The software development kit provided by a hardware or OS vendor required to build and sign games for that platform. Examples: Apple's Xcode with Metal (iOS/macOS), Google's Android NDK, Sony's PlayStation SDK (requires developer registration), Microsoft's GDK (Xbox). Engines abstract many SDK calls but developers must have the correct SDKs installed and, for consoles, a signed vendor agreement and devkit hardware.

**Play mode** — An editor feature that launches the game in a sandboxed in-editor preview without a full build. Play mode enables rapid iteration: you can tweak values, observe behavior, stop, adjust, and replay in seconds. In Unity, Inspector changes made during play mode are reset on exit (unless deliberately copied). Unreal and Godot provide similar in-editor simulation. Play mode is not identical to a final build—differences in asset loading, timing, and platform behavior can surface only in actual builds.

**Plugin / editor extension** — Custom code added to an engine's editor or runtime to extend its capabilities. Unity calls them Editor scripts, packages, and Unity packages (via the Package Manager). Unreal has a first-class Plugin system. Godot supports EditorPlugins and GDExtension for native code. At staff level, investing in custom editor tooling (content pipeline tools, level editors, debugging views) multiplies team productivity and is a key reason to value engine source access.

**Prefab** (Unity) — A reusable asset that stores a configured GameObject hierarchy with all its components and property values. Prefabs can be placed in multiple scenes; changes to the Prefab source propagate to all instances while allowing per-instance property overrides. Nested Prefabs allow complex assemblies from independently maintained sub-Prefabs. Analogous to Unreal's Blueprint asset and Godot's instanced scene.

**Prototyping vs. shipping** — A key tension in engine choice. Some engines (Godot, Unity) offer faster initial prototyping due to simpler setup, a lighter editor, and gentler learning curves. Others (Unreal) have a steeper ramp but higher ceiling for fidelity and scale. A prototype engine that cannot meet production requirements wastes time; a production engine with too high an overhead slows early iteration. Matching the engine to the project phase and ultimate requirements is a practical skill.

---

## R

**Rasterization** — The dominant real-time rendering algorithm. 3D geometry is projected from world space onto a 2D screen grid, and a fragment (pixel) shader computes the final color of each covered pixel. Rasterization is fast and massively hardware-accelerated on all GPUs. It approximates global effects like shadows (shadow maps), reflections (cube maps, screen-space reflections), and ambient occlusion rather than computing them physically. Ray tracing handles these naturally but at far greater cost.

**Real-time global illumination** — See *Global illumination (GI)* and *Lumen*.

**Real-time interactivity** — The requirement that a game samples input, updates state, and presents a new frame within a strict per-frame time budget (roughly 16 ms at 60 FPS). This continuous execution model distinguishes games from event-driven applications (which sleep between user events) and imposes hard deadlines on every system: logic, physics, audio, and rendering must all complete within the budget or frame rate drops.

**Reference (asset reference)** — The link between a scene object or script and an asset it uses (a texture, mesh, audio clip, Prefab, etc.). In Unity, references are stored as stable GUIDs tracked in .meta files; in Unreal, as content path strings; in Godot, as resource paths. Broken references (e.g., from moving assets without updating references) cause missing content at runtime and must be managed carefully in version control workflows.

**Render pipeline** — The configurable sequence of rendering stages that transforms 3D scene data into a 2D image on screen. Includes geometry culling, depth pre-pass, lighting passes, shadow rendering, post-processing, and UI compositing. Unity exposes URP and HDRP as swappable render pipeline implementations; Unreal's pipeline integrates Nanite, Lumen, and Temporal Super Resolution; Godot offers Forward+, Mobile, and Deferred paths.

**Rendering subsystem** — The engine module responsible for all GPU-facing work: uploading geometry and textures to the GPU, managing the render pipeline, executing shaders, handling materials and lights, managing cameras, and presenting the final image to the display. It is typically the most complex subsystem in any engine and the primary determinant of visual fidelity.

**Royalty model** — A licensing arrangement where the developer pays the engine vendor a percentage of commercial revenue above a specified threshold. Unreal Engine uses this model for shipped games. Royalties are a meaningful cost for commercially successful titles but zero for projects below the threshold or for internal / non-commercial use. Always verify current threshold and rate on Epic's official site, as terms are subject to change.

---

## S

**Scene** — A discrete, self-contained collection of game objects, their relationships, and environment settings that can be saved and loaded as a unit. Unity calls it a Scene (.unity file); Unreal calls it a Level (.umap); Godot calls it a Scene (.tscn or .scn). Games typically have many scenes—menus, levels, UI overlays—loaded and unloaded as play progresses. Scenes are the primary unit of organization in all three engines.

**Scene composition** — The practice of building game content by placing and configuring objects in the editor rather than constructing everything procedurally in code. Good composition keeps data (the scene file) separate from behavior (scripts), enables non-programmers to contribute, and makes content easy to iterate without code changes.

**Scene instancing** (Godot) — See *Instancing (scene instancing)*.

**Scene system** — The engine feature that manages loading, saving, and transitioning between scenes; maintains the in-memory hierarchy of objects; and provides runtime APIs for finding, spawning, and destroying objects. Includes concepts like additive scene loading (multiple scenes loaded simultaneously) and scene streaming for large open worlds.

**Scripting / scripting runtime** — The layer that lets developers write gameplay logic in a high-level language that the engine executes each frame. Unity: C# on Mono or IL2CPP. Unreal: C++ (compiled natively) plus Blueprint (interpreted at runtime). Godot: GDScript (interpreted) or C# (compiled via Mono). Each choice involves tradeoffs among performance, compile time, language familiarity, and IDE tooling quality.

**SDL (Simple DirectMedia Layer)** — A cross-platform C library that provides window creation, a graphics context (OpenGL/Vulkan), 2D blitting, audio output, and input handling. SDL is a library, not an engine: you must implement everything above the hardware abstraction yourself. Used as a foundation by custom engines, emulators, and engine-less indie games where full engine overhead is unwanted.

**Shader** — A program that runs on the GPU to compute geometry positions (vertex shader) or pixel colors (fragment/pixel shader). Shaders implement lighting models, material surface effects, and post-processing filters. Engines provide authoring tools above raw GLSL/HLSL: Unity uses ShaderLab/HLSL and Shader Graph; Unreal uses a node-based Material Editor that generates HLSL; Godot uses GDShader (GLSL-like) and a visual shader editor.

**Source access (engine source code)** — Whether and how a developer can read or modify the engine's own source code. Godot: fully open-source (MIT, hosted on GitHub, no registration required). Unreal Engine: full C++ source available to registered developers on GitHub under Epic's custom EULA. Unity: core engine source is not publicly available; some modules and the URP/HDRP packages are open-source. Source access enables deep debugging of engine bugs, custom platform ports, and forking the engine for unusual requirements—critical for large studios and at-scale projects.

**Subsystem bundling** — The value proposition of a full engine: pre-integrating rendering, physics, audio, input, asset management, scripting, an editor, and a build system so developers do not have to select, integrate, and wire together separate libraries themselves. The bundled nature speeds up development at the cost of some flexibility and the risk of vendor dependency.

---

## T

**Texture (PNG)** — A 2D image applied to a 3D mesh surface to define its color (albedo), normal detail (normal map), roughness, metalness, ambient occlusion, or emission. PNG is a common lossless source format; engines convert textures to GPU-compressed formats (DXT/BC for desktop, ASTC for mobile, ETC2 for Android) at import time to reduce VRAM usage and bandwidth.

**Tick** (Unreal Engine) — Unreal's per-frame callback on an Actor or Component, receiving a DeltaSeconds float. Tick() is where most per-frame game logic runs. Analogous to Unity's Update() and Godot's _process(). Actors can disable Tick when idle to save CPU cost.

**Transform** — A data structure present on every game object representing its position, rotation, and scale in space. In Unity and Unreal, Transform is a dedicated Component/property. In Godot 3D, Node3D carries the transform. Children inherit their parent's transform: moving a parent moves all descendants, enabling grouped object hierarchies.

**2D vs. 3D game development** — A fundamental axis of engine capability and developer choice. All three engines support both, but with different strengths. Godot has first-class, purpose-built 2D nodes, physics, and a 2D coordinate system separate from 3D—making it arguably the best choice among the three for pure 2D games. Unity has mature 2D support (including the 2D physics and tilemap systems) and a large 2D mobile ecosystem. Unreal's 2D tooling (Paper2D) is less developed; Unreal is most used for high-fidelity 3D. For 3D at the highest visual fidelity, Unreal leads; for 3D at indie scale, all three are viable.

---

## U

**Unity** — A cross-platform game engine developed by Unity Technologies (IPO: 2020), first released in 2005. Uses C# for scripting, has a large Asset Store and ecosystem, and is widely used for mobile, indie, VR/AR, and mid-budget games across 2D and 3D. Unity introduced a controversial runtime-fee pricing change in September 2023 (later revised under community backlash) that damaged developer trust and drove some teams toward Godot and Unreal. Unity's current licensing model should be verified at unity.com before starting a commercial project.

**Unity 2023 pricing controversy** — In September 2023, Unity announced a retroactive runtime fee: a per-install charge that would apply to all games (including those already shipped) meeting revenue and install thresholds. The announcement caused widespread outrage in the developer community, with studios announcing engine migrations mid-development. Unity subsequently revised and walked back most of the fee, but the episode became a canonical case study in licensing-change risk and vendor lock-in at staff and studio level.

**Unreal Engine** — A game engine developed by Epic Games with roots in the Unreal franchise (1998). Uses C++ as its native language and Blueprint visual scripting as an accessible alternative. Known for high-fidelity 3D (Nanite geometry virtualization, Lumen global illumination), strong console relationships, and a royalty-based licensing model with a revenue threshold before royalties apply. Dominant in AAA, high-end indie, film/TV visualization, and architectural visualization markets.

**Update** (Unity lifecycle) — The Unity per-frame callback called once per rendered frame. Most gameplay logic—input response, character movement, AI ticks, UI updates—runs here. FixedUpdate() runs on a fixed physics timestep for physics-related logic. LateUpdate() runs after all Updates in the same frame, commonly used for camera following to avoid jitter.

**URP (Universal Render Pipeline)** (Unity) — Unity's recommended mid-tier render pipeline, designed for broad platform support from mobile through desktop. URP replaced the legacy Built-In pipeline as Unity's default recommendation. It is more performant, extensible (via Renderer Features), and shader-graph-friendly than the Built-In pipeline, while being less feature-rich and hardware-demanding than HDRP. The appropriate choice for most mobile and mid-range PC projects.

---

## V

**Vendor lock-in** — The degree to which switching away from an engine is costly due to proprietary data formats, engine-specific scripting APIs, toolchain dependencies, and sunk learning investment. High lock-in is not inherently bad—it often reflects valuable integration—but it means licensing changes, pricing increases, or engine discontinuation can trap a project. The 2023 Unity pricing controversy is the defining modern example of lock-in risk materializing mid-product. Staff-level engine decisions must explicitly price in lock-in alongside technical merit.

**Viewport** — The interactive 3D (or 2D) view in the editor where developers visually position, rotate, and inspect scene objects. The viewport supports fly-through navigation, object selection, transform gizmos, and view modes (wireframe, lighting only, material preview, etc.). A central part of the daily scene-authoring workflow in all three engines.

**Visual scripting** — Authoring game logic by connecting nodes in a graph rather than writing text code. Unreal's Blueprint system is the most powerful and widely used visual scripting system in a major engine; Godot 4 removed its VisualScript system and channels non-coders toward GDScript instead. Visual scripting lowers the barrier for designers and artists to contribute logic but can become difficult to read, debug, and review in large, complex graphs. It is best suited for isolated behaviors and rapid prototyping rather than large-scale game systems.

**Vulkan** — A low-overhead, cross-platform GPU API from the Khronos Group. Vulkan provides more direct GPU control than OpenGL, enabling better multi-core CPU utilization, lower driver overhead, and explicit memory management. Godot 4 uses Vulkan as its primary render backend. Unreal and Unity support Vulkan on Android and some desktop targets alongside DirectX 12 (Windows) and Metal (Apple platforms).

---

## W

**WAV** — An uncompressed audio container (PCM audio). WAV files are large but pristine and impose no CPU decoding cost. Engines typically import WAV as the source format and re-encode it to a compressed format (OGG, ADPCM, MP3) for the final build to reduce file size. Keeping uncompressed WAVs in version control and re-encoding at build time is a common best practice.

---

## _ (Godot lifecycle methods)

**_physics_process(delta)** (Godot) — Godot's fixed-rate physics callback on a Node, called at a fixed timestep (default 60 Hz) regardless of rendered frame rate. The correct place to apply physics forces, move CharacterBody nodes, or read collision state. Analogous to Unity's FixedUpdate() and Unreal's internal physics substep.

**_process(delta)** (Godot) — Godot's per-frame callback on a Node, called once per rendered frame with a delta parameter (seconds since the last frame). The primary place to run gameplay logic, animate values, and respond to input. Analogous to Unity's Update() and Unreal's Tick().

**_ready()** (Godot) — Godot's initialization callback, called once when a Node and all its children have fully entered the scene tree. The correct place to cache child node references and perform one-time setup that depends on the scene being assembled. Analogous to Unity's Start() and Unreal's BeginPlay().
