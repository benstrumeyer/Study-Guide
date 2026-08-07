# Compilers, Interpreters & JIT

> From "your program is just a string" to reading V8 deopt logs — a 10-rung ladder through lexing, parsing, interpretation, bytecode VMs, and the JIT machinery that makes dynamic languages fast.

- [Rubric](./rubric.md)
- [Concepts](./concepts.md)
- [Dictionary](./dictionary.md)
- [High-Level Lesson](./high-level-lesson.md)

## Lessons

| # | Lesson | What you get |
|---|--------|--------------|
| 1 | [From Source Text to Execution](./lessons/L01-source-to-execution.md) | Map every transformation between source string and machine behavior — and why "compiler vs interpreter" is a spectrum, not a binary. |
| 2 | [Lexing: Text into Tokens](./lessons/L02-lexing-tokens.md) | The lexer does spelling, not grammar — build the one for our tiny language yourself. |
| 3 | [Parsing and the AST](./lessons/L03-parsing-and-the-ast.md) | Turn the flat token stream into the program's true tree with a readable grammar and a hand-written recursive-descent parser. |
| 4 | [The Tree-Walking Interpreter](./lessons/L04-tree-walking-interpreter.md) | Evaluate the AST directly with recursive eval, environments, and closures — then see precisely why this elegant design is slow. |
| 5 | [Bytecode and the Virtual Machine](./lessons/L05-bytecode-and-the-vm.md) | Flatten the AST into a linear instruction stream and run it on a stack machine's tight fetch-decode-execute loop. |
| 6 | [JIT Tiers and On-Stack Replacement](./lessons/L06-jit-tiers-and-osr.md) | Engines run code slow first, watch it, then gamble — compiling hot functions with baked-in type assumptions and swapping code in mid-loop. |
| 7 | [The V8 Pipeline: Ignition to TurboFan](./lessons/L07-the-v8-pipeline.md) | V8's four execution tiers — Ignition, Sparkplug, Maglev, TurboFan — and the compile-time/speed tradeoff each one earns. |
| 8 | [Hidden Classes and Inline Caches](./lessons/L08-hidden-classes-inline-caches.md) | How engines rebuild C-struct-style layouts under dynamic objects, and how inline caches ride them — until a site sees too many shapes. |
| 9 | [Deoptimization and What Breaks It](./lessons/L09-deoptimization.md) | When JIT bets go bad the engine unwinds mid-flight — learn to see bailouts, name their causes, and fix them. |
| 10 | [AOT vs JIT and Why Microbenchmarks Lie](./lessons/L10-aot-vs-jit-and-benchmarks.md) | Reason like an architect about startup vs warmup vs peak throughput, and the mechanisms by which microbenchmarks produce confident, wrong answers. |
