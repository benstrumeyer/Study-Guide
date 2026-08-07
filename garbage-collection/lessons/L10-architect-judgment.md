# Choosing and Fighting Your Collector
> There is no best collector — only a triangle of latency, throughput, and footprint, and the judgment to know which corner your business can afford to give up.

**Tier:** 10/10 - Architect Judgment | **Lesson handle:** `gc-architect-judgment`

## Intuition

Every rung below this one taught you a mechanism: reachability, refcounts, tracing, generations, barriers, concurrency, the real runtimes, the production toolkit. This rung teaches you the thing mechanisms can't: **deciding**.

Here's the situation you'll actually be in. You're designing a service with a p99 latency SLO. Or you're picking a runtime for a new system. Or someone on your team says "the GC is killing us, we should pool everything" and someone else says "that's premature optimization," and both of them are looking at you. None of the previous nine lessons answers those questions directly, because those questions aren't about how collectors work — they're about **which costs you're willing to pay**.

The organizing idea of this lesson is a triangle. Every garbage collector — every one, from CPython's refcounts to ZGC's colored pointers — is a point inside a triangle whose corners are:

- **Latency** — how long, and how often, the collector makes your application wait.
- **Throughput** — what fraction of total CPU goes to your program versus to memory management.
- **Footprint** — how much memory the collector needs beyond what your live data strictly requires.

You cannot max out all three. This isn't an engineering failure waiting for a smarter algorithm; it's structural. A collector that never pauses must do its work concurrently, which costs mutator throughput (barriers, extra threads) and footprint (floating garbage, headroom to allocate into while collecting). A collector that wastes zero memory must compact aggressively and collect eagerly, which costs pauses or throughput. A collector that spends almost no CPU must be lazy, which means holding garbage longer — footprint — or doing its work in big efficient batches — latency. Pick two, degrade the third. The architect's job is knowing *which* third.

The second organizing idea: **you fight your collector from both sides**. From above, by choosing the right runtime and tuning it against your SLO (Lesson 9 gave you the levers). From below, by writing code that gives the collector an easy job — and, critically, by knowing when *not* to, because allocation-averse code has real costs in clarity, safety, and maintenance.

The third: collectors keep being invented. G1, ZGC, Shenandoah, Orinoco, Go's pacer — each arrived with a blog post full of impressive claims. You now know enough to evaluate a novel collector from first principles instead of from its marketing: find its invariant, find its barriers, find where its pauses hide, find what it pays. That skill outlives any particular collector.

## What's actually happening

### The triangle, precisely

Let's make the three corners concrete, because "latency/throughput/footprint" gets recited more often than it gets understood.

**Latency** here means *GC-induced* latency: the distribution of pauses (not the average — the tail), plus the subtler forms. A concurrent collector can hold max pause under a millisecond and still hurt your tail latency by stealing CPU from your request threads during concurrent marking, or by slowing every pointer access through its barriers. Latency cost is "how much does the collector interfere with my program's responsiveness, in the worst cases that my SLO actually measures."

**Throughput** means the fraction of machine resources doing your work. A stop-the-world parallel collector is often the *throughput champion*: no barriers taxing the mutator, marking done in tight cache-friendly bursts, all cores briefly focused on GC then all cores back to work. Concurrent collectors pay a permanent tax — write barriers (and in ZGC's case, load barriers) execute on the mutator's dime on every relevant memory operation, whether or not a collection is running.

**Footprint** means headroom. Tracing collectors need slack: a heap that's nearly full collects constantly (throughput collapses), so tracing runtimes want the heap comfortably larger than the live set — the Handbook's classic space-time tradeoff. Concurrent collectors need *extra* slack, because the mutator keeps allocating during the collection cycle and the cycle's floating garbage isn't reclaimed until next time. Refcounting, by contrast, sits near the footprint corner: memory is freed the instant the last reference drops, and there's no need for heap headroom — which is exactly why refcounting dominates memory-constrained, no-warning-allowed environments like iOS.

Now place the runtimes you met in Lesson 8:

| Design | Corner it defends | What it pays | Where you'd pick it |
|---|---|---|---|
| Stop-the-world parallel tracing (classic throughput collectors) | Throughput | Long pauses at large heaps | Batch jobs, pipelines, anything where nobody's waiting on a single request |
| Region-based, pause-target driven (JVM G1) | Balanced, tilted latency | Some throughput (barriers, remembered-set upkeep), some footprint (regions, headroom) | General-purpose servers with moderate pause goals |
| Fully concurrent, barrier-heavy (ZGC, Shenandoah) | Latency | Throughput (load/write barriers, GC threads) and footprint (headroom, floating garbage) | Latency-SLO services on big heaps |
| Concurrent, non-generational, pacer-driven (Go) | Latency, with a simplicity bet | Throughput at high allocation rates (no nursery to absorb short-lived churn) | Network services with modest live sets |
| Refcounting (CPython, Swift ARC) | Footprint + determinism | Throughput (count traffic on every pointer write), cycles need extra machinery | Memory-tight devices; embedding; predictable teardown |

**The tradeoff table is the map: each production collector is a deliberate position in the triangle, not a smarter algorithm than its neighbors.**

> **Common misconception:** "Newer collectors are better collectors — ZGC beats G1 beats the old parallel collector, so always pick the newest." No. ZGC *trades throughput and footprint for latency*. For a batch analytics job with no latency SLO, a stop-the-world parallel collector can finish the job sooner using less memory. G1 isn't obsolete because ZGC exists; it occupies a different point in the triangle. "Newer" usually means "pushes further into the latency corner because that's what the market wanted" — if you don't need that corner, you're paying for something you don't use.

### From SLO to collector: the reasoning chain

The decision isn't "which collector do I like" — it's a chain from business requirement to mechanism:

1. **What does the business actually measure?** A p99 of 50 ms on user-facing requests is a latency constraint. "Process the nightly batch inside the window" is throughput. "Fit in the container's memory limit without OOM kills" is footprint. Often two of these coexist; almost never do all three bind equally.
2. **What's the heap shape?** Live set size, allocation rate, object lifetime distribution. A 500 MB live set with furious short-lived allocation is nursery heaven — generational scavenging eats it. A 100 GB live set with slow churn is where concurrent marking earns its keep and where a stop-the-world full collection is catastrophic.
3. **Which mechanisms fit that shape under that constraint?** Now — and only now — the machinery from rungs 4–8 applies.

```mermaid
flowchart TD
    A[What binds: latency, throughput, or footprint?] --> B{Hard tail-latency SLO?}
    B -- yes --> C{"Large live set,<br/>multi-GB heap?"}
    C -- yes --> D[Fully concurrent collector:<br/>ZGC / Shenandoah class.<br/>Budget extra heap headroom<br/>and CPU for GC threads.]
    C -- no --> E["Generational + concurrent major GC<br/>(V8-style, G1 with tight target)<br/>or Go if live set stays modest.<br/>Watch allocation rate: it drives<br/>minor-GC frequency."]
    B -- no --> F{Throughput the binding constraint?}
    F -- yes --> G[Stop-the-world parallel tracing.<br/>Give it a big heap and let it batch.<br/>Pauses are fine if nobody waits.]
    F -- no --> H{"Footprint / determinism binds?<br/>(devices, tight containers, embedding)"}
    H -- yes --> I["Refcounting-style (Swift/ARC, CPython)<br/>or tracing runtime tuned small:<br/>accept more GC CPU<br/>to hold less memory."]
    H -- no --> J[Nothing binds hard:<br/>take your platform's default collector<br/>and spend your effort elsewhere.]
```

**The takeaway: collector choice starts from which corner of the triangle your SLO makes non-negotiable — and if none binds, the correct engineering answer is the default.**

That last box deserves emphasis. Most services are not latency-critical trading systems or 100 GB-heap databases. For most services, the platform default (Orinoco in Node, G1 on the JVM, Go's collector in Go) is a well-engineered middle of the triangle, and the highest-leverage "GC work" is: don't leak (Lesson 9), don't allocate absurdly, and move on.

### Fighting from below: allocation-friendly code

The collector's costs scale with what your code does. Three properties of your code dominate:

**Allocation rate.** Every tracing design collects when allocation fills something — nursery, heap budget, pacer target. Halve the allocation rate and you roughly halve GC frequency, across every runtime. This is the single most portable lever you own. High allocation rate is also the most common *misdiagnosed* problem: teams see GC time and hunt for a leak, when the heap is healthy and the collector is simply being run ragged by churn (Lesson 9's distinction).

**Lifetime shape.** Generational collectors are cheap when objects are either very short-lived (die in the nursery, cost ~nothing — remember, a scavenger's work is proportional to *survivors*, not corpses) or effectively immortal (tenure once, then sit in the old generation undisturbed). The expensive citizens are the *middle-aged*: objects that survive long enough to be copied and promoted, then die shortly after. Caches with mid-length TTLs, per-session state, request-scoped objects that outlive one scavenge — these are the collector's worst customers. Shaping lifetimes means pushing objects toward one end: make temporaries die faster (don't stash them in longer-lived structures "for convenience") and make long-lived structures stable (allocate them at startup, mutate in place, stop churning them).

**Pointer density.** Marking traverses pointers. A heap of flat arrays of primitives marks almost instantly; a heap of a hundred million tiny linked objects is a pointer-chasing nightmare regardless of collector. Dense, flat data structures are kinder to every tracer — and to your CPU cache, which is why this optimization tends to pay twice.

From these follow the classic techniques, each with a price tag:

- **Object pooling** — reuse instead of reallocate. Price: you've reintroduced manual memory management, with its classic bugs wearing new clothes. Returning an object to the pool while something still references it is a use-after-free in GC'd disguise. Forgetting to return objects is a leak. Pools also *hurt* generational collectors when misused: pooled objects are long-lived by construction, so pooling objects that would have died in the nursery converts free collections into old-generation pressure. Pool only what's expensive and demonstrably hot.
- **Off-heap / unmanaged memory** — buy memory the collector can't see (byte buffers, native allocations, memory-mapped regions). Price: full manual management of that region, serialization at the boundary, and invisibility to your heap tooling. Justified in caches and storage engines holding gigabytes of stable data; rarely justified elsewhere.
- **Value types / flattening** — represent data as contiguous values instead of graphs of heap objects (structs, primitive arrays, columnar layouts). The gentlest of the three: less allocation *and* less pointer density, usually without safety costs. When the language offers it, prefer this first.

**Escape analysis** is the runtime's own version of this fight, and you should know it exists mostly so you don't fight battles the compiler already won. JIT and AOT compilers analyze whether an object can outlive its allocation site ("escape"); provably non-escaping objects can live on the stack or in registers — never touching the heap, costing the GC nothing. Go's compiler does this as a core strategy (and will tell you its verdicts if you ask it to print its optimization decisions); JVMs apply it too, more opportunistically. Two architect-level consequences: micro-benchmarks of "allocation cost" are often measuring allocations the optimizer deleted, and hand-pooling tiny short-lived objects may be slower than letting them be stack-allocated. Measure before pooling — which brings us to:

**When is allocation-averse code premature?** Apply Lesson 9's discipline: the profile decides. If GC time is a few percent of CPU and pauses sit inside your SLO, allocation tuning is premature — its costs (uglier code, pooling bugs, lost safety) buy nothing you needed. If the profile shows GC eating meaningful CPU or pauses breaching the SLO, and the trace shows allocation pressure rather than a leak, then target the top allocation sites the profiler names — not the ones intuition names. The failure mode on both sides is real: teams that pool everything from day one carry manual-memory bugs in a GC'd language and often make generational GC *worse*; teams that refuse to think about allocation ever ship churn-bound services and blame the runtime.

### Finalizers: the trap at the boundary

Every runtime offers some way to run code when an object is collected — finalizers, `__del__`, cleaners, `FinalizationRegistry`, `deinit`. An architect needs one firm rule: **never put correctness on a finalizer in a tracing runtime.**

The reasons stack up:

- **No timeliness.** Tracing GC runs when memory pressure says so, not when the object dies. An object can be unreachable for minutes — or forever, if the heap never fills enough to trigger the relevant collection — before its finalizer runs. If the finalizer releases a scarce non-memory resource (file descriptor, socket, database connection, lock), you've coupled a scarce resource's lifetime to an unrelated signal. The classic production failure: file-descriptor exhaustion while the heap is 20% full and the GC sees no reason to run.
- **Resurrection.** A finalizer receives a reference to its object, so it can store that reference somewhere reachable — the object was dead and is now alive again. Runtimes have to define semantics for this (does the finalizer run again on the second death?), and those semantics are uniformly ugly. The mere possibility complicates the collector: finalizable objects can't be reclaimed in the cycle that discovers them; they must be kept, queued, finalized, and re-proven dead — meaning finalizable garbage survives at least one extra collection cycle.
- **Ordering and threading.** Finalizers run in unspecified order on runtime-chosen threads. Two objects that reference each other may be finalized in either order; a finalizer that touches another finalizable object may find it already torn down.

Swift/ARC deserves the nuance: `deinit` under refcounting *is* deterministic — it runs at the exact moment the last reference drops (Lesson 3's immediacy). That's why RAII-style resource handling is idiomatic in refcounted worlds and a bug factory in traced ones. The portable rule: resources are released by explicit scope constructs — `defer`, `try-with-resources`, `using`, context managers — and finalizers exist only as a last-ditch safety net that logs an error when it fires, because firing means someone forgot the explicit release.

### Evaluating a novel collector from first principles

New collectors will keep arriving after this guide is stale. Here's the interrogation protocol — every question maps to a rung you've already climbed:

```mermaid
flowchart TD
    Q1[1. What's the invariant?] --> Q2[2. Where are the barriers,<br/>and who pays for them?]
    Q2 --> Q3[3. Where do the pauses hide?]
    Q3 --> Q4[4. Does it move objects?<br/>How, while the mutator runs?]
    Q4 --> Q5[5. Is it generational?<br/>If not, what absorbs<br/>allocation churn?]
    Q5 --> Q6[6. How does it pace against<br/>the allocation rate?]
    Q6 --> Q7[7. Which triangle corner<br/>did it quietly give up?]
```

**Seven questions turn any GC announcement from marketing into mechanism — and question 7 always has an answer, because the triangle always collects its fee.**

Walking through them:

1. **The invariant.** Every correct concurrent/incremental tracer maintains some form of the tricolor invariant (Rung 6): either no black→white pointers (strong), or every white object reachable from black retains a gray-protected path (weak, upheld by snapshot-at-the-beginning). Ask which one, because it predicts the barrier style and the floating-garbage behavior. If the paper can't state its invariant crisply, be suspicious.
2. **The barriers.** Write barriers? Read/load barriers (à la ZGC)? What's the fast path — a mask check, a card mark, a conditional call? Barriers are the mutator-side tax that never shows up in "pause time" charts. A collector advertising sub-millisecond pauses with heavyweight load barriers has moved cost from the pause column to the throughput column, not deleted it.
3. **The hidden pauses.** "Pauseless" collectors still stop the world — briefly — at phase transitions: root scanning, marking termination, remap kickoff (Rung 7's safepoints). Ask: what work is inside those stops, and does it scale with anything? Stops that scale with thread count, stack depth, or root-set size are fine at ten threads and interesting at ten thousand. Also ask about *per-thread* delays: safepoint latency depends on the slowest thread reaching a safepoint, so one thread in a long JIT-compiled loop without safepoint polls delays everyone.
4. **Movement.** Compaction fights fragmentation (Rung 4), but moving an object while the mutator can see it requires machinery: forwarding pointers, load barriers that heal stale references, or copy-on-access protocols. Non-moving concurrent collectors (Go's) dodge this whole category and accept fragmentation risk instead. Whichever choice, there's a cost — find it.
5. **Generations.** If generational: how do remembered sets work and what do they cost (Rung 5)? If not: the collector has bet that its concurrent machinery is cheap enough to trace short-lived garbage at full price, or that escape analysis and allocation discipline will keep churn down — Go's bet. That bet has a known failure mode: allocation-heavy workloads spend real CPU on GC that a nursery would have absorbed.
6. **Pacing.** A concurrent collector races the mutator (Rung 7). What happens when it loses — when allocation outruns collection? Every design has a backstop: allocation throttling, mutator assists (allocating threads forced to do GC work, which turns "no pauses" into "diffuse slowdowns on the allocating threads"), or a stop-the-world fallback. The backstop is the collector's true worst case; find it before production does.
7. **The surrendered corner.** Sum the answers. Barriers and GC threads → throughput paid. Headroom and floating garbage → footprint paid. Batching and stops → latency paid. The announcement will emphasize the corner it wins; your job is naming the corner it quietly gave up, and checking whether that's a corner your workload can spare.

This protocol is also how to read *The Garbage Collection Handbook* critically — the guide's canon. The Handbook is encyclopedic on mechanism and honest about tradeoffs, but it's an algorithms book: it catalogs designs, and it can't know your SLO, your heap shape, or your team. Read it with the triangle in one hand and your workload in the other. When it presents an elegant algorithm, ask the seven questions; when two designs seem equivalent on paper, remember that constant factors, cache behavior, and engineering maturity decide real deployments — which is why production runtimes (Rung 8) converge on a small set of thoroughly-engineered designs rather than the full zoo the literature offers.

> **Common misconception:** "We can eliminate GC cost by pooling all our objects / going off-heap / minimizing allocation everywhere." You can't eliminate memory-management cost; you can only choose who pays it. Pool everything and *you* are now the collector — you've traded GC CPU for engineer-hours, use-after-release bugs, and leak-by-forgotten-return, in a language whose tooling assumes the runtime manages memory. Sometimes that trade is right (hot paths in latency-critical systems, giant stable caches). As a default posture it's the most expensive way to run a garbage-collected language.

## The workflow (copy this)

When you're the architect making a memory-management call — new system, new SLO, or a "the GC is the problem" escalation — run this sequence:

1. **Write down the binding constraint.** One sentence, with a number: "p99 ≤ X ms," "batch completes in Y hours," "fits in Z GB." If you can't produce the number, you don't have a GC decision yet — you have a default-collector situation. → *Verify: the constraint names one triangle corner (maybe two), and stakeholders agree it's the real one.*
2. **Characterize the workload.** Live set size, allocation rate, lifetime shape (churny? middle-aged-heavy? stable?), heap size ceiling. Get these from measurement (Lesson 9's tooling) if the system exists, from honest estimation if it doesn't. → *Verify: you can sketch the heap: how big, how fast it churns, what survives.*
3. **Pick the triangle position, then the collector.** Use the decision flowchart above. Choose the runtime/collector whose defended corner matches your binding constraint; explicitly write down which corner you're surrendering and confirm the business can afford it. → *Verify: your design doc contains the sentence "we are trading ___ for ___" and nobody objects.*
4. **Tune before you rewrite.** Apply the platform's levers (heap size, pause target, collector flags — Lesson 9) against your constraint. Measure under production-shaped load, watching the tail, not the mean. → *Verify: constraint met or a measured gap quantified.*
5. **Only then, shape the code — surgically.** If tuning leaves a gap and the profile blames allocation pressure: take the top allocation sites from the profiler, apply the cheapest adequate fix in order — flatten data structures, shorten lifetimes, then pooling/off-heap only for proven-hot, proven-expensive objects. Re-measure after each change. → *Verify: each change moves the constraint metric; revert any that don't.*
6. **Audit the boundaries.** No correctness on finalizers — every scarce resource has an explicit release path; finalizers at most log. Any pooled or off-heap region has an owner, an audit story, and a leak check. → *Verify: grep for finalizer/`__del__`/cleaner usage; each instance is a safety net, not a mechanism.*
7. **Leave the reasoning behind.** Document the constraint, the workload sketch, the trade, and the tuning baseline. The next engineer who sees a GC alert should find *why* this collector, not just *which*. → *Verify: a newcomer can answer "why this runtime/collector/flags" from the doc alone.*

## Produce the artifact

Write a one-page **Collector Decision Memo** for a system you know well (a service at work, a side project, even a hypothetical you fully specify). It must contain:

1. **The binding constraint** — one sentence, one number, one triangle corner.
2. **The workload sketch** — live set, allocation rate (qualitative is fine: "heavy per-request churn, ~200 MB stable state"), lifetime shape.
3. **The choice** — runtime + collector, and the explicit sentence: "We trade ___ to get ___, because ___."
4. **The rejected alternative** — the nearest other sensible choice and the one workload fact that killed it.
5. **The tripwire** — the metric and threshold that would reopen this decision ("if GC CPU exceeds N% under load test" / "if p99 pause exceeds the SLO budget's GC share").

Then stress-test it: run the seven-question protocol against your *chosen* collector as if it were a novel design you distrust. If you can't answer where its pauses hide or who pays its barrier tax, go back to Lesson 7/8 material for that runtime until you can. The memo is done when both halves — the business chain and the mechanism chain — hold up to an adversarial reader.

## Pitfalls

- **Chasing the newest collector by default.** Latest ≠ best-for-you; the newest designs push into the latency corner and bill throughput and footprint for it. A batch job on an ultra-low-latency collector is paying for a product feature it never uses.
- **Optimizing GC with no binding constraint.** If no SLO number binds, the default collector plus leak hygiene is the correct architecture. Tuning flags and pooling objects without a constraint is motion without progress.
- **Pooling short-lived objects in a generational runtime.** You convert nursery-free deaths into long-lived heap pressure and reintroduce use-after-release. Pooling is for proven-expensive, proven-hot objects — a shortlist, not a lifestyle.
- **Trusting pause-time charts alone.** Concurrent collectors move cost into barriers, GC threads, and allocation assists — visible in throughput and CPU, invisible in pause histograms. Compare total cost, not one column.
- **Correctness on finalizers.** Unreachable ≠ finalized-soon. Scarce resources need explicit release; a fired finalizer that mattered is a bug that got lucky.
- **Benchmarking allocations the compiler deleted.** Escape analysis stack-allocates provably non-escaping objects; your micro-benchmark may be measuring nothing. Profile the real system.
- **Ignoring the concurrent collector's backstop.** Every concurrent design has a lose-the-race behavior — assists, throttling, or STW fallback. If you haven't load-tested into it, you haven't seen your worst case.
- **Reading the Handbook as a menu instead of a map.** The literature catalogs dozens of designs; production converges on few, because engineering maturity and constant factors dominate asymptotic elegance. Use the book to understand mechanisms, not to shop for exotica.

## Terms used

- **Latency/throughput/footprint triangle** — the three-way tradeoff every collector positions itself within; improving one corner costs at least one other.
- **SLO (service-level objective)** — the measured target (e.g., p99 latency) that turns "fast" into a number a collector choice can be tested against.
- **Allocation rate** — bytes allocated per unit time; the primary driver of GC frequency in every tracing design.
- **Lifetime shaping** — writing code so objects are either very short-lived (nursery-free) or effectively immortal, avoiding expensive middle-aged survivors.
- **Object pooling** — reusing objects instead of reallocating; manual memory management smuggled back into a GC'd language.
- **Off-heap memory** — memory outside the collector's view (native buffers, mapped files); zero GC cost, full manual responsibility.
- **Escape analysis** — compiler analysis proving an object can't outlive its allocation site, allowing stack/register allocation that bypasses the heap entirely.
- **Finalizer** — runtime hook run when an object is collected; non-deterministic in tracing runtimes, deterministic (`deinit`) under refcounting.
- **Resurrection** — a finalizer storing a reference to its dying object, making a dead object reachable again.
- **Mutator assist** — a pacing backstop where allocating threads are forced to perform GC work when allocation outruns concurrent collection.
- **Floating garbage** — objects that died during a concurrent cycle but survive it, reclaimed next cycle; a footprint cost of concurrency.
- **Load barrier** — a check executed on pointer *reads* (ZGC-style), enabling concurrent relocation at a per-access throughput cost.

## Going deeper

- Jones, Hosking, Moss — *The Garbage Collection Handbook*: the comparative chapters and each algorithm chapter's cost analysis are the canonical deep treatment of the tradeoffs this lesson organizes; read them with the seven-question protocol in hand.
- The V8 blog's Orinoco and "Trash Talk" posts — a case study in an engineering team narrating which triangle corners they bought and paid for, phase by phase.
- The design documents / release notes for ZGC, Shenandoah, and Go's GC pacer — three teams solving "concurrent collection" with different invariants, barriers, and backstops; excellent protocol practice.
- Your own runtime's GC tuning guide — the authoritative list of levers from step 4 of the workflow, and usually candid about what each lever trades away.

## Check yourself

1. Name the three corners of the collector tradeoff triangle and, for each corner, one concrete mechanism cost a collector pays when it sacrifices that corner.
2. A colleague proposes migrating a nightly batch-analytics job to an ultra-low-pause concurrent collector "because it's the modern one." Argue the counter-position using the triangle.
3. Why can pooling short-lived objects make performance *worse* in a generational runtime, and what two classes of bugs does pooling reintroduce?
4. Why must correctness never depend on a finalizer in a tracing runtime, and why is the rule different for Swift's `deinit`?
5. You're handed a paper on a brand-new concurrent collector. List at least five of the seven questions you'd interrogate it with.

<details><summary>Answers</summary>

1. **Latency** — sacrificing it means batching work into stop-the-world pauses (cheap, cache-friendly, but the mutator waits). **Throughput** — sacrificing it means barriers on mutator memory operations (write or load barriers) and CPU spent on concurrent GC threads/assists. **Footprint** — sacrificing it means heap headroom above the live set, floating garbage carried across concurrent cycles, and auxiliary structures (remembered sets, forwarding metadata).
2. A batch job's binding constraint is throughput (finish inside the window), not latency — nobody is waiting on individual requests, so pauses are free. The concurrent collector charges a permanent throughput tax (barriers, GC threads) and needs extra heap headroom to buy pause reductions the job doesn't benefit from. A stop-the-world parallel collector with a generous heap will likely finish the batch sooner in less memory. Newer = further into the latency corner, not universally better.
3. Pooled objects are long-lived by construction. Short-lived objects would have died in the nursery at near-zero cost (scavenge cost is proportional to survivors); pooling promotes them into long-lived heap, adding old-generation pressure and remembered-set/barrier traffic. The reintroduced bug classes: use-after-release (returning an object to the pool while a reference still exists — a dressed-up dangling pointer) and leaks (objects never returned to the pool).
4. Tracing GC gives no timeliness guarantee: an object can be unreachable indefinitely before collection, so a scarce resource (fd, socket, connection) released in a finalizer may be held long after death — resource exhaustion while the heap looks healthy. Plus resurrection, unspecified ordering, and the extra collection cycle finalizable objects survive. Swift's `deinit` runs deterministically at the moment the last reference drops (refcounting's immediacy), so RAII-style release is safe there. Portable rule: explicit scope-based release everywhere; finalizers only as logging safety nets.
5. (Any five:) What invariant does it maintain (strong vs weak tricolor)? Where are its barriers and who pays (write vs load, fast-path cost)? Where do its pauses hide (phase-transition stops, what they scale with, safepoint latency)? Does it move objects, and how, concurrently (forwarding, healing barriers)? Is it generational — and if not, what absorbs allocation churn? How does it pace against allocation, and what's the backstop when it loses the race (assists, throttling, STW fallback)? Which triangle corner did it surrender?

</details>

## TL;DR

- Every collector is a point in the latency/throughput/footprint triangle; you cannot win all three corners — pick which one the business can surrender.
- Decide from the SLO: hard tail-latency → concurrent (ZGC-class or generational+concurrent); throughput-bound batch → stop-the-world parallel; footprint/determinism → refcounting or a small-tuned heap; nothing binding → platform default, spend effort elsewhere.
- "Newest collector" usually means "deepest into the latency corner" — it bills throughput and footprint for a benefit you may not need.
- Your three code-side levers, in order of gentleness: flatten data (fewer pointers), shape lifetimes (die young or live forever — middle-aged objects are the expensive ones), and only then pool/off-heap for proven-hot objects.
- Pooling is manual memory management reintroduced: use-after-release and forgotten-return bugs, plus it can make generational GC worse by promoting would-be nursery deaths.
- Escape analysis already stack-allocates provably non-escaping objects — measure before hand-optimizing allocations the compiler may have deleted.
- Never put correctness on a finalizer in a tracing runtime (no timeliness, resurrection, no ordering); explicit scope-based release always; `deinit` under refcounting is the deterministic exception.
- Evaluate any new collector with seven questions: invariant, barriers, hidden pauses, movement, generations, pacing/backstop, and the corner it quietly gave up.
- Concurrent collectors always have a lose-the-race backstop (assists/throttle/STW) — that backstop is your true worst case; load-test into it.
- Leave a decision memo behind: constraint, workload sketch, the explicit trade, the rejected alternative, and the tripwire metric that reopens the decision.
