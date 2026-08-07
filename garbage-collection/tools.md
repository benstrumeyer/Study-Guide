# Garbage Collection: Tools

> The staff engineer's instrument panel for a running collector — what each gauge measures, how to read it under pressure, and what none of them will ever tell you.

You do not debug a collector by staring at code. The collector runs in another thread, on another clock, against a heap that changes shape thousands of times a second. Everything you learn about it, you learn through instruments. This page is the panel: the log that narrates every collection, the snapshot that freezes the object graph, the profiler that names the allocation sites, the metrics feed that trends occupancy over hours, and the pacing knobs that are as much a diagnostic probe as they are a fix. Master the panel and the collector stops being a black box that occasionally freezes your service — it becomes a machine you can read.

Everything here builds on the diagnostic spine from [Rung 9](./lessons/L09-leak-diagnosis-and-tuning.md): *heap occupancy after full collection, trended over time, is the single most diagnostic chart in GC*. The tools exist to produce and interrogate that chart and its neighbors.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| **GC log / trace** (`--trace-gc`, `-Xlog:gc*`, `GODEBUG=gctrace=1`) | "How often, how long, and why is the collector running — and is post-GC heap climbing?" | First, always. It's the collector narrating itself; enable it before the incident. |
| **Heap snapshot / dump** (Chrome DevTools, `v8.writeHeapSnapshot()`, JVM heap dump + Eclipse MAT) | "What is alive right now, who retains it, and what frees the most if it dies?" | When post-GC heap is *climbing* — you have a leak and need to find the holder. |
| **Dominator-tree / retained-size view** (MAT, DevTools memory panel) | "Which single object's death reclaims the most memory?" | Inside a snapshot, always — it's the sort key that finds the holder, not the cargo. |
| **Allocation profiler** (Go `pprof` heap profile, V8 allocation sampling/timeline, JVM allocation profiling / async-profiler / JFR) | "*Where in my code* is the garbage being born?" | When the heap is flat but GC CPU is high — allocation pressure, not a leak. |
| **Runtime metrics feed** (`runtime/metrics`, JMX/MXBeans, V8 `PerformanceObserver` GC entries) | "What's the trend across hours, and what's the pause *distribution*?" | For dashboards and alerts — the always-on view that fires the pager. |
| **Pacing / tuning knobs** (`GOGC`, soft memory limit, pause-time targets, heap sizing) | "What is the collector *trying* to do, and how does it respond when I change its goal?" | As a probe (does behavior move as theory predicts?) and, last, as a fix. |

## Core tools, deeply

### The GC log / trace — the collector's confession

**What it is.** Every major runtime will narrate its collections if asked: one line per collection giving the type (young/minor vs. mixed/major vs. full), the cause, heap size before → after, and the pause duration. On the JVM it's unified logging (`-Xlog:gc*`); on Node/V8 it's `--trace-gc`; on Go it's `GODEBUG=gctrace=1`, which prints heap goal, live heap, pause components, and the collector's CPU share per cycle. CPython narrates its cycle detector through the `gc` module's debug flags.

**How a staff engineer actually uses it.** The tutorial reads one line. You read the *shape of the stream*. You are never asking "how big was this pause" — you are asking three trend questions the individual lines can only answer in aggregate: (1) Is `heap-after-full-GC` climbing over hours, or flat? That one line splits your whole world into leak vs. everything-else. (2) Which collection *type* dominates the CPU — a flood of minor/scavenge lines means allocation pressure; ballooning full/major pauses mean live-set growth. (3) What's in the *cause* field — allocation failure vs. an occupancy threshold vs. an explicit trigger tells you whether the collector is reacting or being provoked. You pipe the log to a file and trend it; you do not eyeball it line by line.

**One power move.** Turn the log on in production *permanently*, before anything is wrong, and ship its post-GC-occupancy and pause-percentile series to your dashboards. The narration is cheap — near-zero overhead — and it is the one artifact you cannot reconstruct after the incident. A leak that's been climbing for three days is obvious in a three-day trend and invisible in a snapshot taken once it's already on fire.

**Its blind spot.** The log tells you the collector is keeping a lot of memory alive. It will never tell you *what* that memory is or *who* is holding it. It sees bytes and durations, not object identity. The moment the trend says "leak," the log has done its whole job and hands you to the snapshot.

### The heap snapshot + the dominator tree — freezing the crime scene

**What it is.** A snapshot is a serialized capture of the entire live object graph — every object, its size, and its outgoing references — taken *after a forced collection* so you're looking at survivors, not corpses awaiting pickup. Chrome DevTools takes them for V8/Node (also `v8.writeHeapSnapshot()` programmatically); on the JVM you capture a heap dump and open it in Eclipse MAT. Every object carries two sizes: **shallow** (its own bytes) and **retained** (everything that becomes unreachable if it dies), and the retained number is computed from the **dominator tree** — the object graph reorganized so each object hangs under the dominator through which all root paths must pass.

**How a staff engineer actually uses it.** You never scroll the object list. You do exactly two things: sort by **retained size**, and walk the **retainer path** from the root end. Sorting by count or shallow size shows you the cargo — a million innocent little strings — and wastes the afternoon. Retained size on the dominator view surfaces the *holder*: the 64-byte map whose retained size is 800 MB. Then you read the retainer path (the tools call it "path to GC root") from the root downward, and the first frame you recognize as your own long-lived state is almost always the finger to cut. As [L09](./lessons/L09-leak-diagnosis-and-tuning.md) puts it: the snapshot's job is to find the finger.

**One power move.** The three-snapshot technique. One snapshot can't distinguish a leak from a healthy-but-large heap, because growth is a property of *comparison*, not of any single frame. So: snapshot at steady state → run the suspect operation N times *and its release step* → snapshot → run the batch again → snapshot. Then ask the tool for objects allocated between snapshots 1 and 2 that are still alive at snapshot 3. Those had two full opportunities plus intervening collections to die and didn't — they're either genuine long-lived state or your leak, and nothing else survives the filter.

**Its blind spot.** A snapshot is a single instant. It cannot show you *rate* — how fast garbage is being created and destroyed — because everything ephemeral is already gone by the time the forced collection completes. If your problem is churn rather than accumulation (flat heap, screaming GC CPU), the snapshot looks perfectly healthy and lies to you by omission. That's the allocation profiler's job.

### The allocation profiler — catching garbage at birth

**What it is.** Where the snapshot shows what *survived*, the allocation profiler shows what was *born* and where. Go's `pprof` heap profile samples allocations and organizes them by allocation site (the call stack that created the object); V8 offers allocation sampling and an allocation timeline; the JVM has allocation profiling through tools like async-profiler and Java Flight Recorder; Python has `tracemalloc` for allocation-site tracking. The organizing axis is the *stack that allocated*, which is a fundamentally different lens from the object-graph snapshot.

**How a staff engineer actually uses it.** You reach for it when the log says "flat heap, high GC CPU" — allocation pressure, not a leak. The question is no longer "who's holding this" but "which hot path is minting per-request garbage." You profile under representative load, sort allocation sites by bytes, and attack the top few: the JSON reserialized on every call, the intermediate slice rebuilt in a loop, the boxing in a tight numeric path. Recall from [Rung 5](./lessons/L05-generational-collection.md) that scavenge cost scales with *survivors*, not corpses — so cheap short-lived garbage in the nursery is nearly free, and the profiler's real value is finding the allocation that's needlessly *promoted* or the volume so high it forces collections regardless.

**One power move.** Correlate the allocation profile with the promotion rate from the GC log. A high allocation site whose objects all die young is often fine — leave it alone (premature pooling is its own bug, per [Rung 10](./lessons/L10-architect-judgment.md)). A *moderate* allocation site whose objects keep getting tenured into the old generation is the expensive one, because it's converting cheap nursery garbage into expensive old-gen work. The profiler alone can't see that distinction; the profiler plus the log can.

**Its blind spot.** Sampling profilers see *volume and location*, not *lifetime* or *reachability*. They'll happily point at a huge, totally healthy allocation site (a buffer you allocate once and reuse) and stay silent about a tiny allocation that leaks one object per request forever. Volume is not the same as harm — a profiler ranks by bytes born, and harm is about which of those bytes refuse to die.

### The runtime metrics feed — the always-on trend

**What it is.** The programmatic, structured view the log gives you as prose: Go's `runtime/metrics` and `runtime.MemStats`, the JVM's garbage-collector MXBeans over JMX, and V8's GC entries surfaced through `PerformanceObserver`. This is what feeds dashboards and alerts rather than a human's eyes.

**How a staff engineer actually uses it.** You build exactly three panels and one alert. Panels: post-full-GC heap occupancy (the leak detector), GC CPU share (the pressure detector), and pause duration *percentiles* — p50, p99, p99.9 (the latency detector). The alert fires on GC CPU share and post-GC occupancy climbing, *not* on out-of-memory — because the death spiral (back-to-back collections each reclaiming slivers) collapses throughput well before the OOM error ever prints. GC pain is tail pain: a 5 ms mean pause hiding a 2-second p99.9 is a broken service with a healthy-looking average.

**One power move.** Alert on the *derivative*, not the level. Absolute heap size is noisy and workload-dependent; the *slope* of post-full-GC occupancy over hours is the clean leak signal. A gently rising floor that never comes back down is a leak with a paper trail, long before it trips any absolute threshold.

**Its blind spot.** Metrics tell you *that* and *how bad*, never *why* or *where*. They're the smoke detector — indispensable for knowing there's a fire and roughly how big, useless for finding which wire shorted. They route you to the snapshot or the profiler; they never replace them.

### The pacing and tuning knobs — instruments, not just fixes

**What it is.** The collector's goal-setting surface: Go's `GOGC` and soft memory limit, the JVM's heap sizing and pause-time targets (e.g., G1's goal), collector selection itself. Most people treat these purely as fixes. A staff engineer also treats them as *probes*.

**How a staff engineer actually uses it.** Every knob is a trade inside the latency/throughput/footprint triangle ([Rung 10](./lessons/L10-architect-judgment.md)), and the *response* to a knob is diagnostic. Halve `GOGC` and watch: if pause frequency doubles and occupancy behavior is otherwise unchanged, you've confirmed the collector is pacing exactly as theory says and your problem is genuine allocation volume, not mis-tuning. Set a pause-time target and watch throughput drop by the predicted amount — if it *doesn't* respond, your target is a fantasy value the collector is quietly ignoring. You change **one lever at a time**, hold a load test constant, and compare pause percentiles, because a change you can't attribute taught you nothing.

**One power move.** Size the heap *to the container limit minus real headroom* for stacks, native memory, and buffers — and verify the runtime actually sees the cgroup limit. The nastiest production death has no GC-log drama at all: a heap sized at or above the container limit gets the process OOM-killed by the kernel while the collector's logs look perfectly calm, because the collector never even got the chance to struggle.

**Its blind spot.** No knob can fix reachability. If the heap is climbing because your code still points at memory it shouldn't, every lever — bigger heap most of all — just schedules a bigger, later funeral and lengthens the final pauses. The tuning surface is powerful precisely and only when the live set is stable; against a leak it is pure delay dressed as a fix.

## Choosing under pressure

**"The service is stalling / freezing."** GC log first, every time. Read whether post-full-GC heap is climbing (→ leak, go to snapshot) or flat (→ pressure or mis-tuning). Do not open a snapshot yet — a snapshot of a churn problem looks healthy and burns an hour. The log routes you in under a minute.

**"Memory keeps growing until we OOM/restart."** Confirm it's *heap* and not RSS — resident memory includes collector-held free space the runtime hasn't returned to the OS, so RSS is a high-water mark, not a live-set measurement. Trend post-full-GC occupancy. If it climbs, it's a leak: go straight to the three-snapshot workflow and the dominator tree. If it's flat and only RSS is high, you may just be looking at retained-but-idle arena space, not a bug at all.

**"GC is eating our CPU but memory looks fine."** Allocation pressure. Skip the snapshot entirely — go to the allocation profiler, find the top per-request allocation sites, and either cut them or give the nursery room so the young die young. Reach for tuning only after you've seen the profile.

**"Pauses violate our latency SLO but allocation and live set are both sane."** This is the *only* first-move-is-tuning case. Revisit collector *choice* against the SLO before micro-tuning any flag — the collector-selection decision dwarfs flag-fiddling ([Rung 8](./lessons/L08-runtime-tour.md)). Then set realistic pause goals and right-size the heap, one lever at a time against a fixed load test.

## Setup that pays rent

The incident is not the time to add instrumentation. Everything below is configured *before* you need it, because the data you most want is the data that must already have been recording when the trouble started.

- **GC logging on in production, permanently, shipped to dashboards.** It's near-free and it's the one artifact you cannot backfill. A three-day leak trend is obvious in three days of history and invisible in a snapshot taken after it's already burning. Your first postmortem action item, if it wasn't on, is turning it on — which means you're already one incident behind.
- **The three canonical panels and the right alert.** Post-full-GC occupancy (leak), GC CPU share (pressure), pause percentiles p50/p99/p99.9 (latency). Alert on GC CPU share and rising post-GC occupancy — *not* on OOM, because the death spiral beats the OOM error to the punch. Alert on the *slope*, not the level.
- **Snapshot access on a canary or a reproducible staging path.** You rarely want to snapshot a hot production node — the forced full collection and the dump itself cause a real pause. Have a canary or a load-replayable environment where you can run the three-snapshot dance without paging anyone. Decide this before you need it, not while the pager is buzzing.
- **A heap-dump-on-OOM capture path.** Configure the runtime to capture a heap dump automatically when it hits an out-of-memory condition (the major JVMs and Node both support this). A leak that only manifests after six hours in production is one you may never reproduce interactively — the automatic dump-at-death is sometimes the only crime-scene photo you'll ever get.
- **Allocation profiling wired but idle.** Keep the profiler one flag or one endpoint away, verified to work, so that when the log says "pressure" you're profiling in seconds rather than shipping a new build to add it.
- **Heap sized to the container, with the runtime confirmed to see the limit.** Do this at deploy time. The silent OOM-kill with clean GC logs is entirely preventable and entirely brutal when you haven't.

See the debugging playbook — [./debug.md](./debug.md) — for how to *use* this panel move-by-move when the pager actually fires, and [./concepts.md](./concepts.md) for the mechanism each instrument is measuring.
