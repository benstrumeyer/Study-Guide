# Game Programming Patterns — The Canonical Toolkit — Dictionary

Plain-English definitions for every term a learner meets across the 10-rung Game Programming Patterns ladder, based on Robert Nystrom's canonical work.

---

## A

**Abstract Syntax Tree (AST):** A tree representation of the structure of source code or expressions, where each node represents a construct. In game scripting, interpreting an AST is one step up from a raw string but slower than bytecode; the Bytecode pattern replaces AST interpretation with a flat instruction array executed by a virtual machine.

**Actor:** A game entity that can receive and execute Commands. In the Command pattern the actor (receiver) is decoupled from whatever issued the command (invoker), so the same command object can drive a player character or an AI unit without change.

**Anti-pattern:** A common solution that looks reasonable but consistently causes more problems than it solves. The blob/god class and the Singleton are the most prominent anti-patterns discussed in Nystrom's canon.

**Array-of-Structs (AoS):** A memory layout where each element is a struct containing all of an object's fields, laid out sequentially: `[{x,y,vel,sprite}, {x,y,vel,sprite}, ...]`. Easy to reason about per-object, but when a loop only touches one field it pulls in all the others, wasting cache lines. Contrast with Struct-of-Arrays.

**Asynchronous Dispatch:** Processing events or messages at a later time than they were posted, rather than immediately calling observers. The Event Queue pattern provides asynchronous dispatch; the Observer pattern is typically synchronous.

---

## B

**Behavior Tree:** A hierarchical data structure used in game AI to compose complex behaviors from simple nodes (sequences, selectors, leaf actions). Not one of Nystrom's core patterns but closely related to State Machines and often replaces pushdown automata in production AI.

**Blob / God Class:** An object that accumulates too many unrelated responsibilities over time, becoming a maintenance nightmare. The Component pattern is the primary antidote; splitting the blob into focused components restores single responsibility.

**Broad-Phase Collision:** The first, cheap pass in collision detection that quickly eliminates pairs of objects that cannot possibly be touching, typically using spatial data structures (grids, BVHs). Only candidate pairs from the broad phase are passed to the expensive narrow-phase test.

**BSP Tree (Binary Space Partition):** A spatial data structure that recursively splits space with hyperplanes. Common in static level geometry (Quake/id Tech engines) for both rendering visibility and collision; less suitable for frequently moving objects because rebuilding is expensive.

**Bounding-Volume Hierarchy (BVH):** A tree of nested bounding volumes (boxes, spheres) enclosing groups of objects. Allows fast rejection of large subtrees during collision or ray queries. BVHs work well for dynamic scenes and are standard in modern physics and ray-tracing engines.

**Bytecode:** A compact, flat sequence of numeric opcodes and operands that a virtual machine interprets at runtime. Defining behavior as bytecode (the Bytecode pattern) keeps untrusted or designer-authored logic sandboxed and makes it trivially serializable, hot-reloadable, and moddable without recompiling the engine.

---

## C

**Cache Hit:** When the CPU finds the data it needs already in a fast cache level (L1/L2/L3), avoiding a slow trip to main RAM. Cache hits are the goal of Data Locality-aware design.

**Cache Line:** The smallest unit the CPU fetches from RAM into cache, typically 64 bytes on modern hardware. If the data you process sequentially fits neatly into cache lines, performance is dramatically better than scattered pointer-chasing.

**Cache Miss:** When requested data is not in any cache level and must be fetched from main RAM, stalling the CPU for hundreds of cycles. Cache misses are one of the dominant real-world performance costs in modern games, and the Data Locality pattern exists to minimize them.

**Command:** An object that encapsulates a single action — its parameters and everything needed to execute or undo it. The Command pattern reifies "do this thing" as a first-class value so it can be stored, queued, transmitted, logged, or reversed.

**Command History / Undo Stack:** A list of executed Command objects kept in order. To undo, call `undo()` on commands in reverse; to redo, call `execute()` again. This gives games (and editors) free multi-level undo once the Command pattern is in place.

**Command Queue:** A buffer of Command objects waiting to be executed. Decouples the moment an action is requested (input, AI decision) from when it actually runs. Also enables deferred execution, networking (record commands, replay on remote), and replay systems.

**Component:** A self-contained, focused unit of behavior or data attached to an entity. A physics component handles physics; a render component handles drawing; they share no inheritance. The Component pattern replaces deep inheritance with composition, making entities flexible and domains independently evolvable.

**Component Communication:** How components on the same entity share information. Common strategies: direct references between components, a shared data bag on the entity, and message/event passing. Each trades simplicity against coupling.

**Composition over Inheritance:** The design principle that objects should be assembled from smaller, interchangeable pieces (composition) rather than built from rigid class hierarchies (inheritance). The Component pattern is the canonical game-dev embodiment of this principle.

**Concurrent State Machines (Orthogonal Regions):** Two or more independent FSMs running simultaneously on the same entity, each managing a different dimension of behavior (e.g., one for movement state, one for weapon state). Avoids the combinatorial state explosion that arises when you try to encode cross-cutting behavior in a single FSM.

**Contiguous Array:** A block of memory where elements sit one immediately after the other with no gaps or indirection. Traversing a contiguous array is cache-friendly because prefetching hardware can predict access patterns. The Data Locality pattern strongly prefers contiguous arrays over linked lists or pointer arrays.

---

## D

**Data-Driven Design:** Defining game content (enemy stats, weapon properties, level layouts, AI behaviors) as external data files rather than hard-coded class hierarchies or compiled logic. The Type Object, Flyweight, and Bytecode patterns all support data-driven approaches.

**Data Locality:** The principle that data accessed together should live close together in memory, maximizing cache hits. Nystrom's Data Locality pattern concretizes this: prefer contiguous arrays, split hot/cold data, and use Struct-of-Arrays layout for large homogeneous collections.

**Dead Reckoning:** Extrapolating an object's future position from its current position and velocity without a full physics tick. Relevant to networking and replay systems built on the Command pattern.

**Decoupling:** Reducing the degree to which two modules, classes, or systems depend on each other, so each can change independently. The Observer, Event Queue, and Service Locator patterns are all primarily decoupling tools.

**Deferred Execution:** Running a piece of logic at some future point rather than immediately. Event queues, command queues, and the Dirty Flag pattern all involve deferred execution.

**Delta Time (dt):** The elapsed real time since the last frame, typically measured in seconds. Multiplying velocities and animation rates by delta time makes their behavior frame-rate-independent: an object moves the same distance per second regardless of whether the game is running at 30 or 120 FPS.

**Design Pattern:** A named, reusable solution to a recurring software design problem in a given context. Coined by the Gang of Four (Gamma, Helm, Johnson, Vlissides). Nystrom's game-specific canon extends and adapts their patterns for real-time interactive software.

**Diamond Problem:** An ambiguity in multiple inheritance: if class C inherits from both A and B, and both inherit from a common base, which base's members does C get? C++ handles it with virtual inheritance; most modern languages avoid multiple inheritance altogether. The Component pattern sidesteps the diamond problem entirely by using composition.

**Dirty Flag (Dirty Bit):** A boolean marker on an object indicating that its cached derived value is stale and needs recomputation before next use. The Dirty Flag pattern avoids redundant expensive work (e.g., recalculating world-space transforms in a deep scene graph) by deferring recomputation until the result is actually needed.

**Double Buffer:** A technique where two buffers alternate roles: one is being read/displayed while the other is being written/updated, then they swap. Prevents visual tearing (reading partially-written render data) and avoids simulation artifacts (an object reading its own new state mid-frame). Ubiquitous in rendering and used in simulation whenever read-while-write consistency matters.

---

## E

**ECS (Entity-Component-System):** A game-architecture pattern where entities are just IDs, components are pure data bags grouped by type, and systems iterate over components to apply logic. ECS maximizes Data Locality (components of the same type are contiguous) and is the architectural destination that Component + Data Locality patterns point toward. Popularized by Unity DOTS and engines like Flecs.

**Entity:** In game programming, any discrete thing in the game world — a player, enemy, bullet, pickup. The Component pattern treats an entity as a container of components rather than a monolithic class.

**Entry Action:** Logic that runs once when entering a state, such as starting an animation or resetting a timer. Part of the State pattern's per-state lifecycle alongside the exit action and per-frame update.

**Event:** A notification that something happened. In the Observer pattern events are method calls; in the Event Queue pattern they are objects stored in a buffer for later dispatch. Events carry data describing what occurred.

**Event Queue:** A FIFO (or priority) buffer of event/message objects posted by producers and consumed by listeners at a later time. Decouples senders from receivers in both identity and time, supports batching, and avoids the synchronous re-entrancy hazards of the Observer pattern. One of Nystrom's core patterns.

**Execute/Undo Pair:** The two methods on a Command object: `execute()` performs the action; `undo()` reverses it, restoring prior state. Together they enable arbitrary undo/redo stacks.

**Exit Action:** Logic that runs once when leaving a state, such as stopping an animation or emitting a particle burst. Part of the State pattern's per-state lifecycle.

**Extrinsic State:** Data that varies per instance and cannot be shared — position, health, color. In the Flyweight pattern, extrinsic state is stored on each individual object or passed into shared methods at call time, while intrinsic state is stored once in the shared flyweight.

---

## F

**Finite State Machine (FSM):** A model of computation with a fixed set of states, a set of inputs/events, and defined transitions between states triggered by those inputs. In games, FSMs are used for character animation controllers, AI behavior, UI flow, and door/switch logic. Simple to implement and reason about, but can suffer state explosion as complexity grows.

**Fixed Timestep:** A game-loop strategy where the simulation always advances by a constant time step (e.g., 16.67 ms for 60 Hz physics) regardless of how long rendering took. Produces deterministic, reproducible physics. Often combined with a variable rendering loop and an accumulator to decouple update frequency from frame rate.

**Flyweight:** A pattern that shares one copy of expensive, immutable, per-type data (intrinsic state) across many instances, while each instance carries only its unique, per-instance data (extrinsic state). Saves memory when thousands of objects (trees, bullets, tiles) share the same sprite, mesh, or stats.

**Frame:** One complete iteration of the game loop — typically: read input, update simulation, render. The duration of a frame is roughly 1/FPS seconds.

**Frame Rate (FPS — Frames Per Second):** The number of frames the game loop completes per second. Frame rate is distinct from simulation tick rate when using a fixed timestep with a separate render pass.

**Frame-Rate Independence:** The property that game behavior (movement speed, animation rate, physics) produces the same observable result at any frame rate. Achieved by scaling all per-frame quantities by delta time.

---

## G

**Gang of Four (GoF):** The four authors — Erich Gamma, Richard Helm, Ralph Johnson, John Vlissides — of the 1994 book "Design Patterns: Elements of Reusable Object-Oriented Software," the foundational text for software design patterns. Nystrom's game patterns canon builds on GoF patterns and adds game-specific ones.

**Game Loop:** The central control structure of a real-time game: an infinite loop that reads input, updates the simulation, renders the frame, and repeats. The Game Loop pattern specifically addresses how to decouple simulation advancement from real wall-clock time so the game runs consistently across hardware.

**Guard (Transition Guard):** A condition that must be true for a state machine transition to fire. Guards let a single event trigger different transitions depending on context (e.g., "press jump" only transitions to JumpState if the character is grounded).

---

## H

**Hierarchical State Machine (HFSM):** An extension of FSMs where states can contain nested sub-states and a parent state defines shared default behavior. A sub-state that doesn't handle an event delegates it to its parent, eliminating repeated transition logic. Useful for complex character AI and animation controllers.

**Hot/Cold Data Splitting:** Separating the fields of an object that are accessed every frame (hot) from those accessed rarely (cold, e.g., name strings, debug info) into different memory regions. The hot region stays in cache during tight loops; the cold region is only paged in when needed. A practical application of the Data Locality pattern.

---

## I

**Indirection:** Accessing data or behavior through a pointer, reference, virtual dispatch, or lookup table rather than directly. Patterns like Observer, Service Locator, and Component all add indirection to enable flexibility; the cost is potential cache misses and harder-to-follow call stacks.

**Input Handling:** The stage of the game loop that reads player input (keyboard, gamepad, touch) and translates it into game actions. The Command pattern is often applied here, mapping physical inputs to Command objects rather than hardcoding behavior.

**Instruction Set:** The complete set of opcodes a virtual machine understands. Designing a minimal, safe instruction set is a core task when implementing the Bytecode pattern.

**Intrinsic State:** Data that is the same for every instance of a type and can therefore be shared — a mesh, a sprite sheet, a set of base stats. In the Flyweight pattern, intrinsic state lives in one shared object; instances hold only a reference to it.

**Invoker:** In the Command pattern, the object that decides when and to whom commands are dispatched — typically the input system, an AI controller, or a replay system. The invoker is decoupled from the receiver that actually carries out the command.

---

## K

**Key Rebinding:** Allowing players to reassign which physical key or button triggers which in-game action. Trivially implemented with the Command pattern: the mapping is just a table from input → Command object.

---

## L

**Lapsed Listener Problem:** A memory leak / crash in the Observer pattern where an observer is destroyed without unregistering from its subjects, leaving dangling references. Solved by careful unregistration in destructors, weak references, or an event bus that validates observers before calling them.

---

## M

**Message / Event Object:** A value type (struct or class) representing a notification or request, carrying relevant data (event type, source, payload). The Event Queue pattern stores these objects in a buffer; the Command pattern makes actions into similar objects.

**MonoBehaviour:** Unity's base class for component scripts attached to GameObjects. MonoBehaviour is the real-world embodiment of the Component pattern: each MonoBehaviour is an independent component, and `Update()` is Unity's built-in Update Method hook.

**Multiple Inheritance:** A class system feature allowing a class to inherit from more than one parent. Creates the diamond problem and tight coupling; the Component pattern avoids it by using composition instead.

---

## N

**Narrow-Phase Collision:** The second, expensive pass in collision detection that computes the exact contact geometry between a pair of objects identified as candidates by the broad phase. Examples: GJK, SAT, mesh-vs-mesh tests.

**Nystrom, Robert:** The author of "Game Programming Patterns" (gameprogrammingpatterns.com), the canonical text this study series is based on. Nystrom's position is that patterns are useful vocabulary and tools, not prescriptive rules — use the simplest solution that solves the problem, and reach for a pattern only when the simpler approach fails.

---

## O

**Object Pool:** A pattern that pre-allocates a fixed collection of reusable objects and recycles them rather than allocating/freeing on demand. Eliminates runtime allocation cost and fragmentation, critical for frequently spawned objects like bullets, particles, and enemies.

**Observer:** An object that registers interest in a subject and is notified when the subject changes or an event occurs. In the Observer pattern, subjects maintain a list of observers and call a method on each when relevant events happen.

**Observer Pattern:** Defines a one-to-many notification relationship where a subject automatically notifies all registered observers of state changes. Decouples the thing that generates events from the things that respond to them — subjects don't need to know who is listening.

**Opcode:** A numeric code in a bytecode instruction set that identifies which operation to perform. The VM's main loop reads opcodes and dispatches to the appropriate handler.

**Over-Engineering:** Applying patterns, abstractions, or complexity that the problem does not warrant. Nystrom explicitly warns against this: every pattern has a cost (indirection, extra code, harder debugging), and the cost should only be paid when the benefit is real.

---

## P

**Pattern:** See "Design Pattern." In Nystrom's framing, a pattern has four parts: the problem it solves, the mechanism (how it solves it), when to use it, and its cost/tradeoffs.

**Pointer-Chasing:** Following a chain of pointers through memory to access data, each jump potentially causing a cache miss. Linked lists, trees of heap-allocated objects, and virtual dispatch all involve pointer-chasing. The Data Locality pattern works to replace pointer-chasing with contiguous array access wherever possible.

**Processor Speed (CPU Speed):** Raw execution throughput of the CPU. Naively coupling game simulation to processor speed (i.e., "do one tick per loop iteration with no timing") causes games to run faster on faster hardware. The Game Loop pattern decouples them.

**Prototype Pattern:** An object that can clone itself to produce new instances. In Nystrom's game context, a prototype object serves as the template for a "breed" of entity — spawning a new enemy means cloning the prototype and customizing it. Closely related to the Type Object pattern.

**Publish-Subscribe (Pub/Sub):** An alternative framing of the Observer/Event system: publishers emit events to named channels; subscribers register for channels without knowing who publishes. Decouples identity (who) as well as timing (when) compared to direct observer registration.

**Pushdown Automaton:** A state machine augmented with a stack. Instead of transitioning to a new state and forgetting the old one, you push the new state onto the stack and can pop back to resume the previous state. Useful for modal UI (pause menu over gameplay) and hierarchical AI (interrupting patrol to investigate a sound, then resuming).

---

## Q

**Quadtree:** A spatial data structure that recursively subdivides 2D space into four quadrants, stopping when each region contains few enough objects. Enables O(log n) broad-phase queries instead of O(n²) brute force. The 3D equivalent is an octree.

---

## R

**Receiver:** In the Command pattern, the object that actually carries out the action encoded by the command. The receiver is decoupled from the invoker.

**Re-entrancy Hazard:** A bug that occurs when an event notification triggers another notification before the first completes, potentially corrupting the observer list or causing infinite recursion. A risk with synchronous Observer dispatch; Event Queue's buffered dispatch sidesteps it.

**Render-Update Separation:** The practice of keeping the game simulation update (physics, AI, game logic) logically separate from the render pass (drawing the world). The Game Loop pattern enforces this; it allows updating at a different rate than rendering (e.g., fixed 60 Hz physics, uncapped rendering).

**Replay System:** A feature that records player Commands and plays them back to reproduce a session exactly. Cheap to implement once the Command pattern is in place; requires that all randomness is seeded deterministically.

---

## S

**Sandboxed VM:** A virtual machine that executes bytecode in a controlled environment where it cannot access arbitrary memory or call arbitrary native functions. This is the safety argument for the Bytecode pattern: untrusted mod/designer scripts cannot crash the engine.

**Scripting Language:** A high-level language (Lua, Python, GDScript) embedded in a game engine to let designers write logic without recompiling. Sits on the spectrum between data tables and compiled bytecode; the Bytecode pattern is a lower-level alternative when scripting overhead or sandboxing constraints matter.

**Service Locator:** A pattern that provides a global registry of services (audio, logging, rendering) accessible from anywhere in the codebase without coupling callers to concrete implementations. Avoids the Singleton trap by allowing the registered implementation to be swapped (e.g., a null service for testing).

**Singleton:** A pattern that ensures a class has exactly one instance and provides a global access point. Convenient but harmful at scale: it introduces hidden global state, makes testing hard, and couples all code that uses it to a concrete type. Nystrom treats Singleton as an anti-pattern to avoid or replace with Service Locator.

**Spatial Partition:** A pattern that organizes objects by position into a data structure (grid, quadtree, BVH) to accelerate proximity queries, reducing collision detection from O(n²) to roughly O(n log n) or better.

**Spiral of Death:** A failure mode in the game loop where a slow frame causes the simulation to fall behind, requiring more updates to catch up, which makes the next frame slower still, causing runaway slowdown. Fixed by capping the maximum number of catch-up ticks per frame.

**Stack-Based VM:** A virtual machine that operates on an operand stack rather than named registers. Instructions push values onto the stack and pop arguments off it. Simple to implement and generate code for; most bytecode interpreters in games (and in JVM/CLR) use this model.

**State:** A distinct mode or configuration of a system in which it behaves differently from other modes. In a finite state machine, only one state (or one per orthogonal region) is active at a time.

**State Machine:** See "Finite State Machine." The broader term covers FSMs, HFSMs, pushdown automata, and behavior trees.

**State Object:** An object encapsulating all behavior for one FSM state (entry, exit, update, transitions). The object-based implementation of the State pattern, as opposed to an enum-and-switch implementation. Enables polymorphism and eliminates giant switch statements.

**State Pattern:** Allows an object to alter its behavior when its internal state changes, by delegating behavior to a state object. The object appears to change its class. In games, used to implement character controllers, AI, animation state, UI modes.

**State Stack:** The data structure used by a pushdown automaton to track nested states. Push to enter a new state; pop to resume the previous one.

**State Transition:** A change from one FSM state to another, triggered by an event or guard condition. Transitions may trigger exit actions on the old state and entry actions on the new state.

**Struct-of-Arrays (SoA):** A memory layout where each field of an object type gets its own contiguous array: `[x,x,x,...], [y,y,y,...], [vel,vel,vel,...]`. When a system loop only needs positions, it reads only the position array — maximally cache-friendly. The preferred layout for ECS components and Data Locality-aware systems. Contrast with Array-of-Structs.

**Subject:** In the Observer pattern, the object that others observe. It maintains a list of observers and notifies them when relevant events occur.

**Subclass Sandbox:** A pattern where an abstract base class provides a rich, protected set of operations (play sound, apply damage, spawn particle) so that concrete subclasses can author behavior by mixing these primitives without touching engine internals. Keeps content-authoring subclasses isolated from the rest of the codebase.

**Superstate:** In a hierarchical state machine, a parent state whose behavior is inherited by all nested child states. If a child state doesn't handle an event, it bubbles up to the superstate's handler.

---

## T

**Tick:** One execution of the game loop's update step. At 60 Hz, one tick occurs roughly every 16.67 ms. Sometimes used interchangeably with "frame," but distinct when update rate differs from render rate.

**Transform Hierarchy:** A tree of scene-graph nodes where each node's world-space transform is derived from its parent's transform multiplied by its local transform. Recomputing all world transforms is expensive; the Dirty Flag pattern defers this work until a transform's world value is actually needed.

**Transition:** See "State Transition."

**Type Object:** A pattern that creates a new kind of "type" by defining a separate object (the type) that holds per-breed data, while instances hold per-instance data and a reference to their type object. Replaces subclasses with data, enabling designers to define new breeds (enemy types, weapon classes) in data files without writing code.

---

## U

**Uniform Grid:** The simplest spatial partition: divide the world into a regular grid of cells; each cell stores the objects whose position falls within it. O(1) insert/remove and fast neighbor queries, but memory-inefficient when objects cluster unevenly. Best for homogeneously distributed, similarly-sized objects.

**Update Method:** A pattern where each active game object exposes an `update(dt)` method called once per frame by the game loop. Simulates many independent objects by giving each the illusion of a separate "brain" running each frame.

**Update List:** The collection (array, linked list) of active game objects that the game loop iterates to call `update()`. Managing this list carefully — handling additions and removals mid-iteration — is a key implementation concern for the Update Method pattern.

---

## V

**Variable Timestep:** A game-loop strategy where each update step advances the simulation by however much real time actually elapsed since the last frame. Simple but causes non-deterministic physics and can create instability at very large or very small dt values.

**Virtual Dispatch:** In object-oriented languages, calling a method through a pointer to a base type that resolves at runtime to the correct overridden implementation. Enables the State and Command patterns but introduces an indirect call (cache miss on the vtable) per call.

**Virtual Machine (VM):** A software interpreter that executes a custom instruction set (bytecode). The Bytecode pattern specifies building a simple, game-specific VM to execute designer-authored behavior safely and efficiently.

**VSync (Vertical Synchronization):** A display setting that locks the GPU's frame presentation rate to the monitor's refresh rate, preventing screen tearing. With VSync on, the game loop's render pass blocks until the display is ready, providing a natural frame-rate governor.

---

## W

**World Transform:** The transform of a scene-graph node expressed in global (world) space, computed by accumulating all ancestor transforms. Expensive to recompute; the Dirty Flag pattern avoids recomputing it unless the node's local transform has actually changed.

---

*All patterns in this dictionary are drawn from Robert Nystrom's "Game Programming Patterns" (gameprogrammingpatterns.com), which is freely available online. GoF refers to the Gang of Four's "Design Patterns" (1994). ECS and modern engine practice references reflect mainstream usage as of 2025.*
