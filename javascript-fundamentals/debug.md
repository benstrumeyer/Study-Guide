# JavaScript Fundamentals: Debugging at Staff Level

> The playbook for when the single-threaded runtime lies to you — bugs that live in queue ordering, captured scope, hidden-class churn, and retained heap, where the source reads correct and the behavior is wrong anyway.

The defining feature of JavaScript bugs at this layer is that the source code is usually *innocent*. The reordering happened in the event loop, the wrong value was captured by a closure, the slowdown came from a shape transition the engine made behind your back, the leak is a reference you can no longer see. Staff-level debugging here is less about reading code line by line and more about knowing which invisible mechanism is misbehaving and which instrument makes it visible. This playbook is the ordered, opinionated version of that judgment.

## How this layer fails

The characteristic failure modes of JavaScript fundamentals cluster into six families. Naming them is half the battle, because each points at a different instrument.

- **Value/reference confusion.** "My object changed when I didn't touch it." A shared reference was mutated through a second name, or a spread copy was assumed to be deep when it's shallow — the nested object is still shared. The symptom appears far from the cause, in whatever code holds the *other* reference.
- **Coercion and truthiness surprises.** A `filter(x => x.score)` silently drops rows whose score is exactly `0`; a `==` comparison coerces two unlike types into a spurious match; `Number.isNaN` vs. global `isNaN` disagree. The code runs without error and produces subtly wrong data.
- **Closure capture bugs.** A handler created in a loop all sees the same final value; a `memoize` returns a stale entry because its structural key collided; state that should be private leaked or state that should persist got recreated. The captured environment isn't what the author pictured.
- **Event-loop ordering bugs.** Output arrives in an order the author didn't expect because they reasoned from source order instead of queue priority; a `setTimeout(fn, 0)` "runs late" (it can't jump a pending microtask); a flood of microtasks starves rendering and input entirely.
- **`this`-binding and prototype bugs.** `this` is `undefined` or the wrong object because the call site changed; a method "disappeared" because it's inherited (not own) and something walked own-properties only; an override didn't take because the shadowing property is in the wrong link of the chain.
- **Engine-level pathologies.** Code that's *correct* but slow: a hot read site gone megamorphic, a function that deoptimizes every call, an object built incrementally so every instance triggers a shape transition. And its sibling, the **memory leak**: a strong reference (a `Map` key, an un-removed listener, a detached DOM node) keeps objects alive with nothing on screen.

## The triage sequence — the first 15 minutes

Order matters because each step either eliminates a whole family or hands you the instrument for the next. Do them in this sequence and resist skipping ahead.

1. **Reproduce deterministically, and pin down whether it's ordering-dependent.** First question: does it fail the same way every run, or does the failure move? A stable failure is a logic/reference/binding bug — attack it with a breakpoint. A failure whose *timing* shifts run to run points immediately at the event loop or a race, and changes every downstream tool choice. You establish this before anything else because it splits the entire problem space in two.
2. **Read the exact error and its stack — including async frames.** JavaScript's error messages are precise and worth taking literally. `Cannot access 'y' before initialization` is a TDZ hit, *not* an undefined variable — the binding exists, you read it too early. `Reduce of empty array with no initial value` names the missing initial value exactly. Turn on async stack traces so a stack that crosses an `await` still shows the originating frame. The message often collapses the whole investigation to one line.
3. **Localize to the smallest failing surface.** Before reaching for heavy instruments, cut the reproduction down. Can you trigger it in a scratch file with three objects instead of the whole app? This is cheap, and it's the precondition for every localization strategy below — a minimal repro is what makes bisection fast.
4. **Choose the instrument the symptom names.** Now, and only now, pick from the [tools panel](./tools.md): ordering surprise → hand-traced queues; wrong captured value → Scope pane; climbing memory → heap snapshot; correct-but-slow → profiler then V8 tracing. Reaching for a tool before steps 1–3 is how engineers spend an hour profiling a bug that a one-line stack read would have solved.

The *why* of this order: steps 1 and 2 are nearly free and each can end the investigation outright; step 3 makes every later tool an order of magnitude faster; step 4 spends the expensive instrument only after the problem is already cornered.

## Localizing the fault

The universal move is bisection — halve the search space — but *what* you bisect is domain-specific here.

- **Bisect the pipeline stage (data bugs).** For a wrong-data bug through a `filter → map → reduce` chain (Level 1), log or breakpoint at each stage boundary and find the first stage where the data is already wrong. A row that's missing after `filter` is a predicate/truthiness bug; a row that's present but mangled after `map` is a transform bug; a wrong total after `reduce` is an accumulator or missing-initial-value bug. You never debug the whole pipeline at once.
- **Bisect the timeline (ordering bugs).** For an event-loop bug, insert labeled logs and reconstruct the three-queue state *at each label* (Level 4). The first point where the actual order diverges from your predicted order is where a callback landed on the queue you didn't expect. Ask at that point: is this a microtask (`.then`, `await`) or a macrotask (`setTimeout`, I/O)? The answer localizes it.
- **Bisect the scope chain (closure/`this` bugs).** Breakpoint inside the misbehaving function and read the Scope pane's Closure section. Compare what it *actually* captured against what you expected — the divergence is the bug. For a `this` bug, check the call site, not the definition: `this` is bound by how the function was invoked.
- **Bisect the prototype chain (lookup bugs).** When a property is wrong or missing, walk the chain explicitly with `Object.getPrototypeOf` and `hasOwnProperty` at each link. The property is either shadowed in a nearer link than you thought or lives in a farther link than a `hasOwnProperty`-based check will reach.
- **Bisect the object graph (leaks).** Three-snapshot comparison, then read the **retainer** path backwards from the leaked object to the GC root. That chain *is* the bisection — each hop toward the root narrows the culprit until you reach the one reference you forgot to release.
- **Bisect the shape population (perf bugs).** For a suspected megamorphic site, reduce the variety of object shapes feeding it and re-measure. If constraining to one shape restores speed, you've localized to an IC-state problem (Level 7), and the fix is to homogenize the shapes or build them up front.

## The hard bugs

The classic nightmares of this domain, and how a staff engineer corners each.

- **Microtask starvation.** A recursive `queueMicrotask` or an unbounded promise chain keeps the microtask queue perpetually non-empty, so the loop *never* reaches the macrotask queue — rendering and input freeze, but no error fires and no single stack looks pathological. Corner it in the Performance panel: the tell is a solid stretch of main-thread work with **no paint or input events** wedged behind it. The fix is to yield to a macrotask (schedule the continuation as a task, not a microtask) so the loop can drain UI work between batches.
- **The loop-closure classic and its modern cousins.** Historically, `var i` in a loop captured one shared binding so every deferred callback saw the final `i`. `let` fixed the textbook case by giving each iteration its own binding — but the *shape* of the bug survives anywhere a closure captures a mutable variable that changes after capture. Corner it by reading the Closure scope at the moment the callback fires and confirming whether it sees a per-iteration binding or a shared one.
- **The invisible leak.** Objects accumulate with nothing on screen to explain it — a `Map` keyed by object with a forgotten `delete`, an event listener never removed, a detached DOM subtree still referenced by a closure. It's a heisenbug of *scale*: fine in a quick manual test, fatal after hours of real use. Corner it by watching a metric that outlives the UI — a `Map`'s `.size`, `process.memoryUsage()`, or the heap-snapshot diff — never by staring at the source, where the leak is genuinely not visible. Confirm the *fix* the same way: after switching to `WeakMap`, the three-snapshot diff must show the objects gone, and a `FinalizationRegistry` log is your proof they were reclaimed.
- **The silent deopt / megamorphic hot path.** Correct code, suddenly slow, with nothing in the algorithm to blame. A read site started seeing a fifth object shape and the IC evicted; or objects built field-by-field trigger a shape transition per instance, and TurboFan keeps deoptimizing. Corner it by profiling to confirm the hot function, then `--trace-deopt` to catch the repeating bail-out, then reduce shape variety and re-measure. The bug is real but lives one layer below the source.
- **The equality edge case.** `NaN !== NaN` breaks a "did this value change?" guard so an update fires forever or never; `+0 === -0` collapses two values you needed to distinguish; global `isNaN("foo")` returns `true` because it coerces first. These produce logic that's wrong only on specific values, so they hide until that value appears. Corner it by testing the guard against exactly `NaN`, `+0`, `-0`, and a coercible string, and reach for `Object.is` / `Number.isNaN` where the edge case is the point.

## False trails

Symptoms in this domain that reliably send people at the wrong cause:

- **"`setTimeout(fn, 0)` runs late — the timer is broken."** It isn't. Zero delay means "queue as a macrotask," which always sits behind every pending microtask. The false trail is blaming the timer or the delay value; the real cause is queue priority. Reasoning from source order instead of queue priority is the single most common misdiagnosis at Level 4.
- **"The object changed, so the code that changed it is buggy."** Often the mutating code is correct — the bug is that two names point at *one* shared object (a reference aliased, or a shallow spread that left a nested object shared). Chasing the mutation site wastes time; the fix is upstream where the sharing was introduced.
- **"`filter` dropped a valid row, so my filter logic is wrong."** Frequently the logic is fine and truthiness is the culprit: a bare `x => x.score` predicate drops rows where score is exactly `0`. The false trail is rewriting the condition; the real fix is testing existence explicitly rather than truthiness.
- **"The method is undefined, so it wasn't defined."** On a prototype-based object, inherited methods are not own properties — a check that only inspects own properties (or an accidental own-property shadow) makes a perfectly present method look missing. Chasing the definition is the wrong trail; walk the chain.
- **"The microbenchmark says X is faster, ship it."** A function that wins in isolation, where the JIT makes optimistic monomorphic assumptions, can lose in production under polymorphic real data. Trusting the microbenchmark as a verdict rather than a lower bound is a false trail that ships a regression.
- **"Memory went up, so the last feature leaks."** Heap can grow legitimately (caches filling, the GC simply not having run yet). The false trail is attribution by recency; the real answer is a three-snapshot diff showing what's *retained across* the suspect cycle, not merely what allocated.

## When to stop debugging

Root-causing is a cost, and a staff engineer knows when to stop paying it and stabilize instead.

Stop root-causing and **mitigate first** when: the bug is actively degrading users (a leak crashing tabs, a starvation freezing input) and you have a cheaper lever than the full fix — cap the cache, bound the promise chain, feature-flag the offending path off. Stop and **roll back** when the failure arrived with a recent deploy and the blast radius is growing faster than your understanding; a clean revert buys you the calm to root-cause in a branch instead of in production. The judgment is simple: if the time-to-understand exceeds the time-to-stabilize, stabilize.

But stabilizing without preserving evidence just guarantees the bug returns unexplained. Before you mitigate:

- **Capture a heap snapshot** of the leaking state — it's the only record of the retainer chain, and it's gone the moment you restart the process.
- **Save a Performance recording** of the jank or starvation; the flame chart can't be reconstructed after you've deployed the fix.
- **Record the exact reproduction and the failing input values** — especially for equality/coercion edge cases, where the bug only appears for specific values (`NaN`, `0`, a particular object shape) you may not stumble on again.
- **Note the engine and version.** V8 optimization behavior is version-bound; a deopt reproduced today may not reproduce after an engine upgrade, so the version is part of the evidence.

Then mitigate. Root-cause from the captured evidence, land the real fix, and only then remove the mitigation — in that order, so users are never the ones absorbing your investigation.

## See also

- [Tools](./tools.md) — the instrument panel these triage moves reach for.
- [Full ladder overview](./high-level-lesson.md) — the ten-level concept map this playbook debugs (this guide has no separate `concepts.md`; the ladder lesson is the conceptual index). Jump to the level a bug lives in: [Level 4 event loop](./lessons/L04-event-loop-simulator.md), [Level 7 inline caches & hidden classes](./lessons/L07-ic-hidden-classes.md), [Level 8 memory & AST](./lessons/L08-memory-leak-ast.md).
- [../event-loop-and-schedulers/_index.md](../event-loop-and-schedulers/_index.md) — the scheduling model behind every ordering and starvation bug here.
- [../garbage-collection/_index.md](../garbage-collection/_index.md) — reachability and collection, the substrate of the leak playbook.
- [../profiling-benchmarking/_index.md](../profiling-benchmarking/_index.md) — the measurement discipline for the correct-but-slow class of bug.
