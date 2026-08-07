# The Numbers That Rule Everything
> The Norvig/Dean latency numbers are the multiplication table of performance work: a dozen figures that, once internalized, let you estimate any system's speed on a napkin before you write a line of code.

**Tier:** 2/10 - The Numbers Everyone Should Know | **Lesson handle:** `latency-numbers`

## Intuition

Imagine you're a chef in a kitchen. The salt is in your hand: using it takes half a second. The knife is on the counter: two seconds to grab. The butter is in the fridge across the kitchen: a minute round trip. The specialty flour is at the store: two hours. And the truffle you need is in a forest in France: you'll get it next season.

Now imagine a chef who plans a menu as if everything were "in the kitchen, roughly." That chef writes a recipe that requires a trip to France between every stir. The recipe is correct — every step is right, the dish would be delicious — but dinner arrives four months late.

That is exactly what a program does when it treats memory as flat. Lesson 1 established that the ladder exists. This lesson gives you the actual rung heights — the specific numbers that separate engineers who *guess* from engineers who *estimate*. There are only about a dozen of them. They fit on an index card. Peter Norvig published a version of this card in his essay "Teach Yourself Programming in Ten Years," and Jeff Dean made it famous inside Google as "Latency Numbers Every Programmer Should Know." Senior engineers at Google were expected to be able to do back-of-envelope system design with these numbers from memory. So will you, by the end of this lesson.

## What's actually happening

### The canonical table

These are the classic Norvig/Dean teaching numbers. Two honest caveats before you memorize them: they are **round teaching constants, not datasheet specs** — real hardware varies by microarchitecture, clock speed, and load — and they are a **snapshot of roughly the early 2010s**. Some absolute values have improved since (SSDs especially; NVMe random reads are meaningfully faster than the 150 µs figure below). But the *ratios between rungs* — the thing the table actually teaches — have been remarkably stable for decades, which is why this exact table is still taught. Interactive versions (like Colin Scott's "Latency Numbers Every Programmer Should Know" visualization) let you scrub across years and watch the ratios hold while the absolutes drift.

| Operation | Latency | In perspective |
|---|---|---|
| L1 cache reference | ~0.5 ns | The baseline |
| Branch mispredict | ~5 ns | 10× L1 |
| L2 cache reference | ~7 ns | 14× L1 |
| Mutex lock/unlock | ~25 ns | 50× L1 |
| Main memory (DRAM) reference | ~100 ns | 200× L1 |
| Compress 1 KB with a fast compressor (Snappy) | ~3 µs (3,000 ns) | Real work is cheap |
| Send 2 KB over a commodity network link | ~20 µs | — |
| Read 1 MB sequentially from DRAM | ~250 µs | Sequential is a different game |
| Random 4 KB read from SSD | ~150 µs | 1,500× a DRAM reference |
| Read 1 MB sequentially from SSD | ~1 ms | — |
| Round trip within the same datacenter | ~500 µs | — |
| Spinning-disk seek | ~10 ms | 20,000,000× L1 |
| Read 1 MB sequentially from spinning disk | ~20 ms | — |
| Packet round trip, California → Netherlands → California | ~150 ms | The speed of light is a real constraint |

(You'll see minor variations between published versions of this table — L2 quoted as 4 ns or 7 ns, disk sequential read as 20 or 30 ms. Don't sweat it. The table's value is in orders of magnitude, not third significant digits.)

Three structural observations matter more than any single row:

**1. The table spans more than eight orders of magnitude.** From 0.5 ns to 150 ms is a factor of 300 million. No other quantity you routinely reason about in engineering spans that range while being written in the same unit and treated as "the same kind of thing." A meeting that runs long by the L1-to-disk ratio would end sometime next century. This is why "it's all just a memory access" is such a dangerous mental model.

**2. The gaps are not evenly spaced — there are two cliffs.** The first cliff is between cache and DRAM: L1 to L2 to DRAM goes 0.5 → 7 → 100 ns. Painful, but a factor of ~200 end to end. The second cliff is between memory and storage: DRAM to SSD random read is another factor of ~1,500; DRAM to disk seek is a factor of ~100,000. Software architecture organizes itself around these two cliffs. Everything in this guide — cache lines, locality, prefetching — is about the first cliff. Databases, page caches, and B-trees (lesson 9) are about the second.

**3. Sequential and random access are different operations.** Look at spinning disk: one seek costs ~10 ms, but reading 1 MB *sequentially* costs ~20 ms. So a single seek costs as much as streaming half a megabyte. The same shape holds at every level of the ladder: the fixed cost of *starting* an access dwarfs the marginal cost of *continuing* one. This single observation explains log-structured storage, columnar file formats, and why lesson 3's cache lines exist at all. Hold onto it.

### The humanized ladder

Nanoseconds don't produce intuition; human timescales do. The standard trick — popularized in various forms, including the "if an L1 access were a heartbeat" framing and the systems-design literature's "humanized" tables — is to multiply everything by a constant until the fastest operation lands on a timescale you can feel. Scale the table by roughly a billion, so that an L1 hit (~0.5 ns) becomes about one second — one heartbeat:

| Operation | Real time | Humanized (L1 = ~1 heartbeat) |
|---|---|---|
| L1 cache hit | 0.5 ns | 1 second |
| Branch mispredict | 5 ns | 10 seconds |
| L2 cache hit | 7 ns | 14 seconds |
| DRAM reference | 100 ns | ~3 minutes |
| Random 4 KB SSD read | 150 µs | ~3.5 days |
| Datacenter round trip | 500 µs | ~11 days |
| Spinning-disk seek | 10 ms | ~7.5 months — a season and a half |
| CA → Netherlands → CA packet | 150 ms | ~9.5 years |

Read that middle column again as a story. Your CPU asks for a value. If it's in L1: one heartbeat, done. If it has to go to DRAM: it stands at the counter for three minutes, drumming its fingers. If some code path makes it wait for a random read from a spinning disk: it goes home, celebrates two birthdays' worth of holidays, and comes back to find the value waiting. A network hop to Europe: it could have completed most of a PhD.

Now the phrase "the database call is a little slower than the cache" reveals itself as the absurdity it is. It's not "a little slower." It is a *categorically different activity*, the way walking to the mailbox and sailing to Antarctica are both "trips."

> **Common misconception:** "Modern CPUs are so fast that memory latency doesn't matter anymore." It's exactly backwards. CPUs got faster *much* quicker than DRAM got lower-latency — this widening gap is the "memory wall" described in the architecture literature (Hennessy & Patterson treat it as a central theme). Every year of CPU progress made each nanosecond of memory latency cost *more* forgone instructions, not fewer. The latency ladder isn't a relic of slow old machines; it's the defining constraint of fast new ones. DRAM *bandwidth* has improved enormously; DRAM *latency* has been nearly flat for twenty years.

### What a cache miss actually costs the CPU

The table says a DRAM reference is ~100 ns. To feel why that's catastrophic, convert it into the CPU's own currency: cycles.

A core running at 3–4 GHz completes a cycle in roughly 0.25–0.33 ns. So 100 ns of DRAM latency is on the order of **300–400 clock cycles**. And a modern out-of-order core is *superscalar* — it can issue and retire multiple instructions per cycle when fed properly. So one load that misses all the way to DRAM doesn't cost "one slow instruction." It costs a window in which the core *could have* executed on the order of a thousand instructions — and instead executed however few it could scrape together from work that didn't depend on the missing value.

The mechanism, precisely:

1. The core executes a load instruction. The address misses L1, misses L2, misses L3. A request goes out over the memory controller to DRAM.
2. The core does **not** simply freeze. Out-of-order execution kicks in: the hardware scans ahead in the instruction stream for instructions that don't depend on the missing load, and executes those. This is called *latency hiding*, and it's the whole reason out-of-order machinery exists.
3. But the core's ability to look ahead is bounded by finite structures — the reorder buffer, load/store queues, physical registers. These hold on the order of a few hundred instructions on modern big cores. Against a miss worth ~1,000 instructions of potential work, the window is too small. The buffers fill with instructions stuck waiting behind the load.
4. The core **stalls**: the pipeline has issued everything it legally can, and now it sits, retiring nothing, until the cache line arrives.

```mermaid
sequenceDiagram
    participant Core as CPU Core (3-4 GHz)
    participant L1 as L1 Cache (~4 cyc)
    participant L2 as L2 Cache (~12-20 cyc)
    participant L3 as L3 Cache (~40-70 cyc)
    participant DRAM as DRAM (~300-400 cyc)
    Core->>L1: load X
    L1-->>Core: MISS
    Core->>L2: load X
    Note over Core: out-of-order engine runs<br/>independent instructions...
    L2-->>Core: MISS
    Core->>L3: load X
    Note over Core: ...reorder buffer filling<br/>with dependent work...
    L3-->>Core: MISS
    Core->>DRAM: load X
    Note over Core: buffers full -> STALL<br/>hundreds of cycles retire nothing
    DRAM-->>Core: 64-byte line containing X
    Note over Core: pipeline drains the backlog,<br/>execution resumes
```

**The takeaway: a full cache miss is not one slow instruction — it is a few-hundred-cycle hole that out-of-order hardware can only partially paper over.**

(The per-level cycle counts in the diagram are typical published orders of magnitude for recent mainstream cores, not specs for any one chip; the *shape* — each level several times slower than the last, DRAM an order of magnitude beyond L3 — is universal.)

This is why "memory-bound" programs show a paradoxical signature in profilers: low instructions-per-cycle (IPC), CPU pegged at 100%. The core is "busy" the way you're busy while standing in line — present, consuming power, accomplishing nothing. Lesson 10 will show you how to read this signature from hardware counters.

### Why these numbers, and not fresher ones?

A fair question: it's the mid-2020s — why memorize a table from circa 2012?

Because the table is a *system of ratios*, and the ratios are what drive design decisions. Whether DRAM is 80 ns or 110 ns on your particular machine changes nothing about whether you should chase pointers through a linked list. Whether an NVMe random read is 150 µs or 20 µs, it remains three to four orders of magnitude beyond DRAM, so the "storage cliff" still shapes your database schema. The canonical numbers are Schelling points — shared round figures every systems engineer recognizes, which makes napkin math communicable. When you say "that's a DRAM reference per element, so ~100 ns times ten million elements — a full second of pure stalling," any systems engineer in the room can check your arithmetic instantly.

Where freshness genuinely matters (SSD latency has moved the most since the classic table), the fix is lesson 10's: *measure your actual hardware*. The canonical table is for estimation and communication; measurement is for decisions worth real money.

### Napkin math: the skill the numbers unlock

The point of memorizing latencies is **back-of-envelope estimation** — Jeff Dean's signature move in system design talks. The discipline:

**Worked example.** You're designing a lookup service. Ten million keys. Option A: in-memory hash map. Option B: sorted array with binary search. Option C: ask a Redis instance in the same datacenter. A colleague says "they're all fast, it doesn't matter." Napkin out:

- **Option C, network:** one datacenter round trip = ~500 µs = 500,000 ns per lookup. Ceiling of ~2,000 lookups/second per serial client. If the service needs 100k lookups/sec from one request thread, option C is dead on arrival — no code review needed, the *number* killed it.
- **Option A, hash map:** a hash lookup is, at minimum, one dependent DRAM reference to a bucket the cache has never seen (10M keys won't fit in cache), often two (bucket, then entry). Call it ~100–200 ns per lookup. That's ~5–10 million lookups/sec per core. Fine.
- **Option B, binary search:** log₂(10M) ≈ 23 probes, and each probe's location depends on the previous comparison — a *dependent* chain, so latencies add rather than overlap. The first many probes hit scattered cache-cold locations: order of 20 × 100 ns = ~2 µs per lookup (the last few probes land close together and cache well, so this overestimates a bit). Roughly 10× worse than the hash map — but still 250× better than the network hop.

Thirty seconds of arithmetic just ranked three architectures and eliminated one. Notice what made it possible: not benchmarks, not profiling — just the table, plus one structural insight (dependent accesses serialize; independent accesses overlap — a preview of lesson 6, where prefetching and speculation exploit exactly this difference).

```mermaid
flowchart TD
    A[Performance question] --> B[Count the operations per unit of work]
    B --> C[Classify each: cache hit? DRAM ref?<br/>SSD read? network RTT?]
    C --> D[Multiply counts by table latencies]
    D --> E{Dependent chain or<br/>independent accesses?}
    E -->|Dependent| F[Latencies ADD - use the sum]
    E -->|Independent| G[Latencies OVERLAP - throughput-bound,<br/>divide by available parallelism]
    F --> H{Estimate vs budget:<br/>off by 10x or more?}
    G --> H
    H -->|Comfortably fits| I[Ship the simple design]
    H -->|Clearly blown| J[Kill the option - no benchmark needed]
    H -->|Within ~10x| K[Too close for napkin math -> measure]
```

**The takeaway: napkin math with the latency table is a decision procedure — count, classify, multiply, then only benchmark the cases the arithmetic can't settle.**

## The workflow (copy this)

1. **Memorize the short table.** Nine numbers minimum: L1 ≈ 0.5 ns, branch mispredict ≈ 5 ns, L2 ≈ 7 ns, DRAM ≈ 100 ns, 1 MB sequential from DRAM ≈ 250 µs, SSD random 4K ≈ 150 µs, datacenter RTT ≈ 500 µs, disk seek ≈ 10 ms, cross-continent RTT ≈ 150 ms. Use spaced repetition if that's your thing; the deck is nine cards.
2. **Anchor each number to its humanized time.** L1 = a heartbeat. DRAM = brewing tea (~3 min). SSD random = a long weekend. Disk seek = most of a school year. Transatlantic packet = a PhD. The absurd images are the retrieval hooks.
3. **Before any performance argument, do the napkin pass.** Count operations → classify each against the table → multiply → compare to budget. Write it down in the design doc; three lines of arithmetic is a legitimate engineering artifact.
4. **Check the dependence structure.** Ask: does access N+1 need the *result* of access N? If yes, sum the latencies. If no, the hardware overlaps them and you should reason about throughput instead. This one question is the difference between correct and wildly wrong estimates.
5. **Respect the 10× rule.** Napkin math is reliable to about an order of magnitude. If your estimate clears the budget by 10×, ship. If it blows the budget by 10×, redesign. If it's within 10× either way, that's precisely the regime where you must measure (lesson 10).
6. **Translate stalls into cycles when arguing about CPU-side code.** "That's a DRAM miss per iteration" lands harder as "that's ~300–400 dead cycles per iteration on a 3+ GHz core — the loop body is 12 instructions, so we're stalled ~95% of the time."

## Produce the artifact

Build your **personal latency card** — one page, committed somewhere you'll see it (repo README, desk, note app). It has three sections:

1. **The canonical table, from memory.** Close this lesson. Write out the nine core numbers. Then reopen and grade yourself. Repeat tomorrow. You're done when you score 9/9 cold. (Order-of-magnitude correct counts as correct: 100 ns for DRAM, not 87.3.)

2. **The humanized column, in your own images.** Don't copy mine — derive your own by multiplying each number by 2×10⁹ (so L1 = 1 second) and picking images from your life. The act of choosing "disk seek = my entire snowboarding season" is what welds the ratio into memory.

3. **Three napkin verdicts on a real system you know.** Pick a system you've actually worked on (the PanelOps API, a game loop, a scraper — anything). Write three one-line estimates in the form *claim → arithmetic → verdict*. Example shape: "Per-request we do ~40 point lookups against a table that can't fit in cache → 40 dependent DRAM-or-worse references ≈ 4+ µs floor before any real work → irrelevant next to the 500 µs datacenter hop to the DB, so batching the lookups into one round trip matters and micro-optimizing the hash function does not." The verdicts must *rank or kill* something, not just produce a number.

Acceptance test for the artifact: hand your card's section 3 to another engineer (or a fresh Claude session) and ask "is the arithmetic checkable from the table alone?" If they need context you didn't write down, tighten it.

## Pitfalls

- **Treating the numbers as specs instead of ratios.** Arguing "actually DDR5 CAS latency is X on my board" misses the point entirely. The table is for estimation and shared vocabulary. When third-digit precision matters, you've left napkin territory — measure.
- **Summing latencies that overlap (or overlapping latencies that sum).** Ten independent DRAM fetches issued back-to-back do *not* cost 10 × 100 ns of wall time — the memory system pipelines them. Ten *dependent* fetches (a pointer chain) absolutely do. Estimates that ignore dependence structure can be off by an order of magnitude in either direction.
- **Latency/bandwidth confusion.** "DRAM does tens of GB/s, so memory is fast" and "DRAM reference is 100 ns, so memory is slow" are both true — about different questions. Bandwidth answers "how much can I stream?"; latency answers "how long until the first byte of *this specific address* arrives?" Pointer-chasing code cares about latency; memcpy cares about bandwidth. Diagnosing one with the other's number is a classic senior-interview trap.
- **Forgetting that a miss stalls a *superscalar* core.** Costing a miss as "one instruction, 300 cycles" understates it: those are cycles in which several instructions *per cycle* could have retired. The forgone work is the real price.
- **Napkin math theater.** Producing an estimate and then not acting on it — running the two-week benchmark anyway "to be sure" when the estimate showed a 1000× gap. The entire value of the numbers is the decisions they let you skip. (The mirror-image failure — shipping on napkin math when the margin was 3× — is equally real; see the 10× rule.)
- **Extending trust to numbers not on the card.** The table earns its authority from decades of communal verification. A latency figure you half-remember from a blog post has no such warrant. Know exactly which numbers you know, and say "I'd have to measure" for everything else.

## Terms used

- **Latency** — time from issuing a request until its result arrives; contrast with bandwidth.
- **Bandwidth (throughput)** — volume of data moved per unit time; independent of, and often anti-correlated in cost with, latency.
- **Cycle** — one tick of the CPU clock; ~0.25–0.33 ns at 3–4 GHz. The CPU's native unit of cost.
- **Superscalar** — a core that can issue/retire multiple instructions per cycle.
- **Out-of-order execution** — hardware reordering of instructions so independent work runs while a slow instruction (like a missing load) waits.
- **Reorder buffer (ROB)** — the finite hardware window that bounds how far ahead an out-of-order core can look; when it fills behind a miss, the core stalls.
- **Stall** — cycles in which the pipeline retires no instructions because it's waiting (here: for memory).
- **IPC (instructions per cycle)** — retired instructions divided by cycles; the profiler-visible signature of memory-boundedness is low IPC at high CPU utilization.
- **Memory wall** — the decades-long divergence between CPU speed growth and DRAM latency improvement.
- **Back-of-envelope (napkin) estimation** — order-of-magnitude arithmetic using canonical constants to rank or eliminate designs before building anything.
- **Dependent access chain** — a sequence of memory accesses where each address is computed from the previous result, forcing latencies to add rather than overlap.

## Going deeper

- **Peter Norvig, "Teach Yourself Programming in Ten Years"** — the essay whose appendix, "Answers: Timing available on a typical PC," is the ancestral form of the latency table.
- **Jeff Dean** — popularized "Latency Numbers Every Programmer Should Know" and the napkin-math discipline in his Google talks on building large-scale systems (e.g., his LADIS 2009 keynote and Stanford talks); the canonical demonstration of estimating system designs from these constants.
- **Colin Scott's interactive "Latency Numbers Every Programmer Should Know"** — a widely used visualization that projects the numbers across years; the fastest way to see which ratios are stable and which (SSD) have moved.
- **Ulrich Drepper, "What Every Programmer Should Know About Memory" (2007)** — Part 2 onward gives the hardware-level *why* behind the DRAM-latency row: how DRAM cells, rows, and buses conspire to make a reference cost what it costs.
- **Hennessy & Patterson, *Computer Architecture: A Quantitative Approach*** — the memory-hierarchy chapters for the formal treatment of miss cost, latency hiding, and the processor–memory performance gap; also the source tradition for "make the common case fast" reasoning that napkin math operationalizes.

## Check yourself

1. From memory: roughly what do these cost — L1 hit, DRAM reference, random 4 KB SSD read, disk seek, same-datacenter round trip?
2. Using the humanized scale where an L1 hit is one second, roughly how long is a DRAM reference? A disk seek? Why does this scaling exercise matter at all?
3. A load misses all the way to DRAM on a 3–4 GHz superscalar core. Walk through what the core does during those ~100 ns, why it eventually stalls anyway, and why the true cost is more than "one slow instruction."
4. Your napkin estimate says design A takes ~40 µs per request and the budget is 100 µs. What do you do, and why isn't the answer simply "ship it"?
5. Why do ten dependent DRAM accesses cost roughly ten times more wall time than ten independent ones? Which lesson-6 machinery does this foreshadow?

<details><summary>Answers</summary>

1. L1 ≈ 0.5 ns; DRAM ≈ 100 ns; random 4 KB SSD read ≈ 150 µs (classic figure — modern NVMe is faster, but still orders of magnitude beyond DRAM); disk seek ≈ 10 ms; datacenter RTT ≈ 500 µs.
2. DRAM ≈ 3 minutes; a disk seek ≈ several months (about a season and a half). The scaling matters because nanosecond ratios are invisible to intuition — humanizing them makes "just hit the disk in the loop" feel as absurd as it actually is, which changes design behavior.
3. The core's out-of-order engine keeps executing instructions that don't depend on the missing load (latency hiding). But its lookahead is bounded by finite structures — chiefly the reorder buffer, a few hundred entries — while ~100 ns at 3–4 GHz is ~300–400 cycles, potentially ~1,000 instructions of superscalar work. The buffers fill with dependent work, the core stalls and retires nothing until the line arrives. The cost is the *forgone multi-issue work*, not one instruction's delay.
4. The estimate is within the ~10× reliability band of napkin math (40 vs 100 is only 2.5×), so this is exactly the regime where you measure rather than trust the napkin. Napkin math kills or ships options at 10×+ margins; inside that band it only tells you a benchmark is warranted.
5. Dependent accesses serialize: address N+1 can't even be computed until value N arrives, so the ~100 ns latencies add. Independent accesses can all be in flight at once — the memory system pipelines them, so total time approaches a bandwidth/parallelism limit instead of a latency sum. This is the seam that prefetching and speculation (lesson 6) exploit: hardware that can *predict* future addresses converts would-be dependent-style waiting into overlapped, in-flight requests.

</details>

## TL;DR

- About a dozen canonical latency numbers (Norvig/Dean) are the shared constants of systems engineering; memorize nine: L1 0.5 ns, mispredict 5 ns, L2 7 ns, DRAM 100 ns, 1 MB from DRAM 250 µs, SSD random 4K 150 µs, DC round trip 500 µs, disk seek 10 ms, transcontinental RTT 150 ms.
- They're teaching constants: trust the *ratios* (stable for decades), not the third digit; SSD absolutes have improved the most since the classic table.
- Humanized at L1 = one heartbeat: DRAM ≈ 3 minutes, SSD random read ≈ days, a disk seek ≈ a season, a transatlantic packet ≈ years.
- The table has two cliffs — cache→DRAM (~200×) and memory→storage (~1,000–100,000×) — and software architecture is organized around both.
- A DRAM miss ≈ 300–400 cycles on a 3–4 GHz core; out-of-order execution hides some of it, but the reorder buffer fills and the core stalls — the signature is low IPC at 100% CPU.
- Sequential vs random access differ so much that they're effectively different operations at every rung: starting an access costs far more than continuing one.
- Dependent accesses add latencies; independent accesses overlap. Check dependence structure before every estimate.
- Napkin procedure: count → classify against the table → multiply → 10× rule (clear by 10×: decide from arithmetic; within 10×: measure).
- Artifact: a one-page personal latency card — table from memory, your own humanized images, three napkin verdicts on a system you actually run.
