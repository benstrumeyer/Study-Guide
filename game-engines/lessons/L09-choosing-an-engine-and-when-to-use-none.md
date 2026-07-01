# L09 — The Decision Framework: Picking Right, Including Picking Nothing

> **The tool should serve the game, not the other way around**: choosing your engine is a constraint-matching problem, not a tribal loyalty contest.

**Tier:** Expert  ·  **Lesson handle:** Produce a defensible engine recommendation for a given project brief — including the honest case for going engine-less — with each reason tied to a specific constraint.

---

## Intuition

Imagine you are a general contractor hired to build a house. Someone hands you a blueprint and asks: "What tools do you need?" The wrong answer is "the same tools I used on my last house." The right answer starts with questions: How big is the lot? What is the budget? Does the client want to move in six months from now or three years from now? Does the neighborhood require a particular style of construction? Are there load-bearing concerns that demand steel framing, or will wood do?

Game engines are tools, and picking one is the same exercise. A game engine is not a neutral container. It is an opinionated set of default answers to hundreds of engineering decisions — answers that are often excellent for the target case and actively wrong for cases outside it. Unity answers "how do we render?" one way. Unreal Engine answers it a different way. Godot answers it a third way. MonoGame, libGDX, Bevy, and SDL answer it differently still — or refuse to answer it at all, leaving the decision to you.

The expert move is to read the brief, extract the binding constraints, and then check which tool's defaults line up with those constraints and which ones fight you. Every minute you spend fighting your engine is a minute not spent making a game.

Think of it this way: if you are building a skyscraper, a hammer and a bucket of nails are technically capable of the job — eventually — but you would use a tower crane. If you are hanging a picture frame, a tower crane is overkill that will destroy your apartment. The right tool has roughly the right power level, the right ergonomics for your team, and the right license for your business model.

---

## What's Actually Happening

### What an Engine Actually Gives You

Before deciding whether you need an engine at all, it helps to be precise about what an engine provides. At the broadest level, a modern game engine is a bundle of the following systems — pre-built and pre-integrated so you do not have to wire them together yourself:

**Rendering pipeline.** An engine ships a renderer — typically both a forward and a deferred or forward+ path — with built-in support for lighting models, shadow maps, post-processing effects, and material systems. It handles the GPU submission loop, shader compilation, batching, and LOD systems. Writing this from scratch takes months for a single competent graphics programmer.

**Physics simulation.** Collision detection, rigid-body dynamics, character controllers, raycasting. Unity and Godot bundle their own physics layers (Unity uses PhysX under the hood; Godot ships its own Godot Physics as the default and offers Jolt as an alternative); Unreal Engine uses Chaos, its in-house physics system. These are substantial pieces of software.

**Audio engine.** Spatial audio, mixer buses, DSP effects chains, streaming from disk. Unreal ships MetaSounds, a node-based procedural audio system. Unity integrates with FMOD and Wwise but ships a basic audio system built-in. Godot ships a competent built-in audio engine.

**Scene graph and entity management.** A hierarchy of objects in a world, with transforms, parent-child relationships, and lifecycle management (spawn, update, destroy). This is the organizational backbone of every game.

**Asset pipeline.** Import, transcode, compress, and hot-reload textures, meshes, animations, audio files, fonts, and data. This is much harder than it sounds — different hardware needs different texture compression formats (S3TC/BCn for desktop, ASTC for mobile, etc.), and managing that automatically is a non-trivial system.

**Scripting or programming layer.** Unity uses C#. Unreal uses C++ with optional Blueprint visual scripting. Godot uses GDScript (Python-like, built-in), with C#, and C++ via GDExtension. This layer is where your game logic lives and where you spend most of your time.

**Editor and tooling.** The editor is the authoring environment — scene editing, prefab/scene instancing, asset browser, animation timelines, shader graph, etc. It is also a target for custom tooling: you can build level editors, dialogue editors, cutscene tools, and data editors inside the engine editor.

**Build and deploy pipeline.** Compiling and packaging for target platforms, handling platform certificates, managing platform SDKs. We covered this in depth in L08.

Going engine-less means you are responsible for some or all of these systems. That is not always a problem — sometimes you only need a few of them, and a lightweight library covers exactly what you need without dragging in the rest.

---

### The Three Major Engines, Fairly Assessed

#### Unity

Unity's primary language is C# with .NET, and its scripting model is built around MonoBehaviour components attached to GameObjects. It uses a scene-and-prefab model that most game developers recognize immediately.

**Where it shines.** Unity is the dominant engine for mobile games, mid-budget PC/console indie games, XR (AR/VR) experiences, and cross-platform 2D games. Its asset store is enormous. The breadth of third-party tooling, plugins, and tutorials is unmatched among the three engines. For a small team targeting iOS and Android, Unity is arguably the fastest path to a shippable product. Unity's 2D tooling (Tilemap, 2D physics, Sprite Atlas, the 2D animation rigging system) is mature and purpose-built.

**Where it struggles.** Large open worlds with very high graphical fidelity require significant effort in Unity. The Scriptable Render Pipeline (URP and HDRP) are powerful but have a steeper setup curve than Unreal's out-of-the-box visual quality. The runtime garbage collector, while improved in recent versions with incremental GC and burst compilation, is still a concern for allocation-heavy code patterns in performance-critical paths. Unity's entity-component-system offering (DOTS/ECS) is powerful but requires a fundamentally different programming model than MonoBehaviours.

**Licensing and pricing.** Unity has had notable licensing controversy — most visibly the runtime fee announcement in 2023, which was subsequently walked back after industry backlash. As of the current writing, Unity operates on a seat-based subscription model with a free Personal tier, and a revenue threshold above which paid plans are required. Licensing terms are subject to change; verify the current Unity pricing page before making business decisions. This instability is itself a real constraint for teams evaluating long-term platform risk.

#### Unreal Engine

Unreal Engine is Epic Games' offering. Its primary language is C++, with Blueprint visual scripting as a first-class citizen. Blueprints compile to bytecode and are interpreted at runtime, while C++ code is compiled natively. Most production teams use both: designers author logic in Blueprints, and performance-critical systems are written in C++.

**Where it shines.** Unreal is the reference-standard tool for high-fidelity 3D visuals. Its Lumen global illumination system, Nanite virtualized geometry system, and Niagara particle/VFX framework represent the leading edge of real-time rendering tooling available to developers without building those systems in-house. The engine ships with a feature set that already matches what AAA studios needed as recently as five years ago. It is widely used in film and television production (the Unreal Broadcast offering and "The Volume" LED stage technique) and for architectural visualization, not just games.

**Where it struggles.** The C++ development iteration loop is slow. A full rebuild on a large project takes minutes, though hot-reload and Blueprint-first iteration mitigate this. The engine itself is enormous — a full source checkout with all target platforms is measured in hundreds of gigabytes. Unreal is not a natural fit for 2D games; you can build 2D games in Unreal, but you are fighting the engine's 3D-first assumptions. The learning curve is steeper than either Unity or Godot, and deep customization requires comfort with C++.

**Licensing and pricing.** Unreal is free to use, with Epic taking a revenue share (historically 5%) above a threshold of gross revenue per product per calendar quarter. Shipping on the Epic Games Store reduces this fee. For games generating revenue below the threshold, Unreal is effectively free. Source code access is included — you can fork and modify the engine, subject to the EULA. This has been a relatively stable and developer-friendly arrangement, though again, verify current terms.

#### Godot

Godot is a free and open-source engine (MIT license) with a node-and-scene architecture. Its primary language is GDScript, which is dynamically typed and Python-like. C# is supported as an alternative scripting language (using .NET), and C++ extensions can be built via GDExtension.

**Where it shines.** Godot's MIT license means zero royalties, zero fees, and no vendor lock-in concerns — you can ship a billion-dollar game and owe Epic or Unity nothing. Its node-and-scene architecture is genuinely elegant for many 2D game types. The editor is lightweight, runs well on modest hardware, and the entire engine including editor fits in a download measured in tens of megabytes. Godot is an excellent choice for solo developers, hobbyists, and small studios with cost constraints, and it has a growing community with improving documentation. Godot 4 brought a substantially improved 3D renderer, GI, and Vulkan/Metal/D3D12 backends.

**Where it struggles.** Godot's 3D rendering quality, while improved in version 4, is still behind Unreal's out-of-the-box. The ecosystem of third-party assets, plugins, and pre-built integrations is smaller than Unity's. GDScript, while easy to learn, is a dynamic language — type errors surface at runtime rather than compile time, and large codebases benefit from the C# path or rigorous use of Godot's optional static typing. Console certification support has historically been more limited than Unity or Unreal; third-party porting houses are often needed for console targets.

---

### The Engine-Less Options

Not every game needs an engine. Here are the major alternatives and when they fit:

**MonoGame.** A .NET framework that wraps low-level graphics, audio, and input APIs (originally a port of Microsoft's XNA). It gives you a game loop, a sprite batcher, and a content pipeline. It does not give you a scene graph, physics, or a visual editor. Stardew Valley shipped on MonoGame. It is an excellent choice for 2D games where the developer wants full control of the code and is comfortable building architecture from scratch. The "framework" level: you write more, but you own everything.

**libGDX.** A Java/Kotlin framework (with GWT for web, Android support built-in) that provides rendering, input, audio, file I/O, and math libraries. Architecture is up to you. It has a long history of commercial indie games and is well-tested on Android. The Java ecosystem and tooling are mature; Kotlin makes it more ergonomic for modern development.

**Bevy.** A Rust game engine/framework built around an ECS (Entity Component System) architecture. Bevy is data-driven, highly parallelizable, and represents the most serious attempt at a modern, batteries-included Rust game engine. It is younger and still evolving rapidly, with breaking API changes between versions. Suitable for developers who want to write Rust, want to learn ECS at a deep level, or are building tools and simulations rather than traditional games. Compile times in Rust are longer than C#, though the Bevy community has developed tooling to mitigate this (dynamic linking, asset hot-reloading).

**SDL (Simple DirectMedia Layer).** A C library that gives you a window, an OpenGL or Vulkan context, keyboard/mouse/gamepad input, and basic 2D blitting. Everything above that is your problem. SDL is the foundation that many game frameworks (including older versions of MonoGame) sit on top of. It is appropriate if you need maximum control, are writing a custom engine, or are porting a game to a new platform and need a thin hardware abstraction layer.

**Raw graphics APIs.** OpenGL, Vulkan, Metal, DirectX 11/12, WebGPU. This is the bottom of the stack. Writing directly against these APIs means you are building an engine, not a game. This is appropriate for engine developers, graphics researchers, and very specific technical demos. For shipping a game, it is almost never the right starting point.

---

### The Decision Framework: Seven Constraints

When you receive a project brief, you extract these seven constraints in order. Each one can eliminate options.

**1. Team skills and size.** What languages does your team know well? A team of experienced C# developers will be productive in Unity on day one and will struggle in Unreal's C++ for months. A team coming from C++ systems backgrounds may find Unreal more natural. A solo developer who wants to learn without financial commitment may start in Godot. A Rust enthusiast building a simulation game may find Bevy the right fit. Do not underestimate this constraint — it is often the most binding one. Engine familiarity compounds. A team that is 80% as skilled in engine A versus engine B will often ship faster and better in engine A even if engine B is technically superior for the genre.

**2. Genre and technical requirements.** A fast-paced 2D platformer has very different requirements from a photorealistic open-world RPG. Ask: What is the dominant technical challenge of this game? If it is high-fidelity 3D rendering with large environments, Unreal is the natural fit. If it is cross-platform 2D with a rich asset pipeline, Unity or Godot. If it is a turn-based strategy with a grid, almost any option works, including frameworks. If it is a multiplayer shooter with sub-20ms tick rates, the netcode architecture matters more than the engine, but Unreal's built-in networking (Replication system) is production-tested at scale.

**3. Target platforms.** PC-only (Windows/Mac/Linux) is the easiest target for almost any tool. Mobile (iOS/Android) strongly favors Unity, which has the most mature mobile pipeline. Console (PlayStation, Xbox, Nintendo Switch) requires certification and platform SDKs — Unity and Unreal both have established console certification paths; Godot's is maturing. Web (WebGL, WebGPU) is supported by Unity, Godot (via Web export), and many frameworks. Embedded or proprietary hardware (an arcade cabinet, a custom kiosk) often means SDL or a custom solution because you control the stack.

**4. Budget and timeline.** Money and time are not the same constraint, but they interact. A team with a three-month timeline needs to minimize from-scratch work — that pushes toward a full engine. A team with a three-year runway and specialized requirements can afford to invest in framework-level solutions. Licensing costs matter: Godot and MonoGame are free (MIT); Unreal takes a revenue share above a threshold; Unity has subscription costs. For a micro-indie with zero revenue, Godot is free in all senses. For a game expected to gross tens of millions, Unreal's revenue share becomes a real line item and the calculus changes.

**5. Hiring and ecosystem.** Who will you be able to hire in twelve months? Unity has the largest pool of generalist game developers. If your project grows and you need to hire engineers, a Unity codebase is more legible to a wider pool than a bespoke framework. Unreal developers are more specialized but also well-compensated and in demand. Godot's community is growing fast, especially post-2023 when developer goodwill toward Unity dropped sharply. Framework and custom-engine work is often harder to staff — you are hiring engineers who can build architecture, not just use an existing one.

**6. Licensing and long-term risk.** Unity's 2023 runtime fee incident was a demonstration that proprietary engine terms can change in ways that hurt developers who have built deep dependency on a tool. Unreal's terms have been more stable, but Epic is a private company and terms can change. Godot is MIT licensed and governed by a nonprofit (the Godot Foundation) — a fork is always possible, the code is yours, and no one can impose new fees. For a studio building its core technology on an external engine, this governance risk is a real business consideration. For a small indie game, it is probably not the primary concern.

**7. Prototyping vs. shipping.** These are different modes. For prototyping and game jams, speed of iteration matters above all else — scripting ergonomics, hot-reload, visual feedback. For shipping, build reliability, profiling tools, platform compliance, and long-term maintainability matter more. Sometimes the right answer is to prototype in one tool and ship in another, though the migration cost is real. Often a good prototype can become the shipping codebase if you planned for it — and this is more likely with engines than with raw frameworks.

---

### When Framework or Custom Beats Engine

There are cases where going engine-less is the right call, and they cluster around a few patterns:

**The game is primarily a simulation or tool.** If the "game" is more like a scientific visualization, a procedural data explorer, or an educational simulation, the scene-authoring workflow of a traditional engine may be irrelevant. A framework that gives you a rendering context and a game loop is enough, and you spend the rest of the time on your domain logic.

**You need deep control over a specific system.** If your game's core mechanic requires a custom physics model, a non-standard renderer (say, a fully ray-traced pixel-art look with custom shading), or a very specific netcode architecture, you may find that fighting the engine's physics or renderer costs more than building the system you actually need. This is rare — engines are more extensible than they appear — but it exists.

**The team is small and the game is simple.** A solo developer building a 2D puzzle game with 50 levels does not need a full engine. MonoGame, libGDX, or even a web canvas 2D API may be faster to ship. The overhead of learning a full engine's asset pipeline, scripting model, and editor workflow is non-trivial.

**You want to own your stack for the long term.** Studios building proprietary technology — whether for competitive advantage or for licensing reasons — sometimes build on top of frameworks or low-level APIs. This is an investment that pays off over years, not months.

**The target environment does not support a full engine.** Some embedded platforms, browser contexts with tight size constraints, or legacy hardware may not support the runtime requirements of a full engine.

---

### The Honest Case for Picking Nothing at All

There is a version of this decision where you survey the constraints and conclude that none of the options — neither the engines nor the well-known frameworks — fit the brief well enough to commit to. This is rare, but it is honest to name it. Building a custom engine is a multi-year investment. The team at id Software spent years building and refining id Tech 7. The team at Valve built the Source engine as a derivative of Quake Engine and has maintained it for over two decades. These are studios with deep funding, extraordinary technical talent, and games where the renderer is genuinely the product.

For most teams, custom engine development is not "picking nothing" — it is picking a very expensive hidden dependency. The correct framing is: if you are going to go engine-less, pick a framework that gives you exactly what you need and nothing more, and be honest about what you are taking on. Writing your own collision detection, asset pipeline, and audio mixer is months of engineering that could be spent on the game itself.

---

## The Workflow (copy this)

Use this procedure when you receive a project brief and need to produce a defensible engine recommendation.

**Step 1 — Extract the brief's binding constraints.**
Write down the seven constraint categories: team, genre/tech, platforms, budget/timeline, hiring/ecosystem, licensing risk, and prototyping-vs-shipping. For each, write one or two sentences capturing the brief's specific situation. Be honest about unknowns — "unclear" is a valid entry that flags a question to answer before the decision is final.

**Step 2 — Apply hard filters.**
Some constraints are binary eliminators. If the game targets Nintendo Switch and must ship in eighteen months, tools without a mature console pipeline are eliminated. If the budget is zero and the developer is solo, Unity subscription tiers become relevant. If the team is four senior C++ engineers from systems backgrounds with no C# experience, Unity is not the first choice. Eliminate options that fail a hard constraint. Do this before evaluating the remaining options on quality.

**Step 3 — Score the remaining options on soft constraints.**
For the options that pass the hard filters, write a one-sentence verdict on each soft constraint: does this option help, hurt, or is it neutral? You are building an argument, not a spreadsheet. Look for where an option fights the brief (you will have to work against its defaults) versus where it helps (its defaults accelerate you).

**Step 4 — Consider the engine-less options explicitly.**
Force yourself to ask: would a framework serve this brief better than a full engine? List one reason it might and one reason it might not. If the framework wins on both, take it seriously. If it loses, you have a reason to dismiss it — and that reason should be in your recommendation.

**Step 5 — Write the recommendation.**
Structure: one-sentence verdict, followed by a bulleted list of reasons, each tied to a specific constraint from Step 1. Then a paragraph of honest risks or caveats. Then a note on what information would change the recommendation.

**Step 6 — Stress-test the recommendation.**
Ask: if the team skill constraint changed (say, the team switches from C# experts to C++ experts), does the recommendation hold? If the timeline doubled, does the recommendation hold? If the game turns out to need a very different renderer, does the recommendation hold? If any of these flips the recommendation, note that. Fragile recommendations should carry explicit disclaimers.

**Step 7 — Present the recommendation with its reasoning visible.**
A recommendation without reasoning is an opinion. A recommendation with reasoning tied to constraints is a defensible argument that can be updated as new information arrives.

---

## Produce the Artifact

Here is a sample project brief. Walk through the seven-step workflow and produce a recommendation.

**Brief:** A two-person team (one developer, one artist) wants to build a narrative mystery game set in a hand-drawn 2D world. The developer has three years of Unity experience and one year of Godot experience. The game will target PC (Windows and Mac) and, if successful, Nintendo Switch. The team has no funding and is self-financing; they estimate twelve to eighteen months to a shippable product. The game will have no multiplayer. Revenue projections are modest (under $500K lifetime gross would be considered a success). The team wants to own the game's code outright with no concerns about future licensing changes.

**Working through the framework:**

*Team constraints.* Strong Unity experience, moderate Godot experience. Both engines are viable from a skills perspective. Unreal is eliminated — no C++ experience, no Blueprint experience, and the 3D-first workflow fights a 2D hand-drawn aesthetic.

*Genre and tech.* 2D narrative mystery. Rendering needs are modest — 2D sprites, likely simple lighting, no complex physics. Audio matters for atmosphere. The technical bar is well within the capabilities of Unity, Godot, MonoGame, or libGDX. No hard engine-specific feature is required.

*Target platforms.* PC plus likely Nintendo Switch. Unity has a mature Switch port pipeline. Godot's Switch support is maturing but has historically required a third-party porting partner. MonoGame has been ported to Switch but is less documented. This slightly favors Unity if Switch is a real target.

*Budget and timeline.* No funding, twelve to eighteen months. Unity's free Personal tier covers teams below its revenue threshold. Godot is entirely free (MIT). No financial difference at this revenue level. Licensing cost is not a differentiator.

*Hiring and ecosystem.* Two-person team with no plans to hire. Ecosystem breadth is less important; the developer can build what they need. Not a differentiating constraint.

*Licensing risk.* The brief explicitly calls out wanting to own the code with no future licensing concerns. This is a signal that pushes toward Godot (MIT, nonprofit governance) and away from Unity (where the 2023 runtime fee incident demonstrated real licensing risk). This constraint is stated as important by the team.

*Prototyping vs. shipping.* Twelve to eighteen months, self-funded. Iteration speed matters. Both Unity and Godot have strong hot-reload. Unity's scene workflow is very mature. Godot's scene system is also mature and arguably more ergonomic for composition-heavy 2D games.

**Recommendation:**

*Verdict: Godot.*

Reasons, each tied to a constraint:
- **Licensing risk (stated constraint):** Godot's MIT license and nonprofit governance directly address the team's stated priority of owning their code without future licensing uncertainty. Unity's track record on licensing changes is a real risk for a multi-year project.
- **2D tooling (genre constraint):** Godot's 2D engine is first-class — coordinate system, renderer, and physics are all built around 2D. For a hand-drawn sprite game, there is no overhead of working in a 3D-first system.
- **Team skills (team constraint):** The developer has one year of Godot experience — enough to be productive immediately. GDScript is fast to iterate with. The additional Unity familiarity is not lost; scene-based thinking transfers.
- **Budget (budget constraint):** Zero cost at any revenue level below what MIT restrictions would impose, which is none.

*Risks and caveats:* Switch certification is the main uncertainty. If Switch is a hard requirement (not "if successful"), validate Godot's current Switch export path before committing — a third-party porting house may be needed, which adds cost. If that cost is prohibitive, Unity becomes more competitive on this specific constraint. Godot's ecosystem for narrative tools (dialogue systems, cutscene editors) has improved but is smaller than Unity's; budget some time for evaluating or building tooling.

*What would change this:* If Switch is confirmed as a hard shipping target within the original budget, re-evaluate Unity's free tier against Godot's porting costs. If the developer's Godot experience were zero, the familiarity advantage disappears and the recommendation becomes closer.

This is a defensible recommendation. Every reason is tied to a constraint. The risks are named. The conditions under which the recommendation changes are explicit.

---

## Pitfalls

**1. Choosing the engine you already know without checking whether it fits.**
The most common mistake. Familiarity is a real constraint — it belongs in the framework — but it should not override hard eliminators like platform support or licensing risk. If you always recommend the engine you know best, you are not doing analysis; you are rationalizing a preference.

*Fix:* Run the seven-step framework explicitly. Write down the constraints before looking at options. If your familiar engine still wins after a genuine analysis, recommend it with confidence. If it loses, say so honestly and flag the migration cost.

**2. Treating engine choice as permanent and irreversible.**
Teams sometimes agonize over the decision because they believe it cannot be changed. This makes the decision harder than it needs to be and also encourages sunk-cost thinking later when the choice is clearly wrong.

*Fix:* Engine migrations happen. They are expensive and painful, but they are survivable. Treat the decision as "the best available answer given current information, which we will revisit at the prototype milestone." Early projects have the least sunk cost and the most flexibility.

**3. Evaluating engines on features you will not use.**
Unreal's Nanite and Lumen are impressive, but if your game is a 2D puzzle, those features are irrelevant. Evaluating an engine on features that do not apply to your project is a common way to reach the wrong conclusion.

*Fix:* List the specific technical systems your game actually needs and evaluate options against that list, not against a general feature matrix.

**4. Ignoring licensing and business terms until it is too late.**
Developers often pick an engine based purely on technical criteria and discover licensing implications at the funding or publishing stage. A publisher, platform holder, or enterprise client may have specific engine requirements or restrictions.

*Fix:* Read the current licensing terms of your final candidates before committing. Specifically: what are the royalty or fee structures? What happens if terms change after you have shipped? What are the source access rights? If you have a publisher in the picture, ask them early.

**5. Underestimating what "engine-less" actually means.**
"We will just use SDL and write what we need" sounds nimble. It sometimes is. But teams that go framework-first frequently spend the first six months building systems that an engine would have provided, and end up with a worse version of those systems than the engine would have shipped.

*Fix:* Be explicit about which systems the framework does not provide and estimate the build cost for each. Then compare that cost honestly against the engine overhead you are trying to avoid.

**6. Making the decision alone when it affects the whole team.**
The engine is the shared environment for everyone. A team lead who picks an engine the rest of the team cannot be productive in has created a bottleneck.

*Fix:* Include the team in the constraint analysis. Their skills and preferences are legitimate inputs. The decision-maker still decides, but informed by everyone's situation.

**7. Conflating "what the community is excited about" with "what fits this project."**
Engine communities are enthusiastic and sometimes tribal. Following community momentum into a tool that does not fit your brief is a mistake, however well-intentioned.

*Fix:* Separate the technical analysis from community sentiment. Community health matters (especially for ecosystem, plugins, and hiring) and belongs in the framework — but it is one factor, not the conclusion.

---

## Terms Used

- **Engine** — A comprehensive software framework providing integrated rendering, physics, audio, scene management, scripting, asset pipeline, editor, and build/deploy tooling for game development.
- **Framework** — A lower-level library that provides some game-development primitives (a rendering context, a game loop, input handling) without imposing a full architecture or providing all subsystems. You write the glue and fill the gaps.
- **MonoGame** — A .NET framework descended from Microsoft's XNA, providing sprite rendering, content pipeline, input, and audio. No scene graph or editor included.
- **libGDX** — A Java/Kotlin game framework with cross-platform support (desktop, Android, web via GWT), providing rendering, input, audio, and math utilities.
- **Bevy** — A Rust-based game engine/framework built around an ECS (Entity Component System) architecture. Free and open-source, actively developed, with API stability improving in recent versions.
- **SDL (Simple DirectMedia Layer)** — A C library providing window creation, OpenGL/Vulkan context setup, input, and basic 2D blitting. The lowest commonly-used level of hardware abstraction for games.
- **ECS (Entity Component System)** — An architectural pattern where game objects are entities (bare identifiers), components are data bags attached to entities, and systems are functions that process entities with specific component combinations. Prioritizes data layout and cache performance.
- **GDScript** — Godot's built-in scripting language, dynamically typed by default with optional static typing, syntactically similar to Python. Interpreted at runtime within the Godot engine.
- **Blueprint** — Unreal Engine's visual scripting system. Nodes represent functions, variables, and events; wires represent execution flow and data flow. Compiles to bytecode interpreted by Unreal's VM.
- **MIT License** — A permissive open-source license that allows use, modification, and distribution (including commercial) with no royalties and minimal restrictions. Godot is MIT licensed.
- **Revenue share** — A licensing model where the engine developer takes a percentage of gross revenue above a threshold. Unreal Engine uses this model.
- **Nanite** — Unreal Engine's virtualized geometry system that allows rendering of extremely high polygon counts by dynamically streaming and scaling mesh detail.
- **Lumen** — Unreal Engine's dynamic global illumination and reflection system, providing real-time indirect lighting without baked lightmaps.
- **Chaos** — Unreal Engine's in-house physics simulation system, replacing PhysX in recent Unreal versions.
- **MetaSounds** — Unreal Engine's node-based procedural audio system.
- **DOTS/ECS** — Unity's Data-Oriented Technology Stack, an opt-in high-performance ECS layer for Unity that is separate from the traditional MonoBehaviour/GameObject model.
- **URP / HDRP** — Unity's Universal Render Pipeline (cross-platform, performance-balanced) and High Definition Render Pipeline (high-fidelity PC and console). Both are Scriptable Render Pipelines that replaced the legacy built-in renderer.
- **GDExtension** — Godot's native extension system, allowing C++ (and other languages via bindings) to be loaded as plugins without modifying the engine source.
- **Porting house** — A third-party studio that specializes in adapting games to additional platforms, particularly consoles that require platform holder certification.
- **Soft constraint** — A factor that makes one option better or worse than another without eliminating it outright. Team familiarity is a soft constraint; it can be overcome with training time.
- **Hard constraint** — A factor that eliminates an option entirely. A platform target with no engine support is a hard constraint.
- **Licensing risk** — The risk that the terms under which you use a tool change in ways that harm your business after you have committed to the tool.
- **Sunk cost** — Investment (time, money, code) already spent on a decision. Should not influence future decisions, but often does in practice.

---

## Going Deeper

**Practice before the next rung:**

The best way to build fluency with this framework is to apply it to real and hypothetical briefs. Find three different project descriptions — a mobile idle game, a narrative RPG, a competitive multiplayer FPS — and work through all seven constraints for each. Write down the recommendation and the reasoning. Then swap briefs with a colleague or post the reasoning in a community and ask for counterarguments. A recommendation you cannot defend under questioning is not yet a defensible recommendation.

If you want to sharpen your engine-less intuition, spend a weekend building a small prototype in MonoGame, libGDX, or Bevy. Not to ship anything — to feel what it costs to do without the systems engines provide. You will never again underestimate the value of a working physics layer or asset pipeline.

For licensing and business term literacy, read the current terms for Unity Personal, Unity Pro, Unreal Engine, and the Godot Foundation's stated governance model. Prices and terms change; the habit of reading them does not.

Read postmortems. The Game Developers Conference Vault (vault.gdc.com) contains decades of developer postmortems where teams discuss what worked and what did not, including tool choices. The signal-to-noise ratio is high.

**Bridging to L10 — Engine Strategy at Staff Level:**

Everything in this lesson has been about a single project decision. L10 zooms out to the level of a studio or organization: How do you set engine strategy across multiple projects and multiple teams over multiple years? How do you manage engine upgrades and migrations at scale? How do you evaluate whether to invest in engine customization as a competitive moat? How do you make the case for engine decisions to non-technical stakeholders — producers, executives, investors — who have budget authority but not technical context?

The individual project recommendation you have practiced here is the atomic unit. At staff level, you are composing those atomic units into a coherent technology strategy, managing the organizational risk that comes from deep dependency on any single tool, and thinking about the team's technical capacity to maintain and evolve whatever foundation you choose. That is the conversation we will have in L10.
