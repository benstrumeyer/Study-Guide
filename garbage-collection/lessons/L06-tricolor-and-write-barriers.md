# Tricolor Marking and Write Barriers
> How a collector can mark the heap in small slices while your program keeps mutating it — and the one bookkeeping trick (the write barrier) that keeps live objects from vanishing.

**Tier:** 6/10 - Incremental Marking and Barriers | **Lesson handle:** `tricolor-and-write-barriers`

## Intuition

Imagine you're taking inventory in a warehouse that never closes.

You walk the aisles with a clipboard, checking off every box that's connected — by string, say — to the front office. Checked boxes get a black sticker. Boxes you've *found* but whose strings you haven't followed yet get a gray sticker. Everything else is unstickered — white. When you finish, every white box goes in the dumpster, because nothing reachable led to it.

If the warehouse were closed, this would be trivial: freeze everything, walk the strings, done. That's the stop-the-world marking you met in lesson 4. But the warehouse is open. Workers keep moving strings around *while you're walking*.

Here's the nightmare scenario. You've already black-stickered box A — you're done with it, you'll never look at it again. A worker now ties a string from A to a white box W. Then, before you get there, the same worker cuts the *only other* string leading to W — the one from a gray box you hadn't processed yet. Now W is genuinely reachable (A points to it), but from your point of view it's invisible: you'll never revisit A, and no gray box leads to W anymore. At the end of your walk, W is still white. You throw away a box that's in use.

That's the whole problem of incremental and concurrent marking in one image. The fix is not to re-walk everything (that defeats the purpose) but to make the *workers* participate: every time a worker ties or cuts a string, they do one tiny extra step — like slapping a gray sticker on the box involved — so the inventory can never miss a live box. That tiny extra step, compiled into every pointer write your program performs, is the **write barrier**.

## What's actually happening

### Why we're slicing the mark phase at all

Lesson 4 left you with a hard constraint: a full mark of the heap takes time proportional to the live set, and doing it in one stop-the-world pause means pauses grow with your heap. Lesson 5's generational trick shrinks *most* pauses by collecting only the nursery, but the old generation still needs full marks eventually, and on multi-gigabyte heaps a monolithic old-gen mark is exactly the multi-hundred-millisecond pause that pages you at 3 a.m.

The escape is to split marking into many small increments interleaved with the running program (incremental marking), or to run it on other threads entirely while the program executes (concurrent marking — lesson 7's territory). Either way, you've created a new problem class: the **mutator** — GC literature's name for your actual program, the thing that *mutates* the object graph — is changing the graph out from under the collector mid-traversal. The tricolor abstraction is the framework for reasoning precisely about when that's safe and when it isn't.

### The tricolor abstraction

The abstraction comes from Dijkstra, Lamport, and colleagues' classic work on "on-the-fly" garbage collection in the 1970s. Every object in the heap is, conceptually, one of three colors:

- **White** — not yet visited. At the end of marking, white means garbage. Every object starts white when a marking cycle begins.
- **Gray** — visited, but its outgoing pointers have not all been scanned yet. Gray objects are the collector's work list: the frontier of the traversal.
- **Black** — visited *and* fully scanned. The collector is done with this object and will not look at it again this cycle.

Marking is then just this loop:

1. Color the roots gray (stack slots, globals, registers — lesson 2's root set).
2. While any gray object exists: pick one, scan its fields, color every white object it points to gray, then color the object itself black.
3. When the gray set is empty, marking is complete. Black = live, white = garbage. Reclaim white.

Note what the colors are physically. There is no `color` byte on your objects in most runtimes. "Black" is typically a set mark bit plus "not on the work list." "Gray" is a set mark bit plus "on the work list" (a mark stack or work-stealing deque). "White" is a clear mark bit. The colors are a way of *talking about* mark state, not usually a literal field.

```mermaid
stateDiagram-v2
    [*] --> White: cycle begins (all objects)
    White --> Gray: discovered (reachable from a root or a scanned object)
    Gray --> Black: all fields scanned
    Black --> [*]: survives; swept next cycle as White
    White --> [*]: never discovered — reclaimed as garbage
```

**Every object marches one way through white → gray → black; whatever is still white when the gray set empties is garbage.**

Two properties make this loop correct in the stop-the-world case:

- **Monotonicity:** objects only darken. White → gray → black, never backward (within one cycle).
- **The no-skip rule:** an object goes black only after all its referents are at least gray.

Together they give you the invariant that matters:

> **A black object never points directly to a white object.**

This is the **strong tricolor invariant**. If it holds when the gray set drains, then every live object was discovered: any path from a root to a live object must pass through the frontier, and the frontier isn't allowed to skip anything. In a stop-the-world mark, the invariant holds for free — nothing is mutating the graph, so the only pointer-color combinations that exist are the ones the traversal itself creates, and the traversal never creates black→white edges.

### How the mutator breaks it

Now interleave the mutator. Between any two marking increments, your program runs arbitrary code: it allocates, it writes pointers into fields, it overwrites pointers. Pointer writes are the dangerous part, and there is exactly one shape of disaster.

For the collector to lose a live object — to finish marking with a reachable object still white — **both** of the following must happen during the same marking cycle (this two-condition formulation is the standard one in Jones, Hosking, and Moss's *Garbage Collection Handbook*):

1. The mutator stores a pointer to a white object into a **black** object (creating a black→white edge the collector will never see, because it's done with black objects), **and**
2. The mutator destroys every path from a **gray** object to that white object (so the frontier can never reach it either).

If only (1) happens, you're fine: some gray object still leads to the white object, and the traversal will find it through that path. If only (2) happens, you're also fine: the white object's only reference now lives in a black object — wait, no, if (1) didn't happen, then after (2) the object is simply unreachable, and collecting it is correct. It takes the *conjunction*: hidden behind black, and cut off from gray.

Here's the concrete failure, the same one from the warehouse, in object terms:

```mermaid
sequenceDiagram
    participant M as Mutator
    participant C as Collector
    Note over C: A is BLACK (fully scanned)<br/>B is GRAY (on work list)<br/>W is WHITE (only B points to it)
    C->>C: pauses marking, yields to mutator
    M->>M: A.field = W   (black A now points to white W)
    M->>M: B.field = null (last gray→W path destroyed)
    M->>C: yields back
    C->>C: scans B — finds no pointer to W
    C->>C: gray set empty, marking "complete"
    Note over C: W is still WHITE but reachable via A<br/>W gets swept — live object freed
```

**Two ordinary pointer writes between marking increments hide a live object from the collector forever — this is the lost-object problem, and it's a use-after-free factory.**

Notice the asymmetry with a plain data race: this isn't corruption from unsynchronized access to one word. Each individual operation is perfectly well-formed. The bug is *semantic* — the collector's snapshot of "what's reachable" silently diverged from reality, and the symptom (freeing a live object, then something else reusing that memory) surfaces arbitrarily far from the cause. This is why incremental collectors that get barriers wrong produce some of the most miserable bugs in systems programming.

And note what the mutator did *not* need: no allocation, no exotic operation. `a.field = w; b.field = null;` — two of the most common statements in any program. You cannot forbid these. You have to instrument them.

### Write barriers: making the mutator cooperate

A **write barrier** is a small piece of code the compiler (or interpreter) emits alongside every pointer store into the heap. Its job is to make one of the two disaster conditions impossible. Since the disaster needs *both* conditions, killing either one restores correctness — and that choice gives you the two classic barrier families.

**Family 1: Insertion barriers (incremental-update) — attack condition (1).**
Don't let a black→white pointer survive unnoticed. When the mutator writes a pointer, the barrier checks the colors involved and re-grays something:

- **Dijkstra-style barrier:** on `obj.field = target`, if `target` is white, shade it gray. Now the "hidden" object is on the work list; it can't be missed. This directly maintains the strong tricolor invariant — a black→white edge never exists for more than an instant.
- **Steele-style barrier:** on the same write, if `obj` is black and `target` is white, revert `obj` to gray so the collector rescans it. Same invariant, restored from the other end; it's more precise (the collector re-derives what's actually reachable from `obj` at rescan time, so less over-marking) at the cost of rescanning work.

These are called *incremental update* because the collector's view is incrementally patched to track new pointers as they're installed: objects that become reachable mid-cycle get marked. V8's incremental marker uses a Dijkstra-style insertion barrier, and Go's collector used a pure Dijkstra insertion barrier before Go 1.8.

- **Family 2: Deletion barriers (snapshot-at-the-beginning, SATB) — attack condition (2).**
Don't let the last gray-reachable path to a white object be destroyed silently. The **Yuasa-style barrier** fires on the *overwrite*: on `obj.field = target`, before installing the new value, look at the **old** value being overwritten — if it's white, shade it gray. Now cutting the string can't hide anything: the thing the string used to lead to gets stickered at the moment of the cut.

The net effect is that everything reachable *at the moment marking started* stays marked — hence "snapshot at the beginning." The collector logically marks the object graph as it existed at cycle start, plus everything allocated during the cycle (new objects are typically allocated black or gray during marking — "allocate black" — so they can't be swept this cycle either).

Deletion barriers maintain a relaxed invariant, the **weak tricolor invariant**: black→white pointers are allowed to exist, *provided* every white object pointed to by black is still reachable from some gray object through a chain of white objects. The Yuasa barrier guarantees exactly that proviso — no gray-to-white path is ever destroyed without the white side being shaded — so the conjunction of disaster conditions still can't occur.

The two families have a real tradeoff, which is why both survive in production collectors:

| | Insertion (Dijkstra/Steele) | Deletion (Yuasa / SATB) |
|---|---|---|
| Fires on | The new pointer being written | The old pointer being overwritten |
| Kills condition | (1): hidden black→white edge | (2): silent cut of gray→white path |
| Invariant maintained | Strong tricolor | Weak tricolor (snapshot) |
| Objects that become unreachable mid-cycle | Can be collected this cycle if never re-grayed | Survive until next cycle (snapshot retains them — "floating garbage") |
| Objects newly linked mid-cycle | Marked via barrier | Rely on allocate-black + the fact that the *source* pointer they came from was in the snapshot or is a root |
| Characteristic cost | Marks some objects that die immediately after being stored | Retains everything the snapshot saw; barrier fires even on writes that just null things out |
| Notable users | V8 incremental marking; Go pre-1.8 | JVM G1 concurrent marking; Shenandoah's marking phase |

(Lesson 7 picks this table back up in the fully concurrent setting, where floating garbage and termination get more interesting.)

One production wrinkle worth knowing now because it beautifully illustrates *why* the theory matters: **roots are the loophole in both families.** Stacks and registers are written far too often to barrier every write — nobody instruments `mov` into a register. So collectors treat stacks specially. With a pure insertion barrier, a mutator can launder a white pointer through an unbarriered stack slot: load W's address into a local, null out the heap pointer (no insertion barrier fires on the null store in Dijkstra's scheme — nothing new is being inserted... actually the overwrite of a heap pointer *with* a stack-held copy is the issue: the only heap copy is gone, and the surviving reference lives in an unscanned register). The classic fix is to **rescan stacks at the end of marking** inside a short stop-the-world pause — which is exactly what pre-1.8 Go did, and that rescan was its dominant pause contributor on programs with many goroutine stacks. Go 1.8 introduced the **hybrid write barrier** (designed by Austin Clements and Rick Hudson): a Yuasa-style deletion barrier combined with Dijkstra-style shading of the incoming value, plus the rule that stacks that have been scanned allocate/write "black." The combination removes the need for the end-of-cycle stack rescan entirely, which is a large part of how Go got its pauses reliably into the sub-millisecond range. You don't need to memorize the hybrid barrier's exact shading rule; you *should* remember the shape of the story: **barrier design choices trade barrier cost against rescan/termination cost, and the root set is always the negotiated exception.**

### What barriers cost, and where they hide

A write barrier is a tax on every heap pointer store your program executes, forever, whether or not a GC cycle is running. Runtimes work hard to shrink it:

- **Conditional activation:** most collectors only need the tricolor barrier *during marking*. V8, for instance, compiles the barrier with a fast-path check so that outside of incremental marking it does (almost) nothing beyond the generational bookkeeping. (Remember from lesson 5: the *generational* write barrier — recording old→young pointers in remembered sets or card tables — is a separate, always-on barrier. Real runtimes often fold both jobs into one emitted code sequence.)
- **Filtering:** barriers skip stores of null, stores of immediates (small integers encoded in the pointer, like V8's Smis), and stores into objects the runtime can prove are already appropriately colored.
- **Buffering:** rather than doing marking work inline, many barriers just log the pointer into a thread-local buffer (G1 calls these SATB buffers) that GC threads drain later. The mutator's inline cost is a couple of loads, a predictable branch, and occasionally a buffer append.

The costs are real but modest in well-engineered runtimes — typically low single-digit percent throughput in the folklore, though the honest number is workload-dependent and you should measure rather than quote. The important asymmetry: **read barriers** (instrumenting every pointer *load*) are far more expensive as loads vastly outnumber stores, which is why most collectors in this lesson's lineage avoid them — and why ZGC's cheap "load barrier via pointer coloring" trick (lesson 8) was such a big deal.

> **Common misconception:** "The write barrier is a lock" or "barriers make my writes atomic." No. A write barrier is not synchronization and provides none; it's a bookkeeping side effect — shade an object, append to a buffer — attached to the store. Ordinary data races in your program are just as racy with a GC barrier present. Conversely, GC barriers are also not *memory* barriers (fences) in the CPU sense, despite the miserable name collision; a concurrent collector may additionally need fences, but that's a separate mechanism solving a separate problem.

### Termination: how does marking ever finish?

One subtlety worth planting now: with an insertion barrier, the mutator keeps re-graying objects, so the gray set can keep refilling while the collector tries to drain it. Incremental collectors handle this by making marking pace itself against allocation (do *k* units of marking work per *n* bytes allocated — V8 does this inside allocation slow paths) and by finishing the final drain, plus any root rescans, inside a short pause where the mutator can't interfere (V8's "finalization" pause at the end of incremental marking). SATB collectors have an easier termination story — the snapshot is fixed, so the work is bounded by the cycle-start heap plus allocations — at the price of floating garbage. Lesson 7 develops this into the full pacing-versus-allocation arms race.

## The workflow (copy this)

When you need to reason about *any* incremental/concurrent marking scheme — reading a runtime's source, evaluating a blog post's claims, debugging a suspected GC bug in a runtime you're hacking on — run this checklist:

1. **Assign colors.** For the mechanism described, identify what physically constitutes white, gray, and black. (Mark bit? Presence on a work list? Position relative to a scan pointer? Region metadata?) If you can't point at the gray set, you don't understand the collector yet.
2. **State the invariant it claims.** Strong (no black→white edges, ever) or weak (black→white allowed if a gray→…→white path guards it)? Every correct scheme maintains one of these or something provably equivalent.
3. **Attack it with the two-condition test.** Try to construct a mutator interleaving where (1) a white object's reference gets stored into a black object AND (2) all gray-reachable paths to it are destroyed. Walk pointer-write by pointer-write. If you can build the interleaving, the scheme is broken; if the barrier provably blocks one condition on every interleaving, it's sound.
4. **Probe the root loophole.** Stacks and registers are almost never barriered. Ask: can a white pointer survive *only* in a stack slot or register while its heap copies are destroyed? What closes the hole — end-of-mark stack rescan, per-stack scan state with black allocation, or a deletion barrier making the question moot?
5. **Check termination and pacing.** Can the mutator re-gray faster than the collector drains? What bounds the cycle — snapshot fixity (SATB), a pacing formula tying mark work to allocation, or a final stop-the-world drain?
6. **Price the barrier.** What runs on every store when marking is *off*? When it's *on*? Is the slow path inline or buffered? This is where the throughput tax lives.

Steps 3 and 4 are the ones that catch real bugs. Published, deployed collectors have shipped barrier holes that this exact adversarial-interleaving exercise finds.

## Produce the artifact

Build a tricolor marking simulator with a pluggable write barrier, and use it to *demonstrate the lost-object bug and both classic fixes*. This is the rare GC concept you can fully reproduce in 150 lines with no runtime hacking.

**Spec** (any language; JS/Python are fine):

1. Model a heap as objects with identity and a list of pointer fields, plus a designated root set. Give every object a `color` field: `WHITE | GRAY | BLACK`.
2. Implement `markStep()`: pop one gray object, shade its white referents gray, blacken it. Implement `markDone()` = gray set empty, and `sweep()` = delete all white objects (record which).
3. Implement mutator operations `write(obj, fieldIndex, target)` and a barrier hook: `barrier(obj, oldValue, newValue)` called on every write. Ship three barrier implementations:
   - `none` — do nothing;
   - `dijkstra` — if `newValue` is white, shade it gray;
   - `yuasa` — if `oldValue` is white, shade it gray.
4. Script the killer interleaving from this lesson: build `root → B → W` and `root → A`; run mark steps until A is black and B is gray; then `write(A, 0, W)` followed by `write(B, 0, null)`; finish marking; sweep.
5. Produce a table (printed or markdown) of `barrier × outcome`: with `none`, W is swept while reachable (print the reachability check that proves the bug); with `dijkstra` and with `yuasa`, W survives. Then add one more scenario showing the *cost* difference: an object that dies mid-cycle (`write(B, 0, null)` with no re-linking) — show that Yuasa retains it until next cycle (floating garbage) while Dijkstra-with-no-store lets it die this cycle.

**Done when:** the no-barrier run demonstrably frees a reachable object, both barriers demonstrably prevent it, and your floating-garbage scenario shows the SATB retention effect. Keep the script; lesson 7 extends this mental model to concurrent termination, and lesson 8's runtime tour will keep referring back to "which barrier is this?"

## Pitfalls

- **Assuming the colors are stored per-object as an enum.** They're usually a mark bit plus work-list membership. This matters when reading runtime source: you'll search for "gray" and find a deque instead. (Go's heap tracks mark bits in separate bitmaps; "gray" = marked + on a work buffer.)
- **Thinking one bad pointer write is enough to lose an object.** It takes the conjunction — hide behind black *and* cut from gray. People "fix" hypothetical single-condition scenarios with unnecessary barrier work, or conversely fail to see a real bug because each individual write looked harmless.
- **Conflating GC write barriers with CPU memory barriers.** Same word, unrelated mechanisms. A GC write barrier is bookkeeping code; a memory barrier is an ordering fence. Concurrent collectors may need both, separately.
- **Conflating the tricolor barrier with the generational barrier.** Lesson 5's remembered-set barrier records old→young pointers and is typically always on; the tricolor barrier protects marking and is typically active only during a cycle. Runtimes fuse them in one code sequence, which makes them easy to mistake for one mechanism.
- **Forgetting the roots.** Stack and register writes are unbarriered in essentially every production design. Any correctness argument that doesn't explicitly account for pointers living only in stacks/registers is incomplete — this exact gap is what forced Go's stack rescans and motivated the 1.8 hybrid barrier.
- **Believing "incremental" means "no pauses."** Incremental marking still typically needs pauses: a start-of-cycle pause to snapshot roots, and a finalization pause to drain the last gray objects and rescan what needs rescanning. The point is bounding pause *length*, not eliminating pauses.
- **Treating floating garbage as a bug.** Under SATB, objects that die mid-cycle surviving until the next cycle is the designed-in cost of the snapshot, not a leak. It's only a problem when cycle times are long and death rates are high — a tuning concern, not a correctness one.

## Terms used

- **Mutator** — the application program, viewed from the GC's perspective as the thing mutating the object graph.
- **Tricolor abstraction** — modeling mark state as white (unvisited), gray (visited, not fully scanned), black (fully scanned).
- **Gray set / mark work list** — the collection of gray objects; the traversal frontier, physically a mark stack or deque.
- **Strong tricolor invariant** — no black object ever points to a white object.
- **Weak tricolor invariant** — black→white pointers may exist only while some gray object still reaches that white object via white paths.
- **Lost-object problem** — a reachable object remaining white at end of mark because the mutator hid it behind black and cut it off from gray.
- **Write barrier** — code emitted on every heap pointer store that does GC bookkeeping to preserve a tricolor invariant.
- **Insertion barrier (incremental update)** — barrier acting on the newly written pointer (Dijkstra: shade target; Steele: revert source to gray).
- **Deletion barrier (Yuasa)** — barrier acting on the overwritten old pointer: shade it if white.
- **Snapshot-at-the-beginning (SATB)** — the marking discipline a deletion barrier produces: everything reachable at cycle start stays live this cycle.
- **Floating garbage** — objects that die during a cycle but are retained until the next one (inherent to SATB; possible under insertion barriers too).
- **Allocate black** — coloring objects allocated during marking as already-marked so they can't be swept this cycle.
- **Hybrid write barrier** — Go 1.8's combination of deletion barrier plus shading of the incoming value, eliminating end-of-mark stack rescans.
- **Stack rescan** — re-scanning mutator stacks at end of mark to close the unbarriered-root loophole under pure insertion barriers.

## Going deeper

- **Jones, Hosking, and Moss, *The Garbage Collection Handbook*** — chapter 15 ("Incremental and concurrent collection") is the definitive treatment of the tricolor abstraction, the two disaster conditions, and the full taxonomy of barrier variants (Dijkstra, Steele, Yuasa, Boehm, and more).
- **Dijkstra, Lamport, Martin, Scholten, and Steffens, "On-the-Fly Garbage Collection: An Exercise in Cooperation" (CACM, 1978)** — the paper that introduced the tricolor formulation and the insertion barrier; also a landmark in reasoning about fine-grained concurrency, and famously subtle (early versions of the algorithm had bugs that formal scrutiny caught).
- **Yuasa, "Real-Time Garbage Collection on General-Purpose Machines" (Journal of Systems and Software, 1990)** — the origin of the snapshot-at-the-beginning deletion barrier.
- **Go proposal: "Eliminate STW stack re-scanning" (Clements and Hudson, 2016)** — the design document for Go's hybrid write barrier; a wonderfully readable real-world case study of exactly this lesson's tradeoffs. In the Go repo under `design/17503-eliminate-rescan.md`.
- **V8 blog, "Trash talk: the Orinoco garbage collector" (Degenbaev et al., 2019)** — describes V8's incremental marking, its write barrier, and how marking work is paced against allocation.
- **Wilson, "Uniprocessor Garbage Collection Techniques" (1992 survey)** — older but exceptionally clear on incremental-update vs snapshot barriers and their conservatism tradeoffs.

## Check yourself

1. State the strong tricolor invariant and explain, in one or two sentences, why marking is correct if it holds when the gray set drains.
2. What are the *two* conditions that must both occur for the collector to lose a live object? Give the two-line mutator code sequence that realizes them.
3. A Dijkstra insertion barrier and a Yuasa deletion barrier each block one of those two conditions. Which blocks which, and what does each barrier physically do on `obj.field = target`?
4. Why do pure insertion-barrier collectors need to rescan stacks (or do something equivalent) before finishing marking, and how did Go 1.8 eliminate that rescan?
5. Under an SATB collector, an object becomes unreachable halfway through the marking cycle. What happens to it, what is this phenomenon called, and is it a correctness bug?

<details><summary>Answers</summary>

1. Strong invariant: no black object ever points to a white object. If it holds at drain time, then every reachable-but-unmarked (white) object would have to be reachable from a root or black object without passing through gray — impossible, since roots were grayed and black objects have no white referents. So all live objects are non-white, and sweeping white is safe.
2. (1) A pointer to a white object is stored into a black object, and (2) every path from a gray object to that white object is destroyed, within the same cycle. `A.field = W;` (A black, W white) followed by `B.field = null;` (B gray, holder of the last other path to W).
3. Dijkstra blocks condition (1): on the write, if `target` is white, shade it gray — so no unnoticed black→white edge survives. Yuasa blocks condition (2): before overwriting, if the *old* value is white, shade it gray — so no gray→white path is destroyed silently.
4. Stack and register writes are not barriered, so the mutator can keep the only reference to a white object in a stack slot while destroying all barriered heap copies; the insertion barrier never fires for the stack write, so the object stays hidden until a final stack rescan finds it. Go 1.8's hybrid write barrier (Yuasa-style deletion barrier plus Dijkstra-style shading of the incoming value, with scanned stacks writing/allocating black) makes it impossible for a stack to hide the sole reference to a white object, removing the end-of-cycle rescan.
5. It stays marked and survives the cycle, because SATB guarantees everything reachable at cycle start is retained; it's reclaimed in a later cycle. This retained-but-dead memory is floating garbage — a designed-in efficiency cost of the snapshot discipline, not a correctness bug.

</details>

## TL;DR

- Incremental/concurrent marking interleaves the collector with a running mutator, so the object graph mutates mid-traversal; the tricolor abstraction (white = unvisited, gray = frontier/work list, black = done) is the standard framework for reasoning about when that's safe.
- Marking = gray the roots, repeatedly scan a gray object's fields (whitening referents to gray) and blacken it; when gray is empty, white is garbage.
- Correctness hinges on an invariant: **strong** = no black→white pointer exists; **weak** = black→white allowed only while a gray→…→white path still guards the white object.
- Losing a live object requires **both**: a white object's reference stored into a black object, *and* destruction of every gray-reachable path to it. Two ordinary pointer writes suffice.
- Write barriers instrument every heap pointer store to kill one condition: **insertion** barriers (Dijkstra shades the new target; Steele re-grays the source) kill condition 1 and maintain the strong invariant; **deletion** barriers (Yuasa shades the overwritten old value) kill condition 2 and yield snapshot-at-the-beginning semantics.
- SATB's price is floating garbage (mid-cycle deaths survive until next cycle) but easier termination; insertion barriers collect fresher garbage but face re-graying and need end-of-mark rescans.
- Stacks and registers are unbarriered — the perennial loophole; pure insertion-barrier designs close it with stop-the-world stack rescans, and Go 1.8's hybrid (deletion + insertion) barrier eliminated the rescan.
- GC write barriers are bookkeeping, not synchronization and not CPU fences; they're filtered, buffered, and mostly dormant outside marking, and are distinct from (but often fused with) lesson 5's generational barrier.
- "Incremental" bounds pause length, it doesn't eliminate pauses: cycles still start and finish with short stop-the-world steps.
