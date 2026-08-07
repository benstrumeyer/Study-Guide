# Node.js: Debugging at Staff Level

> Most Node bugs aren't in the line you're reading — they're in the loop that scheduled it, the heap that outlived it, or the error surface that swallowed it. Staff-level debugging is knowing which of those three to suspect first.

Debugging Node is unlike debugging a synchronous program because the thing that went wrong and the thing you observe are usually separated in *time*. A promise floated away three requests ago; a listener leaked over an hour; a synchronous JSON parse blocked the loop for 400ms and made an unrelated healthcheck time out. The staff skill is not knowing more stack traces — it's having a disciplined order of suspicion that matches how this runtime actually fails.

## How this layer fails

Node has a characteristic failure vocabulary. Learn to recognize these by their smell:

- **Event-loop starvation.** A single synchronous CPU-bound operation on the main thread — a huge `JSON.parse`, a heavy regex, a synchronous crypto or compression call, a giant `readFileSync` in a request handler — holds the one JavaScript thread for its whole duration. Every callback queued behind it fires late. The symptom is bizarre: *unrelated* endpoints slow down, healthchecks flap, and the slow code isn't the code that looks slow.
- **The floating (unhandled) promise.** A promise created without an awaited `.catch` rejects into the void. Depending on config the process may crash, may warn, or may say nothing while the work silently never completes. The bug manifests as "this operation just doesn't happen sometimes," with no error anywhere.
- **The unhandled `'error'` event.** An `EventEmitter` (a stream, a socket, a server) emits `'error'` with no listener attached — by design, that crashes the process. The stack points at the emitter's guts, not at your missing `.on('error')`.
- **Backpressure ignored.** A Writable can't keep up, `write()` returns `false`, the code ignores it and keeps writing. Memory climbs without bound until the process is OOM-killed. Looks like a memory leak; is actually a flow-control bug (Rung 6).
- **The unbounded-retention leak.** A cache map with no eviction, listeners added but never removed, closures captured in a long-lived callback, timers never cleared. Not an error — just live references you didn't mean to keep. RSS climbs over hours; the floor never returns (Rung 9).
- **File-descriptor / handle exhaustion.** Sockets, file handles, or timers created and never closed. The process runs fine for hours, then abruptly can't open anything. The error ("too many open files") points at whatever unlucky operation happened to be next, not at the leak.
- **Async context loss.** A correlation ID threaded through `AsyncLocalStorage` vanishes because some library broke the async chain (an old-style callback, a misused queue). Suddenly logs for one request scatter across IDs, or land in the wrong one.
- **CJS/ESM and resolution failures.** A circular dependency hands a module a half-initialized version of another (Rung 2), so an export is mysteriously `undefined` at import time but fine later. Or a package's conditional `exports` resolves to the wrong entry point in one consumer.
- **Ordering surprises.** `setTimeout(0)` vs `setImmediate` vs `process.nextTick` vs a resolved promise fire in an order the phase model dictates but intuition doesn't (Rung 4). Code that "works" only because of an accidental ordering breaks when something upstream changes the timing.

## The triage sequence

The first fifteen minutes are about *narrowing the layer*, not fixing anything. Order matters because each step is cheap and rules out a whole category.

**First: is the loop itself blocked?** Look at event-loop delay before anything else. This is the fastest way to split the entire problem space in half. If loop delay is spiking, your pain is *on-thread* — CPU-bound work is starving everything, and no amount of staring at your database will help. If loop delay is flat, the main thread is healthy and the problem is downstream, in I/O, or in memory. One gauge, half the search space gone.

**Second: read the error surface honestly.** Check for unhandled rejections, uncaught exceptions, and unhandled `'error'` events — these are the three surfaces Node lets you silently drop (Rung 7). A diagnostic report or the process logs will show whether the process is crashing-and-restarting versus limping. Many "mystery" Node bugs are simply an error that had nowhere to go. You look here second because it's binary and fast: either there's a swallowed error or there isn't.

**Third: follow one request end to end.** Pull the correlation-ID logs for a single failing request and read the causal sequence in order. This tells you *where* in the call graph time was lost or the flow broke — which downstream was slow, which step never logged its completion (a floated promise), where the latency actually accrued. Only now, with the layer identified and the request traced, do you reach for the heavy tools: a CPU profile if the loop was blocked, comparative heap snapshots if memory is the story, the debugger if it's a pure logic bug.

The discipline is *resisting* the urge to open the debugger first. The debugger is for logic bugs, and you don't yet know it's a logic bug. You spent three cheap steps proving which layer to distrust; that's what makes the expensive step land.

## Localizing the fault

Every good Node debugging move is a bisection — cutting the search space in half rather than reading code linearly.

- **Bisect the layer (the loop-delay cut).** As above: loop delay flat vs spiking splits on-thread CPU problems from everything else. This is the single highest-value bisection in Node because the two halves need completely different tools.
- **Bisect the timeline with two heap snapshots.** For a suspected leak, a snapshot at baseline and one after load turns "memory grows" into "objects of *this class* grew, retained by *this path*." The delta is the bisection; it collapses the whole heap to the one retaining reference.
- **Bisect the async chain.** For a floated promise or lost context, add logging at the boundaries — entry and exit of each async step — and find the step that logs its start but never its finish. The gap between "started" and "never finished" brackets the promise that isn't being awaited or whose rejection is being dropped.
- **Bisect the dependency tree.** For a leak or crash that appeared after a dependency bump, the lockfile diff is your bisection: it names exactly what moved. Pin back to the previous resolved versions and see if the symptom vanishes.
- **Bisect flame-graph width.** A CPU profile *is* a bisection over your call tree — the widest frame is the half of wall-clock time that matters. You recurse into it, ignoring the narrow frames entirely.
- **Bisect with a minimal reproduction.** The classic move: strip the failing path down until it either stops failing (the thing you removed mattered) or reduces to a few lines you can reason about completely. For CJS/ESM resolution and circular-dependency bugs, a two-file reproduction usually exposes the load-order mechanics instantly.

## The hard bugs

**The heisenbug race.** Two async operations interleave; the bug only appears at certain timings, and the moment you attach a debugger or add a `console.log`, the timing shifts and it vanishes. Stepping is useless here — the observation *is* the perturbation. A staff engineer corners it by *not* stepping: add cheap, non-blocking structured logs with monotonic sequence numbers at the suspected interleave points, run under load until it recurs, and reconstruct the ordering from the logs after the fact. You reason about the interleaving from the phase model (Rung 4) rather than trying to catch it live. Often the fix is removing the shared mutable state the race depends on, not "adding a lock."

**The prod-only crash.** Runs for hours in production, never reproduces locally. There's no debugger to attach and no way to recreate it. You corner it by having wired the black box *beforehand* — diagnostic reports on fatal error and uncaught exception (Rung 10), so the death leaves a full-state artifact with stacks and open handles, plus correlation-ID logs for the sequence. You debug it forensically from those two artifacts. If it's a hang rather than a crash, trigger a diagnostic report against the *live stuck* process via a signal and read the open-libuv-handle list — the handle that never closed is usually named right there.

**The slow leak.** RSS climbs over hours; by the time it's obvious, the process is huge and the cause is buried. You corner it with the comparative-snapshot discipline: confirm via the always-on memory gauge that the *floor* is rising (a leak) rather than a wide GC sawtooth (healthy), then take two snapshots bracketing a period of load and follow the retaining path of the object class that grew. The retaining path is the whole game — it points at the unbounded cache, the accumulated listener, or the timer you never cleared. The trap is fixing what you *think* leaks instead of what the retaining path *proves* leaks.

**The event-loop blocker.** One endpoint is fine in isolation but under load the *whole server* gets sluggish and healthchecks flap. The blocker is a synchronous CPU operation hiding in what looks like innocent code — parsing a large payload, a catastrophic-backtracking regex on user input (ReDoS, Rung 10), a synchronous crypto/compression call. You corner it by correlating a loop-delay spike with a CPU profile taken *during* the spike: the surprisingly wide frame is your blocker. The fix is architectural — move the work off-thread to a worker (Rung 8) or make it streaming — not "optimize the function."

**The backpressure OOM.** Memory climbs under load and the process gets OOM-killed, looking exactly like a leak but heap snapshots stay clean. The tell is that the growth is in buffered data, not retained JS objects, and it tracks throughput. You corner it by auditing the write path for an ignored `write()` return value and a missing `'drain'` wait, or a bare `pipe` that should be `pipeline` (Rung 6). The proof is showing memory stays flat when you honor backpressure and blows up when you don't.

## False trails

- **"Memory is growing, so it's a leak."** Often it's the healthy GC sawtooth (memory climbs, then drops on collection) or ignored backpressure buffering data. Chasing it as a retention leak with heap snapshots wastes hours because the snapshots stay *clean* — the memory isn't in retained JS objects at all. Confirm the *floor* is rising before you commit to the leak hypothesis.
- **"The stack trace points at this library, so the bug is in the library."** For an unhandled `'error'` event or an uncaught exception, the stack points at the *emitter* or the throw site, not at your missing handler or the real cause upstream. The library is usually the messenger.
- **"This endpoint is slow, so this endpoint's code is slow."** Under event-loop starvation, the slow endpoint is the *victim*, not the culprit — some *other* synchronous operation blocked the loop and delayed everyone. Profiling the innocent endpoint finds nothing.
- **"It got faster after my change."** Without a load test and before/after profiles, "feels faster" is a placebo — you may have measured cache warmth, GC timing, or noise. If the guilty flame-graph frame didn't narrow, you didn't fix the thing.
- **"The export is undefined, so the import path is wrong."** In a circular dependency the path is fine — you're seeing a half-initialized module because of load order (Rung 2). Renaming files and fixing imports chases the wrong thing.
- **"CPU is low, so it's not a CPU problem."** A single-core JavaScript thread can be fully blocked while overall machine CPU looks modest, because the *other* cores are idle. Loop delay, not host CPU, is the honest signal.

## When to stop debugging

Root-causing is a luxury of a stable system. When users are down, a staff engineer switches from *understand* to *stabilize* — and the judgment of *when* is what separates staff from senior.

**Mitigate first when the bleeding is active.** If the loop is wedged, memory is spiraling toward an OOM kill, or errors are cascading, you stop investigating and restore service: restart or roll back the process, shift traffic, disable the offending feature flag, or scale out to absorb the load. A crashing Node process that a supervisor restarts cleanly (Rung 7's "crash and restart is often correct") is frequently the *right* interim state — an unhandled programmer error should take the process down, not be papered over.

**Roll back first when a deploy correlates with the onset.** If the symptom started at a deploy or a dependency bump, roll back *before* root-causing. The lockfile diff and the reverted code will still be there to study once service is restored; the users won't wait for your analysis.

**Preserve evidence while you stabilize — this is the part people skip.** Before you kill or roll back, capture the perishable state, because a restart erases it forever in Node. Grab a diagnostic report (or one is already waiting if you wired report-on-signal), pull a heap snapshot if memory is the story, and save the correlation-ID logs for the window. *Then* restart. The discipline is: stabilize the users, but not before you've photographed the crime scene, because the reproduction you're destroying may be the only one you'll ever get.

**Resume root-causing from the artifacts, calmly, after stability.** With service restored and evidence in hand, you do the real analysis offline — from the report, the snapshots, and the logs — instead of under incident pressure with users watching. The staff move is refusing the false choice between "fix it now" and "understand it": you stabilize now *and* preserve enough to understand it later.

## See also

- [Tools](./tools.md) — the instrument panel these moves depend on
- [Concepts ladder](./concepts.md) — the rungs referenced throughout
- [Errors and resource lifecycle](./lessons/L07-errors-and-resource-lifecycle.md) · [Event loop and phases](./lessons/L04-event-loop-and-phases.md) · [Memory, profiling, performance](./lessons/L09-memory-profiling-and-performance.md)
- Sibling guides: [../debugging/_index.md](../debugging/_index.md) · [../incident-response/_index.md](../incident-response/_index.md) · [../event-loop-and-schedulers/_index.md](../event-loop-and-schedulers/_index.md)
