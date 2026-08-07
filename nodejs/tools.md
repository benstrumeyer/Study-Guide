# Node.js: Tools

> The staff engineer's instrument panel for a runtime whose failures are almost never in the line you're staring at — they're in the event loop, the heap, or the OS underneath.

Node hides its hardest problems behind a friendly single-threaded facade. Your code looks synchronous; the machine underneath is a libuv loop pumping I/O, a V8 heap breathing in a GC sawtooth, and a pile of OS file descriptors and sockets you never see. The tools below exist to make that invisible machine visible. The tutorial teaches you to `console.log`. This page is about what you reach for when `console.log` has already lied to you.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| `console.log` / `util.inspect` | "What is this value, right here, right now?" | First glance, cheap facts, tight loops you can't attach a debugger to |
| Structured logger (JSON + correlation ID) | "What happened across this one request, in order, in prod?" | Anything that runs unattended; the only tool that survives to 3 a.m. |
| `node --inspect` + Chrome DevTools | "Can I stop time and walk the async call graph by hand?" | Logic bugs, unexpected values, stepping through async/await |
| `perf_hooks` — `monitorEventLoopDelay` | "Is the loop itself starving?" | Latency that has no obvious slow query; the leading indicator of overload |
| CPU profiler (`--cpu-prof`, `0x`, clinic flame) | "Where is the JavaScript thread actually spending its time?" | High CPU, slow endpoints, "it got slow and I don't know why" |
| Heap snapshots (DevTools / `v8.writeHeapSnapshot`) | "What is being retained that shouldn't be?" | Memory climbing over hours; RSS that never comes back down |
| `process.memoryUsage()` / `resourceUsage()` | "What's the coarse shape of my footprint over time?" | Cheap always-on gauge; the trend that tells you *when* to snapshot |
| Diagnostic report (`--report-*`) | "What was the whole process state at the moment it died?" | Crashes, unhandled rejections, hangs you can't reproduce locally |
| `npm audit` / lockfile review | "What am I actually shipping in `node_modules`?" | Supply-chain review, before every release, on every dependency bump |
| Load generator (`autocannon`, `wrk`) | "What does this do under real concurrency, not one curl?" | Before you trust any latency or throughput number |

## Core tools, deeply

### `console.log` and `util.inspect`

**What it is.** The cheapest probe in the runtime — synchronous writes to stderr/stdout.

**How a staff engineer actually uses it.** Not as scattered `console.log(x)` breadcrumbs, but deliberately. You reach for `util.inspect(obj, { depth: null, colors: true })` when the default log truncates nested structure and hides the field you need. You log to `stderr` (via `console.error`) for diagnostics so they don't pollute a stdout data stream. And you know the trap: `console.log` is *synchronous* to a TTY/file and can itself become the bottleneck inside a hot loop — the observation distorts the thing observed. When ordering matters, you log a monotonic counter, not a wall-clock time.

**One power move.** In async ordering puzzles, log inside `queueMicrotask` / `process.nextTick` / `setImmediate` callbacks with a label, and you can *see* the phase model from Rung 4 execute in real output instead of reasoning about it in your head.

**Blind spot.** It cannot tell you *why* a value is what it is, and it cannot see anything you didn't think to print. Every log line is a hypothesis you already had. It's blind to the heap, blind to the loop, blind to native code.

### Structured logging (JSON + correlation IDs)

**What it is.** Every log line emitted as a JSON object with consistent fields, keyed by a request-scoped correlation ID (the `AsyncLocalStorage` value from Rung 7).

**How a staff engineer actually uses it.** This is the single highest-leverage tool for production Node, because production failures are rarely reproducible locally. You don't debug prod by attaching a debugger — you debug it by filtering a stream. The move is: thread one correlation ID through the whole async call graph via `AsyncLocalStorage` so that when a request misbehaves, you pull *every* line for that ID and read the causal story in order. You log the boundaries — inbound request, each downstream call with its latency, the outcome — not the internals.

**One power move.** Emit event-loop delay and heap numbers as *fields on your existing request logs*, sampled. Now every slow request is self-describing: you can see whether it was slow because the loop was blocked or because a downstream was slow, without a separate investigation.

**Blind spot.** It only shows what you instrumented, and it costs you at write time — over-logging in a hot path adds latency and can itself block the loop. It tells you a request was slow; it rarely tells you which *line* of CPU-bound JavaScript ate the time.

### `node --inspect` + Chrome DevTools

**What it is.** Node opens the V8 inspector protocol (default port 9229); Chrome DevTools (`chrome://inspect`) or an editor attaches to it. `--inspect-brk` breaks before the first line so you can debug startup.

**How a staff engineer actually uses it.** For *logic* bugs — wrong value, wrong branch — not performance. The reason it's worth the setup over `console.log` is the async call graph: modern Node keeps async stack traces, so you can stand in a `.catch` handler and walk *backwards* through the `await`s that led there, inspect closures, and set conditional breakpoints that only fire on the one bad input out of a million. You attach it to a running process (even in a container, by exposing the inspector port over SSH) rather than only at startup.

**One power move.** A conditional breakpoint or logpoint on the *rare* branch — the one input that corrupts state — lets a heisenbug that survives thousands of good requests stop the world exactly once, on exactly the case you care about.

**Blind spot.** Stepping perturbs timing, so it's near-useless for race conditions — the act of pausing changes the interleaving that caused the bug. It also can't see native/libuv work; when execution vanishes into a C++ binding, the debugger goes dark.

### `perf_hooks` — event-loop delay and high-resolution timing

**What it is.** A built-in module. `monitorEventLoopDelay()` returns a histogram of how late the loop is running; `performance.now()` and `PerformanceObserver` give high-resolution, monotonic timing that (unlike `Date.now()`) never jumps backward.

**How a staff engineer actually uses it.** Event-loop delay is *the* Node health metric. When the loop is late, every timer fires late, every I/O callback is delayed, and p99 latency balloons — even though CPU and every individual query look fine. You wire `monitorEventLoopDelay` in as an always-on gauge and alert on its percentiles, because a rising loop-delay histogram is the earliest, cheapest signal that you're either doing CPU work on the main thread or drowning in I/O.

**One power move.** Correlate loop-delay spikes with your CPU-profile captures: when delay crosses a threshold, that's your cue to grab a profile, because you now know the pain is on-thread and not downstream.

**Blind spot.** It tells you the loop is blocked but not *by what* — it's a smoke alarm, not a map to the fire. You still need a CPU profile to find the offending function.

### CPU profiling (`--cpu-prof`, `0x`, clinic flame)

**What it is.** A sampling profiler records which JavaScript function is on the stack at a high frequency, producing a flame graph. Node can emit a V8 CPU profile directly with the `--cpu-prof` flag (written to disk, loadable in DevTools); third-party wrappers like `0x` and clinic's flame tool render flame graphs from the same underlying data.

**How a staff engineer actually uses it.** You never guess at performance — you profile under *representative load*, because a profile of an idle server tells you nothing. You read a flame graph by width, not by height: the widest frames are where wall-clock time actually goes, and a surprisingly wide frame (often `JSON.parse`, a regex, a crypto or compression call) is your event-loop blocker from Rung 8. The staff instinct is to distrust intuition here — the hot function is almost never the one you'd have bet on.

**One power move.** Profile *before and after* a fix and diff the flame graphs. A fix that "feels faster" but doesn't narrow the guilty frame didn't work — you optimized noise.

**Blind spot.** A sampling profiler can miss short, infrequent-but-catastrophic stalls between samples, and it attributes time to JS frames — time lost in the kernel, in DNS, or in a downstream service shows up as idle or as a thin native frame, pointing you nowhere.

### Heap snapshots and memory gauges

**What it is.** `process.memoryUsage()` is a cheap coarse gauge (RSS, heap total/used, external, array buffers). A heap snapshot is a full graph of every live object and what retains it — capturable from DevTools or written to disk from inside the process with `v8.writeHeapSnapshot()`.

**How a staff engineer actually uses it.** The gauge runs always, as a trend line; the snapshot is the expensive deep dive you take *because* the trend told you to. The canonical leak-hunt (Rung 9) is comparative: snapshot at a steady baseline, drive load, snapshot again, and use DevTools' comparison view to find the object class that grew — then follow its *retaining path* to the reference you didn't mean to keep (an unbounded cache, a lingering listener, a closure captured in a long-lived timer). One snapshot tells you almost nothing; the *delta* between two tells you everything. Crucially, you learn to distinguish a leak from the healthy GC sawtooth — memory that climbs and then drops on collection is fine; memory whose floor keeps rising is the leak.

**One power move.** Configure a signal that dumps a heap snapshot on demand (Node supports triggering a snapshot from a configured signal), so you can capture a *production* heap at the moment of trouble without redeploying or attaching anything.

**Blind spot.** Taking a snapshot pauses the process (it triggers a full GC and serializes the heap) — on a large heap that's a real stall, so it's not free to grab under load. And it shows JS heap objects, not native memory: a leak in a C++ addon or in unmanaged buffers can climb RSS while every snapshot looks clean.

### Diagnostic reports (`--report-*`)

**What it is.** A built-in that writes a JSON snapshot of full process state — stacks, resource usage, loaded libraries, environment, libuv handles — triggered on fatal error, on an uncaught exception, on a signal, or on demand.

**How a staff engineer actually uses it.** This is your black-box flight recorder for crashes and hangs you can't reproduce. You turn it on in production *before* the incident (the staff move) so that when a process dies at 3 a.m. or wedges in a hang, you have a full-state artifact waiting instead of a bare stack trace. For a hang specifically, the list of open libuv handles in the report often names the socket or timer that never closed.

**One power move.** Trigger a report on a signal against a *stuck* process — you get its state without killing it, which is how you diagnose a deadlock or an event-loop that's wedged on a runaway synchronous call.

**Blind spot.** It's a single instant, not a timeline — it shows the state at capture, not the sequence that led there. For anything about *how* the process got sick, you still need the logs.

### `npm audit` and lockfile discipline

**What it is.** `npm audit` cross-references your installed dependency tree against a vulnerability database; the lockfile pins the exact resolved versions you actually ship.

**How a staff engineer actually uses it.** Not as a green checkmark but as one input. You read the *tree* (`npm ls`) to know what's really installed transitively, treat postinstall scripts and typosquats as the real supply-chain threat (Rung 10), and pin versions so a fresh `install` can't silently pull a compromised patch release. Audit output gets triaged by reachability — a "critical" in a dev-only, never-invoked path is not the same as one in your request hot path.

**One power move.** Diff the lockfile on every dependency-changing PR and read what *transitively* moved. A one-line `package.json` bump can drag in a dozen new transitive packages; the lockfile diff is where a supply-chain surprise first becomes visible.

**Blind spot.** It only knows *published, catalogued* vulnerabilities — it's blind to a zero-day, to malicious-but-undisclosed packages, and to logic flaws in your own code. A clean audit is the absence of known-bad, not the presence of safe. Always verify current CVE guidance against live advisories rather than trusting a cached result.

## Choosing under pressure

**"Latency just doubled and nothing obvious changed."** Look at event-loop delay first — one gauge tells you *where* the time is being lost. If the loop is late, you're doing on-thread work: grab a CPU profile under load and find the wide frame. If the loop is fine, the time is downstream — pull the correlation-ID logs and read the per-call latencies. This ordering saves you from profiling a server whose problem was actually a slow database.

**"Memory keeps climbing and RSS never comes back down."** Watch `process.memoryUsage()` first to confirm the *floor* is rising (a real leak) versus a wide GC sawtooth (fine). Only once confirmed do you pay for the comparative heap snapshot, because snapshots are expensive and one in isolation is noise. Two snapshots and a retaining path beat a day of staring at code.

**"It crashes in prod, never locally."** Reach for the diagnostic report and the structured logs — never the debugger, because there's nothing to attach to and you can't reproduce it. The report gives you the death-instant state; the correlation-ID logs give you the sequence. Together they reconstruct the crash you can't recreate.

**"I need to prove this change is actually faster."** A load generator plus before/after CPU profiles. One curl proves nothing under concurrency, and a fix that *feels* faster but doesn't narrow the guilty flame-graph frame is a placebo. Measure under representative load or don't claim a win.

## Setup that pays rent

The incident is not the time to add logging. Everything here is configured *before* you need it, because in a Node service the evidence you didn't capture is gone the instant the process restarts.

- **Structured logging with a correlation ID, wired through `AsyncLocalStorage`, from day one.** This is the load-bearing decision. Retrofitting request-scoped context onto a running codebase is painful; threading it from the start makes every future incident a filter query instead of an archaeology dig.
- **Event-loop delay as an always-on metric.** `monitorEventLoopDelay` is cheap and is your earliest warning of overload. Alert on its percentiles. A rising histogram gives you lead time before users feel it.
- **`process.memoryUsage()` sampled to your metrics.** A continuous RSS/heap trend line is what lets you distinguish a leak from a sawtooth *at a glance*, and tells you the exact window in which to capture comparative snapshots.
- **Diagnostic reports enabled in production.** Turn on report-on-fatal-error and report-on-uncaught-exception so a crash leaves a full-state artifact behind instead of a lonely stack trace. Configure an on-demand trigger (signal) so you can snapshot a *hung* process without killing it.
- **An on-demand heap-snapshot trigger.** Wire a signal that dumps a heap snapshot, so you can capture a production heap mid-incident without redeploying.
- **A repeatable load-test harness.** Keep a saved `autocannon`/`wrk` scenario that mirrors real traffic shape, so "is this faster?" and "does this leak under load?" are one command away rather than an afternoon of setup.
- **Dependency and lockfile hygiene in CI.** Audit and lockfile-diff on every dependency change, so the supply-chain surprise is caught at PR time, not discovered in an incident.

The pattern across all of these: instrument the *machine underneath* — the loop, the heap, the process — while it's healthy, so that when it's sick the instruments are already reading. A Node service you can debug cold is one you wired for observation before it ever misbehaved.

## See also

- [Concepts ladder](./concepts.md) — the rung structure these tools map onto
- [Debugging at staff level](./debug.md) — the playbook that puts these instruments to work
- [Event loop and phases](./lessons/L04-event-loop-and-phases.md) · [Memory, profiling, performance](./lessons/L09-memory-profiling-and-performance.md) · [Production operability and security](./lessons/L10-production-operability-and-security.md)
- Sibling guides: [../event-loop-and-schedulers/_index.md](../event-loop-and-schedulers/_index.md) · [../profiling-benchmarking/_index.md](../profiling-benchmarking/_index.md) · [../debugging/_index.md](../debugging/_index.md)
