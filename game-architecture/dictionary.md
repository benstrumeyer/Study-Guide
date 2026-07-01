# Game Architecture — ECS, Scene Graphs, and Game State — Dictionary

Plain-English definitions for every term you will meet across the ten rungs of the Game Architecture study guide, ordered alphabetically.

---

**Abstraction** — Hiding implementation details behind a clean interface so the caller only needs to know *what* something does, not *how*. Good abstraction makes modules easier to swap, test, and understand independently.

**Accumulator (fixed timestep)** — A variable that collects leftover real time between frames. The fixed-update loop consumes it in fixed-size chunks (e.g., 16.67 ms), runs as many simulation ticks as it can afford, then carries the remainder into the next frame. This decouples simulation stability from render rate.

**Actor** — A generic term for any independently behaving game object: character, projectile, trigger volume. Unreal Engine formalizes this as its base class `AActor`; other engines use "entity" or "game object" for the same concept.

**Application state** — The top-level mode the program is in: title screen, main menu, gameplay, pause, credits. Distinguished from *game state*, which describes the logical contents of the world *within* a running session.

**Archetype (ECS)** — A specific combination of component types shared by a group of entities. Many ECS implementations store all entities that have the same component set together in contiguous memory, enabling tight, branch-free iteration over homogeneous data.

**Array-of-Structs (AoS)** — A memory layout where each record is a struct containing all its fields: `[{x, y, vx, vy}, {x, y, vx, vy}, …]`. Intuitive to write, but when a loop only needs one field (e.g., `x`), it pulls unused fields into cache lines, wasting bandwidth.

**Authority (networking)** — Which machine owns the canonical version of a piece of game state. An authoritative server validates input and runs the definitive simulation; clients predict locally and reconcile with server corrections. Architecture choice (ECS vs. OO) affects how easily state can be snapshotted and sent.

**Backward compatibility (save systems)** — The ability to load a save file written by an older version of the game without corruption or crashes. Requires versioning the save schema and writing migration logic to fill gaps.

**Base class** — The parent in an inheritance relationship, defining shared data and virtual methods that subclasses can override. A common base class (e.g., `Entity`) gives the game loop a single type to iterate.

**Behavior tree** — A hierarchical structure of nodes — composites (Sequence, Selector), decorators, and leaf actions — used to drive AI decision-making. More scalable and readable than flat FSMs for complex characters; widely used in Unreal Engine's AI framework and custom implementations alike.

**Boolean-flag soup** — An anti-pattern where behavior is controlled by an ever-growing set of booleans (`isJumping`, `isFalling`, `isStunned`, `isAttacking`…). Combinations of flags create untested implicit states that are hard to reason about; an explicit FSM is the remedy.

**Build/iteration speed** — How quickly a developer can make a change and see its effect. A practical tradeoff: architectures with complex tooling (code generation, baking pipelines) can hurt iteration time even when they improve runtime performance.

**Cache line** — The smallest unit the CPU fetches from RAM in one operation — typically 64 bytes on modern hardware. If data accessed by a loop is scattered in memory, each access risks pulling in a cache line with little useful content.

**Cache locality** — The degree to which data that is accessed together lives close together in memory. High locality means more useful data arrives per cache line, reducing stall time. Central goal of data-oriented design.

**Cache miss** — A stall that occurs when the CPU needs data not in its cache and must wait for RAM (~100–300 cycles on modern hardware). The primary bottleneck that data-oriented design and struct-of-arrays layouts address.

**Class** — A blueprint that defines the fields (data) and methods (behavior) shared by all objects of that type. Instantiating a class produces an *instance* (object) with its own copy of the data.

**Code duplication** — Copying logic into multiple places because the inheritance hierarchy cannot share it cleanly. A common symptom that composition would serve better; duplicated code is a maintenance liability when the logic needs to change.

**Component** — A self-contained unit of data and/or behavior attached to an entity or game object. Components are reusable across entity types without inheritance. Examples: `Transform`, `Rigidbody`, `Health`, `AudioSource`.

**Component communication** — How components on the same entity share information. Common approaches: direct sibling lookups (`GetComponent<Health>()`), events/signals, a shared context object on the entity, or a blackboard. Direct lookups are convenient but create coupling between components.

**Component pool** — A contiguous memory block holding all components of one type across all entities. Systems iterate pools rather than heterogeneous object lists, enabling sequential, cache-friendly access.

**Composition** — Building complex behavior by assembling independent pieces (components, delegates, strategy objects) rather than inheriting from a parent class. The principle "favor composition over inheritance" recommends this approach when the relationship is a *capability*, not an *identity*.

**Conway's Law** — The observation (Melvin Conway, 1967) that software systems tend to mirror the communication structure of the teams that build them. In game architecture: a team siloed into rendering, gameplay, and UI will naturally produce a codebase with the same three-way split — worth exploiting intentionally.

**Coupling** — The degree to which one piece of code depends on another. Tight coupling (concrete types, direct references) makes change expensive. Loose coupling (interfaces, events) lets systems evolve independently.

**Data-driven design** — An approach where content — item stats, level layouts, dialogue, enemy parameters — lives in external data files rather than in source code. Designers iterate without programmer involvement; the engine or game reads and interprets the data at runtime.

**Data locality** — Synonym for *cache locality* in the context of data-oriented design. Keeping data that is processed together in adjacent memory addresses.

**Data-oriented design (DoD)** — A programming philosophy that starts from memory layout and data flow through the CPU rather than from object abstractions. Produces struct-of-arrays layouts, component pools, and bulk iteration patterns that dramatically reduce cache misses for large-scale simulations.

**Decoupling** — Reducing dependencies between modules so each can change independently. Achieved via interfaces, events, message queues, or dependency injection.

**Delta time (dt)** — The elapsed real time since the previous frame, typically in seconds. Multiplying movement by delta time makes it frame-rate independent: an object covers the same distance per second at 30 fps or 144 fps.

**Dependency** — A relationship where one module requires another to function. Explicit, one-directional dependencies are manageable; hidden or circular ones are architectural debt.

**Designer-friendly assembly** — An architecture (typically entity-component with an editor) where non-programmers configure game objects by choosing and tuning components visually, without touching code.

**Determinism** — The property that the same initial state plus the same input sequence always produces the same output. Required for replays, lockstep networking, and reproducible bugs. Floating-point ordering differences across platforms are a common source of non-determinism.

**Diamond problem** — An ambiguity in multiple inheritance where two parent classes both inherit from the same grandparent, leaving the child with two copies of the grandparent's state. A classic motivator for preferring composition over deep inheritance.

**Draw / Render method** — The method responsible for producing visible output from an object's current state, called once per frame after `update()`. Should be read-only relative to game state; writing game logic inside `draw()` is a common beginner mistake.

**ECS (Entity-Component-System)** — An architectural pattern in which entities are plain numeric IDs, components are pure data structs stored in typed pools, and systems are functions that query and operate on matching component sets. Separates data from logic cleanly and enables cache-friendly, parallelizable bulk processing.

**Encapsulation** — Bundling related data and behavior into one unit and hiding internal details behind a public interface. Prevents external code from depending on implementation specifics, reducing unintended coupling.

**EnTT** — A fast, header-only C++17 ECS library popular in indie game development. Known for clean API design, compile-time type safety, and strong performance without requiring external code generation or build steps.

**Entity** — In general use, any distinct object in the game world (character, enemy, pickup, trigger). In full ECS specifically, an entity is *only* a numeric ID; it carries no data or logic — those live exclusively in components and systems.

**Entity-component model (EC)** — The pattern used by engines like Unity (GameObject + MonoBehaviour) and Godot (Node + script). A named container holds attached components/scripts that provide behavior. Unlike pure ECS, components typically contain both data *and* logic, and there are no separate system functions.

**Event** — A notification that something happened (player died, door opened, collision occurred). Events decouple the sender from the receiver: the sender emits without knowing who, if anyone, is listening.

**Event bus / Message bus** — A central registry that manages subscriptions and dispatches named events to all registered listeners. Decouples producers from consumers globally, but can become a debugging challenge if every interaction goes through it.

**Event queue / Deferred event** — Events stored and dispatched later — typically at a defined point in the frame — rather than immediately when raised. Prevents re-entrant callback bugs and makes processing order predictable.

**Event spaghetti** — The debugging nightmare that emerges when too much logic is wired through events: tracing why something happened requires following a web of subscriptions spread across many files.

**Externalizing content** — Moving data out of source code into standalone files (JSON, XML, CSV, scriptable objects) that can be edited and reloaded without recompilation.

**Finite State Machine (FSM)** — A model with a finite set of states, transitions between states triggered by events or conditions, and optional entry/update/exit actions per state. The machine is always in exactly one state. Used for AI behavior, character controllers, UI flows, and more.

**Fixed timestep** — A loop strategy where the simulation always advances by the same time increment (e.g., 16.67 ms). Produces deterministic, stable physics at the cost of needing an accumulator to decouple it from the render rate.

**flecs** — A high-performance ECS library written in C with a rich C++ API. Notable for its expressive query language, relationship/hierarchy support, and pipeline scheduling. Used in production games and simulations requiring fine-grained control over system ordering.

**Frame** — One complete iteration of the game loop: read input, update state, render output. A game at 60 fps executes 60 frames per second.

**Frame rate independence** — The property that game logic produces the same result regardless of how fast frames are rendered. Achieved by scaling all time-dependent values by delta time.

**Game loop** — The central infinite loop that drives a real-time game. Each iteration processes input, advances simulation, and produces a rendered frame. Everything in a real-time game depends on this loop running continuously.

**Game state** — The complete description of the game world at a moment in time: positions, health, inventory, scores, AI states. The game loop continuously reads and updates it.

**GameObject** — Unity's term for the container entity in its entity-component model. A GameObject is a named scene node with no behavior by itself; all logic comes from MonoBehaviour components attached to it.

**God class / God object** — An anti-pattern where a single class accumulates responsibilities that should belong to many smaller classes. The god class knows too much and does too much, making it fragile, hard to test, and a merge-conflict magnet.

**Guard (FSM transition)** — A condition that must be true for a transition to fire. Guards prevent invalid state changes (e.g., "can only enter Jump if grounded and not stunned").

**Has-a relationship** — Composition: one object holds a reference to another to use its capabilities. Preferred over "is-a" (inheritance) when the relationship is a *capability* rather than a fundamental identity.

**Heterogeneous list** — A collection holding objects of different types, typically accessed through a shared base type or interface. Early OO game code often uses one heterogeneous list for all game objects, iterating with virtual dispatch.

**Hierarchical State Machine (HSM)** — An FSM where states can contain nested sub-states. A parent state defines shared transitions and behavior; child states refine or override it. Reduces the combinatorial explosion of transitions in flat FSMs with many similar states.

**Hot-reload** — Updating data files (or scripts) while the game is running without restarting. Dramatically accelerates content iteration. Requires change-detection and logic to apply new data to already-running state safely.

**Immediate event** — An event dispatched synchronously the moment it is raised: all listener callbacks execute before control returns to the caller. Simple but can cause re-entrant bugs if a listener triggers the same event.

**Incremental migration** — Moving an existing codebase to a new architecture one piece at a time rather than rewriting everything at once. Keeps the game shippable throughout and reduces risk.

**Inheritance** — A mechanism where a class derives from a parent, automatically acquiring its fields and methods. Enables code reuse but creates a rigid compile-time coupling between parent and child that composition avoids.

**Inheritance hierarchy** — A tree of classes linked by parent-child inheritance. Deep hierarchies become brittle: a change to an ancestor can break every descendant, and adding a new combination of behaviors often requires a new leaf class.

**Input-update-render order** — The canonical frame phase sequence: (1) collect input events, (2) update game state, (3) render. Processing them in order ensures each frame reflects the latest player intent and avoids rendering stale data.

**Instance** — A single concrete object created from a class. Many instances can exist simultaneously, each holding its own data, while sharing the class's method definitions.

**Interface** — A contract specifying methods a class must implement, with no implementation provided. Code that depends on an interface rather than a concrete class can work with any conforming type, enabling loose coupling and testability.

**Is-a relationship** — Inheritance: a Dog *is* an Animal. Valid when the child genuinely shares the parent's full identity. Misapplied when the relationship is really a capability ("can fly"), which composition handles better.

**Job system** — A scheduler that distributes discrete units of work (jobs) across CPU threads or cores. ECS systems operating on independent component pools are natural candidates for parallelization via a job system.

**JSON (JavaScript Object Notation)** — A lightweight, human-readable text format widely used to store game data (item definitions, save files, level configs). Easy to hand-edit and parse in any language; less efficient than binary formats for very large payloads.

**Lag compensation** — A server-side networking technique that rewinds authoritative game state to the moment a client fired a weapon, judging hits against that rewound state rather than the current state. Fairness tool for games with significant latency.

**Local space** — The coordinate system relative to an object's own origin, before any parent transform is applied. A `localPosition` of (1, 0, 0) means one unit to the right of the parent regardless of where the parent sits in the world.

**Matrix concatenation** — Multiplying transformation matrices together to combine their effects into one. A child's world-space transform is computed by concatenating its local matrix with each ancestor's matrix up the scene graph.

**Mixin** — A class or module designed to be "mixed into" another to add a specific capability without forming a deep hierarchy. C# interfaces with default implementations, Rust traits, and Python multiple inheritance serve a similar purpose.

**Module boundary** — The interface between two subsystems where they expose API surface and hide internals. Clear boundaries enforce unidirectional dependencies and prevent implementation details of one module from leaking into another.

**MonoBehaviour** — Unity's base class for component scripts. A C# class that extends MonoBehaviour can be attached to a GameObject; Unity's runtime calls its lifecycle methods (`Awake`, `Start`, `Update`, `OnDestroy`, etc.) at the appropriate points in the frame.

**Monotonic time** — A clock that only ever increases (unlike wall clock time, which can jump backward for daylight saving or NTP corrections). Game loops use monotonic clocks to compute delta time reliably.

**Networking / Replication** — Infrastructure for synchronizing game state across machines. Architecture affects how tractable this is: ECS with explicit data pools makes state snapshotting and delta-encoding straightforward; deeply encapsulated OO objects with hidden state are harder to serialize and send over the wire.

**Observer pattern** — A design pattern where a subject maintains a list of observers and notifies all of them when its state changes. The conceptual foundation of every event/signal system in game engines.

**Over-engineering** — Adding complexity, abstraction, or generality beyond what the problem at hand requires. Common when developers adopt ECS or elaborate patterns before simpler designs have proven insufficient.

**Parallelism (ECS systems)** — Because ECS systems operate on separate component pools, systems that read/write disjoint component sets can run concurrently on multiple CPU cores. Requires a dependency graph or scheduling pass to prevent data races.

**Parent-child relationship (scene graph)** — A hierarchical link where a child's transform is defined relative to its parent's. Moving the parent automatically moves all descendants. Used to attach swords to hands, wheels to car bodies, UI panels to their parents, etc.

**Persistence** — Saving data so it survives beyond a game session (to disk, cloud, etc.). The save system must decide what to persist (progress, choices, positions) versus what to re-derive on load (cached lookups, generated geometry).

**Polymorphism** — The ability for different object types to respond to the same method call in type-specific ways. In OO game code, calling `update()` on a list of `Entity*` invokes each subclass's override via virtual dispatch.

**Prefab** — A saved, reusable template for a game object or hierarchy of objects. Instantiating a prefab stamps out a pre-configured entity with all components and children already set up. Called PackedScene in Godot; a core productivity tool in Unity.

**Publish/Subscribe (pub-sub)** — A messaging pattern where publishers emit named events and subscribers declare interest by type, with no direct reference between them. An event bus implements pub-sub.

**Pushdown automaton / State stack** — A state machine that uses a stack instead of a single current state. Pushing a new state (e.g., Pause) suspends the previous one (Gameplay) without destroying it; popping returns to the previous state. Models "overlay" flows naturally.

**Query (ECS)** — A declaration of which component types a system needs. The ECS runtime resolves the query to the set of archetypes (and their entities) that match, handing the system an iterator over exactly the data it needs.

**Quaternion** — A four-component mathematical object that represents 3D rotation without gimbal lock. Game engines store orientations as quaternions internally; editors typically expose Euler angles for human readability, converting under the hood.

**Replay / Deterministic replay** — Recording the initial game seed and all player inputs so the session can be played back identically. Requires deterministic simulation. Used for spectating, bug reproduction, and inputs-based netcode (e.g., GGPO).

**Resume-driven development** — Choosing a technology or architecture because it is fashionable or looks impressive on a resume rather than because it solves the actual problem. A form of over-engineering that trades team velocity for perceived sophistication.

**Rigid taxonomy** — A class hierarchy that assumes every game object fits neatly into predefined categories. Real game design breaks these assumptions ("a FlyingFish is both a Fish and a Bird"), exposing the limits of inheritance-based modeling.

**Save migration** — Code that transforms save data from an old schema into the current one when loading a file produced by a previous game version. Essential for live games that evolve their data format after launch.

**Scene** — A discrete collection of game objects, their configuration, and their relationships — typically corresponding to one level, environment, or menu. Loaded and unloaded as the player progresses.

**Scene graph** — A hierarchical (tree) data structure representing all objects in a scene and their spatial parent-child relationships. The root represents the world; each node's transform is expressed relative to its parent. Godot's node tree and Unity's Transform hierarchy are scene graphs.

**Schema versioning** — Tagging save files or data files with a version number so the loader knows which migration path to follow when the format has changed.

**Scriptable Object** — Unity's asset type for storing pure data in the project as an asset file. Used for item definitions, enemy stats, shared configuration — a designer-friendly form of data-driven design that avoids hardcoding values in MonoBehaviours.

**Seam (data and behavior)** — The conceptual line between what an object *knows* (data/state) and what it *does* (behavior/logic). OO often merges them in one class. ECS draws a sharp seam: data lives in components, logic lives in systems. Where you draw this seam is one of the most consequential architectural choices.

**Separation of concerns** — Organizing code so each module has one clear responsibility and does not mix unrelated ones. A module that handles physics simulation should not also handle rendering, audio, or UI.

**Serialization / Deserialization** — Converting an in-memory object graph to a storable or transmittable format (JSON, binary, etc.) and back. The foundation of save systems, network replication, and level streaming.

**Signals (Godot)** — Godot's built-in observer/pub-sub mechanism. A node declares the signals it can emit; other nodes connect callbacks to those signals. Analogous to C# `event` delegates or the observer pattern, but integrated into the engine's inspector and scene system.

**Single-responsibility principle (SRP)** — Each class or module should have exactly one reason to change — one primary job. A guiding heuristic against god classes and mixed-concern designs.

**Snapshot** — A complete capture of game state at a specific point in time. Used in save systems (persist the snapshot to disk), networking (send the snapshot to a joining client), and replay systems (record and play back snapshots).

**State (FSM)** — One of the discrete modes a finite state machine can occupy at any given time (Idle, Running, Jumping, Dead). The machine is always in exactly one state; transitions move it between them.

**State pattern** — A design pattern that represents each FSM state as its own class with `enter()`, `update()`, and `exit()` methods. The context object delegates to whichever state object is current, replacing large `switch` statements with polymorphic dispatch.

**State stack** — See *Pushdown automaton*.

**Struct-of-Arrays (SoA)** — A memory layout where each field of a record type gets its own contiguous array: `{xs: [x0, x1, …], ys: [y0, y1, …], vxs: [vx0, vx1, …]}`. A loop over velocities touches only the `vx` and `vy` arrays, maximizing useful data per cache line.

**System (ECS)** — A function or class that queries for entities matching a component signature and operates on the resulting data. Systems contain all game logic; components contain no logic. Keeping systems stateless (beyond what they read from components) enables safe parallelism.

**Technical debt** — The future cost incurred by shortcuts, suboptimal design, or intentional deferral taken now for speed. Not inherently wrong — shipping on time has real value — but it must be acknowledged and managed deliberately rather than accumulated invisibly.

**Tick** — Often synonymous with *update* or *frame*. In fixed-timestep contexts, a tick is one execution of the fixed-step simulation loop. Physics might tick at 60 Hz while the game renders at 120 fps, with the render seeing interpolated state between ticks.

**Tight coupling** — When two modules depend directly on each other's concrete implementations, so that changing one requires changing the other. The opposite of decoupled design; makes testing and refactoring expensive.

**Transform** — The combination of position, rotation, and scale that locates an object in space. In scene graphs, every node carries a local transform; the world transform is computed by composing local transforms up the hierarchy.

**Transform composition** — Combining a chain of parent transforms — by matrix multiplication or equivalent quaternion/vector math — to compute an object's final position and orientation in world space.

**Transition (FSM)** — A directed edge from one state to another, triggered when a defined event occurs and all guard conditions are satisfied. Clean transitions are explicit and tested; implicit transitions buried in `update()` logic are a maintenance problem.

**Tree traversal** — Walking all nodes in a scene graph (typically depth-first) to apply an operation: updating world transforms, testing visibility against a frustum, gathering render commands, or propagating events.

**Unity DOTS / Entities** — Unity's Data-Oriented Technology Stack, centered on its ECS package (`Unity.Entities`), the `Unity.Jobs` job system, and the Burst compiler (which compiles IL to optimized native code). Provides true ECS semantics and multi-threaded scheduling within the Unity ecosystem, at the cost of a steeper learning curve than classic GameObjects.

**Update method** — The per-frame function called on game objects or systems to advance simulation: move characters, resolve AI decisions, tick timers, process input. Separated from the render method so that logic and output remain independent.

**Variable timestep** — A loop strategy where each update receives the actual elapsed real time since the last frame as its delta. Simple to implement; requires care when delta spikes (e.g., breakpointing the debugger) to avoid objects teleporting through walls.

**Virtual method** — A method declared in a base class that derived classes can override. The runtime dispatches the call to the correct override via a vtable lookup. The overhead is negligible for small counts; for tens of thousands of objects it can become significant compared to direct function calls in ECS.

**World space** — The global coordinate system shared by all objects in the scene. An object's world-space position is its position after all ancestor transforms in the scene graph have been applied.
