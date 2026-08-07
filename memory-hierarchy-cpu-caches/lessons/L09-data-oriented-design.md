# Data-Oriented Design in the Wild
> B-trees, columnar formats, SoA layouts, hot/cold splitting, and arenas are not five tricks — they are one principle wearing five costumes: fill every cache line you fetch.

**Tier:** 9/10 - Designing for the Hierarchy | **Lesson handle:** `data-oriented-design`

## Intuition

Imagine you run a warehouse where the only way to retrieve anything is by forklift pallet. You cannot fetch a single item — the forklift always brings back an entire pallet, whether you wanted one screw or the whole load. Your retrieval cost is measured in *pallet trips*, not items.

Now watch two warehouse managers.

The first manager stores things "logically": each customer's order gets its own pallet — a screw, a manual, an invoice, a warranty card, all bundled together because "they belong to the same order." When the picking team needs to check the price on ten thousand invoices, they make ten thousand pallet trips, and each pallet comes back 95% full of stuff nobody asked for.

The second manager asks a different question first: *what do the pickers actually do all day?* They audit invoices in bulk. So she stores all the invoices together, packed shoulder to shoulder. Now one pallet trip returns dozens of invoices, every one of them useful. Same warehouse, same forklift, same big-O — a fraction of the trips.

That is data-oriented design in one move. The pallet is the cache line (or the disk page, or the DRAM row — the principle recurs at every level of the ladder from Lesson 1). The first manager organized data around how humans *talk* about it (objects, records, "an order"). The second organized it around how the machine *touches* it (access patterns). Every structure in this lesson — the B-tree, the Parquet file, the SoA particle system, the hot/cold split struct, the arena allocator — is somebody, somewhere, choosing to be the second manager.

## What's actually happening

By this rung you know the machinery: memory moves in cache lines (Lesson 3), sequential beats random because of prefetching (Lesson 6), pointer chasing serializes latency (Lesson 4), and a miss costs you hundreds of cycles of potential work (Lesson 2). This lesson is about what happens when people *design data structures from those facts forward*, instead of retrofitting.

The unifying metric is **line utilization**: of the 64 bytes you paid a full miss to bring in, how many did your program actually read or write before the line was evicted? If you fetch a line and use 8 bytes of it, you are running your memory system at 12.5% efficiency, and no amount of algorithmic cleverness upstream fixes that. Every technique below is a way of pushing utilization toward 100% — and, as a bonus, of making the *next* access land on a line the prefetcher already guessed.

Let's take the five costumes one at a time.

### 1. B-trees: fan-out is the whole point

A balanced binary search tree and a B-tree are both O(log n) search. In a binary tree, each node holds one key and two pointers; each step of the search is one pointer dereference — one potential cache miss (or, for on-disk trees, one page read) — and it eliminates half the remaining keys. One transfer, one bit of progress. That's the pointer-chasing trap from Lesson 4 formalized into a data structure.

A B-tree node instead holds *many* keys — enough to fill the transfer unit of whatever level of the hierarchy it lives on. For a disk-backed database, nodes are sized to the page (commonly kilobytes); for in-memory B-trees, implementations pick node sizes that span one or several cache lines. Each miss now brings in dozens or hundreds of keys, and a search inside the node is sequential scanning or branch-free binary search over data that is *already resident*. The tree gets dramatically shallower: instead of log₂(n) transfers you pay roughly log_f(n) transfers where f is the fan-out.

The intellectual move is worth naming precisely: **the B-tree accepts more comparisons in exchange for fewer transfers**. Comparisons on resident data are nearly free; transfers are the expensive currency. Bayer and McCreight designed the B-tree in the early 1970s for disks, but the reasoning transfers intact to cache lines — which is why in-memory ordered containers in performance-conscious codebases (e.g., Rust's standard `BTreeMap`, and B-tree replacements for `std::map` in C++ performance libraries) are B-trees rather than red-black trees, even though both are "O(log n)." The hierarchy has more than two levels, so the same idea gets applied recursively: cache-conscious trees pick node layouts friendly to lines *within* pages. (The theory community formalized "do well at every level without knowing the parameters" as cache-oblivious algorithms — a term worth knowing, though in practice most engineered systems just tune for the known page and line sizes.)

### 2. Columnar formats: the database world's SoA

A database row is a struct: `(user_id, name, email, signup_date, lifetime_spend, …)`. A **row store** lays rows contiguously — perfect when your query touches whole rows ("fetch user 4127's full record"), because one transfer brings you everything about that user. This is the OLTP shape: point lookups, single-record updates.

But analytics queries look like `SELECT AVG(lifetime_spend) WHERE signup_date > X`. That touches two columns out of maybe forty. In a row store, every transfer hauls in forty columns to use two — line (and page) utilization in the low single digits, multiplied across millions of rows.

A **column store** transposes the layout: all the `signup_date` values contiguous, all the `lifetime_spend` values contiguous. Now the scan reads *only* the columns the query names, every fetched byte is relevant, the access is perfectly sequential (the prefetcher's favorite food), and as a compounding bonus, a run of same-typed values compresses far better than interleaved heterogeneous rows — so each transferred byte carries even more logical data. This is the design core of Parquet and ORC on disk, Apache Arrow in memory, and the C-Store/Vertica and MonetDB lineage of analytical databases (Stonebraker et al.'s C-Store paper and the MonetDB/X100 work are the canonical citations). Columnar layout also hands vectorized execution to the CPU on a plate: contiguous same-typed values are exactly what SIMD instructions want.

The tradeoff is symmetric and honest: reassembling one *whole row* from a column store means gathering from many separate column arrays — the row store's strength is the column store's weakness. Neither layout is "faster"; each is faster *for the access pattern it was shaped around*. That sentence is the whole discipline.

### 3. AoS vs. SoA: the same transpose, inside your program

The columnar idea, shrunk to a single hot loop. Suppose a particle system:

```c
// AoS: Array of Structures
struct Particle {
    float x, y, z;        // position — hot every frame
    float vx, vy, vz;     // velocity — hot every frame
    float mass;
    uint32_t color;       // used only at render time
    char name[32];        // used only in the debug UI
};
struct Particle particles[N];
```

The physics update loop reads `x, y, z, vx, vy, vz` — 24 bytes of the 72-byte struct. Every cache line fetched during the update is mostly `color` and `name` bytes you didn't ask for. Worse, the stride between consecutive positions is 72 bytes, so consecutive iterations don't share lines the way a packed array would, and the SIMD units can't load four consecutive `x` values with one instruction because the `x`s aren't adjacent.

**SoA (Structure of Arrays)** transposes it:

```c
struct Particles {
    float *x, *y, *z;
    float *vx, *vy, *vz;
    float *mass;
    uint32_t *color;
    char (*names)[32];
};
```

Now the update loop streams six dense float arrays. Every byte of every fetched line is a value the loop uses; the access pattern is six clean sequential streams that hardware prefetchers handle easily; and `x[i..i+7]` sits contiguously, ready for one vector load. This is the layout that Mike Acton's famous CppCon 2014 talk ("Data-Oriented Design and C++") hammered into the games industry, and it's the layout that entity-component systems (ECS) — Unity's DOTS being the highest-profile example — build their whole architecture around: components of the same type stored densely, systems iterating over them linearly.

There's a middle option, **AoSoA** (arrays of small fixed-size structure blocks, e.g., 8 particles' worth of each field interleaved at vector-register granularity), used when you want SIMD-width contiguity but better locality *across* fields than pure SoA gives. Know it exists; reach for it only when profiling says pure SoA's multiple streams are the problem.

And the honest caveat: SoA is a *pattern-specific* win. If your dominant access is "grab everything about entity i" (the OLTP shape again), AoS is the right layout — one line fetch gets the whole entity. Transposing to SoA would turn that single fetch into eight scattered ones. Layout follows loop.

### 4. Hot/cold splitting: SoA's surgical little sibling

Sometimes you can't (or needn't) fully transpose. Hot/cold splitting just asks: *which fields does the hot loop touch?* and moves everything else out:

```c
struct ParticleHot  { float x, y, z, vx, vy, vz; };      // 24-byte... the loop's world
struct ParticleCold { float mass; uint32_t color; char name[32]; };

struct ParticleHot  hot[N];   // dense, streamed every frame
struct ParticleCold cold[N];  // touched rarely, indexed in parallel
```

The hot array's density roughly triples versus the original struct — three times as many particles per cache line, one third the memory traffic for the same loop. The cold data still exists, still parallel-indexed by the same `i`, just no longer squatting in the lines your inner loop pays for. Drepper discusses exactly this — reordering and splitting structure elements by access pattern — in *What Every Programmer Should Know About Memory* (section 6, on cache-friendly code).

The same instinct applies inside a single struct even without splitting: order members so that fields used together sit together (ideally within one line), and keep a rarely-consulted 200-byte config blob from sitting between two fields your loop alternates over. It also composes with Lesson 8: hot/cold splitting plus alignment is how you keep a frequently-written field from false-sharing a line with a frequently-read one.

### 5. Arena allocation: locality you choose at allocation time

Everything above is about *layout within* a structure. Arenas are about *where allocations land relative to each other*.

A general-purpose heap allocator serves all callers, so objects allocated by your parser end up interleaved with objects allocated by the logger, the string pool, and whatever else was running. Two nodes your traversal will visit back-to-back may live in different corners of the address space. Per-object headers add overhead, and after enough churn, fragmentation scatters things further. The result is that "walk this freshly built tree" becomes a random-access pattern through the heap — pointer chasing (Lesson 4) with maximally unhelpful placement.

An **arena** (a.k.a. region, or a bump allocator over a big block) is brutally simpler: grab a large contiguous block, allocate by bumping a pointer, free everything at once by resetting it. Consequences, in hierarchy terms:

- **Allocation-order locality.** Objects allocated together sit together. If you build a tree by allocating nodes in roughly traversal order, traversal becomes roughly sequential — the prefetcher can actually help with what used to be a pure pointer chase.
- **No per-object header waste**, so real data density per line goes up.
- **Whole-lifetime free** means no fragmentation of the arena's interior, and no free-list metadata getting dragged through cache.

Arenas appear wherever a batch of allocations shares a lifetime: per-request arenas in servers, per-frame arenas in games, per-phase arenas in compilers (ASTs are the textbook case — build during parse, drop the whole arena after codegen). The constraint is exactly the lifetime coupling: arenas are wrong when objects genuinely die at unrelated times.

### One principle, five costumes

```mermaid
graph TD
    P["Fill every cache line you fetch\n(pay for a transfer -> use the transfer)"]
    P --> BT["B-tree\nfat nodes match the transfer unit\n-> fewer, fuller transfers"]
    P --> COL["Columnar formats\nstore what queries scan together\n-> only wanted columns move"]
    P --> SOA["AoS -> SoA\ntranspose structs to arrays\n-> dense streams, SIMD-ready"]
    P --> HC["Hot/cold split\nevict cold fields from hot lines\n-> more entities per line"]
    P --> AR["Arena allocation\nco-locate by lifetime & order\n-> pointer walks become streams"]
```
**One principle fans out into five named techniques — each is line utilization applied at a different layer: node shape, file format, struct layout, field placement, allocator.**

Notice the two axes the techniques move along. B-trees and arenas mostly improve *where the next access lands* (fewer transfers, more sequential ones). Columnar, SoA, and hot/cold mostly improve *what's inside each transfer* (fewer wasted bytes). The best systems move along both at once.

And notice what data-oriented design, as a philosophy, actually claims — because it's stronger than "use these five tricks." The claim (Acton's formulation, echoed in Richard Fabian's *Data-Oriented Design* book and Noel Llopis's earlier Game Developer article that popularized the term) is that **the shape of your data should be derived from the statistically common transformations over it, not from the domain's noun-vocabulary**. "Where there's one, there are many" — you almost never process *a* particle, *a* row, *an* AST node; you process batches, so design for the batch. Object-oriented modeling, whatever its software-engineering virtues, defaults to the first warehouse manager: it bundles data by conceptual identity and hides layout behind interfaces, which is precisely the information the memory hierarchy punishes you for ignoring.

> **Common misconception:** "SoA is the cache-friendly layout and AoS is the naive one." No — *the access pattern picks the winner.* SoA wins when loops sweep a few fields across many entities. AoS wins when you touch most fields of one entity at a time; there, SoA turns one line fetch into many scattered ones. Row stores did not survive four decades of column-store papers by accident: OLTP workloads really do want rows. The failure mode isn't choosing AoS — it's choosing *either* without asking what the dominant loop does.

### How to choose: read the access pattern first

```mermaid
flowchart TD
    Q["What does the dominant access\npattern look like?"] --> A{"Few fields,\nmany records?"}
    A -- yes --> SOA2["SoA / columnar layout\n(full transpose)"]
    A -- no --> B{"Most fields of one\nrecord at a time?"}
    B -- yes --> AOS2["Keep AoS / row layout;\norder co-used fields together"]
    B -- no --> C{"Hot subset of fields,\ncold remainder?"}
    C -- yes --> HC2["Hot/cold split"]
    C -- no --> D{"Ordered search or range\nscans over big keyspace?"}
    D -- yes --> BT2["B-tree-style fat nodes\nsized to the transfer unit"]
    D -- no --> E{"Many small allocations,\nshared lifetime?"}
    E -- yes --> AR2["Arena, allocated in\ntraversal order"]
    E -- no --> M["Measure before touching anything\n(Lesson 10)"]
```
**The decision is mechanical once you can state the dominant access pattern — and if you can't state it, that's your real problem, and measurement comes first.**

## The workflow (copy this)

A repeatable procedure for applying this rung to a real codebase:

1. **Find the loop that matters.** Profile (or reason from load) to the one or two loops where the program spends its memory-bound time. Data-oriented redesign of a cold path is pure cost. → *Verify: you can name the loop and roughly what fraction of runtime it owns.*
2. **Write down the access pattern as a sentence.** "For each of N particles, read position+velocity, write position." "For each query, read 2 of 40 columns across all rows." The sentence format forces the fields-per-record × records-per-pass shape into the open. → *Verify: the sentence names the fields touched and the iteration order.*
3. **Compute line utilization by hand.** Bytes-the-loop-uses-per-record ÷ bytes-per-record-actually-resident (struct size including padding, rounded up to line granularity for strided access). Under ~50% is a flag; under ~15% is a fire. → *Verify: a number, not a feeling.*
4. **Pick the costume from the decision tree above.** Few-fields-many-records → transpose (SoA/columnar). Hot subset → split. Ordered search → fatten nodes. Allocation scatter → arena. → *Verify: you can say which axis you're improving — bytes-per-transfer or transfers-per-operation.*
5. **Change the layout behind the narrowest possible seam.** Introduce an accessor or handle so the transposed/split layout doesn't leak into every call site; convert the hot loop to iterate the new layout directly (the loop is the one place the layout *should* be visible). → *Verify: it compiles, tests pass, the hot loop touches the new arrays directly.*
6. **Re-measure the same benchmark, and check the counters.** Wall time and cache-miss counters (`perf stat -e cache-misses,LLC-load-misses`, or your platform's equivalent) before vs. after, same inputs. If misses dropped but time didn't, you weren't memory-bound — Lesson 10's territory. → *Verify: before/after numbers recorded side by side.*
7. **Write down the coupling you created.** SoA couples the layout to the loop's field set; arenas couple lifetimes; hot/cold splits couple "hotness" assumptions. When the access pattern changes, this note is what saves the next engineer. → *Verify: one paragraph in the commit message or a comment at the layout definition.*

| Technique | Improves | Costs you | Reach for it when |
|---|---|---|---|
| B-tree / fat nodes | Transfers per lookup (depth) | Node-internal complexity, insert shifting | Ordered lookups/range scans over data bigger than cache |
| Columnar / Parquet-style | Bytes moved per scan, compression, SIMD | Row reassembly, point-update cost | Analytics: few columns, many rows |
| SoA | Line utilization + SIMD in hot sweeps | Whole-record access scatters; API churn | Loops sweep few fields across many records |
| Hot/cold split | Hot-line density, minimal disruption | Two parallel arrays to keep in sync | A minority of fields dominate the traffic |
| Arena | Placement locality, alloc/free cost | Lifetime coupling; no individual free | Many small allocations, one shared lifetime |

**Each row buys line utilization with a different currency — the table is a price list, not a ranking.**

## Produce the artifact

**Build the transpose demo you'll reuse for the rest of your career** — a single small program plus a one-page writeup proving the AoS→SoA and hot/cold effects on your own machine.

1. In C, C++, Rust, or Zig (a language with layout control), define an AoS `Particle` of roughly 64-96 bytes: `x, y, z, vx, vy, vz` plus deliberate cold ballast (a name buffer, a color, a couple of doubles you never touch). Allocate a few million.
2. Write the hot loop: one physics-style pass (`x += vx * dt;` etc.) repeated enough times to run for at least a second. Use the result (sum the positions and print) so the compiler can't delete the loop.
3. Implement the same loop three ways over the same logical data: (a) AoS, (b) hot/cold split, (c) full SoA. Randomize nothing — this is the sequential-sweep scenario where layout is the only variable.
4. Predict, *in writing, before running*: your expected ordering of (a)/(b)/(c) and a rough ratio, derived from your own line-utilization arithmetic (struct size vs. bytes used).
5. Measure wall time for each, and if you have access to hardware counters (`perf stat` on Linux; on Windows, WSL2 with perf, or VTune/AMD uProf), record cache-miss counts too. Run each variant several times; report the spread, not one lucky run.
6. Write the one-pager: the three layouts, your predicted ratios, the measured ratios, the counter deltas, and one honest paragraph on where prediction and measurement disagreed and why (compiler vectorization of the SoA loop is the usual surprise contributor — note whether it happened by checking the asm or `-fopt-info-vec` / equivalent).

Stretch goal: add a fourth variant — the AoS loop but iterating in *random* index order — and watch layout stop mattering as the prefetcher gives up. That contrast (layout dominates sequential sweeps; ordering dominates random access) is the whole lesson in two bars of a chart.

You've proven the rung when your one-pager's *predicted* ratios were in the right order and the right ballpark before you ran anything — prediction, not measurement, is the skill.

## Pitfalls

- **Transposing a layout nobody sweeps.** SoA-ifying a struct whose dominant access is whole-record lookups makes things slower and every call site uglier. Step 2 of the workflow (the access-pattern sentence) exists to prevent exactly this.
- **Optimizing the cold path.** A gorgeous hot/cold split on a loop that owns 2% of runtime is a refactor, not an optimization. Profile first; Amdahl is undefeated.
- **Forgetting that layouts are load-bearing coupling.** After you go SoA, adding "just one field" to the hot loop's working set means touching the layout, not just the loop. After you arena-allocate, one object that needs to outlive the batch breaks the scheme. Data-oriented designs are *less* flexible than object soup — that's the price of the speed, and it should be paid knowingly (and documented, per workflow step 7).
- **Benchmarking the layout but shipping a different access pattern.** The microbenchmark sweeps sequentially; production interleaves the sweep with hash lookups that evict everything. Line utilization is a property of the *pair* (layout, access pattern) — validate with realistic interleaving before declaring victory (full treatment in Lesson 10).
- **Hand-vectorizing what the transpose already unlocked.** Often the honest sequence is: transpose to SoA, *then* check whether the autovectorizer took the win before writing intrinsics. Skipping the check leaves you maintaining intrinsics that buy nothing.
- **Treating parallel arrays as free.** Hot/cold splits and SoA create index-coupled arrays that must stay in sync through inserts, deletes, and sorts. Swap-remove on one array and not its siblings is the classic silent corruption. Wrap the arrays in one type that owns all mutations.
- **Cargo-culting ECS.** Adopting an entity-component system for a program with a thousand entities and no hot sweep imports a lot of architecture for a benefit that never arrives. ECS is SoA's *consequence* at scale, not a starting requirement.

## Terms used

- **Data-oriented design (DOD):** designing data layout from the dominant transformations over the data, rather than from domain-object modeling.
- **Line utilization:** fraction of a fetched cache line's bytes that the program actually uses before eviction.
- **AoS / SoA / AoSoA:** array of structures (records contiguous) / structure of arrays (fields contiguous) / hybrid with small fixed-size interleaved blocks.
- **Row store / column store:** database layouts that are AoS/SoA at page scale; row stores favor whole-record access (OLTP), column stores favor few-column scans (OLAP).
- **B-tree fan-out:** number of children per node; higher fan-out means fuller transfer units and a shallower tree.
- **Cache-oblivious algorithm:** one designed to exploit every level of the hierarchy without knowing line/page sizes as parameters.
- **Hot/cold splitting:** separating frequently-accessed struct fields from rarely-accessed ones into distinct allocations.
- **Arena (region) allocation:** bump-allocating from a contiguous block and freeing the whole block at once, trading individual lifetimes for placement locality.
- **ECS (entity-component system):** an architecture storing same-typed components densely and processing them in linear system sweeps — SoA institutionalized.
- **Working set:** the set of data a loop touches per pass; the thing you're trying to shrink and densify.

## Going deeper

- **Ulrich Drepper, *What Every Programmer Should Know About Memory* (2007)** — section 6 is the direct source for struct reordering, hot/cold splitting, and cache-friendly programming discipline.
- **Hennessy & Patterson, *Computer Architecture: A Quantitative Approach*** — the memory-hierarchy chapters for the machinery underneath everything here.
- **Mike Acton, "Data-Oriented Design and C++", CppCon 2014** — the canonical polemic; "where there's one, there are many" and the case against layout-blind OO in performance code.
- **Noel Llopis, "Data-Oriented Design" (Game Developer magazine, 2009)** — the article generally credited with popularizing the term.
- **Richard Fabian, *Data-Oriented Design* (book; free online edition)** — the long-form treatment, including ECS reasoning.
- **R. Bayer & E. McCreight, "Organization and Maintenance of Large Ordered Indexes" (1972)** — the original B-tree paper; read it noticing that every argument about disk pages applies to cache lines.
- **Stonebraker et al., "C-Store: A Column-oriented DBMS" (VLDB 2005)** and **Boncz, Zukowski & Nes, "MonetDB/X100: Hyper-Pipelining Query Execution" (CIDR 2005)** — the two pillars of the modern columnar-analytics argument.
- **Frigo, Leiserson, Prokop & Ramachandran, "Cache-Oblivious Algorithms" (FOCS 1999)** — the theory of layouts that respect every level at once.

## Check yourself

1. State the single principle that unifies B-trees, columnar formats, SoA, hot/cold splitting, and arenas — and for each of the five, say in one clause *how* it serves that principle.
2. A binary search tree and a B-tree are both O(log n). Explain, in terms of transfers vs. comparisons, why the B-tree wins on data larger than cache — and what the B-tree pays for the win.
3. Your teammate proposes converting the `User` struct to SoA. What single question do you ask before agreeing, and what answer would make SoA the *wrong* call?
4. Why does an arena allocator improve traversal speed for a pointer-linked tree even though the traversal is still pointer chasing? What allocation-time choice maximizes the effect?
5. You hot/cold split a struct and the hot loop gets faster — name two new maintenance hazards you just created.

<details><summary>Answers</summary>

1. **Fill every cache line (transfer unit) you fetch.** B-trees: size nodes to the transfer unit so each miss delivers many keys. Columnar: store only-what-queries-scan contiguously so scans move no dead bytes. SoA: transpose so hot loops stream dense arrays of exactly the fields they use. Hot/cold: evict rarely-used fields so hot lines carry more records each. Arenas: co-locate allocations in order so walks land on already-fetched or prefetched lines.
2. In a BST each transfer (node fetch) yields one key — one comparison of progress per miss. The B-tree packs many keys per node, so one transfer funds many comparisons on resident data; depth drops from log₂(n) transfers to log_fanout(n). It pays with more work per node (scanning/shifting within fat nodes) and more complex insert/split logic — cheap currency (resident comparisons) traded for expensive currency (transfers).
3. "What does the dominant loop over users actually touch?" If the answer is "most fields of one user per operation" (point lookups, whole-record CRUD — the OLTP shape), SoA is wrong: it scatters one record across many arrays, turning one line fetch into several.
4. Because locality of *placement* improves even though the access is still through pointers: nodes allocated from one contiguous block sit near each other (no interleaving with unrelated heap traffic, no per-object header bloat), so consecutive dereferences land on nearby — often already-resident or prefetched — lines. Allocating nodes in (approximate) traversal order maximizes it, making the walk approach a sequential stream.
5. (a) Two parallel index-coupled arrays that must stay synchronized through every insert/delete/sort — desync is silent corruption; (b) a frozen assumption about which fields are "hot" — when the access pattern changes, the split can invert into a pessimization, so the assumption needs to be documented and re-checked.

</details>

## TL;DR

- One principle, five costumes: **fill every cache line you fetch** — B-trees, columnar formats, SoA, hot/cold splits, and arenas are the same idea applied to node shape, file format, struct layout, field placement, and allocator.
- The metric is **line utilization**: bytes used ÷ bytes transferred. Compute it by hand for your hot loop before redesigning anything.
- **B-trees** trade cheap resident comparisons for expensive transfers: fat nodes sized to the page/line make the tree shallow in the currency that matters.
- **Column stores** are SoA at database scale: scans move only the columns queried, sequentially, compressibly, SIMD-ready. Row stores remain right for whole-record (OLTP) access.
- **SoA vs. AoS has no universal winner** — the dominant access pattern picks: few-fields-many-records → SoA; whole-record-at-a-time → AoS.
- **Hot/cold splitting** is the low-disruption version: move the fields the loop never touches out of the lines the loop pays for.
- **Arenas** buy placement locality at allocation time — objects that are walked together get allocated together, turning pointer chases into near-streams — at the price of one shared lifetime.
- Every one of these trades **flexibility for locality**: layouts become coupled to loops, lifetimes to batches. Document the coupling you create.
- Procedure: name the hot loop → write the access-pattern sentence → compute utilization → pick the costume → change layout behind a seam → re-measure with counters.
- Prediction is the skill: you've internalized this rung when you can rank layouts and estimate ratios *before* running the benchmark. Measurement (Lesson 10) is how you stay honest.
