# Java & the JVM: Tools

> The staff engineer's instrument panel — the small set of instruments that turn "the JVM is misbehaving" into "here is the object retaining 3 GB, and here is the line that allocated it."

Most Java tutorials teach you the language and stop at the edge of the JVM, as if the runtime were a black box you feed bytecode into and hope. That is exactly backwards. The language is the easy part; the hard, career-defining problems live one layer down — in the heap, the collector, the thread scheduler, the JIT, the class loader. This page is about the instruments that let you *see* into that layer. If [concepts.md](./concepts.md) is the map of the territory, this is the toolkit you carry into it.

A theme runs through everything here: **the JVM is one of the most observable runtimes ever shipped.** It will dump its entire heap, print every thread's stack, record every allocation and lock and GC pause with microsecond precision — but only if you know which lever to pull. A journeyman reaches for `System.out.println` and a profiler they don't understand. A staff engineer reaches for the specific instrument that answers the specific question, reads its output fluently, and — critically — has already wired the important ones up *before* the incident (see [Setup that pays rent](#setup-that-pays-rent)).

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| **`jps` / `jcmd`** | "What JVMs are running, and can I make one tell me about itself right now?" | First contact with a live process — `jcmd` is the front door to almost everything else. |
| **`jstack` (or `jcmd Thread.print`)** | "What is every thread doing *this instant*, and is anyone deadlocked or stuck?" | Hangs, latency spikes, "the app stopped responding but the CPU is idle." |
| **Heap dump + Eclipse MAT** | "What is actually on the heap, and who is keeping it alive?" | Memory leaks, `OutOfMemoryError`, "why is this process 8 GB?" |
| **GC logs (`-Xlog:gc*`)** | "When and why is the collector running, and how long does it stop the world?" | Latency tails, throughput loss, pause-time complaints, sizing decisions. |
| **JDK Flight Recorder (JFR) + JDK Mission Control** | "What has this JVM been doing over the last N minutes — CPU, allocation, locks, GC, I/O — all at once?" | Almost any production performance mystery; the always-on flight recorder. |
| **async-profiler** | "Which methods burn CPU / allocate the most, as a flame graph?" | CPU hot paths and allocation hot paths, especially where JFR's sampling is too coarse. |
| **`jstat`** | "How are the GC generations moving over time, cheaply, with no dump?" | A quick live pulse on GC health when you can't attach a GUI. |
| **JMH** | "Is my micro-optimization actually faster, once the JIT has warmed up?" | Benchmarking anything small enough that warmup and dead-code elimination will lie to you. |
| **The debugger (JDWP / IDE remote)** | "What is the exact state at this line, on this thread, under these inputs?" | Logic bugs you can reproduce, especially with conditional breakpoints and field watchpoints. |
| **`javac -Xlint` + static analysis (Error Prone, SpotBugs)** | "What is wrong that I can catch before it ever runs?" | Every build — the cheapest bug is the one the compiler refuses to emit. |
| **`jshell`** | "What does this snippet actually do?" | Verifying an API's behavior or a tricky expression without a whole project around it. |

Read that table as a decision tree, not a catalog. The columns that matter are the middle two — *the question* and *the moment*. Staff-level tool use is almost entirely about matching the question you actually have to the one instrument that answers it directly, instead of flailing across five that answer it indirectly.

---

## Core tools, deeply

### `jcmd` — the universal remote for a running JVM

**What it is.** A single command-line utility that sends diagnostic commands to a live JVM by process id. It is the modern front door that has quietly absorbed the jobs of several older, single-purpose tools. Ask a JVM what commands it will accept and it will list them back to you — heap dumps, thread dumps, class histograms, live GC invocation, flight-recorder control, the full set of VM flags in effect.

**How a staff engineer actually uses it.** Not as ten memorized incantations, but as *one* memorized entry point. The tutorial teaches `jmap` for this and `jstack` for that and `jinfo` for the other; the staff move is to reach for `jcmd` first because it works uniformly across all of them and is the least likely to have been deprecated out from under you. On an unfamiliar box at 3 a.m., `jcmd <pid> help` tells you exactly what this JVM version supports rather than making you guess. It is also the safe way to *trigger* a heap dump or start a recording on a process you must not restart.

**One power move.** Ask a running process for its *effective* VM flags — the full set the JVM actually resolved, including the ergonomic defaults it chose for you based on the machine's cores and memory. Ninety percent of "why is prod behaving differently from staging" turns out to be a flag, a heap size, or a collector that ergonomics picked differently on differently-sized hardware, and this is how you see it without a restart.

**Its blind spot.** It is a series of *snapshots and commands*, not a continuous record. It tells you the state *now* or dumps a pile *now*; it cannot tell you what happened five minutes ago when the incident actually started. For history you need JFR or logs that were already running.

### `jstack` / `Thread.print` — the freeze-frame of every thread

**What it is.** A full thread dump: every live thread, its current stack trace, its state (runnable, blocked, waiting, timed-waiting), the lock it holds, and the lock it is waiting on. Crucially, the JVM will also *detect and print deadlock cycles* for you.

**How a staff engineer actually uses it.** They take *three* dumps a few seconds apart, not one. A single dump is a photograph; three in a row is a movie, and the movie is what tells you whether a thread is *stuck* (same frame every time) or merely *busy* (different frames — it's making progress). This one habit separates people who diagnose hangs in minutes from people who stare at a wall of stacks. They also read thread *states* first, not stack contents: a hundred threads all `BLOCKED` on the same monitor is a lock-convoy story that the stacks merely confirm.

**One power move.** When a service "hangs" but CPU is near zero, the thread dump almost always shows a fleet of threads parked `WAITING` on the same connection-pool or executor queue — the smoking gun for pool exhaustion, which no amount of profiling would have found because *nothing was running.*

**Its blind spot.** It sees threads, not throughput. It cannot tell you a thread is slow, only what it is doing at the instant of the snapshot; a method that is genuinely CPU-bound and correct looks identical to one caught mid-catastrophe. And it says nothing about memory.

### Heap dumps + Eclipse Memory Analyzer (MAT) — the autopsy

**What it is.** A heap dump is a complete snapshot of every object on the heap and every reference between them. MAT is the tool that makes that snapshot navigable: it computes *retained size* (how much memory would be freed if this object died) and the *dominator tree* (who is ultimately responsible for keeping what alive), and it runs a "leak suspects" report that points at the biggest retainers automatically.

**How a staff engineer actually uses it.** They ignore *shallow* size and live entirely in *retained* size and the dominator tree. The object using the most memory is rarely the villain — the villain is the one small object (a static cache, a listener list, a thread-local) whose single reference is *retaining* a giant graph underneath it. MAT's dominator tree walks you straight up the retention chain to that reference. The staff question is never "what is big" but "what is *keeping the big thing alive*, and why hasn't it let go."

**One power move.** Capturing the heap dump *automatically at the moment of `OutOfMemoryError`* (see setup below) gives you the crime scene exactly as it died, instead of a dump you took afterward when the evidence has already shifted.

**Its blind spot.** It is a single frozen moment. It shows you *what* is retained but not the *allocation history* that produced it — you can see a million `char[]` retained by a cache, but not the code path that put them there over the last hour. Pair it with an allocation profiler to close that gap.

### GC logs — the collector's flight log

**What it is.** A structured, timestamped record of every garbage-collection event: what triggered it, how long it paused the application, how much it reclaimed, and how the generations moved. Modern JVMs emit this through unified logging (the `-Xlog:gc*` family) at negligible overhead.

**How a staff engineer actually uses it.** As the *first* thing they turn on and the *last* thing they turn off — GC logging is nearly free and answers a disproportionate share of latency questions. They read it for two numbers above all: *pause duration* (is the collector stopping the world long enough to matter for our SLO?) and *frequency* (are collections so frequent that allocation pressure is the real story?). A rising old-generation floor across successive collections is the classic signature of a leak, visible in the log long before the `OutOfMemoryError`.

**One power move.** Correlate GC pause timestamps against your latency-tail alerts. When p99 spikes line up one-for-one with GC pauses, you have proven the collector is the cause and can stop hunting through application code entirely.

**Its blind spot.** GC logs tell you the collector is working hard; they do not tell you *which code* is generating the garbage. They diagnose the symptom precisely and the cause not at all — for cause you go to an allocation profile.

### JDK Flight Recorder + JDK Mission Control — the always-on black box

**What it is.** JFR is a profiling and event-collection engine built *into* the JVM, designed to run continuously in production at very low overhead. It records CPU samples, allocation, lock contention, GC, exceptions, I/O, and more into a single recording file. JDK Mission Control (JMC) is the GUI that reads those recordings.

**How a staff engineer actually uses it.** As a black-box recorder that is *already running* before the incident — configured to keep a rolling window so that when something goes wrong, the evidence for the moments *before* the alert is already captured. This is the single biggest leverage tool for production performance work precisely because it defeats the fundamental problem of every snapshot tool: by the time you attach, the interesting moment is over. JFR was already watching.

**One power move.** One recording answers questions that would otherwise take four separate tools — you can pivot from "CPU is high" to "because of allocation" to "in this method" to "which is triggering GC that causes the pauses" without attaching anything new, because JFR captured all of those event streams together with correlated timestamps.

**Its blind spot.** It is sampling-based for CPU, so extremely short-lived or rare events can slip between samples, and its allocation view is statistical rather than a complete census. For a total allocation accounting you drop to async-profiler; for exact object retention you go to a heap dump.

### async-profiler — the flame graph that tells the truth

**What it is.** A low-overhead sampling profiler that produces flame graphs for CPU time and, separately, for allocation. Because it samples using OS/CPU-level mechanisms, it avoids the "safepoint bias" that makes naive Java profilers systematically blame the wrong methods.

**How a staff engineer actually uses it.** They read a flame graph *by width, at the top*. Width is time (or allocation volume); the top of each tower is where the work actually happens. The instinct to read top-to-bottom like a stack trace is exactly wrong — you scan left to right for the widest plateaus, because those are where your program spends itself. For an allocation mystery, they switch it to allocation mode and the same visual grammar now shows *where garbage is born*, which is the missing half of every GC-log investigation.

**One power move.** Running it in allocation mode turns "the GC logs say we allocate 2 GB/s" into "and *here is the exact method* doing it" — closing the loop that GC logs alone can never close.

**Its blind spot.** Sampling means it shows you the *common* case, not the *rare* one. A pathological path that fires once an hour and causes an outage may never appear in the flame graph at all. Profilers are for the steady state; the tail belongs to JFR events and logs.

### JMH — the only honest way to benchmark

**What it is.** The Java Microbenchmark Harness: a framework, built by the JDK team, for measuring small pieces of code correctly. It exists because *naive Java benchmarks lie* — the JIT will warm up, inline, and dead-code-eliminate your benchmark into meaninglessness, and a hand-rolled timing loop will happily report that your code runs in zero nanoseconds because the compiler proved the result was never used.

**How a staff engineer actually uses it.** As the mandatory referee for any "I made it faster" claim below the level of a whole request. They know that measuring the JVM means measuring it *warm* — after the JIT has compiled the hot path — and JMH's warmup iterations exist precisely so the number reflects steady-state performance rather than the interpreter. They also treat its blackhole/consume mechanism as non-negotiable, because that is what stops the optimizer from deleting the very thing being measured.

**One power move.** Before optimizing anything, write the JMH benchmark *first* and watch it fail to show a difference — half of proposed micro-optimizations evaporate the moment they're measured warm, saving you from shipping complexity that buys nothing.

**Its blind spot.** It measures the small and the isolated. A microbenchmark that is faster in a JMH harness can be *slower* in the real application because of cache effects, allocation pressure, or contention that only appear at scale. Microbenchmarks inform; end-to-end load tests decide.

### The debugger — precision for reproducible logic

**What it is.** The JVM speaks a debugging protocol (JDWP) that lets an IDE attach — locally or to a remote process — and inspect exact program state: variable values, the call stack, the contents of any object, evaluated on demand.

**How a staff engineer actually uses it.** They rarely single-step. Stepping is for beginners; the staff moves are *conditional breakpoints* ("stop only when `orderId == 4471`", so you skip the 10,000 iterations that work fine and land on the one that doesn't) and *field watchpoints* ("stop when *anyone* writes to this field", which finds the mystery mutator you'd never locate by reading code). The debugger is a scalpel for bugs you can *reproduce and localize to a thread*.

**One power move.** A field watchpoint on a value that is "somehow getting corrupted" will halt execution at the exact assignment that corrupts it, turning an afternoon of code-reading into a thirty-second answer.

**Its blind spot.** It is useless for anything timing-dependent. Attaching a debugger changes scheduling, and a breakpoint stops one thread while others run — so the very act of observing a race relocates or hides it. Concurrency bugs are debugged by *reasoning and logging*, not by breakpoints (see [debug.md](./debug.md)).

---

## Choosing under pressure

When the pager goes off, you do not have time to run everything. Match the *symptom* to the *first* instrument:

- **"The service is hung / not responding, but CPU is low."** Thread dump first, three times, a few seconds apart. You are looking for threads parked `WAITING`/`BLOCKED` on a shared resource — pool exhaustion or a deadlock, both of which the dump names outright. Do *not* start with a profiler; there is nothing to profile when nothing is running.

- **"Memory is climbing / we're getting `OutOfMemoryError`."** GC log first to confirm the shape (a rising old-gen floor across collections = leak, not just a small heap), then a heap dump into MAT and straight to the dominator tree. The GC log tells you *whether* it's a leak; MAT tells you *what* is retained.

- **"Latency has a bad tail — p50 fine, p99 terrible."** GC log first, and correlate pause timestamps against the latency spikes. If they line up, it's the collector and you're now in a tuning/allocation problem. If they don't, reach for JFR to find the intermittent stall that isn't GC.

- **"It's just slow / CPU is pinned."** A CPU flame graph (async-profiler or JFR). Read it by width at the top, find the widest plateau, and that is where the time goes. Resist theorizing about the cause first — the flame graph will tell you, and it is very often not where you guessed.

The meta-move: in every one of these, the *first* instrument is chosen to **confirm which layer the problem lives in** (threads, heap, collector, CPU) before spending any effort inside a layer. Misdiagnosing the layer is how people lose hours.

---

## Setup that pays rent

The incident is not the time to add logging. Everything below is configured *before* you need it, so that when the pager fires the evidence is already waiting for you. This is the single highest-leverage habit in JVM operations, and it is almost entirely about defeating the snapshot problem: snapshot tools can only capture the present, so the interesting past must have been recorded in advance.

- **Dump the heap automatically on `OutOfMemoryError`.** The JVM can be told to write a full heap dump at the instant it runs out of memory. This captures the crime scene *as it died* — the single most valuable artifact for a leak investigation — instead of a dump you scramble to take afterward when the graph has already changed. Configure the dump path to point at storage with room for a full heap. This is table stakes; there is no excuse for a production JVM without it.

- **Keep GC logging on, always, with rotation.** Unified GC logging (`-Xlog:gc*` and friends) costs almost nothing and is the first thing you'll read in half of all incidents. Turn it on with file rotation so it's continuously available and self-limiting. A production JVM with GC logging *off* is one that has thrown away the answer to its most common question.

- **Run JFR as a rolling always-on recording.** Configure Flight Recorder to run continuously with a bounded rolling buffer, so that at any moment you have the last chunk of history — CPU, allocation, locks, GC — already captured. This is what lets you investigate the moments *before* an alert instead of only the moments after you attach. It is the closest thing the JVM has to an aircraft black box, and the overhead is designed to be acceptable in production.

- **Fail the build on the bugs a machine can find.** Wire `javac -Xlint` warnings, plus a static analyzer (Error Prone and/or SpotBugs), into CI as *build failures*, not advisory noise. The cheapest possible bug is the one the compiler or analyzer refuses to let merge — null-dereference patterns, broken `equals`/`hashCode` contracts, format-string mismatches, resource leaks. Every one caught here is one you never debug in production.

- **Standardize how you *take* dumps and recordings.** Have the `jcmd` invocations for a thread dump, a heap dump, and a JFR dump written down in the runbook *before* the incident, tested against your actual deployment (containerized JVMs need the command to run in the right namespace/pid). Fumbling `jcmd` syntax while the site is down is a self-inflicted wound.

- **Make heap dumps *retrievable*.** A heap dump of a large production JVM can be many gigabytes. Decide in advance where it lands and how you get it off the box, because discovering during an outage that the dump filled the disk — or that you can't copy a 10 GB file out of a locked-down container — turns one incident into two.

The pattern behind all six: **pre-instrument the runtime so that history exists.** The engineers who resolve JVM incidents fastest are almost never the ones with the deepest live-debugging reflexes — they're the ones whose JVMs were already recording the answer before anyone asked the question.

---

## See also

- [concepts.md](./concepts.md) — the concepts ladder these tools operate on.
- [debug.md](./debug.md) — the staff-level debugging playbook that puts these instruments to work.
- [L07: Concurrency — threads, executors, and futures](./lessons/L07-concurrency-threads-executors-and-futures.md) and [L08: The Java Memory Model](./lessons/L08-the-java-memory-model-and-correct-concurrency.md) — where the thread dump and reasoning-over-breakpoints discipline pay off.
- [L09: The JVM — runtime, memory, and garbage collection](./lessons/L09-the-jvm-runtime-memory-and-garbage-collection.md) — the runtime internals behind heap dumps and GC logs.
- [../garbage-collection/_index.md](../garbage-collection/_index.md) and [../profiling-benchmarking/_index.md](../profiling-benchmarking/_index.md) — cross-language deep dives on the collector and on measuring correctly.
