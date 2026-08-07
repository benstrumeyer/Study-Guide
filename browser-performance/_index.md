# Browser Performance

## The ladder

1. [Lighthouse & Core Web Vitals](./lessons/L01-lighthouse-cwv.md) — LCP, CLS and INP as the three user-facing numbers, and Lighthouse as the weighted lab audit that measures them and points at the four canonical fixes.
2. [Core Web Vitals & CLS](./lessons/L02-cls-reproducer.md) — The CWV thresholds plus the shift-score math (impact fraction x distance fraction, session windows), why undimensioned images relayout, and preload vs prefetch vs preconnect.
3. [Critical rendering path & jank](./lessons/L03-crp-jank-demo.md) — The six stages from bytes to pixels, CSS as render-blocking, the 16ms frame budget, and why animating top costs layout+paint while transform/opacity stay on the compositor.
4. [Long-task scheduler](./lessons/L04-long-task-scheduler.md) — Run-to-completion main-thread tasks, the 50ms long-task line and its INP penalty, and time-slicing with scheduler.postTask, scheduler.yield and setTimeout.
5. [Loading strategy](./lessons/L05-loading-strategy.md) — Moving LCP with the preload scanner, font-display and subsetting, and hero-image format, srcset/sizes, fetchpriority and the lazy-hero antipattern.
6. [Flame-chart profiler](./lessons/L06-flame-chart-profiler.md) — Reading a flame chart (time on x, call stack on y, width = self+children) to find the hot frame, and spotting forced synchronous layout from read-after-write loops.
7. [Layer explosion demo](./lessons/L07-layer-explosion.md) — Compositor-layer promotion as a trade: what triggers it, the VRAM cost per texture, how careless will-change multiplies into jank, and enforcing a layer budget in CI.
8. [RUM, INP percentiles & memory leaks](./lessons/L08-rum-inp-memory-leak.md) — Field vs lab data, why INP is reported at p75, collecting with PerformanceObserver and sendBeacon, and diagnosing detached-DOM SPA leaks via heap-snapshot retaining paths and WeakRef.
9. [Performance budgets & regression CI](./lessons/L09-perf-budget-regression.md) — Committing budgets for LCP, INP, CLS, TBT and bundle size, diffing head against baseline on every PR, and designing fail/warn thresholds that survive measurement noise.
10. [Edge-streaming CWV simulator](./lessons/L10-edge-streaming-cwv.md) — How CSR, full SSR, streaming SSR and islands each land on TTFB/FCP/LCP/INP/CLS across network profiles, and when architecture rather than asset tuning is the only remaining fix.

## Reference

- [Rubric](./rubric.md) — rate yourself
- [Concepts](./concepts.md) — the route up
- [Dictionary](./dictionary.md) — every term
</content>
</invoke>
