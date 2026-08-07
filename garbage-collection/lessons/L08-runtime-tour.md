# How Real Runtimes Collect
> Five production runtimes, one parts catalog: V8, G1, ZGC, Go, CPython, and Swift each assemble a different collector because each fears a different pause.

**Tier:** 8/10 - Runtime Tour | **Lesson handle:** `runtime-tour`

## Intuition

You've now met every part in the catalog: reachability and roots (rung 2), reference counting (rung 3), the three tracing classics (rung 4), generations and remembered sets (rung 5), tricolor marking and write barriers (rung 6), and concurrent collection with its barrier styles and floating garbage (rung 7). This rung is where the catalog becomes a showroom.

The thing that makes this tour worth taking: **no runtime uses "the best" collector, because there isn't one.** Each runtime serves a workload with a characteristic nightmare, and its collector is engineered to make *that specific nightmare* not happen — at the deliberate expense of other things.

- V8's nightmare is a **janky animation frame**. A browser has roughly 16 milliseconds per frame; a GC pause that eats a frame is visible to a human eyeball. So V8 pushes GC work off the main thread wherever it can.
- The JVM's nightmare depends on which customer you ask, which is why it ships *multiple* collectors. G1's nightmare is an **unpredictable long pause** on a big heap; ZGC's nightmare is *any* pause worth mentioning on a *huge* heap.
- Go's nightmare is a **tail-latency spike in a server handling thousands of concurrent requests** — Go's designers explicitly bought low latency and paid with throughput and the absence of generations.
- CPython's nightmare is **breaking its ecosystem**. Its refcounting is nearly as old as the language, C extensions depend on its exact semantics, and programs rely on objects dying the instant the last reference drops.
- Swift's nightmare is a **nondeterministic pause or memory spike on a phone**. So Swift has no tracing collector at all: reference counting resolved largely at compile time, with the cycle problem handed to *you*.

Every design below is a bet about which corner of the latency/throughput/footprint triangle the workload can afford to give up. Read each one asking the same question: *what pause does this runtime fear, and what did it pay to avoid it?*

```mermaid
flowchart TD
    Q[What pause does the runtime fear most?] --> A["A dropped ~16ms UI frame<br/>(browser main thread)"]
    Q --> B["Unpredictable pauses on<br/>multi-GB server heaps"]
    Q --> C["ANY noticeable pause,<br/>even on a huge heap"]
    Q --> D["Tail-latency spikes in<br/>network servers"]
    Q --> E["Nondeterministic pauses +<br/>memory spikes on devices"]
    A --> V8["V8 Orinoco: generational,<br/>parallel scavenger, concurrent<br/>marking, work off main thread"]
    B --> G1["JVM G1: region-based,<br/>pause-time target,<br/>incremental old-gen cleanup"]
    C --> ZGC["JVM ZGC: colored pointers +<br/>load barriers, concurrent<br/>everything incl. relocation"]
    D --> GO["Go: non-generational,<br/>non-moving, concurrent tricolor,<br/>pacer + two tiny STW phases"]
    E --> ARC["Swift ARC and CPython refcounting:<br/>deterministic reclamation,<br/>no tracing pauses at all"]
```

**Every collector on this tour is the answer to one specific feared pause — identify the fear and the design follows.**

## What's actually happening

### V8 Orinoco — get GC off the main thread

V8 (Chrome, Node.js, Edge, Deno) is a generational collector straight out of rung 5, but its defining project — which the V8 team blogged about under the codename **Orinoco** — was about *where the work runs*. JavaScript is single-threaded from the program's point of view, and that one thread is also painting the screen. Every millisecond of GC on the main thread is a millisecond stolen from the frame budget. Orinoco's stated goal was a "mostly parallel and concurrent collector without strict stop-the-world phases."

The heap is split the classic way:

- **Young generation (the nursery):** a semispace scavenger — copying collection, exactly Cheney's scheme from rung 4 applied as in rung 5. Objects that survive scavenges get promoted to the old generation. Orinoco made the scavenger **parallel**: the main thread still stops for a minor GC, but multiple helper threads copy survivors simultaneously, so the pause shrinks roughly with the number of cores. Old-to-young pointers are tracked in a remembered set maintained by a write barrier, as rung 5 predicted.
- **Old generation:** mark-sweep with opportunistic compaction (mark-compact of the fragmented parts). Marking is **incremental and concurrent** — rungs 6 and 7 in production. Most of the marking wavefront advances on background threads while JavaScript keeps running, with write barriers keeping the tricolor invariant honest. Sweeping is likewise handed to background threads and done lazily/concurrently. What remains on the main thread is a short final pause to finish marking and do the atomic bookkeeping.

Two V8-specific flourishes worth knowing:

- **Idle-time GC:** when embedded in Chrome, the renderer knows when a frame finished early. V8 accepts these idle windows and spends them on GC work the page will never feel.
- **Allocation is bump-pointer** in the nursery — the payoff of copying collection. Fast allocation is a feature of the collector, not just the allocator.

The bet: browsers and servers alike get a generational collector's throughput, and the main thread pays as little of the bill as engineering effort can arrange.

### JVM G1 — regions and a pause-time budget

The JVM is the runtime with the widest range of customers, so HotSpot ships several collectors (Serial, Parallel, G1, ZGC, and historically CMS and Shenandoah in various builds). **G1 ("Garbage-First")** has been the default since JDK 9, and it's the one to understand deeply because it's the clearest example of *engineering to a latency target*.

G1's core move: chop the heap into many **equal-sized regions** (from around a megabyte to tens of megabytes each, sized by heap size). Generations still exist, but they're *logical* — a region is tagged eden, survivor, or old, and the tags move around. This buys enormous flexibility:

- **Minor (young) collections** evacuate all eden and survivor regions — copying collection, parallel, stop-the-world, just like a scavenger.
- A **concurrent marking cycle** (snapshot-at-the-beginning style, per rung 7) periodically computes liveness across old regions without stopping the world for the bulk of the work.
- Then G1 does the thing that gives it its name: it sorts old regions by garbage density and, in **mixed collections**, evacuates the *garbage-first* regions — the ones where a little copying reclaims a lot of space. Regions that are mostly live are left alone until later. Compaction happens incrementally, region by region, instead of as one heap-wide slide.

The user-facing contract is a **pause-time target** (`-XX:MaxGCPauseMillis`, default 200 ms). G1 keeps a running cost model — how long evacuating a region of a given liveness tends to take — and chooses how many regions to evacuate per pause so the pause fits the budget. It's a *goal*, not a guarantee, but it inverts the tuning relationship: instead of you tuning survivor ratios and generation sizes, you state a latency budget and the collector sizes itself.

Costs of the design: per-region **remembered sets** (which regions point into this one?) consume real memory and require write-barrier bookkeeping, and objects larger than about half a region ("humongous" objects, in G1's actual terminology) get awkward special handling. Rung 5's warning stands: the machinery that lets you collect a piece of the heap is the machinery that tracks pointers into that piece, and it isn't free.

### JVM ZGC — colored pointers and load barriers

**ZGC** is the JVM's answer for heaps measured in the tens or hundreds of gigabytes where even G1's ~200 ms class pauses are unacceptable. Its headline claim: pauses that don't grow with heap size, targeted at well under a millisecond, because *everything expensive is concurrent* — including the part every collector before it stopped the world for: **moving objects**.

Recall from rung 7 why concurrent relocation is the hard part: if the collector copies an object while the mutator holds a pointer to the old address, the mutator can read stale data or write to a location the collector already abandoned. ZGC's solution is a different barrier than anything in rung 6:

- **Colored pointers:** ZGC steals a few unused bits of every 64-bit pointer and uses them as metadata — essentially "which GC phase last vetted this pointer." The color rides *in the pointer itself*, not in the object.
- **Load barriers:** instead of intercepting pointer *writes* (the rung-6 approach), ZGC intercepts pointer *loads*. Every time the mutator loads a reference from the heap, a tiny check runs: is this pointer's color current? Almost always yes — fall through, nearly free. If not, the barrier's slow path fixes things on the spot: if the object was relocated, follow or perform the relocation, heal the pointer in place (so the check never fires for that slot again), and hand back a good pointer.

The consequence is elegant: the mutator can *never observe a stale pointer*, because the act of loading one repairs it. That's what lets ZGC relocate objects concurrently. The remaining stop-the-world moments are brief synchronization points (start of marking, end of marking, start of relocation) whose work doesn't scale with heap size.

ZGC launched non-generational; **generational ZGC** shipped in JDK 21, adding the rung-5 nursery economics on top. The price of the whole design: a load barrier taxes every reference load, which costs single-digit-percent throughput on many workloads, and colored pointers require a 64-bit address space. ZGC gives up throughput and a little pointer arithmetic simplicity to make the latency corner of the triangle nearly free.

### Go — the contrarian: no generations, no moving

Go's collector is the tour's best proof that the "obvious" parts of the catalog are choices, not laws. Go runs a **non-generational, non-compacting, concurrent tricolor mark-sweep** collector. In a world where "serious GC" had meant "generational" for two decades, Go declined — deliberately.

Why it can get away with it:

- **Escape analysis** means a lot of would-be nursery objects never reach the heap at all; the compiler proves they don't escape and stack-allocates them. The heap's demographics are different from Java's from day one.
- **Value types are real.** A `[]struct{...}` is one allocation, not a spine plus N object headers. Go programs simply allocate fewer, chunkier objects.
- **The design goal was latency, stated openly.** Generational copying buys throughput but complicates concurrency and adds promotion pauses; compaction requires moving objects, which (pre-ZGC-style tricks) means stopping mutators. Go chose the simplest machine that makes pauses tiny.

The machine itself, in rung 6/7 vocabulary:

- Concurrent tricolor marking with a **hybrid write barrier** (since Go 1.8) that combines a Yuasa-style deletion barrier with a Dijkstra-style insertion barrier — the combination lets Go avoid re-scanning goroutine stacks at the end of the cycle, which was previously the big pause.
- **Two short stop-the-world phases** per cycle: one to start marking (turn barriers on, scan roots) and one at mark termination. Both are typically well under a millisecond.
- Sweeping is concurrent and amortized onto allocation.
- The **pacer** decides when to start the next cycle so marking finishes just before the heap hits its goal size. The knob is `GOGC` (default 100: let the live heap double before finishing the next cycle), joined in Go 1.19 by `GOMEMLIMIT`, a soft ceiling that makes the pacer respect container memory limits.
- If allocation outruns marking, **mutator assists** kick in: the allocating goroutine is drafted to do marking work proportional to its allocation. This is the rung-7 pacing problem solved by taxation — latency is protected by making the *offender* pay, which shows up as throughput loss under allocation-heavy load.

Costs, honestly: no compaction means Go lives with fragmentation (its size-class allocator, in the tcmalloc tradition, keeps it manageable); no generations means every cycle marks the whole live heap, so programs with huge stable heaps and high allocation rates spend more CPU on GC than a generational collector would. Go bet that its workloads — servers with modest live heaps and high concurrency — sit exactly where that trade wins.

### CPython — refcounting first, tracing as the cleanup crew

CPython is rung 3 in production, with rung 3's known hole patched by a small dose of tracing.

- **Primary mechanism: reference counting.** Every object carries a count; `Py_INCREF`/`Py_DECREF` adjust it; hitting zero frees the object immediately and recursively decrements whatever it referenced. This gives CPython the refcounting virtues: deterministic, immediate reclamation (a file's buffer is freed the moment the last name goes away), no tracing pauses, memory usage that tracks liveness closely.
- **The cycle problem, patched:** two lists that contain each other never hit zero. CPython therefore also runs a **generational cycle detector** (the `gc` module): container objects are tracked in three generations; the youngest is examined most often (thresholds are configurable via `gc.set_threshold`). The detector finds groups of objects reachable only from each other and frees them. Note the vocabulary collision: Python's "generations" exist to *amortize cycle detection cost*, borrowing the generational hypothesis's insight, not to enable copying collection — nothing in CPython moves.
- **Why refcounting survives here:** the C API exposes refcounting directly, so thousands of C extensions are load-bearing walls against changing it; and historically the GIL made non-atomic count updates safe. The free-threaded (no-GIL) build introduced in Python 3.13 has to make refcounting thread-safe, which is one of that project's central costs — evidence of how expensive rung 3's bookkeeping becomes under real concurrency. Python 3.12 also added **immortal objects** (PEP 683): truly permanent objects like `None` and small ints get a sentinel refcount that's never updated, removing pointless contention on the hottest objects.

The bet: predictability and ecosystem stability over raw speed. Refcounting's per-operation tax is real and constant, but there is never a surprise 50 ms pause, and destructors run at a knowable moment.

### Swift ARC — refcounting moved into the compiler

Swift (and Objective-C before it) uses **Automatic Reference Counting**: the *compiler* inserts retain/release operations at compile time, then optimizes redundant pairs away. There is no tracing collector, no collector thread, no pauses — and no cycle detector at all.

- **Deterministic deallocation:** an object's `deinit` runs the instant its count hits zero. On a phone, this is the point: memory is reclaimed promptly and predictably, with no background machinery competing for battery or causing frame hitches.
- **Cycles are the programmer's problem.** Two objects strongly referencing each other leak, full stop. Swift gives you two tools, and the distinction is a favorite interview question:
  - `weak` — a non-owning reference that is **optional and zeroing**: when the target deallocates, the reference becomes `nil`. Use when the target can legitimately outlive-or-die independently (the classic delegate pattern).
  - `unowned` — a non-owning reference that is **non-optional**: it assumes the target outlives the referrer, and accessing it after the target deallocates traps (crashes). Use when the lifetime relationship is guaranteed, and you'd rather crash loudly than limp.
- The classic leak in practice is a **closure capturing `self` strongly** while `self` stores the closure — a two-node cycle. Swift's `[weak self]` capture-list idiom exists precisely for this.

The bet: perfect latency and tight footprint, paid for with per-operation refcount traffic and a class of leak the runtime will never save you from.

```mermaid
graph TD
    subgraph Catalog["The parts catalog (rungs 3-7)"]
        RC[Reference counting]
        GEN[Generations + remembered sets]
        COPY[Copying / evacuation]
        TRI[Tricolor + write barriers]
        CONC[Concurrent phases]
        LB[Load barriers + colored pointers]
    end
    RC --> CPY[CPython]
    RC --> SW[Swift ARC]
    TRI -.->|cycle detector only| CPY
    GEN --> V8N[V8 Orinoco]
    COPY --> V8N
    TRI --> V8N
    CONC --> V8N
    GEN --> G1J[JVM G1]
    COPY --> G1J
    TRI --> G1J
    CONC --> G1J
    COPY --> ZG[JVM ZGC]
    CONC --> ZG
    LB --> ZG
    TRI --> GOL[Go]
    CONC --> GOL
```

**Same catalog, five machines: which parts a runtime buys — and which it pointedly refuses — is the design.**

### The tour at a glance

| | V8 Orinoco | JVM G1 | JVM ZGC | Go | CPython | Swift ARC |
|---|---|---|---|---|---|---|
| **Root strategy** | Tracing | Tracing | Tracing | Tracing | Refcounting + cycle tracer | Refcounting only |
| **Generational?** | Yes | Yes (logical regions) | Since JDK 21 | No — deliberate | "Generations" for cycle detector only | N/A |
| **Moves objects?** | Yes (scavenge + compaction) | Yes (evacuation) | Yes, **concurrently** | No | No | No |
| **Barrier style** | Write barriers | Write barriers (SATB + remembered sets) | **Load barriers** on colored pointers | Hybrid write barrier | Refcount ops (the barrier *is* the count) | Compile-time retain/release |
| **Stop-the-world** | Short minor pauses + brief major-GC finalization | Bounded by pause target (default 200 ms goal) | Tiny fixed-cost sync points | Two sub-ms phases per cycle | None (refcount); cycle passes can pause | None |
| **Main tuning lever** | Mostly automatic (heap size flags) | `MaxGCPauseMillis`, heap size | Heap size | `GOGC`, `GOMEMLIMIT` | `gc.set_threshold` / disable | None — code structure |
| **What it fears** | Dropped frames | Unpredictable big-heap pauses | Any pause at scale | Tail latency | Ecosystem breakage | Device pauses/spikes |
| **What it paid** | Engineering complexity; memory for parallelism | Remembered-set memory; humongous-object awkwardness | Load-barrier throughput tax; 64-bit only | Whole-heap marking; fragmentation; assist tax | Constant refcount tax; cycles need a second collector | Cycles leak; refcount traffic |

**The table is the lesson: every "No" and every tax in it is a purchase, not an oversight.**

> **Common misconception:** "Go's GC is more advanced than Java's because it's newer and pauseless-ish." Backwards on both counts. Go's collector is deliberately *less* machinery than G1 or ZGC — no generations, no compaction — because Go's designers judged that simplicity plus concurrency hit their latency goal. Meanwhile ZGC is doing something genuinely harder than Go attempts (concurrent *relocation*). Neither is "more advanced"; they optimized different corners. Ranking collectors without naming a workload is a category error — the whole point of this rung.

## The workflow (copy this)

When you meet any runtime's collector — these five, or one you've never seen — interrogate it with the same six questions. This is the transferable skill; the runtimes above are just worked answers.

1. **Root strategy: counting or tracing (or both)?** If counting: how are cycles handled — a backup tracer (CPython) or programmer discipline (Swift)? If tracing: proceed.
2. **What's the unit of collection?** Whole heap? Semispaces? Regions? Generations? This tells you what a "small" collection can be, and what remembered-set machinery must exist to support it (rung 5's rule: partial collection requires tracking pointers into the part).
3. **Does it move objects — and when is moving allowed?** Never (Go, CPython)? Only during a pause (V8 scavenge, G1 evacuation)? Concurrently (ZGC)? Concurrent moving is the tell that some read-side barrier exists.
4. **What barrier does the mutator pay?** Write barrier (which flavor — insertion, deletion, hybrid, SATB)? Load barrier? Refcount ops? The barrier is the tax every program pays whether or not GC is running — find it and you've found the throughput cost.
5. **Where do the pauses hide?** Every collector stops the world somewhere, even the "pauseless" ones. Find the safepoints: cycle start, mark termination, root scanning, relocation start. Ask what each pause's duration *scales with* (heap size? root-set size? constant?) — that's the difference between G1 and ZGC in one question.
6. **What paces it, and what are the knobs?** What triggers a cycle (allocation volume, heap ratio, pause budget, timer)? What happens when allocation outruns collection (assists, longer pauses, OOM)? Which knobs does the vendor actually expect you to touch?

Answer those six and you understand a collector well enough to predict its production behavior — which is exactly what rung 9 needs.

## Produce the artifact

Build a **runtime collector card file**: one markdown file, six cards (V8, G1, ZGC, Go, CPython, Swift), each card answering the six workflow questions in your own words, plus one line for "what it fears" and one for "what it paid." Rules:

- Write from memory first, then check each card against a primary source (the V8 blog's Orinoco/Trash Talk posts, the Oracle GC tuning guide's G1 and ZGC chapters, the Go GC guide at go.dev, the CPython devguide's GC internals page, Swift's ARC documentation) and mark every correction you had to make — the corrections are the study signal.
- Each card must fit on half a screen. If it doesn't, you're describing, not distilling.
- Finish with a seventh card for a runtime *not* covered here (good candidates: .NET's collector, Ruby's, or JavaScriptCore's) filled in entirely from that runtime's own documentation, using the six questions cold. That seventh card is the proof the workflow transferred.

## Pitfalls

- **Assuming "GC'd language" tells you anything specific.** "Java has GC" and "Python has GC" name almost disjoint mechanisms. Tuning advice, leak behavior, and pause characteristics do not transfer between runtimes — only the vocabulary does.
- **Transplanting tuning folklore across collectors.** Survivor-ratio tricks from the old parallel JVM collector are irrelevant-to-harmful on G1, which wants a pause target and heap size. `GOGC` intuitions don't map to `MaxGCPauseMillis`. Tune the collector you have.
- **Believing "concurrent" means "free."** Every concurrent design on this tour pays a mutator tax: V8 and Go pay write barriers, ZGC pays load barriers, Go additionally drafts allocating goroutines as assistants. Concurrency relocates cost from pauses into throughput; it never deletes it.
- **Forgetting Python has *two* collectors.** `gc.disable()` turns off the cycle detector only — refcounting continues untouched. Teams "disable GC" for latency and are then baffled that (a) memory is mostly fine and (b) cyclic structures slowly leak. Both follow directly from the two-mechanism design.
- **Treating `weak` vs `unowned` (or Swift cycles generally) as trivia.** A retained closure cycle in a view controller is the canonical real-world iOS leak; this is rung-3 theory with a crash reporter attached.
- **Reading vendor pause claims as workload guarantees.** "Sub-millisecond pauses" describes the collector's stop-the-world phases under the vendor's assumptions, not your p99 — mutator taxes, assists, and allocation stalls all live outside the "pause" statistic.

## Terms used

- **Orinoco** — V8's project name for its mostly parallel and concurrent GC architecture (parallel scavenger, incremental/concurrent marking, concurrent sweeping).
- **Scavenger** — V8's semispace copying collector for the young generation.
- **Region** — fixed-size heap chunk in G1/ZGC; the unit of evacuation and liveness accounting.
- **Mixed collection** — a G1 pause that evacuates young regions plus the most garbage-dense old regions.
- **Pause-time target** — G1's contract knob (`MaxGCPauseMillis`); a goal the collector sizes its work to meet, not a guarantee.
- **Humongous object** — G1's term for an object spanning half a region or more, allocated in dedicated contiguous regions.
- **Colored pointer** — ZGC technique: metadata bits stored in the 64-bit pointer itself recording its GC-phase state.
- **Load barrier** — a check on every reference *load* (vs write barriers on stores); ZGC's slow path heals stale pointers, enabling concurrent relocation.
- **Hybrid write barrier** — Go's combined deletion + insertion barrier (Go 1.8+) that eliminates end-of-cycle stack re-scanning.
- **Pacer** — Go's controller that schedules GC cycles against the allocation rate and `GOGC`/`GOMEMLIMIT` goals.
- **Mutator assist** — Go mechanism drafting an allocating goroutine to perform marking work when allocation outpaces the collector.
- **Escape analysis** — compiler proof that an object doesn't outlive its function, allowing stack allocation; shrinks Go's heap demographics.
- **Cycle detector (CPython)** — the tracing pass in the `gc` module that finds groups of container objects reachable only from each other.
- **Immortal object** — CPython object (PEP 683) whose refcount is a never-updated sentinel (e.g., `None`).
- **ARC** — Automatic Reference Counting; compiler-inserted retain/release in Swift/Objective-C.
- **`weak` / `unowned`** — Swift non-owning references: `weak` is optional and zeroes on target dealloc; `unowned` is non-optional and traps if used after target dealloc.

## Going deeper

- *The Garbage Collection Handbook* (Jones, Hosking, Moss) — the chapters on real-world collectors and on concurrent copying map directly onto G1 and ZGC; read them with this lesson's six questions in hand.
- V8 blog: the "Orinoco: young generation garbage collection" and "Trash talk: the Orinoco garbage collector" posts — the primary sources for the V8 section.
- Oracle's *HotSpot Virtual Machine Garbage Collection Tuning Guide* — the G1 and ZGC chapters are the authoritative descriptions of both collectors' phases and knobs.
- *A Guide to the Go Garbage Collector* (go.dev/doc/gc-guide) — the official mental model for the pacer, `GOGC`, `GOMEMLIMIT`, and assists.
- CPython Developer's Guide, "Garbage collector design" — the actual algorithm of the cycle detector, including how it partitions cyclic garbage.
- Swift documentation, "Automatic Reference Counting" — the canonical treatment of strong/weak/unowned and closure capture lists.

## Check yourself

1. ZGC uses load barriers where V8, G1, and Go use write barriers. What capability do load barriers buy that write barriers cannot, and what ongoing cost do they impose?
2. Go's collector is non-generational and non-compacting. Name two properties of Go (language or compiler) that make this less costly than it would be for the JVM, and name the price Go still pays on large stable heaps.
3. CPython "generations" and JVM "generations" share a name. What job does each do, and why does CPython's version never move an object?
4. A junior engineer proposes copying their JVM tuning flags (`MaxGCPauseMillis=50`) into a Go service's environment. Walk through which of the six workflow questions expose why this is a category error, and name the Go knobs that actually exist.
5. In Swift, when do you reach for `weak` vs `unowned`, and what happens in each case if the referenced object deallocates first?

<details><summary>Answers</summary>

1. Load barriers intercept every reference *load*, so the mutator can never observe a stale pointer — the barrier heals relocated references on the spot. That's what allows ZGC to *move objects concurrently* with running mutators, the one operation write-barrier collectors must stop the world for. The cost: a check on every heap reference load, a permanent single-digit-percent-class throughput tax paid whether or not a GC cycle is active (plus the requirement of 64-bit pointers for the color bits).
2. (a) Escape analysis stack-allocates many short-lived objects, so the "dies young" population often never reaches the heap; (b) real value types (structs, arrays of structs) mean far fewer, chunkier heap allocations than Java's everything-is-an-object-reference model. The remaining price: every GC cycle must mark the entire live heap, so a program with a large stable heap and a high allocation rate burns more CPU on repeated full marking than a generational collector would — plus fragmentation, since nothing compacts.
3. JVM generations exist to *collect the nursery cheaply* — copying collection over a small space where most objects are dead, with remembered sets tracking old-to-young pointers. CPython's generations exist only to *amortize the cost of cycle detection* — young container objects are scanned for cycles more often than old ones. CPython's pass never moves objects because refcounting is the primary mechanism and the C API hands out raw object pointers; moving an object would invalidate every pointer C extensions hold.
4. Question 1 (Go traces, but so does the JVM — no error yet), question 2 (no generations, so no young/old sizing to influence), question 5 (Go's pauses are already two tiny fixed phases; there is no pause-length dial because pause length isn't the variable Go exposes), and question 6 (Go's pacer is driven by heap-growth ratio, not a time budget). The knobs that exist: `GOGC` (heap growth between cycles) and `GOMEMLIMIT` (soft memory ceiling).
5. Use `weak` when the target can die independently of the referrer: the reference is optional and automatically becomes `nil` when the target deallocates (delegate pattern). Use `unowned` when the target is guaranteed to outlive the referrer: it's non-optional, and if that guarantee is violated, accessing it after deallocation traps — a deliberate crash rather than a silent nil.

</details>

## TL;DR

- One parts catalog (rungs 3-7), five different machines — each runtime's collector is engineered against one feared pause.
- **V8 Orinoco:** generational; parallel semispace scavenger for the nursery, incremental/concurrent mark + concurrent sweep for the old gen — the mission is getting GC off the browser's main thread.
- **JVM G1:** heap chopped into regions with logical generations; concurrent marking plus garbage-first mixed evacuations sized to a user-declared pause-time target (default goal 200 ms).
- **JVM ZGC:** colored pointers + load barriers let it mark *and relocate* concurrently; pauses are tiny and don't scale with heap size; the bill is a per-load throughput tax.
- **Go:** deliberately non-generational, non-moving, concurrent tricolor with a hybrid write barrier, two sub-millisecond STW phases, and a pacer (`GOGC`/`GOMEMLIMIT`) that drafts allocators as assists under pressure.
- **CPython:** refcounting does the daily work (immediate, deterministic); a generational *cycle detector* mops up what refcounting structurally cannot; `gc.disable()` only turns off the mop.
- **Swift ARC:** compile-time retain/release, zero tracing, zero pauses, deterministic `deinit` — and cycles leak unless you break them with `weak` (optional, zeroing) or `unowned` (non-optional, traps).
- Concurrency never deletes GC cost; it converts pause time into mutator taxes (write barriers, load barriers, assists).
- To understand any collector: root strategy, unit of collection, does-it-move, which barrier, where the pauses hide, what paces it.
- Tuning advice does not transfer between collectors — only the questions do.
