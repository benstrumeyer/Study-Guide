# L08 — Engine or From Scratch: What You're Really Choosing

> **The choice is not about skill level**: it is about matching a tool's opinions to your project's constraints — and knowing exactly what you are trading away either way.

**Tier:** Advanced  ·  **Lesson handle:** List five subsystems a mainstream engine hands you for free, map each to something you built or faked by hand in earlier rungs, and give an honest case for when rolling your own loop is the right call.

---

## Intuition

Imagine you need to travel from your front door to a city four hundred miles away. You have three realistic options.

**Option one: buy a car.** It comes with an engine, transmission, suspension, climate control, a GPS, safety sensors, and a cup holder. You did not design any of that. You just learned to drive. You can be in that city by this afternoon. The car has opinions — it wants to drive on roads, it burns a specific fuel, it requires registration, and the manufacturer can change the terms of your lease.

**Option two: build a car from parts.** You source a frame, weld the chassis, bolt in a motor, wire the electrics. You understand every rivet. You can make the seats face backward if you want. The timeline to that city is now measured in months, not hours — assuming you have the machining skills, which you may not yet have.

**Option three: take a motorcycle kit.** More assembled than raw steel, less opinionated than a finished car. You still choose the engine and the wheels. You get there faster than if you built from scratch but later than if you just bought a car, and you understand the machine better because you assembled it.

A game engine is the car. A raw language plus system APIs is raw steel. A framework like SDL or raylib is the motorcycle kit. None of them is wrong. The question is always: what city are you trying to reach, how fast do you need to get there, and how important is it that you understand every bolt?

---

## What's Actually Happening

### The Subsystem Stack

When a piece of software runs as a game, a surprising amount of infrastructure has to exist before a single sprite appears on screen. Over the previous seven rungs you have built or encountered most of that infrastructure by hand. Let's name the stack explicitly, because naming it is half the battle when evaluating any engine or framework.

**1. The Game Loop**

You built this in L01. A game loop is the heartbeat: poll input, update state, render, sleep or yield, repeat. That is all it is. Every commercial engine has one. It runs inside the engine's executable, and you hook into it at defined points — Unity calls them `Start`, `Update`, and `FixedUpdate`; Godot calls them `_ready` and `_process`; Unreal calls them `BeginPlay` and `Tick`. You do not write the loop yourself; you write the callbacks the loop invokes.

The engine's loop also handles things you probably did not handle in L01: variable timesteps, fixed physics steps at a different frequency than the render step, frame rate limiting, vsync negotiation, background/foreground lifecycle on mobile, and graceful shutdown hooks. All invisible to you until something goes wrong.

**2. The Renderer**

You built a conceptual model of this in L07. The renderer is responsible for turning your scene data into pixels. In a mainstream engine it is an enormous subsystem: it speaks to the GPU through a graphics API (DirectX, Metal, Vulkan, OpenGL), it manages a scene graph or draw call queue, it handles lighting models, shadow maps, post-processing, and anti-aliasing. On top of that, modern engines ship multiple render pipelines — Unity has the Built-in Pipeline, the Universal Render Pipeline (URP), and the High Definition Render Pipeline (HDRP). Unreal's rendering system is legendary in scope, featuring Lumen for global illumination and Nanite for virtualized geometry. Godot 4 ships a Vulkan-backed renderer with its own Forward+ and Mobile backends.

What does that mean for you? It means you can make a physically plausible lit 3D scene with shadows, reflections, and post-processing in an afternoon, without writing a single line of shader code — unless you want to. The renderer already knows what it eats (vertex data, materials, lights, a camera) and it knows how to feed that to the GPU. That is the same conceptual pipeline you studied in L07, just pre-built and battle-hardened.

**3. The Input System**

You faked this in L02 and L03 with polling, event queues, and simple state comparison. A production input system is considerably richer. It abstracts across keyboard, mouse, multiple gamepads, touch screens, and gesture recognizers. It normalizes controller axis deadzone behavior. It provides input action maps so that "jump" can be rebound from spacebar to the south face button without changing game logic. Unreal's Enhanced Input system and Unity's new Input System package both operate on this principle — actions, not raw keys. Godot's input map is similar. You define named actions in a project-wide table; code asks "is 'jump' pressed" rather than "is the spacebar pressed."

```gdscript
if Input.is_action_just_pressed("jump"):
    player.velocity.y = JUMP_FORCE
```

What you built by hand was the low-level version of this: raw keycode polling, maybe a small action enum. What an engine gives you is the full abstraction layer above that, including dead zones, input buffering configuration, and cross-platform device enumeration.

**4. The Asset Pipeline**

You have not explicitly built this in earlier rungs because it is the infrastructure that exists before the game runs. An asset pipeline transforms raw source files — PNG images, FBX or GLTF meshes, WAV audio, font files — into engine-native runtime formats optimized for the target platform. It runs compression, generates mipmaps, transcodes textures to GPU-compressed formats (BCn on desktop, ASTC on mobile), splits audio into streaming versus in-memory, and rebuilds only what has changed since the last build.

In Unity this is the AssetDatabase and the asset importer system. Drag a PNG into the project folder; Unity's import pipeline immediately reprocesses it into a texture asset with configurable compression, filtering, and platform overrides. In Unreal it is the content browser backed by the Derived Data Cache. In Godot it is the import subsystem.

If you roll your own, you are loading raw files at runtime, which is slow, or you are writing your own offline bake step, which is a non-trivial engineering project on its own. Most hobbyist from-scratch projects silently skip this and pay for it in load times, texture quality, and cross-platform headaches.

**5. The Scene / Entity System**

This is the organizational backbone of your game world. Some engines use a scene tree (Godot's dominant paradigm: every thing is a Node in a tree, and scenes are composable subtrees). Some use a component/entity model (Unity's GameObject with attached MonoBehaviour Components, or Unreal's Actor/Component model). Some use a pure Entity-Component-System architecture where data and behavior are fully decoupled for cache-friendly processing (Unity's DOTS/ECS stack; Bevy in Rust).

What does this give you? A principled answer to the question "how do I organize a game with a hundred moving parts?" In earlier rungs you likely had a global game state struct or a flat list of objects. That works for small programs. Once you have inventory items, enemy AI states, projectiles, particles, UI overlays, and background audio sources all existing simultaneously and interacting, you need a system that can add, remove, enable, disable, and query objects efficiently. The engine's entity system is that answer.

It also gives you serialization for free. Scenes can be saved to disk and reloaded. Objects can be prefabricated (Unity's Prefabs, Godot's PackedScenes, Unreal's Blueprints and Actor classes) so you can stamp out copies of enemies or pickups with a single call. Without an entity system you hand-code all of this.

**The bonus subsystems**

Beyond the big five there are at least three more that engines routinely provide, though they are worth naming separately because they are sometimes the deciding factor on their own.

**Physics:** A physics engine is a complete rigid-body simulation — collision detection with broadphase and narrowphase stages, contact resolution, constraint solving for joints, raycasts and overlap queries. Writing a physics engine from scratch is a multi-year project. Unity and Godot 4 integrate Jolt Physics (with Unity historically using PhysX, now also adopting Jolt in newer projects). Unreal uses Chaos, its own physics system. These give you believable collisions, joints, and physics materials with almost no code on your part.

**Editor:** The in-engine editor is not part of your shipped game, but it is infrastructure you use every day of development. A scene editor that lets you drag, rotate, and scale objects visually; a property inspector for tuning values; a prefab workflow; a sprite atlas editor; a terrain painter; an animation timeline — all of this is tooling that a from-scratch project does not have unless you build it. Some teams build minimal ImGui-based in-game debug tools and call it an editor. That is fine for small projects. For a team of five it becomes a bottleneck fast.

**Build and Export:** Targeting Windows, macOS, Linux, iOS, Android, and web from one codebase is not free. Each platform has its own executable format, signing requirements, asset compression settings, and API surface. Unity's build pipeline handles most of this with platform switches and a build settings dialog. Godot's export templates cover the same platforms. Unreal's packaging system is more complex but equally broad. From scratch, cross-platform targeting is an ongoing maintenance burden that can consume as much time as feature development.

---

### The Three Paths in Plain English

**Full engine (Unity, Unreal, Godot)**

All five subsystems and the bonus three are provided. Your job is learning the engine's opinions and working with them. The velocity benefit is enormous: a solo developer can ship a polished 2D platformer in Unity in weeks that would take months from scratch. The cost is that you are inside someone else's abstraction, and the abstraction has limits. When you hit a wall — when you need a rendering behavior the engine's pipeline does not expose, or a physics constraint it does not model, or a memory layout it does not allow — you are negotiating with the engine rather than just writing code.

There are also licensing considerations that belong in any honest discussion. Unity went through a turbulent period in 2023-2024 with its Runtime Fee proposal, which (in its original form) would have charged developers per install above certain thresholds. The policy was significantly walked back after community backlash, but it left a lasting trust deficit. As of the time of writing, Unity operates on seat-based subscription tiers with revenue thresholds; verify current terms at unity.com before committing a commercial project. Unreal uses a royalty model: 5% of gross revenue beyond $1 million USD per product per calendar year (verify at unrealengine.com, as terms can change). Godot is MIT licensed with no royalties and no fees; the Godot Foundation is nonprofit. Licensing is not usually the primary decision factor for indie developers, but for a commercial product it belongs on the table.

**Framework / library layer (SDL, raylib, MonoGame)**

SDL2 and SDL3 give you a window, an OpenGL or Vulkan surface, keyboard/mouse/gamepad input, audio mixing, and 2D software rendering — and essentially nothing else. No entity system. No asset pipeline. No physics. No editor. raylib is similar in scope but with a more batteries-included API for 2D and basic 3D: it has a built-in sprite drawing API, basic shapes, a simple audio system, and a model loading function. MonoGame is a managed-code framework (C#) that ports the old XNA API surface to modern platforms, giving you a SpriteBatch, audio, input, and a content pipeline that can bake assets — closer to an engine in scope but still far below Unity.

The framework path gives you control and transparency. You understand every system in your game because you wrote or explicitly chose each one. The velocity cost is real: you will spend time on problems that have nothing to do with your game design, and that time comes from somewhere.

**From scratch (language + OS APIs)**

This means calling into OpenGL or Vulkan directly, using OS socket calls for networking, writing your own binary formats. It is the appropriate choice in almost zero commercial game-development scenarios, but it is an excellent learning scenario. Building from scratch is how you understand, at a bone-deep level, what engines are actually doing. If you have worked through L01 through L07, you have been doing a gentler version of this — writing loops, managing state, feeding buffers — which is exactly why this lesson exists at this point in the guide.

---

### Control vs. Velocity: The Real Tradeoff

The phrase "control vs. velocity" sounds like a simple axis but it has at least four dimensions.

**Time to first playable.** An engine wins here decisively. You can have a moving character on a 3D terrain in Unity or Godot in an hour using starter assets. From scratch, "an hour" gets you a window and a clear framebuffer.

**Debugging depth.** From scratch, every bug is yours and every system is inspectable. In an engine, bugs that live inside the engine's own code are opaque — you see a symptom, you cannot step into the engine's physics solver source (unless you compile from source, which Godot and Unreal allow, Unity does not for most tiers). The engine's forums and bug tracker become part of your debugging workflow.

**Performance ceiling.** Counterintuitively, a well-written from-scratch game can be faster than an engine-based game for narrow workloads, because you are not carrying systems you do not use. But a from-scratch renderer is almost never as optimized as Unreal's rendering pipeline with its decade of GPU-architecture-specific tuning. For most games the engine ceiling is far above what the game's own design demands anyway.

**Long-term ownership.** A from-scratch codebase is yours forever. An engine is owned by someone else, and their business decisions affect your project. Unity's 2023 pricing episode is the sharpest recent example.

---

### When Rolling Your Own Loop Is the Right Call

This is not a theoretical question. There are real categories of work where writing your own loop is not just defensible but the correct engineering choice.

**Learning.** The explicit goal of this guide through L07 has been to build things by hand because understanding the mechanism makes you a better user of any tool that abstracts it. If you are here to learn, hand-rolling is right.

**Extreme performance or unusual hardware.** A game for an embedded system with 256 KB of RAM, a retro console with a custom processor, or a custom arcade cabinet with non-standard I/O does not fit any mainstream engine's assumptions. You write to the hardware.

**Non-game software that borrows game architecture.** Data visualization tools, interactive installations, simulators, and certain kinds of UI toolkits use game-loop architecture but have no game-industry product to sell. Pulling in Unity for a museum touchscreen kiosk that shows spinning molecules may be overkill; a simple loop with OpenGL or WebGL is tighter and more maintainable.

**The game is the engine.** Some games — Minecraft being the most famous — required such specific world-simulation semantics that no existing engine could have delivered them. Notch wrote from scratch because the voxel-chunk streaming, the procedural generation, and the simulation tick were all so intertwined that fitting them into an existing engine would have been more work than starting fresh. This is rare but real.

**Research and prototyping specific mechanics.** If you want to test a novel physics idea and every mainstream engine's physics system would get in the way, a minimal from-scratch harness lets you isolate the mechanic without engine interference.

**Control over distribution and cost.** A studio targeting a high-volume free-to-play mobile game with millions of installs may do the royalty math and conclude that even at 0% royalty (Godot) the engine imposes constraints — APK size, runtime overhead, shader compilation stutter — that justify custom work for specific subsystems even if not the whole stack.

---

### The Hybrid Reality

Most production studios outside the AAA tier use a spectrum rather than a binary. A team might use Godot for its scene tree and editor, replace its physics with a custom deterministic implementation for a fighting game, write a custom renderer plugin to get a specific visual look, and keep the rest. Unity's DOTS stack lets teams replace the entity system with a data-oriented one while keeping the editor and asset pipeline. Unreal is shipped with source code access; studios routinely fork and modify it for specific needs.

The lesson is not "pick a box and stay in it." It is: understand what each subsystem does, know which ones you need, and make deliberate choices about which ones you take from a vendor versus build yourself.

---

## The Workflow (copy this)

This is a practical procedure for making the engine-or-scratch decision on a real project.

**Step 1: Write down your project's hard constraints.**
List: target platforms, target framerate, team size, timeline, budget, licensing tolerance, any required technical behaviors (determinism, custom simulation, unusual hardware). Be specific. "We need deterministic lockstep networking" is a hard constraint. "We want it to look good" is not.

**Step 2: Identify which of the five core subsystems you actually need.**
Game loop — yes or no. Renderer — 2D, 3D, or custom? Input — standard inputs or custom hardware? Asset pipeline — do you have many assets or just a few? Entity system — one type of object or many interacting types? For small projects, you may not need all five.

**Step 3: Research what each candidate engine or framework gives you for the subsystems you need.**
For each engine on your shortlist, look up: does it support your target platforms natively? What is its license and what does it cost at your expected revenue or install volume? Is it actively maintained (check the repository commit history, release cadence, and community forums)? Does it have known limitations in any subsystem you care about?

**Step 4: Build the riskiest mechanic as a spike in each candidate.**
Do not evaluate engines by reading feature lists. Build the single hardest mechanic of your game as a throwaway prototype in each tool you are seriously considering. If your game requires custom shader effects, write the shader in each engine. If it requires physics puzzles, test the physics. This surfaces incompatibilities that documentation does not mention.

**Step 5: Estimate the from-scratch cost honestly.**
Write a list of every subsystem you would need to build if you went from scratch. For each, estimate days of work. Add them up. Compare to your timeline. If the from-scratch total exceeds 30% of your total timeline and the subsystems are not differentiated (i.e., you do not need custom behavior from them), an engine will deliver the project faster.

**Step 6: Make the call and document it.**
Write one paragraph explaining why you chose what you chose. This forces you to be honest with yourself, and it gives future team members context. Decisions without reasoning become folklore that nobody questions.

---

## Produce the Artifact

The lesson handle is: *List five subsystems a mainstream engine hands you for free, map each to something you built or faked by hand in earlier rungs, and give an honest case for when rolling your own loop is the right call.*

Here is how to produce it. Grab a text file or piece of paper and fill in each row of this table:

---

**Subsystem 1: Game Loop**
What the engine gives you: a managed tick cycle with fixed-update and variable-update phases, platform lifecycle hooks, frame rate control.
What you built by hand: in L01 you wrote the raw `while(running)` loop, called update and draw manually, and managed your own sleep/timestamp logic to control framerate. You owned every line of that loop.
Engine's version vs. yours: the engine's loop handles edge cases (app backgrounding, vsync, fixed-physics timestep decoupling from render) that your L01 loop probably ignored.

---

**Subsystem 2: Renderer**
What the engine gives you: a full scene graph, material system, lighting models, shadows, post-processing, GPU resource management, multi-platform graphics API abstraction.
What you built by hand: in L07 you traced the data flow — vertices, normals, UVs, indices — from CPU memory through the draw call to the fragment shader. You understood what the renderer "eats." You may have issued raw draw calls yourself with basic shaders.
Engine's version vs. yours: the engine's renderer is a production system with years of optimization. Your L07 work gave you the conceptual map to understand it.

---

**Subsystem 3: Input System**
What the engine gives you: cross-platform device enumeration, action maps, deadzone normalization, rebinding support, input buffering.
What you built by hand: in L02 and L03 you polled raw key states, diffed current and previous frames to detect press/release, and possibly built a small action enum to abstract physical keys. That is the bottom layer of what an engine's input system wraps.
Engine's version vs. yours: yours was one device (keyboard), one platform. The engine's handles gamepads, touch, and multiple simultaneous users.

---

**Subsystem 4: Asset Pipeline**
What the engine gives you: automatic import and reprocessing of source files into optimized runtime formats, platform-specific compression, incremental rebuilds, a content browser.
What you built or faked by hand: in earlier rungs you likely loaded PNG files directly with a library call (stb_image, SDL_image, pygame's image.load). This is the equivalent of reading the source file at runtime — simple and fine for small projects, but not what ships in production.
Engine's version vs. yours: the engine runs your assets through an offline bake step. You did the naïve version. Understanding the gap tells you why engine projects have an `Assets` folder that is not the same as the `Builds` folder.

---

**Subsystem 5: Scene / Entity System**
What the engine gives you: a principled hierarchy for organizing game objects, component attachment, prefab instantiation, serialization to disk, enable/disable/destroy lifecycle.
What you built or faked by hand: across L04 through L06 you probably had a game state struct, an array or list of enemies, and some flags for "is this thing alive." That is a flat, hand-managed entity collection. It works until you have ten types of interacting objects, then it becomes spaghetti.
Engine's version vs. yours: the engine's entity system is a solved, generalizable version of the problem you solved ad hoc. Understanding your ad hoc solution makes the engine's abstraction make sense instead of feeling like magic.

---

**The honest case for rolling your own loop:**

Write two or three sentences specific to a scenario you can imagine. For example: "If I were building a one-mechanic game for an embedded Linux kiosk with 128 MB of RAM and no GPU, pulling in Godot would add fifty megabytes of runtime overhead and a physics engine I never use. Writing a bare SDL loop with a software renderer would give me a binary under two megabytes that I fully understand and can tune for the hardware. The subsystems I need — one game object type, a simple 2D renderer, keyboard input — are small enough that the from-scratch cost is days, not weeks."

If you can write a paragraph like that — concrete, specific, honest about cost — you understand the tradeoff.

---

## Pitfalls

**1. Choosing an engine because it is popular, not because it fits the project.**
Unity is the most documented engine for beginners. That is a real advantage. But if your game is a top-down 2D with simple physics and you are a solo developer comfortable with Godot's GDScript, Unity's feature surface is mostly overhead. Popularity is one input, not the decision.

*Fix:* Run the spike test (Step 4 in the workflow) before committing. Thirty minutes of actual work in a tool reveals more than an hour of reading reviews.

**2. Underestimating the asset pipeline when going from scratch.**
The most common from-scratch mistake is loading raw PNG and WAV files at runtime and shipping that. It works during development. It causes problems in production: slow load times, excessive memory use, and platform incompatibilities (some GPUs cannot consume raw RGBA data natively; they want a compressed texture format).

*Fix:* If you go from scratch, add an offline asset bake step early, even if it is a simple Python script that compresses textures. Do not defer it until shipping.

**3. Fighting the engine's entity system by doing everything globally.**
Developers new to Unity often put all game logic in one big static class or a single MonoBehaviour on an empty GameObject, rather than learning to use components. This defeats the purpose of the system and creates the same spaghetti you would have written from scratch.

*Fix:* Read the engine's intended architecture before coding. For Unity, read about component-based design. For Godot, read about scene composition. The entity system's design has opinions; working with them is faster than around them.

**4. Assuming "from scratch" means you understand everything.**
Writing your own loop and your own rendering calls is more transparent than an engine, but it is not more correct. Hand-rolled collision detection is usually wrong in subtle ways. Hand-rolled timestep logic often has floating-point drift. The from-scratch path has its own class of invisible bugs that production engines have already fixed.

*Fix:* When writing from scratch, read existing references — game programming gems, the Fix Your Timestep article by Glenn Fiedler (now Gaffer On Games), and established libraries like Box2D for physics — rather than inventing from first principles alone.

**5. Ignoring licensing until it is too late.**
A student builds a game in Unity Personal, the game gets traction, revenue crosses the threshold that triggers a paid seat requirement, and suddenly they owe money they had not budgeted. Or they discover a royalty clause incompatible with their publishing deal.

*Fix:* Read the license terms of your chosen engine before starting any project with commercial intent. This takes fifteen minutes and prevents expensive surprises.

**6. Treating the engine as a black box after choosing it.**
The whole point of rungs L01 through L07 was to understand what the engine's subsystems are doing under the hood. Developers who skip that context struggle to diagnose performance problems, hit engine limits without understanding why, and cannot reason about what the engine can or cannot do.

*Fix:* Even if you use an engine for your game, spend time with a minimal from-scratch loop in a toy project. The conceptual map transfers to every engine you ever use.

---

## Terms Used

- **Game engine:** A comprehensive software framework providing multiple pre-built subsystems (loop, renderer, input, asset pipeline, entity system, physics, editor, build/export) for building games.
- **Framework:** A library or set of libraries that provide some subsystems but not all, requiring the developer to supply the rest. SDL, raylib, and MonoGame are examples.
- **Subsystem:** A self-contained software system within a larger engine that handles a specific domain (e.g., the renderer, the physics simulation, the input system).
- **Game loop:** The central repeating cycle of a game: process input, update state, render, repeat.
- **Asset pipeline:** The offline process that transforms raw source files (images, meshes, audio) into optimized, engine-native runtime formats.
- **Scene tree:** An organizational paradigm where all game objects exist as nodes in a hierarchical tree structure. Godot's primary paradigm.
- **Entity-Component System (ECS):** An architectural pattern where game objects (entities) are pure identifiers, behaviors are components (data), and systems process entities with specific component combinations. Used in Unity's DOTS stack and Bevy.
- **Prefab (PackedScene in Godot, Blueprint in Unreal):** A serialized, reusable template for a game object or scene subtree that can be instantiated multiple times at runtime.
- **MonoBehaviour:** Unity's base class for user-written components attached to GameObjects.
- **URP / HDRP:** Universal Render Pipeline and High Definition Render Pipeline — Unity's two scriptable render pipeline presets with different performance and quality targets.
- **Lumen:** Unreal Engine's dynamic global illumination and reflections system, providing real-time indirect lighting without baked lightmaps.
- **Nanite:** Unreal Engine's virtualized geometry system, enabling highly detailed meshes without manual level-of-detail authoring.
- **Jolt Physics:** An open-source rigid-body physics engine used by Godot 4 and increasingly by Unity.
- **Chaos Physics:** Unreal Engine's in-house physics simulation system.
- **SDL (Simple DirectMedia Layer):** A cross-platform library providing window creation, OpenGL/Vulkan surface, input, and audio — commonly used as a framework foundation.
- **raylib:** A C library designed for learning and simple 2D/3D game development, with a clean API and minimal dependencies.
- **MonoGame:** A C# framework reimplementing the XNA API, including a content pipeline, SpriteBatch, and cross-platform build targets.
- **Lockstep networking:** A networking model where all clients run the same simulation from the same inputs, requiring deterministic game logic to stay synchronized.
- **Derived Data Cache (DDC):** Unreal Engine's system for storing processed, platform-specific versions of assets separately from source assets.
- **Spike test:** A throwaway prototype built to test a specific technical risk or capability, not intended to become production code.
- **ImGui:** Immediate Mode GUI, a popular C++ library for building in-game debug UIs and simple editors, often used in from-scratch projects.
- **MIT License:** A permissive open-source license requiring only attribution. Godot is distributed under the MIT license with no royalties or fees.
- **Runtime Fee:** The Unity 2023 proposal (subsequently modified) that would have charged developers per installation above threshold values, as distinct from a percentage-of-revenue royalty.

---

## Going Deeper

**Before L09, practice these:**

1. **Do the mapping exercise fully.** Go through the artifact section and write your own version, with specific line references to code you wrote in L01 through L07. Make it concrete, not abstract. Vagueness here means you have not actually synthesized the earlier rungs yet.

2. **Download and open Godot (free, MIT).** Create a new 2D project. Find the `_ready` and `_process` functions in a new Node script. Observe that `_process` is called every frame — trace mentally how this maps to the game loop you wrote in L01. Look at the signal/observer system for input events; compare it to the input polling you wrote in L02.

3. **Read Glenn Fiedler's "Fix Your Timestep" article** (findable on gafferongames.com). Even if you use an engine that handles timesteps for you, understanding why fixed physics steps at a different rate than render steps matters will make you a better debugging partner with any engine you use.

4. **Pick one from-scratch toy project.** It can be tiny — a bouncing ball with collision — but write it with SDL or raylib and no game-engine scaffolding. This is not about shipping something; it is about closing the loop between the conceptual understanding from L01-L07 and an actual executable that you produced without an engine's help.

5. **Read the license of any engine you are seriously considering.** Go to the official website, not a summary blog post. Make note of the revenue threshold, royalty percentage, and any restrictions on source modification and redistribution. This knowledge costs fifteen minutes now and can save significant problems later.

---

You have now made the decision explicit. You know what a game engine gives you (five core subsystems, three bonus systems, and an editor), you know what each of those maps to in terms of work you have done by hand, and you have a framework for deciding when rolling your own is the right call rather than a romanticized reflex.

There is one test left that none of this reasoning can substitute for: actually shipping something playable. L09 is exactly that. You have a loop, you understand input, you know what the renderer eats, and you have made a deliberate choice about your tools. Now you use all of it to produce a First Playable — a minimal, runnable slice of a real game that does one thing correctly and proves the whole stack coheres. The engine-or-scratch decision becomes concrete the moment your player character moves across a real screen for the first time.
