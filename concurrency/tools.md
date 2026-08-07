# Concurrency: Tools

> The staff engineer's instrument panel for a domain where the bug never reproduces on demand — the profilers, dumpers, and sanitizers that turn "it hangs sometimes" into a stack trace with a cycle in it.

Concurrency debugging has a cruel property the [concepts ladder](./concepts.md) keeps hammering: the harmful interleaving is *rare, not absent*. A `count++` [race condition](./lessons/L05-shared-state-and-the-race-condition.md) has a window microseconds wide, so it passes every test and surfaces only under production load you can't reproduce. That single fact reshapes your tooling. In most domains a debugger is your primary instrument. Here it is nearly useless — a breakpoint changes the timing and the bug evaporates (that's a heisenbug, and it has its own section in [debug.md](./debug.md)). What you reach for instead are tools that either *make the rare interleaving certain* (sanitizers that reason about the memory model rather than waiting for the dice to land wrong) or *photograph a frozen system* (stack dumps that show you who-holds-what the instant everything stopped). Know which of those two jobs each tool does and half your battles are already won.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| **Race detector / ThreadSanitizer** | "Is there an unsynchronized access to shared memory?" | Proactively in CI, and the moment you suspect a [data race](./lessons/L05-shared-state-and-the-race-condition.md) — before it ships |
| **Thread / goroutine stack dump** | "Right now, who is blocked on what?" | A live hang, a deadlock, a process pinned at 0% CPU |
| **Mutex / block / contention profiler** | "Where are threads *waiting* on locks, and for how long?" | Throughput is capped and cores sit idle despite work queued |
| **CPU profiler + flame graph** | "What is actually running when the loop should be free?" | An [event loop](./lessons/L03-the-event-loop-and-cooperative-concurrency.md) is stalled; latency spikes with no I/O to blame |
| **Event-loop lag monitor** | "Is a single task starving the loop?" | Tail latency climbs on an async runtime under load |
| **Structured logs with correlation IDs** | "In what *order* did events across tasks actually happen?" | A timing-dependent bug with no shared memory (message ordering, [starvation](./lessons/L07-deadlock-livelock-and-starvation.md)) |
| **Distributed tracing (spans)** | "Where did the fan-out's latency and cancellation actually go?" | A [deadline](./lessons/L09-cancellation-timeouts-and-structured-concurrency.md) is missed across service boundaries |
| **Stress / soak harness with fault injection** | "Does the bad interleaving appear if I tilt the timing?" | Reproducing a heisenbug on demand so you can trust a fix |

## Core tools, deeply

### Race detectors and ThreadSanitizer

**What it is.** A dynamic analyzer that instruments every memory access and every synchronization event, then maintains a *happens-before* graph of your program. When it sees two accesses to the same location, at least one a write, with no synchronization edge ordering them, it reports a data race — the narrow formally-defined sin from Rung 5. The Go toolchain ships one behind a build flag; the C/C++/Rust world reaches ThreadSanitizer through the compiler's sanitizer machinery; Valgrind's Helgrind and DRD do a related job for unmodified binaries.

**How a staff engineer actually uses it.** Not as a fire drill after a bug — as a standing gate. The tutorial teaches you to run it once and read the report. The staff move is to wire it into CI so that *every* test run under the detector is a fresh throw of the timing dice, and to deliberately feed it your *concurrent* tests with real contention, because a race detector only flags interleavings it actually observes. It is not a static prover; it reports what the current run exercised. So you pair it with load: run the detector-instrumented binary under your stress harness so many threads genuinely collide, and the happens-before machinery catches the missing lock even when the *lost update* itself didn't happen to occur this time.

**One power move.** The detector reports a race even when the run produced a *correct* answer, because it reasons about synchronization, not outcomes. That means you can catch the ticking bomb before it ever costs you a wrong result in production — the whole point, given that the harmful interleaving is rare.

**Its blind spot.** It cannot see a [race condition](./lessons/L05-shared-state-and-the-race-condition.md) that has no data race: two requests both checking "is this username free?" then both inserting it touch no shared memory location in your process, so the happens-before graph is clean and the detector is silent. Broad timing bugs across processes, databases, or messages are invisible to it. It also carries heavy runtime cost (large slowdown and memory blowup), so it is a test-and-CI instrument, not something you leave on in production.

### Thread and goroutine stack dumps

**What it is.** A snapshot of every thread's or task's call stack at one instant, plus what each is blocked on. On the JVM you trigger it out of band and read a thread dump; a Go process dumps all goroutine stacks when you send it the quit signal; native processes surrender their stacks to a stack-walker; Python has out-of-process dumpers that photograph a running interpreter without stopping it.

**How a staff engineer actually uses it.** When a system *hangs*, this is the first instrument, not the debugger. A hang means threads are parked, and a debugger that resumes them just changes the picture. You take **two or three dumps a few seconds apart** — one snapshot tells you where threads are; multiple snapshots tell you whether they're *moving*. Threads frozen at the identical lock-acquire across every dump are deadlocked or convoyed; threads whose stacks churn between snapshots while nothing progresses are in [livelock](./lessons/L07-deadlock-livelock-and-starvation.md). Then you read it as the who-holds-what-waits-for-what graph from Rung 7: find the threads *holding* locks, find the threads *waiting* on those same locks, and trace until you hit a cycle.

**One power move.** Diff the dumps. A single dump is a photograph; the diff is a diagnosis. If the same fifty threads sit on the same monitor across three dumps ten seconds apart, you have your convoy — and usually the *one* thread at the head of it, doing slow I/O while holding the lock everyone else wants, which is the deadliest beginner move from Rung 6 caught red-handed.

**Its blind spot.** A dump tells you *where* execution is stuck but not *how it got there* — it has no history. It cannot reconstruct the interleaving that corrupted a data structure ten seconds ago; by the time you dump, the damage is done and the threads have moved on. And it lies about fast-moving bugs: if the system isn't actually stuck, the dump is just an arbitrary instant that rarely lands on the guilty microsecond.

### Mutex, block, and contention profilers

**What it is.** A profiler that samples *waiting* rather than *running* — it attributes time to the lock-acquisitions and channel operations where threads sat blocked. Go's runtime exposes a mutex profile and a block profile you enable by setting a sampling fraction; the JVM and native profilers surface lock contention and monitor-wait time; async profilers can show wall-clock time split into on-CPU versus off-CPU.

**How a staff engineer actually uses it.** This is the instrument for the specific pain of Rung 6: locks cost *serialization* and they cost *the wait*, and Amdahl's law says the serialized fraction caps your speedup. When you add cores and throughput refuses to climb, a CPU profiler shrugs because the CPUs *are* idle — the time is being spent blocked, which only a contention profiler sees. You read it to find the single hottest lock, then ask the Rung 7 questions: can I shrink this critical section, split one coarse lock into fine-grained ones, or shard the data so different threads touch different locks?

**One power move.** Rank locks by *contention* (time waited), not by *frequency* (times taken). A lock acquired a million times but never contended costs nothing; a lock taken twice a second but held across a network call throttles the whole system. The profiler's contention view sorts your work for you and stops you optimizing the wrong lock.

**Its blind spot.** It shows you where contention *is*, not whether the lock should exist at all. It will happily help you make a fundamentally over-locked design 20% less bad while the real answer — immutability and [message passing](./lessons/L08-message-passing-actors-and-csp.md) so there's nothing to lock — never appears in any profile. Enabling full block profiling also perturbs timing, so treat absolute numbers as approximate and trust the *ranking*.

### CPU profiler, flame graph, and event-loop lag monitor

**What it is.** A sampling CPU profiler collapses "what was on-CPU" into a flame graph — wide frames are where time went. For single-threaded async runtimes there's a companion: an event-loop lag monitor that measures how long the loop is delayed past when it *should* have ticked, exposing the exact symptom of Rung 3's run-to-completion-with-no-preemption.

**How a staff engineer actually uses it.** On an event-loop runtime, a stalled loop and a busy loop look identical from the outside — requests pile up either way. The flame graph disambiguates: a wide synchronous frame with no `await` beneath it is the million-iteration loop that "blocks the entire loop for its full duration no matter how many `async` keywords surround it." You pair the flame graph (where the CPU went) with the lag monitor (how badly the loop was starved) to prove a CPU-bound task wandered onto the I/O thread — the classic Rung 10 incoherence of "an event-loop runtime doing heavy CPU work that starves every request."

**One power move.** Watch loop lag as a *live percentile*, not a post-mortem average. p99 loop delay climbing while p50 stays flat is the signature of an occasional heavy task — the one function that, a few times a minute, hijacks the loop long enough to blow every concurrent request's tail latency. That percentile split points straight at the offender that averages hide.

**Its blind spot.** A CPU profiler is nearly blind to *waiting* — the thing a concurrent program does most. Time spent blocked on a lock or parked on I/O barely shows up, so a profiler can report your program as "mostly idle" while it's actually deadlocked. For the wait, you need the contention profiler and the stack dump; the CPU profiler only earns its keep when the problem is genuinely on-CPU.

### Structured logs, correlation IDs, and distributed tracing

**What it is.** Not a concurrency tool by origin, but the *only* instrument that reconstructs **order** across tasks that never share memory. A correlation ID stitches every log line and every span belonging to one logical operation together, so you can replay the true sequence of events across threads, actors, or services — exactly the evidence you need for the Rung 8 truth that race conditions "moved from memory interleavings to message arrival order."

**How a staff engineer actually uses it.** For the broad race conditions the sanitizers can't see. When two messages arriving in the wrong order corrupt an [actor's](./lessons/L08-message-passing-actors-and-csp.md) state, or a [starving](./lessons/L07-deadlock-livelock-and-starvation.md) task never gets its turn, there is no lock to inspect and no stack to dump — there is only the timeline. You reconstruct it from timestamped, correlated logs and read the ordering off the sequence. For fan-out with [deadlines](./lessons/L09-cancellation-timeouts-and-structured-concurrency.md), a span tree shows which of three downstream calls blew the budget and — the cancellation question — whether the abandoned calls actually *stopped* or kept running past the timeout that "was a lie that freed nothing."

**One power move.** Log the *decision points*, not just the entries and exits — log the exact moment a task observes a cancellation token, acquires a lock, or drops a message under [backpressure](./lessons/L08-message-passing-actors-and-csp.md). Those are the invisible events that ordering bugs turn on, and they're the ones no stack dump will ever show you.

**Its blind spot.** Logging changes timing — an I/O write inside a hot path can *move* the very interleaving you're chasing, curing or shifting a heisenbug (the log-line uncertainty principle). And clock skew across machines means "which happened first" from two nodes' timestamps can be an outright lie; without a logical clock you may reconstruct an order that never occurred. Cross-reference with [time, clocks, and timezones](../time-clocks-timezones/_index.md) before trusting any inter-machine ordering.

## Choosing under pressure

- **The system is hung, pinned at 0% CPU.** Stack dump first, and take *three* a few seconds apart. Nobody is running, so nothing to profile — you need the frozen photograph and its diff. Trace the who-waits-for-whom graph to the cycle. This is [deadlock](./lessons/L07-deadlock-livelock-and-starvation.md) until the dumps prove otherwise.
- **The system is hung, pinned at 100% CPU.** Not deadlock — deadlocked threads sleep. This is [livelock](./lessons/L07-deadlock-livelock-and-starvation.md) (threads busy-retrying) or a runaway loop. CPU profiler / flame graph first to see what's spinning; the dump-diff confirms churn-without-progress.
- **Wrong answers under load, correct in tests.** Suspect a [data race](./lessons/L05-shared-state-and-the-race-condition.md). Race detector / ThreadSanitizer first, run under your stress harness so threads actually collide. If the detector is silent, it's a broad race condition with no shared memory — switch to correlated logs and reconstruct the ordering.
- **Latency spikes, cores idle, work queued.** A CPU profiler will mislead you (CPUs *are* idle). Contention profiler first to find the lock everyone waits on; on an event-loop runtime, the lag monitor first to catch the task starving the loop.

## Setup that pays rent

The incident is not the time to add instrumentation — a race that surfaces once a week under peak load gives you no second chance to "add logging and wait." Everything below is configured *before* you need it.

- **Race detector in CI, on your concurrent tests.** A green detector run on every merge is the cheapest insurance in this whole domain. But it only catches interleavings it observes, so invest in tests that create *real* contention — many tasks hammering the shared state — not single-threaded happy paths that the detector sails through learning nothing.
- **A signal handler or endpoint that dumps all stacks on demand.** Wire up, on day one, the ability to make a live production process cough up every thread/goroutine stack without restarting it. During a hang this is the difference between a diagnosis in ninety seconds and a blind restart that destroys the evidence.
- **Correlation IDs threaded through everything.** Generate one at the edge of every request and propagate it down the entire call tree — the same discipline as threading a cancellation context in Rung 9. Retrofitting IDs mid-incident is impossible; the events you needed already happened uncorrelated.
- **Contention and event-loop-lag metrics on a dashboard, always on.** Lock-wait time and p99 loop delay are cheap to sample continuously and are *leading* indicators — they climb before throughput collapses. Watching them turns "why is prod slow?" from an investigation into a glance.
- **A soak/stress harness with a timing knob.** Build the ability to run the system under sustained load with injectable delays and jitter *before* the heisenbug, because reproducing on demand is how you earn the right to trust a fix. Random scheduling and injected latency widen the microsecond window until the rare interleaving becomes routine.

## See also

- [the debugging playbook](./debug.md) — these instruments, applied
- [the concepts ladder](./concepts.md) — the vocabulary every tool here assumes
- [debugging](../debugging/_index.md) — the general discipline these instruments specialize
- [event loop and schedulers](../event-loop-and-schedulers/_index.md) — the runtime the lag monitor watches
- [distributed systems](../distributed-systems/_index.md) — where broad race conditions and clock skew live
