# Memory, Profiling, and Performance
> **Debug cold, measure honestly**: Equip yourself to tell a leak from normal GC, find what's retaining memory, and locate the function eating your CPU — all before you touch a single line of application code.

**Tier:** Expert  ·  **Lesson handle:** Diagnose a deliberately leaking service: capture two heap snapshots under load, identify the retaining path of the growing object, fix the leak, and confirm with event-loop-lag and heap metrics that it's gone.

---

## Intuition

Picture a restaurant kitchen at dinner rush. Plates come in dirty, get washed, and go back out clean — the stack of clean plates grows and shrinks, always returning to roughly the same height. If one cook keeps stacking plates in a corner and never returns them to the cycle, the pile grows all night until the kitchen runs out of plates.

A Node process's heap works the same way. Memory is allocated for request objects, buffers, closures, and cached data. V8's garbage collector (GC) is the dishwasher: it finds objects no longer reachable from any live root and reclaims them. A healthy process looks like a sawtooth on a memory graph — heap climbs during a burst of work, then the GC runs and it drops back. That sawtooth is *normal and good*. What you are looking for is a sawtooth whose floor keeps rising: each GC pass collects less than was allocated because *something is still holding a reference* — a cache that never evicts, a closure that outlives its request, a timer never cancelled, an EventEmitter listener registered once per request and never removed. The plate-hoarder is in the code somewhere, and your job is to find them.

The tools for that job fall into three categories:

1. **Heap snapshots** — a frozen picture of every object in memory, who holds a reference to it, and how big it is. Compare two snapshots taken minutes apart and the objects that appear only in the second one are your suspects.
2. **CPU profiles and flame graphs** — a statistical record of where the CPU spent time. Useful for "why is this slow," but a different investigation from "why is memory growing."
3. **Event-loop lag** — the gap between when Node *scheduled* a callback and when it *actually ran*. Healthy is single-digit milliseconds. When a CPU-heavy function starves the loop, or the GC is thrashing, this number climbs — and every user feels it as latency.

None of these require exotic tools. Everything in this lesson uses `--inspect`, the Chrome DevTools protocol, `perf_hooks`, and a small amount of `v8` module API — all built into Node.

---

## What's Actually Happening

### The V8 Heap in Brief

V8 organizes memory into a *heap* made of several spaces. The two you care about most are:

- **New space (nursery):** Very small, very fast. Newly allocated objects land here. Most die young — they never survive past the first GC pass. A "minor GC" (also called Scavenge) runs frequently and cheaply, collecting dead young objects.
- **Old space:** Objects that survived minor GC get *promoted* here. Old space is larger and collected by a "major GC" (Mark-Sweep-Compact), which is more expensive and pauses the JS thread longer (though V8 does much of the work concurrently and incrementally to reduce pause times).

```mermaid
stateDiagram-v2
    [*] --> NewSpace: object allocated
    NewSpace --> [*]: dies young (minor GC / Scavenge)
    NewSpace --> OldSpace: survives minor GC (promotion)
    OldSpace --> [*]: unreachable (major GC / Mark-Sweep-Compact)
    OldSpace --> OldSpace: still referenced = retained (leaks live here)
```

**An object leaks by getting promoted to old space and then never becoming unreachable — so leaks always show up as old-space growth.**

Because major GC is triggered when old space fills up, a leak causes more frequent major GCs, which causes more pause time, which worsens event-loop lag, which shows up as latency for users. The chain is mechanical.

### What "Retained" Means

An object is *alive* if it is reachable from a GC root: global variables, the current call stack, active closures, and certain internal Node handles. In the Chrome heap snapshot UI, the *retaining path* is the chain of references from a root down to the leaked object. Finding that path is the core skill of leak diagnosis.

> **Common misconception:** "JavaScript has garbage collection, so circular references and forgotten objects get cleaned up automatically — leaks aren't really possible." The GC only frees *unreachable* objects. Anything still referenced from a root (a module-level `Map`, a live timer, a listener list) is working-as-intended memory to the GC, no matter how useless it is to you. JS leaks are almost always *reachability* bugs, not GC bugs.

### Common Leak Sources

| Pattern | Why it leaks |
|---|---|
| Unbounded cache (`Map`, object, array that only grows) | Every entry is a strong reference; nothing evicts old ones |
| Closure over a large scope | The closure keeps the entire outer scope alive as long as the function reference lives |
| `EventEmitter.on` called per request | Each `.on()` adds a listener; if the emitter outlives the request the listener list grows forever |
| `setTimeout` / `setInterval` never cleared | The timer handle keeps its callback (and its closure) alive |
| Circular reference through a long-lived object | Cycles themselves are collectable, but if *any* reference in the cycle is reachable from a root the whole graph stays alive |
| Node.js `http.Agent` with `keepAlive` and no max | Sockets accumulate because the pool never shrinks |

### The Inspector and CDP

When you launch Node with `--inspect` (or `--inspect-brk` to pause before the first line), Node opens a WebSocket endpoint that speaks the Chrome DevTools Protocol (CDP). Chrome DevTools, VS Code, and tools like `clinic` all connect to this endpoint. Through CDP you can:

- Take heap snapshots (serialized as `.heapsnapshot` JSON)
- Start and stop CPU profiling
- Query runtime statistics
- Set breakpoints and step through code

The `node:inspector` module exposes CDP programmatically from inside the process itself, which is how you automate snapshot capture in tests or health endpoints.

### `perf_hooks` and Event-Loop Lag

The `perf_hooks` module (built-in) gives you high-resolution timing via `performance.now()` (monotonic clock, sub-millisecond precision) and a `PerformanceObserver` API for measuring named marks and measures.

Node also ships a built-in event-loop delay histogram: `perf_hooks.monitorEventLoopDelay()` (Node 11.10+), which reports percentiles (`h.percentile(99)`) with nanosecond-resolution values. It is the production-grade option. The hand-rolled version below is worth knowing because it shows exactly what "lag" means: schedule a callback for time T, measure how late it actually fires.

```js
// Canonical event-loop lag sampler
function measureLag(intervalMs = 1000) {
  let last = performance.now();
  const timer = setInterval(() => {
    const now = performance.now();
    const lag = now - last - intervalMs; // positive = delayed
    last = now;
    console.log(`event-loop lag: ${lag.toFixed(2)} ms`);
  }, intervalMs);
  timer.unref(); // don't keep the process alive just for this
  return timer;
}
```

Production services export this as a gauge metric (Prometheus, StatsD, etc.). A healthy Node service under moderate load typically shows lag of a few milliseconds. Anything consistently over ~100 ms means CPU saturation or GC pressure.

---

## The Workflow (Copy This)

This is the procedure for diagnosing a memory leak cold. Follow it in order; don't skip ahead to "fix it."

```mermaid
flowchart TD
    A[Step 0: Build/identify the leaking service] --> B[Step 1: Launch with --inspect]
    B --> C[Step 2: Snapshot A - baseline]
    C --> D[Step 3: Apply load - 1000+ requests]
    D --> E[Step 4: Snapshot B]
    E --> F[Step 5: Comparison view, sort by Size Delta,<br/>trace Retainers to the retaining path]
    F --> G[Step 6: Fix the retention - bound the cache,<br/>dedupe the listener]
    G --> H[Step 7: Re-run load; confirm flat sawtooth floor<br/>+ low event-loop lag]
    H -->|floor still rising| C
```

**The load between the two snapshots is what makes the leak visible — the diff, not either snapshot alone, is the evidence.**

### Step 0 — Build the deliberately leaking service

Create `leaky-server.js`. This is your controlled patient:

```js
// leaky-server.js
const http = require('node:http');
const { EventEmitter } = require('node:events');

// THE LEAK: a module-level Map that accumulates one entry per request,
// keyed by a unique ID, never evicted.
const requestCache = new Map();

// A shared emitter — we'll register a listener per request (another leak).
const globalEmitter = new EventEmitter();
globalEmitter.setMaxListeners(0); // silence the warning so we can observe the leak cleanly

let reqId = 0;

const server = http.createServer((req, res) => {
  const id = ++reqId;

  // Leak 1: cache entry that never leaves
  requestCache.set(id, {
    url: req.url,
    headers: req.headers,
    body: Buffer.alloc(1024 * 10), // 10 KB per request
  });

  // Leak 2: listener registered per request on a long-lived emitter
  globalEmitter.on('tick', () => {
    // captures `id` and `req` in its closure
    void id;
  });

  res.writeHead(200);
  res.end('ok');
});

server.listen(3000, () => console.log('listening on :3000'));
```

### Step 1 — Launch with the inspector

```bash
node --inspect leaky-server.js
```

Node prints something like:

```
Debugger listening on ws://127.0.0.1:9229/...
listening on :3000
```

Open Chrome and navigate to `chrome://inspect`. Click "Open dedicated DevTools for Node" — this opens a DevTools window connected to your process.

### Step 2 — Take the baseline heap snapshot

In DevTools, go to the **Memory** tab. Select "Heap snapshot" and click **Take snapshot**. This is snapshot A — "before load."

### Step 3 — Apply load

In another terminal, hammer the server:

```bash
# requires curl; loop 2000 requests quickly
for i in $(seq 1 2000); do curl -s http://localhost:3000/ > /dev/null; done
```

Or use a tool like `autocannon` or `hey`. The goal is 1000–5000 requests so the leak is visible.

### Step 4 — Take the second heap snapshot

Back in the DevTools Memory tab, take snapshot B. Its total heap size should be significantly larger than snapshot A's.

### Step 5 — Compare snapshots to find the retaining path

In the snapshot B view, switch the top dropdown from "Summary" to **"Comparison"** and select snapshot A as the baseline. Sort by "Size Delta" descending. You will see object types whose count and size grew between the two snapshots.

Look for:
- `(array)` entries growing — often the backing store of a `Map` or array
- `system / Context` objects — V8's internal representation of a closure's captured scope
- Objects whose constructor name matches something in your application code

Click on a suspicious entry. The **Retainers** panel at the bottom shows the chain of references keeping the object alive — the retaining path. Trace it upward until you recognize the root. In our leaky server you will find `requestCache` (the `Map`) holding `Object` instances, each of which holds a 10 KB `Buffer`.

### Step 6 — Fix the leak

```js
// leaky-server-fixed.js
const http = require('node:http');
const { EventEmitter } = require('node:events');

// Fix 1: bounded LRU cache (manual or via a library like `lru-cache`)
const MAX_CACHE = 100;
const requestCache = new Map();

function cacheSet(id, value) {
  requestCache.set(id, value);
  // evict oldest entry once we exceed the limit
  if (requestCache.size > MAX_CACHE) {
    const oldest = requestCache.keys().next().value;
    requestCache.delete(oldest);
  }
}

const globalEmitter = new EventEmitter();
// Fix 2: register the listener ONCE at startup, not per request
globalEmitter.on('tick', () => { /* shared handler */ });

let reqId = 0;

const server = http.createServer((req, res) => {
  const id = ++reqId;
  cacheSet(id, {
    url: req.url,
    headers: req.headers,
    body: Buffer.alloc(1024 * 10),
  });
  res.writeHead(200);
  res.end('ok');
});

server.listen(3000, () => console.log('listening on :3000'));
```

### Step 7 — Confirm the fix with metrics

Add event-loop lag monitoring and a periodic heap stat print to your fixed server:

```js
const { performance } = require('node:perf_hooks');
const v8 = require('node:v8');

// Event-loop lag sampler
const LAG_INTERVAL = 1000;
let last = performance.now();
setInterval(() => {
  const now = performance.now();
  const lag = now - last - LAG_INTERVAL;
  last = now;
  const heap = v8.getHeapStatistics();
  console.log(JSON.stringify({
    lagMs: lag.toFixed(2),
    heapUsedMB: (heap.used_heap_size / 1024 / 1024).toFixed(1),
    heapTotalMB: (heap.total_heap_size / 1024 / 1024).toFixed(1),
  }));
}, LAG_INTERVAL).unref();
```

Run the fixed server under the same load. Heap used should show the GC sawtooth — climbing during load, dropping after, floor *not* rising — and event-loop lag should stay in the low single-digit milliseconds.

Take two more heap snapshots with the fixed server. The comparison delta should be small, dominated by internal Node bookkeeping rather than your application objects.

---

## Produce the Artifact

Below is the full diagnostic toolkit as a self-contained file you can drop into any project. It combines the lag sampler, periodic heap stats, and a programmatic snapshot trigger (useful for automated tests or health endpoints):

```js
// diagnostic-toolkit.js
// Usage: require this file early in your server startup.
// Exports: triggerSnapshot(), getLagStats()

'use strict';

const { performance } = require('node:perf_hooks');
const v8 = require('node:v8');
const fs = require('node:fs');
const path = require('node:path');

// ── Event-loop lag tracking ──────────────────────────────────────────────────

const LAG_WINDOW = 60; // keep last 60 samples
const lagSamples = [];
let lastTick = performance.now();
const LAG_INTERVAL_MS = 1000;

const lagTimer = setInterval(() => {
  const now = performance.now();
  const lag = now - lastTick - LAG_INTERVAL_MS;
  lastTick = now;
  lagSamples.push(lag);
  if (lagSamples.length > LAG_WINDOW) lagSamples.shift();
}, LAG_INTERVAL_MS);
lagTimer.unref();

function getLagStats() {
  if (lagSamples.length === 0) return { p50: 0, p95: 0, p99: 0, max: 0 };
  const sorted = [...lagSamples].sort((a, b) => a - b);
  const p = (pct) => sorted[Math.floor((pct / 100) * sorted.length)] ?? sorted[sorted.length - 1];
  return {
    p50: +p(50).toFixed(2),
    p95: +p(95).toFixed(2),
    p99: +p(99).toFixed(2),
    max: +sorted[sorted.length - 1].toFixed(2),
  };
}

// ── Heap statistics ──────────────────────────────────────────────────────────

function getHeapStats() {
  const h = v8.getHeapStatistics();
  return {
    heapUsedMB: +(h.used_heap_size / 1048576).toFixed(1),
    heapTotalMB: +(h.total_heap_size / 1048576).toFixed(1),
    externalMB: +(h.external_memory / 1048576).toFixed(1),
    heapLimitMB: +(h.heap_size_limit / 1048576).toFixed(1),
  };
}

// ── Programmatic heap snapshot ───────────────────────────────────────────────
// v8.writeHeapSnapshot() (added in Node 11.13.0) writes directly — no CDP
// connection or --inspect flag required.

function triggerSnapshot(dir = process.cwd()) {
  const filePath = v8.writeHeapSnapshot(dir);
  console.log(`[diag] heap snapshot written: ${filePath}`);
  return filePath;
}

// ── Periodic console report ──────────────────────────────────────────────────

const reportTimer = setInterval(() => {
  console.log('[diag]', JSON.stringify({ ...getHeapStats(), lag: getLagStats() }));
}, 10_000);
reportTimer.unref();

module.exports = { triggerSnapshot, getLagStats, getHeapStats };
```

**To use in tests:**

```js
const { triggerSnapshot, getLagStats } = require('./diagnostic-toolkit');

// After reproducing the suspected leak:
const snapshotA = triggerSnapshot('./snapshots');

// ... run load ...

const snapshotB = triggerSnapshot('./snapshots');
// Open both .heapsnapshot files in Chrome DevTools > Memory > Load snapshot
// then switch to Comparison view.

const lag = getLagStats();
console.assert(lag.p99 < 50, `P99 event-loop lag too high: ${lag.p99} ms`);
```

---

## CPU Profiling and Flame Graphs

Memory leaks and CPU bottlenecks are different problems with different tools, but the inspector workflow is similar.

### Taking a CPU Profile

In Chrome DevTools, go to the **Profiler** tab. Click **Start**. Run your load. Click **Stop**. DevTools shows a "flame chart" (time on X axis, call stack on Y axis) and a "bottom-up" or "top-down" table.

Programmatically:

```js
const inspector = require('node:inspector');
const fs = require('node:fs');

const session = new inspector.Session();
session.connect();

session.post('Profiler.enable', () => {
  session.post('Profiler.start', () => {
    // ... run the workload ...
    setTimeout(() => {
      session.post('Profiler.stop', (err, { profile }) => {
        fs.writeFileSync('profile.cpuprofile', JSON.stringify(profile));
        session.disconnect();
        console.log('CPU profile written to profile.cpuprofile');
      });
    }, 5000);
  });
});
```

Load `profile.cpuprofile` in Chrome DevTools > Profiler > Load. The flame graph shows call stacks sampled at a fixed interval (roughly every millisecond by default). Wide bars mean the function was on the stack a lot — those are your hot paths.

### Reading a Flame Graph

- **Wide leaf bar (top of the flame in classic orientation)** = this function itself is expensive (self time).
- **Wide bar because children are wide** = this function calls expensive children; it's a coordinator, not the culprit. Look deeper.
- **Flat, wide "plateau"** that is not your code = likely V8 internals (garbage collection, JIT compilation). If GC time dominates, your allocation rate is too high — look for hot paths creating many short-lived objects.

### clinic.js

The `clinic` suite (from NearForm, installable via npm) wraps `--inspect` tooling with an opinionated HTML report generator. `clinic doctor` runs your process, collects CPU, memory, and event-loop data, and produces a report with annotated findings; `clinic flame` generates interactive flame graphs. Excellent for quick investigations without manually navigating DevTools, though primarily a development-environment tool.

---

## Distinguishing a Leak from Healthy GC Sawtooth

This is the judgment call that trips up engineers reading their first heap graph.

> **Common misconception:** "The heap graph keeps climbing between GCs, so we have a leak." Climb-and-drop is what a healthy heap looks like. The diagnostic signal is not the peaks — it's the *floor*: the post-GC low-water mark. Flat floor = healthy. Monotonically rising floor = leak.

**Healthy sawtooth:**
- Heap climbs during load, falls sharply after GC.
- The *floor* of each sawtooth (post-GC low-water mark) is roughly constant over time.
- GC pauses stay short (instrument with a `PerformanceObserver` observing `'gc'` entries if you need pause durations).

**Leak signature:**
- The floor of each sawtooth is higher than the previous one.
- GC runs more frequently as old space fills.
- `used_heap_size` / `heap_size_limit` ratio climbs toward 1.0.
- The process eventually OOMs or becomes unresponsive.

**Allocation-heavy but not a leak:**
- Heap climbs steeply and falls steeply — large objects are created and released correctly.
- Fix here is not to plug a leak but to *reduce allocation rate* (reuse buffers, use object pools, avoid creating closures in hot loops).

```mermaid
flowchart TD
    A[Heap graph over time under load] --> B{Post-GC floor rising<br/>across cycles?}
    B -->|Yes, monotonically| C[LEAK: snapshot-diff,<br/>trace retaining path]
    B -->|No, floor stable| D{Steep climbs + heavy<br/>GC activity?}
    D -->|Yes| E[Allocation pressure:<br/>reduce allocation rate<br/>in hot paths]
    D -->|No| F[Healthy sawtooth:<br/>no action]
    B -->|Unclear| G[Run longer under load,<br/>watch the floor]
```

**Read the floor, not the peaks: a rising floor means leak, a stable floor with heavy churn means allocation pressure, and a stable floor with modest churn means healthy.**

When in doubt, let the process run longer. A true leak's floor rises monotonically; normal GC variance stabilizes.

---

## Benchmarking Honestly

A section on performance would be incomplete without a warning about microbenchmarks.

### The Microbenchmark Traps

1. **V8 JIT warm-up**: V8 starts interpreting your code and progressively JIT-compiles hot functions. Measuring the first few iterations includes compilation overhead, not steady-state performance. Always warm up with many iterations before measuring.

2. **Dead-code elimination**: V8 can detect that a computation's result is never used and *eliminate it*. Your benchmark of a pure function may be measuring nothing. Force the result to be observed (store it, log it, XOR-accumulate it into a variable).

3. **Single-operation timing**: `Date.now()` has millisecond resolution and significant jitter. Use `performance.now()` for sub-millisecond measurements, and measure *batches* of operations (e.g., 100,000 iterations), then divide.

4. **Comparing unlike things**: Benchmarks mean nothing without a baseline. Benchmark against the current code you are considering replacing, not in isolation.

5. **Wrong environment**: A developer laptop has the OS scheduler, background processes, and power management interfering. Treat laptop benchmarks as directional; validate on production-like hardware before making architectural decisions.

**A minimal honest benchmark:**

```js
const { performance } = require('node:perf_hooks');

function subjectUnderTest(n) {
  // ... whatever you are measuring
  return n * 2;
}

// Warm up
for (let i = 0; i < 10_000; i++) subjectUnderTest(i);

// Measure
const ITERATIONS = 1_000_000;
let sink = 0; // force result to be observed
const start = performance.now();
for (let i = 0; i < ITERATIONS; i++) {
  sink ^= subjectUnderTest(i);
}
const elapsed = performance.now() - start;

console.log(`${ITERATIONS} iterations in ${elapsed.toFixed(2)} ms`);
console.log(`${(ITERATIONS / elapsed * 1000).toFixed(0)} ops/sec`);
console.log('sink:', sink); // prevent dead-code elimination
```

---

## Pitfalls

### Pitfall 1: Taking snapshots under no load and seeing nothing

**The mistake:** You capture two snapshots while the server is idle. The delta is tiny. You conclude there is no leak.

**The fix:** Take snapshots *while load is running* or immediately after a known burst. If the cache only grows when requests arrive, you must run requests between snapshot A and snapshot B.

### Pitfall 2: Confusing "heap total" with "heap used"

**The mistake:** You watch `process.memoryUsage().heapTotal` and conclude the heap is growing, but `heapUsed` is flat.

**The fix:** V8 pre-allocates heap capacity and may expand it even when used memory is not leaking. Watch `heapUsed`. Also watch `external` (memory outside the V8 heap held by native modules and `Buffer`) — leaks in native addons show up there, not in `heapUsed`.

### Pitfall 3: Fixing the wrong object

**The mistake:** You see `(array)` as the largest delta in the comparison view and guess it is your application array. You bound your array and the leak persists.

**The fix:** V8 uses internal arrays (`JSArray` backing stores, `FixedArray`) for many structures — `Map` entries, `Set` entries, event listener lists. Always trace the *retaining path* to find who owns the array before assuming you know what it is.

### Pitfall 4: `setMaxListeners(0)` hiding listener leaks

**The mistake:** You silence the "MaxListenersExceededWarning" with `emitter.setMaxListeners(0)` and stop monitoring listener counts.

**The fix:** The warning is a diagnostic signal, not noise. Leave the default limit in place (or set a reasonable number). If you intentionally add many listeners, use a single shared listener with internal dispatch instead of `.on()` per consumer.

### Pitfall 5: Measuring event-loop lag with `Date.now()`

**The mistake:** You use `Date.now()` for lag measurement and see noisy, sometimes negative values.

**The fix:** `Date.now()` can jump backward on clock adjustments and has only millisecond precision. Use `performance.now()`, which is monotonic and high-resolution.

### Pitfall 6: Forgetting `timer.unref()` on diagnostic timers

**The mistake:** Your lag sampler keeps the process alive after all real work is done (e.g., in a test suite), causing tests to hang.

**The fix:** Call `.unref()` on any diagnostic timer. This tells Node not to count it as a reason to keep the event loop running.

### Pitfall 7: Interpreting a CPU profile without understanding inlining

**The mistake:** You see a function taking 0% self-time and dismiss it, even though it is the architectural bottleneck.

**The fix:** V8 often inlines small hot functions — their cost is attributed to the *caller* in the profile. Look at the full call tree and the "total time" (self + children) column, not just self-time.

### Pitfall 8: Drawing conclusions from a single snapshot

**The mistake:** You take one snapshot, see large `String` or `Array` objects, and start optimizing.

**The fix:** Snapshots show *size* but not *growth*. You need the comparison between two snapshots to identify growth. A large object present in both snapshots (same identity) is not a leak — it is a stable object.

---

## Terms Used

**Heap snapshot**
A serialized dump of every object in the V8 heap at a point in time, including object types, sizes, and references. Stored as `.heapsnapshot` JSON; opened in the Chrome DevTools Memory tab.

**Retaining path**
The chain of references from a GC root (global, stack, native handle) down to a specific object. An object is alive as long as at least one retaining path exists. Finding the unexpected retaining path is the core of leak diagnosis.

**GC root**
An object always considered alive by the garbage collector: global variables, the current execution stack, active closures referenced from the stack, and certain internal Node handles (timers, open sockets, etc.).

**New space / nursery**
The small, fast region of the V8 heap where newly allocated objects land. Collected by minor GC (Scavenge). Most objects die here.

**Old space**
The larger heap region where objects that survived minor GC are promoted. Collected by major GC (Mark-Sweep-Compact). Memory leaks accumulate here.

**Minor GC (Scavenge)**
Fast, frequent garbage collection pass that only examines new space. Cheap because it processes only a small area.

**Major GC (Mark-Sweep-Compact)**
Full heap collection that marks reachable objects, sweeps dead ones, and compacts fragmented memory. More expensive; responsible for longer GC pause times.

**Event-loop lag**
The difference between when a callback was scheduled (e.g., `setTimeout(fn, 100)`) and when it actually executed. Positive lag indicates the event loop was busy. The single most useful health signal of a Node service under stress.

**`perf_hooks`**
The Node built-in module providing the Web Performance API (`performance.now()`, `PerformanceObserver`, `performance.mark()`, `performance.measure()`) plus Node-specific tools like `monitorEventLoopDelay()`. Gives high-resolution, monotonic timing.

**`v8.getHeapStatistics()`**
Synchronous Node API returning heap counters: `used_heap_size`, `total_heap_size`, `heap_size_limit`, `external_memory`, and others. Cheap; safe to call in production on a timer.

**`v8.writeHeapSnapshot(directory)`**
Writes a `.heapsnapshot` file to disk programmatically without needing a CDP connection. Added in Node 11.13.0. Returns the file path written.

**Chrome DevTools Protocol (CDP)**
The WebSocket-based protocol Node exposes via `--inspect`. Provides remote debugging, heap inspection, CPU profiling, and more. Chrome DevTools, VS Code, and third-party tools (clinic, node-inspect) all speak CDP.

**Flame graph**
A visualization of CPU profiling data: X axis is time (or total sample count), Y axis is call-stack depth. Wide bars mean the function was on the stack frequently. Classic orientation puts leaf frames (hottest code) at the top.

**`inspector` module**
Node's built-in module for connecting to the CDP endpoint from within the same process. Used to automate heap snapshots and CPU profiling without an external DevTools client.

**`clinic`**
An open-source suite of diagnostic tools (clinic doctor, clinic flame, clinic bubbleprof, clinic heapprofiler) that wrap `--inspect` and `perf_hooks` into opinionated HTML reports. Installable via npm, primarily useful in development.

**Sawtooth pattern**
The normal shape of a heap-over-time graph: memory climbs during allocation, drops sharply after GC, climbs again. The post-GC floor should be stable. A rising floor indicates a leak.

**Promotion (object promotion)**
When a V8 object survives minor GC, it is moved from new space to old space. This is normal behavior. Leaks consist of objects that are promoted and then never collected from old space.

**`process.memoryUsage()`**
Node API returning: `rss` (resident set size — total process memory), `heapTotal`, `heapUsed`, `external` (native allocations outside V8 heap, including Buffer data), and `arrayBuffers`. Cheap to call.

**LRU cache**
Least-Recently-Used cache: a bounded cache that evicts the entry not accessed for the longest time when full. The standard fix for an unbounded accumulating `Map`.

---

## Going Deeper

### What to Study Next

**V8 internals:** Mathias Bynens and Benedikt Meurer have published extensively on V8's object representation, hidden classes, and inline caches. Understanding why object shape matters helps you write code that JIT-compiles well. The V8 blog (v8.dev) is the primary source.

**`clinic` suite:** `clinic doctor` can identify event-loop blockage, I/O problems, and memory pressure from a single run — the fastest way to triage "something is wrong" on a known-good codebase. Install globally, run against your server, read the annotated report.

**`autocannon` and `wrk`:** Honest load testing at the HTTP level. Use these instead of `curl` loops — they respect connection limits, report latency percentiles, and produce reproducible results.

**OpenTelemetry:** At production scale, you cannot run `--inspect` on a live server. Structured metrics (lag, heap used, GC pause time) exported via OpenTelemetry into Prometheus or Datadog replace the DevTools workflow for always-on observability.

**Node.js diagnostics guide:** The official Node.js website maintains a "Diagnostics" section covering memory, CPU, and event-loop analysis workflows. Check the version-specific documentation — tooling and API availability change across Node major releases.

### Bridge to L10

Lesson 10 closes the curriculum by asking: how do all these diagnostic capabilities operate in production, where you cannot attach a debugger and must design for observability from the start? The final rung ties graceful shutdown, structured logging, health endpoints, and supply-chain security into a service that can be deployed, observed, and shut down cleanly under a real orchestrator — without its author present.

---

## Check yourself

1. A colleague shows you a heap graph that climbs and drops repeatedly under load and says "we're leaking memory." What single feature of the graph tells you whether they're right?
2. You take a heap snapshot, see 200 MB of `(array)` objects, and are tempted to hunt for a big array in your code. What two mistakes are you about to make, and what should you do instead?
3. Why does a memory leak eventually show up as *latency* for users, even before the process runs out of memory? Walk the causal chain.
4. Name two ways to measure event-loop lag in Node, and explain why `Date.now()` is the wrong clock for either.
5. Your microbenchmark shows a pure function running at 2 billion ops/sec. Why should you be suspicious, and what's the fix?

<details><summary>Answers</summary>

1. The post-GC *floor* (low-water mark). Climb-and-drop is a healthy sawtooth; only a floor that rises monotonically across GC cycles indicates a leak.
2. (a) A single snapshot shows size, not growth — you need a comparison between two snapshots to see what's accumulating. (b) `(array)` is often a V8-internal backing store (`Map`/`Set` entries, listener lists), not your application array — trace the retaining path in the Retainers panel to find the real owner.
3. Retained objects get promoted to old space → old space fills faster → major GC (Mark-Sweep-Compact) runs more often, with longer pauses → GC pauses block the JS thread → event-loop lag rises → every scheduled callback (including request handling) runs late → users see latency.
4. Built-in `perf_hooks.monitorEventLoopDelay()` (percentile histogram), or a hand-rolled `setInterval` that measures actual-minus-scheduled delay with `performance.now()`. `Date.now()` is wall-clock (can jump backward on clock adjustments) and only millisecond-resolution; `performance.now()` is monotonic and sub-millisecond.
5. V8 likely dead-code-eliminated the computation because its result was never used — the benchmark measured nothing. Force the result to be observed (e.g., XOR-accumulate into a `sink` variable and log it), and warm the function up before measuring so JIT compilation isn't in the measured window.

</details>

---

## TL;DR

- Healthy heap = sawtooth with a **flat post-GC floor**; a **rising floor** = leak; steep churn with flat floor = allocation pressure (reduce allocation rate, don't hunt a leak).
- Leaks are reachability bugs: something (unbounded `Map`, per-request `.on()` listener, uncleared timer, over-captured closure) keeps a retaining path from a GC root alive; leaked objects accumulate in **old space**.
- Diagnosis recipe: `--inspect` → snapshot A → apply load → snapshot B → DevTools **Comparison** view sorted by Size Delta → trace the **Retainers** panel to the owning root → fix → re-run load and confirm the floor is flat.
- `(array)` and `system / Context` deltas are usually V8 internals (Map backing stores, closure scopes) — the retaining path, not the type name, tells you whose they are.
- Measure event-loop lag with `perf_hooks.monitorEventLoopDelay()` or a `performance.now()`-based interval sampler; single-digit ms is healthy, sustained 100+ ms means CPU saturation or GC pressure. Always `.unref()` diagnostic timers.
- `v8.writeHeapSnapshot()` (Node 11.13.0+) captures snapshots programmatically — no DevTools attached; `v8.getHeapStatistics()` and `process.memoryUsage()` are cheap enough for production timers.
- Watch `heapUsed`, not `heapTotal` (V8 pre-allocates capacity); watch `external` for native/Buffer leaks that never appear in the JS heap.
- CPU work is a different investigation: sample a profile (DevTools Profiler or `node:inspector`), read the flame graph — wide leaf bars are hot code, 0% self-time can hide inlined bottlenecks in the caller.
- Benchmark honestly: warm up the JIT, defeat dead-code elimination with a `sink`, batch iterations with `performance.now()`, compare against a baseline, distrust laptop numbers.
- At production scale, replace the DevTools workflow with exported metrics (lag, heap, GC pauses) via OpenTelemetry/Prometheus — you can't attach `--inspect` to a live box.
