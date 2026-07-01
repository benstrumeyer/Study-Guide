# Game Performance & Optimization — Hitting Frame Budget

> From stutter to a smooth frame: profiling, the frame budget, memory, and the optimization mindset.

## Map
- [Rubric (rate yourself 1-10)](./rubric.md)
- [Concepts ladder (the route up)](./concepts.md)
- [Dictionary (every term)](./dictionary.md)

## Lessons
- [L01: What A Frame Is And Why You Only Get 16.6 Milliseconds](./lessons/L01-the-frame-and-the-budget.md)
- [L02: Reading The Frame-Time Graph And Never Trusting Your Gut](./lessons/L02-measure-first-always.md)
- [L03: The Two Workers And Figuring Out Who Is Holding Up The Frame](./lessons/L03-cpu-bound-or-gpu-bound.md)
- [L04: Finding The Hot Path Instead Of Reading Tea Leaves](./lessons/L04-driving-a-profiler.md)
- [L05: Why A Thousand Tiny Objects Can Crush The Frame](./lessons/L05-draw-calls-and-batching.md)
- [L06: The Hidden Tax Of Making Garbage Every Frame](./lessons/L06-allocations-and-garbage-collection.md)
- [L07: Reusing Objects So The Frame Never Hiccups](./lessons/L07-object-pooling-and-steady-state.md)
- [L08: Why The CPU Spends Most Of Its Time Waiting On Memory](./lessons/L08-data-locality-and-the-cache.md)
- [L09: The Cheapest Work Is The Work You Never Do](./lessons/L09-culling-lod-and-asset-budgets.md)
- [L10: Where To Spend, When To Stop, And How To Budget A Whole Game](./lessons/L10-the-optimization-discipline.md)