# Garbage Collection — The High-Level Lesson

One self-contained mini-course over the whole ladder: how automatic memory management actually works, from "what is the heap" to architect-level judgment about collectors. Everything here is written to be read aloud or listened to — no diagrams required, no code you can't hold in your head. Canon behind it: Jones, Hosking, and Moss, *The Garbage Collection Handbook*, and the V8 team's Orinoco and Trash Talk blog posts.

**How to use this:** ten parts, one per rung of the ladder. Each part gives you the Handle — the one-sentence mental model — then walks the mechanism in plain prose, works one example end to end, and closes with self-quiz questions with answers. Each part assumes only the parts before it. If you can answer the quizzes cold, you own the rung.

**The map in one breath:** Part 1, why GC exists. Part 2, what garbage even is — reachability. Part 3, reference counting and its fatal cycle. Part 4, the three tracing classics — mark-sweep, mark-compact, copying. Part 5, generations and the nursery. Part 6, tricolor marking and write barriers. Part 7, concurrent collection. Part 8, the runtime tour — V8, G1, ZGC, Go, CPython, Swift. Part 9, production practice — leaks, snapshots, tuning. Part 10, architect judgment — the latency/throughput/footprint triangle.

---

## Part 1 — The Memory Problem

### The Handle

*The heap is a hotel with no checkout desk — GC is the housekeeper who has to figure out which rooms are actually empty.*

### The Mechanism

Every running program has two main places to keep data, and they have completely different lifetimes.

The **stack** manages itself. When a function is called, its local variables get a frame; when the function returns, the frame is popped and the memory is instantly, trivially reclaimed. Lifetime equals scope. The stack is fast precisely because deallocation is implicit in the call structure — you never have to decide when stack memory dies, the return statement decides for you.

The **heap** is for everything whose lifetime does *not* match a function call. An object created in one function and returned to a caller, stored in a global cache, or handed to another thread — that object must outlive the frame that created it, so it goes on the heap. And that's exactly the problem: the heap is a hotel where guests check in constantly, but there is no natural checkout event. Nothing in the structure of the program says "this object's life is over." Someone has to decide.

Manual memory management — C's `malloc` and `free`, C++'s `new` and `delete` — makes the programmer that someone. And humans are reliably bad at it, in three signature ways. **Leaks**: you allocate and never free, so memory grows until the process dies. **Dangling pointers / use-after-free**: you free too early while some other part of the program still holds a pointer; the memory gets reused, and now two unrelated pieces of the program are scribbling on the same bytes — the classic source of heisenbugs and, historically, a huge fraction of serious security vulnerabilities. **Double free**: you free the same block twice, corrupting the allocator's own bookkeeping. Notice these failure modes pull in opposite directions — fear of dangling pointers makes you free late or never (leaks), fear of leaks makes you free eagerly (dangling pointers). Manual management forces a global, whole-program reasoning problem — "is anyone, anywhere, still using this?" — onto every local `free` call.

**Automatic memory management** — garbage collection — moves that decision into the runtime. The runtime watches the program and reclaims memory that the program can no longer use. Two pieces of vocabulary carry through everything that follows: the **mutator** is your program, so called because from the collector's perspective all your code does is mutate the object graph — allocate objects, write pointers. The **collector** is the runtime machinery that reclaims memory. The entire field of GC is the study of how these two interact: how the collector figures out what's dead, and how much it has to interrupt the mutator to do it.

One framing to carry forward: GC does not make memory free. It converts a *correctness* problem (manual frees that can crash your program) into a *performance* problem (pauses, throughput overhead, memory footprint). Every remaining part of this lesson is about the shape of that performance problem and the fifty years of engineering spent flattening it.

### Worked Example

Take a web server handling one HTTP request. It parses headers into a dozen small strings, builds a request object, runs a handler that creates intermediate arrays and a response buffer, sends the response, and moves on. In C, every one of those allocations needs a matching free at exactly the right moment — free the response buffer too early and you send garbage bytes; forget the header strings and you leak a few kilobytes per request, which at a thousand requests per second is megabytes lost per minute until the OOM killer arrives. In a GC'd language, the handler simply returns; the strings, arrays, and buffers become unreachable, and the collector reclaims them wholesale on its next pass. The programmer wrote zero deallocation logic and can't get it wrong — but now the runtime periodically spends CPU finding that garbage, and occasionally pauses the server to do it. Correctness bought, performance owed. That's the trade in miniature.

### Self-Quiz

1. Why doesn't the stack need a garbage collector? — *Because stack lifetime equals function scope: deallocation is implicit in the return. Heap objects outlive their creating frames, so something must decide when they die.*
2. Name the three classic failure modes of manual memory management and why they pull against each other. — *Leaks (freed too late or never), dangling pointers/use-after-free (freed too early), double free (freed twice). Freeing conservatively causes leaks; freeing eagerly causes dangling pointers — the fear of each pushes you toward the other.*
3. What do "mutator" and "collector" mean? — *Mutator is your program, seen as a thing that mutates the object graph; collector is the runtime machinery that reclaims unreachable memory. GC design is the study of their interaction.*

---

## Part 2 — Reachability: What Garbage Actually Is

### The Handle

*Garbage isn't what you'll never use — it's what you can no longer name. If any chain of pointers from a root reaches it, it lives.*

### The Mechanism

The collector needs a definition of "dead" that a machine can compute. Here's the problem: what we *want* to reclaim is memory the program will never use again. But "will never use" is a statement about the program's future — and predicting a program's future is undecidable in general. No collector can know whether you'll touch that cache entry next week.

So every garbage collector on earth substitutes a computable proxy: **reachability**. An object is live if it can be reached by following a chain of pointers starting from the **roots**; otherwise it is garbage. This is a conservative approximation — reachable implies *possibly* usable, unreachable implies *provably* unusable. The collector reclaims only what is provably unusable, and that direction of conservatism is what makes GC safe: it may keep too much, but it never frees something you could still touch. If you can still name an object — through a variable, a field, an array slot, any pointer path — it survives.

What are the roots? The places the program can name things *directly*, without going through the heap: local variables and parameters in every active stack frame, on every thread; values currently sitting in CPU registers; global and static variables; and runtime-internal references like JIT code caches or interned strings. From those roots, the heap forms a directed **object graph** — objects are nodes, pointer fields are edges. Reachability is just graph traversal: everything the flood-fill from the roots touches is live, everything else is garbage.

Now the crucial consequence, the one that explains why "memory leak" is still a phrase in GC'd languages: **reachable is not the same as useful**. If you put an object into a global map and never remove it, it is reachable forever — there's a pointer path from a root — even though the program will never read it again. The collector cannot reclaim it, because the collector can't prove you won't. This is a **semantic leak**: memory that is dead in your intent but alive in the graph. Every leak you will ever diagnose in JavaScript, Java, Go, or Python (Part 9) is exactly this: some root-anchored structure — a cache, a listener list, a closure, a global — holding a pointer to something you thought was gone. GC eliminated *forgotten frees*; it cannot eliminate *forgotten references*.

One more nuance worth having: some collectors are **precise** (the runtime knows exactly which words are pointers) and some are **conservative** (like classic Boehm GC for C — anything that *looks* like a pointer is treated as one, which can accidentally keep dead objects alive). Managed runtimes — the JVM, V8, Go — are precise; they carry type maps telling the collector exactly where the pointers are.

### Worked Example

Walk a tiny graph aloud. Roots: a stack variable `req` and a global `cache`. `req` points to a Request object; the Request points to a Headers object and a Body buffer. `cache` points to a Map; the Map holds an entry pointing to an old Session object; the Session points to a User object. Now the function returns: `req` disappears from the stack. Flood-fill from what remains: `cache` → Map → Session → User — all live. Request, Headers, Body — no path from any root — garbage, collected on the next pass. Now suppose the Session was logged out an hour ago and the program will never read it again. It's still reachable through the cache, so it survives every collection, and it drags the User with it — reachability is transitive, so one stale entry retains an entire subtree. That dragged-along subtree is the anatomy of every real-world "leak" in a GC'd language.

### Self-Quiz

1. Why do collectors use reachability instead of "will never be used again"? — *Future use is undecidable; reachability is a computable, safely conservative proxy. Unreachable provably can't be used, so reclaiming it is always safe.*
2. List four kinds of GC roots. — *Stack locals/parameters on all threads, CPU registers, globals/statics, runtime-internal references (JIT caches, interned strings).*
3. How can a program with a garbage collector still leak memory? — *Semantic leaks: objects that are reachable through some root-anchored path (cache, listener, global) but will never be used. The collector can't reclaim what the graph says you can still name.*

---

## Part 3 — Reference Counting and the Cycle Problem

### The Handle

*Refcounting is every object keeping its own guest list — flawless bookkeeping until two objects hold each other's hands and neither can ever leave.*

### The Mechanism

There are exactly two root strategies for automatic memory management, and everything in this field is one, the other, or a hybrid. **Tracing** (Parts 4 onward) periodically computes reachability from the roots. **Reference counting** does the opposite: instead of asking "what's reachable?" globally, every object continuously tracks how many pointers refer to it, locally.

The mechanics: each object carries a counter. Every time a pointer to the object is created — assigned to a variable, stored in a field, passed into a collection — the count is incremented. Every time such a pointer goes away — reassigned, goes out of scope, overwritten — the count is decremented. When the count hits zero, nobody refers to the object, so it is freed *immediately*, and — this matters — freeing it decrements the counts of everything *it* pointed to, which can cascade into a chain of frees.

The virtues are real and distinctive. **Immediacy**: memory is reclaimed the instant it becomes garbage, so memory usage tracks liveness tightly — no waiting for the next collection cycle. **Determinism**: destructors and cleanup run at a predictable moment (this is why Python programmers could historically rely on files closing when the last reference dropped, and why Swift chose it for phones — Part 8). **No pauses**: there is no separate collection phase that stops the program; the cost is smeared into every pointer operation.

The costs are equally real. **Per-operation tax**: every pointer write pays an increment and a decrement, including the torrent of ephemeral assignments in hot loops — and under multithreading those updates must be atomic, which is genuinely expensive. **Cascade pauses**: freeing the head of a large structure can trigger a long chain of recursive frees, so "no pauses" is only mostly true. Runtimes mitigate the tax with tricks worth knowing by name: **deferred counting** (don't count stack references at all; periodically scan stacks instead) and **coalesced counting** (batch up increments and decrements and cancel matched pairs before applying).

And then the fatal flaw: **cycles**. Suppose object A points to B and B points to A, and the last outside reference to either is dropped. A's count is still one — B points at it. B's count is still one — A points at it. Neither ever reaches zero. The pair floats forever, unreachable from any root yet mutually alive by count. Pure reference counting *cannot* collect cycles, period — it's not a tuning issue, it's structural: the count measures incoming pointers, not reachability from roots, and a cycle supplies its own incoming pointers.

Two escape hatches exist. **Weak references**: a weak pointer refers to an object without incrementing its count. Break every cycle by making one direction weak — child points weakly back at parent, delegate is held weakly, closure captures weakly. This works but puts the burden on the programmer to *see* the cycle. **Backup cycle detection**: run a small tracing collector occasionally, just to find groups of objects that are only kept alive by each other — CPython does exactly this (Part 8).

### Worked Example

A doubly-linked list node teaches the whole problem in three sentences. Node A's `next` points to node B; node B's `prev` points to node A; your variable `list` points to A. Counts: A has two (your variable, B's prev), B has one (A's next). Now set `list = null`. A drops to one — but not zero, because B still points back. B stays at one. Both nodes are unreachable from every root, and both counts sit at one forever. In Swift you'd declare `prev` as `weak` so it never counts; in CPython the cycle detector's periodic trace notices the pair is reachable only from itself and frees both; in pure refcounting with no mitigation, that's a permanent leak — from a two-node list.

### Self-Quiz

1. Why does reference counting fundamentally fail on cycles? — *A count measures incoming pointers, not reachability from roots. A cycle supplies its own incoming pointers, so counts never hit zero even when the whole cycle is unreachable.*
2. What are refcounting's two headline virtues over tracing? — *Immediate reclamation (memory tracks liveness) and deterministic destruction (cleanup runs at a knowable moment, no tracing pauses).*
3. How does a weak reference break a cycle? — *It refers without incrementing the count, so one direction of the cycle contributes nothing; when outside references drop, the strongly-referenced side hits zero and the cascade frees both.*

---

## Part 4 — The Tracing Classics: Mark-Sweep, Mark-Compact, Copying

### The Handle

*Mark-sweep leaves the furniture where it is; mark-compact pushes it to one wall; copying moves everything to a new apartment and burns the old one down.*

### The Mechanism

Tracing collection turns Part 2's definition directly into an algorithm: periodically stop, compute reachability from the roots, reclaim the rest. The three classic ways to do it differ in what happens *after* you know what's live — and their tradeoffs are the vocabulary of every modern collector.

**Mark-sweep**, the original (McCarthy, 1960, for Lisp). Phase one, **mark**: traverse the graph from the roots, setting a mark bit on every object reached. Phase two, **sweep**: walk the *entire heap* linearly; every unmarked object goes onto a **free list** — a linked list of holes available for future allocation. Objects never move. Costs: marking is proportional to live data, but sweeping is proportional to the whole heap. And because freed objects leave holes of assorted sizes scattered everywhere, the heap **fragments**: you can have a hundred megabytes free and still fail to allocate a ten-megabyte array because no single hole is big enough. Allocation also gets slower — every allocation searches the free list for a fitting hole.

**Mark-compact** fixes fragmentation. Mark as before, then instead of sweeping into free lists, **slide all the survivors toward one end of the heap**, squeezing the holes out, and update every pointer to every moved object to its new address. Now the free space is one contiguous block, and allocation becomes a **bump pointer** — "put the object here, advance the pointer by its size," a handful of instructions, faster than any `malloc`. The price: compaction is expensive — typically multiple passes over live data (compute new addresses, fix up pointers, move objects) — and while objects are moving, the program generally cannot run.

**Copying collection** (semispace, Cheney's algorithm, 1970) makes a wilder trade. Split the heap in half: **from-space** and **to-space**. Allocate only in from-space, with a bump pointer. At collection time, traverse from the roots and *copy* every live object into to-space, leaving a **forwarding pointer** at each old address so other references to the same object get redirected rather than copied twice. When done, flip the labels: to-space is now the live heap; everything left behind in from-space is garbage *by construction* and is reclaimed all at once by resetting the bump pointer. The stunning property: **cost is proportional to live data only — garbage is literally never touched**. A heap that's 95 percent garbage collects almost for free. The prices: you can only ever use half your memory, and copying lots of live data is expensive — so copying is glorious where survival is rare and terrible where survival is common. Hold that thought for Part 5.

All three classics share one bill: they are **stop-the-world**. The mutator halts while the collector runs, because tracing a graph that's being mutated under you is unsound (Part 6 is entirely about fixing that). Pause length scales with heap size or live-data size — fine at 1970s heap sizes, brutal at ten gigabytes.

### Worked Example

Same heap, three collectors. Ten megabytes; one megabyte live, spread across many small objects; nine megabytes garbage. **Mark-sweep**: marks one megabyte of live objects (fast), then sweeps all ten megabytes to build free lists (slow, whole-heap), and leaves the live megabyte scattered — a later two-megabyte allocation may fail on fragmentation despite nine megabytes free. **Mark-compact**: marks one megabyte, then slides that megabyte to the front and rewrites every pointer into it — more work per collection, but leaves nine contiguous free megabytes and bump-pointer allocation. **Copying**: only five megabytes were usable in the first place (semispace halves), it copies the one live megabyte across, resets a pointer, done — the nine megabytes of garbage cost exactly nothing. Now flip the workload: nine megabytes live, one garbage. Copying now hauls nine megabytes across memory every cycle to reclaim one — the worst possible collector. Moral: no classic wins everywhere; each is a bet on the ratio of live to dead.

### Self-Quiz

1. What is each classic's cost proportional to? — *Mark-sweep: mark ∝ live data, sweep ∝ whole heap. Mark-compact: ∝ live data, with a multi-pass constant for moving and pointer fixup. Copying: ∝ live data only — garbage is never visited.*
2. Why does copying collection enable bump-pointer allocation, and why does that matter? — *Survivors are packed contiguously into to-space, so free memory is one block; allocation is just advancing a pointer — cheaper than malloc's free-list search. Fast allocation is a property of the collector.*
3. When is copying the worst of the three? — *When most of the heap is live: you pay to move nearly everything, every cycle, and you've halved usable memory besides.*

---

## Part 5 — Generational Collection: Most Objects Die Young

### The Handle

*Most objects die young, so collect the maternity ward constantly and the retirement home rarely — and keep a list of every elder who points at a newborn.*

### The Mechanism

The **weak generational hypothesis** is an empirical observation, not a law: in typical programs, *most objects die young*. Temporary strings, iterators, intermediate arrays, closure environments, request-scoped objects — allocated, used for a moment, unreachable almost immediately. Observed and exploited in the early 1980s (Lieberman and Hewitt; David Ungar's 1984 generation-scavenging design that everything modern descends from).

Why does one statistical fact justify a whole architecture? Recall Part 4: copying collection is nearly free when almost nothing survives. So *engineer a region where almost nothing survives*. Split the heap by age. New allocations go into a small **nursery** (young generation), allocated by bump pointer — often per-thread chunks called **TLABs** so threads never contend. When the nursery fills, run a **scavenge** — a **minor GC**: a copying collection scoped to the nursery alone. By the hypothesis, a large majority of it is already dead; copy the few survivors out, reset the bump pointer, resume. Short pause, constant frequency. Objects that survive a scavenge or two get **promoted** (JVM: *tenured*) into the **old generation** — a large space collected rarely, by mark-sweep or mark-compact (a **major GC**), because copying a big, mostly-live space is exactly copying's worst case. It's a positive feedback loop: low survival means little copying, means short pauses, means you can collect often, means the nursery stays small, means pauses stay short.

Refinements that matter in practice: objects too large for the nursery are allocated straight into old space or a dedicated large-object space (copying megabyte buffers every scavenge would be absurd); if survivors overflow the survivor space, they're promoted early regardless of age; and promotion is a one-way door — which makes **premature promotion** (medium-lived objects tenured just before they die) a real failure mode, converting free nursery garbage into expensive old-generation garbage.

Now the wrinkle where most of the engineering lives: **the old-to-young pointer problem**. A scavenge wants to trace *only* the nursery. But what if an old object holds the only pointer to a young one — an old cache holding a fresh entry? If the scavenger only scans stacks and globals, it never sees that pointer, concludes the young object is dead, and frees live memory. Corruption. The naive fix — scan the whole old generation for pointers into the nursery — destroys the entire point of generational collection. The real fix: track those pointers as they're created. Every pointer *store* runs a tiny piece of compiler-inserted code — a **write barrier** — that checks "am I writing a young-object address into an old object?" and if so records the location in a **remembered set**. A common implementation is the **card table**: divide old space into fixed-size "cards" (say 512 bytes), keep one byte per card, and have the barrier simply mark the card containing the written slot as dirty — brutally cheap, slightly imprecise (the scavenger rescans whole dirty cards). At scavenge time, the roots are: stacks, registers, globals, *plus every remembered-set entry*. The old generation is never scanned wholesale.

This is the first appearance of the deepest pattern in modern GC, and it recurs in Parts 6 and 7: **to collect a piece of the heap independently, you must intercept the mutator's writes and remember pointers into that piece**. Partial collection is bought with write barriers. Always.

### Worked Example

A request-per-second server on a generational runtime. Each request allocates ten thousand small objects — parsed headers, strings, temporary arrays — into the nursery via bump pointer, essentially free. The nursery (say 16 megabytes) fills every couple of seconds; a scavenge runs: roots plus remembered set are scanned, and perhaps two percent of the nursery is still reachable — in-flight request state — so a few hundred kilobytes get copied, and 15-plus megabytes of dead objects are reclaimed by resetting one pointer, never touched. Pause: a millisecond or two. Meanwhile one object per request — a session — is stored into a long-lived global map. The write barrier fires on that store: old-space map, young session — card marked dirty; the next scavenge sees the session via the remembered set and eventually promotes it. Over hours the old generation slowly fills with sessions until a major GC — tens of milliseconds or more — marks and compacts it. Thousands of cheap scavenges, one expensive major: that's the generational bargain. And note what it did *not* buy: the major pause is still big. That unsolved remainder is Parts 6 and 7.

### Self-Quiz

1. State the weak generational hypothesis and the design it justifies. — *Most objects die young; therefore collect a small nursery frequently with a copying scavenger (cost ∝ few survivors), and promote persistent objects to an old generation collected rarely.*
2. What is the old-to-young pointer problem and its fix? — *An old object may hold the only reference to a young one; scanning only stacks/globals would miss it and free live memory. Fix: a write barrier records old-to-young pointer stores in a remembered set (often a card table), which joins the scavenge roots.*
3. Why is premature promotion costly? — *Promotion is one-way; a medium-lived object tenured just before dying becomes old-gen garbage that sits until a major GC, instead of being reclaimed for free in the nursery.*

---

## Part 6 — Tricolor Marking and Write Barriers

### The Handle

*Paint the graph: black is done, gray is the to-do pile, white is presumed dead. The one mortal sin is a black object secretly pointing at a white one — write barriers exist to confess that sin.*

### The Mechanism

Generations shrank the frequent pauses but left the major collection as one monolithic stop-the-world event. The next move: chop the *marking* work itself into slices interleaved with the mutator — **incremental marking**. But marking a graph while the program mutates it is dangerous, and the framework for reasoning about the danger is Dijkstra's **tricolor abstraction**.

During marking, every object is one of three colors. **White**: not yet seen — presumed garbage; whatever is still white when marking finishes gets reclaimed. **Gray**: seen, but its outgoing pointers haven't been scanned yet — the to-do pile, the marking wavefront. **Black**: seen *and* fully scanned — done; the collector will not look at it again. Marking is: color the roots gray; repeatedly take a gray object, scan its fields, color each white referent gray, then color the object black; finish when no gray remains. The wavefront of gray sweeps across the graph, leaving black behind it, until everything reachable is black and everything white is provably garbage.

Run all at once, this is just Part 4's mark phase. Run in slices, the mutator gets to move pointers around *mid-marking*, and there is exactly one way it can break correctness. Two things must happen together: the mutator **writes a pointer to a white object into a black object**, and the mutator **destroys every other path from any gray object to that white object**. Now the white object is reachable only through a black one — but black means "done, never rescanning." The wavefront never finds it. Marking finishes, the object is white, it gets freed while live. Heap corruption from a perfectly legal pair of pointer writes.

The condition to prevent is crisply named the **tricolor invariant** (strong form): *no black object points to a white object*. Preserve that, and incremental marking is sound. And since the mutator's writes are what threaten it, the enforcement mechanism is the same one Part 5 introduced: a **write barrier** — compiler-inserted code on pointer stores. Two classic flavors, and the names recur in every runtime discussion:

- **Dijkstra-style insertion barrier** (incremental update): when storing a pointer into a black object, shade the *target* gray. The black-to-white edge becomes black-to-gray — legal. Intuition: "if a finished object gains a new child, put the child on the to-do pile."
- **Yuasa-style deletion barrier** (snapshot-at-the-beginning): when *overwriting* a pointer, shade the *old target* gray before it's lost. Intuition: "nothing reachable when marking started may die this cycle" — you conceptually mark against a snapshot of the graph at cycle start.

Both are conservative — they may keep some actually-dead objects alive until next cycle (a cost with a name, **floating garbage**, starring in Part 7) — but both make incremental marking sound. The strategic payoff: one two-hundred-millisecond mark pause becomes forty five-millisecond slices the user never notices. Total work slightly higher (barrier tax plus floating garbage); worst-case pause dramatically lower. That trade — throughput for latency — is the signature move of all modern GC.

### Worked Example

Walk the disaster, then the save. Mid-marking: object M is black (fully scanned), object G is gray, G points to W, W is white. The mutator runs two statements: first, `M.field = W` — now black M points to white W; second, `G.field = null` — the gray-to-white path is gone. W's only incoming edge is from a black object. Without a barrier, marking drains the gray pile, W stays white, W is freed; the program later follows `M.field` into freed memory. With a Dijkstra insertion barrier, the first store trips it: "storing into black M — shade the target," W turns gray, joins the to-do pile, gets marked. With a Yuasa deletion barrier, the second store trips it: "overwriting G's pointer — shade the old target," W turns gray. Either flavor, one extra shading, corruption averted — and that few-instruction toll on pointer writes is the entire price of turning one giant pause into confetti.

### Self-Quiz

1. Define the three colors and the moment marking is complete. — *White: unseen, presumed garbage. Gray: seen, fields unscanned (to-do). Black: seen and scanned (done). Complete when no gray remains; all remaining white is garbage.*
2. What exact two-step mutator sequence loses a live object, and what invariant forbids it? — *Write a white object's pointer into a black object AND destroy every gray-to-that-white path. Forbidden by the strong tricolor invariant: no black object points to white.*
3. Contrast Dijkstra and Yuasa barriers. — *Dijkstra (insertion/incremental-update): on storing into black, shade the new target gray. Yuasa (deletion/snapshot-at-the-beginning): on overwriting a pointer, shade the old target gray — preserving everything live at cycle start.*

---

## Part 7 — Concurrent Collection

### The Handle

*Concurrent GC is repainting the office while everyone keeps working — you'll repaint a few walls people just dirtied (floating garbage), but nobody has to go home.*

### The Mechanism

Three adjectives that sound alike and mean different things — get these straight and half of GC literature unlocks. **Parallel**: the *collector* uses multiple threads, but the world is stopped — many painters, empty office; shrinks pauses by dividing them across cores. **Incremental**: the collector runs in small slices *interleaved* with the mutator on the same thread(s) — one painter who paints a bit whenever workers step out; Part 6. **Concurrent**: collector threads run *simultaneously with* the mutator on other cores — painting while people work. These compose: V8's scavenger is parallel; its old-space marking is incremental *and* concurrent.

Concurrent marking is tricolor marking (Part 6) moved onto background threads, protected by the same two barrier families, now doing double duty against true simultaneity — which is why barrier flavors get discussed as **snapshot-at-the-beginning (SATB)** versus **incremental update** at the collector level. SATB collectors (Yuasa-descended; G1 is the famous example) guarantee everything live at cycle start survives the cycle: safe, simple termination, but *everything that dies during the cycle* is kept — maximal floating garbage. Incremental-update collectors (Dijkstra-descended) chase new pointers as they're installed: less floating garbage, but marking termination gets harder — the mutator can keep feeding the gray pile, so the collector must eventually catch up, often in a short final pause that rescan-finishes the wavefront.

**Floating garbage** deserves its plain statement: objects that become unreachable *while* a concurrent cycle runs but that the cycle's conservative view keeps alive; they wait for the next cycle. It's not a bug — it's rent. You're computing reachability over a moving target, and every sound answer must be a slight overestimate.

Even "fully concurrent" collectors stop the world *briefly*. Two kinds of unavoidable synchronization: cycle-edge bookkeeping (flip barrier modes on, scan roots — stacks and registers are the mutator's private state and can't be safely inspected mid-flight; end of marking, drain the last gray work). These stops happen at **safepoints** — designated program points (loop back-edges, call sites) where each thread's state is precisely describable and the runtime can bring all threads to heel. A well-engineered concurrent collector's stops are sub-millisecond and, crucially, *don't scale with heap size*.

The last concurrent-era problem is **pacing**. A concurrent collector races the mutator: it must finish marking before the mutator exhausts memory. Allocate faster than the collector marks, and something must give. Runtimes solve it with a **pacer** — start the cycle early enough, given measured allocation rate, to finish in time (Go's pacer, tuned by GOGC, is the canonical example) — plus a backstop: **mutator assists**, where an allocating thread that outruns the collector is drafted to do marking work proportional to its own allocation. Taxation of the offender: latency is protected by charging the throughput of exactly the code causing the pressure.

And one hard problem stays hard: concurrently *moving* objects. Marking concurrently is barrier-tamed; but copying an object while the mutator holds pointers to the old address is a different beast — the mutator can read stale data mid-move. Most collectors either don't compact (Go), or compact inside stop-the-world windows (classic collectors), or deploy exotic machinery — which is exactly ZGC's claim to fame in Part 8.

### Worked Example

A Go-flavored server under load. The pacer, watching allocation rate and GOGC, kicks off a cycle well before the heap-size goal. Stop-the-world number one: tens of microseconds — enable the write barrier, snapshot the roots. Background workers mark concurrently on spare cores while thousands of goroutines keep serving; every pointer write pays the hybrid barrier's small toll. Traffic spikes — allocation outruns marking — so allocating goroutines get assist work: each hot-path allocation also grays a few objects, slowing the spikers just enough for marking to win the race. Stop-the-world number two: mark termination, again sub-millisecond. Sweeping proceeds concurrently, amortized onto subsequent allocations. Requests that died mid-cycle after being marked? Floating garbage — reclaimed next cycle. Client-visible worst-case pause: well under a millisecond, on a multi-gigabyte heap. The bill was paid in CPU (barriers, assists, background marking) rather than in latency.

### Self-Quiz

1. Distinguish parallel, incremental, and concurrent. — *Parallel: multiple collector threads during a stop-the-world pause. Incremental: collector slices interleaved with the mutator. Concurrent: collector runs simultaneously with the mutator on other cores. They compose.*
2. What is floating garbage and why is it unavoidable? — *Objects that die during a concurrent cycle but are conservatively retained until the next one. Any sound reachability answer over a concurrently mutating graph must overestimate liveness.*
3. Why do "pauseless" collectors still stop the world, and what are mutator assists? — *Brief safepoint stops for root scanning and mark termination — mutator-private state (stacks, registers) can't be inspected mid-flight; these stops don't scale with heap size. Assists draft allocating threads into marking work when allocation outpaces the collector — the pacer's backstop.*

---

## Part 8 — The Runtime Tour: One Parts Catalog, Five Machines

### The Handle

*Every runtime buys from the same parts catalog — generations, barriers, concurrency, refcounts — and each assembles a different machine because each fears a different pause.*

### The Mechanism

There is no best collector. Each production runtime serves a workload with a characteristic nightmare, and its collector is engineered so *that specific nightmare* doesn't happen — at deliberate cost elsewhere. Read every design by asking: what pause does this runtime fear, and what did it pay to avoid it?

**V8 (Chrome, Node) — Orinoco: get GC off the main thread.** Fear: a janky animation frame — a browser has roughly sixteen milliseconds per frame, and the GC's victim thread is also the one painting the screen. Design: textbook generational (Part 5) — a semispace nursery with a **parallel scavenger** (helper threads copy survivors, pause shrinks with cores), remembered sets via write barrier, promotion to an old space collected by mark-sweep with opportunistic compaction. The Orinoco project's real work: making old-space marking **incremental and concurrent** (Parts 6–7) and sweeping lazy and background, so the main thread pays only a short finalization pause. Plus idle-time GC: when Chrome finishes a frame early, V8 spends the leftover milliseconds on collection the page never feels.

**JVM G1 — regions and a pause-time budget.** Fear: unpredictable long pauses on multi-gigabyte server heaps. Design: chop the heap into thousands of equal-sized **regions**; generations become *logical* — regions are tagged eden, survivor, or old. Young collections evacuate (copy) the young regions, stop-the-world but parallel. A concurrent **SATB** marking cycle computes old-region liveness. Then the namesake move: sort old regions by garbage density and, in **mixed collections**, evacuate the garbage-first regions — most reclamation per unit copying — leaving mostly-live regions alone. Compaction thus happens incrementally, region by region. The user-facing contract inverts tuning: you set a pause-time target (default around two hundred milliseconds) and G1's cost model chooses how many regions per pause fit the budget. Cost: per-region remembered sets eat real memory, and "humongous" objects (over half a region) get awkward handling.

**JVM ZGC — colored pointers and load barriers.** Fear: *any* noticeable pause on heaps of tens to hundreds of gigabytes. Design claim: pauses that don't grow with heap size — well under a millisecond — because everything expensive is concurrent, *including relocation*, the thing Part 7 said was hard. The trick is a different barrier axis: ZGC steals unused bits in every 64-bit pointer as metadata — **colored pointers**, recording which GC phase last vetted the reference — and intercepts pointer *loads*, not writes. Every heap reference load runs a check: color current? Almost always yes, nearly free. If stale, the **load barrier's** slow path fixes reality on the spot — follows or performs the relocation, heals the pointer in place. The mutator *cannot observe* a stale pointer, because loading one repairs it. Generational ZGC arrived in JDK 21. Price: a tax on every reference load (single-digit-percent throughput on many workloads) and a 64-bit-only design.

**Go — the contrarian: no generations, no moving.** Fear: tail-latency spikes in highly concurrent servers. Design: **non-generational, non-compacting, concurrent tricolor mark-sweep** — the deliberately simplest machine that makes pauses tiny. Why it can skip the "obvious" parts: **escape analysis** stack-allocates most would-be nursery objects at compile time, and real value types mean fewer, chunkier heap allocations — Go's heap demographics never looked like Java's. Machinery: a **hybrid write barrier** (Yuasa deletion plus Dijkstra insertion, since Go 1.8 — eliminates end-of-cycle stack rescans), two sub-millisecond stop-the-world phases per cycle, concurrent sweep, the pacer with **GOGC** (default: live heap may roughly double per cycle) and **GOMEMLIMIT** (a soft ceiling for container limits), and mutator assists under pressure. Honest costs: fragmentation (managed by a size-class allocator) and whole-live-heap marking every cycle — programs with huge stable heaps pay more GC CPU than a generational collector would charge.

**CPython — refcounting first, tracing as cleanup crew.** Fear: breaking its ecosystem. Reference counting is wired into the C API (`Py_INCREF`/`Py_DECREF`); thousands of C extensions are load-bearing walls against changing it, and programs rely on deterministic destruction. So: refcounting as primary (Part 3, in production), plus a **generational cycle detector** — container objects tracked in three generations, youngest examined most often — that finds and frees groups reachable only from each other. Vocabulary trap: Python's "generations" amortize *cycle-detection cost*; nothing in CPython moves. Modern footnotes: immortal objects (PEP 683 — `None` and small ints get a never-updated sentinel count), and the free-threaded build's central cost is exactly making refcounting thread-safe — Part 3's tax under real concurrency.

**Swift ARC — refcounting moved into the compiler.** Fear: nondeterministic pauses or memory spikes on a phone. Design: **Automatic Reference Counting** — the compiler inserts retain/release at compile time and optimizes redundant pairs away. No tracing collector, no collector thread, no pauses, deterministic `deinit` — and **no cycle detector at all**: cycles are the programmer's problem. Two tools, one classic interview distinction: `weak` is optional and zeroing (target dies, reference becomes nil — the delegate pattern); `unowned` is non-optional and trapping (assumes the target outlives you; access after death crashes loudly). The canonical leak: a closure capturing `self` strongly while `self` stores the closure — hence the `[weak self]` idiom.

### Worked Example

One question — "the service pauses too long during collection; what do we do?" — five different answers, and that's the lesson. On Node/V8: pauses are probably scavenges scaling with survivors — cut allocation pressure or lean on the runtime's concurrent old-space machinery; the design already protects the main thread. On JVM with G1: state your budget — lower MaxGCPauseMillis and G1 evacuates fewer regions per pause, paying with more frequent cycles. On a 200-gigabyte JVM heap: switch collectors — ZGC makes pause size independent of heap size, costing a few percent throughput to load barriers. On Go: pauses are already sub-millisecond — your "pause" is probably assist-driven throughput loss; raise GOGC or cut allocation rate. On Swift: there is no collector to pause — your hitch is a refcount cascade or a leak-driven memory spike; audit for cycles. Same parts catalog, five machines, five correct answers — because five different fears.

### Self-Quiz

1. Why does ZGC use load barriers instead of write barriers, and what do colored pointers store? — *Concurrent relocation means the mutator might hold stale pointers; intercepting loads lets the barrier heal any stale pointer at the moment of use, so staleness is unobservable. The pointer's spare bits store which GC phase last vetted it.*
2. Give two reasons Go gets away with no generations. — *Escape analysis stack-allocates most short-lived objects, and value types produce fewer, larger allocations — so the nursery demographics that justify generations are much weaker in Go heaps.*
3. In Swift, when do you choose `weak` vs `unowned`? — *`weak` when the target may legitimately die first — optional, zeroing (delegates). `unowned` when the target provably outlives the referrer — non-optional, traps on misuse, crashing loudly instead of limping.*

---

## Part 9 — Production Practice: Leaks, Snapshots, Pauses, Tuning

### The Handle

*A leak in a GC'd language is never lost memory — it's memory someone is still accidentally pointing at. The snapshot's job is to find the finger.*

### The Mechanism

Everything from Part 2 becomes operational here: a GC'd leak is a **semantic leak** — objects reachable through some root-anchored path that the program will never use. Diagnosis is therefore never "find the missing free"; it's "find the reference that shouldn't exist." Four patterns cover the overwhelming majority of real leaks, in every language: **unbounded caches** (maps that only ever grow — no eviction, no TTL); **forgotten listeners/subscriptions** (the observer pattern's dirty secret: the subject holds a strong reference to every subscriber, so a long-lived emitter pins every component that ever subscribed and forgot to unsubscribe); **closures** (a callback capturing a large scope keeps that whole scope alive as long as the callback is registered anywhere); and **globals/statics** (anything reachable from a global lives forever by definition).

The universal diagnostic instrument is the **heap snapshot** — a frozen copy of the object graph. Two size columns matter and are routinely confused. **Shallow size**: the object's own bytes. **Retained size**: everything that would become collectible *if this object died* — the subtree it uniquely keeps alive. A ten-word map entry with a hundred-megabyte retained size is your leak; sort by retained size, not shallow. The structure that makes retained size computable is the **dominator tree**: object A dominates B if every root-to-B path passes through A — kill the dominator, free the dominated. Snapshot tools surface dominators precisely because they answer "what single reference, if removed, frees the most memory?"

The workhorse method is the **three-snapshot technique**, built to separate signal from noise: take snapshot one at steady state; perform the suspected leaking operation some memorable number of times (say, open and close a view seven times); snapshot two; repeat; snapshot three. Objects allocated *between one and two* that still exist *in three* are your suspects — and the count is the tell: exactly seven orphaned view models is a smoking gun. Then use the tool's retainer path view to walk from a leaked object *backward to the root* — that path names the finger: the listener list, the cache, the closure holding on.

**Pauses in production** need triage before tuning, because three different diseases present the same symptom. **Allocation pressure**: healthy-looking sawtooth heap graph but GC running constantly — the program churns garbage faster than is sane; fix the code (hot-loop allocations), not the collector. **A leak**: baseline heap climbs monotonically across collections; each GC reclaims less; pauses lengthen because live data grows — no GC flag fixes this, find the finger. **Mis-tuning**: heap too small for the workload (constant full collections near the ceiling) or the wrong collector for the SLO. Read the GC log first: reclaimed-per-collection trend, collection frequency, pause distribution. The log tells you which disease you have; only then touch a knob.

The knobs, per Part 8's machines, always trading a corner of Part 10's triangle: heap sizing (bigger heap, fewer collections, more footprint — and for stop-the-world old-gen work, potentially longer individual pauses); pause targets (G1: tighter target, more frequent smaller pauses, lower throughput); collector selection (JVM: Parallel for batch throughput, G1 for balanced services, ZGC for latency-critical big heaps); GOGC/GOMEMLIMIT in Go (raise GOGC: fewer cycles, more memory; GOMEMLIMIT: respect the container, more CPU near the limit); and in refcounted worlds there's little to tune — you audit cycles and lifetimes instead. Golden rule: change one knob, measure against the actual SLO, keep the log.

### Worked Example

A Node service leaks: RSS climbs a few hundred megabytes per day, deploys "fix" it (restarts always do — that's evidence of a leak, not a fix). Three-snapshot technique in DevTools against a staging box: snapshot; replay fifty requests of the suspected endpoint; snapshot; fifty more; snapshot. Comparison view shows exactly one hundred `TenantContext` objects allocated in window one, alive in snapshot three — fifty per batch, one per request. Sort by retained size: each retains two megabytes — a parsed config tree. Retainer path on one instance: `TenantContext` ← array element ← `listeners` ← `ConfigWatcher` ← global registry. There's the finger: each request subscribed a per-request context to a global config-change emitter and never unsubscribed; the emitter's listener array pins every context ever created. Fix: unsubscribe on request end (or hold subscribers weakly). Redeploy, flat RSS, and the GC log's pause times drift back down — pauses had been growing because live data was growing, exactly the leak signature.

### Self-Quiz

1. Shallow vs retained size — which finds leaks and why? — *Retained: it measures the subtree an object uniquely keeps alive (via dominators), so a tiny entry retaining a huge graph — the actual leak anchor — sorts to the top. Shallow size hides it.*
2. Describe the three-snapshot technique and its tell. — *Snapshot at steady state, perform the suspect operation N times, snapshot, repeat, snapshot again. Objects born between snapshots one and two but still alive in three are suspects; a count matching N is the smoking gun.*
3. Three root causes of "GC pauses are killing us," and each one's log signature. — *Allocation pressure: stable sawtooth but constant collections — fix hot-path churn. Leak: baseline climbs, reclaimed-per-GC shrinks, pauses lengthen — find the retaining reference. Mis-tuning: heap pegged near ceiling or wrong collector for the SLO — resize or switch.*

---

## Part 10 — Architect Judgment: Choosing and Fighting Your Collector

### The Handle

*There is no best collector — only a triangle of latency, throughput, and footprint, and an architect who knows which corner the business can afford to give up.*

### The Mechanism

Every collector design lives inside a triangle whose corners cannot all be had. **Latency**: worst-case pause and its tail. **Throughput**: fraction of CPU doing your work rather than GC work (barriers, assists, background marking all bill here). **Footprint**: memory beyond live data — semispace halves, floating garbage, headroom that concurrent collectors need to win their race. Every mechanism in this lesson is a purchase of one corner with another: generational nurseries buy latency-per-collection and throughput with footprint and barrier tax; concurrent marking buys latency with throughput (barriers, assists) and footprint (floating garbage); ZGC's load barriers buy near-zero latency with a per-load throughput tax; Go's design buys latency with whole-heap marking CPU; refcounting buys determinism with per-write overhead and the cycle burden. Big-heap corollary worth quoting in design reviews: giving a concurrent collector *more* memory headroom often *reduces* CPU spent on GC — footprint traded for throughput — which regularly makes "just right-size the container upward" the correct fix.

Choosing means starting from the SLO, not the benchmark. Batch analytics: throughput is king, pauses are irrelevant — a parallel stop-the-world collector is *correct*, not primitive. A trading gateway or game server: tail latency is the product — ZGC-class or Go-class designs, and pay their throughput rent gladly. Memory-constrained device: footprint and determinism — ARC's whole rationale. Typical web services: the balanced middle — G1 or V8 defaults, tuned only after Part 9's log-reading says which disease you actually have.

The architect also shapes the *workload*, because the collector's costs are functions of allocation rate and lifetime distribution. Levers, in escalation order: **reduce allocation rate** in genuinely hot paths (reuse buffers, avoid per-iteration temporaries — but only where profiling says so; "most objects die young" means most allocations are already nearly free, and reflexively pooling everything is classic premature optimization). **Shape lifetimes** to be honestly short or honestly long — the medium-lived object is the collector's worst customer (premature promotion, Part 5). **Pooling and off-heap** storage step outside GC entirely for extreme cases (huge caches, network buffers) — powerful, and a reintroduction of manual-memory risk; treat as a last resort with a measured justification attached. And know the traps: **finalizers** are a hazard, not a resource-management tool — they run late or never, resurrect objects, and delay reclamation by a full extra cycle; use explicit close/dispose idioms. **Escape analysis** is the compiler quietly deleting your allocations — sometimes the fastest allocation is the one that never reached the heap; measure before hand-optimizing what the JIT already fixed.

Finally, the first-principles checklist for evaluating any collector you'll ever meet — a new runtime, a research paper, a vendor slide: What's the **invariant** that keeps concurrent/incremental operation sound (tricolor variant? snapshot? pointer coloring?)? What **barriers** enforce it, on writes or loads, and what's their tax? **Where do the pauses hide** — every collector has them; find the safepoints, root scans, termination phases, and relocation strategy? What's the bet about **object demographics** — generational or not, and does your workload match the hypothesis? Which **triangle corner** did it sell, and is that the corner your business can spare? Ask those five questions and you can read any collector — including ones invented after this lesson.

### Worked Example

You're choosing a stack for a multiplayer game backend: 99th-percentile response under twenty milliseconds, sustained ten-thousand-plus updates per second, four-gigabyte containers. Walk the triangle. Latency is the product — the corner you keep. Candidates: Go (sub-millisecond stops by design; pay whole-heap marking CPU and watch assist-driven slowdowns under allocation spikes — so keep live heap modest and hot paths allocation-light, set GOMEMLIMIT to the container) or JVM+ZGC (sub-millisecond pauses at any heap size; pay load-barrier throughput and JVM footprint). A throughput-oriented parallel collector is disqualified on pause tails; ARC platforms aren't in play server-side here. Suppose Go wins on operational simplicity. Now shape the workload: per-tick update structs as values (escape analysis keeps them off-heap), reuse serialization buffers in the hot loop, keep the session store honest-long-lived and bounded — no medium-lived churn. Provision headroom: give the pacer room to win its race; if GC CPU shows high, *raise* memory before micro-optimizing — footprint for throughput. Then instrument Part 9's dashboards before launch: pause distribution, GC CPU fraction, live-heap trend. That's the whole ladder deployed: a triangle decision, a demographics decision, a barrier-cost decision, and a monitoring plan — architect judgment.

### Self-Quiz

1. Name the triangle and one collector that maximally sacrifices each corner. — *Latency/throughput/footprint. Sacrifices latency: parallel stop-the-world (JVM Parallel) for max throughput. Sacrifices throughput: ZGC (per-load barrier tax) for minimal pauses. Sacrifices footprint: semispace copying (half the memory) — and all concurrent collectors' headroom/floating garbage — for cheap fast collection.*
2. Why are finalizers the wrong tool for resource cleanup? — *They run at an unpredictable time or never, can resurrect objects, and force the object to survive an extra collection cycle; external resources (files, sockets) need deterministic explicit close/dispose.*
3. Give the five first-principles questions for evaluating an unfamiliar collector. — *What invariant keeps it sound? What barriers enforce it, and at what tax? Where do its pauses hide? What demographic bet does it make (generational or not)? Which triangle corner did it sell — and can your workload spare that corner?*

---

## Pocket Glossary

- **Mutator / collector** — your program (mutating the object graph) / the runtime machinery reclaiming memory.
- **Roots** — directly-nameable references: stack slots, registers, globals, runtime internals.
- **Reachability** — live means pointer-path-from-a-root; the computable, conservative proxy for "still usable."
- **Semantic leak** — reachable-but-never-used memory; the only kind of leak GC'd languages have.
- **Reference counting** — per-object incoming-pointer counts; immediate and deterministic; structurally blind to cycles.
- **Weak reference** — a non-counting, non-owning pointer; cycle breaker.
- **Mark-sweep / mark-compact / copying** — trace then free-list in place / trace then slide survivors together / copy survivors to a fresh semispace, garbage never touched.
- **Bump-pointer allocation** — allocate by advancing a pointer through contiguous free space; a payoff of compaction/copying.
- **Generational hypothesis** — most objects die young; justifies nursery + old generation.
- **Scavenge / minor GC** — copying collection of the nursery only. **Major GC** — old-generation (or full-heap) collection.
- **Promotion / tenuring** — moving nursery survivors into the old generation; one-way.
- **Remembered set / card table** — write-barrier-maintained record of old-to-young (or cross-region) pointers, joined to scavenge roots.
- **Write barrier** — compiler-inserted code on pointer stores; funds remembered sets and the tricolor invariant.
- **Tricolor invariant** — during marking, no black (done) object may point to a white (unseen) object.
- **Dijkstra / Yuasa barriers** — insertion (shade the new target) / deletion (shade the overwritten old target; snapshot-at-the-beginning).
- **Parallel / incremental / concurrent** — many collector threads during a pause / collector slices interleaved with the mutator / collector alongside the mutator.
- **Floating garbage** — objects dying mid-cycle but conservatively kept until the next; the rent on concurrency.
- **Safepoint** — program points where threads can be paused with precisely-known state.
- **Pacer / mutator assist** — scheduling a concurrent cycle to finish before memory runs out / drafting allocating threads into marking when they outrun it.
- **Colored pointers / load barrier** — ZGC: phase metadata in pointer bits; checks on reference *loads* that heal stale pointers, enabling concurrent relocation.
- **Shallow vs retained size** — an object's own bytes vs everything it uniquely keeps alive (via the dominator tree). Sort leaks by retained.
- **Three-snapshot technique** — steady-state snapshot, N suspect operations, snapshot, repeat, snapshot; survivors born in window one, still alive in three, counted in multiples of N, are the leak.
- **The triangle** — latency, throughput, footprint: pick which corner to sell. There is no best collector.
