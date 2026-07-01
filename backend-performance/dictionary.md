# Backend & Application Performance — Measure First, Optimize the Bottleneck — Dictionary

Every term used across the ten lessons of this guide, defined in plain English and listed roughly alphabetically.

---

**Algorithmic complexity (Big-O)** — how an operation's cost grows with input size; O(n²) means doubling the input quadruples the work, while O(n) doubles it. The highest-leverage optimization because complexity wins compound with data scale, dwarfing any constant-factor improvement.

**Allocation** — creating a new object or buffer in memory at runtime. Not free: the allocator must find space, and every allocated object eventually needs to be reclaimed by the garbage collector, so high allocation rates drive frequent collection.

**Asynchronous / non-blocking I/O** — starting an I/O operation, registering a callback or continuation, and moving on to serve other work while the I/O completes in the background. A thread never sits idle waiting; it is freed immediately to handle something else.

**Average (mean)** — the sum of all latency samples divided by their count. Misleading for latency because a handful of very slow requests are diluted by many fast ones, making the suffering minority statistically invisible.

**Backpressure** — a signal sent upstream (to a producer) to slow down because the consumer cannot keep up. Preferable to accepting work and buffering it without limit, which eventually collapses latency and memory.

**Batching** — collapsing many small operations into one larger operation; for example, fetching all child rows with a single `WHERE id IN (...)` instead of issuing one query per child. Reduces round-trip overhead dramatically.

**Blocking I/O** — an I/O call that holds the calling thread idle until the operation completes. The opposite of non-blocking I/O, and the behavior that async runtimes are designed to avoid.

**Bounded resource** — any finite, expensive-to-create resource — connections, threads, file descriptors — that must be managed through a pool with a hard cap rather than created on demand for every request.

**Bounded vs unbounded queue** — a bounded queue has a maximum size; when full it applies backpressure or sheds load. An unbounded queue accepts everything and silently grows until latency and memory blow up.

**Buffer reuse** — reusing a previously allocated buffer across requests rather than allocating a fresh one each time. On a hot path this cuts allocation churn and the GC pressure it creates.

**Call stack** — the chain of function calls currently active in a thread, from the entry point down to the currently executing function. Profilers capture snapshots of call stacks to find where time is being spent.

**Capacity** — the load a system can sustain while still meeting its SLO. Read off the knee of the latency-vs-load curve; used to drive scaling and provisioning decisions.

**Caching** — storing the result of expensive work so repeated requests can be served cheaply from the stored result. Only appropriate when a slightly-stale answer is acceptable; adds invalidation complexity.

**Checkout/wait time** — the time a request spends waiting to borrow a connection from the pool before any real work begins. Rising wait time with a healthy underlying database is the signature of pool starvation or pool exhaustion.

**CI performance gate** — an automated check in continuous integration that fails a build when a change degrades a tracked performance metric beyond a set threshold. Catches regressions before they reach production.

**Concurrency** — handling many tasks in overlapping time spans, for example one thread juggling many in-flight I/O waits. Distinct from parallelism: concurrency is about structure and interleaving, not simultaneous execution on multiple cores.

**Connection leak** — borrowing a connection from a pool and failing to return it, typically on an error path that skips the return. Leaks accumulate until the pool is exhausted and requests time out.

**Connection pool** — a bounded set of pre-established connections that the application borrows and returns rather than opening and closing a connection per request. Amortizes the expensive setup cost across many requests.

**Connection setup cost** — the price paid to establish a new connection: TCP handshake, TLS negotiation, and authentication. Paid once at pool startup when pooling, but paid per request without it.

**CPU-bound** — a workload where the processor is pinned doing actual computation — encryption, serialization, image processing, math. Fixed by doing less work, using better algorithms, or adding cores; concurrency on the same cores does not help.

**CPU profiler** — a profiler that records where processor cycles are being spent, identifying which functions consume the most CPU time.

**CPU time** — the amount of processor time a request actually consumed doing work, excluding any time the thread was idle waiting on I/O or sleeping. For I/O-bound work, CPU time is far lower than wall-clock time.

**Churn** — the rate at which short-lived objects are allocated and then collected. Healthy in moderation; harmful when high enough to trigger constant garbage collection and inflate tail latency.

**Critical path** — the sequence of dependent work that determines a request's total duration. Optimizing work that is not on the critical path does not reduce the request's overall latency.

**Eager loading** — fetching a parent list and its related data together in one query, typically via a JOIN or a single follow-up `WHERE id IN (...)`, to avoid issuing a separate query per item.

**Error budget** — the allowed amount of SLO breach permitted over a time period, expressed as a small fraction of requests or minutes of downtime. Provides a principled way to balance reliability investment against feature velocity.

**Event loop** — a single thread (or small pool) that dispatches non-blocking I/O completions and runs the associated callbacks or continuations, enabling enormous concurrency on minimal thread count.

**Fan-out** — when one user-facing request triggers multiple parallel backend calls; the parent cannot respond until the slowest child returns, so the tail latency of the whole is dominated by the worst tail among its dependencies.

**Find-fix-remeasure loop** — the core performance discipline: measure to find the current bottleneck, fix it, then remeasure, because the fix reliably moves the bottleneck somewhere new.

**Flame graph** — a profiler visualization where each box represents a function, boxes stack vertically to show the call chain, and horizontal width represents the fraction of time spent. Wide boxes are the hot spots worth investigating.

**Garbage collector (GC)** — the runtime component in managed languages that automatically reclaims memory no longer reachable by the program. A performance actor: collection consumes CPU and can pause the application.

**GC pause / stop-the-world** — a moment when the garbage collector halts the entire program to complete collection work. The pause hits whatever request is in flight at that moment and spikes the tail latency distribution.

**Generational collection** — a GC strategy that exploits the observation that most objects die young. Short-lived objects are collected cheaply and frequently in the young generation; long-lived survivors are promoted to the old generation, which is collected rarely but expensively.

**Handshake** — the initial negotiation to establish a connection — TCP three-way handshake, TLS handshake. Part of the setup cost that connection pooling avoids paying on every request.

**Heap** — the region of memory where dynamically allocated objects live and where the garbage collector operates. Profiling the heap reveals what is being allocated and what is being retained.

**Histogram** — a chart grouping samples into buckets and showing how many fall into each. For latency, a histogram reveals the shape of the distribution: a tight body, a long tail, or multiple humps that an average would never show.

**Hot path / hot spot** — code executed very frequently or consuming a large share of total runtime. The only code worth optimizing; touching cold paths wastes effort that won't move any metric.

**I/O-bound** — a workload where the processor is mostly idle waiting on a database, network call, or disk read. Fixed by overlapping the waits via concurrency or async, by batching to reduce round trips, or by caching to eliminate them.

**Instrumentation** — the metrics, distributed traces, and logs added to a system to make its behavior observable. The foundation for detecting regressions and chasing bottlenecks to their source.

**Instrumenting profiler** — a profiler that records every function entry and exit to build a complete call graph. Precise but heavyweight; the overhead can distort the very timing it is measuring.

**Knee / saturation point** — the load level at which latency stops being roughly flat and begins climbing steeply as the system saturates. Marks the practical capacity boundary against a given SLO.

**Latency** — how long a single request takes from the moment it is sent until the response is received, measured in milliseconds. The time one user experiences waiting; a property of individual requests.

**Latency budget** — a target response time for a request (e.g., 200 ms at p99) allocated across its internal phases so engineering effort is focused on whichever phase is over its share.

**Latency distribution** — the full spread of how long requests take across all measurements, not a single summary number. Often visualized as a histogram with a body centered on typical times and a tail of slow outliers.

**Lazy loading** — fetching related data only when it is first accessed rather than upfront. Convenient but dangerous inside a loop: each access triggers a separate query, silently producing the per-item queries that cause N+1.

**Load shedding** — deliberately rejecting new requests quickly with a clear error when the system is overloaded, rather than accepting them and then failing to serve them in time.

**Load testing** — generating synthetic traffic against a system to observe how latency, throughput, and error rates behave under increasing load, ideally using a traffic shape that mirrors real users.

**Memory leak** — memory that is retained by the program and grows without bound, never becoming reclaimable, until the process exhausts available memory and is killed.

**Memory/heap profiler** — a profiler that records what code allocates memory and what objects are being retained. The primary tool for finding allocation hot spots and tracing leak roots.

**Monotonic clock** — a clock guaranteed to move forward at a steady rate, unaffected by wall-of-day clock adjustments or NTP corrections. Used for measuring durations because it cannot go backward.

**N+1 query problem** — issuing one query to retrieve a list of N items and then one additional query per item to fetch related data, turning a single logical read into N+1 round trips. The most common backend performance bug.

**Noise** — run-to-run variation in measured timings caused by machine scheduling, CPU frequency scaling, cache state, and background processes. The reason a single measurement is untrustworthy and benchmarks require many runs.

**Noise floor** — the level of measurement variation below which a claimed improvement is indistinguishable from random fluctuation and therefore cannot be considered real.

**Observability** — the property of a system that lets engineers understand its internal state from its external outputs — metrics, traces, logs. The prerequisite for detecting and diagnosing performance problems.

**Offloading** — moving CPU-intensive work off the event loop or main request thread to a separate worker thread or process, so the event loop stays free to handle incoming I/O without stalling.

**OOM (out of memory)** — the condition where a process has exhausted available memory. The OS or runtime terminates the process; the eventual outcome of an unchecked memory leak.

**ORM** — object-relational mapper; a library that maps database rows to objects. Often the invisible source of N+1 because accessing a property on an object triggers a hidden query to fetch the related row.

**p50 (median)** — the latency value that half of requests are faster than. Describes the typical experience; what an average user encounters on an ordinary visit.

**p95** — the latency value that 95% of requests are at or under. The beginning of the unlucky tail: one in twenty requests is slower than this.

**p99** — the latency value that 99% of requests are at or under. "p99 is 800 ms" means one request in a hundred takes at least that long; the standard metric for tail latency SLOs.

**Parallelism** — doing multiple units of work literally simultaneously on multiple cores or processors. The lever for reducing wall-clock time on CPU-bound work; distinct from concurrency, which is about interleaving, not simultaneity.

**Performance regression** — a degradation in a performance metric introduced by a code or configuration change. Ideally caught by automated CI gates rather than discovered by users complaining.

**Percentile** — a value below which a given fraction of samples fall. The honest way to summarize a latency distribution because it preserves information about the tail that averaging discards.

**Phase attribution** — instrumenting a request's major stages — authentication, database queries, computation, serialization — and recording each stage's duration so you can see which phase consumes what fraction of the total.

**Pool exhaustion** — the failure mode where every connection in the pool is currently checked out and none is returned before new requests time out, causing a cascade of failures under load.

**Pool sizing** — the decision of how many connections or workers a pool holds. Too small and requests queue waiting for a free slot; too large and the downstream resource (the database, for instance) is overwhelmed.

**Premature optimization** — spending effort optimizing code before measuring, or optimizing code that profiling has not confirmed is a hot bottleneck. Classic waste: effort applied where it has no measurable effect.

**Profiler** — a tool that observes a running program to report where it spends time or memory, replacing guesswork with evidence. The foundation of the measure-first discipline.

**Promotion** — when an object in the young generation survives enough collection cycles and is moved to the old generation, where it becomes more expensive to collect.

**Queueing** — work waiting in line for a busy resource. Latency that looks like the resource is slow but is actually time spent waiting for a free slot; queueing latency grows steeply near saturation.

**Query count** — the number of database queries issued during a single request's lifecycle. The metric that exposes N+1: if count scales with the number of items in the result set rather than staying constant, N+1 is present.

**Retained memory** — memory that is still referenced by at least one live object and therefore cannot be reclaimed by the garbage collector. Growing retained memory is the signature of a leak.

**Round trip** — one full request-and-response exchange with a remote resource such as a database or cache. Individually fast in isolation, but expensive in bulk because each trip pays per-trip network and processing latency.

**Sampling profiler** — a profiler that periodically snapshots the call stack rather than recording every call. Low overhead and suitable for use in production; results are statistical rather than exact.

**Self-time vs total-time** — self-time is time a function spends in its own code; total-time includes all the time spent in functions it calls. Flame graph width represents total-time; drilling in on self-time pinpoints the actual work.

**Set-based vs row-by-row** — performing an operation over an entire set in one database or bulk call versus iterating and calling one per row. Row-by-row is the family that N+1 belongs to; set-based collapses it.

**SLI (service-level indicator)** — the specific measured metric an SLO is defined against, such as observed p99 latency or error rate. The SLI is what the monitoring system actually measures.

**SLO (service-level objective)** — an explicit, agreed performance target such as "p99 latency under 200 ms for 99.9% of requests over a rolling week." Turns performance from a vibe into a contract you can objectively pass or fail.

**Streaming vs materializing** — processing a large dataset as a flowing sequence (streaming) versus loading the entire result into memory at once (materializing). Streaming avoids the large allocation spike that materializing creates.

**Tail latency** — the slow end of the latency distribution, p95 and beyond; the requests users actually remember and complain about. Because tail latency is the worst experience, it is the right target for SLOs.

**Thread pool** — a bounded set of reusable worker threads, amortizing thread-creation cost across many tasks. The same bounded-resource pattern as a connection pool applied to threads.

**Thread-per-request** — a concurrency model that dedicates one OS thread to each concurrent request for the duration of the request. Simple to reason about but consumes one thread and its memory stack per in-flight request.

**Throughput** — how many requests or operations a system completes per unit of time, measured in requests per second or similar. A property of the whole system under load, not of any single request.

**Traffic shape** — the realistic mix of endpoint types, concurrency levels, and bursty arrival patterns that real users produce. A faithful load test reproduces this shape rather than hammering a single endpoint uniformly.

**Vertical vs horizontal scaling** — adding more power to a single machine (vertical: bigger CPU, more RAM) versus adding more machines to share the load (horizontal). Both push capacity past the knee; horizontal is generally more elastic.

**Wall-clock time** — the elapsed real-world time a request takes as measured by a clock on the wall, including time the thread spent waiting on I/O, locks, or scheduling. What the user actually experiences.

**Warmup** — running a piece of code several times before recording measurements so that startup costs, JIT compilation, and cold caches do not inflate the numbers for the first runs.

**WHERE IN** — a SQL predicate that matches a column against a provided list of values in a single query, enabling batched row retrieval rather than one query per value.

**Work reduction** — doing fewer operations per request: removing redundant computation, computing something once and reusing the result, or deferring work that is not needed for the current request.

**Worker pool** — a bounded set of workers that consume tasks from a queue, positioned between the pure event-loop model and the thread-per-request model. CPU-heavy tasks are offloaded here so the event loop is not blocked.

**Young/old generation** — age-based memory regions in a generational garbage collector. The young generation holds recently allocated, typically short-lived objects and is collected cheaply and often; the old generation holds long-lived survivors and is collected infrequently but at higher cost.
