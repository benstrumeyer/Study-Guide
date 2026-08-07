# C# / .NET: Debugging at Staff Level

> How ASP.NET Core / EF Core / async-heavy .NET systems actually fail, the order in which you interrogate them, and when a staff engineer stops root-causing and stabilizes instead.

Junior debugging is a search for *the line*. Staff debugging is a search for *the layer* — and in .NET the layers are stacked in a specific, exploitable way: your C# sits on the async state machine (Rung 3), which sits on the ASP.NET Core pipeline and DI container (Rung 5), which talks through EF Core's query translator (Rung 7-8) to a database, all running on a managed runtime with a generational GC and a thread pool (Rung 9). A symptom at the top is very often a cause three layers down. The skill this guide teaches is *reading a symptom for which layer it lives in* before you touch a single line of code — because the wrong layer is where hours go to die.

Pair this with the [tools guide](./tools.md): that one tells you what each instrument reads; this one tells you which instrument to pick up first, and why *that order* and not another.

---

## How this layer fails

The .NET stack has characteristic failure modes — signatures you learn to recognize on sight. These are not generic bugs; they're the specific pathologies this platform produces.

- **Thread-pool starvation from sync-over-async.** Someone called `.Result` or `.Wait()` on an async method, blocking a pool thread while it waits. Under load, blocked threads accumulate faster than the pool grows them, the request queue backs up, and latency climbs off a cliff for reasons that have *nothing* to do with the slow endpoint — the whole app degrades because a handful of blocking calls are hoarding threads. The tell is high latency with *low* CPU and a growing thread-pool queue (Rung 3).

- **The context-capture deadlock.** The classic: blocking synchronously (`.Result`) on an async call that needs the captured synchronization context to resume — but that context is occupied by the very thread that's blocking. Neither side can proceed. Historically an ASP.NET (framework) and UI killer; ASP.NET Core has no such context, but the pattern still bites in libraries, in older code paths, and anywhere a `SynchronizationContext` is reintroduced.

- **The N+1 query and the cartesian explosion.** EF Core's two signature data-access failures (Rung 8). Lazy loading turns one logical query into one-per-row round trips; conversely, eagerly `Include`-ing several one-to-many relationships in a single query fans the result set into a cartesian product that ships enormous duplicate row sets over the wire. One is too many queries; the other is one monstrous query. Both look like innocent LINQ.

- **Captive dependency / lifetime mismatch.** A scoped (or transient) service injected into a singleton gets *captured* — the singleton holds one instance forever, so per-request state leaks across requests or a not-thread-safe service (like a `DbContext`) is shared concurrently (Rung 5). This is not a compile error and not caught by the container at startup unless you've enabled scope validation. It surfaces as impossible-looking data bleed between users, or as intermittent corruption from a `DbContext` used on two threads at once.

- **Multiple enumeration of a deferred query.** A LINQ chain over `IEnumerable` that's walked twice hits the source twice (Rung 4). Over an in-memory collection it's a silent performance tax; over an `IQueryable` it's two database trips; over a network stream it can throw or return different results the second time. Silent, and invisible in the code because the second enumeration often hides inside a `.Count()` next to a `foreach`.

- **GC pressure from allocation on the hot path.** Not a crash — a stutter. Medium-lived allocations that survive Gen0 and promote to Gen1/Gen2 trigger more expensive collections; your *average* latency looks fine while your *p99* is being sawtoothed by GC pauses (Rung 9). Boxing a value type in a hot loop, LINQ closures in the request path, and string concatenation are the usual donors.

- **Configuration and options precedence surprises.** A value is wrong in one environment because a later configuration provider (environment variable, secret) overrode the file you were reading, or an `IOptionsSnapshot` vs `IOptions` choice means config didn't reload when you expected (Rung 6). The code is correct; the *resolved value* isn't what you think it is.

- **Auth that authenticates but doesn't authorize (or vice versa).** A request presents a valid token and still gets a 403, or worse, a missing policy lets it through (Rung 6). Conflating "who are you" with "what may you do" produces either mysterious denials or silent security holes.

---

## The triage sequence — the first fifteen minutes

Order matters because each step *cuts the space the next step searches*. Do them out of order and you'll deep-dive a layer the symptom already ruled out.

**First: classify the symptom against the vitals.** Before any code, read `dotnet-counters` (or your standing dashboards). This is the single highest-leverage move because it forks the entire investigation. High CPU with flat throughput → compute-bound, go to a CPU trace. Low CPU with climbing latency and a growing thread-pool queue → thread starvation, go hunt blocking calls. Rising managed-heap size with frequent Gen1/Gen2 collections → allocation/GC, go to a gcdump or allocation trace. Nothing moving at all → a hang, go to a dump. You look at vitals first *because they tell you which of the other four investigations to even start* — skipping this is how people spend an hour profiling CPU on a problem that was I/O all along.

**Second: read the layer, not the line.** Ask which stratum the classified symptom lives in. Slow-but-working data endpoints are EF Core until proven otherwise — so before profiling C#, turn on query logging and count the round trips, because an N+1 masquerades perfectly as "slow code." Data bleeding between users is a lifetime/scope question (Rung 5), not a logic bug. Config that's wrong in one environment is a precedence question (Rung 6), not a code change. Naming the layer correctly here saves the most time of any single decision in the whole process.

**Third: reproduce with the correlation trail, or capture the moment.** If it's reproducible, get a failing case and follow one request end-to-end via its correlation/trace ID through the pipeline (Rung 5) to see *which stage* owns the time or the error. If it's a prod-only ghost you can't reproduce, stop trying to catch it live and instead pull the standing telemetry for a *known bad instance* — the witness that was already recording. For a hang specifically, capture a dump immediately, before anything restarts and destroys the evidence.

The through-line: **classify, then localize to a layer, then get either a repro or the recorded moment — in that order.** Each step shrinks the haystack for the next.

---

## Localizing the fault — bisection in a .NET system

Once you know the layer, cut the search space in half repeatedly. The bisection strategies here are specific to how this stack is built:

- **Bisect the middleware pipeline.** The request pipeline (Rung 5) is a linear, ordered chain. When a request is failing, mangled, or slow, you can reason about it as a sequence and cut it in half: does the symptom appear if you short-circuit *before* a given middleware versus after? Because each component decides whether to call `next`, you can bracket the offending stage by moving your observation point up and down the chain. The correlation trace does this for you passively — it shows exactly which stage the request was in when time was spent or the error was thrown.

- **Bisect async by pulling the await point.** For a suspected deadlock or a sync-over-async stall, the fault is at a specific `.Result`/`.Wait()`/`GetAwaiter().GetResult()` boundary. Convert the suspect path fully async (Rung 3) and see if the symptom vanishes; if it does, you've bracketed the offending sync-over-async callsite. A dump's thread stacks bisect this for you spatially — the threads are all parked at the same synchronous wait, naming the boundary directly.

- **Bisect EF Core with `AsNoTracking` and projection.** Is the slow read the *query* or the *materialization/tracking*? Add `AsNoTracking` and project to exactly the columns you need (Rung 8). If it speeds up dramatically, the cost was change-tracking overhead and over-fetching, not the SQL. That single experiment splits "the database is slow" from "EF Core is doing too much work per row."

- **Bisect the query count from the SQL, not the C#.** When an endpoint is slow, the generated SQL log answers "one query or fifty?" in one glance. Fifty → N+1, look upstream at lazy loading and missing `Include`s. One enormous result set → cartesian explosion, split the query. One clean query that's still slow → the problem has left .NET; take it to the [SQL Server](../sql-server/_index.md) execution plan. The SQL log is the fault line between "your ORM usage is wrong" and "your database is wrong."

- **Bisect a leak by time.** Two gcdumps under sustained load, diffed. The type whose instance count grows between them halves the problem instantly — from "something leaks" to "*this type* leaks, rooted *here*."

- **Bisect config by dumping the resolved value.** When a setting is wrong, don't re-read the appsettings file — inspect the *resolved* configuration value and which provider supplied it (Rung 6). Precedence bugs vanish the moment you see that an environment variable, not the file, won.

---

## The hard bugs

The nightmares — the ones that eat days. Here's how a staff engineer corners each.

**The intermittent thread-pool starvation hang.** The app is fine at low load and falls over a cliff under traffic; by the time you attach, it may have recovered. You corner it by *not* chasing the slow endpoint everyone's pointing at — that endpoint is usually the victim, not the cause. Instead you watch the thread-pool queue-length counter under rising load: if it grows while CPU stays low, blocking calls are hoarding threads. Then you capture a dump *at the moment of degradation* and read the thread stacks — a wall of threads parked in synchronous waits over async work is the fingerprint, and it names the offending blocking callsite that everyone overlooked because it wasn't the endpoint that was slow.

**The captive-dependency data-bleed.** User A occasionally sees User B's data, or a `DbContext` throws concurrency errors that make no sense for a per-request object. This one is a nightmare because it's *statistical* — it only manifests when two requests interleave against the captured instance. You corner it not by debugging the data flow but by auditing service lifetimes (Rung 5): find the singleton that holds a scoped or transient dependency. Enabling the container's scope validation makes the framework surface the capture at startup instead of leaving you to infer it from corrupted data. The fix is a lifetime change; the *diagnosis* is recognizing that "impossible" cross-request state means a captured scope, not a logic bug.

**The prod-only performance ghost.** Fast locally, slow in production, and you can't reproduce it. The difference is almost always *data shape or scale* — production has a million-row table where your dev database has fifty, so a query that never needed an index locally now scans. You corner it with the standing telemetry (which is why you instrumented before the incident): the correlation trace of a slow production request shows the stage, the query log shows the SQL, and the execution plan against production-scale data shows the scan. You resist the urge to "fix" things locally where the bug refuses to appear — the bug is telling you it lives in the data, and you follow it there.

**The GC-pause p99 sawtooth.** Averages are fine, users complain of periodic stutters, and every trace you take looks healthy because you keep catching the good moments. You corner it by looking at *percentiles and GC pause time*, not averages (Rung 9) — the pauses are real but rare, so they hide in the mean. An allocation trace finds the hot-path allocations promoting to Gen2; BenchmarkDotNet with the allocation column confirms the fix removes them. The mental shift that cracks it: stop asking "why is it slow on average" and start asking "what happens during the 1% of requests that are slow," which points at collections, not computation.

**The heisenbug that vanishes under observation.** A race that disappears the moment you attach a debugger or add a log line, because the added timing perturbs the interleaving. Common around shared mutable state reached concurrently — often itself a captive-dependency or a static touched from multiple requests. You corner it *without* the perturbing debugger: reason about which state is shared and unsynchronized, add structured logging that records the *ordering* of operations (correlation IDs and timestamps) rather than pausing execution, and reproduce under concurrent load. You make the race *more* likely, not less, by stress-loading the suspected shared path — the opposite of the instinct to slow things down and watch. The broader discipline lives in the sibling [concurrency guide](../concurrency/_index.md).

---

## False trails

Symptoms in this stack that reliably send people at the *wrong* cause:

- **"The slow endpoint is slow C#."** Overwhelmingly it's an N+1 or over-fetch in EF Core, not your code. Profiling the C# hot path here wastes hours making already-fast code marginally faster while fifty database round trips sit unexamined. *Always check the generated SQL and round-trip count before profiling the C#.*

- **"High latency means we need more CPU/servers."** If latency is high with *low* CPU, scaling out won't help — you're thread-starved, and adding servers just distributes the same blocking pattern. The fix is going async, not adding hardware. The counter that saves you is thread-pool queue length.

- **"The exception's stack trace points at where the bug is."** In async code, the stack trace often points at the *await resumption* or the innocent code that observed a faulted task, not where the fault originated. And a `NullReferenceException` names where null was *dereferenced*, not where it was wrongly *produced* — which can be layers away, across a boundary the nullable analyzer couldn't see.

- **"The config file says X, so the value is X."** The *resolved* value is what runs, and a later provider (environment variable, secret, command line) may have overridden the file (Rung 6). Reading the file harder will never reveal this; only inspecting the resolved value and its source will.

- **"It's a memory leak in unmanaged code."** In .NET, climbing memory is almost always managed *retention*, not a true leak — a static collection that grows, an event handler never unsubscribed, a captured closure, or a captive scope. Hunting unmanaged leaks first is a long walk to the wrong place; the gcdump diff points at the real retainer in seconds.

- **"The 403 means authentication failed."** It usually means authentication *succeeded* and *authorization* denied the request by policy (Rung 6). Debugging the token/credentials when the identity was established fine sends you in exactly the wrong direction — the fix is in the policy, not the login.

---

## When to stop debugging

The staff judgment that juniors lack: **root cause is not always the next move.** When customers are impacted and the clock is running, your job is to *stop the bleeding first and diagnose second* — but to stabilize in a way that doesn't destroy the evidence you'll need to actually fix it. This connects to the broader discipline in the sibling [incident response](../incident-response/_index.md) and [debugging](../debugging/_index.md) guides.

**Mitigate or roll back first when:** the impact is ongoing and broad (a thread-starvation hang taking the whole service down, a data-bleed exposing one user's data to another), a recent deploy correlates with the onset (roll back — the diff *is* your suspect list, and a healthy system is the fastest place to investigate from), or the blast radius is still growing. You do not owe anyone a root cause while the building is on fire. A rollback that restores service buys you the calm to diagnose properly, and "I stabilized in four minutes and root-caused in the afternoon" is a better outcome than "I found the bug in four minutes but the outage lasted an hour while I fixed it live."

**Keep root-causing when:** the impact is contained or cosmetic, no mitigation exists that doesn't itself risk more than the bug, or stopping now would let the same failure recur invisibly (an intermittent captive-dependency data-bleed that a restart merely hides will come back — and papering over it can be worse than the visible symptom).

**Preserving evidence while you stabilize — the move that separates staff from senior:** capture *before* you mitigate. Before you restart the hung process, take the dump — a restart destroys the frozen state forever and you'll be waiting for the next 3 a.m. recurrence to get another shot. Before you roll back, snapshot the counters, grab a gcdump if memory was the symptom, and save the correlation traces of the failing requests. The discipline is: *the mitigation and the investigation are two different timelines, and you owe the first to your users and the second to your future self.* A restart that clears a deadlock and captures nothing means the exact same incident, from scratch, next week. A restart preceded by a thirty-second dump capture means you fix it for good this afternoon.

---

## See also

- [Tools](./tools.md) — the instrument panel these investigations reach for
- [Concepts ladder](./concepts.md) — the ten rungs whose failure modes appear here
- [Concurrency](../concurrency/_index.md) — races, shared state, and the heisenbugs of the async world
- [SQL Server](../sql-server/_index.md) — where the EF Core query cliffs bottom out
- [Incident response](../incident-response/_index.md) — the mitigate-first, preserve-evidence discipline in full
- [Debugging](../debugging/_index.md) — the general systematic-debugging method underneath this domain-specific playbook
