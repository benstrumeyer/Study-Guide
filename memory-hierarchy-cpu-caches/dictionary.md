# Memory Hierarchy & CPU Caches — Dictionary

## A

**AoS (array of structures)** — A memory layout where you store a sequence of whole records, e.g. an array of `{x, y, z}` structs. Convenient for object-style code, but if a loop only touches `x`, every cache line you fetch also drags in the unused `y` and `z` fields.

**atomic contention** — Slowdown that occurs when multiple cores repeatedly perform atomic operations (compare-and-swap, fetch-and-add, lock acquisition) on the same memory location. The cache line holding that location ping-pongs between cores' caches, serializing what looks like parallel work.

## B

**B-tree** — A wide, shallow search tree used by databases and filesystems, where each node holds many keys sized to a disk page or block. It exists because of the memory hierarchy: one node read amortizes the huge cost of a disk or memory access across many key comparisons, unlike a binary tree's one-comparison-per-fetch.

**bandwidth** — How much data can move per unit time (e.g. GB/s), as opposed to latency, which is how long one access takes. A system can have huge bandwidth and still feel slow if each dependent access must wait out a long latency.

**branch mispredict** — What happens when the branch predictor guesses wrong: the pipeline has been executing instructions from the wrong path, and all that work must be thrown away and restarted from the correct target. On modern CPUs this costs roughly 10–20 cycles per mispredict.

**branch prediction** — Hardware that guesses which way a conditional jump will go before the condition is actually computed, so the pipeline can keep fetching instructions without stalling. Predictors learn patterns from history and are usually right well over 90% of the time on typical code.

## C

**cache coherence** — The guarantee, maintained by hardware, that all cores see a consistent view of memory even though each has private caches. When one core writes a line, the coherence protocol invalidates or updates stale copies in other cores' caches.

**cache hit** — A memory access that finds its data already in the cache, so it is served in a few cycles instead of going to a slower level.

**cache line** — The unit of transfer between memory and cache — typically 64 bytes on x86. You never fetch one byte from RAM; you fetch the whole line containing it, which is why touching nearby data "for free" (spatial locality) pays off.

**cache miss** — A memory access that does not find its data in the cache and must fetch it from a slower level (a lower cache, DRAM, or disk), stalling for tens to hundreds of cycles or more.

**cache set and way** — In a set-associative cache, a *set* is the group of slots a given address is allowed to occupy, and each slot within the set is a *way*. An "8-way" cache means each address maps to one set containing 8 candidate slots.

**capacity miss** — A miss that happens because the working set is simply bigger than the cache, so lines get evicted before they are reused — no amount of clever placement would help, only a bigger cache or a smaller working set.

**column-major order** — The 2D-array layout where consecutive memory addresses walk down a column (used by Fortran, MATLAB, and many BLAS libraries). The mirror image of row-major: iterate down columns to stay sequential in memory.

**columnar format** — A data storage layout (e.g. Parquet, Arrow, most analytics databases) that stores all values of one column contiguously instead of row by row. Scans that touch few columns read only those bytes, stream sequentially through cache lines, and compress far better — a direct application of spatial locality.

**compulsory miss** — The unavoidable first-time miss: data cannot be in the cache before it has ever been touched. Also called a cold miss; prefetching is the main weapon against it.

**compute-bound** — See **memory-bound vs. compute-bound**.

**conflict miss** — A miss caused by limited associativity: multiple hot addresses happen to map to the same cache set and keep evicting each other, even though the cache as a whole has spare room. Power-of-two strides through large arrays are a classic trigger.

## D

**data-oriented design** — A program-design philosophy (popular in game engines) that organizes code around how data flows through memory rather than around object abstractions: contiguous arrays, SoA layouts, batch processing. Its whole justification is the memory hierarchy — the fastest code is the code whose data arrives in cache-friendly streams.

**direct-mapped cache** — A cache where each memory address can live in exactly one slot. Simplest and fastest to look up, but most vulnerable to conflict misses, since two hot addresses that map to the same slot constantly evict each other.

**dirty line** — A cache line that has been modified since it was loaded, so it differs from the copy in memory. Under write-back policy, a dirty line must be written out to memory when it is evicted.

**DRAM** — Dynamic random-access memory, the technology behind main memory ("RAM"). Each bit is a capacitor that must be periodically refreshed; it is dense and cheap but slow relative to the CPU — roughly 100 nanoseconds per access, or hundreds of CPU cycles.

## E

**eviction** — Removing a line from the cache to make room for a new one. Which line goes is chosen by the replacement policy (often an approximation of LRU); if the evicted line is dirty, it must first be written back to memory.

## F

**false sharing** — A performance bug where two cores repeatedly write to *different* variables that happen to sit in the *same* cache line. The coherence protocol bounces the line between cores as if they were fighting over one variable, silently destroying parallel scaling. Fixed by padding the variables onto separate lines.

**first-touch policy** — The default NUMA memory-placement rule on Linux: a page is physically allocated on the NUMA node of the core that first writes to it — not the one that called `malloc`. If one thread initializes an array that many threads later use, all of it lands on one node and remote threads pay the penalty.

**fully associative cache** — A cache where any line can go in any slot, eliminating conflict misses entirely. Checking every slot on every access is expensive, so full associativity is used only for small structures like TLBs, not large data caches.

## H

**hardware performance counters** — On-chip registers that count microarchitectural events — cache misses, branch mispredicts, TLB misses, cycles, instructions retired. Tools like `perf`, VTune, and Instruments read them; they are how you find out *why* code is slow rather than guessing.

**hardware prefetcher** — Logic in the CPU that watches your access pattern, and when it detects a predictable stream (like sequential or constant-stride), starts fetching future cache lines before you ask for them. This is why linear array scans can approach memory bandwidth while pointer chasing cannot — the prefetcher can't guess random addresses.

**huge pages** — Pages much larger than the default 4 KB (typically 2 MB or 1 GB on x86). Fewer pages means fewer TLB entries needed to cover the same memory, cutting TLB misses dramatically for large working sets — databases and JVMs commonly use them.

## I

**IPC (instructions per cycle)** — The average number of instructions a CPU actually completes per clock cycle; a top-line health metric from performance counters. Modern cores can retire 4–6 per cycle in ideal code; an IPC well below 1 usually means the core is stalled waiting on memory or mispredicted branches.

## L

**L1 cache** — The smallest, fastest cache, private to each core and usually split into instruction and data halves — typically 32–64 KB each with ~4-cycle (about 1 ns) latency. Nearly every memory access the CPU makes is hoping to be served here.

**L2 cache** — The mid-level cache, typically 256 KB–2 MB per core with latency around 10–14 cycles. It catches what spills out of L1 before the request has to cross to the shared L3.

**L3 cache (last-level cache)** — The large cache shared by all cores on a chip, typically tens of megabytes with ~30–50-cycle latency. It is the last stop before the trip to DRAM, which costs several times more; "last-level cache" (LLC) is the generic name since some chips have different depths.

**latency** — The time from requesting a piece of data until it arrives. The famous ladder (Norvig/Dean numbers): ~1 ns for L1, ~100 ns for DRAM, ~100 µs for SSD, ~10 ms for spinning disk — each level roughly 10–1000x slower than the one above.

**loop tiling (blocking)** — Restructuring nested loops to work on small sub-blocks of the data that fit in cache, finishing each block before moving on, instead of streaming across whole rows or matrices repeatedly. The standard technique that makes cache-aware matrix multiply many times faster than the naive triple loop.

**LRU (least recently used)** — A replacement policy that evicts the line untouched for the longest time, on the bet that recently used data will be used again (temporal locality). Real caches use cheap approximations (pseudo-LRU) because exact LRU tracking is too expensive in hardware.

## M

**memory-bound vs. compute-bound** — The fundamental diagnosis of a hot loop: *memory-bound* code is limited by how fast data arrives (the ALUs sit idle waiting on cache misses); *compute-bound* code is limited by arithmetic throughput (the data is already there). The fix differs completely — layout and locality work for the former, vectorization and algorithm changes for the latter.

**memory hierarchy** — The layered organization of storage from tiny-and-fast to huge-and-slow: registers → L1 → L2 → L3 → DRAM → SSD/disk. Each level trades capacity for speed, and the whole scheme works only because programs exhibit locality — which is why the same big-O algorithm can run 100x slower when it fights the hierarchy.

**memory wall** — The decades-long trend of CPU speed improving much faster than DRAM latency, making memory access the dominant cost in more and more programs. Caches, prefetching, and out-of-order execution all exist mainly to hide this gap.

**MESI protocol** — The classic cache-coherence protocol, named for the four states a cache line can be in: Modified, Exclusive, Shared, Invalid. It ensures only one core at a time holds a writable copy of a line; the invalidation traffic it generates is the mechanism behind false-sharing and atomic-contention costs. Real CPUs use extensions like MESIF (Intel) and MOESI (AMD).

## N

**NUMA** — Non-uniform memory access: the architecture of multi-socket (and some large single-socket) machines where each CPU has its own directly attached memory, and touching another CPU's memory works but is slower — often 1.5–2x the latency. Software that ignores this can lose substantial performance on big servers.

**NUMA node** — One CPU-plus-its-local-memory unit within a NUMA machine. Threads run fastest on data allocated in their own node's memory; tools like `numactl` control which node gets your threads and pages.

## O

**out-of-order execution** — A CPU technique that executes instructions as soon as their inputs are ready rather than in program order, using later independent work to fill the stall while an earlier instruction waits on memory. It hides moderate latencies well, but a full DRAM miss is usually too long to hide completely.

## P

**padding (alignment)** — Deliberately inserting unused bytes so that data starts at a favorable boundary — most importantly, so that two independently written variables land on separate cache lines. The standard cure for false sharing (e.g. C++'s `alignas(64)` or `std::hardware_destructive_interference_size`).

**page** — The fixed-size chunk (usually 4 KB) in which virtual memory is mapped to physical memory. It is the granularity of address translation, memory protection, and swapping.

**page fault** — A trap into the operating system when a program touches a page with no valid mapping. "Minor" faults just wire up a page already in memory; "major" faults must read from disk and cost milliseconds — many orders of magnitude beyond any cache miss.

**page table** — The per-process data structure, maintained by the OS and walked by hardware, that maps virtual page numbers to physical frames. Modern x86-64 uses a 4–5 level radix tree, so an unassisted translation costs multiple dependent memory accesses — which is why the TLB exists.

**pipeline** — The assembly-line organization of a CPU where instruction execution is split into stages (fetch, decode, execute, ...) with many instructions in flight at different stages simultaneously. Deep pipelines give high clock speeds but make mispredicts and stalls expensive, since more in-flight work gets discarded.

**pointer chasing** — An access pattern where each load's address comes from the previous load — linked lists, trees, chained hash buckets. It is the memory hierarchy's worst case: accesses are dependent (no overlap) and unpredictable (no prefetching), so you pay full memory latency per hop. This is the core reason a linked list can be ~100x slower to traverse than an array of the same elements.

## R

**register** — Storage inside the CPU core itself — a few dozen slots of 8 bytes (or wider for vectors) accessible in effectively zero time. The top of the hierarchy; compilers fight to keep hot variables here.

**row-major order** — The 2D-array layout used by C, C++, Rust, and NumPy (by default), where consecutive memory addresses walk across a row. Looping over the last index innermost gives stride-1 access; swapping the loop order on a large matrix can slow the same code down by an order of magnitude.

## S

**set-associative cache** — The mainstream compromise between direct-mapped and fully associative: each address maps to one set, but can occupy any of N ways within it (N is typically 4–16). This absorbs most conflict misses at modest hardware cost.

**SoA (structure of arrays)** — The transpose of AoS: separate contiguous arrays per field (`xs[]`, `ys[]`, `zs[]`) instead of an array of structs. Loops that touch only some fields read only those arrays, so every fetched cache line is fully useful, and SIMD vectorization becomes straightforward.

**spatial locality** — The tendency of programs to access memory near addresses they just accessed. Caches exploit it by fetching whole 64-byte lines, and prefetchers by extending detected streams — it is the property that makes sequential array scans fast.

**speculative execution** — Executing instructions before knowing they should run — most commonly past a predicted branch — and discarding the results if the guess was wrong. Essential for pipeline throughput; also the mechanism exploited by the Spectre/Meltdown class of security attacks.

**stride** — The distance in memory between consecutive accesses in a loop. Stride-1 (contiguous) is ideal; large strides waste most of each cache line and can defeat the prefetcher; large power-of-two strides can additionally cause conflict misses by hammering a single cache set.

## T

**temporal locality** — The tendency of programs to re-access the same data soon after using it. It is what makes caching worthwhile at all, and it is the assumption behind LRU-style replacement.

**TLB (translation lookaside buffer)** — A small, very fast cache of recent virtual-to-physical page translations, checked on every memory access. With 4 KB pages, a typical TLB covers only a few megabytes of address space, so large scattered working sets miss it constantly.

**TLB miss** — An access whose translation is not in the TLB, forcing a page-table walk — several dependent memory reads — before the actual data access can even begin. Frequent TLB misses are a hidden tax on large or randomly accessed working sets; huge pages are the usual remedy.

## V

**virtual memory** — The abstraction that gives each process its own private, contiguous-looking address space, with the OS and hardware translating virtual addresses to physical ones page by page. It enables isolation, overcommit, and memory-mapped files, at the cost of translation overhead (hence the TLB).

## W

**working set** — The set of memory a program actively uses over a given time window. Performance falls off a cliff at each hierarchy boundary the working set crosses: fits in L1 → blazing; fits in L3 → fine; spills to DRAM → slow; spills to disk → thrashing.

**write-back** — The common cache write policy: writes update only the cache, marking the line dirty, and memory is updated later when the line is evicted. Fast, because repeated writes to a hot line cost one eventual memory write.

**write-through** — The alternative write policy: every write updates memory immediately as well as the cache. Simpler and always consistent with memory, but generates far more memory traffic; rare for CPU data caches today, though the idea recurs in storage and distributed caching.
