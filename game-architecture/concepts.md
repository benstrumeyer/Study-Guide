# Game Architecture — ECS, Scene Graphs, and Game State
## The CONCEPTS Ladder

This ladder maps the terrain from zero to mastery in game architecture. Each rung names an idea cluster, pairs it with a proof artifact (the "handle") that demonstrates real understanding, and points to the matching lesson. The rungs are ordered by dependency: concepts at rung N assume fluency with rungs 1 through N-1. You cannot skip rungs — the later ones will feel like vocabulary you don't have.

---

## Rung 1 · [Beginner] The Heartbeat: Game Loop, Update, and Render

**Concept cluster:** game loop, update/render split, frame, tick, delta time, fixed vs variable timestep, input-update-render order, frame rate independence, the 'everything in one file' starting point

The game loop is the most fundamental construct in interactive software. Unlike a web server that sleeps between requests, a game loop runs continuously — reading input, updating the world's state, and drawing the result, dozens or hundreds of times per second. The canonical order is always input → update → render: you sample what the player did, apply it to the world, then paint the result. Delta time — the elapsed seconds since the last frame — is what makes this loop honest: multiplying velocities by delta time means an object travels the same distance per second whether the CPU is fast or slow.

Fixed-timestep loops decouple physics/logic from rendering: update runs at a stable rate (e.g., 60 Hz) regardless of frame rate, while rendering interpolates in between. Variable-timestep loops are simpler but can produce inconsistent or even explosive behavior in physics. Most games of any complexity eventually want a fixed update step for simulation and a variable render step for smoothness. Once you feel the loop's rhythm in your hands, the next question is: what lives inside it? See **L1**.

**Handle:** Write a from-scratch loop (any language/engine) that reads input, updates state, and renders every frame, using delta time so a moving object travels the same speed at 30 and 144 FPS.

---

## Rung 2 · [Beginner] Things as Objects: The Object-Oriented First Draft

**Concept cluster:** object-oriented modeling, class vs instance, encapsulation, state and behavior together, update()/draw() methods, polymorphism, base class with virtual methods, a heterogeneous list of game objects, the actor/entity object

The natural first step beyond a single-file loop is to give the world nouns. A `Player` class knows its own position, health, and how to respond to input. An `Enemy` class knows its patrol path and how to chase. Both inherit from a shared `GameObject` base that exposes `update(dt)` and `draw()`, so the loop can hold a single list of `GameObject` pointers and call those two methods on each — polymorphism does the rest. This is clean, readable, and entirely appropriate for games with a handful of object types.

The pattern feels natural because it mirrors how we think about the world ("a player is a thing that moves and shoots"). Encapsulation keeps each object's state private and its behavior localized, which is excellent for reasoning. Many shipped games, including classics and many modern indie titles, live happily at this rung. The strain only appears when the number of object types grows and their behaviors overlap in ways that don't fit a single inheritance tree. Feeling that strain firsthand is the prerequisite for the next rung. See **L2**.

**Handle:** Refactor a single-file loop into a Player class and an Enemy class that each own their state and an update()/draw() method, store them in one list of a shared base type, and update/draw them polymorphically.

---

## Rung 3 · [Novice] The Inheritance Trap: Why Deep Hierarchies Break

**Concept cluster:** inheritance hierarchies, the diamond problem, rigid taxonomies, the 'flying-and-swimming object' dilemma, favor composition over inheritance, has-a vs is-a, code duplication vs god-base-class, mixins/interfaces, the seam between data and behavior

Inheritance works well as long as the world fits a clean tree. It breaks the moment you need a `FlyingFish` — an object that flies like a `Bird` but swims like a `Fish`. You either duplicate code, create a fragile multiple-inheritance scheme, or push unrelated behavior up into a bloated base class (the "god object"). Hierarchies are rigid precisely because they express "is-a" relationships at compile time; the world keeps inventing things that "is-a" two different branches at once.

The fix is to reframe from "what is this thing" to "what does this thing have." Composition — assembling behavior from independent, reusable pieces — handles arbitrary combinations without new branches. This insight was formalized in the Gang of Four's advice: "favor object composition over class inheritance." Languages without multiple inheritance (C#, Java, GDScript) express this via interfaces; others use mixins or traits. The key realization is that data and behavior do not have to live in the same class. Once you've redesigned a brittle hierarchy by composition, the instinct sticks — and you're ready for the rung that gives that instinct a concrete game-engine structure. See **L3**.

**Handle:** Take a brittle inheritance tree (e.g., a GameObject base where some subclasses fly, some swim, some do both) and redesign it with composition so a new combination of abilities requires no new branch in the hierarchy.

---

## Rung 4 · [Novice] Bags of Components: The Entity-Component Pattern

**Concept cluster:** entity-component (GameObject + component) model, components as reusable behavior/data units, attaching/detaching components at runtime, component communication, Unity's GameObject/MonoBehaviour and Godot nodes as real examples, entity-component vs full ECS distinction, designer-friendly assembly

The entity-component (EC) pattern is composition made concrete and engine-friendly. An entity (often called `GameObject` in Unity or simply a `Node` in Godot) is a thin container — an ID and a list of components. Each component is a self-contained unit that owns a slice of data and the behavior that operates on it: a `Transform` component holds position/rotation/scale, a `Health` component holds hit points and handles damage, a `SpriteRenderer` component knows how to draw itself. Assembling a new game object means choosing which components to attach, not which class to inherit.

This is where the majority of commercial games and engines actually live. Unity's `MonoBehaviour`, Godot's script-on-node system, and Unreal's `ActorComponent` are all variations of this pattern. It's designer-friendly because a level designer can assemble prefabs by mixing components without touching code. Components can be added and removed at runtime, enabling dynamic behavior changes (a character losing their `FlyComponent` when they're stunned). The important distinction: this is *entity-component*, not full ECS — components still own their logic and still reference sibling components directly. That tight coupling and mixed data/behavior is precisely what the advanced rungs address. See **L4**.

**Handle:** Build an entity that is just an ID plus a list of components (Transform, Sprite, Health, Movement), where each component holds its slice of data/behavior, and assemble two different game objects purely by choosing which components to attach.

---

## Rung 5 · [Intermediate] The Scene Graph: Organizing Space and Hierarchy

**Concept cluster:** scene graph, transform (position/rotation/scale), parent-child relationships, local vs world space, transform composition/matrix concatenation, tree traversal, hierarchy for grouping and culling, attaching a sword to a hand, scene/prefab instancing, Godot node tree and Unity transform hierarchy

A flat list of entities works until you need spatial relationships: a turret that rotates on a tank, a sword gripped in a character's hand, a UI panel with child buttons. The scene graph solves this by organizing entities into a tree where each node has a local transform (position, rotation, scale relative to its parent) and a world transform derived by composing parent transforms down the chain. When the tank moves, the turret moves with it because the turret's world position is computed as parent_world_transform × child_local_transform.

This is not an abstract concept — it is the load-bearing structure of how all major engines represent a level. Godot's entire node tree IS the scene graph; Unity's `Transform.parent` hierarchy IS the scene graph. Culling (deciding what to render) can also walk the tree: if a parent is off-screen, its entire subtree can be skipped. Scene instancing (Godot) and prefabs (Unity) are the mechanism for stamping reusable subtrees into the world. The scene graph organizes entities by *where they are and how they relate spatially* — but it doesn't address how independent systems talk to each other without creating tangled references. That gap is what the next rung closes. See **L5**.

**Handle:** Construct a parent-child transform hierarchy (e.g., a turret on a moving tank, a sword in a character's hand) so that moving the parent correctly moves children, and convert a point between local and world space on demand.

---

## Rung 6 · [Intermediate] Letting Go: Decoupling with Events and Messaging

**Concept cluster:** tight vs loose coupling, observer pattern, signals (Godot), C# events/UnityEvents, publish/subscribe, event bus/message queue, immediate vs deferred (queued) events, who-owns-the-reference problem, decoupling UI from gameplay, event spaghetti and debugging cost

Tight coupling is when System A holds a direct reference to System B and calls its methods. This is fast to write and easy to trace — until you realize the combat system now imports the UI system, the UI system imports the audio system, and changing anything requires touching everything. The observer pattern breaks this: A emits an event ("player took damage, 15 points") and any interested subscriber reacts — the health bar updates, a grunt sound plays, an achievement unlocks — without the combat code knowing any of them exist.

Godot formalizes this as `Signal`s, Unity as C# `event`/`Action` or `UnityEvent`, and many codebases implement a simple event bus or message queue. Immediate (synchronous) events are straightforward but require care about order; deferred (queued) events execute on the next frame, which avoids re-entrancy issues at the cost of a one-frame lag. The real discipline is knowing when *not* to use events: systems with clear ownership relationships are better served by direct calls; events work best across ownership boundaries (gameplay → UI, gameplay → audio, gameplay → analytics). The downside is debuggability — following a signal chain requires discipline and good tooling. With decoupling mastered alongside composition and scene graphs, you have the vocabulary to understand why data-oriented ECS makes its radical proposal: throw away objects entirely. See **L6**.

**Handle:** Wire a 'player took damage' event so that a health bar, a sound effect, and an achievement tracker all react without the combat code holding a reference to any of them — then show the same flow using an engine's native signal/event mechanism.

---

## Rung 7 · [Advanced] Data First: Cache, Memory, and True ECS

**Concept cluster:** data-oriented design, cache locality, CPU cache lines and cache misses, array-of-structs vs struct-of-arrays, entity = id, components = plain data, systems = logic over component sets, archetypes/component pools, queries, iterating contiguous arrays, real ECS libraries (Unity DOTS/Entities, Bevy, EnTT, flecs), parallelism over systems

Modern CPUs execute instructions far faster than they can fetch data from RAM. The bottleneck is cache: a cache miss (data not in L1/L2 cache) can stall the CPU for hundreds of cycles. Object-oriented game loops are cache-hostile: a list of `Entity*` pointers chases a different heap address for each object, and each object packs together all its components — most of which the current loop doesn't need. If you're updating movement for 10,000 entities, you're loading health, sprite, inventory, and AI data into cache just to read position and velocity.

True ECS flips the model inside out. An entity is nothing but a numeric ID. Components are plain data structs with no methods, stored in contiguous arrays grouped by type (or by archetype — the exact set of component types an entity has). Systems are free functions that declare a query ("give me all entities with Position and Velocity") and iterate over tightly packed arrays. This is cache-friendly: the movement system touches only position and velocity data, laid out contiguously in memory. Unity DOTS/Entities, Bevy (Rust), EnTT (C++), and flecs are real-world implementations of this model. Systems with non-overlapping component sets can run in parallel on multiple cores automatically. The cost is real: ECS codebases are harder to read, harder to debug, and require more upfront investment. See **L7**.

**Handle:** Express a movement update as a true ECS system that queries all entities with Position and Velocity and iterates them over contiguous arrays, and explain — qualitatively — why this memory layout is friendlier to the CPU cache than a list of polymorphic objects.

---

## Rung 8 · [Advanced] Modes and Minds: Game State and State Machines

**Concept cluster:** game state vs application state, finite state machine (states, transitions, guards), enter/update/exit, the state pattern, hierarchical state machines, pushdown automata / state stack (pause over gameplay), screen/scene flow, AI states, behavior trees as the step beyond FSMs, avoiding boolean-flag soup

As a game grows, implicit state accumulates: `bool isRunning`, `bool isPaused`, `bool isAttacking`, `bool isCrouching` — and their interactions become a maintenance nightmare. A finite state machine (FSM) makes state explicit: a discrete set of states, well-defined transitions between them guarded by conditions, and enter/exit hooks that run on transition. The state pattern (Gang of Four) implements this as a strategy: the current state object handles update and input, and transitions swap in a new state object.

Two important extensions: hierarchical state machines allow states to contain sub-states (a `Moving` state contains `Running`, `Crouch-Walking`, `Sprinting`), reducing the explosion of top-level states. A pushdown automaton (state stack) allows states to be temporarily suspended and resumed — pushing a `Pause` state onto a stack over `Gameplay`, then popping it to resume exactly where you left off. This models screen flow naturally. For AI, FSMs work well for simple NPCs but become unwieldy as behavior complexity grows; behavior trees provide a composable, designer-readable alternative with fallback/selector/sequence nodes. The key insight at this rung: explicit state machines turn implicit flag chaos into legible, debuggable, auditable flow. Once state is made explicit, you can externalize and persist it — which is the domain of the next rung. See **L8**.

**Handle:** Model both a screen-flow stack (menu → gameplay → pause-on-top → resume) and a character/AI behavior (idle/patrol/chase/attack) as explicit state machines with enter/exit hooks, then explain when you'd graduate the AI to a behavior tree.

---

## Rung 9 · [Expert] Content as Data: Data-Driven Design and Save Systems

**Concept cluster:** data-driven design, externalizing content (JSON/scriptable objects/config), separating content from code, serialization/deserialization, save/load, snapshot of game state, what to persist vs derive, schema versioning and save migration, backward compatibility, determinism and replays, hot-reload, modding surface

Hard-coding enemy health, item stats, and dialogue into source code means every balance tweak requires a recompile and a new build. Data-driven design externalizes this content — into JSON, CSV, Unity's `ScriptableObject`, Godot's `Resource`, or any structured format — so that designers can iterate on numbers, writers can edit text, and the game can load different configurations without touching code. The code becomes a runtime interpreter for the data; the data describes what the game contains.

Save systems are where data-driven thinking meets the hardest question in game engineering: what is the minimal authoritative state that, when rehydrated, fully reconstructs the game world? Everything that can be derived from that state should not be saved. A naive approach saves everything and produces massive, fragile save files; a principled approach saves only the delta from the starting state or the seed values that drive procedural generation. Schema versioning is unavoidable in any shipped game: when you add a field to a save, old saves must either migrate or gracefully default. A version field in every save file and a migration table per version is standard practice. Deterministic simulation opens the door to replays and networking: given the same initial state and the same inputs, the simulation produces the same output. Externalized data also defines your modding surface — what you expose in data files is what modders can change. See **L9**.

**Handle:** Move hard-coded enemy/item stats out into data files so designers can tune the game without recompiling, then implement save/load that serializes the minimal authoritative state and survives a schema change via a version field and migration.

---

## Rung 10 · [Master] Architect's Judgment: Choosing and Combining at Scale

**Concept cluster:** OO vs ECS vs hybrid tradeoffs, matching architecture to genre and team, module boundaries and dependency direction, when scene graphs and inheritance are right, ECS adoption cost, networking/replication and authority implications, build/iteration speed vs runtime perf, avoiding over-engineering and resume-driven design, incremental migration, Conway's law and team shape, technical debt as a deliberate choice

Every pattern in this ladder is a tool, not a religion. At the master level the question is never "which pattern is best" but "best for this game, this team, this month." A two-person jam game should not be ECS. A simulation with 50,000 dynamic agents probably should be. A narrative adventure with 200 hand-authored characters is well served by OO; an open-world RPG with systemic physics might want a hybrid where gameplay objects are OO but physics and particle systems are data-oriented. Scene graphs and inheritance aren't discredited by ECS — they remain the right tool for visual hierarchy and stable polymorphic types.

Module boundaries and dependency direction matter more at scale than any individual pattern: if your combat system imports your UI system, you have a dependency inversion problem that will outlast any refactor. Conway's Law — that system architecture mirrors team communication structure — is real; fight it deliberately by aligning module ownership to team boundaries. Networking imposes architectural constraints from day one: if the game must be authoritative-server replicated, your state must be serializable, your systems must be deterministic or reconcilable, and your entity model must support server-authoritative creation and deletion. Over-engineering is a genuine risk: ECS, event buses, and data-driven pipelines all carry implementation and cognitive cost that must be earned by actual scale. Technical debt is a deliberate tradeoff, not a failure — the right call is sometimes "ship it coupled and refactor after launch." The architect who earns the title can make all of this legible to a team, defend the tradeoffs, and identify the cheapest path that could be wrong. See **L10**.

**Handle:** Given a concrete game brief (e.g., a co-op action roguelike with a small team), produce a defensible architecture recommendation — what's OO, what's ECS or hybrid, how state/events/saves/scene-graph fit, where the module seams are — with the tradeoffs and the cheapest path that could be wrong made explicit.
