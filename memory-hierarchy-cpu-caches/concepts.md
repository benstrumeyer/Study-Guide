# Memory Hierarchy and CPU Caches — The Route Up

Why the same big-O runs 100x slower. Ten rungs, from "memory is not flat" to architect-level judgment about when locality is worth paying for. Canon: Drepper's *What Every Programmer Should Know About Memory*, Hennessy and Patterson's *Computer Architecture: A Quantitative Approach*, and the Norvig/Dean latency numbers.

Each rung assumes only the rungs below it.

---

## Rung 1 — The Ladder Exists
**Concepts:** memory is a hierarchy, not a flat address space; registers → L1 → L2 → L3 → DRAM → SSD → spinning disk; each level trades capacity for speed; why big-O ignores all of this (it counts operations, not where the operands live); the cost of "going down a level."

**Handle:** *Your desk, your shelf, the library, the warehouse across town — same book, wildly different fetch time.*

Lesson: [L01 — The Latency Ladder](./lessons/L01-the-latency-ladder.md)

## Rung 2 — The Numbers Everyone Should Know
**Concepts:** the Norvig/Dean latency numbers (L1 ~1 ns, main memory ~100 ns, SSD ~100 us, disk seek ~10 ms, network round trips); humanized scaling (1 ns = 1 second makes RAM a 100-second wait and disk a 4-month wait); a cache miss as hundreds of stalled CPU cycles; latency vs. bandwidth; why the ratios matter more than the absolute values.

**Handle:** *If L1 is one heartbeat, RAM is two minutes and a disk seek is a season of the year.*

Lesson: [L02 — The Numbers That Rule Everything](./lessons/L02-latency-numbers.md)

## Rung 3 — Cache Lines and Locality
**Concepts:** the cache line (64 bytes) as the atomic unit of memory traffic; touching 1 byte fetches 64; hit vs. miss; spatial locality (neighbors are nearly free) and temporal locality (recent things are still hot); working set; sequential vs. strided vs. random access; first look at why arrays beat linked lists.

**Handle:** *Memory is delivered by the crate, not by the item — pack what you need into the same crate.*

Lesson: [L03 — Cache Lines and Locality](./lessons/L03-cache-lines-and-locality.md)

## Rung 4 — The Traversal Traps
**Concepts:** memory layout of 2D arrays; row-major vs. column-major traversal and the 10x loop-order effect; stride and cache-line utilization; estimating working sets against L1/L2/L3 sizes; pointer chasing and why linked structures serialize memory latency; loop interchange and blocking/tiling as the classic fixes.

**Handle:** *Walk the array the way it lies in memory — mow the lawn in rows, don't pogo-stick down the columns.*

Lesson: [L04 — Row-Major and the Traversal Traps](./lessons/L04-row-major-traversal.md)

## Rung 5 — Inside the Cache
**Concepts:** how a cache maps addresses: direct-mapped, set-associative, fully associative; sets, ways, tags; eviction and (pseudo-)LRU; the three C's — compulsory, capacity, conflict misses — and what fixes each; write-through vs. write-back, dirty lines; why power-of-two strides alias into the same sets and fall off a cliff.

**Handle:** *A cache is a parking garage with assigned zones — a bad stride sends every car to the same three spots.*

Lesson: [L05 — Inside the Cache](./lessons/L05-inside-the-cache.md)

## Rung 6 — The Speculation Machinery
**Concepts:** the CPU refuses to wait: pipelining, out-of-order execution in one paragraph; hardware prefetchers — what streams they detect and what defeats them; branch prediction, mispredict cost, why sorted data makes the famous branchy loop faster; branchless tricks and when they're warranted; making access patterns *predictable*, not just local.

**Handle:** *The CPU is a chess player moving on your predicted reply — make your code predictable and the moves are free.*

Lesson: [L06 — Prefetching and Branch Prediction](./lessons/L06-prefetching-branch-prediction.md)

## Rung 7 — Pages and the TLB
**Concepts:** virtual vs. physical addresses; pages (4 KB) and page tables; the TLB as the address-translation cache; TLB miss cost and page-table walks; page faults vs. TLB misses (not the same thing); huge pages (2 MB / 1 GB) and when they help; why very large working sets pay a second hidden tax on top of cache misses.

**Handle:** *Every memory trip needs its address translated first — the TLB is the phrasebook, and it only holds a few pages.*

Lesson: [L07 — TLB and Virtual Memory](./lessons/L07-tlb-and-pages.md)

## Rung 8 — Many Cores, One Memory
**Concepts:** private L1/L2 per core, shared L3; cache coherence and the MESI sketch — a line must be exclusively owned to write; coherence traffic and line ping-pong; false sharing: independent variables on one line, and the padding/alignment fix; contended atomics and per-core sharding; NUMA — sockets, local vs. remote memory, first-touch allocation.

**Handle:** *Two chefs, one cutting board: they take turns even when chopping different vegetables — give each their own board (cache line).*

Lesson: [L08 — False Sharing, Coherence, and NUMA](./lessons/L08-false-sharing-numa.md)

## Rung 9 — Designing for the Hierarchy
**Concepts:** the payoff rung — reading real designs as hierarchy adaptations: B-trees (fat nodes match lines and pages) vs. binary trees; columnar formats (Parquet/Arrow-style) vs. row stores for scans; AoS vs. SoA and data-oriented design; hot/cold field splitting; struct packing and alignment; arena/pool allocation for locality; why databases, game engines, and analytics runtimes converge on the same tricks.

**Handle:** *B-trees, column stores, and ECS game engines are all one idea wearing three costumes: fill every crate you fetch.*

Lesson: [L09 — Data-Oriented Design in the Wild](./lessons/L09-data-oriented-design.md)

## Rung 10 — Measurement and Judgment
**Concepts:** measuring instead of folklore: perf and hardware counters (cache-misses, branch-misses, dTLB-misses, IPC); memory-bound vs. compute-bound and roofline-style reasoning; building honest microbenchmarks (discovering cache sizes from a stride/size sweep) and their traps; when *not* to optimize — locality vs. readability, portability, team cost; where Drepper and Hennessy and Patterson still hold and where modern hardware has moved; re-deriving the numbers on your own machine.

**Handle:** *The hierarchy is a tax code: the masters aren't the ones who memorized it, but the ones who know which deductions are worth the paperwork.*

Lesson: [L10 — Measure, Then Judge](./lessons/L10-measurement-and-judgment.md)
