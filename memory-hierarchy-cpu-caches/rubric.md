# Memory Hierarchy and CPU Caches — Rate Yourself 1-10

Read each level top to bottom. Your level is the highest one where **every** descriptor is true of you without looking anything up. Be honest — the ladder only works if you start on the right rung.

## Level 1 — Aware the ladder exists
- You know memory is not one flat thing: registers, caches, RAM, and disk are different, and each step down is much slower.
- You can say roughly why "it fits in RAM" and "it fits in cache" are different claims.
- You have heard that two O(n) loops can differ wildly in wall-clock time, even if you can't yet explain why.

## Level 2 — Knows the numbers
- You can recite the ballpark latency ladder from memory: L1 ~1 ns, main memory ~100 ns, SSD ~100 microseconds, spinning disk ~10 ms, same-order network round trips.
- You can explain that a cache miss to RAM costs on the order of 100x an L1 hit, and translate that into "the CPU stalls for hundreds of cycles."
- You know these numbers come from the Norvig/Dean "latency numbers every programmer should know" tradition and roughly how they've shifted over time.

## Level 3 — Thinks in cache lines
- You know memory moves in cache lines (typically 64 bytes), not individual bytes, and can state the consequence: touching 1 byte pulls in 64.
- You can predict which of two loops is faster from their memory access pattern alone (sequential vs. strided vs. random).
- You can define spatial and temporal locality and point to each in code you wrote this week.

## Level 4 — Explains the classic traversal traps
- You can explain, with a diagram, why row-major traversal of a 2D array beats column-major in C (and why the answer flips in Fortran).
- You can estimate a working set size and reason about whether it fits in L1/L2/L3.
- You can explain why a linked list walk is usually much slower than an array scan of the same n, in terms of pointer chasing and prefetching.

## Level 5 — Knows how the cache actually decides
- You can explain direct-mapped vs. set-associative vs. fully associative caches, and what an eviction is.
- You can classify a miss as compulsory, capacity, or conflict, and say what fixes each kind.
- You know the difference between write-back and write-through, and what a dirty line is.
- You can explain why a power-of-two stride can be pathologically bad (conflict misses / set aliasing).

## Level 6 — Sees the speculation machinery
- You can explain what the hardware prefetcher detects (sequential and strided streams) and what defeats it (pointer chasing, random access).
- You can explain branch prediction, why a mispredict flushes the pipeline, and why sorting data can make the same loop several times faster.
- You can explain what the TLB is, what a TLB miss costs, and when huge pages help.
- You can name virtual vs. physical addressing as the reason the TLB exists at all.

## Level 7 — Reasons about multiple cores
- You can explain cache coherence at the MESI-sketch level: lines migrate between cores, ownership must be exclusive to write.
- You can define false sharing, recognize it in code (two threads writing adjacent fields), and fix it with padding or layout changes.
- You know why a "shared counter incremented by 8 threads" scales backwards, and can propose per-core counters as the fix.
- You can explain what NUMA is and why memory allocated on one socket is slower to touch from another.

## Level 8 — Designs data layouts deliberately
- You choose AoS vs. SoA per access pattern and can justify the choice with expected cache-line utilization.
- You can explain why B-trees beat binary trees on real hardware, why columnar formats beat row stores for scans, and connect both to the same underlying principle.
- You apply hot/cold field splitting and structure packing when profiles justify it.
- You use first-touch or explicit placement to keep memory NUMA-local in threaded code.

## Level 9 — Measures instead of guessing
- You routinely confirm layout hypotheses with hardware counters (cache-misses, LLC-misses, branch-misses, dTLB-misses) via perf or equivalent, and can interpret the output.
- You can determine whether a kernel is memory-bound or compute-bound and predict whether an optimization can possibly help before writing it.
- You can design a microbenchmark that isolates one hierarchy effect (e.g., measure L1/L2/L3 sizes from a stride/size sweep) and defend it against measurement traps.
- You have caught at least one real production win or regression that was purely a memory-layout effect.

## Level 10 — Architect-level judgment
- You weigh locality against readability, portability, and team cost, and can articulate when cache-conscious design is *not* worth it.
- You can review a system design (storage engine, analytics pipeline, game engine, allocator) and predict its hierarchy behavior before it's built.
- You can teach the whole ladder from this rubric, fielding "but why" questions down to DRAM row buffers and coherence traffic.
- You know where Drepper's paper and Hennessy and Patterson are still authoritative and where modern hardware has drifted from them, and you re-derive numbers for the machines you actually ship on.
