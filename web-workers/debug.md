---
title: "Web Workers — Off-Main-Thread Compute: DEBUGGING"
tags: [web-workers, javascript, performance, debugging, study-guide]
---

# Web Workers: Debugging at Staff Level

> Debugging across a thread boundary is debugging with one eye closed — the bug is usually in the *seam* between contexts, not inside either one, and the seam is exactly what your default tooling can't see.

Most worker bugs are not compute bugs. The compute usually works — you tested it as a plain function before you moved it. The bugs live in the boundary: the copy that should have been a transfer, the message that arrived out of order, the buffer that got neutered under you, the handler that was never registered because the worker died on load. This playbook is about diagnosing that seam, in order, under time pressure, without thrashing. It assumes you know the model in [./concepts.md](./concepts.md) and can drive the instruments in [./tools.md](./tools.md).

---

## How this layer fails — a taxonomy

The characteristic failure modes of worker code, from most common to most exotic:

- **The dead-on-arrival worker.** The worker script 404s, fails CSP, or throws during top-level module evaluation before it registers `onmessage`. From the main thread this is indistinguishable from a worker that received your message and is "thinking" — you post, and nothing ever comes back. The single most common worker bug wears the costume of a hang.

- **The silent clone.** You meant to transfer a buffer but forgot the transfer list, so `postMessage` deep-copies megabytes on the main thread, synchronously, before it returns. The app still *works*; it's just mysteriously janky in exactly the place you "moved off the main thread." The offload is a lie and the profiler is the only witness.

- **The neutered buffer.** You transferred a buffer *and then kept using it* on the sender side. Its `byteLength` is now 0 and reads throw or return garbage. Classic when the same buffer is transferred to a worker *and* referenced by main-thread rendering code that ran a tick later.

- **The uncloneable payload.** You put a class instance, a function, a DOM node, or a `Proxy` into a message. Either it throws `DataCloneError` synchronously on send, or — nastier — the data copies but the *methods vanish*, so the receiver gets a shape-correct object whose behavior is silently gone.

- **The lost error.** A throw inside the worker with no `onerror` handler and no in-worker try/catch simply disappears. The main thread waits forever for a reply that will never come, with zero signal.

- **The out-of-order / mismatched response.** With many messages in flight and no correlation IDs, response B gets matched to request A. The result is *plausible-but-wrong* output — the worst kind, because nothing crashes.

- **The data race (shared memory only).** Two threads touch the same `SharedArrayBuffer` location without `Atomics`, producing torn reads or lost writes. Non-deterministic, timing-dependent, and gone the moment you attach a debugger.

- **The isolation regression.** `SharedArrayBuffer` was available in dev and is `undefined` in prod because a header got stripped in deployment. Not a code bug at all — an infrastructure bug wearing a code bug's clothes.

- **The pool pathologies.** Head-of-line blocking (one giant task starves a worker's queue), leaked workers (spawned, never terminated), and starvation (a dispatch bug leaves tasks queued while workers sit idle).

---

## The triage sequence — the first fifteen minutes

Order matters because it is cheapest-and-most-likely first, and because each step's answer changes which step you do next. Do not skip ahead; the expensive steps assume the cheap ones already came back clean.

**First: is the worker alive?** Open the Sources panel and look for the worker target. Does it exist? Did it throw on load? Is `onmessage` registered? This is first because a dead/errored worker is the most common failure *and* the cheapest to check, and because every downstream theory ("my message is malformed," "my protocol is wrong") is a waste of time if the worker never ran. Ten seconds here saves an hour there. Evaluate `self` in the worker's console context — if you can't, stop; you have a load problem, not a messaging problem.

**Second: is the work on the right thread?** Record the interaction in the Performance panel and answer one binary question — during the jank, is the *main thread* busy or idle? If the main thread is busy, your offload isn't happening (or the serialization cost is landing on main before `postMessage` returns). If the main thread is idle and it still feels broken, the problem is after the reply — delivery, rendering, or a second synchronous step. This is second because it cheaply partitions the entire remaining search space into "the offload is broken" vs. "the offload works and the problem is elsewhere."

**Third: where in the round-trip is the time?** Only now, having confirmed the worker lives and the threads are or aren't overlapping correctly, do you decompose the latency with User Timing marks: serialize → queue-wait → compute → serialize-back → deliver. This is third because it's the most work to set up and it only makes sense once you know the worker is actually participating. The phase that dominates dictates the fix, deterministically: compute → parallelize; serialization → transfer or share; queue-wait → resize/unblock the pool.

The discipline is: **liveness, then thread attribution, then phase attribution.** Each answer is a fork that makes the next question smaller.

---

## Localizing the fault — cutting the search space in half

The worker boundary gives you natural bisection lines the way a network gives you the client/server split. Use them.

- **Bisect at the boundary itself.** The first cut is always "does the bug survive without the worker?" Run the exact worker function inline on the main thread. If the bug persists, it's a *compute* bug and the worker is a red herring — debug it with ordinary tools, no thread confusion. If the bug *vanishes*, it lives in the seam: serialization, ordering, transfer, or lifecycle. This one test eliminates half of all possible causes in thirty seconds and, crucially, tells you which *kind* of tool to reach for next.

- **Bisect the payload to isolate a clone failure.** When a message won't send or arrives malformed, binary-search the object: send half its fields, then a quarter, until the offending property reveals itself. Uncloneable values (a function, a class instance, an accidental DOM reference on an object) hide in large payloads and are invisible by inspection. Halving the payload finds them faster than reading the code.

- **Bisect the message stream to find an ordering bug.** If output is plausible-but-wrong under load, drop concurrency to exactly one in-flight message at a time. If the bug disappears at concurrency 1, it's a correlation/ordering bug (you're matching responses to the wrong requests), not a compute bug. Then reintroduce concurrency until it returns — the threshold tells you about your queue depth and correlation logic.

- **Bisect the pool down to one worker.** Pool misbehaving? Shrink it to a single worker. If the bug persists at size 1, it's in the *task logic*. If it only appears at size >1, it's in the *dispatch/scheduling* — a race in your idle-tracking, head-of-line blocking, or shared state between what should be independent tasks. This cleanly separates "the work is wrong" from "the orchestration is wrong."

- **Bisect isolation by header, not by code.** For `SharedArrayBuffer`-undefined bugs, don't touch your JS. Compare the document's actual response headers (Network panel) between the working and broken environments. The diff is almost always a single stripped header (COOP or COEP) or a subresource missing CORP. You're bisecting *deployments*, not code paths.

---

## The hard bugs

**The phantom hang (dead worker masquerading as slow work).** You post and nothing returns. The nightmare is that it looks identical to legitimate long compute, so people "wait a bit longer" and add timeouts instead of looking. A staff engineer refuses to treat silence as slowness: the *first* move is Sources → is the target alive and did it error on load — not adding a timeout. Corner it by giving the worker a heartbeat: on load, before any real work, have it post a `ready` message. If you never get `ready`, the worker died during initialization and no amount of message debugging will help. The heartbeat converts an ambiguous silence into an unambiguous "it never started."

**The silent serialization tax (the offload that isn't).** The app works but janks exactly where you offloaded, because you're cloning a large payload instead of transferring it — the copy lands synchronously on the main thread before `postMessage` returns, so the profiler shows main-thread time *labeled as `postMessage`* even though you "moved the work away." Corner it by bracketing the send with User Timing marks and watching the gap: a `postMessage` that scales with payload size is a clone; a transfer is near-constant regardless of size. The fix (transferables, [./lessons/L05-transferables-messagechannel-and-zero-copy.md](./lessons/L05-transferables-messagechannel-and-zero-copy.md)) is easy; *seeing* it is the whole battle, because source code for clone and transfer look nearly identical — the difference is one array argument.

**The data race in shared memory (the heisenbug).** Two threads touch the same `SharedArrayBuffer` slot without `Atomics`; you get torn reads or lost writes intermittently, on some machines, sometimes. It is the textbook heisenbug: attach a debugger and it vanishes, because the breakpoint serializes the threads that were racing. A staff engineer does *not* try to catch it in the act. Instead you reason about it structurally: enumerate every unsynchronized access to shared memory and treat each as guilty until proven atomic. You reproduce it by *adding* contention (tighten the loop, add threads) rather than reducing it, and you fix it by making every cross-thread access go through `Atomics` ([./lessons/L09-shared-memory-atomics-and-cross-origin-isolation.md](./lessons/L09-shared-memory-atomics-and-cross-origin-isolation.md)). You verify the fix by *failing to reproduce under maximum contention*, not by "it worked once." Debuggers are the wrong tool for this class; correctness comes from the structure, not from watching.

**The prod-only isolation failure.** `SharedArrayBuffer` works on localhost and is `undefined` for real users. It is prod-only because your dev server sets COOP/COEP but your CDN, proxy, or a well-meaning security middleware strips or overrides them in production — or a third-party embed you only load in prod poisons the isolation. Corner it by checking `self.crossOriginIsolated` *in the field* (log it to telemetry at startup) and diffing the document's response headers between environments. This bug is only hard if you assume it's a code bug; the instant you treat it as a deployment/header diff it collapses in minutes. The trap is spending hours re-reading correct `Atomics` code.

**The correlation mismatch (plausible-but-wrong under load).** With several messages in flight and no request IDs, the main thread pairs response B with request A. Nothing throws; the output is just subtly, non-deterministically wrong, and only under concurrency. A staff engineer corners it by dropping to concurrency 1 (bug vanishes → confirmed ordering bug, not compute) and then inspecting the correlation logic — which usually reveals there *is* no correlation logic, just an implicit assumption that replies arrive in send order, which workers never guarantee. The fix is the correlation-ID envelope you should have had from the start ([./tools.md](./tools.md), "Setup that pays rent").

---

## False trails — symptoms that point at the wrong cause

- **"The worker is slow" → usually the worker is *dead*.** A total absence of response reads as slowness and sends people optimizing compute that never ran. Check liveness before you touch performance.

- **"`postMessage` is slow" → the *payload* is slow, not the messaging.** The time labeled `postMessage` is almost always structured-clone cost, which is a property of what you sent, not of the API. Chasing "faster messaging" is futile; shrinking or transferring the payload is the actual lever.

- **"The worker made it slower" → the serialization cost, not the threading, is the tax.** People conclude "workers are overhead, revert to main thread" when the real finding is "I cloned instead of transferred" or "the task was too small to amortize the round-trip" ([./lessons/L06-when-offloading-helps-vs-hurts.md](./lessons/L06-when-offloading-helps-vs-hurts.md)). The threading wasn't the problem; the boundary crossing was.

- **"My `Atomics` logic is wrong" → cross-origin isolation is off.** When shared-memory code breaks in one environment, the instinct is to re-audit the concurrency logic. Nine times in ten the logic is fine and `crossOriginIsolated` is `false`. Verify isolation *before* debugging atomics.

- **"The main thread looks idle, so the app is fine" → the *worker* is the bottleneck.** A clean main-thread flame chart feels like success, but a worker grinding for five seconds is invisible there and is ruining the user's experience. Idle main thread is necessary, not sufficient — profile the worker lane too.

- **"It's a race, I need more logging" → the logging changes the timing.** Adding `console.log` around a shared-memory race often makes it disappear (I/O reorders and slows the threads just enough), "confirming" a fix that fixed nothing. Structural reasoning beats print debugging for timing bugs.

---

## When to stop debugging — mitigate first

There is a moment where continuing to root-cause is the wrong call, and a staff engineer recognizes it. Stop root-causing and stabilize when:

- **The failure is a heisenbug in production and you have a fallback path.** For a shared-memory race or an isolation regression that's actively degrading real users, flip to the main-thread fallback (you built one — [./concepts.md](./concepts.md), Rung 10 graceful degradation) *now*. The fallback is slower but correct and un-janky. Restore the user experience first; root-cause the race in a controlled environment where you can add contention deliberately, not on live traffic.

- **The bug is an isolation/header regression.** These are deployment problems. The fix is a config change, and the right move is often to roll back the deployment that stripped the header rather than to hot-patch code around a missing capability. Rolling back restores isolation instantly; debugging *why* the CDN stripped COEP can happen after users are safe.

- **A pool is leaking or spinning and memory/CPU is climbing.** Don't debug the leak in prod while it grows. Cap the pool, force-terminate and recreate workers on a threshold, or disable the offload and fall back — stabilize the resource curve, then find the leak offline with the Task Manager.

**Preserving evidence while you stabilize.** The reason people resist mitigating is fear of losing the repro. So preserve deliberately, *then* mitigate: capture a Performance recording of the failing interaction and save the trace file; snapshot the failing environment's response headers; dump the last N message envelopes (with their IDs, timestamps, and byte sizes — which is exactly why you log them) so the ordering is reconstructable after the fact; note the device, browser, and `crossOriginIsolated` value from telemetry. With the trace, the headers, and the message log in hand, you can root-cause from artifacts and let the fallback protect users in the meantime. Mitigation and investigation are not in tension when you've captured evidence first — that capture *is* the staff move.

---

## See also

- [./tools.md](./tools.md) — the instruments this playbook drives, and the "setup that pays rent" that makes these bugs debuggable at all
- [./concepts.md](./concepts.md) — the model every diagnosis here rests on
- [./lessons/L04-structured-clone-and-the-serialization-toll.md](./lessons/L04-structured-clone-and-the-serialization-toll.md) — the clone cost behind half these failure modes
- [./lessons/L09-shared-memory-atomics-and-cross-origin-isolation.md](./lessons/L09-shared-memory-atomics-and-cross-origin-isolation.md) — races and the isolation regressions
- [../debugging/_index.md](../debugging/_index.md) — the general discipline of systematic, hypothesis-driven debugging
- [../concurrency/_index.md](../concurrency/_index.md) — races, atomics, and shared-state reasoning beyond the browser
- [../web-performance/_index.md](../web-performance/_index.md) — the main-thread responsiveness these bugs threaten
