# Game Architecture — ECS, Scene Graphs, and Game State

This is a complete, standalone mini-course on how games are architected — from the raw game loop up through the judgment calls a staff engineer makes when choosing (and combining) architectural patterns at scale. It covers ten levels, each building on the last: you cannot skip a level and expect the vocabulary above it to make sense. By the end you will be able to: write a correct, frame-rate-independent game loop; model entities with objects, then with components, then with true data-oriented ECS; build spatial hierarchies with scene graphs; decouple systems with events; make game state explicit with state machines; externalize content as data and build a save system that survives schema changes; and — the capstone skill — look at a real game brief (genre, team, timeline, networking needs) and produce a defensible architecture recommendation with the tradeoffs and cheapest-wrong-bet named explicitly.

**How to use this lesson:** Read it top to bottom once for the throughline, then use it as a reference during voice Q&A — ask "explain the diamond problem again" or "walk me through archetype storage" and dig into any level as deep as you want. Every technical term is in the Glossary at the end if you need a quick definition mid-conversation.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Write a game loop: input → update → render, frame-rate independent via delta time |
| 2 | Beginner | Model entities as objects with shared base class + polymorphic update/draw |
| 3 | Novice | Diagnose why deep inheritance breaks; redesign with composition |
| 4 | Novice | Build the entity-component pattern: entity as ID + bag of components |
| 5 | Intermediate | Build a scene graph: parent-child transforms, local vs world space |
| 6 | Intermediate | Decouple systems with events/observer pattern/signals |
| 7 | Advanced | Express true data-oriented ECS; explain cache-locality wins |
| 8 | Advanced | Model game state explicitly with FSMs, pushdown stacks, and know when to graduate to behavior trees |
| 9 | Expert | Externalize content as data; build a versioned save/migration system |
| 10 | Master | Choose and combine architectures at scale, with explicit tradeoffs |

---

## Level 1 — The Heartbeat: Game Loop, Update, and Render

**Capability:** You can explain that a game runs a tight loop dozens-to-hundreds of times per second (unlike a request-response program), name the three phases (input, update, render), write a minimal loop by hand, and use delta time so behavior is consistent across fast and slow machines. What still trips you up at this level: no clear model yet for fixed vs variable timestep, and a tendency to pile all logic into one monolithic update function.

**Concept cluster:** game loop, update/render split, frame, tick, delta time, fixed vs variable timestep, input-update-render order, frame rate independence, the "everything in one file" starting point.

### Teaching

Every game, from Pong to a AAA title, boils down to the same skeleton: `initialize; while running: read input, update state, render`. This `while` loop is literal — it spins as fast as the hardware allows, dozens or hundreds of times per second, and killing it freezes the game. That's the core difference from a web server that sleeps between requests: a game loop is *alive*, continuously sampling reality and repainting it.

The loop has three strict phases, always in this order, and the order is not stylistic — it's causal. **Input** first: sample what the player did since last frame. **Update** second: advance the world using that input plus elapsed time — physics, AI, timers, collisions, rules. **Render** last: read the current (now-updated) state and paint it; render should be pure read-only relative to game state. Reorder these and you get symptoms like "one frame of input lag" or "the shadow is always a frame behind the player" — subtle bugs that trace directly back to phase ordering.

A **frame** is one full pass through the loop; a **tick** is near-synonymous, though some engines reserve "tick" for the update/simulation step specifically. **Frame rate (FPS)** is how many loops complete per second — 30 is acceptable, 60 is the modern smoothness baseline, competitive players chase 144+ because each frame shortens the gap between action and visible response.

**Delta time** is the single most important idea in this level. If you move an object by a fixed amount each update call (`x += 200`), your object's real-world speed depends entirely on how fast the loop is spinning — at 60 FPS it travels 5x farther per second than at 12 FPS. The fix: measure the elapsed real seconds since the last frame (`delta_time`) and scale every rate-based quantity by it: `x += 200 * delta_time`. Now `speed * delta_time * frames_per_second == speed`, always. This is the mathematical guarantee that makes a game feel identical whether it's running at 30 or 144 FPS. Every engine exposes this: `Time.deltaTime` in Unity, the `delta` argument to `_process(delta)` in Godot.

Delta time solves rendering smoothness but creates a subtler problem for physics: variable step sizes make simulation non-deterministic and can let fast objects tunnel through thin walls when a frame hiccups. The professional fix is a **fixed timestep** for simulation combined with a **variable timestep** for rendering: physics always advances in fixed-size chunks (e.g., 1/60 s), and an **accumulator** — a running tally of unconsumed real time — decides how many fixed steps to run this frame. The classic pattern (Glenn Fiedler's "Fix Your Timestep!"): accumulate real frame time, then `while accumulator >= FIXED_STEP: fixed_update(FIXED_STEP); accumulator -= FIXED_STEP`, then render (optionally interpolating using the leftover accumulator fraction for visual smoothness). This is why "physics framerate" is often a separate engine setting from "render framerate." For a beginner project, plain variable-timestep-with-delta-time is the right starting point; reach for fixed timestep once you see physics instability or need determinism (multiplayer lockstep, reproducible replays).

A related guard: clamp delta time (`delta_time = min(delta_time, 0.05)`). If you alt-tab or a debugger pauses execution, delta time can spike to seconds — feeding that straight into physics launches everything into the stratosphere. This is sometimes called the "spiral of death" guard: a slow frame produces a big delta, which makes update do more work, which makes the next frame slower still.

Every real game starts as "everything in one file" — one loop, bare variables, inline draw calls. That's not wrong, it's the correct first architecture for a prototype. The problem is it doesn't scale: twenty objects means twenty copy-pasted update/draw blocks tangled together with no ownership boundaries. That scaling pressure is exactly what Level 2 addresses — the loop itself never goes away, it just gets organized.

**Prove it:** Write a from-scratch loop (any language/engine) that reads input, updates state, and renders every frame, using delta time so a moving object travels the same speed at 30 and 144 FPS.

---

## Level 2 — Things as Objects: The Object-Oriented First Draft

**Capability:** You can bundle state and behavior into objects with a shared base class exposing `update()`/`draw()`, so the loop holds one heterogeneous list and dispatches polymorphically. Adding a new enemy type means a new subclass, not touching the loop. What still trips you up: you haven't yet hit the wall where a thing needs behavior from two unrelated branches — you over-trust inheritance as the default sharing tool.

**Concept cluster:** object-oriented modeling, class vs instance, encapsulation, state and behavior together, update()/draw() methods, polymorphism, base class with virtual methods, a heterogeneous list of game objects, the actor/entity object.

### Teaching

The natural move beyond scattered globals is to give the world nouns. A `Player` class bundles its own position, health, and input-handling; an `Enemy` class bundles its patrol logic. This is **encapsulation**: data and the code that touches it travel together, and outside code can't accidentally corrupt state that belongs to a different entity. A **class** is a blueprint; an **instance** is a concrete object stamped from it — `Enemy(400, 200)` and `Enemy(600, 150)` share the same logic but hold independent data.

Every entity needs to do two things each frame: advance itself and draw itself. The convention is `update(dt)` (move, apply physics, run AI, check timers — mutate state) and `draw()`/`render()` (read state, paint pixels, never mutate). Keeping these separate lets you skip drawing when minimized, run headless for tests, or run update multiple times per frame for fixed-timestep physics.

The loop needs to call `update`/`draw` on a mixed bag of Players, Enemies, Projectiles without branching on type. The fix is a **base class** (`GameObject`, `Entity`, `Actor`) that declares the `update`/`draw` contract with empty/default bodies; subclasses **override** it with real logic. The loop then holds one **heterogeneous list** of the base type and calls the two methods on every element — this is **polymorphism**: the same call, `entity.update(dt)`, invokes different code depending on the object's real type, and the loop stays blissfully ignorant of which. In C++/C#, this requires marking base methods `virtual` (and overrides `override`) so the runtime dispatches to the correct subclass implementation even through a base-type pointer — forgetting `virtual` is a classic bug where the base version silently runs instead. Python's duck typing gives you polymorphism without formal inheritance, but writing the base class anyway documents the contract.

Access modifiers (`public`/`private`/`protected`) formalize encapsulation further — private fields exposed through getters let you add validation later without touching every caller — though small prototypes often skip this for speed. A recurring beginner trap worth naming here: forgetting to call the parent constructor (`super().__init__(...)`) inside a subclass constructor, which leaves inherited fields uninitialized and produces confusing crashes the first time the base's fields are touched.

This pattern is genuinely correct for many shipped games and is the model most programmers cut their teeth on. The strain appears only when object types multiply and their behaviors overlap in ways that don't fit one inheritance tree — a `FlyingEnemy` and a `SwimmingEnemy` are both fine, but what about a thing that does both? That question, and the urge to subclass your subclasses to answer it, is exactly the trap Level 3 is about.

**Prove it:** Refactor a single-file loop into a Player class and an Enemy class that each own their state and an update()/draw() method, store them in one list of a shared base type, and update/draw them polymorphically.

---

## Level 3 — The Inheritance Trap: Why Deep Hierarchies Break

**Capability:** You can diagnose deep-inheritance failure with concrete examples, explain the diamond problem by name, and articulate "favor composition over inheritance" as a concrete refactoring move — not a slogan. What still trips you up: knowing where to stop (some shallow inheritance is fine), and your composed pieces are still ad hoc fields rather than a disciplined component model.

**Concept cluster:** inheritance hierarchies, the diamond problem, rigid taxonomies, the "flying-and-swimming object" dilemma, favor composition over inheritance, has-a vs is-a, code duplication vs god-base-class, mixins/interfaces, the seam between data and behavior.

### Teaching

Inheritance is an **is-a relationship**, fixed at compile/class-definition time: a `FlyingEnemy` *is a* `Enemy`. It works cleanly as long as the world fits a tree. It breaks the moment a rigid taxonomy needs a "both" case — a sea-eagle boss that flies *and* swims. Three concrete failure modes emerge. **The exploding hierarchy** (combinatorial explosion): encoding every combination of N independent abilities as a class needs up to 2^N leaf classes — nobody actually writes 32 classes, so instead they cram boolean flags onto the base class, which becomes a **god object**. **The diamond problem**: if `SeaEagle` extends both `FlyingEnemy` and `SwimmingEnemy`, and both override a method they both inherited from `Enemy`, which override wins? This ambiguity is why Java/C# forbid multiple class inheritance (introducing interfaces instead) while C++ allows it with complex virtual-inheritance resolution rules, and Python uses a linearization algorithm (C3). **The fragile base class problem**: changing a base class can silently break subclasses whose authors never anticipated the change — the more subclasses, the scarier every base-class edit becomes.

The fix is to stop asking "what is this thing" and start asking "what does this thing have." **Composition** — a **has-a relationship** — means an `Enemy` holds a *reference* to a `MovementBehavior` object (a **behavior object**) rather than being a `FlyingEnemy` subclass. A sea-eagle becomes: `Enemy` configured with both a `FlightBehavior` and a `SwimBehavior` — zero new classes, just a different assembly (a **factory/configuration**) of existing pieces. This is the Gang of Four's famous advice (from *Design Patterns*, 1994): "favor object composition over class inheritance" — still true, and it directly implicates the **Liskov Substitution Principle**, since deep hierarchies frequently violate it when a subclass overrides behavior in surprising ways.

Languages without multiple inheritance offer **interfaces** (a contract with no implementation — "any class implementing `IFlyable` must provide `fly(dt)`") or **mixins/traits** (units of reusable behavior with default implementations, mixed in without becoming the sole parent, resolving conflicts via explicit ordering rather than diamond ambiguity). Interfaces alone don't fully solve reuse — if `fly()` logic lives inside `SeaEagle` and a `Pelican` also needs it, you're back to duplicating or extracting a helper — which is composition again.

Inheritance is not universally wrong: short, stable hierarchies (`Button extends UIElement` in a UI framework) are fine — a two-level rule is a good heuristic. The rule of thumb — if a hierarchy is more than two levels deep, or subclasses carry meaningfully different capability sets, reach for composition instead. Every composition design has a **data/behavior seam**: data (position, health, team ID) versus behavior (movement logic, damage calculation) — an **axis of variation** like "movement capability" (fly/swim/walk/burrow) becomes one behavior slot in the design. Keep data classes as dumb structs and behavior classes as things that act on data passed to them via **delegation** (the entity's `update()` simply forwards to `this.movement.update()`) — this reusability (a `FlightBehavior` doesn't care if it's attached to an enemy or an NPC) is the seed of the Entity-Component pattern in Level 4.

**Prove it:** Take a brittle inheritance tree (e.g., a GameObject base where some subclasses fly, some swim, some do both) and redesign it with composition so a new combination of abilities requires no new branch in the hierarchy.

---

## Level 4 — Bags of Components: The Entity-Component Pattern

**Capability:** You can implement entity-component: an entity is a thin container (ID + attached components); a new object type means assembling components, not writing a class. You can map this onto Unity's GameObject/MonoBehaviour and Godot's Node tree, and articulate the distinction between entity-component and full ECS. What still trips you up: components that directly reference each other re-introduce tight coupling, and you haven't yet separated data from logic in a principled way.

**Concept cluster:** entity-component (GameObject + component) model, components as reusable behavior/data units, attaching/detaching components at runtime, component communication, Unity's GameObject/MonoBehaviour and Godot nodes as real examples, entity-component vs full ECS distinction, designer-friendly assembly.

### Teaching

Composition made concrete: an **entity** is a thin container — often just a unique ID plus a list of attached components (a **bag of components**) — and holds no game-specific fields itself. **Components** are self-contained packages of one slice of data (and, in this pattern, behavior): `Transform` (position/rotation/scale), `Sprite` (texture, visibility), `Health` (current/max HP, `takeDamage()`), `Movement` (velocity, speed, an `update()` that mutates the sibling `Transform`). A soldier is `Transform + Sprite + Health + Movement`; a background tree is just `Transform + Sprite` — same component vocabulary, entirely different object, described purely by which pieces are attached.

Components can be **attached and detached** (runtime composition) — a `Frozen` component snaps on when a spell lands (movement system checks for its presence and skips), and snaps off when the spell wears off. This is something inheritance genuinely cannot do: you can't say "this object is now a FlyingObject" at runtime if it wasn't born one.

**Component communication** is a real design choice. **Direct lookup** (`entity.getComponent(Transform)`, or `has`/`get` in general) is simple and is exactly how Unity's `GetComponent<T>()` works, but creates implicit coupling — `Movement` now assumes `Transform` exists. **Events/messaging** loosens this (Health fires `OnDamageTaken`; a `HitFlash` component listens, neither knows the other exists directly) — foreshadowing Level 6. **Shared data bus** is the full-ECS answer, covered in Level 7.

Unity's `GameObject` + `MonoBehaviour` is the most-encountered real implementation: every custom script extends `MonoBehaviour`, gets lifecycle hooks (`Start`, `Update`), and is attached via the **Inspector** — designers snap components onto GameObjects visually, no code required, and can save a configured assembly as a **prefab** to stamp out many instances. Godot's **Node tree** plays a similar role but blends component-attachment with spatial hierarchy: a scene is a tree of nodes, and a subtree (root node + children like `Sprite2D`, `AnimationPlayer`) together compose what EC would call "entity + components" — this spatial angle is exactly what the scene graph (Level 5) formalizes.

The crucial distinction to hold onto: this lesson teaches **entity-component (EC)**, not full **ECS**. In EC, components hold both data *and* behavior, and there's no separate "systems" concept — logic lives inside the components themselves, and they may call each other directly. In full ECS (Level 7), entities are bare IDs, components are pure data with zero methods, and all logic lives in separate System functions that operate over many entities in bulk for cache efficiency. Most commercial games (Unity's classic GameObjects, Godot's Node/script system) live in EC; true ECS (Unity DOTS, Bevy, EnTT, flecs) is a further, more radical step. A concrete failure to watch for at this level: giant "god components" that handle input, physics, animation, sound, and inventory all at once — when a component's update method grows past ~50–80 lines, split out a narrower component.

**Prove it:** Build an entity that is just an ID plus a list of components (Transform, Sprite, Health, Movement), where each component holds its slice of data/behavior, and assemble two different game objects purely by choosing which components to attach.

---

## Level 5 — The Scene Graph: Organizing Space and Hierarchy

**Capability:** You can explain a scene graph as a tree of transforms composed parent-to-child, convert fluently between local and world space, and ground this in Godot's node tree / Unity's Transform hierarchy. What still trips you up: reaching for hierarchy to express non-spatial relationships, and no strong intuition yet for when a flat ECS layout beats a deep tree.

**Concept cluster:** scene graph, transform (position/rotation/scale), parent-child relationships, local vs world space, transform composition/matrix concatenation, tree traversal, hierarchy for grouping and culling, attaching a sword to a hand, scene/prefab instancing, Godot node tree and Unity transform hierarchy.

### Teaching

Every position in a game is relative to *something*. A coffee cup on your knee in a moving car is stationary relative to you, moving at highway speed relative to the road. A **scene graph** makes this chain explicit as a tree: each node has a **transform** — **translation** (position), **rotation**, and **scale**, together **TRS** — expressed *relative to its parent*, and the accumulated **world matrix** (world transform / global transform) is the composition of every ancestor's transform down to the root. Move the tank, and the turret, barrel, and muzzle — all descendants — follow automatically, because their positions were only ever defined relative to their parent.

Under the hood a transform is equivalent to a 4×4 matrix (3D) or 3×3 (2D), and composing transforms is **matrix concatenation**: `world_matrix = parent_world_matrix * local_matrix`. Computing every node's world matrix is a **depth-first traversal** from the root, each node multiplying its own local matrix onto whatever world matrix its parent just computed. Positions in 3D graphics use **homogeneous coordinates** (a 4th `w` component, 1 for points, 0 for directions) so translation folds cleanly into the matrix multiply; rotation is commonly stored as a **quaternion** to avoid gimbal lock, with editors exposing friendlier Euler angles that convert under the hood. Engines optimize repeated recomputation with **dirty flags**: changing a local transform just flips a flag; the expensive recompute happens lazily, only for dirty subtrees, the next time a world transform is actually queried.

**Local space** (object/model space) is a node's own coordinate frame (relative to its parent); **world space** is the single global frame everything ultimately resolves to. Converting local→world is a matrix multiply by the world matrix; world→local uses its **inverse transform** — for a pure rotation+translation matrix this inverse is cheap (transpose the rotation, negate the translated origin) — this is exactly how you'd compute, say, where a world-space hit lands relative to a cannon's own barrel.

**Parenting** an already-placed object must preserve its world position — reassign the parent pointer *and* recompute the local transform so `parent_world * new_local == old_world`, or the child visually teleports (**reparenting** done wrong). Engines expose this as a flag: Unity's `SetParent(parent, worldPositionStays: true)`, Godot's `reparent(new_parent, keep_global_transform: true)`.

**Non-uniform scale** (`sx ≠ sy`) on a parent with rotating children is a classic bug source — children appear sheared, and normal vectors (used in lighting) transform differently from position vectors, by the inverse-transpose of the model matrix, which custom shaders can easily forget. Rule of thumb: apply non-uniform scale only to leaf mesh nodes, never to ancestors with rotating children. For very large worlds, long transform chains can also accumulate floating-point drift over time; **origin rebasing** — periodically re-centering the whole world near the player — is the standard fix.

Beyond math, the scene graph is the **load-bearing structure of how every major engine represents a level** — Godot's entire game *is* its node tree; Unity's `Transform.parent` chain *is* the scene graph; Unreal uses nested `SceneComponent`s. It also enables **prefab/packed-scene instancing** (stamping out many copies of a saved sub-tree — fifty identical crates, each with its own independent transform hierarchy) and **hierarchical frustum culling** (if a parent's bounding volume is fully offscreen, skip testing the entire subtree — a huge win for large scenes, and a reason to group logically-related objects under an empty parent node even without a mesh).

The scene graph solves *where things are and how they relate spatially*. It says nothing about how independent systems — combat, UI, audio — should talk to each other without holding tangled direct references. That's Level 6.

**Prove it:** Construct a parent-child transform hierarchy (e.g., a turret on a moving tank, a sword in a character's hand) so that moving the parent correctly moves children, and convert a point between local and world space on demand.

---

## Level 6 — Letting Go: Decoupling with Events and Messaging

**Capability:** You can cut tight-coupling webs with the observer pattern, choose immediate vs deferred dispatch deliberately, and implement this with an engine's native signals/events or a custom bus. What still trips you up: judgment about when an event is genuinely the right tool versus when a direct call is simpler — reaching for events by reflex rather than necessity.

**Concept cluster:** tight vs loose coupling, observer pattern, signals (Godot), C# events/UnityEvents, publish/subscribe, event bus/message queue, immediate vs deferred (queued) events, who-owns-the-reference problem, decoupling UI from gameplay, event spaghetti and debugging cost.

### Teaching

**Tight coupling** is when `CombatManager` holds direct references to `HealthBar`, `SoundEngine`, and `AchievementTracker` and calls their methods on every damage event. This is fast to write and easy to trace initially, but it compounds: the **who-owns-the-reference problem** (dangling pointers if a listener is destroyed mid-game), linear addition cost (every new damage-reactive feature edits CombatManager), painful unit testing (mocking three unrelated systems to test damage math), and fragile initialization order.

The **observer pattern** is the radio-station fix: a **subject/publisher/emitter** emits a named event; any number of **observers/subscribers/listeners** react without the publisher knowing they exist. The subject's list holds callbacks or interfaces (**publish/subscribe**), not concrete class references — subscribers register themselves; the publisher stays ignorant of who's listening. C# bakes this into the language with `event`/delegates (`OnPlayerDamaged?.Invoke(...)`, subscribed with `+=` in `OnEnable`, unsubscribed with `-=` in `OnDisable` to avoid dangling-listener crashes); Unity also offers `UnityEvent` for Inspector-wired connections, at a small overhead cost. Godot formalizes this as **signals** — typed, declared with `signal name(args)`, emitted with `.emit(args)`, connected in code or visually in the editor's Node panel; type mismatches are caught at edit time rather than runtime.

An **event bus** (message bus) removes the remaining coupling — the need for a subscriber to hold a reference to the specific publisher just to call `subscribe()`. Instead, everyone subscribes to (and publishes on) one shared global channel keyed by event type. This is maximally decoupled but costs discoverability: seeing `EventBus.publish(PLAYER_DAMAGED, ...)` doesn't tell you who handles it — you must search the whole codebase for subscriptions.

**Immediate (synchronous) events** run every handler before the publish call returns (the **payload** delivered inline) — simple, debuggable via stack trace, but risks re-entrancy bugs if a handler mutates state mid-frame that a later handler for the same event also reads. **Deferred (queued) events** push onto a queue processed at a defined safe point (next frame, post-physics) — trades a frame of latency for guaranteed-stable state during handling. Many real systems mix both: gameplay events synchronous, UI/audio events deferred.

Events are the killer tool for **decoupling UI from gameplay** — the gameplay layer publishes facts ("player health changed"), the UI layer subscribes and renders, and you can swap the entire HUD without touching a line of gameplay code. This is the backbone of **MVC (Model-View-Controller)**-style separation in games.

The debugging cost is real: **event spaghetti** — handlers that fire other events that fire more events — creates chains that are nearly impossible to trace. The discipline: handlers react, they don't re-publish; keep event flow one-directional (gameplay publishes, UI/audio/effects only subscribe); don't event-ify every micro-mutation (per-frame position changes should be polled, not broadcast — an event for everything is polling in disguise); always pair subscribe with unsubscribe, and guard against subscribing the same handler twice (e.g., on scene re-entry), which fires it multiple times per event.

Events decouple *who talks to whom*, but say nothing about *where the data those events touch actually lives in memory* — which becomes the dominant performance question once you have thousands of entities. That's Level 7.

**Prove it:** Wire a "player took damage" event so that a health bar, a sound effect, and an achievement tracker all react without the combat code holding a reference to any of them — then show the same flow using an engine's native signal/event mechanism.

---

## Level 7 — Data First: Cache, Memory, and True ECS

**Capability:** You can articulate why cache misses, not arithmetic, dominate tight-loop cost; precisely distinguish true ECS from Level 4's entity-component pattern (bare-ID entities, data-only components, systems as pure query functions over archetypes); and ground this in real libraries. What still trips you up: keeping performance claims qualitative rather than invented, and resisting ECS-ifying games that don't need it.

**Concept cluster:** data-oriented design, cache locality, CPU cache lines and cache misses, array-of-structs vs struct-of-arrays, entity = id, components = plain data, systems = logic over component sets, archetypes/component pools, queries, iterating contiguous arrays, real ECS libraries (Unity DOTS/Entities, Bevy, EnTT, flecs), parallelism over systems.

### Teaching

Modern CPUs run at gigahertz speeds; main RAM answers in ~60–100 nanoseconds — hundreds of instructions' worth of stall per **cache miss**. Caches (L1, ~32–64 KB, ~1 ns; L2, ~256KB–1MB; L3, ~4–32MB, ~12ns) work in **cache lines** (typically 64 bytes): reading one byte pulls in the whole surrounding 64-byte chunk. If your next access falls in that same block, it's a near-instant **cache hit**; if it's scattered elsewhere in RAM, it's another full-latency miss. The **hardware prefetcher** predicts sequential access and preloads ahead, but only if your access pattern is actually linear.

A classic OO entity (`Enemy` with `Position`, `Velocity`, `Health`, and pointers off to `Sprite`, `AIBrain`, `SoundEmitter` on the heap) is **cache-hostile**: 1,000 heap-allocated enemies land at random addresses, and a movement update touching only position/velocity still drags irrelevant fields (health, sprite pointers) into cache alongside them — most of every fetched cache line is wasted. This is **Array of Structs (AoS)**: `[pos₀, vel₀, hp₀, sprite₀, pos₁, vel₁, ...]` — intuitive to write, wasteful to iterate over a single field.

**Struct of Arrays (SoA)** flips this: each field gets its own contiguous array — `positions[]`, `velocities[]`, `healths[]` — so a movement loop touching only position and velocity streams through packed, prefetch-friendly memory with ~100% cache utilization, and often makes SIMD auto-vectorization straightforward for the compiler. This reorganization — **data locality**: organize data around access patterns, not conceptual objects — is the whole of **data-oriented design (DoD)**.

**True ECS** is SoA pushed to its architectural conclusion, and it is strictly stricter than Level 4's entity-component pattern:
- **Entity** = a bare numeric ID (e.g., `uint32_t`), nothing else — no fields, no methods, just a key into component tables.
- **Component** = plain data (a struct with no methods, no virtuals, no logic) — `Position{x,y}`, `Velocity{dx,dy}`.
- **System** = a function that declares a query ("give me all entities with Position and Velocity"), and receives contiguous arrays to iterate with zero branching, zero virtual dispatch, zero null checks — just math.

Real ECS runtimes avoid one giant sparse array-with-holes per component type by using **archetypes**: a unique combination of component types (e.g., `{Position, Velocity, Health}` vs `{Position, Sprite}`), where every entity sharing an archetype has its component data packed fully contiguously within that archetype's storage (**component pools**/chunks). Adding/removing a component triggers an **archetype migration** — moving the entity's data to a new archetype (an O(components) operation, rare relative to per-frame updates, so amortized cost is fine). A **query** resolves to the set of archetypes matching the requested component types; the runtime hands the system tightly packed slices to iterate. Structural changes (add/remove component, destroy entity) mid-system-loop invalidate live iterators — real runtimes queue these in a **command buffer** (deferred commands) applied after the system finishes.

Because systems declare their read/write component sets up front, the runtime knows which systems can safely run concurrently — systems with no overlapping writes can execute in parallel across cores (**job system**) automatically, without you writing a mutex. This is a fundamentally different concurrency story than Level 6's event bus, which decouples producers from consumers but says nothing about safe parallel execution.

Real implementations worth knowing by name: **Unity DOTS/Entities** (C#, archetype-based, Burst-compiled jobs, `IJobEntity`/`EntityQuery`), **Bevy** (Rust, `u32` entity IDs, systems as plain functions whose parameters declare queries, compile-time-safe auto-parallelism), **EnTT** (header-only C++17, sparse-set or archetype-like "group" storage, used in Minecraft Bedrock), **flecs** (C/C++, rich query language, relations, used in shipped titles).

Qualitatively (never invent hard numbers without measurement): restructuring a cache-miss-heavy hot loop from polymorphic objects to contiguous SoA arrays typically narrows the gap between algorithmic speed and actual wall-clock speed substantially — but this pays off at scale (thousands to millions of entities); at 50 entities, ECS overhead can make it *slower* than a plain array of structs, since everything fits in L1 cache regardless of layout.

A common trap: calling something "ECS" just because the class names say Entity/Component/System, when components secretly contain logic or entities are heap objects — that's decoupled OOP with ECS vocabulary, a different (and often perfectly fine) tool. Another: treating archetypes as fixed categories like class hierarchies, rather than dynamic groupings — "temporarily stunned" should just be adding/removing a `Stunned` tag component, no inheritance needed.

**Prove it:** Express a movement update as a true ECS system that queries all entities with Position and Velocity and iterates them over contiguous arrays, and explain — qualitatively — why this memory layout is friendlier to the CPU cache than a list of polymorphic objects.

---

## Level 8 — Modes and Minds: Game State and State Machines

**Capability:** You can replace boolean-flag soup with explicit finite state machines (states, guarded transitions, enter/exit hooks), apply this at both the coarse game-flow scale and the fine AI/character scale, and implement a pushdown stack for overlay screens. You understand where FSMs run out of steam and why behavior trees exist. What still trips you up: keeping state machines from growing unwieldy, and cleanly separating authoritative state ownership from derived/observed state.

**Concept cluster:** game state vs application state, finite state machine (states, transitions, guards), enter/update/exit, the state pattern, hierarchical state machines, pushdown automata / state stack (pause over gameplay), screen/scene flow, AI states, behavior trees as the step beyond FSMs, avoiding boolean-flag soup.

### Teaching

As games grow, developers accumulate implicit state as booleans — `isRunning`, `isPaused`, `isAttacking`, `isStunned` — and the *interactions* between flags become an untestable minefield: a bug six months later forgets to clear `isPatrolling` when setting `isStunned = true`, and now the enemy patrols while stunned. With N independent flags there are 2^N combinations but only a handful are actually valid — the rest are latent bugs. This is **boolean-flag soup**.

A **finite state machine (FSM)** has three ingredients: **states** (each with `enter()`, `update(delta)`, `exit()` lifecycle hooks — the **update hook** is where transition conditions are typically evaluated), **transitions** (directed edges triggered by an event or polled condition), and **guards** (conditions that must hold before a transition fires, e.g. "only enter Attack if in range AND cooldown ready"). The machine is always in exactly *one* state — invalid combinations are simply unreachable by construction. The **state pattern** (Gang of Four) implements this cleanly: each state is its own object implementing the shared interface; the machine holds a reference to the current state object and delegates all calls to it, swapping the reference on transition (`currentState.exit(); currentState = next; currentState.enter()`).

It's worth separating **game state** (the simulation — health, position, inventory; what gets saved) from **application state** (which screen is showing, whether it's paused — almost never saved directly; reloading a save always lands you in Gameplay, not Pause). FSMs govern both, but the distinction avoids conflating "the world's data" with "what mode the program is in."

A plain FSM has no memory: transitioning `Gameplay → Pause → Gameplay` calls a fresh `enter()` on the second Gameplay, which can reset the camera or restart music — you wanted to *suspend*, not restart. The fix is a **pushdown automaton (state stack)**: instead of replacing the current state, **push** a new state on top (the old one stays alive underneath, its `update()` simply not called — with optional `pause()`/`resume()` hooks so it can suspend its own timers/audio explicitly); **pop** returns to it with no re-`enter()`, resuming exactly where you left off. This models pause-over-gameplay, dialog overlays, and general screen flow naturally — `[MainMenu] → push Gameplay → [Gameplay] → push Pause → [Gameplay, Pause] → pop → [Gameplay]` (music never stopped, combo timer never reset). An **opaque flag** on a screen state tells the renderer whether states below it in the stack still need to be drawn (e.g., a dimmed gameplay view behind a pause overlay).

**Hierarchical state machines (HSMs)**, from David Harel's statecharts formalism, let states contain child sub-states — an `Alive` parent state can catch a `DIED` event and transition the whole hierarchy to `Dead` without every leaf sub-state (`Idle`, `Patrol`, `Chase`, `Attack`) needing its own `Dead` transition. This avoids the combinatorial repetition of shared transitions across many similar sub-states. Unity's Animator, Unreal's Gameplay State Trees, and animation blend trees are all HSM applications.

Classic AI uses the four-state pattern: **Idle** (scan for player) → **Patrol** (walk a route, still scanning) → **Chase** (navigate to detected player) → **Attack** (execute attack logic, loop or fall back based on range). Clean `enter`/`exit` hooks (start/stop nav agent, play/cancel animation, reset cooldown *on exit* so it always resets regardless of destination state) replace scattered flag bookkeeping entirely — adding a `Stunned` state later touches only two transitions and one new class.

FSMs run out of steam past roughly 6–8 states with complex priority interactions (what if the enemy is simultaneously in attack range *and* at critical health?) — you'd need explicit priority ordering buried in guard conditions, which becomes unreadable. **Behavior trees** replace the transition graph with a tree of **Sequence** (AND, run children left-to-right, all must succeed), **Selector** (OR/priority, first child to succeed wins), and leaf **tasks** (`MoveTo`, `AttackTarget`). Priority is now visible in tree *shape* rather than buried in code — a `Flee`-at-low-health branch just gets inserted higher in the selector's child order. Behavior trees trade an FSM's "I always know exactly what state I'm in" for compositional reuse across many agent types; many AAA games use both — a top-level FSM for major modes (Combat/Explore/Dead), a behavior tree driving the Combat sub-mode.

Both state machines you'd build here are imperative — transitions hardcoded in `update()`. The natural next step, once you feel that rigidity, is asking what happens when states, transitions, and thresholds become *data* a designer can tune without a programmer. That's Level 9.

**Prove it:** Model both a screen-flow stack (menu → gameplay → pause-on-top → resume) and a character/AI behavior (idle/patrol/chase/attack) as explicit state machines with enter/exit hooks, then explain when you'd graduate the AI to a behavior tree.

---

## Level 9 — Content as Data: Data-Driven Design and Save Systems

**Capability:** You can separate content from code (stats, items, dialogue live in external files, read at load time), design a save system with a clear authoritative-vs-derived line, and handle schema versioning/migration so old saves keep loading. What still trips you up: drawing the authoritative-vs-derived line precisely in complex games, and anticipating which early data-model decisions become painful migrations three patches later.

**Concept cluster:** data-driven design, externalizing content (JSON/scriptable objects/config), separating content from code, serialization/deserialization, save/load, snapshot of game state, what to persist vs derive, schema versioning and save migration, backward compatibility, determinism and replays, hot-reload, modding surface.

### Teaching

Hard-coding a goblin's `max_hp = 30` in a class means every balance tweak requires a programmer, a recompile, and a rebuild. **Data-driven design** externalizes this content into files — JSON, Unity `ScriptableObject`, Godot `Resource`, Unreal Data Tables — loaded by a **registry** at startup; the code becomes an interpreter, the data describes content. A data file is a **schema/contract**: the engine expects certain fields to exist; a **schema validator** (JSON Schema, Pydantic, or homegrown) should fail loudly and specifically at load time (naming the offending file/field) rather than crashing mid-fight on a designer's typo. Good contracts give new fields sensible **defaults** so old data files don't break when the schema grows.

Engine-specific idioms all follow the same shape — **schema in code, content in data, engine reads data at load time**: Unity ScriptableObjects (typed C# assets, editor-authored, `.asset` files under source control), Godot Resources (`.tres`/`.res`), Unreal Data Tables (spreadsheet-like, CSV-importable). At scale, the **Flyweight pattern** matters: 10,000 goblins share one read-only definition object; each instance stores only its own mutable state (current HP, position) — this is exactly how ECS archetypes/prototypes already work.

**Serialization** converts in-memory state to a portable format (JSON, binary, MessagePack) for saving; **deserialization** reverses it. The central, hardest design question of any save system: **what is authoritative and what is derived?** **Authoritative state** — the minimal set that, when rehydrated, fully reconstructs the world (a **snapshot**) — includes things like unlocked spells, inventory contents, quest flags, world mutations (opened doors), player position. **Derived state** — recalculable from authoritative state plus current game rules — includes stat modifiers from equipped gear, UI panel state, physics simulation state, AI's current behavioral sub-state. Saving derived state is doubly wasteful: it bloats the file, and it can silently go *stale* if a later patch changes the underlying formula while the saved derived value doesn't update. **Persist only the minimal authoritative state; recompute everything else on load.**

Save formats inevitably change. **Schema versioning** — a `schema_version` integer at the top of every save — plus a **migration chain** (a sequence of one-version-at-a-time **migration functions**: `migrate_v1_to_v2`, `migrate_v2_to_v3`, applied in a loop until the save reaches the current version) gives you **backward compatibility**: an old save keeps loading correctly as the game evolves. Removed fields get dropped in the migration; new fields get conservative defaults (a missing `mute_music` flag defaults `false`, not `true`). **Forward compatibility** (new saves loading in old code) is harder and usually not required for single-player games, but ignoring unknown fields gracefully rather than crashing is good hygiene regardless. Migrations should use an **atomic write** — write to a temp file, verify it, then rename over the original — never mutate the live save file in place, or a mid-migration crash corrupts it irrecoverably.

Text formats (JSON, TOML) are the right default through most of production — human-readable, diffable, version-controllable. Binary formats (Protocol Buffers, FlatBuffers) buy speed and size at the cost of tooling and readability; reach for them only after measuring an actual problem, not preemptively.

**Determinism** — identical inputs always producing identical outputs — is what makes **replays** possible: record only the initial seed plus every input, and re-simulate rather than storing full snapshots. Determinism is harder than it sounds: floating-point results can differ across CPU architectures/compiler settings, hash-map iteration order is often nondeterministic (use ordered structures in any simulation-affecting loop), RNGs must be explicitly seeded (never wall-clock), and multithreading introduces races unless carefully structured. Games needing replays or lockstep networking (and later, **lag compensation** for fairness under latency) should design for determinism from day one — retrofitting it is painful.

**Hot-reload** — editing a data file while the game runs and seeing the change immediately via a **file-watcher**, without restart — is a massive iteration-speed win (edit→tab-back→observe in seconds vs. edit→compile→relaunch in minutes), but only works cleanly if instances hold a *reference* to the shared definition rather than a snapshot copied at spawn time (flyweight discipline again).

Data-driven content is also the prerequisite for a **modding surface**: once content lives in files outside the executable, modders can add/replace/patch it. A robust pipeline needs a defined **load order** (which mod wins on conflict) and ideally a **patch format** (change one field without replacing a whole file) — though a full modding pipeline isn't needed on day one if the content discipline (files not baked-in code, stable IDs as foreign keys, never absolute file paths) is kept clean from the start.

**Prove it:** Move hard-coded enemy/item stats out into data files so designers can tune the game without recompiling, then implement save/load that serializes the minimal authoritative state and survives a schema change via a version field and migration.

---

## Level 10 — Architect's Judgment: Choosing and Combining at Scale

**Capability:** You treat architecture as a context-dependent judgment call, not a doctrine — weighing OO vs EC vs true ECS vs hybrid tradeoffs against genre, scale, team, timeline, and networking needs, with named costs and an incremental migration path. What still trips you up: the genuinely hard calls only shipping, scaling, or handing off to a large team reveal — you stay calibrated and open to being wrong.

**Concept cluster:** OO vs ECS vs hybrid tradeoffs, matching architecture to genre and team, module boundaries and dependency direction, when scene graphs and inheritance are right, ECS adoption cost, networking/replication and authority implications, build/iteration speed vs runtime perf, avoiding over-engineering and resume-driven design, incremental migration, Conway's law and team shape, technical debt as a deliberate choice.

### Teaching

Every pattern in this ladder is a tool, not a religion. **OO entity hierarchies** give intuitive, shared vocabulary between designers and engineers, but rigid trees and heap pointer-chasing hurt at scale. **True ECS** gives extraordinary compositional flexibility and cache-friendly bulk performance (**parallelism** across systems with disjoint component sets), at the cost of team ramp-up and a less intuitive debugging model. **Hybrid** is what most shipped games actually use — ECS for simulation-heavy bulk gameplay (physics, projectiles, dense AI), OO for unique richly-scripted entities (quest NPCs, bosses, UI controllers), scene graphs for spatial/rendering hierarchy. Scene graphs and inheritance are not discredited by ECS's existence — they remain the right tool for visual hierarchy and stable polymorphic identity.

**Genre determines runtime shape, which determines architecture.** Dense-entity action games (bullet hells, large RTS, roguelikes with heavy enemy counts) stress the simulation loop and benefit most from ECS-style cache-friendly storage. Narrative RPGs with dozens of unique, individually-scripted NPCs fit OO naturally — you don't need identical bulk processing, you need rich per-entity behavior. Co-op/competitive multiplayer adds a hard constraint from day one: every piece of state that must synchronize needs an **authority** story (who owns it — server-authoritative or client-authoritative?), a replication story (reliable/unreliable, what frequency, **delta compression**), and a divergence-handling story (rollback, **interpolation**, server correction, **client-side prediction**). Clean, flat, typed state (plain structs, ECS components) replicates naturally; state tangled through object methods and deep hierarchies is expensive to marshal.

**Conway's Law** — architecture mirrors the team's communication structure — is empirically real, not metaphor. A five-person indie team adopting Unity DOTS from scratch pays months of reduced productivity for a performance ceiling they likely don't need; a thirty-person studio with dedicated engine programmers can defensibly adopt ECS day one. **Your architecture is only as good as your team's ability to correctly use it under deadline pressure** — a theoretically superior but consistently misused architecture is worse than a theoretically suboptimal one applied consistently correctly.

At scale, **module boundaries and dependency direction** matter more than which paradigm you picked. A common direction rule: Core/Engine (math, platform, asset loading — no game knowledge) → Simulation (ECS world, physics, AI, rules) → Rendering/Audio/UI (read simulation state, don't drive gameplay) → Game-specific (level scripts, quest logic). When dependencies go the wrong way — a simulation system importing a UI widget — you lose the ability to test or reason about systems in isolation. Draw seams where team ownership changes, where swap-out probability is highest (renderer over physics), and where coupling cost is highest (networked or saved state).

Scene graphs specifically become a liability at scale when gameplay logic entangles with node position directly, when a node becomes a dumping ground for unrelated components (the "fat node" problem), or when hierarchy substitutes for proper data modeling (a "team" modeled as a parent node with "unit" children collapses spatial and logical concerns that need to diverge). The right model: scene graph owns spatial/rendering hierarchy; gameplay logic owns entity relationships in its own explicit structures; the two graphs may reference each other but should not collapse into one.

**Networking imposes architectural constraints from day one**, even if it's a stretch goal. Deciding "we'll add multiplayer later" onto an architecture where state is intertwined with rendering and UI produces one of the most expensive refactors in game development. The defensive move: design the simulation to run **headlessly**, driven by pure inputs, producing explicit typed state outputs — this also happens to enable deterministic testing and replays for free.

**Iteration speed, build speed, and runtime performance** are frequently in tension, and a senior engineer makes the prioritization explicit rather than silently defaulting to one. Most games are bottlenecked by draw calls, asset streaming, or shader complexity — not entity iteration; optimizing ECS-style memory layout when your real bottleneck is elsewhere is wasted complexity. **Profile before you optimize; design for iteration speed early, performance later** — except when genre/scope make a performance ceiling obvious at design time (a large-scale RTS, a bullet-hell engine).

**Resume-driven development (RDD)** — adopting ECS on a 10-entity puzzle game, building a custom scripting VM before shipping a single feature, adding dependency injection to a 3-person indie game "because it's best practice" — always costs complexity that slows the team without a matching payoff. This is a species of the broader risk of **over-engineering**. The antidote: ask "what is the simplest architecture that supports what we need in the next six months?" Architecture should be grown, extracting patterns when they actually hurt, not designed complete upfront.

Real codebases are never greenfield. The answer to "we're hitting performance limits" is almost always **incremental migration**, not a **big-bang rewrite** (which has a poor track record — lost momentum, rediscovering implicit design decisions, shipping late). The **strangler fig pattern**: extract the specific painful subsystem behind a clean interface, reimplement it with the better approach behind that same interface, verify equivalent behavior, repeat for the next hot spot.

**Technical debt is a deliberate, trackable tradeoff, not a failure state.** The difference between healthy debt and a liability is whether it's explicit: "we're hardcoding level-loading for a two-week deadline; ticket filed to refactor before streaming" is a ledger entry. Silent shortcuts that nobody tracks are what actually sink projects.

Put together, a staff-level architecture recommendation for any concrete brief works through: extract the real constraints (genre/scale, team expertise, timeline, multiplayer, expected content churn) → identify the performance-critical entity count (N<500 rarely justifies ECS; N>5,000 strongly motivates it) → map each entity category to the paradigm that fits it (bulk/homogeneous → ECS or lightweight tables; unique/scripted → OO; spatial → scene graph node) → draw module seams with enforced dependency direction → design the state surface (who owns it, how it saves, how it replicates) → make the event story explicit and minimal → and finally, name the three biggest bets you're making and the cheapest correction if each one is wrong. That last step — stating your bets and their exits — is what separates a defensible recommendation from a guess. For example: a co-op action roguelike with 200 enemies on screen, four engineers, 18 months, no live-service plans, is well served by a hybrid — OO for player/boss/interactive objects, a lightweight flat-array `EnemyManager` for bulk enemies (cache-friendly without full DOTS adoption), a listen-server networking model behind an isolated `NetworkSync` interface, and ScriptableObject-driven enemy definitions — with named bets like "if 200 enemies don't fit the frame budget in flat arrays, the cheapest fix is migrating that one loop to a Unity Job + Burst, costing about a sprint, because the data layout is already correct for it."

**Prove it:** Given a concrete game brief (e.g., a co-op action roguelike with a small team), produce a defensible architecture recommendation — what's OO, what's ECS or hybrid, how state/events/saves/scene-graph fit, where the module seams are — with the tradeoffs and the cheapest path that could be wrong made explicit.

---

## Glossary

**Abstraction** — Hiding implementation behind a clean interface so callers only need the "what," not the "how."

**Accumulator (fixed timestep)** — A running tally of leftover real time between frames, consumed in fixed-size chunks by the fixed-update loop.

**Actor** — Generic term for any independently behaving game object (Unreal's `AActor`; "entity"/"game object" elsewhere).

**Application state** — The top-level program mode (menu, gameplay, pause) — distinct from game/simulation state.

**Archetype (ECS)** — A unique combination of component types; entities sharing an archetype are stored contiguously for fast iteration.

**Array-of-Structs (AoS)** — Memory layout interleaving all fields of a record together; wastes cache bandwidth when only one field is needed per iteration.

**Authority (networking)** — Which machine owns the canonical version of a piece of state (server-authoritative vs client-authoritative).

**Backward compatibility** — Ability to load an older save/data format without corruption, via versioning + migration.

**Base class** — The parent in an inheritance relationship, defining shared data/virtual methods.

**Behavior tree** — Hierarchical AI structure of composites (Sequence, Selector) and leaf actions; more scalable than flat FSMs for complex behavior.

**Boolean-flag soup** — Anti-pattern of controlling behavior via many independent booleans, creating untested implicit states.

**Build/iteration speed** — How fast a change can be made and observed; distinct axis from runtime performance.

**Cache line** — Smallest unit fetched from RAM at once (~64 bytes).

**Cache locality** — Degree to which co-accessed data sits close in memory; central goal of data-oriented design.

**Cache miss / hit** — Whether needed data was (hit) or wasn't (miss, ~60–100ns penalty) already in cache.

**Class / Instance** — A blueprint vs a concrete object created from it.

**Client-side prediction** — Locally simulating a client's own inputs immediately to hide latency, reconciled against the server's authoritative result.

**Code duplication** — Copying logic because inheritance can't share it cleanly; a composition smell.

**Combinatorial explosion** — Rapid growth of subclasses needed to encode combinations of independent traits.

**Command buffer (deferred commands)** — A queue for ECS structural operations (add/remove component, destroy entity) applied after the current system to avoid invalidating live iterators.

**Component** — A self-contained data (and, in EC, behavior) unit attached to an entity.

**Component communication** — How sibling components interact: direct lookup, events, or shared data bus (ECS).

**Component pool / chunk** — Contiguous memory holding all components of one type (or archetype) for cache-friendly iteration.

**Composition** — Assembling behavior from independent pieces rather than inheriting from a parent.

**Conway's Law** — Software architecture mirrors the communication structure of the team that builds it.

**Coupling** — Degree to which code depends on another's internals; tight (fragile) vs loose (interfaces/events, flexible).

**Data-driven design** — Content (stats, layouts, dialogue) lives in external data, read by the engine at runtime.

**Data locality / Data-oriented design (DOD)** — Organizing memory layout around access patterns and CPU cache behavior rather than object abstractions.

**Decoupling** — Reducing inter-module dependencies via interfaces, events, or message queues.

**Delegation** — Forwarding a request from one object to another; how composition is implemented (entity's `update()` calls `movement.update()`).

**Delta compression** — Transmitting only changes to a state value since the last transmission, not the full value.

**Delta time (dt)** — Elapsed real seconds since the last frame; used to make motion frame-rate independent.

**Dependency** — A relationship where one module requires another; explicit one-directional deps are healthy, circular/hidden ones are debt.

**Designer-friendly assembly** — Architecture (typically EC + editor) letting non-programmers assemble objects from components.

**Determinism** — Same initial state + same inputs always produce the same output; required for replays/lockstep.

**Diamond problem** — Multiple-inheritance ambiguity when two parents share a grandparent and both override the same method.

**Draw/Render method** — Per-frame method producing visible output from current state; should be read-only.

**ECS (Entity-Component-System)** — Entities as bare IDs, components as pure data, systems as functions over queried component sets.

**Encapsulation** — Bundling data + behavior and hiding internals behind a public interface.

**EnTT** — Header-only C++17 ECS library, sparse-set or archetype-like storage.

**Entity** — Generally, any distinct game object; in true ECS specifically, a bare numeric ID with no data/logic of its own.

**Entity-component model (EC)** — Container entities holding component objects that carry both data and behavior (Unity GameObject/MonoBehaviour, Godot Node/script).

**Event / Event bus / Message bus** — A notification that something happened; a bus is the global intermediary matching publishers to subscribers with no direct reference between them.

**Event queue / Deferred event** — An event processed later (e.g., next frame) rather than immediately, avoiding re-entrancy bugs.

**Event spaghetti** — Debugging nightmare from events triggering events triggering more events.

**Externalizing content** — Moving data out of source into standalone files editable without recompilation.

**Factory / Configuration** — A data file or function describing which behaviors to assemble, replacing subclassing as the way to create new types.

**Finite State Machine (FSM)** — Finite set of states, guarded transitions, optional enter/exit hooks; always exactly one active state.

**Fixed timestep** — Simulation advancing in constant-size steps via an accumulator, decoupled from render rate.

**flecs** — High-performance C ECS library with a rich query language and relationship support.

**Flyweight pattern** — Multiple instances share one read-only definition object; each instance stores only its own mutable state.

**Fragile base class problem** — Changes to a base class silently breaking subclasses that didn't anticipate the change.

**Frame / Tick** — One full input-update-render cycle; tick sometimes refers specifically to the simulation step.

**Frame rate independence** — Gameplay outcomes are identical regardless of frame rate, via delta-time scaling.

**Game loop** — The central infinite loop driving a real-time game: input, update, render, repeat.

**Game state** — Simulation data (positions, health, inventory) — distinct from application state.

**GameObject** — Unity's entity container in its EC model.

**God class/object** — A class accumulating too many responsibilities.

**Guard (FSM transition)** — A condition that must hold before a transition is allowed.

**Has-a relationship** — Composition: one object holds/uses another rather than being it.

**Heterogeneous list** — A collection of mixed types unified by a shared base type/interface.

**Hierarchical State Machine (HSM)** — FSM where states can contain nested sub-states, reducing transition repetition.

**Hot-reload** — Updating data/scripts while the game runs, without a restart.

**Immediate event** — An event dispatched synchronously; all handlers run before the emit call returns.

**Incremental migration** — Moving to a new architecture piece by piece rather than a full rewrite.

**Inheritance / Inheritance hierarchy** — A class deriving fields/methods from a parent; a tree of such relationships, brittle when deep.

**Input-update-render order** — The canonical, causally-required frame phase sequence.

**Instance** — A concrete object created from a class.

**Interface** — A method contract with no implementation, enabling loose coupling across unrelated class hierarchies.

**Interpolation (networking)** — Smoothing a remotely-owned entity's visual position between received state updates.

**Is-a relationship** — Inheritance's semantic contract; valid only when the child truly shares the parent's full identity (Liskov Substitution Principle).

**Job system** — A scheduler distributing work across threads; ECS systems over disjoint component pools are natural candidates.

**JSON** — Lightweight human-readable data format widely used for game/save data.

**Lag compensation** — Server-side rewind of state to judge hits fairly under latency.

**Liskov Substitution Principle (LSP)** — Subclass objects should be usable wherever the parent type is expected without breaking correctness; deep hierarchies often violate it.

**Local space** — Coordinate system relative to a node's own origin, before parent transforms apply.

**Matrix concatenation** — Multiplying transform matrices to compose their combined effect.

**Mixin** — A reusable behavior unit mixed into a class without being its sole parent.

**Module boundary** — The interface where two subsystems meet, hiding internals and enforcing dependency direction.

**Monotonic time** — A clock that only increases, used for reliable delta-time computation.

**Networking/Replication** — Synchronizing state across machines; architecture affects how tractable this is.

**Observer pattern** — Subject maintains observer list, notifies all on state change, without knowing their concrete types.

**Over-engineering** — Adding complexity/abstraction beyond what the problem requires.

**Parallelism (ECS)** — Systems over disjoint component sets running concurrently across cores.

**Parent-child relationship (scene graph)** — Hierarchical spatial link where a child's transform is relative to its parent's.

**Persistence** — Saving data beyond a session; deciding what to persist vs re-derive.

**Polymorphism** — Same method call producing type-specific behavior depending on the object's real type.

**Prefab / Packed Scene** — A saved, reusable template sub-tree that can be instantiated many times.

**Publish/Subscribe (pub-sub)** — Messaging pattern where publishers emit and subscribers register interest, with no direct reference.

**Pushdown automaton / State stack** — FSM using a stack so states can be suspended (pushed) and resumed (popped) without a fresh enter().

**Query (ECS)** — A declaration of which component types a system needs, resolved to matching archetypes/entities.

**Quaternion** — 4-component rotation representation avoiding gimbal lock.

**Replay / Deterministic replay** — Recording seed + inputs to re-simulate a session identically.

**Resume-driven development** — Choosing tech for its impressiveness rather than fit to the actual problem.

**Rigid taxonomy** — A class hierarchy assuming every object fits predefined categories; breaks on real-world combinations.

**Rollback (networking)** — Rewinding simulation to a confirmed past state and re-simulating forward when a discrepancy is detected.

**Save migration** — Code transforming old-schema save data into the current schema on load.

**Scene / Scene graph** — A level's object collection; the tree structure of parent-child spatial relationships, rooted at world space.

**Schema versioning** — Tagging data/saves with a version number to select the correct migration path.

**Scriptable Object** — Unity's data-as-asset type for designer-facing, code-free content definitions.

**Seam (data and behavior)** — The conceptual boundary between what an object knows and what it does.

**Separation of concerns** — Organizing code so each module has one clear responsibility.

**Serialization / Deserialization** — Converting in-memory state to/from a storable/transmittable format.

**Signals (Godot)** — Godot's built-in, typed observer/pub-sub mechanism.

**Single-responsibility principle (SRP)** — Each module should have one reason to change.

**Snapshot** — A full capture of state at a point in time, used for saves/networking/replays.

**State (FSM)** — One discrete mode the machine can occupy at any given time.

**State pattern** — GoF pattern encoding each FSM state as an object with enter/update/exit, replacing switch statements.

**Strangler fig pattern** — Incremental migration where new code grows around old code, gradually replacing it.

**Struct-of-Arrays (SoA)** — Memory layout giving each field its own contiguous array, maximizing cache utilization for single/few-field iteration.

**System (ECS)** — A function/class querying and operating on entities matching a component signature; contains all logic, holds no state itself.

**Technical debt** — The future cost of a deliberate shortcut; acceptable when explicit and tracked.

**Tick** — Synonym for frame, or specifically the fixed-step simulation update.

**Tight coupling** — Two modules depending on each other's concrete implementations.

**Transform** — Position + rotation + scale locating an object in space, local or world.

**Transform composition** — Combining a chain of parent transforms via matrix multiplication.

**Transition (FSM)** — A directed, guarded edge between two states.

**Tree traversal** — Walking scene graph nodes (typically depth-first) to propagate transforms, cull, or gather render commands.

**Unity DOTS/Entities** — Unity's data-oriented ECS stack: Entities package, Jobs system, Burst compiler.

**Update method** — Per-frame function advancing simulation state; separate from render.

**Variable timestep** — A loop where each update receives the actual elapsed real time, which varies frame to frame.

**Virtual method** — A base-class method overridable by subclasses, dispatched correctly at runtime via vtable lookup.

**World space** — The single global coordinate system all transforms ultimately resolve to.
