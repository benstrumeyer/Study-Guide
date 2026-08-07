# L08 — Memory Pressure and Garbage-Collection Cost

> **The invisible tax**: every object your code creates has to be destroyed by someone, and that someone is the garbage collector — a performance actor running inside your process on your CPU, pausing your program on its own schedule.

**Tier:** Advanced  ·  **Lesson handle:** A memory profile of a hot path identifying the top allocation source, a change that reduces per-request allocation (buffer reuse, streaming, or removing a hot-loop allocation), and a before/after showing reduced allocation or GC activity — plus a written note on how a GC pause manifests in p99.

---

## Intuition

Picture a busy restaurant kitchen at full Saturday-night capacity. Every cook is firing plates as fast as possible. But every plate they use is a dirty dish, and dirty dishes don't vanish — they accumulate. Eventually someone has to stop cooking and wash up, or there are no clean plates left.

Now imagine two scenarios. In the first, cooks are careful: they reuse the same prep bowl for every portion of the same sauce, they strain liquids into the container they already have out, and they clean as they go in small bursts between orders. Dishes accumulate slowly. The dishwasher keeps up with light, steady runs throughout service. No cook ever stops cooking.

In the second scenario, every cook reaches for a fresh bowl for every tiny task. Every squeeze of lemon gets its own ramekin. Every pinch of salt goes into a fresh dish "to keep things clean." Dirty dishes stack in towering piles. The dishwasher can't keep up with steady runs — they have to call for a full stop, pull the floor drain plug, and do an emergency deep clean that takes two minutes while the whole kitchen freezes. No orders go out during those two minutes.

That emergency deep clean is a garbage-collection pause. The dishes are allocations. The dishwasher is the garbage collector. And your p99 latency spike — the one that shows up reliably on a percentile chart even though the p50 looks fine — is the order that was mid-flight when the dishwasher called a halt.

The insight of this rung is that in a managed runtime, you do not free memory by hand. That is genuinely a gift: it removes a whole category of bugs. But the gift is not free. The runtime pays for it on your behalf, in CPU you never wrote, on a schedule you don't control. High allocation rates make the garbage collector work harder, use more CPU, and trigger pauses more often. The lever you have is how much you force it to work. The way you pull that lever is by reducing how many objects you create per request, especially inside tight loops and on hot paths.

---

## What's actually happening

### Allocation is not free

In nearly every language with a managed memory model — Java, Go, C#, Python, Ruby, JavaScript running on V8, and so on — allocating an object costs something. The runtime has to find a region of the heap, bump a pointer (or do something more complex), and in many cases zero out the memory so you don't see stale data from a prior tenant. For a single allocation, the cost is small. For millions of allocations per second across hundreds of concurrent requests, the cost is visible.

More importantly, every object you allocate will eventually need to be collected. The work of collection is real CPU work: the collector has to trace live object graphs, identify unreachable objects, copy survivors, update references, and compact or mark memory as free. That CPU work is performed by your process, on your machine, using threads and cores that could otherwise be serving requests.

This is the first sense in which high allocation is expensive: it steals CPU from your application. A heavily allocating service might spend a meaningfully large fraction of its CPU budget on collection rather than on the logic you actually care about. You won't see that work in a CPU profiler unless you look specifically for GC threads — it happens somewhat invisibly in the background, which is exactly why developers miss it.

### GC pauses and the tail

The second cost is more vicious: latency spikes.

Many garbage collectors need to pause your program — all of your threads, briefly — to do certain phases of collection safely. These pauses are called stop-the-world pauses. The runtime freezes execution, does its work (tracing, compaction, card table scanning, or similar internal bookkeeping depending on the collector's design), and then resumes. The whole thing might take a few milliseconds. Sometimes less. Sometimes, under memory pressure with a large heap full of live objects, more.

Here is the critical thing: a GC pause doesn't care what your program was doing. If a request was 180ms into a 200ms journey and a pause fires, that request now takes 200ms plus the pause duration. It didn't do anything wrong. Its code path was identical to the request before it and after it. But it was in the wrong place at the wrong time.

```mermaid
sequenceDiagram
    participant A as Request A (in flight)
    participant App as Application Threads
    participant GC as Garbage Collector

    A->>App: enters handler (t = 0ms)
    App->>App: processing... (180ms elapsed, on track for 200ms)
    GC->>App: stop-the-world pause begins
    Note over App: All threads frozen, including Request A —<br/>it did nothing wrong, it was just in flight
    GC->>App: pause ends (+40ms)
    App->>A: resumes, completes at 220ms instead of 200ms
```

**A GC pause freezes every in-flight request regardless of how far along it was — that's why p99 spikes even when the request's code path is identical to a fast one.**

This is exactly the shape of a p99 spike with no obvious code cause. When you look at a percentile breakdown (Rung 2) and you see that p50 is 30ms, p95 is 45ms, but p99 is 280ms, and you can't find anything in a CPU profiler or query log that explains the 280ms, you are almost certainly looking at GC pauses hitting the tail. The allocation rate and the pause frequency determine how often requests get hit; the pause duration determines how bad the spike is.

This connection — mysterious p99 spikes explained by GC pauses — is an advanced diagnostic skill. It requires knowing that the GC is a performance actor at all, knowing what a heap profiler looks like, and knowing where to look in your runtime's metrics or GC logs for pause timing. Once you see it once, you recognize the shape forever.

### Generational collection: the rough shape

Most modern collectors use a generational strategy, based on a well-observed empirical pattern: most objects die very young. A string you build to format a log line is dead the instant the log call returns. A request-scoped object is dead when the request handler finishes. A DTO you construct to pass to a serializer is gone almost immediately.

Collectors exploit this by dividing the heap into regions by age. The young generation (sometimes called eden, nursery, or the minor heap depending on the runtime) is where new objects land. It is collected frequently and cheaply: because most things are dead, there isn't much to trace, and collection is fast. Objects that survive long enough — because they're a cache, a connection pool, a configuration object, something with genuine longevity — get promoted to the old generation (sometimes called tenured space or the major heap). Old-generation collection is rarer but expensive: the region is larger, there are more live objects to trace, and a full collection of the old generation is where the longest pauses come from.

```mermaid
graph TD
    A[New object allocated] --> B[Young generation<br/>eden / nursery]
    B -->|Most objects die here| C[Reclaimed<br/>cheap, frequent collection]
    B -->|Survives repeated young-gen collections| D[Promoted]
    D --> E[Old generation<br/>tenured space]
    E -->|Eventually dies| F[Reclaimed<br/>expensive, rare collection]
```

**Most objects die young and are reclaimed cheaply; only long-lived survivors get promoted into the expensive-to-collect old generation.**

The practical implication: short-lived garbage is relatively cheap. Creating lots of objects per request and having them all die at end-of-request is the normal case, and the young-generation collector handles it. What gets you into trouble is one of two things. First, a very high allocation rate that overflows the young generation and forces full collections to happen more often than they should. Second, objects that have intermediate lifetimes — they survive long enough to get promoted to the old generation but then die there, polluting the expensive region with garbage that demands an expensive collection.

Avoid reasoning about specific generation sizes, thresholds, or survivor ratios — those are tunable parameters that differ across runtimes and versions. The qualitative picture is enough: young is cheap and frequent, old is expensive and rare, promotion is the mechanism by which medium-lived objects make things worse.

### The two different problems: churn vs. leak

There is an important diagnostic distinction between allocation churn and a memory leak, because they look different in a memory profile and they have different fixes.

**Churn** is a healthy-looking allocation rate that rises and falls as the GC works. You allocate aggressively, the GC collects aggressively, memory usage oscillates in a sawtooth pattern. If you look at a memory time-series graph, you see it go up, get collected down, go up again, get collected down. The working set is bounded. The problem, if there is one, is that the rate is high enough to drive frequent collections, costing you GC CPU and increasing the chance of pauses landing on requests.

**A memory leak** is different in shape: memory grows over time and does not come back down. Objects are being allocated but not collected, because references to them are still being held somewhere — they are retained memory, not garbage. A leaked connection added to a list that is never cleared. An event listener registered but never removed. A cache with no eviction policy that grows forever. The signature in the heap profiler is a growing retained object graph, not a high allocation rate. Left unchecked, a leak ends in OOM: the process is killed because it ran out of memory.

You can have both problems simultaneously. A process can have a memory leak in one subsystem and healthy-but-high churn in another. They are separate diagnoses. The memory profiler distinguishes them by showing you what is retained (held alive across GC cycles) versus what is collected (turned over rapidly). Treat them with different tools: fix a leak by finding and releasing the retained reference; fix excessive churn by reducing allocation on the hot path.

```mermaid
flowchart TD
    A[Memory time-series graph] --> B{What's the shape?}
    B -->|Rises and falls,<br/>bounded ceiling, sawtooth| C[Churn]
    B -->|Climbs steadily,<br/>never comes back down| D[Memory leak]
    C --> E[Fix: reduce allocation<br/>on the hot path]
    D --> F[Fix: find and release<br/>the retained reference]
```

**Read the shape of the memory graph, not just the allocation rate — a bounded sawtooth is churn, an unbounded climb is a leak, and each needs a different fix.**

### The lever: reduce per-request allocation

Because the GC's work is proportional to the garbage you produce, the primary lever is how much you allocate per request on the hot path. Three techniques account for most practical wins:

**Buffer reuse.** If you are repeatedly allocating a byte buffer (or a string builder, or a byte array, or a character buffer) to process each incoming request, and then throwing it away, you are generating a fixed allocation per request that adds up fast. The fix is to allocate the buffer once — perhaps from a pool, perhaps as a field on a long-lived object — and reuse it across requests. The tricky part is ensuring the buffer is properly reset between uses so no prior request's data leaks into the current one, and ensuring thread safety if workers share the pool.

**Streaming instead of materializing.** If you fetch a thousand rows from a database and load them all into a list in memory before beginning to process them, you are materializing a large object graph that the GC has to deal with all at once. If instead you open a cursor or stream and process each row as it arrives — accumulating only the result, not the raw data — you keep far less in memory at any moment. The heap profile of a streaming path is flat; the heap profile of a materializing path shows spikes proportional to result set size.

**Hoisting allocations out of tight loops.** A for-loop that creates a new object on every iteration is a common source of high allocation rates. If the object could be created once before the loop and mutated (or reused) inside it, you eliminate the per-iteration allocation. This is often the simplest fix in a hot inner loop: look at what is constructed fresh each iteration and ask whether it has to be.

---

## The workflow (copy this)

1. **Identify the hot path.** Pick the endpoint or code path that handles the most traffic or shows the worst tail latency. This is the one worth profiling. Profiling everywhere at once wastes time and produces noise.

2. **Take a memory/heap profile under representative load.** Most runtimes have a built-in or ecosystem tool: heap profilers, allocation samplers, GC logs with allocation statistics. Run the hot path under a realistic load level — not a single request in isolation, which won't accumulate enough signal — and capture a profile. The goal is to see allocation rates by call site.

3. **Read the profile: find the top allocation source.** Sort by allocation count or allocation bytes. Find the call site responsible for the largest share of allocations on the hot path. This is your target. It should be a function or a line in your code, not deep inside a framework call you don't own (though framework allocation hot spots exist too — you can address those by changing how you use the framework).

4. **Reduce that allocation.** Apply one of the three techniques: reuse a buffer, stream instead of materializing, or hoist the construction out of the loop. Make the smallest change that addresses the specific allocation hot spot you found. Do not refactor the whole module.

5. **Re-profile for allocation and GC activity.** Take a second profile under the same load conditions. Confirm that the allocation rate at the target call site dropped. Confirm that overall GC activity (collection frequency, time spent in GC) decreased. This is your "after" picture.

6. **Check p99 against the before picture.** Run a percentile latency comparison. If the allocation was genuinely contributing to GC pauses that were landing on the tail, you should see the p99 improve even if the p50 was already fine. If p99 is still spiking, proceed to step 7.

7. **If a p99 spike persists, check GC pause timing against the spike timestamps.** Most runtimes can emit GC pause logs with timestamps and duration. Overlay those timestamps against your latency percentile data. If the p99 spikes correlate in time with long GC pauses, you have confirmed the diagnosis. The allocation reduction may not have been enough, or there is a secondary source driving promotion into the old generation that needs to be addressed.

---

## Produce the artifact

The deliverable for this lesson is a three-part document, written as a single short report you could share with a teammate:

```
## Memory Profile Report — [Hot Path Name]

### 1. Top allocation source
- Path: [endpoint or code path profiled]
- Load conditions: [requests/second, duration, tooling used]
- Top allocation site: [function name / file / line]
- What it allocates: [e.g., "a new byte[] of ~4KB per request for response buffering"]
- Allocation share: [e.g., "responsible for ~X% of allocations by count on this path"]
  (qualitative is fine if numbers aren't available: "dominant allocation site by a clear margin")

### 2. Change made
- What was changed: [one sentence description]
- Technique applied: [buffer reuse / streaming / hoist out of loop]
- Code location: [file + function]
- Scope: [lines changed or brief description — keep it surgical]

### 3. Before / after
- Before: [allocation rate or GC collection frequency, as observed in the profiler]
- After: [same metric after the change]
- p99 before: [latency value or percentile chart description]
- p99 after: [latency value or percentile chart description]

### 4. GC pause note
[One paragraph: describe whether a GC pause explains the p99 spike you observed,
what you looked at to confirm or rule it out (GC logs, pause timestamps, memory time-series),
and what the pause pattern looked like if you found one. If the p99 improved with
allocation reduction alone, say so and note that as the likely mechanism.]
```

The value of writing this down explicitly — rather than just making the code change — is that it forces you to tie the code change to the measured outcome. If you cannot fill in section 3, you have not verified the fix.

---

## Pitfalls

**Pitfall 1: "Memory is cheap" — ignoring allocation because you're not hitting OOM**
The tell: a team dismisses a high allocation rate because the heap isn't growing to the limit and the process isn't crashing.
Fix: Shift the frame. The problem isn't heap space — it's GC CPU (you're burning CPU on collection instead of serving requests) and GC pauses (that CPU cost shows up as tail latency). OOM is the endpoint of a leak. Allocation churn hurts you long before you get there.

**Pitfall 2: Diagnosing a leak as churn, or churn as a leak**
The tell: you see memory rising in a time-series graph and immediately assume a leak. Or you see high allocation rates in a profiler and start hunting for retained objects.
Fix: Read the shape. A sawtooth that rises and falls with a bounded ceiling is churn — the GC is working. A line that climbs and never comes back is a leak. Use the heap profiler's retained-memory view (not just allocation rate) to distinguish them. They are different problems with different fixes.

**Pitfall 3: Materializing large result sets instead of streaming**
The tell: a query that returns a variable number of rows is loaded fully into a list before any processing begins. Works fine in development with ten rows; produces allocation spikes and GC pressure in production with ten thousand.
Fix: Use a cursor-based or streaming API to process results incrementally. Accumulate only the final output, not the raw input.

**Pitfall 4: Premature object pooling that adds complexity for no measured win**
The tell: a developer reads about buffer reuse and pools every object in the hot path "to be safe," adding complex lifecycle management, reset logic, and synchronization — before profiling shows that those allocations were actually the bottleneck.
Fix: Profile first. Pool only what the profiler identifies as a dominant allocation site. Object pools add real complexity (reset correctness, thread safety, pool size tuning) that is only worth paying for when you have measured the payoff.

**Pitfall 5: Tuning GC flags before reducing the allocation driving it**
The tell: the first response to a GC-related p99 spike is to adjust GC configuration flags — heap ratios, generation sizes, pause targets, collector selection — without first addressing the allocation rate.
Fix: Configuration can smooth a GC's behavior, but it cannot make garbage disappear. The source of the pause is the allocation rate and the volume of live objects to scan. Reduce those first. GC tuning is a fine-tuning step you apply after you have done the allocation work, not instead of it.

**Pitfall 6: Taking a memory profile at idle instead of under load**
The tell: the developer runs the profiler against a single request in isolation, sees almost nothing interesting, and concludes there is no allocation problem.
Fix: Allocation hot spots are a rate problem, not a single-request problem. You need to run the profiler under the load level that actually produces the GC pressure — the same request rate and concurrency that triggers the p99 spike in production. A single request might allocate 50KB; ten thousand concurrent requests allocating 50KB each is a very different story.

---

## Terms used

- **Garbage collector (GC)** — the runtime component that automatically reclaims unused memory in a managed runtime; a performance actor because collection costs CPU and can pause the program.

- **Allocation** — creating a new object or buffer in memory; not free, and high allocation rates drive frequent garbage collection.

- **GC pause / stop-the-world** — a moment when a collector pauses the program to do its work; the pause lands on whatever request is in flight and spikes the tail.

- **Generational collection** — a GC strategy exploiting that most objects die young: the short-lived young generation is collected cheaply and often, survivors are promoted to an expensive-to-collect old generation.

- **Young / old generation** — age-based regions of the managed heap; young holds short-lived objects (cheap to collect), old holds promoted long-lived objects (costly).

- **Promotion** — when an object survives enough young-generation collections and is moved to the old generation, where collecting it is more expensive.

- **Memory leak** — memory that is retained and grows without bound until the process runs out and is killed; a retention bug distinct from healthy churn.

- **OOM (out of memory)** — the condition where a process exhausts available memory and is terminated; the eventual outcome of an unchecked leak.

- **Churn** — the rate at which short-lived objects are allocated and collected; healthy when it rises and falls with a bounded ceiling, harmful when high enough to drive constant GC work.

- **Streaming vs. materializing** — processing large data as a flowing sequence (streaming) versus loading the whole result into memory at once (materializing); streaming avoids allocation spikes.

- **Buffer reuse** — reusing an allocated buffer across requests instead of allocating a fresh one each time, to cut allocation churn on a hot path.

- **Heap** — the region of memory where dynamically allocated objects live and that the garbage collector manages.

- **Retained memory** — memory still referenced and therefore not reclaimable by the garbage collector; growing retention is the signature of a leak.

- **Memory / heap profiler** — a profiler that answers what is allocating memory and what is being retained; the tool for finding allocation hot spots and leak roots.

- **p99** — the latency 99% of requests are at or under; the metric most likely to be affected by GC pauses because a pause landing on a request in flight pushes it to the tail.

- **Hot path** — code executed frequently and consuming a large share of time or allocation; the only worthwhile target for optimization.

---

## Going deeper

**Read:** Spend time with your runtime's GC documentation — not the tuning flags, but the conceptual description of how the collector works. Understanding which phases require a stop-the-world pause, and what triggers a young-generation versus old-generation collection, will make you a much more confident interpreter of heap profiles and GC logs.

**Practice:** Take an existing service you own — or a realistic benchmark — and do the full five-step workflow from scratch: baseline allocation profile, identify the top allocation site, make a targeted reduction, re-profile, compare p99. The goal is not to find a dramatic win; the goal is to build the muscle of connecting a code change to a measured outcome in a heap profiler. This workflow is one you will repeat throughout your career.

**Practice:** Find a GC log from a production service (most runtimes can emit these) and locate a pause entry. Note the duration and the timestamp. Cross-reference that timestamp with a latency percentile time-series. Seeing the correlation with your own eyes is the diagnostic skill this rung is training.

**Bridge to Rung 9:** Once you can read a CPU profiler, a query log, a concurrency trace, and a memory profile — all four instruments you have now seen — you are ready for the next level of difficulty. Rung 9 is about optimizing a proven, profiled, hot bottleneck deliberately, with cost-awareness, inside a latency budget. The challenge there is not finding the problem (you have the tools for that) but deciding which problem is worth fixing, how much optimization is enough, and when to stop. It also introduces the systemic view: after you fix the bottleneck, something else becomes the bottleneck. The system is always limited by its current worst constraint, and each fix reveals the next one.
