# JavaScript — Debugging at Staff Level

> The language's failures cluster around a handful of engine truths — coercion, capture-by-reference, `this`-binding, and the event loop — and a staff engineer debugs by knowing which truth a symptom implicates before touching a line.

Debugging JavaScript badly means poking at symptoms until they move. Debugging it well means recognizing that the surprising behavior is almost never random — it is one of a small, knowable set of engine truths from the [concepts ladder](./concepts.md) asserting itself. A value came back `undefined`, an order was wrong, a comparison lied, memory grew: each of those has a *characteristic cause* in this language, and the staff engineer's edge is a fast, disciplined mapping from symptom to the rung that explains it. This playbook is that mapping, plus the judgment about when to stop explaining and start stabilizing.

---

## How this layer fails

JavaScript has its own failure vocabulary. These are the shapes that recur, and naming them is half the fix:

- **Coercion surprises.** A comparison or branch does the "wrong" thing because the engine silently converted types ([Rung 2](./lessons/L02-coercion-truthiness-and-equality.md)). `"" == 0` is true, `[] == ![]` is true, a numeric input arrives as a string and `+` concatenates instead of adds, an empty array is truthy so a guard never fires. The bug is real logic executing on values that were quietly transformed underfoot.
- **`undefined`-and-`null` propagation.** The single most common runtime crash is `Cannot read properties of undefined (reading 'x')`. A value was missing, wasn't guarded, flowed three layers deep, and threw far from where it went wrong. The throw site is a symptom; the *origin* is upstream.
- **Capture-by-reference bugs.** A closure shares a live binding, not a snapshot ([Rung 4](./lessons/L04-closures-and-captured-state.md)). The classic `var`-in-a-loop that logs the final index everywhere, the stale-closure that reads an old value long after it changed, the handler that all point at the same mutated object.
- **`this` came untethered.** A method passed as a callback loses its receiver ([Rung 5](./lessons/L05-objects-prototypes-and-this.md)), so `this` is `undefined` or the global object and everything downstream is wrong. Arrow-vs-regular-function confusion is the usual trigger.
- **Async ordering and timing.** Code runs in an order you didn't expect because microtasks drain before macrotasks ([Rung 7](./lessons/L07-the-event-loop-and-async-control.md)). State is read before an `await` resolves, two async flows interleave, a `setTimeout(…, 0)` fires *after* a chain of `.then`s you assumed came later.
- **Swallowed failures.** An error is thrown into a promise no one awaits, or caught by a `try/catch` that logs nothing, or a rejection with no handler ([Rung 9](./lessons/L09-errors-immutability-and-robustness.md)). The program limps on in a corrupt state and the *real* failure is invisible.
- **Shared-mutable-state corruption.** Objects are passed by reference, so a function you thought was reading mutated a caller's data — or a `const` object was frozen shallowly and a nested field changed anyway.
- **Floating-point and numeric drift.** `0.1 + 0.2 !== 0.3`, an integer past `Number.MAX_SAFE_INTEGER` silently loses precision, money math accumulates rounding error ([Rung 10](./lessons/L10-memory-gc-and-the-runtime-model.md)).
- **Slow, silent memory growth.** Not a crash but a creep: retained closures, uncleared timers, unbounded caches, detached DOM nodes. The tab or process degrades over hours.

---

## The triage sequence — the first fifteen minutes

Order matters because each step either localizes the fault or rules out an entire failure family, cheapest first:

1. **Read the actual error and the full stack, top frame first — and don't stop at frame one.** The top frame is *where it threw*, which for `undefined` propagation is rarely *where it went wrong*. Note the error *type*: a `TypeError` about reading a property screams missing-value-upstream; a `ReferenceError` screams TDZ or a typo/scope miss ([Rung 3](./lessons/L03-scope-hoisting-and-the-tdz.md)); a rejection with no stack screams swallowed-async. The class of error is a signpost to which rung to suspect.
2. **Establish reliable reproduction.** Can you make it happen on demand? A bug you can trigger is nearly solved; a bug you can't is a research project. Pin down the exact input and environment (browser? Node? which version? a specific user's data?), because "prod only" is itself a diagnostic clue (see below).
3. **Ask "value or timing?" before anything else.** This one fork saves the most time. If the *value* is wrong but the program flows correctly, suspect coercion, a bad input, or shared-state mutation — and reach for the console and debugger. If the *order or presence* is wrong — something is `undefined` that shouldn't be, or logs interleave strangely — suspect the event loop and async, and reach for pause-on-exception with async stack traces. Chasing a timing bug with value tools (and vice versa) is the classic wasted afternoon.
4. **Inspect state at the symptom, then walk upstream.** Set a breakpoint (conditional, on the wrong value) at the throw or the bad branch. Confirm the value is wrong *here*. Then move up the call stack, frame by frame, asking "was it already wrong when it arrived?" This is a binary search through the call chain, not a linear crawl from the top.
5. **Check what changed.** If it worked yesterday, the fastest root cause is often the diff — a dependency bump, a data shape change, a config flag. Don't reason from scratch about code that was fine until a known moment.

The *why* of this order: you rule out the free stuff first (reading the error), you make the bug repeatable before you invest in it, and you classify it (value vs timing) *before* choosing tools, because the wrong toolset makes the right bug invisible.

---

## Localizing the fault — cutting the search space in half

JavaScript gives you several natural bisection planes; the skill is picking the one that halves *your* uncertainty:

- **Bisect the call chain, not the source file.** The stack is your search space. Confirm the value is wrong at the symptom, correct at the entry point, and then binary-search the frames between: check the middle frame, and depending on whether the value is already corrupt there, discard the upper or lower half. Three or four probes localizes a fault buried ten frames deep.
- **Bisect the data pipeline.** For a transform chain (`parse → normalize → validate → render`), log or breakpoint the value *between each stage* and find the first stage whose output is wrong. The bug is in that stage or its input. This turns a whole pipeline into a single suspect box.
- **Bisect across the `await` boundaries.** For async bugs, the yield points are the natural cut lines. Inspect state immediately before and immediately after each `await`. State that's correct before and wrong after means something *else* ran in the gap (an interleaving) or the awaited result itself is wrong.
- **Bisect history with `git bisect`.** When "it worked before," let the version-control history do the search — bisect commits against a reproduction script until you find the one that introduced it. This is often faster than reading any code, because it answers "which change" directly.
- **Bisect the input.** Shrink the failing input until it's minimal. If a 10,000-row dataset triggers a bug, does the first half? The first row? A minimal reproduction frequently makes the cause self-evident and always makes the fix verifiable.
- **Toggle to isolate.** Comment out or feature-flag halves of the behavior. If disabling the retry logic makes the leak vanish, the retry logic owns it. Coarse but decisive.

---

## The hard bugs

The nightmares of this domain, and how a staff engineer corners each:

- **The race condition / interleaving.** Two async flows touch shared state and the outcome depends on which resolves first — so it's right 95% of the time and wrong under load or on a slow network. Cornering it: stop trying to catch it live (a breakpoint changes the timing and hides it). Instead *reason* about it — find every piece of state read on one side of an `await` and written on the other, because that read-across-a-yield is where interleaving corrupts. Reproduce deterministically by artificially delaying one side (a controlled timer) to force the losing order every time, then fix by removing the shared mutable state or serializing access (an async lock, a single-flight guard, or an `AbortController` to cancel the stale flow).
- **The stale closure.** A function captured an old binding and keeps reading it long after the world moved on — endemic in event handlers, `setInterval` callbacks, and React hooks with missing dependencies. Cornering it: use the debugger's **scope pane** to *see* the captured environment — the closure section shows you exactly which stale value it's holding. The fix is to capture the fresh value (recreate the closure, pass current state explicitly, or use a ref/latest-value pattern) rather than the binding.
- **The prod-only bug.** Works locally, fails in production. The cause is almost always an *environmental* difference the code implicitly depends on: minification renaming something the code inspected by name, a different Node/browser version, real network latency exposing a race, timezone or locale differences, a data shape that only occurs at scale, or dead-code elimination removing something with a side effect. Cornering it: stop trying to reproduce locally by luck and instead *enumerate the differences* between environments, then reproduce each one deliberately (throttle the network, switch locale, run the production build locally, feed production-shaped data). Production error telemetry with source maps is what points you at the frame.
- **The Heisenbug that a log fixes.** Adding `console.log` makes it disappear. This is a timing bug in disguise — the log's cost shifted the schedule enough to change which task won a race, or you were logging a mutable object and the *console's* async serialization read it at a different moment than your code did. Cornering it: don't trust that the log "fixed" it; treat the sensitivity to logging as *proof* it's a timing/mutation bug and switch to reasoning about the async ordering, or snapshot the value synchronously (a structured clone or a primitive copy) at the exact instant instead of logging a live reference.
- **The slow leak.** Memory creeps and the app degrades over hours with no crash and no stack. Cornering it: never guess — use the **three-snapshot heap technique** (snapshot, run a full user cycle, snapshot, repeat, compare) to find what survives a cycle that should have died, then follow the **retainer path** back to the GC root. The culprit is almost always one of the known roots: a closure held by a long-lived listener, an uncleared timer, an unbounded cache, or a detached DOM node ([Rung 10](./lessons/L10-memory-gc-and-the-runtime-model.md)). The fix is teardown (remove the listener, clear the timer, bound the cache) or a weak reference so the object stays collectable.
- **The floating-point drift.** A total is off by a cent, a comparison that should be equal isn't. Cornering it: recognize the smell instantly — any `===` on computed decimals, any money in `Number`, any integer beyond the safe range. Compare with an epsilon, work in integer minor units (cents), or use `BigInt` past the safe-integer boundary. The bug isn't in your logic; it's in the assumption that `number` is a real number.

---

## False trails

Symptoms that reliably point people at the wrong cause — recognize them and don't take the bait:

- **The throw site is not the bug site.** `Cannot read properties of undefined` fingers the line that *read* the property, but the value went missing somewhere upstream. Debugging the throw line in isolation is the single most common wasted effort in JavaScript. Always walk up.
- **"Adding a log fixed it."** It didn't fix it; it *hid* it by perturbing timing. You now have a lurking race, not a solved bug. Treat the log-sensitivity as evidence, not victory.
- **Blaming the framework or the runtime.** React, the bundler, Node, the engine — all are vastly more tested than your code. When you're sure the bug is in the library, it is almost always in *your* interaction with it: a missed dependency, a mutated prop, a misused lifecycle. Suspect your own frames first (this is why blackboxing the vendor frames pays off).
- **The `==`/`===` red herring in reverse.** People "fix" a coercion bug by switching operators until it passes, without understanding *which* coercion happened — so the fix is a coincidence that breaks on the next input. Understand the abstract-equality steps that produced the result; don't shotgun operators.
- **`this` is `undefined` "for no reason."** There is always a reason, and it's the call site, not the definition. The trail that says "the method is broken" is false; the method is fine, it was called detached from its receiver.
- **"It's a memory leak" when it's just cache growth.** Not all growth is a leak — an intentional-but-unbounded cache *looks* identical in a snapshot. The retainer path distinguishes "leaked" from "legitimately retained but never evicted"; the fix for the latter is a bound, not a bug hunt.
- **The intermittent bug blamed on "flakiness."** Intermittent almost always means *timing-dependent*, which means a race or an ordering assumption — a real, findable bug, not cosmic noise. Labeling it "flaky" and retrying is how a corruptible race survives to production.

---

## When to stop debugging

Root-causing is a cost, and a staff engineer knows when the cost exceeds the value of the answer *right now*. The trigger to stop and stabilize:

- **When users are actively harmed and you have a mitigation, mitigate first.** If a bad deploy is throwing for everyone, the correct first move is to **roll back**, not to understand. A known-good previous state restored in two minutes beats a perfect root cause found in two hours while the incident burns. Root-cause *after* the bleeding stops, from the safety of a reverted system.
- **When the fix is riskier than the symptom, contain instead.** For a slow leak that only bites after many hours, a scheduled restart or a raised memory ceiling buys you the daylight to fix it properly without shipping a rushed change into a hot system.
- **When you've spent your time budget without converging, change altitude.** If forty-five minutes of stepping hasn't localized it, stop poking and go coarse: bisect history, minimize the input, or add structured telemetry and wait for the next occurrence. Grinding the same approach past the point of progress is a sunk cost.

The staff discipline is that **stabilizing must not destroy the evidence.** Before you roll back or restart, *preserve the crime scene*: capture a heap snapshot or CPU profile of the sick process, save the failing input and the request id, screenshot or export the error telemetry, note the exact deploy/version and timestamps. A rollback that discards the only reproduction turns "fixed for now, root-caused tomorrow" into "it'll be back and we still won't know why." Mitigate the user's pain immediately; keep enough of the wreckage to explain it later. That two-track move — stop the harm, save the evidence — is the difference between an incident you *survive* and one you actually *learn from*.

---

## See also

- [Tools: the instrument panel](./tools.md) — the debugger, profiler, and heap tools this playbook drives.
- [Concepts ladder](./concepts.md) — the engine truths each failure mode traces back to.
- [Debugging](../debugging/_index.md) — the general, language-agnostic discipline of systematic debugging.
- [Event loop and schedulers](../event-loop-and-schedulers/_index.md) — the queue model behind every async ordering and race bug.
- [Garbage collection](../garbage-collection/_index.md) — the reachability model behind leak hunts and retainer paths.
