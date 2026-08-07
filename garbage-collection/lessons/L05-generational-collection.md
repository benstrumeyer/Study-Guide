# Generations, Nurseries, and Scavengers
> Most objects die young — so collect the young ones constantly and cheaply, touch the old ones rarely, and use remembered sets to avoid scanning the old heap at all.

**Tier:** 5/10 - Generational Collection | **Lesson handle:** `generational-collection`

## Intuition

Picture a busy coffee shop. Every hour, hundreds of paper cups get used and tossed. Meanwhile, the espresso machine, the furniture, and the framed art on the wall just... stay. Now imagine the cleanup policy a naive tracing collector implies: every time you want to clear trash, you inventory *the entire shop* — every chair, every machine, every wall fixture — just to confirm the espresso machine is still in use, and then you throw out the cups. You're paying to re-verify the furniture thousands of times so you can reclaim the cups once.

The obviously better policy: keep a small trash bin near the counter for cups, empty it constantly, and only do a full-shop inventory a few times a year. Anything that somehow survives in the cup bin for a suspiciously long time — someone's reusable mug, say — gets moved to a shelf and treated like furniture from then on.

That's generational garbage collection. The heap is split by *age*. New allocations go into a small **nursery** (young generation). The nursery is collected frequently with a fast copying collector — a **scavenge**. Objects that survive a scavenge or two get **promoted** to the old generation, which is collected rarely, with the heavier machinery from Lesson 4 (mark-sweep/mark-compact).

There's one wrinkle the coffee shop hides, and it's where most of the engineering lives: what if the espresso machine is holding a paper cup? If you empty the cup bin without checking what the furniture points at, you'll throw away a cup that's still in use. The solution — **remembered sets** and **card tables** — is the mechanism half of this lesson.

## What's actually happening

### The generational hypothesis

The empirical observation underneath all of this is the **weak generational hypothesis**: *most objects die young*. In typical programs, the overwhelming majority of allocations are short-lived — temporary strings, iterator objects, intermediate arrays, closure environments, boxed numbers, request-scoped objects. They're allocated, used for a moment, and become unreachable almost immediately.

This was observed and exploited in the early 1980s — Lieberman and Hewitt described a lifetime-based collector for Lisp, and David Ungar's 1984 "Generation Scavenging" paper built the design that essentially every modern generational collector descends from. The hypothesis is *empirical*, not a law of nature: it holds strongly for most idiomatic code in functional and managed-object-heavy languages, and it can be violated (we'll get to that in Pitfalls). There is also a **strong generational hypothesis** — "the older an object is, the less likely it is to die soon" — which is much shakier and mostly false in the strong form; real systems rely only on the weak version.

Why does "most objects die young" justify a whole architecture? Recall the cost model from Lesson 4:

- **Tracing cost is proportional to *live* data**, not to garbage. A copying collector touches only survivors.
- Therefore, a region where **almost nothing survives** is nearly free to collect with a copying collector — you copy the few survivors and reclaim everything else by resetting a pointer.

The nursery is engineered to be exactly that region: a small space where, by the hypothesis, survival rates at collection time are low. Low survival means little copying, which means short pauses, which means you can afford to collect it *often*, which keeps it small, which keeps pauses short. The whole design is a positive feedback loop around one statistical fact.

### Anatomy of a generational heap

A minimal generational heap has two generations:

- **Young generation (nursery / new space):** small, allocated into with a bump pointer, collected by a copying **scavenger**. In semispace designs it's split into two halves — often called *from-space* and *to-space*, or in JVM terminology an *eden* plus two *survivor spaces*.
- **Old generation (tenured space / old space):** large, collected rarely by mark-sweep or mark-compact (Lesson 4's machinery), because copying a huge, mostly-live space would be expensive.

Allocation is the fast path and it's beautiful: the nursery allocator is a bump pointer. `new Foo()` compiles down to roughly "add object size to a pointer; if it crossed the limit, trigger a scavenge." A handful of instructions. This is why allocation in managed runtimes like the JVM and V8 is typically *cheaper* than a general-purpose `malloc` — `malloc` must search free lists; the nursery just bumps.

Many runtimes add a threading refinement worth knowing by name: **TLABs** (thread-local allocation buffers, the HotSpot term) or per-thread bump regions. Each thread grabs a chunk of the nursery and bumps within it privately, so allocation needs no synchronization. Same idea, per-thread.

### The scavenge: a minor GC step by step

A **minor GC** (scavenge) collects *only* the young generation. Here's the canonical semispace scavenge, which is Cheney's copying algorithm from Lesson 4 scoped to the nursery:

1. **Stop the mutator** (classic scavengers are stop-the-world; they get away with it because the pause is short — modern ones also parallelize the copying across threads, as V8's Scavenger does).
2. **Compute the root set for the nursery.** This is the crucial difference from a full GC. The roots are: the usual global roots (stacks, registers, globals) *plus every old-to-young pointer recorded in the remembered set*. Not the whole old generation — just the recorded slots.
3. **Copy survivors.** Trace from those roots; every reachable young object is copied into to-space (or, if it's survived enough times, promoted into the old generation). Leave a **forwarding pointer** at the old address so other references to the same object get updated to the new address instead of copied twice.
4. **Flip.** To-space becomes from-space. Everything left in the old from-space is garbage by construction; reclaim it by resetting the bump pointer. No sweep, no free list.
5. **Resume the mutator**, allocating into the fresh nursery.

The economics: if 90-plus percent of the nursery is dead at scavenge time (typical for idiomatic allocation-heavy code — treat the exact number as workload-dependent), you copy a small fraction of the nursery and get the whole space back. The garbage costs *zero* — it is never visited, never marked, never swept.

```mermaid
sequenceDiagram
    participant M as Mutator (your code)
    participant S as Scavenger
    participant N as Nursery (from-space)
    participant T as To-space
    participant O as Old generation

    M->>N: bump-pointer allocations...
    N-->>M: nursery full
    M->>S: pause (minor GC)
    S->>S: roots = stacks/globals + remembered set entries
    S->>N: trace from roots only
    N->>T: copy young survivors (leave forwarding pointers)
    N->>O: promote objects past age threshold
    S->>N: reset bump pointer (whole space reclaimed)
    S->>M: resume — allocate into fresh nursery
```
**The scavenger's trick: it only ever touches survivors, so a nursery full of dead objects is reclaimed in near-constant time by resetting a pointer.**

### Promotion and tenuring

If an object keeps surviving scavenges, copying it back and forth every minor GC is wasted work — it's evidently not dying young, so stop treating it like it will. **Promotion** (JVM: *tenuring*) moves such objects into the old generation.

The common policy is an **age threshold**: each object carries a small age counter (often a few bits in the header), incremented each time it survives a scavenge; at a threshold — commonly small, e.g. surviving one or two scavenges in V8's design, or a tunable tenuring threshold in HotSpot — the next scavenge copies it to old space instead of to-space. Runtimes adjust this adaptively: HotSpot recalculates the effective tenuring threshold based on how full the survivor space gets; V8 also promotes aggressively when the nursery is under pressure.

Two auxiliary promotion paths matter in practice:

- **Pre-tenuring / large objects:** objects too big for the nursery (large arrays, big buffers) are allocated directly in old space or a dedicated **large object space** (V8 has one; HotSpot allocates humongous-ish objects into the old gen, and G1 has explicit *humongous regions*). Copying megabyte arrays every scavenge would be absurd.
- **Survivor-space overflow:** if survivors don't fit in the to-space/survivor space, the overflow is promoted early regardless of age.

Promotion is a one-way door in most designs — old space never demotes. That asymmetry is what makes **premature promotion** (medium-lived objects tenured just before they die) a real failure mode; it converts cheap nursery garbage into expensive old-gen garbage that now waits for a major GC.

```mermaid
stateDiagram-v2
    [*] --> Nursery: allocation (bump pointer)
    Nursery --> [*]: dead before next scavenge (free — never touched)
    Nursery --> Survived: reachable at scavenge (copied, age++)
    Survived --> [*]: dies young after all (reclaimed by later scavenge)
    Survived --> OldGen: age ≥ threshold, or survivor space overflow
    [*] --> OldGen: too large for nursery (pre-tenured)
    OldGen --> [*]: reclaimed only by major GC (mark-sweep/compact)
```
**An object's cost depends on which exit it takes: dying in the nursery is free, dying in old space requires a major GC to notice.**

### Minor vs major GC

Once the heap is generational, "a GC happened" is ambiguous — there are now two very different events:

| | Minor GC (scavenge) | Major GC (full/old-gen collection) |
|---|---|---|
| **Scope** | Young generation only | Old generation (usually + young) |
| **Algorithm** | Copying (Cheney-style), often parallel | Mark-sweep or mark-compact; incremental/concurrent in modern runtimes |
| **Trigger** | Nursery fills up | Old-gen occupancy/growth heuristics, promotion pressure, allocation failure |
| **Frequency** | Constant — proportional to allocation rate | Rare |
| **Pause** | Short (proportional to *survivors*, and nursery is small) | Long if stop-the-world (proportional to live old data) — this is what Lessons 6-7 attack |
| **What survives it** | Survivors copied or promoted | Live old objects (compacted or left in place) |

The bargain: you accept *frequent tiny pauses* to make the *rare big pause* as rare as possible. Note what generational collection does **not** do: it does not shrink the major pause itself. A full mark-compact over a multi-gigabyte old generation is still brutal — that unsolved remainder is exactly why Lessons 6 and 7 (incremental, concurrent collection) exist.

Also note the terminology trap: a "major GC" in some runtimes means old-gen-only, in others a "full GC" means everything including the nursery. GC logs (Lesson 9) label these differently per runtime; read the legend, not your assumptions.

### The old-to-young pointer problem, remembered sets, and card tables

Here's the problem that makes generational GC more than a partitioning trick. A scavenge wants to trace *only* the nursery, starting from roots. But reachability doesn't respect generation boundaries:

```js
// oldCache was promoted long ago; it lives in old space.
oldCache.latest = { userId: 42 };   // brand-new object — lives in the nursery
```

The new object may be reachable *only* through `oldCache.latest`. If the scavenge's roots are just stacks and globals, it never sees this object, concludes it's dead, and recycles its memory while the program still holds a path to it. That's not a leak — it's **heap corruption**: the pointer in `oldCache.latest` now dangles into reused memory.

The "correct but useless" fix is to scan the entire old generation for young pointers at every scavenge — which destroys the whole point, since minor GC cost would again be proportional to total heap size.

The real fix: make the *mutator* tell the collector about these pointers as they're created. Every store of a pointer into a heap object runs a tiny extra piece of compiler-inserted code — a **write barrier** — that checks (roughly) "am I storing a reference to a young object into an old object?" and, if so, records the location. The recorded set of old-generation locations that may point into the nursery is the **remembered set**. At scavenge time, the remembered set's entries are treated as additional roots (step 2 above), and the barrier's cost is repaid: the collector scans a handful of recorded slots instead of gigabytes of old space.

This is your first encounter with write barriers; Lesson 6 reuses the same mechanism for a completely different job (protecting incremental marking).

There's a spectrum of how precisely you can remember, trading mutator overhead against scavenge-time scanning:

- **Exact slot recording:** remember the precise field address. Most precise, fastest at scavenge time; the barrier and the set are more expensive to maintain, and you must handle duplicates.
- **Card tables** (the classic HotSpot serial/parallel-collector design): divide the old generation into fixed-size **cards** (HotSpot's are 512 bytes). Keep a byte array with one entry per card. The write barrier is brutally simple — unconditionally mark the card containing the written field as *dirty*, roughly `card_table[addr >> 9] = DIRTY`, a shift and a byte store. At scavenge time, scan only the dirty cards for old-to-young pointers, then clean them. Coarse: a dirty card means "somewhere in these 512 bytes there *might* be a young pointer," so you rescan some innocent neighbors. But the mutator overhead is tiny and duplicate stores are free (the card is already dirty).
- **Per-region remembered sets** (G1's design): each region keeps a data structure describing *which other regions/cards contain pointers into it*. More memory and bookkeeping, but it's what lets G1 collect an arbitrary subset of regions independently — a generalization of the old/young split. (Lesson 8 picks this up.)

V8 uses the same family of ideas: old-space pages maintain slot sets recording old-to-new references, filled in by its write barriers, and the Scavenger uses them as roots.

The invariant to internalize: **the remembered set may safely over-approximate but must never under-approximate.** Stale entries (the old object no longer points at anything young) merely waste a little scan time and are filtered at scavenge. A *missing* entry breaks correctness — a live object gets collected. This is why barriers err unconditional-and-cheap rather than precise-and-conditional: you can always afford false positives; one false negative is a memory-safety bug.

Symmetric question, asymmetric answer: what about *young-to-old* pointers — must those be tracked for a major GC? Typically no bookkeeping is needed: the young generation is small, and a major collection generally traces or evacuates the whole heap anyway (or scans the nursery cheaply as part of its root set). The remembered-set machinery exists specifically because the *old* generation is the thing that's too big to scan.

```mermaid
flowchart TD
    W["Mutator executes: obj.field = ref"] --> B{"Write barrier:\nis obj in old space\nand ref in young space?"}
    B -- no --> N["No record needed\n(store proceeds, ~free)"]
    B -- yes --> R["Record it:\nmark card dirty / add slot\nto remembered set"]
    R --> S["Later, at scavenge:\nremembered entries are\nextra roots into the nursery"]
    S --> K["Young object kept alive\nand copied; slot updated\nto new address"]
    N -.-> X["If this check were skipped for a real\nold→young store: young object missed,\ncollected while reachable → dangling pointer"]
```
**The write barrier is the tax every heap pointer store pays so that a scavenge can ignore the entire old generation without ever losing a live object.**

One more cost worth naming: the remembered set is a source of **nepotism**. A *dead* old object's recorded slot can still keep a young object alive — the scavenger doesn't know the old object is dead (only a major GC determines that), so it conservatively honors the entry, and the dead elder "vouches for" young garbage, which may even get promoted. It's cleaned up eventually at the next major GC; it's an accepted cost of not scanning old space, not a bug.

### Who actually does this

To anchor it (Lesson 8 does the full tour):

- **V8**: two generations — a semispace new space collected by the parallel copying **Scavenger** (objects typically promoted after surviving a couple of scavenges), plus old space, code space, and a large object space; major GC is concurrent-ish mark-compact under the Orinoco umbrella. (V8 has more recently been moving its minor GC toward a sticky-mark-bit design called Minor MS — the generational *strategy* stays, the mechanism evolves.)
- **HotSpot JVM**: the classic collectors use eden + two survivor spaces + tenured, with a card-table barrier; **G1** regionizes the heap, keeps eden/survivor/old as *labels on regions*, and uses per-region remembered sets. ZGC shipped without generations for years and then added them (Generational ZGC) — strong evidence the hypothesis pays even in a fully concurrent design.
- **Go**: the famous counterexample — **no generations at all**. Go bet on a concurrent non-generational collector plus a key compensator: escape analysis lets the compiler allocate many would-be-nursery objects on the *stack*, harvesting much of the die-young win without heap generations or copying. Generational is a dominant design, not a mandatory one.
- **CPython**: even the *cycle detector* on top of refcounting is generational — three tiers of tracked container objects, with the youngest scanned most often. The hypothesis shows up even where "collection" means cycle-finding.

> **Common misconception:** "Generational GC makes garbage collection cheaper across the board." No — it's a *bet*, and it only pays when the weak generational hypothesis holds for your workload. What it really does is make the *common case* (young garbage) nearly free while adding standing costs everywhere else: a write barrier on pointer stores, remembered-set memory, copying costs for survivors, and floating dead-but-promoted objects that wait for a major GC. A workload that allocates lots of *medium-lived* objects (caches with churn, per-session state, message buffers that live for seconds) hits the worst case: objects survive scavenges, get copied repeatedly, get promoted, and *then* die — paying every cost in the system and being reclaimed by the most expensive collector. Generational GC doesn't shrink major pauses either; it just makes them rarer.

## The workflow (copy this)

When you're reasoning about a generational runtime's behavior — tuning it, reading its logs, or explaining a pause — walk this sequence:

1. **Identify the generations and their collectors.** For your runtime: what's the nursery called, how big is it, what algorithm collects it, what collects old space? (V8: new space/Scavenger + old space/mark-compact. HotSpot: eden+survivors/copying + tenured/depends on collector.) → *verify:* you can name both collectors and both trigger conditions.
2. **Find the allocation rate and the minor GC cadence.** Minor GC frequency ≈ allocation rate ÷ nursery size. If minor GCs are constant, you have a high allocation rate or a small nursery — decide which before touching anything. → *verify:* GC logs / `--trace-gc` / JVM GC logging show scavenge frequency and durations.
3. **Check survival rate, not GC count.** The health metric of a nursery is *how much survives each scavenge*. Near-zero survival: the hypothesis is holding, minor GCs are nearly free regardless of how many there are. High survival: every scavenge is copying real data and promotion pressure is building. → *verify:* logs show promoted bytes / survivor occupancy per minor GC.
4. **Trace promotion pressure to major GC frequency.** Old space fills at the *promotion* rate, not the allocation rate. Frequent major GCs mean too much is getting promoted: either genuinely long-lived data growth (fine, or a leak — Lesson 9) or premature promotion of medium-lived objects (tuning problem: nursery too small or threshold too aggressive). → *verify:* compare promoted-bytes-per-scavenge against old-gen growth between major GCs.
5. **Attribute pauses to the right generation.** Short frequent pauses = minor. Long rare pauses = major. Never "tune GC" without knowing which one hurts — the levers are different (nursery sizing and promotion thresholds vs old-gen sizing and concurrent-collector choice). → *verify:* the slow requests in your traces line up with major GC timestamps, or they don't.
6. **Apply the matching lever.** Minor pauses too costly → survival is high; grow the nursery (objects get more time to die) or cut allocation. Major GCs too frequent → reduce promotion (bigger nursery, fix medium-lived churn) or grow old space. Note the counterintuitive lever: a *bigger* nursery usually means *rarer and not-much-longer* minor GCs, because pause time tracks survivors, not nursery size.

## Produce the artifact

**Build a visible demonstration of the generational hypothesis and the old-to-young pointer problem, in Node.js** (or the JVM if that's your home turf — the shape is identical).

Write `nursery-demo.js` and run it with `node --trace-gc nursery-demo.js`:

1. **Phase A — die-young workload:** in a loop, allocate millions of short-lived objects (`{x: i, y: i * 2}`), keeping only a running sum so nothing survives. Watch the trace output: you should see a stream of *Scavenge* lines with small "before → after" deltas and short times — the nursery repeatedly filling with corpses and being recycled cheaply.
2. **Phase B — medium-lived workload (break the hypothesis):** keep each object alive in a global array for a while (e.g., a sliding window of a few hundred thousand objects — push new ones, shift old ones out after N iterations), so objects survive a scavenge or two and *then* die. Watch scavenge times grow, then watch *Mark-Compact* (major GC) lines appear as promoted-then-dead objects accumulate in old space.
3. **Phase C — old-to-young pointers:** allocate one long-lived object early (force it into old space by keeping it alive across Phase A), then in a loop store fresh young objects into its fields and read them back after each scavenge. This is the remembered set silently working: your young objects survive scavenges *solely* because a write barrier recorded the old-to-young store. You can't see the barrier directly from JS, but you can document the observable consequence: the values are always intact after scavenges that reclaimed everything else around them.

**The artifact:** the script plus a short annotated capture of the `--trace-gc` output, with three call-outs written in your own words: (1) one Scavenge line from Phase A with its cost explained via survivors-not-garbage, (2) the Phase B transition where Mark-Compact starts appearing and *why* the sliding window caused it, (3) one sentence on what would go wrong in Phase C if remembered sets didn't exist. If your Phase B genuinely shifts work from minor to major GC and you can explain the shift mechanistically, you own this rung.

## Pitfalls

- **Tuning for "fewer GCs" instead of cheaper GCs.** Minor GC *count* is nearly meaningless; a thousand scavenges of a nearly-dead nursery cost less than ten scavenges with high survival. The metric that matters is survivors/promoted bytes per scavenge and total pause time, not event count.
- **The medium-lived object trap.** Objects that live "a few seconds" — per-request caches, sliding windows, promise chains under load, buffered batches — are the generational worst case: copied by scavenges, promoted, then dead in old space awaiting a major GC. If your profile is dominated by these, generational machinery is actively working against you; restructure (reuse, right-size the window) or resize the nursery so they die young.
- **Assuming a scavenge scans old space.** It doesn't — that's the entire point — and this misunderstanding breaks your mental model of costs. Minor GC cost is (young survivors + remembered set size), full stop. An enormous but quiet old generation is nearly free at scavenge time.
- **Forgetting the write barrier is a mutator cost.** Generational GC taxes *every* pointer store into the heap, GC running or not. It's cheap (a shift and a store, for a card table) but it's not zero, and it's one reason "GC overhead" can't be measured by pause times alone. Pointer-store-heavy code (building large linked structures rooted in old space) pays it hardest — and also bloats the remembered set.
- **Believing promotion is reversible.** Once tenured, an object is old space's problem until a major GC, even if it dies a millisecond later. Premature promotion isn't self-correcting; it's a debt paid at major-GC prices. Watch survivor-space overflow in particular — it promotes *regardless of age*.
- **Nepotism blindness.** Dead old objects' remembered-set entries keep young garbage alive and can even get it promoted. If you see young objects surviving that "nothing should reference," check whether the referent is a dead-but-uncollected old object — the fix is a major GC or nulling the field when you're done with it, not a hunt for a phantom root.
- **Porting intuitions across runtimes without checking.** Go has no generations; Erlang's BEAM has per-process heaps that change the arithmetic entirely; CPython's "generations" are tiers of its cycle detector, not copying nurseries. "Generational" names a strategy, and each runtime's bet differs — verify before you tune.

## Terms used

- **Weak generational hypothesis** — the empirical claim that most objects become unreachable shortly after allocation; the statistical foundation of generational GC.
- **Strong generational hypothesis** — the shakier claim that older objects are ever less likely to die; not relied on by real designs.
- **Nursery / young generation / new space** — the small region where new objects are allocated and which is collected frequently by copying.
- **Eden / survivor spaces** — HotSpot's subdivision of the young generation: fresh allocations in eden, scavenge survivors ping-pong between two survivor spaces until tenured.
- **Scavenge / minor GC** — a collection of the young generation only, typically a (parallel) copying collection.
- **Major GC / full GC** — a collection that processes the old generation (terminology varies per runtime on whether "full" includes the nursery).
- **Promotion / tenuring** — moving an object that has survived enough minor GCs into the old generation.
- **Tenuring threshold / object age** — the per-object survival counter and the cutoff at which the next scavenge promotes instead of copies.
- **Pre-tenuring** — allocating directly into old space (or a large-object space) for objects expected or too big to belong in the nursery.
- **TLAB (thread-local allocation buffer)** — a per-thread chunk of the nursery enabling synchronization-free bump-pointer allocation.
- **Write barrier** — compiler-inserted code on pointer stores that performs GC bookkeeping; here, recording old-to-young pointers.
- **Remembered set** — the collector's record of old-generation locations that may hold pointers into the young generation; used as extra scavenge roots.
- **Card table** — a coarse remembered-set implementation: old space divided into fixed-size cards with a dirty-byte per card, marked unconditionally by the barrier.
- **Forwarding pointer** — the address left at an evacuated object's old location so other references can be updated to its new home.
- **Nepotism** — dead old objects whose stale remembered-set entries keep young garbage alive (and possibly promoted) until a major GC clears them.
- **Premature promotion** — medium-lived objects tenured shortly before dying, converting cheap young garbage into expensive old-gen garbage.

## Going deeper

- **Jones, Hosking & Moss, *The Garbage Collection Handbook*** — Chapter 9 ("Generational garbage collection") is the definitive treatment: hypotheses, promotion policies, remembered-set design space, card marking, and nepotism, with the field's evidence attached.
- **David Ungar, "Generation Scavenging: A Non-disruptive High Performance Storage Reclamation Algorithm" (1984)** — the foundational paper; short, readable, and the origin of the nursery/scavenger vocabulary. Lieberman & Hewitt's earlier "A real-time garbage collector based on the lifetimes of objects" (CACM 1983) is the other root of the family tree.
- **V8 blog: "Trash talk: the Orinoco garbage collector" (Peter Marshall)** — the best short public description of a production scavenger: semispaces, parallel scavenging, promotion, and where the minor/major split sits in V8. The follow-up "Minor Mark-Sweep" post documents V8's evolution away from pure copying for the young generation.
- **HotSpot GC tuning documentation (Oracle, "HotSpot Virtual Machine Garbage Collection Tuning Guide")** — the practical vocabulary of eden/survivor/tenured, tenuring thresholds, and generation sizing, straight from the source.
- **Andrew Appel, "Simple Generational Garbage Collection and Fast Allocation" (1989)** — a compact classic making the cost argument for cheap nursery allocation quantitative.

## Check yourself

1. State the weak generational hypothesis. Why does it make a *copying* collector, specifically, the natural choice for the nursery?
2. Walk through what happens during a scavenge to (a) a dead nursery object, (b) a live young object referenced from a stack frame, (c) a live young object referenced only from a field of an old-space object.
3. Why can't a minor GC just use stacks and globals as its roots? Describe the failure concretely, and name the two mechanisms that fix it and how they differ in precision.
4. Your service shows frequent major GCs but low steady-state old-gen usage after each one. What does that pattern suggest about object lifetimes, and which two levers would you consider first?
5. Why is it acceptable for a remembered set to contain stale entries but catastrophic for it to miss one? What GC oddity do the stale entries cause?

<details><summary>Answers</summary>

1. Most objects become unreachable soon after allocation. Copying-collector cost is proportional to *live* data only — so a space where almost everything is dead at collection time is nearly free to collect: copy the few survivors, reset the bump pointer, and never touch the garbage. The hypothesis guarantees exactly that low-survival condition in a small, frequently collected nursery.
2. (a) Never visited at all; its memory is reclaimed implicitly when the bump pointer resets — cost zero. (b) Found from the stack root, copied to to-space (or promoted if past the age threshold), a forwarding pointer left behind, and the stack slot updated to the new address. (c) Found *only via the remembered set* — the write barrier recorded the old object's field when the store happened; the scavenger treats that slot as a root, copies the young object, and updates the old object's field to the new address.
3. Because reachability crosses generation boundaries: a young object may be reachable only through an old object's field. With stack/global roots alone, the scavenger would miss it, conclude it's dead, and recycle its memory while the old object still points at it — a dangling pointer into reused memory, i.e., heap corruption. Fixes: exact slot-recording remembered sets (precise slots; cheaper scavenge scans, costlier barrier/bookkeeping) vs card tables (coarse dirty-byte per fixed-size chunk of old space; near-free unconditional barrier, but scavenge must rescan whole dirty cards).
4. Objects are being *promoted and then dying* — the medium-lived pattern (premature promotion), since old space repeatedly fills with data that a major GC then mostly clears. First levers: grow the nursery / raise the tenuring threshold so those objects get time to die young, and reduce medium-lived churn at the source (reuse, right-size windows/caches). Growing old space merely spaces out the majors without fixing the flow.
5. Stale entries only cost scan time — the scavenger checks the slot, finds no young pointer (or a dead referent it can't know is dead), and moves on; correctness is safe under over-approximation. A missing entry means a live young object is invisible to the scavenge and gets collected — a memory-safety bug. The oddity stale entries cause is nepotism: slots in *dead but uncollected* old objects keep young garbage alive, and can even promote it, until a major GC removes the dead referrer.

</details>

## TL;DR

- **Weak generational hypothesis:** most objects die young — an empirical bet, not a law, and the entire justification for generational design.
- Split the heap by age: a small **nursery** collected constantly, a big **old generation** collected rarely.
- Nursery allocation is a **bump pointer** (plus TLABs per thread) — cheaper than malloc.
- A **scavenge (minor GC)** copies only survivors to to-space and reclaims everything else by resetting a pointer; garbage costs nothing because it's never touched.
- Survivors that keep surviving are **promoted** to old space (age threshold; overflow and oversized objects promote/pre-tenure early); promotion is one-way, so premature promotion is a real cost.
- Minor GC cost ∝ survivors; major GC cost ∝ live old data — generational GC makes big pauses *rarer*, not smaller (Lessons 6-7 handle smaller).
- **Old-to-young pointers** would be missed by nursery-only tracing, so a **write barrier** on pointer stores records them in a **remembered set** (precise slots) or **card table** (coarse dirty bytes), which become extra scavenge roots.
- Remembered sets may over-approximate (stale entries → nepotism, mildly wasteful) but must never under-approximate (missed entry → collected live object → corruption).
- Worst case: **medium-lived objects** — copied, promoted, then dead, paying every cost in the system.
- Real world: V8 and HotSpot are generational to the bone; Go famously isn't (escape analysis + stack allocation instead); "generational" is a strategy each runtime bets on differently.
