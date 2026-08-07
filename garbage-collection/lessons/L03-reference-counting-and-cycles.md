# Reference Counting and the Cycle Problem
> Refcounting reclaims memory the instant the last pointer drops — but two objects pointing at each other can keep themselves alive forever, and the fixes (cycle detectors, weak references) define half the runtimes you use.

**Tier:** 3/10 - Reference Counting | **Lesson handle:** `refcounting-and-cycles`

## Intuition

Picture a shared conference room with a sign-in clipboard on the door. Every person who wants the room writes their name on the clipboard when they enter and crosses it off when they leave. The rule for the janitor is beautifully simple: **the moment the clipboard hits zero names, clean the room and lock it.** No scheduled sweeps of the whole building, no "is anyone still using this?" investigations. The room's own paperwork tells you, instantly and locally, when it's dead.

That's reference counting. Every object carries a small integer — its reference count — tracking how many pointers currently refer to it. Store a pointer to the object somewhere: increment. Overwrite or discard a pointer: decrement. Count reaches zero: free it, right now, on the spot.

Now the failure mode. Two conference rooms, A and B. Room A's clipboard has one name on it: "Room B." Room B's clipboard has one name on it: "Room A." Every actual human left the building hours ago. Neither clipboard is at zero, so the janitor never touches either room — yet no person alive can ever get into either one, because you'd need to already be inside the pair to reach them. The rooms are keeping *each other* checked out.

That's a **reference cycle**, and it is the structural blind spot of reference counting. The count answers "how many pointers point at me?" when the question that defines garbage — as Lesson 2 established — is "can a root still reach me?" Those are different questions, and cycles are exactly the case where the answers diverge.

## What's actually happening

Reference counting is one of the two root strategies for automatic memory management (the other family — tracing — is Lesson 4's territory). It was described by George Collins in 1960, the same era McCarthy described tracing for Lisp, and the two families have been trading blows ever since. Today refcounting is the backbone of CPython, Swift and Objective-C (as ARC), C++'s `shared_ptr`, Rust's `Rc`/`Arc`, PHP, and COM on Windows.

### The core mechanism

Every managed object gets a header field: the reference count. The runtime maintains one invariant:

> **The count equals the number of live pointers that refer to this object.**

Two operations maintain it:

- **Increment (retain):** whenever a new reference to the object is created — assigned to a variable, stored in a field, appended to a list, passed somewhere that keeps it.
- **Decrement (release):** whenever a reference is destroyed — a variable is overwritten or goes out of scope, a field is reassigned, a container drops the entry.

When a decrement takes the count to zero, the object is freed **immediately**. And here's the elegant part: freeing an object means all *its* outgoing pointers die too, so the runtime decrements the counts of everything the object referred to. Any of those that hit zero are freed in turn. One `release` can cascade through an entire data structure — a linked list of a million nodes dies domino-style when its head's count hits zero.

In CPython this is literal and visible. Every `PyObject` begins with an `ob_refcnt` field; the C macros `Py_INCREF` and `Py_DECREF` bump it; you can watch counts from Python with `sys.getrefcount(obj)` (which reads one higher than you'd expect, because the argument you passed *is* itself a temporary reference).

```mermaid
flowchart TD
    A["Reference destroyed\n(variable dies, field reassigned,\ncontainer entry removed)"] --> B["Decrement target's refcount"]
    B --> C{"Count == 0?"}
    C -- "No" --> D["Object stays alive.\nDone — O(1), no pause."]
    C -- "Yes" --> E["Run finalizer / deinit if any"]
    E --> F["For each pointer the object\nheld: decrement THAT target"]
    F --> G{"Any of those\nhit zero?"}
    G -- "Yes" --> E
    G -- "No" --> H["Return memory to allocator"]
```

**The takeaway: one dropped reference triggers an immediate, local, potentially cascading chain of frees — no global pause, no waiting for a collector to run.**

### What refcounting buys you

**Immediacy.** Memory is reclaimed at the exact moment it becomes garbage, not at some future collection. Peak memory footprint tracks live data closely. This is why refcounted runtimes historically thrived on memory-constrained devices — it's a large part of why Apple bet iOS on ARC rather than a tracing GC.

**Deterministic destruction.** Because the free happens at a known program point, destructors/finalizers run promptly and predictably. In CPython, a file object's `__del__` closes the file when the last reference dies; in Swift, `deinit` fires the instant the last strong reference goes away. Tracing GCs can make no such promise — finalizers run "eventually, maybe," which is why every tracing-GC language pushes you toward explicit resource management (`try-with-resources`, `using`, `defer`) instead.

**No global pauses from the count mechanism itself.** The work is smeared across execution as tiny increments and decrements. There's no stop-the-world mark phase inherent to the scheme. (Watch the caveat below — cascades and cycle detectors both reintroduce pauses through the back door.)

**Simplicity of interop.** A refcount is just a protocol: "call retain when you keep it, release when you're done." Foreign code — C extensions, plugins, other languages — can participate by following the protocol, with no need to expose stack roots to a tracer. This is a big reason CPython's C-extension ecosystem grew the way it did.

### What refcounting costs you

**Mutator overhead on every pointer write — and many reads.** Each assignment of a pointer is now two counter updates (increment the new target, decrement the old). Even *passing* an object around can require count traffic. Tracing collectors do zero work on pointer assignment (until write barriers enter the picture in Lesson 6, and even those are cheaper than a count update pair). This throughput tax is the classic argument against refcounting.

**The counts trash caches and fight threads.** Incrementing a count *writes to the object's header*, so even read-mostly workloads dirty cache lines. In a multithreaded runtime the updates must be atomic or otherwise synchronized, and atomic read-modify-write on shared hot objects is expensive contention. This is precisely the wall CPython's Global Interpreter Lock papers over: with the GIL serializing bytecode execution, plain non-atomic increments are safe. Remove the GIL and every refcount becomes a synchronization point — which is why the free-threaded CPython work (PEP 703) had to redesign the counting scheme itself (techniques in that family include biased and deferred counting; the details are evolving, so treat specifics as moving targets). Related trivia with real consequences: refcount updates ruin copy-on-write memory sharing after `fork()`, because merely *looking* at objects writes to their pages — CPython 3.12's immortal objects (PEP 683, fixed refcounts for `None`, `True`, small ints, etc.) exist substantially to stop those pages from being dirtied.

**Cascades make "no pauses" a lie at the tail.** Drop the last reference to the root of a huge structure and the thread that did it pays for freeing the whole thing, right then. Deterministic, yes; bounded, no.

**Space.** Every object carries a count field. For a heap of tiny objects this is real overhead.

**And the big one: cycles.**

### The cycle problem, precisely

Recall Lesson 2's definition: an object is garbage iff it is unreachable from the roots. Reference counting doesn't compute reachability — it computes **in-degree**, the number of incoming pointers. In-degree zero *implies* unreachable (nothing points at you and you're not a root), so refcounting never frees a live object. But unreachable does *not* imply in-degree zero: a group of objects can point at each other, holding every count in the group above zero, while no path from any root reaches the group at all.

Minimal reproduction, in Python terms:

```python
a = Node()      # a's count: 1 (variable a)
b = Node()      # b's count: 1 (variable b)
a.other = b     # b's count: 2
b.other = a     # a's count: 2
del a           # a's count: 1  <- held by b.other
del b           # b's count: 1  <- held by a.other
# No root can reach either node. Both counts are 1. Pure refcounting leaks both, forever.
```

```mermaid
graph TD
    subgraph roots["Roots (stack, globals)"]
        R["(no remaining variable)"]
    end
    subgraph cycle["Unreachable island — every count > 0"]
        A["Node a\nrefcount = 1"] -- "a.other" --> B["Node b\nrefcount = 1"]
        B -- "b.other" --> A
    end
    R -.->|"no path exists"| A
```

**The takeaway: the counts inside the island are nonzero because the island's members vote for each other — reachability from roots is what actually matters, and no count update will ever discover it.**

Cycles are not exotic. They arise constantly from ordinary designs:

- **Parent ↔ child:** a tree node holds its children *and* each child holds a `parent` back-pointer. Every parent-child pair is a 2-cycle.
- **Delegates and callbacks:** a view controller owns a view; the view holds a delegate reference back to the controller. The classic iOS leak.
- **Closures capturing `self`:** an object stores a closure (as a handler/callback) and the closure's captured environment references the object. Swift's retain-cycle folklore is mostly this one shape.
- **Observer lists:** a subject holds its observers; observers hold the subject to unsubscribe later.
- **Caches:** an object holds a cache that maps keys back to (related) objects that reference the holder.
- **Doubly-linked anything.**

> **Common misconception:** "Cycles are a rare corner case — I'd notice if I created one." Backwards. Back-pointers, delegates, and self-capturing closures are *default idioms* in ordinary object-oriented and event-driven code. In a pure refcounting system the safe assumption is that your object graph is full of cycles unless you designed it not to be. The question is never "did I create a cycle?" but "which mechanism is responsible for the cycles I inevitably created?"

### Fix #1: a backup cycle collector (the CPython answer)

One response: keep refcounting as the primary, immediate mechanism, and bolt on a secondary collector whose only job is finding dead cycles. This is CPython's design — `ob_refcnt` does the everyday work, and the `gc` module's **cyclic garbage collector** periodically hunts for unreachable islands.

CPython's detector exploits a clever piece of arithmetic rather than doing a full trace from roots. Sketch of the idea:

1. Track only **container objects** (lists, dicts, instances, tuples — things that can hold references; ints and strings can't participate in cycles and are exempt).
2. For the tracked objects, compute how many of each object's incoming references come *from other tracked objects in the candidate set*. Subtract those internal references from each refcount.
3. Any object whose adjusted count is still above zero is referenced from *outside* the set — from a root, or from an untracked object. It's alive.
4. Everything reachable from those externally-referenced survivors is alive too. Whatever remains is a set of objects kept alive **only by each other**: dead cycles. Tear them down.

CPython runs this in **three generations** (a preview of Lesson 5's theme, applied to a cycle detector): new containers go in generation 0, survivors migrate to older generations, and younger generations are scanned far more often. Collection triggers when allocation/deallocation counts cross thresholds (`gc.get_threshold()` shows them — 700 net allocations for gen-0 by default in CPython 3.x, though treat exact numbers as implementation detail). The detector *is* a pause — the arithmetic above stops Python execution while it runs — which is why latency-sensitive Python services sometimes `gc.disable()` and either tune thresholds or run `gc.collect()` at chosen moments. Instagram's engineering team famously published about disabling the cyclic GC entirely in their CPython fleet (chasing copy-on-write sharing, among other things) — an existence proof that the detector is a bolt-on you can remove *if* you're disciplined about cycles.

So CPython's real answer to "refcounting or tracing?" is **both**: refcounts do the immediate, deterministic 95%, and a tracing-flavored detector mops up the cycles.

### Fix #2: weak references (the Swift/ARC answer — and everyone's tool)

The other response: don't detect cycles after the fact — **prevent them from forming**, by making one edge of every would-be cycle a reference that doesn't count.

A **weak reference** points at an object without incrementing its count. It therefore cannot keep the object alive. The defining behavior: when the object dies, the weak reference doesn't dangle — the runtime **nils it out** (Swift `weak`, Python `weakref.ref` returning `None` when dereferenced after death) so you can safely observe "it's gone."

Swift/Objective-C ARC (**Automatic Reference Counting** — the compiler inserts retain/release calls at compile time; there is *no* runtime cycle detector at all) makes this the entire cycle strategy, and gives you two flavors:

- **`weak`**: optional, auto-nils when the target dies. Use when the reference can legitimately outlive the target — delegates, back-pointers whose target may go away first.
- **`unowned`**: non-optional, *not* nilled — dereferencing after the target dies is a runtime trap (a deliberate crash, not undefined behavior). Use only when the referrer provably never outlives the target. It's the "I promise" version: cheaper and more convenient, and it converts a lifetime mistake into a crash instead of a leak.

The design rule that resolves almost every case: **draw the ownership graph, and make it a DAG of strong references.** Strong edges point from owner to owned — parent → child, controller → view, subject → its subscription list. Every back-edge — child → parent, view → delegate, closure → captured self (`[weak self]` in Swift capture lists) — goes weak. Ownership flows one direction; observation flows back over non-owning edges. If your strong edges form a DAG, cycles are structurally impossible.

```mermaid
graph TD
    P["Parent / Controller\n(owner)"] -->|"strong (counts)"| C["Child / View\n(owned)"]
    C -.->|"weak (does not count,\nauto-nils on death)"| P
    P -->|"strong"| H["Stored closure / handler"]
    H -.->|"weak self capture"| P
```

**The takeaway: strong edges form the ownership DAG pointing downward; every back-pointer, delegate, and self-capture goes weak — that single convention makes retain cycles structurally impossible.**

Weak references aren't only a refcounting tool, and they aren't only for cycle-breaking. Tracing-GC languages have them too (Java's `WeakReference`, JS's `WeakRef`/`WeakMap`), where the collector treats weak edges as non-marking. The second canonical use everywhere: **caches and registries** — a `WeakMap`/`weakref.WeakValueDictionary` lets you associate data with objects without your bookkeeping table becoming the thing that immortalizes them.

### The two strategies, honestly compared

Refcounting vs. tracing is a genuine tradeoff, not a solved question — and the deepest result in the field says so. Bacon, Cheng, and Rajan's "A Unified Theory of Garbage Collection" (OOPSLA 2004) showed the two are duals: tracing starts from the roots and finds the *live* objects (computing reachability forward); refcounting starts from death events and finds the *dead* ones (propagating unreachability). Every production collector is a hybrid sitting somewhere on the line between them — CPython is refcounting with a tracing-shaped cycle patch; generational tracing collectors (Lesson 5) borrow refcounting-like remembered-set bookkeeping. Once you see the duality you stop asking "which is better?" and start asking "which costs does this workload tolerate?"

| Dimension | Reference counting | Tracing (preview of L4-L7) |
|---|---|---|
| When garbage is found | Immediately, at last-release | Later, when a collection runs |
| Cycles | Blind spot — needs detector or weak-ref discipline | Handled for free (unreachable is unreachable) |
| Mutator cost | Count update on every pointer write; header writes hurt caches | Near-zero on writes (until barriers, L6) |
| Pauses | None inherent; cascading frees + cycle detector pauses at the tail | Stop-the-world by default; a whole field of fixes (L6-L7) |
| Finalizers | Prompt, deterministic | Eventually, maybe |
| Memory footprint | Tracks live set tightly + per-object count field | Heap headroom needed; garbage floats until collection |
| Threads | Atomic count updates contend (see: GIL) | Tracer syncs with mutators (safepoints, L7) |
| Throughput cost location | Smeared over all execution | Concentrated in collection phases |

## The workflow (copy this)

When you're in a refcounted runtime (Python, Swift, `shared_ptr`-heavy C++) and designing or debugging object lifetimes:

1. **Draw the ownership graph.** Boxes for objects, solid arrows for strong references, in the direction owner → owned. Do it on paper for anything non-trivial.
2. **Hunt for strong cycles.** Any loop you can trace following only solid arrows is a leak (in ARC/`shared_ptr`) or cycle-detector fodder (in Python). Pay special attention to the usual suspects: back-pointers, delegates, stored closures/callbacks capturing their owner, observer lists, caches.
3. **Break each cycle at the non-ownership edge.** Ask "who owns whom?" — the answer picks the edge: keep owner → owned strong, make the reverse edge weak (`weak`/`unowned` in Swift, `weakref` in Python, `weak_ptr` in C++). If you can't answer who owns whom, that's a design smell to resolve first, not a GC problem.
4. **Verify empirically, don't trust the diagram.**
   - *Python:* `gc.collect()` returns the number of unreachable objects found — a nonzero return after your workload means you're making cycle garbage. `gc.set_debug(gc.DEBUG_SAVEALL)` stashes what the detector found in `gc.garbage` so you can inspect exactly which of your types cycle. `weakref.ref(obj)` returning `None` proves an object actually died.
   - *Swift:* add a `deinit { print(...) }` to the suspect class and confirm it fires; use Xcode's Memory Graph Debugger, which draws the retain cycle for you.
5. **For deliberate long-lived associations** (caches, registries, memoization keyed by objects), reach for the weak collection types first — `weakref.WeakValueDictionary`/`WeakKeyDictionary`, `NSMapTable` with weak options — so the bookkeeping never becomes the owner.
6. **Only then tune.** If profiling shows cycle-detector pauses in Python (`gc.set_debug(gc.DEBUG_STATS)` prints per-collection timing), consider raising thresholds, `gc.freeze()` after startup, or scheduling `gc.collect()` at idle moments. Tuning before steps 1-5 is treating symptoms.

## Produce the artifact

Build a **cycle demonstration lab**: one Python file, `refcount_lab.py`, that proves all four claims of this lesson with observable output. Keep the finished script + a short transcript of its output.

1. **Prove immediacy.** Define a class with `__del__` printing `"freed"`. Create an instance, `del` the variable, and show `"freed"` prints *before* the next statement — no `gc.collect()` needed. Confirm with `sys.getrefcount` along the way (and note the +1 it reports).
2. **Prove the cascade.** Build a 100,000-node singly-linked list where only the head is referenced, with a counter incremented in `__del__`. Delete the head reference and show the entire chain's destructors ran immediately. (Bonus honesty point: note that CPython avoids blowing the C stack on this via a trashcan mechanism — the cascade is real but implemented iteratively.)
3. **Prove the blind spot.** Create the two-node cycle from this lesson with `gc.disable()` in force. `del` both variables, take a `weakref` to one node beforehand, and show the weakref is still alive — the objects leaked. Then call `gc.collect()`, show its nonzero return value, and show the weakref now returns `None`. That return value is the cycle detector catching exactly what pure refcounting missed.
4. **Prove the weak-ref fix.** Rebuild the same two-node structure but make the back-pointer a `weakref.ref` (or `weakref.proxy`). Show that with the GC still disabled, deleting the variables frees both objects immediately (weakref goes dead, `__del__` fires) — the cycle never existed, so the detector was never needed.

You've earned the rung when you can predict, before running each section, exactly what will print and *why* — and when your explanation for section 3 uses the word "unreachable," not "unused."

## Pitfalls

- **Believing "Python is garbage collected" means tracing.** CPython is refcounting-first; the `gc` module is only the cycle patch. Consequences people miss: objects (usually) die deterministically, `__del__` timing is (usually) predictable, and `gc.disable()` does *not* mean "memory is never freed" — it means "cycles are never freed."
- **Writing code that depends on refcount immediacy, portably.** PyPy uses a tracing GC; the same `open(...)` -left-to-die idiom that closes files instantly on CPython closes them "whenever" on PyPy. Use `with` blocks; treat prompt finalization as a CPython implementation detail, not a language guarantee.
- **`unowned`/dangling-adjacent overconfidence.** Reaching for `unowned` (or a raw back-pointer in C++) because `weak` felt like ceremony, then having the lifetime assumption break in an edge path. `weak` degrades to `nil`; `unowned` degrades to a crash. Choose crash-on-violation only when you actually want that tripwire.
- **Breaking the cycle on the wrong edge.** Making the *owner's* reference weak "to be safe" means your object dies while still in use — the child evaporates out from under the parent. Weakness goes on the back-edge, decided by ownership, never by which line of code was easier to edit.
- **Forgetting closures are objects that hold references.** `self.callback = lambda: self.refresh()` is a cycle in one line (object → closure → captured self). In Swift, every escaping closure stored on `self` that mentions `self` needs a capture-list decision.
- **`__del__` on objects that participate in cycles.** Historically a serious CPython trap: the cycle detector couldn't safely order finalizers in a dead cycle (pre-3.4 it refused and parked such objects in `gc.garbage`; PEP 442 fixed the common cases in 3.4). Modern Python handles it far better, but "finalizer + cycle" remains a combination to design away rather than lean on.
- **Assuming refcounting means no pauses, ever.** Cascading frees pause the freeing thread; CPython's cycle detector pauses everything. The pauses are smaller and differently distributed than a stop-the-world tracer's — they are not absent.
- **Sprinkling `gc.collect()` as a performance ritual.** Forcing full collections in a hot loop adds pauses; it fixes nothing unless you actually produce cycle garbage. Measure first (`gc.get_stats()`, `DEBUG_STATS`).

## Terms used

- **Reference count** — per-object integer tracking how many references currently point at the object.
- **Retain / release (increment / decrement)** — the paired operations that maintain the count when references are created/destroyed.
- **Cascading free** — the chain reaction where freeing one object decrements its referents' counts, freeing them in turn.
- **Reference cycle** — a group of objects whose references form a loop, holding every member's count above zero even when the group is unreachable.
- **In-degree vs. reachability** — the gap that defines the cycle problem: refcounts measure incoming pointers; garbage is defined by reachability from roots.
- **Cycle detector / cyclic GC** — a secondary collector (as in CPython's `gc` module) that finds groups kept alive only by internal references.
- **Weak reference** — a reference that doesn't increment the count and can't keep its target alive; safely observes the target's death (nils out) instead of dangling.
- **`unowned`** (Swift) — a non-counting reference that is *not* nilled on target death; deref-after-death traps deliberately.
- **ARC (Automatic Reference Counting)** — Swift/Objective-C's scheme where the compiler inserts retain/release calls; no runtime cycle detector, cycles are the programmer's job via weak/unowned.
- **Ownership DAG** — the design discipline that prevents cycles: strong references form a directed acyclic graph from owners to owned; all back-edges are weak.
- **Immortal objects** — objects with a fixed refcount that is never updated (CPython 3.12+, PEP 683), used for shared singletons partly to preserve copy-on-write pages.
- **GIL (Global Interpreter Lock)** — CPython's execution lock; among its roles, it makes non-atomic refcount updates safe.

## Going deeper

- **Jones, Hosking & Moss, *The Garbage Collection Handbook* (2nd ed.)** — Chapter 5 covers reference counting proper (deferred, coalesced, and buffered variants that attack the mutator-overhead problem), and the cycle-collection algorithms including trial deletion.
- **Bacon, Cheng & Rajan, "A Unified Theory of Garbage Collection" (OOPSLA 2004)** — the duality result: tracing and refcounting as mirror images, all real collectors as hybrids. The single most reorienting paper in the field.
- **Bacon & Rajan, "Concurrent Cycle Collection in Reference Counted Systems" (ECOOP 2001)** — the trial-deletion approach to finding cycles without a global trace; the intellectual ancestor of modern local cycle collectors.
- **CPython documentation and source** — the `gc` module docs; the design discussion in CPython's own devguide ("Garbage collector design" in the CPython Developer's Guide) walks the generation thresholds and the untracking optimizations; `Include/object.h` for `ob_refcnt` in the flesh.
- **PEP 442 (Safe object finalization), PEP 683 (Immortal objects), PEP 703 (Making the GIL optional)** — three primary sources tracing how refcounting's costs shaped CPython's evolution.
- **Apple, "Automatic Reference Counting" section of *The Swift Programming Language*** — the canonical weak/unowned/capture-list treatment, with the delegate and closure examples this lesson compressed.
- **Instagram Engineering, "Dismissing Python Garbage Collection at Instagram" (2017)** — production case study of running CPython with the cycle detector off, and why copy-on-write made it worth it.

## Check yourself

1. Refcounting frees an object when its count hits zero. State precisely why this rule can never free a live object, and why it can fail to free a dead one.
2. Walk through the two-node cycle: give the refcount of each node after construction, after `a.other = b; b.other = a`, and after both variables are deleted. Why does no future program action ever change those final counts?
3. CPython has both `ob_refcnt` and the `gc` module. What does each mechanism handle, and what would break if you removed each one individually?
4. A Swift view controller stores a closure that calls `self.refresh()`. Name the cycle, name the fix, and explain when you'd choose `weak` vs `unowned` for the capture.
5. Name two costs refcounting imposes on the *mutator* (the running program) that a basic tracing collector doesn't, and one guarantee refcounting makes that tracing can't.

<details><summary>Answers</summary>

1. Count-zero implies no references exist anywhere, so no root path can end at the object — freeing it is always safe (assuming counts are maintained correctly). But the converse fails: an object can be unreachable from every root while other unreachable objects still hold references to it, keeping its count positive. Refcounts measure in-degree; garbage is defined by reachability. In-degree zero ⊆ unreachable, but not vice versa — the gap is exactly the set of dead cycles.
2. After construction: a = 1, b = 1 (one variable each). After the cross-assignment: a = 2, b = 2 (variable + the other node's field). After `del a; del b`: a = 1, b = 1 — each held solely by the other's field. No future action can change them because changing a count requires a reference to reach the object and create/destroy pointers to it, and no root path into the island exists. The counts are frozen above zero forever; pure refcounting leaks both.
3. `ob_refcnt` does the primary, immediate reclamation for all non-cyclic garbage (the vast majority) and gives prompt finalization. The `gc` module's cyclic collector periodically finds groups of container objects kept alive only by internal references. Remove the cycle detector: all acyclic garbage still reclaims fine, but every cycle leaks (the `gc.disable()` world — viable only with strict cycle discipline). Remove refcounting: nothing is ever freed at all until a `gc` pass, and CPython's cyclic collector isn't built to be the sole collector — the runtime's memory behavior and C API contract both assume the counts.
4. The cycle: controller (strong) → stored closure (strong, via capture) → controller. Fix: capture list `[weak self]` (or `[unowned self]`) so the closure's edge back to the controller doesn't count. Choose `weak` when the closure might run after the controller could be gone — you get an optional and handle `nil`. Choose `unowned` only when the closure provably cannot outlive the controller; you trade the nil-check for a deliberate crash if the assumption is ever wrong.
5. Mutator costs: (a) every pointer store performs count updates (increment new target, decrement old) — pure overhead on assignment that tracing doesn't pay; (b) count updates write to object headers, dirtying cache lines (and breaking copy-on-write page sharing), and require atomicity under threads. (Cascading-free pauses on the releasing thread also qualify.) The guarantee tracing can't match: deterministic, prompt reclamation and finalization — the object dies at the exact program point the last reference does.

</details>

## TL;DR

- Reference counting: every object carries a count of incoming references; increment on reference creation, decrement on destruction; **free immediately at zero**, cascading through referents.
- Wins: immediate reclamation, tight memory footprint, deterministic finalizers, no inherent global pauses, easy foreign-code interop. Costs: count traffic on every pointer write, cache/atomicity pain under threads, cascading-free tail pauses, a count field per object.
- Fatal blind spot: refcounts measure **in-degree**, but garbage is **unreachability**. A cycle of dead objects keeps all its own counts above zero forever — pure refcounting leaks every unreachable cycle.
- Cycles are everyday code, not corner cases: parent/child back-pointers, delegates, closures capturing `self`, observers, caches.
- Fix 1 — detect: CPython keeps refcounting primary and runs a generational **cycle detector** (`gc` module) that subtracts internal references to find islands kept alive only by each other. It's a pause; it's tunable; some shops disable it and enforce discipline instead.
- Fix 2 — prevent: **weak references** don't count and auto-nil on target death. Swift ARC has no cycle detector at all — the rule is strong-ownership DAG downward, `weak`/`unowned` on every back-edge and self-capture.
- `weak` degrades to nil; `unowned` degrades to a deliberate crash — pick by whether the referrer can outlive the target.
- Refcounting and tracing are formal duals (Bacon et al. 2004): one computes liveness from roots, the other propagates death from release events; every real collector is a hybrid.
- Debug empirically: Python `gc.collect()`'s return value, `weakref` liveness, `DEBUG_SAVEALL`; Swift `deinit` prints and the Memory Graph Debugger.
- Next rung: the other root strategy — tracing collectors that compute reachability directly (mark-sweep, mark-compact, copying).
