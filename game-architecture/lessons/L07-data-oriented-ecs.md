# L07 — Thinking in Tables: Data-Oriented Design and the Real ECS

> **The CPU is the bottleneck you never see coming**: most "slow game" problems are not algorithm problems — they are memory problems, and restructuring your data around how the CPU reads memory changes everything.

**Tier:** Advanced  ·  **Lesson handle:** Express a movement update as a true ECS system that queries all entities with Position and Velocity and iterates them over contiguous arrays, and explain — qualitatively — why this memory layout is friendlier to the CPU cache than a list of polymorphic objects.

---

## Intuition

Imagine you run a warehouse that fills orders. Every order needs a "weight" and a "destination zip code" field read off a slip of paper. But the slips are scattered across 10,000 filing cabinets, one slip per cabinet. You walk to cabinet 1, read the weight and zip, write it down, then walk to cabinet 2 — across the room — and repeat. By the time you have processed 500 orders your legs are worn out and you have spent almost all your time walking, not working.

Now imagine someone reorganized the warehouse. All 10,000 weights are written in a single ledger, column A. All 10,000 zip codes are in the same ledger, column B. You sit down, drag a finger down column A, then column B, process all 10,000 orders, and go home early.

That reorganization — from one-object-per-cabinet to one-column-per-field — is the essence of data-oriented design (DOD). The CPU is the warehouse worker. Its "legs" are the memory bus. Its "filing cabinet walks" are cache misses. Its "ledger columns" are contiguous arrays. Everything else in this lesson is a consequence of that one insight.

---

## What's Actually Happening

### The CPU Cache, Briefly and Honestly

Modern CPUs run at several gigahertz. Main RAM (DRAM) responds in roughly 60–100 nanoseconds. A 3 GHz core can execute hundreds of instructions in the time it takes RAM to deliver a single 64-byte chunk of data. To avoid starving the core, hardware designers added small, fast on-chip memory called caches: typically L1 (32–64 KB, ~1 ns), L2 (256 KB–1 MB, ~4 ns), and L3 (4–32 MB, ~12 ns).

The key rule: **caches work in cache lines, not in bytes**. When the CPU reads a single byte from RAM, the hardware actually fetches the entire surrounding 64-byte block (a cache line) and stores it in L1. If the next memory access falls inside that same 64-byte block, it is served instantly from L1. If it falls outside — if the next thing you need is in a completely different part of RAM — the CPU must go out to RAM again (a **cache miss**), paying the full 60–100 ns penalty.

This has a profound consequence for game code: if you structure your objects so that "the next thing you will process" is always in the same (or the immediately adjacent) cache line, almost every access is a hit and the game flies. If your objects are scattered across memory, almost every access misses and the game crawls — even though your algorithms are textbook-correct.

### Object-Oriented Games and Their Hidden Cost

In L01–L06 you built a scene graph where nodes own their children, components live on GameObjects, and polymorphic virtual functions dispatch logic. This is comfortable and expressive. But it has a structural memory problem.

Consider a classic entity:

```
// Pseudocode: typical OOP entity
class Enemy {
    Position position;       // 8 bytes
    Velocity velocity;       // 8 bytes
    Health health;           // 4 bytes
    Sprite sprite;           // pointer, 8 bytes → off to heap
    AIBrain brain;           // pointer, 8 bytes → way off to heap
    SoundEmitter sound;      // pointer, 8 bytes → somewhere else
    // ... more fields
};
```

When you allocate 1,000 enemies with `new Enemy()`, each one lands wherever the allocator finds room. Their `position` and `velocity` fields — the only things your movement system actually cares about — are spread across thousands of random heap locations, interleaved with health values, sprite pointers, AI data, and sound data you are not touching this frame.

During the movement update, the CPU fetches an enemy's position (cache miss, load 64 bytes), reads 8 bytes, fetches its velocity (possibly another miss), reads 8 bytes, writes back, then moves to the next enemy — which is probably hundreds of bytes away in a completely different cache line. You are paying a cache miss tax on almost every entity. With 1,000 entities the waste is noticeable. With 10,000 it becomes the dominant cost of your frame.

### Array of Structs vs. Struct of Arrays

There are two fundamental ways to lay out a collection of records in memory.

**Array of Structs (AoS)** is what you get with `std::vector<Enemy>` or `Enemy[]`. The fields of each record sit adjacent to each other:

```
Memory layout (AoS):
[pos₀][vel₀][hp₀][sprite₀][pos₁][vel₁][hp₁][sprite₁][pos₂]...
```

When you iterate to update positions, every 64-byte cache line you load also contains velocity, health, sprite, and every other field — most of which you are not reading. You are wasting roughly 75% of each cache line you fetch.

**Struct of Arrays (SoA)** separates each field into its own contiguous array:

```
Memory layout (SoA):
positions[]:  [pos₀][pos₁][pos₂][pos₃]...[pos₉₉₉]
velocities[]: [vel₀][vel₁][vel₂][vel₃]...[vel₉₉₉]
healths[]:    [hp₀][hp₁][hp₂][hp₃]...[hp₉₉₉]
```

Now when the movement system iterates, it reads `positions[0]`, `positions[1]`, `positions[2]`, `positions[3]` — all packed into consecutive cache lines. Then it reads `velocities[0]` through `velocities[3]` — same story. Every byte fetched is a byte used. Cache utilization approaches 100%. The hardware prefetcher (a circuit that predicts you will keep reading forward and pre-fetches the next cache lines before you ask) kicks in automatically because your access pattern is perfectly linear and predictable.

This is the foundational idea of data-oriented design: **organize data around access patterns, not around conceptual objects**.

### The True ECS Model

The Entity-Component-System pattern, at its purest, is a direct application of SoA thinking to game architecture. It has three concepts that are simpler and stricter than what most "ECS-like" engines actually implement:

**Entity = a bare numeric ID.** Nothing more. An entity is not an object. It is not a node. It is not a class instance. It is an integer — say, `uint32_t entity_id = 42` — that serves as an index key into component storage. It carries no data itself. It has no methods. It is a row number in a set of tables.

**Component = plain data, nothing else.** A component is a value type (struct, record, POD) containing only data relevant to one concern. A `Position` component might be just two floats. A `Velocity` component might be two floats. A `Health` component might be one integer. Components contain no game logic, no virtual functions, no references back to other systems. They are passive records.

**System = a function that queries for entities possessing certain components and operates on them.** A movement system does not iterate over "all enemies" or "all players." It queries for "all entities that have both a Position and a Velocity" and updates every such entity identically. The system does not care what kind of entity it is processing. It just reads Velocity, adds it to Position, and writes Position back. That's it.

The ECS runtime's job is to store each component type in its own contiguous array, answer queries like "give me all entities with both Position and Velocity" efficiently, and hand iterators over the matching data to systems.

### Archetypes: The Standard Implementation Strategy

Naive SoA would mean one giant array per component type, with holes wherever an entity lacks that component. Queries would require checking masks and skipping holes — messy and hard to vectorize.

Real ECS runtimes (Unity DOTS/Entities, Bevy, flecs, EnTT's "group" storage) solve this with **archetypes**. An archetype is a unique combination of component types. Every entity belongs to exactly one archetype — the archetype matching its current set of components.

Example archetypes:
- Archetype A: {Position, Velocity, Health} — all moving characters with health
- Archetype B: {Position, Sprite} — static decorations
- Archetype C: {Position, Velocity, Sprite, AIBrain} — AI enemies

Within each archetype, each component type is stored in a separate, fully packed, contiguous array. All entities in Archetype A have their Position values sitting in one tightly-packed array, their Velocity values in another, and their Health values in another — no gaps, no holes.

When the movement system runs a query for {Position, Velocity}, the runtime finds every archetype that contains both types (A and C in the example above) and hands the system an iterator over each archetype's Position and Velocity arrays in turn. The system sees fully contiguous data with no branching, no null checks, no virtual dispatch.

Adding a component to an entity (say, giving a decoration a Velocity so it starts moving) means migrating that entity from its current archetype to the archetype that includes the new component. The runtime copies the entity's component data to the new archetype's arrays and patches up the index. This is an O(components) operation and happens rarely relative to per-frame updates, so the amortized cost is fine.

### Queries

A query is a declaration of what component types a system needs. Most ECS APIs express this as a filter on component type sets:

```
// Pseudocode — style similar to Bevy (Rust) or flecs (C)
query<Position, Velocity>()        // all entities with both
query<Position, Velocity>().without<Frozen>()  // exclude frozen entities
```

The runtime resolves queries at startup or on-demand by scanning the archetype registry and building a list of matching archetype chunks. During the update loop, it iterates through those chunks, feeding each system tightly-packed slices of data with no per-entity branching.

### Systems and Parallelism

Because systems declare their data needs up front via queries, the runtime knows which systems read and which systems write each component type. Two systems that do not share any writable component can safely run in parallel on different threads. This is the ECS parallelism story: you do not manually manage threads; you declare data dependencies and the scheduler figures out which systems can overlap.

In Unity DOTS, this is expressed via `IJobChunk` or `IJobEntity`, and the dependency graph is built automatically from the component read/write declarations. Bevy's scheduler does the same thing by inspecting system parameters at startup. flecs calls this "system scheduling" and can pipeline non-conflicting systems into parallel stages.

This is a fundamentally different concurrency model from L06's event bus: events decouple producers from consumers but do not inherently tell you which systems can run simultaneously. ECS's data-declaration model gives the scheduler the information it needs to parallelize without you writing a single mutex.

### Real Libraries and Engines

It is worth naming what actually exists so you can read real documentation:

**Unity DOTS / Unity Entities** (C#): Unity's high-performance stack. Uses archetypes, `IComponentData` (plain structs), and `ISystem`/`SystemBase` for systems. Queries use `EntityQuery`. Leverages the Burst compiler (which compiles jobs to optimized native code) and the Job System for parallelism. The learning curve is steep but the throughput gains for simulation-heavy games are substantial.

```csharp
// Unity DOTS — IComponentData is plain data; ISystem holds the logic
public struct Position : IComponentData { public float3 Value; }
public struct Velocity : IComponentData { public float3 Value; }

[BurstCompile]
public partial struct MovementSystem : ISystem
{
    public void OnUpdate(ref SystemState state)
    {
        foreach (var (pos, vel) in SystemAPI.Query<RefRW<Position>, RefRO<Velocity>>())
            pos.ValueRW.Value += vel.ValueRO.Value * SystemAPI.Time.DeltaTime;
    }
}
```

**Bevy** (Rust): An open-source game engine built entirely around ECS. Entities are `u32` IDs. Components are any Rust type that implements `Component`. Systems are plain Rust functions whose parameters declare their queries. The scheduler auto-parallelizes. Because Rust's ownership model eliminates data races at compile time, Bevy can parallelize aggressively without runtime checks. Very clean API; excellent learning resource for ECS concepts.

**EnTT** (C++): A widely used header-only C++ ECS library. Offers both sparse-set storage (fast add/remove, slightly less cache-friendly iteration) and "group" storage (archetypelike, best cache performance for hot queries). Used in Minecraft Bedrock Edition's entity layer and many indie titles. The documentation is thorough.

**flecs** (C/C++): A feature-rich ECS with a query language, built-in relations, observers, pipelines, and REST-based explorer. Used in several shipped titles. Supports both compiled queries and runtime string-based queries. Notable for having one of the most expressive component relationship systems available.

All four share the same conceptual core: entity as ID, components as plain data, systems over queries, contiguous storage, scheduler-managed parallelism. The differences are in language, API ergonomics, storage strategy, and ancillary features.

---

## The Workflow (copy this)

Follow this procedure when you want to express any game behavior as a true ECS system.

**1. Name the behavior.** Write one sentence: "Every frame, entities that can move should update their position by adding velocity times delta time." This is your system's job description.

**2. Identify the required component types.** What data does the behavior read? What does it write? Keep each component to a single concern.
   - Read: `Velocity` (the displacement per second)
   - Write: `Position` (the world location)
   - Also needs: `DeltaTime` (typically passed as a resource, not a component)

**3. Define the components as plain value types.** No logic, no virtuals, no pointers to other components.

```
// Pseudocode — intentionally language-neutral
struct Position { float x; float y; }
struct Velocity { float dx; float dy; }
```

**4. Write the system function.** The function's signature declares its query. The body iterates the matched data and performs the update. Do not ask "what entity is this?" — just apply the math.

```
// Pseudocode ECS system
system MovementSystem(query<Position(write), Velocity(read)>, float dt):
    for each (pos, vel) in query:
        pos.x += vel.dx * dt
        pos.y += vel.dy * dt
```

**5. Register the system with the scheduler.** Tell the runtime which stage this system runs in (pre-physics, physics, post-physics, etc.) and declare any ordering constraints relative to other systems.

**6. Verify the query is correct by checking archetypes at runtime.** Most ECS runtimes let you inspect which archetypes match a query. Confirm the expected archetypes appear. Confirm excluded archetypes do not.

**7. Profile, do not guess.** Use your engine's profiler or a tool like Tracy to confirm you are hitting expected throughput. The cache wins only materialize when the hot path is actually iterating contiguous arrays — if you are accidentally boxing data or scattering it through heap allocations, the gains evaporate.

---

## Produce the Artifact

The lesson handle asks you to do two things: write a movement system that queries over contiguous arrays, and explain qualitatively why the memory layout helps the cache. Work through both in order.

### Part 1: Write the Movement System

Start from scratch. Do not reach for an engine yet — write this in whatever pseudocode or real language feels natural. The goal is to understand the structure, not to compile it.

**Step 1.** Define two plain-data component types.

```
struct Position {
    float x, y;
};

struct Velocity {
    float dx, dy;
};
```

**Step 2.** Imagine (or sketch) how the ECS runtime stores these for a set of entities that all have both components. In archetype storage, there are two arrays side by side in the same archetype chunk:

```
positions[N]:   [pos0, pos1, pos2, pos3, ..., posN-1]
velocities[N]:  [vel0, vel1, vel2, vel3, ..., velN-1]
```

Both arrays have exactly N elements. The entity at index `i` has `positions[i]` and `velocities[i]` as its data.

**Step 3.** Write the system. In real life this is a function registered with the scheduler; here we write it as a plain function that receives the arrays.

```
// Plain-pseudocode version — shows the raw loop
void MovementSystem(Position* positions, Velocity* velocities, int count, float dt) {
    for (int i = 0; i < count; i++) {
        positions[i].x += velocities[i].dx * dt;
        positions[i].y += velocities[i].dy * dt;
    }
}
```

**Step 4.** Wrap this in an ECS-flavored API to show how a real system would look. Here is a Bevy-style sketch in Rust pseudocode (not compiled, illustrative):

```rust
// Bevy-style pseudocode
fn movement_system(
    mut query: Query<(&mut Position, &Velocity)>,
    time: Res<Time>,
) {
    let dt = time.delta_seconds();
    for (mut pos, vel) in &mut query {
        pos.x += vel.dx * dt;
        pos.y += vel.dy * dt;
    }
}
```

The `Query<(&mut Position, &Velocity)>` parameter is the system's declaration of intent. The Bevy scheduler sees "this system writes Position and reads Velocity" and uses that to place it in the dependency graph.

**Step 5.** Now show a flecs-style version (C pseudocode) to contrast:

```c
// flecs-style pseudocode
void MovementSystem(ecs_iter_t *it) {
    Position *positions = ecs_field(it, Position, 0);
    Velocity *velocities = ecs_field(it, Velocity, 1);
    float dt = it->delta_time;

    for (int i = 0; i < it->count; i++) {
        positions[i].x += velocities[i].dx * dt;
        positions[i].y += velocities[i].dy * dt;
    }
}
```

Notice that in both cases the inner loop body is trivially simple. There are no virtual calls, no null checks, no `if (entity.hasVelocity())` guards. The query guaranteed every entity in the iterator has both components. The loop is just math.

### Part 2: Explain the Cache Benefit

Now write the qualitative explanation. Aim to be able to say this out loud in two minutes.

**The polymorphic-objects case.** In the old model, each entity is a heap-allocated object (or a pointer in a list). When the movement loop calls `entity->update()`, it dereferences the object pointer (possibly a cache miss), reads the vtable pointer (possibly a miss), calls the virtual function (possibly an icache miss on the function body), and then accesses `this->position` and `this->velocity` (possibly two more misses if those fields are far from the vtable pointer in the struct layout). For 1,000 enemies you could be taking thousands of cache misses in the movement step alone — and the data you loaded into cache (the entity's other fields) is mostly useless to this system.

**The contiguous-arrays case.** In the ECS model, the runtime gives you two flat C-style arrays. The CPU fetches the first cache line of `positions[]` (64 bytes, likely covering four or eight position structs). Then the inner loop reads those positions sequentially — all hits. Then it fetches the first cache line of `velocities[]` — possibly a miss, but now the next seven velocity reads are all hits. The hardware prefetcher notices the sequential access pattern and starts fetching the next cache line before the loop even asks for it. By the time you have processed a few hundred entities, you are running almost entirely out of cache with no stalls. The CPU cores stay fed.

**The throughput difference.** Qualitatively, switching a hot simulation loop from a list of polymorphic objects to contiguous SoA arrays typically narrows the gap between "algorithmic speed" and "actual speed." In cache-miss-heavy code, you might see 2x–10x wall-clock speedups from reorganizing data alone, without changing a single algorithm. The gains scale with entity count and with how "irrelevant" the surrounding fields are (wider structs = more wasted cache bandwidth in AoS).

That is your artifact. If you can write the five-line inner loop and deliver the two-paragraph explanation above, you have earned this rung.

---

## Pitfalls

**1. Calling your OOP-with-callbacks setup "ECS" because it has Entity, Component, and System in the class names.**
The marketing label "ECS" is applied liberally. If your components contain logic (virtual `update()` methods), or your entities are heap objects holding component pointers, or your systems iterate lists of entity references and call per-entity virtuals, you do not have a data-oriented ECS — you have a decoupled OOP system with ECS vocabulary. That is fine for many games, but you should know the difference.
*Fix:* Apply the three-question test: (a) Is an entity just an ID with no data? (b) Do components contain zero game logic? (c) Does your system iterate a contiguous array with no per-element branching or virtual dispatch? All three must be yes.

**2. Mixing heap-allocated objects into components.**
A common mistake is putting `std::string name` or `std::vector<Waypoint> path` or raw pointers into a component struct. These types contain internal heap pointers, so the "data" you stored in your nice contiguous component array is now a thin shell that points off to random heap locations — you have recreated the scatter pattern inside ECS clothing.
*Fix:* Keep hot-path components small and pointer-free. For variable-length data (waypoint lists, inventory contents), use a separate indirection layer and accept that those accesses are cache-unfriendly; compensate by keeping them off the hot path or using pooled allocators.

**3. Adding and removing components inside a system's loop.**
Structural changes (add/remove component, destroy entity) trigger archetype migrations, which invalidate the iterators the system is currently using. Most ECS runtimes either panic or silently produce wrong results if you do this naively.
*Fix:* Queue structural changes in a command buffer and apply them after the system (or after the frame). In Unity DOTS this is `EntityCommandBuffer`; in Bevy it is `Commands`; in flecs it is deferred operations. Learn your runtime's idiom.

**4. Putting every field into a separate component type.**
If you split `Position` into `PosX` and `PosY` as two separate components, the archetype system now has more types to manage, queries are noisier, and you have not gained anything because Position's two floats fit comfortably in one cache line anyway. Conversely, putting Position, Velocity, Health, Sprite metadata, AI state, and sound state all into one mega-component defeats the SoA advantage.
*Fix:* Group fields that are always read together by the same system. "What does one system need?" is the right grouping question, not "what is logically related to this entity?"

**5. Benchmarking with trivial entity counts and concluding ECS is not worth it.**
If you run a benchmark with 50 entities, cache effects are invisible — everything fits in L1. ECS overhead (query resolution, archetype management) might actually make it slower than a simple array of structs with 50 elements.
*Fix:* Benchmark with entity counts that represent your real game's hot case. ECS pays off when you have thousands to millions of entities in a tight simulation loop. For 50 static objects, OOP is fine.

**6. Ignoring system ordering and assuming frame-consistent results.**
If SystemA reads Position and SystemB writes Position, the order in which they execute changes the result. In a parallel scheduler, running them simultaneously is a data race.
*Fix:* Declare ordering constraints explicitly, or use read/write declarations to let the scheduler sequence them. Treat system ordering as part of your game's specification, not an afterthought.

**7. Treating archetypes as fixed categories.**
Beginners sometimes design their component sets as if archetypes were class hierarchies: "Enemy" gets one fixed component set, "Player" gets another. But archetypes are dynamic groupings that change whenever you add or remove a component. The power of ECS is that "temporarily stunned" is just adding a `Stunned` tag component and removing it later — no inheritance, no flags.
*Fix:* Think in behaviors, not in entity types. Each component represents a capability or state. An entity's "type" is just whatever combination of components it happens to have right now.

---

## Terms Used

- **Cache line**: The minimum unit of data transferred between RAM and CPU cache, typically 64 bytes. A single memory access pulls the entire surrounding 64-byte block into cache.

- **Cache miss**: When the CPU needs a memory address that is not in any cache level and must fetch it from RAM, paying a latency penalty of ~60–100 ns.

- **Cache hit**: When the CPU finds the needed address already in cache, served in ~1–12 ns depending on cache level.

- **L1 / L2 / L3 cache**: Hierarchy of on-chip memory. L1 is smallest and fastest (~32–64 KB, ~1 ns), L3 is largest and slowest (~4–32 MB, ~12 ns).

- **Hardware prefetcher**: A CPU circuit that predicts sequential access patterns and loads the next cache line before the program requests it, hiding latency for linear loops.

- **Array of Structs (AoS)**: A layout where each record's fields are interleaved — `[a0.x, a0.y, a1.x, a1.y, ...]`. Natural for OOP, wastes cache bandwidth in single-field traversals.

- **Struct of Arrays (SoA)**: A layout where each field gets its own contiguous array — `[a0.x, a1.x, ...][a0.y, a1.y, ...]`. Optimal cache bandwidth when iterating one or two fields.

- **Data-oriented design (DOD)**: A programming philosophy that prioritizes data layout and access patterns over object structure, optimizing for hardware realities like cache behavior and SIMD.

- **Entity (true ECS)**: A bare numeric identifier (often `uint32_t` or similar) with no fields or methods of its own. Serves as a key into component storage tables.

- **Component (true ECS)**: A plain-data value type (struct/record) containing only state relevant to one concern, with no embedded logic.

- **System (true ECS)**: A function that declares which component types it reads/writes, receives contiguous arrays of matching data from the runtime, and applies logic to them.

- **Archetype**: A unique combination of component types. All entities with the same component set share an archetype and their component data is stored contiguously within that archetype.

- **Archetype migration**: The process of moving an entity's component data from one archetype to another when a component is added or removed.

- **Query**: A declaration of which component types a system needs, optionally with include/exclude filters. The ECS runtime resolves queries to lists of matching archetype chunks.

- **Component pool / chunk**: A fixed-size block of memory within an archetype that stores a batch of entities' component data. Pools enable iterating entities in cache-friendly blocks.

- **Command buffer (deferred commands)**: A queue for structural ECS operations (add/remove component, destroy entity) that are applied after the current system or frame to avoid invalidating live iterators.

- **SIMD (Single Instruction, Multiple Data)**: CPU instructions that perform the same operation on multiple data elements simultaneously (e.g., adding four floats in one instruction). Contiguous SoA arrays make SIMD autovectorization straightforward for the compiler.

- **Unity DOTS / Unity Entities**: Unity's data-oriented technology stack, built around a true archetype ECS with Burst-compiled jobs.

- **Bevy**: An open-source Rust game engine built entirely on ECS, notable for its clean system-parameter query API and automatic parallel scheduling.

- **EnTT**: A popular C++ header-only ECS library offering sparse-set and group-based storage strategies.

- **flecs**: A feature-rich C/C++ ECS library with a built-in query language, relations system, and REST-based entity explorer.

---

## Going Deeper

**Practice before the next rung:**

- **Port a loop you already have.** Take any per-entity update from a project you own — damage calculation, cooldown tick, particle movement — and rewrite it as a plain function that takes two flat C-style arrays rather than a list of objects. You do not need a real ECS library; raw arrays are enough to feel the structural difference.

- **Read the flecs quickstart or Bevy's ECS guide.** Both have excellent narrative documentation that walks from zero to a running example. Do not just skim the API reference — read the conceptual introduction that explains archetypes and scheduling.

- **Instrument one hot loop.** Use a profiler (Visual Studio's CPU Usage, Superluminal, Tracy, or even `perf` on Linux) to look at cache miss rates for a loop before and after restructuring it. Seeing real numbers — even qualitative "L3 misses dropped by 80%" — makes the theory visceral.

- **Experiment with structural changes.** In whichever ECS you choose, practice adding and removing components at runtime (tag an entity as `Stunned`, then remove it). Watch the archetype change in the debug UI if your runtime has one. Notice that no `instanceof` check or flag field was needed.

- **Optional: read Stoyan Nikolov's "OOP Is Dead, Long Live Data-Oriented Design" talk slides**, or Mike Acton's CppCon 2014 talk "Data-Oriented Design and C++." Both are freely available and are the foundational texts of DOD in games.

**Bridge to L08.**

You now have a game world that is efficient: entities are IDs, data is flat, systems are pure functions over queries, and the CPU cache is happy. But a game is not just a simulation — it is a structured sequence of experiences. A game has a title screen, a gameplay mode, a pause menu, a game-over screen, a results screen. Each of those modes has completely different active systems, different rendering logic, different input handling, and different rules about what can happen.

How do you switch between these modes cleanly? How do you pause all physics and AI systems without touching every system individually? How do you ensure the "game over" state cannot accidentally run movement logic, and that the "menu" state cannot accidentally fire weapons?

That is the question L08 answers. We will build the control structure that sits above your ECS world: the **game state machine** and the **mode manager** — the part of the architecture that decides which systems run at all, and in what order, at any given moment.

The insight that connects the two rungs: just as ECS separates *what entities are* from *what logic runs on them*, a state machine separates *what mode we are in* from *what systems are active*. Both are applications of the same discipline: make the implicit explicit, declare structure up front, and let the runtime enforce it.
