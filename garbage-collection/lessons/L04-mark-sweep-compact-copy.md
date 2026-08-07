# Mark-Sweep, Mark-Compact, and Copying
> The three classic tracing collectors — how each one turns "reachable" into "reclaimed," what each costs, and why the shape of your allocator is decided by the shape of your collector.

**Tier:** 4/10 - Tracing Classics | **Lesson handle:** `mark-sweep-compact-copy`

## Intuition

Imagine a warehouse packed with boxes. Some boxes are still needed; most are junk. You know which are needed because Lesson 2 gave you the trick: start from the loading-dock manifest (the roots) and follow every "see box #..." label from box to box. Everything you touch is live. Everything you never touch is garbage.

Fine — you've *identified* the garbage. Now what do you physically do with it? There are exactly three sane options, and they are the three classic tracing collectors:

1. **Mark-sweep:** Walk every shelf and throw out the untouched boxes, leaving the live ones exactly where they sit. Cheap disposal — but your warehouse ends up with live boxes scattered among gaps of every size. Finding a slot for the next big delivery gets slow, and sometimes no single gap is big enough even though the total free space is huge.
2. **Mark-compact:** After marking, slide all the live boxes to one end of the warehouse, shoulder to shoulder. Now the entire rest of the building is one giant empty region. Beautiful for future deliveries — but sliding boxes means physically moving them *and* fixing every label that pointed at their old location.
3. **Copying:** Keep two warehouses and only use one at a time. At collection, carry each live box to the empty warehouse and then declare the old one — junk and all — abandoned in one stroke. You never touch the garbage at all. The catch: you paid for two warehouses to use one.

Every real collector you'll meet in this guide — V8's scavenger, G1's evacuation, Go's sweeper — is one of these three moves, or a hybrid. Lessons 5 through 8 are variations on today's theme. Get these three cold and the rest of the ladder is remixes.

## What's actually happening

All three collectors share the same first phase: **marking**, a graph traversal from the roots (Lesson 2's root set: stacks, registers, globals) that sets a "live" bit on every reachable object. Conceptually:

```
mark():
    worklist = all objects directly referenced by roots
    while worklist not empty:
        obj = worklist.pop()
        if not obj.marked:
            obj.marked = true
            for each reference field in obj:
                worklist.push(field.target)
```

The mark bit lives either in the object's header or in a separate bitmap (a *mark bitmap* — one bit per possible object address, kept off to the side; this matters later for cache behavior and for sweeping without touching objects). Marking cost is proportional to the number of **live** objects and the edges between them — dead objects are never visited during marking, by any of the three collectors.

Where the three diverge is the second phase: what you do once the live set is known.

### Mark-sweep: reclaim in place

**Sweep** is a linear scan over the *entire heap*, live and dead alike. Every unmarked object's memory is returned to a **free list** — a linked data structure of available holes, usually segregated by size class (a list of 16-byte holes, a list of 32-byte holes, etc.). Marked objects get their mark bit cleared for next time and are otherwise untouched.

Two properties fall out immediately:

- **Non-moving.** Objects never change address. This is a huge deal for interoperability: a C extension or FFI caller can hold a raw pointer to an object across a GC and it stays valid. It's a core reason CPython's cycle collector and Go's collector don't move objects.
- **Sweep cost is proportional to heap size, not live size.** You must walk the dead to reclaim them. (A mark bitmap softens this: the sweeper can scan the bitmap and coalesce runs of dead space without reading the objects themselves. Real implementations also often make sweeping *lazy* — the allocator sweeps a little on each allocation instead of all at once — but the total work is the same.)

Allocation under mark-sweep uses the free list: to allocate N bytes, search for a suitable hole (first-fit, best-fit, or segregated-fit by size class). That's more work per allocation than you'd like, and it leads to the disease of the non-moving world:

**Fragmentation.** After many alloc/free cycles, free memory is shredded into holes of awkward sizes. You can have plenty of total free space and still fail a large allocation because no *single* hole is big enough. Fragmentation also wastes cache and TLB reach — live objects are sprayed across many pages, each mostly holes. Non-moving collectors manage fragmentation (size-class segregation, like Go's spans of fixed size classes, contains it well) but can never fully cure it, because the cure is moving.

### Mark-compact: reclaim by sliding

Mark-compact accepts the cost of moving to buy back a clean heap. After marking, it **compacts**: relocates live objects so they sit contiguously at one end of the heap (the classic variant is *sliding compaction*, which preserves allocation order). The rest of the heap becomes one unbroken free region.

The hard part isn't moving the bytes — it's that every pointer *to* a moved object is now wrong. So compaction is really a multi-pass affair. The textbook Lisp-2 style algorithm makes three passes after marking:

1. **Compute new addresses.** Scan the heap; for each live object, calculate where it will land (running sum of live sizes) and record the forwarding address (in the object header or a side table).
2. **Fix references.** Scan roots and all live objects; rewrite every pointer field to the target's forwarding address.
3. **Move.** Slide each live object to its new home.

(Variants exist — table-based, threading (Jonkers/Morris), and modern parallel compactors differ in how they store forwarding info — but "figure out destinations, fix pointers, move" is the invariant shape.)

What you buy:

- **Bump-pointer allocation.** With free space contiguous, allocating is: `result = top; top += size; check limit`. A handful of instructions, trivially inlined by a JIT, no free-list search. This is the fastest allocation scheme that exists, and it's why "allocation is nearly free" in generational runtimes (foreshadowing Lesson 5).
- **Locality.** Sliding compaction keeps objects in allocation order, and objects allocated together tend to be used together — so compaction tends to improve cache behavior.

What you pay: compaction touches every live object multiple times, so a full compacting collection is the most expensive single GC event in most runtimes. That's why real systems compact *rarely and selectively* — e.g., HotSpot's old generation compacts on full GC, and V8's major GC is mark-**sweep** with mark-**compact** applied only when fragmentation warrants it. Mark-compact is the fragmentation cure you keep in the cabinet, not the daily vitamin.

### Copying (semispace): reclaim by evacuation

Cheney's copying collector splits the heap into two halves: **from-space** and **to-space**. The mutator allocates by bump pointer in from-space. When it fills, the collector:

1. Copies every object directly referenced by roots into to-space, leaving behind a **forwarding pointer** at the old location (so if the same object is reached again via another path, you don't copy it twice — you just use the forwarding pointer).
2. Scans to-space itself as the worklist (**Cheney's algorithm**): a `scan` pointer chases a `free` pointer through to-space; every pointer field the scan encounters gets its target copied over (if not already forwarded) and the field updated. When `scan` catches `free`, everything live has been evacuated and every pointer fixed.
3. **Flips**: to-space becomes the new from-space; the old from-space — garbage included — is abandoned wholesale.

Elegant properties:

- **Marking, moving, and pointer-fixup are one fused pass.** There is no separate sweep and no separate fixup phase. Copying *is* the traversal.
- **Cost proportional to live data only.** Dead objects are never touched, never visited, never freed individually — they're abandoned in bulk. If only a small fraction of the heap is live at collection time, copying is extremely cheap *per collection*. This is the property the generational hypothesis will weaponize in Lesson 5: young objects mostly die, so a copying collector over a nursery does tiny work to reclaim huge space.
- **Bump-pointer allocation and zero fragmentation**, same as mark-compact, but obtained without extra passes.
- Cheney's traversal is breadth-first, which loses some of sliding-compaction's allocation-order locality (a known tradeoff; hierarchical-decomposition variants exist to mitigate it).

The glaring cost: **you can only ever use half your address space for the heap.** A 2x space overhead is intolerable for a large old generation but perfectly acceptable for a small nursery — which is exactly how every mainstream runtime deploys copying (V8's scavenger over its semispace new-space, HotSpot's young-gen survivor spaces, .NET's gen0). Copying also degrades as survival rate rises: if most objects survive, you're memcpy-ing most of your heap every cycle.

```mermaid
flowchart TD
    A[Marking complete:<br/>live set known] --> B{What do you do<br/>with the space?}
    B -->|"Free the dead in place<br/>(don't move anyone)"| MS[Mark-Sweep]
    B -->|"Slide the living together<br/>(move within one space)"| MC[Mark-Compact]
    B -->|"Evacuate the living elsewhere<br/>(abandon the whole space)"| CP[Copying]
    MS --> MS2["Free-list allocation<br/>Fragmentation accumulates<br/>Sweep cost ∝ heap size<br/>Pointers stay valid"]
    MC --> MC2["Bump-pointer allocation<br/>No fragmentation<br/>Multi-pass, touches all live objects<br/>Every pointer rewritten"]
    CP --> CP2["Bump-pointer allocation<br/>No fragmentation<br/>Cost ∝ live data only<br/>Half the heap held in reserve"]
```

**One decision — what to do with space once liveness is known — generates all three classic collectors and their entire cost profiles.**

### The allocator is the collector's mirror

A point that separates people who've memorized the algorithms from people who understand them: **the collector choice dictates the allocator, and the allocator is what the program feels on every single allocation.**

- Non-moving (mark-sweep) ⟹ free lists ⟹ each allocation is a search (fast with size classes, but never as fast as a bump).
- Moving (compact or copy) ⟹ contiguous free space ⟹ bump-pointer ⟹ allocation is a few instructions.

GC pauses happen occasionally; allocation happens millions of times per second. A collector that makes allocation cheap can win on throughput even if its collections are individually pricier. This is half the argument for generational copying nurseries, one lesson from now.

### The stop-the-world pause

Everything above silently assumed the program (**the mutator**, in GC jargon — the thing that mutates the heap while the collector tries to reason about it) is *frozen* during collection. This is **stop-the-world (STW)**: halt every mutator thread, do the entire mark and sweep/compact/copy, resume.

Why freeze? Because the collector's core claim — "unmarked ⟹ unreachable" — is a snapshot claim. If the mutator runs mid-mark, it can move a reference from an unscanned object into an already-scanned one; the collector never sees it, marks the target dead, and frees a live object. That's a use-after-free manufactured by your own runtime — the worst bug class GC exists to prevent. (The precise machinery of *when* this hiding happens and how write barriers prevent it is Lesson 6; for now, STW is the sledgehammer that makes the problem impossible.)

STW pause length scales with the work per cycle: for mark-sweep, roughly live-set marking plus heap-sized sweeping; for mark-compact, several full passes over live data; for copying, a copy of all live data. Crucially, **pause time scales with heap contents, not with how much garbage you made** — a big heap of long-lived objects means long pauses even if you allocate politely. As heaps grew from megabytes to hundreds of gigabytes, "freeze everything, trace everything" went from imperceptible to catastrophic for latency-sensitive services — a full multi-gigabyte STW collection is a request-timeout-scale event, and this pressure is the entire reason Lessons 5–7 exist: generational collection shrinks *how much* you trace per cycle; incremental and concurrent collection shrink *how long* the world stays stopped.

One more STW mechanic worth knowing now because it recurs in Lesson 7: threads can't be stopped at arbitrary machine instructions — the runtime must be able to find the roots (which stack slots and registers hold pointers). So runtimes stop threads at **safepoints**: compiler-designated program points where the pointer map is known. "Stop the world" really means "ask every thread to run to its next safepoint and park."

```mermaid
sequenceDiagram
    participant M as Mutator threads
    participant GC as Collector
    M->>M: run, allocate, allocate...
    Note over M: allocation fails / threshold hit
    GC->>M: request stop (safepoint poll)
    M->>M: each thread runs to next safepoint, parks
    Note over M,GC: WORLD STOPPED
    GC->>GC: mark from roots (∝ live objects)
    GC->>GC: sweep (∝ heap) / compact (passes over live) / copy (∝ live)
    GC->>M: resume all threads
    Note over M: pause observed by every request in flight
```

**A stop-the-world collection halts every thread at a safepoint and does all GC work in one pause whose length tracks heap contents — the latency problem the rest of this guide is built to solve.**

> **Common misconception:** "Copying collectors are wasteful because they copy so much data, so mark-sweep must be faster." Backwards in the case that matters. Copying's cost is proportional to *live* data; mark-sweep's sweep is proportional to the *whole heap*, and its free-list allocation taxes every allocation forever after. When little data survives — the normal case in a young generation — copying does almost no work to reclaim almost everything, while handing you bump-pointer allocation for free. Copying loses when survival rates are high or the space can't afford a 2x reserve, which is why it owns nurseries and is absent from old generations.

### Why all three still exist

If any one dominated, the other two would be history. Instead every mature runtime ships a blend, because the three optimize different corners:

| | Mark-Sweep | Mark-Compact | Copying (semispace) |
|---|---|---|---|
| Moves objects? | No | Yes (slides within space) | Yes (evacuates to other space) |
| Collection cost driver | Mark ∝ live; sweep ∝ **heap** | Multiple passes ∝ live | Single pass ∝ **live only** |
| Allocation | Free-list search | Bump pointer | Bump pointer |
| Fragmentation | Accumulates | Eliminated | Eliminated |
| Space overhead | Low (mark bits, free lists) | Low (forwarding info) | **~2x** (reserved semispace) |
| Locality after GC | Unchanged (scattered) | Good (allocation order preserved) | Fair (breadth-first order) |
| Pointer stability (FFI-friendly) | **Yes** | No | No |
| Natural habitat | Old gens, non-moving runtimes (Go, CPython arena-level) | Occasional defrag of old gens (V8 major GC, HotSpot full GC) | **Nurseries** (V8 scavenger, HotSpot young gen) |

**No column wins every row — which is why real runtimes are hybrids: copy the nursery, mark-sweep the old generation, compact when fragmentation demands it.**

Hold that table in your head as a parts catalog. Lesson 5 bolts copying onto a nursery; Lesson 8 will show you V8 literally advertising "young generation: copying scavenger; old generation: mark-sweep with occasional mark-compact" — today's three collectors, assembled.

## The workflow (copy this)

When you encounter any tracing collector — in docs, a blog post, an interview, or a GC log — classify it with this interrogation sequence:

1. **Does it move objects?** No ⟹ mark-sweep family: expect free lists, expect fragmentation management, expect FFI/pinning friendliness. Yes ⟹ ask question 2.
2. **Move within the same space, or evacuate to a fresh space?** Slide-in-place ⟹ mark-compact: expect multiple passes and expensive-but-rare full collections. Evacuate ⟹ copying: expect a space reserve and cost proportional to survivors.
3. **What does allocation look like?** Bump pointer ⟹ the collector guarantees contiguous free space (compact or copy). Free list / size classes ⟹ non-moving. If a runtime brags about allocation speed, you now know which collector family it runs, before reading further.
4. **What is the pause proportional to?** Live set (copy), live set × passes (compact), or live + whole-heap sweep (mark-sweep, unless sweeping is lazy/concurrent). This predicts what grows the pause: for copy, survivors; for sweep, total heap.
5. **Who pays for the dead?** Copying never touches them (abandoned in bulk); mark-sweep walks them (sweep); mark-compact walks over them implicitly while sliding. High-garbage workloads favor collectors that ignore the dead.
6. **What breaks if I hold a raw pointer across a GC?** Nothing (mark-sweep) or everything (compact/copy — pointers are rewritten; anything outside the collector's knowledge, like a C pointer, dangles). This is the question to ask before writing any native extension.

Run this checklist against any collector name someone drops and you'll reconstruct 80% of its behavior from first principles.

## Produce the artifact

**Build a working semispace copying collector (Cheney's algorithm) in ~150 lines**, plus a fragmentation demonstration for its mark-sweep rival. Any language with arrays and structs works; pseudocode below assumes a toy heap of fixed-size slots you index into (objects = a size + up to 2 reference fields, references = heap indices).

Part 1 — the collector:

1. Allocate one array as the heap; split it into `from` and `to` halves. Keep `free` (bump pointer) and a small `roots` array of indices.
2. `alloc(n_fields)`: if `free + size > from_end`, run `collect()` first; then bump and return.
3. `collect()`:
   - Set `scan = free = to_start`.
   - For each root: `root = evacuate(root)`.
   - While `scan < free`: for each reference field of the object at `scan`, replace it with `evacuate(field)`; advance `scan` past the object.
   - Swap the roles of from/to.
4. `evacuate(p)`: if the object at `p` already holds a forwarding pointer, return it; else copy the object to `free` in to-space, write a forwarding pointer at `p`'s old header, advance `free`, return the new address.
5. **Prove it works:** build a linked list of 1,000 nodes from one root, drop the root's reference to the back half, collect, and assert (a) the surviving 500 are intact and traversable, (b) `free` shows only ~500 nodes' worth of space consumed in to-space, (c) a second collect with zero roots empties the heap.

Part 2 — the fragmentation demo:

6. Implement the dumbest possible mark-sweep on the same toy heap: mark from roots, then walk the heap building a first-fit free list.
7. Allocate alternating small (1-field) and large (2-field) objects until full. Free every small object. Now attempt one allocation slightly larger than any single hole. **Watch it fail while total free space is abundant.** Print total free bytes vs. largest hole — that gap *is* fragmentation, and your copying collector from Part 1 is structurally incapable of exhibiting it.

The artifact proving this rung: your collector source plus a short output transcript showing (a) live data surviving a flip with pointers intact, and (b) the mark-sweep allocation failure with free space to spare. If you can write `evacuate()` with forwarding pointers from memory, you understand this lesson.

## Pitfalls

- **Conflating mark-sweep and mark-compact because the names rhyme.** Sweep frees in place and never moves; compact moves and never builds free lists. Their allocation strategies, fragmentation behavior, and FFI-safety are opposite. Saying "mark-sweep compacts the heap" in an interview is an instant credibility hit.
- **Believing marking touches dead objects.** Marking traverses the *live* graph only. It's the sweep phase (mark-sweep specifically) that pays for the dead. This matters when reasoning about "why is my GC slow with a huge heap of garbage" — the answer differs per collector.
- **Forgetting forwarding pointers, then double-copying shared objects.** In a copying collector, two objects referencing the same third object must end up referencing *one* copy. Without a forwarding pointer check, you silently duplicate shared state and shatter object identity (`a is b` becomes false). This is the #1 bug in homemade Cheney implementations — including, probably, your first draft of the artifact above.
- **Treating the 2x space cost of copying as disqualifying everywhere.** It disqualifies copying for large old generations; it's a rounding error for a small nursery. Space overhead is judged per-space, not per-runtime.
- **Assuming pointers you hold are stable.** In any moving collector, raw addresses are invalidated at every GC. This bites people writing native extensions and unsafe code: what worked under a non-moving collector corrupts memory under a moving one. Runtimes expose handles/pinning for a reason.
- **Blaming pause length on allocation rate alone.** Under STW tracing, pause length tracks live-set size (and heap size, for sweeping). A service with a big stable cache and a tiny allocation rate can still see brutal full-GC pauses. Allocation rate controls pause *frequency*; heap contents control pause *duration*.

## Terms used

- **Tracing collector** — any GC that finds live objects by traversing the reference graph from roots, then reclaims the rest.
- **Mark phase** — the traversal that sets a live bit on every reachable object; cost ∝ live objects and edges.
- **Mark bitmap** — a side table of mark bits, one per possible object slot, letting the sweeper find dead runs without reading objects.
- **Sweep phase** — linear scan of the whole heap returning unmarked space to free lists.
- **Lazy sweeping** — deferring sweep work into the allocator, amortizing it across subsequent allocations.
- **Free list** — linked structure of free holes, usually segregated by size class, searched at allocation time.
- **Fragmentation** — free space shredded into holes such that allocations can fail despite sufficient total free memory.
- **Compaction** — relocating live objects to be contiguous, eliminating fragmentation; requires rewriting all pointers.
- **Sliding compaction** — compaction preserving allocation order (e.g., the Lisp-2 style algorithm's compute/fix/move passes).
- **Forwarding address/pointer** — the record left at (or for) an object's old location giving its new location, so later references can be redirected and duplicates avoided.
- **Bump-pointer allocation** — allocating by incrementing a pointer through contiguous free space; the payoff of moving collectors.
- **Semispace / from-space / to-space** — the two halves of a copying collector's heap; only one is active between collections.
- **Cheney's algorithm** — the elegant copying traversal where to-space itself serves as the breadth-first worklist via scan and free pointers.
- **Flip** — the moment a copying collector swaps the roles of from-space and to-space.
- **Mutator** — GC-speak for the running program, which mutates the heap while the collector reasons about it.
- **Stop-the-world (STW)** — halting all mutator threads for the duration of a collection phase.
- **Safepoint** — a program point where thread state (stack/register pointer maps) is known, letting the runtime stop threads safely.

## Going deeper

- **Jones, Hosking & Moss, *The Garbage Collection Handbook* (2nd ed.)** — chapters 2–4 cover mark-sweep, mark-compact, and copying in exactly this order, with the algorithm variants (lazy sweep, threading compaction, Cheney) treated rigorously. The canonical reference for this entire lesson.
- **C. J. Cheney, "A Nonrecursive List Compacting Algorithm," *Communications of the ACM*, 1970** — the original two-pointer copying traversal; remarkably readable and about three pages long.
- **John McCarthy, "Recursive Functions of Symbolic Expressions..." (1960)** — where mark-sweep first appears, invented for Lisp; worth skimming to see GC born as an afterthought section.
- **The V8 blog, "Trash talk: the Orinoco garbage collector" (Peter Marshall)** — shows this lesson's parts catalog assembled in a production runtime: semispace scavenger for young objects, mark-sweep/mark-compact for the old generation. You'll read it properly in Lesson 8; skim it now to see today's vocabulary used in the wild.
- **Wilson, "Uniprocessor Garbage Collection Techniques" (1992 survey)** — the classic survey paper; its treatment of fragmentation and allocator/collector coupling deepens the "allocator is the collector's mirror" point.

## Check yourself

1. All three collectors share the mark/traversal phase. State precisely what each one's *second* phase costs are proportional to, and which one never touches dead objects at all.
2. Why does a moving collector get bump-pointer allocation while a non-moving collector is stuck with free lists — and why does this matter more than pause time for throughput?
3. In Cheney's algorithm, what role does the forwarding pointer play, and what specific bug appears if you omit it?
4. Your service has a large, mostly-static in-memory cache and a low allocation rate, yet full GC pauses are long. Using this lesson's cost model, explain why, and explain why "allocate less" won't fix it.
5. Why does mark-compact exist at all, given that copying also defragments and does it in a single pass?

<details><summary>Answers</summary>

1. **Mark-sweep:** sweep cost ∝ total heap size (it must walk dead space to build free lists; lazy sweeping amortizes but doesn't eliminate this). **Mark-compact:** cost ∝ live data × number of passes (compute addresses, fix pointers, move). **Copying:** cost ∝ live data only, in one fused pass — it is the collector that never touches the dead; from-space, garbage included, is abandoned wholesale at the flip.
2. Moving collectors leave free space contiguous, so allocation is pointer-increment-plus-limit-check. Non-moving collectors leave free space as scattered holes, so allocation must search a free list (mitigated, not eliminated, by size classes). Allocation runs millions of times per second while pauses are occasional, so per-allocation cost often dominates total GC-related overhead.
3. When an object is evacuated, a forwarding pointer is left at its old location. Any later reference reaching the same old address gets redirected to the single new copy instead of triggering a second copy. Omit it and shared objects are duplicated: object identity breaks (two "identical" objects diverge on mutation), which is silent state corruption.
4. STW pause duration tracks heap *contents* — live-set size for marking/copying/compacting and total heap for sweeping — not allocation rate. The big static cache is live data that must be traced (and moved, under compaction) every full collection. Allocating less reduces pause *frequency* but the cache keeps each pause long. Fixes lie elsewhere: generational/concurrent collection (Lessons 5–7) or shrinking/off-heaping the cache (Lesson 9).
5. Copying's defragmentation costs a permanently reserved second semispace — a ~2x overhead that's unacceptable for a large old generation. Mark-compact defragments *in place* with only bookkeeping overhead, so it's the defragmenter of choice for big long-lived spaces, deployed rarely (on full GC or when fragmentation crosses a threshold) because its multi-pass cost over all live data is the most expensive single operation in the runtime.

</details>

## TL;DR

- All tracing collectors start the same: mark the live graph from the roots. They differ in what happens to space afterward.
- **Mark-sweep:** free the dead in place → free-list allocation, fragmentation accumulates, sweep pays for the whole heap, but objects never move (FFI-safe).
- **Mark-compact:** slide the living together → bump-pointer allocation, zero fragmentation, but multiple expensive passes and every pointer rewritten; used rarely, as the fragmentation cure.
- **Copying (Cheney):** evacuate the living to a reserved semispace and abandon the rest → cost ∝ live data only, never touches garbage, bump-pointer allocation — at the price of half your space; owns the nursery role everywhere.
- Forwarding pointers are what keep shared objects singular during copying; forgetting them is the classic implementation bug.
- The collector dictates the allocator: moving ⟹ bump pointer (fast), non-moving ⟹ free lists (search). Allocation speed often matters more than pause length for throughput.
- Stop-the-world exists because a running mutator can hide references from a mid-trace collector; threads are parked at safepoints and the whole cycle runs in one pause.
- Pause duration scales with heap contents (live set / heap size), not allocation rate — big stable heaps mean big pauses, and that pressure motivates generational (L5), incremental (L6), and concurrent (L7) collection.
- Real runtimes are hybrids of today's three parts: copy the nursery, mark-sweep the old space, compact on demand (see V8 in L8).
