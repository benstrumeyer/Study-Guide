# L08 — Why The CPU Spends Most Of Its Time Waiting On Memory

> **The dirty secret of modern CPUs**: your processor can execute billions of arithmetic operations per second, but a single stray memory read can make it sit idle for hundreds of cycles — and most game loops are full of stray memory reads.

**Tier:** Advanced  ·  **Lesson handle:** On demand, take a hot loop that iterates many objects, restructure its data layout (e.g. SoA, packing the hot fields together, contiguous arrays) to improve cache behavior, and measure the resulting frame-time improvement.

---

## Intuition

Imagine you are a chef in a restaurant kitchen. You are incredibly fast — you can dice an onion in two seconds, debone a chicken in five, whisk a sauce in three. Your hands are never the bottleneck.

But your prep station is tiny. It holds maybe ten ingredients at a time. The rest of the pantry is across the room. Every time you need an ingredient that is not on your station, you have to walk over, find it on a shelf, and walk back. That round trip takes thirty seconds. If your recipe calls for forty-seven different ingredients scattered around the pantry, you are spending most of your shift walking, not cooking.

Your CPU is the chef. Its registers and execution units are the prep station — blazing fast. Main memory (RAM) is the pantry — enormous, but far away. The cache is a small, fast shelf right next to the prep station. If the ingredient you need is already on that shelf, you grab it in a fraction of a second. If it is not — a **cache miss** — you wait while someone goes to the pantry and fetches it.

The game loop is a recipe. If your data is organized so that everything the CPU needs for step N is already on the shelf when it arrives, the loop flies. If your data is scattered across the pantry — objects allocated individually on the heap, fields interleaved with fields you never touch, pointers leading to other pointers — every iteration requires a trip to the pantry, and your thirty-millisecond frame budget evaporates while the CPU sits idle.

Data locality is the discipline of organizing your data so the cache shelf is always stocked with exactly what the chef needs next. It is not glamorous work. But on a large enough simulation — thousands of particles, enemies, physics bodies, audio voices — it is often the single highest-leverage optimization available.

---

## What's Actually Happening

### The Memory Hierarchy

Modern computers do not have one kind of memory. They have a hierarchy, each level trading capacity for speed:

| Level | Approximate latency | Approximate size (typical desktop, 2024) |
|---|---|---|
| CPU registers | < 1 cycle | ~1 KB across all registers |
| L1 cache | 4–5 cycles | 32–64 KB per core |
| L2 cache | 12–15 cycles | 256 KB–1 MB per core |
| L3 cache | 30–50 cycles | 8–64 MB shared |
| Main RAM (DRAM) | 100–300 cycles | 8–64 GB |
| SSD (NVMe) | ~100,000 cycles | 500 GB–4 TB |

These latency numbers are approximate and vary across CPU generations and architectures, but the ratios are what matter. An L1 cache hit costs roughly 4 cycles. A RAM access costs roughly 200 cycles — fifty times more. If your loop triggers a RAM access on every iteration, you are leaving 98% of your CPU's time on the floor.

The latency numbers above assume a cache miss that is resolved immediately. In practice, modern CPUs are superscalar — they execute multiple instructions in parallel and try to hide memory latency by speculating ahead. But if the data dependency is tight (you cannot compute the next value until you have this one), the CPU stalls, and those 200 cycles are dead wall-clock time.

### Cache Lines

The cache does not store individual bytes. It stores **cache lines** — contiguous blocks of memory, typically 64 bytes on modern x86 and ARM processors. When the CPU touches any address, the entire 64-byte cache line containing that address is loaded from RAM into cache.

This is both a blessing and a curse. It is a blessing because if you access byte 0 of a cache line, bytes 1–63 are already in cache when you need them. Sequential access is nearly free. It is a curse because if you access byte 0 of one line, then byte 0 of a line 1 MB away, then byte 0 of a line 500 KB away, each access loads 64 bytes but you only use 1 byte from each — and the useful data from the previous line is evicted from cache before you ever touch it.

### Cache Hits and Misses

A **cache hit** is when the address you need is already in one of the cache levels. The CPU fetches it in a handful of cycles and keeps running. A **cache miss** — specifically an **L3 miss**, meaning the address is not in any cache level — forces a DRAM access, which stalls the pipeline for ~100–300 cycles on modern hardware.

You want to maximize hits and minimize misses. The way to do this is not to buy a bigger cache (you cannot) or to write faster arithmetic (the CPU is already fast). The way is to arrange your data so that when the CPU needs address A, addresses A+1, A+2, ... A+63 are the next things it will also need, so the prefetcher has already loaded them.

### Hardware Prefetching

CPUs have a **hardware prefetcher** that watches your memory access patterns and speculatively loads cache lines it predicts you will need. It is very good at recognizing linear sequential access (iterating through a contiguous array), and it will stay several cache lines ahead of your loop, effectively hiding most of the memory latency for sequential patterns.

It is very bad at random access, linked lists, trees, and pointer chasing — patterns where the next address to read is stored inside the current data. In those cases the prefetcher cannot predict what to load, and every dereference is a potential L3 miss.

### Pointer Chasing and Fragmentation

Consider a linked list of game objects:

```
// C++ pseudocode — illustrative
struct Enemy {
    Enemy* next;
    Vec3   position;
    float  health;
    // ... 200 more bytes of state
};
```

Iterating this list to update positions means: read `enemy->position`, compute new position, write it back, then read `enemy->next` and jump to that address. The next enemy was allocated separately, probably at a different page in memory, possibly megabytes away in the virtual address space. Each iteration is a near-guaranteed L3 miss. On a simulation with 10,000 enemies, that is 10,000 × ~200 cycles = 2,000,000 stall cycles on memory alone — roughly 0.7 ms at 3 GHz. For a 33ms frame budget (30 fps) that is tolerable, but add physics, rendering, pathfinding, and audio doing the same thing and you are well over budget.

The same problem afflicts `std::vector<std::unique_ptr<Component>>`, `std::list<T>`, and any pattern where objects are individually heap-allocated and accessed through pointers.

### Array of Structs vs. Struct of Arrays

This is the central practical insight of data-oriented design.

**Array of Structs (AoS)** — the "natural" OOP layout:

```
struct Particle {
    Vec3  position;   // 12 bytes
    Vec3  velocity;   // 12 bytes
    float lifetime;   // 4 bytes
    float mass;       // 4 bytes
    RGBA  color;      // 4 bytes
    // padded to 40 bytes
};

Particle particles[10000];
```

In memory: `[pos][vel][lifetime][mass][color][pos][vel][lifetime][mass][color]...`

If your integration loop only needs `position` and `velocity`, it touches 24 useful bytes per particle but loads 40 bytes per cache line slot — and each 64-byte cache line contains only one full particle (with some waste). The fields you do not need (`lifetime`, `mass`, `color`) are evicted from cache while the CPU processes the particle, then reloaded if a different loop needs them.

**Struct of Arrays (SoA)** — the data-oriented layout:

```
struct ParticlePool {
    Vec3  positions[10000];   // 120,000 bytes, contiguous
    Vec3  velocities[10000];  // 120,000 bytes, contiguous
    float lifetimes[10000];   // 40,000 bytes, contiguous
    float masses[10000];      // 40,000 bytes, contiguous
    RGBA  colors[10000];      // 40,000 bytes, contiguous
};
```

In memory: `[pos0][pos1][pos2]...[pos9999][vel0][vel1]...`

Your integration loop reads `positions` and `velocities` sequentially. The hardware prefetcher sees the stride-1 pattern and stays ahead. Each 64-byte cache line holds five `Vec3` positions (5 × 12 = 60 bytes, fitting one line). You touch only the memory you need. The `colors` array is never touched during integration, so it never pollutes the cache. The loop is dominated by arithmetic, not memory stalls.

In practice, a well-implemented SoA particle system or physics solver can be 2–10× faster than an equivalent AoS layout, depending on how much cold data exists per object and how tightly the hot fields are used together. The exact speedup varies heavily by CPU, cache size, object count, and loop structure — always measure rather than assume.

### Hot and Cold Data Separation

Not every field of every object is read every frame. In a typical enemy entity you might update AI state once per second, but update position and velocity every frame. The animation blend weights might be read by the renderer but never by the physics solver.

If you pack all of this data into one big struct, the rare fields pollute your cache during the frequent update. The solution is **hot/cold data separation**: split the struct into a "hot" subset containing only the fields touched every frame, and a "cold" subset for the rest. Store the hot arrays in one contiguous block, the cold elsewhere.

```
// Hot data — touched every physics tick
struct RigidBodyHot {
    Vec3  position;
    Quat  rotation;
    Vec3  linearVelocity;
    Vec3  angularVelocity;
};

// Cold data — touched on state transitions, serialization, etc.
struct RigidBodyCold {
    float  mass;
    float  restitution;
    float  friction;
    uint32 collisionLayer;
    uint32 collisionMask;
    // ... config fields
};

RigidBodyHot hot[MAX_BODIES];
RigidBodyCold cold[MAX_BODIES];  // parallel arrays, same index
```

This layout means your physics solver loop iterates only through `hot[]`, fitting more bodies per cache line and never paying for the cold fields during tight simulation loops.

### Real-World Manifestations in Game Engines

**Unity's DOTS / ECS**: Unity's Data-Oriented Technology Stack is an explicit industrial-strength implementation of SoA thinking. Components are stored in "chunks" — 16 KB contiguous blocks per archetype. When a system queries for entities with `Position` and `Velocity`, it iterates chunk by chunk and within each chunk field by field. This is why jobs in DOTS often run faster than equivalent MonoBehaviour code even with less algorithmic sophistication: the data layout alone removes the cache-miss tax.

**Unreal's Mass framework**: Unreal Engine's Mass simulation framework (used for large-scale crowds and AI) uses a similar chunk-based SoA layout for the same reasons. Traditional Actor-Component iteration is convenient but not cache-friendly for large simulations.

**Godot**: Godot's `Node`-based architecture is AoS-like by default. For performance-critical subsystems (rendering, physics via GDExtension or GodotPhysics internals), the engine maintains internal SoA pools separate from the node graph. If you are writing a high-entity-count simulation in Godot and hitting perf walls, you will likely need to step outside the node tree and manage data in your own contiguous arrays.

**Hand-rolled engines / C++ systems**: In custom engines and AAA codebases, SoA and hot/cold separation are standard practice for anything that runs over thousands of entities. Tools like Intel VTune and AMD uProf have specific cache-miss analysis views that directly reveal where AoS layouts are hurting you.

---

## The Workflow (copy this)

This is the repeatable process for applying cache-aware data layout to a hot loop.

**1. Identify the hot loop.**
Pick one loop that runs every frame (or multiple times per frame) over a large collection of objects. Good candidates: particle update, physics integration, crowd AI tick, audio voice mixing. Profile first to confirm it is actually costing meaningful frame time (Rung 4 mindset: measure before you move).

**2. Audit what fields the loop actually reads and writes.**
Go line by line through the loop body. List every field access. Categorize:
- **Hot read**: read on every iteration of this loop
- **Hot write**: written on every iteration
- **Cold**: read/written rarely, or only in other loops

**3. Count bytes per object touching each category.**
Add up the sizes of all hot fields. Divide by 64 (cache line size). This tells you how many objects fit in one cache line in an ideal SoA layout. If the number is one or less, you have big hot structs and the wins will be significant. If 10–20 objects fit, the layout is already reasonably dense.

**4. Profile the baseline.**
Record frame time for this loop before any changes. Use your engine's built-in profiler or CPU perf counters. Note both wall time and, if available, L1/L2/L3 miss rates (Intel VTune, Perf on Linux, Instruments on macOS/iOS, PIX on Windows/Xbox). Write down these numbers. You will not remember them accurately.

**5. Restructure the data.**
- Move hot fields into a contiguous array (SoA) or a tightly-packed hot struct array.
- Move cold fields into a parallel cold array, indexed the same way.
- Eliminate pointer indirection inside the loop. Replace linked-list traversal with array index traversal.
- Ensure the array itself is allocated contiguously (no `vector<unique_ptr<T>>` — use `vector<T>` or a custom pool).
- Align the array to cache-line boundaries if your language/platform gives you control (`alignas(64)` in C++).

**6. Verify correctness.**
Run the full game or simulation for several minutes. Check that game behavior is identical. Any difference is a bug in your refactor. Fix it before measuring performance.

**7. Profile again.**
Measure the same metric under the same conditions. Compare. If L3 misses dropped and frame time improved, the layout change is working. If the results are ambiguous, increase the object count (stress test) or add hardware counter instrumentation.

**8. Evaluate readability cost.**
SoA is less readable than AoS. Passing a single logical "entity" around is awkward when its fields are in separate arrays. Decide whether to wrap the parallel arrays in accessor functions or a view struct. Keep the fast path (the hot loop) direct and the ergonomic wrapping in helpers that are not on the hot path.

---

## Produce the Artifact

Here is how to deliver the lesson handle — restructuring a hot loop's data layout and measuring the improvement — as a concrete self-check you can walk through right now.

### Choose a scenario

Pick one of these, whichever matches your current work:
- A particle system with > 1,000 particles updated every frame
- A crowd or unit AI system ticking > 500 agents per frame
- A physics or cloth simulation over many nodes
- Any `for (auto& obj : objects)` loop where `objects` is a vector of individually heap-allocated smart pointers or polymorphic base classes

If you are working in Unity or Unreal with DOTS/Mass already, pick a MonoBehaviour or Actor loop that has not been migrated yet.

### Step A: Write the AoS baseline

Write or identify the current loop. A simplified example in C++:

```cpp
// AoS layout — baseline
struct Enemy {
    Vec3   position;      // 12 bytes — hot
    Vec3   velocity;      // 12 bytes — hot
    float  health;        // 4 bytes  — warm (checked on hit)
    float  attackCooldown;// 4 bytes  — warm
    uint32 aiState;       // 4 bytes  — cold (updated ~1/s)
    uint32 animationId;   // 4 bytes  — cold (renderer reads)
    // ... total: 40 bytes, but conceptually 24 bytes of hot data
};

std::vector<Enemy> enemies; // 10,000 enemies

void UpdateEnemies(float dt) {
    for (auto& e : enemies) {
        e.position += e.velocity * dt;  // only touches hot fields
        // but loads all 40+ bytes per enemy into cache
    }
}
```

Profile this. Record frame time. Note any cache-miss data if available.

### Step B: Separate hot and cold, go SoA

```cpp
// SoA layout — refactored
struct EnemyPool {
    // Hot arrays — tightly packed, iterated every frame
    std::vector<Vec3>   positions;      // 12 bytes per entry
    std::vector<Vec3>   velocities;     // 12 bytes per entry

    // Warm arrays — touched on collision or damage events
    std::vector<float>  healths;
    std::vector<float>  attackCooldowns;

    // Cold arrays — infrequent access
    std::vector<uint32> aiStates;
    std::vector<uint32> animationIds;

    size_t count = 0;
};

EnemyPool pool;

void UpdateEnemies(float dt) {
    const size_t n = pool.count;
    Vec3*  pos = pool.positions.data();
    Vec3*  vel = pool.velocities.data();
    for (size_t i = 0; i < n; ++i) {
        pos[i] += vel[i] * dt;
    }
}
```

In this version:
- The loop reads 24 bytes per enemy (two `Vec3`s).
- A 64-byte cache line holds ~2.6 full position+velocity pairs — not ideal because `Vec3` is 12 bytes so `pos` and `vel` are in separate arrays.
- But both arrays are contiguous, so the prefetcher runs ahead sequentially. You get essentially free prefetching after the first few iterations.
- The `healths`, `attackCooldowns`, `aiStates`, `animationIds` arrays are never touched by this loop and never evict useful data from cache.

### Step C: Go further — interleave hot fields if they always move together

If position and velocity are always read together in the hot loop, an AoSoA (Array of Struct of Arrays) layout or simply interleaving them can improve prefetch behavior even more:

```cpp
// Packed hot pair — position and velocity interleaved
struct PosVel { Vec3 pos; Vec3 vel; }; // 24 bytes

std::vector<PosVel> posVels; // 24 bytes × 10000 = 240 KB
                              // ~2.67 pairs per cache line

void UpdateEnemies(float dt) {
    for (auto& pv : posVels) {
        pv.pos += pv.vel * dt;
    }
}
```

This is a small struct that fits 2–3 entries per cache line and accesses all of them on each iteration. Whether this beats the separate-arrays SoA depends on your CPU and access pattern — always measure both.

### Step D: Measure and record

Profile both versions. In Unity you can use the Profiler window with deep profiling disabled (it adds overhead) and measure the CPU time of the specific method. In Unreal, use `stat unit` and `stat game` in the console, or the Unreal Insights tool. In a custom engine, wrap the loop in a `std::chrono::high_resolution_clock` call over 1,000 frames and average.

Record:
- Wall time before
- Wall time after
- Percentage improvement
- Object count at which the improvement becomes perceptible

If you have access to a tool like Intel VTune or Linux `perf stat`, record:
- L3 cache miss rate before
- L3 cache miss rate after

You should expect the miss rate to drop significantly and the wall time to follow. The exact numbers depend on your CPU, object count, and how much cold data you separated out.

This measurement is the artifact. A concrete before/after with object count and timing numbers demonstrates that you understand not just the theory but the practice.

---

## Pitfalls

**1. Assuming SoA is always faster.**
SoA wins when a given loop only touches a subset of fields. If your loop reads every field of every object, AoS and SoA have identical memory traffic. The benefit scales with the ratio of hot fields to total fields. If your "hot" struct is already slim and you access all of it, layout changes will not help much.
*Fix:* Always audit what the loop actually touches before restructuring. Do not refactor speculatively.

**2. Benchmarking with too few objects.**
With 100 objects, the entire data set fits in L1 or L2 cache regardless of layout. You will see no difference between AoS and SoA because the cache pressure is not real. You may conclude the technique does not work.
*Fix:* Use a realistic object count — the one you expect in production. For most game simulations, cache effects become pronounced somewhere between 1,000 and 10,000 objects depending on struct size.

**3. Benchmarking in a microbenchmark that does not reflect real load.**
Cache behavior is sensitive to what else is running concurrently. A tight loop over one array in isolation will look faster than the same loop when the renderer, audio, and AI are all fighting for the same cache. Benchmark inside the full game loop, not in isolation.
*Fix:* Measure in the actual game frame, not a synthetic test. Use a scene with realistic workload.

**4. Forgetting virtual dispatch.**
A `std::vector<Component*>` where each element is a different subclass means every call to `Update()` is a virtual dispatch plus a pointer dereference to a scattered heap allocation. Even if the object fields are SoA-organized, the dispatch and dereference add cache pressure.
*Fix:* Eliminate virtual dispatch on the hot path. Use compile-time type information (templates, CRTP), tagged union dispatch, or separate pools per concrete type so each pool's loop is monomorphic.

**5. Creating false sharing.**
In multithreaded simulations, if two threads write to different fields within the same 64-byte cache line, the cache coherence protocol forces the line to bounce between cores on every write — this is false sharing. A thread writing `position[i]` and a thread writing `velocity[i]` for different `i` values could both end up touching the same cache line if the arrays are poorly aligned.
*Fix:* Pad hot structs or partition work so threads write to non-overlapping cache-line-aligned regions. In SoA layouts, if position and velocity are separate arrays with 16-byte alignment and different threads work on non-overlapping index ranges, false sharing is generally not an issue. The problem arises more with small shared counters or flags interleaved with per-object data.

**6. Making the code unmaintainable.**
SoA layouts can scatter logically related data and make the codebase hard to understand for engineers who are not performance experts. Engineers will incorrectly add new fields to the wrong array or fail to keep the parallel arrays in sync.
*Fix:* Centralize the pool and wrap it in a small API: `AddEnemy()`, `RemoveEnemy()`, `GetPosition(id)`. The hot loop still accesses raw arrays directly. The rest of the codebase goes through the API. Document the layout decision clearly.

**7. Ignoring alignment and padding.**
A `Vec3` is 12 bytes. Three of them back-to-back is 36 bytes, which straddles cache lines awkwardly. A `Vec4` (with a `w` component you do not use) is 16 bytes — cleanly aligned, four per cache line, and SIMD-friendly. The unused `w` wastes memory but simplifies alignment.
*Fix:* Check that your hot structs are sized and aligned in multiples of 16 or 32 bytes. Use `sizeof()` and `alignof()` to inspect. In practice, `Vec3` is fine in sequential arrays; use `Vec4` if you need SIMD or are seeing alignment stalls.

**8. Conflating data locality with algorithmic improvement.**
Cache-friendly layout makes the loop faster per iteration. But if you are doing O(n²) comparisons and n = 100,000, no amount of SoA will save you — the problem is algorithmic. Layout optimization multiplies the efficiency of a correct algorithm; it does not substitute for one.
*Fix:* Before rearranging data, confirm the loop's algorithmic complexity is appropriate. Spatial partitioning (broadphase), level-of-detail culling, and sleeping are often more impactful than layout at high entity counts.

---

## Terms Used

- **Memory hierarchy**: The series of increasingly large, increasingly slow storage levels (registers, L1, L2, L3, RAM, disk) that a CPU uses to access data.
- **Cache**: A small, fast memory layer between the CPU's registers and main RAM, designed to hold recently or frequently accessed data so future accesses are faster.
- **Cache line**: The minimum unit of data transferred between cache levels and RAM — typically 64 bytes on x86 and modern ARM. Loading any address loads the full 64-byte line containing it.
- **Cache hit**: A memory access satisfied by data already present in one of the cache levels. Fast — a few cycles.
- **Cache miss**: A memory access that requires fetching data from a slower cache level or from RAM. An L3 miss stalls the pipeline for ~100–300 cycles.
- **L1 / L2 / L3 cache**: The three levels of cache (Level 1 being smallest and fastest). L1 and L2 are typically private per core; L3 is shared across cores.
- **Hardware prefetcher**: A circuit inside the CPU that watches memory access patterns and speculatively loads cache lines it predicts will be needed soon. Works well for sequential access, fails on random access.
- **Data locality**: The property of organizing data so that values needed close together in time are also close together in memory, maximizing cache hit rates.
- **Sequential access**: Accessing memory addresses in a monotonically increasing (or decreasing) order, stepping by a fixed stride. Prefetcher-friendly.
- **Random access**: Accessing memory at unpredictable, scattered addresses. Defeats the hardware prefetcher.
- **Array of Structs (AoS)**: A layout where each object is stored as one struct, and objects are stored in a contiguous array. Natural for OOP; fields from different objects are interleaved in memory.
- **Struct of Arrays (SoA)**: A layout where each field of all objects is stored in its own contiguous array. Fields for a single logical object are spread across multiple arrays, indexed by the same integer.
- **Hot data**: Fields accessed on every iteration of a frequently executed loop.
- **Cold data**: Fields accessed rarely or on infrequent events (initialization, save/load, rare state transitions).
- **Hot/cold data separation**: The practice of splitting a struct into separate hot and cold structs (with parallel arrays) so that tight loops only load hot data into cache.
- **Data-oriented design (DOD)**: A programming philosophy that designs data layout and transformation pipelines to match hardware realities (cache, SIMD, prefetch), rather than modeling code around objects and inheritance hierarchies.
- **Pointer chasing**: An access pattern where you read a value at one address, then use that value as the next address to read — as in linked lists and object pointer indirection. Defeats the prefetcher.
- **Heap fragmentation**: The state where many small allocations scattered across the heap make it impossible to place logically-related data contiguously, increasing cache miss rates.
- **False sharing**: A performance problem in multithreaded code where two threads write to different data that happens to share a cache line, causing the cache coherence protocol to repeatedly invalidate the line.
- **SIMD (Single Instruction, Multiple Data)**: CPU instructions that operate on multiple data values simultaneously (SSE, AVX, NEON). SoA layouts are naturally SIMD-friendly because fields of the same type are contiguous.
- **AoSoA (Array of Struct of Arrays)**: A hybrid layout that groups a small number of objects (e.g., 4 or 8, matching SIMD width) into a mini-SoA struct, then stores those structs in an outer array. Combines SIMD friendliness with a manageable code structure.
- **Virtual dispatch**: Calling a method through a pointer-to-base where the actual method is resolved at runtime via a vtable lookup. Involves pointer dereferences and can scatter execution to code and data at arbitrary memory addresses.
- **Cache eviction**: When the cache is full and a new cache line must be loaded, an existing line is evicted (discarded or written back to the next cache level). Poor locality causes useful lines to be evicted before they can be reused.

---

## Going Deeper

**Before the next rung, practice these things:**

1. **Find a hot loop in your current project.** Count the bytes per iteration, including bytes you do not actually use in the loop body. If cold bytes outnumber hot bytes, you have a restructuring opportunity.

2. **Implement both AoS and SoA versions of a particle or agent system.** Do not guess which is faster — measure both at 1,000, 5,000, and 20,000 objects. Observe where the crossover point is (at small counts, cache pressure is low and AoS may win slightly due to code simplicity; at large counts, SoA wins decisively).

3. **Read Mike Acton's CppCon 2014 talk transcript or watch the video** ("Data-Oriented Design and C++"). Acton's presentation is one of the clearest expositions of this philosophy applied to real game code, and it will reframe how you think about game architecture at the data level.

4. **If you use Unity, write a system once in MonoBehaviour and once using the Jobs system with NativeArray or Burst-compiled jobs.** Observe the difference in both performance and how the data has to be structured for the Burst compiler to accept it. The Burst compiler's restrictions are essentially a checklist of "you must arrange your data in a cache-friendly way."

5. **Look into spatial data structures** (grids, BVH trees, octrees) and note that their efficiency depends critically on how the node data is laid out. A BVH whose nodes are individually heap-allocated is far slower than one stored in a contiguous array. This will become directly relevant in Rung 9.

**Bridging to Rung 9 — Culling, LOD, and Asset Budgets:**

You have now learned to make the loops that run over all your objects run as fast as physics allows. But the fastest code is code that does not run at all. Rung 9 takes this further: if an enemy is behind you, behind a wall, or three kilometers away, why are we ticking its AI, skinning its mesh, or drawing it at full polygon count? Culling is the art of removing objects from expensive processing before it happens — frustum culling, occlusion culling, distance-based sleeping. Level of Detail (LOD) is the art of substituting cheaper representations for distant or unimportant objects. Both techniques interact directly with data locality: a good culling system iterates a compact array of visibility data (hot, cache-friendly), computes a yes/no decision, and only then touches the full per-object data for visible objects. Understanding how your objects are laid out in memory — what you just learned — directly informs how well your culling implementation will perform at scale.
