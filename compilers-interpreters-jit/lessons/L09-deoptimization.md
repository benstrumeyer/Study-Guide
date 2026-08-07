# Deoptimization and What Breaks It
> When the JIT's bets go bad, the engine must unwind optimized code mid-flight and fall back to the interpreter — this lesson teaches you to see those bailouts, name their causes, and fix them.

**Tier:** 9/10 - Deopt Detective | **Lesson handle:** `deoptimization`

## Intuition

An optimizing JIT is a bank that issues loans on speculation. TurboFan looks at your function's history — "this parameter has been a small integer 10,000 times in a row" — and lends you machine code priced as if that will stay true forever. The loan document has fine print: *guard checks*, tiny comparisons baked into the optimized code that verify the assumptions on every entry or at key points inside.

Deoptimization is the margin call. The guard fails — a string shows up where integers lived, an object arrives wearing an unfamiliar shape — and the engine forecloses immediately. It cannot just crash or compute garbage; JavaScript semantics must hold no matter what. So the engine performs one of the most remarkable maneuvers in systems programming: it takes the current machine state — registers, spilled stack slots, values that were never even materialized because the optimizer proved it didn't need them yet — and *reconstructs the interpreter's world* as if the optimized code had never run. Bytecode offset, accumulator, register file, stack frames for every inlined function: rebuilt from a recipe the compiler wrote down at compile time. Then execution resumes in Ignition at exactly the right bytecode, and the program never notices.

This is the mirror image of the on-stack replacement you met in lesson 6. OSR climbs *into* optimized code mid-loop; deopt climbs back *out*. Both are frame transplants. Deopt is the one that happens when you lied to the compiler.

The cost model matters more than the mechanism: a single deopt is a blip — some wasted compile time, a stretch of slow interpretation, likely a re-optimization later. A *deopt loop* — optimize, deopt, re-optimize on the same bad assumption, deopt again — is a performance disaster, because you pay optimizing-compile costs repeatedly and never get to keep the fast code. Engines defend themselves by tracking deopt counts per function and eventually refusing to optimize ("disabled for optimization"), which leaves you permanently in a lower tier. The Deopt Detective's job is to find these sites and remove the lie.

## What's actually happening

### The anatomy of a speculation

Recall the chain from lessons 6–8: Ignition executes bytecode and records **type feedback** in the feedback vector — which maps flowed through each property access, which operand types hit each `+`. Maglev and TurboFan read that feedback and specialize: "this `a + b` is Smi addition," "this `obj.x` is a load at offset 12 for hidden class C1." Every such specialization is only valid *conditionally*, so the compiler emits the condition as a runtime check:

- **Smi check** — is this value a tagged small integer? (V8 tags Smis with a low bit so the check is a single test instruction.)
- **Map check** — does this object's hidden class pointer equal the expected map?
- **Bounds check** — is the index inside the array?
- **Hole check** — did this array load actually return an element, or the hole marker from a sparse array?

When a check fails, execution jumps to a **deoptimization exit**. What lives there is not the slow path — it's a trampoline into the engine's Deoptimizer with an ID pointing at metadata.

### Frame translation: the compiler's confession

Here's the deep part. Optimized code doesn't keep values where the interpreter would. It keeps them in machine registers, spills them to arbitrary stack slots, keeps numbers *untagged* (raw doubles or raw int32s rather than heap-boxed values), and — via **escape analysis** — may not have allocated some objects at all, keeping their fields as loose scalars because it proved the object never escaped.

So for every point where a deopt can occur, the optimizing compiler records **translation metadata**: a recipe saying, "to rebuild the interpreter frame at bytecode offset N: interpreter register r0 comes from machine register rax, r1 is the constant 42, r2 is stack slot 3 *retagged as a heap number*, and r3 is an object of map C1 that must now be **materialized** — actually allocated — with field `x` from register rbx." If the optimizer inlined three functions into one blob of machine code, the recipe rebuilds *three separate interpreter frames*, because from the interpreter's perspective those calls really happened.

This metadata is why deoptimization support is expensive to build and why "the optimizer can do anything it wants" is false: it can only do transformations it knows how to *undo describe*. It's also why deopt points constrain optimization — the compiler must keep enough information alive to reconstruct state at every one.

### Eager, lazy, and soft

V8 distinguishes flavors of bailout (names have shifted slightly across versions; the concepts are stable):

- **Eager deopt** — a guard fails *inside* the running optimized code; the function bails out on the spot. This is the "you lied about types" case.
- **Lazy deopt** — the code wasn't wrong when it ran, but something *elsewhere* invalidated an assumption it depends on — say, another script modified a prototype the code had specialized against, or a field everyone assumed was constant got written. The engine can't rip code out from under a running frame safely at arbitrary points, so it patches the affected code's return sites / marks the code for bailout, and the deopt happens when execution next returns into it. This is the mechanism behind **code dependencies**: optimized code registers itself as depending on facts ("this map is stable," "this prototype chain is unchanged"), and mutating those facts deoptimizes every dependent.
- **Soft deopt** — not a failure at all: the optimized code reaches a path it has *no type feedback for* (the profiler never saw it run). Rather than compile blind, the compiler planted a bailout that says "go run this in the interpreter and collect feedback." You'll see reasons like "insufficient type feedback" in traces; these are normal during warmup.

```mermaid
stateDiagram-v2
    [*] --> Interpreted: first call (Ignition)
    Interpreted --> Optimized: hot + stable feedback\n(Maglev/TurboFan compile)
    Optimized --> Interpreted: eager deopt\n(guard check fails)
    Optimized --> Interpreted: lazy deopt\n(external invalidation:\nprototype/map dependency broken)
    Optimized --> Interpreted: soft deopt\n(unvisited path, no feedback)
    Interpreted --> Optimized: re-optimize with\nwidened feedback
    Interpreted --> NeverOptimized: too many deopts\n(engine gives up on this function)
    NeverOptimized --> [*]
```

**The lifecycle that matters: a function can cycle between tiers a few times, but repeated deopts get it permanently benched in the slow tier.**

Two more distinctions worth carrying:

- After a deopt, the **feedback that caused it is now wider** — the site that was monomorphic on Smi is now polymorphic on Smi-or-string. Re-optimized code will handle both, be somewhat slower, but stop deopting on that cause. Feedback generally only widens; it doesn't forget (until the engine flushes feedback for cold functions).
- Deopt counts are tracked. Cross the threshold and V8 marks the function as not optimizable — the worst steady state, because you keep interpreter costs forever.

### The three big breakers

**1. Type instability.** A variable, parameter, or arithmetic site that sees different primitive types across calls. `function add(a, b) { return a + b; }` called with integers, then doubles, then strings forces progressively more generic code — and each *transition* can be a deopt. The classic subtle version: an integer counter that overflows Smi range and becomes a heap double, or an array of integers that receives one `NaN` or fractional value and transitions its **elements kind** (V8 tracks arrays as e.g. packed-Smi → packed-double → generic, and holey variants; transitions are one-way toward generic). Code specialized for the old kind deopts or, worse, all *future* arrays from the same site start life in the slower kind.

**2. Shape changes** (lesson 8's hidden classes, now weaponized). A map check guards every specialized property access. Things that change or fragment maps:
- adding properties in different orders on different code paths;
- adding properties *after* construction instead of in the constructor;
- `delete obj.prop` (typically drops the object to dictionary mode — no hidden class at all, no IC fast path);
- changing a field's representation (a field that always held Smis receives a double or an object — V8 generalizes the field, invalidating code that depended on the old representation: a **lazy** deopt for every function that specialized on it);
- mutating prototypes after code has specialized against the prototype chain.

**3. Megamorphic sites.** Strictly, megamorphism (an IC that has seen more than 4 maps, in V8's current design) is not itself a deopt — it's a *downgrade*. The IC gives up on caching per-map and goes through a generic lookup path (a shared stub cache probe, then runtime lookup). The optimizer, seeing megamorphic feedback, doesn't speculate at all: it emits the generic path directly. No deopt, but also no fast path — you've pre-surrendered. Megamorphic sites matter to the Deopt Detective for two reasons: they're often the *residue* of past deopts (feedback widened until it saturated), and a *polymorphic-heading-to-megamorphic* site deopts repeatedly on its way down.

> **Common misconception:** "Deoptimization means my code is permanently slow now." No — a deopt is a transition, not a verdict. The function drops to the interpreter, gathers broader feedback, and usually gets re-optimized into slightly more general (still fast) code. The real pathologies are the *deopt loop* — same cause firing every time, re-optimization never sticking — and the endgame where the engine disables optimization for the function entirely. One deopt in a trace is noise; the same deopt reason at the same source position appearing again and again is your case file.

### What deopt reasons actually look like

When you run Node or d8 with `--trace-deopt`, each bailout prints the function, the deopt kind (eager/lazy/soft), the bytecode offset, and a human-readable reason string. Reasons you will actually meet in the wild include (wording varies by V8 version):

- `not a Smi` / `Smi` — a value expected to be a small integer wasn't (or was, where a heap object was expected).
- `wrong map` — map check failure: object shape differs from the specialized one.
- `wrong call target` — an inlined or specialized call site got a different function than expected.
- `Insufficient type feedback for ...` — soft deopt; the path had never run when the function was compiled.
- `out of bounds` — array index speculation failed.
- `hole` — loaded the hole from a holey array where packed was assumed.
- `deopt-ed at construction` variants and dependency invalidations for the lazy cases (field representation changed, prototype changed).

The trace also shows the *source position*, which is what turns a reason string into a diagnosis.

## The workflow (copy this)

The triage loop, using stock Node.js (which embeds V8 and passes these flags straight through):

**Step 1 — Reproduce under load.** Deopts only happen to optimized code, and code only optimizes when hot. Run the real workload or a driver that calls the suspect path tens of thousands of times. A function called twice will never deopt because it will never be optimized.

**Step 2 — Capture a deopt trace.**
```
node --trace-deopt app.js 2> deopts.txt
```
Optionally add `--trace-opt` to also see when functions get optimized (and re-optimized — the deopt-loop signature is opt/deopt/opt/deopt for the same function).

**Step 3 — Filter for repeat offenders.** Ignore one-off soft deopts during warmup. Sort by (function, reason, source position) and count. Anything firing more than a handful of times, or any function that appears in both `--trace-opt` and `--trace-deopt` output repeatedly, is a suspect.

**Step 4 — Classify the reason.**

```mermaid
flowchart TD
    A[Recurring deopt at one site] --> B{Reason string?}
    B -->|not a Smi / number-ish| C[Type instability:\nfind the call sites feeding\nmixed number kinds or strings]
    B -->|wrong map| D[Shape problem:\nfind where objects of\ndifferent shapes are built]
    B -->|insufficient type feedback| E[Soft deopt:\ncold path just warming up —\nusually ignore, or pre-warm]
    B -->|hole / out of bounds| F[Array problem:\nholey arrays, sparse writes,\nreading past length]
    B -->|lazy / dependency change| G[Someone mutated a shared\nassumption: prototype patch,\nfield representation widened]
    C --> H[Fix: make call sites\nmonomorphic in type]
    D --> I[Fix: one construction site,\nsame property order,\ninit all fields in constructor,\nnever delete]
    F --> J[Fix: preallocate densely,\nnever write past length,\nkeep one element kind]
    G --> K[Fix: do all prototype/class\nsetup at startup, before hot code]
```

**Diagnosis is a lookup table: the reason string tells you which of four root causes to hunt.**

**Step 5 — Confirm the shape/IC story if needed.** For `wrong map` cases, `node --trace-ic app.js` (lesson 8's tool) shows the IC at that source position marching `1 → P → N` (mono → poly → megamorphic). That confirms multiple shapes are reaching the site and often reveals *which* shapes, so you can find their construction sites.

**Step 6 — For interactive spelunking, use natives syntax.** With `node --allow-natives-syntax` you get intrinsics for controlled experiments:
```js
%PrepareFunctionForOptimization(f);
f(1); f(2);                     // collect feedback
%OptimizeFunctionOnNextCall(f);
f(3);                           // now optimized
console.log(%GetOptimizationStatus(f));  // bitfield: optimized? interpreted?
f("boom");                      // watch --trace-deopt fire
```
These `%` intrinsics are unstable internal APIs for experimentation only — never ship code that depends on them. They exist so you can force optimization deterministically instead of hammering a loop and hoping.

**Step 7 — Use a visual tool for big traces.** Raw `--trace-deopt` output on a real app is a firehose. Deopt Explorer (a VS Code extension from Microsoft, built around V8's logging) and similar community viewers ingest a V8 log and map deopts and IC states onto your source. For engine-level work, V8's own log (`--prof` / `%SystemBreak`-style workflows) and the `d8` shell give finer control. Tool names churn; the underlying flags — `--trace-deopt`, `--trace-ic`, `--trace-opt`, `--allow-natives-syntax` — are the stable substrate.

**Step 8 — Fix the source, re-run, verify the trace goes quiet.** The success criterion is not "feels faster" — it's "the recurring (function, reason, position) triple no longer appears, and `--trace-opt` shows the function optimizing once and staying optimized."

## Produce the artifact

Build a **deopt lab**: one file, three induced deopts, each observed, explained, and fixed. This is the rung's proof — not that you avoided deopts, but that you can *summon, read, and dispel* them.

Create `deopt-lab.js`:

```js
// Run: node --trace-deopt --allow-natives-syntax deopt-lab.js

// ---- Case 1: type instability ----
function sum(a, b) { return a + b; }

%PrepareFunctionForOptimization(sum);
for (let i = 0; i < 10; i++) sum(i, i + 1);
%OptimizeFunctionOnNextCall(sum);
sum(1, 2);                       // runs optimized, Smi-specialized
console.log("sum status:", %GetOptimizationStatus(sum).toString(2));
sum("a", "b");                   // EXPECT: eager deopt (not a Smi / wrong operand type)
console.log("sum status after string:", %GetOptimizationStatus(sum).toString(2));

// ---- Case 2: shape change (wrong map) ----
function getX(o) { return o.x; }

function makeA() { return { x: 1, y: 2 }; }
function makeB() { const o = { y: 2 }; o.x = 1; return o; }  // same fields, different order => different map

%PrepareFunctionForOptimization(getX);
for (let i = 0; i < 10; i++) getX(makeA());
%OptimizeFunctionOnNextCall(getX);
getX(makeA());                   // optimized, specialized on makeA's map
getX(makeB());                   // EXPECT: eager deopt (wrong map)

// ---- Case 3: elements-kind / hole ----
function first(arr) { return arr[0]; }

%PrepareFunctionForOptimization(first);
for (let i = 0; i < 10; i++) first([1, 2, 3]);   // packed Smi arrays
%OptimizeFunctionOnNextCall(first);
first([1, 2, 3]);
const holey = [1, 2, 3];
holey[10] = 4;                   // now holey
first(holey);                    // EXPECT: deopt or generic path (holey vs packed)
```

Your deliverables, in a short lab notebook (`deopt-lab-notes.md`) alongside the script:

1. **The raw trace lines** for each case, pasted verbatim, with the reason string highlighted. (Reason wording differs across Node versions — record *your* version with `node --version`; part of the exercise is learning that the strings are version-flavored but the taxonomy isn't.)
2. **A one-paragraph explanation per case**: which guard failed, what feedback the function had, what the feedback becomes afterward. Use `%GetOptimizationStatus` before and after to show the tier change.
3. **The fixed versions**: `sum` split into `sumNums`/`concatStrings` call sites (or fed one type); `makeB` rewritten to build properties in the same order as `makeA`; the holey case fixed by never assigning past the end. Re-run and show the trace is quiet — function optimizes and *stays* optimized through all calls.
4. **One deopt-loop demonstration**: alternate `sum(1,2)` and `sum("a","b")` in a loop with `--trace-opt --trace-deopt` and capture the opt/deopt churn — then note what the engine eventually does (feedback widens to handle both, or optimization is disabled). Describe what you observe rather than what you expected.

Stretch goal, closing the loop with your running artifact: your bytecode VM from lesson 5 executes unconditionally generic opcodes, so it *cannot* deopt — there's no speculation to fail. Write a paragraph in the notebook specifying what your VM would need to support deopt if you added a speculative `ADD_SMI` opcode: (a) a guard, (b) a fallback generic path, (c) *where the interpreter-visible state lives* at the guard so nothing is lost bailing out. If you can name those three requirements for your own VM, you understand deoptimization better than most working engineers.

## Pitfalls

- **Treating every trace line as a bug.** Soft deopts ("insufficient type feedback") during startup are the system working as designed. Triage by recurrence, not existence.
- **Fixing the deopt site instead of the producer.** A `wrong map` deopt in `getX` is almost never fixed *in* `getX` — the bug is at the construction sites producing differently-shaped objects. Detectives follow the shapes upstream.
- **Micro-fixing into unreadable code.** Splitting one clean polymorphic function into five monomorphic clones can be the right call on a proven hot path and vandalism everywhere else. Deopt hygiene is for the hot 1%; profile first (lesson 10 makes this precise).
- **Benchmarking with `%OptimizeFunctionOnNextCall` and calling it real.** Natives syntax forces states the production heuristics might never reach. It's a microscope, not a load test.
- **Forgetting lazy deopts exist.** If a function deopts without any bad value flowing through *it*, look for external mutation: a library patching a prototype, a config write changing a field's representation, `Object.defineProperty` on a shared object. The crime scene and the criminal are in different files.
- **Assuming reason strings and thresholds are stable API.** IC polymorphism limits, deopt-count limits, and message wording are internal details that move between V8 versions. Reason *categories* (type check, map check, bounds, feedback-missing, dependency) are the durable knowledge.
- **Deleting properties on hot objects.** `delete` is the fastest route to dictionary mode. Set the field to `undefined`/`null` if the shape must live on.

## Terms used

- **Deoptimization (bailout)** — abandoning optimized machine code mid-execution and resuming in a lower tier at the equivalent bytecode position.
- **Guard (check)** — a runtime test compiled into optimized code that validates a speculation (Smi check, map check, bounds check).
- **Deopt exit / deopt point** — the location in optimized code where a failed guard transfers control to the Deoptimizer.
- **Translation metadata** — compiler-recorded recipe for reconstructing interpreter frames (registers, stack, inlined frames) from optimized-frame state.
- **Materialization** — allocating, at deopt time, an object the optimizer had eliminated via escape analysis.
- **Eager deopt** — bailout triggered by a guard failing inside the running code.
- **Lazy deopt** — bailout of code invalidated externally (a dependency broke); takes effect when execution next returns into that code.
- **Soft deopt** — planned bailout on a path compiled without type feedback; collects feedback rather than signaling failure.
- **Code dependency** — a registered assumption (stable map, unchanged prototype) whose violation invalidates dependent optimized code.
- **Deopt loop** — repeated optimize→deopt cycles on the same cause; the engine eventually disables optimization for the function.
- **Elements kind** — V8's internal classification of array storage (packed vs holey, Smi vs double vs generic); transitions are one-way toward generic.
- **Dictionary mode** — hash-table fallback representation for objects that abandoned hidden classes (e.g., after `delete`).
- **Megamorphic site** — an IC that saw too many maps and fell back to generic lookup; the optimizer stops speculating there.

## Going deeper

- **V8 blog** (v8.dev/blog) — the primary source. "TurboFan" and tiering posts cover speculative optimization and bailouts; the Sparkplug and Maglev announcement posts explain what each tier does and doesn't speculate on.
- **Franziska Hinkelmann, "JavaScript engine fundamentals"-era talks and posts on V8 internals** — clear treatment of hidden classes, ICs, and deopt from a V8 team member.
- **Mathias Bynens & Benedikt Meurer, "JavaScript engine fundamentals: Shapes and Inline Caches" and their JSConf talks** — the canonical cross-engine (V8/SpiderMonkey/JSC/Chakra) explanation of shapes, ICs, and why megamorphism hurts.
- **Benedikt Meurer's blog** — deep dives on TurboFan's speculation and deopt behavior written while he worked on it.
- **V8 source** — `src/deoptimizer/` is surprisingly readable: the Deoptimizer class, translation opcodes, and materialization live there. Reading `translated-state` code makes "frame reconstruction" concrete.
- **Deopt Explorer** (Microsoft, VS Code extension) and its introductory write-up — a worked tour of using V8 logs to hunt real deopts in TypeScript/JavaScript codebases.
- **Nystrom, *Crafting Interpreters*** — no JIT, but chapter 30's optimization discussion frames why unconditional (non-speculative) fast paths are the design alternative to guarded speculation.

## Check yourself

1. Optimized code has values in registers, untagged doubles on the stack, and an object that was never allocated thanks to escape analysis. Walk through what must happen for this code to deopt safely back to the interpreter.
2. Explain the difference between an eager deopt and a lazy deopt, and give a concrete JavaScript action that causes each.
3. Why is a megamorphic property access *not* a deopt, and in what sense is it worse than one?
4. A colleague's trace shows `insufficient type feedback` deopts at startup and they're rewriting code to eliminate them. What do you tell them?
5. `getX(o) { return o.x }` deopts with "wrong map" even though every object passed to it has an `x` property. Name two distinct construction-site causes, and say where the fix goes.

<details><summary>Answers</summary>

1. The guard fails and jumps to a deopt exit, which invokes the Deoptimizer with an ID into translation metadata recorded at compile time. The metadata maps each interpreter-visible slot to its current location: registers are read out, untagged doubles are re-boxed as heap numbers, and the escape-analyzed object is *materialized* — allocated now and its fields filled from the scattered scalars. If functions were inlined, one machine frame is expanded into multiple interpreter frames. Execution then resumes in the interpreter at the recorded bytecode offset, with semantics identical to never having optimized.
2. Eager: a guard inside the running code fails on a live value — e.g., passing a string to a function whose `+` was Smi-specialized. Lazy: the code was fine, but an external mutation broke a registered dependency — e.g., another module assigns to a prototype, or a write changes a field's representation from Smi to double; the dependent code is marked invalid and bails out when next returned into.
3. With megamorphic feedback the optimizer never speculates at that site — it compiles the generic lookup path directly, so there's no guard to fail and nothing to bail out of. It's worse in the sense that a deopt is a transition (you usually get re-optimized fast code), whereas megamorphism is a steady state: every execution pays the generic path forever, invisibly, with no trace line to flag it (you need `--trace-ic`, not `--trace-deopt`, to see it).
4. Those are soft deopts: the function was optimized before some paths ever executed, so the compiler planted feedback-collecting bailouts on the cold paths. They fire once or twice during warmup, feedback fills in, and re-optimized code covers the paths. Triage by recurrence — only reasons repeating at the same site under steady-state load are worth code changes.
5. (a) Two construction sites add the same properties in different orders (`{x,y}` vs `y`-then-`x`), yielding different hidden classes; (b) one path adds `x` in an object literal / constructor and another adds it after creation (or something `delete`s a property, dropping objects to dictionary mode) — again different shapes reaching the same IC. The fix goes at the *construction sites*, not in `getX`: one canonical initialization order, all fields initialized at construction, no deletes.

</details>

## TL;DR

- Optimized code is a bet plus guards; deoptimization is the engine paying out when a guard fails — reconstructing interpreter frames (registers, inlined frames, even never-allocated objects) from compiler-recorded translation metadata and resuming in bytecode.
- Three flavors: **eager** (guard fails on a live value), **lazy** (an external mutation broke a dependency; bails on next return into the code), **soft** (cold path with no feedback — normal warmup, not a bug).
- The three breakers: **type instability** (mixed primitive types / Smi→double overflow / elements-kind transitions), **shape changes** (property order, post-construction adds, `delete`, prototype mutation, field representation widening), and **megamorphic sites** (not a deopt — a permanent pre-surrender to the generic path).
- One deopt is a transition; a **deopt loop** is the disease — and enough deopts get the function disabled for optimization permanently.
- Tooling: `node --trace-deopt` (+ `--trace-opt` for loop detection, `--trace-ic` for shape confirmation), `--allow-natives-syntax` intrinsics for deterministic experiments, Deopt Explorer for real codebases.
- Triage by **(function, reason, source position) recurrence**, classify by reason category, and fix the *producer* (construction sites, callers) — not the deopt site.
- Reason strings and thresholds are version-flavored internals; the taxonomy (type check / map check / bounds / feedback-missing / dependency) is the durable knowledge.
- Your lesson-5 VM can't deopt because it never speculates — speculation, guards, and reconstructible state are a package deal.
