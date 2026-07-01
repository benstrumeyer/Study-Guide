# L03 — The Three Contenders, Fairly Introduced

> **Before you choose a side, understand what each side actually is**: Unity, Unreal Engine, and Godot each make a specific promise about who they're for — and none of them is lying.

**Tier:** Novice  ·  **Lesson handle:** Sketch a fair one-paragraph profile of each engine covering its primary language, origin, reputation, and who it suits — without cheerleading or trashing any of them.

---

## Intuition

Imagine three different woodworking shops, each run by a master craftsperson with a distinct philosophy about how furniture-making should work.

The first shop — call it Unity's — is enormous and busy. Thousands of craftspeople work there. The tools are designed to be picked up quickly: well-labeled, color-coded, accompanied by shelf after shelf of pre-made parts you can bolt onto your project. The shop has been open since 2004, and it shows — the equipment is mature, the community is vast, and the instruction manuals are everywhere. The shop runs on a specific wood type (C#), and once you learn to work with that wood, most of the shop's clever jigs and fixtures just make sense. It can produce nearly anything: a tiny toy box, a full dining set, a piece of medical equipment disguised as furniture. Some of the more powerful equipment costs money to rent, and the pricing has changed a few times over the years, which has made some craftspeople nervous. But the sheer size of the ecosystem — suppliers, apprentices, pre-made components — is hard to argue with.

The second shop — Unreal Engine's — feels like a factory floor that was colonized by artists. The machines here are the largest and most powerful in the industry. Walking in, the first thing you notice is the output quality: the furniture coming off the line looks almost real, with grain and shadow and weight that other shops struggle to match. Epic Games built this shop in the 1990s and has spent three decades making it the standard for anyone who needs photorealistic results. The tools come in two flavors: a set of colorful, snap-together visual blocks (Blueprints) that even a non-programmer can arrange to make things happen, and raw machining equipment (C++) for craftspeople who want precise control and maximum performance. The shop is free to use during development, but if your furniture sells extraordinarily well, there is a revenue-sharing arrangement. The learning curve is steep. The rewards, when you climb it, are real.

The third shop — Godot's — is the one run by a cooperative. Nobody owns it; the craftspeople built it themselves and gave it away under the most permissive license imaginable. It is smaller than the other two, but it is tidy and elegant. The tools were designed with a particular philosophy: keep everything as simple as it needs to be and no simpler. The shop has its own custom wood type (GDScript) that was invented specifically for furniture-making — it looks and feels like working with Python, but it was engineered to describe game-object behavior in the most natural way possible. The shop also accepts the same wood as Unity (C#) if you prefer it. Godot is especially good at detailed, intricate 2D work — the kind of marquetry that would be tedious in larger shops — and its 3D capabilities have grown substantially with the major rewrite that produced version 4. Because nobody owns it, nobody can change the prices, kill the free tier, or close the doors.

Those analogies are imperfect, as all analogies are. But they capture the texture of the choice: professional breadth, AAA power, or community-driven freedom.

---

## What's Actually Happening

### Unity: The Pragmatic Giant

Unity Technologies was founded in 2004 in Copenhagen by three developers — David Helgason, Nicholas Francis, and Joachim Ante — with the explicit goal of "democratizing game development." At the time, making a game meant either licensing an expensive commercial engine or building one from scratch. Unity's proposition was radical for its era: one engine, many platforms, accessible to small teams and individuals.

The engine uses **C#** as its scripting language. C# is a statically typed, object-oriented language developed by Microsoft and used across the software industry — in web backends, enterprise applications, desktop tools, and games. Choosing C# gave Unity a serious advantage: it is a real general-purpose language, not a toy scripting system. Developers who learn C# for Unity can apply that knowledge far outside game development, and experienced programmers from other industries can pick it up without starting from scratch.

Under the hood, Unity's runtime uses Mono (an open-source implementation of the .NET runtime) and, more recently, the IL2CPP (Intermediate Language to C++ Preprocessing) backend, which compiles C# to C++ before building for target platforms. This improves performance on mobile and console targets where running a JIT compiler is impractical or forbidden. For the developer writing code, none of this plumbing is visible — you write C#, you hit play, the game runs. But it matters when you are optimizing a mobile title or submitting to a console platform that mandates fully ahead-of-time compilation.

Unity's architecture is **component-based**. Every object in your game is a **GameObject** — a nearly empty container. You add behavior by attaching **Components** (scripts, renderers, colliders, audio sources, and so on) to that container. A character is not a "character class" — it is a GameObject with a mesh renderer, a character controller, an animator, and any number of custom scripts attached. This is compositional design rather than inheritance-heavy design, and it makes it easy to mix and match behaviors without building deep class hierarchies that become tangled over time.

The engine supports an enormous range of platforms: Windows, macOS, Linux, iOS, Android, WebGL, PlayStation, Xbox, Nintendo Switch, and various VR and AR headsets. This cross-platform breadth is one of Unity's strongest selling points, especially for mobile development, where Unity has historically dominated. A significant fraction of the games available in mobile app stores were built with Unity.

Unity's **licensing and pricing** has been a source of genuine turbulence. The engine has long offered a free "Personal" tier for developers below certain revenue thresholds, with paid tiers (Pro, Enterprise) for larger studios. In late 2023, Unity announced a controversial "Runtime Fee" policy that would charge developers per game install beyond certain thresholds — a policy that alarmed the community and caused several studios to publicly announce they were switching engines. Unity substantially walked this policy back, but the incident damaged trust in a way that lingered. The lesson here is not to fear Unity, but to understand that it is a commercial product maintained by a public company with commercial incentives, and terms can change. Always verify current pricing directly on Unity's website rather than relying on secondhand accounts, including this one.

Unity's reputation, stated fairly: **accessible, mature, and commercially pragmatic**. It excels at mobile games, AR/VR experiences, mid-tier 3D games, 2D games, and simulations. It is used by tiny solo developers and very large studios. Its documentation and community resources are extensive. Its rendering quality, while solid, has historically lagged behind Unreal's top-end output, though the Universal Render Pipeline (URP) and High Definition Render Pipeline (HDRP) have closed that gap considerably for projects that invest in the setup.

**Who Unity suits best:** developers who want a large ecosystem, strong mobile or cross-platform support, a real programming language with extensive resources, and a proven track record across an enormous variety of project types.

---

### Unreal Engine: The Powerhouse With a Learning Curve

Unreal Engine was created by Tim Sweeney at Epic Games, first shipping publicly with the game *Unreal* in 1998. Unlike Unity, which was designed from the beginning as a general-purpose engine for developers at all experience levels, Unreal Engine was born as the technological backbone of a AAA game studio. It has been licensed to other developers for decades, but its DNA remains: this is software built by people who need to render the most visually complex scenes in real time.

The current generation, **Unreal Engine 5** (UE5), introduced two landmark technologies that have redefined what real-time rendering means in practice. **Nanite** is a virtualized geometry system that lets artists import film-quality assets — meshes with tens of millions of polygons — and use them directly in games without manually creating simplified level-of-detail (LOD) versions. The engine handles this automatically at runtime, streaming only the detail the camera can actually perceive. **Lumen** is a fully dynamic global illumination system that produces physically accurate light bouncing in real time, eliminating the baked-lighting workflows that have been standard practice for two decades. These two systems together are why screenshots of UE5 games sometimes look indistinguishable from photographs. They also have real performance costs and are not magic — understanding when to use them and when to turn them off is part of mastering the engine.

Unreal Engine's scripting model is dual-track in a way that is genuinely unusual:

**Blueprints** is a visual scripting system built directly into the editor. Rather than writing code in a text file, you arrange colored nodes on a canvas and draw connections between their inputs and outputs. A "Set Actor Location" node takes a vector and moves an object in the world. An "On Begin Play" event node fires when the game starts. You connect them, and the logic runs. Blueprints are not a simplified toy — production games ship with substantial Blueprint logic. They run somewhat slower at runtime than compiled C++ but fast enough for most gameplay logic, and they are excellent for rapid iteration, for designers who do not write code, and for prototyping ideas before committing to C++ implementations.

**C++** is the native language of Unreal Engine. Epic's own engine code is written in C++, and your custom C++ classes integrate directly with it. Writing C++ in Unreal is not like writing C++ for a command-line utility — the engine has its own memory management conventions, its own macro system (UFUNCTION, UPROPERTY, and others), and its own coding standards. This layer gives maximum performance and maximum access to engine internals, but it has a notoriously steep ramp. Even experienced C++ programmers often report that Unreal's conventions feel like learning a dialect of a language they already know.

In practice, most Unreal projects mix both: designers work in Blueprints, programmers write performance-critical systems in C++ and expose them to Blueprints via a reflection system. This hybrid workflow is a genuine strength of the engine once a team is large enough to have both roles clearly separated.

Unreal's source code is available on GitHub under Epic's license, which requires a free sign-up. This is meaningfully different from being "open source" in the MIT sense — you can read and modify the engine source, but you cannot redistribute it freely, and the license has specific commercial terms. The engine is free to download and use during development; as of the time of writing, Epic takes a royalty on commercial projects above a certain revenue threshold. Both the threshold and the percentage should be verified on Epic's official documentation, as they have been adjusted historically and may be adjusted again.

Unreal Engine's marketplace — now consolidated under "Fab," Epic's unified asset platform — contains a large catalog of assets, plugins, and tools. The engine also has substantial adoption outside games: film and television production (the LED volume sets used on productions like *The Mandalorian*), architectural visualization, automotive design, and live events regularly use Unreal for its rendering fidelity.

Unreal's reputation, stated fairly: **professional-grade, visually unmatched at the high end, powerful and complex, with a learning curve that will genuinely humble even experienced developers**. It is the engine of choice for AAA first-person shooters, open-world games, photorealistic simulations, and cinematic experiences. Small teams can use it, but they are working against the grain of an engine designed for large studios with specialists in multiple disciplines.

**Who Unreal suits best:** developers targeting photorealistic 3D output, teams with programmers who can invest in learning the engine deeply, studios building AAA-caliber or near-AAA games, and projects where visual quality is a central differentiator.

---

### Godot: The Open-Source Alternative

Godot Engine was created by Juan Linietsky and Ariel Manzur in Argentina. Development began around 2007 as an internal tool, and the engine was released as open source under the **MIT license** in 2014. The Software Freedom Conservancy now acts as fiscal sponsor for the project, and development is funded primarily by donations and grants from the community and from companies that benefit from the engine's existence. There is no company behind Godot in the same way that Unity Technologies is behind Unity or Epic Games is behind Unreal.

This structural difference matters in ways that go beyond ideology. The MIT license means you can use Godot for any purpose — commercial or non-commercial — with no royalties, no revenue share, and no per-seat fees, now or in the future. The engine cannot be acquired by a company that then changes the pricing model, because the license, once applied, cannot be revoked. This is not merely a feel-good fact. For developers who have watched Unity's pricing drama and understand the risks of building a business on a commercial engine, Godot's licensing posture is a genuine strategic consideration.

Godot's primary scripting language is **GDScript**, a dynamically typed language with syntax that will be immediately familiar to anyone who has written Python. It was designed specifically for describing game behavior — attaching scripts to nodes, handling signals, expressing game logic — and it does this with unusually little ceremony. A script that makes a character jump is short and readable. The language is interpreted at edit time and compiled to bytecode at runtime, which means it is slower than C++ but fast enough for the vast majority of game logic, and the iteration loop (save script, run game, see result) is excellent.

Here is a simple, real GDScript example to make the language concrete — a basic platformer character controller in Godot 4:

```gdscript
extends CharacterBody2D

const SPEED = 200.0
const JUMP_VELOCITY = -400.0

func _physics_process(delta):
    if not is_on_floor():
        velocity += get_gravity() * delta

    if Input.is_action_just_pressed("jump") and is_on_floor():
        velocity.y = JUMP_VELOCITY

    var direction = Input.get_axis("move_left", "move_right")
    if direction:
        velocity.x = direction * SPEED
    else:
        velocity.x = move_toward(velocity.x, 0, SPEED)

    move_and_slide()
```

That is runnable Godot 4 GDScript — a complete basic platformer controller in roughly fifteen lines. The readability is intentional and reflects the language's design philosophy: game code should be as close to plain English as possible without sacrificing precision.

For developers who prefer C#, Godot 4 supports it as a first-class alternative to GDScript through a Mono/dotnet integration. The C# support is somewhat less fully-featured than Unity's in terms of editor tooling and documentation depth, but it is robust and improves with each release. Godot also supports C++ via **GDExtension**, its native extension system, for performance-critical code that GDScript cannot handle efficiently.

Godot's scene system is architecturally different from Unity's. Rather than the GameObject/Component model, Godot uses a **node tree**. Everything in Godot is a **Node** — the game itself is a tree of nodes, each of which has a type that determines what it does and what properties it exposes. A Sprite2D node renders a 2D image. A CollisionShape2D node defines physics boundaries. A CharacterBody2D node handles character movement logic. You compose objects by nesting nodes together into **scenes**, and scenes can contain other scenes — a character scene can be instantiated inside a level scene, which is itself instantiated inside a world scene. This composable, hierarchical approach is elegant once you internalize it, though it requires a different mental model than Unity's flat component system attached to a generic container.

**Godot 4**, released in 2023, was a significant rewrite of the engine. It introduced a new rendering backend built on Vulkan, substantially improved 3D capabilities, a new navigation system, a reworked animation system, and various language improvements to GDScript. Godot 4 represents the engine's most serious investment in 3D territory. The results are respectable: physically-based rendering, global illumination via VoxelGI and SDFGI, a shader system, and a solid physics pipeline. Godot's 3D output is not Unreal's 3D output, but for many game types — stylized 3D, platformers, RPGs, simulations — it is entirely sufficient and far simpler to work with.

Where Godot has always excelled, and continues to lead among the three engines in many developers' estimation, is **2D**. Godot's 2D pipeline treats the flat plane as a first-class environment rather than 3D with an orthographic camera bolted on. The 2D physics, the 2D node types, the 2D coordinate system — all designed from scratch for games that live on a plane. If you are building a side-scroller, a top-down RPG, a puzzle game, or a metroidvania, Godot's 2D tools often feel more natural and less ceremonious than Unity's or Unreal's equivalent setup.

Godot's community is growing rapidly, partly because of the MIT license, partly because of Godot 4's improved quality, and partly because Unity's 2023 pricing controversy sent a visible wave of developers exploring alternatives. The documentation is thorough and maintained by the community. Forums and Discord channels are active. The asset library, while smaller than Unity's marketplace, is expanding. The honest caveat is that the sheer volume of tutorials, answered questions, and third-party resources remains smaller than Unity's — this is a real tradeoff for beginners who depend heavily on community resources.

Godot's reputation, stated fairly: **free, lightweight, excellent for 2D, increasingly capable in 3D, with an elegant architecture that rewards understanding its design philosophy**. It is the natural first choice for developers who want complete freedom from commercial licensing concerns, for 2D game developers of all experience levels, and for hobbyists and students who want a complete professional tool at zero cost.

**Who Godot suits best:** developers who want no licensing risk, 2D game developers, indie developers and hobbyists on tight budgets, developers who prefer Python-style syntax, and teams that value a lightweight and philosophically coherent engine architecture.

---

### The Licensing Landscape, Honestly

Licensing is where the three engines differ most starkly in kind, not just in degree, and it is worth being precise here before moving on.

**Unity** operates as a traditional commercial software vendor. There is a free tier. There are paid tiers. The terms have changed before and may change again. For commercial projects, you need to know what tier applies to your revenue level, and you should read the current terms directly from Unity's website rather than relying on secondhand accounts.

**Unreal Engine** uses a royalty model: free to use and develop with during development, and a percentage of revenue is owed to Epic above a specified threshold after your product ships commercially. This model rewards small developers who owe nothing until they reach meaningful commercial success, and it charges larger successes proportionally. The specific threshold and royalty percentage should be verified on Epic's official licensing documentation, as these details have been adjusted over time.

**Godot** is MIT licensed. There are no fees, no royalties, no revenue share, and no restrictions on commercial use. This is not marketing language — the MIT license is one of the most well-understood and permissive open-source licenses in existence. You can sell a game built with Godot without owing anyone anything beyond what you paid for any commercial assets you incorporated.

This is not an argument that one model is morally superior to another. Unity's commercial model funds a large engineering team and enables a mature ecosystem. Epic's royalty model has funded enormous investment in Unreal's rendering technology. Godot's open model means slower resource accumulation but stronger community trust and zero licensing risk. All three approaches have produced real games that real people enjoy. The right model for your situation depends on your business context, not on which is theoretically purer.

---

### What All Three Share

It is worth stepping back to note what all three engines actually provide, because this list is almost identical across them. As you established in L02, a game engine hands you:

- **A rendering system** that draws your world to the screen
- **A physics simulation** that handles collision, gravity, and motion
- **An audio system** that plays and mixes sound
- **A scene and world management system** that organizes your game's objects
- **A scripting layer** that lets you write the logic that makes things behave
- **An asset pipeline** that imports and processes art, audio, and data files
- **A build and deploy system** that packages your game for target platforms
- **An editor** — the visual interface where you assemble all of the above

The differences between the three engines are not about what they provide; they are about how well each piece serves different kinds of projects, how you pay for access, and how much complexity you take on in exchange for capability. This framing — same categories, different tradeoffs — is the correct mental model for comparing engines. Apply it whenever you encounter engine-comparison debates online, which tend toward zealotry and rarely acknowledge that the comparison is meaningless without a specific project in mind.

---

## The Workflow (copy this)

This is a structured exercise to help you internalize the three engines before you sit down in front of any of them.

1. **Open a blank document or notebook page.** Draw three columns: Unity, Unreal, Godot.

2. **Fill in: Primary scripting language.** For each engine, write the language name and one word describing its character. For example: C# — typed. GDScript — readable. C++/Blueprints — dual-track.

3. **Fill in: Who made it and when.** The founding entity and the year. You should be able to recall these from memory after this lesson.

4. **Fill in: License posture in three words.** Something like: commercial tiers / royalty model / MIT free. You do not need the exact current terms — just the rough shape of the model.

5. **Fill in: Reputation in one phrase.** Something like "mobile powerhouse," "AAA visual standard," or "open-source indie favorite." Keep it neutral — no cheerleading, no dismissal.

6. **Fill in: Who it suits best.** One sentence each, based on what you have read.

7. **Read your three columns aloud.** If any cell makes you feel uncertain, re-read the corresponding section of this lesson before continuing.

8. **Flip the document over and write one paragraph per engine from memory.** This is your first draft of the lesson handle artifact. It does not need to be perfect on the first pass; it needs to be accurate and fair. Write it, then compare it to the lesson.

---

## Produce the Artifact

Your lesson handle is: **Sketch a fair one-paragraph profile of each engine covering its primary language, origin, reputation, and who it suits — without cheerleading or trashing any of them.**

Here is what a competent paragraph looks like. Do not copy this verbatim — it is here to calibrate your standard. Your version should be in your own words, covering the same content.

---

*Calibration example — Unity:*

Unity was founded in Copenhagen in 2004 with the explicit goal of making game development accessible to small teams and individuals. Its primary scripting language is C#, a statically typed, general-purpose language developed by Microsoft that is widely used outside game development — meaning skills transfer in both directions. The engine is component-based: every game object is a generic container to which you attach modular behaviors. Unity's reputation is one of pragmatic breadth — it supports a wide range of platforms, dominates the mobile game market, and has a vast ecosystem of community resources and marketplace assets. Its licensing is commercial, with a free tier for smaller developers and paid plans for larger studios; pricing terms have shifted over the years and should always be verified directly on Unity's website. Unity suits developers who need strong cross-platform reach, especially on mobile, who value a large community and mature tooling, and who want a versatile engine that handles a wide variety of project types.

---

*Calibration example — Unreal Engine:*

Unreal Engine was born inside Epic Games as the technological backbone of their own AAA titles, first appearing publicly in 1998. Its primary scripting options are Blueprints — a visual, node-based system that lets designers express logic without writing text-based code — and C++, which provides direct access to engine internals for maximum performance and control. The engine's reputation centers on visual fidelity: technologies like Nanite (virtualized geometry) and Lumen (dynamic global illumination) have set a new bar for real-time rendering quality. The engine is free to download and develop with; Epic's revenue-sharing model applies above certain commercial thresholds, details of which should be confirmed on Epic's website. Unreal suits studios building photorealistic 3D games and experiences who can invest in a steep learning curve, and it has significant adoption in non-game industries including film production, architectural visualization, and live events.

---

*Calibration example — Godot:*

Godot Engine was created by Juan Linietsky and Ariel Manzur in Argentina, with development beginning around 2007 and the engine released as open source under the MIT license in 2014. Its primary language, GDScript, is a dynamically typed, Python-like language designed specifically for describing game behavior with minimal boilerplate; Godot 4 also supports C# as a first-class alternative. The engine's architecture uses a composable node tree rather than Unity's component system — scenes are built from nested, typed nodes, and scenes can contain other scenes. Godot's reputation is strongest in 2D, where its dedicated pipeline and coordinate system feel more natural than those of larger engines; Godot 4's 3D capabilities are a substantial improvement over earlier versions. Because the MIT license imposes no royalties, fees, or revenue restrictions, Godot is the default choice for developers who want to eliminate licensing risk entirely. It suits indie developers, hobbyists, 2D game developers, and anyone who wants a complete professional tool with no commercial strings attached.

---

Write your own three paragraphs in your own words. When you can produce them without referring to this page, and when a knowledgeable reader would say each one is fair, you own the artifact.

---

## Pitfalls

1. **Treating any of the three as inherently better or worse in absolute terms.**
   *Fix:* Every time you feel the urge to say "X is better than Y," convert it to "X is better than Y *for Z kind of project*." The qualifier is not optional — it is the entire point.

2. **Confusing "free to use" with "MIT licensed."**
   *Fix:* Unity's free tier and Unreal's free download are commercial software with license terms that their respective companies can change. Godot's MIT license is categorically different — more permissive, with fewer constraints, and not subject to revision by a company. Use precise language when discussing this distinction.

3. **Assuming Godot's community resources match Unity's or Unreal's in volume.**
   *Fix:* Godot's community is active and growing, but it is genuinely smaller. There are fewer tutorials, fewer answered forum questions, and fewer marketplace assets. This is a real tradeoff for beginners who depend heavily on community resources. Acknowledge it fairly rather than glossing over it.

4. **Thinking Blueprints is a "beginner" system and C++ is the "real" way to use Unreal.**
   *Fix:* Production Unreal games ship with substantial Blueprint logic written and maintained by professional designers. Blueprints are a professional tool, not a simplified version of the real thing. The distinction is visual-scripting versus compiled-code, each with its own performance and workflow tradeoffs.

5. **Assuming Godot 4 and Godot 3 are interchangeable.**
   *Fix:* Godot 4 was a substantial rewrite that broke backward compatibility with Godot 3. Tutorials, assets, and documentation written for Godot 3 may not apply to Godot 4 — and in some cases the code will not work at all. Always confirm which version a resource targets before following it.

6. **Deciding on an engine before you have a project.**
   *Fix:* Engine choice is a function of the project. A decision made in the abstract — "I want to learn the best engine" — is less useful than reasoning through a specific case: "I want to build a 2D side-scroller with no budget, therefore..." Learn the profiles now so you can make a grounded choice when you have something concrete to build.

7. **Treating pricing information from any source (including this lesson) as permanently current.**
   *Fix:* Engine licensing terms have changed for all three engines during their histories and will likely change again. Before making any commercial commitment, go to the official pricing or licensing page and read it yourself. This lesson describes the shape of each model, not current numbers or thresholds.

---

## Terms Used

- **C#** — A statically typed, object-oriented programming language developed by Microsoft, used as Unity's primary scripting language and supported in Godot 4 as a secondary option alongside GDScript.

- **C++** — A compiled, high-performance systems programming language; the native language of Unreal Engine's codebase and the language used for writing performance-critical Unreal code or GDExtension modules in Godot.

- **GDScript** — Godot Engine's purpose-built scripting language, dynamically typed, with Python-like syntax, designed for expressing game object behavior with minimal boilerplate.

- **Blueprints** — Unreal Engine's visual scripting system, where logic is expressed by arranging and connecting colored nodes on a canvas rather than writing text-based code.

- **Component-based architecture** — A design pattern where game objects are generic containers and behavior is added by attaching modular, interchangeable components; the model used by Unity's GameObject system.

- **Node tree** — Godot's structural metaphor: a game is a hierarchical tree of typed Node objects, each type providing specific built-in behavior, composable by nesting one inside another.

- **Scene (Godot)** — A saved tree of nodes that can be instantiated as a unit inside other scenes; a composable building block analogous in broad purpose (not in mechanism) to Unity's Prefab.

- **MIT license** — A permissive open-source software license allowing use, modification, and distribution — including commercial distribution — without royalties or fees and without the ability to be revoked.

- **Proprietary engine** — An engine whose source code is owned by a company and whose use is governed by that company's license terms, which can be changed by the owner.

- **Royalty model** — A licensing approach where the engine is free to develop with, but the developer owes a percentage of commercial revenue to the engine maker above a defined threshold.

- **Nanite** — Unreal Engine 5's virtualized geometry system, which manages automatic level-of-detail for extremely high-polygon assets in real time, allowing film-quality meshes to be used directly.

- **Lumen** — Unreal Engine 5's fully dynamic global illumination system, computing physically accurate light bouncing at runtime without pre-baked lighting passes.

- **IL2CPP** — Unity's backend that transpiles C# intermediate bytecode to C++ before compiling for target platforms, improving runtime performance on mobile and consoles.

- **GDExtension** — Godot's system for integrating native C++ code as engine extensions, used for performance-critical custom functionality where GDScript is insufficient.

- **Universal Render Pipeline (URP)** — A scriptable render pipeline in Unity designed for broad platform performance, now the recommended choice for most Unity projects.

- **High Definition Render Pipeline (HDRP)** — Unity's render pipeline targeting high-end platforms, offering advanced lighting and visual effects at the cost of greater setup complexity and higher hardware requirements.

- **Vulkan** — A low-level, cross-platform graphics API used by Godot 4's rendering backend, offering better performance and lower driver overhead than older APIs like OpenGL on supported platforms.

- **Level of Detail (LOD)** — A technique where lower-polygon versions of a mesh are displayed at greater distances to save rendering cost; Nanite automates this for assets that use it.

- **Visual scripting** — A programming paradigm where logic is authored by connecting visual nodes rather than writing text-based code; Unreal's Blueprints is the most widely used example.

---

## Going Deeper

Before moving to L04, spend time with the following:

**Install all three editors.** You do not need to build anything yet. The goal is to open each editor, look around for thirty minutes, and notice the difference in feel. How cluttered or clean does the interface feel? How does scene creation work? What are the first things the default project shows you? You cannot learn an engine from reading about it; you can only calibrate your expectations and build intuition. This exercise will make L04's discussion of editor and scene workflows land much more concretely when you recognize what you already saw.

**Find one game you have played that was built with each engine.** Look at credits or store pages. Unity and Unreal games are often labeled in their marketing materials or credits. Godot games frequently mention the engine on their itch.io or Steam pages. Noticing that a specific game you know and have an opinion about was built with a specific engine — and thinking about whether you could have guessed from the output — builds the kind of intuition that reading alone cannot.

**Read each engine's "getting started" landing page, not its tutorials.** The way a product describes itself to new users reveals a great deal about who it thinks its user is. Compare the tone, the assumed knowledge level, and the first action each wants you to take. This takes fifteen minutes total and teaches you something about positioning that the tutorials never mention.

**If you get curious about GDScript**, the Godot 4 documentation includes a GDScript reference that is unusually readable for engine documentation. You do not need to learn it yet, but skimming the first two sections — basic syntax and variables — takes fifteen minutes and will make Godot feel less abstract when you encounter it in the editor exercises.

**If you get curious about Blueprints**, search YouTube for "Unreal Engine 5 Blueprints introduction" and watch any well-reviewed result from the past two years. Seeing a node-based script assembled in real time is more clarifying than reading about it.

---

With your three engine profiles internalized and your editors installed, you are ready to step inside them. L04 examines the editor and scene workflow in detail: what you actually see when you open each tool, how you build a scene from components or nodes, and what the moment-to-moment experience of assembling something feels like across all three. The vocabulary you have built here — GameObject versus Node, Blueprints versus GDScript versus C#, component versus node tree — will map directly onto what you see on screen. That mapping is the bridge, and you are about to cross it.
