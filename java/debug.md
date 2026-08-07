# Java & the JVM: Debugging at Staff Level

> Debugging Java is a game of layers — most of the hardest bugs aren't in your code at all, but in the runtime beneath it, and winning means knowing *which layer* to interrogate before you touch anything.

A junior engineer debugging a Java problem opens the file where the exception was thrown. A staff engineer first asks *which layer is even failing* — the language, the memory model, the collector, the JIT, the class loader, the thread scheduler — because in a mature JVM system the stack trace is very often pointing at the *victim*, not the *culprit*. This playbook is about that discipline: reading the failure's shape before its contents, cutting the search space in half at every step, and knowing the specific nightmare bugs this platform is famous for so you recognize them by silhouette. It assumes you know the instruments from [tools.md](./tools.md); here we're about *judgment*, not tooling.

---

## How this layer fails

The JVM's failure modes are distinctive enough that experienced engineers recognize most of them by symptom alone. Learn this taxonomy and half your debugging is pattern-matching:

- **Memory-model failures (invisible visibility bugs).** A thread writes a value; another thread never sees it, or sees a half-constructed object. Nothing throws. The program is simply, occasionally, *wrong* — a stale flag that never flips, a counter that loses increments, an object published before its constructor finished. These are the deepest bugs in the language because the code *looks* correct and passes every test on your machine; the JMM permits the compiler and CPU to reorder and cache in ways that only bite under real contention on real hardware. (Grounded in [L08](./lessons/L08-the-java-memory-model-and-correct-concurrency.md).)

- **Liveness failures (deadlock, livelock, starvation).** Threads stop making progress. Deadlock is the clean version — a cycle of locks the JVM will actually name for you in a thread dump. Livelock (threads busily retrying and undoing each other) and starvation (one thread perpetually losing the race for a resource) are nastier because the process *looks* alive — CPU may even be high — while achieving nothing.

- **Retention failures (leaks in a garbage-collected language).** "Java can't leak, it has a GC" is the most expensive misconception on the platform. It leaks constantly — not by forgetting to free, but by *forgetting to forget*: a static collection that only grows, a listener never unregistered, a `ThreadLocal` on a pooled thread that outlives its request, a cache with no eviction. The GC dutifully keeps every reachable object alive; the bug is that you made garbage reachable.

- **Collector-induced latency (the stop-the-world tax).** The application is correct and even fast on average, but every so often the collector pauses every thread and your p99 spikes into the seconds. This is not a bug in your code at all — it's the runtime doing its job at an inconvenient time — which is exactly why it fools people into rewriting perfectly good application logic.

- **Warmup and JIT cliffs.** Java code is slow until the JIT compiles the hot paths, then fast — so the first thousand requests after a deploy behave differently from the millionth. Benchmarks that ignore this lie; production incidents right after a restart often aren't bugs, just cold code. Occasionally the JIT *deoptimizes* a hot method back to the interpreter (a type assumption was violated) and throughput falls off a cliff mid-run.

- **Class-loading and dependency failures.** `NoSuchMethodError`, `ClassNotFoundException`, `LinkageError`, and the dreaded two-versions-of-the-same-library-on-the-classpath. These are *build/packaging* bugs wearing runtime clothing: the code compiled against one version and is running against another. The exception fires far from the cause.

- **Exception-discipline failures.** Swallowed exceptions (`catch (Exception e) {}`), exceptions logged three times as they bubble, or a `finally` block that throws and eats the original. The bug isn't the failure — it's that the *evidence of the failure was destroyed* on the way out.

- **Boundary and contract failures.** A broken `equals`/`hashCode` pair so objects vanish inside a `HashMap`; a `Comparator` that isn't a total order so sorts throw or corrupt; mutable objects used as map keys; autoboxing turning `==` into an identity comparison that's true for small integers and false for large ones. Silent, data-dependent, and maddening.

---

## The triage sequence — the first fifteen minutes

Order matters because each step either *localizes the layer* or rules one out, and doing them out of order wastes the most precious commodity in an incident: the state of the live process before it's restarted.

1. **Read the failure's *shape* before its *text*.** Is it a hang (no progress), a crash (`OutOfMemoryError`, `StackOverflowError`, a killed process), a *wrongness* (bad output, no exception), or a *slowness* (correct but late)? Each points at a different layer, and the shape is visible in seconds. A hang is a liveness/pool problem; a crash is memory or recursion; wrongness with no exception is very often the memory model or a broken contract; slowness is the collector or a hot path. You have now cut the entire problem space into quarters before reading a single line.

2. **Preserve the evidence *before* you fix or restart.** If the process is still alive and misbehaving, capture the perishable artifacts *now* — a thread dump (three, seconds apart), and a heap dump if memory is involved. The instant you restart, the crime scene is gone forever. Staff engineers have a reflex here that juniors lack: *the live broken process is the most valuable thing in the room, and it is about to be destroyed.*

3. **Read the whole stack trace — including "Caused by" — bottom to top, then top to bottom.** The *last* "Caused by" is usually the root; the top frame is where it surfaced. The gap between them is the story. And an `OutOfMemoryError`'s stack trace is a *liar* — it blames whichever allocation happened to be the straw, not the code that filled the heap. Never chase the frame in an OOM stack; go to the heap dump instead.

4. **Check what changed.** Nine incidents in ten correlate with a deploy, a config change, a traffic shift, or a dependency bump. Before descending into JVM internals, ask "what's different since it worked?" — a flag that ergonomics resolved differently on new hardware, a library version bump, a heap size change. This one question resolves more production incidents than any profiler.

5. **Only now, descend into the layer the shape pointed at.** Hang → thread dump analysis. Crash → heap dump or recursion trace. Wrongness → reasoning about the memory model / contracts. Slowness → GC log correlation, then a flame graph. You entered the layer deliberately, with evidence already in hand.

The through-line: **the first fifteen minutes are about *localization and preservation*, not fixing.** Every minute spent narrowing the layer saves an hour spent debugging the wrong one, and every artifact captured before the restart is one you won't wish you had later.

---

## Localizing the fault — cutting the search space in half

Java gives you unusually sharp bisection tools. The art is choosing the axis to cut along.

- **Bisect across the layer boundary first.** The highest-value cut is "is this my code or the runtime?" A CPU flame graph splits it instantly: if the widest plateaus are in JDK/GC/framework frames, it's a runtime or usage-pattern problem; if they're in your packages, it's your logic. One glance halves the entire investigation.

- **Bisect the timeline with GC-pause correlation.** For any latency problem, overlay GC pause timestamps on the latency spikes. They either line up (collector's fault — now bisect *allocation* with an allocation flame graph) or they don't (application stall — go find the intermittent block). This single overlay divides all latency bugs into two disjoint worlds.

- **Bisect the heap by retention, not by size.** In a leak, MAT's dominator tree *is* a bisection engine: start at the largest retained object and walk *up* the retention chain, at each step asking "who keeps *this* alive?" You converge on the one bad reference in a handful of hops instead of reading the whole object graph.

- **Bisect dependencies with the dependency tree.** For a `NoSuchMethodError` or `LinkageError`, the build tool's dependency-tree view shows every version of every library and how it got pulled in. The bug is almost always two versions converging; the tree shows you which transitive dependency dragged in the wrong one. This is a build-time bisection for a run-time symptom.

- **Bisect concurrency by *shrinking the concurrent surface*.** You can't step through a race, but you *can* cut the search space: force the suspect code single-threaded and see if the bug vanishes (confirms it's a concurrency bug, not a logic bug), then reintroduce contention on one shared field at a time. The goal is to isolate the *one* unsynchronized access, because in the JMM there is almost always exactly one missing happens-before edge.

- **Bisect history with `git bisect` against a reproducing test.** When "it worked last month," a bisecting run over commits — driven by a test that reliably reproduces the failure — finds the exact commit that introduced it, even when you have no theory at all. The precondition is a *reliable* reproducer, which is precisely what the hard bugs below deny you.

---

## The hard bugs — and how a staff engineer corners each

These are the ones that eat weeks. Each has a signature and a counter-strategy.

**1. The data race / visibility heisenbug.** Symptom: intermittent wrong values, works in the debugger, works under light load, fails in production under contention. The heisenbug property is *causal*: observing it (a breakpoint, a log line, single-threading) adds synchronization that hides it. **How to corner it:** abandon the debugger entirely — it changes timing and will lie to you. Instead, *reason from the memory model*: find every field shared across threads and ask, for each, "what establishes happens-before between the write and the read?" The bug is the shared field with no answer. You don't reproduce your way to this fix; you *reason* your way to it, then prove the fix sound in happens-before terms. This is the one class of bug where staff engineers deliberately close the debugger and open the [JMM](./lessons/L08-the-java-memory-model-and-correct-concurrency.md).

**2. The slow leak that only kills prod after hours.** Symptom: heap creeps up over hours or days until `OutOfMemoryError`; never reproduces in a short test. **How to corner it:** don't wait for the crash. Take *two* heap dumps hours apart and *diff* them — the object counts that grew are the leak, and the difference cancels out all the legitimately-retained baseline that would otherwise drown the signal. Then walk the dominator tree of the *growing* class up to its retaining root. The usual culprits announce themselves: an ever-growing static collection, a `ThreadLocal` on pooled threads, an unbounded cache, a listener list nobody unregisters.

**3. The GC-pause latency tail.** Symptom: averages are fine, p99/p999 is terrible, and it comes in bursts. **How to corner it:** first *prove it's GC* with pause-timestamp correlation (don't assume — half the time the tail is a lock or a pool, not the collector). Once proven, the fix is almost always to *reduce allocation rate* rather than to fiddle with collector flags — find where garbage is born with an allocation flame graph and stop making it. Collector tuning is the last resort, not the first, because reducing the garbage helps every collector.

**4. The prod-only / environment-dependent bug.** Symptom: flawless in staging, broken in production, same code. **How to corner it:** the code is identical, so the *environment* differs — and the JVM will tell you exactly how. Pull the *effective* VM flags from both live processes and diff them; ergonomic defaults (heap size, collector choice, thread-pool sizing) are chosen from the machine's cores and memory, so a bigger prod box quietly runs a different configuration. The bug lives in that diff far more often than in the code.

**5. The classpath phantom (`NoSuchMethodError` at runtime on code that compiled).** Symptom: it compiled fine, and then at runtime a method that clearly exists "doesn't." **How to corner it:** this is definitionally a version skew — compiled against version A, running against version B. Don't read the calling code; read the *dependency tree* and find the two converging versions of the library. The method exists in the version you compiled against and not in the one that won the classpath. The fix is in the build, never in the source.

---

## False trails — symptoms that reliably point at the wrong cause

Every domain has symptoms that seduce you toward the wrong culprit. In Java these are so consistent they're almost diagnostic in reverse:

- **The `OutOfMemoryError` stack trace.** It names the allocation that *finally* failed — often something tiny and innocent — not the code retaining the heap. Engineers spend hours "optimizing" the frame in the trace while the actual leak sits untouched in a static map. The OOM stack is noise; the heap dump is signal.

- **"The GC is the problem, let's change collectors."** Pause complaints send people straight to collector flags, when the real driver is usually the *allocation rate* their code produces. Swapping collectors reshuffles the symptom; cutting garbage cures it. Prove causation before touching a single GC knob.

- **The right-after-deploy slowdown.** The first burst of traffic after a restart is slow because the JIT hasn't warmed up — not because the deploy introduced a regression. People roll back good deploys chasing a "performance bug" that was just cold code reaching steady state a minute later. Check whether it *stays* slow before believing it.

- **The exception in the logs that isn't the one that matters.** A swallowed root-cause exception plus a noisy secondary one (a `NullPointerException` downstream of the real failure) leads everyone to debug the symptom. When the trace makes no sense, suspect that the real exception was caught and eaten upstream, and go hunting for the empty `catch` block.

- **"It's slow, must be the database / the network."** The reflexive blame for latency is always I/O — but a flame graph frequently shows the time going to allocation, serialization, a pathological `equals`/`hashCode`, or lock contention entirely inside the JVM. Measure before you blame the thing across the wire.

- **The debugger that "fixes" the concurrency bug.** Attach a debugger to a race and it often vanishes, tempting you to conclude the code is fine or the bug is elsewhere. It's not fixed — you've added synchronization that hides it. A bug that disappears under observation is *confirming* it's a race, not denying it.

---

## When to stop debugging — stabilize first, root-cause later

The hardest judgment in this domain is knowing when to *stop* understanding and start *stabilizing*. Root-causing is a luxury; a burning production system is an emergency, and the two have different jobs.

**Stop root-causing and mitigate when:** users are actively harmed and a known-safe lever exists. If a bad deploy correlates with the incident, *roll back first and diagnose the artifact afterward* — the rollback restores service in minutes; the root cause can wait for daylight. If a JVM is thrashing the collector toward OOM, a *rolling restart* buys hours to investigate a leak that would otherwise take the site down now. Mitigation is not defeat; it is refusing to hold users hostage to your curiosity.

**The discipline that separates staff from senior:** *preserve the evidence while you stabilize.* The failure mode is restarting the process to stop the bleeding and destroying the only copy of the bug in the same motion. So before the rollback or restart, spend the sixty seconds to capture the perishable artifacts — a heap dump from the leaking JVM, three thread dumps from the hung one, the tail of the JFR recording — *then* restart. Now you have both: users are safe *and* the crime scene is on disk for the post-incident investigation. The engineers who do this resolve the *next* occurrence in an hour instead of rediscovering everything from scratch.

**And know when the root cause isn't worth it.** Not every bug earns a full investigation. A crash that happens once a quarter, is fully mitigated by a restart, and would cost a week to root-cause may rationally be left as a monitored known-issue rather than a hunt. Staff judgment includes deciding that *this* bug is cheaper to survive than to solve — and being honest, in writing, that you made that trade.

---

## See also

- [tools.md](./tools.md) — the instruments this playbook wields.
- [concepts.md](./concepts.md) — the concepts ladder these failures map onto.
- [L08: The Java Memory Model and correct concurrency](./lessons/L08-the-java-memory-model-and-correct-concurrency.md) and [L09: The JVM — runtime, memory, and garbage collection](./lessons/L09-the-jvm-runtime-memory-and-garbage-collection.md) — the two lessons behind the hardest bugs here.
- [../debugging/_index.md](../debugging/_index.md) — the cross-language discipline of systematic debugging.
- [../garbage-collection/_index.md](../garbage-collection/_index.md) and [../concurrency/_index.md](../concurrency/_index.md) — deeper on the collector and on concurrency failures generally.
