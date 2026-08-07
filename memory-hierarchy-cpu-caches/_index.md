# Memory Hierarchy & CPU Caches

> Climb the latency ladder from register to disk — and learn to write code the hardware actually wants to run.

- [Rubric](./rubric.md)
- [Concepts](./concepts.md)
- [Dictionary](./dictionary.md)
- [High-Level Lesson](./high-level-lesson.md)

## Lessons

| # | Lesson | What you get |
|---|--------|--------------|
| 1 | [The Latency Ladder](./lessons/L01-the-latency-ladder.md) | Memory is a ladder of progressively bigger, slower storage — and big-O analysis cannot see any of it. |
| 2 | [The Numbers That Rule Everything](./lessons/L02-latency-numbers.md) | The Norvig/Dean latency numbers: a dozen figures that let you estimate any system's speed on a napkin. |
| 3 | [Cache Lines and Locality](./lessons/L03-cache-lines-and-locality.md) | Memory moves in 64-byte lines, not bytes — every fast program exploits spatial and temporal locality. |
| 4 | [Row-Major and the Traversal Traps](./lessons/L04-row-major-traversal.md) | The order you walk your data decides how much of every fetched cache line you actually use. |
| 5 | [Inside the Cache](./lessons/L05-inside-the-cache.md) | How the cache decides where a line lives, which line dies, and why some strides cripple a fast cache. |
| 6 | [Prefetching and Branch Prediction](./lessons/L06-prefetching-branch-prediction.md) | The CPU bets on the future every cycle — predictable patterns win, randomness pays in stalled pipelines. |
| 7 | [TLB and Virtual Memory](./lessons/L07-tlb-and-pages.md) | Every address is a lie that must be translated — the TLB is the cache that makes the lie affordable. |
| 8 | [False Sharing, Coherence, and NUMA](./lessons/L08-false-sharing-numa.md) | When cores share a cache line, hardware serializes them — "parallel" code can lose to single-threaded. |
| 9 | [Data-Oriented Design in the Wild](./lessons/L09-data-oriented-design.md) | B-trees, columnar formats, SoA, hot/cold splitting, arenas: one principle — fill every line you fetch. |
| 10 | [Measure, Then Judge](./lessons/L10-measurement-and-judgment.md) | Counters, honest microbenchmarks, and the roofline model — plus when chasing locality is worth the code. |
