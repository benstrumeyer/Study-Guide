# The V8 Pipeline: Ignition to TurboFan
> V8 runs your JavaScript through up to four execution tiers — Ignition, Sparkplug, Maglev, TurboFan — each trading more compile time for faster code, and each earning its place in the gearbox.

**Tier:** 7/10 - V8 Navigator | **Lesson handle:** `v8-pipeline`

## Intuition

Think of a car's gearbox. First gear gets you moving instantly from a standstill — huge torque, terrible top speed. Fourth gear is useless at a stoplight but unbeatable on the highway. Nobody asks "which gear is best?" because the question is malformed: the best gear depends on how fast you're already going.

V8 is a four-speed gearbox for JavaScript functions. When a function first runs, V8 doesn't know anything about it — how often it'll be called, what types flow through it, whether it's a one-shot config parser or the inner loop of a physics engine. So it starts in first gear: **Ignition**, the bytecode interpreter, which can start executing almost immediately. If the function keeps running, V8 shifts up: **Sparkplug** (cheap baseline machine code), then **Maglev** (fast mid-tier optimizing compiler), then **TurboFan** (the heavyweight optimizer that produces the fastest code but takes the longest to produce it).

The crucial insight from the previous lesson still governs everything: *tiering is a bet on the future paid for with observations of the past.* What's new in this lesson is seeing how a production engine — the one inside Chrome, Node.js, Deno, and Electron — actually arranges those bets, and why it needs four gears instead of the two (interpreter + optimizer) that older designs used.

One more framing before the mechanics. Most real-world JavaScript — page loads, CLI startup, serverless cold starts — is *cold code*: run once or a handful of times, then never again. For cold code, any time spent compiling is pure waste. Only a small fraction of functions ever get hot enough to matter for throughput. The four-tier design exists because those two populations of code want opposite things, and a smooth ramp between them beats any single compromise.

## What's actually happening

### The pipeline at a glance

Every JavaScript function V8 executes takes some prefix of this journey:

```mermaid
flowchart TD
    SRC["Source text"] --> PARSE["Parser → AST"]
    PARSE --> IGN["Ignition\nbytecode interpreter\n(tier 1: starts instantly)"]
    IGN -->|"warm: called repeatedly"| SP["Sparkplug\nbaseline compiler\n(tier 2: cheap machine code)"]
    SP -->|"hotter + stable feedback"| MG["Maglev\nmid-tier optimizing JIT\n(tier 3: good code, fast to produce)"]
    MG -->|"very hot"| TF["TurboFan\ntop-tier optimizing JIT\n(tier 4: best code, expensive)"]
    IGN -.->|"feedback vectors\n(type observations)"| MG
    IGN -.->|"feedback vectors"| TF
    MG -->|"deopt: speculation failed"| IGN
    TF -->|"deopt: speculation failed"| IGN
```

**Every function starts in Ignition and only climbs as high as its hotness justifies; failed speculation drops it back to the interpreter.**

Three structural facts to hold onto:

1. **Bytecode is the source of truth.** Ignition's bytecode is not a throwaway artifact — it is the canonical representation of the function for the rest of its life. Sparkplug compiles *from the bytecode*, Maglev and TurboFan build their intermediate representations *from the bytecode plus feedback*, and when optimized code deoptimizes, execution resumes *in the bytecode*. The AST is discarded after bytecode generation; the bytecode stays.
2. **Feedback flows upward.** The lower tiers (Ignition, and Sparkplug via the same mechanism) record what they observe — which types hit each operation, which object shapes appear at each property access — into per-function *feedback vectors*. The optimizing tiers read those vectors to decide what to speculate on. No feedback, no speculation, no optimization worth the name.
3. **Deoptimization flows downward.** When Maglev or TurboFan code discovers its assumptions were wrong, execution bails out to Ignition at the equivalent bytecode position. The interpreter is the safety net under every high-wire act above it. (Lesson 9 dissects deopt; here we just need the arrow.)

### Tier 1 — Ignition: the register-machine interpreter

Ignition is V8's bytecode interpreter, and it's the tier your Lesson 5 VM most resembles — with one architectural difference worth knowing: where your VM was a *stack machine* (operands pushed and popped from an operand stack), Ignition is a *register machine*. Its bytecodes name explicit registers — slots in the function's frame — plus a special *accumulator* register that most instructions implicitly read from or write to. `Add r1` means "add register r1 to the accumulator, leave the result in the accumulator." This keeps bytecodes compact (many operands are implicit) while avoiding some of the push/pop traffic of a pure stack design.

Why does V8 interpret at all, when it's had the ability to compile everything to machine code since day one? (Early V8 actually did exactly that — a baseline compiler called Full-codegen compiled every function to machine code on first call.) Three reasons, and they're the same ones that motivated the industry-wide shift to interpreters as tier one:

- **Memory.** Bytecode is far more compact than machine code for the same function. Multiply by tens of thousands of functions on a big web page and machine-code-for-everything becomes a serious memory cost — especially painful on mobile devices, which is precisely the context V8's team cited when they introduced Ignition.
- **Startup.** Generating bytecode is much cheaper than generating machine code. For code that runs once, the interpreter wins outright.
- **A stable deopt target.** Optimized code needs somewhere well-defined to land when speculation fails. Bytecode, with its explicit registers and clear per-instruction state, is a much cleaner bailout target than another compiler's machine code.

While Ignition runs, it feeds the feedback vector: every property load, call site, and arithmetic op has a slot recording what it has seen. This is the raw material for everything above.

### Tier 2 — Sparkplug: the "cheat" baseline compiler

Sparkplug (shipped in 2021) is a non-optimizing compiler, and its design is a beautiful lesson in engineering restraint. It performs no optimization, builds **no intermediate representation at all**, and doesn't even re-examine the AST. It walks the bytecode in a single linear pass and emits, for each bytecode, a corresponding blob of machine code — often just a call into the same built-in routine the interpreter would have dispatched to.

So what does it actually buy, if the generated code mostly does what the interpreter does? It deletes the *interpreter overhead*: the fetch-decode-dispatch loop you built in Lesson 5. The work per operation is similar; the ceremony around each operation is gone. That's a solid constant-factor win for near-zero compile cost.

The second clever trick: Sparkplug **maintains a stack frame layout compatible with Ignition's**. It keeps the interpreter's register file in the same place in the frame. Consequence: switching a function between Ignition and Sparkplug mid-execution is nearly trivial — the frame doesn't need to be rebuilt or remapped. Cheap tier transitions mean V8 can afford to be aggressive about when it shifts into second gear.

Sparkplug code still writes to the same feedback vectors, so profiling continues while running faster.

### Tier 3 — Maglev: the mid-tier optimizer

For years V8 ran with a gap in the gearbox: functions went from baseline code straight to TurboFan. The problem is that TurboFan is *slow to compile* — thorough optimization takes real time — so there was a painful window where a function was clearly hot, feedback was ready, but you either paid TurboFan's full compile cost early (wasted if the function cools off, and slow to arrive regardless) or lingered in baseline code. Maglev (shipped in 2023) fills that gap.

Maglev is a genuine optimizing compiler — unlike Sparkplug, it builds a real SSA-based intermediate representation over a control-flow graph, and it **uses the feedback vectors to speculate**: if the feedback says a property access has only ever seen one object shape, Maglev emits a fast shape-checked access rather than a generic lookup. It does the highest-value optimizations — feedback-driven type specialization, redundancy elimination, decent register allocation — while deliberately skipping the expensive deep analyses TurboFan performs. The design goal is a compiler roughly in the spirit of an "optimizes well enough, compiles fast" middle gear: code much faster than Sparkplug's, produced far quicker and cheaper than TurboFan's.

Because Maglev speculates, Maglev code can deoptimize. That's the price of admission to the optimizing tiers.

### Tier 4 — TurboFan: the top gear

TurboFan is where V8 spends real compile time to get the best code it can. It builds a rich intermediate representation (historically a "sea of nodes" graph; V8 has more recently been migrating parts of the pipeline to a newer CFG-based IR called Turboshaft — the architectural role is what matters here, not the internal IR fashion), runs many optimization passes, and leans hard on the feedback: aggressive **inlining** of callees into callers (which then unlocks optimizations across the old call boundary), **escape analysis** (proving an object never leaves the function so it can live in registers instead of the heap), **redundancy elimination**, loop optimizations, and careful instruction selection and register allocation per target architecture.

TurboFan's output is the fastest code V8 produces — for hot numeric loops, code competitive with what you'd expect from a statically compiled language, *provided the speculation holds*. Every one of those optimizations is guarded by assumptions harvested from feedback: this add only sees small integers, this load only sees this shape, this call only reaches this function. Violate one at runtime and the code bails to Ignition, exactly as Lesson 6 described in the abstract.

And yes — **on-stack replacement works here too**: a long-running loop can be tiered up mid-execution, with the interpreter frame translated into an optimized frame at a loop back-edge, so a hot loop doesn't have to finish (or be re-entered) to benefit.

### Why four tiers and not two?

This is the real question of the lesson, and the answer is an economics argument, not a technology one. Each adjacent pair of tiers exists because there's a population of functions for which the lower tier is too slow and the higher tier's compile cost doesn't pay for itself:

| Tier | Compile cost | Code speed | Speculates? | Earns its place because... |
|---|---|---|---|---|
| Ignition | ~none (bytecode gen only) | slowest | no (but *records* feedback) | most code runs once; memory-compact; the universal deopt target |
| Sparkplug | tiny (single pass, no IR) | beats interpreter by a constant factor | no | deletes dispatch overhead almost for free; frame-compatible with Ignition so transitions are cheap |
| Maglev | moderate (real IR, fast passes) | much faster than baseline | yes | hot-but-not-scorching code gets optimized code *soon*, instead of waiting for TurboFan or wasting its cost |
| TurboFan | high (deep analysis, many passes) | fastest | yes, aggressively | the small core of truly hot code dominates runtime; here peak speed repays any compile cost |

**Each tier is the profitable choice for a different band of function hotness; remove any one and some band of real-world code gets measurably worse.**

The gearbox metaphor pays off one more time here: the tiers aren't redundant implementations of the same idea, they're points along a smooth cost curve. A browser cares about *all* the bands at once — page load is dominated by cold code (Ignition's territory), interactivity by warm code (Sparkplug/Maglev), and long-running apps and benchmarks by hot code (TurboFan). A two-tier engine forces a single cliff somewhere in that spectrum; four tiers turn the cliff into a ramp.

```mermaid
stateDiagram-v2
    [*] --> Ignition : first call\n(bytecode generated)
    Ignition --> Sparkplug : warm\n(cheap tier-up, frames compatible)
    Sparkplug --> Maglev : hot + feedback stable\n(speculative optimization begins)
    Maglev --> TurboFan : very hot\n(worth deep optimization)
    Maglev --> Ignition : deopt\n(assumption violated)
    TurboFan --> Ignition : deopt\n(assumption violated)
    Ignition --> Maglev : re-tier after deopt\n(with corrected feedback)
    note right of Ignition : safety net for\nevery tier above
```

**A function's lifecycle: climb the tiers as hotness justifies, fall back to Ignition when speculation fails, climb again with better information.**

> **Common misconception:** "V8 compiles my whole program with TurboFan once it warms up." No — tiering is *per function* (and via OSR, effectively per hot loop), and most functions never leave the bottom tiers. In a typical application, the overwhelming majority of functions execute only in Ignition or Sparkplug forever; TurboFan touches only the small hot core. That's not a failure of the engine — it's the design working as intended, because compiling cold code with TurboFan would make the program *slower* end-to-end, not faster.

### What "feedback" concretely is (bridge to Lesson 8)

We've said "feedback vectors" several times, so let's make it one notch more concrete without stealing Lesson 8's material. Every function gets a side table — the feedback vector — with one slot per "interesting" bytecode: property loads and stores, calls, binary operations. When Ignition executes `GetNamedProperty obj, "x"`, it records *the shape of `obj` it saw* in that slot. Next time, if the same shape shows up, there's a cached fast path. When Maglev or TurboFan later compiles the function, it reads the slot: one shape ever seen → emit a single guarded fast access (monomorphic); a few shapes → a small guarded set (polymorphic); many → give up and emit the generic path (megamorphic). Those shapes are V8's *hidden classes*, and those per-site caches are *inline caches* — the entire subject of the next lesson. For now the takeaway is: the tiers are the engine, but feedback is the fuel, and the quality of the fuel (how stable and few the observed types/shapes are) determines how fast the top gears can actually go.

## The workflow (copy this)

When you want to reason about — or observe — how V8 is tiering your code, work through this sequence. Flag names below are current as of recent Node/V8 versions but do drift; run `node --v8-options | grep <name>` to confirm on your install.

1. **Identify the function you care about, and name it.** Anonymous arrows are hard to spot in traces. Give hot functions names before investigating.
2. **Look at its bytecode first.** `node --print-bytecode --print-bytecode-filter=myFunc script.js` shows exactly what Ignition executes. This is the ground truth every higher tier compiles from — and after Lesson 5, you can actually read it.
3. **Watch tier-up decisions.** Run with `--trace-opt` (and optionally `--trace-deopt`, previewing Lesson 9). You'll see lines announcing when functions are queued and compiled for optimization, and by which compiler.
4. **Interrogate a function's current status.** With `node --allow-natives-syntax`, call `%GetOptimizationStatus(fn)` from your script (it returns a bitfield; the interesting question is usually just "interpreted / baseline / optimized, and by which tier"). This is an internal, version-sensitive API — fine for exploration, never for production code.
5. **Isolate tiers when experimenting.** V8 exposes flags to disable tiers (e.g. `--no-opt` to forbid optimizing compilers, and flags to toggle Sparkplug/Maglev — check `--v8-options` for the current spellings). Comparing the same workload with tiers disabled is the honest way to *feel* what each gear contributes.
6. **Force the issue only to learn, not to "optimize."** `%OptimizeFunctionOnNextCall(fn)` (again under `--allow-natives-syntax`) lets you skip the warmup in experiments. Understand that in doing so you've replaced V8's judgment with yours — useful in a lab, meaningless as a performance strategy.
7. **Interpret what you see with the economics table.** If your function never tiers up: is it actually hot? If it tiers up and falls back down repeatedly: your types or shapes are unstable (Lessons 8-9). If it sits happily in Maglev/TurboFan: the engine considers its bet safe.

## Produce the artifact

Your artifact for this rung is an **observed tier-up log for your own code**, with your annotations. You'll watch V8 climb the gearbox in real time.

1. Create `tierup.js`:

```js
function smallLoop(n) {
  let acc = 0;
  for (let i = 0; i < n; i++) acc += i * 3;
  return acc;
}

// Phase 1: call it cold, a handful of times.
for (let i = 0; i < 5; i++) smallLoop(100);

// Phase 2: hammer it.
let total = 0;
for (let i = 0; i < 200000; i++) total += smallLoop(100);
console.log(total);
```

2. Inspect the bytecode: `node --print-bytecode --print-bytecode-filter=smallLoop tierup.js`. Save the output. Annotate at least five bytecodes with what they do, using your Lesson 5 vocabulary (note the register-machine style: `Ldar`, `Star`, the accumulator).
3. Watch the tiering: `node --trace-opt tierup.js` (add `--trace-deopt` for completeness). Capture the lines mentioning `smallLoop`. Depending on your Node version you should see it marked for optimization and compiled — note *which* compiler(s) the trace names (on current Node you can expect to see Maglev and/or TurboFan mentioned).
4. Interrogate status directly. Add at the end of the script:

```js
// run with: node --allow-natives-syntax tierup.js
console.log("status:", %GetOptimizationStatus(smallLoop).toString(2));
```

   Record the bitfield before the hot loop and after it, and note that it changed.
5. Now sabotage it. Change phase 2 so every other call is `smallLoop("100")` — a string instead of a number — rerun with `--trace-opt --trace-deopt`, and record what changes in the trace. Don't fully analyze it (that's Lesson 9's job); just capture the evidence that type instability altered the engine's behavior.
6. Write the artifact: a short markdown note containing (a) your annotated bytecode excerpt, (b) the captured tier-up trace lines with one sentence each explaining them, (c) the before/after optimization status, and (d) two sentences on what the sabotage run changed. **Done means:** someone who has read Lessons 1-6 can look at your note and narrate the function's trip through the gearbox.

## Pitfalls

- **Treating tier names as stable API.** Sparkplug shipped in 2021, Maglev in 2023, Turboshaft is progressively replacing TurboFan internals. The four-tier *shape* and its economics are the durable knowledge; specific names, thresholds, and flags churn. Never hardcode reasoning like "after N calls it optimizes" — thresholds are internal, adaptive, and version-dependent.
- **Optimizing for the optimizer.** Contorting code because "TurboFan likes it" is fragile: the engine changes, and today's fast pattern is tomorrow's neutral one. Write shape-stable, type-stable, boring code (the *durable* advice, which Lessons 8-9 justify) and let the tiers do their job.
- **Benchmarking a different tier than production runs.** A microbenchmark hammers one function until it's sitting in TurboFan, then declares it "fast." In production that same function may live its whole life in Ignition or Sparkplug. You measured fourth gear; your users drive in first. (Lesson 10 is entirely about this class of lie.)
- **Assuming the interpreter is the "bad" tier.** Ignition is not a fallback for weak hardware — it's the memory-efficient, instant-start, deopt-target foundation the whole system rests on. Engines *added* interpreters after years of compile-everything designs, on purpose.
- **Expecting `console.log`-style observation to be free.** Debug flags (`--print-bytecode`, `--trace-opt`) and natives syntax change timing and sometimes behavior. Observe with them; measure without them.
- **Generalizing V8's exact design to every engine.** JavaScriptCore (Safari) and SpiderMonkey (Firefox) are also multi-tier engines with interpreters, baseline compilers, and optimizing JITs — the *pattern* is universal — but the tier count, names, and boundaries differ. Learn V8 as a canonical instance, not a spec.

## Terms used

- **Ignition** — V8's tier-1 register-machine bytecode interpreter; generates and executes bytecode, records type feedback.
- **Sparkplug** — V8's tier-2 baseline compiler; single pass over bytecode to machine code, no IR, no optimization, interpreter-compatible stack frames.
- **Maglev** — V8's tier-3 mid-tier optimizing JIT; SSA-based IR, feedback-driven speculation, tuned for fast compilation.
- **TurboFan** — V8's tier-4 optimizing JIT; deep analysis (inlining, escape analysis, etc.) for peak-speed code at high compile cost.
- **Turboshaft** — newer CFG-based IR gradually replacing parts of TurboFan's internal pipeline; same architectural role.
- **Register machine (bytecode)** — bytecode style where instructions name explicit registers (plus V8's implicit accumulator), versus the stack machine you built in Lesson 5.
- **Accumulator** — Ignition's implicit register that most bytecodes read and/or write, keeping instructions compact.
- **Feedback vector** — per-function side table where lower tiers record observed types/shapes/call targets per site; the input to speculative optimization.
- **Monomorphic / polymorphic / megamorphic** — a site that has seen one / a few / many shapes or types; previewed here, defined properly in Lesson 8.
- **Baseline compiler** — a non-optimizing compiler whose only job is removing interpreter dispatch overhead cheaply.
- **Full-codegen** — V8's retired original baseline compiler from the compile-everything era, replaced by the Ignition-based pipeline.

## Going deeper

- **The V8 blog (v8.dev/blog)** — the primary source for all of this, written by the engineers themselves. The essential entries for this lesson: *"Ignition: An Interpreter for V8"* (also see the linked Ignition design docs), *"Sparkplug — a non-optimizing JavaScript compiler"* (Leszek Swirski, 2021), *"Maglev — V8's Fastest Optimizing JIT"* (2023), and *"Launching Ignition and TurboFan"* (2017) for the historical pivot away from Full-codegen/Crankshaft.
- **Franziska Hinkelmann, "Understanding V8's Bytecode"** — a readable walkthrough of Ignition bytecode that pairs perfectly with your `--print-bytecode` output.
- **Benedikt Meurer's blog and talks** (former V8 TurboFan lead) — deep, honest material on how the optimizing pipeline and feedback interact; his *"JavaScript engine fundamentals"* talks with Mathias Bynens (also published on Mathias's site) explicitly compare V8's tiers with JavaScriptCore's and SpiderMonkey's.
- **Robert Nystrom, *Crafting Interpreters*, Part III (clox)** — while it stops before JIT, the bytecode VM chapters are the best preparation for reading Ignition's design docs; you'll recognize every concept.
- **V8 source and design docs** (chromium.googlesource.com/v8) — when the blog isn't enough, the Maglev and Turboshaft design docs are public.

## Check yourself

1. Bytecode in V8 is not a temporary artifact on the way to machine code. Name two roles Ignition's bytecode plays for the *other* tiers.
2. Sparkplug performs no optimization and mostly emits calls to the same routines the interpreter uses. Where does its speedup come from, and what design choice makes tiering into Sparkplug nearly free?
3. Why did V8 add Maglev when it already had Sparkplug below and TurboFan above? What population of functions was being poorly served?
4. A colleague says "we should force TurboFan on all our code at startup so everything runs at peak speed." Give two distinct reasons this would likely make the application slower or worse overall.
5. What is a feedback vector, which tiers write to it, and which tiers consume it?

<details><summary>Answers</summary>

1. It is (a) the compilation *input* for every higher tier — Sparkplug translates it directly and Maglev/TurboFan build their IRs from it plus feedback — and (b) the *deoptimization target*: when optimized code's assumptions fail, execution resumes in the interpreter at the equivalent bytecode position. (Also acceptable: it's the compact canonical representation kept in memory instead of machine code.)
2. The speedup comes from eliminating the interpreter's fetch-decode-dispatch overhead — the per-instruction ceremony — while doing similar work per operation. The key design choice: Sparkplug keeps its stack frame layout compatible with Ignition's (the interpreter's register file lives in the same place), so switching tiers doesn't require rebuilding frames.
3. Functions that were hot enough that baseline code was leaving real performance on the table, but not hot enough (or not long-lived enough) to repay TurboFan's high compile cost — and even for functions headed to TurboFan, there was a long window waiting for its slow compile. Maglev delivers genuinely optimized, speculation-based code quickly and cheaply, filling the gap.
4. (a) Compile cost: most functions are cold; TurboFan-compiling them costs far more time (and memory for the machine code) than interpretation ever would — startup gets much worse. (b) No feedback: TurboFan's power comes from speculating on observed types and shapes; at startup there are no observations, so it must emit generic code (little benefit) or guess (and mass-deoptimize). Either answer plus memory bloat is acceptable.
5. A per-function side table with a slot per interesting operation (property accesses, calls, binary ops) recording observed shapes/types/call targets. Ignition writes it (and Sparkplug code keeps feeding the same mechanism); Maglev and TurboFan read it to decide what to speculate on.

</details>

## TL;DR

- V8 runs each function through up to four tiers: **Ignition** (interpreter) → **Sparkplug** (baseline) → **Maglev** (mid-tier optimizer) → **TurboFan** (top optimizer) — a gearbox, shifting per function as hotness justifies.
- **Ignition** is a register-machine bytecode interpreter; its bytecode is the canonical form: compiled *from* by every higher tier and returned *to* on every deopt.
- **Sparkplug** does zero optimization — one linear pass over bytecode to machine code — winning by deleting interpreter dispatch overhead, with Ignition-compatible frames making tier-up nearly free.
- **Maglev** is the "good code, fast" middle gear: real SSA IR plus feedback-driven speculation, filling the painful gap between baseline code and TurboFan's slow, expensive compiles.
- **TurboFan** spends heavily (inlining, escape analysis, deep passes) for peak-speed code — worth it only for the small hot core that dominates runtime.
- Feedback vectors are the fuel: lower tiers record observed types/shapes per site; optimizing tiers speculate on them; violated speculation deopts back to Ignition.
- Most functions never leave the bottom tiers — and that's the design working, since compiling cold code is pure loss.
- Tier names, thresholds, and flags churn (Turboshaft is already reshaping TurboFan internals); the durable knowledge is the *economics*: each tier is the profitable choice for a different hotness band.
- Observe it yourself with `--print-bytecode`, `--trace-opt`, `--trace-deopt`, and `--allow-natives-syntax` — but measure performance without the debug flags on.
