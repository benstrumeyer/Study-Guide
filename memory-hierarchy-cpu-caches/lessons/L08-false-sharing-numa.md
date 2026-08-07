# False Sharing, Coherence, and NUMA
> When multiple cores touch the same cache line, the hardware quietly serializes them — and "parallel" code can run slower than the single-threaded version.

**Tier:** 8/10 - Many Cores, One Memory | **Lesson handle:** `false-sharing-numa`

Everything so far assumed one core talking to one cache hierarchy. Real machines have many cores, each with private L1/L2, all pretending to see a single coherent memory. Keeping up that pretense costs something, and the cost is invisible in your source code: two threads that never touch the same *variable* can still fight over the same *cache line*. This lesson is about that machinery — coherence, false sharing, contended atomics — and its bigger sibling at the socket level, NUMA.

## Intuition

Picture a shared office with one master copy of every document in a central archive, but each employee keeps photocopies of the pages they're working on at their own desk. House rule: everyone must always act as if they're reading the latest version.

Reading is easy — many people can hold photocopies of the same page at once. But the moment anyone wants to *write* on a page, the rule kicks in: every other copy of that page in the building must be shredded first. The writer walks the floor, confiscates all copies, makes the edit, and now holds the only valid version. The next person who wants that page has to walk over to the writer's desk to get a fresh copy.

Now the pathological case. Alice edits the top half of a page all day; Bob edits the bottom half. They never touch each other's text. But the unit of photocopying is the *page*, not the paragraph — so every edit Alice makes forces Bob's copy to be shredded, and every edit Bob makes shreds Alice's. Two people doing completely independent work spend their whole day walking pages back and forth across the office.

That page is a cache line. The walking is coherence traffic. Alice and Bob's non-conflict that behaves like a conflict is **false sharing**. And NUMA is the same story one floor up: the archive itself is split across two buildings, and fetching pages from the *other* building takes noticeably longer than from your own.

## What's actually happening

### The coherence problem

Each core has private caches (L1, usually L2), holding copies of memory that other cores may also have copied. If core 0 writes to address X while core 1 holds a stale copy of X, the machine would break the single-memory illusion that all mainstream software depends on. So the hardware runs a **cache coherence protocol**: a distributed agreement, enforced per cache line, that keeps every copy consistent.

The classic textbook protocol is **MESI**, named for the four states a cache line can be in within a given core's cache:

- **M — Modified.** This cache holds the only copy, and it's dirty (newer than DRAM). This core may read and write freely.
- **E — Exclusive.** This cache holds the only copy, and it's clean (matches DRAM). Reads are free; a write silently upgrades the line to Modified — no bus traffic needed.
- **S — Shared.** One of possibly many clean copies. Reads are free; a write requires first *invalidating* every other copy.
- **I — Invalid.** The line is not usable. Any access is a miss.

Real processors run extended variants — Intel's MESIF adds a Forward state that designates one sharer to answer requests; AMD's MOESI adds an Owned state that lets a dirty line be shared without writing it back first — but MESI is the right mental model, and it's the one Drepper uses in *What Every Programmer Should Know About Memory*.

```mermaid
stateDiagram-v2
    [*] --> I
    I --> E: this core reads,\nno other copies exist
    I --> S: this core reads,\nother copies exist
    I --> M: this core writes\n(invalidate others first)
    E --> M: this core writes\n(silent, no traffic)
    E --> S: another core reads
    S --> M: this core writes\n(broadcast invalidate)
    S --> I: another core writes
    M --> S: another core reads\n(supply the data)
    M --> I: another core writes
```

**The takeaway: writes are the expensive transitions — every write to a Shared line must first invalidate all other copies, and every write by *another* core kicks your copy to Invalid.**

Two consequences matter for performance:

1. **Reads scale, writes don't.** Any number of cores can hold a line in Shared and read it forever at L1 speed. The moment one core writes, everyone else's copy dies, and their next read is a miss that must be serviced from the writer's cache.
2. **The unit of coherence is the cache line, not the variable.** The protocol tracks 64-byte lines (on mainstream x86; Apple Silicon uses 128-byte lines). It has no idea which bytes inside the line you actually touched.

### Cache-line ping-pong

Take a shared counter that every thread increments. Each increment needs the line in Modified state, so the line migrates: core 0 grabs it in M, core 1's copy invalidates; core 1 increments, grabs it in M, core 0 invalidates; and so on. The line bounces between private caches — **ping-pong** — and every bounce is a cache-to-cache transfer costing on the order of an L3-ish round trip or worse, instead of the couple-of-cycles L1 hit a private counter would get. The counter's arithmetic is nearly free; the *ownership handoff* is the entire cost. This is **true sharing**: the threads genuinely use the same data, and the cost is the honest price of that design.

### False sharing: paying the price without sharing anything

Now the trap. Suppose each thread gets its *own* counter, and you store them in an array:

```c
long counters[NUM_THREADS];   // thread i increments counters[i]
```

Eight `long`s fit in one 64-byte line. Thread 0 writing `counters[0]` invalidates the line in every core that holds `counters[1..7]` — even though no thread ever reads another thread's counter. The line ping-pongs exactly as if there were one shared counter. From the source code's point of view there is no sharing at all; from the coherence protocol's point of view there is nothing *but* sharing. That's **false sharing**, and it is the canonical way a "perfectly parallel" loop ends up slower than the sequential version: you multiplied the arithmetic across N cores but funneled all of it through one bouncing cache line.

```mermaid
sequenceDiagram
    participant C0 as Core 0 (owns counters[0])
    participant LLC as Coherence fabric / L3
    participant C1 as Core 1 (owns counters[1])
    C0->>LLC: write counters[0] — request line Exclusive
    LLC->>C1: invalidate your copy
    C1-->>LLC: ack (copy now Invalid)
    LLC-->>C0: line granted, state M
    C1->>LLC: write counters[1] — request line Exclusive
    LLC->>C0: invalidate your copy (was M — flush data)
    C0-->>LLC: data + ack
    LLC-->>C1: line granted, state M
    Note over C0,C1: repeat every iteration — the line never rests
```

**The takeaway: two cores writing different variables in the same 64-byte line generate the full invalidate-and-transfer cycle on every write, exactly as if they were fighting over one variable.**

The fix is mechanical: make sure data written by different threads lives on different cache lines. **Pad and align** each thread's slot to the line size:

```c
struct alignas(64) PaddedCounter {   // C++
    long value;
    // struct is padded to 64 bytes by alignas
};
PaddedCounter counters[NUM_THREADS];
```

C++17 standardizes the constant for this: `std::hardware_destructive_interference_size` — the minimum spacing to *avoid* false sharing (and its companion `hardware_constructive_interference_size`, the maximum span that likely *shares* a line, for when you want two fields to travel together). Java has `@Contended` (JDK internal annotation, enabled via `-XX:-RestrictContended`); most languages just do it with manual padding. The cost is memory: 8 useful bytes ballooning to 64 is a 8x space hit, which is why you pad *hot, per-thread, written* data — not everything.

The deeper fix is architectural: **don't share mutable state at cache-line granularity in hot paths at all.** Give each thread a fully private accumulator (local variable, thread-local storage, or a padded per-thread slab) and combine results once at the end. One merge at the end costs a handful of transfers; per-iteration coherence costs one per write.

> **Common misconception:** "False sharing only matters if the threads write *often* to variables that are *near* each other — my struct fields are mostly read, so I'm fine." Half right, and the half matters. Read-only sharing is genuinely free: any number of cores hold the line in Shared state indefinitely. False sharing requires at least one frequent *writer*. But that's exactly why the classic victim is a mostly-read struct with one hot mutable field in it — a config object with an embedded stats counter, a read-mostly node with a reference count. The single writer invalidates the line for *every reader* of the read-only fields on every update. The fix there is **hot/cold splitting**: move the mutable field out to its own line, and the read-only data becomes shareable again.

### Contended atomics: sharing you can't pad away

Atomic operations (`fetch_add`, compare-and-swap, `LOCK`-prefixed instructions on x86) don't repeal coherence — they *lean* on it. An atomic increment needs the line in Modified state just like an ordinary write, plus it holds the line long enough to guarantee the read-modify-write is indivisible. Under contention, N threads hammering one atomic counter serialize on ownership of that one line: throughput is bounded by the line-transfer latency regardless of core count, and adding cores typically makes it *worse*, because more parties fight for the next ownership grant.

The important calibration:

- An **uncontended** atomic is cheap — roughly the cost of the same operation plus a modest ordering penalty, with the line staying resident in your L1.
- A **contended** atomic is a ping-pong generator by construction, and no amount of padding helps — the sharing is true, not false.

The remedies are the same family as before: shard the state (per-thread counters merged on read — the design behind `LongAdder` in Java and per-CPU counters in the Linux kernel), batch updates locally and publish rarely, or restructure so only one thread writes. A mental rule that carries a lot of weight: **a lock-free algorithm is not a contention-free algorithm.** CAS loops on a hot word can behave worse than a lock, because every failed CAS still paid for exclusive ownership of the line.

### NUMA: the coherence story at building scale

Scale up from cores on one chip to multiple sockets (or chiplet clusters within one package, like AMD's multi-CCD parts), and memory itself splits. Each socket has its own memory controller with DRAM attached directly to it; sockets reach each other's DRAM over an interconnect (Intel UPI, AMD Infinity Fabric). The whole thing is still cache-coherent and still one address space — but now access latency depends on *where* the physical page lives relative to the core touching it. That's **NUMA: Non-Uniform Memory Access**. Local DRAM access is meaningfully faster than remote; the exact ratio varies by platform (the OS reports its estimate — `numactl --hardware` shows the distance matrix), but "remote costs noticeably more, and the interconnect can saturate under heavy cross-traffic" is the portable truth. Bandwidth is the sneakier half: a thread pinned on socket 0 streaming from socket 1's DRAM competes for interconnect capacity with all other cross-socket traffic, so memory-bandwidth-bound workloads can degrade badly even when latency looks tolerable.

The question that decides everything: **which socket's DRAM does a given page land in?** On Linux the default policy is **first-touch**: physical memory is assigned to the NUMA node of the CPU that first *writes* to (faults in) the page — not the thread that called `malloc`. `malloc` typically just reserves address space; the physical page materializes on first access.

This produces the classic NUMA bug: the main thread `malloc`s a giant array and *initializes it* (first touch!) on socket 0, then spawns worker threads across both sockets. Every page now lives in socket 0's DRAM. Socket 1's workers do 100% remote accesses, and socket 0's memory controller and the interconnect become the bottleneck for the entire machine. The fix is to **initialize in parallel with the same partitioning the workers will use** — let each worker first-touch its own slice — or to use explicit placement (`numactl --interleave=all` for uniformly-shared data, `libnuma`'s `numa_alloc_onnode`, or `mbind`). And placement only helps if threads *stay put*: pin threads (or let the OS scheduler's NUMA-affinity heuristics work) so a thread doesn't migrate away from the memory it faulted in.

```mermaid
flowchart TD
    A[Parallel code slower than expected?] --> B{Writes from multiple\nthreads to nearby data?}
    B -- yes --> C{Same variable\nor just same line?}
    C -- same variable --> D[True sharing / contended atomic:\nshard per-thread, batch, merge at end]
    C -- same line, different vars --> E[False sharing:\npad + align to line size,\nor hot/cold split]
    B -- no --> F{Multi-socket box, data\ninitialized by one thread?}
    F -- yes --> G[NUMA first-touch bug:\nparallel init matching worker partition,\nor numactl / libnuma placement + pinning]
    F -- no --> H[Not this lesson's problem:\nprofile for capacity misses,\nbandwidth, or algorithm]
```

**The takeaway: diagnose by asking who writes, to which line, from which socket — the three failure modes (true sharing, false sharing, NUMA misplacement) have different fixes and are easy to conflate.**

One more cross-connection: everything in this lesson compounds with lesson 3's line economics. False sharing is the *evil twin* of spatial locality — packing data densely into lines is exactly right for single-threaded code and exactly wrong for multi-writer data. The design skill is knowing which regime each piece of data lives in.

## The workflow (copy this)

When a parallel workload scales badly (or anti-scales), run this sequence:

1. **Confirm it's a scaling problem, not a work problem.** Run at 1 thread, 2, 4, N. If per-thread throughput collapses as threads increase while total work is constant, suspect coherence or NUMA. If it's slow even at 1 thread, go back to lessons 3–5.
2. **Audit the writes.** List every memory location written inside the parallel hot loop. For each: which threads write it? Shared counters, flags, "results" arrays indexed by thread ID, and stats fields embedded in shared structs are the usual suspects.
3. **Map writes to cache lines.** For any two locations written by different threads, check whether they can land within 64 bytes of each other (same struct, adjacent array elements, adjacent heap allocations). Don't trust field order in the source — check `offsetof` / actual layout.
4. **Measure, don't guess.** On Linux, `perf c2c record` / `perf c2c report` is purpose-built for this: it samples loads/stores and reports cache lines with high **HITM** counts (loads served from another core's Modified line — the smoking gun of line ping-pong), with the offsets *within* the line, which distinguishes true from false sharing at a glance. Cross-check with plain `perf stat` looking for machine-clears or high inter-core traffic on your platform's events. (Intel VTune's "Memory Access" analysis and its contention views do the same job on that stack.)
5. **Apply the matching fix** (from the flowchart above): padding/alignment for false sharing; per-thread sharding + merge for true sharing and hot atomics; hot/cold split for a mutable field polluting read-mostly data.
6. **For multi-socket machines, add the NUMA pass.** `numactl --hardware` to see the topology; `numastat` (and per-process `numastat -p <pid>`) to see local vs. remote allocation counts. If remote numbers dominate: fix first-touch (parallel initialization), pin threads (`taskset`, `pthread_setaffinity_np`, or your runtime's affinity API), or set an explicit policy (`numactl --interleave`, `--membind`, `--cpunodebind`). As a quick differential experiment, run the whole program under `numactl --cpunodebind=0 --membind=0`: if it gets *faster* on fewer cores, NUMA placement was your problem.
7. **Re-measure at the same thread counts.** The success criterion is restored scaling, not just a faster wall-clock at max threads.

## Produce the artifact

**Build a false-sharing demonstrator and its fix, with measurements.**

Write one small C or C++ program (or Rust — the mechanics are identical):

1. **Version A — false sharing:** N threads (use the number of physical cores you have), each incrementing its own slot in `long counters[N]` in a tight loop for a fixed iteration count. No locks, no atomics needed — each thread owns its slot.
2. **Version B — padded:** identical, but each counter is in a struct aligned and padded to 64 bytes (`alignas(64)` in C++, `#[repr(align(64))]` in Rust).
3. **Version C — local accumulator:** each thread increments a plain local variable and writes it to the shared array once at the end.
4. Time all three at 1, 2, 4, … N threads (same *total* increment count across configurations, so ideal scaling means flat wall-clock). Record the numbers in a small table in a `RESULTS.md` alongside the code, with your CPU model and core count noted.
5. Answer in writing beneath the table: (a) how large was the A-vs-B gap at max threads on *your* machine; (b) did B and C differ measurably, and why would you expect C to be at least as good; (c) at 1 thread, why are all three versions nearly identical?
6. **Stretch goal (Linux):** run version A under `perf c2c record` and paste the report lines showing the hot cache line and the per-thread offsets within it. Seeing your own array's offsets in a HITM report is the moment this lesson becomes permanent.

The artifact proves the rung when your own measured table shows scaling collapse in A and restored scaling in B/C — numbers you produced, on hardware you can name.

## Pitfalls

- **Padding without aligning.** Making the struct 64 bytes big doesn't help if the *array of them* starts at an offset that straddles line boundaries — element 0's tail and element 1's head can still share a line. You need both: size ≥ line size *and* alignment to line size (`alignas(64)` does both for the struct).
- **Assuming 64 everywhere.** 64 bytes is the x86 norm, but Apple Silicon uses 128-byte lines, and some ARM server parts differ. Use `std::hardware_destructive_interference_size` or query at runtime (`sysconf(_SC_LEVEL1_DCACHE_LINESIZE)` on Linux) rather than baking in a literal for portable code. Also note some Intel prefetchers pull lines in adjacent pairs, which is why the C++ interference constant may exceed the raw line size.
- **"I'll just make everything atomic."** Atomics fix *correctness* (data races), not *contention*. A contended atomic is still a ping-ponging line; adding `atomic` to a false-sharing bug fixes nothing about its performance and may legalize a design that should be restructured.
- **Padding everything defensively.** Blanket 64-byte padding wrecks the spatial locality you spent lessons 3–4 building, inflating working sets and cache pressure. Pad only multi-writer hot data; keep single-threaded and read-shared data dense.
- **Fixing false sharing that isn't there.** Adjacent data *read* by many threads and written by none (or written rarely) is fine — Shared state is free. Confirm with a profiler (HITM events) before restructuring; "two threads touch nearby data" alone is not a diagnosis.
- **NUMA-blind benchmarking.** Benchmarking a "fixed" program while the OS happens to schedule all threads on one socket, then deploying across two, produces mystery regressions. Control placement explicitly (`numactl`) in benchmarks on multi-socket hardware, and state the placement in your results.
- **First-touch by the wrong thread via "helpful" initialization.** `calloc`, C++ containers that zero-fill, or a well-meaning `memset` right after allocation all count as first touch. The thread that runs that init claims the pages. Either skip eager init, or do it in the workers.
- **Forgetting that thread migration undoes placement.** Perfect first-touch is worthless if the scheduler later moves the thread to the other socket. Pinning and placement are a package deal.

## Terms used

- **Cache coherence** — the hardware guarantee that all cores observe a consistent view of each memory location despite private caches.
- **MESI** — the four-state (Modified / Exclusive / Shared / Invalid) coherence protocol model; real chips run extensions (MESIF, MOESI).
- **Invalidation** — coherence message forcing other cores to discard their copy of a line before a writer proceeds.
- **Cache-line ping-pong** — a line repeatedly transferring between cores' caches because multiple cores write to it.
- **True sharing** — multiple threads genuinely accessing the same data; contention is inherent to the design.
- **False sharing** — threads accessing *different* data that happens to share a cache line, incurring coherence traffic with no logical sharing.
- **Padding / alignment fix** — sizing and aligning per-thread data to the cache-line boundary so no two writers share a line.
- **Hot/cold splitting** — separating a frequently-written field from read-mostly data so readers' lines stay in Shared state.
- **HITM** — a profiler event: a load serviced from another core's Modified line; the signature of line ping-pong (surfaced by `perf c2c`).
- **Contended atomic** — an atomic operation on a line multiple cores fight over; serializes on line ownership regardless of "lock-free" status.
- **NUMA** — Non-Uniform Memory Access: memory attached per socket/node, with local access cheaper than remote.
- **First-touch policy** — OS page-placement default (Linux): a physical page lands on the NUMA node of the CPU that first faults it in.
- **Thread pinning (affinity)** — binding threads to specific cores/nodes so they stay near the memory they use.

## Going deeper

- **Ulrich Drepper, *What Every Programmer Should Know About Memory* (2007)** — Sections 3.3.4 and 6 cover MESI, the cost of RFO (read-for-ownership) traffic, false sharing, and NUMA programming; still the canonical practitioner treatment.
- **Hennessy & Patterson, *Computer Architecture: A Quantitative Approach*** — Chapter 5 ("Thread-Level Parallelism") for snooping vs. directory-based coherence and the formal protocol treatment beneath the MESI sketch.
- **Frank Denneman & Niels Hagoort, *VMware vSphere 6.5 Host Resources Deep Dive*** — despite the title, one of the clearest applied NUMA explanations in print; Denneman's NUMA blog series is freely available.
- **Christoph Lameter, "NUMA (Non-Uniform Memory Access): An Overview" (ACM Queue, 2013)** — a concise, authoritative tour of Linux NUMA policies from one of the kernel developers behind them.
- **Joe Mario's `perf c2c` writeup (Red Hat Developer blog, "C2C – False Sharing Detection in Linux Perf")** — the practical manual for the tool from its co-author.
- **Linux kernel documentation** — `Documentation/admin-guide/mm/numa_memory_policy.rst` and the `numactl` / `numastat` man pages for the actual policy semantics.

## Check yourself

1. Walk a cache line through MESI: core 0 reads it, core 1 reads it, then core 1 writes it. What state is the line in at each core after each step?
2. Your profiler shows a hot cache line with heavy HITM events. What single piece of additional information tells you whether it's true or false sharing, and how does the fix differ?
3. Why can a "lock-free" counter using `fetch_add` scale worse than giving each thread a private padded counter merged at the end?
4. A colleague allocates a 40 GB array with `calloc` on the main thread, then processes it with 32 workers spread across 2 sockets, and socket 1's workers run slow. Explain the mechanism and two distinct fixes.
5. Why does padding per-thread data to 64 bytes hurt if applied indiscriminately to all data structures?

<details><summary>Answers</summary>

1. After core 0's read: E in core 0 (sole clean copy), I elsewhere. After core 1's read: S in both (core 0 downgrades E→S, supplies or shares the data). After core 1's write: core 1 broadcasts an invalidate, core 0 goes S→I, core 1 goes S→M and holds the only (dirty) copy.
2. The *offsets within the line* that each thread accesses (which `perf c2c` reports). Different threads hitting different offsets = false sharing → fix with padding/alignment or layout change. All threads hitting the same offset = true sharing → padding is useless; fix by sharding per-thread, batching, or redesigning ownership.
3. `fetch_add` on one shared word requires exclusive (Modified) ownership of its line for every increment, so all threads serialize on line-ownership transfers — the atomic is contention embodied. Private padded counters keep each line resident in one core's L1 (a couple of cycles per increment) and pay coherence cost only once, at the final merge.
4. `calloc`'s zero-fill (or the first write during init) is the *first touch*, so under Linux's first-touch policy every page lands on the main thread's node — socket 0. Socket 1's workers then do all-remote accesses over the interconnect, and socket 0's memory controller bottlenecks. Fixes: (a) initialize in parallel, each worker first-touching the slice it will process (plus pinning so threads stay put); (b) explicit placement — `numactl --interleave=all` for uniformly shared data, or `libnuma`/`mbind` to place each region on its consumer's node.
5. Blanket padding inflates every structure to a multiple of the line size, destroying spatial locality: fewer useful bytes per fetched line, bigger working set, more capacity misses — the exact costs lessons 3–4 taught you to avoid. Padding is a targeted fix for multi-writer hot data only.

</details>

## TL;DR

- Private caches + one shared memory ⇒ hardware runs a coherence protocol (MESI model: Modified / Exclusive / Shared / Invalid) per 64-byte line.
- Read-sharing is free (many Shared copies); **writing requires invalidating every other copy** — writes are the expensive transitions.
- Coherence tracks *lines*, not variables: two threads writing different variables in one line cause **false sharing** — full ping-pong cost with zero logical sharing.
- Fixes: pad + align per-thread written data to the line size (`alignas(64)`, `std::hardware_destructive_interference_size`), hot/cold split mutable fields out of read-mostly structs, or best of all use thread-private accumulators merged at the end.
- Atomics obey the same physics: uncontended = cheap; contended = serialized line-ownership handoffs that padding cannot fix — shard the state instead.
- **NUMA**: each socket has local DRAM; remote access costs more and the interconnect can saturate. Linux places pages by **first-touch** — the thread that first writes a page claims it for its node.
- Classic NUMA bug: main thread initializes, workers on the other socket go all-remote. Fix: parallel initialization matching the worker partition, plus thread pinning, or explicit `numactl`/`libnuma` placement.
- Diagnose with evidence: scaling curves first, then `perf c2c` (HITM lines + intra-line offsets) for sharing, `numastat` for placement.
- Pad only multi-writer hot data — indiscriminate padding destroys the spatial locality earlier lessons built.
