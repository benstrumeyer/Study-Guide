# JIT Tiers and On-Stack Replacement
> Engines run your code slow first, watch it, then gamble: they compile hot functions with type assumptions baked in, and can swap optimized code in mid-loop without stopping the world.

**Tier:** 6/10 - JIT Literate | **Lesson handle:** `jit-tiers-and-osr`

## Intuition

Think of a commuter deciding how to get to a new office.

Day one, they walk. Walking needs zero preparation — you just go. It's slow, but if this turns out to be a one-time trip, walking was the right call: any other option would have cost more in setup than it saved in travel.

By week two, they've made the trip forty times. Now it's worth buying a bike. The bike costs money and assembly time up front, but the per-trip cost drops.

By month three, they know the route cold: same roads, same time of day, no surprises in months. Now it's worth buying a car and memorizing the one specific route — not learning to drive everywhere, just optimizing *this exact commute* under the assumption that conditions stay as observed. If the bridge on that route closes one morning, the specialized plan is worthless and they fall back to the bike or their feet — annoyed, but not stranded.

That is tiered JIT compilation, almost exactly:

- **Walking** is the interpreter: zero startup cost, terrible per-operation cost.
- **The bike** is a baseline compiler: modest up-front investment, decent per-operation cost, no assumptions.
- **The car with the memorized route** is the optimizing compiler: expensive to invoke, blazing per-operation cost, and *valid only while the observed conditions hold*.
- **The bridge closing** is a failed speculation, and the fallback is **deoptimization** (the subject of Lesson 9 — here we just need to know the escape hatch exists, because speculation is only safe if you can undo it).

There's one more trick the commuter analogy needs a stretch for. Imagine the commuter is *mid-walk*, halfway to the office, when the car becomes available — and instead of finishing the walk, a helicopter drops the car next to them on the road, they climb in *at that exact point on the route*, and continue. That's **on-stack replacement (OSR)**: swapping from interpreted code to optimized code in the middle of an executing function — typically in the middle of a hot loop — without waiting for the function to return and be called again.

## What's actually happening

### The core economics: compile time is a loan against execution time

Everything in this lesson falls out of one budget equation, stated qualitatively:

> total cost = (time spent compiling) + (time spent executing the code you produced)

An interpreter minimizes the first term (zero) and maximizes the second. An aggressive optimizing compiler does the reverse. Neither extreme wins in general, because real programs are wildly skewed: a small fraction of the code accounts for the overwhelming majority of execution time (the classic "hot spot" observation that gave Sun's HotSpot JVM its name). Compiling *everything* aggressively wastes compile time on code that runs once; interpreting *everything* wastes execution time on the loop that runs a billion times.

The tiered design is the industry's answer: **spend compilation effort in proportion to observed execution frequency.** Every serious managed runtime converged on some version of it — the JVM (interpreter → C1 → C2 in HotSpot's classic configuration), JavaScript engines (V8's four tiers, which Lesson 7 tours in detail; SpiderMonkey and JavaScriptCore have analogous ladders), and .NET's tiered compilation. The tier counts and names differ; the shape is the same:

| Tier | Starts executing | Code quality | Assumptions about types | Typical role |
|---|---|---|---|---|
| Interpreter | Immediately | Worst | None | Run everything once; collect profile data |
| Baseline JIT | After a little warmth | Modest | None or minimal | Cheaply remove dispatch overhead for warm code |
| Optimizing JIT | After sustained heat | Best | Speculative, guarded | Make the hot 1% genuinely fast |

**A tradeoff table, not a diagram, because this is a tradeoff:** each row trades startup latency for steady-state speed, and the runtime moves code down the table only when profiling proves it's worth it.

### Hotness: how the engine decides to tier up

The engine doesn't know in advance what's hot. It measures. The near-universal mechanism is **counters**, in two flavors:

1. **Invocation counters** — incremented each time a function is called. A function called thousands of times is worth compiling: the *next* thousands of calls will use the better code.
2. **Back-edge counters** — incremented each time a loop branches backward to its own header. This is the crucial second signal, because a function called *once* that contains a loop iterating a million times is just as hot as a function called a million times — but an invocation counter alone would never notice it.

When a counter crosses a threshold, the function (or loop) is queued for compilation at the next tier. Real engines tune these thresholds empirically and often compile **concurrently on background threads**, so the interpreter keeps making progress while the optimizer works — the tier-up appears asynchronously.

A design subtlety worth internalizing: the threshold is a *bet sizing* decision. Set it too low and you compile lukewarm code, paying compile time (and memory — compiled code is much larger than bytecode) for functions that were about to go cold. Set it too high and you leave the hot loop crawling in the interpreter for too long. There is no universally right number, which is one reason engines have *multiple* tiers: a cheap baseline tier can afford a low threshold, while the expensive optimizer waits for stronger evidence.

### Type feedback: the interpreter as a profiler

Here is the deep idea that separates JavaScript-style JITs from classic static compilers: **in a dynamic language, the interpreter's most valuable output is not the computation's result — it's the record of what it observed.**

Consider `a + b` in JavaScript (or in the tiny language you've been building since Lesson 2). Statically, the compiler knows almost nothing: `+` might be number addition, string concatenation, or (in JS) a chain of coercions through `valueOf`/`toString`. A compiler forced to handle all cases emits a slow, branchy blob for every single `+`.

But *dynamically*, most individual call sites are boring. A given `+` in a given function almost always sees the same types on every execution — numbers here, strings there. So while the interpreter (or baseline tier) executes, it records, per site: "this add saw number+number, 4,000 times, and nothing else." These per-site records are **type feedback**. (In V8 they live in a per-function *feedback vector*; the inline-cache machinery that populates it is Lesson 8's whole subject — for now, treat it as "the interpreter writes down what types it saw, per operation.")

When the optimizing tier compiles the function, it reads the feedback and makes a **speculation**: *assume* this add is number+number. It then emits roughly:

```
;; conceptually — the guarded fast path
check a is a number   → if not, BAIL OUT
check b is a number   → if not, BAIL OUT
raw machine add
```

The two checks are **guards**. Everything downstream of a guard is compiled as if the guarded fact were a static truth — which unlocks the entire classic optimization arsenal: the values can live untagged in machine registers, the add is one instruction, redundant checks get eliminated, the whole thing can be constant-folded or hoisted or inlined into a caller. Speculation is what lets a compiler for a dynamic language generate code that looks like it came from a static one.

And the bail-out path? If a guard fails — this add suddenly sees a string — the optimized code cannot continue, because everything after the guard assumed numbers. The engine **deoptimizes**: it reconstructs the interpreter's state (which variables held which values, which bytecode offset execution had reached) from a mapping the compiler recorded at each guard, and resumes in the interpreter as if the optimized code had never existed. The optimized code may then be thrown away and the feedback updated, so a future recompile speculates less aggressively. Lesson 9 lives entirely in this failure path; here the load-bearing point is:

**Speculation is only legal because deoptimization exists.** The guard + bail-out pair is what makes an *unsound-looking* assumption sound. The optimized code isn't "correct code for all inputs" — it's "correct code for the inputs we bet on, plus a proof-preserving exit for everything else."

```mermaid
stateDiagram-v2
    [*] --> Interpreted: first execution
    Interpreted --> Interpreted: run + count + record type feedback
    Interpreted --> Baseline: invocation counter hot
    Baseline --> Baseline: run + keep counting + feedback
    Baseline --> Optimized: sustained heat, feedback stable
    Interpreted --> Optimized: hot loop via OSR
    Optimized --> Interpreted: guard fails → deoptimize
    Optimized --> [*]: stays valid while assumptions hold
```

**A function climbs tiers as evidence accumulates, and falls all the way back down the moment a speculation is contradicted.**

> **Common misconception:** "The JIT compiles my code to machine code once, and from then on it just runs fast." No — tier-up is *per function* (even per loop), driven by runtime counters; a program's functions are simultaneously spread across every tier; optimized code carries live assumptions and can be invalidated at any moment; and after deoptimization the same function may be re-profiled and re-compiled with different assumptions. Compilation in a JIT is a continuous, revisable process, not a phase.

### On-stack replacement: tiering up a function that never returns

Counters plus background compilation handle the common case cleanly: function gets hot, compiler produces optimized code, and the *next call* to the function enters through the optimized version. Swapping at a call boundary is easy because a fresh call builds a fresh stack frame — the new code just lays out its own frame its own way.

But consider the case the invocation-counter world can't handle:

```js
function main() {
  let total = 0;
  for (let i = 0; i < 100_000_000; i++) {
    total += compute(i);
  }
  return total;
}
```

`main` is called **once**. If the engine can only switch tiers at call entry, `main` runs its entire hundred-million-iteration loop in the interpreter, because there is never a "next call" to enter optimized code through. The hottest code in the program would be permanently stuck in the slowest tier. (Note the loop *body* isn't the problem — if `compute` is a separate function it gets hot by invocation count and tiers up normally. The problem is the looping frame itself: the dispatch overhead, the counter arithmetic, everything in `main`'s own bytecode.)

**On-stack replacement** is the fix: replace the code a stack frame is executing *while that frame is live*. Mechanically, when a back-edge counter in an interpreted loop crosses the OSR threshold:

1. The engine compiles an optimized version of the function with a special **OSR entry point** — an entry that corresponds not to the top of the function but to the loop header mid-function.
2. At a **safe point** (the loop's back edge — a place where the interpreter's state is well-defined and enumerable), the engine captures the interpreter frame's complete state: the values of every live local and temporary, and the current bytecode position.
3. It builds the optimized frame: each interpreter-level value is moved to wherever the optimized code expects it — a specific machine register, a specific stack slot, possibly untagged into a raw machine integer if the optimized code speculated on its type.
4. Execution jumps to the OSR entry. The loop *continues from iteration N* in optimized code. Nothing restarts; `total` and `i` carry their current values across the swap.

```mermaid
sequenceDiagram
    participant I as Interpreter (running main's loop)
    participant P as Profiler / counters
    participant C as Optimizing compiler
    participant O as Optimized code

    I->>P: back edge taken (each iteration)
    P->>P: loop counter++
    P->>C: threshold crossed — compile main, OSR entry at loop header
    Note over I,C: interpreter keeps iterating while compiler works
    C-->>P: optimized code ready
    I->>I: reach back edge (a safe point)
    I->>O: capture frame state (i, total, bytecode offset)<br/>map values into registers/slots → jump to OSR entry
    O->>O: loop continues from iteration N, now optimized
    Note over O: guard failure later would reverse this map<br/>(OSR-out / deoptimization)
```

**OSR is a live frame transplant: interpreter state is captured at a safe point and re-materialized in the optimized code's layout, mid-loop.**

Two things make OSR genuinely hard for engine implementers (and worth knowing about even as a user):

- **The state mapping must be exact.** The compiler has to know, for the OSR entry, precisely which interpreter values map to which machine locations — including values the optimizer would normally have eliminated. This constrains optimization around the entry point; OSR-compiled code is sometimes slightly worse than regular-entry compiled code for this reason, and engines may later replace it with a clean full compile.
- **It runs in both directions.** Tiering *up* mid-frame is often called OSR-in; deoptimization is the mirror image — **OSR-out** — where an *optimized* frame's state (registers, untagged values, values reconstructed from eliminated computations) is mapped *back* into an interpreter frame at a guard failure. Same machinery, opposite direction, and the mapping metadata the compiler records at every guard is exactly what makes it possible.

### Where the tiny interpreter meets all this

You've built the real substrate for this lesson already: Lesson 5's bytecode VM *is* Tier 0. Its dispatch loop is precisely where a production engine hangs its profiling hooks:

- The **call opcode** is where an invocation counter lives.
- The **backward-jump opcode** is where a back-edge counter lives — the loop instruction literally tells you a loop iterated.
- Each **operator opcode** (`ADD`, `LESS`, ...) is where type feedback gets recorded: before executing, note the operand types you saw.

We won't build a machine-code backend (that's an engine-sized project), but we can build the *decision layer* honestly — counters, thresholds, feedback, a specialized guarded fast path, and a real mid-loop tier-up — in the artifact below. The mechanism you'll implement, replacing a generic instruction with a type-specialized one based on observed feedback, is a real technique: interpreter **quickening**, the humblest member of the same family that ends in TurboFan.

## The workflow (copy this)

This is the reasoning procedure for thinking about any tiered runtime — reading engine blog posts, debugging warmup behavior, or designing your own tiering (as you will in the artifact):

1. **Identify the tiers and their entry costs.** For the runtime in front of you: how many tiers, what does each cost to enter (compile time, memory), and what does each cost per operation? If you can't name the tiers, you can't reason about warmup.
2. **Find the counters.** What events promote code? Invocation counts, back-edge counts, both? Roughly where are the thresholds (qualitatively: "a few calls" vs "sustained heat")? This tells you how much execution happens at each tier before promotion.
3. **Find the feedback.** What does the lower tier record that the upper tier consumes? Per-site type observations, call-target observations, branch bias? Speculation quality is bounded by feedback quality — code compiled from thin or polluted feedback speculates badly.
4. **Enumerate the speculations and their guards.** For a given hot function: what is the optimized code *assuming*, and where are the checks? Every guard is a potential trapdoor back to the interpreter.
5. **Check the OSR story.** Can this runtime tier up a long-running loop mid-frame, or only at call boundaries? (This matters practically: it's why a `main`-with-one-big-loop can still get fast.)
6. **Trace the failure path.** When a guard fails, what happens — deopt to which tier, is the optimized code discarded, does the feedback update, can the function re-optimize? A runtime's behavior under *changing* type patterns is determined entirely by this path.
7. **Only then reason about performance.** Warmup complaints are usually a tier-threshold story; "it was fast then got slow" is usually a deopt story; "it's fast in the benchmark but not in production" is usually a feedback-pollution story (Lesson 10 will weaponize this).

## Produce the artifact

**Goal:** extend your Lesson 5 bytecode VM into a two-tier runtime with profiling, speculative specialization, guards with fall-back, and mid-loop tier-up — then produce a trace log proving each mechanism fired.

Work in your interpreter repo. The steps assume the Lesson 5 shape (a `Chunk` of bytecode, a dispatch loop, a value representation that distinguishes numbers from strings), but adapt freely.

**Step 1 — Add the counters.**
- Give each function (or the top-level chunk) an `invocationCount`, incremented in your call logic.
- Give each backward jump a per-site `backEdgeCount`. Key it by the jump instruction's offset in the chunk — you already know an instruction is a back edge when its jump target is less than its own offset.
- Verify: run a program with a loop; print both counters at exit; confirm the back-edge counter equals the iteration count.

**Step 2 — Record type feedback at ADD sites.**
- Create a feedback table keyed by instruction offset. On every `ADD`, before executing, record the observed operand-type pair: `number+number`, `string+string`, or `other`.
- Represent each site's state as: `uninitialized` → (first observation) → that single kind → (conflicting observation) → `polymorphic`. This tiny lattice is the honest heart of type feedback.
- Verify: a numeric loop leaves its `ADD` site in state `number+number`; a program that adds numbers *and* strings at the same site leaves it `polymorphic`.

**Step 3 — Implement the "optimized tier" as quickening with a guard.**
- Add a new opcode `ADD_NUM`: pops two values, **guards** that both are numbers, and if so does the raw numeric add with no type dispatch (skip whatever generic type-branching your `ADD` does).
- If the guard fails: this is your deopt. Rewrite the instruction back to generic `ADD`, mark the site's feedback `polymorphic` (so it is never re-quickened), log `DEOPT @<offset>: expected number+number, got <kinds>`, and re-execute the instruction as generic `ADD` — the program must produce the identical result it would have without any of this machinery.
- Verify correctness first: your full Lesson 5 test suite must pass with tiering enabled. Semantics-preservation is non-negotiable; a JIT that changes program output is just a bug generator.

**Step 4 — Wire tier-up to hotness (the OSR moment).**
- When a back-edge counter crosses a threshold you choose (make it a constant, e.g. `TIER_UP_THRESHOLD`), scan the loop's body (the offsets between jump target and the back edge) and rewrite every `ADD` whose feedback is monomorphic `number+number` into `ADD_NUM`. Log `TIER-UP @loop <offset> on iteration <n>: quickened <k> sites`.
- Notice what you just did: you changed the code a *live, mid-loop* frame is executing, and iteration N+1 runs the new instructions with all locals intact. Because your "tiers" share the interpreter's frame layout, the hard part of real OSR — the state mapping between different frame layouts — is trivially the identity map here. Write a short comment in the code stating exactly that, and what a machine-code tier would additionally need (the explicit value-location mapping from section above). Naming the simplification is part of the artifact.
- Verify: run a long numeric loop and confirm the log shows tier-up at the threshold iteration, and that all iterations before and after produce the same running total as the untiered VM.

**Step 5 — The proving trace.** Write one test program that exercises the full lifecycle, e.g.: a loop that adds numbers for many iterations (heats up, tiers up), then — via a value read from input or a phase flag — the same add site suddenly receives a string (guard fails, deopt, permanent fallback), then keeps running correctly. Capture the run's log.

**Definition of done — the artifact is the trace.** Your log must show, in order, with offsets and iteration numbers: (1) feedback transitioning `uninitialized → number+number` at a named site; (2) `TIER-UP` at the threshold back-edge count; (3) iterations executing `ADD_NUM`; (4) `DEOPT` at the site with the observed kinds; (5) continued correct execution on the generic path; and (6) byte-identical program output versus the VM with tiering disabled. Commit the VM changes, the test program, and the captured trace.

Stretch (optional): add a second threshold below the first where `ADD` merely *starts recording* feedback instead of recording from the first execution — you've now built a three-tier system and will feel, concretely, why engines stage their profiling too (profiling itself costs something on every operation).

## Pitfalls

- **Treating tier-up as free.** Compilation costs time and memory, and profiling costs a counter bump on every call and back edge. Engines are stingy with tiers because every promotion is a bet that future executions repay the cost. If you find yourself thinking "why not just optimize everything immediately?", re-read the budget equation — that design exists, it's called AOT, and it pays a different set of costs (Lesson 10).
- **Forgetting that speculation must be *reversible*.** The classic homebrew mistake (and the classic reading-comprehension mistake about real engines): emitting a fast path without a correct, state-preserving exit. A guard that fails must land the program in a state indistinguishable from never having optimized. In your artifact, that's why the failed `ADD_NUM` re-executes as generic `ADD` — swallowing or fudging the operation would corrupt the program.
- **Thinking OSR only goes one way.** People learn OSR as "tier up mid-loop" and then can't place deoptimization — but deopt *is* OSR downward, using the same frame-state mapping machinery. Holding them as one mechanism with two directions makes Lesson 9 almost obvious.
- **Assuming invocation counts are enough.** Any hotness design without back-edge counting silently dooms called-once functions with big loops. If your mental model of an engine doesn't include loop counters, you'll misdiagnose exactly the programs where performance matters most.
- **Benchmarking during warmup and calling it steady state.** A tiered runtime's first N executions of anything are, by design, unrepresentative of executions N+1 onward — they're running in lower tiers and paying profiling and compilation costs. Timing a fresh process for a few milliseconds measures the tiering policy, not your code. (This is one of the specific ways microbenchmarks lie; Lesson 10 makes a full inventory.)
- **Re-optimizing forever on unstable feedback.** If a site's types genuinely alternate, naive tiering oscillates: optimize → deopt → re-profile → optimize → deopt. Real engines detect repeated deopts at the same site and give up (staying generic), which is exactly what your artifact's "polymorphic sites are never re-quickened" rule implements in miniature.

## Terms used

- **Tiered compilation** — running the same code through a ladder of execution engines (interpreter → baseline → optimizing), promoting code as evidence of hotness accumulates.
- **Hotness** — how frequently a piece of code executes, as measured by runtime counters; the promotion signal.
- **Invocation counter** — per-function counter of calls; promotes frequently-called functions.
- **Back-edge counter** — per-loop counter of backward jumps; promotes long-running loops, including in called-once functions.
- **Baseline compiler** — a cheap JIT tier producing unoptimized machine code quickly, mainly to eliminate interpreter dispatch overhead.
- **Type feedback** — per-site records of observed operand types (and call targets), gathered by lower tiers, consumed by the optimizer to choose speculations.
- **Speculative optimization** — compiling under assumptions taken from feedback rather than proven statically, protected by guards.
- **Guard** — a cheap runtime check that a speculated fact still holds; failure triggers deoptimization.
- **Deoptimization (bail-out)** — abandoning optimized code at a guard failure and reconstructing equivalent interpreter state to continue correctly.
- **On-stack replacement (OSR)** — swapping the code a *live* stack frame executes, by mapping frame state between the two tiers' layouts; upward at hot loop headers (OSR-in), downward at guard failures (OSR-out).
- **Safe point** — a program position where the runtime can fully enumerate a frame's state, making a tier transition possible.
- **Quickening** — rewriting a bytecode instruction into a specialized variant based on observed behavior; the interpreter-level ancestor of JIT specialization.
- **Warmup** — the initial execution period before hot code reaches its final tier, during which performance is unrepresentative of steady state.

## Going deeper

- **Robert Nystrom, *Crafting Interpreters*** — Part III's clox VM is the substrate this lesson's artifact extends; Nystrom's closing chapter discusses where a real JIT would bolt on. (The book deliberately stops before JIT — this lesson is that next step in miniature.)
- **The V8 blog (v8.dev)** — the primary source for how a production engine does everything here; the posts introducing Ignition, Sparkplug, and Maglev each explain *why that tier earns its place*, which is the tiering budget argument from this lesson made concrete. Lesson 7 tours it.
- **Urs Hölzle, Craig Chambers, David Ungar — the SELF papers** (e.g., "Optimizing Dynamically-Typed Object-Oriented Languages With Polymorphic Inline Caches," ECOOP 1991, and Hölzle's thesis work on adaptive optimization and deoptimization) — the research lineage where type feedback, speculative optimization, and deoptimization were worked out; V8 and the JVM are direct descendants.
- **HotSpot JVM documentation and talks on tiered compilation** — the JVM's interpreter/C1/C2 ladder with invocation and back-edge counters is the longest-lived production implementation of this lesson's ideas, and its terminology ("on-stack replacement" included) is the field's lingua franca.
- **SICP, Chapter 4** — no JIT there, but the metacircular evaluator you met in Lesson 4 is the cleanest statement of what the *semantics* are that every tier must preserve; a JIT is only correct relative to that reference.

## Check yourself

1. Why do engines need back-edge counters in addition to invocation counters? Give the specific program shape that invocation counters alone mishandle.
2. What is type feedback, which tier produces it, and why is the optimizing compiler's output quality bounded by it?
3. Explain why speculative optimization would be *unsound* without deoptimization, and what a guard contributes to making it sound.
4. Walk through what happens, step by step, when a back-edge counter crosses the OSR threshold in an interpreted loop — including what state must be mapped and to where.
5. In your artifact, what plays the role of (a) the optimizing tier, (b) a guard, (c) deoptimization, and (d) which hard part of real OSR did your design get "for free," and why?

<details><summary>Answers</summary>

1. Invocation counters only measure calls, so a function called once containing a very long loop never looks hot to them — yet it may dominate the program's runtime. Back-edge counters count loop iterations directly, catching exactly this shape (the `main`-with-one-big-loop program). Without them, the hottest code could be stuck in the interpreter forever, since there's no "next call" at which to enter optimized code.
2. Type feedback is the per-site record of observed operand types (and call targets) that the interpreter and baseline tiers write down as they execute — e.g., "this add saw number+number every time." The optimizing compiler reads it to choose speculations. If feedback is thin (site barely executed) or polluted (site saw mixed types), the compiler must speculate weakly or not at all, so the optimized code is generic and slow: speculation quality can't exceed observation quality.
3. Speculative code is compiled as if an observed fact (e.g., "operands are numbers") were a universal truth; on any input violating it, the downstream code is simply wrong — it would misinterpret raw bits. Deoptimization provides the exit: the guard checks the fact at runtime, and on failure the engine reconstructs exact interpreter state and continues generically, so the program's observable behavior is identical to never having optimized. Guard + reconstructable exit converts an unsound assumption into a sound, conditional fast path.
4. The engine compiles an optimized version of the function with a special OSR entry corresponding to the loop header (often on a background thread while the interpreter keeps iterating). At the next back edge — a safe point where frame state is fully enumerable — it captures the interpreter frame: every live local/temporary and the bytecode offset. Each value is mapped into the location the optimized code expects (register, stack slot, possibly untagged per its speculated type), the optimized frame replaces the interpreter frame, and execution jumps to the OSR entry, continuing the loop from the current iteration with all values intact.
5. (a) The quickened `ADD_NUM` opcode is the optimized tier; (b) its number-check before the raw add is the guard; (c) on guard failure, rewriting back to generic `ADD`, marking the site polymorphic, and re-executing generically is deoptimization; (d) the frame-state mapping came for free — both "tiers" run on the same interpreter frame layout, so the OSR state map is the identity, whereas a machine-code tier must explicitly map every live value between the interpreter's layout and registers/slots (and reverse the map at deopt).

</details>

## TL;DR

- Tiering exists because compile time is a loan repaid by future executions: interpret everything, compile only what proves hot, optimize only what stays hot.
- Hotness is measured by invocation counters (calls) *and* back-edge counters (loop iterations); the second exists because a called-once function with a huge loop is hot too.
- In dynamic languages the lower tiers double as profilers: per-site **type feedback** records what types each operation actually saw.
- The optimizing tier **speculates** on that feedback — assumes the observed types, guards the assumption, and compiles everything downstream as if it were static truth.
- Speculation is only sound because **deoptimization** exists: a failed guard reconstructs exact interpreter state and continues generically, preserving semantics.
- **OSR** swaps the code of a *live* frame at a safe point by mapping frame state between tier layouts — upward at hot loop headers (so big loops needn't wait for a next call), downward at guard failures (deopt is OSR-out).
- Practical consequences: warmup is real (early executions measure the tiering policy, not your code), and unstable types cause optimize/deopt churn until the engine gives up and stays generic.
- Your artifact is the whole story in miniature: counters on calls and back edges, feedback at ADD sites, a guarded `ADD_NUM` fast path, mid-loop quickening as OSR-in, and rewrite-back-to-generic as deopt — proven by a trace log and identical output to the untiered VM.
