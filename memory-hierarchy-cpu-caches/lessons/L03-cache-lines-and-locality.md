# Cache Lines and Locality

> Memory moves in 64-byte lines, not bytes — and every fast program ever written exploits that fact through spatial and temporal locality.

**Tier:** 3/10 - Cache Lines and Locality | **Lesson handle:** `cache-lines-and-locality`

## Intuition

Imagine you're cooking in a kitchen, and the pantry is in the basement. Every trip down the stairs costs you two minutes. You need one egg.

You could walk down, grab the single egg, and walk back up. But nobody does that. You grab the whole carton — because the trip is the expensive part, and once you've paid for the trip, carrying twelve eggs costs barely more than carrying one. And you don't put the carton back in the basement after cracking one egg. You leave it on the counter, because you'll probably need another egg soon.

That's the entire lesson, compressed:

- **The carton is the cache line.** Memory hardware never fetches one byte. It fetches a fixed-size block — 64 bytes on essentially every mainstream x86 and most ARM CPUs — because the trip to DRAM dominates the cost, not the payload.
- **Grabbing the whole carton is spatial locality.** If you needed one egg, you'll probably need a neighboring egg. If you touched byte 1000, you'll probably touch byte 1004.
- **Leaving it on the counter is temporal locality.** If you used something recently, you'll probably use it again soon — so keep it close.
- **The counter is your cache, and it has limited space.** The set of ingredients you keep going back to during this recipe is your **working set**. If it fits on the counter, cooking is fast. If it doesn't, you're running stairs all night — and your recipe's "algorithmic complexity" never changed.

Everything in lessons 4 through 9 — traversal order, data layout, columnar formats, false sharing — is a variation on one question: *when you paid for a trip to the basement, how much of the carton did you actually use?*

## What's actually happening

### The cache line: the atomic unit of memory traffic

In Lesson 1 you saw that memory is a hierarchy of levels, and in Lesson 2 you saw the price list. This lesson is about the *unit of purchase*.

When your program reads a single byte — say, `array[i]` where `array` holds `char`s — the CPU does not fetch one byte from memory. The load first checks the L1 data cache. On a miss, the memory system fetches the entire **cache line** containing that byte: an aligned, fixed-size block, 64 bytes on modern x86 (Intel, AMD) and most contemporary ARM cores. (Some designs differ — Apple's M-series performance cores use 128-byte lines — but 64 is the number to carry in your head, and the reasoning is identical at any size.)

"Aligned" matters: the 64-byte line containing address `X` spans addresses `(X & ~63)` through `(X & ~63) + 63`. Memory is carved into fixed tiles; a line never straddles a 64-byte boundary. Your byte's position within its tile is fixed by its address, which has two practical consequences:

1. **You can compute which line an address lives on.** Two addresses share a line exactly when `addr1 / 64 == addr2 / 64` (integer division). This is how you reason about whether two fields will be fetched together — or, in Lesson 8, whether two threads will fight over the same line.
2. **Data that straddles a line boundary costs two lines.** An 8-byte value at offset 60 within a line forces two line fills to read it. Compilers and allocators align data precisely to avoid this.

Why fetch 64 bytes when you asked for one? Because of how DRAM works economically: the latency to *initiate* a transfer (row activation, address decode, the trip across the memory bus) utterly dominates the cost of the transfer itself. Once the row is open and the bus is streaming, additional adjacent bytes are nearly free. Fetching a big block amortizes the fixed cost — exactly the egg carton. The 64-byte size is a compromise tuned by hardware architects: bigger lines amortize better and capture more spatial locality, but waste more bandwidth and cache capacity when you *don't* use the neighbors, and increase false-sharing pain. (Hennessy & Patterson walk through this tradeoff quantitatively; the industry has sat at 64 bytes for most of two decades.)

The consequence that should permanently rewire your cost model:

**The cost of a memory access is measured in lines touched, not bytes read.**

Reading 1 byte from a line and reading 64 bytes from that same line cost approximately the same. Reading 64 bytes scattered across 64 different lines costs roughly *64 times* as much memory traffic as reading 64 contiguous bytes. Big-O counts the bytes. The machine bills you for the lines.

```mermaid
flowchart TD
    A["CPU executes: load array[i] (1 byte)"] --> B{"Line containing<br/>array[i] in L1?"}
    B -- "hit" --> C["Data returned in a few cycles<br/>(no memory traffic)"]
    B -- "miss" --> D{In L2? In L3?}
    D -- "hit at some level" --> E["Entire 64-byte line<br/>copied up into L1"]
    D -- "miss everywhere" --> F["Entire 64-byte line<br/>fetched from DRAM<br/>(hundreds of cycles)"]
    F --> E
    E --> G["Requested byte delivered —<br/>plus 63 neighbors, already paid for"]
    G --> H{Do you touch<br/>the neighbors soon?}
    H -- "yes: spatial locality" --> I["Next 63 accesses are L1 hits —<br/>miss cost amortized to ~nothing"]
    H -- "no: scattered access" --> J["63/64 of the fetch wasted —<br/>you paid DRAM price for 1 byte"]
```

**The fate of every load: one miss buys 64 bytes, and your access pattern decides whether the other 63 are a gift or garbage.**

### Spatial locality: using the neighbors

**Spatial locality** is the empirical tendency of programs to access memory addresses near recently accessed addresses. It's not a law of physics — it's a statistical property of real code that hardware architects bet the entire memory system on, and the bet pays off because so much real code walks arrays, reads adjacent struct fields, and executes instructions sequentially.

When your access pattern has strong spatial locality, the cache line mechanism is a multiplier working *for* you:

- You iterate a `float` array front to back. Each `float` is 4 bytes, so one 64-byte line holds 16 of them. Your access sequence is: one miss, fifteen hits, one miss, fifteen hits… A 1/16 miss rate, before prefetching (Lesson 6) drives it lower still by fetching the next line while you're chewing the current one.
- You read three fields of a small struct. If the struct fits in a line and is reasonably aligned, the first field's miss pre-pays for the other two.

When your access pattern has *no* spatial locality — random indices into a large array, pointer-chasing through nodes scattered across the heap — the same mechanism becomes a tax. Every access is a fresh line fill, you use a sliver of each line, and the effective bandwidth you extract from memory is a small fraction of what the hardware can deliver. Drepper's *What Every Programmer Should Know About Memory* hammers this point with measurements: sequential and random traversals of the same data, same total bytes "used," wildly different runtimes once the working set exceeds cache.

A useful mental metric is **line utilization**: of the 64 bytes you paid to fetch, how many did you actually read before the line got evicted?

| Access pattern | Line utilization | What memory sees |
|---|---|---|
| Sequential scan of packed array | ~100% | One line fill per 64 bytes of real data; prefetcher joins in |
| Struct-of-16-bytes array, but you only read one 4-byte field | 25% | 4x the necessary traffic — motivation for SoA layouts (Lesson 9) |
| Random access into a huge array of 4-byte ints | ~6% (4/64) | 16x the necessary traffic; every access near DRAM latency |
| Pointer-chasing a linked list with heap-scattered nodes | Often one node's worth per line, no prefetch help | Worst case: full miss latency *serialized* per node (Lesson 4) |

**Line utilization is the honest scorecard: sequential packed access uses everything it fetches; random and sparse access pays full price for scraps.**

### Temporal locality: using it again before it's gone

**Temporal locality** is the tendency to re-access the *same* data soon after first touching it. Loop counters, hot lookup tables, the top of a frequently-called function's stack frame, the root node of a tree you query repeatedly — these get touched again and again, and caching them close pays off on every re-touch.

Caches serve temporal locality by construction: a line, once loaded, stays in cache until capacity pressure or conflict evicts it (eviction policy details in Lesson 5). If you come back to it before eviction, you get a hit. So temporal locality is a race: **your reuse must arrive before eviction does.**

This reframing matters because it makes temporal locality something you can *engineer*, not just hope for. If your algorithm touches a value, then touches two megabytes of other stuff, then comes back — the value is almost certainly gone from L1 and likely from L2, and your "reuse" is a fresh miss. If you restructure the computation so reuses cluster in time (this is exactly what loop tiling does — Lesson 4), the same total work generates a fraction of the misses.

Note also that spatial and temporal locality compound at the *line* level: touching `a[0]`, then `a[3]`, then `a[7]` looks like three different addresses, but it's three touches of one line — the second and third are temporal reuse of a line that spatial layout brought in.

### The working set: does your counter fit your recipe?

The **working set** of a phase of your program is the set of memory (measure it in cache lines, since that's the unit) that the phase accesses repeatedly. The concept comes from Peter Denning's classic work on program behavior in the 1960s, originally about pages and virtual memory, and it transfers perfectly to caches.

The rule that governs performance:

- **Working set fits in a cache level → that level's speed.** Reuses hit; you pay memory latency only for the initial fill (the "cold" or compulsory misses — formalized in Lesson 5).
- **Working set exceeds a cache level → you fall through to the next level.** Lines get evicted before you reuse them, so reuses become misses, and your effective memory speed becomes the next level down's speed.

This is why performance plots of "same operation, growing data size" show *cliffs*, not smooth curves. Run any repeated-traversal benchmark with an increasing buffer size and you'll see throughput step down as the buffer outgrows L1, then L2, then L3, then finally settles at DRAM speed. Same code, same big-O, same instructions per element — different rung of the ladder from Lesson 1, purely because the working set outgrew a counter. Drepper's paper is full of exactly these staircase graphs; producing your own is this lesson's artifact.

Two refinements that separate practitioners from textbook-reciters:

1. **The working set is a property of a phase, not the program.** A program that processes data in passes has a working set per pass. A giant heap doesn't doom you if each phase's hot data is small. Conversely, a "small" program with one 40 MB hash table it hammers randomly has a working set that no cache on a consumer CPU will hold.
2. **You can shrink the working set without shrinking the data.** Process in blocks that fit in cache (tiling), split hot fields from cold ones so the hot working set is denser (Lesson 9), or pick data structures whose hot path touches fewer lines (B-trees exist for exactly this reason — Lesson 9). Working-set engineering is most of what "cache-friendly" means.

```mermaid
flowchart TD
    WS["Phase's working set:<br/>lines touched repeatedly"] --> Q1{"Fits in L1?<br/>(tens of KB)"}
    Q1 -- yes --> R1["Runs at register-adjacent speed;<br/>memory effectively free"]
    Q1 -- no --> Q2{"Fits in L2?<br/>(hundreds of KB to a few MB)"}
    Q2 -- yes --> R2["Small, steady tax per reuse;<br/>usually fine"]
    Q2 -- no --> Q3{"Fits in L3?<br/>(several to tens of MB, shared)"}
    Q3 -- yes --> R3["Noticeable tax; watch for<br/>other cores sharing L3"]
    Q3 -- no --> R4["DRAM-speed reuse: every 'reuse'<br/>is a miss. Restructure: tile,<br/>split hot/cold, densify"]
```

**Which cache level your working set fits in — not your algorithm's big-O — sets the speed limit for a memory-bound phase.**

(Exact cache sizes vary by CPU; the parenthetical ranges are typical orders of magnitude for mainstream desktop/server parts, and you should look up your own machine's — the workflow below shows how.)

### Why sequential beats random: the full accounting

You now have all the pieces to state precisely why sequential access demolishes random access on the same data, even at identical instruction counts:

1. **Line amortization.** Sequential access uses all 64 bytes of every fetched line: one miss per 16 floats. Random access into a large array uses one element per line: one miss per float. That alone is up to a 16x difference in misses for 4-byte elements.
2. **Prefetching** (preview of Lesson 6). Hardware prefetchers detect sequential and constant-stride streams and fetch lines *ahead* of the program, hiding even the 1-in-16 misses behind useful work. Random access is unpredictable by definition; the prefetcher sits idle and every miss is paid in full, in the foreground.
3. **DRAM's own internals prefer sequential.** DRAM chips open an entire row at a time; consecutive accesses within an open row are substantially cheaper than accesses that force closing one row and opening another. Sequential streams ride open rows; random access thrashes them.
4. **Miss overlap.** Independent sequential misses can be in flight concurrently (the memory system supports multiple outstanding misses), and dependent-free scans let the out-of-order core keep working. Random *dependent* access — where each address is computed from the previous load, as in pointer chasing — serializes: you cannot even begin fetching node N+1 until node N arrives. This serialization is the deep reason linked lists are catastrophic on modern hardware, and Lesson 4 dwells on it.

None of these four factors appears anywhere in a big-O analysis. All four stack multiplicatively-ish in the same direction. That's how "the same O(n) loop" ends up an order of magnitude or more apart in wall-clock time depending on access order — the concrete mechanism behind this guide's opening promise.

> **Common misconception:** "My working set is small — I only use a few kilobytes of *data* — so it fits in L1." The cache doesn't store your data; it stores the *lines your data lands on*. If your few kilobytes are scattered — one hot 8-byte field inside each of 500 large heap-allocated objects — you occupy 500 lines (32 KB) to hold 4 KB of hot data, and each line drags in 56 bytes of cold freight. Working sets are measured in lines touched, not bytes needed. A "small" but scattered working set can overflow L1 while a larger, densely packed one fits comfortably. Densifying the hot data (packing it into contiguous arrays) shrinks the *line* working set without shrinking the *byte* working set — and that's the trick behind half of data-oriented design.

### One worked example, end to end

Take a concrete task: sum one 4-byte `int` field from 1,000,000 records, where each record is a 64-byte struct.

**Layout A — array of structs, summing one field.** Records are contiguous; you stride through memory reading 4 bytes out of every 64. Every record sits on its own line (64-byte struct, aligned), so you fetch 1,000,000 lines = 64 MB of traffic to read 4 MB of field data. Line utilization: 6.25%. The stride is regular, so the prefetcher helps hide latency — but nothing can hide the fact that you're pulling 16x the necessary bytes across the memory bus. On a scan this large, the memory bus itself is the bottleneck, and you run at roughly 1/16 of the machine's potential for this computation.

**Layout B — that field extracted into its own packed array.** The same 4 MB of field data now occupies 4 MB contiguous: 65,536 lines instead of 1,000,000. Utilization: 100%. Perfectly sequential, so the prefetcher streams it. Traffic drops 16x; on a bandwidth-bound scan, the speedup approaches the same factor.

**Layout C — same packed array, visited in random order.** Same bytes, same instruction count as B. But now each access lands on an unpredictable line: for a 4 MB array (far bigger than L1/L2), most accesses are fresh misses, one useful element per fetched line, no prefetch. You've reconstructed layout A's traffic problem *and* added full-latency stalls that A's regular stride partially hid.

Same big-O in all three. The differences are entirely: lines touched, fraction of each line used, and predictability of the sequence. This trio — **traffic, utilization, predictability** — is the lens for every layout decision in the rest of this guide, and Layout B is precisely the insight behind columnar formats (Lesson 9).

## The workflow (copy this)

When you suspect a piece of code is memory-bound, run this locality audit before touching any code:

1. **Learn your machine's actual geometry.** Line size and cache sizes:
   - Linux: `lscpu | grep -i cache` for sizes; `getconf LEVEL1_DCACHE_LINESIZE` for line size; or browse `/sys/devices/system/cpu/cpu0/cache/`.
   - Windows: `wmic cpu get L2CacheSize,L3CacheSize`, or PowerShell `Get-CimInstance Win32_Processor | Select L2CacheSize,L3CacheSize`; tools like CPU-Z or Coreinfo (`coreinfo -c`) show line size.
   - macOS: `sysctl hw.cachelinesize hw.l1dcachesize hw.l2cachesize`.
   Write the numbers down. Every estimate below uses them.

2. **Identify the hot loop's access pattern on paper.** For each memory stream the loop touches, classify it: sequential, constant-stride (what stride, in bytes?), random, or dependent (pointer-chase). Dependent-random is the emergency case.

3. **Estimate line utilization per stream.** `bytes actually used per line touched / line size`. For a strided scan reading `b` bytes every `s` bytes: utilization ≈ `b/s` once `s ≥ 64` (each element on its own line), or `min(1, b·(64/s)/64)` reasoning for smaller strides — in practice: stride ≤ element-packed means ~100%, stride ≥ 64 means `b/64`.

4. **Estimate the working set in lines.** Count the distinct lines the loop re-touches per phase: `(hot bytes, counted at line granularity) / 64` lines → multiply back to bytes → compare against your L1/L2/L3 sizes from step 1. Remember: scattered hot fields count the whole line each.

5. **Predict the rung.** Working set vs. cache sizes tells you which level you're running out of; utilization tells you the traffic multiplier; predictability tells you whether prefetching rescues latency. If the prediction says "fine," stop — don't optimize.

6. **Fix in priority order** (cheapest mental change first):
   a. Make access sequential (reorder the loop — Lesson 4's territory).
   b. Raise utilization (pack hot data contiguously; split hot from cold — Lesson 9).
   c. Shrink the working set per phase (process in cache-sized blocks/tiles).
   d. Only then consider exotica (prefetch hints, huge pages — Lessons 6-7).

7. **Verify with a measurement, not vibes.** Time before and after on realistic data sizes — sized *above* the cache level you diagnosed, or the effect you fixed won't show. (Hardware-counter verification — actual miss counts — is Lesson 10's craft; wall-clock on right-sized data is enough at this rung.)

## Produce the artifact

**Build the working-set staircase.** You will write a ~50-line benchmark that makes cache levels *visible* in your own numbers — the single most convincing artifact in this whole guide, and one you'll reuse mentally forever.

1. Write a program (C, C++, Rust, Go, C#, even Java — anything compiled/JIT'd; avoid Python for this) that:
   - Allocates a buffer of `N` bytes treated as an array of 8-byte integers.
   - **Sequential pass:** sums the array front to back, repeated enough times that total work is constant (e.g., total touched bytes ≈ 4 GB regardless of `N`), timing the whole thing.
   - **Random pass:** the same total number of accesses, but following a random permutation. Implement it as a *pointer-chase*: pre-fill the array so each element holds the index of the next element in a random cycle, then chase `i = a[i]`. This defeats both prefetching and out-of-order overlap, isolating true latency.
   - Prevents dead-code elimination (accumulate into a sum and print it).
2. Run both passes for `N` = 16 KB, 32 KB, 64 KB … up to 512 MB (powers of two), printing nanoseconds-per-access for each size.
3. Plot or tabulate ns/access vs. `N` (log x-axis). Annotate your machine's L1/L2/L3 sizes (from workflow step 1) as vertical lines.
4. Write three observations under the plot, in your own words:
   - Where the sequential curve steps (if it visibly does) and where the random curve steps, and how each step aligns with a cache boundary.
   - The ratio between random and sequential ns/access at the largest `N` — this is your personal, measured answer to "why does the same big-O run slower."
   - Which levels the *sequential* curve barely cares about, and your one-sentence explanation (utilization + prefetch).

Keep the source and the plot. In Lesson 6 you'll re-run the random pass to study prefetch defeat, and in Lesson 10 you'll re-measure it with hardware counters.

Success criteria: the random curve shows clear steps that correspond to your actual cache sizes, and random-at-large-N is dramatically slower than sequential-at-large-N. If your curves are flat, your `N` range is too small, the compiler eliminated your loop, or your permutation has accidental locality (use a full random cycle, not `rand()` indices which revisit lines).

## Pitfalls

- **Counting bytes instead of lines.** The universal beginner error. "I only read 4 bytes per record" — no, you read 64. Every estimate of traffic, working set, or bandwidth need must be done at line granularity.
- **Assuming small data = cached data.** Scattered hot bytes occupy whole lines each; 4 KB of hot fields spread across 500 objects is a 32 KB line-footprint, plus each access competes with everything else the loop touches. Density, not size, decides.
- **Benchmarking locality with data that fits in cache.** If your test buffer fits in L3, sequential and random look deceptively similar and you'll conclude "locality doesn't matter." Size the experiment above the level you're studying.
- **Forgetting that code has locality too.** Instructions live in cache lines (the L1 instruction cache), and hot loops that fit in a few lines run from cache. Enormous inlined/unrolled bodies and megamorphic call sites can miss in I-cache. Data locality gets the attention; instruction locality quietly matters.
- **Treating temporal locality as automatic.** "I reuse this value later" only helps if *later* comes before eviction. Reuse separated by a multi-megabyte detour is a miss, not a hit. Cluster reuses in time.
- **Optimizing utilization on a loop that was never memory-bound.** If the working set fits in L1/L2 or the loop is dominated by computation, layout surgery buys nothing and costs clarity. Do workflow step 5 (predict) and step 7 (measure) — Lesson 10 formalizes the memory-bound vs. compute-bound judgment.
- **Hardcoding 64 as a universal constant in *code*.** Fine as a mental default; in portable source, query it (`std::hardware_destructive_interference_size` in C++17, `sysconf`/`getconf` values, etc.) or document the assumption — 128-byte-line machines exist and Lesson 8's padding tricks depend on the real number.

## Terms used

- **Cache line** — the fixed-size, aligned block (typically 64 bytes) that caches and memory exchange as an indivisible unit; the atomic unit of memory traffic.
- **Line fill** — fetching a full cache line into a cache level in response to a miss.
- **Alignment** — placement of data at addresses that are multiples of some size; line-aligned data never straddles two lines.
- **Spatial locality** — the tendency of programs to access addresses near recently accessed addresses; rewarded because whole lines are fetched.
- **Temporal locality** — the tendency to re-access the same data soon; rewarded because lines linger in cache until evicted.
- **Line utilization** — the fraction of a fetched line's bytes actually used before eviction; the efficiency score of your access pattern.
- **Working set** — the set of cache lines a program phase accesses repeatedly (Denning's concept); its size relative to each cache level sets the phase's speed.
- **Stride** — the constant byte distance between successive accesses in a loop; stride vs. line size determines utilization.
- **Pointer chasing** — access pattern where each address depends on the previous load's result, serializing misses and defeating prefetch.
- **Compulsory (cold) miss** — the unavoidable first-touch miss for a line never before loaded (the three-C's taxonomy arrives in Lesson 5).

## Going deeper

- **Ulrich Drepper, *What Every Programmer Should Know About Memory* (2007)** — Sections 3.1-3.3 cover cache lines, associativity, and the measured cost of sequential vs. random access; the staircase graphs there are the professional version of this lesson's artifact. Dated in DRAM details, still canonical on the concepts.
- **Hennessy & Patterson, *Computer Architecture: A Quantitative Approach*** — the memory-hierarchy chapter (Chapter 2 in recent editions, plus Appendix B) for block-size tradeoffs, locality, and miss-rate analysis, done with real numbers.
- **Peter Denning, "The Working Set Model for Program Behavior" (CACM, 1968)** — the origin of the working-set concept; short and readable, and the ideas transfer intact from pages to cache lines.
- **Agner Fog's optimization manuals** (agner.org) — *Optimizing software in C++*, the memory-access chapters, for practitioner-grade detail on real Intel/AMD cache behavior.

## Check yourself

1. Your loop reads one 4-byte field from each element of an array of 64-byte structs. Roughly how much memory traffic does it generate per element, and why?
2. State the difference between spatial and temporal locality, and name the hardware mechanism that rewards each.
3. Why is a program's working set measured in cache lines rather than bytes of "data actually needed"? Give a scenario where the two differ by a large factor.
4. Give at least three independent reasons a sequential scan outruns random access over the same array, beyond "caches exist."
5. A colleague benchmarks random vs. sequential access on a 256 KB buffer, sees a small difference, and concludes locality is overrated on modern CPUs. What went wrong?

<details><summary>Answers</summary>

1. About 64 bytes per element — the full cache line — even though only 4 bytes are used. Each aligned 64-byte struct occupies its own line, and the memory system transfers whole lines. Line utilization is 4/64 ≈ 6%, so the loop moves ~16x more data than the computation needs.
2. Spatial locality: accessing addresses near recently accessed ones; rewarded by whole-line fetches (the neighbors arrive for free). Temporal locality: re-accessing the same data soon; rewarded by lines remaining resident in cache until evicted, so the reuse hits.
3. Caches hold lines, not arbitrary byte ranges: touching one hot byte occupies the entire line it lives on. If hot fields are scattered one-per-object across many large objects, the line footprint can be an order of magnitude bigger than the byte count of hot data — 4 KB of hot fields across 500 objects occupies ~500 lines ≈ 32 KB.
4. (a) Line amortization: sequential uses all 64 bytes per fill, random uses one element per fill. (b) Hardware prefetchers detect sequential/strided streams and fetch ahead, hiding latency; random is unpredictable. (c) DRAM serves consecutive accesses within an open row more cheaply; random access thrashes rows. (d) Independent sequential misses overlap in flight, while dependent random access (pointer chasing) serializes misses — each must complete before the next address is even known.
5. The buffer fits in cache (256 KB fits in L2, possibly near L1 territory), so after warm-up both patterns hit cache and neither pays DRAM latency. The experiment must use working sets larger than the cache level under study — grow the buffer well past L3 and the gap becomes dramatic.

</details>

## TL;DR

- Memory moves in **cache lines** — aligned ~64-byte blocks. Cost = lines touched, not bytes read.
- One miss fetches 64 bytes; whether the other 63 are useful is decided entirely by your access pattern.
- **Spatial locality** (touch neighbors) makes the whole-line fetch a gift; scattered access makes it a 16x tax.
- **Temporal locality** (touch again soon) only pays if reuse arrives before eviction — it's a race you can engineer by clustering reuses.
- The **working set** — hot lines per phase — vs. cache sizes sets your speed rung; performance falls off cliffs at cache boundaries, not smoothly.
- Working sets are measured in *lines*: scattered hot bytes occupy full lines, so density matters as much as size.
- Sequential beats random for four stacking reasons: line amortization, prefetching, DRAM row behavior, and miss overlap vs. serialized pointer chasing.
- Judge any layout by three numbers: **traffic** (lines touched), **utilization** (fraction of each line used), **predictability** (can hardware see the pattern coming).
- Fix order: sequentialize → densify/pack hot data → tile to fit cache → then measure; never optimize a loop that was never memory-bound.
- Artifact: the working-set staircase benchmark — your own measured proof that the same big-O runs at different speeds on different rungs.
