# The JVM: Runtime, Memory, and Garbage Collection
> **Open the box**: understand why your Java program pauses, leaks, or warms up slowly — then fix it with evidence.

**Tier:** Expert  ·  **Lesson handle:** Diagnose a memory or pause problem from GC logs and a heap dump; propose a remediation justified by measurement.

---

## Intuition

Imagine a restaurant kitchen. The dining room is your Java code — it orders dishes, hands plates around, and discards empty ones. The kitchen is the JVM. Customers (your code) never see the kitchen directly, but everything about their experience — how fast food arrives, whether anything goes wrong, whether the kitchen runs out of space — is determined entirely by what happens back there.

When your service spikes to 2-second pauses every few minutes, or memory climbs steadily until an `OutOfMemoryError` kills the process, the bug is almost never in your business logic. It is in the kitchen: the wrong pot was left on the stove, the dishwasher is running at the wrong time, the pantry is hoarding ingredients that will never be used again.

This lesson opens the kitchen door. By the end you will be able to:

- Describe the JVM's major runtime data areas and what lives in each.
- Explain why GC pauses happen and roughly how long different collectors tolerate them.
- Read GC logs and a heap dump to identify a real problem.
- Propose a fix — collector choice, heap sizing, or code change — and explain why that fix addresses the root cause.

The mental model to carry through the whole lesson: **the JVM knows nothing about your intent; it only knows about reachability**. If an object is reachable from a live root, it stays. If it is not, it is garbage. Every GC pause, every leak, and every tuning decision is ultimately a consequence of that single rule.

---

## What's Actually Happening

### JVM Architecture in One Map

The JVM is a process. When you run `java MyApp`, the OS launches a JVM process that contains:

```
┌──────────────────────────────────────────────────────────┐
│  JVM Process                                             │
│                                                          │
│  ┌─────────────┐   ┌──────────────────────────────────┐ │
│  │ Class Loader│   │  Runtime Data Areas               │ │
│  │ Subsystem   │   │                                   │ │
│  │             │   │  ┌──────────┐  ┌───────────────┐ │ │
│  │ Bootstrap   │   │  │  Heap    │  │ Method Area   │ │ │
│  │ Platform    │   │  │  (GC'd)  │  │ (Metaspace)   │ │ │
│  │ Application │   │  └──────────┘  └───────────────┘ │ │
│  └─────────────┘   │                                   │ │
│                    │  Per-thread:                      │ │
│  ┌─────────────┐   │  ┌──────────┐  ┌──────────────┐ │ │
│  │ Execution   │   │  │  Stack   │  │ PC Register  │ │ │
│  │ Engine      │   │  └──────────┘  └──────────────┘ │ │
│  │             │   │  ┌──────────┐                   │ │
│  │ Interpreter │   │  │  Native  │                   │ │
│  │ JIT (C1/C2) │   │  │  Stack   │                   │ │
│  └─────────────┘   │  └──────────┘                   │ │
│                    └──────────────────────────────────┘ │
└──────────────────────────────────────────────────────────┘
```

**Class Loading** happens in three phases: loading (reading the `.class` file), linking (verification, preparation, resolution), and initialization (running `<clinit>`). Classes are loaded lazily — your 2,000-class application does not load everything at startup. This explains some of the warmup behavior you observe in production.

**The Heap** is where every object you `new` lands. It is the territory GC manages. Everything else is either stack-allocated (primitives, references living in a stack frame) or off-heap (Metaspace, direct ByteBuffers, JVM internals).

**Metaspace** (the successor to PermGen, removed in Java 8) holds class metadata — the structural description of each class, its methods, constant pool, and annotations. It is not on the heap; it lives in native memory. When you leak class loaders (common with hot-deploy in application servers), Metaspace grows unboundedly and eventually causes a native `OutOfMemoryError`.

**Thread Stacks** hold stack frames. Each frame holds local variables and operand stack slots for the currently executing method. Stack frames are popped on method return — there is no GC involved. A `StackOverflowError` means you exhausted a thread's stack, usually from runaway recursion.

**The PC (Program Counter) Register** tracks which bytecode instruction the thread is executing. It flips between JVM bytecode addresses (when interpreting) and native addresses (when in JIT-compiled code).

---

### Object Layout and the Heap Divided

On a typical 64-bit HotSpot JVM, every object begins with a **mark word** (stores identity hash code, lock state, and GC age) and a **class pointer** (points into Metaspace). Together these form the **object header** — usually 12 or 16 bytes before you reach your own fields. An object with a single `int` field may consume 16 bytes; an `Integer` wrapping that same value costs far more than the primitive. This is why primitive arrays outperform boxed collections for large number sets.

**Compressed Oops** (ordinary object pointers) is an optimization the JVM enables by default for heaps below a certain size threshold (verify current JDK docs for the exact limit). It encodes 64-bit heap addresses in 32-bit slots, cutting memory use significantly. If your heap grows above the threshold, the JVM disables compressed oops and reference sizes double — a sudden jump in memory use that surprises many teams.

The heap is partitioned. The exact layout differs by collector, but the generational collectors (historically the dominant family) divide it into:

- **Young generation** (Eden + Survivor spaces S0 and S1): short-lived objects live here. Minor GCs collect it. Survivors are copied between S0 and S1 on each collection; objects that survive enough minor GCs are **promoted** to old gen.
- **Old generation** (Tenured space): long-lived objects. Major/full GCs reclaim it. These are the pauses you care about.

```mermaid
stateDiagram-v2
    [*] --> Eden: object allocated
    Eden --> Survivor: survives a minor GC
    Survivor --> Survivor: survives another minor GC<br/>(copied S0 to S1)
    Survivor --> OldGen: promoted after age threshold
    Eden --> Collected: unreachable at minor GC
    Survivor --> Collected: unreachable at minor GC
    OldGen --> Collected: unreachable at major/full GC
    Collected --> [*]
```
*An object is in exactly one region at a time; every arrow out of a live state is a GC pass that either copies it forward or reclaims it.*

The **generational hypothesis** is the empirical observation that most objects die young. If that holds for your workload, the collector spends most time in cheap, fast minor GCs, and major GCs are rare.

---

### JIT Compilation and Warmup

The JVM does not compile your entire program before running it. It interprets bytecode first, then profiles execution, then compiles hot paths. HotSpot has two JIT compilers:

- **C1 (client compiler)**: fast compilation, modest optimization. Good for startup.
- **C2 (server compiler)**: aggressive optimization — inlining, loop unrolling, escape analysis, lock elision. Slower to compile, but generates much faster code. Most server apps settle into C2-compiled steady state.

**Tiered compilation** (the default since Java 8) runs C1 first for quick gains, then re-compiles hot methods with C2. A method becomes "hot" after a configurable number of invocations (check current JDK docs for default thresholds — they have changed across releases).

**Escape analysis** is why you sometimes see surprising performance: if the JVM can prove a `new` object never escapes the method that created it, it may eliminate the heap allocation entirely and put the data on the stack or in registers. This is why micro-benchmarks that allocate objects can outperform your intuition.

**Warmup** is the period before C2 kicks in. In benchmarks, always discard early iterations. In production, your first few minutes of traffic look slower than steady state — not because of load, but because the JIT is still compiling.

---

### Garbage Collection: The Fundamentals

GC is the process of finding and reclaiming objects whose memory can safely be reused. "Safe" means "not reachable from any GC root."

**GC roots** include:
- Local variables and operand stack slots in all thread stacks
- Static fields of loaded classes
- JNI references (native code holding Java objects)
- Objects referenced from internal JVM structures

**Reachability tracing** is a graph traversal: start from every root, follow every reference, mark everything you reach. Anything not marked is garbage.

A **Stop-the-World (STW) pause** is when the JVM halts all application threads to do GC work safely. During a pause, no Java code runs. Your p99 latency spikes correspond directly to these pauses. Modern concurrent collectors minimize STW work but cannot eliminate it entirely — they still need brief STW phases for root scanning and final remarking.

**Throughput vs. latency** is the fundamental GC tradeoff:
- A **throughput-oriented** collector does GC work in large batches during STW pauses. Your application runs at full speed between GCs, but pauses can be seconds long. Good for batch jobs.
- A **latency-oriented** collector does most work concurrently with the application, paying a steady CPU overhead but keeping pauses in the millisecond range. Good for services.

---

### The Major Collector Families

JVM garbage collectors have evolved substantially. The following describes the major families available in current LTS and recent JDKs. Always verify the exact name and status (experimental vs. production) against your JDK version's release notes.

**Serial GC** (`-XX:+UseSerialGC`): Single-threaded stop-the-world collection of both young and old generation. Minimal overhead, appropriate for small single-threaded applications or containers with very small heaps. Never use for a server handling concurrent requests.

**Parallel GC** (`-XX:+UseParallelGC`): Multiple threads for young and old generation collection, all STW. Maximizes throughput by doing GC fast, but pauses can still be hundreds of milliseconds to seconds on large heaps. This was the server default in many older JDK releases; verify your JDK's default. Good for batch processing and throughput-bound workloads.

**G1 GC (Garbage-First)** (`-XX:+UseG1GC`): The default collector in many modern JDK releases (verify for your version). G1 divides the heap into equal-sized regions (typically a few megabytes each), making both young and old gen region-based. Young collection is STW; old collection is largely concurrent. The key knob is `-XX:MaxGCPauseMillis`, a soft target G1 tries to respect by adjusting how many regions it collects per cycle. G1 works well for heaps from a few gigabytes up to tens of gigabytes with modest latency requirements (pause targets in the tens to hundreds of milliseconds).

**ZGC** (`-XX:+UseZGC`): A scalable, low-latency collector targeting sub-millisecond pauses regardless of heap size. It does nearly all work concurrently, including compaction. Available production-ready in recent LTS releases (check your JDK docs). Excellent for latency-sensitive services. Costs somewhat more CPU for concurrent GC threads.

**Shenandoah GC** (`-XX:+UseShenandoahGC`): Similar goals to ZGC — sub-millisecond pauses through concurrent compaction. Available in OpenJDK; check availability for your distribution and version.

The practical decision tree for most teams:
1. Start with the JDK default (often G1 in recent releases).
2. If you need batch throughput and don't care about pauses: Parallel GC.
3. If p99 latency is critical and your JDK supports it: ZGC or Shenandoah.
4. Measure before switching. "Everyone uses ZGC now" is not a reason.

---

### Reading GC Logs

Enable GC logging with unified logging (JDK 9+):

```bash
-Xlog:gc*:file=gc.log:time,uptime,level,tags:filecount=5,filesize=20m
```

For JDK 8 (legacy):
```bash
-XX:+PrintGCDetails -XX:+PrintGCDateStamps -Xloggc:gc.log
```

A typical G1 minor GC entry looks like:

```
[2.345s][info][gc] GC(42) Pause Young (Normal) (G1 Evacuation Pause)
                   76M->24M(256M) 8.432ms
```

Reading it:
- `2.345s` — JVM uptime when GC started.
- `GC(42)` — 42nd GC event.
- `Pause Young` — minor collection, young generation only.
- `76M->24M(256M)` — heap before → heap after (total heap size).
- `8.432ms` — STW pause duration.

A concurrent GC cycle in G1 looks like multiple lines: `Concurrent Mark`, `Remark` (STW), `Cleanup` (STW). The Remark and Cleanup pauses are usually short. If Remark is long, your concurrent marking did not finish before the next allocation wave — a sign the heap is too small or allocation rate too high.

A Full GC entry is alarming:

```
[45.123s][info][gc] GC(87) Pause Full (Allocation Failure)
                   1950M->1800M(2048M) 4217.654ms
```

That 4-second pause means every application thread froze for 4 seconds. "Allocation Failure" means the collector could not find space fast enough — typically the old generation is nearly full. Root causes: memory leak retaining old-gen objects, heap sized too small for the workload, or promotion storms (short-lived objects being promoted before they die).

Key metrics to extract from logs:
- **Pause duration** — median and p99. Look for outliers.
- **Heap before/after** — the difference is the amount reclaimed. If reclaimed amount is shrinking over time while heap use grows, you have a leak.
- **Collection frequency** — GCs every few seconds means high allocation rate or small heap.
- **Full GC frequency** — any Full GC in a latency-sensitive service is a problem to investigate.

---

### Heap Dumps and Object Retention

A heap dump is a snapshot of every object on the heap: its type, size, field values, and references to other objects. Tools like Eclipse Memory Analyzer (MAT) or VisualVM can open a heap dump and show you:

- **Retained heap**: how much memory would be freed if an object were garbage collected (i.e., everything it holds onto transitively).
- **Dominator tree**: which objects are responsible for retaining the most memory.
- **Leak suspects**: MAT's automated analysis of objects with unexpectedly large retained heaps.

Capture a heap dump without restarting the process:
```bash
jmap -dump:live,format=b,file=heap.hprof <pid>
```

Or trigger automatically on OOM:
```
-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/var/dumps/
```

The `live` flag forces a full GC before the dump, so dead objects are already collected — the dump shows only what is genuinely retained.

Common patterns in the dominator tree:

- **A `HashMap` or `ArrayList` with millions of entries** that you expected to be short-lived — you have a cache that was never bounded, or a listener/observer that was never deregistered.
- **ClassLoader chains** growing without bound — hot deployment is leaking class loaders; each carries its entire class metadata.
- **Thread-local maps** accumulating entries — a `ThreadLocal` was set but never removed, and the thread lives in a pool.
- **Event listeners / callbacks** registered but never unregistered — classic in GUI and message-bus code.

---

### JVM Flight Recorder

Java Flight Recorder (JFR) captures a continuous ring-buffer of JVM and application events with very low overhead (typically well under 2% CPU). It is included in OpenJDK without extra license cost (verify current terms for your distribution).

Start a recording:
```bash
jcmd <pid> JFR.start duration=60s filename=recording.jfr
```

Or at startup:
```bash
-XX:StartFlightRecording=duration=120s,filename=recording.jfr
```

Open the `.jfr` file in JDK Mission Control (JMC). Key views:

- **Memory** tab: heap usage over time, GC pauses, allocation rate by class.
- **Code** tab: method profiling — where is CPU time going? Where are hot allocations?
- **Threads** tab: thread states over time — are threads blocked, waiting, or running?
- **GC** tab: detailed per-GC pause breakdown.

JFR allocation profiling is particularly powerful: it samples allocations and tells you which code path is allocating the most objects of which type. If you see `byte[]` from `String` operations consuming 40% of allocations, you know where to look for boxing or unnecessary string creation.

---

## The Workflow (Copy This)

This is the procedure for diagnosing a memory or pause problem end-to-end.

**1. Define the symptom precisely.**
Before touching any tool, write down: "Pauses of N ms occurring every X minutes" or "Heap climbs from Y MB to Z MB over W hours without releasing." Vague complaints ("it feels slow") lead to unfocused investigation.

**2. Enable GC logging in production (or a load-test environment).**
Add to JVM flags:
```
-Xlog:gc*:file=/var/log/myapp/gc.log:time,uptime,level,tags:filecount=10,filesize=20m
```
For JDK 8, use `-XX:+PrintGCDetails -XX:+PrintGCDateStamps -Xloggc:/var/log/myapp/gc.log`.
Enable heap dumps on OOM:
```
-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/var/dumps/
```
Run under load for long enough to reproduce the symptom.

**3. Parse the GC log.**
Use GCEasy (web tool), GCViewer, or just `grep`. Extract:
- Max pause duration and when it occurred.
- Full GC frequency (any Full GC is a red flag for latency services).
- Heap usage trend over time: is it returning to a stable baseline after each GC, or climbing?

**4. If you see a leak (heap not returning to baseline), capture a heap dump.**
```bash
# Send SIGQUIT / use jcmd if you want to trigger manually
jmap -dump:live,format=b,file=heap.hprof $(pgrep -f myapp)
```
If the process is already OOM-killed, check for the auto-dump file from `HeapDumpOnOutOfMemoryError`.

**5. Open the heap dump in Eclipse MAT.**
- Run "Leak Suspects" report. Read the first suspect carefully.
- Open the "Dominator Tree" view. Sort by retained heap descending.
- Find the top retainer. Identify what it is — a class, a collection, a cache.
- Right-click → "List Objects" → "with incoming references" to trace who holds it.
- Keep following references upward until you reach a GC root (a static field, a thread, a JNI reference).

**6. Identify the root cause from the reference chain.**
Examples of what you will find:
- Static `HashMap` field that grows without eviction.
- Listener registered on an event bus, never deregistered when the subscriber is done.
- `ThreadLocal` set inside a servlet handler but never cleaned up; the thread pool keeps it alive.

**7. For pause problems without a leak, use JFR.**
```bash
jcmd <pid> JFR.start duration=300s filename=/tmp/recording.jfr
```
Open in JMC. In the GC view, find the pause events. In the Code/Memory view, find allocation hot paths. Long concurrent-mark pauses mean the heap is too small for the allocation rate; consider increasing `-Xmx` or switching to a lower-latency collector.

**8. Propose a fix and justify it.**
Your fix must trace back to evidence:
- "The dominator tree shows a static `EventRegistry` retaining 1.2 GB. The reference chain terminates at `AppServer.eventBus` (static field). Fix: add deregistration in the subscriber's `close()` method and assert in tests that the registry is empty after cleanup."
- "GC logs show G1 Full GC every 8 minutes, each 3–4 seconds, due to allocation failure. Heap is 2 GB; heap-after-GC is 1.7 GB, so the application genuinely needs more space. Fix: increase `-Xmx` to 4 GB and monitor for a week before considering a collector switch."
- "JFR shows 60% of allocations are `char[]` created by `String.format` inside the hot serialization path. Fix: replace with `StringBuilder` or a pre-allocated buffer; re-measure allocation rate."

**9. Verify the fix.**
Run the same load test. Collect new GC logs. Compare max pause and heap trend to baseline. Only declare victory when numbers improve.

---

## Produce the Artifact

Below is a worked example: a deliberately broken service, the diagnostic evidence, and the justified fix. Study the structure; replicate it for your own system.

### The Broken Service

```java
// EventBus.java — a simple publish/subscribe bus
public class EventBus {
    // BUG: static, unbounded map. Subscribers are never removed.
    private static final Map<String, List<EventListener>> listeners =
        new ConcurrentHashMap<>();

    public static void subscribe(String topic, EventListener listener) {
        listeners.computeIfAbsent(topic, k -> new CopyOnWriteArrayList<>())
                 .add(listener);
    }

    public static void publish(String topic, Object event) {
        listeners.getOrDefault(topic, List.of())
                 .forEach(l -> l.onEvent(event));
    }

    // Missing: unsubscribe method
}

// RequestHandler.java — called for every HTTP request
public class RequestHandler {
    public Response handle(Request req) {
        // BUG: creates a new listener per request, subscribes it, never removes it.
        EventListener tracker = new RequestTracker(req.id());
        EventBus.subscribe("metrics", tracker);

        // ... do actual work ...
        return buildResponse(req);
    }
}

// RequestTracker.java — the retaining object
public class RequestTracker implements EventListener {
    private final String requestId;
    private final List<String> events = new ArrayList<>(); // accumulates events

    public RequestTracker(String requestId) {
        this.requestId = requestId;
    }

    @Override
    public void onEvent(Object event) {
        events.add(event.toString()); // keeps growing
    }
}
```

Under load (1000 req/s), after ~30 minutes:
- Heap climbs from 512 MB to 2 GB without recovering.
- Then Full GC every 5 minutes, each 4–6 seconds.
- Eventually: `java.lang.OutOfMemoryError: Java heap space`.

### GC Log Evidence

```
[1823.441s][info][gc] GC(312) Pause Full (Allocation Failure)
                   1990M->1850M(2048M) 5821.334ms

[2109.887s][info][gc] GC(318) Pause Full (Allocation Failure)
                   1997M->1870M(2048M) 6103.221ms
```

Note: heap after Full GC is 1850–1870 MB and climbing. This is a leak — legitimate data would not grow this way.

### Heap Dump Analysis (Simulated MAT Output)

```
Leak Suspects Report
====================
Problem Suspect 1:
  One instance of "java.util.concurrent.ConcurrentHashMap"
  loaded by "bootstrap" occupies 1,743,291,472 (85.1%) bytes.

  The instance is referenced by
    EventBus.listeners  [static field]

  Largest entries in the map (by retained heap):
    "metrics" -> CopyOnWriteArrayList (1,743,287,024 bytes)
      -> 8,742,618 RequestTracker instances
         each holding an ArrayList<String> of events
```

The dominator tree is unambiguous: 85% of the heap is one static `ConcurrentHashMap`. It contains 8.7 million `RequestTracker` objects — one per request, never freed.

### The Fix

```java
// Fix 1: Add unsubscribe to EventBus
public class EventBus {
    private static final Map<String, List<EventListener>> listeners =
        new ConcurrentHashMap<>();

    public static void subscribe(String topic, EventListener listener) {
        listeners.computeIfAbsent(topic, k -> new CopyOnWriteArrayList<>())
                 .add(listener);
    }

    public static void unsubscribe(String topic, EventListener listener) {
        List<EventListener> topicListeners = listeners.get(topic);
        if (topicListeners != null) {
            topicListeners.remove(listener);
        }
    }

    public static void publish(String topic, Object event) {
        listeners.getOrDefault(topic, List.of())
                 .forEach(l -> l.onEvent(event));
    }
}

// Fix 2: Unsubscribe after request completes
public class RequestHandler {
    public Response handle(Request req) {
        EventListener tracker = new RequestTracker(req.id());
        EventBus.subscribe("metrics", tracker);
        try {
            return buildResponse(req);
        } finally {
            EventBus.unsubscribe("metrics", tracker); // always runs
        }
    }
}
```

**Justification**: The heap dump directly shows `EventBus.listeners` (static field, GC root) retaining 85% of heap via `RequestTracker` instances that accumulate one per request. The fix ensures `unsubscribe` is called in a `finally` block, which runs even on exception. No collector change, no heap increase — those would delay the OOM, not fix it. The root cause is an unbounded static reference, and the fix eliminates the reference.

### Verification

After deploying the fix and running the same load test:

```
# GC log after fix (30 minutes, same load)
[1823.441s][info][gc] GC(87) Pause Young (Normal) (G1 Evacuation Pause)
                   412M->180M(1024M) 12.334ms

# Max pause: 18ms (was 6 seconds)
# Heap stabilizes at ~200-400MB (was climbing to 2GB)
# Zero Full GCs in 30-minute run (was every 5 minutes)
```

The fix worked. The evidence justified it. No guessing.

---

### Starter Benchmark to Run Yourself

If you want to practice reading GC logs without a production incident, use this skeleton to create a controlled leak:

```java
import java.util.*;
import java.util.concurrent.*;

public class LeakyCache {
    // Intentional leak: static map, never evicted
    private static final Map<Long, byte[]> cache = new HashMap<>();
    private static long counter = 0;

    public static void main(String[] args) throws Exception {
        System.out.println("PID: " + ProcessHandle.current().pid());
        System.out.println("Watch gc.log and heap growth.");
        System.out.println("Press Ctrl+C to stop.");

        ScheduledExecutorService exec =
            Executors.newSingleThreadScheduledExecutor();

        // Simulate requests: each one caches 10KB and never evicts it
        exec.scheduleAtFixedRate(() -> {
            cache.put(counter++, new byte[10_240]); // 10 KB per "request"
        }, 0, 1, TimeUnit.MILLISECONDS); // 1000 req/s

        Thread.currentThread().join(); // run until killed
    }
}
```

Run it with:
```bash
javac LeakyCache.java

java \
  -Xmx256m \
  -Xlog:gc*:file=gc.log:time,uptime,level,tags:filecount=5,filesize=10m \
  -XX:+HeapDumpOnOutOfMemoryError \
  -XX:HeapDumpPath=. \
  LeakyCache
```

Within a few minutes you will see GC frequency increase, pause duration grow, and eventually a Full GC followed by an OOM and a heap dump file. Open the heap dump in MAT and find the `HashMap` dominating the dominator tree. Practice following the reference chain to the static field.

---

## Pitfalls

**Pitfall 1: Increasing heap size to "fix" a leak.**
Symptom: Full GCs stop for a while after `-Xmx` is doubled. Root cause: the leak is still there; you just delayed the OOM. Fix: distinguish between a leak (heap after GC grows over time) and genuinely insufficient heap (heap stabilizes but is near the limit). Increasing heap is only correct for the latter.

**Pitfall 2: Switching collectors without measuring.**
"G1 is old, everyone uses ZGC now." Switching collectors changes pause characteristics but does not fix code-level problems. If your application has a 2-second Full GC because of a leak, ZGC will give you shorter pauses up until the point it runs out of memory — then you still OOM. Measure first; switch only when the GC log shows the collector itself is the bottleneck (e.g., pauses at modest heap occupancy, high allocation rate with short-lived objects).

**Pitfall 3: Trusting micro-benchmarks that skip warmup.**
If you benchmark a method 100 times and take the average, the first 50 iterations are JVM warmup — interpreted, then C1, then C2 compiling. The average is meaningless. Use JMH (Java Microbenchmark Harness), which handles warmup properly with configurable warm-up iterations and forks.

**Pitfall 4: Mistaking Metaspace exhaustion for heap exhaustion.**
`OutOfMemoryError: Metaspace` is not a heap problem. It is a class-loader leak — often caused by deploying new versions of a web application without properly unloading the old class loader. Fix: audit the application server's class loading isolation; ensure the old `ClassLoader` becomes unreachable after undeploy.

**Pitfall 5: Reading heap dumps from a live process without the `live` flag.**
`jmap -dump:format=b,file=heap.hprof <pid>` (without `live`) dumps everything including dead objects not yet collected. The result is enormous and misleading — MAT will show objects as suspects that are actually unreachable. Always use `live` unless you specifically want to see uncollected garbage.

**Pitfall 6: Ignoring allocation rate.**
A common cause of GC pressure is not a leak but a very high allocation rate — the application creates and discards so many short-lived objects that GC is constantly running. This shows up in JFR as a high allocation rate and in GC logs as frequent minor GCs with very short pauses but high combined overhead. Fix: use JFR allocation profiling to find the hot path and reduce allocations (avoid boxing, reuse buffers, prefer primitives).

**Pitfall 7: Over-tuning GC flags.**
It is tempting to add ten `-XX:` flags copied from a blog post. Most GC tuning knobs are best left at defaults unless measurement shows a specific problem. For G1, the only flag most applications need to consider is `-XX:MaxGCPauseMillis`. For Parallel GC, throughput goals. For ZGC, heap sizing. Avoid cargo-culting flag lists. Verify every flag against current JDK documentation — flags are renamed, deprecated, and changed across releases.

**Pitfall 8: Not knowing your JDK version.**
GC behavior, defaults, and available collectors depend strongly on your JDK version. G1 became the default at different releases for different distributions. ZGC and Shenandoah have different production-readiness milestones. Always run `java -version` and read the release notes for your specific JDK before drawing conclusions from blog posts written for a different version.

---

## Terms Used

**Allocation Failure** — A GC trigger indicating the JVM could not allocate a new object because no space was available in the target generation.

**C1 / C2** — HotSpot's two JIT compilers. C1 compiles quickly with moderate optimization; C2 compiles slowly with aggressive optimization.

**Class Loading** — The three-phase process (load, link, initialize) by which the JVM reads `.class` files and makes them executable.

**Compressed Oops** — An optimization that stores 64-bit heap addresses in 32-bit slots to reduce memory use for heaps below a size threshold.

**Dominator Tree** — A heap dump visualization where a node A is an ancestor of B if every path from the GC roots to B passes through A. The dominator tree identifies what "owns" the most memory.

**Eden Space** — The area in the young generation where new objects are initially allocated.

**Escape Analysis** — JIT optimization that detects when a newly allocated object cannot "escape" its creating method, allowing stack allocation or elimination.

**Flight Recorder (JFR)** — A low-overhead JVM profiling and diagnostic framework that continuously records events into a ring buffer.

**Full GC** — A stop-the-world collection of the entire heap (young + old generations). Pauses can be seconds long on large heaps.

**G1 GC (Garbage-First)** — A region-based, mostly concurrent collector targeting predictable pause times; often the default in recent JDK releases.

**GC Root** — An object or reference that is always considered live: thread stack variables, static fields, JNI references.

**Generational Hypothesis** — The empirical observation that most objects die young, which motivates dividing the heap into young and old generations.

**Happens-Before (in GC context)** — Not directly GC-specific but relevant: GC roots are established at the STW pause boundary, which provides the consistent view of all references.

**Heap Dump** — A binary snapshot of all objects on the JVM heap, used for offline analysis of leaks and retention.

**JIT Compilation** — Just-in-time compilation of interpreted bytecode into native machine code during program execution.

**Major GC** — A GC that reclaims the old generation, often (but not always) stop-the-world.

**Mark Word** — The first word of every object header, storing GC age, identity hash code, and lock state.

**Metaspace** — The off-heap memory region (replacing PermGen) that stores class metadata.

**Minor GC** — A GC that collects only the young generation. Usually short and frequent.

**Object Header** — The metadata prefix of every heap object, containing the mark word and class pointer.

**Old Generation (Tenured Space)** — The heap region holding objects that survived enough minor GCs.

**Parallel GC** — A throughput-oriented collector using multiple threads for STW collection of both generations.

**Promotion** — Moving a surviving object from young generation to old generation after it passes an age threshold.

**Reachability** — An object is reachable if there exists any reference path from a GC root to it. Only reachable objects are kept alive.

**Retained Heap** — The amount of memory that would be freed if a given object were collected, including all objects it transitively retains.

**Serial GC** — A single-threaded stop-the-world collector suitable only for small or single-threaded applications.

**Shenandoah GC** — A concurrent, low-pause collector from Red Hat available in OpenJDK.

**Stop-the-World (STW) Pause** — A period when all application threads are halted so the GC can safely inspect or modify the heap.

**Survivor Spaces (S0, S1)** — Two equal-sized areas in the young generation; survivors of Eden collection are copied between them until promotion.

**Tiered Compilation** — The default HotSpot compilation strategy: interpret, then C1, then C2 for progressively hotter code.

**Young Generation** — The heap region (Eden + Survivors) where new objects are allocated and short-lived objects are collected.

**ZGC** — A scalable, low-latency collector targeting sub-millisecond pauses, available in recent LTS JDK releases.

---

## Going Deeper

**Immediately actionable:**
- Enable GC logging on your current service (even in dev) and read one week's worth. You will learn more from real logs than from any tutorial.
- Download Eclipse MAT, take a heap dump of any running Java process, and run the Leak Suspects report. Even a healthy process is instructive.
- Read the official JVM specification's chapter on the runtime data areas — it is dense but precise.

**To go further:**
- "Java Performance" by Scott Oaks (O'Reilly) — the most practical deep-dive on GC tuning and JIT behavior available in book form. Verify edition for your JDK version.
- The HotSpot GC tuning guides in OpenJDK documentation, especially the G1 tuning guide.
- Aleksey Shipilev's blog and talks on JVM internals — particularly his series on the Java Memory Model (which connects directly to rung 8's happens-before material) and his deep-dives on JIT optimization.
- JEPs (JDK Enhancement Proposals) for ZGC and Shenandoah — reading the motivating problem statements gives you the engineering reasoning behind collector design decisions.

**Bridge to rung 10:** Once you can diagnose what is happening inside a single JVM process, rung 10 lifts the view to the whole system: how Java's module system enforces architectural boundaries, how reproducible builds are structured, and how multi-service architectures are designed to evolve without accumulating coupling. The skills you practiced here — reading evidence, justifying decisions, distinguishing cause from symptom — are exactly the skills an architect applies at system scale.
