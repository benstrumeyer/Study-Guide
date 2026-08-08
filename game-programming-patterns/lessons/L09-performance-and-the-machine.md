# L09 — Data Locality, Dirty Flag, and Double Buffer: Working With the Hardware

> **The CPU is not the bottleneck — your memory access pattern is**: how you lay data in RAM determines whether your game runs at 60 fps or 6.

**Tier:** Expert  ·  **Lesson handle:** Reorganize an entity update from an array of pointers-to-objects into contiguous component arrays and explain (qualitatively) why cache behavior improves, add a Dirty Flag so a scene-graph transform only recomputes when its parent actually moves, and use a Double Buffer to fix a tearing bug where objects see a half-updated world.

---

## Intuition

Picture a chef in a restaurant kitchen. The pantry is a long walk away — two minutes round-trip. Every time the chef needs an ingredient they don't already have on the counter, they make that walk. If the recipe calls for onion, garlic, oil, and salt — four ingredients — and the chef fetches them one at a time, that's eight minutes of walking for maybe thirty seconds of actual cooking.

A smart chef grabs everything for the next several dishes at once, arranges the ingredients in the order they'll be used, and works without interruption. The cooking itself is fast; the bottleneck is always the walk to the pantry.

Your CPU's execution units are the chef. Main RAM is the pantry. The cache — L1, L2, L3 — is the countertop. Modern CPUs can execute billions of simple operations per second, but loading a random byte from main RAM takes roughly 100–300 clock cycles. During those cycles, your fast execution units are idle, waiting. This is a **cache miss**, and it is one of the dominant costs in real-world game code.

The three patterns in this lesson — **Data Locality**, **Dirty Flag**, and **Double Buffer** — are all about working with this reality rather than against it. Data Locality restructures your data so the CPU finds what it needs on the countertop. Dirty Flag avoids expensive recomputation entirely when nothing has changed. Double Buffer separates the world you are reading from the world you are writing so neither corrupts the other.

---

## What's Actually Happening

### The CPU Memory Hierarchy

Modern CPUs have several levels of cache sitting between the execution units and main RAM:

- **L1 cache**: a few kilobytes, access in ~4 cycles
- **L2 cache**: a few hundred kilobytes, access in ~12 cycles
- **L3 cache**: a few megabytes, access in ~40 cycles
- **Main RAM**: gigabytes, access in ~100–300+ cycles (including TLB misses and DRAM row changes, it can climb higher still)

The numbers vary by architecture, but the ratios are stable. L1 is an order of magnitude faster than RAM. The CPU does not load individual bytes from RAM — it loads entire **cache lines**, typically 64 bytes on x86 and ARM. When you access one byte at address X, the CPU automatically fetches the surrounding 64 bytes. If your next access is nearby in memory, it is already in cache and costs almost nothing. If it is somewhere else entirely — because you followed a pointer across the heap — you pay the full RAM latency again.

This is the key insight: **spatial locality wins**. Data that lives close together in memory tends to be accessed together in cache.

### Array-of-Structs vs. Struct-of-Arrays

The classic collision between good object-oriented design and good cache behavior is the **Array-of-Structs (AoS) vs. Struct-of-Arrays (SoA)** debate.

Suppose you have a game with 10,000 entities. The natural OOP design gives each entity a struct containing all its fields:

```
// Array-of-Structs (AoS)
struct Entity {
    Vec3   position;       // 12 bytes
    Vec3   velocity;       // 12 bytes
    Quat   rotation;       // 16 bytes
    float  health;         //  4 bytes
    float  mass;           //  4 bytes
    Mesh*  mesh;           //  8 bytes (pointer)
    AI*    ai;             //  8 bytes (pointer)
    // ... more fields
};

Entity entities[10000];
```

Now your physics update loop wants to integrate velocity into position for all entities. Each iteration it touches `position` (12 bytes) and `velocity` (12 bytes) — 24 bytes of useful work. But the entire Entity struct might be 128 bytes or more. The CPU loads a 64-byte cache line, but the update only uses 24 bytes of it. The rest — rotation, health, mesh pointer, AI pointer — is dead weight that evicts genuinely needed data from cache. For 10,000 entities, you are fetching far more cache lines than the actual computation requires, and those lines keep colliding with each other in the limited cache space.

The Struct-of-Arrays layout flips this:

```
// Struct-of-Arrays (SoA)
struct EntityArrays {
    Vec3  positions[10000];
    Vec3  velocities[10000];
    Quat  rotations[10000];
    float health[10000];
    float mass[10000];
    // mesh and AI pointers live elsewhere
};
```

Now the physics loop iterates `positions[0..9999]` and `velocities[0..9999]` — two dense, contiguous arrays. Every cache line fetched is entirely useful. The CPU's hardware prefetcher (which detects sequential access patterns and speculatively loads the next lines before you ask) can also kick in, hiding even more latency.

For purely sequential update loops over many objects, SoA is almost always faster in cache terms. The tradeoff is that the data for one logical entity is now spread across multiple arrays, which makes some code less readable and makes random-access-by-entity more awkward. You are trading convenience for throughput.

### Hot/Cold Data Splitting

Sometimes you do not want full SoA — you just want to keep the frequently-accessed ("hot") fields together and the rarely-accessed ("cold") fields elsewhere. This is called **hot/cold splitting**.

Example: a collision system touches position, bounding radius, and velocity every frame. It almost never needs the entity's name string, its texture handle, or its audio emitter configuration. If the hot fields live in a separate tightly-packed array, the collision loop loads almost nothing extra. The cold data can live in a separate pool accessed only when truly needed (e.g., when a collision event fires and you need the entity's name for a debug log).

### Pointer-Chasing and Why It Kills Cache

The subtler form of cache pressure comes from following pointers. An `Entity*` is 8 bytes, but dereferencing it jumps to an arbitrary heap address — the CPU has no idea where that is relative to the current cache contents. Each dereference is a potential cache miss.

This is why linked lists are often slower than arrays in practice despite their O(1) insertion: traversing a linked list chases a pointer at every node, hitting a potential miss at every step. A contiguous array of the same data iterates with sequential addresses that the prefetcher can handle easily.

In game code, the classic offender is an array of pointers to objects: `std::vector<Entity*>`. You have contiguous pointers, but the objects they point to are scattered all over the heap wherever `new` happened to place them. The loop iterating these pointers is doing as many random jumps as there are objects.

The Data Locality pattern's prescription is direct: **prefer contiguous arrays of values over arrays of pointers to scattered heap objects**, especially for hot paths that update many objects each frame.

### The Entity-Component System Connection

Data Locality is the core motivation behind the **Entity-Component System (ECS)** architecture that has become mainstream in game engines. In an ECS:

- Entities are just IDs (an integer or handle).
- Components are plain data structs (Position, Velocity, Health, Renderable, etc.).
- Systems are loops that operate on specific component combinations.
- Crucially, components of the same type are stored in contiguous arrays — one array of all Position components, one array of all Velocity components, and so on.

When the physics system runs, it iterates two packed arrays (positions and velocities). When the render system runs, it iterates a packed array of Renderable components. Systems that do not need AI data never touch the AI array. The separation is not just organizational — it is a direct cache optimization baked into the architecture.

Unity's DOTS (Data-Oriented Technology Stack) with its ECS framework and Unreal Engine's Mass Entity system are both production implementations of this idea. The pattern is not about discarding object-oriented design wholesale; it is about recognizing that update loops over thousands of objects are a fundamentally different problem from modeling a single complex entity, and the data layout should reflect that.

---

### The Dirty Flag Pattern

Every game with a scene graph faces a version of this problem: an object's world transform depends on its parent's world transform. When the parent moves, all descendants must recompute. But most of the time, most objects do not move. Recomputing every world transform every frame is wasteful.

The **Dirty Flag** pattern (Nystrom calls it one of the "optimization patterns") defers expensive recomputation until the result is actually needed, and skips it entirely if nothing has changed.

The mechanism is minimal: a boolean flag (`isDirty`, often just a single bit) stored alongside the cached result.

```mermaid
stateDiagram-v2
    [*] --> Clean
    Clean --> Dirty: setLocalTransform call
    Dirty --> Clean: getWorldTransform recomputes
    Clean --> Clean: getWorldTransform returns cached value
```

*A node is in exactly one of two states — a write pushes it to Dirty, and only a read pulls it back to Clean by paying the recompute cost.*

```
// Pseudocode: scene node with a Dirty Flag
struct SceneNode {
    Transform  localTransform;
    Transform  worldTransform;   // cached result
    bool       dirty;            // is worldTransform stale?
    SceneNode* parent;
    SceneNode* children[MAX_CHILDREN];
    int        childCount;
};

void setLocalTransform(SceneNode* node, Transform t) {
    node->localTransform = t;
    markDirty(node);  // propagate downward
}

void markDirty(SceneNode* node) {
    if (node->dirty) return;  // already dirty, stop propagating
    node->dirty = true;
    for (int i = 0; i < node->childCount; i++) {
        markDirty(node->children[i]);
    }
}

Transform getWorldTransform(SceneNode* node) {
    if (node->dirty) {
        if (node->parent) {
            node->worldTransform = combine(
                getWorldTransform(node->parent),
                node->localTransform
            );
        } else {
            node->worldTransform = node->localTransform;
        }
        node->dirty = false;
    }
    return node->worldTransform;
}
```

The early-return in `markDirty` is important: if a node is already dirty, its children must already be dirty too (from a previous mark), so there is no need to recurse further. This keeps `setLocalTransform` cheap.

The lazy evaluation in `getWorldTransform` means that even if you mark a hundred nodes dirty, if only ten of them are ever rendered this frame, only ten world transforms are recomputed.

**When to use Dirty Flag:**
- The primary data changes more often than the derived data is read, *or* the derived data is expensive to compute relative to the cost of setting the flag.
- The cached value can become stale in a detectable way (you control all write paths to the primary data).
- Computing the derived value is significantly more expensive than checking the flag.

**When not to use it:**
- If the derived value is read every single frame for every object anyway, you gain nothing — you just added a branch.
- If writes are rare and reads are rare and the computation is cheap, the flag adds complexity for no benefit.
- If you cannot control all write paths to the primary data (e.g., a raw pointer someone else can modify), the flag will go out of sync.

The Dirty Flag appears throughout game engines: Unity's transform system marks a transform dirty when `localPosition`, `localRotation`, or `localScale` changes, and defers world-space recalculation. Shader property caches, physics body synchronization, and bounding-volume hierarchies all use the same idea under different names.

---

### The Double Buffer Pattern

The final pattern in this lesson addresses a different kind of correctness problem: **read-while-write tearing**.

Imagine a simulation where each entity updates based on the current state of its neighbors. Entity A checks entity B's position, entity B checks entity C's position, entity C checks entity A's position. If you update all entities in place in a single loop, entity B might read entity A's already-updated position instead of its position from the start of the frame. The update order now affects the result — a subtle, hard-to-reproduce bug.

The same problem appears in rendering: if the GPU is reading the scene's render state while the CPU is simultaneously writing this frame's updates to that same memory, the GPU sees a partially-written, incoherent world. You get tearing artifacts or worse.

The **Double Buffer** pattern solves this by maintaining two copies of the state: the **current buffer** (read-only during the update) and the **next buffer** (write-only during the update). At the end of each frame, you swap them atomically. Readers always see a consistent snapshot; writers always have a clean slate.

```
// Pseudocode: double-buffered simulation state
struct SimState {
    Vec3  positions[MAX_ENTITIES];
    Vec3  velocities[MAX_ENTITIES];
};

SimState buffers[2];
int readBuffer  = 0;
int writeBuffer = 1;

void updateFrame(float dt) {
    SimState& read  = buffers[readBuffer];
    SimState& write = buffers[writeBuffer];

    for (int i = 0; i < entityCount; i++) {
        // Read from last frame's state
        Vec3 pos = read.positions[i];
        Vec3 vel = read.velocities[i];

        // Compute new state (may read neighbors from read buffer)
        Vec3 newPos = pos + vel * dt;
        Vec3 newVel = computeNewVelocity(i, read);

        // Write to next frame's state
        write.positions[i]  = newPos;
        write.velocities[i] = newVel;
    }

    // Swap: next frame reads what we just wrote
    std::swap(readBuffer, writeBuffer);
}
```

Now every entity reads from the same consistent snapshot regardless of update order. The result is deterministic and order-independent.

**Double buffering in rendering**: GPU command queues and swap chains are the most visible instance of this pattern. The GPU displays one framebuffer while the CPU and GPU render the next. When rendering is complete, the buffers swap (or "present"). This is fundamental to how every real-time graphics pipeline works — it's why the term "VSync" exists (synchronizing the swap with the display's refresh rate to avoid tearing).

**Double buffering in audio**: Many audio engines double-buffer their sample streams so the audio thread is always reading from a complete, consistent block while the game thread is filling the next block.

**Cellular automata and game-of-life simulations**: Classic demonstrations of why double buffering is essential for correctness — each cell's next state depends on its current neighbors, not its neighbors' already-updated states.

**Cost**: you pay memory — twice the storage for the buffered data. For large textures or large simulation states, this is non-trivial. The tradeoff is correctness and simplicity: without double buffering, achieving the same correctness requires careful ordering constraints that are fragile and hard to maintain.

---

## The Workflow (copy this)

Use this three-phase process whenever you suspect a performance or correctness problem that one of these patterns might address.

**Phase 1: Profile before restructuring (Data Locality)**

1. Identify the hot loop — the one that runs thousands of times per frame.
2. Profile with a real profiler (not intuition). Look for cache miss metrics (PMU counters, Intel VTune, AMD uProf, or engine-specific tools like Unity's Profiler or Unreal's Unreal Insights). A loop that takes far longer than its arithmetic suggests is almost certainly memory-bound.
3. Audit the data touched in that loop. List every field accessed per iteration. Anything not accessed in the hot path is cold data.
4. Consider SoA: split fields into separate arrays grouped by access pattern. The physics update array does not need the mesh pointer. The AI update array does not need the bounding radius.
5. If full SoA is too invasive, try hot/cold splitting: move cold fields into a parallel array indexed by the same ID, accessed only when needed.
6. If you have an `std::vector<Entity*>` over scattered heap objects, try `std::vector<Entity>` (values, not pointers) or component arrays. Measure the difference.
7. Re-profile. Validate the improvement is real before calling it done.

**Phase 2: Add Dirty Flags to derived data (Dirty Flag)**

1. Identify a piece of derived data that is expensive to compute and has a clear "source of truth" it is derived from (e.g., world transform derived from the local transform chain).
2. Add a `dirty` boolean alongside the cached derived value.
3. Mark the flag whenever the source data is modified. If the derived data has dependents (children in a scene graph), propagate the dirty mark transitively, with an early-exit if the node is already dirty.
4. Make the getter lazy: check the flag, recompute if dirty, clear the flag, return the cached value.
5. Ensure all write paths to the source data go through the setter that sets the flag. A raw public field will silently bypass your flag.
6. Test: modify a parent, verify the child's world transform updates. Leave a parent unchanged, verify the cached value is returned without recomputation (add a counter or a log in the recompute path during testing).

**Phase 3: Add Double Buffering to fix tearing (Double Buffer)**

1. Identify state that is simultaneously read (by some consumers) and written (by some producers) within the same frame or tick.
2. Allocate two copies of the state (`buffers[2]`).
3. Track which is the current read buffer and which is the current write buffer (an index or a pointer swap).
4. Route all reads to the read buffer, all writes to the write buffer, throughout the update.
5. At the end of the update tick, swap: the write buffer becomes the new read buffer.
6. If memory is the constraint, consider whether you truly need full double buffering or whether careful update ordering could solve the problem more cheaply. Double buffering is the correct tool when ordering-based solutions become fragile.
7. Test: set up a scenario where two entities read each other's state. Verify that the result is the same regardless of which entity is updated first.

---

## Produce the Artifact

Your lesson handle has three parts. Work through them in order.

### Part 1: From Pointer Array to Component Arrays

Start with this entity design (pseudocode):

```
struct Entity {
    Vec3  position;
    Vec3  velocity;
    float health;
    Mesh* mesh;      // cold — only needed for rendering
    AI*   ai;        // cold — only needed for AI tick
};

std::vector<Entity*> entities;  // array of pointers to heap objects

void updatePhysics(float dt) {
    for (Entity* e : entities) {
        e->position += e->velocity * dt;
    }
}
```

Reorganize this into component arrays:

```
// Hot physics data — contiguous
struct PhysicsComponents {
    std::vector<Vec3>  positions;
    std::vector<Vec3>  velocities;
};

// Cold data — accessed only when needed
struct RenderComponents {
    std::vector<float> health;
    std::vector<Mesh*> meshes;
};

struct AIComponents {
    std::vector<AI*> aiControllers;
};

// All arrays are indexed by the same entity index [0..N)
PhysicsComponents physics;
RenderComponents  rendering;
AIComponents      ai;
int               entityCount = 0;

void updatePhysics(float dt) {
    for (int i = 0; i < entityCount; i++) {
        physics.positions[i] += physics.velocities[i] * dt;
    }
}
```

Now explain to yourself (or write down) why cache behavior improves:

- In the old version, iterating `entities` loads a pointer (8 bytes), then dereferences it to a potentially-random heap address. Each dereference is a likely cache miss. The `Entity` struct is large; the cache line loaded contains `health`, `mesh`, and `ai` fields that the physics update never reads — wasted bandwidth.
- In the new version, `physics.positions` is a contiguous array of `Vec3`. The CPU loads a cache line covering several consecutive positions. `physics.velocities` is similarly contiguous. The loop touches only data it actually uses. The hardware prefetcher recognizes the sequential pattern and starts loading the next cache lines before the loop even reaches them.
- The `mesh` and `ai` pointers are now completely absent from the hot path. They live in separate arrays, loaded only by the render and AI systems that need them.
- This is not magic — it is spatial locality. Nearby memory accesses share cache lines.

### Part 2: Dirty Flag on a Scene Graph Transform

Add a Dirty Flag to a two-level scene graph (parent and child nodes):

```
struct SceneNode {
    Transform  local;
    Transform  world;     // cached
    bool       dirty;
    SceneNode* parent;
};

void setLocal(SceneNode* node, Transform t) {
    node->local = t;
    node->dirty = true;
    // If this node has children, mark them dirty too (extend as needed)
}

Transform getWorld(SceneNode* node) {
    if (node->dirty) {
        if (node->parent != nullptr) {
            node->world = combine(getWorld(node->parent), node->local);
        } else {
            node->world = node->local;
        }
        node->dirty = false;
    }
    return node->world;
}
```

Write a self-test:

1. Create a parent node at position (1, 0, 0) and a child node at local position (0, 1, 0). Call `getWorld` on the child — it should return (1, 1, 0).
2. Call `getWorld` again without modifying anything. The `dirty` flag should be false; the cached value should be returned. Verify by placing a print statement inside the `if (node->dirty)` block — it should fire once, not twice.
3. Move the parent to (2, 0, 0) via `setLocal`. Call `getWorld` on the child — the flag is dirty again, it recomputes to (2, 1, 0). Correct.
4. Move the parent again without calling `getWorld` on the child in between — only one recomputation should occur when you eventually call `getWorld`, not two.

The key insight: the dirty flag decouples "something changed" from "recompute the derived value." The recomputation happens at most once per dirty cycle, and not at all if the value is never read.

### Part 3: Double Buffer to Fix Tearing

Suppose you have two entities that read each other's positions to compute flocking behavior. With single-buffer in-place updates:

```
// BUG: entity[1] reads entity[0]'s already-updated position
for (int i = 0; i < count; i++) {
    positions[i] += computeFlockingForce(i, positions) * dt;
}
```

Entity 0 gets updated. Entity 1 reads the new position of entity 0 when computing its own update. But entity 0 read entity 1's *old* position. The influence is asymmetric depending on loop order. This is the tearing bug.

Fix with double buffering:

```
Vec3 positionsA[MAX_ENTITIES];
Vec3 positionsB[MAX_ENTITIES];
Vec3* readPos  = positionsA;
Vec3* writePos = positionsB;

void updateFrame(float dt) {
    for (int i = 0; i < count; i++) {
        writePos[i] = readPos[i] + computeFlockingForce(i, readPos) * dt;
    }
    std::swap(readPos, writePos);  // swap pointers, not data
}
```

All entities read from `readPos` (last frame's state). All entities write to `writePos` (next frame's state). No entity can accidentally read a partially-updated neighbor. After the loop, the swap costs only two pointer assignments.

Write a minimal test: three entities arranged in a triangle. Verify that their positions after 10 frames are identical regardless of whether you iterate 0→1→2 or 2→1→0. With single-buffer updates, the two orderings diverge. With double buffering, they produce the same result.

---

## Pitfalls

1. **Profiling after optimizing instead of before.** You restructure your entity data into SoA because you heard it is faster, but the actual bottleneck is an O(n²) collision check two functions away. Cache optimization on the wrong loop is wasted effort.
   *Fix:* Always profile first. Identify the actual bottleneck with measurements. Optimize the measured hot path.

2. **Going SoA everywhere, even for small N.** If you have 12 enemies, the cache pressure from AoS is negligible. SoA adds code complexity and makes per-entity operations more awkward for essentially no benefit below a few hundred objects.
   *Fix:* Apply Data Locality optimizations to loops that run over thousands of objects per frame, not to one-off lookups or small collections.

3. **Dirty Flag on data you do not control all write paths for.** If the source data has a public field that code outside your system can write directly, the flag will never get set and the cached value will silently go stale.
   *Fix:* Encapsulate the source data behind a setter that unconditionally sets the dirty flag. Make the raw field private or inaccessible.

4. **Not propagating dirty flags to dependents.** You mark a parent node dirty when it moves, but you forget to mark its children. Children return stale cached world transforms.
   *Fix:* When marking a node dirty, recursively mark all its dependents dirty as well. Use the early-exit optimization (if already dirty, stop) to avoid redundant traversal.

5. **Double buffering data that does not need it.** You double-buffer your entire game state "just to be safe," doubling your memory usage and adding complexity. Much of that state is written then read within the same system in a controlled order.
   *Fix:* Apply Double Buffer only where simultaneous reads and writes are genuinely unordered — rendering pipelines, simulations where neighbors interact, audio streams. Controlled sequential pipelines do not need it.

6. **Forgetting to copy unchanged data into the write buffer.** With a naive double buffer, if an entity does not update this frame, its entry in the write buffer holds last-last-frame data (or garbage from initialization). After the swap, readers see stale data.
   *Fix:* Either copy unchanged entries from read to write at the top of the frame, or only swap after every entry has been written. Some designs keep a "dirty entry" bitset to copy only entries that were not updated.

7. **Mixing read and write buffers accidentally.** In a complex codebase, some code paths read from the write buffer thinking it is the current state. This is exactly the bug Double Buffer is supposed to prevent, but reintroduced through code confusion.
   *Fix:* Name your buffers clearly and expose only the appropriate one per system phase. A thin wrapper that enforces read-only access to the read buffer during the update loop catches this at compile time.

---

## Terms Used

- **Cache line**: the unit of data transfer between RAM and CPU cache, typically 64 bytes on modern x86 and ARM hardware. Loading any byte in a cache line loads the entire line.
- **Cache miss**: a memory access that cannot be satisfied from the CPU's cache, requiring a fetch from a slower memory level (L2, L3, or main RAM). A frequent cause of performance slowdowns in games.
- **L1/L2/L3 cache**: successive levels of CPU cache, each larger and slower than the last. L1 is the fastest and smallest (kilobytes); L3 is the slowest and largest (megabytes) before main RAM.
- **Spatial locality**: the property of a data layout where values that are accessed together in time also sit close together in memory, increasing the chance that one cache load serves multiple accesses.
- **Array-of-Structs (AoS)**: a layout where each element of an array is a struct containing all fields. Common in OOP. Can be cache-inefficient when hot loops only touch a subset of fields.
- **Struct-of-Arrays (SoA)**: a layout where each field type has its own contiguous array. Better cache efficiency for loops that touch only a few fields out of many.
- **Hot/cold splitting**: separating frequently-accessed (hot) fields from rarely-accessed (cold) fields into different memory regions, so hot loops do not pay for cold data.
- **Pointer chasing**: dereferencing a series of pointers that point to arbitrary heap addresses, each dereference potentially causing a cache miss.
- **ECS (Entity-Component System)**: an architecture where entities are IDs, components are plain data organized in contiguous arrays by type, and systems are loops over specific component combinations. Naturally achieves SoA cache benefits.
- **Hardware prefetcher**: CPU circuitry that detects sequential or strided memory access patterns and proactively loads the next cache lines before they are explicitly requested, hiding latency.
- **Dirty Flag**: a boolean stored alongside a cached derived value. Set when the source data changes; cleared after the derived value is recomputed. Enables lazy, deferred recomputation.
- **Lazy evaluation**: computing a derived value only when it is actually requested (read), not when the source data changes (write).
- **Double Buffer**: a pattern maintaining two copies of a data structure — one for reading, one for writing — swapped atomically at the end of each frame or tick to prevent read-while-write tearing.
- **Tearing (simulation tearing)**: a bug where some consumers see partially-updated state because a producer wrote part of it before the consumer read. Double buffering eliminates this by ensuring readers always see a complete prior snapshot.
- **Swap chain / framebuffer swap**: the GPU-side instance of Double Buffer: one framebuffer is displayed while another is rendered into; they swap at frame boundaries. The basis of all real-time rendering.
- **Data Locality**: Nystrom's pattern name for the practice of organizing data in memory to maximize cache efficiency during hot update loops.
- **Derived data**: a value computed from a source of truth (e.g., a world transform computed from a chain of local transforms). Can be cached and invalidated with a Dirty Flag.
- **Scene graph**: a hierarchical data structure where each node's world transform is the combination of its local transform and all its ancestors' transforms.

---

## Going Deeper

### Before the next rung

- **Implement all three lesson-handle components in one small project**: a 1,000-entity simulation with component arrays, a three-level scene graph with dirty flags, and a flocking update with double buffering. Measure your physics loop's performance with and without SoA layout using a real timer (not a profiler — just `std::chrono::high_resolution_clock`). The difference will be visible at 10,000+ entities.
- **Read Nystrom's chapters directly**: "Data Locality," "Dirty Flag," and "Double Buffer" in *Game Programming Patterns* (gameprogrammingpatterns.com). The online version is free. Nystrom's treatment of the tradeoffs — especially when *not* to use each pattern — is more nuanced than any summary.
- **Explore a real ECS**: Unity's DOTS documentation describes how Entities and the C# Job System are designed around cache-friendly component arrays. Even if you do not use Unity, reading the design rationale is instructive. Flecs (C) and EnTT (C++) are excellent open-source ECS libraries with well-documented data layout decisions.
- **Study the Intel Optimization Manual or Agner Fog's "Optimizing C++"**: these are dense but they ground cache behavior in real hardware numbers. Even reading the introductory chapters on the memory hierarchy will permanently sharpen your intuition.
- **Practice identifying memory-bound vs. compute-bound loops**: take a slow loop, form a hypothesis (cache miss vs. too many operations), and test it by changing the data layout (for cache) or reducing computation (for compute). Being able to distinguish the two is a key expert skill.

### Bridging to L10 — Bytecode and the Whole Toolkit

You have now worked at the hardware level: the memory hierarchy, cache lines, and the physical cost of pointer indirection. This is performance from the bottom up — understanding what the machine is actually doing beneath your abstraction layers.

The final rung turns this lens upward. **Bytecode** is a pattern for encoding behavior as data — a stream of simple instructions interpreted by a virtual machine embedded in the game. It solves a completely different problem: how do you give designers, modders, or AI systems the power to define complex behavior without recompiling the engine? The Bytecode pattern creates a small, controlled language that lives at the intersection of data and code.

Having internalized Data Locality, you will immediately notice the cache implications of a bytecode interpreter: instruction dispatch, operand fetch, and stack manipulation are all memory operations with their own locality characteristics. Hot bytecode — spells cast constantly, AI rules run every frame — may benefit from the same contiguous-layout thinking you applied to component arrays. Cold bytecode — rarely-fired quest triggers, cutscene scripts — can afford to live anywhere.

More broadly, L10 steps back from individual patterns to survey the whole toolkit: how the patterns you have learned interact, reinforce, and constrain each other, and how expert engineers decide which combination to reach for given a new problem. You have earned the pieces. L10 is about assembling them.
