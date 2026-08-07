# Garbage Collection — The Route Up

Ten rungs from "what is the heap" to architect-level judgment about collectors. Each rung assumes only the rungs below it. Canon: Jones, Hosking, Moss — *The Garbage Collection Handbook*; the V8 blog's Orinoco and Trash Talk posts.

## Rung 1 — The Memory Problem
**Concepts:** stack vs heap, allocation and deallocation, object lifetimes, manual memory management and its failure modes (leaks, dangling pointers, double free), why automatic memory management exists, the mutator vs the collector.

**Handle:** *The heap is a hotel with no checkout desk — GC is the housekeeper who has to figure out which rooms are actually empty.*

Lesson: [L01 — Why Garbage Collection Exists](./lessons/L01-why-garbage-collection.md)

## Rung 2 — Reachability
**Concepts:** garbage defined as unreachability, GC roots (stack slots, registers, globals), the object graph, liveness vs usefulness (reachable-but-never-used objects are not garbage — that's why "leaks" exist in GC'd languages), conservatism and semantic leaks.

**Handle:** *Garbage isn't what you'll never use — it's what you can no longer name. If any chain of pointers from a root reaches it, it lives.*

Lesson: [L02 — Reachability and Roots](./lessons/L02-reachability-and-roots.md)

## Rung 3 — Reference Counting
**Concepts:** per-object reference counts, increment/decrement on pointer writes, immediate reclamation, the cycle problem, weak references as cycle breakers, deferred and coalesced counting as cost optimizations, refcounting vs tracing as the two root strategies.

**Handle:** *Refcounting is every object keeping its own guest list — flawless bookkeeping until two objects hold each other's hands and neither can ever leave.*

Lesson: [L03 — Reference Counting and the Cycle Problem](./lessons/L03-reference-counting-and-cycles.md)

## Rung 4 — Tracing Classics
**Concepts:** mark-sweep (trace from roots, sweep the unmarked), free lists and fragmentation, mark-compact (slide the survivors together), copying/semispace collection (Cheney's algorithm), bump-pointer allocation, stop-the-world pauses, the space-time tradeoffs among the three classics.

**Handle:** *Mark-sweep leaves the furniture where it is; mark-compact pushes it to one wall; copying moves everything to a new apartment and burns the old one down.*

Lesson: [L04 — Mark-Sweep, Mark-Compact, and Copying](./lessons/L04-mark-sweep-compact-copy.md)

## Rung 5 — Generational Collection
**Concepts:** the generational hypothesis (most objects die young), nursery / young generation, scavenging as copying collection over the nursery, promotion and tenuring, minor vs major GC, the old-to-young pointer problem, remembered sets and card tables, TLABs / thread-local allocation.

**Handle:** *Most objects die young, so collect the maternity ward constantly and the retirement home rarely — and keep a list of every elder who points at a newborn.*

Lesson: [L05 — Generations, Nurseries, and Scavengers](./lessons/L05-generational-collection.md)

## Rung 6 — Incremental Marking and Barriers
**Concepts:** the tricolor abstraction (white/gray/black), the marking wavefront, the tricolor invariant, how an interleaved mutator can hide a live object (black-to-white pointer plus lost gray path), write barriers as the fix, incremental marking as slicing one big pause into many small ones.

**Handle:** *Paint the graph: black is done, gray is the to-do pile, white is presumed dead. The one mortal sin is a black object secretly pointing at a white one — write barriers exist to confess that sin.*

Lesson: [L06 — Tricolor Marking and Write Barriers](./lessons/L06-tricolor-and-write-barriers.md)

## Rung 7 — Concurrent Collection
**Concepts:** parallel vs incremental vs concurrent (who runs, when), concurrent marking and sweeping, snapshot-at-the-beginning vs incremental-update barrier styles, floating garbage, safepoints, why concurrent collectors still stop the world briefly, pacing the collector against the allocation rate.

**Handle:** *Concurrent GC is repainting the office while everyone keeps working — you'll repaint a few walls people just dirtied (floating garbage), but nobody has to go home.*

Lesson: [L07 — Concurrent and Parallel Collection](./lessons/L07-concurrent-collection.md)

## Rung 8 — Runtime Tour
**Concepts:** V8 Orinoco (parallel scavenger, concurrent marking, mostly-off-main-thread), JVM G1 (region-based, pause-time targets, mixed collections) and ZGC (colored pointers, load barriers, sub-millisecond pauses), Go's non-generational tricolor concurrent collector and its pacer (latency over throughput), CPython (refcounting plus a generational cycle detector), Swift ARC (compile-time retain/release, weak vs unowned) — one design space, five very different bets.

**Handle:** *Every runtime buys from the same parts catalog — generations, barriers, concurrency, refcounts — and each assembles a different machine because each fears a different pause.*

Lesson: [L08 — How Real Runtimes Collect](./lessons/L08-runtime-tour.md)

## Rung 9 — Production Practice
**Concepts:** diagnosing leaks in GC'd languages, heap snapshots and three-snapshot technique, shallow vs retained size, dominator trees, common leak patterns (caches, listeners, closures, globals), reading GC logs and traces, GC pauses in production (allocation pressure vs leak vs mis-tuning), tuning levers per runtime (heap sizing, pause targets, collector selection) and what each trades away.

**Handle:** *A leak in a GC'd language is never lost memory — it's memory someone is still accidentally pointing at. The snapshot's job is to find the finger.*

Lesson: [L09 — Leaks, Snapshots, and Tuning](./lessons/L09-leak-diagnosis-and-tuning.md)

## Rung 10 — Architect Judgment
**Concepts:** the latency/throughput/footprint triangle, choosing runtimes and collectors against real SLOs, designing allocation-friendly code (allocation rate, lifetime shaping, pooling, off-heap) and knowing when that's premature, finalizers and their hazards, escape analysis, evaluating a novel collector from first principles (its invariant, its barriers, where its pauses hide), reading the Handbook critically.

**Handle:** *There is no best collector — only a triangle of latency, throughput, and footprint, and an architect who knows which corner the business can afford to give up.*

Lesson: [L10 — Choosing and Fighting Your Collector](./lessons/L10-architect-judgment.md)
