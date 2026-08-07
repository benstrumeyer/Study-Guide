# The Event Loop & Schedulers: Tools

> The staff engineer's instrument panel for the loop — the handful of instruments that turn "the page feels janky" and "the server stalls under load" from vibes into measured, located facts, plus what to wire in *before* the incident so you're reading gauges instead of guessing.

You already have the mental model from [concepts.md](./concepts.md): one thread, a loop pulling from prioritized queues, run-to-completion, microtasks draining to empty, Node's phase carousel. Tools are how you *observe* that machine from the outside — because the loop gives you almost nothing for free. It doesn't log. It doesn't warn you when a task runs 400ms. It just quietly makes everyone wait. The whole job of tooling here is to make the invisible "between" — the moment the loop can't reach — visible and measurable.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| Chrome DevTools **Performance panel** | *Which task blocked the main thread, for how long, and what was inside it?* | Browser jank, frozen UI, missed frames, "page unresponsive" — the first thing you open |
| **Long Tasks API** (`PerformanceObserver`, `longtask`) | *Is anything on the main thread running past 50ms, in the field, on real users?* | Production main-thread monitoring; catching what never reproduces on your fast laptop |
| **Long Animation Frames API** (`long-animation-frame`) | *Which slow frame hurt, and which script/source was to blame?* | When bare `longtask` tells you "something was slow" but not *what* — LoAF names the culprit script |
| **Event Timing API / INP** (`event` entries, web-vitals) | *How long from the user's tap to the next paint that reflects it?* | Responsiveness regressions; tying loop stalls to a business-visible metric |
| Node **`perf_hooks.monitorEventLoopDelay`** | *Is the Node event loop lagging, and by how much, at the tail?* | Server-side stalls, p99 latency spikes, health-check timeouts |
| Node **`eventLoopUtilization()`** | *What fraction of wall-clock is the loop actually busy vs. idle-waiting?* | Deciding whether a box is loop-bound (CPU) or I/O-bound before you scale |
| **CPU profiler** (DevTools / `--cpu-prof` / `0x` / clinic flame) | *Inside the long task, which functions burned the time?* | Once you know a task is long and need the line of code |
| **Async stack traces / AsyncLocalStorage** | *Where did this microtask/callback actually originate?* | Ordering bugs and "who scheduled this?" mysteries across `await` boundaries |
| **Tracing** (`chrome://tracing` / Perfetto, Node `--trace-*`) | *What did the whole runtime do, phase by phase, at microsecond resolution?* | Deep nondeterminism, phase-ordering questions, "it only happens once in a thousand" |

## Core tools, deeply

### Chrome DevTools Performance panel

**What it is.** A timeline recorder that shows the main thread as a horizontal track of stacked, colored blocks — each block a task, each sub-block a function frame, time flowing left to right. Rendering work (style, layout, paint, composite) shows on its own rows, so you can see the whole loop turn: task, microtask drain, then the rendering opportunity — or the *absence* of one.

**How a staff engineer actually uses it.** The tutorial teaches you to hit record and stare at flame charts. That's not the move. The move is to **record around a specific interaction** — start recording, do the one click that janks, stop — so the trace is seconds long, not minutes. Then you ignore the flames at first and go straight to the **long-task markers**: the red hatched triangle in the corner of any task over 50ms. That triangle is the loop telling you exactly where it couldn't reach a "between." You click that one task, read its self-time breakdown, and only *then* descend into the flame chart. You're also reading the gaps: a long stretch of main-thread block with no green paint bars means every frame in that window was dropped. The number that matters is the task's total duration against your frame budget (~16.7ms at 60Hz), not the prettiness of the chart.

**One power move.** Sprinkle `performance.mark()` and `performance.measure()` (the User Timing API) into suspect code paths before recording. Your named measures appear as labeled bands in the **Timings** track, turning an anonymous yellow blob of "Scripting" into "this band is `parseCsv`, that band is `hydrate`." You stop guessing which function the flame frame belongs to because you labeled it yourself.

**Its blind spot.** It shows you *that* a task was long and *what ran inside it*, but not *why the task was scheduled when it was*, nor the queue it came from. It won't tell you a microtask starved rendering versus a single long task — a self-refilling microtask loop shows up as thousands of tiny slivers, not one honest block, and it's easy to misread as "lots of small work" instead of "one queue eating the loop." And it can't see the field: your machine is faster than your users' machines, so a trace that looks clean locally proves nothing about the p75 phone.

### The Long Tasks API (`PerformanceObserver` + `longtask`)

**What it is.** A browser API that fires an observer callback every time a task exceeds 50ms — the same 50ms RAIL threshold the concepts guide anchors on. You register a `PerformanceObserver` for the `longtask` entry type and get entries with a start time and duration.

**How a staff engineer actually uses it.** Not in DevTools — in **production**, streaming to your telemetry. The staff insight is that jank is a field problem: it happens on a mid-tier Android on a congested network, never on your M-series laptop. You wire a long-task observer into real sessions, count long tasks per page load and total blocking time, and alert on regressions. It converts "a user said it felt slow" into "long-task count on the checkout route jumped 3x after the Tuesday deploy."

**One power move.** Correlate long-task timestamps against your own route/interaction marks so a long task is attributable to a feature, not just a URL. A long task with no name is noise; a long task stamped "fired during add-to-cart" is a ticket.

**Its blind spot.** Bare `longtask` is nearly anonymous: the entry attributes the task to a coarse container (often just the top-level document), not the function or script that caused it. It also can't see anything under 50ms — death-by-a-thousand-40ms-tasks slips right past it — and it says nothing about microtask starvation, which never registers as a single long task at all. That anonymity is exactly what the next tool fixes.

### The Long Animation Frames API (`long-animation-frame`)

**What it is.** A newer, sharper successor observed the same way (`PerformanceObserver`, entry type `long-animation-frame`). Instead of measuring one task in isolation, it measures a whole slow *frame* — all the work between two rendering opportunities — and, crucially, hands you attribution: which scripts ran, roughly where they came from, and how the frame's time split between script, style, and layout.

**How a staff engineer actually uses it.** As the production upgrade over `longtask` when you can rely on it. You keep the same field-monitoring posture but now your alerts carry a suspect. "Slow frame, 180ms, dominated by a script from `vendor-analytics.js`" is a directly actionable finding — you can go argue with the third party or defer their script, instead of re-profiling locally hoping to reproduce.

**One power move.** Use the script attribution to catch **third-party regressions you didn't ship** — the tag manager, the chat widget, the A/B tool. These are the janks that survive every internal review because the offending code isn't in your repo, and LoAF is the only field instrument that reliably fingerprints them.

**Its blind spot.** Availability and resolution: it's a relatively recent Chromium-family API, so your Safari and Firefox users aren't covered, and attribution is best-effort — it points at a script, not always the exact line. Treat it as a lead, then confirm with a profiler.

### Node: `perf_hooks.monitorEventLoopDelay`

**What it is.** A Node core API (from `node:perf_hooks`) that samples how late the loop is running relative to when it *should* have ticked, and accumulates the samples into a **histogram** — so you get percentiles (mean, p50, p99, max), not just a single lagging number.

**How a staff engineer actually uses it.** The naive version of this metric is the classic "measure `setTimeout` drift" trick — schedule a timer for N ms, see how much later than N it actually fires, and call the difference lag. It works and it's fine for a quick check, but it's a single coarse sample. `monitorEventLoopDelay` is the grown-up version because it gives you the **tail**. Loop health is a p99 story: a mean lag of 2ms with a p99 of 800ms is a server that feels fine on dashboards and drops requests during GC pauses or a hot sync loop. You export the histogram percentiles to your metrics system and alert on p99, not mean.

**One power move.** Put loop-delay p99 on the same dashboard as request latency p99 and GC pause time. When they spike together, you've localized the cause without a single profile: the loop is being held, and now you go hunting for the synchronous hog or the self-refilling nextTick queue from the starvation rung.

**Its blind spot.** It tells you the loop is *lagging* but never *why* — it can't distinguish "one 900ms synchronous JSON parse" from "the thread pool is saturated and callbacks are backed up" from "GC stop-the-world." It's a smoke detector, not a map. High delay is your signal to reach for a CPU profile or a trace, not your diagnosis.

### Node: `eventLoopUtilization()`

**What it is.** A companion in `perf_hooks` (`performance.eventLoopUtilization()`) that returns the fraction of time the loop spent *active* (running your JS and callbacks) versus *idle* (parked in the poll phase waiting on I/O), between two readings.

**How a staff engineer actually uses it.** To answer the single most important scaling question before you spend money: **is this box loop-bound or I/O-bound?** ELU near 1.0 means the loop is pegged running JavaScript — you're CPU-bound, and adding concurrency or bigger I/O timeouts won't help; you need to move work off the loop (worker threads, offload, chunking) or add processes. ELU low while latency is still bad means the loop is mostly *waiting* — the bottleneck is downstream (a slow database, an exhausted connection pool), and scaling the Node tier is the wrong fix. This one ratio kills more bad scaling decisions than any profiler.

**One power move.** Sample ELU per request-handling window in a worker and shed load or route away when it climbs — utilization as a live backpressure signal, not just a dashboard metric.

**Its blind spot.** It's a ratio of busy-to-idle; it says nothing about *what* the busy time was spent on, and a healthy async server that's simply handling lots of legitimate traffic also shows high ELU. High utilization isn't automatically bad — it's only bad when it's high *and* latency is suffering.

### CPU profilers (DevTools, `--cpu-prof`, `0x`, clinic flame)

**What it is.** Sampling profilers that periodically snapshot the call stack and aggregate the samples into a flame graph — wide frames burned the most CPU. In the browser it's built into the Performance panel; in Node you can capture a `.cpuprofile` with the `--cpu-prof` startup flag (or via the inspector) and open it in DevTools, or use flame-graph tools like `0x` and the Clinic Flame view.

**How a staff engineer actually uses it.** Only *after* a coarse instrument (long task, loop-delay p99) has already told you a specific window is hot. Profiling blind — recording everything and hoping — buries the signal. You profile the known-bad window, read the flame graph for the **widest frame you can actually change** (ignore the wide framework frames you can't), and you look for the two classic shapes: one wide plateau (a single expensive function — optimize or move off-thread) versus a broad even spread (death by a thousand cuts — usually an algorithmic or allocation problem, not one hot line).

**One power move.** Diff two profiles — one from a good deploy, one from the regression — instead of reading one in a vacuum. The frame that grew is your regression; you stop debating whether a function is "normally that expensive."

**Its blind spot.** Sampling profilers under-represent very short, very frequent calls and can miss the *scheduling* nature of a bug entirely: a microtask-starvation loop shows up as a modest amount of CPU spread across zillions of tiny samples, which reads as "not that hot" even though the loop is completely wedged. Profilers answer "where did CPU go," not "why did the loop never advance."

### Async stack traces & AsyncLocalStorage

**What it is.** Async stack traces (in DevTools and Node's inspector) stitch the synchronous stack together with the stack that *scheduled* the current callback across `await`, `.then`, and timer boundaries. `AsyncLocalStorage` (Node) carries a context value through an entire async causal chain so every downstream callback can see where it came from.

**How a staff engineer actually uses it.** To answer "who scheduled this?" — the question that ordering bugs and orphaned callbacks always reduce to. When a promise reaction fires at a surprising time, the async stack shows you the `await` it resumed from. When a request's work fans out across dozens of callbacks and one of them misbehaves, `AsyncLocalStorage` lets you tag the whole chain with a request ID so logs from any depth are attributable to the originating request.

**One power move.** Establish a request-scoped context at the top of every inbound handler and read it in your logger, so every log line — no matter how many `await`s deep — automatically carries the request ID. Causality across the loop becomes greppable.

**Its blind spot.** Async context and deep async stacks have real overhead, so they're a development and targeted-production tool, not something you leave maxed out everywhere. And they trace *causal scheduling*, not *timing* — they'll tell you who queued a callback, never how long it waited in the queue.

### Tracing (Perfetto / `chrome://tracing`, Node `--trace-*`)

**What it is.** The lowest-level view: a firehose of timestamped events from the runtime itself, viewed on a zoomable timeline. The browser writes traces you open in Perfetto; Node exposes trace-event categories you enable at startup and various targeted `--trace-*` diagnostics.

**How a staff engineer actually uses it.** As the tool of last resort for genuine nondeterminism — the phase-ordering puzzles from the libuv rung, the "`setImmediate` vs `setTimeout` flipped after we added an I/O call" mysteries, the once-in-a-thousand race. You don't trace to browse; you trace to answer one specific ordering question you've already framed, because the output volume is punishing.

**One power move.** When you suspect accidental synchronous I/O sneaking into a hot path (the quiet killer of Node loop latency), Node can surface synchronous I/O that happens after the first tick — a targeted trace flag exists for exactly this. It catches the `fs.readFileSync` someone added "just for config" that's now blocking every request.

**Its blind spot.** Volume and interpretation cost. A trace answers a precise question expensively; it's a terrible way to *discover* that you have a problem. Everything above this row exists so that you rarely have to come down here.

## Choosing under pressure

**"The page froze / feels janky" (browser, in front of you).** Performance panel, recorded tightly around the one interaction. Go to the long-task triangle first, then the flame chart, then confirm with the paint bars that frames were actually dropped. If you can't reproduce it locally, you're in the wrong environment — pivot to field data.

**"Users report jank but it's fine on my machine" (browser, in the field).** Long Tasks / Long Animation Frames from real sessions, correlated to route and deploy. The regression is real; your hardware is lying to you. LoAF's script attribution is your fastest path to a named culprit — especially a third-party one.

**"The Node service stalls / p99 latency spikes / health checks time out."** `monitorEventLoopDelay` p99 first — confirm the loop itself is lagging and not a downstream dependency. Then `eventLoopUtilization` to split CPU-bound from I/O-bound. *Then*, and only then, a CPU profile of the bad window. Reaching for the profiler first is the rookie move; the two cheap `perf_hooks` gauges tell you whether profiling is even the right tool.

**"The output order is wrong / a callback fires at the wrong time."** This is a reasoning problem before it's a tooling problem — walk it on paper with the ordering algorithm from [L04](./lessons/L04-the-ordering-algorithm.md). If paper doesn't resolve it, async stack traces to see what scheduled the surprising callback, and tracing only if genuine phase nondeterminism is on the table.

## Setup that pays rent

The staff move is the boring one: **the incident is not the time to add logging.** The loop is a machine that stalls silently, so the entire game is being able to read gauges you installed on a calm Tuesday. Wire these in before you need them:

- **Ship a field long-task / LoAF observer** in your real user monitoring from day one, tagged with route and deploy version. When jank lands, you already have the before/after; you're comparing, not scrambling to instrument a live incident.
- **Put event-loop-delay p99 and event-loop-utilization on the Node service dashboard**, next to request-latency p99 and GC pause time, with an alert on loop-delay p99. These three lines moving together *is* the diagnosis for most server stalls — but only if they're already being recorded when the stall happens.
- **Name your hot paths with User Timing marks** (`performance.mark` / `performance.measure`) in the code you already suspect will matter — the parse, the hydrate, the render, the serialize. A trace with your own labels in it is worth ten anonymous flame charts, and you can't add the labels once you're staring at a frozen prod.
- **Establish request-scoped async context** (`AsyncLocalStorage`) at every inbound boundary and thread it into your logger, so causality across `await` boundaries is greppable by request ID before you ever need to trace one.
- **Keep continuous CPU profiling capturable in production** — the ability to grab a `.cpuprofile` of a live process on demand. The bug that only happens in prod under real load is the one you most need a profile of and least often can reproduce to get one.
- **Set an event-loop-delay budget and fail CI against it.** A synthetic load test that asserts loop-delay p99 stays under a threshold catches the sync-hog regression at the pull request, which is the only place it's cheap to fix.

The through-line: every one of these makes the loop's invisible "between" visible *ahead of time*. When the page freezes or the server stalls, you want to be reading instruments, not installing them.

---

See also: [debug.md](./debug.md) for the playbook that drives these instruments, and [concepts.md](./concepts.md) for the model they're observing.
