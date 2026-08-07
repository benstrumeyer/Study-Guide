# Compilers, Interpreters & JIT: Tools

> The instruments that let you watch a language engine think — turning "it got slow" into "TurboFan deoptimized this function 40 times because `total` kept flipping between Smi and double."

Everywhere else in this guide you reason about the pipeline from the outside: source becomes tokens, tokens become a tree, the tree becomes bytecode, bytecode gets watched and gambled on. This page is about prying the lid off a *real* engine — almost always V8 via Node or `d8` — and reading what it is actually doing to your code. The whole game is making an invisible, speculative, self-modifying machine emit a running commentary you can act on.

A warning before you touch a single flag: most of these are internal V8 diagnostics, not a stable public API. Flag names drift between versions, output formats change, and the `%`-prefixed intrinsics are debugging hooks, not language features. Treat the *capability* as durable and the exact spelling as version-specific — always confirm against the V8 version bundled with your Node build (`node -p process.versions.v8`) rather than trusting a blog from three years ago.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| `--print-bytecode` (Ignition) | What bytecode did my source actually compile to? | Rung 5 curiosity, or confirming the compiler saw what you meant |
| `--trace-opt` / `--trace-deopt` | Which functions got optimized, and which bailed back out — and why? | The moment a hot path is mysteriously slow |
| `--allow-natives-syntax` + `%`-intrinsics | Is *this specific function* optimizable, and what's its current status? | Pinning down one suspect function in isolation |
| `--trace-ic` + **deoptigate** | Are my call/property sites monomorphic, polymorphic, or megamorphic? | Shape and inline-cache investigations (rung 8) |
| `--trace-maps` | How many hidden classes am I creating, and where do they fork? | Suspected shape explosion from object construction |
| `node --prof` + `--prof-process` | Where is wall-clock time actually going, tier by tier? | "The whole thing is slow" with no single suspect |
| Chrome DevTools Performance panel | Where is time going, visually, with a flame chart and call tree? | First-pass triage; sharing findings with humans |
| `--jitless` / `--no-opt` | Is the JIT helping or hurting *this* workload? | Startup-bound or deopt-looping code |
| `d8` | I want a bare V8 REPL with every diagnostic flag and no Node noise | Isolating engine behavior away from your app |

## Core tools, deeply

### `--print-bytecode` — reading Ignition's output

**What it is.** V8 compiles every function to Ignition bytecode before anything runs it (rung 7). This flag dumps that bytecode: the register-machine instructions, the constants table, and the feedback-vector slots reserved for type feedback.

**How a staff engineer actually uses it.** Not to admire the disassembly — to *falsify assumptions about what the engine sees*. You think your hot loop is a clean integer add; the bytecode shows a property load and a call because you wrote `this.total += arr[i]` and every iteration is a keyed access plus an inline-cache slot. The tutorial reads bytecode to learn the ISA. You read it to confirm that the source you wrote and the work the engine does are the same shape — they frequently aren't, because desugaring, closures, and property access hide real instructions behind innocent syntax. Narrow it to one function; the full dump for a real module is unreadable.

**One power move.** Diff the bytecode of two spellings of the same logic — a `for` loop versus `.reduce`, a destructured parameter versus positional — before you argue about which is faster. The bytecode difference tells you whether there's any mechanism for a difference at all, which kills most "this is faster" folklore in ten seconds.

**Its blind spot.** Bytecode is the *unoptimized* tier. It tells you nothing about what TurboFan will do — inlining, dead-code elimination, and type specialization all happen far downstream. A function with ugly bytecode may run beautifully once optimized, and a clean one may deoptimize forever. Bytecode is the floor, not the ceiling.

### `--trace-opt` / `--trace-deopt` — watching the bets get placed and lost

**What it is.** The two most important flags in this whole domain. `--trace-opt` logs every time the engine promotes a function to an optimizing tier; `--trace-deopt` logs every bailout — the function name, the bytecode offset, and a reason string like `wrong map` or `not a Smi`.

**How a staff engineer actually uses it.** You don't read the stream top to bottom — you *count and cluster*. Pipe the output to a file, then look for the same function name appearing in both traces repeatedly. Optimized-then-deopted-then-optimized on the same function is the signature of a deopt loop (rung 9), which is worse than never optimizing at all. The reason string is the lead: `wrong map` points you at shape instability (rung 8); `not a Smi` or `not a heap number` points at type instability (a variable flipping between integer and float or string). You are turning a vague "slow" into a named cause with a bytecode offset you can map back to a source line.

**One power move.** Combine `--trace-deopt` with a workload that runs the suspect path a few thousand times, then grep the log for the function name and `tally` the reasons. One deopt during warmup is normal and healthy — the engine *should* speculate and occasionally be wrong. Twenty deopts of the same function in steady state is a bug you can fix. The count is the whole signal; a single line is noise.

**Its blind spot.** It tells you a function deoptimized and gives a terse reason, but not *which value* violated the guard or *where that value came from*. `wrong map` says a shape guard failed; it won't say that the offending object was constructed in a different function that adds properties in a different order. You get the symptom's location, not the root cause's — that's the bridge you cross with `--trace-maps` and deoptigate.

### `--allow-natives-syntax` and the `%`-intrinsics — interrogating one function

**What it is.** This flag enables a set of `%`-prefixed runtime functions — V8 internals exposed to script *for testing only*. The ones that matter here let you ask whether a function is currently optimized and force the engine's hand so you can test deterministically instead of waiting for natural warmup.

**How a staff engineer actually uses it.** Natural warmup is nondeterministic — tiers promote on timers and counters you don't control, so a naive "call it a million times and measure" conflates warmup with steady state. The intrinsics let you *stage* the experiment: warm the function with representative inputs, ask V8 to optimize it on its next call, run it once more, then query its optimization status. If it's still optimized afterward, the shape you fed it is stable; if querying shows it fell back, you just reproduced a deopt on demand. Note that modern V8 requires you to prepare a function for optimization before forcing it — the exact intrinsic names and required ordering vary by V8 version, so confirm them against your build rather than copying an old snippet. The status result is a bitmask, not a boolean; decode it against your V8 version rather than assuming a value.

**One power move.** Wrap "warm it, force-optimize it, run it, assert it's still optimized" into a tiny harness and run each candidate implementation through it. This converts "which is faster" — a benchmark that lies (rung 10) — into "which one *stays optimized* under realistic inputs," which is the property you actually want and which benchmarks routinely hide behind artificially monomorphic loops.

**Its blind spot.** These intrinsics change behavior by existing — forcing optimization is not what production does, and a function that survives forced optimization on your hand-picked inputs can still go megamorphic in production when it meets the real distribution of shapes. The harness proves a function *can* be fast, not that it *will* be under production polymorphism.

### `--trace-ic`, `--trace-maps`, and deoptigate — the shape toolkit

**What it is.** `--trace-maps` logs hidden-class creation and transitions; `--trace-ic` logs inline-cache state changes at each site (monomorphic → polymorphic → megamorphic). **deoptigate** is a community tool (by Thorsten Lorenz) that ingests these traces and renders them as an annotated, browsable view of your source — every site colored by its IC state and every deopt attributed to a line.

**How a staff engineer actually uses it.** The raw `--trace-ic` / `--trace-maps` output is a firehose — thousands of lines, useful only to grep for one known site. deoptigate is what you reach for when you *don't* yet know the site: it collapses the firehose into "these three property accesses went megamorphic and these two functions deopt," painted onto your actual code. You use it to answer rung-8 questions directly — is this object construction forking the hidden-class tree? Is this polymorphic call site the one poisoning type feedback? — without reading a single line of raw trace.

**One power move.** Run deoptigate over a before/after of a targeted fix (e.g. initializing all object properties in the constructor in a fixed order, so every instance walks the same shape transition). A site flipping from red megamorphic to green monomorphic is proof the fix worked at the mechanism level — far stronger evidence than a benchmark delta, which could move for a dozen unrelated reasons.

**Its blind spot.** Shape and IC tooling shows you *the engine's* view — layouts, transitions, cache states. It cannot tell you whether the megamorphic site actually costs you anything. A megamorphic call in cold code that runs twice per request is invisible in production; the tool will still light it up red. Always cross-check against a profiler before optimizing a scary-looking IC state that isn't on a hot path.

### `node --prof` and the DevTools Performance panel — where time actually goes

**What it is.** `node --prof` writes a V8 tick log — statistical samples of what was executing — which `node --prof-process` renders into a report bucketed by tier (JavaScript, optimized vs. not, C++, GC). The Chrome DevTools Performance panel is the same idea with a flame chart and call tree, plus the ability to see interpreted-vs-optimized frames when you enable native frame attribution.

**How a staff engineer actually uses it.** This is the *first* tool, not the last — you profile before you trace, because tracing without a hot suspect is spelunking. The profiler answers "what's expensive"; the trace flags answer "why is this specific thing expensive." A staff move is reading the tier breakdown: heavy time in the "not optimized" bucket means functions that should be hot aren't getting promoted (a deopt loop, or a function too polymorphic to optimize); heavy time in GC means allocation pressure, which sends you to the garbage-collection guide, not the JIT.

**One power move.** When profiling interpreted-heavy code, enable native frame attribution so the profiler stops lumping all Ignition execution into one opaque block and instead attributes it to real function names. Without it, a tree-walking-heavy or warmup-heavy profile looks like a single mysterious hot spot; with it, you see which functions never left the interpreter.

**Its blind spot.** A sampling profiler tells you *where* time goes, never *why* — it shows a function is hot but not that it's hot because it deoptimizes on every call. And it under-samples very short, very frequent functions whose cost hides between samples. The profiler picks the suspect; the trace flags convict it.

### `d8` and the JIT off-switches — controlled experiments

**What it is.** `d8` is V8's standalone developer shell — a bare REPL with every diagnostic flag and none of Node's runtime around it. `--jitless` disables the JIT entirely (interpreter only); `--no-opt` keeps baseline compilation but disables the optimizing tiers.

**How a staff engineer actually uses it.** These are *bisection tools for the engine itself*. Flip `--no-opt`: if your workload gets *faster*, the optimizer was hurting you — you're in a deopt loop or paying warmup cost for code that never reaches steady state (classic for short-lived CLIs). Flip `--jitless`: if performance barely changes, the JIT was never the bottleneck and you're chasing the wrong layer entirely. `d8` is where you reproduce a shape or deopt behavior in twenty lines, away from your framework, your allocator, and your I/O — the same instinct as a minimal repro for any bug.

**One power move.** Before spending a day on engine-sympathy micro-tuning, run the whole workload once under `--no-opt`. If the number doesn't move much, the JIT is not your problem and architecture is — you just saved yourself a day of polishing a path that doesn't dominate (rung 10's central lesson).

**Its blind spot.** These switches measure the JIT's *aggregate* contribution to one workload, not the behavior of any single function, and they change global behavior — a `--no-opt` run tells you nothing about which function would have optimized well. They answer "does the JIT matter here at all," a yes/no, and hand off everything finer to the trace flags.

## Choosing under pressure

- **"This endpoint got slow after a deploy."** Profiler first (`node --prof` or DevTools) to confirm it's CPU and locate the hot function. Then `--trace-deopt` on that path — a new deopt cluster is the most common regression cause. Do not open bytecode or IC traces until the profiler has named a suspect.
- **"CPU is fine but this function is 10× slower than it should be."** Straight to `--trace-opt`/`--trace-deopt` for that function. Slow-but-not-CPU-dominant usually means it's stuck unoptimized — either never getting hot or deopt-looping. The reason string is your next move.
- **"I refactored my object model and everything regressed."** deoptigate (backed by `--trace-ic`/`--trace-maps`). This is a shape problem by construction — you changed how objects are built, which changed their hidden-class transitions and poisoned the inline caches downstream.
- **"Is the JIT even helping this workload?"** `--no-opt`, then `--jitless`, as a two-step bisection *before* any detailed tracing. For startup-bound or short-lived processes the honest answer is often "no," and that reframes the entire investigation away from engine sympathy.

## Setup that pays rent

The staff move is that the incident is not the time to start instrumenting — a JIT problem you can't reproduce with tracing on is a problem you can't fix. Configure the observability *before* you need it.

- **Keep a warmed, representative benchmark harness in the repo** — not a microbenchmark (rung 10 explains why those lie), but a driver that runs the real hot path against realistic, *polymorphic* data long enough to reach steady state. Its value is that you can slap `--trace-deopt` on it the instant a regression lands, instead of trying to reconstruct the conditions live.
- **Know your V8 version and pin it in the harness.** Flag names and intrinsic signatures drift; a harness that documents the exact V8 it was validated against saves you an afternoon of "why does this flag do nothing now."
- **Wire a profiling entry point into the service** — a way to capture a `--prof` log or a DevTools trace from a running instance without redeploying. Reproducing a JIT regression often requires production's actual shape distribution, which your dev inputs won't have.
- **Save baseline traces of the healthy system.** A `--trace-opt`/`--trace-deopt` capture of the hot path *when it's fast* is worth more than any dashboard during an incident — deopt investigation is fundamentally a diff ("what deopts now that didn't before"), and you can't diff against a baseline you never took.
- **Add tier-level counters to your metrics if the workload is JIT-sensitive.** Even a coarse "time in GC vs. optimized vs. unoptimized" signal, sampled periodically, turns "it feels slow" into a direction before you ever attach a debugger.

## See also

- [Tools' companion: the debugging playbook](./debug.md) — how to run an actual JIT investigation with these instruments.
- [Concepts: the 10-rung ladder](./concepts.md) — the model everything here rests on.
- [Profiling & Benchmarking](../profiling-benchmarking/_index.md) — the general discipline these engine-specific tools specialize.
- [Garbage Collection](../garbage-collection/_index.md) — where you go when the profiler's hot bucket is GC, not code.
- [Memory Hierarchy & CPU Caches](../memory-hierarchy-cpu-caches/_index.md) — why bytecode locality and shape-stable layouts matter at the hardware level.
