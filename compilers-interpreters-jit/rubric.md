# Rate Yourself 1-10 — Compilers, Interpreters and JIT

Read each level top to bottom. Your level is the **highest rung where every descriptor is true without looking anything up**. Be honest — the ladder only works if you start on the rung you're actually standing on.

## Level 1 — First Principles
- You can explain, in one paragraph, the difference between a compiler and an interpreter.
- You know that "JavaScript is interpreted" and "C is compiled" are simplifications, even if you can't yet say why.
- You can name at least two stages code passes through between source text and execution (e.g. "it gets parsed, then run").

## Level 2 — Lexer Builder
- You can define token, lexeme, and lexer without notes.
- Given a line like `let x = 3 + 4;`, you can write out the token stream by hand.
- You could write a working lexer for a small language (numbers, identifiers, operators, keywords) in an afternoon.
- You know why lexing is separate from parsing (and could argue the tradeoff).

## Level 3 — Parser Builder
- You can sketch the AST for `1 + 2 * 3` and explain why `*` binds tighter.
- You can explain what a grammar is and read simple BNF-style rules.
- You could hand-write a recursive-descent parser for expressions with correct precedence and associativity.
- You know what a syntax error actually is: input the grammar can't derive.

## Level 4 — Interpreter Author
- You have written (or could write, unaided) a tree-walking interpreter: evaluate an AST with an environment for variables and scopes.
- You can explain how nested scopes and variable shadowing work via environment chains.
- You can explain the idea of a metacircular evaluator (SICP ch. 4): an evaluator for a language written in that language, built from `eval` and `apply`.
- You can say concretely why tree-walking is slow (pointer chasing, per-node dispatch overhead).

## Level 5 — VM Builder
- You can explain what bytecode is and why compiling an AST to bytecode beats walking the tree.
- You can hand-trace a stack machine executing something like `PUSH 1, PUSH 2, ADD`.
- You know the difference between a stack machine and a register machine and one reason to pick each.
- You could write a small bytecode compiler + VM dispatch loop for the interpreter from Level 4.

## Level 6 — JIT Literate
- You can explain what a JIT compiler is and why runtimes use tiers (fast-to-start vs fast-to-run).
- You can explain how a runtime decides a function is "hot" (invocation counters, profiling).
- You can explain on-stack replacement: swapping to optimized code in the middle of a running loop, and why it's needed at all.
- You understand that optimized code is built on *speculation* about types and shapes.

## Level 7 — V8 Navigator
- You can name V8's execution tiers in order — Ignition, Sparkplug, Maglev, TurboFan — and say qualitatively what each does.
- You can describe the journey of a function: parsed once, interpreted as bytecode, promoted through tiers as it gets hot.
- You can explain why Sparkplug exists even though Ignition and TurboFan already did (cheap baseline machine code without optimization cost).
- You can explain why type feedback collected in lower tiers is the fuel for the higher tiers.

## Level 8 — Shape Whisperer
- You can explain hidden classes / shapes: how the engine gives dynamic objects a structure it can rely on.
- You can explain inline caches and the monomorphic → polymorphic → megamorphic progression at a call or property site.
- You can look at two object literals and say whether they share a shape, and why property insertion order matters.
- You write and review code with shape stability in mind (consistent constructors, no ad-hoc property addition on hot paths) — and know when it doesn't matter.

## Level 9 — Deopt Detective
- You can explain deoptimization: the engine throwing away optimized code when a speculation fails, and falling back to a lower tier.
- You can list concrete deopt/slowdown triggers: type-unstable variables, megamorphic sites, changing an object's shape mid-flight.
- You can use engine tooling (e.g. `node --trace-deopt`, `--trace-opt`, profiler output) to find where and why deopts happen in real code.
- You can distinguish "this deopt matters" from "this deopt is noise" in a production profile.

## Level 10 — Performance Architect
- You can argue AOT vs JIT for a concrete system (CLI tool vs long-running server vs mobile app) with real tradeoffs: startup, warmup, peak throughput, memory, predictability.
- You can explain at least three specific ways microbenchmarks lie (dead-code elimination, unrealistically monomorphic call sites, measuring warmup vs steady state) and design a benchmark that avoids them.
- Given a performance claim about "the JIT" or "interpreted languages", you can tell whether it's true, outdated, or benchmark-shaped fiction.
- You can decide when engine-sympathy micro-tuning is worth it and when algorithmic or architectural change dominates — and you're usually right.
