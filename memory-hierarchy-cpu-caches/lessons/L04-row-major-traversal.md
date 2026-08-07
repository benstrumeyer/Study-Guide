# Row-Major and the Traversal Traps
> The order you walk your data decides how much of every fetched cache line you actually use — and the wrong order can waste almost all of it.

**Tier:** 4/10 - The Traversal Traps | **Lesson handle:** `row-major-traversal`

## Intuition

Imagine a warehouse where inventory arrives only by the crate. You need 1,000 specific items. If the items you need are packed sixteen to a crate, you unload about 63 crates and use everything in each one. If, instead, each item you need sits alone in its own crate surrounded by fifteen things you don't want, you unload 1,000 crates for the same 1,000 items — sixteen times the truck traffic for the identical shopping list.

The crate is the cache line (Lesson 3). The truck traffic is memory bandwidth and miss latency. And here is the part this lesson adds: *you* choose the packing, because *you* choose the traversal order. A 2D array in C is one long shelf of crates. Walk it one way and every crate you open is full of what you need next. Walk it the other way and you open a crate, take one item, and by the time you circle back for its neighbor, that crate has been shipped back to the warehouse.

Nothing about the algorithm changes. Same elements visited, same number of adds, same big-O. Only the *order* changes — and the order decides whether the memory system is your ally or your bottleneck.

## What's actually happening

### Memory is one-dimensional; your arrays are not

DRAM is a flat sequence of byte addresses. A 2D array is a fiction the compiler maintains for you, and it maintains it with one of two layout conventions:

- **Row-major order:** rows are laid out contiguously, one after another. Element `a[i][j]` of an `R x C` array lives at offset `(i * C + j) * sizeof(element)` from the base. Walking `j` (the last index) moves you one element at a time through memory. This is the convention of C, C++, Rust, and NumPy's default layout.
- **Column-major order:** columns are contiguous. `a(i, j)` lives at offset `(j * R + i) * sizeof(element)`. Walking `i` (the *first* index) is the contiguous direction. This is the convention of Fortran, MATLAB, R, and Julia.

Neither is better. What matters is that **your loop order agrees with your language's layout**. The trap is universal precisely because the "wrong" order looks completely innocent in source code.

```c
// C, row-major. R x C matrix of 8-byte doubles.

// GOOD: inner loop walks j -> consecutive addresses, stride 8 bytes
for (int i = 0; i < R; i++)
    for (int j = 0; j < C; j++)
        sum += a[i][j];

// BAD: inner loop walks i -> stride is C*8 bytes between accesses
for (int j = 0; j < C; j++)
    for (int i = 0; i < R; i++)
        sum += a[i][j];
```

Both loops read every element exactly once. Both are O(R·C). The second one can be dramatically slower on large matrices, and everything below explains exactly why.

```mermaid
graph TD
    subgraph Logical["Logical 2D view (3x4)"]
        L["a[0][0] a[0][1] a[0][2] a[0][3]<br/>a[1][0] a[1][1] a[1][2] a[1][3]<br/>a[2][0] a[2][1] a[2][2] a[2][3]"]
    end
    subgraph Memory["Actual memory (row-major, one flat line)"]
        M0["a[0][0]"] --> M1["a[0][1]"] --> M2["a[0][2]"] --> M3["a[0][3]"] --> M4["a[1][0]"] --> M5["a[1][1]"] --> M6["a[1][2]"] --> M7["a[1][3]"] --> M8["a[2][0]"] --> M9["..."]
    end
    Logical -."compiler flattens via (i*C + j)".-> Memory
```

**The 2D grid is a fiction: memory is one flat line, and in row-major layout each row's elements sit shoulder to shoulder while vertically adjacent elements sit a full row-length apart.**

### Stride: the one number that predicts line utilization

**Stride** is the distance in bytes between consecutive memory accesses in a loop. It is the single most useful number for predicting traversal performance:

- **Stride = element size (unit stride / stride-1):** every byte of every cache line you fetch gets used before the line is evicted. With 8-byte doubles on 64-byte lines, one miss buys you the next 7 elements for free — roughly one miss per 8 accesses, and the hardware prefetcher (Lesson 6 territory) hides even those.
- **Stride < line size but > element size:** you use some fraction of each line. Stride-16 with 8-byte elements uses 2 of every 8 doubles per line — 25% utilization.
- **Stride ≥ line size:** every access lands on a *different* cache line. Utilization drops to `element_size / line_size` — for a double on a 64-byte line, 12.5%. You fetch 64 bytes and use 8. Eight times the memory traffic of unit stride for the same useful data.

The column-walking loop above has stride `C * 8` bytes. For any matrix wide enough that `C * 8 ≥ 64` — that is, C ≥ 8 doubles — every single access misses to a fresh line (until the row wraps around, if the matrix is small enough for rows to survive in cache; more on that below).

| Access pattern | Stride | Bytes used per 64-byte line | Relative memory traffic |
|---|---|---|---|
| Sequential doubles | 8 B | 64 (100%) | 1x |
| Every other double | 16 B | 16 (25%) | 4x |
| Column walk, wide row-major matrix | row width | 8 (12.5%) | 8x |
| Pointer chase, scattered heap | unpredictable | often 8-16 | up to 8x, plus serialized latency |

**Stride determines what fraction of each fetched line is useful; once stride reaches the line size, you pay a full line of traffic for a single element.**

### Why the small-matrix case hides the trap

Here is the subtlety that bites people in testing: the column-order loop is only slow when the data outgrows the cache. Walking column-first, you touch one element per row, each on its own line. Those lines stay resident. When the inner loop wraps to the next column, you re-touch the *same* lines — hits this time. So if `R` rows × 64 bytes of touched lines fits in L1 or L2, the wrong loop order costs little, and your unit test on a 100×100 matrix shows "no difference."

Scale to a matrix where the set of touched lines exceeds the cache, and the lines from the top of the matrix are evicted before the loop wraps back to reuse them. Now every access in every column is a fresh miss. The same code that benchmarked fine at small size falls off a cliff at production size. This is the working-set threshold from Lesson 3 expressing itself through traversal order, and it is why "we tested it and it was fine" is not evidence.

There's a second, sneakier effect at particular matrix widths: when `C * sizeof(element)` is a large power of two, column walking makes successive accesses collide in the same cache sets, evicting each other even when total data would fit. That conflict-miss cliff is Lesson 5's story; here, just note that power-of-two row widths make a bad traversal even worse.

### The prefetcher takes sides

Modern CPUs watch your access stream and speculatively fetch lines ahead of you (the full machinery is Lesson 6). What matters now: hardware prefetchers are built to recognize *sequential and constant-stride* patterns. A unit-stride walk is the easiest possible pattern — the prefetcher streams lines in ahead of you, and many of your "misses" are already resolved when you arrive. A huge-stride column walk may still be detected as a constant stride, but prefetchers typically will not cross page boundaries, and a large stride crosses pages constantly, kneecapping the help. A pointer chase gives the prefetcher nothing at all to predict.

So the gap between good and bad traversal is even bigger than the line-utilization arithmetic suggests: good traversal gets 100% line utilization *and* prefetch cover; bad traversal gets 12.5% utilization *and* faces raw miss latency.

### Pointer chasing: the pathological traversal

The column-walk trap wastes line bytes but at least the addresses are computable in advance. Linked structures — linked lists, naive binary trees, graphs of heap-allocated nodes, long `hash-bucket → node → node` chains — commit two additional sins:

1. **No spatial locality guarantee.** Each node was allocated wherever the allocator had space, possibly interleaved with unrelated allocations, possibly scattered further by years of churn. Consecutive list nodes can live on arbitrary lines anywhere in the heap. Every hop is potentially a miss to a random line, of which you use maybe 16 bytes (a value and a `next` pointer).
2. **Serialized latency.** This is the deeper wound. In `node = node->next`, the address of the next load *is the result of the current load*. The CPU cannot begin fetching node N+1 until node N arrives. Out-of-order execution, which normally overlaps many memory requests in flight, has nothing to overlap — the loads form a dependency chain, and you pay full memory latency *per hop*, one after another. An array walk with the same number of elements lets the CPU (and prefetcher) keep many line fetches in flight simultaneously.

This is why "linked list vs. array" benchmarks so reliably humiliate the linked list even for workloads — like traversal-heavy processing — where the list's big-O is identical. The list pays `hops × full latency`, serialized; the array pays `lines × latency`, overlapped and prefetched, with 8x fewer lines to boot.

> **Common misconception:** "Iterating a linked list is O(n) and iterating an array is O(n), so for a pure scan they're basically the same speed." They are not remotely the same speed, and the gap is not a constant factor you can wave away — it *grows* as data outgrows each cache level. The array scan is limited by bandwidth over prefetched, fully-utilized lines; the list scan is limited by serialized round-trip latency to wherever each node happens to live. Big-O counts operations; it does not model the fact that one traversal's memory requests can overlap and the other's cannot.

The same logic indicts arrays *of pointers* to heap objects (the default shape of collections in Java, Python, and most managed languages): the array itself scans beautifully, but touching each element adds a dependent hop to a scattered object. One level of pointer chase per element, industrialized.

### Fix #1: loop interchange

When the loops are *perfectly nested* and the statements inside carry no dependence that the swap would violate, simply reorder the loops so the innermost one walks the contiguous index. That's the entire fix for the summation example — swap the two `for` lines. Optimizing compilers can sometimes do this for you (it's a standard transformation in the loop-optimization literature, covered at length in Hennessy & Patterson), but they must *prove* the swap is safe, and aliasing, function calls, or complex indexing frequently block that proof. Never assume the compiler saved you; check (Lesson 10 covers how to check honestly).

Interchange has limits. Some computations genuinely need to touch one array row-wise and another column-wise *in the same loop nest*. The canonical example is matrix multiplication `C = A × B`: in the naive `i, j, k` ordering, `A` is read along rows (good, row-major) but `B` is read along columns (bad). No permutation of the three loops fixes both operands at once for all three matrices — reordering to `i, k, j` makes `B` and `C` accesses unit-stride and is a big practical win, but the deeper problem remains: each matrix is re-scanned many times, and once the matrices exceed cache, all that re-scanning is re-*missing*.

### Fix #2: tiling (loop blocking)

Tiling attacks the re-scanning problem directly. Instead of walking entire rows and columns, you partition the computation into small blocks — *tiles* — chosen so the tiles' working set fits in cache, and you finish all the work within a tile before moving on.

For matrix multiply: rather than computing each element of `C` by streaming a full row of `A` against a full column of `B`, you compute a `T x T` block of `C` at a time, using a `T x T` block of `A` and a `T x T` block of `B`. Pick `T` such that three `T x T` tiles fit comfortably in the target cache level. Each tile of `B` is loaded once and *reused across the whole tile computation* while it's still resident — you convert what would be capacity misses on giant column scans into hits on a small, hot working set. The data you fetch gets used many times before eviction, which is temporal locality (Lesson 3) manufactured deliberately.

This isn't an exotic trick; it is *the* structural idea inside every serious linear-algebra library (BLAS implementations are, at heart, towers of tiling tuned per cache level), and it generalizes: image processing kernels tile over pixel blocks, stencil computations tile over grid patches, database joins block over partitions that fit in cache. Drepper's "What Every Programmer Should Know About Memory" walks through the matrix-multiply tiling progression in detail, and Hennessy & Patterson treat blocking as one of the fundamental cache optimizations.

Tiling costs you readability — the two-loop nest becomes four or six loops with edge-case handling for partial tiles — which is why the judgment call (is this loop actually hot? is it memory-bound?) belongs before the transformation, not after. That judgment is Lesson 10's subject.

### Fix #3: change the data structure, not the loop

When the trap is pointer chasing rather than loop order, no loop transformation helps — the fix is layout:

- **Prefer contiguous containers** when traversal dominates: a dynamic array (`std::vector`, a Rust `Vec`, a NumPy array) instead of a linked list; sort-then-scan instead of chase-then-check, when the algorithm allows.
- **Pool / arena allocation** for node-based structures you can't eliminate: allocating all nodes of a structure from one contiguous slab means "logically adjacent" has a fighting chance of meaning "physically adjacent," restoring some spatial locality and giving the prefetcher something to work with. (Arenas return as a design pattern in Lesson 9.)
- **Fatten the nodes:** a B-tree is exactly this move applied to the binary search tree — pack many keys per node so each fetched line (or block) yields many comparisons instead of one. An unrolled linked list applies the same idea to lists. This is the bridge to Lesson 9's B-tree story.

### Choosing the fix

```mermaid
flowchart TD
    A[Hot traversal is slow and memory-bound] --> B{Contiguous array underneath?}
    B -- "No - linked / pointer-based" --> C{Can you switch to a contiguous layout?}
    C -- Yes --> D[Use array / vector / SoA layout<br/>traversal becomes unit-stride]
    C -- No --> E[Arena-allocate nodes and/or fatten nodes<br/>B-tree move: more payload per fetched line]
    B -- "Yes - array, wrong walk" --> F{Loops perfectly nested and<br/>interchange preserves semantics?}
    F -- Yes --> G[Loop interchange:<br/>innermost loop walks the contiguous index]
    F -- "No - data reused across passes<br/>that exceed cache" --> H[Tile / block the loops so the<br/>reused working set fits in cache]
    G --> I[Re-measure at production size]
    D --> I
    E --> I
    H --> I
```

**The fix follows the diagnosis: wrong loop order gets interchange, cache-exceeding reuse gets tiling, and pointer chasing gets a layout change — and every fix ends with re-measurement at realistic size.**

## The workflow (copy this)

When a loop over bulk data is suspiciously slow:

1. **Establish that it's memory-bound, not compute-bound.** Quick heuristic before the real tools (Lesson 10): does runtime jump disproportionately when the data size crosses cache-sized thresholds? Does the loop do trivial arithmetic per element? If yes to both, suspect traversal.
2. **Write down the layout.** For each array in the loop: what language/library, therefore what convention (row-major: C/C++/Rust/NumPy-default; column-major: Fortran/MATLAB/R/Julia)? For each linked structure: where were the nodes allocated, and in what order?
3. **Compute the stride of the innermost loop** for every array it touches: bytes between consecutive accesses. Compare to 64. Anything ≥ 64 bytes is a red flag; anything data-dependent (pointer deref) is a redder one.
4. **Check the innermost index rule:** in row-major code, the *last* subscript should vary fastest; in column-major code, the *first* subscript should. If violated and the nest permits, interchange the loops. Verify semantics are preserved (no loop-carried dependence broken) and re-run your tests.
5. **If the loop re-reads data that exceeds cache** (multi-pass algorithms, matrix multiply shapes), tile: block the loops so one tile's working set fits in your target cache level, finish each tile before moving on. Start with a tile size well under the target cache's size divided by the number of live arrays, then tune by measurement — not by faith in arithmetic.
6. **If the structure is pointer-chased,** decide between (a) replacing it with a contiguous container, (b) arena-allocating it, (c) fattening its nodes. Prefer (a) whenever the algorithm tolerates it.
7. **Re-measure at production scale, not toy scale.** The small-matrix camouflage effect means a fix (or a regression) can be invisible below the working-set threshold. Test above it.

## Produce the artifact

Build the classic demonstration yourself — this rung isn't earned until you've seen the cliff on your own machine.

**The artifact:** a short program plus a one-page write-up titled `traversal-cliff.md`.

1. In C, C++, or Rust, allocate a square `N x N` matrix of 8-byte doubles as one contiguous block. Fill it with anything nonzero.
2. Implement `sum_rowwise()` (inner loop over the last index) and `sum_colwise()` (inner loop over the first index). Make both return the sum and print it, so the compiler can't delete the loops — and check the two sums match, so you know both walks are real.
3. Time each over several repetitions for a range of N — include sizes where the whole matrix fits in L2, fits only in L3, and clearly exceeds L3. (Look up your CPU's actual cache sizes: `lscpu` on Linux, `wmic cpu` or Task Manager on Windows, `sysctl hw` on macOS — and record them in the write-up.)
4. Tabulate the colwise/rowwise time ratio per N. In the write-up, mark where the ratio departs from ~1 and relate that point to your recorded cache sizes.
5. **Extension (recommended):** add a linked-list variant — the same doubles in individually heap-allocated nodes, traversed via `next` pointers — and add its timing column. Then shuffle the node allocation order and time it again, to separate "list overhead" from "scattered list overhead."
6. Close the write-up with three sentences: which effect was bigger than you expected, at what size the cliff appeared, and what stride each traversal had.

Compile with optimizations on (`-O2`), and note in the write-up which compiler and flags you used — an unoptimized build measures the wrong thing, and at high optimization you must confirm the loops weren't vectorized away or interchanged for you (check timings are size-proportional; suspiciously flat timings mean the work got deleted).

You have not fabricated any numbers here — you've *produced* them, on named hardware, with named flags. That's the standard this guide holds you to.

## Pitfalls

- **Benchmarking below the working-set threshold.** The wrong loop order looks fine while touched lines fit in cache. Fixes evaluated on toy inputs tell you nothing. Always test above the cliff.
- **Porting loop idioms across layout conventions.** A textbook C loop transplanted into Fortran/MATLAB/Julia/R, or vice versa, silently inverts from best-case to worst-case. Same code shape, opposite meaning.
- **Forgetting that NumPy layout is per-array, not per-language.** `np.asfortranarray`, some transposes, and slicing can hand you a column-major or non-contiguous view. Check `arr.strides` / `arr.flags` when a NumPy loop or reduction is mysteriously slow; don't assume C order.
- **Believing the compiler fixed it.** Compilers *can* interchange and even block loops, but aliasing and provability constraints frequently stop them, and whether they fired is invisible in the source. Trust the measurement, or read the optimization report / assembly.
- **Treating `.transpose()` / logical transposes as free.** Many libraries implement transpose as a view: no data moves, only the stride metadata flips. Your subsequent "row-wise" loop over a transposed view is a column-wise walk over the actual bytes.
- **Tiling by arithmetic instead of measurement.** Tile-size formulas ("cache size ÷ 3 arrays ÷ element size") give a starting point, not an answer — associativity conflicts (Lesson 5) and TLB effects (Lesson 7) shift the real optimum. Sweep tile sizes and measure.
- **Fixing stride while leaving a pointer chase in the inner loop.** An array of pointers to objects scans the array beautifully and then eats a dependent miss per element anyway. The fix has to reach the layout of the *objects*, not just the index structure over them.
- **Contorting cold code for locality.** Interchange is free; tiling and structure rewrites cost clarity. Spending that on a loop that runs once over 10 KB is negative-value engineering. Profile first (Lesson 10).

## Terms used

- **Row-major order:** array layout where rows are contiguous in memory; last subscript varies fastest along consecutive addresses (C, C++, Rust, default NumPy).
- **Column-major order:** array layout where columns are contiguous; first subscript varies fastest (Fortran, MATLAB, R, Julia).
- **Stride:** the distance in bytes between consecutive memory accesses in a loop.
- **Unit stride (stride-1):** consecutive accesses touch adjacent elements; maximizes cache-line utilization and prefetcher effectiveness.
- **Line utilization:** the fraction of a fetched cache line's bytes that are actually used before eviction.
- **Loop interchange:** swapping the order of nested loops so the innermost loop walks the contiguous index, without changing the computation's results.
- **Tiling (loop blocking):** restructuring loops to operate on cache-sized sub-blocks of data, completing all reuse within a block while it is resident.
- **Pointer chasing:** traversal where each memory access's address depends on the result of the previous access (e.g., `node = node->next`), serializing memory latency.
- **Dependent load:** a load instruction whose address comes from a prior load's result; dependent loads cannot overlap and form a latency chain.
- **Arena (pool) allocation:** allocating many related objects from one contiguous memory region so logically adjacent objects tend to be physically adjacent.
- **Loop-carried dependence:** a dependence between different iterations of a loop; the constraint that determines whether interchange is legal.

## Going deeper

- **Ulrich Drepper, "What Every Programmer Should Know About Memory" (2007), section 6** — the canonical walk from naive matrix multiply through transposed access to full cache blocking, with measured results on real hardware. The direct ancestor of this lesson.
- **Hennessy & Patterson, *Computer Architecture: A Quantitative Approach*** — treats loop interchange and blocking among the standard cache optimizations, with the architectural reasoning underneath (see the memory-hierarchy chapters and appendix).
- **Agner Fog, "Optimizing software in C++"** (free at agner.org) — practitioner-level coverage of access patterns, strides, and when compilers do or don't rescue you.
- **Mike Acton, "Data-Oriented Design and C++" (CppCon 2014 talk)** — the polemic version of this lesson's argument, aimed at pointer-heavy object-oriented layouts; a preview of Lesson 9's territory.
- Any mature **BLAS implementation** (OpenBLAS, BLIS) as a reading exercise: real tiling, tuned per architecture — proof that the technique carries production weight.

## Check yourself

1. A colleague's C code iterates a large `double m[ROWS][COLS]` with the inner loop over `i` (the row index). What is the stride of the inner loop in bytes, what fraction of each 64-byte cache line gets used per access on the first pass, and what one-line class of fix applies?
2. Why can the *wrong* loop order benchmark at nearly the same speed as the right one on a small matrix, and what changes at large sizes?
3. Loop interchange and tiling both improve locality. What distinct problem does each solve — i.e., when does interchange alone stop being enough?
4. Two O(n) scans: one over a contiguous array of structs, one over a linked list of identical structs allocated at random heap addresses. Name the *two separate* reasons the list scan is slower, and say which one out-of-order execution cannot hide.
5. Your NumPy reduction along `axis=0` got 10x slower after someone "cleaned up" the pipeline with a transpose. What is the likely mechanism, and which two array attributes would you inspect to confirm it?

<details><summary>Answers</summary>

1. Stride is `COLS * 8` bytes (one full row per step). Once that stride is ≥ 64 bytes (COLS ≥ 8), each access touches a different cache line and uses 8 of its 64 bytes — 12.5% utilization. The fix class is loop interchange: make the inner loop walk `j`, the last subscript, restoring unit stride (assuming no loop-carried dependence forbids the swap).
2. Column-walking touches one line per row, and those lines stay cached; when the inner loop wraps to the next column, it re-hits the same resident lines. So while (rows × 64 bytes of touched lines) fits in cache, misses are rare either way. Once the matrix's touched-line set exceeds the cache, lines are evicted before reuse and every access becomes a fresh miss — the cliff appears only above the working-set threshold.
3. Interchange fixes *stride*: it makes a single pass walk contiguously. It stops being enough when the computation *re-reads* data whose volume exceeds the cache — multi-pass reuse patterns like matrix multiply — because even perfect-stride passes re-miss on every pass. Tiling fixes *reuse*: it shrinks the active working set to cache size so each block of data is used many times per fetch.
4. (a) Poor spatial locality: nodes are scattered, so each hop fetches a mostly-wasted line, multiplying memory traffic. (b) Serialized dependent loads: the next node's address is the current load's result, so fetches cannot overlap and each hop pays full latency in sequence. Out-of-order execution cannot hide (b) — there is no independent work to overlap the loads with; the address dependence chains them.
5. Many transposes are metadata-only views: the strides flip but no bytes move, so a reduction that was walking contiguously is now walking with a huge stride over the original layout (and the prefetcher loses the pattern). Inspect `arr.strides` and `arr.flags` (C_CONTIGUOUS / F_CONTIGUOUS) to confirm.

</details>

## TL;DR

- Memory is one flat line; 2D arrays are a compiler fiction. Row-major (C/C++/Rust/NumPy): last index is contiguous. Column-major (Fortran/MATLAB/R/Julia): first index is.
- **Rule of thumb: the innermost loop should walk the contiguous index.** Violating it turns 100% cache-line utilization into as little as 12.5% — up to 8x the memory traffic for identical work.
- Stride (bytes between consecutive accesses) is the diagnostic number: unit stride is ideal; stride ≥ 64 bytes wastes most of every fetched line and starves the prefetcher.
- The trap hides at small sizes: wrong-order loops run fine while touched lines fit in cache, then fall off a cliff past the working-set threshold. Benchmark at production scale.
- Pointer chasing is the worst traversal: scattered nodes kill spatial locality, and dependent loads (`node->next`) serialize memory latency — the CPU can't overlap fetches. Big-O sees none of this.
- Fix ladder: **loop interchange** (free, fixes stride in a single pass) → **tiling/blocking** (fixes cache-exceeding reuse; the core of every BLAS) → **layout change** (contiguous containers, arenas, fat nodes/B-trees) for pointer-chased structures.
- Compilers sometimes interchange or block for you, but aliasing routinely blocks the proof — verify by measurement, never by faith.
- Canon: Drepper's "What Every Programmer Should Know About Memory" §6; Hennessy & Patterson on cache optimizations.
