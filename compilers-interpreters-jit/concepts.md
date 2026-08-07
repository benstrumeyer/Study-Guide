# The Route Up — Compilers, Interpreters and JIT

Ten rungs from "code just runs somehow" to architect-level judgment about how it runs, how fast, and why. The running artifact is a **tiny interpreter** you build rung by rung (Nystrom's *Crafting Interpreters* is the canon here): lexer at rung 2, parser at rung 3, tree-walker at rung 4, bytecode VM at rung 5. From rung 6 up, you stop building and start reading the machines the pros built — chiefly V8.

Each rung assumes only the rungs below it.

---

## Rung 1 — First Principles
**Concepts:** what a compiler is, what an interpreter is, why the line between them is blurry; the pipeline overview — source text → tokens → AST → bytecode/machine code → execution; "compiled vs interpreted" is a property of implementations, not languages.

**Handle:** *Every program is just text until something translates it — the only question is when and how often the translation happens.*

Lesson: [L01 — From Source Text to Execution](./lessons/L01-source-to-execution.md)

## Rung 2 — Lexer Builder
**Concepts:** tokens, lexemes, token types; scanning character by character; keywords vs identifiers; literals; skipping whitespace and comments; maximal munch; lexical errors. Artifact: the lexer for our tiny language.

**Handle:** *The lexer turns a stream of characters into a stream of words — it does spelling, not grammar.*

Lesson: [L02 — Lexing: Text into Tokens](./lessons/L02-lexing-tokens.md)

## Rung 3 — Parser Builder
**Concepts:** grammars and production rules (informal BNF); the AST as the program's true structure; recursive descent; operator precedence and associativity; statements vs expressions; syntax errors and basic recovery. Artifact: a recursive-descent parser producing an AST.

**Handle:** *The parser does grammar: it turns a flat list of words into a tree that says who belongs to whom.*

Lesson: [L03 — Parsing and the AST](./lessons/L03-parsing-and-the-ast.md)

## Rung 4 — Interpreter Author
**Concepts:** tree-walking evaluation; environments and scope chains; variable declaration, lookup, shadowing; functions and closures; the metacircular evaluator idea from SICP ch. 4 (`eval`/`apply` as the heart of every interpreter); why tree-walking is slow. Artifact: a working tree-walking interpreter — the tiny language now runs.

**Handle:** *An interpreter is just eval and apply chasing each other around a tree, with an environment tagging along.*

Lesson: [L04 — The Tree-Walking Interpreter](./lessons/L04-tree-walking-interpreter.md)

## Rung 5 — VM Builder
**Concepts:** bytecode as a compact, linear instruction format; compiling the AST to bytecode; stack machines vs register machines; the dispatch loop; constants tables; why bytecode wins over tree-walking (locality, cheap dispatch). Artifact: bytecode compiler + stack VM for the tiny language.

**Handle:** *Bytecode is the AST flattened into a to-do list a dumb, fast loop can chew through.*

Lesson: [L05 — Bytecode and the Virtual Machine](./lessons/L05-bytecode-and-the-vm.md)

## Rung 6 — JIT Literate
**Concepts:** JIT compilation; tiered execution (start fast, get fast); profiling and hotness counters; type feedback; speculative optimization; on-stack replacement (entering optimized code mid-loop); the interpreter as profiler for the compiler.

**Handle:** *A JIT is a bet: "this code will keep behaving the way I've watched it behave" — tiers decide how big a bet to place.*

Lesson: [L06 — JIT Tiers and On-Stack Replacement](./lessons/L06-jit-tiers-and-osr.md)

## Rung 7 — V8 Navigator
**Concepts:** the V8 pipeline qualitatively (per the V8 blog): Ignition (bytecode interpreter, collects feedback), Sparkplug (fast baseline compiler, no optimization), Maglev (mid-tier optimizing compiler), TurboFan (top-tier optimizing compiler); how a function is promoted and why each tier earns its place; lazy parsing/compilation.

**Handle:** *V8 is four gearboxes bolted to one engine: each gear costs more to shift into and goes faster once you're in it.*

Lesson: [L07 — The V8 Pipeline: Ignition to TurboFan](./lessons/L07-the-v8-pipeline.md)

## Rung 8 — Shape Whisperer
**Concepts:** hidden classes / shapes / maps — imposing static structure on dynamic objects; shape transitions and why property insertion order matters; inline caches at property and call sites; monomorphic → polymorphic → megamorphic; what shape-stable code looks like in practice.

**Handle:** *The engine secretly writes a class definition for every object you make — keep making the "same" object and it only has to write one.*

Lesson: [L08 — Hidden Classes and Inline Caches](./lessons/L08-hidden-classes-inline-caches.md)

## Rung 9 — Deopt Detective
**Concepts:** deoptimization — bailing out of optimized code when speculation fails; what breaks optimization: type-unstable variables, megamorphic sites, mid-flight shape changes; deopt loops; observing the engine (`--trace-opt`, `--trace-deopt`, profilers); judging which deopts matter.

**Handle:** *Optimized code is a house of cards built on guesses — a deopt is the engine calmly picking the cards up and rebuilding smaller.*

Lesson: [L09 — Deoptimization and What Breaks It](./lessons/L09-deoptimization.md)

## Rung 10 — Performance Architect
**Concepts:** AOT vs JIT tradeoffs (startup, warmup, peak throughput, memory, predictability) applied to real system types; why microbenchmarks lie — dead-code elimination, warmup vs steady state, artificially monomorphic sites, unrealistic data; designing honest benchmarks; when engine sympathy is worth it vs when architecture dominates.

**Handle:** *A microbenchmark measures the benchmark, not your program — the JIT optimizes exactly what you showed it, which is exactly what production won't look like.*

Lesson: [L10 — AOT vs JIT and Why Microbenchmarks Lie](./lessons/L10-aot-vs-jit-and-benchmarks.md)
