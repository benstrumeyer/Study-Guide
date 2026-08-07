# Bytecode and the Virtual Machine

> Flatten the AST into a linear instruction stream and run it on a stack machine — trading pointer-chasing for a tight fetch-decode-execute loop.

**Tier:** 5/10 - VM Builder | **Lesson handle:** `bytecode-and-the-vm`

## Intuition

In the last lesson you cooked from a recipe written as a family tree. To make pancakes, your tree-walking interpreter stood at the root node ("make pancakes"), asked its first child ("prepare batter") what to do, which asked *its* children ("crack eggs", "add flour"), each of which lived on a different page of a different notebook scattered around the kitchen. Every single step required walking to another notebook, reading a note that mostly said "go read another note," and walking back. The recipe *worked* — you proved that in Lesson 4 — but you spent most of your time commuting between notebooks instead of cooking.

Bytecode compilation is what happens when you sit down the night before and transcribe the whole scattered tree into **one flat list of numbered steps on a single card**: `1. crack egg. 2. crack egg. 3. add flour. 4. stir. 5. pour. 6. flip.` No more "go ask the child node." No more decisions about *what kind* of step this is — you decided all of that while transcribing. In the morning you just run your finger down the card. Your finger is the **instruction pointer**. The card is **bytecode**. The counter space where you set down intermediate results — a cracked egg here, a mixed bowl there, always grabbing the most recent thing you set down — is the **value stack**. And you, mechanically executing step after step without ever re-deriving the recipe's structure, are the **virtual machine**.

The profound part: nothing about the recipe changed. Same semantics, same result. You just paid the cost of understanding the tree *once, ahead of time*, instead of re-paying it on every execution. That is the entire trick of this lesson, and it is the same trick — at a grander scale — that every serious language VM plays: CPython, the JVM, Lua, and V8's Ignition all run bytecode on exactly this kind of loop.

## What's actually happening

### Why the tree is slow: a memory story

Recall the shape of the tree-walker from Lesson 4. To evaluate `1 + 2 * 3`, you call `evaluate(BinaryExpr)`, which recursively calls `evaluate` on the left child, dispatches on the node's type (a switch, a method lookup, or a visitor call), recurses into the right child — another `Binary` node — dispatches again, recurses twice more for the literals, then unwinds. Every node visit involves:

1. **A pointer dereference** to reach the child node, which lives wherever the allocator happened to put it. Nodes allocated at parse time are scattered across the heap, so each hop is a potential cache miss — the CPU stalls waiting for main memory, which costs on the order of a hundred times more than reading something already in L1 cache. (Keep that qualitative: the exact ratio varies by hardware, but "orders of magnitude" is the right mental unit.)
2. **A type dispatch** — the interpreter must rediscover, at runtime, *what kind of node this is*, even though that fact was fixed the moment the parser built it and will never change.
3. **A host-language function call** — stack frame setup, argument passing, return handling — for every node, including trivial ones like a literal `2`.

Notice that costs 2 and 3 are pure re-derivation of static facts. The tree's structure never changes between runs of a loop body, yet the tree-walker re-traverses and re-dispatches on it every single iteration. A loop that runs a million times pays the "figure out what this program means" tax a million times.

The bytecode compiler's insight: **do the traversal once, and record its result as a flat program.** Walking the tree in the right order and emitting an instruction at each step is itself just a tree-walk — one final tree-walk, whose output makes all future tree-walks unnecessary.

### What bytecode is

Bytecode is a dense, linear array of instructions for an imaginary processor — one you design to fit your language rather than any physical chip. Each instruction is an **opcode** (typically one byte, hence the name) optionally followed by **operands** (constant-table indices, jump offsets, slot numbers). Your tiny language needs maybe fifteen opcodes:

```
OP_CONST <idx>     push constants[idx] onto the stack
OP_ADD             pop b, pop a, push a + b
OP_SUB             pop b, pop a, push a - b
OP_MUL             pop b, pop a, push a * b
OP_DIV             pop b, pop a, push a / b
OP_NEGATE          pop a, push -a
OP_NOT             pop a, push !a
OP_LESS            pop b, pop a, push a < b
OP_EQUAL           pop b, pop a, push a == b
OP_GET_LOCAL <n>   push stack[frame_base + n]
OP_SET_LOCAL <n>   stack[frame_base + n] = peek()
OP_JUMP <off>      ip += off
OP_JUMP_IF_FALSE <off>   pop c; if falsy, ip += off
OP_LOOP <off>      ip -= off
OP_POP             discard top of stack
OP_PRINT           pop and print
OP_RETURN          finish
```

Two design choices here deserve scrutiny, because they are *choices*, not laws:

**Stack machine vs. register machine.** Our instructions take no explicit source/destination arguments for values — they implicitly operate on the top of a value stack. `OP_ADD` means "pop two, push one." The alternative is a **register machine**, where instructions name their operands: `ADD r3, r1, r2`. Stack machines have simpler compilers (you never think about where values live; expression evaluation order *is* stack discipline) and denser code per instruction, but need **more instructions** for the same work, because values must be shuffled to and from the stack top. Register machines need fewer, fatter instructions — fewer trips through the dispatch loop. Real systems split on this: the JVM and CPython's VM are stack machines; Lua switched from a stack to a register machine in Lua 5.0 (the authors document this in "The Implementation of Lua 5.0"), and V8's Ignition is a register machine. For a first VM, build the stack machine — the compiler is dramatically simpler, and every concept transfers.

**Constants live in a side table.** A literal like `3.7` or `"hello"` doesn't get inlined into the instruction stream; the compiler appends it to a per-chunk **constant pool** and emits `OP_CONST` with an index. This keeps instructions uniform and tiny, and lets identical constants be shared. The JVM's `.class` files have exactly this structure (they call it the constant pool too), as does CPython's `co_consts` tuple on every code object.

The unit of compiled output — instruction array plus constant pool (plus, ideally, a parallel array of source line numbers for error reporting) — is conventionally called a **chunk** (Nystrom's term) or a **code object** (CPython's).

### The compiler: one last tree-walk

The bytecode compiler is structurally the *same code* as your Lesson 4 evaluator — a post-order walk with a case per node type — except that where the evaluator *computed a value*, the compiler *emits the instructions that will compute it later*. This correspondence is the load-bearing insight of the lesson:

| AST node | Tree-walker does | Bytecode compiler emits |
|---|---|---|
| `Literal 3` | return `3` | `OP_CONST` (idx of 3) |
| `Binary +` | eval left, eval right, add them | compile left, compile right, `OP_ADD` |
| `Unary -` | eval operand, negate | compile operand, `OP_NEGATE` |
| `VarRead x` | look up `x` in environment | `OP_GET_LOCAL` (slot of x) |
| `If` | eval cond; pick a branch to walk | compile cond, `OP_JUMP_IF_FALSE`, then-code, `OP_JUMP`, else-code |
| `While` | loop: eval cond, walk body | cond, `OP_JUMP_IF_FALSE` (exit), body, `OP_LOOP` (back to cond) |

Post-order traversal of an expression tree emits exactly stack-machine order. `1 + 2 * 3` (parsed, per Lesson 3, with `*` binding tighter) compiles to:

```
OP_CONST 0    ; push 1
OP_CONST 1    ; push 2
OP_CONST 2    ; push 3
OP_MUL        ; stack: 1, 6
OP_ADD        ; stack: 7
```

You may recognize this as Reverse Polish Notation — because it is. A stack machine's instruction stream is RPN with control flow bolted on.

Control flow is where the compiler earns its keep, because a flat instruction list has no `if` — only jumps. And here the compiler hits a bootstrapping problem: when it emits `OP_JUMP_IF_FALSE` for an `if`, it hasn't compiled the then-branch yet, so it *doesn't know how far to jump*. The standard fix is **backpatching**: emit the jump with a placeholder offset, remember the placeholder's position, compile the branch, then go back and overwrite the placeholder with the now-known distance. Backpatching feels like a hack the first time and like breathing the tenth time; every real single-pass code generator does it.

```mermaid
flowchart TD
    A["if node: compile condition"] --> B["emit OP_JUMP_IF_FALSE + placeholder<br/>remember position P1"]
    B --> C["compile then-branch"]
    C --> D["emit OP_JUMP + placeholder<br/>remember position P2"]
    D --> E["backpatch P1 = here<br/>(false lands at else)"]
    E --> F["compile else-branch"]
    F --> G["backpatch P2 = here<br/>(then skips over else)"]
```

**An `if/else` becomes two forward jumps whose targets are patched in after each branch's length is known.**

### Locals become stack slots

The tree-walker resolved a variable by walking a chain of environment hash maps — a lookup per access, per iteration. The bytecode compiler can do better because it sees the whole scope structure at compile time: it assigns each local variable a **fixed slot number** — its offset from the current frame's base on the value stack — and emits `OP_GET_LOCAL 2` instead of "hash the string `x` and probe a map." Variable access collapses from a hash lookup to an array index. This is one of the biggest single wins over the tree-walker, and it's a preview of a theme that dominates the rest of this guide: *the more facts you can pin down before execution, the less you re-derive during it.* (Globals, closures, and upvalues complicate this picture; Nystrom's chapters 21–25 handle them beautifully, and our tiny artifact below sidesteps them by supporting locals only.)

### The VM: fetch, decode, execute

The virtual machine itself is almost embarrassingly small. Its entire state:

- `ip` — the instruction pointer, an index (or raw pointer) into the chunk's code array
- `stack` — the value stack, plus a stack-top index
- the chunk being executed

Its entire behavior is one loop:

```js
function run(chunk) {
  let ip = 0;
  const stack = [];
  for (;;) {
    const op = chunk.code[ip++];
    switch (op) {
      case OP_CONST: stack.push(chunk.constants[chunk.code[ip++]]); break;
      case OP_ADD:   { const b = stack.pop(), a = stack.pop(); stack.push(a + b); break; }
      case OP_MUL:   { const b = stack.pop(), a = stack.pop(); stack.push(a * b); break; }
      case OP_NEGATE: stack.push(-stack.pop()); break;
      case OP_GET_LOCAL: stack.push(stack[chunk.code[ip++]]); break;
      case OP_SET_LOCAL: stack[chunk.code[ip++]] = stack[stack.length - 1]; break;
      case OP_JUMP_IF_FALSE: { const off = chunk.code[ip++]; if (!stack.pop()) ip += off; break; }
      case OP_JUMP:  ip += chunk.code[ip] + 1; break;
      case OP_LOOP:  ip -= chunk.code[ip] - 1; break;
      case OP_PRINT: console.log(stack.pop()); break;
      case OP_POP:   stack.pop(); break;
      case OP_RETURN: return;
    }
  }
}
```

This is a **fetch-decode-execute loop** — the same architecture as a hardware CPU, emulated in software. Fetch the byte at `ip`, decode it via the switch, execute its handler, repeat. Nothing in this loop ever asks "what kind of AST node is this?" — that question was asked and answered, once, at compile time.

```mermaid
sequenceDiagram
    participant C as Compiler (once)
    participant CH as Chunk
    participant VM as VM loop (every run)
    participant S as Value stack
    C->>CH: walk AST, emit OP_CONST 0, OP_CONST 1, OP_ADD, ...
    Note over C,CH: structure decisions paid here, one time
    loop until OP_RETURN
        VM->>CH: fetch code[ip++]
        VM->>VM: switch on opcode
        VM->>S: push / pop operands
    end
    Note over VM,S: hot path touches two contiguous arrays only
```

**Compile once, then the hot loop touches only the flat code array and the flat stack — no tree, no dispatch on node types, no environment maps.**

### Why this is genuinely faster

Be precise about where the win comes from, because "bytecode is faster" hides four separate mechanisms:

1. **Locality.** The code array and the value stack are contiguous memory, marched through mostly sequentially. The CPU's caches and prefetcher love this. The AST was pointer spaghetti; the chunk is a conveyor belt.
2. **Amortized dispatch.** Node-type dispatch happened per node, per execution. Opcode dispatch still happens per instruction — but an opcode dispatch (index a byte, switch) is far cheaper than a polymorphic node visit, and everything else the tree-walker did per node (child pointer loads, host function calls, environment lookups) is simply gone.
3. **Precomputed answers.** Operator precedence, scope resolution, branch structure — all frozen into the instruction stream. The VM never re-derives them.
4. **No host call stack abuse.** The tree-walker used the host language's call stack for recursion into subexpressions. The VM replaces that with its own explicit stack of plain values — no frame setup per subexpression.

How much faster, in numbers? *It depends on the program, the host language, and how naive the tree-walker was* — so this lesson refuses to hand you a number. The honest qualitative claim, consistent with what Nystrom reports for jlox vs. clox and with the folklore around CPython and Lua: a bytecode VM over the same language is typically **integer-multiple faster** than a straightforward tree-walker, not percent-faster and not thousand-times-faster. You'll measure your own multiple in the artifact below — and in Lesson 10 you'll learn why even your own measurement deserves suspicion.

And be equally precise about what bytecode does *not* buy you: it is **still interpretation**. Every `OP_ADD` still runs a dozen-ish host operations to perform one addition. The dispatch loop itself — fetch, switch, branch — is now the dominant overhead, which is exactly the observation that motivates JIT compilation in Lesson 6: what if, for hot code, we eliminated the loop entirely and emitted real machine instructions? Hold that thought.

> **Common misconception:** "A virtual machine like this is the same kind of thing as VMware or a Docker VM." No. A *language* VM (or *process* VM) is a software CPU for a made-up instruction set, executing one program's bytecode — the JVM, CPython's VM, your clox. A *system* VM virtualizes an entire physical computer — hardware, OS and all. They share a name and the fetch-decode-execute idea and essentially nothing else. When compiler people say "the VM," they mean the dispatch loop you just read.

> **Common misconception (second, subtler):** "Compiled means machine code, interpreted means source code, and bytecode VMs are 'interpreted languages.'" As Lesson 1 warned, the line is blurry — and here you're standing on it. Your pipeline *compiles* (source → bytecode is real compilation: full translation to another language) and then *interprets* (the VM executes bytecode directly). CPython, the classic "interpreted language," does exactly this — those `.pyc` files are cached bytecode. Compilation and interpretation are things implementations *do*, in combination, not disjoint categories languages *belong to*.

### A note on real-world kin

Everything above scales up with remarkably little conceptual change. CPython compiles to bytecode on code objects and runs a giant switch-shaped loop in `ceval.c` (you can watch it: `import dis; dis.dis(f)` disassembles any Python function — do this, it's five seconds of effort and permanently demystifying). The JVM's `javac` emits stack-machine bytecode into `.class` files with a constant pool (`javap -c` disassembles it). Lua compiles to register-based bytecode (`luac -l`). V8's Ignition compiles JavaScript to register-based bytecode as the first tier of the pipeline you'll tour in Lesson 7 (`node --print-bytecode` shows it). Production VMs add tricks yours won't need — CPython 3.11+ uses inline-cached, specialized "adaptive" instructions; many C interpreters use computed-goto dispatch instead of a switch because it gives the CPU's branch predictor one predictor site per opcode handler instead of one for the whole loop — but those are optimizations *of* this architecture, not departures from it.

## The workflow (copy this)

The repeatable procedure for adding a VM behind any AST you already have:

1. **Design the instruction set on paper first.** List your AST node types; for each, write the instruction(s) it should lower to. Every expression node must leave *exactly one value* on the stack; every statement node must leave the stack *exactly as it found it*. Write those two invariants at the top of the page — they are your conservation laws.
2. **Build the chunk type.** A growable byte (or int) array for code, a constant pool array, and a parallel line-number array for error messages.
3. **Write the disassembler BEFORE the VM.** A function that prints a chunk as human-readable mnemonics (`0003 OP_CONST 1 '2'`). This feels backwards and is the single highest-leverage debugging decision you will make: you cannot debug a compiler whose output you cannot read. Nystrom does it in this order for exactly this reason.
4. **Write the compiler as a tree-walk that emits.** Copy your Lesson 4 evaluator's structure; replace every "compute" with an "emit." Do expressions first, verify with the disassembler, then statements, then locals (slot allocation), then control flow (backpatching).
5. **Write the VM loop.** Stack, ip, switch. Implement opcodes in the same order you emitted them: constants and arithmetic → print/pop → locals → jumps.
6. **Add a trace mode.** A flag that makes the VM print each instruction and the full stack contents before executing it. Ten lines of code; turns "it printed the wrong number" mysteries into "aha, the stack had two values before OP_JUMP" facts.
7. **Verify by differential testing.** You own a second interpreter for the same language — the Lesson 4 tree-walker. Run every test program through both; outputs must match exactly. Any divergence is a bug in one of them, and the trace mode plus disassembler will tell you which. This is the professional technique (real engine teams fuzz their tiers against each other, differentially) shrunk to desk size.
8. **Then, and only then, race them.** Time both interpreters on a loop-heavy program. Same program, same host, wall-clock, several runs.

## Produce the artifact

**Build `tinyvm`: a bytecode compiler + stack VM for the language you've been growing since Lesson 2, then beat your own tree-walker with it.**

Requirements:

1. **Language subset:** number and boolean literals, arithmetic (`+ - * /`, unary `-`), comparisons (`< ==`), `!`, local variables (`let x = ...;`, assignment), `print`, blocks, `if/else`, and `while`. This is exactly enough to write real loops and nothing more.
2. **Deliverable A — the chunk pipeline:** `compile(ast) -> chunk` where a chunk holds a code array, a constant pool, and line numbers.
3. **Deliverable B — the disassembler:** `disassemble(chunk)` printing one instruction per line with offsets, mnemonics, operands, and resolved constants. Commit its output for the program below into your repo as `fib.bytecode.txt` — that file is the proof-of-rung.
4. **Deliverable C — the VM:** `run(chunk)` with an optional `trace` flag printing `[stack contents] OP_NAME` per step.
5. **The test program** (or its equivalent in your syntax) — iterative Fibonacci, chosen because it is loop-and-locals-heavy, exactly where the VM shines:

```
let n = 30;
let a = 0;
let b = 1;
let i = 0;
while (i < n) {
  let t = a + b;
  a = b;
  b = t;
  i = i + 1;
}
print a;
```

6. **Differential check:** run this and at least five smaller programs (one per feature: precedence, unary, if/else both arms, nested blocks with shadowing, while-with-assignment) through *both* your Lesson 4 tree-walker and `tinyvm`. Identical output, all cases. Automate it as a script that exits nonzero on divergence.
7. **The race:** wrap the Fibonacci loop's `n` up until the run takes a comfortably measurable time (hundreds of milliseconds at least) on the tree-walker, then time both implementations across several runs and record the ratio in a short `RESULTS.md`: host language, program, methodology, numbers, and one paragraph on *where you believe the difference comes from* in terms of the four mechanisms from this lesson. No target ratio is prescribed — the artifact is the measurement plus the explanation, not a specific speedup.

**Done means:** the differential script passes, `fib.bytecode.txt` exists and you can read every line of it aloud and explain it, and `RESULTS.md` contains your measured ratio with attribution. Stretch goal, optional but strongly recommended before Lesson 6: add an `--count` flag that tallies how many times each opcode executes in a run. Congratulations — you just built a profiler, which is precisely the "hotness" instrument JIT tiers are built on.

## Pitfalls

- **Writing the VM before the disassembler.** You will emit wrong bytecode (everyone does — usually a jump offset), and without the disassembler you'll debug it by staring at integer arrays. Tooling first.
- **Popping in the wrong order.** `OP_SUB` pops the *right* operand first (it was pushed last), then the left. Getting this backwards makes `5 - 3` yield `-2`, and worse, makes commutative operators pass your tests while `-` and `/` and `<` silently lie. Test with non-commutative operators early.
- **Off-by-one jump offsets.** Is the offset relative to the byte after the operand, or the operand itself? Does `ip` already point past the instruction when you apply it? Either convention works; *pick one, write it as a comment at the top of the VM, and honor it everywhere.* Nearly every VM bug you'll have in this project is this bug wearing different clothes.
- **Forgetting `OP_POP` after expression statements.** An expression statement computes a value nobody uses; if you don't pop it, the stack grows by one per statement and your "stack effect zero for statements" invariant dies quietly — often surfacing much later as a wrong local-slot read. If your stack is deeper at loop-bottom than loop-top, you have a leak; assert it in debug builds.
- **Letting locals and the stack fight.** In this design, locals *live on the value stack* at fixed slots below the temporaries. If a block ends without popping its locals, or a statement leaks a temporary below a live local, slot numbers stop meaning anything. The compiler's scope-exit code must emit pops for every local the block declared.
- **Benchmarking with `print` in the loop, or a smart host.** I/O in the hot loop measures your terminal, not your VM. And if your host language is itself JIT-compiled (JavaScript, Java, C#), the host's optimizer may treat your two interpreters unequally across warmup — take multiple runs, use a big-enough workload, and hold your conclusion loosely until Lesson 10 gives you the full skeptic's toolkit.
- **Skipping the differential test because "the outputs look right."** You have two implementations of one semantics. That's a rare luxury; exploit it mechanically, not by eyeball.

## Terms used

- **Bytecode** — a compact, linear encoding of a program as instructions for a software-defined machine; typically one-byte opcodes plus operands.
- **Opcode** — the numeric code identifying which operation an instruction performs.
- **Operand** — extra bytes following an opcode: a constant index, a jump offset, a local slot.
- **Chunk / code object** — the unit of compiled output: instruction array + constant pool + debug info.
- **Constant pool** — a per-chunk table of literal values referenced by index from the instruction stream.
- **Virtual machine (process/language VM)** — a software fetch-decode-execute loop that executes bytecode; distinct from a system VM (whole-computer virtualization).
- **Instruction pointer (ip / pc)** — the index of the next instruction to fetch.
- **Value stack** — the VM's explicit stack of operands; expression evaluation pushes and pops here instead of using host recursion.
- **Stack machine** — a VM whose instructions implicitly operate on the value-stack top (JVM, CPython).
- **Register machine** — a VM whose instructions name their operand slots explicitly (Lua 5.x, V8's Ignition); fewer, wider instructions.
- **Stack effect** — the net change an instruction or construct makes to stack depth; expressions are +1, statements are 0.
- **Backpatching** — emitting a jump with a placeholder offset and filling in the real target once it's known.
- **Dispatch loop** — the fetch-decode-execute switch at the VM's heart; its per-instruction overhead is the cost JITs exist to remove.
- **Disassembler** — a tool printing bytecode as readable mnemonics; your window into the compiler's output.
- **Differential testing** — validating two implementations of the same semantics by requiring identical outputs on shared inputs.
- **Computed-goto dispatch** — a C interpreter technique replacing the switch with per-opcode jump targets to help branch prediction; an optimization of, not a replacement for, the dispatch loop.

## Going deeper

- **Robert Nystrom, *Crafting Interpreters*, Part III ("A Bytecode Virtual Machine"), especially ch. 14 "Chunks of Bytecode," ch. 15 "A Virtual Machine," ch. 17 "Compiling Expressions," ch. 22 "Local Variables," and ch. 23 "Jumping Back and Forth"** — the canonical walkthrough of exactly this lesson's build, in C, with the disassembler-first discipline this lesson borrows. Free online at craftinginterpreters.com.
- **CPython's own tooling:** the `dis` module documentation, plus the CPython source's `Python/ceval.c` — a production stack-machine dispatch loop you can read this afternoon. The CPython Developer's Guide has a readable internals section on the compiler and code objects.
- **Roberto Ierusalimschy, Luiz Henrique de Figueiredo, Waldemar Celes, "The Implementation of Lua 5.0"** — the classic short paper explaining, among other things, why Lua moved from a stack machine to a register machine.
- **The V8 blog's Ignition material** (e.g., "Ignition: an interpreter for V8" and the Ignition design docs linked from v8.dev) — how these exact ideas appear as the bottom tier of a production JavaScript engine; direct setup for Lesson 7.
- **Tim Lindholm et al., *The Java Virtual Machine Specification*** — chapter 4 (the `class` file format, constant pool) and chapter 6 (the instruction set) show a fully specified industrial stack machine; skim, don't read.
- **SICP ch. 5** (not ch. 4, which you met last lesson) — Abelson & Sussman go one level further and build a register machine plus a compiler targeting it; the natural sequel once tinyvm works.

## Check yourself

1. Name the three per-node costs a tree-walking interpreter pays on every visit, and state which of them the bytecode VM eliminates entirely versus merely makes cheaper.
2. Your compiler is a tree-walk and your Lesson 4 evaluator is a tree-walk. What is the one-sentence difference between them, and why does that difference move work from every-execution to once?
3. What are the two stack-effect invariants for expressions and statements, and what bug does violating the statement invariant typically cause?
4. Why does compiling an `if/else` require backpatching? Walk through the order of emits and patches.
5. Your VM runs `5 - 3` and prints `-2`. Everything else passes. What's the bug, and why did addition and multiplication tests fail to catch it?

<details><summary>Answers</summary>

1. (a) Pointer dereferences to scattered heap nodes (cache-hostile), (b) runtime type dispatch on the node kind, (c) a host-language function call per node. The VM *eliminates* (b) and (c) for program structure — node kinds and traversal order are frozen into the instruction stream at compile time. It *replaces* (a) with sequential reads of a contiguous code array (cheap, cache-friendly). Per-instruction dispatch still exists (the switch on opcodes), but it's one cheap operation instead of a polymorphic visit — that residual dispatch cost is what JITs later remove.
2. The evaluator computes each node's value now; the compiler emits the instructions that will compute it later. Because the emitted instructions fully encode traversal order, precedence, scope slots, and branch structure, those facts are derived once at compile time and never re-derived, no matter how many times (or iterations) the code runs.
3. Every expression leaves net +1 value on the stack; every statement leaves net 0. Violating the statement invariant (classically: forgetting `OP_POP` after an expression statement, or not popping block locals at scope exit) leaks values onto the stack, which silently shifts local slot positions or grows the stack per loop iteration — corrupting variable reads far from the actual bug.
4. When the compiler emits `OP_JUMP_IF_FALSE` after the condition, the then-branch hasn't been compiled yet, so the jump distance is unknown. So: emit the jump with a placeholder and record its position; compile the then-branch; emit an unconditional `OP_JUMP` (also placeholder) to skip the else; patch the first jump to land here; compile the else-branch; patch the second jump to land after it.
5. The operand pop order is reversed: the VM is computing `3 - 5` because the right operand was pushed last and popped first, and the code subtracts them in pop order. Addition and multiplication are commutative, so they produce correct results even with swapped operands — which is why non-commutative operators (`-`, `/`, `<`) must be in your earliest tests.

</details>

## TL;DR

- The tree-walker re-derives static facts (node types, traversal order, scope lookups) on every execution; bytecode compilation derives them once and freezes the answers into a flat instruction list.
- **Bytecode** = linear array of one-byte opcodes + operands; literals live in a per-chunk **constant pool**; the compiled unit is a **chunk**.
- The **compiler** is structurally your Lesson 4 evaluator with "compute" replaced by "emit"; post-order emission of an expression tree yields stack-machine (RPN) order automatically.
- The **VM** is a fetch-decode-execute loop over an `ip`, a value stack, and a switch — a software CPU. Locals live at fixed stack slots (array index, not hash lookup); control flow is jumps, wired up via **backpatching**.
- Invariants: expressions net +1 on the stack, statements net 0. Most VM bugs are pop-order or jump-offset off-by-ones; build the **disassembler and trace mode before** debugging anything.
- The speedup comes from four mechanisms: cache-friendly locality, cheaper dispatch, precomputed structure, and no host-call-stack abuse — expect an integer multiple over your own tree-walker, and measure it yourself rather than trusting anyone's number.
- Bytecode is still interpretation: dispatch overhead per instruction remains, and that residual is exactly what JIT tiers (Lesson 6) exist to remove.
- This architecture *is* CPython, the JVM, Lua, and V8's Ignition tier — stack vs. register machine is the main axis on which they differ.
- Prove the rung: build tinyvm, differential-test it against your tree-walker, commit the disassembly of iterative Fibonacci, and record your measured ratio with an explanation.
