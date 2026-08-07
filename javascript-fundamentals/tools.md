# JavaScript Fundamentals: Tools

> The staff engineer's instrument panel for the single-threaded runtime — the tools that let you *see* the call stack, the two queues, the hidden classes, and the retained heap that the language itself keeps invisible.

Most JavaScript bugs are invisible in the source. The event loop reorders your code, the engine silently recompiles your objects into fixed-shape records, and a forgotten `Map` key holds a megabyte of DOM alive with nothing on screen to show for it. The tools below exist to make those hidden layers observable. A junior reaches for `console.log`; a staff engineer reaches for the instrument that turns an invisible mechanism — queue priority, shape transitions, retainer chains — into something on a screen you can point at.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| **Console + `debugger` / breakpoints** (DevTools, `node --inspect`) | "What is `this`, what did my closure capture, what's actually on the stack right now?" | First contact with any closure/`this`/prototype bug (Levels 2–3) |
| **`console.log` ordering + hand-traced queues** | "Why did these lines print in *this* order?" | Any microtask/macrotask ordering surprise (Level 4) |
| **Performance panel** (DevTools) / `node --cpu-prof` | "Where did the main thread's time actually go, and did microtasks starve rendering?" | Jank, unresponsive UI, a loop that blocks (Levels 4, 7) |
| **Memory panel — heap snapshots + allocation timeline** | "What is still reachable that shouldn't be, and who is retaining it?" | Growing memory, leaks, verifying `WeakMap`/`WeakRef` behavior (Level 8) |
| **V8 optimization tracing** (`--trace-opt`, `--trace-deopt`, `--allow-natives-syntax` + `%GetOptimizationStatus`) | "Is this hot function optimized, and is my read site monomorphic or megamorphic?" | Code that's mysteriously slow despite looking fine (Level 7) |
| **Benchmark harness on `performance.now()`** | "Is this actually faster, or did I measure a GC pause?" | Any perf claim you're about to make (Levels 7, 9) |
| **AST Explorer + Babel** | "What node shape is this syntax, and will my transform hit exactly the nodes I mean?" | Writing codemods, shims, syntax transforms (Levels 8, 10) |
| **`tsc --noEmit` + type-level tests** | "Did my public API's types silently widen?" | Authoring a library others depend on (Level 9) |

## Core tools, deeply

### The inspector: Console, breakpoints, and the Scope pane

**What it is.** The debugger built into Chrome/Edge DevTools and reachable in Node via `node --inspect` (or `--inspect-brk` to pause on the first line). It halts execution on a breakpoint and shows you the live call stack plus, crucially, the **Scope pane** — which lists the actual closed-over variables for the paused frame.

**How a staff engineer actually uses it.** The tutorial usage is "set a breakpoint, read a variable." The real usage for *this* domain is reading the **Scope pane's Closure section** to answer the question the source can't: what did this function's backpack actually capture (Level 2)? When a `memoize` returns stale results or a loop-created handler all sees the same value, you don't reason about it — you pause inside the inner function and read the Closure scope directly. The engine tells you exactly which environment record it captured. The same pane resolves every `this`-binding argument from Level 3: pause inside the function and read `this` in the Local scope rather than debating what the call site did.

**One power move.** Set a **conditional breakpoint** (or `logpoint`) instead of editing source with a `console.log`. Right-click the gutter, add a condition like `key === undefined`, and the debugger only stops on the pathological call — you skip the 9,999 healthy iterations and land on the one that's wrong, without recompiling or shipping a stray log to production.

**Its blind spot.** The inspector shows you a *single frozen instant on one thread*. It cannot show you ordering across the event loop — by the time a promise continuation runs, the synchronous frame that scheduled it is long gone from the stack, so a breakpoint in a `.then` tells you nothing about *why* it ran after the `setTimeout`. For that you need queue-level tools, not stack-level ones.

### Queue-order reasoning: console output + the Performance flame chart

**What it is.** Two complementary instruments for Level 4. The cheap one is deliberate `console.log` labeling combined with hand-tracing the call stack / microtask queue / macrotask queue. The heavy one is the DevTools **Performance panel**, which records the main thread as a flame chart with task boundaries marked.

**How a staff engineer actually uses it.** For a pure ordering puzzle — a mix of sync code, `Promise.then`, and `setTimeout(fn, 0)` — you do not run it and guess; you write out the three-queue state after each line the way the guide's Level 4 "Prove it" describes, then confirm with labeled logs. The Performance panel earns its keep on the *scale* version of the same bug: a page that floods `queueMicrotask` (or chains promises unboundedly) and starves rendering. In the flame chart you see one giant task with no paint or input events wedged in behind it — visual proof the loop never reached the macrotask queue where UI events live.

**One power move.** When you suspect microtask starvation, look for the gap: record an interaction, then find the stretch where the main thread is solid but **no "Frame" / paint markers appear**. That silence is the macrotask queue being starved — the exact failure the guide warns about, made visible as a hole in the timeline.

**Its blind spot.** Neither tool explains *causality* for a callback whose scheduler lives in native code. The flame chart shows *that* a task ran, not which line of your code enqueued it. Async stack traces help, but a callback handed to a third-party library that re-schedules it can still show up "from nowhere."

### The Memory panel: heap snapshots and the allocation timeline

**What it is.** The DevTools **Memory** tab. It takes **heap snapshots** (a full graph of every reachable object and, critically, its **retainers** — the reference chain keeping it alive), and it can record an **allocation instrumentation timeline** that marks *when* objects were allocated and which survived.

**How a staff engineer actually uses it.** This is the only honest way to confirm a Level 8 leak, because the leak is invisible in the UI — the symptom is a `Map` whose `.size` outgrows what's on screen. The disciplined technique is the **three-snapshot comparison**: snapshot, perform the suspect action (open and close a view, add and remove a row), snapshot, repeat, then diff. Objects that should have been reclaimed but appear in every snapshot are your leak. You then click one and read the **Retainers** path *backwards* to the root — that chain names the exact strong reference (the forgotten `Map` key, the un-removed listener) holding it. This is also how you *prove a fix*: after switching the cache to a `WeakMap`, the same three-snapshot diff should show the objects gone.

**One power move.** Filter a heap snapshot for **Detached** DOM nodes. A detached node is one removed from the document but still referenced by JS — the single most common real-world leak. The filter takes you straight to them and their retainers, skipping the entire graph.

**Its blind spot.** A snapshot is a still photograph — it tells you what's retained *now*, not the allocation rate or churn over time, and taking one forces a garbage collection that can mask a leak that only manifests under sustained load. It also can't tell you whether a `FinalizationRegistry` callback *will* fire (the spec doesn't guarantee timing); for that you instrument the callback itself and watch its log.

### V8 optimization tracing

**What it is.** A set of engine-level switches that expose the machinery from Level 7. Node forwards V8 flags: `--trace-opt` and `--trace-deopt` log when TurboFan optimizes and when it bails back to Ignition. Running with `--allow-natives-syntax` unlocks intrinsics you can call directly in a scratch script — `%GetOptimizationStatus(fn)` and `%HasFastProperties(obj)` — to interrogate a specific function or object.

**How a staff engineer actually uses it.** You don't sprinkle these in production; you reach for them when a hot path is slow for no visible reason and you suspect the IC has gone megamorphic or a function keeps deoptimizing. The move is to isolate the hot function in a small harness, warm it up, then watch `--trace-deopt`: a function that re-deoptimizes on every call (because a read site keeps seeing new shapes) prints a repeating deopt reason. That confirms the Level 7 diagnosis — shape instability — that no amount of staring at the source reveals.

**One power move.** Reproduce the guide's monomorphic-vs-megamorphic benchmark as a *controlled experiment*: build 1,000 objects the stable way (all properties up front, same order) versus building them incrementally, run the same read loop over each, and let `--trace-deopt` plus timing show the incremental version polluting the IC. Seeing your own code trigger the deopt is what makes the "construct properties up front" rule stick.

**Its blind spot.** These flags describe *one engine* (V8). They tell you nothing about how JavaScriptCore (Safari) or SpiderMonkey (Firefox) will treat the same code, and the exact heuristics shift between V8 versions — so treat the *shape* of the lesson (fewer shapes, built consistently) as durable and the specific thresholds as engine-and-version-bound. Never fabricate a flag you're unsure of; `node --v8-options` lists what your build actually supports.

### AST Explorer + Babel

**What it is.** [astexplorer.net](https://astexplorer.net) is a live web tool: paste source, see its parsed AST (ESTree shape) update in real time, and prototype a transform in the same window. Babel is the production version — parser, a **visitor**-based traverse, and a code generator.

**How a staff engineer actually uses it.** Before writing a single line of a Level 8 codemod or a Level 10 syntax transform, you paste a representative sample into AST Explorer and click the exact node you want to change. It shows you the node `type` and every field — so you learn that flipping `var`→`const` means matching `VariableDeclaration` and setting `node.kind`, rather than guessing. This is how you avoid the classic codemod failure: a visitor that's too broad and rewrites nodes you didn't mean to touch.

**One power move.** Prototype the visitor *in AST Explorer's transform pane* against a handful of tricky inputs (a `var` inside a `for` header, a destructuring declaration) before promoting it to a real Babel plugin. You catch the edge cases while iteration costs a keystroke, not a full parse-run-diff cycle across a repo.

**Its blind spot.** The AST is structure, not formatting. A naive generate step can reflow whitespace and comments across your whole file, drowning the real one-line change in noise. Tools that preserve original formatting exist for exactly this reason — the visitor pattern touches only your nodes, but the *printer* is where formatting fidelity is won or lost.

### The benchmark harness on `performance.now()`

**What it is.** Not a product — a *discipline* you build from one primitive. `performance.now()` is a sub-millisecond, monotonic, cross-runtime timer (Level 9), which is why it, not `Date.now()` (which floors near 1ms), is the right basis for a benchmark.

**How a staff engineer actually uses it.** The honest harness does three things the naive one skips: it **warms up** (runs the hot path enough times to let TurboFan optimize it — the same Level 7 concern), it measures a tight loop rather than a single call, and it reports the **median**, which resists a stray GC pause the way a mean cannot. Any "X is faster than Y" claim made without warmup and median is noise, and a staff engineer says so in review.

**One power move.** Run the same harness in each runtime you actually target (Node, Bun, Deno, the browser) rather than extrapolating from one. `performance.now()` exists in all of them, which is precisely why the guide standardizes on it — a perf budget is only honest measured in the runtime the code will really run in.

**Its blind spot.** A microbenchmark measures a function in isolation, where the JIT can make optimistic assumptions that collapse in a real polymorphic call site. A function that wins a microbenchmark can lose in production when fed heterogeneous shapes — so treat microbenchmarks as a *lower bound on the mystery*, not a verdict.

## Choosing under pressure

- **"The output order is wrong / a promise seems to run too late."** Reach for hand-traced queues first (Level 4's three-column method), then a labeled `console.log` run to confirm. Only escalate to the Performance panel if the symptom is *starvation at scale* (jank, dropped input), not a simple ordering question.
- **"Memory keeps climbing / the tab gets slow over time."** Go straight to the Memory panel, three-snapshot comparison, and read the retainer chain. Do not start in the profiler — a leak is a *reachability* problem, and only the heap graph names the retainer. Filter for detached DOM nodes first; it's the most common culprit.
- **"This function is slow and I don't know why."** Profile first (Performance panel / `--cpu-prof`) to confirm *where* the time goes — never optimize on a hunch. If the hot function looks algorithmically fine, escalate to V8 optimization tracing to check for deopts and megamorphic read sites before touching the code.
- **"A closure / `this` / prototype value is wrong."** Breakpoint inside the function and read the Scope pane. This class of bug is a single-instant fact — the inspector answers it directly, and reasoning in your head is slower and less reliable than reading the environment record the engine already has.

## Setup that pays rent

The staff move is that the incident is not the time to add instrumentation. Configure the observability *before* you need it:

- **Wire a benchmark harness into the repo, not into your memory.** A committed `performance.now()` harness with warmup + median baked in means that six months from now, "is this faster?" is a command, not an afternoon of rebuilding measurement scaffolding you'll get subtly wrong under deadline.
- **Keep type-level tests (`Expect<Equal<A, B>>`) beside the code they guard**, checked by `tsc --noEmit` in CI (Level 9). They cost zero runtime bytes and catch a silently-widened return type *the moment it happens* — long before a caller hits the `undefined` at runtime in production. Adding them after the regression ships is too late by definition.
- **Instrument leak-prone lifecycles proactively.** If you're keying a cache by object, decide `Map`-plus-explicit-`delete` versus `WeakMap` *at design time*, and where a leak would be expensive, register a `FinalizationRegistry` callback that logs reclamation — so you have a live signal your cleanup works, rather than discovering months later via a heap snapshot that it never did.
- **Standardize source maps in every build.** Minified production stacks are unreadable exactly when you need them most. Source maps are the difference between a stack trace that names your function and one that names `t` at column 40318 — configure them once, benefit on every future incident.
- **Learn `node --v8-options` before the fire, not during it.** Know which tracing flags your engine build actually exposes so that under pressure you're switching on a known instrument, never guessing at a flag that may not exist.

See the companion [debugging playbook](./debug.md) for how these instruments combine into a triage sequence when something is already on fire.
