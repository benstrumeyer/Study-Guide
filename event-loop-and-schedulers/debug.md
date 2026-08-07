# The Event Loop & Schedulers: Debugging at Staff Level

> The playbook for when the loop misbehaves — every freeze, jank spike, starved health check, and "why did that fire in that order" is one of a small, knowable set of failure modes, and this is the ordered, evidence-first way a staff engineer corners each one without flailing.

The loop debugs badly with intuition because it fails *silently and by omission*: nothing throws, nothing logs, the thread just quietly makes everyone wait. So the discipline here is the opposite of "read the stack trace." It's: name the failure class first, look at the cheapest gauge that distinguishes classes, and only then descend. The [concepts.md](./concepts.md) model is your map; [tools.md](./tools.md) is your instrument panel; this is the route you walk with both in hand.

## How this layer fails

The loop has a small vocabulary of failure, and almost every real incident is one of these. Learn the taxonomy and half your debugging is just classification.

- **The synchronous hog.** One callback runs too long — a big parse, a catastrophic-backtracking regex, a giant synchronous loop, an accidental `readFileSync` in a request path. Run-to-completion means the loop can't do *anything* until it returns: no tasks, no microtasks, no rendering, no I/O. In the browser this is a frozen tab and dropped frames; in Node it's spiking p99 and timed-out health checks. This is the most common failure and the easiest to locate once you accept it exists.

- **The self-refilling queue (microtask / nextTick starvation).** You technically yield — your callback returns — but you enqueue new work into a queue that drains before everyone else's. A recursive `Promise.resolve().then(...)` or `queueMicrotask` chain starves tasks and rendering in the browser; recursive `process.nextTick` starves I/O in Node. The tell that distinguishes this from the hog: the **call stack is empty the whole time**, no single callback is long, and the profiler shows thousands of tiny slivers instead of one fat block. The loop is spinning furiously and reaching no one.

- **Death by a thousand small tasks.** No single task crosses the 50ms long-task line, but they arrive so densely the loop never gets a rendering opportunity or never drains the input queue. Invisible to the Long Tasks API (each one is "fine"), lethal to responsiveness in aggregate. Common with chatty observers, per-item timers, or an over-eager scheduler.

- **Timer and interval drift under load.** `setTimeout`/`setInterval` delays are floors, not promises. Under a busy loop your "every 1s" poll fires late and bunches; a naive `setInterval` doing more work than fits in its period silently overlaps or backs up. Presents as "the timer is wrong" when the real cause is the loop couldn't reach it.

- **Phase-ordering surprises (Node).** `setImmediate` vs `setTimeout(0)` flips depending on whether you're at top level or inside an I/O callback; a callback lands a phase later than you expected; `process.nextTick` jumps ahead of a promise you thought would win. These are correctness bugs that hide until a specific scheduling context triggers them — the classic "works in tests, wrong in the I/O path."

- **Ordering / promise races.** Two async chains resolve in an order you didn't intend — a cache write that lands after the read that should have seen it, an event emitted before its listener attaches, an `await` that reorders work you assumed was sequential. Not a performance failure at all; a *causality* failure that the loop's queue rules make deterministic-but-unintuitive.

- **Starved specific work amid a healthy-looking loop.** The loop is busy and utilization looks reasonable, but one particular job — a health check, a heartbeat, a low-priority render — never gets served because higher-priority work keeps arriving. The system reports "healthy" on every gauge except the one that's dying.

## The triage sequence

The first fifteen minutes are about **classification, cheapest gauge first** — not root cause. You are trying to place the incident in the taxonomy above, because the class dictates every later move.

1. **First: which runtime, and is the loop itself the victim?** Browser or Node changes the whole toolset. In Node, your very first gauge is **event-loop-delay p99** — is the loop actually lagging, or is the pain downstream (slow DB, exhausted pool) with a perfectly healthy loop? In the browser, your first gauge is a **tight Performance recording** around the one reproducing interaction. You look here first because it's the cheapest signal that splits "the loop is stalled" from "the loop is fine and something else is slow" — and those two lead opposite directions. Chasing a profiler before this split is how people burn an hour profiling a healthy loop.

2. **Second: hog or refill?** If the loop is stalled, the single most valuable distinction is one long block versus a swarm of slivers. Look at the flame chart / profile shape. **One fat block = synchronous hog** → find the function. **Empty stack, thousands of tiny entries, no single long task = self-refilling queue** → find who's re-enqueuing. You do this second because it's a binary that eliminates half the taxonomy in one glance, and the two halves need completely different tools (a CPU profile for the hog; queue/scheduling reasoning for the refill).

3. **Third: is it CPU or waiting?** In Node, read **event-loop-utilization**. Pegged near 1.0 = CPU-bound, the fix is off-loop work or fewer cycles. Low utilization but bad latency = you're waiting on something downstream and scaling Node is the wrong lever. You defer this to third because it only matters once you know the loop is involved — but it's the check that prevents the most expensive wrong decision (scaling the wrong tier).

The ordering logic in one line: **runtime → is the loop the victim → hog vs refill → cpu vs wait.** Each step is cheaper than the next and eliminates whole branches, so you never pay for a profile or a trace until the coarse gauges have earned it.

## Localizing the fault

Once classified, the game is bisection — cutting the search space in half — and the loop offers some domain-specific scissors.

- **Bisect by disabling scheduled work, not by reading code.** The loop's culprits are usually *scheduled*, so silence schedulers in halves: disable half your timers/intervals/observers/animation callbacks and see if the stall survives. A janky dashboard with twelve widgets: cut six, is it smooth? The offending widget is in the half that still janks. This finds the culprit far faster than reading twelve `useEffect`s.

- **Bisect the deploy, then the profile.** Loop regressions are overwhelmingly "it got slow after Tuesday." Before you read a single flame graph, **diff a good-deploy profile against the bad one** — the frame that grew is the regression. This collapses "which of 40 merged PRs did it" into "this function's self-time tripled," which usually points straight at the PR.

- **For the self-refilling queue: instrument the enqueue, not the drain.** You can't easily catch a microtask mid-drain, but you *can* count how often the suspected scheduler re-arms itself. A recursive `nextTick`/microtask/`postTask` that fires thousands of times per second with the stack empty is your smoking gun. Wrap the suspect scheduling call to increment a counter; a runaway counter localizes the crime without a trace.

- **For phase-ordering bugs: reproduce the context, not just the code.** The bug lives in *where* the code runs (top level vs inside an I/O callback vs inside a timer), so the localization move is to reproduce the exact scheduling context in isolation — pull the ordering-sensitive snippet into a tiny script and run it both at top level and inside an `fs`/socket callback. The order flips, and you've reproduced the bug deterministically in ten lines.

- **For ordering/promise races: walk it on paper before you touch a tool.** The [ordering algorithm from L04](./lessons/L04-the-ordering-algorithm.md) — sync to the bottom, drain microtasks, take one task, repeat — resolves most "wrong order" bugs faster than any debugger, because the loop is deterministic and the answer is derivable. Reach for async stack traces only when paper says the code *should* be right but reality disagrees, which usually means a callback is scheduled somewhere you didn't expect.

## The hard bugs

These are the nightmares — the ones that survive a first pass — and the specific way a staff engineer corners each.

- **The heisenberg regex / catastrophic backtracking.** A synchronous hog that only fires on specific inputs, so it's absent from every test and reproduces once a day in prod on a user string you never see. It presents as a random multi-hundred-millisecond loop-delay spike with no pattern. **How you corner it:** capture the *input*, not just the profile — a continuous CPU profile of the bad window will show the time inside the regex engine, and the fix is logging the offending string so you can reproduce deterministically. The tell is a wide flame frame inside regex matching with zero allocation; it's pure CPU on one input.

- **The accidental synchronous I/O in a hot path.** Someone adds `readFileSync` "just for config," or a logging library flushes synchronously, and now every request blocks the loop for a few milliseconds — invisible per request, devastating at p99 under load. **How you corner it:** it hides from profilers because each hit is short; the move is the sync-I/O detection trace flag Node offers, which flags synchronous I/O after the first tick. Loop-delay p99 climbing with utilization *not* pegged (the loop is blocked *waiting on the disk*, not burning CPU) is the fingerprint.

- **The microtask-starvation heisenbug.** A recursive promise/microtask loop that only arms under a race — a retry that re-schedules itself, an observer that reacts to its own mutation. It wedges the loop with an empty stack, so it reads as "not much CPU" and profilers under-count it. **How you corner it:** stop trusting the CPU number and look at the *shape* — thousands of identical tiny microtasks with an empty stack is unmistakable once you know to look. Instrument the suspected self-scheduling call with a counter; a runaway count with the stack empty confirms it.

- **The prod-only phase race (`setImmediate`/`setTimeout`/`nextTick`).** Works in every test because tests run the snippet at top level; wrong in prod because prod runs it inside an I/O callback where the phase ordering differs. **How you corner it:** don't debug it in place — extract the ordering-sensitive code and run it in both contexts as described in Localizing. Once you can flip the order on demand, the fix (pin the ordering with the right primitive, or stop depending on cross-phase ordering at all) is obvious.

- **The starved health check / heartbeat.** The service is busy and every dashboard is green, but the liveness probe times out and the orchestrator kills a *healthy* process, causing a restart storm that looks like a crash loop. **How you corner it:** correlate the probe's timeout timestamps against loop-delay p99 — they'll align on the spikes. The insight is that the loop was never dead, just *fully booked*; the fix is scheduling priority (the probe must be able to cut the line) or moving the probe off the busy loop entirely, not "fixing the crash" that never happened.

## False trails

These symptoms reliably point people at the wrong cause. Knowing them saves hours.

- **"The `setTimeout` is firing late, so the timer is broken."** The timer is fine; the loop couldn't reach it. Late timers are a *symptom of a blocked loop*, not a bug in timing. Chasing the timer wastes time you should spend finding the hog holding the thread.

- **"CPU is low, so it's not a CPU problem."** A self-refilling microtask/nextTick loop wedges the loop while showing modest CPU, because the work is a swarm of tiny samples the profiler under-represents. Low CPU with a stalled loop points *toward* a starvation loop, not away from a compute problem — the opposite of the naive read.

- **"It's smooth on my machine, so the report is wrong."** Your hardware is 3-5x faster than the p75 user's phone on a congested network. Local smoothness proves nothing about the field; dismissing the report sends you looking for a bug that only exists where you refuse to measure.

- **"`async`/`await` made it asynchronous, so it can't be blocking."** `async` is scheduling sugar, not a second thread. A synchronous hog wrapped in an `async` function with no `await` inside blocks exactly as hard as it did before. The `async` keyword lures people away from the real synchronous culprit.

- **"High event-loop utilization means the server is unhealthy."** A busy async server legitimately handling load also shows high ELU. Utilization is only damning when it's high *and* latency is suffering; treating high ELU alone as the bug sends you optimizing a server that's fine.

- **"The stack overflow is the bug."** A `RangeError: Maximum call stack` from deep recursion is a *different* failure from microtask starvation, which keeps the stack empty. Confusing the two sends you looking for recursion depth when the problem is queue re-arming, or vice versa.

## When to stop debugging

Root-causing is a luxury an active incident often can't afford. The staff judgment is knowing when to switch from "why" to "make it stop," and doing it without destroying the evidence you'll need later.

**Stop and stabilize when** the loop stall is actively burning users or dropping requests and you have a known-safe lever: **roll back the suspect deploy first**, argue about root cause after. If a bisected deploy is the likely cause, reverting it is faster, safer, and more certain than diagnosing forward — and a healthy system buys you unlimited time to root-cause in a calm environment. The same logic applies to feature-flagging off the suspect feature, or shedding load / routing away from a pegged box: mitigation restores the SLO; diagnosis restores your understanding, and only one of those is on fire.

**Preserve evidence while you stabilize.** The failure mode of rollback-first is that you fix it and can never reproduce it, so the bug returns next quarter with no leads. Before you roll back: **grab a CPU profile of the bad process, snapshot the loop-delay/utilization histograms, and capture the offending inputs** (the request that triggered the regex, the payload that armed the starvation loop) if your logging can. A rolled-back deploy plus a saved `.cpuprofile` plus the trigger input is a bug you can kill at leisure; a rolled-back deploy with nothing saved is a bug you merely postponed.

**Keep root-causing when** the impact is bounded (jank on a non-critical path, a rare spike well inside SLO) and stopping would destroy a hard-to-reproduce signal. A once-a-day heisenberg regex spike that isn't breaching SLO is worth catching *live* with a profile, because you may never get another clean shot. The trade is always: mitigation cost vs. the value of the evidence you're standing in. When users are hurting, stabilize; when they're safe and the evidence is fleeting, stay in it.

## See also

- [tools.md](./tools.md) — the instrument panel these moves drive
- [concepts.md](./concepts.md) — the loop model this playbook debugs against
- [L08 — Starvation and Long Tasks](./lessons/L08-starvation-and-long-tasks.md) — the failure-mode mechanics in depth
- [L04 — The Ordering Algorithm](./lessons/L04-the-ordering-algorithm.md) — the paper method for ordering/race bugs
- [L06 — Node.js and libuv Phases](./lessons/L06-node-and-libuv-phases.md) — the phase model behind Node ordering surprises
- [Browser Rendering Pipeline](../browser-rendering-pipeline/_index.md) — where dropped frames and jank become pixels
- [Profiling & Benchmarking](../profiling-benchmarking/_index.md) — general profiler technique beyond the loop
- [Web Performance](../web-performance/_index.md) — INP, RAIL, and field responsiveness in the wider context
