# Compilers, Interpreters & JIT — Dictionary

## A

**abstract syntax tree (AST)** — A tree representation of a program's structure where each node is a language construct (an expression, a statement, a declaration) and irrelevant syntax like parentheses and semicolons has been discarded. It is what the parser produces and what later stages (interpreters, compilers) consume.

**AOT (ahead-of-time compilation)** — Compiling source code fully to machine code before the program runs, as C, Rust, and Go do. You pay compile time once up front and get fast, predictable startup, but you cannot use runtime information (actual types seen, hot paths) to guide optimization.

**associativity** — The rule deciding how operators of the same precedence group: left-associative means `a - b - c` parses as `(a - b) - c`; right-associative means `a = b = c` parses as `a = (b = c)`. Parsers must encode this, typically in how they recurse.

## B

**bailout** — The act of abandoning optimized machine code at runtime because an assumption it was built on turned out false, falling back to slower but always-correct code (interpreter or baseline tier). Often used interchangeably with deoptimization.

**baseline compiler** — A compiler tier that translates bytecode to machine code quickly with little or no optimization, just to remove interpreter dispatch overhead. V8's Sparkplug is one: it compiles fast, produces mediocre code, and buys time for the profiler to gather data.

**BNF (Backus–Naur Form)** — A notation for writing grammars: each rule names a construct and lists the forms it can take, e.g. `expr → expr "+" term | term`. Language specs and Crafting Interpreters both use variants of it to define syntax precisely.

**bytecode** — A compact, portable instruction set for a virtual machine rather than a real CPU — e.g. `LOAD_CONST 3`, `ADD`. Compiling an AST to bytecode makes interpretation much faster than walking the tree, because each instruction is a small integer dispatched in a tight loop.

## C

**closure** — A function bundled together with the environment it was defined in, so it can still access variables from enclosing scopes after those scopes have returned. Implementing closures correctly is one of the classic hurdles in writing an interpreter.

**compiler** — A program that translates source code from one language into another (usually a lower-level one, like machine code or bytecode) without executing it. The output is run later; contrast with an interpreter, which executes directly.

**constants table** — A per-function array holding the literal values (numbers, strings) that its bytecode refers to by index, so instructions stay small: `LOAD_CONST 2` means "push the third entry of this function's constants table."

## D

**dead-code elimination** — An optimization that removes code whose result is never used or that can never execute. JITs do this aggressively after inlining, because inlining often exposes branches that are provably never taken for the types actually seen.

**deopt loop** — A pathological cycle where the JIT optimizes a function, an assumption fails, it deoptimizes, gets hot again, re-optimizes with the same doomed assumption, and repeats. The result is worse than never optimizing; engines cap re-optimization attempts to escape it.

**deoptimization** — Throwing away speculatively optimized machine code and transferring execution (mid-function if needed) back to the interpreter or baseline tier, reconstructing its expected state. It happens when a guard fails — e.g. a value shows up with a type the optimizer bet against.

**dispatch loop** — The core of a bytecode interpreter: read the next instruction, branch to the code that handles it, repeat. Its overhead (fetch, decode, branch misprediction) is the main cost interpreters pay per instruction, and the main thing baseline compilation removes.

## E

**environment** — The runtime data structure mapping variable names to their current values. In a tree-walking interpreter it is typically a chain of dictionaries, one per active scope, with lookups walking outward.

**eval/apply** — The mutually recursive core of a Lisp-style interpreter, as presented in SICP's metacircular evaluator: `eval` evaluates an expression in an environment; when the expression is a function call, it calls `apply`, which binds arguments in a new environment and calls `eval` on the body.

## G

**grammar** — The formal set of rules defining which sequences of tokens form valid programs in a language, and what structure they have. The parser is essentially an executable form of the grammar.

## H

**hidden class (shape/map)** — An internal descriptor a JS engine attaches to objects recording which properties they have and at what memory offsets, so objects created the same way share one layout. V8 calls them maps, others say shapes; they are what makes property access on dynamic objects fast enough to compile like struct field access.

**hot function** — A function the runtime's profiler has observed executing often enough (by call count or loop iterations) to be worth the cost of optimizing compilation. "Hot" is the trigger for promotion up the JIT tiers.

## I

**Ignition** — V8's bytecode interpreter, the first execution tier. It compiles JS to compact bytecode, executes it, and collects the type feedback that later tiers rely on.

**inline cache** — A per-call-site or per-property-access-site cache remembering which hidden class(es) were seen there and the precomputed lookup result (e.g. the property's offset). If the same shape shows up again — the common case — the operation skips the full lookup.

**inlining** — Replacing a function call with a copy of the callee's body. It removes call overhead but, more importantly, lets the optimizer see across the call boundary and specialize the combined code; it is the enabling optimization for most others.

**interpreter** — A program that executes source code (or an intermediate form of it) directly, producing the program's effects as it reads it, rather than translating it to machine code first.

## J

**JIT (just-in-time compilation)** — Compiling code to machine code at runtime, while the program executes, guided by what the runtime has actually observed. It trades startup work and memory for the ability to optimize using real type and hotness information that AOT compilers never see.

## L

**lazy parsing** — Skipping the full parse of function bodies at load time (doing only a cheap "pre-parse" to find their boundaries and check for hard errors), then parsing them properly only when first called. V8 does this because most functions on a page never run.

**lexeme** — The actual slice of source text that a token corresponds to — for a number token, the characters `123`; for an identifier token, the characters `count`.

**lexer** — The first stage of a language pipeline (also called scanner or tokenizer): it reads raw characters and groups them into tokens, discarding whitespace and comments. It turns `var x = 10;` into something like `[VAR, IDENT(x), EQUALS, NUMBER(10), SEMICOLON]`.

## M

**Maglev** — V8's mid-tier optimizing compiler, added between Sparkplug and TurboFan. It uses type feedback to generate genuinely optimized code, but with much less compile-time effort than TurboFan — a middle point on the compile-cost vs code-quality curve.

**maximal munch** — The lexing rule that when multiple tokens could match, the lexer takes the longest one: `>=` is one token, not `>` then `=`; `forever` is an identifier, not the keyword `for` followed by `ever`.

**megamorphic** — Describes a call site or property access that has seen so many different hidden classes (typically more than 4 or so) that the inline cache gives up on caching specific shapes and falls back to a slow generic lookup. Megamorphic sites resist optimization and are a classic hidden performance cliff.

**metacircular evaluator** — An interpreter for a language written in that same language, as in SICP chapter 4's Scheme-in-Scheme. Its value is pedagogical: with parsing and data representation inherited from the host, the eval/apply core of interpretation stands out in a few dozen lines.

**microbenchmark** — A tiny benchmark measuring one operation in isolation, in a loop. On JITed runtimes they routinely lie: the loop may measure warmup instead of steady state, the optimizer may dead-code-eliminate work whose result is unused, and a monomorphic toy loop hides the polymorphism real code would have.

**monomorphic** — Describes a site that has only ever seen one hidden class or one function type. This is the best case for inline caches and the JIT: the operation compiles down to a cheap guard plus a direct load or call.

## O

**on-stack replacement (OSR)** — Swapping a function's executing code for a different tier's version while it is running — mid-loop, without returning first. It is how a long-running hot loop gets optimized code before the function exits, and (in reverse) how deoptimization drops back into the interpreter mid-function.

**operator precedence** — The ranking that determines which operators bind tighter: `1 + 2 * 3` is `1 + (2 * 3)` because `*` outranks `+`. In a recursive descent parser, precedence is encoded as one grammar rule (and one function) per level.

**optimizing compiler** — A JIT tier that spends real compile time producing fast machine code, using the type feedback gathered by earlier tiers to specialize and speculate. TurboFan is V8's; its code is fast precisely because it embeds assumptions that may later force deoptimization.

## P

**parser** — The stage that consumes the lexer's token stream and builds a structured representation (usually an AST) according to the grammar, reporting syntax errors when the tokens don't fit any rule.

**polymorphic** — Describes a site that has seen a small number (2–4ish) of different hidden classes. Inline caches handle it with a short chain of shape checks — slower than monomorphic, still far better than megamorphic.

**profiling** — Runtime measurement of where execution time goes — which functions are called how often, which loops iterate most. In a JIT runtime, lightweight built-in profiling (counters in the interpreter) decides which code is hot enough to promote to a higher tier.

## R

**recursive descent** — A parsing technique where each grammar rule becomes a function that consumes tokens and calls the functions for its sub-rules; the call stack mirrors the tree being built. Hand-written, easy to debug, gives good error messages, and is what most production parsers (including V8's) actually use.

**register machine** — A VM design whose instructions name explicit (virtual) registers for operands: `add r1, r2, r3`. Fewer instructions than a stack machine per operation, each instruction larger; Lua's VM and V8's Ignition are register machines.

## S

**scope chain** — The nesting of environments from innermost scope outward to global; resolving a variable means walking this chain until a binding is found. It is the runtime shadow of the source code's lexical nesting.

**shape transition** — The move an object makes from one hidden class to another when a property is added (or its layout otherwise changes). Objects that gain the same properties in the same order walk the same transition chain and end up sharing a shape; adding properties in differing orders forks the chain and hurts inline caches.

**source code** — The human-written text of a program, the input to the whole pipeline. Everything downstream — tokens, AST, bytecode, machine code — is a progressively more machine-convenient encoding of what it says.

**Sparkplug** — V8's baseline compiler: it translates Ignition bytecode to machine code in a single linear pass with essentially no optimization, purely to eliminate interpreter dispatch overhead cheaply.

**speculative optimization** — Compiling code under assumptions the runtime has observed but cannot prove — "this variable is always a small integer," "this call always hits this function" — guarded by cheap runtime checks. When a guard fails, the code deoptimizes; the bet is that the fast path pays for the occasional bailout.

**stack machine** — A VM design where instructions push and pop an operand stack: to add, `PUSH 1; PUSH 2; ADD`. Simple to generate code for and to implement (the JVM, CPython, and Crafting Interpreters' clox all use it), at the cost of more instructions than a register machine.

**steady state** — The performance regime a JITed program reaches after warmup: hot code is optimized, caches are populated, and per-operation timings stabilize. Benchmarks of long-running services should measure this; benchmarks of CLIs and page loads arguably should not.

**syntax error** — An error where the token stream doesn't match the grammar — the parser cannot make sense of the structure, as opposed to a runtime error in a program that parsed fine. Good parsers recover and keep going so they can report several syntax errors in one pass.

## T

**tiered execution** — Running code through a ladder of execution engines — interpreter first, then progressively more aggressive compilers — promoting code up tiers as it proves hot. Each tier trades more compile time for faster output; the tiering means you only pay expensive compilation for code that earns it.

**token** — One atomic unit of the language as classified by the lexer: a kind (NUMBER, IDENTIFIER, PLUS, ...) plus its lexeme and usually a source position. Tokens are the vocabulary the parser reads.

**tree-walking interpreter** — An interpreter that executes a program by recursively walking its AST, evaluating each node directly (jlox in Crafting Interpreters). Simplest possible design and great for learning, but slow: every operation pays pointer-chasing and dynamic-dispatch overhead.

**TurboFan** — V8's top-tier optimizing compiler. It takes bytecode plus type feedback, builds an intermediate representation, and applies heavyweight optimizations (inlining, dead-code elimination, type specialization) to produce the fastest code V8 makes — and the code most dependent on speculation holding.

**type feedback** — The record, gathered by lower tiers (largely via inline caches), of which types and shapes actually flowed through each operation. It is the raw material for speculative optimization: the optimizer specializes for what was seen, not for everything the language allows.

**type instability** — When a variable, property, or call site keeps seeing different types over time — a field that's sometimes a number and sometimes a string, an array that switches element kinds. It pollutes type feedback, degrades inline caches toward megamorphic, and triggers deoptimization.

## V

**virtual machine** — A software-defined execution engine with its own instruction set (bytecode), stack or registers, and dispatch loop — a fake CPU designed for the language rather than the hardware. The JVM, CPython's VM, and clox are all virtual machines.

## W

**warmup** — The initial phase of a JITed program's life before optimization kicks in: code runs interpreted or baseline-compiled, profiles accumulate, compilers run in the background. Performance during warmup is far below steady state, which is one of the main ways naive microbenchmarks mislead.
