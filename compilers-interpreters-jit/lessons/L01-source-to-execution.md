# From Source Text to Execution
> Your program is just a string — this lesson maps every transformation between that string and actual machine behavior, and shows why "compiler vs interpreter" is a spectrum, not a binary.

**Tier:** 1/10 - First Principles | **Lesson handle:** `source-to-execution`

## Intuition

Imagine handing a recipe written in French to a kitchen full of cooks who only speak English.

You have options. You could hire a **translator** to sit down beforehand and rewrite the whole recipe in English once. That takes time up front, but afterward the cooks work at full speed with no translator in the room. That's **ahead-of-time compilation**.

Or you could hire an **interpreter** to stand in the kitchen and translate line by line, live: "Now dice the onions... now deglaze the pan..." The cooks start instantly — no waiting for a full translation — but every single step passes through the interpreter's mouth, forever. If step 4 runs in a loop ("stir 300 times"), the interpreter says "stir" 300 times. That's **interpretation**.

Now the option nobody tells beginners about: a clever interpreter who notices, around stir number 20, that this loop keeps repeating — so she scribbles a quick English translation of *just that step* on a sticky note, hands it to the cooks, and stops translating it live. The rest of the recipe stays interpreted. That's a **just-in-time (JIT) compiler**, and it's how JavaScript, Java, and C# actually run.

Here's the deeper point this lesson exists to plant: **all three kitchens are doing the same job — transforming one representation of the recipe into another, until some machine (cook or CPU) can act on it directly.** Compilers and interpreters are not different species. They're the same pipeline with different stopping points.

## What's actually happening

### Your program is a string

Start with something almost offensively concrete. Here is a program:

```
var pay = hours * rate + 50;
```

To you, that's a variable declaration with arithmetic. To the machine, it's this:

```
118 97 114 32 112 97 121 32 61 32 104 111 117 114 115 ...
```

A flat sequence of character codes. There is no "variable" in there. No "multiplication happens before addition." No structure at all. Every bit of meaning you perceive has to be *recovered* by software, in stages, before anything can execute. The entire field of language implementation is the study of those stages.

### The pipeline, stage by stage

Nystrom's *Crafting Interpreters* opens with a map of this territory — a mountain you climb up one side (analysis) and descend down the other (synthesis). Here is the version we'll use for this whole guide:

```mermaid
flowchart TD
    A["Source text<br/>(a string of characters)"] --> B["Lexer / Scanner<br/>characters → tokens"]
    B --> C["Parser<br/>tokens → AST"]
    C --> D["Static analysis<br/>resolve names, check types"]
    D --> E{"Implementation<br/>strategy"}
    E -->|"tree-walking<br/>interpreter"| F["Walk the AST directly<br/>(our Lesson 4)"]
    E -->|"bytecode<br/>compiler"| G["Bytecode for a<br/>virtual machine<br/>(our Lesson 5)"]
    E -->|"native<br/>compiler"| H["Machine code<br/>for a real CPU"]
    G --> I["VM dispatch loop<br/>executes bytecode"]
    G -.->|"JIT compiles<br/>hot code"| H
    H --> J["CPU executes<br/>directly"]
    F --> K["Program behavior"]
    I --> K
    J --> K
```

**The front end (lex, parse, analyze) is shared by every language implementation; strategies only diverge at the back end — and all roads still end at program behavior.**

Walk through the stages with our one-liner `var pay = hours * rate + 50;`:

**1. Lexing (scanning).** The lexer reads raw characters and groups them into **tokens** — the "words" of the language. Our string becomes roughly:

```
VAR  IDENTIFIER(pay)  EQUAL  IDENTIFIER(hours)  STAR  IDENTIFIER(rate)  PLUS  NUMBER(50)  SEMICOLON
```

Whitespace is discarded. `hours` stops being five characters and becomes one unit. This is Lesson 2, where you'll build one.

**2. Parsing.** The parser reads the token stream and builds a tree — the **abstract syntax tree (AST)** — that mirrors the grammatical structure of the language. Critically, this is where "multiplication before addition" gets *baked into the shape of the data*:

```
        var-decl "pay"
             |
            (+)
           /   \
         (*)    50
        /   \
    hours   rate
```

The `*` node sits *below* the `+` node, so any later stage that processes children before parents gets precedence right for free. The tree **is** the meaning of the operator-precedence rules. That's Lesson 3.

**3. Static analysis.** Now the implementation starts asking questions the syntax alone can't answer. Where is `hours` defined — which scope does it live in? Is `rate` a number, and is multiplying it legal? Statically typed languages (C, Rust, Java) do heavy checking here and reject programs before they ever run. Dynamically typed languages (JavaScript, Python, Lua) defer most of these checks to runtime — a decision with enormous performance consequences we'll spend Lessons 6–9 unpacking.

Everything up to here is the **front end**: it's about understanding *what the program means*, and it's essentially the same whether you're building GCC or a 500-line toy interpreter.

**4. The fork: three ways to execute.** With an analyzed AST in hand, the implementer chooses a back-end strategy:

- **Tree-walking interpreter.** Execute the AST directly: recursively visit each node and *do what it says*. To evaluate the `(+)` node, first evaluate its two children, then add the results. This is the simplest possible strategy — it's what Lesson 4 builds, it's what Ruby did before version 1.9, and it's the essence of SICP's metacircular evaluator: an `eval` function that dispatches on expression type, and an `apply` function that invokes procedures, calling each other in a loop. Simple, and slow — every execution step is a pointer-chasing walk through heap-allocated tree nodes.

- **Compile to bytecode, run on a virtual machine.** Instead of walking a tree, first flatten the AST into a dense linear list of instructions for an imaginary, idealized machine — **bytecode** — then execute it with a **virtual machine**: a loop that reads one instruction at a time and does what it says. Our line becomes something like:

  ```
  LOAD hours
  LOAD rate
  MULTIPLY
  PUSH 50
  ADD
  STORE pay
  ```

  CPython does this. Lua does this. Java's `javac` does this (producing `.class` files). It's dramatically faster than tree-walking because the instructions are compact, sequential, and cache-friendly. That's Lesson 5.

- **Compile to native machine code.** Translate all the way down to the instructions a real CPU executes — no software layer left between program and silicon. This is GCC, Clang, Rust, Go. Maximum speed, but now you're doing register allocation and instruction selection per target architecture, and compilation itself takes real time.

**5. The hybrid: JIT compilation.** Modern engines refuse to pick one. V8 (JavaScript), the JVM (HotSpot), and .NET (RyuJIT) start by interpreting bytecode — instant startup, like the live kitchen interpreter — while **profiling**: counting which functions and loops run hot. When something crosses a hotness threshold, the engine compiles *just that code* to optimized native machine code at runtime, using the type information it observed while interpreting. The cold 95% of your program stays cheaply interpreted; the hot 5% runs at near-native speed. Lessons 6 and 7 are entirely about this machinery.

### Why "compiled vs interpreted language" is a category error

Here is the claim you should walk away from this lesson able to defend at a whiteboard: **"compiled" and "interpreted" describe implementations, not languages.**

- CPython *compiles* Python to bytecode (you've seen the `.pyc` files), then interprets that bytecode. PyPy takes the same Python language and JIT-compiles it to machine code.
- "Interpreted" JavaScript is, in V8, compiled to bytecode by Ignition and — when hot — compiled again to optimized machine code by TurboFan. There is a full optimizing compiler running inside your browser tab.
- "Compiled" Java produces bytecode that starts life interpreted inside the JVM.
- C is overwhelmingly compiled ahead-of-time — but C interpreters exist (Cling interprets C++ interactively). Nothing about C's *definition* mandates compilation; it's just the sensible implementation choice for a language designed for static analysis.

The useful distinctions are about *when* translation happens and *how far down* it goes:

| Strategy | Translation happens | Startup | Steady-state speed | Examples |
|---|---|---|---|---|
| Tree-walking interpreter | never (executes AST directly) | instant | slowest | early Ruby, most toy languages, shells |
| Bytecode VM | once, to bytecode, before/at load | fast | moderate | CPython, Lua |
| JIT (bytecode + runtime native compile) | continuously, driven by profiling | fast start, then "warmup" | near-native for hot code | V8, JVM HotSpot, .NET |
| AOT native compile | fully, before the program ships | build step; instant *run* start | fastest, predictable | C, C++, Rust, Go |

**Read the columns as tradeoff axes: every strategy is buying speed in one column by paying in another — no row dominates.**

And a definition worth keeping precise: a **compiler** is any program that translates source in one form to another form — usually lower-level — *without executing it*. An **interpreter** takes source (in whatever form) and *executes it, producing the program's behavior*. By that definition, CPython contains both a compiler (source → bytecode) and an interpreter (bytecode → behavior), and so does V8. The blur isn't sloppiness; it's that real systems compose both.

> **Common misconception:** "Interpreters execute the source text directly, line by line." Almost no real interpreter does this. Even the most modest production interpreters lex and parse the *entire* file into tokens and an AST (or bytecode) before executing anything — that's why a syntax error on line 900 of a Python file prevents line 1 from running. The "line-by-line" mental model comes from old BASICs and interactive shells, and it will actively mislead you about error handling, scoping, and performance. What interpreters skip isn't *analysis* — it's *translation to machine code*.

### Why the stages exist at all

A fair question: why this baroque multi-stage pipeline? Why not one clever pass from characters to behavior?

Because each stage exists to **discard irrelevant detail and make one kind of structure explicit**, so the next stage can be simple:

- The lexer discards whitespace, comments, and character-level noise so the parser never thinks about them. Try writing a parser that handles `hours*rate`, `hours * rate`, and `hours /* rush */ * rate` identically at the character level, and you'll invent a lexer by Tuesday.
- The parser discards linear token order in favor of hierarchy, so evaluation never re-derives precedence. Once `(*)` is a child of `(+)`, no downstream code contains the rule "multiplication binds tighter" — the tree already said it.
- Bytecode discards the tree's pointer structure in favor of a flat array, because CPUs (and their caches) love flat arrays and hate pointer-chasing.
- Machine code discards the fiction of the virtual machine entirely.

Each representation answers a question the previous one couldn't answer cheaply. That's the single design principle underneath the entire pipeline, and you'll feel it in your hands as you build each stage in Lessons 2–5.

### The running artifact: Lox, miniaturized

Through this guide you'll build a tiny interpreter for a small language in the spirit of Nystrom's **Lox** — variables, arithmetic, `if`/`while`, functions, closures. Lesson by lesson it grows a lexer (L2), parser (L3), tree-walking evaluator (L4), and bytecode VM (L5); then Lessons 6–10 use it as the reference point for understanding what V8 does that your interpreter doesn't. Today's artifact (below) is stage zero: proving you can see the pipeline inside a real engine before you build your own.

Here's the lifecycle your tiny interpreter will impose on every program it runs — the same lifecycle, minus the JIT stages, that V8 imposes on every script your browser loads:

```mermaid
stateDiagram-v2
    [*] --> RawText: file read into memory
    RawText --> TokenStream: lexer scans characters
    TokenStream --> AST: parser builds the tree
    AST --> SyntaxError: any stage rejects malformed input
    SyntaxError --> [*]
    AST --> Executing: evaluator walks the tree
    Executing --> RuntimeError: e.g. undefined variable at runtime
    Executing --> Done: last statement evaluated
    RuntimeError --> [*]
    Done --> [*]
```

**Every program passes through the same representation states in order, and errors are classified by which state transition rejected them — syntax errors before execution ever starts, runtime errors during it.**

That last point deserves one more beat, because it's your first practical payoff. When you see an error, you can now diagnose *which stage* produced it:

- `SyntaxError: Unexpected token '}'` — the **parser** rejected the token stream. Nothing ran.
- `Unterminated string literal` — the **lexer** couldn't even form tokens.
- `ReferenceError: rate is not defined` — lexing and parsing succeeded; **execution** reached the variable lookup and the environment had no binding.
- A type error at compile time in Rust vs. a `TypeError` at runtime in Python — same *kind* of check, different *stage*, which is exactly the static-vs-dynamic divide.

Stack traces, error messages, and even editor red-squiggles all make more sense once you know which mountain-stage emitted them.

## The workflow (copy this)

When you meet any language implementation — a new language, a config DSL, a template engine, a database's query planner — orient yourself with this checklist:

1. **Find the front end.** What does it lex and parse into? (Nearly everything has an AST; many tools will dump it for you — see the artifact below.)
2. **Find the executable representation.** Does it walk the AST? Compile to bytecode? To native code? Look for terms like "VM," "bytecode," ".pyc/.class files," or "codegen" in the docs.
3. **Ask when translation happens.** At build time (AOT)? At load time? Continuously at runtime (JIT)? This single fact predicts startup behavior, warmup behavior, and deployment shape.
4. **Ask what's checked when.** Which errors can it report before running (static), and which only surface during execution (dynamic)?
5. **Classify any error you hit by stage.** Lexer, parser, static analysis, or runtime? The message's vocabulary ("unexpected token" vs. "is not defined") tells you.

Run this checklist twice on languages you already use and the "compiled vs interpreted" question dissolves into the four precise questions it always was.

## Produce the artifact

**Goal:** a short write-up (half a page, in your notes) with real command output, proving you can observe the pipeline stages inside two production language implementations. You need Node.js and Python installed — nothing else.

**Part 1 — Watch Python compile.** Python is "interpreted," so let's catch it compiling. Run:

```bash
python -c "import dis; dis.dis('pay = hours * rate + 50')"
```

You'll see genuine bytecode — instructions like `LOAD_NAME` for `hours` and `rate`, a multiply, a `LOAD_CONST` for `50`, an add, a `STORE_NAME` for `pay`. (Exact opcode names vary by Python version; the shape doesn't.) Note two things in your write-up: (a) the operations appear in an order that respects precedence — multiply before add — even though the source text has `+` appearing after `*` only incidentally; (b) whitespace and the `=` sign are gone. The string is gone. You're looking at the executable representation.

**Part 2 — Watch a parser build the tree.** Run:

```bash
python -c "import ast; print(ast.dump(ast.parse('pay = hours * rate + 50'), indent=2))"
```

You'll see the AST printed as nested nodes: an `Assign` whose value is a `BinOp` with `Add`, whose left child is a `BinOp` with `Mult`. Confirm in your write-up: the `Mult` node is *inside* the `Add` node. Precedence is now shape.

**Part 3 — Catch the stage boundary.** Create a file `stagetest.py`:

```python
print("did this run?")
def broken(:
```

Run it. Then answer in your write-up: did `did this run?` print? (It won't.) Which stage rejected the file, and why does that prove Python is *not* executing "line by line"? Then contrast with:

```python
print("did this run?")
undefined_variable
```

Now the print *does* execute before the error. Name the stage that raised each error.

**Part 4 — Peek at V8.** Run:

```bash
node --print-bytecode --print-bytecode-filter=pay -e "function pay(h, r) { return h * r + 50 } pay(2, 3);"
```

You'll see Ignition bytecode for the `pay` function (register-machine style — `Mul`, `AddSmi`, etc. — different in flavor from CPython's stack-machine bytecode, a distinction we'll return to in Lesson 5). In your write-up: JavaScript is the poster child of "interpreted languages," yet here is its compiler output. One sentence on why the label was wrong.

**Done when:** your notes contain all four outputs plus the stage-classification of both Python errors. That write-up is the rung-1 artifact — evidence you can locate pipeline stages in the wild, before building your own in Lesson 2.

## Pitfalls

- **Believing the language/implementation conflation.** Saying "Python is slow because it's interpreted" confuses a language with CPython, one implementation of it. PyPy runs the same language with a JIT. Precision here isn't pedantry — it's what stops you from "fixing" performance problems by rewriting in another language when switching implementations (or waiting for warmup) was the actual lever.
- **The line-by-line mental model.** Covered in the misconception box above, but it bites concretely: people are surprised that a syntax error anywhere in a file prevents *all* of it from running, or that a function with a bug inside parses fine and only fails when *called*. Both are obvious once you separate the parse stage from the execute stage.
- **Assuming AOT-compiled means fast and interpreted means slow, unconditionally.** The table in this lesson is a set of tradeoffs, not a ranking. A JIT that has warmed up can beat naive AOT code on hot paths because it optimized against *observed* runtime behavior; an AOT binary destroys a JIT on startup time and memory footprint. "Which is faster" is meaningless without asking "at what point in the process lifecycle, for what workload" — the question Lesson 10 is built around.
- **Skipping the front end because it seems like bookkeeping.** Learners eager for JIT internals skim lexing and parsing. But every advanced topic in this guide bottoms out in representations the front end builds — you cannot reason about "the engine speculates on types flowing through this AST node / bytecode instruction" if tokens, trees, and bytecode are vague shapes to you. The mountain is climbed from the bottom.
- **Treating error messages as noise instead of stage reports.** Every error message tells you which pipeline stage emitted it. Developers who don't know the stages read errors as "it's broken"; developers who do read them as coordinates.

## Terms used

- **Lexer (scanner):** the stage that groups raw characters into tokens.
- **Token:** the smallest meaningful unit of source — an identifier, keyword, number, or operator symbol.
- **Parser:** the stage that turns the token stream into a tree reflecting the language's grammar.
- **AST (abstract syntax tree):** the tree representation of a program's grammatical structure, with syntactic noise (punctuation, grouping parens) dropped.
- **Static analysis:** work done on the program without running it — name resolution, type checking.
- **Compiler:** a translator from one program representation to another (usually lower-level); it does not execute the program.
- **Interpreter:** a component that executes a program representation, producing its behavior.
- **Tree-walking interpreter:** an interpreter that executes by recursively visiting AST nodes.
- **Bytecode:** a compact, linear instruction format for a virtual machine rather than a physical CPU.
- **Virtual machine (VM):** software that executes bytecode via a fetch-decode-dispatch loop.
- **AOT (ahead-of-time) compilation:** translating fully to machine code before the program runs.
- **JIT (just-in-time) compilation:** compiling code to machine code *during* execution, typically only the hot parts, guided by runtime profiling.
- **Hot code:** code that executes frequently enough that optimizing it pays for the cost of optimization.

## Going deeper

- **Robert Nystrom, *Crafting Interpreters*** — the backbone text for Lessons 1–5. Chapter 2, "A Map of the Territory," is this lesson's direct canonical source, including the mountain metaphor and the honest treatment of why "compiler vs interpreter" is blurry. Free online at craftinginterpreters.com.
- **Abelson & Sussman, *Structure and Interpretation of Computer Programs*, Chapter 4** — the metacircular evaluator: a Scheme interpreter written in Scheme, built around the mutually recursive `eval` and `apply`. The purest possible statement of what an interpreter *is*; we engage with it properly in Lesson 4.
- **The V8 blog (v8.dev/blog)** — first-party posts on Ignition, Sparkplug, Maglev, and TurboFan; the canonical source for Lessons 7–9. For now, skim any pipeline-overview post just to see the vocabulary from this lesson used in anger.
- **Aho, Lam, Sethi & Ullman, *Compilers: Principles, Techniques, and Tools*** (the Dragon Book) — the classical academic treatment of the front end and optimizing back ends. Reference, not required reading, for this guide's purposes.

## Check yourself

1. A colleague says "Python is an interpreted language, so there's no compiler involved." Give the two-sentence correction, naming the concrete evidence CPython leaves on disk.
2. In the pipeline, which stage is responsible for the fact that `2 + 3 * 4` evaluates to 14 rather than 20 — and *how* does it encode that fact?
3. Why does a syntax error on the last line of a script prevent the first line from executing, in essentially every real interpreter?
4. Define "compiler" and "interpreter" in a way that makes it coherent for one system (like V8 or CPython) to contain both.
5. What does a JIT know at compile time that an AOT compiler cannot know, and what does it pay for that knowledge?

<details><summary>Answers</summary>

1. CPython compiles Python source to bytecode before executing anything, then interprets that bytecode on a virtual machine — the compiler's output is cached on disk as `.pyc` files. "Interpreted" describes one part of one implementation's strategy, not the language.
2. The **parser**. It encodes precedence structurally: the `*` operation becomes a child node of the `+` node in the AST, so any evaluation order that processes children before parents multiplies first. No later stage contains a precedence rule; the tree's shape *is* the rule.
3. Because real interpreters lex and parse the entire file into a complete representation (AST or bytecode) before executing any of it. Execution is a separate stage that only begins after the front end accepts the whole input — so a parse failure anywhere aborts before stage transition, and nothing runs.
4. A compiler translates a program from one representation to another without executing it; an interpreter executes a representation, producing the program's behavior. CPython contains a compiler (source → bytecode) feeding an interpreter (bytecode → behavior); V8 contains a bytecode compiler, a bytecode interpreter (Ignition), and further compilers to machine code — composition, not contradiction.
5. A JIT observes the *actual* runtime behavior of this run — which code is hot, and what values/types actually flow through it — and can optimize speculatively against those observations. It pays with warmup time, runtime CPU/memory spent compiling and profiling, and the risk of having to throw optimized code away when its assumptions break (deoptimization — Lesson 9).

</details>

## TL;DR

- Source code is a flat string; all structure and meaning must be recovered by pipeline stages: **lex → parse → analyze → execute-or-translate**.
- The **lexer** makes tokens (words); the **parser** makes an AST (grammar as tree shape); precedence lives in the tree's shape, not in later code.
- Back-end strategies form a spectrum: **tree-walking interpreter** (simple, slow) → **bytecode VM** (flat, cache-friendly) → **JIT** (interpret + compile hot code at runtime) → **AOT native** (all translation before shipping).
- "Compiled vs interpreted" describes **implementations, not languages** — CPython compiles, V8 interprets, C interpreters exist.
- Precise definitions: a compiler *translates without executing*; an interpreter *executes*. Real engines compose both.
- Each pipeline stage exists to discard irrelevant detail so the next stage stays simple.
- Errors carry stage coordinates: "unexpected token" = parser; "is not defined" = runtime. Whole-file parse-before-execute is why one syntax error stops everything.
- JITs trade warmup and memory for optimizations informed by observed runtime behavior; AOT trades adaptability for instant, predictable startup.
- You verified all of this empirically today with `dis`, `ast.dump`, staged-error tests, and `node --print-bytecode` — the pipeline is observable, not folklore.
- Next rung: build the lexer.
