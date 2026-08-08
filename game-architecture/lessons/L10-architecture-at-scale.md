# L10 — There Is No One True Architecture: Staff-Level Judgment for Games That Grow

> **The senior engineer's secret**: the right architecture is the cheapest one that survives your actual constraints — genre, team, timeline, and the specific ways your game will change over the next year.

**Tier:** Master  ·  **Lesson handle:** Given a concrete game brief (e.g., a co-op action roguelike with a small team), produce a defensible architecture recommendation — what's OO, what's ECS or hybrid, how state/events/saves/scene-graph fit, where the module seams are — with the tradeoffs and the cheapest path that could be wrong made explicit.

---

## Intuition

Imagine you're a city planner handed a blank map. Someone asks: "Should we use a grid street layout or organic winding roads?" The right answer is: it depends on whether this is a medieval hilltop village or downtown Manhattan. A grid maximizes throughput for cars. Organic roads maximize how naturally people move on foot through uneven terrain. Neither is universally correct.

Game architecture is the same deal. ECS is a grid — regular, cache-friendly, composable, great for density and throughput. Object-oriented hierarchies are organic roads — they follow the natural contours of how humans think about distinct entities with identity and behavior. Scene graphs are zoning laws — they define spatial containment and transform inheritance so that districts move together without explicit coordination.

A staff-level architect doesn't ask "which is best?" They ask: "What does this city actually need to do? Who is building it? How fast does it need to grow? What will hurt most if we get it wrong?" Then they draw a map that uses grids where throughput matters, organic roads where human intuition matters, and clear zoning wherever things need to move together.

The mistake junior architects make is falling in love with one pattern and applying it everywhere. The mistake mid-level engineers make is treating the architecture decision as purely technical. The staff-level move is to recognize that architecture is a sociotechnical choice — it encodes your team's mental model, your iteration speed, your networking approach, your save format, and your runtime performance budget all at once.

---

## What's Actually Happening

### The Three Paradigms Revisited — At Altitude

By now you've climbed nine rungs and built genuine fluency with all three main paradigms. Let's re-examine them from the top of the ladder, where the view is about tradeoffs rather than mechanics.

**Object-Oriented (OO) entity hierarchies** encode game entities as objects with identity, encapsulated state, and virtual behavior. A `Player` is a class. It has a `Health` field, an `Attack()` method, it `extends Character`. The mental model is intuitive: game designers and engineers share vocabulary directly. The cost is that inheritance hierarchies become rigid — you can't bolt on a new combination of traits at runtime without restructuring the class tree, and dense pointer-chasing into heap-allocated objects destroys cache locality when you have thousands of entities.

**Entity-Component-System (ECS)** inverts this. Entities are just IDs. Data lives in components (plain structs). Systems are pure functions that iterate over entities matching a component signature. The mental model is less intuitive at first — a "player" is a set of component memberships, not a named object — but the payoff is extraordinary flexibility (slap any combination of components on any entity) and, when implemented with archetype-based storage, excellent cache performance on large entity counts. The cost is adoption overhead: your team needs to think differently, debugging is harder (no single object to inspect), and some patterns — like a boss with complex scripted behavior — feel awkward as a tangle of systems.

**Hybrid** is what most shipped games actually use. The question isn't "ECS or OO?" — it's "which subsystems benefit from which model?" A common hybrid: ECS for simulation-heavy gameplay (physics, combat, AI pathfinding, projectiles), OO for unique entities with rich scripted behavior (quest NPCs, cutscene actors, UI controllers), and a scene graph for spatial hierarchy and rendering organization.

### Genre Shapes Architecture

Genre is not aesthetic. Genre is a constraint on what your game needs to do at runtime, and runtime needs determine which architectural choices pay off.

**Fast-paced action games with many simultaneous entities** (bullet hells, large-scale RTS, arena shooters, roguelikes with dense enemy counts) stress your simulation loop. Cache-friendly ECS archetype storage for positions, velocities, health, and damage provides real wins here — the difference between a simulation that runs 10,000 entities at 60 fps versus one that stutters at 2,000 is often memory layout, not algorithmic complexity. These genres benefit most from ECS.

**Narrative adventure games and RPGs** often have dozens of unique, individually scripted entities. Each NPC has a dialogue system, a quest state, a reputation score, and behaviors that change based on story flags. These entities don't need to be processed identically by the same system — they need rich, expressive, individual behavior. OO fits naturally. You get inheritance from a `Character` base, specialization per NPC type, and component-style mixins for shared concerns (inventory, conversation) without rebuilding your mental model.

**Platformers and action-adventure games** fall in the middle. The player character is highly complex and unique; enemies may be numerous but follow simple archetypes. A hybrid works well: OO for the player and boss entities, lightweight OO or simple component tables for enemy types.

**Co-op multiplayer games** add a hard constraint: network replication. Every piece of game state that needs to synchronize across clients needs a story for how authority is assigned (who owns this entity? the server? the owning client?), how it replicates (reliable or unreliable? at what frequency?), and how divergence is handled (rollback? interpolation? server-authoritative correction?). This constraint bleeds into architecture. ECS components are naturally serializable — they're plain structs. State that lives in method-local variables or tangled object graphs is hell to replicate. Designs with clean state surfaces (explicit, flat, typed state) tend to be far easier to network than ones where behavior and state are intertwined.

**Roguelikes and procedural games** lean heavily on the data-driven lessons of L09. When content is data (enemy tables, item definitions, room templates), architecture must support runtime instantiation of entities from data without bespoke code per entity type. ECS or a component-based approach with data-driven archetypes makes this natural — an enemy is just "apply these components with these values from this row in the enemy table." An OO hierarchy where each enemy is a class makes adding new enemy types a code-change, not a data-change.

### Team Shape and Conway's Law

Conway's Law states that the architecture of a system tends to mirror the communication structure of the team that builds it. This is not a metaphor — it's a reliable empirical observation. If your team has a "gameplay programmer" and a "graphics programmer" who rarely talk, you will get a codebase where gameplay and graphics are loosely coupled (good) but integrated via a narrow, poorly designed interface (bad). If your team has no dedicated networking engineer, you'll get a game where networking was bolted on late by someone who didn't design for it from the start.

The practical implication: **your architecture should match your team's expertise and communication topology, not just the technical ideal.** A five-person indie team does not have the staffing to adopt Unity DOTS/ECS correctly from scratch. DOTS requires understanding jobs, Burst, blittable types, structural changes, and the entity debugger. The ramp-up cost for a five-person team starting their first ECS project is measured in months of reduced productivity. If the game doesn't genuinely need 10,000 simultaneous simulated entities, that cost may never pay off. A hybrid approach using Unity's MonoBehaviour-based GameObjects with careful performance profiling and targeted ECS adoption for the hot path (if it ever materializes) is often the right call for small teams.

A 30-person studio with dedicated engine programmers who already know DOTS? ECS from day one is defensible.

**The rule:** your architecture is only as good as your team's ability to use it correctly under deadline pressure. An architecture that is theoretically superior but consistently misused is worse than an architecture that is theoretically suboptimal but consistently applied correctly.

### Module Boundaries and Dependency Direction

At scale, the single most important architectural property is not which paradigm you use — it's whether your dependencies point in a consistent direction. This is the core idea behind layered architecture and dependency inversion.

A dependency exists whenever module A needs to know about module B to compile or run. Dependencies in the wrong direction create coupling that makes the codebase fragile: changing B breaks A even when you didn't intend to. The fix is to establish a clear "dependency direction rule" and enforce it.

A common direction rule for games:
- **Core/Engine layer**: math, platform abstractions, asset loading, memory — no game-specific knowledge. Nothing depends on gameplay code.
- **Simulation layer**: ECS world or entity manager, physics, AI, game rules — depends on core, but not on rendering or UI.
- **Rendering layer**: depends on the simulation layer's state (read-only component data), but not on game rules directly.
- **UI layer**: depends on simulation state, reads game events, depends on rendering for display.
- **Game-specific layer**: level scripts, quest logic, specific game rules — depends on simulation primitives, not on each other.

When dependencies go the wrong way — when a simulation system imports a UI widget, or when the renderer directly mutates gameplay state — you've lost the ability to reason about or test systems in isolation. Enforcing dependency direction is the architectural discipline that pays the highest long-term dividend.

Module boundaries should be drawn at the seams where team ownership changes, where swap-out probability is highest (e.g., the renderer is more likely to be switched than the physics integration), and where the cost of coupling is highest (networked state, serialization targets).

### When Scene Graphs Are Right (and When They're Not)

Scene graphs shine when you need hierarchical spatial relationships: a gun that moves with a hand that moves with an arm that moves with a torso. They also shine for rendering organization — culling, batching, and transform propagation are naturally expressed as graph traversal. Scene graphs are the right tool when you need transforms to compose and when the parent-child relationship has a clear, stable meaning.

Scene graphs become a liability when:
- Gameplay logic is entangled with scene graph position. If your AI is directly modifying scene node positions instead of working through a simulation layer, you've merged concerns that should be separate.
- Your scene graph becomes a dumping ground for component attachment, turning every node into a bloated object. This is the "fat node" problem in Unity: a GameObject with 20 MonoBehaviours attached becomes its own implicit entity system with no enforceable structure.
- You use scene graph hierarchy as a substitute for proper data modeling. Representing a "team" as a parent node with "unit" child nodes seems intuitive but couples spatial relationships to logical grouping — these two concerns often need to diverge.

The right model: the scene graph owns spatial hierarchy and rendering organization. Gameplay logic owns entity relationships. These are separate graphs. They reference each other but don't collapse into one.

### Networking, Authority, and Architectural Implications

Multiplayer adds a dimension that reshapes every other decision. At a high level, you need to decide early:

**Who has authority over each piece of state?** In a server-authoritative model, the server is the source of truth. Clients send inputs; the server simulates; clients receive state updates. This prevents cheating but requires careful latency handling (interpolation, client-side prediction, rollback). In a client-authoritative model (used for player-owned state in many games), clients own their state and the server reconciles conflicts. This is simpler but cheat-prone.

**How does your architecture support replication?** Systems with clean, flat, typed state surfaces (ECS components, data-oriented structs) replicate naturally — you can delta-compress component arrays, snapshot archetypes, and transmit diffs. Systems where state is scattered across object methods, C# properties with side effects, or deeply nested class hierarchies require significant marshaling work to replicate.

```csharp
// Unity Netcode for GameObjects — server-authoritative enemy health
public class EnemyHealth : NetworkBehaviour
{
    public NetworkVariable<int> CurrentHp = new(100);

    public void ApplyDamage(int amount)
    {
        if (!IsServer) return;   // only the authoritative side may write
        CurrentHp.Value -= amount;
    }
}
```

**When do you decide?** The costly mistake is deciding "we'll add multiplayer later" and building an architecture where state is completely intertwined with rendering, UI, and platform concerns. Retroactively extracting simulation state for replication is one of the most expensive refactors in game development. Even if multiplayer is a stretch goal, a "simulation first" architecture — where the simulation can run headlessly, driven by pure inputs, producing explicit state outputs — is the right foundation. This also enables deterministic simulation for testing and replay systems.

### Build Speed, Iteration Speed, and Runtime Performance

These three desiderata are frequently in tension, and a staff-level engineer makes their prioritization explicit.

**Iteration speed** is how quickly a change in code or data produces a visible result you can test. Scripting languages (Lua, GDScript, C#) reload faster than compiled native code. Data-driven systems (L09) let designers iterate without programmer involvement. ECS with a clear system graph can support hot-reload of individual systems. Monolithic architectures with tight coupling slow iteration because any change requires full recompile and restart.

**Build speed** is a CI/CD and compile-time concern. Massive header files, circular dependencies, and template-heavy code all slow builds. In large C++ codebases, build times measured in tens of minutes are a real productivity killer. Forward declarations, explicit module boundaries, precompiled headers, and careful dependency management are the tools here. C# (Unity, Godot's C# binding) has better compilation model ergonomics for mid-size teams. GDScript (Godot) is interpreted and builds instantly.

**Runtime performance** is frame budget and memory. ECS with archetype-based component storage and SIMD-optimized systems wins here for bulk simulation. But "wins" only matters if you've actually profiled and found the bottleneck. Most games are not bottlenecked by entity iteration — they're bottlenecked by draw calls, GPU overdraw, asset streaming, or shader complexity. Optimizing entity iteration when your bottleneck is elsewhere is wasted effort and added complexity.

The staff-level rule: **profile before you optimize, and design for iteration speed early, performance optimization later.** The exception is if your genre and scope (a large-scale RTS, a bullet-hell engine) make it obvious at design time that you'll hit performance limits.

### Over-Engineering and Resume-Driven Development

Resume-driven development (RDD) is the habit of choosing technologies, patterns, and architectures because they look impressive on a portfolio or are interesting to the engineer, rather than because they solve the problem at hand. It's pervasive and insidious.

Signs of RDD in game architecture:
- Adopting ECS on a 10-entity puzzle game because "it's what professionals use."
- Building a custom data-driven scripting VM because "Unity's Playables don't give me enough control" — before shipping a single feature.
- Implementing a full event bus with priority queues and middleware when a simple callback list would do.
- Adding a dependency injection framework because "it's best practice" — to a 3-person indie game.

The cost is always the same: complexity that slows the team, makes onboarding harder, produces bugs in infrastructure rather than features, and delays the thing that actually matters — delivering a fun, shippable game.

The antidote is asking: "What is the simplest architecture that could support what we need to build in the next six months?" Architecture should be grown, not designed complete upfront. Start simple. Extract patterns when they hurt. Add infrastructure when the pain is real.

### Incremental Migration: You Don't Have to Do It All at Once

Real production codebases are never greenfield. You inherit a codebase with technical debt, a genre-legacy architecture that made sense at the time, and a team that has built muscle memory around the existing patterns. The question is rarely "should we use ECS?" and more often "we have a MonoBehaviour-based codebase and we're hitting performance limits in simulation — what do we do now?"

The answer is almost always incremental migration rather than big-bang rewrite. Big-bang rewrites in game development have a terrible success rate: you lose momentum, you re-discover design decisions the original code encoded implicitly, and you ship late. Incremental migration means:

1. Identify the specific subsystem where the pain is real (say, AI pathfinding at scale).
2. Extract that subsystem behind a clean interface that the rest of the codebase talks to.
3. Re-implement the subsystem using the better approach (e.g., ECS-based pathfinding) behind the same interface.
4. Test that the behavior is equivalent.
5. Repeat for the next hot spot.

This is the strangler fig pattern applied to game architecture. You grow the new structure around the old one, gradually replacing it, until the old code is gone.

### Technical Debt as a Deliberate Choice

Technical debt is not a failure state. It is a tradeoff: you make a suboptimal technical choice now in exchange for speed, and you commit to paying it back later. The problem is not debt — it's invisible debt, debt you didn't realize you were taking on, or debt without a repayment plan.

At the staff level, you make debt explicit. You say: "We're hardcoding the level-loading logic for now because we need this playable in two weeks. This will need to be refactored before we add level streaming. I'm putting a ticket on the backlog." That's intentional debt. It's different from: "We copied this code in six places because we were rushing," followed by six months of forgetting it.

The architecture recommendation you produce for a game brief should include explicit debt: the choices that could be wrong, the bets you're making, and the cheapest path that would let you course-correct if you're wrong.

---

## The Workflow (copy this)

When given a game brief, produce an architecture recommendation by working through these steps in order.

**Step 1: Extract the constraints.**
Read the brief for: genre and scale (how many entities? what kind of gameplay?), team size and expertise (experienced with ECS? Unity-first? new to networking?), timeline (prototype in 2 weeks? ship in 18 months?), multiplayer requirements (single-player, co-op, competitive?), platform targets (console? mobile? PC?), and expected change surface (procedural content? lots of new enemy types? live-service updates?).

**Step 2: Identify the performance-critical simulation axis.**
What is the largest N this game needs to simulate per frame? Hundreds of entities? Thousands? Tens of thousands? This determines whether cache-efficient ECS archetype storage pays off at all. If N < 500 under normal gameplay conditions, ECS performance benefits are unlikely to materialize in a way players notice. If N > 5,000, ECS is strongly motivated on performance grounds alone.

```mermaid
flowchart TD
    A["How many entities must update per frame?"] -->|"< 500"| B["OO is fine — ECS overhead not worth it"]
    A -->|"500-5000"| C{"Is the hot path profiled as the bottleneck?"}
    A -->|"> 5000"| D["ECS or archetype storage strongly motivated"]
    C -->|"No"| B
    C -->|"Yes"| E["Hybrid: ECS for the hot subsystem, OO elsewhere"]
```
*A rough triage for OO vs ECS vs hybrid — a starting question, not a substitute for actually profiling.*

**Step 3: Map entity types to paradigm.**
List the major entity categories in the game. For each, ask: Is this a "bulk" entity (many instances, similar behavior, needs fast iteration)? → ECS or lightweight component table. Is this a "unique" entity (one or few instances, complex scripted behavior, deep identity)? → OO. Is this a scene hierarchy concern (spatial containment, transform composition, culling)? → scene graph node.

**Step 4: Draw the module seams.**
Identify the major subsystems: simulation, rendering, audio, UI, networking, persistence/saves, content/data-loading. Draw dependency arrows. Enforce that arrows point consistently: platform/core → simulation → rendering/audio/UI → game-specific. Identify any cross-cutting concerns (input, event bus, asset handle registry) and decide whether they live as services or as ECS resources.

**Step 5: Design the state surface.**
For each major piece of mutable game state, ask: Who owns it? Who reads it? Who writes it? How does it save? How does it replicate (if multiplayer)? State that needs to replicate must be flat, typed, and serializable. State that needs to save must be separable from the entities that use it (the data-driven lessons of L09 apply here directly).

**Step 6: Make the event story explicit.**
How do subsystems communicate without coupling? Define the event types that cross module boundaries. Decide whether you use a global event bus, direct callbacks, or ECS-native component tags/events. Keep the story simple: an event bus with too many event types becomes an implicit coupling graph that's harder to reason about than direct dependencies.

**Step 7: State your bets and cheapest exit.**
For the three biggest architectural choices you're making, state: "We're betting that X. If we're wrong, the cheapest fix is Y, and it would cost approximately Z." This isn't pessimism — it's the mark of a senior engineer who has shipped enough projects to know that some bets don't pay off.

---

## Produce the Artifact

Here is a worked example. The brief: **a co-op action roguelike for two players, small team of four engineers, 18-month timeline, PC-first with possible console later, procedurally generated rooms, 50-200 enemies on screen simultaneously, no live service plans.**

Walk through the steps above and produce a written recommendation:

---

**Brief: Co-op Action Roguelike, 4-person team, PC/console, 200 enemies, 18 months**

**Constraint extraction:**
- Genre: co-op action roguelike. High enemy density (up to 200), procedural room generation, co-op networking.
- Team: 4 engineers. Assume Unity-familiar. No dedicated networking engineer.
- Timeline: 18 months. Prototype needed in ~2 months.
- Multiplayer: co-op, 2 players. Network authority model TBD but co-op usually client-hosted with one client as "server" or relay-based.
- Change surface: new enemy types added frequently (roguelike requires breadth of content), room templates added as data.

**Performance-critical axis:**
200 enemies simultaneously. This is moderate density — definitely non-trivial, but well within what a well-organized MonoBehaviour approach can handle if enemy update logic is lean. Not 10,000. ECS archetype storage is not strictly necessary for correctness at this scale, but is motivated if AI update + physics queries dominate frame time.

**Recommendation: Hybrid architecture.**

Use Unity GameObjects (MonoBehaviour) for player characters, boss entities, and interactive world objects — these are unique, complex, individually scripted. Use a lightweight custom component table or Unity DOTS for enemies: enemies are bulk entities, predominantly read by the same systems (movement, combat resolution, death handling), and new types are added as data rows, not new classes.

Concretely: define an `EnemyData` ScriptableObject (type, stats, movement pattern ID, loot table). At runtime, enemies are instantiated from this data and registered into an `EnemyManager` that maintains contiguous arrays of enemy state (position, health, status effects, velocity). Enemy update happens in a single `EnemyManager.Tick()` loop over these arrays — cache-friendly without full DOTS adoption. Rendering uses Unity's `Graphics.DrawMeshInstanced` for enemy meshes to batch draw calls.

**Module seams:**
- `Core`: math helpers, asset loading, platform abstraction. No game logic.
- `Simulation`: `EnemyManager`, `CombatSystem`, `ProjectileManager`, `StatusEffectSystem`, `PlayerController`. Owns all mutable gameplay state. No direct Unity rendering calls.
- `NetworkSync`: thin layer over Unity Netcode for GameObjects (NGO). Receives inputs from clients, applies to simulation. Replicates simulation state (enemy positions, health, player state) to clients. Simulation layer exposes explicit state structs for this.
- `RoomGraph` / `ProcGen`: procedural generation produces `RoomDefinition` data (which enemies, which props, connections). Does not directly spawn — hands off to a spawner in simulation.
- `Rendering`: reads simulation state, drives Unity scene objects. One-way dependency: rendering reads simulation, simulation does not read rendering.
- `UI`: reads from simulation state (player health, status, inventory). Driven by events from simulation.
- `SaveSystem`: serializes simulation state to disk. Uses the data-driven enemy/item definitions (L09) to reconstruct state from IDs rather than serializing live objects.

**State surface:**
Player state owned by owning client, replicated to peer and server. Enemy state server-authoritative (the "host" client is server in NGO's listen-server model). Replication: enemy positions replicate via NGO's `NetworkTransform` with interpolation; health and status replicate via `NetworkVariable`. Save: player loadout, room seed, run state (floor number, items collected) persisted to disk as JSON referencing data IDs.

**Event story:**
Use a simple typed event bus with a small, well-defined set of cross-module events: `EnemyDiedEvent`, `PlayerDamagedEvent`, `RoomClearedEvent`, `ItemPickedUpEvent`. Systems subscribe at initialization. No wildcard subscriptions. Events carry value-type payloads only — no live object references in event data (simplifies networking and testing).

**Bets and cheapest exits:**

1. We're betting that 200 enemies in a contiguous array with instanced rendering fits our frame budget at 60 fps without full DOTS. If we're wrong, the cheapest fix is to migrate `EnemyManager`'s update loop to a Unity Job + Burst — the data layout is already correct for this because we kept state in flat arrays. Cost: one sprint.

2. We're betting NGO's listen-server model is "good enough" for two-player co-op with a relay. If we're wrong (latency is unacceptable, or we need dedicated servers), the cheapest fix is to swap NGO for a different transport behind the `NetworkSync` interface. Cost: two to three sprints. We've isolated networking behind a module boundary, so simulation is unaffected.

3. We're betting ScriptableObject-based enemy definitions give designers enough expressiveness without a visual scripting tool. If designers need more complex behavior scripting, the cheapest fix is to add a behavior tree per enemy type using an off-the-shelf library (e.g., Behavior Designer or NodeCanvas). This plugs into `EnemyManager`'s update loop without restructuring the architecture. Cost: one to two sprints.

---

That is the artifact the lesson handle asks for. Now produce one yourself, from a brief you write or are given. The quality check is: can you defend every choice with a tradeoff, and can you name the cheapest correction if each bet fails?

---

## Pitfalls

**1. Adopting ECS because it's the "professional" choice, not because the game needs it.**
A turn-based puzzle game with 30 entities has no meaningful performance benefit from ECS archetype storage. The adoption cost — team ramp-up, unfamiliar debugging, structural change overhead — is real. The payoff is not.
*Fix:* Measure N (entity count at peak) and identify the actual frame budget pressure before choosing ECS. If you haven't profiled and found a bottleneck in entity iteration, don't optimize it.

**2. Building the "perfect" architecture before building any game.**
Spending the first two months designing module interfaces, event systems, and component registries produces zero gameplay. You also can't know what the architecture needs to support until you've built enough of the game to discover the real pain points.
*Fix:* Build a playable vertical slice first using the simplest architecture that works. Refactor toward a better architecture as real pain materializes.

**3. Letting the scene graph become the entity model.**
Every Unity developer has seen a hierarchy where the scene graph IS the entity system: prefabs with 15 nested child objects representing "slots" for weapons, VFX, hitboxes, UI health bars. This collapses spatial hierarchy and logical structure into one tangled graph.
*Fix:* Scene graph owns spatial/rendering hierarchy. Logical entity relationships live in your simulation layer's explicit data structures. These two graphs may reference each other but should not be the same graph.

**4. Adding networking as an afterthought.**
"We'll figure out the netcode later" is one of the most expensive sentences in game development. State scattered through object methods, rendering tightly coupled to simulation, non-deterministic random number usage, frame-dependent physics — all of these become multi-month refactors when you try to add multiplayer.
*Fix:* Even if multiplayer is a stretch goal, design a simulation layer that can run headlessly, takes pure inputs, and produces explicit typed state outputs. This costs little upfront and saves enormous pain later.

**5. Drawing module seams at the wrong level of granularity.**
Either too coarse (one giant "Game" module) or too fine (50 micro-modules for 5 engineers). Too coarse: no isolation, everything coupled to everything. Too fine: overhead of managing interfaces between tiny modules exceeds the benefit.
*Fix:* Draw seams where ownership changes (different engineers or different concerns), where swap-out probability is meaningful (renderer could change, physics library could change), and where the coupling cost is highest (networking, saves).

**6. Treating technical debt as shame rather than a ledger.**
Unacknowledged debt is what kills projects. Engineers who are ashamed of shortcuts don't put them on the backlog. They stay hidden until they cause a production incident or a six-week refactor with no visible player-facing output.
*Fix:* Every deliberate shortcut gets a backlog ticket at the time it's made. The ticket describes what was done, why, and what "paid off" looks like. Debt is a tool. Invisible debt is a liability.

**7. Ignoring Conway's Law when proposing architecture.**
Proposing a beautiful layered architecture with six discrete modules to a team of two people who work on everything simultaneously will produce a system where the module boundaries are ignored in practice, because the communication overhead of honoring them is too high for a two-person team.
*Fix:* Match module count and formality of interfaces to team size and communication topology. A two-person team needs maybe three modules with informal interfaces. A twenty-person team needs explicit interface contracts and build-enforced dependency rules.

**8. Choosing save/replication format last.**
Save format and replication format are downstream of state surface design. If you design your simulation without thinking about how state will be serialized, you'll end up retrofitting serialization into code that wasn't written to support it — which means marshaling, reflection hacks, or manual serialization of deep object graphs.
*Fix:* Design your primary game state as explicitly serializable data from the start. Flat structs with value types. IDs that reference data definitions, not live object pointers. The save system (L09) and the replication system both read the same state surface.

---

## Terms Used

- **Archetype (ECS)**: a unique combination of component types; ECS implementations store all entities sharing an archetype in contiguous memory for cache efficiency.
- **Authority (networking)**: the designated owner of a piece of game state; only the authoritative party may modify it, preventing conflicts and enabling cheat-prevention.
- **Big-bang rewrite**: replacing a system or codebase all at once rather than incrementally; high risk of losing implicit design knowledge and shipping late.
- **Client-side prediction**: a networking technique where the local client simulates its own inputs immediately (without waiting for server confirmation) to hide latency, then reconciles against the server's authoritative result.
- **Conway's Law**: the observation that systems tend to mirror the communication structure of the organizations that produce them.
- **Dependency direction rule**: a convention that specifies which modules may import or reference which other modules, typically enforced via linter rules or build system configuration.
- **Delta compression**: transmitting only the changes to a state value since the last transmission, rather than the full value; important for efficient replication of frequently-updated state.
- **Deterministic simulation**: a simulation where the same inputs always produce the same outputs regardless of platform or timing; enables replay, lockstep networking, and reproducible testing.
- **Graphics.DrawMeshInstanced (Unity)**: a Unity API that renders many instances of the same mesh in a single draw call using GPU instancing; effective for large numbers of identical or near-identical objects.
- **Headless simulation**: a simulation layer that can run without a renderer or display attached; enables server-side simulation, automated testing, and replay.
- **Incremental migration**: replacing or upgrading part of a system while the rest continues to function, rather than rewriting the whole system at once.
- **Interpolation (networking)**: smoothing the visual position of a remotely-owned entity between received state updates to avoid jitter.
- **Listen-server**: a networking topology where one of the players' clients also acts as the game server; simpler than dedicated servers but gives the host a latency advantage.
- **Module seam**: the boundary between two modules; defined by the interface through which they communicate and the direction of their dependency.
- **NGO (Unity Netcode for GameObjects)**: Unity's first-party networking library; provides NetworkVariable, NetworkTransform, RPCs, and a listen-server/relay model.
- **NetworkVariable (NGO)**: a typed value that automatically replicates from server to clients when it changes.
- **NetworkTransform (NGO)**: a component that automatically replicates a GameObject's transform (position, rotation, scale) over the network.
- **Over-engineering**: adding complexity, abstraction, or infrastructure beyond what the actual problem requires.
- **Relay (networking)**: a server that forwards packets between clients without simulating the game; reduces NAT traversal issues in peer-to-peer topologies.
- **Resume-driven development (RDD)**: choosing technologies or architectures based on their impressiveness for a portfolio rather than their fitness for the problem.
- **Rollback (networking)**: a technique where the simulation rewinds to a confirmed past state and re-simulates forward when a discrepancy is detected; used in fighting games and fast-paced action games to handle latency without visible jitter.
- **ScriptableObject (Unity)**: a Unity asset type used to store data definitions outside of scene objects; commonly used for data-driven entity archetypes (enemies, items, abilities).
- **Server-authoritative**: a networking model where the server holds the canonical game state and clients receive updates from it; prevents cheating at the cost of requiring latency-handling techniques.
- **Strangler fig pattern**: an incremental migration strategy where new code "grows around" old code, gradually replacing it without a big-bang rewrite.
- **Structural change (ECS)**: an operation that changes an entity's archetype (adding or removing components), requiring memory reallocation and re-bucketing; expensive in tight loops.
- **Technical debt**: a deliberate shortcut made in code that will need to be corrected later; acceptable when made explicitly and tracked.
- **Vertical slice**: a fully playable segment of a game that exercises all major systems end-to-end; used to validate architecture and demonstrate feasibility before full production.

---

## Going Deeper

You have climbed ten rungs. The artifact you can produce — a defensible, tradeoff-explicit architecture recommendation from a game brief — is genuinely a staff-level skill. Here is how to keep growing after the guide ends.

**Practice the artifact repeatedly.** Take real game announcements or shipped games (indie or AA) and reverse-engineer what their architecture probably is. What's ECS? What's OO? Where are the module seams? Where did the networking decisions constrain the design? Read post-mortems — GDC talks, Gamasutra (now Game Developer) post-mortems, indie dev blogs. Experienced engineers write honestly about what they got wrong.

**Read primary sources.** Mike Acton's "Data-Oriented Design and C++" GDC 2014 talk is the canonical case for data orientation in games. The Unity DOTS documentation explains archetype-based ECS concretely. The Unreal Engine documentation on `AActor`, `UActorComponent`, and the subsystem architecture shows how a major commercial engine makes hybrid choices. "Game Programming Patterns" by Robert Nystrom (free online) catalogs the patterns you've been learning with clear tradeoffs.

**Study networking deeply.** Glenn Fiedler's "Gaffer on Games" articles (now at gafferongames.com) on client-server architecture, lag compensation, and deterministic simulation are the best technical writing on game networking available. If your games will ever be multiplayer, this reading is non-negotiable.

**Build something that stresses your architecture.** You don't fully understand the tradeoffs of ECS until you've hit a structural-change hotspot in a tight loop and had to redesign around it. You don't fully understand networking until you've debugged a desync. Build a small game in each paradigm. Let the pain teach you what no tutorial can.

**Become your own architecture coach.** The habit of the staff-level engineer is retrospective practice: after every major feature or system you build, ask yourself — what was the right abstraction level? Where did my module seams hold? Where did they leak? What debt did I create and is it on the backlog? What would I do differently? This loop, run honestly and consistently over a career, produces judgment that books and guides cannot fully substitute for.

The thing that separates a senior engineer from a staff engineer is not deeper knowledge of any single technique — it's the ability to look at a novel problem and produce a defensible answer that accounts for the team, the timeline, the unknowns, and the cost of being wrong. You have the conceptual toolkit. The rest is reps.

Architecture is not a destination. It's a discipline you practice every day you ship code.
