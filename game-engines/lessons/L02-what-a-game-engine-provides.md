# L02 — The Fully-Stocked Kitchen: Engine Subsystems

> **You don't write a game engine — you move into one**: a modern engine is eight interlinked systems that would each take a solo developer years to build alone.

**Tier:** Beginner  ·  **Lesson handle:** List the major subsystems an engine bundles and give a one-sentence job description for each — rendering, physics, audio, input, scene, scripting, assets, build.

---

## Intuition

Imagine you've decided to open a restaurant. You could, in theory, build your own stoves, forge your own pots, mill your own flour, and breed your own chickens. You'd understand every piece of your kitchen at an almost godlike level of detail. You'd also never serve a single meal.

Instead, you rent a commercial kitchen. The stoves are already installed. The refrigerators run. The ventilation system pulls heat out. The health-department permits are posted on the wall. None of that is *your* competitive edge — your competitive edge is the food you cook. The kitchen is the precondition, not the product.

A game engine is a commercial kitchen for interactive software.

When you open Unity, Unreal Engine, or Godot, you are walking into a space where eight major kitchens-within-a-kitchen are already fully operational:

1. A **rendering** station that turns invisible math into pixels on a screen.
2. A **physics** station that gives objects mass, gravity, and the ability to collide without passing through each other.
3. An **audio** station that plays, positions, and mixes sound in 3D space.
4. An **input** station that listens to keyboards, mice, controllers, and touchscreens and routes their signals to your code.
5. A **scene** station that organizes every object in your game world into a structure you can edit, save, and reload.
6. A **scripting / runtime** station that lets you write game logic in a high-level language without touching the underlying C++ or assembly.
7. An **asset pipeline** that takes raw files — PNGs, FBX meshes, OGG audio, CSV spreadsheets — and converts them into formats the engine can load at runtime.
8. A **build and deploy** station that packages everything into a runnable executable for a specific target platform.

In L01 you learned *why* engines exist — the game loop problem, the sheer volume of platform-level code required to render a single frame. Now you're going to learn what each of these eight systems actually *does*, why each one is non-trivial, and how the three major engines (Unity, Unreal, and Godot) approach each one. By the end of this lesson you'll be able to name every kitchen station and describe its job in a single sentence — and you'll never again feel vague about what an "engine" actually provides.

---

## What's Actually Happening

### Subsystem 1 — Rendering: Turning Math Into Pixels

Rendering is the process of converting a description of your 3D world — meshes, materials, lights, cameras — into a 2D grid of colored pixels that a monitor can display.

At a hardware level this means issuing commands to a **GPU** (graphics processing unit), a chip purpose-built for massively parallel floating-point arithmetic. The GPU's job is to take triangles, run a program called a **shader** on every vertex and every pixel, and write the result into a **framebuffer** (a block of memory) which the display then reads sixty or more times per second.

Writing directly to a GPU means speaking its API: **Direct3D** on Windows Xbox, **Metal** on Apple platforms, **Vulkan** on cross-platform Linux/Android/Windows, **OpenGL** on older targets. Each API has a different calling convention, different resource management model, and different shader language. Writing portable rendering code that targets all of them is a substantial systems-programming project in itself.

The engine hides all of that. You place a 3D object in your scene, assign it a material, place a light nearby, and the engine's rendering subsystem figures out which API to call, how to sort draw calls for efficiency, how to run shadow maps, how to perform anti-aliasing, and how to composite the UI on top.

**What rendering gives you in practice:**
- Displaying meshes (3D geometry) with textures and materials.
- Lighting models: realtime dynamic lights, baked static lightmaps, global illumination approximations.
- Shadow casting and shadow receiving.
- Post-processing effects: bloom, depth-of-field, color grading, screen-space ambient occlusion.
- 2D rendering: sprites, tilemaps, UI panels.
- Particle systems: fire, smoke, sparks, rain — thousands of tiny quads managed as a batch.

**Engine postures:**
- **Unity** ships a modular rendering architecture. Since Unity 2019, the recommended path is the **Universal Render Pipeline (URP)** for performance-focused or cross-platform projects, and the **High Definition Render Pipeline (HDRP)** for photorealistic PC/console games. You choose a pipeline at project creation; switching later requires migration work. Unity's renderer is written in C++ but is largely configurable and extensible from C#.
- **Unreal Engine** ships a single, deeply integrated renderer built around physically-based rendering (PBR) and a deferred shading architecture. It includes Lumen (software/hardware ray-traced global illumination) and Nanite (virtualized geometry that lets you render film-quality meshes at interactive frame rates). Unreal's renderer is famously capable out of the box, and correspondingly heavy — it assumes you have a mid-to-high-end GPU.
- **Godot** ships a renderer written in terms of its own **RenderingServer** abstraction. In Godot 4, the primary backend is Vulkan, with a compatibility renderer for older hardware using OpenGL ES. Godot's renderer is less feature-rich than Unreal's by default, but it is lean, open-source, and increasingly capable.

### Subsystem 2 — Physics: Giving Objects Gravity and Stubbornness

Physics simulation answers the question: "What happens when two objects try to occupy the same space?"

In the real world this is handled by the electromagnetic repulsion of atoms. In a game engine it's handled by a **physics engine** — a numerical solver that runs on every fixed-rate step of the game loop and enforces constraints: bodies can't overlap, joints limit relative movement, colliders define the shape of interaction.

A physics engine operates on **rigid bodies** (objects that don't deform) and **colliders** (simplified geometric representations of shape — boxes, spheres, capsules, convex hulls, triangle meshes). Every fixed-step tick it:
1. Integrates velocity from forces (gravity, applied impulses, friction).
2. Detects which collider pairs are intersecting (broad-phase: cheap approximate check; narrow-phase: precise overlap test).
3. Resolves penetrations by computing corrective impulses.
4. Applies constraint solving for joints, hinges, and ragdolls.

Getting this right at interactive frame rates — while being numerically stable and deterministic enough to feel believable — is hard enough that most engines outsource it to dedicated physics middleware.

**Engine postures:**
- **Unity** uses **PhysX** (developed by Nvidia, open-sourced) as its physics backend. PhysX is battle-tested and fast, particularly on GPU-accelerated hardware. Unity 6 also introduced the **Unity Physics** package (data-oriented, deterministic) alongside **Havok Physics** integration for larger-scale simulations.
- **Unreal Engine** also uses **PhysX** for its legacy physics, and has been migrating to **Chaos Physics**, its own in-house physics solver, which offers better destruction simulation and softer-body approximations. Chaos is the default in recent Unreal 5 builds.
- **Godot** ships its own physics engine: **GodotPhysics** (default) and optionally **Jolt Physics** via a community-maintained extension. Godot Physics is simpler and less configurable than PhysX but is fully open-source and integrates cleanly with the rest of Godot.

Physics is also where **triggers** live — volumes that detect entry and exit without exerting forces — and where **raycasting** lives — firing an invisible line into the world and asking "what does it hit?" (used for bullet detection, line-of-sight checks, mouse picking).

### Subsystem 3 — Audio: Making the World Sound Alive

Audio in games is not just "play a sound file." It encompasses:
- **Playback**: decoding audio formats (WAV, OGG, MP3) and sending PCM samples to the platform's audio hardware.
- **3D spatialization**: attenuating volume and panning stereo based on the distance and direction between the sound source and the listener (the camera/player).
- **Mixing**: combining dozens or hundreds of concurrent sounds into a single stereo (or surround) output stream without distortion.
- **Effects**: reverb (the sound bounces differently in a cave than in a hallway), pitch shifting, low-pass filtering (muffling a sound through a wall).
- **Buses**: routing groups of sounds — all "ambient" sounds, all "UI" sounds — through a shared chain of effects and a single volume control.

**Engine postures:**
- **Unity** ships a built-in audio system and also integrates with **FMOD** and **Wwise** (the two industry-dominant middleware audio systems) through official or community packages. Unity's built-in system handles 3D audio, reverb zones, and mixer buses adequately for most projects; FMOD/Wwise add an entire visual authoring environment for adaptive audio.
- **Unreal Engine** includes a built-in audio engine that has become significantly more capable since Unreal 5 (Metasounds — a node-based procedural audio system). Unreal also integrates FMOD and Wwise.
- **Godot** ships a built-in audio server with buses, effects, and 3D positional audio. It is capable for indie-scale projects; Godot currently lacks first-party FMOD integration (though community extensions exist).

### Subsystem 4 — Input: Listening to the Player

Input is deceptively simple at first glance: "read the keyboard, move the character." In practice:

- Every platform (Windows, macOS, Linux, iOS, Android, Xbox, PlayStation, Switch) has a different API for polling hardware state.
- Controllers have device-specific button mappings that need to be normalized (the PlayStation "Cross" button is the Xbox "A" button — same semantic action, different physical ID).
- Analog sticks need deadzoning (ignore tiny jitter near center), sensitivity curves, and inversion options.
- Touch input is entirely different from mouse input in how you detect gestures, multitouch events, and drag operations.
- Input buffering — storing a player's action for a few frames so they can press "jump" just before landing and still have it register — is a product decision that lives in the input layer.

The engine's input subsystem abstracts all of this into an **action map**: you define logical actions ("Jump", "Attack", "MoveLeft") and bind them to physical inputs per platform. Your game code asks "is Jump pressed?" and never cares whether the player is on a keyboard, a DualSense, or an Xbox Elite controller.

```json
// Conceptual shape of an action map — the model Unity, Unreal, and Godot all converge on
{
  "name": "Gameplay",
  "actions": [
    {
      "name": "Jump",
      "type": "Button",
      "bindings": ["<Keyboard>/space", "<Gamepad>/buttonSouth"]
    },
    {
      "name": "Move",
      "type": "Vector2",
      "bindings": ["<Keyboard>/wasd", "<Gamepad>/leftStick"]
    }
  ]
}
```

**Engine postures:**
- **Unity** introduced a new **Input System** package to replace the legacy `Input` class. The new system supports action maps, multiple binding schemes, and runtime rebinding. The legacy system still works but is not recommended for new projects.
- **Unreal Engine** uses an **Enhanced Input System** (default in Unreal 5) built around Input Action assets and Input Mapping Contexts. It supports priority-ordered contexts (so a UI context can block game input when a menu is open) and modifier chains.
- **Godot** uses an **InputMap** (project-wide action definitions) and an `Input` singleton. It is simpler than Unreal's system but very approachable; Godot 4 added improved support for multiple input devices and haptics.

### Subsystem 5 — Scene System: Organizing Your World

A scene system is the engine's way of representing "the world right now" as a data structure you can author, save to disk, load at runtime, and query at runtime.

In almost every major engine, this data structure is a **tree** (also called a **hierarchy** or **scene graph**). At the root is the world itself. Below that are objects — characters, lights, cameras, terrain, UI panels. Each object can have children (a character object might have child objects for its weapon, its shadow blob, its health bar). Properties of parent objects often cascade to children (move the parent, the children follow).

Each object in the tree carries a set of **components** — small data-and-behavior packages that define what the object *is* and *does*. A game object that has a Mesh Renderer component draws itself. Add a Rigidbody component and it falls under gravity. Add a script component and it runs your custom code.

This **composition over inheritance** model is a deliberate architectural choice: you build complex behavior by combining simple components rather than by building deep inheritance hierarchies. It is not the only valid design (Godot uses a node-based system where nodes themselves carry behavior; inheritance is more idiomatic there), but it is the dominant approach in Unity and Unreal.

**Engine postures:**
- **Unity**: GameObjects + Components. Every object in the scene is a `GameObject` (bare container). You add components to it (`Transform`, `MeshRenderer`, `Rigidbody`, custom `MonoBehaviour` scripts). The scene hierarchy is visible in the Hierarchy window; component configuration is visible in the Inspector.
- **Unreal Engine**: Actors + Components. An `Actor` is a placeable object in the world. It has components attached to it — a `StaticMeshComponent`, a `CollisionComponent`, etc. Unreal also has `Blueprints` — visual scripting graphs that live on Actors and define behavior — and a `Level` system where scenes are called Levels and can be streamed in/out at runtime.
- **Godot**: Node tree. Everything is a `Node`. Nodes have types that carry both data and behavior (a `CharacterBody3D` node knows how to handle physics-based movement; a `MeshInstance3D` node draws a mesh). The tree is the scene; scenes can be nested inside other scenes as `PackedScene` instances, which is Godot's composition primitive.

### Subsystem 6 — Scripting and Runtime: Making Your Code Run

The engine core is written in a compiled systems language (C++ in all three major engines). Your game logic almost certainly is not — and shouldn't be. Writing game logic in C++ is slow to iterate on, error-prone, and unnecessary for most game-specific code.

The scripting / runtime subsystem bridges these two worlds: it exposes engine functionality to a higher-level language and executes your game logic every frame inside the engine's loop.

**What this involves:**
- **Language binding**: wrapping engine C++ functions so they're callable from the scripting language without crashing or leaking memory.
- **Garbage collection / memory management**: high-level languages manage memory automatically, but this can cause frame-rate hitches if the garbage collector decides to run mid-frame. Engines tune their runtimes to make GC pauses predictable.
- **Hot reload / fast iteration**: the ability to change a script and see the result in the running game without restarting.
- **Debugging integration**: setting breakpoints in your script and having the editor pause, inspect variables, and step through execution.

**Engine postures:**
- **Unity** uses **C#** (via the .NET / Mono / IL2CPP stack). C# is a mature, strongly-typed language with a large standard library, good tooling (Visual Studio, Rider), and a friendly learning curve. Unity's scripting API is extensive. At build time, Unity can compile C# to native code via **IL2CPP** for performance and platform compatibility.
- **Unreal Engine** supports two scripting layers. **Blueprints** is a node-graph visual scripting system built into the editor — ideal for designers and for prototyping. **C++** is the other layer — you write class definitions that the Unreal Header Tool processes, enabling seamless interop with Blueprints. Most production Unreal projects mix both: C++ for performance-critical systems, Blueprints for game logic and designer-tweakable behavior. There is no managed runtime — Unreal C++ compiles to native code, which means better performance but more friction for beginners.
- **Godot** primarily uses **GDScript**, a Python-inspired language designed from scratch for game development. GDScript is dynamically typed by default (optional static typing available and recommended), has first-class coroutine support via `await`, and integrates extremely tightly with Godot's node/signal architecture. Godot 4 also has first-class **C# support** (via .NET 6+) and experimental **C++ GDExtension** for native plugins. GDScript is not a general-purpose language — you wouldn't write a web server in it — but for game logic it is remarkably expressive.

### Subsystem 7 — Asset Pipeline: Turning Files Into Runtime Data

Your game uses art and audio assets created in external tools: Blender exports `.fbx` or `.glb` meshes, Photoshop exports `.png` textures, Audacity exports `.wav` audio, and so on. These raw files are not the same format the engine needs at runtime.

The **asset pipeline** (also called the **import pipeline** or **content pipeline**) converts raw source files into engine-internal formats optimized for the target platform:
- Textures get compressed (DXT/BC on desktop, ASTC on mobile, ETC2 on Android — different hardware supports different GPU texture compression formats).
- Meshes get split into vertex/index buffers, potentially re-indexed for GPU cache efficiency.
- Audio gets re-encoded into the target's preferred format and bit rate.
- Shaders get compiled from their source language into the target platform's bytecode.

This import step happens in the editor (often automatically when you drop a file into your project folder) and the results are cached in a build cache. When you build for a new platform, the engine re-imports assets with different settings appropriate to that platform.

**Engine postures:**
- **Unity** imports assets automatically when placed in the `Assets/` folder. Each asset has an **Importer** with configurable settings in the Inspector (texture compression, mip maps, audio quality, mesh normals, etc.). Unity's **Addressables** and **Asset Bundles** systems let you mark assets for runtime streaming rather than embedding everything at build time.
- **Unreal Engine** uses the **Content Browser** and a similar auto-import model. Unreal's **Derived Data Cache (DDC)** caches compiled shaders and processed assets; on large teams a shared DDC server reduces per-developer cook times significantly.
- **Godot** imports assets on drop into the `res://` virtual filesystem. Import settings live in `.import` metadata sidecar files. Godot's importer is less configurable than Unity's or Unreal's but is transparent and fast for smaller projects.

### Subsystem 8 — Build and Deploy: Shipping to the Player

The build system takes your project — scripts, assets, engine runtime, shaders — and packages it into a form runnable on a specific target platform.

This is harder than it sounds because different targets have wildly different requirements:
- **Windows PC**: an `.exe` plus supporting DLLs.
- **macOS**: an `.app` bundle signed with an Apple Developer certificate.
- **iOS**: an IPA file built through Xcode, signed and notarized through Apple's provisioning system.
- **Android**: an APK or AAB signed with a keystore.
- **Web (WebAssembly)**: a `.wasm` binary plus HTML/JS wrappers, hosted on a web server.
- **Console (PlayStation, Xbox, Nintendo Switch)**: requires approved developer status, proprietary SDKs, and platform-specific certification processes.

The engine's build system abstracts as much of this as possible: you pick a target platform, configure platform-specific settings (bundle ID, icons, orientation, permissions), and click "Build." Behind the scenes the engine invokes the appropriate compiler toolchain, links the engine runtime for that platform, and packages everything.

**Engine postures:**
- **Unity** handles builds through its **Build Settings** dialog and **Build Profiles** (Unity 6). It supports a wide range of platforms out of the box: Windows, macOS, Linux, iOS, Android, WebGL, and all major consoles (console support requires platform-specific licensed SDKs installed separately). Build times on large projects can be long; **Addressables** and **incremental builds** help.
- **Unreal Engine** uses a build and cook system. "Cooking" is Unreal's term for the asset import/export pass that prepares platform-specific content; "packaging" assembles the final deliverable. Unreal supports similar targets to Unity; console support similarly requires licensed SDKs. Unreal build times on large C++ projects are famously slow — a full clean build can take tens of minutes.
- **Godot** has one of the most approachable export systems. You download platform-specific **export templates** (pre-compiled Godot runtime binaries) and point Godot at them. Web export is a first-class supported target. Godot's runtimes are small (a web export can be under 30 MB), and because the engine is open-source you can compile custom export templates with or without specific subsystems. Godot does not officially support console export templates (as of current releases) — that requires third-party vendors like W4 Games or Lone Wolf Technology, who sell console-certified builds.

---

### A Note: Engine vs. Framework vs. Library

These three terms are often confused, and the confusion matters when you're deciding what to reach for.

A **library** is a collection of functions you call. You are in charge. You call the physics library when you want physics. The library does not call you. Example: the **Box2D** C++ library gives you a physics world, rigid bodies, and collision detection — but you write the loop, you call `world.Step()`, you read the results.

A **framework** inverts this: it calls you. You register callbacks or subclass provided types, and the framework drives execution. Many UI frameworks work this way. Example: **React** calls your component functions when it decides to re-render; you don't run the render loop. The framework is in charge; your code fills in the blanks.

A **game engine** is a full-stack framework that includes a library of pre-built subsystems plus an editor, an asset pipeline, and build tools. The engine runs the game loop (learned in L01), and it calls your scripts at defined points (on start, on each update, on collision, on input event). You fill in the game-specific logic; the engine provides everything else.

This distinction has a practical implication: when you need a rendering solution for a small interactive visualization, you might reach for a library like **raylib** rather than a full engine. When you need a fast custom game loop without editor overhead, you might reach for a framework like **SDL2** combined with a physics library. You pull in only what you need. The cost is writing your own glue code. The benefit is full control and a smaller binary.

When does this actually matter? When you're building something engine-shaped (a game, an interactive experience) and the subsystems above are all things you'll need anyway, an engine wins on development speed. When you're building something narrow — a small tool, a data visualization, a specialized simulation — a library or framework might be the right call. Knowing what engines provide helps you recognize when you actually need all of it.

---

## The Workflow (copy this)

Use this procedure every time you join a new engine project or evaluate an unfamiliar engine:

1. **Open the editor and locate the scene hierarchy.** Find where objects live in the tree. Try creating an empty object, renaming it, and creating a child object beneath it. Understand the mental model before touching anything else.

2. **Place a 3D object and a light.** Drag in a primitive (cube, sphere) and a point or directional light. See the renderer respond. This confirms that the rendering subsystem is wired up and your GPU drivers are cooperating.

3. **Assign a material / shader.** Change the object's color or apply a basic textured material. This exercises the asset pipeline (the texture gets imported) and the renderer (it uses the material).

4. **Enable a Rigidbody and press Play.** Add physics to your object and hit the play button. The object should fall. This confirms the physics subsystem is running and is properly connected to the scene system.

5. **Play a sound.** Import a short audio clip, attach an audio source component to an object, and play it on start. Confirm you can hear it. This exercises audio import and the audio runtime.

6. **Write a script that logs to the console on a keypress.** Create the simplest possible script: print a message when a specific key is held. This exercises the scripting runtime and the input subsystem together.

7. **Do a test build for your primary target platform.** Even early in a project, build and run the actual executable. Build problems are far easier to fix when the project is small. This exercises the asset pipeline, build system, and platform deployment path.

8. **Time each of these steps.** The time between "I made a change" and "I can see the change running" is your **iteration loop**. A tight iteration loop is worth optimizing for. If building takes 10 minutes, you'll make fewer experiments.

---

## Produce the Artifact

The lesson handle is: **List the major subsystems an engine bundles and give a one-sentence job description for each — rendering, physics, audio, input, scene, scripting, assets, build.**

Here is how to produce this on demand. Close this lesson. Open a blank document, whiteboard, or notebook. Without looking at any reference, write the following:

```
Engine Subsystems

1. Rendering   — 
2. Physics     — 
3. Audio       — 
4. Input       — 
5. Scene       — 
6. Scripting   — 
7. Assets      — 
8. Build       — 
```

Fill in each dash with a one-sentence description in your own words. The exact wording doesn't matter; the concept does. If you hesitate on any row, that's the one to re-read.

Then check yourself against these model answers:

| Subsystem | One-sentence job |
|---|---|
| **Rendering** | Converts your scene graph — meshes, lights, cameras, materials — into a grid of colored pixels on screen by issuing draw calls to the GPU. |
| **Physics** | Simulates mass, gravity, collisions, and constraints so game objects push against each other rather than passing through. |
| **Audio** | Decodes, spatializes, mixes, and delivers sound to the platform's audio hardware, including 3D attenuation and effects like reverb. |
| **Input** | Reads raw signals from keyboards, mice, gamepads, and touchscreens, normalizes them across platforms, and maps them to logical game actions. |
| **Scene** | Organizes game objects into a hierarchy that can be authored in the editor, saved to disk, loaded at runtime, and queried or modified by scripts. |
| **Scripting** | Lets you write game logic in a high-level language (C#, GDScript, Blueprints) that runs inside the engine's loop without touching the underlying C++. |
| **Assets** | Imports raw source files (textures, meshes, audio) and converts them into platform-optimized runtime formats, caching results for fast incremental builds. |
| **Build** | Packages your project — scripts, assets, and the engine runtime — into an executable for a specific target platform (Windows, Android, Web, console, etc.). |

You have the artifact when you can recite all eight from memory with no blanks and no seconds-long pauses.

---

## Pitfalls

**1. Treating the engine as a magic black box.**
It is tempting to think "the engine handles rendering" and never learn anything about rendering. This works until it doesn't: you can't optimize what you can't name. When your frame rate drops, you need to know whether the bottleneck is a physics simulation issue, too many draw calls, an expensive shader, or audio decoding stalls. Knowing subsystem names is step one toward profiling.

*Fix:* Every time something unexpected happens in a project, ask "which subsystem owns this behavior?" before Googling. Nine times out of ten, naming the right subsystem leads you directly to the right documentation page.

**2. Confusing physics colliders with render meshes.**
New developers frequently assign a high-resolution render mesh as the physics collider, then wonder why the game is slow or why collision feels wrong. The physics system works on simplified convex hulls and primitive shapes — it does not (and should not) use the 5000-polygon dragon mesh.

*Fix:* Always create a separate, simplified physics collider for complex objects. Use box/sphere/capsule colliders wherever plausible. Use a convex hull only when a primitive won't do. Use a full triangle-mesh collider only for static (non-moving) world geometry.

**3. Putting too much logic in the wrong update.**
All three major engines distinguish between `Update` (runs every rendered frame, variable timestep) and `FixedUpdate` or equivalent (runs at a fixed rate, used for physics). Moving a physics body in `Update` produces jittery, non-deterministic behavior because the variable frame time interacts badly with the fixed physics solver.

*Fix:* Apply physics forces and movement to Rigidbodies in `FixedUpdate` (Unity) / `_physics_process` (Godot) / `TickComponent` on physics-coupled actors (Unreal). Use `Update` / `_process` for non-physics gameplay logic and input reading.

**4. Ignoring the asset pipeline until the last minute.**
It's easy to work around import settings for months — textures uncompressed, audio at full bit rate, meshes with unnecessary data — and then discover on a mobile build that the game is 2 GB and runs at 15 fps.

*Fix:* Configure import settings for your target platform early in the project. Set texture compression appropriate to your lowest-spec target. Set audio quality levels for ambient vs. critical sounds. Check build size after the first milestone, not the last.

**5. Not doing a test build until the project is "finished."**
Platform-specific bugs love to hide: a shader that works in the editor uses a feature unavailable on WebGL; an audio format supported on Windows isn't available on iOS; a plugin has no mobile build.

*Fix:* Do a build to your primary target platform within the first week of a new project. Treat a successful build as a project health check you repeat after every major feature addition.

**6. Confusing library, framework, and engine.**
Picking a full engine for a job that needed a library, or wrestling with a raw library when you needed an engine, is a painful project-starter mistake.

*Fix:* Before starting a project, ask: "How many of the eight subsystems do I actually need?" If the answer is six or more, you probably want an engine. If the answer is one or two, you may want a targeted library.

---

## Terms Used

- **GPU (Graphics Processing Unit)** — A chip optimized for massively parallel floating-point math; the hardware that actually rasterizes triangles into pixels.
- **Shader** — A small program that runs on the GPU, once per vertex (vertex shader) or once per pixel (fragment/pixel shader), defining how geometry is lit, colored, and transformed.
- **Framebuffer** — A block of GPU memory holding the output image being assembled for the current frame.
- **Render pipeline** — The ordered sequence of steps (geometry processing, rasterization, shading, post-processing) that converts a scene description into a framebuffer.
- **Physically-Based Rendering (PBR)** — A rendering model grounded in real-world physics of light and surface interactions; results in consistent, realistic-looking materials under varied lighting.
- **Rigid body** — A physics object that has mass and responds to forces but does not deform.
- **Collider** — The simplified geometric shape the physics engine uses for collision detection (distinct from the visual mesh).
- **Raycast** — A query that fires an imaginary line through the physics world and returns what it intersects; used for bullets, line-of-sight checks, and mouse picking.
- **3D spatialization** — The audio technique of positioning sounds in three-dimensional space by attenuating and panning them based on relative position to the listener.
- **Action map** — A table that maps logical game actions ("Jump") to physical device inputs, enabling platform-agnostic input code.
- **Scene graph** — A hierarchical tree structure organizing all objects in a game world.
- **Component** — A self-contained data-and-behavior module attached to a game object; the building block of composition-based game architecture.
- **GameObject / Actor / Node** — The engine-specific term for a named object in the scene hierarchy: Unity uses GameObject, Unreal uses Actor, Godot uses Node.
- **GDScript** — Godot's purpose-built, Python-inspired scripting language; integrates natively with Godot's node/signal architecture.
- **Blueprints** — Unreal Engine's node-graph visual scripting system; compiles to native code and interoperates with C++.
- **IL2CPP** — Unity's ahead-of-time compiler that translates C# IL bytecode into C++ and then to native machine code; used for platform builds.
- **Asset pipeline** — The import and conversion process that turns raw source files into engine-internal, platform-optimized runtime formats.
- **Texture compression** — GPU-native compressed formats (DXT/BC, ASTC, ETC2) that reduce VRAM usage with minimal visible quality loss; different hardware supports different formats.
- **Derived Data Cache (DDC)** — Unreal Engine's cache of cooked (processed) asset data; shared on large teams to avoid redundant processing.
- **Export template** — Godot's term for a pre-compiled engine runtime binary for a specific target platform, downloaded separately from the editor.
- **Library** — Code you call; you control the loop, you invoke the library's functions.
- **Framework** — Code that calls you; the framework controls execution and invokes your registered callbacks.
- **Game engine** — A full-stack interactive framework that includes all eight major subsystems plus an editor and build tools.
- **FixedUpdate / _physics_process** — A callback in Unity/Godot respectively that runs at a fixed rate (independent of frame rate), used for physics-coupled movement.
- **Lumen** — Unreal Engine's dynamic global illumination and reflections system.
- **Nanite** — Unreal Engine's virtualized geometry system that enables cinematic-quality mesh detail at interactive frame rates.
- **Universal Render Pipeline (URP)** — Unity's performance-focused, cross-platform scriptable render pipeline.
- **High Definition Render Pipeline (HDRP)** — Unity's photorealistic render pipeline for high-end PC and console.
- **Chaos Physics** — Unreal Engine's in-house physics solver, the default in recent Unreal 5 builds.
- **Metasounds** — Unreal Engine's node-based procedural audio authoring system introduced in Unreal 5.
- **Enhanced Input System** — Unreal Engine 5's default input framework, built around Input Action assets and swappable Input Mapping Contexts.

---

## Going Deeper

**Before the next rung:**

1. Open whichever engine you plan to use for the rest of this guide. Create a brand-new empty project. Spend 30 minutes doing steps 1–6 from The Workflow above. Don't build anything, don't follow a tutorial — just poke around and locate each subsystem in the UI.

2. Find the profiler / performance tools in your chosen engine. Unity has the Profiler window; Unreal has Unreal Insights and `stat` console commands; Godot has the Debugger's Monitors panel. You don't need to understand all of it yet — just confirm you can open it and see per-subsystem timings.

3. For each of the three engines, look up the current licensing and pricing page. This changes frequently and it matters: Unity, Unreal, and Godot have had notably different postures around royalties, seat licenses, and runtime fees over recent years. Understand the current terms for the engine you are evaluating before you build a product on it.

4. Read a brief overview of **Entity-Component-System (ECS)** architecture. Unity's DOTS/ECS and Unreal's Mass Entity are both production-capable ECS frameworks inside their respective engines. L02 described the classic component model; ECS is its data-oriented successor. You don't need to use ECS now, but recognizing the term and the distinction will matter by Rung 7.

---

You now know what is inside the box. Every time you place a Rigidbody, import a texture, write a script, or click "Build," you know which of the eight kitchens you're using and roughly what it's doing on your behalf.

The next question is: given that all three major engines provide all eight subsystems, why would you choose one over another? That is exactly what L03 addresses. In the next rung you will meet Unity, Unreal Engine, and Godot as distinct tools with distinct personalities — different target audiences, different strengths, different tradeoffs in language, licensing, community, and built-in capability. You'll come away from L03 knowing not just what all three engines *are*, but when each one is the right kitchen to walk into.
