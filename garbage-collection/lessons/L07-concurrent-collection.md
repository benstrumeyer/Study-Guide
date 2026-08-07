# Concurrent and Parallel Collection
> How collectors moved off the critical path: marking and sweeping on other threads while your program runs, the two barrier philosophies (snapshot-at-the-beginning vs incremental update) that make it safe, and why "pauseless" collectors still stop the world.

**Tier:** 7/10 - Concurrent Collection | **Lesson handle:** `concurrent-collection`

## Intuition

The handle for this rung: *concurrent GC is repainting the office while everyone keeps working — you'll repaint a few walls people just dirtied (floating garbage), but nobody has to go home.*

Unpack that. A stop-the-world collector sends everyone home, repaints, and lets them back in — clean result, but the whole office loses an afternoon. Lesson 6's incremental collector paints in fifteen-minute bursts between meetings: nobody loses a whole afternoon, but everyone still stops repeatedly, and the total interruption is roughly the same paint job chopped up and handed back to the same people.

A **concurrent** collector hires a separate painting crew. The workers keep working; the painters paint around them. This is a genuinely different deal, and it has three consequences the metaphor captures precisely:

1. **Somebody has to coordinate.** A painter and a worker can't touch the same wall at the same instant without rules. In GC terms: the mutator and the collector race on the same object graph, and the write barrier — now doing double duty — is the coordination protocol.
2. **You'll do some wasted work.** A worker scuffs a wall the painters already finished. The painters won't circle back this pass; the scuff waits for the next repaint. In GC terms: objects that die *after* marking has passed them survive until the next cycle. That's **floating garbage**, and it's not a bug — it's the rent you pay for concurrency.
3. **You still need everyone to hold still occasionally.** Even the best crew needs the office empty for a few minutes to photograph the layout before starting and to do a final walkthrough at the end. In GC terms: even "concurrent" and "pauseless" collectors take brief stop-the-world pauses at cycle boundaries. The engineering achievement is making those pauses short and — critically — *independent of heap size*, not making them vanish.

And one consequence the metaphor almost hides: the painters must **keep up**. If workers dirty walls faster than the crew paints, the building degrades no matter how clever the schedule. A concurrent collector that falls behind the allocation rate runs out of free memory mid-cycle, and then it has no choice but to stop everything and finish the old way. Pacing the collector against the allocation rate is where concurrent GC stops being an algorithms problem and becomes a control-systems problem.

## What's actually happening

### Parallel vs incremental vs concurrent — who runs, and when

These three words get muddled constantly, including in vendor documentation. They answer two different questions: *is the mutator running during collection work?* and *how many threads do collection work?*

| Style | Mutator during GC work | GC threads | What it buys you | What it costs |
|---|---|---|---|---|
| **Serial stop-the-world** | Stopped | 1 | Simplicity; minimal barrier machinery | Pauses grow with live set |
| **Parallel (stop-the-world)** | Stopped | Many | Same pause *work*, divided across cores — shorter wall-clock pauses | Still stops the world; pause still scales with live set, just divided |
| **Incremental** | Interleaved (runs *between* GC slices, never *during* one) | Work done in slices, typically on the mutator's thread | One big pause becomes many small ones | Total overhead similar or higher; needs write barriers (lesson 6) |
| **Concurrent** | Running *simultaneously with* GC work | 1+ dedicated GC threads | Mutator barely stops; pauses shrink toward cycle-boundary bookkeeping | Barriers on the hot path, floating garbage, CPU stolen from the app, pacing risk |

**Parallel and concurrent are orthogonal axes — parallel means many GC threads, concurrent means GC work overlaps mutator execution — and real collectors mix both.**

The combinations matter because production collectors are hybrids. A modern collector might use a *parallel* stop-the-world scavenge for the nursery (many GC threads, mutator paused — nursery pauses are short anyway, and copying collection is awkward to run under a racing mutator), *concurrent* marking for the old generation (dedicated GC threads racing the mutator), and *incremental* marking steps on the mutator's own thread as a helper when the dedicated threads fall behind. When V8's team described the Orinoco project on the V8 blog, the goal was exactly this blend — a mostly parallel and concurrent collector — taking the pieces of the old monolithic pause and moving each one off the main thread by whatever technique fit it. You'll meet the specific machines (Orinoco, G1, ZGC, Go's collector) in lesson 8; this lesson is the parts catalog they're all built from.

One distinction worth pinning down for reading papers: **on-the-fly** collection, in the literature (the Jones/Hosking/Moss Handbook uses it this way), means mutator threads are never *all* stopped simultaneously — the collector reaches agreement with them one at a time via "ragged" handshakes. Most collectors billed as concurrent still have at least one instant where every mutator thread is simultaneously paused. In casual usage, "concurrent" covers the whole family.

### The anatomy of a concurrent cycle

A concurrent mark-sweep cycle, in its classic shape, looks like this. This is the skeleton behind the JVM's historical CMS collector, Go's collector, and the concurrent-marking phase of G1, ZGC, Shenandoah, and V8's major GC — details differ per runtime, the skeleton doesn't.

```mermaid
sequenceDiagram
    participant M as Mutator threads
    participant C as GC threads
    Note over M,C: Phase 1 — Initial mark (STW, brief)
    M->>M: paused at safepoint
    C->>C: scan roots, gray them
    Note over M,C: Phase 2 — Concurrent mark
    M->>M: running (write barriers active)
    C->>C: drain gray set, trace the heap
    M-->>C: barriers record concurrent pointer writes
    Note over M,C: Phase 3 — Final mark / remark (STW, brief)
    M->>M: paused at safepoint
    C->>C: drain barrier backlog + remaining gray, rescan roots
    Note over M,C: Phase 4 — Concurrent sweep
    M->>M: running and allocating
    C->>C: return white space to free lists
```

**The mutator only stops at the two thin bookends — root scanning and termination — while the heavy tracing and sweeping happen alongside it.**

Walk the phases:

**Phase 1 — initial mark (stop-the-world).** The collector needs a consistent starting point: the root set. Stacks and registers are being mutated constantly and (in most runtimes) have no write barriers on them — barriering every local-variable write would be ruinous. So the collector briefly stops all mutator threads, scans their stacks, registers, and globals, and grays the directly-referenced objects. This pause is proportional to the root set (stack depths, number of threads, globals), *not* to the heap — which is why it can stay short even on enormous heaps.

**Phase 2 — concurrent mark.** Dedicated GC threads drain the gray work list exactly as in lesson 6's loop — pick a gray object, scan its fields, gray its white referents, blacken it — while the mutator runs at full speed with write barriers active. Everything you learned about the tricolor invariant applies, with one escalation: in lesson 6 the mutator and collector *took turns*; now they genuinely race. That means the gray work list must be a thread-safe structure (typically per-thread mark stacks or deques with work stealing, so multiple marking threads can also parallelize among themselves), and the barrier's records must be safely visible to marking threads. The correctness argument is the same tricolor argument — which is why lesson 6 came first.

**Phase 3 — final mark / remark (stop-the-world).** Marking cannot terminate while the mutator keeps generating barrier work: every pointer write may add to the collector's to-do pile, so "the gray set is empty" is a moving target. Concurrent collectors resolve this with a second brief pause: stop the mutators, process whatever backlog the barriers accumulated, rescan the roots (which have changed since phase 1 — stacks are unbarriered), and drain the gray set to empty with no one adding to it. *Now* white really means unreachable-at-the-relevant-moment, and the cycle can move on. Much of concurrent-GC engineering is about keeping this pause small — doing as much barrier-backlog processing concurrently as possible so the final pause is just a short confirmation, not a catch-up marathon.

**Phase 4 — concurrent sweep.** Sweeping is the easy phase to make concurrent, because sweeping only touches *white* objects — objects the mutator, by definition of the just-finished mark, cannot reach and therefore cannot touch. The GC threads walk the heap returning white space to free lists while the mutator runs. The one coordination point is the allocator: the mutator is allocating from the same free lists the sweeper is refilling, so the allocator and sweeper synchronize (or the allocator sweeps a chunk itself on demand — "lazy sweeping").

Note what this classic shape does *not* move objects. Concurrent *compaction* — relocating live objects while the mutator holds pointers to them — is a harder problem requiring read barriers or similar machinery, and it's the signature trick of collectors like ZGC and Shenandoah. Lesson 8 covers it; here, know that "concurrent mark-sweep" is the baseline and "concurrent copying/compaction" is the advanced tier.

### Two barrier philosophies: snapshot-at-the-beginning vs incremental update

Lesson 6 gave you the disaster condition: the collector loses a live object only if (1) a pointer to a white object is stored into a black object, **and** (2) all paths from gray objects to that white object are destroyed. A write barrier must prevent the conjunction. There are two schools, and they differ in *which* half of the conjunction they attack. This choice ripples through everything: how much floating garbage you get, what the termination pause looks like, and how newly allocated objects are treated.

**Incremental update (attacks condition 1).** When the mutator stores a pointer into an object, the barrier checks for the dangerous shape — a black object receiving a pointer to a white object — and repairs it, typically by graying the white target (Dijkstra-style) or by re-graying the black source so it gets rescanned (Steele-style). The philosophy: *keep the strong tricolor invariant true at all times.* No black→white edge is ever allowed to persist.

- Consequence for precision: an object that becomes unreachable *during* the cycle can still be collected *in* that cycle, as long as marking never reached it. Incremental update chases the *current* state of the graph — it collects more garbage per cycle.
- Consequence for termination: the current graph keeps changing, so late barrier activity keeps feeding the gray set, and the final remark pause has real work to do. Historically, collectors in this family (the JVM's CMS was the canonical example) could see remark pauses grow when mutators were busy during the mark.

**Snapshot-at-the-beginning, SATB (attacks condition 2).** The barrier fires when the mutator *overwrites* a pointer field, and it records the **old value** — the pointer that's about to be destroyed — graying that old target. The philosophy: *promise to mark everything that was reachable at the instant the cycle began* (the "snapshot"). Deletion is the only way a path from gray to a white object can be destroyed; if every deleted pointer's target gets grayed, no path in the snapshot is ever truly lost. Condition 2 becomes impossible, so the conjunction can't happen. This maintains what the literature calls the **weak tricolor invariant**: black→white edges are tolerated, as long as every white object reachable from black is also still reachable from some gray path — which SATB guarantees by construction, since the snapshot's paths are preserved in mark-state form.

- Consequence for precision: an object reachable at the snapshot but dropped mid-cycle is *still marked live this cycle*. SATB systematically generates more floating garbage than incremental update.
- Consequence for termination: the snapshot is a fixed target — nothing the mutator does can grow it. New pointer writes to already-live objects don't create new marking obligations against the snapshot. Termination is cleaner, and the remark pause is more predictable. This predictability is why G1 chose SATB.
- Consequence for allocation: objects allocated during the cycle didn't exist at the snapshot — so SATB collectors typically allocate them **black** (marked live), deferring any judgment to the next cycle. More floating garbage again, but simple and safe. ("Allocate black during marking" is common in incremental-update collectors too, but in SATB it falls directly out of the snapshot logic.)

```mermaid
flowchart TD
    W[Mutator writes obj.field = ptr] --> Q{Which barrier school?}
    Q -->|Incremental update| IU[Look at the NEW pointer being stored]
    IU --> IU2{Storing white into black?}
    IU2 -->|yes| IU3[Gray the white target - or re-gray the black source]
    IU2 -->|no| DONE1[No GC work]
    Q -->|SATB| SB[Look at the OLD pointer being overwritten]
    SB --> SB2{Old target unmarked, mark phase active?}
    SB2 -->|yes| SB3[Gray the old target - snapshot preserved]
    SB2 -->|no| DONE2[No GC work]
```

**Incremental update guards what you INSERT (no hidden black→white edge); SATB guards what you DELETE (no snapshot path silently severed).**

A useful mnemonic: incremental update is a *pessimist about insertions* — "that new edge might be hiding a live object behind black." SATB is a *pessimist about deletions* — "that edge you're cutting might be the last gray-reachable path to something." Either pessimism alone breaks the disaster conjunction.

Real systems complicate the taxonomy — Go's collector, for instance, has used a hybrid barrier combining a deletion-style barrier with an insertion-style one, precisely to avoid rescanning mutator stacks at termination — but every design you'll meet is legible as a point on this axis once you know the two poles.

### Floating garbage — the honest cost

Define it precisely: **floating garbage is memory that is unreachable by the end of a collection cycle but survives it anyway**, to be reclaimed only in a *later* cycle.

Where it comes from, in increasing order of subtlety:

1. **Died after marking passed it.** Object X was live when the marker scanned it (blackened it), then the mutator dropped its last reference. Marking never revisits black. X survives the cycle. Every concurrent (and incremental) collector has this — unavoidable.
2. **Allocated black during the cycle.** Objects allocated mid-cycle are typically marked live without evidence. Anything that dies before the cycle ends still survives it.
3. **SATB's snapshot conservatism.** Everything reachable at the snapshot is kept, even if dropped one instruction after the cycle began. This is category 1 generalized from "marking passed it" to "the snapshot included it," and it's why SATB floats more than incremental update.

Why you should care operationally: floating garbage inflates the *apparent* live set. Heap-occupancy readings taken between cycles overstate true liveness; heap sizing must leave slack for it; and a heap-usage graph in a concurrent-GC runtime shows a sawtooth whose peaks include float. It is self-correcting — the next cycle collects last cycle's float (its objects are white at the next cycle's start and nothing re-marks them) — so float is a one-cycle lag, not a leak. But in a heap sized too tight, that lag is exactly the slack you don't have.

> **Common misconception:** "A concurrent collector reclaims garbage faster than a stop-the-world collector, because it's always running." Backwards, on both counts. Per cycle, a concurrent collector reclaims *less* (floating garbage survives) and *spends more total CPU* doing it (barriers on every mutator pointer write, synchronization on the mark state, GC threads competing with the app for cores). What it buys is not speed or efficiency — it's the *shape* of the cost: paid smoothly alongside execution instead of in lumps of latency. Concurrent GC is a latency product purchased with throughput and memory. If all you care about is total work done per CPU-hour — a batch job — stop-the-world parallel collection is usually the better bargain.

### Safepoints — how you stop the world at all

Everything above says "stop the mutator threads" as if that were a primitive. It isn't. You cannot preempt a thread at an arbitrary machine instruction and safely scan its stack: at a random instruction, the thread might be halfway through a pointer store, holding an object reference only in a register the runtime has no map for, or mid-way through a barrier itself.

A **safepoint** is a program point where the runtime *does* have a complete, precise account of the thread's state — where every stack slot and register that holds a pointer is known (via compiler-emitted stack maps / oop maps), and no GC-sensitive operation is half-finished. Compiled code is peppered with safepoint *polls*: cheap checks (a flag test, or a load from a page the runtime can make inaccessible so the poll traps) placed at method entries/exits and loop back-edges. To stop the world, the runtime raises the flag; each thread runs until its next poll and parks itself; when *all* threads have parked, the world is stopped.

Two operational consequences worth carrying into lesson 9:

- **Time-to-safepoint is part of your pause, and it's governed by the slowest thread.** The pause clock effectively starts when the flag goes up, but the work can't start until the *last* thread parks. A long-running loop that the compiler didn't put a poll in (historically: certain counted loops), a thread stuck in a long runtime operation, or a page-fault storm can make "a 1 ms pause" take much longer wall-clock than the GC work itself. When you see mysterious pause outliers in production, "slow to reach safepoint" is a standard suspect — distinct from "GC did a lot of work."
- **Safepoints are why root scanning can be precise.** The stack maps that exist at safepoints are what let the collector treat stacks as exact root sets (lesson 2) rather than conservatively guessing which words are pointers.

Threads executing *native* code (outside the managed runtime) are typically treated as already-at-safepoint — they can't touch the managed heap without going through a boundary that checks the flag on the way back in.

### Why "concurrent" still means "briefly stopped"

Assemble the pieces and you can now answer the interview-grade question: *if the collector is concurrent, why does it pause at all?* Because a handful of jobs are disproportionately painful to do under a racing mutator, and doing them in a short pause is the better trade:

1. **Root-set capture.** Stacks and registers are unbarriered and mutate at machine speed. Scanning them under the mutator would require barriering local variable writes — a cost no mainstream runtime accepts wholesale. So: stop, scan, go. (Advanced designs shrink even this — e.g., scanning each thread's stack in its own tiny per-thread pause, or Go's approach of treating stacks with extra barrier machinery — but some synchronization point per thread remains.)
2. **Termination agreement.** "Marking is finished" must be decided at an instant when no one is adding work. A brief pause makes that instant exist.
3. **Phase flips.** Turning barriers on and off, flipping allocation color, swapping which structures the allocator uses — these are global mode changes; every thread must observe them before anyone proceeds. Safepoints are the mechanism.

The measure of a concurrent collector is therefore not "does it pause" — they all do — but **what its pauses are proportional to**. The stop-the-world classics of lesson 4 pause proportional to the live heap. The concurrent skeleton above pauses proportional to roots plus barrier backlog. The frontier designs of lesson 8 (ZGC-class collectors) push pauses toward being proportional to essentially just thread count — which is what "sub-millisecond pauses on a huge heap" actually means. Same trick every time: find what the pause scales with, and move that work out of the pause.

### Pacing — racing the allocation rate

A stop-the-world collector never worries about *when* to collect being a safety issue: run out of memory, collect, done. A concurrent collector has a genuinely new failure mode: **it can lose the race.** A cycle started at 70% heap occupancy takes real wall-clock time to finish, and the mutator allocates throughout. If the heap fills before marking and sweeping complete, the collector must fall back to making the mutator wait — a full stop-the-world collection (the JVM's CMS called this a *concurrent mode failure*; in Go the pacer instead makes allocating goroutines do "mark assist" work, throttling allocation to help marking finish). Either way, the latency promise is broken precisely when the application is busiest — the worst possible moment.

So every concurrent collector contains a **pacer**: a feedback controller deciding when to start cycles and how hard to push them. Its inputs and levers:

- **Start trigger.** Begin the cycle early enough that, at the current allocation rate, marking finishes before the heap fills. Start too late: concurrent mode failure. Start too early: cycles run back-to-back, burning CPU and generating float for no benefit. Runtimes expose this as a tunable (an occupancy threshold to initiate marking, or a target heap-growth ratio like Go's `GOGC`), usually with adaptive estimation of allocation rate and marking speed layered on top.
- **GC CPU share.** More marking threads finish sooner but steal cores from the app.
- **Mutator assists / throttling.** If the mutator out-allocates the collector, make allocation itself pay: each allocation performs a bit of marking work, proportional to how far behind the collector is. This closes the loop — the aggressor funds the defense — at the cost of shifting latency back onto allocation-heavy mutator paths (which is where it shows up in profiles: allocation suddenly "gets slower" during GC).
- **Headroom.** Ultimately, allocation rate versus heap slack is the fundamental constraint. A concurrent collector in a tight heap under a high allocation rate cannot be tuned into health; it can only choose which failure to exhibit. The durable fixes are more heap or less allocation — a preview of lesson 9's diagnosis work and lesson 10's triangle.

The pacing view also explains a phrase you'll meet in every GC discussion: **allocation pressure**. It's the demand side of the race. Two services with identical live sets but different allocation rates present completely different GC profiles — the high-allocation one starts cycles more often, floats more garbage, spends more CPU on barriers and assists, and lives closer to the fallback cliff.

## The workflow (copy this)

When you evaluate any collector described as "concurrent," "low-pause," or "pauseless" — in a runtime's docs, a conference talk, or a design review — run this interrogation. It works on every collector ever built, because it's derived from the invariants, not from any product.

1. **Classify the phases.** For each phase (root scan, mark, remark, sweep/reclaim, compact if any): is it stop-the-world, incremental, concurrent, parallel, or a mix? Write the row out. Any phase not mentioned in the marketing is usually the stop-the-world one. → *verify: you can name where every one of the four skeleton phases happens, and who runs during each.*
2. **Find the pauses and ask what they scale with.** Roots? Barrier backlog? Thread count? Live set (red flag for "low-pause" claims)? Heap size (bigger red flag)? → *verify: for each pause, you can complete the sentence "this pause grows when ___ grows."*
3. **Identify the barrier school.** Does the write barrier act on the new value being stored (incremental update) or the old value being overwritten (SATB/deletion), or both (hybrid)? Then check the two corollaries: how are objects allocated during marking colored, and what does the termination/remark phase have to re-examine? → *verify: your barrier answer predicts the remark behavior and allocation color, and the docs agree.*
4. **Locate the floating garbage and the fallback.** How much float does the design imply (SATB + allocate-black floats most)? And what happens when the collector loses the pacing race — full STW fallback, allocation throttling/assists, or out-of-memory? → *verify: you can state the worst-case behavior under allocation spike, not just the happy path.*
5. **Price the throughput bill.** Barriers on the mutator's pointer writes, GC threads competing for cores, assists on allocation paths, float inflating the heap. Ask: for *this* workload (latency-sensitive service vs batch), is the bill worth paying? → *verify: you can articulate which workload should NOT use this collector.*

This five-step interrogation is exactly what you'll apply runtime-by-runtime in lesson 8 — doing it yourself first is the point of this rung.

## Produce the artifact

Build a one-page **concurrent-cycle trace** by hand. No code required — this is a paper exercise that forces every concept in the lesson through your fingers.

Set up a tiny heap: roots R1, R2; objects A, B, C, D, E with edges R1→A, A→B, B→C, R2→D, D→E. Now trace a full concurrent cycle in a table with columns: **step | who runs (mutator/GC) | action | colors of A–E | gray set | barrier log | float?**

Script the mutator to be maximally hostile, interleaved with GC steps:

1. Initial mark (STW): roots scanned — A, D gray.
2. GC: scan A (B grays, A blackens).
3. Mutator: writes A→E and deletes D→E (the lesson-6 disaster shape, now under true concurrency).
4. GC: scan D — record what happens under (a) an incremental-update barrier and (b) a SATB barrier. Run the table twice, once per school.
5. Mutator: allocates F, stores B→F. Apply your allocation-color rule.
6. Mutator: deletes B→C (C was already... check its color when this happens).
7. Final mark (STW): drain backlog. List exactly what survives, in each school.
8. Identify every surviving-but-dead object and label *why* it floated (died-after-black? allocated-black? snapshot conservatism?).

Done correctly, the two runs give different survivor sets — same program, same heap, different barrier philosophy — and every difference is attributable to a specific rule. Finish with three sentences at the bottom of the page: (1) which pause in your trace scaled with roots and which with barrier backlog, (2) which school floated more and why, (3) what would have happened in step 3 with no barrier at all. If you can write those three sentences without looking back at the lesson, rung 7 is yours.

## Pitfalls

- **Conflating parallel with concurrent.** "Parallel GC" in most runtime documentation means *stop-the-world with many GC threads*. If you enable a parallel collector expecting your pauses to overlap with execution, you've bought the wrong product. Always ask: is the mutator running during this work?
- **Reading "concurrent" as "free."** Barriers tax every pointer write, GC threads take cores, assists tax allocation, float taxes the heap. Teams migrating a throughput-bound batch workload to a low-latency collector and finding it *slower* are rediscovering this lesson.
- **Sizing the heap to the live set.** A concurrent collector needs headroom: room for float *and* room for everything allocated during a cycle. Size to the live set alone and you'll live in fallback pauses while a dashboard insists memory is "fine."
- **Blaming GC work for pauses that are time-to-safepoint.** If pause telemetry says 40 ms but GC work accounts for 2, the other 38 were likely spent waiting for the slowest thread to reach a safepoint poll. Different problem, different fix (and lesson 9 shows you where runtimes report it).
- **Assuming the remark pause is fixed-cost.** Under incremental-update barriers especially, remark work scales with how much the mutator wrote during marking. A load spike during a cycle can balloon the "brief" pause. If your latency budget hinges on remark, know your barrier school.
- **Forgetting the fallback exists.** Every concurrent collector has a plan B for losing the pacing race, and plan B is always some flavor of "the mutator waits." Load-test the allocation spike, not just the steady state — the fallback fires exactly when traffic peaks.
- **Treating float as a leak.** Heap not returning to the old baseline right after a cycle is expected — last cycle's float clears next cycle. A leak is monotonic growth across *many* cycles (lesson 9's territory). Diagnose over multiple cycles, never one.

## Terms used

- **Concurrent collection** — GC work performed by collector threads *while* mutator threads execute.
- **Parallel collection** — GC work divided across multiple GC threads; orthogonal to concurrency (often stop-the-world).
- **Incremental collection** — GC work sliced into small bounded steps interleaved with mutator execution on the same thread(s).
- **On-the-fly collection** — concurrent collection with no instant where all mutator threads are simultaneously stopped; uses per-thread ("ragged") handshakes.
- **Mutator** — the application program, seen from the collector's perspective (it mutates the object graph).
- **Snapshot-at-the-beginning (SATB)** — barrier strategy that grays the *old* target of every overwritten pointer, guaranteeing everything reachable at cycle start gets marked.
- **Incremental update** — barrier strategy that reacts to *new* pointer stores, repairing black→white edges as they're created.
- **Strong / weak tricolor invariant** — strong: no black→white edge exists; weak: black→white edges allowed if every such white object remains gray-protected (reachable from gray). Incremental update maintains strong; SATB maintains weak.
- **Floating garbage** — objects unreachable by cycle end that nonetheless survive the cycle, reclaimed later.
- **Allocate-black** — coloring objects allocated during marking as live without tracing them; they're judged next cycle.
- **Safepoint** — a program point with exact runtime metadata (stack maps) where a thread can be safely paused and scanned; reached via compiled-in polls.
- **Time-to-safepoint** — wall-clock delay between requesting a stop and the last thread actually parking; hidden component of pause times.
- **Remark / final mark** — the brief STW phase that drains barrier backlog and terminates marking.
- **Pacer** — the controller that schedules cycle start and GC effort against the measured allocation rate.
- **Mutator assist** — making allocating threads perform marking work when the collector falls behind; throttles allocation to protect the cycle.
- **Concurrent mode failure** — the fallback when a concurrent cycle loses the race with allocation and the runtime resorts to a stop-the-world collection (CMS-era term; the failure mode is universal).
- **Allocation pressure** — the rate of new allocation, i.e., the demand side of the pacing race.

## Going deeper

- Jones, Hosking, Moss — *The Garbage Collection Handbook*: the chapters on incremental and concurrent collection formalize everything here — barrier taxonomies (insertion vs deletion), the strong/weak invariant treatment, on-the-fly collection, and handshake protocols. Read the barrier-taxonomy material after doing the artifact exercise; it will land twice as hard.
- The V8 blog's Orinoco post ("Trash talk: the Orinoco garbage collector") — a readable case study of exactly this lesson's moves: which phases went parallel, which went concurrent, which stayed on the main thread, and why.
- Dijkstra et al., "On-the-Fly Garbage Collection: An Exercise in Cooperation" — the 1970s origin of concurrent marking correctness; short, and the tricolor reasoning is recognizably lesson 6+7.
- Yuasa's snapshot-at-the-beginning paper ("Real-time garbage collection on general-purpose machines") — where the SATB deletion barrier comes from; the Handbook's summary suffices if the original is hard to source.
- Go's GC design documents and GopherCon talks by the Go GC team (Hudson's "Journey" talks) — a modern, unusually transparent account of barrier-hybrid choices and pacer design in a shipping runtime.
- HotSpot GC tuning documentation for G1 — vendor-grade description of SATB in production, remark behavior, and what the tunables actually control. Preview for lessons 8 and 9.

## Check yourself

1. Parallel, incremental, concurrent: which question does each answer, and why can a single collector legitimately be all three at once?
2. A concurrent collector takes two stop-the-world pauses in its classic cycle. What is each pause *for*, and what does each pause's duration scale with?
3. State the philosophical difference between SATB and incremental-update barriers in one sentence each. Which condition of the two-part disaster conjunction does each destroy?
4. Why does SATB systematically produce more floating garbage than incremental update — and why is floating garbage self-correcting rather than a leak?
5. Your service's latency SLO is fine all day but explodes during the morning traffic spike, with logs showing occasional long full-heap pauses from a concurrent collector. Using this lesson's vocabulary, what is happening and what are the two durable classes of fix?

<details><summary>Answers</summary>

1. Parallel answers "how many GC threads do the work?" (many, but the mutator may be stopped). Concurrent answers "does GC work overlap mutator execution?" Incremental answers "is the work sliced into bounded steps interleaved with the mutator?" They're independent axes, so one collector can use a parallel STW nursery scavenge, concurrent marking threads for the old generation, and incremental marking steps on the mutator thread — all in the same runtime.

2. **Initial mark** captures the root set: stacks/registers/globals are unbarriered and can't be scanned under a racing mutator, so the world stops briefly; it scales with root-set size (threads, stack depths, globals), not heap size. **Final mark/remark** terminates marking: since mutator writes keep generating barrier work, the collector needs an instant when no work is being added to drain the gray set and backlog to empty; it scales with the barrier backlog (and any root rescanning) — which grows with mutator write activity during the cycle.

3. Incremental update watches *insertions*: when a pointer is stored, it repairs any black→white edge (gray the target or re-gray the source), destroying condition 1 (no hidden pointer behind black) and maintaining the strong invariant. SATB watches *deletions*: when a pointer is overwritten, it grays the old target, preserving every path that existed at the snapshot, destroying condition 2 (no gray-to-white path can be silently lost) and maintaining the weak invariant.

4. SATB commits to marking everything reachable at the *snapshot* — objects dropped one instruction after the cycle starts are still retained, and objects allocated during the cycle are allocated black; incremental update tracks the current graph, so mid-cycle deaths can still be collected if marking hadn't reached them. Float is self-correcting because next cycle those objects start white and nothing re-marks them (they're unreachable), so they're reclaimed exactly one cycle late — a lag, not accumulation.

5. The collector is losing the pacing race during the spike: allocation pressure rises, the cycle can't finish before the heap fills, and the runtime falls back to its plan B — a stop-the-world full collection (concurrent mode failure) or heavy allocation throttling/assists. Durable fixes come in two classes: increase headroom (bigger heap, earlier cycle trigger, more GC CPU) or reduce allocation pressure (allocate less on the hot path). Tuning within a too-tight heap only chooses which failure you get.

</details>

## TL;DR

- Parallel = many GC threads (usually still stop-the-world). Concurrent = GC runs *while* the mutator runs. Incremental = GC sliced into small steps. Orthogonal axes; real collectors mix all three.
- The classic concurrent cycle: brief STW initial mark (roots) → concurrent mark (barriers active) → brief STW remark (drain backlog, terminate) → concurrent sweep (white space only, mutator can't touch it).
- Every "pauseless" collector still pauses; the achievement is making pauses scale with roots/threads/backlog instead of heap or live set. Always ask: *what does the pause scale with?*
- Two barrier schools: **incremental update** grays what you *insert* (kills the hidden black→white edge; strong invariant; less float; heavier remark), **SATB** grays what you *delete* (preserves the cycle-start snapshot; weak invariant; predictable termination; more float).
- **Floating garbage** — dead objects that survive the cycle — is the structural rent of concurrency: died-after-marked, allocated-black, or snapshot-retained. Self-correcting next cycle; not a leak.
- **Safepoints** are where threads can be safely stopped and precisely scanned; time-to-safepoint (slowest thread to park) is a hidden, real component of pause times.
- Concurrent collectors race the allocation rate; a **pacer** decides when to start and how hard to push, and losing the race triggers the fallback (STW full GC or allocation assists) — precisely at peak load.
- Concurrent GC buys latency with throughput, CPU, and heap headroom. For batch/throughput workloads, parallel stop-the-world is often the better bargain.
