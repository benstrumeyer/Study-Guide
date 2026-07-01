# Profiling & Benchmarking — Measure Before You Optimize

> > The method under every performance guide: measure first, profile to attribute, benchmark to isolate, defend against the runtime's lies, set a budget, catch regressions, load-test for capacity, and let Amdahl pick the bottleneck — because the loop, not the fix, is the job.

## Map
- [Rubric (rate yourself 1-10)](./rubric.md)
- [Concepts ladder (the route up)](./concepts.md)
- [Dictionary (every term)](./dictionary.md)

## Lessons
- [L01: measure before you optimize — the prime directive](./lessons/L01-measure-before-you-optimize.md)
- [L02: profilers vs benchmarks vs load tests — three instruments, three questions](./lessons/L02-profiler-benchmark-load-test.md)
- [L03: how profilers actually work — sampling, instrumenting, and the observer effect](./lessons/L03-sampling-vs-instrumenting-profilers.md)
- [L04: reading a flame graph](./lessons/L04-reading-a-flame-graph.md)
- [L05: the lies of micro-benchmarks — warm-up, jit, and dead-code elimination](./lessons/L05-micro-benchmark-lies.md)
- [L06: macro-benchmarks, the noise floor, and statistical honesty](./lessons/L06-macro-benchmarks-and-noise-floor.md)
- [L07: performance budgets and detecting regressions in ci](./lessons/L07-performance-budgets-and-ci-regressions.md)
- [L08: load and stress testing — finding the knee](./lessons/L08-load-and-stress-testing.md)
- [L09: amdahl's law and picking the bottleneck that matters](./lessons/L09-amdahls-law-pick-the-bottleneck.md)
- [L10: performance as a continuous, instrumented discipline](./lessons/L10-performance-as-continuous-discipline.md)