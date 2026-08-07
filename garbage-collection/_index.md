# Garbage Collection

A laddered climb from "why does free() ruin lives" to choosing and tuning production collectors like an architect.

- [Rubric](./rubric.md)
- [Concepts](./concepts.md)
- [Dictionary](./dictionary.md)
- [High-Level Lesson](./high-level-lesson.md)

## Lessons

| # | Lesson | What you get |
|---|--------|--------------|
| 1 | [Why Garbage Collection Exists](./lessons/L01-why-garbage-collection.md) | Why "freed sometime, by a human" is the most expensive answer in software — the case for automatic memory management. |
| 2 | [Reachability and Roots](./lessons/L02-reachability-and-roots.md) | Garbage as memory the program can no longer name; walking the object graph outward from a fixed set of roots. |
| 3 | [Reference Counting and the Cycle Problem](./lessons/L03-reference-counting-and-cycles.md) | Instant reclamation via refcounts, why cycles keep themselves alive forever, and the fixes (cycle detectors, weak refs). |
| 4 | [Mark-Sweep, Mark-Compact, and Copying](./lessons/L04-mark-sweep-compact-copy.md) | The three classic tracing collectors, what each costs, and how the collector's shape decides the allocator's shape. |
| 5 | [Generations, Nurseries, and Scavengers](./lessons/L05-generational-collection.md) | Most objects die young — collect the young constantly and cheaply, and use remembered sets to skip the old heap. |
| 6 | [Tricolor Marking and Write Barriers](./lessons/L06-tricolor-and-write-barriers.md) | Marking the heap in small slices while the program mutates it, and the write barrier that keeps live objects from vanishing. |
| 7 | [Concurrent and Parallel Collection](./lessons/L07-concurrent-collection.md) | Collection off the critical path, SATB vs incremental-update barriers, and why "pauseless" collectors still stop the world. |
| 8 | [How Real Runtimes Collect](./lessons/L08-runtime-tour.md) | V8, G1, ZGC, Go, CPython, and Swift as one parts catalog — each assembles a different collector because each fears a different pause. |
| 9 | [Leaks, Snapshots, and Tuning](./lessons/L09-leak-diagnosis-and-tuning.md) | Finding the finger still pointing at "leaked" memory, reading GC logs, and pulling tuning levers safely. |
| 10 | [Choosing and Fighting Your Collector](./lessons/L10-architect-judgment.md) | The latency/throughput/footprint triangle and the judgment to know which corner your business can give up. |
