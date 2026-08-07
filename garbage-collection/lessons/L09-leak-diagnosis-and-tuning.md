# Leaks, Snapshots, and Tuning

> How to find the finger that's still pointing at "leaked" memory, read what your collector is telling you, and pull tuning levers without making things worse.

**Tier:** 9/10 - Production Practice | **Lesson handle:** `leak-diagnosis-and-tuning`

## Intuition

Everything below this rung was mechanism. This rung is diagnosis.

Here is the single most important reframe of the lesson: **in a GC'd language, memory is never lost — it's held.** In C, a leak is memory nobody points at anymore and nobody freed. That failure mode is *impossible* under tracing GC: if nothing points at it, the collector reclaims it. So when a Node service or a JVM app "leaks," the truth is the opposite of the C case — something *is still pointing at that memory*, and the collector is doing its job perfectly by keeping it alive. Rung 2 already told you why: garbage is defined by reachability, not usefulness. A reachable-but-useless object is not garbage to the collector. It is garbage to *you*.

So leak hunting in a GC'd language is not "find the memory nobody freed." It is "find the reference chain from a root to the objects that shouldn't be alive, and break it." The handle for this rung: *a leak in a GC'd language is never lost memory — it's memory someone is still accidentally pointing at. The snapshot's job is to find the finger.*

The second half of this rung is the other production complaint: not "memory keeps growing" but "the app keeps freezing." GC pauses in production have exactly three root causes — you're allocating too fast, you're keeping too much alive, or you've configured the collector against your workload — and the treatment for each is different. Tuning without diagnosing which one you have is how people make things worse.

## What's actually happening

### Anatomy of a GC-language leak

Every leak in a GC'd language has the same skeleton:

```
root  →  long-lived holder  →  accumulating structure  →  dead-to-you objects
```

Some root (a global, a module-level singleton, a static field, a long-lived closure environment) reaches a *holder* (a cache, a map, a listener registry, an array), and that holder accumulates entries that should have been removed. The individual entries are usually small and innocent; the holder is the crime scene. This is why leak diagnosis is about finding the *holder*, not the leaked objects themselves — a heap snapshot showing "500,000 strings" tells you nothing until you know what's holding them.

The recurring leak patterns are so consistent across runtimes they're worth memorizing:

- **Unbounded caches / maps.** A memoization map, a session map, a request-dedup map keyed by something that never repeats. Grows forever because nothing evicts. The fix is an eviction policy (LRU, TTL, size cap) or weak-keyed maps where the runtime offers them (Java's `WeakHashMap`, JS's `WeakMap`, Python's `weakref` containers) — recall from Rung 3 that weak references are exactly "pointers that don't count as reachability."
- **Event listeners and observers.** Object A subscribes to long-lived emitter B and never unsubscribes. B's listener list now holds A — and everything A holds — for B's entire lifetime. The listener list *is* the reference; "I stopped using A" is irrelevant. Classic in browsers (DOM/emitter listeners), Node (`EventEmitter`), and every GUI framework ever shipped.
- **Closures capturing more than intended.** A callback closes over a variable in an enclosing scope; the enclosing scope also contained a giant buffer; runtimes that share one environment record per scope may keep the buffer alive because *some* closure from that scope survives. The visible symptom: a tiny timer callback somehow retains megabytes.
- **Globals and module-level state.** Anything assigned to a global, a module top-level binding, or a static field is reachable for the process lifetime by construction. Appending to a global array for "temporary debugging" is a leak with a paper trail.
- **Forgotten timers / recurring tasks.** A `setInterval` or scheduled job whose callback holds context. The scheduler is a root-reachable registry; until the timer is cancelled, everything the callback closes over lives.
- **Detached UI/DOM subtrees.** A node is removed from the document but a JS reference (often via a listener or a cached query result) still holds it — the whole detached subtree stays.

Notice what all of these share: *the holder is long-lived and root-reachable; the leak is entries that should have been removed and weren't.* None of these is a GC bug. All of them are reachability doing exactly what Rung 2 promised.

### Shallow size, retained size, and the dominator tree

Heap snapshot tools report two sizes per object, and confusing them wastes hours.

- **Shallow size** — the bytes of the object itself: its header plus its own fields. A map object's shallow size is tiny; it's mostly pointers.
- **Retained size** — the bytes that would become unreachable *if this object were deleted*. This is the number you care about. A 64-byte cache object with a retained size of 800 MB is your leak.

Retained size is computed from the **dominator tree**. In graph terms: object D *dominates* object O if every path from the roots to O passes through D. If D dies, O has no remaining path — so O is part of D's retained set. The dominator tree rearranges the messy object graph (where anything can point at anything) into a clean tree where each object hangs under its dominator, and retained size is just the subtree weight. This is the pivotal idea of snapshot analysis: **sort by retained size, and the dominator tree hands you the shortest list of "objects whose death frees the most memory."** Tools like Chrome DevTools and Eclipse MAT compute this for you; MAT's "dominator tree" view is literally named for it.

One subtlety: an object referenced from two independent places is dominated only by whatever common ancestor both paths share — often a root. That's why shared data doesn't show up as any single object's retained size, and why a leak split across two holders can hide from a naive "biggest retainer" scan.

### The three-snapshot technique

One snapshot tells you what's alive; it can't tell you what's *accumulating*, because a healthy heap is also full of live objects. Growth is a property of *comparison*. The classic discipline:

1. **Snapshot 1** — after the app reaches steady state (warmed up, caches primed).
2. Perform the suspected leaking operation N times (open/close the screen, run the request, process the job). Then, crucially, do whatever should release it (navigate away, complete the request).
3. **Snapshot 2** — after those operations.
4. Repeat the operation batch again.
5. **Snapshot 3** — after the second batch.

Then ask the tool for objects that were **allocated between snapshots 1 and 2 and are still alive at snapshot 3**. That filter is the whole trick: objects allocated during batch one had two full opportunities (plus intervening GCs) to die. Anything from that window still alive at snapshot 3 either legitimately belongs to long-lived state — or is your leak. Chrome DevTools exposes exactly this filter ("objects allocated between snapshot 1 and 2") when you have three snapshots loaded; on the JVM you diff histograms or use MAT's comparison view for the same logic.

Two hygiene rules that save embarrassment: force a full GC before each snapshot if the tool doesn't do it for you (most snapshotters do — Chrome's does), so you're comparing live sets and not "stuff that hasn't been collected yet"; and run the operation *more than once before the first snapshot too*, so one-time lazy initialization (first-use caches, JIT artifacts, interned strings) doesn't masquerade as growth.

From the surviving objects, walk the **retainer path**: the chain of references from a GC root down to the leaked object. The tools display it directly ("path to GC root"). Read it from the root end: the first frame you *recognize as your code's long-lived state* is almost always the holder to fix.

```mermaid
flowchart TD
    A[Steady state reached] --> S1[Snapshot 1]
    S1 --> B[Run suspect operation xN,\nthen release/navigate away]
    B --> S2[Snapshot 2]
    S2 --> C[Run suspect operation xN again]
    C --> S3[Snapshot 3]
    S3 --> F{Filter: allocated between\nS1 and S2, still alive at S3}
    F -->|survivors| G[Sort by retained size]
    G --> H[Walk retainer path\nfrom GC root]
    H --> I[First long-lived holder\nin YOUR code = the finger]
    F -->|no survivors| J[No leak in this operation —\nsuspect allocation pressure instead]
```

**The three-snapshot filter isolates objects that had two chances to die and didn't — everything else in the heap is noise.**

### GC pauses in production: the three diagnoses

The other pager: "the service stalls." Before touching a flag, decide which of three diseases you have, because their treatments conflict.

1. **Allocation pressure.** The heap isn't growing over time, but GC runs constantly because you allocate at a furious rate. Symptoms: high GC frequency, high total GC CPU %, but heap-after-GC is stable and reasonable. Minor/young collections dominate. The fix is *not* GC tuning first — it's reducing allocation rate (reuse buffers, avoid per-request garbage in hot paths, batch) or giving the young generation room so short-lived objects die in the nursery (Rung 5: scavenge cost scales with survivors, not corpses).
2. **A leak (or just genuinely too much live data).** Heap-after-full-GC climbs steadily across hours. Each full collection reclaims less. Pauses lengthen because mark time scales with the live set (Rung 4). Endgame: out-of-memory or the death spiral — back-to-back full GCs each reclaiming slivers. No tuning flag fixes this; you need the snapshot workflow above. Enlarging the heap only postpones the funeral and makes the final pauses bigger.
3. **Mis-tuning / wrong collector.** Live set is stable, allocation is sane, but pauses still violate your latency target: heap sized so small the collector runs hot, or so large that rare full collections are enormous; a throughput-oriented collector serving a latency-sensitive workload; pause-target knobs set to fantasy values the collector responds to by thrashing. This is the only case where flags are the primary fix.

The trend line of **heap occupancy after full/major collections** is the single most diagnostic chart in GC observability: flat = pressure or tuning problem; climbing = leak. That one distinction routes you to entirely different playbooks.

```mermaid
flowchart TD
    P[Symptom: GC pauses or memory alerts] --> Q{Heap after full GC:\ntrending up over hours?}
    Q -->|Climbing| L[LEAK / live-set growth\n→ three-snapshot workflow,\nfind the holder, break the reference]
    Q -->|Flat| R{GC CPU share or\nGC frequency high?}
    R -->|Yes| AP[ALLOCATION PRESSURE\n→ cut allocation rate in hot paths,\ngrow the young gen/nursery]
    R -->|No, but pauses too long| T[MIS-TUNING\n→ collector choice, heap sizing,\npause-target realism]
```

**One question — is post-GC heap climbing? — splits the problem into leak vs. everything else, and the playbooks don't overlap.**

### Reading GC logs and traces

Every major runtime will narrate its collections if asked; the narration is cheap and you should have it on in production before the incident, not after.

- **JVM:** unified logging via `-Xlog:gc*` (modern JDKs) emits per-collection lines: collection type (young/mixed/full for G1), cause, heap before → after, pause duration. Tools and dashboards aggregate these into the trend lines above. ZGC logs similarly with its concurrent phase timings.
- **Node/V8:** `--trace-gc` prints per-GC lines (scavenge vs mark-sweep/mark-compact, heap sizes, pause). For programmatic observation, `PerformanceObserver` exposes GC entries; heap snapshots come from the inspector protocol or `v8.writeHeapSnapshot()`.
- **Go:** `GODEBUG=gctrace=1` prints one line per cycle — heap goal, live heap, pause components, CPU share. `runtime/metrics` and pprof's heap profile give the programmatic view; note Go's heap profile is sampled and organized by *allocation site*, a different (often complementary) lens than object-graph snapshots.
- **Python:** `gc` module callbacks/`gc.set_debug` for the cycle collector, and `tracemalloc` for allocation-site tracking — since CPython is refcount-first (Rung 8), most "leaks" are still reference leaks, plus the special case of uncollectable cycles.

What you're reading *for*, regardless of syntax: pause durations and their distribution (p99, not average), collection frequency, heap before/after each collection, which generation/phase dominates, and the cause field (allocation failure vs. explicit trigger vs. occupancy threshold). Percentiles matter because GC pain is tail pain — an average pause of 5 ms with a p99.9 of 2 seconds is a broken service with a healthy-looking mean.

### The tuning levers and what each trades away

Rung 10 will formalize the latency/throughput/footprint triangle; here it appears in practice. Every lever below buys one corner by selling another.

| Lever | What it buys | What it costs | Notes |
|---|---|---|---|
| Bigger total heap | Fewer collections; more slack before death spiral | Footprint; longer individual full/major pauses in non-concurrent collectors; longer time-to-detect a leak | The most abused lever. Never the fix for a leak. |
| Bigger young gen / nursery | Short-lived objects die in place; fewer promotions; less old-gen pressure | Footprint; longer individual minor pauses (more to scan) | Directly exploits the generational hypothesis (Rung 5). |
| Pause-time target (e.g., G1's goal) | Collector self-tunes region counts/work per pause toward your latency SLO | Throughput — more frequent, smaller increments of work; unrealistic targets cause thrashing | It's a *goal*, not a guarantee. |
| Collector selection (throughput vs. low-latency, e.g., Parallel vs. G1 vs. ZGC-style concurrent) | Match the machine to the SLO | Concurrent collectors spend ongoing CPU and barrier overhead (Rungs 6-7) and tolerate floating garbage | The biggest single decision; dwarfs flag-fiddling. |
| Go's pacing knob (`GOGC`) / soft memory limit | Trade heap headroom against GC frequency: higher GOGC = fewer cycles, more memory | The exact inverse; memory limit adds an ough-backstop against OOM | Go's *only* first-class levers — by design. |
| Reducing allocation rate in code | Every corner at once — less GC work, period | Engineering time; risk of premature pooling complexity (Rung 10's judgment call) | The only lever with no GC-side downside. |

**Every flag is a trade inside the latency/throughput/footprint triangle — the only free lever is allocating less.**

Two production-specific hazards round this out. **Death spiral:** as the heap approaches full, collections run back-to-back, each reclaiming little; CPU goes to GC; throughput collapses *before* the OOM error appears — so alert on GC CPU share and post-GC occupancy, not just on out-of-memory. **Container mismatch:** the runtime's idea of available memory must agree with the container limit; a heap sized near or above the cgroup limit gets the process killed by the OOM killer with no GC log drama at all — the collector never even saw it coming. Modern runtimes read container limits increasingly well, but explicit sizing beats trusting defaults when a limit exists.

> **Common misconception:** "Memory usage went up, so we have a leak — add more memory or tune the GC." Three errors in one sentence. First, resident memory rising isn't a leak: most collectors hold reclaimed space rather than returning it to the OS eagerly, so RSS is a high-water mark, not a live-set measurement — the number that diagnoses a leak is *heap occupancy after full collection, trended over time*. Second, if it *is* a leak, more memory just delays the crash and makes the eventual full-heap pauses longer. Third, no tuning flag can fix reachability — the collector is *correctly* keeping what your code still points at. Snapshot first, flags later.

## The workflow (copy this)

When production memory or pause alerts fire, run this sequence — diagnosis strictly before treatment:

1. **Classify the complaint.** Growing memory, long pauses, or high GC CPU? Pull the GC log/trace (enable it if it wasn't — that's your first postmortem action item).
2. **Plot heap-after-full-GC over hours.** Climbing → leak track (steps 3-7). Flat → pressure/tuning track (steps 8-10).
3. **Leak track — reproduce locally or on a canary** with snapshot access. Identify the suspect operation (correlate the growth slope with traffic: which endpoint/job/screen?).
4. **Three snapshots:** steady state → operate + release → snapshot → operate again → snapshot. Force GC before each.
5. **Filter to survivors** allocated in window 1→2 and alive at 3. Sort by retained size, not shallow size, not count.
6. **Walk the retainer path from the root end.** The first long-lived structure belonging to your code is the holder. Confirm with the dominator view: does deleting that holder account for the growth?
7. **Break the reference** — add eviction/TTL to the cache, unsubscribe the listener in the teardown path, cancel the timer, scope the variable so the closure can't capture it, swap to a weak-keyed map if lifetime should track the key. Re-run the three-snapshot check to *prove* the survivors are gone. A leak fix without a before/after snapshot diff is a guess.
8. **Pressure/tuning track — measure GC CPU share and pause percentiles** (p50/p99/p99.9), and which collection type dominates.
9. **If frequency/CPU is the problem:** profile allocation sites (Go pprof heap, JVM allocation profiling, V8 allocation timeline/sampling), kill the top per-request allocations, and/or grow the nursery so the young die young.
10. **If pause length is the problem at sane allocation rates:** revisit collector choice against your latency SLO before micro-tuning flags; then set realistic pause goals and right-size the heap *to the container limit minus headroom*. Change one lever at a time, hold a load test constant, and compare pause percentiles — never averages.

## Produce the artifact

Build a **leak lab**, then diagnose it cold — the skill is the workflow, and it only sticks by execution.

1. Write a small Node HTTP server (or a JVM/Go equivalent if that's your daily runtime) with one endpoint that leaks *by design* via one of the classic patterns — e.g., a module-level `Map` keyed by a per-request UUID storing the request body, never evicted; and a second endpoint that allocates heavily but leaks nothing (build and discard a large array per request).
2. Load both endpoints (any load tool, a few hundred requests). Watch `--trace-gc` (or `-Xlog:gc*` / `gctrace=1`) while it runs. Write down, from the log alone, which of the three diagnoses each endpoint produces — before snapshotting.
3. Run the full three-snapshot workflow against the leaking endpoint in Chrome DevTools (Node `--inspect`). Filter to window-1→2 survivors, sort by retained size, and screenshot/record the retainer path that names your `Map`.
4. Fix it (LRU cap or TTL), re-run the three snapshots, and confirm zero suspect survivors.
5. Write a half-page incident report in your own words: symptom, the log evidence, the snapshot evidence, the retainer path, the fix, the verification. That report format is the reusable artifact — it's exactly what you'd attach to a real production postmortem.

Done means: you can name the diagnosis from the GC log *before* opening a snapshot, and your report's retainer path points at the holder, not at the leaked strings.

## Pitfalls

- **Sorting by shallow size or object count.** A million tiny strings with huge counts are the *cargo*, not the *holder*. Retained size on the dominator view finds the holder in one sort.
- **Diagnosing from RSS.** Process memory includes collector-held free space, fragmentation, buffers, and arenas that aren't returned to the OS. Only post-full-GC heap occupancy trends diagnose a leak.
- **Snapshotting without forcing GC / before steady state.** You'll chase dead-but-uncollected objects or one-time lazy initialization. Warm up, operate once, *then* start the three-snapshot dance.
- **Fixing symptoms with heap size.** Doubling the heap on a leak doubles the time to the incident and the size of the final pauses. It's a scheduling decision, not a fix.
- **Tuning two flags at once.** You cannot attribute the change. One lever, one load test, compare percentiles.
- **Treating pause averages as health.** GC pain lives in the tail. p99/p99.9 or it didn't happen.
- **Forgetting the release step in reproduction.** If you never navigate away / complete the request before snapshot 2, everything is *legitimately* alive and the filter is meaningless.
- **Weak references as a reflex.** Weak maps fix "lifetime should track the key" cases; they do not fix unbounded caches whose keys are themselves root-reachable, and they add non-determinism. Reach for eviction policy first.
- **Ignoring the container.** Heap limit ≥ cgroup limit means the kernel kills you before the collector ever struggles. Size heap to limit minus real headroom for stacks, buffers, and native memory.

## Terms used

- **Retained size** — bytes freed if this object (and thus everything only-reachable through it) died. The leak-hunting sort key.
- **Shallow size** — the object's own bytes, excluding everything it references.
- **Dominator** — object D dominates O if every root-to-O path passes through D; O is then in D's retained set.
- **Dominator tree** — the object graph reorganized so each object hangs under its immediate dominator; subtree weight = retained size.
- **Retainer path** — a chain of references from a GC root to a given object; the "who's holding this" answer.
- **Three-snapshot technique** — filter for objects allocated between snapshots 1 and 2 that survive to snapshot 3; isolates accumulation from steady-state liveness.
- **Heap snapshot** — a serialized capture of the live object graph with sizes and references, taken after a forced collection.
- **Allocation pressure** — a high allocation rate forcing frequent collections even with a stable live set.
- **Death spiral** — near-full heap causing back-to-back collections that each reclaim little; throughput collapses before OOM.
- **GC log / trace** — the runtime's per-collection narration: type, cause, heap before/after, pause duration.
- **Pause-time target** — a latency goal some collectors (e.g., G1) self-tune toward; a goal, not a guarantee.
- **GOGC / memory limit** — Go's pacing levers: heap-growth ratio between cycles, plus a soft cap backstop.
- **Weak reference** — a pointer that doesn't confer reachability (Rung 3); useful when an entry's lifetime should track its key's.
- **RSS (resident set size)** — OS-visible process memory; a high-water mark polluted by collector-held space, not a live-set measure.

## Going deeper

- Jones, Hosking, Moss — *The Garbage Collection Handbook*: the chapters on heap analysis-adjacent machinery (reference material for retained sets and dominators appears throughout the tracing chapters), plus the runtime-interface chapters that explain what logs are actually reporting.
- Chrome DevTools memory documentation — the canonical write-ups of heap snapshots, allocation timelines, retained size, and the multi-snapshot comparison workflow for V8/Node.
- Eclipse Memory Analyzer (MAT) documentation — the dominator tree view and "path to GC roots" on JVM heap dumps; the tool that popularized dominator-based leak hunting.
- JDK documentation on unified GC logging (`-Xlog:gc*`) and the G1/ZGC tuning guides — read the tuning guide *after* this lesson and notice how every recommendation maps to one of the three diagnoses.
- Go blog and runtime docs on the GC pacer, `GOGC`, and the soft memory limit — the clearest published statement of the "few levers, strong opinions" tuning philosophy.
- Rung 10 next: this lesson's levers become the latency/throughput/footprint triangle, and the leak fixes become allocation-friendly design.

## Check yourself

1. Why is a "leak" in a tracing-GC language always a reachability problem rather than lost memory, and what does that imply about where the fix must go?
2. Define retained size in terms of the dominator tree. Why is sorting a snapshot by retained size more useful than sorting by shallow size or object count?
3. Walk through the three-snapshot technique: what exactly do you do between each snapshot, and what precise filter isolates the leak candidates? Why does that filter work?
4. Production alert: pauses are long and frequent. What single chart distinguishes a leak from allocation pressure, and what does each shape of that chart tell you to do next?
5. Name four classic leak patterns and, for each, the reference you must break (or policy you must add) to fix it.

<details><summary>Answers</summary>

1. A tracing collector reclaims everything unreachable, so unreachable-but-unfreed memory can't exist; anything still occupying the heap is still referenced from some root. The collector is behaving correctly, so no GC fix is possible — the fix is in application code: find the reference chain (retainer path) from a root to the unwanted objects and break it (evict, unsubscribe, cancel, unscope, or weaken the reference).
2. Retained size of O = total bytes of O's subtree in the dominator tree — everything reachable *only* through O, i.e., everything that becomes garbage if O dies. Shallow size and count describe the leaked cargo (millions of tiny objects with tiny holders); retained size surfaces the *holder* whose removal frees the memory, which is the thing you can actually fix.
3. Snapshot 1 at warmed-up steady state; run the suspect operation N times and perform its release step, snapshot 2; run the operation batch again, snapshot 3. Filter: objects allocated between snapshots 1 and 2 that are still alive at snapshot 3. It works because window-1→2 objects have survived a repeat of the operation and intervening collections — legitimate transients died, one-time initialization predates the window, so survivors are either known long-lived state or the leak.
4. Heap occupancy after full/major collections, trended over time. Climbing → live set growing → leak track (snapshots, retainer paths, break the reference). Flat but GC frequency/CPU high → allocation pressure (cut allocation rate, grow the nursery). Flat with sane allocation but pauses still too long → mis-tuning/wrong collector (collector selection, realistic pause goals, heap sized to container minus headroom).
5. Unbounded cache/map → add eviction (LRU/TTL/size cap) or weak-keyed map when lifetime should track the key. Event listener never removed → unsubscribe in the teardown path (the emitter's listener list is the retaining reference). Forgotten timer/interval → cancel it (the scheduler retains the callback and its closure). Closure over-capture → narrow the captured scope so the big object isn't in the surviving environment. (Also acceptable: globals/static accumulation → stop appending or bound it; detached DOM subtree → drop the JS reference/listener holding it.)

</details>

## TL;DR

- GC'd languages can't lose memory — they *hold* it. Every leak is a live reference chain; the fix is always breaking a reference, never a GC flag.
- The usual suspects: unbounded caches, un-removed listeners, forgotten timers, over-capturing closures, globals, detached UI trees. The holder is long-lived; the entries just pile up.
- Sort snapshots by **retained size** (dominator-tree subtree weight), then walk the **retainer path** from the root end to the first long-lived structure in your code.
- **Three snapshots:** steady state → operate + release → snapshot → operate → snapshot; leak candidates = allocated in window 1→2, still alive at 3.
- Diagnose pauses before tuning: post-full-GC heap **climbing = leak**; flat + high GC CPU = **allocation pressure**; flat + sane allocation + long pauses = **mis-tuning**.
- Read GC logs for pause *percentiles* (p99+), frequency, heap before/after, and dominant collection type — averages hide the pain.
- Every tuning lever trades within latency/throughput/footprint; bigger heap on a leak just schedules a bigger funeral. The only free lever is allocating less.
- Watch for the death spiral (back-to-back GCs reclaiming slivers) and container mismatch (heap ≥ cgroup limit → OOM-killed with clean GC logs).
- Prove every leak fix with a before/after three-snapshot diff — no diff, no fix.
