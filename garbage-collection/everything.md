Garbage Collection. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/garbage-collection/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/garbage-collection/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/garbage-collection/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/garbage-collection/high-level-lesson.md)
5. [Why Garbage Collection](https://github.com/benstrumeyer/Study-Guide/blob/main/garbage-collection/lessons/L01-why-garbage-collection.md)
6. [Reachability And Roots](https://github.com/benstrumeyer/Study-Guide/blob/main/garbage-collection/lessons/L02-reachability-and-roots.md)
7. [Reference Counting And Cycles](https://github.com/benstrumeyer/Study-Guide/blob/main/garbage-collection/lessons/L03-reference-counting-and-cycles.md)
8. [Mark Sweep Compact Copy](https://github.com/benstrumeyer/Study-Guide/blob/main/garbage-collection/lessons/L04-mark-sweep-compact-copy.md)
9. [Generational Collection](https://github.com/benstrumeyer/Study-Guide/blob/main/garbage-collection/lessons/L05-generational-collection.md)
10. [Tricolor And Write Barriers](https://github.com/benstrumeyer/Study-Guide/blob/main/garbage-collection/lessons/L06-tricolor-and-write-barriers.md)
11. [Concurrent Collection](https://github.com/benstrumeyer/Study-Guide/blob/main/garbage-collection/lessons/L07-concurrent-collection.md)
12. [Runtime Tour](https://github.com/benstrumeyer/Study-Guide/blob/main/garbage-collection/lessons/L08-runtime-tour.md)
13. [Leak Diagnosis And Tuning](https://github.com/benstrumeyer/Study-Guide/blob/main/garbage-collection/lessons/L09-leak-diagnosis-and-tuning.md)
14. [Architect Judgment](https://github.com/benstrumeyer/Study-Guide/blob/main/garbage-collection/lessons/L10-architect-judgment.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/garbage-collection/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/garbage-collection/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/garbage-collection/dictionary.md)


Part 1. Index.

Garbage Collection.

A laddered climb from "why does free ruin lives" to choosing and tuning production collectors like an architect.
Rubric
Concepts
Dictionary
High Level Lesson

Lessons.


Part 2. Rubric.

Garbage Collection, Rate Yourself 1 10.

Read each level top to bottom. Your level is the highest one where every descriptor is true without looking anything up. Be honest, the ladder only works if you start on the right rung.

Level 1, The Memory Problem.
You know programs use memory and that "out of memory" errors exist, but you couldn't explain where objects live or why they'd ever need to be freed.
You've heard the phrase "garbage collection" but couldn't say what counts as garbage.

Level 2, Reachability.
You can explain the difference between the stack and the heap and why heap objects outlive the function that created them.
You can define garbage as "an object no longer reachable from the roots" and name at least two kinds of roots (e.g. stack variables, globals).
You understand that GC is about liveness, not about whether you'll ever use the object again.

Level 3, Reference Counting.
You can explain how reference counting works and trace refcount increments/decrements through a short code snippet.
You can draw a reference cycle and explain why plain refcounting never frees it.
You know what a weak reference is for and when you'd reach for one.

Level 4, Tracing Classics.
You can describe mark sweep from a cold start: what gets marked, what gets swept, and why it's a stop the world operation in its naive form.
You can explain fragmentation and how mark compact and copying (semispace) collectors solve it, including the cost each pays.
You can say why bump pointer allocation is faster than free list allocation.

Level 5, Generational Collection.
You can state the generational hypothesis and explain why it makes a nursery + scavenger design fast.
You can explain promotion/tenuring and what a minor vs major GC is.
You can explain why old to young pointers are a problem and what remembered sets / card tables do about it.

Level 6, Incremental Marking and Barriers.
You can explain the tricolor abstraction (white/gray/black) and walk marking through a small object graph.
You can state the tricolor invariant and describe the exact mutator interleaving that would hide a live object from an incremental marker.
You can explain what a write barrier is and how it restores safety when marking is interleaved with the mutator.

Level 7, Concurrent Collection.
You can distinguish parallel, incremental, and concurrent GC and say which pause each one shrinks.
You can compare snapshot at the beginning vs incremental update barriers and explain floating garbage.
You know what safepoints are and why "concurrent" collectors still have short stop the world phases.

Level 8, Runtime Tour.
You can sketch V8's Orinoco design: parallel scavenger for the young generation, concurrent marking for the old, and roughly what moved off the main thread.
You can contrast JVM G1 (region based, pause target driven) with ZGC (colored pointers, load barriers, sub millisecond pauses) at the design level.
You can explain Go's non generational tricolor concurrent collector and its pacer, and why Go chose latency over throughput.
You can explain CPython's refcount + cycle detector combination and Swift ARC's compile time approach, including the weak/unowned distinction.

Level 9, Production Practice.
You have diagnosed a real memory leak using heap snapshots and can explain retained size vs shallow size and how to read a dominator tree.
You can read GC logs/traces for at least one runtime and tell allocation pressure problems from leak problems from tuning problems.
You can name the main tuning levers for a runtime you use (heap sizing, pause targets, GC selection) and predict what each trades away.

Level 10, Architect Judgment.
Given latency, throughput, and footprint requirements, you can choose a runtime/collector configuration and defend the tradeoff triangle you accepted.
You can identify when code should be restructured to be GC friendly (allocation rates, object lifetimes, off heap or pooling) and, just as important, when that's premature.
You can reason about a GC design you've never seen from first principles: what invariant it must maintain, where its barriers must sit, and where its pauses hide.
You've read (or could critically read) the Jones/Hosking/Moss Handbook treatment of an algorithm and spot what a blog post summary of it glosses over.


Part 3. Concepts.

Garbage Collection, The Route Up.

Ten rungs from "what is the heap" to architect level judgment about collectors. Each rung assumes only the rungs below it. Canon: Jones, Hosking, Moss, The Garbage Collection Handbook; the V8 blog's Orinoco and Trash Talk posts.

Rung 1, The Memory Problem.

Concepts: stack vs heap, allocation and deallocation, object lifetimes, manual memory management and its failure modes (leaks, dangling pointers, double free), why automatic memory management exists, the mutator vs the collector.

Handle: The heap is a hotel with no checkout desk, GC is the housekeeper who has to figure out which rooms are actually empty.

Lesson: L01, Why Garbage Collection Exists

Rung 2, Reachability.

Concepts: garbage defined as unreachability, GC roots (stack slots, registers, globals), the object graph, liveness vs usefulness (reachable but never used objects are not garbage, that's why "leaks" exist in GC'd languages), conservatism and semantic leaks.

Handle: Garbage isn't what you'll never use, it's what you can no longer name. If any chain of pointers from a root reaches it, it lives.

Lesson: L02, Reachability and Roots

Rung 3, Reference Counting.

Concepts: per object reference counts, increment/decrement on pointer writes, immediate reclamation, the cycle problem, weak references as cycle breakers, deferred and coalesced counting as cost optimizations, refcounting vs tracing as the two root strategies.

Handle: Refcounting is every object keeping its own guest list, flawless bookkeeping until two objects hold each other's hands and neither can ever leave.

Lesson: L03, Reference Counting and the Cycle Problem

Rung 4, Tracing Classics.

Concepts: mark sweep (trace from roots, sweep the unmarked), free lists and fragmentation, mark compact (slide the survivors together), copying/semispace collection (Cheney's algorithm), bump pointer allocation, stop the world pauses, the space time tradeoffs among the three classics.

Handle: Mark sweep leaves the furniture where it is; mark compact pushes it to one wall; copying moves everything to a new apartment and burns the old one down.

Lesson: L04, Mark Sweep, Mark Compact, and Copying

Rung 5, Generational Collection.

Concepts: the generational hypothesis (most objects die young), nursery / young generation, scavenging as copying collection over the nursery, promotion and tenuring, minor vs major GC, the old to young pointer problem, remembered sets and card tables, TLABs / thread local allocation.

Handle: Most objects die young, so collect the maternity ward constantly and the retirement home rarely, and keep a list of every elder who points at a newborn.

Lesson: L05, Generations, Nurseries, and Scavengers

Rung 6, Incremental Marking and Barriers.

Concepts: the tricolor abstraction (white/gray/black), the marking wavefront, the tricolor invariant, how an interleaved mutator can hide a live object (black to white pointer plus lost gray path), write barriers as the fix, incremental marking as slicing one big pause into many small ones.

Handle: Paint the graph: black is done, gray is the to do pile, white is presumed dead. The one mortal sin is a black object secretly pointing at a white one, write barriers exist to confess that sin.

Lesson: L06, Tricolor Marking and Write Barriers

Rung 7, Concurrent Collection.

Concepts: parallel vs incremental vs concurrent (who runs, when), concurrent marking and sweeping, snapshot at the beginning vs incremental update barrier styles, floating garbage, safepoints, why concurrent collectors still stop the world briefly, pacing the collector against the allocation rate.

Handle: Concurrent GC is repainting the office while everyone keeps working, you'll repaint a few walls people just dirtied (floating garbage), but nobody has to go home.

Lesson: L07, Concurrent and Parallel Collection

Rung 8, Runtime Tour.

Concepts: V8 Orinoco (parallel scavenger, concurrent marking, mostly off main thread), JVM G1 (region based, pause time targets, mixed collections) and ZGC (colored pointers, load barriers, sub millisecond pauses), Go's non generational tricolor concurrent collector and its pacer (latency over throughput), CPython (refcounting plus a generational cycle detector), Swift ARC (compile time retain/release, weak vs unowned), one design space, five very different bets.

Handle: Every runtime buys from the same parts catalog, generations, barriers, concurrency, refcounts, and each assembles a different machine because each fears a different pause.

Lesson: L08, How Real Runtimes Collect

Rung 9, Production Practice.

Concepts: diagnosing leaks in GC'd languages, heap snapshots and three snapshot technique, shallow vs retained size, dominator trees, common leak patterns (caches, listeners, closures, globals), reading GC logs and traces, GC pauses in production (allocation pressure vs leak vs mis tuning), tuning levers per runtime (heap sizing, pause targets, collector selection) and what each trades away.

Handle: A leak in a GC'd language is never lost memory, it's memory someone is still accidentally pointing at. The snapshot's job is to find the finger.

Lesson: L09, Leaks, Snapshots, and Tuning

Rung 10, Architect Judgment.

Concepts: the latency/throughput/footprint triangle, choosing runtimes and collectors against real SLOs, designing allocation friendly code (allocation rate, lifetime shaping, pooling, off heap) and knowing when that's premature, finalizers and their hazards, escape analysis, evaluating a novel collector from first principles (its invariant, its barriers, where its pauses hide), reading the Handbook critically.

Handle: There is no best collector, only a triangle of latency, throughput, and footprint, and an architect who knows which corner the business can afford to give up.

Lesson: L10, Choosing and Fighting Your Collector


Part 4. High Level Lesson.

Garbage Collection, The High Level Lesson.

One self contained mini course over the whole ladder: how automatic memory management actually works, from "what is the heap" to architect level judgment about collectors. Everything here is written to be read aloud or listened to, no diagrams required, no code you can't hold in your head. Canon behind it: Jones, Hosking, and Moss, The Garbage Collection Handbook, and the V8 team's Orinoco and Trash Talk blog posts.

How to use this: ten parts, one per rung of the ladder. Each part gives you the Handle, the one sentence mental model, then walks the mechanism in plain prose, works one example end to end, and closes with self quiz questions with answers. Each part assumes only the parts before it. If you can answer the quizzes cold, you own the rung.

The map in one breath: Part 1, why GC exists. Part 2, what garbage even is, reachability. Part 3, reference counting and its fatal cycle. Part 4, the three tracing classics, mark sweep, mark compact, copying. Part 5, generations and the nursery. Part 6, tricolor marking and write barriers. Part 7, concurrent collection. Part 8, the runtime tour, V8, G1, ZGC, Go, CPython, Swift. Part 9, production practice, leaks, snapshots, tuning. Part 10, architect judgment, the latency/throughput/footprint triangle.

Part 1, The Memory Problem.

The Handle.

The heap is a hotel with no checkout desk, GC is the housekeeper who has to figure out which rooms are actually empty.

The Mechanism.

Every running program has two main places to keep data, and they have completely different lifetimes.

The stack manages itself. When a function is called, its local variables get a frame; when the function returns, the frame is popped and the memory is instantly, trivially reclaimed. Lifetime equals scope. The stack is fast precisely because deallocation is implicit in the call structure, you never have to decide when stack memory dies, the return statement decides for you.

The heap is for everything whose lifetime does not match a function call. An object created in one function and returned to a caller, stored in a global cache, or handed to another thread, that object must outlive the frame that created it, so it goes on the heap. And that's exactly the problem: the heap is a hotel where guests check in constantly, but there is no natural checkout event. Nothing in the structure of the program says "this object's life is over." Someone has to decide.

Manual memory management, C's malloc and free, C++'s new and delete, makes the programmer that someone. And humans are reliably bad at it, in three signature ways. Leaks: you allocate and never free, so memory grows until the process dies. Dangling pointers / use after free: you free too early while some other part of the program still holds a pointer; the memory gets reused, and now two unrelated pieces of the program are scribbling on the same bytes, the classic source of heisenbugs and, historically, a huge fraction of serious security vulnerabilities. Double free: you free the same block twice, corrupting the allocator's own bookkeeping. Notice these failure modes pull in opposite directions, fear of dangling pointers makes you free late or never (leaks), fear of leaks makes you free eagerly (dangling pointers). Manual management forces a global, whole program reasoning problem, "is anyone, anywhere, still using this?", onto every local free call.

Automatic memory management, garbage collection, moves that decision into the runtime. The runtime watches the program and reclaims memory that the program can no longer use. Two pieces of vocabulary carry through everything that follows: the mutator is your program, so called because from the collector's perspective all your code does is mutate the object graph, allocate objects, write pointers. The collector is the runtime machinery that reclaims memory. The entire field of GC is the study of how these two interact: how the collector figures out what's dead, and how much it has to interrupt the mutator to do it.

One framing to carry forward: GC does not make memory free. It converts a correctness problem (manual frees that can crash your program) into a performance problem (pauses, throughput overhead, memory footprint). Every remaining part of this lesson is about the shape of that performance problem and the fifty years of engineering spent flattening it.

Worked Example.

Take a web server handling one HTTP request. It parses headers into a dozen small strings, builds a request object, runs a handler that creates intermediate arrays and a response buffer, sends the response, and moves on. In C, every one of those allocations needs a matching free at exactly the right moment, free the response buffer too early and you send garbage bytes; forget the header strings and you leak a few kilobytes per request, which at a thousand requests per second is megabytes lost per minute until the OOM killer arrives. In a GC'd language, the handler simply returns; the strings, arrays, and buffers become unreachable, and the collector reclaims them wholesale on its next pass. The programmer wrote zero deallocation logic and can't get it wrong, but now the runtime periodically spends CPU finding that garbage, and occasionally pauses the server to do it. Correctness bought, performance owed. That's the trade in miniature.

Self Quiz.
Why doesn't the stack need a garbage collector?, Because stack lifetime equals function scope: deallocation is implicit in the return. Heap objects outlive their creating frames, so something must decide when they die.
Name the three classic failure modes of manual memory management and why they pull against each other., Leaks (freed too late or never), dangling pointers/use after free (freed too early), double free (freed twice). Freeing conservatively causes leaks; freeing eagerly causes dangling pointers, the fear of each pushes you toward the other.
What do "mutator" and "collector" mean?, Mutator is your program, seen as a thing that mutates the object graph; collector is the runtime machinery that reclaims unreachable memory. GC design is the study of their interaction.

Part 2, Reachability: What Garbage Actually Is.

The Handle.

Garbage isn't what you'll never use, it's what you can no longer name. If any chain of pointers from a root reaches it, it lives.

The Mechanism.

The collector needs a definition of "dead" that a machine can compute. Here's the problem: what we want to reclaim is memory the program will never use again. But "will never use" is a statement about the program's future, and predicting a program's future is undecidable in general. No collector can know whether you'll touch that cache entry next week.

So every garbage collector on earth substitutes a computable proxy: reachability. An object is live if it can be reached by following a chain of pointers starting from the roots; otherwise it is garbage. This is a conservative approximation, reachable implies possibly usable, unreachable implies provably unusable. The collector reclaims only what is provably unusable, and that direction of conservatism is what makes GC safe: it may keep too much, but it never frees something you could still touch. If you can still name an object, through a variable, a field, an array slot, any pointer path, it survives.

What are the roots? The places the program can name things directly, without going through the heap: local variables and parameters in every active stack frame, on every thread; values currently sitting in CPU registers; global and static variables; and runtime internal references like JIT code caches or interned strings. From those roots, the heap forms a directed object graph, objects are nodes, pointer fields are edges. Reachability is just graph traversal: everything the flood fill from the roots touches is live, everything else is garbage.

Now the crucial consequence, the one that explains why "memory leak" is still a phrase in GC'd languages: reachable is not the same as useful. If you put an object into a global map and never remove it, it is reachable forever, there's a pointer path from a root, even though the program will never read it again. The collector cannot reclaim it, because the collector can't prove you won't. This is a semantic leak: memory that is dead in your intent but alive in the graph. Every leak you will ever diagnose in JavaScript, Java, Go, or Python (Part 9) is exactly this: some root anchored structure, a cache, a listener list, a closure, a global, holding a pointer to something you thought was gone. GC eliminated forgotten frees; it cannot eliminate forgotten references.

One more nuance worth having: some collectors are precise (the runtime knows exactly which words are pointers) and some are conservative (like classic Boehm GC for C, anything that looks like a pointer is treated as one, which can accidentally keep dead objects alive). Managed runtimes, the JVM, V8, Go, are precise; they carry type maps telling the collector exactly where the pointers are.

Worked Example.

Walk a tiny graph aloud. Roots: a stack variable req and a global cache. req points to a Request object; the Request points to a Headers object and a Body buffer. cache points to a Map; the Map holds an entry pointing to an old Session object; the Session points to a User object. Now the function returns: req disappears from the stack. Flood fill from what remains: cache becomes Map becomes Session becomes User, all live. Request, Headers, Body, no path from any root, garbage, collected on the next pass. Now suppose the Session was logged out an hour ago and the program will never read it again. It's still reachable through the cache, so it survives every collection, and it drags the User with it, reachability is transitive, so one stale entry retains an entire subtree. That dragged along subtree is the anatomy of every real world "leak" in a GC'd language.

Self Quiz.
Why do collectors use reachability instead of "will never be used again"?, Future use is undecidable; reachability is a computable, safely conservative proxy. Unreachable provably can't be used, so reclaiming it is always safe.
List four kinds of GC roots., Stack locals/parameters on all threads, CPU registers, globals/statics, runtime internal references (JIT caches, interned strings).
How can a program with a garbage collector still leak memory?, Semantic leaks: objects that are reachable through some root anchored path (cache, listener, global) but will never be used. The collector can't reclaim what the graph says you can still name.

Part 3, Reference Counting and the Cycle Problem.

The Handle.

Refcounting is every object keeping its own guest list, flawless bookkeeping until two objects hold each other's hands and neither can ever leave.

The Mechanism.

There are exactly two root strategies for automatic memory management, and everything in this field is one, the other, or a hybrid. Tracing (Parts 4 onward) periodically computes reachability from the roots. Reference counting does the opposite: instead of asking "what's reachable?" globally, every object continuously tracks how many pointers refer to it, locally.

The mechanics: each object carries a counter. Every time a pointer to the object is created, assigned to a variable, stored in a field, passed into a collection, the count is incremented. Every time such a pointer goes away, reassigned, goes out of scope, overwritten, the count is decremented. When the count hits zero, nobody refers to the object, so it is freed immediately, and, this matters, freeing it decrements the counts of everything it pointed to, which can cascade into a chain of frees.

The virtues are real and distinctive. Immediacy: memory is reclaimed the instant it becomes garbage, so memory usage tracks liveness tightly, no waiting for the next collection cycle. Determinism: destructors and cleanup run at a predictable moment (this is why Python programmers could historically rely on files closing when the last reference dropped, and why Swift chose it for phones, Part 8). No pauses: there is no separate collection phase that stops the program; the cost is smeared into every pointer operation.

The costs are equally real. Per operation tax: every pointer write pays an increment and a decrement, including the torrent of ephemeral assignments in hot loops, and under multithreading those updates must be atomic, which is genuinely expensive. Cascade pauses: freeing the head of a large structure can trigger a long chain of recursive frees, so "no pauses" is only mostly true. Runtimes mitigate the tax with tricks worth knowing by name: deferred counting (don't count stack references at all; periodically scan stacks instead) and coalesced counting (batch up increments and decrements and cancel matched pairs before applying).

And then the fatal flaw: cycles. Suppose object A points to B and B points to A, and the last outside reference to either is dropped. A's count is still one, B points at it. B's count is still one, A points at it. Neither ever reaches zero. The pair floats forever, unreachable from any root yet mutually alive by count. Pure reference counting cannot collect cycles, period, it's not a tuning issue, it's structural: the count measures incoming pointers, not reachability from roots, and a cycle supplies its own incoming pointers.

Two escape hatches exist. Weak references: a weak pointer refers to an object without incrementing its count. Break every cycle by making one direction weak, child points weakly back at parent, delegate is held weakly, closure captures weakly. This works but puts the burden on the programmer to see the cycle. Backup cycle detection: run a small tracing collector occasionally, just to find groups of objects that are only kept alive by each other, CPython does exactly this (Part 8).

Worked Example.

A doubly linked list node teaches the whole problem in three sentences. Node A's next points to node B; node B's prev points to node A; your variable list points to A. Counts: A has two (your variable, B's prev), B has one (A's next). Now set. A drops to one, but not zero, because B still points back. B stays at one. Both nodes are unreachable from every root, and both counts sit at one forever. In Swift you'd declare prev as weak so it never counts; in CPython the cycle detector's periodic trace notices the pair is reachable only from itself and frees both; in pure refcounting with no mitigation, that's a permanent leak, from a two node list.

Self Quiz.
Why does reference counting fundamentally fail on cycles?, A count measures incoming pointers, not reachability from roots. A cycle supplies its own incoming pointers, so counts never hit zero even when the whole cycle is unreachable.
What are refcounting's two headline virtues over tracing?, Immediate reclamation (memory tracks liveness) and deterministic destruction (cleanup runs at a knowable moment, no tracing pauses).
How does a weak reference break a cycle?, It refers without incrementing the count, so one direction of the cycle contributes nothing; when outside references drop, the strongly referenced side hits zero and the cascade frees both.

Part 4, The Tracing Classics: Mark Sweep, Mark Compact, Copying.

The Handle.

Mark sweep leaves the furniture where it is; mark compact pushes it to one wall; copying moves everything to a new apartment and burns the old one down.

The Mechanism.

Tracing collection turns Part 2's definition directly into an algorithm: periodically stop, compute reachability from the roots, reclaim the rest. The three classic ways to do it differ in what happens after you know what's live, and their tradeoffs are the vocabulary of every modern collector.

Mark sweep, the original (McCarthy, 1960, for Lisp). Phase one, mark: traverse the graph from the roots, setting a mark bit on every object reached. Phase two, sweep: walk the entire heap linearly; every unmarked object goes onto a free list, a linked list of holes available for future allocation. Objects never move. Costs: marking is proportional to live data, but sweeping is proportional to the whole heap. And because freed objects leave holes of assorted sizes scattered everywhere, the heap fragments: you can have a hundred megabytes free and still fail to allocate a ten megabyte array because no single hole is big enough. Allocation also gets slower, every allocation searches the free list for a fitting hole.

Mark compact fixes fragmentation. Mark as before, then instead of sweeping into free lists, slide all the survivors toward one end of the heap, squeezing the holes out, and update every pointer to every moved object to its new address. Now the free space is one contiguous block, and allocation becomes a bump pointer, "put the object here, advance the pointer by its size," a handful of instructions, faster than any malloc. The price: compaction is expensive, typically multiple passes over live data (compute new addresses, fix up pointers, move objects), and while objects are moving, the program generally cannot run.

Copying collection (semispace, Cheney's algorithm, 1970) makes a wilder trade. Split the heap in half: from space and to space. Allocate only in from space, with a bump pointer. At collection time, traverse from the roots and copy every live object into to space, leaving a forwarding pointer at each old address so other references to the same object get redirected rather than copied twice. When done, flip the labels: to space is now the live heap; everything left behind in from space is garbage by construction and is reclaimed all at once by resetting the bump pointer. The stunning property: cost is proportional to live data only, garbage is literally never touched. A heap that's 95 percent garbage collects almost for free. The prices: you can only ever use half your memory, and copying lots of live data is expensive, so copying is glorious where survival is rare and terrible where survival is common. Hold that thought for Part 5.

All three classics share one bill: they are stop the world. The mutator halts while the collector runs, because tracing a graph that's being mutated under you is unsound (Part 6 is entirely about fixing that). Pause length scales with heap size or live data size, fine at 1970s heap sizes, brutal at ten gigabytes.

Worked Example.

Same heap, three collectors. Ten megabytes; one megabyte live, spread across many small objects; nine megabytes garbage. Mark sweep: marks one megabyte of live objects (fast), then sweeps all ten megabytes to build free lists (slow, whole heap), and leaves the live megabyte scattered, a later two megabyte allocation may fail on fragmentation despite nine megabytes free. Mark compact: marks one megabyte, then slides that megabyte to the front and rewrites every pointer into it, more work per collection, but leaves nine contiguous free megabytes and bump pointer allocation. Copying: only five megabytes were usable in the first place (semispace halves), it copies the one live megabyte across, resets a pointer, done, the nine megabytes of garbage cost exactly nothing. Now flip the workload: nine megabytes live, one garbage. Copying now hauls nine megabytes across memory every cycle to reclaim one, the worst possible collector. Moral: no classic wins everywhere; each is a bet on the ratio of live to dead.

Self Quiz.
What is each classic's cost proportional to?, Mark sweep: mark ∝ live data, sweep ∝ whole heap. Mark compact: ∝ live data, with a multi pass constant for moving and pointer fixup. Copying: ∝ live data only, garbage is never visited.
Why does copying collection enable bump pointer allocation, and why does that matter?, Survivors are packed contiguously into to space, so free memory is one block; allocation is just advancing a pointer, cheaper than malloc's free list search. Fast allocation is a property of the collector.
When is copying the worst of the three?, When most of the heap is live: you pay to move nearly everything, every cycle, and you've halved usable memory besides.

Part 5, Generational Collection: Most Objects Die Young.

The Handle.

Most objects die young, so collect the maternity ward constantly and the retirement home rarely, and keep a list of every elder who points at a newborn.

The Mechanism.

The weak generational hypothesis is an empirical observation, not a law: in typical programs, most objects die young. Temporary strings, iterators, intermediate arrays, closure environments, request scoped objects, allocated, used for a moment, unreachable almost immediately. Observed and exploited in the early 1980s (Lieberman and Hewitt; David Ungar's 1984 generation scavenging design that everything modern descends from).

Why does one statistical fact justify a whole architecture? Recall Part 4: copying collection is nearly free when almost nothing survives. So engineer a region where almost nothing survives. Split the heap by age. New allocations go into a small nursery (young generation), allocated by bump pointer, often per thread chunks called TLABs so threads never contend. When the nursery fills, run a scavenge, a minor GC: a copying collection scoped to the nursery alone. By the hypothesis, a large majority of it is already dead; copy the few survivors out, reset the bump pointer, resume. Short pause, constant frequency. Objects that survive a scavenge or two get promoted (JVM: tenured) into the old generation, a large space collected rarely, by mark sweep or mark compact (a major GC), because copying a big, mostly live space is exactly copying's worst case. It's a positive feedback loop: low survival means little copying, means short pauses, means you can collect often, means the nursery stays small, means pauses stay short.

Refinements that matter in practice: objects too large for the nursery are allocated straight into old space or a dedicated large object space (copying megabyte buffers every scavenge would be absurd); if survivors overflow the survivor space, they're promoted early regardless of age; and promotion is a one way door, which makes premature promotion (medium lived objects tenured just before they die) a real failure mode, converting free nursery garbage into expensive old generation garbage.

Now the wrinkle where most of the engineering lives: the old to young pointer problem. A scavenge wants to trace only the nursery. But what if an old object holds the only pointer to a young one, an old cache holding a fresh entry? If the scavenger only scans stacks and globals, it never sees that pointer, concludes the young object is dead, and frees live memory. Corruption. The naive fix, scan the whole old generation for pointers into the nursery, destroys the entire point of generational collection. The real fix: track those pointers as they're created. Every pointer store runs a tiny piece of compiler inserted code, a write barrier, that checks "am I writing a young object address into an old object?" and if so records the location in a remembered set. A common implementation is the card table: divide old space into fixed size "cards" (say 512 bytes), keep one byte per card, and have the barrier simply mark the card containing the written slot as dirty, brutally cheap, slightly imprecise (the scavenger rescans whole dirty cards). At scavenge time, the roots are: stacks, registers, globals, plus every remembered set entry. The old generation is never scanned wholesale.

This is the first appearance of the deepest pattern in modern GC, and it recurs in Parts 6 and 7: to collect a piece of the heap independently, you must intercept the mutator's writes and remember pointers into that piece. Partial collection is bought with write barriers. Always.

Worked Example.

A request per second server on a generational runtime. Each request allocates ten thousand small objects, parsed headers, strings, temporary arrays, into the nursery via bump pointer, essentially free. The nursery (say 16 megabytes) fills every couple of seconds; a scavenge runs: roots plus remembered set are scanned, and perhaps two percent of the nursery is still reachable, in flight request state, so a few hundred kilobytes get copied, and 15 plus megabytes of dead objects are reclaimed by resetting one pointer, never touched. Pause: a millisecond or two. Meanwhile one object per request, a session, is stored into a long lived global map. The write barrier fires on that store: old space map, young session, card marked dirty; the next scavenge sees the session via the remembered set and eventually promotes it. Over hours the old generation slowly fills with sessions until a major GC, tens of milliseconds or more, marks and compacts it. Thousands of cheap scavenges, one expensive major: that's the generational bargain. And note what it did not buy: the major pause is still big. That unsolved remainder is Parts 6 and 7.

Self Quiz.
State the weak generational hypothesis and the design it justifies., Most objects die young; therefore collect a small nursery frequently with a copying scavenger (cost ∝ few survivors), and promote persistent objects to an old generation collected rarely.
What is the old to young pointer problem and its fix?, An old object may hold the only reference to a young one; scanning only stacks/globals would miss it and free live memory. Fix: a write barrier records old to young pointer stores in a remembered set (often a card table), which joins the scavenge roots.
Why is premature promotion costly?, Promotion is one way; a medium lived object tenured just before dying becomes old gen garbage that sits until a major GC, instead of being reclaimed for free in the nursery.

Part 6, Tricolor Marking and Write Barriers.

The Handle.

Paint the graph: black is done, gray is the to do pile, white is presumed dead. The one mortal sin is a black object secretly pointing at a white one, write barriers exist to confess that sin.

The Mechanism.

Generations shrank the frequent pauses but left the major collection as one monolithic stop the world event. The next move: chop the marking work itself into slices interleaved with the mutator, incremental marking. But marking a graph while the program mutates it is dangerous, and the framework for reasoning about the danger is Dijkstra's tricolor abstraction.

During marking, every object is one of three colors. White: not yet seen, presumed garbage; whatever is still white when marking finishes gets reclaimed. Gray: seen, but its outgoing pointers haven't been scanned yet, the to do pile, the marking wavefront. Black: seen and fully scanned, done; the collector will not look at it again. Marking is: color the roots gray; repeatedly take a gray object, scan its fields, color each white referent gray, then color the object black; finish when no gray remains. The wavefront of gray sweeps across the graph, leaving black behind it, until everything reachable is black and everything white is provably garbage.

Run all at once, this is just Part 4's mark phase. Run in slices, the mutator gets to move pointers around mid marking, and there is exactly one way it can break correctness. Two things must happen together: the mutator writes a pointer to a white object into a black object, and the mutator destroys every other path from any gray object to that white object. Now the white object is reachable only through a black one, but black means "done, never rescanning." The wavefront never finds it. Marking finishes, the object is white, it gets freed while live. Heap corruption from a perfectly legal pair of pointer writes.

The condition to prevent is crisply named the tricolor invariant (strong form): no black object points to a white object. Preserve that, and incremental marking is sound. And since the mutator's writes are what threaten it, the enforcement mechanism is the same one Part 5 introduced: a write barrier, compiler inserted code on pointer stores. Two classic flavors, and the names recur in every runtime discussion:
Dijkstra style insertion barrier (incremental update): when storing a pointer into a black object, shade the target gray. The black to white edge becomes black to gray, legal. Intuition: "if a finished object gains a new child, put the child on the to do pile."
Yuasa style deletion barrier (snapshot at the beginning): when overwriting a pointer, shade the old target gray before it's lost. Intuition: "nothing reachable when marking started may die this cycle", you conceptually mark against a snapshot of the graph at cycle start.

Both are conservative, they may keep some actually dead objects alive until next cycle (a cost with a name, floating garbage, starring in Part 7), but both make incremental marking sound. The strategic payoff: one two hundred millisecond mark pause becomes forty five millisecond slices the user never notices. Total work slightly higher (barrier tax plus floating garbage); worst case pause dramatically lower. That trade, throughput for latency, is the signature move of all modern GC.

Worked Example.

Walk the disaster, then the save. Mid marking: object M is black (fully scanned), object G is gray, G points to W, W is white. The mutator runs two statements: first, now black M points to white W; second, the gray to white path is gone. W's only incoming edge is from a black object. Without a barrier, marking drains the gray pile, W stays white, W is freed; the program later follows M.field into freed memory. With a Dijkstra insertion barrier, the first store trips it: "storing into black M, shade the target," W turns gray, joins the to do pile, gets marked. With a Yuasa deletion barrier, the second store trips it: "overwriting G's pointer, shade the old target," W turns gray. Either flavor, one extra shading, corruption averted, and that few instruction toll on pointer writes is the entire price of turning one giant pause into confetti.

Self Quiz.
Define the three colors and the moment marking is complete., White: unseen, presumed garbage. Gray: seen, fields unscanned (to do). Black: seen and scanned (done). Complete when no gray remains; all remaining white is garbage.
What exact two step mutator sequence loses a live object, and what invariant forbids it?, Write a white object's pointer into a black object AND destroy every gray to that white path. Forbidden by the strong tricolor invariant: no black object points to white.
Contrast Dijkstra and Yuasa barriers., Dijkstra (insertion/incremental update): on storing into black, shade the new target gray. Yuasa (deletion/snapshot at the beginning): on overwriting a pointer, shade the old target gray, preserving everything live at cycle start.

Part 7, Concurrent Collection.

The Handle.

Concurrent GC is repainting the office while everyone keeps working, you'll repaint a few walls people just dirtied (floating garbage), but nobody has to go home.

The Mechanism.

Three adjectives that sound alike and mean different things, get these straight and half of GC literature unlocks. Parallel: the collector uses multiple threads, but the world is stopped, many painters, empty office; shrinks pauses by dividing them across cores. Incremental: the collector runs in small slices interleaved with the mutator on the same thread(s), one painter who paints a bit whenever workers step out; Part 6. Concurrent: collector threads run simultaneously with the mutator on other cores, painting while people work. These compose: V8's scavenger is parallel; its old space marking is incremental and concurrent.

Concurrent marking is tricolor marking (Part 6) moved onto background threads, protected by the same two barrier families, now doing double duty against true simultaneity, which is why barrier flavors get discussed as snapshot at the beginning (SATB) versus incremental update at the collector level. SATB collectors (Yuasa descended; G1 is the famous example) guarantee everything live at cycle start survives the cycle: safe, simple termination, but everything that dies during the cycle is kept, maximal floating garbage. Incremental update collectors (Dijkstra descended) chase new pointers as they're installed: less floating garbage, but marking termination gets harder, the mutator can keep feeding the gray pile, so the collector must eventually catch up, often in a short final pause that rescan finishes the wavefront.

Floating garbage deserves its plain statement: objects that become unreachable while a concurrent cycle runs but that the cycle's conservative view keeps alive; they wait for the next cycle. It's not a bug, it's rent. You're computing reachability over a moving target, and every sound answer must be a slight overestimate.

Even "fully concurrent" collectors stop the world briefly. Two kinds of unavoidable synchronization: cycle edge bookkeeping (flip barrier modes on, scan roots, stacks and registers are the mutator's private state and can't be safely inspected mid flight; end of marking, drain the last gray work). These stops happen at safepoints, designated program points (loop back edges, call sites) where each thread's state is precisely describable and the runtime can bring all threads to heel. A well engineered concurrent collector's stops are sub millisecond and, crucially, don't scale with heap size.

The last concurrent era problem is pacing. A concurrent collector races the mutator: it must finish marking before the mutator exhausts memory. Allocate faster than the collector marks, and something must give. Runtimes solve it with a pacer, start the cycle early enough, given measured allocation rate, to finish in time (Go's pacer, tuned by GOGC, is the canonical example), plus a backstop: mutator assists, where an allocating thread that outruns the collector is drafted to do marking work proportional to its own allocation. Taxation of the offender: latency is protected by charging the throughput of exactly the code causing the pressure.

And one hard problem stays hard: concurrently moving objects. Marking concurrently is barrier tamed; but copying an object while the mutator holds pointers to the old address is a different beast, the mutator can read stale data mid move. Most collectors either don't compact (Go), or compact inside stop the world windows (classic collectors), or deploy exotic machinery, which is exactly ZGC's claim to fame in Part 8.

Worked Example.

A Go flavored server under load. The pacer, watching allocation rate and GOGC, kicks off a cycle well before the heap size goal. Stop the world number one: tens of microseconds, enable the write barrier, snapshot the roots. Background workers mark concurrently on spare cores while thousands of goroutines keep serving; every pointer write pays the hybrid barrier's small toll. Traffic spikes, allocation outruns marking, so allocating goroutines get assist work: each hot path allocation also grays a few objects, slowing the spikers just enough for marking to win the race. Stop the world number two: mark termination, again sub millisecond. Sweeping proceeds concurrently, amortized onto subsequent allocations. Requests that died mid cycle after being marked? Floating garbage, reclaimed next cycle. Client visible worst case pause: well under a millisecond, on a multi gigabyte heap. The bill was paid in CPU (barriers, assists, background marking) rather than in latency.

Self Quiz.
Distinguish parallel, incremental, and concurrent., Parallel: multiple collector threads during a stop the world pause. Incremental: collector slices interleaved with the mutator. Concurrent: collector runs simultaneously with the mutator on other cores. They compose.
What is floating garbage and why is it unavoidable?, Objects that die during a concurrent cycle but are conservatively retained until the next one. Any sound reachability answer over a concurrently mutating graph must overestimate liveness.
Why do "pauseless" collectors still stop the world, and what are mutator assists?, Brief safepoint stops for root scanning and mark termination, mutator private state (stacks, registers) can't be inspected mid flight; these stops don't scale with heap size. Assists draft allocating threads into marking work when allocation outpaces the collector, the pacer's backstop.

Part 8, The Runtime Tour: One Parts Catalog, Five Machines.

The Handle.

Every runtime buys from the same parts catalog, generations, barriers, concurrency, refcounts, and each assembles a different machine because each fears a different pause.

The Mechanism.

There is no best collector. Each production runtime serves a workload with a characteristic nightmare, and its collector is engineered so that specific nightmare doesn't happen, at deliberate cost elsewhere. Read every design by asking: what pause does this runtime fear, and what did it pay to avoid it?

V8 (Chrome, Node), Orinoco: get GC off the main thread. Fear: a janky animation frame, a browser has roughly sixteen milliseconds per frame, and the GC's victim thread is also the one painting the screen. Design: textbook generational (Part 5), a semispace nursery with a parallel scavenger (helper threads copy survivors, pause shrinks with cores), remembered sets via write barrier, promotion to an old space collected by mark sweep with opportunistic compaction. The Orinoco project's real work: making old space marking incremental and concurrent (Parts 6, 7) and sweeping lazy and background, so the main thread pays only a short finalization pause. Plus idle time GC: when Chrome finishes a frame early, V8 spends the leftover milliseconds on collection the page never feels.

JVM G1, regions and a pause time budget. Fear: unpredictable long pauses on multi gigabyte server heaps. Design: chop the heap into thousands of equal sized regions; generations become logical, regions are tagged eden, survivor, or old. Young collections evacuate (copy) the young regions, stop the world but parallel. A concurrent SATB marking cycle computes old region liveness. Then the namesake move: sort old regions by garbage density and, in mixed collections, evacuate the garbage first regions, most reclamation per unit copying, leaving mostly live regions alone. Compaction thus happens incrementally, region by region. The user facing contract inverts tuning: you set a pause time target (default around two hundred milliseconds) and G1's cost model chooses how many regions per pause fit the budget. Cost: per region remembered sets eat real memory, and "humongous" objects (over half a region) get awkward handling.

JVM ZGC, colored pointers and load barriers. Fear: any noticeable pause on heaps of tens to hundreds of gigabytes. Design claim: pauses that don't grow with heap size, well under a millisecond, because everything expensive is concurrent, including relocation, the thing Part 7 said was hard. The trick is a different barrier axis: ZGC steals unused bits in every 64 bit pointer as metadata, colored pointers, recording which GC phase last vetted the reference, and intercepts pointer loads, not writes. Every heap reference load runs a check: color current? Almost always yes, nearly free. If stale, the load barrier's slow path fixes reality on the spot, follows or performs the relocation, heals the pointer in place. The mutator cannot observe a stale pointer, because loading one repairs it. Generational ZGC arrived in JDK 21. Price: a tax on every reference load (single digit percent throughput on many workloads) and a 64 bit only design.

Go, the contrarian: no generations, no moving. Fear: tail latency spikes in highly concurrent servers. Design: non generational, non compacting, concurrent tricolor mark sweep, the deliberately simplest machine that makes pauses tiny. Why it can skip the "obvious" parts: escape analysis stack allocates most would be nursery objects at compile time, and real value types mean fewer, chunkier heap allocations, Go's heap demographics never looked like Java's. Machinery: a hybrid write barrier (Yuasa deletion plus Dijkstra insertion, since Go 1.8, eliminates end of cycle stack rescans), two sub millisecond stop the world phases per cycle, concurrent sweep, the pacer with GOGC (default: live heap may roughly double per cycle) and GOMEMLIMIT (a soft ceiling for container limits), and mutator assists under pressure. Honest costs: fragmentation (managed by a size class allocator) and whole live heap marking every cycle, programs with huge stable heaps pay more GC CPU than a generational collector would charge.

CPython, refcounting first, tracing as cleanup crew. Fear: breaking its ecosystem. Reference counting is wired into the C API (Py INCREF/Py DECREF); thousands of C extensions are load bearing walls against changing it, and programs rely on deterministic destruction. So: refcounting as primary (Part 3, in production), plus a generational cycle detector, container objects tracked in three generations, youngest examined most often, that finds and frees groups reachable only from each other. Vocabulary trap: Python's "generations" amortize cycle detection cost; nothing in CPython moves. Modern footnotes: immortal objects (PEP 683, None and small ints get a never updated sentinel count), and the free threaded build's central cost is exactly making refcounting thread safe, Part 3's tax under real concurrency.

Swift ARC, refcounting moved into the compiler. Fear: nondeterministic pauses or memory spikes on a phone. Design: Automatic Reference Counting, the compiler inserts retain/release at compile time and optimizes redundant pairs away. No tracing collector, no collector thread, no pauses, deterministic deinit, and no cycle detector at all: cycles are the programmer's problem. Two tools, one classic interview distinction: weak is optional and zeroing (target dies, reference becomes nil, the delegate pattern); unowned is non optional and trapping (assumes the target outlives you; access after death crashes loudly). The canonical leak: a closure capturing self strongly while self stores the closure, hence the idiom.

Worked Example.

One question, "the service pauses too long during collection; what do we do?", five different answers, and that's the lesson. On Node/V8: pauses are probably scavenges scaling with survivors, cut allocation pressure or lean on the runtime's concurrent old space machinery; the design already protects the main thread. On JVM with G1: state your budget, lower MaxGCPauseMillis and G1 evacuates fewer regions per pause, paying with more frequent cycles. On a 200 gigabyte JVM heap: switch collectors, ZGC makes pause size independent of heap size, costing a few percent throughput to load barriers. On Go: pauses are already sub millisecond, your "pause" is probably assist driven throughput loss; raise GOGC or cut allocation rate. On Swift: there is no collector to pause, your hitch is a refcount cascade or a leak driven memory spike; audit for cycles. Same parts catalog, five machines, five correct answers, because five different fears.

Self Quiz.
Why does ZGC use load barriers instead of write barriers, and what do colored pointers store?, Concurrent relocation means the mutator might hold stale pointers; intercepting loads lets the barrier heal any stale pointer at the moment of use, so staleness is unobservable. The pointer's spare bits store which GC phase last vetted it.
Give two reasons Go gets away with no generations., Escape analysis stack allocates most short lived objects, and value types produce fewer, larger allocations, so the nursery demographics that justify generations are much weaker in Go heaps.
In Swift, when do you choose weak vs unowned?, weak when the target may legitimately die first, optional, zeroing (delegates). unowned when the target provably outlives the referrer, non optional, traps on misuse, crashing loudly instead of limping.

Part 9, Production Practice: Leaks, Snapshots, Pauses, Tuning.

The Handle.

A leak in a GC'd language is never lost memory, it's memory someone is still accidentally pointing at. The snapshot's job is to find the finger.

The Mechanism.

Everything from Part 2 becomes operational here: a GC'd leak is a semantic leak, objects reachable through some root anchored path that the program will never use. Diagnosis is therefore never "find the missing free"; it's "find the reference that shouldn't exist." Four patterns cover the overwhelming majority of real leaks, in every language: unbounded caches (maps that only ever grow, no eviction, no TTL); forgotten listeners/subscriptions (the observer pattern's dirty secret: the subject holds a strong reference to every subscriber, so a long lived emitter pins every component that ever subscribed and forgot to unsubscribe); closures (a callback capturing a large scope keeps that whole scope alive as long as the callback is registered anywhere); and globals/statics (anything reachable from a global lives forever by definition).

The universal diagnostic instrument is the heap snapshot, a frozen copy of the object graph. Two size columns matter and are routinely confused. Shallow size: the object's own bytes. Retained size: everything that would become collectible if this object died, the subtree it uniquely keeps alive. A ten word map entry with a hundred megabyte retained size is your leak; sort by retained size, not shallow. The structure that makes retained size computable is the dominator tree: object A dominates B if every root to B path passes through A, kill the dominator, free the dominated. Snapshot tools surface dominators precisely because they answer "what single reference, if removed, frees the most memory?"

The workhorse method is the three snapshot technique, built to separate signal from noise: take snapshot one at steady state; perform the suspected leaking operation some memorable number of times (say, open and close a view seven times); snapshot two; repeat; snapshot three. Objects allocated between one and two that still exist in three are your suspects, and the count is the tell: exactly seven orphaned view models is a smoking gun. Then use the tool's retainer path view to walk from a leaked object backward to the root, that path names the finger: the listener list, the cache, the closure holding on.

Pauses in production need triage before tuning, because three different diseases present the same symptom. Allocation pressure: healthy looking sawtooth heap graph but GC running constantly, the program churns garbage faster than is sane; fix the code (hot loop allocations), not the collector. A leak: baseline heap climbs monotonically across collections; each GC reclaims less; pauses lengthen because live data grows, no GC flag fixes this, find the finger. Mis tuning: heap too small for the workload (constant full collections near the ceiling) or the wrong collector for the SLO. Read the GC log first: reclaimed per collection trend, collection frequency, pause distribution. The log tells you which disease you have; only then touch a knob.

The knobs, per Part 8's machines, always trading a corner of Part 10's triangle: heap sizing (bigger heap, fewer collections, more footprint, and for stop the world old gen work, potentially longer individual pauses); pause targets (G1: tighter target, more frequent smaller pauses, lower throughput); collector selection (JVM: Parallel for batch throughput, G1 for balanced services, ZGC for latency critical big heaps); GOGC/GOMEMLIMIT in Go (raise GOGC: fewer cycles, more memory; GOMEMLIMIT: respect the container, more CPU near the limit); and in refcounted worlds there's little to tune, you audit cycles and lifetimes instead. Golden rule: change one knob, measure against the actual SLO, keep the log.

Worked Example.

A Node service leaks: RSS climbs a few hundred megabytes per day, deploys "fix" it (restarts always do, that's evidence of a leak, not a fix). Three snapshot technique in DevTools against a staging box: snapshot; replay fifty requests of the suspected endpoint; snapshot; fifty more; snapshot. Comparison view shows exactly one hundred TenantContext objects allocated in window one, alive in snapshot three, fifty per batch, one per request. Sort by retained size: each retains two megabytes, a parsed config tree. Retainer path on one instance: TenantContext from array element from listeners from ConfigWatcher from global registry. There's the finger: each request subscribed a per request context to a global config change emitter and never unsubscribed; the emitter's listener array pins every context ever created. Fix: unsubscribe on request end (or hold subscribers weakly). Redeploy, flat RSS, and the GC log's pause times drift back down, pauses had been growing because live data was growing, exactly the leak signature.

Self Quiz.
Shallow vs retained size, which finds leaks and why?, Retained: it measures the subtree an object uniquely keeps alive (via dominators), so a tiny entry retaining a huge graph, the actual leak anchor, sorts to the top. Shallow size hides it.
Describe the three snapshot technique and its tell., Snapshot at steady state, perform the suspect operation N times, snapshot, repeat, snapshot again. Objects born between snapshots one and two but still alive in three are suspects; a count matching N is the smoking gun.
Three root causes of "GC pauses are killing us," and each one's log signature., Allocation pressure: stable sawtooth but constant collections, fix hot path churn. Leak: baseline climbs, reclaimed per GC shrinks, pauses lengthen, find the retaining reference. Mis tuning: heap pegged near ceiling or wrong collector for the SLO, resize or switch.

Part 10, Architect Judgment: Choosing and Fighting Your Collector.

The Handle.

There is no best collector, only a triangle of latency, throughput, and footprint, and an architect who knows which corner the business can afford to give up.

The Mechanism.

Every collector design lives inside a triangle whose corners cannot all be had. Latency: worst case pause and its tail. Throughput: fraction of CPU doing your work rather than GC work (barriers, assists, background marking all bill here). Footprint: memory beyond live data, semispace halves, floating garbage, headroom that concurrent collectors need to win their race. Every mechanism in this lesson is a purchase of one corner with another: generational nurseries buy latency per collection and throughput with footprint and barrier tax; concurrent marking buys latency with throughput (barriers, assists) and footprint (floating garbage); ZGC's load barriers buy near zero latency with a per load throughput tax; Go's design buys latency with whole heap marking CPU; refcounting buys determinism with per write overhead and the cycle burden. Big heap corollary worth quoting in design reviews: giving a concurrent collector more memory headroom often reduces CPU spent on GC, footprint traded for throughput, which regularly makes "just right size the container upward" the correct fix.

Choosing means starting from the SLO, not the benchmark. Batch analytics: throughput is king, pauses are irrelevant, a parallel stop the world collector is correct, not primitive. A trading gateway or game server: tail latency is the product, ZGC class or Go class designs, and pay their throughput rent gladly. Memory constrained device: footprint and determinism, ARC's whole rationale. Typical web services: the balanced middle, G1 or V8 defaults, tuned only after Part 9's log reading says which disease you actually have.

The architect also shapes the workload, because the collector's costs are functions of allocation rate and lifetime distribution. Levers, in escalation order: reduce allocation rate in genuinely hot paths (reuse buffers, avoid per iteration temporaries, but only where profiling says so; "most objects die young" means most allocations are already nearly free, and reflexively pooling everything is classic premature optimization). Shape lifetimes to be honestly short or honestly long, the medium lived object is the collector's worst customer (premature promotion, Part 5). Pooling and off heap storage step outside GC entirely for extreme cases (huge caches, network buffers), powerful, and a reintroduction of manual memory risk; treat as a last resort with a measured justification attached. And know the traps: finalizers are a hazard, not a resource management tool, they run late or never, resurrect objects, and delay reclamation by a full extra cycle; use explicit close/dispose idioms. Escape analysis is the compiler quietly deleting your allocations, sometimes the fastest allocation is the one that never reached the heap; measure before hand optimizing what the JIT already fixed.

Finally, the first principles checklist for evaluating any collector you'll ever meet, a new runtime, a research paper, a vendor slide: What's the invariant that keeps concurrent/incremental operation sound (tricolor variant? snapshot? pointer coloring?)? What barriers enforce it, on writes or loads, and what's their tax? Where do the pauses hide, every collector has them; find the safepoints, root scans, termination phases, and relocation strategy? What's the bet about object demographics, generational or not, and does your workload match the hypothesis? Which triangle corner did it sell, and is that the corner your business can spare? Ask those five questions and you can read any collector, including ones invented after this lesson.

Worked Example.

You're choosing a stack for a multiplayer game backend: 99th percentile response under twenty milliseconds, sustained ten thousand plus updates per second, four gigabyte containers. Walk the triangle. Latency is the product, the corner you keep. Candidates: Go (sub millisecond stops by design; pay whole heap marking CPU and watch assist driven slowdowns under allocation spikes, so keep live heap modest and hot paths allocation light, set GOMEMLIMIT to the container) or JVM+ZGC (sub millisecond pauses at any heap size; pay load barrier throughput and JVM footprint). A throughput oriented parallel collector is disqualified on pause tails; ARC platforms aren't in play server side here. Suppose Go wins on operational simplicity. Now shape the workload: per tick update structs as values (escape analysis keeps them off heap), reuse serialization buffers in the hot loop, keep the session store honest long lived and bounded, no medium lived churn. Provision headroom: give the pacer room to win its race; if GC CPU shows high, raise memory before micro optimizing, footprint for throughput. Then instrument Part 9's dashboards before launch: pause distribution, GC CPU fraction, live heap trend. That's the whole ladder deployed: a triangle decision, a demographics decision, a barrier cost decision, and a monitoring plan, architect judgment.

Self Quiz.
Name the triangle and one collector that maximally sacrifices each corner., Latency/throughput/footprint. Sacrifices latency: parallel stop the world (JVM Parallel) for max throughput. Sacrifices throughput: ZGC (per load barrier tax) for minimal pauses. Sacrifices footprint: semispace copying (half the memory), and all concurrent collectors' headroom/floating garbage, for cheap fast collection.
Why are finalizers the wrong tool for resource cleanup?, They run at an unpredictable time or never, can resurrect objects, and force the object to survive an extra collection cycle; external resources (files, sockets) need deterministic explicit close/dispose.
Give the five first principles questions for evaluating an unfamiliar collector., What invariant keeps it sound? What barriers enforce it, and at what tax? Where do its pauses hide? What demographic bet does it make (generational or not)? Which triangle corner did it sell, and can your workload spare that corner?

Pocket Glossary.
Mutator / collector, your program (mutating the object graph) / the runtime machinery reclaiming memory.
Roots, directly nameable references: stack slots, registers, globals, runtime internals.
Reachability, live means pointer path from a root; the computable, conservative proxy for "still usable."
Semantic leak, reachable but never used memory; the only kind of leak GC'd languages have.
Reference counting, per object incoming pointer counts; immediate and deterministic; structurally blind to cycles.
Weak reference, a non counting, non owning pointer; cycle breaker.
Mark sweep / mark compact / copying, trace then free list in place / trace then slide survivors together / copy survivors to a fresh semispace, garbage never touched.
Bump pointer allocation, allocate by advancing a pointer through contiguous free space; a payoff of compaction/copying.
Generational hypothesis, most objects die young; justifies nursery + old generation.
Scavenge / minor GC, copying collection of the nursery only. Major GC, old generation (or full heap) collection.
Promotion / tenuring, moving nursery survivors into the old generation; one way.
Remembered set / card table, write barrier maintained record of old to young (or cross region) pointers, joined to scavenge roots.
Write barrier, compiler inserted code on pointer stores; funds remembered sets and the tricolor invariant.
Tricolor invariant, during marking, no black (done) object may point to a white (unseen) object.
Dijkstra / Yuasa barriers, insertion (shade the new target) / deletion (shade the overwritten old target; snapshot at the beginning).
Parallel / incremental / concurrent, many collector threads during a pause / collector slices interleaved with the mutator / collector alongside the mutator.
Floating garbage, objects dying mid cycle but conservatively kept until the next; the rent on concurrency.
Safepoint, program points where threads can be paused with precisely known state.
Pacer / mutator assist, scheduling a concurrent cycle to finish before memory runs out / drafting allocating threads into marking when they outrun it.
Colored pointers / load barrier, ZGC: phase metadata in pointer bits; checks on reference loads that heal stale pointers, enabling concurrent relocation.
Shallow vs retained size, an object's own bytes vs everything it uniquely keeps alive (via the dominator tree). Sort leaks by retained.
Three snapshot technique, steady state snapshot, N suspect operations, snapshot, repeat, snapshot; survivors born in window one, still alive in three, counted in multiples of N, are the leak.
The triangle, latency, throughput, footprint: pick which corner to sell. There is no best collector.


Part 5. Why Garbage Collection.

Why Garbage Collection Exists.
Memory whose lifetime doesn't match any function call has to be freed sometime, and fifty years of manual free bugs proved that "sometime, by a human" is the most expensive answer in software.

Tier: 1/10 The Memory Problem Lesson handle:

Intuition.

Imagine a restaurant with two kinds of seating.

The first is the counter: stools bolted in a row. When a party arrives, they take the next empty stools; when they leave, they leave in reverse order of arrival, last party seated is first party out, because they're closest to the door. The host doesn't track anything. There's a single pointer, "next free stool", and seating or clearing a party is one gesture: move the pointer. This is the stack. It's absurdly fast precisely because it forbids almost everything: you can't linger after the party behind you leaves, and your visit can't outlast the seating that placed you.

The second is the dining room: free standing tables, any size, any duration. A party of two takes a small table for twenty minutes; a party of twelve camps at the long table all night; some tables are held for a regular who "might come back later." This is the heap. It's flexible precisely because nothing is implied: no order of arrival tells you when a table frees up. Someone has to notice that a party has actually left, not just stepped out to the parking lot, and bus the table.

Manual memory management is telling every waiter: "You personally must remember every table your parties used, and bus each one exactly once, at exactly the right moment, even the tables shared with another waiter's party, even after you've gone off shift and handed your parties to someone else." Bus too early and you're clearing plates from under a family still eating (use after free). Forget to bus and the dining room silently fills with abandoned dishes until no one can be seated (memory leak). Two waiters both bus the same table and the seating chart corrupts itself (double free).

A garbage collector is the restaurant hiring a dedicated busser whose only job is to walk the floor, figure out which tables no party can possibly return to, and clear them. The waiters stop tracking tables entirely. The busser is sometimes slow, occasionally makes everyone pause while it does a full sweep, but it never clears a table someone is still sitting at, and it never permanently forgets one.

That's the trade this whole guide is about: runtimes pay ongoing overhead and occasional pauses to make an entire class of catastrophic, human caused bugs structurally impossible.

What's actually happening.

Two allocation regimes, one real problem.

A running program stores data in a handful of places, CPU registers, static/global segments, thread stacks, and the heap, but the memory management story is dominated by the last two, because they represent two fundamentally different lifetime disciplines.

The stack: lifetime = scope. Each thread gets a contiguous region managed as a stack of frames. Calling a function pushes a frame holding its locals, arguments, and return address; returning pops it. Allocation is bumping a pointer; deallocation is moving it back. There is no bookkeeping because the discipline is enforced by the shape of computation itself: a local variable's lifetime is exactly the activation of its function. It cannot leak (the pop is unconditional), and freeing a thousand locals costs the same as freeing one. That is also why the stack is fast: no search for free space, no per object metadata, excellent cache locality.

The price of that speed is the constraint: stack data cannot outlive its frame. In C, return a pointer to a local variable and you've created a dangling pointer the instant the function returns, the bytes are still there, but the next call will overwrite them.

The heap: lifetime = whatever the program means. The heap exists for every object whose lifetime doesn't nest neatly inside a function call: the user session that lives across thousands of requests, the cache entry that lives until evicted, the closure that lives until an event listener is removed, the node in a graph that lives until the last edge to it is cut. Heap allocation (malloc in C, new in most managed languages) hands back a block that survives until something releases it.

And that is the whole problem in one sentence: on the heap, the end of an object's lifetime is a semantic fact about the program's meaning, not a syntactic fact about its structure. The compiler can see when a scope ends. Nothing can locally see when "this session is no longer needed", that depends on which data structures still refer to it and on what the program will do next, decisions distributed across every module that ever touched the pointer.

Caption: The stack cleans itself up by construction; heap objects outlive frames, so their death is a question someone has to answer, and no single function has enough information to answer it.

The three failure modes of manual memory management.

In a manual regime (classically C, and C++ before smart pointers), the programmer answers the lifetime question by hand: every malloc must be paired with exactly one free, executed neither too early nor never. Each way of getting that wrong is its own famous bug class.

1. Freeing too early, dangling pointers and use after free. You free a block while some other part of the program still holds a pointer to it. The allocator may hand those same bytes to the next malloc, so the stale pointer now aliases a live, unrelated object. Reads through it return garbage that often looks plausible; writes through it corrupt someone else's data structure. The crash, if you're lucky enough to get one, happens far away, in innocent code, long after the actual mistake. Worse than the debugging cost is the security cost: use after free is one of the workhorse primitives of memory corruption exploitation, because an attacker who can control what gets allocated into the freed slot can often turn the stale pointer into arbitrary code execution. Both Microsoft and Google's Chrome team have publicly reported, over multiple years, that memory safety bugs, with use after free prominent among them, account for the large majority of their serious security vulnerabilities.

2. Never freeing, memory leaks. You lose or forget the last pointer you were supposed to free through, or an error path returns early and skips the cleanup. Nothing crashes; nothing is corrupted. The process's memory footprint just grows. In a short lived CLI tool this can be harmless (the OS reclaims everything at process exit). In a server that runs for months, a slow leak is a time bomb: performance degrades as the working set outgrows caches and eventually RAM, then the process dies at peak load, or the kernel's out of memory killer executes it, usually at the worst possible moment. Leaks are insidious precisely because every individual test passes.

3. Freeing twice, double free. Two code paths each believe they own the block, and both call free. The allocator's internal bookkeeping (free lists, size metadata stored adjacent to blocks) gets corrupted, and, like use after free, corrupted allocator metadata has historically been an exploitation primitive, not just a crash.

There's a fourth, quieter cost that isn't a bug at all: ownership complexity as a design tax. In a manual regime, every API must document and every caller must respect an ownership protocol, who frees this buffer, the caller or the callee? Can I keep this pointer after the call returns? What happens on the error path? These contracts are invisible to the compiler (in classic C), enforced only by comments and discipline, and they compose badly: gluing two libraries with different ownership conventions is a bug farm. A large fraction of what makes C APIs hard is not the algorithms, it's the lifetime contracts.
Common misconception: "Garbage collected languages can't leak memory." Wrong, and this misconception causes real outages. GC eliminates dangling pointers, double frees, and forgotten frees, the crashes and corruption. It does not eliminate leaks, because a GC can only reclaim what the program can no longer reach. If you keep a reference you no longer need, an ever growing map used as a cache, a listener registered and never removed, a closure capturing a huge object, the collector correctly sees a live reference and correctly keeps the object forever. GC languages trade "I forgot to free" for "I forgot to stop referencing." Lesson 2 makes this precise, and Lesson 9 is about hunting exactly these leaks.

Why the failure modes are inevitable, not just careless.

It's tempting to think these bugs are the fault of sloppy programmers, fixable by discipline and code review. The historical record says otherwise: the best funded, most security conscious C and C++ codebases on earth, operating systems, browsers, TLS stacks, shipped these bugs continuously for decades. The reason is structural.

Deciding when a heap object can be freed requires global knowledge: is there any pointer, anywhere in the program's live data, that will still be used to reach this object? But free is called from local context: one function, seeing one pointer, deciding on behalf of the entire program. Manual memory management asks every local decision to be globally correct. That works when object graphs are trees with clear owners. It collapses when objects are shared, cached, indexed by multiple keys, referenced from callbacks, passed across threads, because then "the last user" is not a place in the code, it's an emergent runtime condition.

Programmers respond with conventions (ownership rules, "the creator frees," reference counting by hand), and conventions help, but they are exactly the kind of invariant humans are bad at maintaining across a million line codebase, a decade of changes, and a hundred contributors. Note also that modern answers to this problem come in more than one flavor: C++ RAII and smart pointers automate much of the pairing, and Rust's ownership and borrowing system moves the lifetime proof into the compiler, rejecting programs it can't prove safe. Those are real solutions with their own costs (design time constraints, borrow checker friction, refcount overhead), GC is not the only escape from manual management, it's the escape that requires zero lifetime annotations from the programmer.

The automation move: from "when I say free" to "when it's unreachable".

Garbage collection's core idea is a substitution. Since the truly correct condition, "this object will never be used again", depends on the program's future and is undecidable in general (it's equivalent to predicting arbitrary program behavior), the runtime substitutes a condition it can compute: "this object can no longer be reached by following pointers from the program's live starting points." An unreachable object is provably unusable, the program has no name for it, no pointer to it, no way to ever touch it again, so reclaiming it is always safe.

This substitution is conservative in one direction only: reachable but never used again objects (the GC language leak from the misconception box) are kept alive unnecessarily, but unreachable objects are never live. That one sided guarantee is what buys the safety: no GC'd object is ever freed while the program can still use it, which makes use after free and double free impossible for managed objects, by construction rather than by discipline.

Everything else in this guide is engineering on top of that substitution: how to compute reachability (Lesson 2), the two root strategies for doing it, counting references vs. tracing the graph (Lessons 3 4), how to do it fast (Lesson 5), and how to do it without stopping the world (Lessons 6 7).

Caption: Manual management makes correctness a per allocation, per code path human obligation; GC replaces the whole question with one machine checkable condition, unreachability, and pays for it in runtime cost.

What GC costs, the honest ledger.

Automating the lifetime decision is not free, and pretending otherwise is how people get blindsided in production. The costs, stated qualitatively (later lessons quantify what can be quantified):

Three of these deserve emphasis at Tier 1 because they recur through the whole guide:
Pauses. A collector needs a consistent view of the pointer graph while the program mutates it. The simplest way to get one is to stop all program threads, a stop the world pause. The history of GC engineering (Lessons 4 8) is substantially the history of shrinking, splitting, and hiding that pause.
Headroom. Tracing collectors get more efficient with more free space: the less often you must collect, the less total work per byte allocated. Run a GC'd heap at near capacity and collection frequency climbs until the program spends most of its time collecting. "Give the heap room to breathe" is tuning lever number one in Lesson 9.
Nondeterministic destruction. GC decides when memory is reclaimed; it makes no timeliness promise. Anything that holds a scarce non memory resource, file descriptors, sockets, database connections, GPU handles, must still be released explicitly (close, using, defer). Relying on finalizers for this is a classic production bug.

The reason nearly every mainstream application language of the last three decades, Java, C, JavaScript, Python, Go, Ruby, Kotlin, and (via automatic reference counting, a cousin we'll meet in Lesson 3) Swift, made this trade is that the costs are manageable and tunable, while manual management's failure modes are catastrophic and human. You can provision more RAM and tune pause targets; you cannot code review your way to a million line C codebase with zero lifetime bugs. History has run that experiment.

The workflow (copy this).

At this rung the skill to build is classifying lifetimes, looking at any piece of data in any language and knowing which regime it lives in and who is responsible for its death. Run this checklist against real code:
Pick a variable or object in code you know. Any language.
Ask: does its lifetime end with a scope? If the data is dead the moment the enclosing function/block exits, a loop counter, a temporary buffer used only inside this call, it is stack shaped, and any memory system handles it trivially. (Managed runtimes may still put it on the heap, but its lifetime is the easy kind. Some, like the JVM and Go, can prove short lived cases via escape analysis and stack allocate them, a preview that runtimes exploit lifetime shape aggressively.)
If it outlives its scope, name the event that ends its life. Not a place in code, an event: "the user logs out," "the cache evicts it," "the last request referencing it completes." If you can't name the event, you've found either a design smell or a future leak.
Ask: who observes that event? In a manual regime, this must be a specific line of code that calls free/delete, reachable on every path including errors, and you must argue nobody else still holds the pointer. In a GC regime, the answer is "the collector, indirectly": the event must cause the last references to be dropped, and then reclamation follows automatically.
Hunt the shared case. Find one object referenced from two or more places (a cache and a session; two callbacks; a map and a list). Write down what "the last user is done" means for it. In manual code this is where the ownership contract lives (and where the bugs live). In GC'd code this is the case the collector handles for free, and the case where forgetting one of the references creates a managed language leak.
For any object holding a non memory resource, verify explicit release. File, socket, connection: confirm there's a close/using/defer/with on every path, GC or no GC.

Do this a few times and the classification becomes reflex: scoped (trivial), owned with a clear death event (easy in any regime), shared with an emergent death condition (the case GC exists for).

Produce the artifact.

Artifact: a two part "lifetime audit + leak demonstration" you can show and explain.

Part 1, Lifetime audit table. Take a real codebase you work in (any language). Pick 8 10 heap lifetime objects, sessions, caches, handlers, buffers, listeners, pooled connections. Produce a markdown table with columns:

The deliverable standard: every row's "death event" is a real program event, not "eventually", and at least two rows are honest shared emergent cases where you can articulate why a single free call site could not be correct.

Part 2, A leak in a garbage collected language. In Node.js or Python (your call), write a 30 line program that leaks despite GC: a module level Map/dict used as a "cache" keyed by request ID, populated on every iteration of a loop simulating requests, never evicted. Log the process's memory usage every few thousand iterations ( in Node, tracemalloc or resource.getrusage in Python) and watch it climb monotonically. Then add the one line fix (eviction, or keying by something bounded) and show the curve flatten.

Attach a 3 sentence written explanation of why the GC could not save you, using the word "reachable" correctly. If your explanation is "the GC missed it," redo the exercise, the GC did its job perfectly; the program genuinely could still have used those entries, and that's the point. This artifact is the seed of Lesson 9's heap snapshot work, where you'll diagnose the same shape of leak without access to the source.

Pitfalls.
Believing GC means no leaks. The single most common Tier 1 misunderstanding, covered above, retention via forgotten references is the leak mechanism in managed languages, and it's rampant in production (caches without eviction, listeners never removed, closures capturing large scopes).
Believing GC means no memory bugs at the language boundary. FFI, native addons, off heap buffers, and manually managed resources inside a GC'd runtime reintroduce every classic bug. The GC's guarantees cover managed objects only.
Using finalizers/destructors for non memory resources. GC reclaims memory on its schedule. A file handle held until "whenever the collector gets around to it" is how you exhaust descriptor limits. Explicit release constructs exist in every managed language for exactly this reason.
Conflating "stack vs heap" with "value vs object" syntax. Where data physically lives is a runtime/compiler decision (escape analysis, inlining, boxing), not something you can always read off the source. What you can always reason about is lifetime shape, scoped vs not, and that's the durable skill.
Dismissing manual management as simply "worse." It's a different point on a real tradeoff surface: deterministic timing, minimal footprint, total control, at the price of human enforced global invariants. Kernels, allocators, real time systems, and Rust's compiler checked ownership all live productively on that side. The engineering claim of GC is narrower and stronger: for general application code, the catastrophic failure modes of the manual regime cost more than the runtime overhead of the automatic one.
Writing off pauses as a solved problem. Modern collectors have driven pauses down dramatically, but the cost didn't vanish, it moved (to throughput overhead, barriers, headroom). Lessons 6 8 are about exactly where it went.

Terms used.
Stack (call stack): Per thread memory region of function frames; allocation/deallocation by pointer bump, lifetime tied to function activation.
Frame (activation record): The stack region for one function call: locals, arguments, return address.
Heap: The region for dynamically allocated objects whose lifetimes are not tied to any scope.
Allocation: Obtaining a block of memory for an object (malloc, new).
Deallocation / freeing: Returning a block to the allocator for reuse.
Object lifetime: The span from an object's allocation to the last moment the program could legitimately use it.
Dangling pointer: A pointer to memory that has been freed (or whose frame has been popped).
Use after free: Dereferencing a dangling pointer to freed heap memory; a top tier security bug class.
Double free: Freeing the same block twice, corrupting allocator state.
Memory leak: Memory that will never be used again but is never reclaimed, via forgotten free (manual) or retained references (GC).
Ownership: The convention designating which code is responsible for freeing an object.
Garbage collection (GC): Automatic reclamation of heap objects the runtime determines the program can no longer reach.
Reachability: Whether an object can be found by following pointers from the program's live starting points (roots), the computable stand in for "still needed." Lesson 2's whole subject.
Stop the world pause: A period when all program threads are halted so the collector can work on a consistent heap.
Finalizer: A hook run when the GC reclaims an object; runs at an unpredictable time, hence unsuitable for releasing scarce resources.
Escape analysis: A compiler/runtime analysis proving an object doesn't outlive its scope, enabling stack allocation of nominally heap data.
RAII / smart pointers / ownership types: Non GC answers to the lifetime problem (C++/Rust) that automate or statically verify the free, rather than deferring it to a runtime collector.

Going deeper.
Richard Jones, Antony Hosking, Eliot Moss, The Garbage Collection Handbook: The Art of Automatic Memory Management. The canonical reference for this entire guide; Chapter 1 covers exactly this lesson's ground, why explicit deallocation fails and what automatic management promises.
Richard Jones & Rafael Lins, Garbage Collection: Algorithms for Automatic Dynamic Memory Management (1996). The Handbook's predecessor; its opening chapters are a compact statement of the memory problem.
John McCarthy, "Recursive Functions of Symbolic Expressions and Their Computation by Machine, Part I" (CACM, 1960). The Lisp paper in which garbage collection first appears, reclamation of unreachable cons cells was in the design from the very beginning.
The V8 blog's "Trash Talk" post (v8.dev) opens with a clear practitioner statement of the problem before diving into Orinoco, good validation of this lesson from a production runtime perspective, and required reading by Lesson 8.
Microsoft Security Response Center and Google Chrome security team publications on memory safety vulnerability proportions, the primary sources behind "memory safety bugs dominate serious vulnerabilities in large C/C++ codebases," worth reading first hand.
The Rust Book, ch. 4 ("Understanding Ownership"), the clearest short exposition of the static alternative: what it takes to solve the lifetime problem at compile time instead of run time.

Check yourself.
Why can the stack manage its memory with zero bookkeeping, and exactly what constraint does that impose on the data it holds?
Name the three classic failure modes of manual heap management and, for each, the symptom it produces in a long running server.
"Deciding when to free requires global knowledge, but free is called from local context." Unpack this, why does object sharing specifically break manual ownership conventions?
A GC never frees a live object, yet GC'd programs leak in production all the time. Reconcile these two facts precisely, using the word "reachable."
Your Java service holds open file handles until the OS descriptor limit trips, even though "the GC is running fine." What's the misunderstanding, and what's the fix?

Answers
Stack lifetime is enforced by the shape of computation: locals live exactly as long as their function's activation, so deallocation is an unconditional pointer move at return, no per object tracking needed. The constraint: nothing on the stack may outlive its frame, so any data that must survive the call (or be shared beyond it) is forced onto the heap.
Use after free (freed too early): reads of garbage and writes that corrupt unrelated live objects, plus a premier security exploitation primitive. Leak (never freed): no crash, but monotonic footprint growth ending in degraded performance and an OOM kill, typically at peak load. Double free: allocator metadata corruption, crashes and, historically, exploitability.
Whether a block is safe to free depends on whether any live pointer anywhere still leads to it, a whole program fact. A single call site sees only its own pointer. Ownership conventions ("creator frees") work while the object graph is a tree with one clear owner; sharing (caches, multiple indexes, callbacks, cross thread handoff) makes "the last user is finished" an emergent runtime condition rather than a location in code, so no fixed call site can be correct on all executions.
The GC's guarantee is one sided: unreachable becomes reclaimed (eventually), and reachable becomes never reclaimed. Leaks in managed languages are reachable garbage, objects the program will never use again but still references (unbounded caches, unremoved listeners, capturing closures). The collector is behaving correctly; the program's reference structure is lying about what it still needs.
The misunderstanding is expecting GC to manage non memory resources: GC reclaims memory on its own schedule and promises nothing about timeliness, so finalizer based release of descriptors is unreliable by design. The fix is deterministic, explicit release on every path, try with resources in Java (or the equivalent using/defer/with elsewhere), treating the file handle's lifetime as the programmer's job even in a managed language.

TL;DR.
The stack self manages because lifetime = scope; it's fast precisely because it's restrictive. Anything that must outlive its function call goes to the heap.
Heap lifetime is a semantic fact, "when is this no longer needed?", distributed across the whole program; no local call site can, in general, answer it correctly.
Manual management's three failure modes: use after free (corruption + a dominant security bug class), leaks (slow motion OOM), double free (allocator corruption). Decades of elite C/C++ codebases prove these are structural, not just careless.
GC's core move: replace the undecidable "will never be used again" with the computable "can no longer be reached." Unreachable becomes provably unusable becomes always safe to reclaim.
That one sided guarantee makes use after free and double free impossible for managed objects, but not leaks: reachable but unwanted objects (caches, listeners, closures) are the managed world's leak mechanism.
The costs are real and recurring themes of this guide: pauses, throughput overhead, heap headroom, nondeterministic destruction (so files/sockets still need explicit close).
GC isn't the only answer, C++ RAII and Rust ownership solve lifetime statically, but it's the one requiring zero lifetime annotations, which is why most application languages chose it.
Durable Tier 1 skill: classify any object as scoped, clearly owned, or shared with emergent death, the third category is why garbage collection exists.


Part 6. Reachability And Roots.

Reachability and Roots.
Garbage is not "memory you're done with", it's memory the program can no longer name, and the GC discovers this by walking the object graph outward from a fixed set of roots.

Tier: 2/10 Reachability Lesson handle:

Intuition.

Imagine a city at night where every building's lights are controlled by one rule: a building stays lit only if you can walk to it from a police station by following lit streets. The police stations are always lit, they're powered directly, no questions asked. Every other building is lit only because some lit building has a street running to it.

Now cut one street. Maybe nothing happens, the building on the other end had three other streets feeding it. But cut the last street into a neighborhood, and the whole neighborhood goes dark at once: not just the building at the end of the cut street, but everything that was only reachable through it. Nobody visits each dark building to decide it's abandoned. Darkness is simply the absence of a path from a station.

This is exactly how a tracing garbage collector defines garbage. The police stations are GC roots, a small, fixed set of locations the runtime always treats as live. The streets are references (pointers). The lit buildings are live objects. And garbage is never detected directly: the collector finds everything reachable from the roots, and whatever it didn't find is garbage by definition. Dead objects are never visited, never inspected, never asked. They're just the darkness left over.

One more feature of the analogy matters, and it's the one that trips people up for years afterward: a building stays lit even if nobody has entered it since 2019. Reachability is about whether a path exists, not whether anyone will ever use it. A single forgotten street from city hall to an abandoned warehouse district keeps the whole district lit forever. That forgotten street is what a "memory leak" looks like in a garbage collected language, and it's why GC languages leak memory all the time, just in a different way than C does.

What's actually happening.

Lesson 1 established the problem: heap objects have lifetimes that don't follow the call stack, and asking programmers to free them manually produces use after free, double free, and leaks. The runtime's promise is: you allocate, we free. But to free anything safely, the runtime needs a decision procedure, a way to look at an arbitrary object and answer "can this ever be used again?"

The ideal is undecidable, so we approximate.

The property we actually want is liveness: will the program touch this object at any point in its future execution? That's the true criterion, an object the program will never touch again is wasted memory, full stop.

But future behavior of a program is exactly the kind of thing computation can't decide in general (it's Rice's theorem / halting problem territory: "will this pointer ever be dereferenced again?" depends on all future control flow, including branches on input the program hasn't read yet). No runtime can compute true liveness.

So every garbage collector substitutes a computable, conservative approximation: reachability.
An object is reachable if there exists a path of references to it starting from a GC root. An object is garbage if and only if it is unreachable.

The key logical relationship:
Unreachable ⟹ dead. If no chain of pointers leads to an object, the program physically cannot get its address back. (In a memory safe language you can't conjure a pointer from an integer, so an address you can't reach is an address you can never present to the hardware again.) Reclaiming unreachable objects is therefore always safe. This direction is airtight.
Reachable ⟹ live? No. Plenty of reachable objects will never be touched again, a cache entry nobody will ever look up, a listener registered on an object whose UI was torn down. The collector must keep them anyway, because it can't prove they won't be used.

So reachability over approximates liveness. It errs exclusively on the side of keeping too much, never on the side of freeing too early. That asymmetry is the whole safety contract of GC: no false frees, but possible false keeps. The false frees were the catastrophic bugs of manual memory management (use after free becomes corruption, exploits); the false keeps are merely bloat, and when the false keeps grow without bound, we call that a leak. Same word as in C, completely different mechanism: a C leak is memory with no pointer to it that was never freed; a GC language leak is memory with a surviving unwanted pointer to it that therefore can't be freed.
Common misconception: "The garbage collector frees objects when I'm done with them." It does not, and cannot, "done with" lives in your head, not in the heap. The collector frees objects when nothing can reference them anymore. If any reachable structure still holds a pointer to an object, a global cache, a static list, an event listener registry, a closed over variable, that object is immortal until the pointer goes away, no matter how finished with it you are. Every real world leak you'll debug in lesson 9 is a gap between "done with" and "unreachable."

The object graph.

Formalize the city: the heap is a directed graph. Each object is a node. Each reference field inside an object is a directed edge to the object it points at. An array of references contributes one edge per non null slot. A closure contributes edges to every variable it captured. This graph is not a tree, it has sharing (two objects pointing at the same third object), it has cycles (a doubly linked list, a parent and child pair, an object whose field points back at itself through three hops).

Reachability is then plain graph theory: the live set is the set of nodes reachable from the root set, i.e., the union of everything you can hit with a graph traversal (depth first or breadth first, correctness doesn't care) starting from the roots. Compute the transitive closure of the root set under the points to relation; that's the live set. Complement it against the set of all allocated objects; that's the garbage.

Two properties of this definition are worth staring at:
Reachability is a property of the whole graph, not of an object. You can't look at an object in isolation and know if it's garbage. The same object is live or dead depending on edges that may be arbitrarily far away. This is precisely why reference counting (lesson 3), which does try to make the decision locally, per object, has a blind spot, and why tracing collectors must walk the graph globally.
Cycles are handled for free. A cluster of objects that all point at each other but that nothing on the outside points at is simply an unreachable island. The traversal never enters it, so it's garbage. No special cycle detection machinery needed. Hold that thought for lesson 3, where reference counting will need exactly such machinery.

The traversal from the three roots lights up the left island; the right island, including its internal cycle, is garbage purely because no root originating path enters it.

Notice in the diagram that Logger is reachable two ways (via the static root and via User). Sharing is fine; the traversal just doesn't revisit nodes it has seen. And notice that cycle: internally well connected, globally orphaned, dead.

What the roots actually are.

Everything hinges on the root set, so what's in it? Roots are the locations the running program can use directly, without dereferencing any heap pointer first, to get its hands on an object address. Concretely, across mainstream runtimes the root set is drawn from:
The stacks of every thread: local variables and temporaries in every activation frame, plus values currently sitting in CPU registers (a hot local may live only in a register, the collector must see it there or it will free a live object). One stack per thread, every frame of each.
Globals and statics: global variables, static fields of loaded classes/modules, module level bindings. In the JVM this includes static fields of every loaded class; in V8 embedding terms it includes the global object graph's anchor points; in Go, package level variables.
Runtime internal references: interned strings and other VM held tables, references held by the runtime on behalf of native code, JNI global references in the JVM, /persistent handles in V8 embedders like Node.js addons, and objects the runtime is temporarily obligated to keep (e.g., objects mid synchronization, pending finalizer queues).

What all of these share: they are not heap objects. They're the program's fingers, the fixed, enumerable set of places where computation touches the heap from outside it. Everything else in the live set is reachable through them.

Two engineering wrinkles about roots that matter later in the ladder:

Precise vs. conservative stack scanning. To enumerate stack roots, the collector must know which stack slots and registers hold pointers versus which hold integers that merely look like addresses. A precise (exact) collector knows, because the compiler emits stack maps describing pointer locations at designated points; the JVM, V8, and Go all do precise scanning. A conservative collector doesn't know, so it treats anything that could be a pointer as if it were one, safe (it only over retains), but it can pin garbage alive because some integer happened to equal a heap address, and it can never move an object that an ambiguous "pointer" refers to. The classic Boehm, Demers, Weiser collector for C/C++ works this way, of necessity: C gives the collector no type information. File this away, precision is what buys runtimes the right to move objects, which lessons 4 and 5 depend on.

Safepoints. The stack's contents change every instruction, so "enumerate the stack" only makes sense if the mutator (the running program, GC literature's name for your code, the thing that mutates the graph while the collector tries to read it) is paused at a point where the runtime has an accurate map. Runtimes pause threads at safepoints, designated program points with known stack layouts, before scanning roots. That's a big part of why even "concurrent" collectors (lesson 7) still have brief stop the world moments: root scanning wants a frozen, well described stack.

Liveness is what you can still name.

Here's the framing that makes the semantics stick: an object is live exactly as long as the program can still name it, through any chain of names. A local variable is a name. is a name, four edges long. If every naming path from every root to an object is severed, the object is anonymous, and anonymous memory is by definition unusable: in a memory safe language, there is no operation that recovers a reference you no longer hold.

This reframing dissolves several confusions at once:
Setting doesn't "delete" the object x pointed to. It severs one naming path. The object dies only if that was the last one.
A variable that's syntactically in scope may or may not keep its object alive. Scope is a source language notion; roots are a runtime notion. Modern compilers and JITs may drop a reference from the stack map the moment it's provably never read again, so an object can be collected while its variable is technically still in scope. (This has real observable consequences: it's why Java has Reference.reachabilityFence and why finalizer timing bugs happen. The reverse also occurs: closures or debuggers can pin things longer than scope suggests.) Don't reason "it's in scope, so it's alive", reason "is there a path?"
Deleting the middle of a chain kills everything downstream that had no other path. Drop the head of a million node linked list and one severed edge makes a million objects unreachable simultaneously. Death is bulk and instantaneous in the graph, even if the reclamation happens later, whenever the collector next runs. (Unreachability is when an object dies; collection is when the body is removed. Tracing GCs never promise promptness, only eventual safety.)

The only question that matters is whether a root anchored path exists; references from other dead objects count for nothing.

The root of all leaks (literally).

Since garbage = unreachable, every leak in a GC'd language has the same anatomy: an unintended path from a root. The classic offenders, which you'll hunt with heap snapshots in lesson 9, are all just long lived edges:
A global or static cache/map that only ever grows, every value it holds is rooted through the static field, forever.
An event listener or observer registry: the emitter (long lived) holds references to listeners (meant to be short lived); each listener closure captures its whole surrounding context. The path keeps entire subgraphs alive after the thing they served is gone.
A closure capturing more than intended, one small callback pinning a large parsed document because it referenced one field of it.
Collections you add to but never remove from, an "active sessions" list nobody prunes.

The fix, always, is to cut the edge: remove the listener, evict the cache entry, null the field, or make the edge non rooting with a weak reference, a reference the collector deliberately ignores during the reachability traversal. Weak refs let you point at an object without voting for its survival (caches, canonical maps); if only weak paths remain, the object is collected and the weak refs are cleared. They get proper treatment in lesson 3, but they're defined by this lesson's traversal: strong edges are followed, weak edges are not.

Where this rung sits in the ladder.

Reachability via roots is the semantic contract; everything above this rung is implementation strategy for computing or approximating it cheaply:

One definition, seven lessons of engineering to evaluate it fast.

The workflow (copy this).

When you need to answer "why is this object still in memory?" or "is it safe for this to be collected?", in a code review, a leak hunt, or an interview, run this procedure:
Fix the moment. Reachability is evaluated at an instant. Pick the program point you're asking about ("after the handler returns", "after close is called").
Enumerate the roots that could plausibly reach it. Don't boil the ocean, shortlist: (a) locals/params on any live stack frame in any thread, (b) globals, statics, and module level singletons, (c) runtime/native handles (JNI globals, Node addon persistents, interned data). Ask: which of these categories could hold a path to my object?
Trace paths, root becomes object, edge by edge. For each candidate root, follow fields/elements/captures toward the object. Write paths down explicitly. If you can write one complete path, the object is live. Period.
Classify each path found: intended or accidental? Intended becomes object is supposed to be alive; not a leak, move on. Accidental becomes you've found the leak, and the path is the diagnosis.
Cut or weaken. For accidental paths, choose per edge: remove it (deregister, evict, pop, null the field) or demote it to weak (cache/registry cases where you want the pointer without the vote).
Re verify by re tracing. After the fix, attempt step 3 again. If you can no longer construct any root anchored path, the object is garbage at that program point, the collector will reclaim it (on its own schedule). If you can still write a path, you're not done, however "deleted" the object feels.

This is exactly the manual version of what a heap snapshot tool's "retainers" / "path to GC root" view automates (lesson 9). Learning to run it by hand is what makes those tools legible.

Produce the artifact.

Build a reachability tracer that finds garbage without ever looking at garbage. 60, 100 lines in any language; JavaScript/Python sketch below. You'll model a heap, implement the traversal, and produce a before/after liveness report demonstrating the three phenomena that matter: shared survival, downstream bulk death, and dead cycles.
Model the heap. Objects are nodes with an id and a list of outgoing references. Store all objects in one map (allObjects), this represents "everything ever allocated." Keep a separate array roots of ids (pretend these are two stack slots and one static field).
Build a graph of at least 12 objects containing, deliberately: (a) one object reachable via two different paths from different roots, (b) a chain of 4+ objects hanging off a single root reference, (c) a cycle of 2, 3 objects reachable from a root, and (d) a second cycle reachable from nothing.
Implement as an explicit worklist traversal, no recursion, because real collectors don't recurse into million node heaps,
pop an id; if already in live, skip (this is what makes cycles terminate!); else add it and push all its refs
return live when the worklist empties
Implement and print a report: each object's id, LIVE/GARBAGE, and for live objects one root anchored path (track a parent pointer during traversal to reconstruct it, congratulations, you've built a primitive retaining path view).
Run three experiments, printing the report after each:
Baseline: confirm the rootless cycle is garbage on the first run even though its members point at each other.
Bulk death: remove the single root edge to the head of the chain. Confirm the entire chain flips to GARBAGE in one edit, one severed edge, N deaths.
Shared survival: remove one of the two paths to the doubly reachable object. Confirm it stays LIVE; remove the second, confirm it dies.
Acceptance criteria: the traversal terminates on cyclic graphs; garbage is computed only by set complement (your code never "inspects" a dead object to decide it's dead); the printed retaining paths all start at a root; the three experiments show the expected flips.

Keep this program. In lesson 4 you'll extend the same traversal into mark sweep by adding mark bits and a sweep phase; in lesson 6 the same worklist becomes the gray set of tricolor marking. You are literally building your collector one rung at a time.

Pitfalls.
Reasoning "it's dead because I'm done with it." The collector doesn't model your intent. Until every strong path from a root is gone, the object is live. This single confusion underlies nearly every "why is my GC'd app leaking" ticket.
Reasoning "it's alive because it's in scope" (or dead because it isn't). Scope is source level; roots are runtime level. JITs can drop references before scope ends; closures and captured frames can extend them long after. Trace paths, not braces.
Forgetting that edges from dead objects don't count. Newcomers see a garbage object pointed at by five other objects and assume it's retained. If the five pointers are themselves unreachable, they're votes from the dead. Only root anchored paths confer life.
Assuming cycles need special handling in tracing GC. They don't, an unreachable cycle is just an island the traversal never enters. Cycles are a reference counting problem (lesson 3). Mixing up which strategy has the cycle blind spot is a classic interview stumble.
Conflating unreachability with reclamation. An object becomes garbage the instant its last path is cut; memory comes back whenever the collector next runs and gets to it. Watching process RSS to confirm "the object was freed" right after nulling a field will mislead you.
Forgetting root categories when leak hunting. People check globals and forget: other threads' stacks, static fields of classes they didn't write, native/JNI handles, and runtime held tables. A leak retained via a native addon's persistent handle is invisible if you only think about your own code's variables.
Treating weak references as a leak cure all. Weak refs fix a specific shape (you want the pointer without the retention vote, caches, registries). Slapping weakness on genuinely needed references trades a leak for objects vanishing under you.

Terms used.
Liveness (true liveness), whether the program will actually use an object in the future; undecidable in general.
Reachability, existence of a path of strong references from some GC root to the object; the computable over approximation of liveness that defines garbage.
GC root, a location outside the heap the runtime always treats as live: thread stacks and registers, globals/statics, runtime and native handles.
Root set, the complete collection of GC roots at a given moment; the starting frontier of the traversal.
Object graph, the directed graph whose nodes are heap objects and whose edges are references between them.
Transitive closure, everything reachable from a starting set by following edges any number of hops; the live set is the transitive closure of the roots.
Mutator, GC literature name for the running program itself, which mutates the object graph while the collector works.
Safepoint, a program point where threads can be paused with exactly known stack layouts, enabling accurate root enumeration.
Precise (exact) collection, the runtime knows exactly which slots/registers are pointers (via compiler emitted stack maps).
Conservative collection, the collector treats anything pointer shaped as a pointer; safe but over retains and can't move ambiguously referenced objects (e.g., Boehm GC for C/C++).
Strong reference, a normal reference; followed by the traversal, confers liveness.
Weak reference, a reference the traversal deliberately does not follow; points without retaining (detailed in lesson 3).
Retaining path, a concrete root to object chain of references; what heap snapshot tools show you and what step 3 of the workflow constructs by hand.
Worklist, the explicit to visit set driving a non recursive graph traversal; ancestor of the tricolor gray set.

Going deeper.
Jones, Hosking & Moss, The Garbage Collection Handbook: The Art of Automatic Memory Management, Chapter 1 gives the liveness vs reachability framing and the mutator/collector vocabulary; the roots discussion and the treatment of conservative vs. precise collection run throughout. This is the field's canonical reference and the spine of this whole guide.
Wilson, "Uniprocessor Garbage Collection Techniques" (1992 survey, IWMM), the classic freely available survey; its opening sections on the reachability abstraction and root sets are still one of the clearest treatments ever written.
V8 blog, "Trash talk: the Orinoco garbage collector", see the opening sections where V8 defines its live set via reachability from roots before diving into the collector machinery; good for connecting this lesson's abstraction to a production engine you'll revisit in lesson 8.
Boehm, Demers, Weiser collector documentation (Hans Boehm's pages), the primary source on conservative collection and what happens when a collector can't precisely identify roots and pointers.
Chrome DevTools documentation on memory / heap snapshots, the "Retainers" pane is this lesson's workflow productized; skimming it now plants the seed for lesson 9.

Check yourself.
True liveness is the property we actually want. Why do collectors settle for reachability instead, and in which direction does the approximation err?
Name at least four distinct categories of GC roots, and state the property that qualifies something as a root at all.
A cluster of ten objects all hold references to each other, and nothing else references any of them. Live or garbage under tracing collection, and why does the traversal handle this with no special logic?
Your app "deletes" a document by calling and dropping its variable, yet heap usage never falls. Using this lesson's vocabulary, what are the two or three most likely explanations, and what's the general fix shape?
Why can a precise collector move objects around the heap while a conservative one generally cannot?

Answers
True liveness ("will this object be used again?") depends on the program's future behavior and is undecidable in general. Reachability is a computable stand in that errs only toward keeping too much: every unreachable object is provably unusable (no path = no way to recover the address), so freeing it is always safe, while some reachable objects will never actually be used and are retained anyway. No false frees; possible false keeps, the false keeps are what we call leaks in GC'd languages.
Categories: (a) local variables and temporaries on every thread's stack, including values in CPU registers; (b) global variables; (c) static fields of loaded classes/modules; (d) runtime internal and native handles, JNI global references, V8 persistent/Global handles, interned string tables, and similar VM held references. The qualifying property: a root is a location outside the heap through which the program can touch an object directly, without first dereferencing any heap pointer.
Garbage. Reachability requires a path from a root; references among the ten objects are edges inside an island no root anchored path enters. The traversal starts at roots and simply never visits the cluster, dead objects are identified by omission, so no cycle specific logic is needed. (Cycles are only a problem for reference counting, which decides liveness locally per object.)
Something still holds a strong root anchored path to the document: typical suspects are a global/static cache or registry entry, an event listener whose closure captured the document (path: root becomes emitter becomes listener becomes captured doc), or a collection it was added to and never removed from. Also possible: it is unreachable and the collector just hasn't run yet, unreachability isn't reclamation. Fix shape: find the retaining path (heap snapshot / manual trace), then cut the accidental edge (deregister, evict, remove) or demote it to a weak reference.
Moving an object requires updating every reference to it to the new address. A precise collector knows exactly which slots and registers are pointers (via stack maps), so it can rewrite them all safely. A conservative collector only knows which values look like pointers; if it "updated" an integer that coincidentally resembled an address, it would corrupt program data, so ambiguously referenced objects must stay pinned where they are.

TL;DR.
True liveness ("will it be used?") is undecidable; every GC substitutes reachability: garbage = not reachable from the roots.
The approximation is one sided: unreachable ⟹ safely freeable, always; reachable ⟹ kept, even if never used again. No false frees, possible false keeps.
Roots are the non heap places the program touches objects from: thread stacks + registers, globals, statics, and runtime/native handles (JNI globals, V8 persistents, interned tables).
The heap is a directed object graph; the live set is the transitive closure of the roots; garbage is found by complement, never by inspecting dead objects.
Reachability is a global graph property, you can't judge one object in isolation. Cycles need no special handling in tracing GC: an unreachable cycle is just an unvisited island.
Liveness = what you can still name. cuts one path, not the object; scope ≠ rootedness; one severed edge can kill a million downstream objects at once.
Unreachability is when an object dies; reclamation happens later, whenever the collector runs.
Every GC language leak is an unintended root anchored path, caches, listener registries, over capturing closures. Diagnosis = the retaining path; fix = cut the edge or make it weak.
Precise collectors know which words are pointers (can move objects); conservative ones guess (safe, but over retain and can't move).
Everything above this rung, refcounting, mark sweep, generational, tricolor, is just engineering to compute this one definition faster.


Part 7. Reference Counting And Cycles.

Reference Counting and the Cycle Problem.
Refcounting reclaims memory the instant the last pointer drops, but two objects pointing at each other can keep themselves alive forever, and the fixes (cycle detectors, weak references) define half the runtimes you use.

Tier: 3/10 Reference Counting Lesson handle:

Intuition.

Picture a shared conference room with a sign in clipboard on the door. Every person who wants the room writes their name on the clipboard when they enter and crosses it off when they leave. The rule for the janitor is beautifully simple: the moment the clipboard hits zero names, clean the room and lock it. No scheduled sweeps of the whole building, no "is anyone still using this?" investigations. The room's own paperwork tells you, instantly and locally, when it's dead.

That's reference counting. Every object carries a small integer, its reference count, tracking how many pointers currently refer to it. Store a pointer to the object somewhere: increment. Overwrite or discard a pointer: decrement. Count reaches zero: free it, right now, on the spot.

Now the failure mode. Two conference rooms, A and B. Room A's clipboard has one name on it: "Room B." Room B's clipboard has one name on it: "Room A." Every actual human left the building hours ago. Neither clipboard is at zero, so the janitor never touches either room, yet no person alive can ever get into either one, because you'd need to already be inside the pair to reach them. The rooms are keeping each other checked out.

That's a reference cycle, and it is the structural blind spot of reference counting. The count answers "how many pointers point at me?" when the question that defines garbage, as Lesson 2 established, is "can a root still reach me?" Those are different questions, and cycles are exactly the case where the answers diverge.

What's actually happening.

Reference counting is one of the two root strategies for automatic memory management (the other family, tracing, is Lesson 4's territory). It was described by George Collins in 1960, the same era McCarthy described tracing for Lisp, and the two families have been trading blows ever since. Today refcounting is the backbone of CPython, Swift and Objective C (as ARC), C++'s shared ptr, Rust's Rc/Arc, PHP, and COM on Windows.

The core mechanism.

Every managed object gets a header field: the reference count. The runtime maintains one invariant:
The count equals the number of live pointers that refer to this object.

Two operations maintain it:
Increment (retain): whenever a new reference to the object is created, assigned to a variable, stored in a field, appended to a list, passed somewhere that keeps it.
Decrement (release): whenever a reference is destroyed, a variable is overwritten or goes out of scope, a field is reassigned, a container drops the entry.

When a decrement takes the count to zero, the object is freed immediately. And here's the elegant part: freeing an object means all its outgoing pointers die too, so the runtime decrements the counts of everything the object referred to. Any of those that hit zero are freed in turn. One release can cascade through an entire data structure, a linked list of a million nodes dies domino style when its head's count hits zero.

In CPython this is literal and visible. Every PyObject begins with an ob refcnt field; the C macros Py INCREF and Py DECREF bump it; you can watch counts from Python with (which reads one higher than you'd expect, because the argument you passed is itself a temporary reference).

The takeaway: one dropped reference triggers an immediate, local, potentially cascading chain of frees, no global pause, no waiting for a collector to run.

What refcounting buys you.

Immediacy. Memory is reclaimed at the exact moment it becomes garbage, not at some future collection. Peak memory footprint tracks live data closely. This is why refcounted runtimes historically thrived on memory constrained devices, it's a large part of why Apple bet iOS on ARC rather than a tracing GC.

Deterministic destruction. Because the free happens at a known program point, destructors/finalizers run promptly and predictably. In CPython, a file object's del closes the file when the last reference dies; in Swift, deinit fires the instant the last strong reference goes away. Tracing GCs can make no such promise, finalizers run "eventually, maybe," which is why every tracing GC language pushes you toward explicit resource management (, using, defer) instead.

No global pauses from the count mechanism itself. The work is smeared across execution as tiny increments and decrements. There's no stop the world mark phase inherent to the scheme. (Watch the caveat below, cascades and cycle detectors both reintroduce pauses through the back door.)

Simplicity of interop. A refcount is just a protocol: "call retain when you keep it, release when you're done." Foreign code, C extensions, plugins, other languages, can participate by following the protocol, with no need to expose stack roots to a tracer. This is a big reason CPython's C extension ecosystem grew the way it did.

What refcounting costs you.

Mutator overhead on every pointer write, and many reads. Each assignment of a pointer is now two counter updates (increment the new target, decrement the old). Even passing an object around can require count traffic. Tracing collectors do zero work on pointer assignment (until write barriers enter the picture in Lesson 6, and even those are cheaper than a count update pair). This throughput tax is the classic argument against refcounting.

The counts trash caches and fight threads. Incrementing a count writes to the object's header, so even read mostly workloads dirty cache lines. In a multithreaded runtime the updates must be atomic or otherwise synchronized, and atomic read modify write on shared hot objects is expensive contention. This is precisely the wall CPython's Global Interpreter Lock papers over: with the GIL serializing bytecode execution, plain non atomic increments are safe. Remove the GIL and every refcount becomes a synchronization point, which is why the free threaded CPython work (PEP 703) had to redesign the counting scheme itself (techniques in that family include biased and deferred counting; the details are evolving, so treat specifics as moving targets). Related trivia with real consequences: refcount updates ruin copy on write memory sharing after fork, because merely looking at objects writes to their pages, CPython 3.12's immortal objects (PEP 683, fixed refcounts for None, True, small ints, etc.) exist substantially to stop those pages from being dirtied.

Cascades make "no pauses" a lie at the tail. Drop the last reference to the root of a huge structure and the thread that did it pays for freeing the whole thing, right then. Deterministic, yes; bounded, no.

Space. Every object carries a count field. For a heap of tiny objects this is real overhead.

And the big one: cycles.

The cycle problem, precisely.

Recall Lesson 2's definition: an object is garbage iff it is unreachable from the roots. Reference counting doesn't compute reachability, it computes in degree, the number of incoming pointers. In degree zero implies unreachable (nothing points at you and you're not a root), so refcounting never frees a live object. But unreachable does not imply in degree zero: a group of objects can point at each other, holding every count in the group above zero, while no path from any root reaches the group at all.

Minimal reproduction, in Python terms:

The takeaway: the counts inside the island are nonzero because the island's members vote for each other, reachability from roots is what actually matters, and no count update will ever discover it.

Cycles are not exotic. They arise constantly from ordinary designs:
Parent and child: a tree node holds its children and each child holds a parent back pointer. Every parent child pair is a 2 cycle.
Delegates and callbacks: a view controller owns a view; the view holds a delegate reference back to the controller. The classic iOS leak.
Closures capturing self: an object stores a closure (as a handler/callback) and the closure's captured environment references the object. Swift's retain cycle folklore is mostly this one shape.
Observer lists: a subject holds its observers; observers hold the subject to unsubscribe later.
Caches: an object holds a cache that maps keys back to (related) objects that reference the holder.
Doubly linked anything.
Common misconception: "Cycles are a rare corner case, I'd notice if I created one." Backwards. Back pointers, delegates, and self capturing closures are default idioms in ordinary object oriented and event driven code. In a pure refcounting system the safe assumption is that your object graph is full of cycles unless you designed it not to be. The question is never "did I create a cycle?" but "which mechanism is responsible for the cycles I inevitably created?"

Fix number 1: a backup cycle collector (the CPython answer).

One response: keep refcounting as the primary, immediate mechanism, and bolt on a secondary collector whose only job is finding dead cycles. This is CPython's design, ob refcnt does the everyday work, and the gc module's cyclic garbage collector periodically hunts for unreachable islands.

CPython's detector exploits a clever piece of arithmetic rather than doing a full trace from roots. Sketch of the idea:
Track only container objects (lists, dicts, instances, tuples, things that can hold references; ints and strings can't participate in cycles and are exempt).
For the tracked objects, compute how many of each object's incoming references come from other tracked objects in the candidate set. Subtract those internal references from each refcount.
Any object whose adjusted count is still above zero is referenced from outside the set, from a root, or from an untracked object. It's alive.
Everything reachable from those externally referenced survivors is alive too. Whatever remains is a set of objects kept alive only by each other: dead cycles. Tear them down.

CPython runs this in three generations (a preview of Lesson 5's theme, applied to a cycle detector): new containers go in generation 0, survivors migrate to older generations, and younger generations are scanned far more often. Collection triggers when allocation/deallocation counts cross thresholds ( shows them, 700 net allocations for gen 0 by default in CPython 3.x, though treat exact numbers as implementation detail). The detector is a pause, the arithmetic above stops Python execution while it runs, which is why latency sensitive Python services sometimes and either tune thresholds or run at chosen moments. Instagram's engineering team famously published about disabling the cyclic GC entirely in their CPython fleet (chasing copy on write sharing, among other things), an existence proof that the detector is a bolt on you can remove if you're disciplined about cycles.

So CPython's real answer to "refcounting or tracing?" is both: refcounts do the immediate, deterministic 95%, and a tracing flavored detector mops up the cycles.

Fix number 2: weak references (the Swift/ARC answer, and everyone's tool).

The other response: don't detect cycles after the fact, prevent them from forming, by making one edge of every would be cycle a reference that doesn't count.

A weak reference points at an object without incrementing its count. It therefore cannot keep the object alive. The defining behavior: when the object dies, the weak reference doesn't dangle, the runtime nils it out (Swift weak, Python weakref.ref returning None when dereferenced after death) so you can safely observe "it's gone."

Swift/Objective C ARC (Automatic Reference Counting, the compiler inserts retain/release calls at compile time; there is no runtime cycle detector at all) makes this the entire cycle strategy, and gives you two flavors:
weak: optional, auto nils when the target dies. Use when the reference can legitimately outlive the target, delegates, back pointers whose target may go away first.
unowned: non optional, not nilled, dereferencing after the target dies is a runtime trap (a deliberate crash, not undefined behavior). Use only when the referrer provably never outlives the target. It's the "I promise" version: cheaper and more convenient, and it converts a lifetime mistake into a crash instead of a leak.

The design rule that resolves almost every case: draw the ownership graph, and make it a DAG of strong references. Strong edges point from owner to owned, parent becomes child, controller becomes view, subject becomes its subscription list. Every back edge, child becomes parent, view becomes delegate, closure becomes captured self ( in Swift capture lists), goes weak. Ownership flows one direction; observation flows back over non owning edges. If your strong edges form a DAG, cycles are structurally impossible.

The takeaway: strong edges form the ownership DAG pointing downward; every back pointer, delegate, and self capture goes weak, that single convention makes retain cycles structurally impossible.

Weak references aren't only a refcounting tool, and they aren't only for cycle breaking. Tracing GC languages have them too (Java's WeakReference, JS's WeakRef/WeakMap), where the collector treats weak edges as non marking. The second canonical use everywhere: caches and registries, a WeakMap/weakref.WeakValueDictionary lets you associate data with objects without your bookkeeping table becoming the thing that immortalizes them.

The two strategies, honestly compared.

Refcounting vs. tracing is a genuine tradeoff, not a solved question, and the deepest result in the field says so. Bacon, Cheng, and Rajan's "A Unified Theory of Garbage Collection" (OOPSLA 2004) showed the two are duals: tracing starts from the roots and finds the live objects (computing reachability forward); refcounting starts from death events and finds the dead ones (propagating unreachability). Every production collector is a hybrid sitting somewhere on the line between them, CPython is refcounting with a tracing shaped cycle patch; generational tracing collectors (Lesson 5) borrow refcounting like remembered set bookkeeping. Once you see the duality you stop asking "which is better?" and start asking "which costs does this workload tolerate?"

The workflow (copy this).

When you're in a refcounted runtime (Python, Swift, shared ptr heavy C++) and designing or debugging object lifetimes:
Draw the ownership graph. Boxes for objects, solid arrows for strong references, in the direction owner becomes owned. Do it on paper for anything non trivial.
Hunt for strong cycles. Any loop you can trace following only solid arrows is a leak (in ARC/shared ptr) or cycle detector fodder (in Python). Pay special attention to the usual suspects: back pointers, delegates, stored closures/callbacks capturing their owner, observer lists, caches.
Break each cycle at the non ownership edge. Ask "who owns whom?", the answer picks the edge: keep owner becomes owned strong, make the reverse edge weak (weak/unowned in Swift, weakref in Python, weak ptr in C++). If you can't answer who owns whom, that's a design smell to resolve first, not a GC problem.
Verify empirically, don't trust the diagram.
Python: returns the number of unreachable objects found, a nonzero return after your workload means you're making cycle garbage. stashes what the detector found in gc.garbage so you can inspect exactly which of your types cycle. returning None proves an object actually died.
Swift: add a to the suspect class and confirm it fires; use Xcode's Memory Graph Debugger, which draws the retain cycle for you.
For deliberate long lived associations (caches, registries, memoization keyed by objects), reach for the weak collection types first, weakref.WeakValueDictionary/WeakKeyDictionary, NSMapTable with weak options, so the bookkeeping never becomes the owner.
Only then tune. If profiling shows cycle detector pauses in Python ( prints per collection timing), consider raising thresholds, after startup, or scheduling at idle moments. Tuning before steps 1 5 is treating symptoms.

Produce the artifact.

Build a cycle demonstration lab: one Python file, refcount lab.py, that proves all four claims of this lesson with observable output. Keep the finished script + a short transcript of its output.
Prove immediacy. Define a class with del printing. Create an instance, del the variable, and show prints before the next statement, no needed. Confirm with sys.getrefcount along the way (and note the +1 it reports).
Prove the cascade. Build a 100,000 node singly linked list where only the head is referenced, with a counter incremented in del. Delete the head reference and show the entire chain's destructors ran immediately. (Bonus honesty point: note that CPython avoids blowing the C stack on this via a trashcan mechanism, the cascade is real but implemented iteratively.)
Prove the blind spot. Create the two node cycle from this lesson with in force. del both variables, take a weakref to one node beforehand, and show the weakref is still alive, the objects leaked. Then call, show its nonzero return value, and show the weakref now returns None. That return value is the cycle detector catching exactly what pure refcounting missed.
Prove the weak ref fix. Rebuild the same two node structure but make the back pointer a weakref.ref (or weakref.proxy). Show that with the GC still disabled, deleting the variables frees both objects immediately (weakref goes dead, del fires), the cycle never existed, so the detector was never needed.

You've earned the rung when you can predict, before running each section, exactly what will print and why, and when your explanation for section 3 uses the word "unreachable," not "unused."

Pitfalls.
Believing "Python is garbage collected" means tracing. CPython is refcounting first; the gc module is only the cycle patch. Consequences people miss: objects (usually) die deterministically, del timing is (usually) predictable, and does not mean "memory is never freed", it means "cycles are never freed."
Writing code that depends on refcount immediacy, portably. PyPy uses a tracing GC; the same left to die idiom that closes files instantly on CPython closes them "whenever" on PyPy. Use with blocks; treat prompt finalization as a CPython implementation detail, not a language guarantee.
unowned/dangling adjacent overconfidence. Reaching for unowned (or a raw back pointer in C++) because weak felt like ceremony, then having the lifetime assumption break in an edge path. weak degrades to nil; unowned degrades to a crash. Choose crash on violation only when you actually want that tripwire.
Breaking the cycle on the wrong edge. Making the owner's reference weak "to be safe" means your object dies while still in use, the child evaporates out from under the parent. Weakness goes on the back edge, decided by ownership, never by which line of code was easier to edit.
Forgetting closures are objects that hold references. is a cycle in one line (object becomes closure becomes captured self). In Swift, every escaping closure stored on self that mentions self needs a capture list decision.
del on objects that participate in cycles. Historically a serious CPython trap: the cycle detector couldn't safely order finalizers in a dead cycle (pre 3.4 it refused and parked such objects in gc.garbage; PEP 442 fixed the common cases in 3.4). Modern Python handles it far better, but "finalizer + cycle" remains a combination to design away rather than lean on.
Assuming refcounting means no pauses, ever. Cascading frees pause the freeing thread; CPython's cycle detector pauses everything. The pauses are smaller and differently distributed than a stop the world tracer's, they are not absent.
Sprinkling as a performance ritual. Forcing full collections in a hot loop adds pauses; it fixes nothing unless you actually produce cycle garbage. Measure first (, DEBUG STATS).

Terms used.
Reference count, per object integer tracking how many references currently point at the object.
Retain / release (increment / decrement), the paired operations that maintain the count when references are created/destroyed.
Cascading free, the chain reaction where freeing one object decrements its referents' counts, freeing them in turn.
Reference cycle, a group of objects whose references form a loop, holding every member's count above zero even when the group is unreachable.
In degree vs. reachability, the gap that defines the cycle problem: refcounts measure incoming pointers; garbage is defined by reachability from roots.
Cycle detector / cyclic GC, a secondary collector (as in CPython's gc module) that finds groups kept alive only by internal references.
Weak reference, a reference that doesn't increment the count and can't keep its target alive; safely observes the target's death (nils out) instead of dangling.
unowned (Swift), a non counting reference that is not nilled on target death; deref after death traps deliberately.
ARC (Automatic Reference Counting), Swift/Objective C's scheme where the compiler inserts retain/release calls; no runtime cycle detector, cycles are the programmer's job via weak/unowned.
Ownership DAG, the design discipline that prevents cycles: strong references form a directed acyclic graph from owners to owned; all back edges are weak.
Immortal objects, objects with a fixed refcount that is never updated (CPython 3.12+, PEP 683), used for shared singletons partly to preserve copy on write pages.
GIL (Global Interpreter Lock), CPython's execution lock; among its roles, it makes non atomic refcount updates safe.

Going deeper.
Jones, Hosking & Moss, The Garbage Collection Handbook (2nd ed.), Chapter 5 covers reference counting proper (deferred, coalesced, and buffered variants that attack the mutator overhead problem), and the cycle collection algorithms including trial deletion.
Bacon, Cheng & Rajan, "A Unified Theory of Garbage Collection" (OOPSLA 2004), the duality result: tracing and refcounting as mirror images, all real collectors as hybrids. The single most reorienting paper in the field.
Bacon & Rajan, "Concurrent Cycle Collection in Reference Counted Systems" (ECOOP 2001), the trial deletion approach to finding cycles without a global trace; the intellectual ancestor of modern local cycle collectors.
CPython documentation and source, the gc module docs; the design discussion in CPython's own devguide ("Garbage collector design" in the CPython Developer's Guide) walks the generation thresholds and the untracking optimizations; for ob refcnt in the flesh.
PEP 442 (Safe object finalization), PEP 683 (Immortal objects), PEP 703 (Making the GIL optional), three primary sources tracing how refcounting's costs shaped CPython's evolution.
Apple, "Automatic Reference Counting" section of The Swift Programming Language, the canonical weak/unowned/capture list treatment, with the delegate and closure examples this lesson compressed.
Instagram Engineering, "Dismissing Python Garbage Collection at Instagram" (2017), production case study of running CPython with the cycle detector off, and why copy on write made it worth it.

Check yourself.
Refcounting frees an object when its count hits zero. State precisely why this rule can never free a live object, and why it can fail to free a dead one.
Walk through the two node cycle: give the refcount of each node after construction, after, and after both variables are deleted. Why does no future program action ever change those final counts?
CPython has both ob refcnt and the gc module. What does each mechanism handle, and what would break if you removed each one individually?
A Swift view controller stores a closure that calls. Name the cycle, name the fix, and explain when you'd choose weak vs unowned for the capture.
Name two costs refcounting imposes on the mutator (the running program) that a basic tracing collector doesn't, and one guarantee refcounting makes that tracing can't.

Answers
Count zero implies no references exist anywhere, so no root path can end at the object, freeing it is always safe (assuming counts are maintained correctly). But the converse fails: an object can be unreachable from every root while other unreachable objects still hold references to it, keeping its count positive. Refcounts measure in degree; garbage is defined by reachability. In degree zero ⊆ unreachable, but not vice versa, the gap is exactly the set of dead cycles.
After construction: a = 1, b = 1 (one variable each). After the cross assignment: a = 2, b = 2 (variable + the other node's field). After: a = 1, b = 1, each held solely by the other's field. No future action can change them because changing a count requires a reference to reach the object and create/destroy pointers to it, and no root path into the island exists. The counts are frozen above zero forever; pure refcounting leaks both.
ob refcnt does the primary, immediate reclamation for all non cyclic garbage (the vast majority) and gives prompt finalization. The gc module's cyclic collector periodically finds groups of container objects kept alive only by internal references. Remove the cycle detector: all acyclic garbage still reclaims fine, but every cycle leaks (the world, viable only with strict cycle discipline). Remove refcounting: nothing is ever freed at all until a gc pass, and CPython's cyclic collector isn't built to be the sole collector, the runtime's memory behavior and C API contract both assume the counts.
The cycle: controller (strong) becomes stored closure (strong, via capture) becomes controller. Fix: capture list (or ) so the closure's edge back to the controller doesn't count. Choose weak when the closure might run after the controller could be gone, you get an optional and handle nil. Choose unowned only when the closure provably cannot outlive the controller; you trade the nil check for a deliberate crash if the assumption is ever wrong.
Mutator costs: (a) every pointer store performs count updates (increment new target, decrement old), pure overhead on assignment that tracing doesn't pay; (b) count updates write to object headers, dirtying cache lines (and breaking copy on write page sharing), and require atomicity under threads. (Cascading free pauses on the releasing thread also qualify.) The guarantee tracing can't match: deterministic, prompt reclamation and finalization, the object dies at the exact program point the last reference does.

TL;DR.
Reference counting: every object carries a count of incoming references; increment on reference creation, decrement on destruction; free immediately at zero, cascading through referents.
Wins: immediate reclamation, tight memory footprint, deterministic finalizers, no inherent global pauses, easy foreign code interop. Costs: count traffic on every pointer write, cache/atomicity pain under threads, cascading free tail pauses, a count field per object.
Fatal blind spot: refcounts measure in degree, but garbage is unreachability. A cycle of dead objects keeps all its own counts above zero forever, pure refcounting leaks every unreachable cycle.
Cycles are everyday code, not corner cases: parent/child back pointers, delegates, closures capturing self, observers, caches.
Fix 1, detect: CPython keeps refcounting primary and runs a generational cycle detector (gc module) that subtracts internal references to find islands kept alive only by each other. It's a pause; it's tunable; some shops disable it and enforce discipline instead.
Fix 2, prevent: weak references don't count and auto nil on target death. Swift ARC has no cycle detector at all, the rule is strong ownership DAG downward, weak/unowned on every back edge and self capture.
weak degrades to nil; unowned degrades to a deliberate crash, pick by whether the referrer can outlive the target.
Refcounting and tracing are formal duals (Bacon et al. 2004): one computes liveness from roots, the other propagates death from release events; every real collector is a hybrid.
Debug empirically: Python 's return value, weakref liveness, DEBUG SAVEALL; Swift deinit prints and the Memory Graph Debugger.
Next rung: the other root strategy, tracing collectors that compute reachability directly (mark sweep, mark compact, copying).


Part 8. Mark Sweep Compact Copy.

Mark Sweep, Mark Compact, and Copying.
The three classic tracing collectors, how each one turns "reachable" into "reclaimed," what each costs, and why the shape of your allocator is decided by the shape of your collector.

Tier: 4/10 Tracing Classics Lesson handle:

Intuition.

Imagine a warehouse packed with boxes. Some boxes are still needed; most are junk. You know which are needed because Lesson 2 gave you the trick: start from the loading dock manifest (the roots) and follow every "see box." label from box to box. Everything you touch is live. Everything you never touch is garbage.

Fine, you've identified the garbage. Now what do you physically do with it? There are exactly three sane options, and they are the three classic tracing collectors:
Mark sweep: Walk every shelf and throw out the untouched boxes, leaving the live ones exactly where they sit. Cheap disposal, but your warehouse ends up with live boxes scattered among gaps of every size. Finding a slot for the next big delivery gets slow, and sometimes no single gap is big enough even though the total free space is huge.
Mark compact: After marking, slide all the live boxes to one end of the warehouse, shoulder to shoulder. Now the entire rest of the building is one giant empty region. Beautiful for future deliveries, but sliding boxes means physically moving them and fixing every label that pointed at their old location.
Copying: Keep two warehouses and only use one at a time. At collection, carry each live box to the empty warehouse and then declare the old one, junk and all, abandoned in one stroke. You never touch the garbage at all. The catch: you paid for two warehouses to use one.

Every real collector you'll meet in this guide, V8's scavenger, G1's evacuation, Go's sweeper, is one of these three moves, or a hybrid. Lessons 5 through 8 are variations on today's theme. Get these three cold and the rest of the ladder is remixes.

What's actually happening.

All three collectors share the same first phase: marking, a graph traversal from the roots (Lesson 2's root set: stacks, registers, globals) that sets a "live" bit on every reachable object. Conceptually:

The mark bit lives either in the object's header or in a separate bitmap (a mark bitmap, one bit per possible object address, kept off to the side; this matters later for cache behavior and for sweeping without touching objects). Marking cost is proportional to the number of live objects and the edges between them, dead objects are never visited during marking, by any of the three collectors.

Where the three diverge is the second phase: what you do once the live set is known.

Mark sweep: reclaim in place.

Sweep is a linear scan over the entire heap, live and dead alike. Every unmarked object's memory is returned to a free list, a linked data structure of available holes, usually segregated by size class (a list of 16 byte holes, a list of 32 byte holes, etc.). Marked objects get their mark bit cleared for next time and are otherwise untouched.

Two properties fall out immediately:
Non moving. Objects never change address. This is a huge deal for interoperability: a C extension or FFI caller can hold a raw pointer to an object across a GC and it stays valid. It's a core reason CPython's cycle collector and Go's collector don't move objects.
Sweep cost is proportional to heap size, not live size. You must walk the dead to reclaim them. (A mark bitmap softens this: the sweeper can scan the bitmap and coalesce runs of dead space without reading the objects themselves. Real implementations also often make sweeping lazy, the allocator sweeps a little on each allocation instead of all at once, but the total work is the same.)

Allocation under mark sweep uses the free list: to allocate N bytes, search for a suitable hole (first fit, best fit, or segregated fit by size class). That's more work per allocation than you'd like, and it leads to the disease of the non moving world:

Fragmentation. After many alloc/free cycles, free memory is shredded into holes of awkward sizes. You can have plenty of total free space and still fail a large allocation because no single hole is big enough. Fragmentation also wastes cache and TLB reach, live objects are sprayed across many pages, each mostly holes. Non moving collectors manage fragmentation (size class segregation, like Go's spans of fixed size classes, contains it well) but can never fully cure it, because the cure is moving.

Mark compact: reclaim by sliding.

Mark compact accepts the cost of moving to buy back a clean heap. After marking, it compacts: relocates live objects so they sit contiguously at one end of the heap (the classic variant is sliding compaction, which preserves allocation order). The rest of the heap becomes one unbroken free region.

The hard part isn't moving the bytes, it's that every pointer to a moved object is now wrong. So compaction is really a multi pass affair. The textbook Lisp 2 style algorithm makes three passes after marking:
Compute new addresses. Scan the heap; for each live object, calculate where it will land (running sum of live sizes) and record the forwarding address (in the object header or a side table).
Fix references. Scan roots and all live objects; rewrite every pointer field to the target's forwarding address.
Move. Slide each live object to its new home.

(Variants exist, table based, threading (Jonkers/Morris), and modern parallel compactors differ in how they store forwarding info, but "figure out destinations, fix pointers, move" is the invariant shape.)

What you buy:
Bump pointer allocation. With free space contiguous, allocating is. A handful of instructions, trivially inlined by a JIT, no free list search. This is the fastest allocation scheme that exists, and it's why "allocation is nearly free" in generational runtimes (foreshadowing Lesson 5).
Locality. Sliding compaction keeps objects in allocation order, and objects allocated together tend to be used together, so compaction tends to improve cache behavior.

What you pay: compaction touches every live object multiple times, so a full compacting collection is the most expensive single GC event in most runtimes. That's why real systems compact rarely and selectively, e.g., HotSpot's old generation compacts on full GC, and V8's major GC is mark sweep with mark compact applied only when fragmentation warrants it. Mark compact is the fragmentation cure you keep in the cabinet, not the daily vitamin.

Copying (semispace): reclaim by evacuation.

Cheney's copying collector splits the heap into two halves: from space and to space. The mutator allocates by bump pointer in from space. When it fills, the collector:
Copies every object directly referenced by roots into to space, leaving behind a forwarding pointer at the old location (so if the same object is reached again via another path, you don't copy it twice, you just use the forwarding pointer).
Scans to space itself as the worklist (Cheney's algorithm): a scan pointer chases a free pointer through to space; every pointer field the scan encounters gets its target copied over (if not already forwarded) and the field updated. When scan catches free, everything live has been evacuated and every pointer fixed.
Flips: to space becomes the new from space; the old from space, garbage included, is abandoned wholesale.

Elegant properties:
Marking, moving, and pointer fixup are one fused pass. There is no separate sweep and no separate fixup phase. Copying is the traversal.
Cost proportional to live data only. Dead objects are never touched, never visited, never freed individually, they're abandoned in bulk. If only a small fraction of the heap is live at collection time, copying is extremely cheap per collection. This is the property the generational hypothesis will weaponize in Lesson 5: young objects mostly die, so a copying collector over a nursery does tiny work to reclaim huge space.
Bump pointer allocation and zero fragmentation, same as mark compact, but obtained without extra passes.
Cheney's traversal is breadth first, which loses some of sliding compaction's allocation order locality (a known tradeoff; hierarchical decomposition variants exist to mitigate it).

The glaring cost: you can only ever use half your address space for the heap. A 2x space overhead is intolerable for a large old generation but perfectly acceptable for a small nursery, which is exactly how every mainstream runtime deploys copying (V8's scavenger over its semispace new space, HotSpot's young gen survivor spaces.NET's gen0). Copying also degrades as survival rate rises: if most objects survive, you're memcpy ing most of your heap every cycle.

One decision, what to do with space once liveness is known, generates all three classic collectors and their entire cost profiles.

The allocator is the collector's mirror.

A point that separates people who've memorized the algorithms from people who understand them: the collector choice dictates the allocator, and the allocator is what the program feels on every single allocation.
Non moving (mark sweep) ⟹ free lists ⟹ each allocation is a search (fast with size classes, but never as fast as a bump).
Moving (compact or copy) ⟹ contiguous free space ⟹ bump pointer ⟹ allocation is a few instructions.

GC pauses happen occasionally; allocation happens millions of times per second. A collector that makes allocation cheap can win on throughput even if its collections are individually pricier. This is half the argument for generational copying nurseries, one lesson from now.

The stop the world pause.

Everything above silently assumed the program (the mutator, in GC jargon, the thing that mutates the heap while the collector tries to reason about it) is frozen during collection. This is stop the world (STW): halt every mutator thread, do the entire mark and sweep/compact/copy, resume.

Why freeze? Because the collector's core claim, "unmarked ⟹ unreachable", is a snapshot claim. If the mutator runs mid mark, it can move a reference from an unscanned object into an already scanned one; the collector never sees it, marks the target dead, and frees a live object. That's a use after free manufactured by your own runtime, the worst bug class GC exists to prevent. (The precise machinery of when this hiding happens and how write barriers prevent it is Lesson 6; for now, STW is the sledgehammer that makes the problem impossible.)

STW pause length scales with the work per cycle: for mark sweep, roughly live set marking plus heap sized sweeping; for mark compact, several full passes over live data; for copying, a copy of all live data. Crucially, pause time scales with heap contents, not with how much garbage you made, a big heap of long lived objects means long pauses even if you allocate politely. As heaps grew from megabytes to hundreds of gigabytes, "freeze everything, trace everything" went from imperceptible to catastrophic for latency sensitive services, a full multi gigabyte STW collection is a request timeout scale event, and this pressure is the entire reason Lessons 5, 7 exist: generational collection shrinks how much you trace per cycle; incremental and concurrent collection shrink how long the world stays stopped.

One more STW mechanic worth knowing now because it recurs in Lesson 7: threads can't be stopped at arbitrary machine instructions, the runtime must be able to find the roots (which stack slots and registers hold pointers). So runtimes stop threads at safepoints: compiler designated program points where the pointer map is known. "Stop the world" really means "ask every thread to run to its next safepoint and park."

A stop the world collection halts every thread at a safepoint and does all GC work in one pause whose length tracks heap contents, the latency problem the rest of this guide is built to solve.
Common misconception: "Copying collectors are wasteful because they copy so much data, so mark sweep must be faster." Backwards in the case that matters. Copying's cost is proportional to live data; mark sweep's sweep is proportional to the whole heap, and its free list allocation taxes every allocation forever after. When little data survives, the normal case in a young generation, copying does almost no work to reclaim almost everything, while handing you bump pointer allocation for free. Copying loses when survival rates are high or the space can't afford a 2x reserve, which is why it owns nurseries and is absent from old generations.

Why all three still exist.

If any one dominated, the other two would be history. Instead every mature runtime ships a blend, because the three optimize different corners:

No column wins every row, which is why real runtimes are hybrids: copy the nursery, mark sweep the old generation, compact when fragmentation demands it.

Hold that table in your head as a parts catalog. Lesson 5 bolts copying onto a nursery; Lesson 8 will show you V8 literally advertising "young generation: copying scavenger; old generation: mark sweep with occasional mark compact", today's three collectors, assembled.

The workflow (copy this).

When you encounter any tracing collector, in docs, a blog post, an interview, or a GC log, classify it with this interrogation sequence:
Does it move objects? No ⟹ mark sweep family: expect free lists, expect fragmentation management, expect FFI/pinning friendliness. Yes ⟹ ask question 2.
Move within the same space, or evacuate to a fresh space? Slide in place ⟹ mark compact: expect multiple passes and expensive but rare full collections. Evacuate ⟹ copying: expect a space reserve and cost proportional to survivors.
What does allocation look like? Bump pointer ⟹ the collector guarantees contiguous free space (compact or copy). Free list / size classes ⟹ non moving. If a runtime brags about allocation speed, you now know which collector family it runs, before reading further.
What is the pause proportional to? Live set (copy), live set no passes (compact), or live + whole heap sweep (mark sweep, unless sweeping is lazy/concurrent). This predicts what grows the pause: for copy, survivors; for sweep, total heap.
Who pays for the dead? Copying never touches them (abandoned in bulk); mark sweep walks them (sweep); mark compact walks over them implicitly while sliding. High garbage workloads favor collectors that ignore the dead.
What breaks if I hold a raw pointer across a GC? Nothing (mark sweep) or everything (compact/copy, pointers are rewritten; anything outside the collector's knowledge, like a C pointer, dangles). This is the question to ask before writing any native extension.

Run this checklist against any collector name someone drops and you'll reconstruct 80% of its behavior from first principles.

Produce the artifact.

Build a working semispace copying collector (Cheney's algorithm) in 150 lines, plus a fragmentation demonstration for its mark sweep rival. Any language with arrays and structs works; pseudocode below assumes a toy heap of fixed size slots you index into (objects = a size + up to 2 reference fields, references = heap indices).

Part 1, the collector:
Allocate one array as the heap; split it into from and to halves. Keep free (bump pointer) and a small roots array of indices.: if, run collect first; then bump and return.
collect:
Set.
For each root.
While: for each reference field of the object at scan, replace it with; advance scan past the object.
Swap the roles of from/to.: if the object at p already holds a forwarding pointer, return it; else copy the object to free in to space, write a forwarding pointer at p's old header, advance free, return the new address.
Prove it works: build a linked list of 1,000 nodes from one root, drop the root's reference to the back half, collect, and assert (a) the surviving 500 are intact and traversable, (b) free shows only 500 nodes' worth of space consumed in to space, (c) a second collect with zero roots empties the heap.

Part 2, the fragmentation demo:
Implement the dumbest possible mark sweep on the same toy heap: mark from roots, then walk the heap building a first fit free list.
Allocate alternating small (1 field) and large (2 field) objects until full. Free every small object. Now attempt one allocation slightly larger than any single hole. Watch it fail while total free space is abundant. Print total free bytes vs. largest hole, that gap is fragmentation, and your copying collector from Part 1 is structurally incapable of exhibiting it.

The artifact proving this rung: your collector source plus a short output transcript showing (a) live data surviving a flip with pointers intact, and (b) the mark sweep allocation failure with free space to spare. If you can write evacuate with forwarding pointers from memory, you understand this lesson.

Pitfalls.
Conflating mark sweep and mark compact because the names rhyme. Sweep frees in place and never moves; compact moves and never builds free lists. Their allocation strategies, fragmentation behavior, and FFI safety are opposite. Saying "mark sweep compacts the heap" in an interview is an instant credibility hit.
Believing marking touches dead objects. Marking traverses the live graph only. It's the sweep phase (mark sweep specifically) that pays for the dead. This matters when reasoning about "why is my GC slow with a huge heap of garbage", the answer differs per collector.
Forgetting forwarding pointers, then double copying shared objects. In a copying collector, two objects referencing the same third object must end up referencing one copy. Without a forwarding pointer check, you silently duplicate shared state and shatter object identity ( becomes false). This is the number 1 bug in homemade Cheney implementations, including, probably, your first draft of the artifact above.
Treating the 2x space cost of copying as disqualifying everywhere. It disqualifies copying for large old generations; it's a rounding error for a small nursery. Space overhead is judged per space, not per runtime.
Assuming pointers you hold are stable. In any moving collector, raw addresses are invalidated at every GC. This bites people writing native extensions and unsafe code: what worked under a non moving collector corrupts memory under a moving one. Runtimes expose handles/pinning for a reason.
Blaming pause length on allocation rate alone. Under STW tracing, pause length tracks live set size (and heap size, for sweeping). A service with a big stable cache and a tiny allocation rate can still see brutal full GC pauses. Allocation rate controls pause frequency; heap contents control pause duration.

Terms used.
Tracing collector, any GC that finds live objects by traversing the reference graph from roots, then reclaims the rest.
Mark phase, the traversal that sets a live bit on every reachable object; cost ∝ live objects and edges.
Mark bitmap, a side table of mark bits, one per possible object slot, letting the sweeper find dead runs without reading objects.
Sweep phase, linear scan of the whole heap returning unmarked space to free lists.
Lazy sweeping, deferring sweep work into the allocator, amortizing it across subsequent allocations.
Free list, linked structure of free holes, usually segregated by size class, searched at allocation time.
Fragmentation, free space shredded into holes such that allocations can fail despite sufficient total free memory.
Compaction, relocating live objects to be contiguous, eliminating fragmentation; requires rewriting all pointers.
Sliding compaction, compaction preserving allocation order (e.g., the Lisp 2 style algorithm's compute/fix/move passes).
Forwarding address/pointer, the record left at (or for) an object's old location giving its new location, so later references can be redirected and duplicates avoided.
Bump pointer allocation, allocating by incrementing a pointer through contiguous free space; the payoff of moving collectors.
Semispace / from space / to space, the two halves of a copying collector's heap; only one is active between collections.
Cheney's algorithm, the elegant copying traversal where to space itself serves as the breadth first worklist via scan and free pointers.
Flip, the moment a copying collector swaps the roles of from space and to space.
Mutator, GC speak for the running program, which mutates the heap while the collector reasons about it.
Stop the world (STW), halting all mutator threads for the duration of a collection phase.
Safepoint, a program point where thread state (stack/register pointer maps) is known, letting the runtime stop threads safely.

Going deeper.
Jones, Hosking & Moss, The Garbage Collection Handbook (2nd ed.), chapters 2, 4 cover mark sweep, mark compact, and copying in exactly this order, with the algorithm variants (lazy sweep, threading compaction, Cheney) treated rigorously. The canonical reference for this entire lesson.
C. J. Cheney, "A Nonrecursive List Compacting Algorithm," Communications of the ACM, 1970, the original two pointer copying traversal; remarkably readable and about three pages long.
John McCarthy, "Recursive Functions of Symbolic Expressions." (1960), where mark sweep first appears, invented for Lisp; worth skimming to see GC born as an afterthought section.
The V8 blog, "Trash talk: the Orinoco garbage collector" (Peter Marshall), shows this lesson's parts catalog assembled in a production runtime: semispace scavenger for young objects, mark sweep/mark compact for the old generation. You'll read it properly in Lesson 8; skim it now to see today's vocabulary used in the wild.
Wilson, "Uniprocessor Garbage Collection Techniques" (1992 survey), the classic survey paper; its treatment of fragmentation and allocator/collector coupling deepens the "allocator is the collector's mirror" point.

Check yourself.
All three collectors share the mark/traversal phase. State precisely what each one's second phase costs are proportional to, and which one never touches dead objects at all.
Why does a moving collector get bump pointer allocation while a non moving collector is stuck with free lists, and why does this matter more than pause time for throughput?
In Cheney's algorithm, what role does the forwarding pointer play, and what specific bug appears if you omit it?
Your service has a large, mostly static in memory cache and a low allocation rate, yet full GC pauses are long. Using this lesson's cost model, explain why, and explain why "allocate less" won't fix it.
Why does mark compact exist at all, given that copying also defragments and does it in a single pass?

Answers
Mark sweep: sweep cost ∝ total heap size (it must walk dead space to build free lists; lazy sweeping amortizes but doesn't eliminate this). Mark compact: cost ∝ live data no number of passes (compute addresses, fix pointers, move). Copying: cost ∝ live data only, in one fused pass, it is the collector that never touches the dead; from space, garbage included, is abandoned wholesale at the flip.
Moving collectors leave free space contiguous, so allocation is pointer increment plus limit check. Non moving collectors leave free space as scattered holes, so allocation must search a free list (mitigated, not eliminated, by size classes). Allocation runs millions of times per second while pauses are occasional, so per allocation cost often dominates total GC related overhead.
When an object is evacuated, a forwarding pointer is left at its old location. Any later reference reaching the same old address gets redirected to the single new copy instead of triggering a second copy. Omit it and shared objects are duplicated: object identity breaks (two "identical" objects diverge on mutation), which is silent state corruption.
STW pause duration tracks heap contents, live set size for marking/copying/compacting and total heap for sweeping, not allocation rate. The big static cache is live data that must be traced (and moved, under compaction) every full collection. Allocating less reduces pause frequency but the cache keeps each pause long. Fixes lie elsewhere: generational/concurrent collection (Lessons 5, 7) or shrinking/off heaping the cache (Lesson 9).
Copying's defragmentation costs a permanently reserved second semispace, a 2x overhead that's unacceptable for a large old generation. Mark compact defragments in place with only bookkeeping overhead, so it's the defragmenter of choice for big long lived spaces, deployed rarely (on full GC or when fragmentation crosses a threshold) because its multi pass cost over all live data is the most expensive single operation in the runtime.

TL;DR.
All tracing collectors start the same: mark the live graph from the roots. They differ in what happens to space afterward.
Mark sweep: free the dead in place becomes free list allocation, fragmentation accumulates, sweep pays for the whole heap, but objects never move (FFI safe).
Mark compact: slide the living together becomes bump pointer allocation, zero fragmentation, but multiple expensive passes and every pointer rewritten; used rarely, as the fragmentation cure.
Copying (Cheney): evacuate the living to a reserved semispace and abandon the rest becomes cost ∝ live data only, never touches garbage, bump pointer allocation, at the price of half your space; owns the nursery role everywhere.
Forwarding pointers are what keep shared objects singular during copying; forgetting them is the classic implementation bug.
The collector dictates the allocator: moving ⟹ bump pointer (fast), non moving ⟹ free lists (search). Allocation speed often matters more than pause length for throughput.
Stop the world exists because a running mutator can hide references from a mid trace collector; threads are parked at safepoints and the whole cycle runs in one pause.
Pause duration scales with heap contents (live set / heap size), not allocation rate, big stable heaps mean big pauses, and that pressure motivates generational (L5), incremental (L6), and concurrent (L7) collection.
Real runtimes are hybrids of today's three parts: copy the nursery, mark sweep the old space, compact on demand (see V8 in L8).


Part 9. Generational Collection.

Generations, Nurseries, and Scavengers.
Most objects die young, so collect the young ones constantly and cheaply, touch the old ones rarely, and use remembered sets to avoid scanning the old heap at all.

Tier: 5/10 Generational Collection Lesson handle:

Intuition.

Picture a busy coffee shop. Every hour, hundreds of paper cups get used and tossed. Meanwhile, the espresso machine, the furniture, and the framed art on the wall just. stay. Now imagine the cleanup policy a naive tracing collector implies: every time you want to clear trash, you inventory the entire shop, every chair, every machine, every wall fixture, just to confirm the espresso machine is still in use, and then you throw out the cups. You're paying to re verify the furniture thousands of times so you can reclaim the cups once.

The obviously better policy: keep a small trash bin near the counter for cups, empty it constantly, and only do a full shop inventory a few times a year. Anything that somehow survives in the cup bin for a suspiciously long time, someone's reusable mug, say, gets moved to a shelf and treated like furniture from then on.

That's generational garbage collection. The heap is split by age. New allocations go into a small nursery (young generation). The nursery is collected frequently with a fast copying collector, a scavenge. Objects that survive a scavenge or two get promoted to the old generation, which is collected rarely, with the heavier machinery from Lesson 4 (mark sweep/mark compact).

There's one wrinkle the coffee shop hides, and it's where most of the engineering lives: what if the espresso machine is holding a paper cup? If you empty the cup bin without checking what the furniture points at, you'll throw away a cup that's still in use. The solution, remembered sets and card tables, is the mechanism half of this lesson.

What's actually happening.

The generational hypothesis.

The empirical observation underneath all of this is the weak generational hypothesis: most objects die young. In typical programs, the overwhelming majority of allocations are short lived, temporary strings, iterator objects, intermediate arrays, closure environments, boxed numbers, request scoped objects. They're allocated, used for a moment, and become unreachable almost immediately.

This was observed and exploited in the early 1980s, Lieberman and Hewitt described a lifetime based collector for Lisp, and David Ungar's 1984 "Generation Scavenging" paper built the design that essentially every modern generational collector descends from. The hypothesis is empirical, not a law of nature: it holds strongly for most idiomatic code in functional and managed object heavy languages, and it can be violated (we'll get to that in Pitfalls). There is also a strong generational hypothesis, "the older an object is, the less likely it is to die soon", which is much shakier and mostly false in the strong form; real systems rely only on the weak version.

Why does "most objects die young" justify a whole architecture? Recall the cost model from Lesson 4:
Tracing cost is proportional to live data, not to garbage. A copying collector touches only survivors.
Therefore, a region where almost nothing survives is nearly free to collect with a copying collector, you copy the few survivors and reclaim everything else by resetting a pointer.

The nursery is engineered to be exactly that region: a small space where, by the hypothesis, survival rates at collection time are low. Low survival means little copying, which means short pauses, which means you can afford to collect it often, which keeps it small, which keeps pauses short. The whole design is a positive feedback loop around one statistical fact.

Anatomy of a generational heap.

A minimal generational heap has two generations:
Young generation (nursery / new space): small, allocated into with a bump pointer, collected by a copying scavenger. In semispace designs it's split into two halves, often called from space and to space, or in JVM terminology an eden plus two survivor spaces.
Old generation (tenured space / old space): large, collected rarely by mark sweep or mark compact (Lesson 4's machinery), because copying a huge, mostly live space would be expensive.

Allocation is the fast path and it's beautiful: the nursery allocator is a bump pointer. compiles down to roughly "add object size to a pointer; if it crossed the limit, trigger a scavenge." A handful of instructions. This is why allocation in managed runtimes like the JVM and V8 is typically cheaper than a general purpose malloc, malloc must search free lists; the nursery just bumps.

Many runtimes add a threading refinement worth knowing by name: TLABs (thread local allocation buffers, the HotSpot term) or per thread bump regions. Each thread grabs a chunk of the nursery and bumps within it privately, so allocation needs no synchronization. Same idea, per thread.

The scavenge: a minor GC step by step.

A minor GC (scavenge) collects only the young generation. Here's the canonical semispace scavenge, which is Cheney's copying algorithm from Lesson 4 scoped to the nursery:
Stop the mutator (classic scavengers are stop the world; they get away with it because the pause is short, modern ones also parallelize the copying across threads, as V8's Scavenger does).
Compute the root set for the nursery. This is the crucial difference from a full GC. The roots are: the usual global roots (stacks, registers, globals) plus every old to young pointer recorded in the remembered set. Not the whole old generation, just the recorded slots.
Copy survivors. Trace from those roots; every reachable young object is copied into to space (or, if it's survived enough times, promoted into the old generation). Leave a forwarding pointer at the old address so other references to the same object get updated to the new address instead of copied twice.
Flip. To space becomes from space. Everything left in the old from space is garbage by construction; reclaim it by resetting the bump pointer. No sweep, no free list.
Resume the mutator, allocating into the fresh nursery.

The economics: if 90 plus percent of the nursery is dead at scavenge time (typical for idiomatic allocation heavy code, treat the exact number as workload dependent), you copy a small fraction of the nursery and get the whole space back. The garbage costs zero, it is never visited, never marked, never swept.

The scavenger's trick: it only ever touches survivors, so a nursery full of dead objects is reclaimed in near constant time by resetting a pointer.

Promotion and tenuring.

If an object keeps surviving scavenges, copying it back and forth every minor GC is wasted work, it's evidently not dying young, so stop treating it like it will. Promotion (JVM: tenuring) moves such objects into the old generation.

The common policy is an age threshold: each object carries a small age counter (often a few bits in the header), incremented each time it survives a scavenge; at a threshold, commonly small, e.g. surviving one or two scavenges in V8's design, or a tunable tenuring threshold in HotSpot, the next scavenge copies it to old space instead of to space. Runtimes adjust this adaptively: HotSpot recalculates the effective tenuring threshold based on how full the survivor space gets; V8 also promotes aggressively when the nursery is under pressure.

Two auxiliary promotion paths matter in practice:
Pre tenuring / large objects: objects too big for the nursery (large arrays, big buffers) are allocated directly in old space or a dedicated large object space (V8 has one; HotSpot allocates humongous ish objects into the old gen, and G1 has explicit humongous regions). Copying megabyte arrays every scavenge would be absurd.
Survivor space overflow: if survivors don't fit in the to space/survivor space, the overflow is promoted early regardless of age.

Promotion is a one way door in most designs, old space never demotes. That asymmetry is what makes premature promotion (medium lived objects tenured just before they die) a real failure mode; it converts cheap nursery garbage into expensive old gen garbage that now waits for a major GC.

An object's cost depends on which exit it takes: dying in the nursery is free, dying in old space requires a major GC to notice.

Minor vs major GC.

Once the heap is generational, "a GC happened" is ambiguous, there are now two very different events:

The bargain: you accept frequent tiny pauses to make the rare big pause as rare as possible. Note what generational collection does not do: it does not shrink the major pause itself. A full mark compact over a multi gigabyte old generation is still brutal, that unsolved remainder is exactly why Lessons 6 and 7 (incremental, concurrent collection) exist.

Also note the terminology trap: a "major GC" in some runtimes means old gen only, in others a "full GC" means everything including the nursery. GC logs (Lesson 9) label these differently per runtime; read the legend, not your assumptions.

The old to young pointer problem, remembered sets, and card tables.

Here's the problem that makes generational GC more than a partitioning trick. A scavenge wants to trace only the nursery, starting from roots. But reachability doesn't respect generation boundaries:

The new object may be reachable only through oldCache.latest. If the scavenge's roots are just stacks and globals, it never sees this object, concludes it's dead, and recycles its memory while the program still holds a path to it. That's not a leak, it's heap corruption: the pointer in oldCache.latest now dangles into reused memory.

The "correct but useless" fix is to scan the entire old generation for young pointers at every scavenge, which destroys the whole point, since minor GC cost would again be proportional to total heap size.

The real fix: make the mutator tell the collector about these pointers as they're created. Every store of a pointer into a heap object runs a tiny extra piece of compiler inserted code, a write barrier, that checks (roughly) "am I storing a reference to a young object into an old object?" and, if so, records the location. The recorded set of old generation locations that may point into the nursery is the remembered set. At scavenge time, the remembered set's entries are treated as additional roots (step 2 above), and the barrier's cost is repaid: the collector scans a handful of recorded slots instead of gigabytes of old space.

This is your first encounter with write barriers; Lesson 6 reuses the same mechanism for a completely different job (protecting incremental marking).

There's a spectrum of how precisely you can remember, trading mutator overhead against scavenge time scanning:
Exact slot recording: remember the precise field address. Most precise, fastest at scavenge time; the barrier and the set are more expensive to maintain, and you must handle duplicates.
Card tables (the classic HotSpot serial/parallel collector design): divide the old generation into fixed size cards (HotSpot's are 512 bytes). Keep a byte array with one entry per card. The write barrier is brutally simple, unconditionally mark the card containing the written field as dirty, roughly, a shift and a byte store. At scavenge time, scan only the dirty cards for old to young pointers, then clean them. Coarse: a dirty card means "somewhere in these 512 bytes there might be a young pointer," so you rescan some innocent neighbors. But the mutator overhead is tiny and duplicate stores are free (the card is already dirty).
Per region remembered sets (G1's design): each region keeps a data structure describing which other regions/cards contain pointers into it. More memory and bookkeeping, but it's what lets G1 collect an arbitrary subset of regions independently, a generalization of the old/young split. (Lesson 8 picks this up.)

V8 uses the same family of ideas: old space pages maintain slot sets recording old to new references, filled in by its write barriers, and the Scavenger uses them as roots.

The invariant to internalize: the remembered set may safely over approximate but must never under approximate. Stale entries (the old object no longer points at anything young) merely waste a little scan time and are filtered at scavenge. A missing entry breaks correctness, a live object gets collected. This is why barriers err unconditional and cheap rather than precise and conditional: you can always afford false positives; one false negative is a memory safety bug.

Symmetric question, asymmetric answer: what about young to old pointers, must those be tracked for a major GC? Typically no bookkeeping is needed: the young generation is small, and a major collection generally traces or evacuates the whole heap anyway (or scans the nursery cheaply as part of its root set). The remembered set machinery exists specifically because the old generation is the thing that's too big to scan.

The write barrier is the tax every heap pointer store pays so that a scavenge can ignore the entire old generation without ever losing a live object.

One more cost worth naming: the remembered set is a source of nepotism. A dead old object's recorded slot can still keep a young object alive, the scavenger doesn't know the old object is dead (only a major GC determines that), so it conservatively honors the entry, and the dead elder "vouches for" young garbage, which may even get promoted. It's cleaned up eventually at the next major GC; it's an accepted cost of not scanning old space, not a bug.

Who actually does this.

To anchor it (Lesson 8 does the full tour):
V8: two generations, a semispace new space collected by the parallel copying Scavenger (objects typically promoted after surviving a couple of scavenges), plus old space, code space, and a large object space; major GC is concurrent ish mark compact under the Orinoco umbrella. (V8 has more recently been moving its minor GC toward a sticky mark bit design called Minor MS, the generational strategy stays, the mechanism evolves.)
HotSpot JVM: the classic collectors use eden + two survivor spaces + tenured, with a card table barrier; G1 regionizes the heap, keeps eden/survivor/old as labels on regions, and uses per region remembered sets. ZGC shipped without generations for years and then added them (Generational ZGC), strong evidence the hypothesis pays even in a fully concurrent design.
Go: the famous counterexample, no generations at all. Go bet on a concurrent non generational collector plus a key compensator: escape analysis lets the compiler allocate many would be nursery objects on the stack, harvesting much of the die young win without heap generations or copying. Generational is a dominant design, not a mandatory one.
CPython: even the cycle detector on top of refcounting is generational, three tiers of tracked container objects, with the youngest scanned most often. The hypothesis shows up even where "collection" means cycle finding.
Common misconception: "Generational GC makes garbage collection cheaper across the board." No, it's a bet, and it only pays when the weak generational hypothesis holds for your workload. What it really does is make the common case (young garbage) nearly free while adding standing costs everywhere else: a write barrier on pointer stores, remembered set memory, copying costs for survivors, and floating dead but promoted objects that wait for a major GC. A workload that allocates lots of medium lived objects (caches with churn, per session state, message buffers that live for seconds) hits the worst case: objects survive scavenges, get copied repeatedly, get promoted, and then die, paying every cost in the system and being reclaimed by the most expensive collector. Generational GC doesn't shrink major pauses either; it just makes them rarer.

The workflow (copy this).

When you're reasoning about a generational runtime's behavior, tuning it, reading its logs, or explaining a pause, walk this sequence:
Identify the generations and their collectors. For your runtime: what's the nursery called, how big is it, what algorithm collects it, what collects old space? (V8: new space/Scavenger + old space/mark compact. HotSpot: eden+survivors/copying + tenured/depends on collector.) becomes verify: you can name both collectors and both trigger conditions.
Find the allocation rate and the minor GC cadence. Minor GC frequency ≈ allocation rate ÷ nursery size. If minor GCs are constant, you have a high allocation rate or a small nursery, decide which before touching anything. becomes verify: GC logs / / JVM GC logging show scavenge frequency and durations.
Check survival rate, not GC count. The health metric of a nursery is how much survives each scavenge. Near zero survival: the hypothesis is holding, minor GCs are nearly free regardless of how many there are. High survival: every scavenge is copying real data and promotion pressure is building. becomes verify: logs show promoted bytes / survivor occupancy per minor GC.
Trace promotion pressure to major GC frequency. Old space fills at the promotion rate, not the allocation rate. Frequent major GCs mean too much is getting promoted: either genuinely long lived data growth (fine, or a leak, Lesson 9) or premature promotion of medium lived objects (tuning problem: nursery too small or threshold too aggressive). becomes verify: compare promoted bytes per scavenge against old gen growth between major GCs.
Attribute pauses to the right generation. Short frequent pauses = minor. Long rare pauses = major. Never "tune GC" without knowing which one hurts, the levers are different (nursery sizing and promotion thresholds vs old gen sizing and concurrent collector choice). becomes verify: the slow requests in your traces line up with major GC timestamps, or they don't.
Apply the matching lever. Minor pauses too costly becomes survival is high; grow the nursery (objects get more time to die) or cut allocation. Major GCs too frequent becomes reduce promotion (bigger nursery, fix medium lived churn) or grow old space. Note the counterintuitive lever: a bigger nursery usually means rarer and not much longer minor GCs, because pause time tracks survivors, not nursery size.

Produce the artifact.

Build a visible demonstration of the generational hypothesis and the old to young pointer problem, in Node.js (or the JVM if that's your home turf, the shape is identical).

Write and run it with:
Phase A, die young workload: in a loop, allocate millions of short lived objects, keeping only a running sum so nothing survives. Watch the trace output: you should see a stream of Scavenge lines with small "before becomes after" deltas and short times, the nursery repeatedly filling with corpses and being recycled cheaply.
Phase B, medium lived workload (break the hypothesis): keep each object alive in a global array for a while (e.g., a sliding window of a few hundred thousand objects, push new ones, shift old ones out after N iterations), so objects survive a scavenge or two and then die. Watch scavenge times grow, then watch Mark Compact (major GC) lines appear as promoted then dead objects accumulate in old space.
Phase C, old to young pointers: allocate one long lived object early (force it into old space by keeping it alive across Phase A), then in a loop store fresh young objects into its fields and read them back after each scavenge. This is the remembered set silently working: your young objects survive scavenges solely because a write barrier recorded the old to young store. You can't see the barrier directly from JS, but you can document the observable consequence: the values are always intact after scavenges that reclaimed everything else around them.

The artifact: the script plus a short annotated capture of the output, with three call outs written in your own words: (1) one Scavenge line from Phase A with its cost explained via survivors not garbage, (2) the Phase B transition where Mark Compact starts appearing and why the sliding window caused it, (3) one sentence on what would go wrong in Phase C if remembered sets didn't exist. If your Phase B genuinely shifts work from minor to major GC and you can explain the shift mechanistically, you own this rung.

Pitfalls.
Tuning for "fewer GCs" instead of cheaper GCs. Minor GC count is nearly meaningless; a thousand scavenges of a nearly dead nursery cost less than ten scavenges with high survival. The metric that matters is survivors/promoted bytes per scavenge and total pause time, not event count.
The medium lived object trap. Objects that live "a few seconds", per request caches, sliding windows, promise chains under load, buffered batches, are the generational worst case: copied by scavenges, promoted, then dead in old space awaiting a major GC. If your profile is dominated by these, generational machinery is actively working against you; restructure (reuse, right size the window) or resize the nursery so they die young.
Assuming a scavenge scans old space. It doesn't, that's the entire point, and this misunderstanding breaks your mental model of costs. Minor GC cost is (young survivors + remembered set size), full stop. An enormous but quiet old generation is nearly free at scavenge time.
Forgetting the write barrier is a mutator cost. Generational GC taxes every pointer store into the heap, GC running or not. It's cheap (a shift and a store, for a card table) but it's not zero, and it's one reason "GC overhead" can't be measured by pause times alone. Pointer store heavy code (building large linked structures rooted in old space) pays it hardest, and also bloats the remembered set.
Believing promotion is reversible. Once tenured, an object is old space's problem until a major GC, even if it dies a millisecond later. Premature promotion isn't self correcting; it's a debt paid at major GC prices. Watch survivor space overflow in particular, it promotes regardless of age.
Nepotism blindness. Dead old objects' remembered set entries keep young garbage alive and can even get it promoted. If you see young objects surviving that "nothing should reference," check whether the referent is a dead but uncollected old object, the fix is a major GC or nulling the field when you're done with it, not a hunt for a phantom root.
Porting intuitions across runtimes without checking. Go has no generations; Erlang's BEAM has per process heaps that change the arithmetic entirely; CPython's "generations" are tiers of its cycle detector, not copying nurseries. "Generational" names a strategy, and each runtime's bet differs, verify before you tune.

Terms used.
Weak generational hypothesis, the empirical claim that most objects become unreachable shortly after allocation; the statistical foundation of generational GC.
Strong generational hypothesis, the shakier claim that older objects are ever less likely to die; not relied on by real designs.
Nursery / young generation / new space, the small region where new objects are allocated and which is collected frequently by copying.
Eden / survivor spaces, HotSpot's subdivision of the young generation: fresh allocations in eden, scavenge survivors ping pong between two survivor spaces until tenured.
Scavenge / minor GC, a collection of the young generation only, typically a (parallel) copying collection.
Major GC / full GC, a collection that processes the old generation (terminology varies per runtime on whether "full" includes the nursery).
Promotion / tenuring, moving an object that has survived enough minor GCs into the old generation.
Tenuring threshold / object age, the per object survival counter and the cutoff at which the next scavenge promotes instead of copies.
Pre tenuring, allocating directly into old space (or a large object space) for objects expected or too big to belong in the nursery.
TLAB (thread local allocation buffer), a per thread chunk of the nursery enabling synchronization free bump pointer allocation.
Write barrier, compiler inserted code on pointer stores that performs GC bookkeeping; here, recording old to young pointers.
Remembered set, the collector's record of old generation locations that may hold pointers into the young generation; used as extra scavenge roots.
Card table, a coarse remembered set implementation: old space divided into fixed size cards with a dirty byte per card, marked unconditionally by the barrier.
Forwarding pointer, the address left at an evacuated object's old location so other references can be updated to its new home.
Nepotism, dead old objects whose stale remembered set entries keep young garbage alive (and possibly promoted) until a major GC clears them.
Premature promotion, medium lived objects tenured shortly before dying, converting cheap young garbage into expensive old gen garbage.

Going deeper.
Jones, Hosking & Moss, The Garbage Collection Handbook, Chapter 9 ("Generational garbage collection") is the definitive treatment: hypotheses, promotion policies, remembered set design space, card marking, and nepotism, with the field's evidence attached.
David Ungar, "Generation Scavenging: A Non disruptive High Performance Storage Reclamation Algorithm" (1984), the foundational paper; short, readable, and the origin of the nursery/scavenger vocabulary. Lieberman & Hewitt's earlier "A real time garbage collector based on the lifetimes of objects" (CACM 1983) is the other root of the family tree.
V8 blog: "Trash talk: the Orinoco garbage collector" (Peter Marshall), the best short public description of a production scavenger: semispaces, parallel scavenging, promotion, and where the minor/major split sits in V8. The follow up "Minor Mark Sweep" post documents V8's evolution away from pure copying for the young generation.
HotSpot GC tuning documentation (Oracle, "HotSpot Virtual Machine Garbage Collection Tuning Guide"), the practical vocabulary of eden/survivor/tenured, tenuring thresholds, and generation sizing, straight from the source.
Andrew Appel, "Simple Generational Garbage Collection and Fast Allocation" (1989), a compact classic making the cost argument for cheap nursery allocation quantitative.

Check yourself.
State the weak generational hypothesis. Why does it make a copying collector, specifically, the natural choice for the nursery?
Walk through what happens during a scavenge to (a) a dead nursery object, (b) a live young object referenced from a stack frame, (c) a live young object referenced only from a field of an old space object.
Why can't a minor GC just use stacks and globals as its roots? Describe the failure concretely, and name the two mechanisms that fix it and how they differ in precision.
Your service shows frequent major GCs but low steady state old gen usage after each one. What does that pattern suggest about object lifetimes, and which two levers would you consider first?
Why is it acceptable for a remembered set to contain stale entries but catastrophic for it to miss one? What GC oddity do the stale entries cause?

Answers
Most objects become unreachable soon after allocation. Copying collector cost is proportional to live data only, so a space where almost everything is dead at collection time is nearly free to collect: copy the few survivors, reset the bump pointer, and never touch the garbage. The hypothesis guarantees exactly that low survival condition in a small, frequently collected nursery.
(a) Never visited at all; its memory is reclaimed implicitly when the bump pointer resets, cost zero. (b) Found from the stack root, copied to to space (or promoted if past the age threshold), a forwarding pointer left behind, and the stack slot updated to the new address. (c) Found only via the remembered set, the write barrier recorded the old object's field when the store happened; the scavenger treats that slot as a root, copies the young object, and updates the old object's field to the new address.
Because reachability crosses generation boundaries: a young object may be reachable only through an old object's field. With stack/global roots alone, the scavenger would miss it, conclude it's dead, and recycle its memory while the old object still points at it, a dangling pointer into reused memory, i.e., heap corruption. Fixes: exact slot recording remembered sets (precise slots; cheaper scavenge scans, costlier barrier/bookkeeping) vs card tables (coarse dirty byte per fixed size chunk of old space; near free unconditional barrier, but scavenge must rescan whole dirty cards).
Objects are being promoted and then dying, the medium lived pattern (premature promotion), since old space repeatedly fills with data that a major GC then mostly clears. First levers: grow the nursery / raise the tenuring threshold so those objects get time to die young, and reduce medium lived churn at the source (reuse, right size windows/caches). Growing old space merely spaces out the majors without fixing the flow.
Stale entries only cost scan time, the scavenger checks the slot, finds no young pointer (or a dead referent it can't know is dead), and moves on; correctness is safe under over approximation. A missing entry means a live young object is invisible to the scavenge and gets collected, a memory safety bug. The oddity stale entries cause is nepotism: slots in dead but uncollected old objects keep young garbage alive, and can even promote it, until a major GC removes the dead referrer.

TL;DR.
Weak generational hypothesis: most objects die young, an empirical bet, not a law, and the entire justification for generational design.
Split the heap by age: a small nursery collected constantly, a big old generation collected rarely.
Nursery allocation is a bump pointer (plus TLABs per thread), cheaper than malloc.
A scavenge (minor GC) copies only survivors to to space and reclaims everything else by resetting a pointer; garbage costs nothing because it's never touched.
Survivors that keep surviving are promoted to old space (age threshold; overflow and oversized objects promote/pre tenure early); promotion is one way, so premature promotion is a real cost.
Minor GC cost ∝ survivors; major GC cost ∝ live old data, generational GC makes big pauses rarer, not smaller (Lessons 6 7 handle smaller).
Old to young pointers would be missed by nursery only tracing, so a write barrier on pointer stores records them in a remembered set (precise slots) or card table (coarse dirty bytes), which become extra scavenge roots.
Remembered sets may over approximate (stale entries becomes nepotism, mildly wasteful) but must never under approximate (missed entry becomes collected live object becomes corruption).
Worst case: medium lived objects, copied, promoted, then dead, paying every cost in the system.
Real world: V8 and HotSpot are generational to the bone; Go famously isn't (escape analysis + stack allocation instead); "generational" is a strategy each runtime bets on differently.


Part 10. Tricolor And Write Barriers.

Tricolor Marking and Write Barriers.
How a collector can mark the heap in small slices while your program keeps mutating it, and the one bookkeeping trick (the write barrier) that keeps live objects from vanishing.

Tier: 6/10 Incremental Marking and Barriers Lesson handle:

Intuition.

Imagine you're taking inventory in a warehouse that never closes.

You walk the aisles with a clipboard, checking off every box that's connected, by string, say, to the front office. Checked boxes get a black sticker. Boxes you've found but whose strings you haven't followed yet get a gray sticker. Everything else is unstickered, white. When you finish, every white box goes in the dumpster, because nothing reachable led to it.

If the warehouse were closed, this would be trivial: freeze everything, walk the strings, done. That's the stop the world marking you met in lesson 4. But the warehouse is open. Workers keep moving strings around while you're walking.

Here's the nightmare scenario. You've already black stickered box A, you're done with it, you'll never look at it again. A worker now ties a string from A to a white box W. Then, before you get there, the same worker cuts the only other string leading to W, the one from a gray box you hadn't processed yet. Now W is genuinely reachable (A points to it), but from your point of view it's invisible: you'll never revisit A, and no gray box leads to W anymore. At the end of your walk, W is still white. You throw away a box that's in use.

That's the whole problem of incremental and concurrent marking in one image. The fix is not to re walk everything (that defeats the purpose) but to make the workers participate: every time a worker ties or cuts a string, they do one tiny extra step, like slapping a gray sticker on the box involved, so the inventory can never miss a live box. That tiny extra step, compiled into every pointer write your program performs, is the write barrier.

What's actually happening.

Why we're slicing the mark phase at all.

Lesson 4 left you with a hard constraint: a full mark of the heap takes time proportional to the live set, and doing it in one stop the world pause means pauses grow with your heap. Lesson 5's generational trick shrinks most pauses by collecting only the nursery, but the old generation still needs full marks eventually, and on multi gigabyte heaps a monolithic old gen mark is exactly the multi hundred millisecond pause that pages you at 3 a.m.

The escape is to split marking into many small increments interleaved with the running program (incremental marking), or to run it on other threads entirely while the program executes (concurrent marking, lesson 7's territory). Either way, you've created a new problem class: the mutator, GC literature's name for your actual program, the thing that mutates the object graph, is changing the graph out from under the collector mid traversal. The tricolor abstraction is the framework for reasoning precisely about when that's safe and when it isn't.

The tricolor abstraction.

The abstraction comes from Dijkstra, Lamport, and colleagues' classic work on "on the fly" garbage collection in the 1970s. Every object in the heap is, conceptually, one of three colors:
White, not yet visited. At the end of marking, white means garbage. Every object starts white when a marking cycle begins.
Gray, visited, but its outgoing pointers have not all been scanned yet. Gray objects are the collector's work list: the frontier of the traversal.
Black, visited and fully scanned. The collector is done with this object and will not look at it again this cycle.

Marking is then just this loop:
Color the roots gray (stack slots, globals, registers, lesson 2's root set).
While any gray object exists: pick one, scan its fields, color every white object it points to gray, then color the object itself black.
When the gray set is empty, marking is complete. Black = live, white = garbage. Reclaim white.

Note what the colors are physically. There is no color byte on your objects in most runtimes. "Black" is typically a set mark bit plus "not on the work list." "Gray" is a set mark bit plus "on the work list" (a mark stack or work stealing deque). "White" is a clear mark bit. The colors are a way of talking about mark state, not usually a literal field.

Every object marches one way through white becomes gray becomes black; whatever is still white when the gray set empties is garbage.

Two properties make this loop correct in the stop the world case:
Monotonicity: objects only darken. White becomes gray becomes black, never backward (within one cycle).
The no skip rule: an object goes black only after all its referents are at least gray.

Together they give you the invariant that matters:
A black object never points directly to a white object.

This is the strong tricolor invariant. If it holds when the gray set drains, then every live object was discovered: any path from a root to a live object must pass through the frontier, and the frontier isn't allowed to skip anything. In a stop the world mark, the invariant holds for free, nothing is mutating the graph, so the only pointer color combinations that exist are the ones the traversal itself creates, and the traversal never creates black becomes white edges.

How the mutator breaks it.

Now interleave the mutator. Between any two marking increments, your program runs arbitrary code: it allocates, it writes pointers into fields, it overwrites pointers. Pointer writes are the dangerous part, and there is exactly one shape of disaster.

For the collector to lose a live object, to finish marking with a reachable object still white, both of the following must happen during the same marking cycle (this two condition formulation is the standard one in Jones, Hosking, and Moss's Garbage Collection Handbook):
The mutator stores a pointer to a white object into a black object (creating a black becomes white edge the collector will never see, because it's done with black objects), and
The mutator destroys every path from a gray object to that white object (so the frontier can never reach it either).

If only (1) happens, you're fine: some gray object still leads to the white object, and the traversal will find it through that path. If only (2) happens, you're also fine: the white object's only reference now lives in a black object, wait, no, if (1) didn't happen, then after (2) the object is simply unreachable, and collecting it is correct. It takes the conjunction: hidden behind black, and cut off from gray.

Here's the concrete failure, the same one from the warehouse, in object terms:

Two ordinary pointer writes between marking increments hide a live object from the collector forever, this is the lost object problem, and it's a use after free factory.

Notice the asymmetry with a plain data race: this isn't corruption from unsynchronized access to one word. Each individual operation is perfectly well formed. The bug is semantic, the collector's snapshot of "what's reachable" silently diverged from reality, and the symptom (freeing a live object, then something else reusing that memory) surfaces arbitrarily far from the cause. This is why incremental collectors that get barriers wrong produce some of the most miserable bugs in systems programming.

And note what the mutator did not need: no allocation, no exotic operation., two of the most common statements in any program. You cannot forbid these. You have to instrument them.

Write barriers: making the mutator cooperate.

A write barrier is a small piece of code the compiler (or interpreter) emits alongside every pointer store into the heap. Its job is to make one of the two disaster conditions impossible. Since the disaster needs both conditions, killing either one restores correctness, and that choice gives you the two classic barrier families.

Family 1: Insertion barriers (incremental update), attack condition (1).
Don't let a black becomes white pointer survive unnoticed. When the mutator writes a pointer, the barrier checks the colors involved and re grays something:
Dijkstra style barrier: on, if target is white, shade it gray. Now the "hidden" object is on the work list; it can't be missed. This directly maintains the strong tricolor invariant, a black becomes white edge never exists for more than an instant.
Steele style barrier: on the same write, if obj is black and target is white, revert obj to gray so the collector rescans it. Same invariant, restored from the other end; it's more precise (the collector re derives what's actually reachable from obj at rescan time, so less over marking) at the cost of rescanning work.

These are called incremental update because the collector's view is incrementally patched to track new pointers as they're installed: objects that become reachable mid cycle get marked. V8's incremental marker uses a Dijkstra style insertion barrier, and Go's collector used a pure Dijkstra insertion barrier before Go 1.8.
Family 2: Deletion barriers (snapshot at the beginning, SATB), attack condition (2).
Don't let the last gray reachable path to a white object be destroyed silently. The Yuasa style barrier fires on the overwrite: on, before installing the new value, look at the old value being overwritten, if it's white, shade it gray. Now cutting the string can't hide anything: the thing the string used to lead to gets stickered at the moment of the cut.

The net effect is that everything reachable at the moment marking started stays marked, hence "snapshot at the beginning." The collector logically marks the object graph as it existed at cycle start, plus everything allocated during the cycle (new objects are typically allocated black or gray during marking, "allocate black", so they can't be swept this cycle either).

Deletion barriers maintain a relaxed invariant, the weak tricolor invariant: black becomes white pointers are allowed to exist, provided every white object pointed to by black is still reachable from some gray object through a chain of white objects. The Yuasa barrier guarantees exactly that proviso, no gray to white path is ever destroyed without the white side being shaded, so the conjunction of disaster conditions still can't occur.

The two families have a real tradeoff, which is why both survive in production collectors:

(Lesson 7 picks this table back up in the fully concurrent setting, where floating garbage and termination get more interesting.)

One production wrinkle worth knowing now because it beautifully illustrates why the theory matters: roots are the loophole in both families. Stacks and registers are written far too often to barrier every write, nobody instruments mov into a register. So collectors treat stacks specially. With a pure insertion barrier, a mutator can launder a white pointer through an unbarriered stack slot: load W's address into a local, null out the heap pointer (no insertion barrier fires on the null store in Dijkstra's scheme, nothing new is being inserted. actually the overwrite of a heap pointer with a stack held copy is the issue: the only heap copy is gone, and the surviving reference lives in an unscanned register). The classic fix is to rescan stacks at the end of marking inside a short stop the world pause, which is exactly what pre 1.8 Go did, and that rescan was its dominant pause contributor on programs with many goroutine stacks. Go 1.8 introduced the hybrid write barrier (designed by Austin Clements and Rick Hudson): a Yuasa style deletion barrier combined with Dijkstra style shading of the incoming value, plus the rule that stacks that have been scanned allocate/write "black." The combination removes the need for the end of cycle stack rescan entirely, which is a large part of how Go got its pauses reliably into the sub millisecond range. You don't need to memorize the hybrid barrier's exact shading rule; you should remember the shape of the story: barrier design choices trade barrier cost against rescan/termination cost, and the root set is always the negotiated exception.

What barriers cost, and where they hide.

A write barrier is a tax on every heap pointer store your program executes, forever, whether or not a GC cycle is running. Runtimes work hard to shrink it:
Conditional activation: most collectors only need the tricolor barrier during marking. V8, for instance, compiles the barrier with a fast path check so that outside of incremental marking it does (almost) nothing beyond the generational bookkeeping. (Remember from lesson 5: the generational write barrier, recording old becomes young pointers in remembered sets or card tables, is a separate, always on barrier. Real runtimes often fold both jobs into one emitted code sequence.)
Filtering: barriers skip stores of null, stores of immediates (small integers encoded in the pointer, like V8's Smis), and stores into objects the runtime can prove are already appropriately colored.
Buffering: rather than doing marking work inline, many barriers just log the pointer into a thread local buffer (G1 calls these SATB buffers) that GC threads drain later. The mutator's inline cost is a couple of loads, a predictable branch, and occasionally a buffer append.

The costs are real but modest in well engineered runtimes, typically low single digit percent throughput in the folklore, though the honest number is workload dependent and you should measure rather than quote. The important asymmetry: read barriers (instrumenting every pointer load) are far more expensive as loads vastly outnumber stores, which is why most collectors in this lesson's lineage avoid them, and why ZGC's cheap "load barrier via pointer coloring" trick (lesson 8) was such a big deal.
Common misconception: "The write barrier is a lock" or "barriers make my writes atomic." No. A write barrier is not synchronization and provides none; it's a bookkeeping side effect, shade an object, append to a buffer, attached to the store. Ordinary data races in your program are just as racy with a GC barrier present. Conversely, GC barriers are also not memory barriers (fences) in the CPU sense, despite the miserable name collision; a concurrent collector may additionally need fences, but that's a separate mechanism solving a separate problem.

Termination: how does marking ever finish?.

One subtlety worth planting now: with an insertion barrier, the mutator keeps re graying objects, so the gray set can keep refilling while the collector tries to drain it. Incremental collectors handle this by making marking pace itself against allocation (do k units of marking work per n bytes allocated, V8 does this inside allocation slow paths) and by finishing the final drain, plus any root rescans, inside a short pause where the mutator can't interfere (V8's "finalization" pause at the end of incremental marking). SATB collectors have an easier termination story, the snapshot is fixed, so the work is bounded by the cycle start heap plus allocations, at the price of floating garbage. Lesson 7 develops this into the full pacing versus allocation arms race.

The workflow (copy this).

When you need to reason about any incremental/concurrent marking scheme, reading a runtime's source, evaluating a blog post's claims, debugging a suspected GC bug in a runtime you're hacking on, run this checklist:
Assign colors. For the mechanism described, identify what physically constitutes white, gray, and black. (Mark bit? Presence on a work list? Position relative to a scan pointer? Region metadata?) If you can't point at the gray set, you don't understand the collector yet.
State the invariant it claims. Strong (no black becomes white edges, ever) or weak (black becomes white allowed if a gray becomes. becomes white path guards it)? Every correct scheme maintains one of these or something provably equivalent.
Attack it with the two condition test. Try to construct a mutator interleaving where (1) a white object's reference gets stored into a black object AND (2) all gray reachable paths to it are destroyed. Walk pointer write by pointer write. If you can build the interleaving, the scheme is broken; if the barrier provably blocks one condition on every interleaving, it's sound.
Probe the root loophole. Stacks and registers are almost never barriered. Ask: can a white pointer survive only in a stack slot or register while its heap copies are destroyed? What closes the hole, end of mark stack rescan, per stack scan state with black allocation, or a deletion barrier making the question moot?
Check termination and pacing. Can the mutator re gray faster than the collector drains? What bounds the cycle, snapshot fixity (SATB), a pacing formula tying mark work to allocation, or a final stop the world drain?
Price the barrier. What runs on every store when marking is off? When it's on? Is the slow path inline or buffered? This is where the throughput tax lives.

Steps 3 and 4 are the ones that catch real bugs. Published, deployed collectors have shipped barrier holes that this exact adversarial interleaving exercise finds.

Produce the artifact.

Build a tricolor marking simulator with a pluggable write barrier, and use it to demonstrate the lost object bug and both classic fixes. This is the rare GC concept you can fully reproduce in 150 lines with no runtime hacking.

Spec (any language; JS/Python are fine):
Model a heap as objects with identity and a list of pointer fields, plus a designated root set. Give every object a color field.
Implement markStep: pop one gray object, shade its white referents gray, blacken it. Implement markDone = gray set empty, and sweep = delete all white objects (record which).
Implement mutator operations and a barrier hook: called on every write. Ship three barrier implementations:
none, do nothing;
dijkstra, if newValue is white, shade it gray;
yuasa, if oldValue is white, shade it gray.
Script the killer interleaving from this lesson: build and; run mark steps until A is black and B is gray; then followed by; finish marking; sweep.
Produce a table (printed or markdown) of: with none, W is swept while reachable (print the reachability check that proves the bug); with dijkstra and with yuasa, W survives. Then add one more scenario showing the cost difference: an object that dies mid cycle ( with no re linking), show that Yuasa retains it until next cycle (floating garbage) while Dijkstra with no store lets it die this cycle.

Done when: the no barrier run demonstrably frees a reachable object, both barriers demonstrably prevent it, and your floating garbage scenario shows the SATB retention effect. Keep the script; lesson 7 extends this mental model to concurrent termination, and lesson 8's runtime tour will keep referring back to "which barrier is this?"

Pitfalls.
Assuming the colors are stored per object as an enum. They're usually a mark bit plus work list membership. This matters when reading runtime source: you'll search for "gray" and find a deque instead. (Go's heap tracks mark bits in separate bitmaps; "gray" = marked + on a work buffer.)
Thinking one bad pointer write is enough to lose an object. It takes the conjunction, hide behind black and cut from gray. People "fix" hypothetical single condition scenarios with unnecessary barrier work, or conversely fail to see a real bug because each individual write looked harmless.
Conflating GC write barriers with CPU memory barriers. Same word, unrelated mechanisms. A GC write barrier is bookkeeping code; a memory barrier is an ordering fence. Concurrent collectors may need both, separately.
Conflating the tricolor barrier with the generational barrier. Lesson 5's remembered set barrier records old becomes young pointers and is typically always on; the tricolor barrier protects marking and is typically active only during a cycle. Runtimes fuse them in one code sequence, which makes them easy to mistake for one mechanism.
Forgetting the roots. Stack and register writes are unbarriered in essentially every production design. Any correctness argument that doesn't explicitly account for pointers living only in stacks/registers is incomplete, this exact gap is what forced Go's stack rescans and motivated the 1.8 hybrid barrier.
Believing "incremental" means "no pauses." Incremental marking still typically needs pauses: a start of cycle pause to snapshot roots, and a finalization pause to drain the last gray objects and rescan what needs rescanning. The point is bounding pause length, not eliminating pauses.
Treating floating garbage as a bug. Under SATB, objects that die mid cycle surviving until the next cycle is the designed in cost of the snapshot, not a leak. It's only a problem when cycle times are long and death rates are high, a tuning concern, not a correctness one.

Terms used.
Mutator, the application program, viewed from the GC's perspective as the thing mutating the object graph.
Tricolor abstraction, modeling mark state as white (unvisited), gray (visited, not fully scanned), black (fully scanned).
Gray set / mark work list, the collection of gray objects; the traversal frontier, physically a mark stack or deque.
Strong tricolor invariant, no black object ever points to a white object.
Weak tricolor invariant, black becomes white pointers may exist only while some gray object still reaches that white object via white paths.
Lost object problem, a reachable object remaining white at end of mark because the mutator hid it behind black and cut it off from gray.
Write barrier, code emitted on every heap pointer store that does GC bookkeeping to preserve a tricolor invariant.
Insertion barrier (incremental update), barrier acting on the newly written pointer (Dijkstra: shade target; Steele: revert source to gray).
Deletion barrier (Yuasa), barrier acting on the overwritten old pointer: shade it if white.
Snapshot at the beginning (SATB), the marking discipline a deletion barrier produces: everything reachable at cycle start stays live this cycle.
Floating garbage, objects that die during a cycle but are retained until the next one (inherent to SATB; possible under insertion barriers too).
Allocate black, coloring objects allocated during marking as already marked so they can't be swept this cycle.
Hybrid write barrier, Go 1.8's combination of deletion barrier plus shading of the incoming value, eliminating end of mark stack rescans.
Stack rescan, re scanning mutator stacks at end of mark to close the unbarriered root loophole under pure insertion barriers.

Going deeper.
Jones, Hosking, and Moss, The Garbage Collection Handbook, chapter 15 ("Incremental and concurrent collection") is the definitive treatment of the tricolor abstraction, the two disaster conditions, and the full taxonomy of barrier variants (Dijkstra, Steele, Yuasa, Boehm, and more).
Dijkstra, Lamport, Martin, Scholten, and Steffens, "On the Fly Garbage Collection: An Exercise in Cooperation" (CACM, 1978), the paper that introduced the tricolor formulation and the insertion barrier; also a landmark in reasoning about fine grained concurrency, and famously subtle (early versions of the algorithm had bugs that formal scrutiny caught).
Yuasa, "Real Time Garbage Collection on General Purpose Machines" (Journal of Systems and Software, 1990), the origin of the snapshot at the beginning deletion barrier.
Go proposal: "Eliminate STW stack re scanning" (Clements and Hudson, 2016), the design document for Go's hybrid write barrier; a wonderfully readable real world case study of exactly this lesson's tradeoffs. In the Go repo under.
V8 blog, "Trash talk: the Orinoco garbage collector" (Degenbaev et al., 2019), describes V8's incremental marking, its write barrier, and how marking work is paced against allocation.
Wilson, "Uniprocessor Garbage Collection Techniques" (1992 survey), older but exceptionally clear on incremental update vs snapshot barriers and their conservatism tradeoffs.

Check yourself.
State the strong tricolor invariant and explain, in one or two sentences, why marking is correct if it holds when the gray set drains.
What are the two conditions that must both occur for the collector to lose a live object? Give the two line mutator code sequence that realizes them.
A Dijkstra insertion barrier and a Yuasa deletion barrier each block one of those two conditions. Which blocks which, and what does each barrier physically do on?
Why do pure insertion barrier collectors need to rescan stacks (or do something equivalent) before finishing marking, and how did Go 1.8 eliminate that rescan?
Under an SATB collector, an object becomes unreachable halfway through the marking cycle. What happens to it, what is this phenomenon called, and is it a correctness bug?

Answers
Strong invariant: no black object ever points to a white object. If it holds at drain time, then every reachable but unmarked (white) object would have to be reachable from a root or black object without passing through gray, impossible, since roots were grayed and black objects have no white referents. So all live objects are non white, and sweeping white is safe.
(1) A pointer to a white object is stored into a black object, and (2) every path from a gray object to that white object is destroyed, within the same cycle. (A black, W white) followed by (B gray, holder of the last other path to W).
Dijkstra blocks condition (1): on the write, if target is white, shade it gray, so no unnoticed black becomes white edge survives. Yuasa blocks condition (2): before overwriting, if the old value is white, shade it gray, so no gray becomes white path is destroyed silently.
Stack and register writes are not barriered, so the mutator can keep the only reference to a white object in a stack slot while destroying all barriered heap copies; the insertion barrier never fires for the stack write, so the object stays hidden until a final stack rescan finds it. Go 1.8's hybrid write barrier (Yuasa style deletion barrier plus Dijkstra style shading of the incoming value, with scanned stacks writing/allocating black) makes it impossible for a stack to hide the sole reference to a white object, removing the end of cycle rescan.
It stays marked and survives the cycle, because SATB guarantees everything reachable at cycle start is retained; it's reclaimed in a later cycle. This retained but dead memory is floating garbage, a designed in efficiency cost of the snapshot discipline, not a correctness bug.

TL;DR.
Incremental/concurrent marking interleaves the collector with a running mutator, so the object graph mutates mid traversal; the tricolor abstraction (white = unvisited, gray = frontier/work list, black = done) is the standard framework for reasoning about when that's safe.
Marking = gray the roots, repeatedly scan a gray object's fields (whitening referents to gray) and blacken it; when gray is empty, white is garbage.
Correctness hinges on an invariant: strong = no black becomes white pointer exists; weak = black becomes white allowed only while a gray becomes. becomes white path still guards the white object.
Losing a live object requires both: a white object's reference stored into a black object, and destruction of every gray reachable path to it. Two ordinary pointer writes suffice.
Write barriers instrument every heap pointer store to kill one condition: insertion barriers (Dijkstra shades the new target; Steele re grays the source) kill condition 1 and maintain the strong invariant; deletion barriers (Yuasa shades the overwritten old value) kill condition 2 and yield snapshot at the beginning semantics.
SATB's price is floating garbage (mid cycle deaths survive until next cycle) but easier termination; insertion barriers collect fresher garbage but face re graying and need end of mark rescans.
Stacks and registers are unbarriered, the perennial loophole; pure insertion barrier designs close it with stop the world stack rescans, and Go 1.8's hybrid (deletion + insertion) barrier eliminated the rescan.
GC write barriers are bookkeeping, not synchronization and not CPU fences; they're filtered, buffered, and mostly dormant outside marking, and are distinct from (but often fused with) lesson 5's generational barrier.
"Incremental" bounds pause length, it doesn't eliminate pauses: cycles still start and finish with short stop the world steps.


Part 11. Concurrent Collection.

Concurrent and Parallel Collection.
How collectors moved off the critical path: marking and sweeping on other threads while your program runs, the two barrier philosophies (snapshot at the beginning vs incremental update) that make it safe, and why "pauseless" collectors still stop the world.

Tier: 7/10 Concurrent Collection Lesson handle:

Intuition.

The handle for this rung: concurrent GC is repainting the office while everyone keeps working, you'll repaint a few walls people just dirtied (floating garbage), but nobody has to go home.

Unpack that. A stop the world collector sends everyone home, repaints, and lets them back in, clean result, but the whole office loses an afternoon. Lesson 6's incremental collector paints in fifteen minute bursts between meetings: nobody loses a whole afternoon, but everyone still stops repeatedly, and the total interruption is roughly the same paint job chopped up and handed back to the same people.

A concurrent collector hires a separate painting crew. The workers keep working; the painters paint around them. This is a genuinely different deal, and it has three consequences the metaphor captures precisely:
Somebody has to coordinate. A painter and a worker can't touch the same wall at the same instant without rules. In GC terms: the mutator and the collector race on the same object graph, and the write barrier, now doing double duty, is the coordination protocol.
You'll do some wasted work. A worker scuffs a wall the painters already finished. The painters won't circle back this pass; the scuff waits for the next repaint. In GC terms: objects that die after marking has passed them survive until the next cycle. That's floating garbage, and it's not a bug, it's the rent you pay for concurrency.
You still need everyone to hold still occasionally. Even the best crew needs the office empty for a few minutes to photograph the layout before starting and to do a final walkthrough at the end. In GC terms: even "concurrent" and "pauseless" collectors take brief stop the world pauses at cycle boundaries. The engineering achievement is making those pauses short and, critically, independent of heap size, not making them vanish.

And one consequence the metaphor almost hides: the painters must keep up. If workers dirty walls faster than the crew paints, the building degrades no matter how clever the schedule. A concurrent collector that falls behind the allocation rate runs out of free memory mid cycle, and then it has no choice but to stop everything and finish the old way. Pacing the collector against the allocation rate is where concurrent GC stops being an algorithms problem and becomes a control systems problem.

What's actually happening.

Parallel vs incremental vs concurrent, who runs, and when.

These three words get muddled constantly, including in vendor documentation. They answer two different questions: is the mutator running during collection work? and how many threads do collection work?

Parallel and concurrent are orthogonal axes, parallel means many GC threads, concurrent means GC work overlaps mutator execution, and real collectors mix both.

The combinations matter because production collectors are hybrids. A modern collector might use a parallel stop the world scavenge for the nursery (many GC threads, mutator paused, nursery pauses are short anyway, and copying collection is awkward to run under a racing mutator), concurrent marking for the old generation (dedicated GC threads racing the mutator), and incremental marking steps on the mutator's own thread as a helper when the dedicated threads fall behind. When V8's team described the Orinoco project on the V8 blog, the goal was exactly this blend, a mostly parallel and concurrent collector, taking the pieces of the old monolithic pause and moving each one off the main thread by whatever technique fit it. You'll meet the specific machines (Orinoco, G1, ZGC, Go's collector) in lesson 8; this lesson is the parts catalog they're all built from.

One distinction worth pinning down for reading papers: on the fly collection, in the literature (the Jones/Hosking/Moss Handbook uses it this way), means mutator threads are never all stopped simultaneously, the collector reaches agreement with them one at a time via "ragged" handshakes. Most collectors billed as concurrent still have at least one instant where every mutator thread is simultaneously paused. In casual usage, "concurrent" covers the whole family.

The anatomy of a concurrent cycle.

A concurrent mark sweep cycle, in its classic shape, looks like this. This is the skeleton behind the JVM's historical CMS collector, Go's collector, and the concurrent marking phase of G1, ZGC, Shenandoah, and V8's major GC, details differ per runtime, the skeleton doesn't.

The mutator only stops at the two thin bookends, root scanning and termination, while the heavy tracing and sweeping happen alongside it.

Walk the phases:

Phase 1, initial mark (stop the world). The collector needs a consistent starting point: the root set. Stacks and registers are being mutated constantly and (in most runtimes) have no write barriers on them, barriering every local variable write would be ruinous. So the collector briefly stops all mutator threads, scans their stacks, registers, and globals, and grays the directly referenced objects. This pause is proportional to the root set (stack depths, number of threads, globals), not to the heap, which is why it can stay short even on enormous heaps.

Phase 2, concurrent mark. Dedicated GC threads drain the gray work list exactly as in lesson 6's loop, pick a gray object, scan its fields, gray its white referents, blacken it, while the mutator runs at full speed with write barriers active. Everything you learned about the tricolor invariant applies, with one escalation: in lesson 6 the mutator and collector took turns; now they genuinely race. That means the gray work list must be a thread safe structure (typically per thread mark stacks or deques with work stealing, so multiple marking threads can also parallelize among themselves), and the barrier's records must be safely visible to marking threads. The correctness argument is the same tricolor argument, which is why lesson 6 came first.

Phase 3, final mark / remark (stop the world). Marking cannot terminate while the mutator keeps generating barrier work: every pointer write may add to the collector's to do pile, so "the gray set is empty" is a moving target. Concurrent collectors resolve this with a second brief pause: stop the mutators, process whatever backlog the barriers accumulated, rescan the roots (which have changed since phase 1, stacks are unbarriered), and drain the gray set to empty with no one adding to it. Now white really means unreachable at the relevant moment, and the cycle can move on. Much of concurrent GC engineering is about keeping this pause small, doing as much barrier backlog processing concurrently as possible so the final pause is just a short confirmation, not a catch up marathon.

Phase 4, concurrent sweep. Sweeping is the easy phase to make concurrent, because sweeping only touches white objects, objects the mutator, by definition of the just finished mark, cannot reach and therefore cannot touch. The GC threads walk the heap returning white space to free lists while the mutator runs. The one coordination point is the allocator: the mutator is allocating from the same free lists the sweeper is refilling, so the allocator and sweeper synchronize (or the allocator sweeps a chunk itself on demand, "lazy sweeping").

Note what this classic shape does not move objects. Concurrent compaction, relocating live objects while the mutator holds pointers to them, is a harder problem requiring read barriers or similar machinery, and it's the signature trick of collectors like ZGC and Shenandoah. Lesson 8 covers it; here, know that "concurrent mark sweep" is the baseline and "concurrent copying/compaction" is the advanced tier.

Two barrier philosophies: snapshot at the beginning vs incremental update.

Lesson 6 gave you the disaster condition: the collector loses a live object only if (1) a pointer to a white object is stored into a black object, and (2) all paths from gray objects to that white object are destroyed. A write barrier must prevent the conjunction. There are two schools, and they differ in which half of the conjunction they attack. This choice ripples through everything: how much floating garbage you get, what the termination pause looks like, and how newly allocated objects are treated.

Incremental update (attacks condition 1). When the mutator stores a pointer into an object, the barrier checks for the dangerous shape, a black object receiving a pointer to a white object, and repairs it, typically by graying the white target (Dijkstra style) or by re graying the black source so it gets rescanned (Steele style). The philosophy: keep the strong tricolor invariant true at all times. No black becomes white edge is ever allowed to persist.
Consequence for precision: an object that becomes unreachable during the cycle can still be collected in that cycle, as long as marking never reached it. Incremental update chases the current state of the graph, it collects more garbage per cycle.
Consequence for termination: the current graph keeps changing, so late barrier activity keeps feeding the gray set, and the final remark pause has real work to do. Historically, collectors in this family (the JVM's CMS was the canonical example) could see remark pauses grow when mutators were busy during the mark.

Snapshot at the beginning, SATB (attacks condition 2). The barrier fires when the mutator overwrites a pointer field, and it records the old value, the pointer that's about to be destroyed, graying that old target. The philosophy: promise to mark everything that was reachable at the instant the cycle began (the "snapshot"). Deletion is the only way a path from gray to a white object can be destroyed; if every deleted pointer's target gets grayed, no path in the snapshot is ever truly lost. Condition 2 becomes impossible, so the conjunction can't happen. This maintains what the literature calls the weak tricolor invariant: black becomes white edges are tolerated, as long as every white object reachable from black is also still reachable from some gray path, which SATB guarantees by construction, since the snapshot's paths are preserved in mark state form.
Consequence for precision: an object reachable at the snapshot but dropped mid cycle is still marked live this cycle. SATB systematically generates more floating garbage than incremental update.
Consequence for termination: the snapshot is a fixed target, nothing the mutator does can grow it. New pointer writes to already live objects don't create new marking obligations against the snapshot. Termination is cleaner, and the remark pause is more predictable. This predictability is why G1 chose SATB.
Consequence for allocation: objects allocated during the cycle didn't exist at the snapshot, so SATB collectors typically allocate them black (marked live), deferring any judgment to the next cycle. More floating garbage again, but simple and safe. ("Allocate black during marking" is common in incremental update collectors too, but in SATB it falls directly out of the snapshot logic.)

Incremental update guards what you INSERT (no hidden black becomes white edge); SATB guards what you DELETE (no snapshot path silently severed).

A useful mnemonic: incremental update is a pessimist about insertions, "that new edge might be hiding a live object behind black." SATB is a pessimist about deletions, "that edge you're cutting might be the last gray reachable path to something." Either pessimism alone breaks the disaster conjunction.

Real systems complicate the taxonomy, Go's collector, for instance, has used a hybrid barrier combining a deletion style barrier with an insertion style one, precisely to avoid rescanning mutator stacks at termination, but every design you'll meet is legible as a point on this axis once you know the two poles.

Floating garbage, the honest cost.

Define it precisely: floating garbage is memory that is unreachable by the end of a collection cycle but survives it anyway, to be reclaimed only in a later cycle.

Where it comes from, in increasing order of subtlety:
Died after marking passed it. Object X was live when the marker scanned it (blackened it), then the mutator dropped its last reference. Marking never revisits black. X survives the cycle. Every concurrent (and incremental) collector has this, unavoidable.
Allocated black during the cycle. Objects allocated mid cycle are typically marked live without evidence. Anything that dies before the cycle ends still survives it.
SATB's snapshot conservatism. Everything reachable at the snapshot is kept, even if dropped one instruction after the cycle began. This is category 1 generalized from "marking passed it" to "the snapshot included it," and it's why SATB floats more than incremental update.

Why you should care operationally: floating garbage inflates the apparent live set. Heap occupancy readings taken between cycles overstate true liveness; heap sizing must leave slack for it; and a heap usage graph in a concurrent GC runtime shows a sawtooth whose peaks include float. It is self correcting, the next cycle collects last cycle's float (its objects are white at the next cycle's start and nothing re marks them), so float is a one cycle lag, not a leak. But in a heap sized too tight, that lag is exactly the slack you don't have.
Common misconception: "A concurrent collector reclaims garbage faster than a stop the world collector, because it's always running." Backwards, on both counts. Per cycle, a concurrent collector reclaims less (floating garbage survives) and spends more total CPU doing it (barriers on every mutator pointer write, synchronization on the mark state, GC threads competing with the app for cores). What it buys is not speed or efficiency, it's the shape of the cost: paid smoothly alongside execution instead of in lumps of latency. Concurrent GC is a latency product purchased with throughput and memory. If all you care about is total work done per CPU hour, a batch job, stop the world parallel collection is usually the better bargain.

Safepoints, how you stop the world at all.

Everything above says "stop the mutator threads" as if that were a primitive. It isn't. You cannot preempt a thread at an arbitrary machine instruction and safely scan its stack: at a random instruction, the thread might be halfway through a pointer store, holding an object reference only in a register the runtime has no map for, or mid way through a barrier itself.

A safepoint is a program point where the runtime does have a complete, precise account of the thread's state, where every stack slot and register that holds a pointer is known (via compiler emitted stack maps / oop maps), and no GC sensitive operation is half finished. Compiled code is peppered with safepoint polls: cheap checks (a flag test, or a load from a page the runtime can make inaccessible so the poll traps) placed at method entries/exits and loop back edges. To stop the world, the runtime raises the flag; each thread runs until its next poll and parks itself; when all threads have parked, the world is stopped.

Two operational consequences worth carrying into lesson 9:
Time to safepoint is part of your pause, and it's governed by the slowest thread. The pause clock effectively starts when the flag goes up, but the work can't start until the last thread parks. A long running loop that the compiler didn't put a poll in (historically: certain counted loops), a thread stuck in a long runtime operation, or a page fault storm can make "a 1 ms pause" take much longer wall clock than the GC work itself. When you see mysterious pause outliers in production, "slow to reach safepoint" is a standard suspect, distinct from "GC did a lot of work."
Safepoints are why root scanning can be precise. The stack maps that exist at safepoints are what let the collector treat stacks as exact root sets (lesson 2) rather than conservatively guessing which words are pointers.

Threads executing native code (outside the managed runtime) are typically treated as already at safepoint, they can't touch the managed heap without going through a boundary that checks the flag on the way back in.

Why "concurrent" still means "briefly stopped".

Assemble the pieces and you can now answer the interview grade question: if the collector is concurrent, why does it pause at all? Because a handful of jobs are disproportionately painful to do under a racing mutator, and doing them in a short pause is the better trade:
Root set capture. Stacks and registers are unbarriered and mutate at machine speed. Scanning them under the mutator would require barriering local variable writes, a cost no mainstream runtime accepts wholesale. So: stop, scan, go. (Advanced designs shrink even this, e.g., scanning each thread's stack in its own tiny per thread pause, or Go's approach of treating stacks with extra barrier machinery, but some synchronization point per thread remains.)
Termination agreement. "Marking is finished" must be decided at an instant when no one is adding work. A brief pause makes that instant exist.
Phase flips. Turning barriers on and off, flipping allocation color, swapping which structures the allocator uses, these are global mode changes; every thread must observe them before anyone proceeds. Safepoints are the mechanism.

The measure of a concurrent collector is therefore not "does it pause", they all do, but what its pauses are proportional to. The stop the world classics of lesson 4 pause proportional to the live heap. The concurrent skeleton above pauses proportional to roots plus barrier backlog. The frontier designs of lesson 8 (ZGC class collectors) push pauses toward being proportional to essentially just thread count, which is what "sub millisecond pauses on a huge heap" actually means. Same trick every time: find what the pause scales with, and move that work out of the pause.

Pacing, racing the allocation rate.

A stop the world collector never worries about when to collect being a safety issue: run out of memory, collect, done. A concurrent collector has a genuinely new failure mode: it can lose the race. A cycle started at 70% heap occupancy takes real wall clock time to finish, and the mutator allocates throughout. If the heap fills before marking and sweeping complete, the collector must fall back to making the mutator wait, a full stop the world collection (the JVM's CMS called this a concurrent mode failure; in Go the pacer instead makes allocating goroutines do "mark assist" work, throttling allocation to help marking finish). Either way, the latency promise is broken precisely when the application is busiest, the worst possible moment.

So every concurrent collector contains a pacer: a feedback controller deciding when to start cycles and how hard to push them. Its inputs and levers:
Start trigger. Begin the cycle early enough that, at the current allocation rate, marking finishes before the heap fills. Start too late: concurrent mode failure. Start too early: cycles run back to back, burning CPU and generating float for no benefit. Runtimes expose this as a tunable (an occupancy threshold to initiate marking, or a target heap growth ratio like Go's GOGC), usually with adaptive estimation of allocation rate and marking speed layered on top.
GC CPU share. More marking threads finish sooner but steal cores from the app.
Mutator assists / throttling. If the mutator out allocates the collector, make allocation itself pay: each allocation performs a bit of marking work, proportional to how far behind the collector is. This closes the loop, the aggressor funds the defense, at the cost of shifting latency back onto allocation heavy mutator paths (which is where it shows up in profiles: allocation suddenly "gets slower" during GC).
Headroom. Ultimately, allocation rate versus heap slack is the fundamental constraint. A concurrent collector in a tight heap under a high allocation rate cannot be tuned into health; it can only choose which failure to exhibit. The durable fixes are more heap or less allocation, a preview of lesson 9's diagnosis work and lesson 10's triangle.

The pacing view also explains a phrase you'll meet in every GC discussion: allocation pressure. It's the demand side of the race. Two services with identical live sets but different allocation rates present completely different GC profiles, the high allocation one starts cycles more often, floats more garbage, spends more CPU on barriers and assists, and lives closer to the fallback cliff.

The workflow (copy this).

When you evaluate any collector described as "concurrent," "low pause," or "pauseless", in a runtime's docs, a conference talk, or a design review, run this interrogation. It works on every collector ever built, because it's derived from the invariants, not from any product.
Classify the phases. For each phase (root scan, mark, remark, sweep/reclaim, compact if any): is it stop the world, incremental, concurrent, parallel, or a mix? Write the row out. Any phase not mentioned in the marketing is usually the stop the world one. becomes verify: you can name where every one of the four skeleton phases happens, and who runs during each.
Find the pauses and ask what they scale with. Roots? Barrier backlog? Thread count? Live set (red flag for "low pause" claims)? Heap size (bigger red flag)? becomes verify: for each pause, you can complete the sentence "this pause grows when grows."
Identify the barrier school. Does the write barrier act on the new value being stored (incremental update) or the old value being overwritten (SATB/deletion), or both (hybrid)? Then check the two corollaries: how are objects allocated during marking colored, and what does the termination/remark phase have to re examine? becomes verify: your barrier answer predicts the remark behavior and allocation color, and the docs agree.
Locate the floating garbage and the fallback. How much float does the design imply (SATB + allocate black floats most)? And what happens when the collector loses the pacing race, full STW fallback, allocation throttling/assists, or out of memory? becomes verify: you can state the worst case behavior under allocation spike, not just the happy path.
Price the throughput bill. Barriers on the mutator's pointer writes, GC threads competing for cores, assists on allocation paths, float inflating the heap. Ask: for this workload (latency sensitive service vs batch), is the bill worth paying? becomes verify: you can articulate which workload should NOT use this collector.

This five step interrogation is exactly what you'll apply runtime by runtime in lesson 8, doing it yourself first is the point of this rung.

Produce the artifact.

Build a one page concurrent cycle trace by hand. No code required, this is a paper exercise that forces every concept in the lesson through your fingers.

Set up a tiny heap: roots R1, R2; objects A, B, C, D, E with edges R1 becomes A, A becomes B, B becomes C, R2 becomes D, D becomes E. Now trace a full concurrent cycle in a table with columns: step who runs (mutator/GC) action colors of A, E gray set barrier log float?

Script the mutator to be maximally hostile, interleaved with GC steps:
Initial mark (STW): roots scanned, A, D gray.
GC: scan A (B grays, A blackens).
Mutator: writes A becomes E and deletes D becomes E (the lesson 6 disaster shape, now under true concurrency).
GC: scan D, record what happens under (a) an incremental update barrier and (b) a SATB barrier. Run the table twice, once per school.
Mutator: allocates F, stores B becomes F. Apply your allocation color rule.
Mutator: deletes B becomes C (C was already. check its color when this happens).
Final mark (STW): drain backlog. List exactly what survives, in each school.
Identify every surviving but dead object and label why it floated (died after black? allocated black? snapshot conservatism?).

Done correctly, the two runs give different survivor sets, same program, same heap, different barrier philosophy, and every difference is attributable to a specific rule. Finish with three sentences at the bottom of the page: (1) which pause in your trace scaled with roots and which with barrier backlog, (2) which school floated more and why, (3) what would have happened in step 3 with no barrier at all. If you can write those three sentences without looking back at the lesson, rung 7 is yours.

Pitfalls.
Conflating parallel with concurrent. "Parallel GC" in most runtime documentation means stop the world with many GC threads. If you enable a parallel collector expecting your pauses to overlap with execution, you've bought the wrong product. Always ask: is the mutator running during this work?
Reading "concurrent" as "free." Barriers tax every pointer write, GC threads take cores, assists tax allocation, float taxes the heap. Teams migrating a throughput bound batch workload to a low latency collector and finding it slower are rediscovering this lesson.
Sizing the heap to the live set. A concurrent collector needs headroom: room for float and room for everything allocated during a cycle. Size to the live set alone and you'll live in fallback pauses while a dashboard insists memory is "fine."
Blaming GC work for pauses that are time to safepoint. If pause telemetry says 40 ms but GC work accounts for 2, the other 38 were likely spent waiting for the slowest thread to reach a safepoint poll. Different problem, different fix (and lesson 9 shows you where runtimes report it).
Assuming the remark pause is fixed cost. Under incremental update barriers especially, remark work scales with how much the mutator wrote during marking. A load spike during a cycle can balloon the "brief" pause. If your latency budget hinges on remark, know your barrier school.
Forgetting the fallback exists. Every concurrent collector has a plan B for losing the pacing race, and plan B is always some flavor of "the mutator waits." Load test the allocation spike, not just the steady state, the fallback fires exactly when traffic peaks.
Treating float as a leak. Heap not returning to the old baseline right after a cycle is expected, last cycle's float clears next cycle. A leak is monotonic growth across many cycles (lesson 9's territory). Diagnose over multiple cycles, never one.

Terms used.
Concurrent collection, GC work performed by collector threads while mutator threads execute.
Parallel collection, GC work divided across multiple GC threads; orthogonal to concurrency (often stop the world).
Incremental collection, GC work sliced into small bounded steps interleaved with mutator execution on the same thread(s).
On the fly collection, concurrent collection with no instant where all mutator threads are simultaneously stopped; uses per thread ("ragged") handshakes.
Mutator, the application program, seen from the collector's perspective (it mutates the object graph).
Snapshot at the beginning (SATB), barrier strategy that grays the old target of every overwritten pointer, guaranteeing everything reachable at cycle start gets marked.
Incremental update, barrier strategy that reacts to new pointer stores, repairing black becomes white edges as they're created.
Strong / weak tricolor invariant, strong: no black becomes white edge exists; weak: black becomes white edges allowed if every such white object remains gray protected (reachable from gray). Incremental update maintains strong; SATB maintains weak.
Floating garbage, objects unreachable by cycle end that nonetheless survive the cycle, reclaimed later.
Allocate black, coloring objects allocated during marking as live without tracing them; they're judged next cycle.
Safepoint, a program point with exact runtime metadata (stack maps) where a thread can be safely paused and scanned; reached via compiled in polls.
Time to safepoint, wall clock delay between requesting a stop and the last thread actually parking; hidden component of pause times.
Remark / final mark, the brief STW phase that drains barrier backlog and terminates marking.
Pacer, the controller that schedules cycle start and GC effort against the measured allocation rate.
Mutator assist, making allocating threads perform marking work when the collector falls behind; throttles allocation to protect the cycle.
Concurrent mode failure, the fallback when a concurrent cycle loses the race with allocation and the runtime resorts to a stop the world collection (CMS era term; the failure mode is universal).
Allocation pressure, the rate of new allocation, i.e., the demand side of the pacing race.

Going deeper.
Jones, Hosking, Moss, The Garbage Collection Handbook: the chapters on incremental and concurrent collection formalize everything here, barrier taxonomies (insertion vs deletion), the strong/weak invariant treatment, on the fly collection, and handshake protocols. Read the barrier taxonomy material after doing the artifact exercise; it will land twice as hard.
The V8 blog's Orinoco post ("Trash talk: the Orinoco garbage collector"), a readable case study of exactly this lesson's moves: which phases went parallel, which went concurrent, which stayed on the main thread, and why.
Dijkstra et al., "On the Fly Garbage Collection: An Exercise in Cooperation", the 1970s origin of concurrent marking correctness; short, and the tricolor reasoning is recognizably lesson 6+7.
Yuasa's snapshot at the beginning paper ("Real time garbage collection on general purpose machines"), where the SATB deletion barrier comes from; the Handbook's summary suffices if the original is hard to source.
Go's GC design documents and GopherCon talks by the Go GC team (Hudson's "Journey" talks), a modern, unusually transparent account of barrier hybrid choices and pacer design in a shipping runtime.
HotSpot GC tuning documentation for G1, vendor grade description of SATB in production, remark behavior, and what the tunables actually control. Preview for lessons 8 and 9.

Check yourself.
Parallel, incremental, concurrent: which question does each answer, and why can a single collector legitimately be all three at once?
A concurrent collector takes two stop the world pauses in its classic cycle. What is each pause for, and what does each pause's duration scale with?
State the philosophical difference between SATB and incremental update barriers in one sentence each. Which condition of the two part disaster conjunction does each destroy?
Why does SATB systematically produce more floating garbage than incremental update, and why is floating garbage self correcting rather than a leak?
Your service's latency SLO is fine all day but explodes during the morning traffic spike, with logs showing occasional long full heap pauses from a concurrent collector. Using this lesson's vocabulary, what is happening and what are the two durable classes of fix?

Answers
Parallel answers "how many GC threads do the work?" (many, but the mutator may be stopped). Concurrent answers "does GC work overlap mutator execution?" Incremental answers "is the work sliced into bounded steps interleaved with the mutator?" They're independent axes, so one collector can use a parallel STW nursery scavenge, concurrent marking threads for the old generation, and incremental marking steps on the mutator thread, all in the same runtime.
Initial mark captures the root set: stacks/registers/globals are unbarriered and can't be scanned under a racing mutator, so the world stops briefly; it scales with root set size (threads, stack depths, globals), not heap size. Final mark/remark terminates marking: since mutator writes keep generating barrier work, the collector needs an instant when no work is being added to drain the gray set and backlog to empty; it scales with the barrier backlog (and any root rescanning), which grows with mutator write activity during the cycle.
Incremental update watches insertions: when a pointer is stored, it repairs any black becomes white edge (gray the target or re gray the source), destroying condition 1 (no hidden pointer behind black) and maintaining the strong invariant. SATB watches deletions: when a pointer is overwritten, it grays the old target, preserving every path that existed at the snapshot, destroying condition 2 (no gray to white path can be silently lost) and maintaining the weak invariant.
SATB commits to marking everything reachable at the snapshot, objects dropped one instruction after the cycle starts are still retained, and objects allocated during the cycle are allocated black; incremental update tracks the current graph, so mid cycle deaths can still be collected if marking hadn't reached them. Float is self correcting because next cycle those objects start white and nothing re marks them (they're unreachable), so they're reclaimed exactly one cycle late, a lag, not accumulation.
The collector is losing the pacing race during the spike: allocation pressure rises, the cycle can't finish before the heap fills, and the runtime falls back to its plan B, a stop the world full collection (concurrent mode failure) or heavy allocation throttling/assists. Durable fixes come in two classes: increase headroom (bigger heap, earlier cycle trigger, more GC CPU) or reduce allocation pressure (allocate less on the hot path). Tuning within a too tight heap only chooses which failure you get.

TL;DR.
Parallel = many GC threads (usually still stop the world). Concurrent = GC runs while the mutator runs. Incremental = GC sliced into small steps. Orthogonal axes; real collectors mix all three.
The classic concurrent cycle: brief STW initial mark (roots) becomes concurrent mark (barriers active) becomes brief STW remark (drain backlog, terminate) becomes concurrent sweep (white space only, mutator can't touch it).
Every "pauseless" collector still pauses; the achievement is making pauses scale with roots/threads/backlog instead of heap or live set. Always ask: what does the pause scale with?
Two barrier schools: incremental update grays what you insert (kills the hidden black becomes white edge; strong invariant; less float; heavier remark), SATB grays what you delete (preserves the cycle start snapshot; weak invariant; predictable termination; more float).
Floating garbage, dead objects that survive the cycle, is the structural rent of concurrency: died after marked, allocated black, or snapshot retained. Self correcting next cycle; not a leak.
Safepoints are where threads can be safely stopped and precisely scanned; time to safepoint (slowest thread to park) is a hidden, real component of pause times.
Concurrent collectors race the allocation rate; a pacer decides when to start and how hard to push, and losing the race triggers the fallback (STW full GC or allocation assists), precisely at peak load.
Concurrent GC buys latency with throughput, CPU, and heap headroom. For batch/throughput workloads, parallel stop the world is often the better bargain.


Part 12. Runtime Tour.

How Real Runtimes Collect.
Five production runtimes, one parts catalog: V8, G1, ZGC, Go, CPython, and Swift each assemble a different collector because each fears a different pause.

Tier: 8/10 Runtime Tour Lesson handle:

Intuition.

You've now met every part in the catalog: reachability and roots (rung 2), reference counting (rung 3), the three tracing classics (rung 4), generations and remembered sets (rung 5), tricolor marking and write barriers (rung 6), and concurrent collection with its barrier styles and floating garbage (rung 7). This rung is where the catalog becomes a showroom.

The thing that makes this tour worth taking: no runtime uses "the best" collector, because there isn't one. Each runtime serves a workload with a characteristic nightmare, and its collector is engineered to make that specific nightmare not happen, at the deliberate expense of other things.
V8's nightmare is a janky animation frame. A browser has roughly 16 milliseconds per frame; a GC pause that eats a frame is visible to a human eyeball. So V8 pushes GC work off the main thread wherever it can.
The JVM's nightmare depends on which customer you ask, which is why it ships multiple collectors. G1's nightmare is an unpredictable long pause on a big heap; ZGC's nightmare is any pause worth mentioning on a huge heap.
Go's nightmare is a tail latency spike in a server handling thousands of concurrent requests, Go's designers explicitly bought low latency and paid with throughput and the absence of generations.
CPython's nightmare is breaking its ecosystem. Its refcounting is nearly as old as the language, C extensions depend on its exact semantics, and programs rely on objects dying the instant the last reference drops.
Swift's nightmare is a nondeterministic pause or memory spike on a phone. So Swift has no tracing collector at all: reference counting resolved largely at compile time, with the cycle problem handed to you.

Every design below is a bet about which corner of the latency/throughput/footprint triangle the workload can afford to give up. Read each one asking the same question: what pause does this runtime fear, and what did it pay to avoid it?

Every collector on this tour is the answer to one specific feared pause, identify the fear and the design follows.

What's actually happening.

V8 Orinoco, get GC off the main thread.

V8 (Chrome, Node.js, Edge, Deno) is a generational collector straight out of rung 5, but its defining project, which the V8 team blogged about under the codename Orinoco, was about where the work runs. JavaScript is single threaded from the program's point of view, and that one thread is also painting the screen. Every millisecond of GC on the main thread is a millisecond stolen from the frame budget. Orinoco's stated goal was a "mostly parallel and concurrent collector without strict stop the world phases."

The heap is split the classic way:
Young generation (the nursery): a semispace scavenger, copying collection, exactly Cheney's scheme from rung 4 applied as in rung 5. Objects that survive scavenges get promoted to the old generation. Orinoco made the scavenger parallel: the main thread still stops for a minor GC, but multiple helper threads copy survivors simultaneously, so the pause shrinks roughly with the number of cores. Old to young pointers are tracked in a remembered set maintained by a write barrier, as rung 5 predicted.
Old generation: mark sweep with opportunistic compaction (mark compact of the fragmented parts). Marking is incremental and concurrent, rungs 6 and 7 in production. Most of the marking wavefront advances on background threads while JavaScript keeps running, with write barriers keeping the tricolor invariant honest. Sweeping is likewise handed to background threads and done lazily/concurrently. What remains on the main thread is a short final pause to finish marking and do the atomic bookkeeping.

Two V8 specific flourishes worth knowing:
Idle time GC: when embedded in Chrome, the renderer knows when a frame finished early. V8 accepts these idle windows and spends them on GC work the page will never feel.
Allocation is bump pointer in the nursery, the payoff of copying collection. Fast allocation is a feature of the collector, not just the allocator.

The bet: browsers and servers alike get a generational collector's throughput, and the main thread pays as little of the bill as engineering effort can arrange.

JVM G1, regions and a pause time budget.

The JVM is the runtime with the widest range of customers, so HotSpot ships several collectors (Serial, Parallel, G1, ZGC, and historically CMS and Shenandoah in various builds). G1 ("Garbage First") has been the default since JDK 9, and it's the one to understand deeply because it's the clearest example of engineering to a latency target.

G1's core move: chop the heap into many equal sized regions (from around a megabyte to tens of megabytes each, sized by heap size). Generations still exist, but they're logical, a region is tagged eden, survivor, or old, and the tags move around. This buys enormous flexibility:
Minor (young) collections evacuate all eden and survivor regions, copying collection, parallel, stop the world, just like a scavenger.
A concurrent marking cycle (snapshot at the beginning style, per rung 7) periodically computes liveness across old regions without stopping the world for the bulk of the work.
Then G1 does the thing that gives it its name: it sorts old regions by garbage density and, in mixed collections, evacuates the garbage first regions, the ones where a little copying reclaims a lot of space. Regions that are mostly live are left alone until later. Compaction happens incrementally, region by region, instead of as one heap wide slide.

The user facing contract is a pause time target (, default 200 ms). G1 keeps a running cost model, how long evacuating a region of a given liveness tends to take, and chooses how many regions to evacuate per pause so the pause fits the budget. It's a goal, not a guarantee, but it inverts the tuning relationship: instead of you tuning survivor ratios and generation sizes, you state a latency budget and the collector sizes itself.

Costs of the design: per region remembered sets (which regions point into this one?) consume real memory and require write barrier bookkeeping, and objects larger than about half a region ("humongous" objects, in G1's actual terminology) get awkward special handling. Rung 5's warning stands: the machinery that lets you collect a piece of the heap is the machinery that tracks pointers into that piece, and it isn't free.

JVM ZGC, colored pointers and load barriers.

ZGC is the JVM's answer for heaps measured in the tens or hundreds of gigabytes where even G1's 200 ms class pauses are unacceptable. Its headline claim: pauses that don't grow with heap size, targeted at well under a millisecond, because everything expensive is concurrent, including the part every collector before it stopped the world for: moving objects.

Recall from rung 7 why concurrent relocation is the hard part: if the collector copies an object while the mutator holds a pointer to the old address, the mutator can read stale data or write to a location the collector already abandoned. ZGC's solution is a different barrier than anything in rung 6:
Colored pointers: ZGC steals a few unused bits of every 64 bit pointer and uses them as metadata, essentially "which GC phase last vetted this pointer." The color rides in the pointer itself, not in the object.
Load barriers: instead of intercepting pointer writes (the rung 6 approach), ZGC intercepts pointer loads. Every time the mutator loads a reference from the heap, a tiny check runs: is this pointer's color current? Almost always yes, fall through, nearly free. If not, the barrier's slow path fixes things on the spot: if the object was relocated, follow or perform the relocation, heal the pointer in place (so the check never fires for that slot again), and hand back a good pointer.

The consequence is elegant: the mutator can never observe a stale pointer, because the act of loading one repairs it. That's what lets ZGC relocate objects concurrently. The remaining stop the world moments are brief synchronization points (start of marking, end of marking, start of relocation) whose work doesn't scale with heap size.

ZGC launched non generational; generational ZGC shipped in JDK 21, adding the rung 5 nursery economics on top. The price of the whole design: a load barrier taxes every reference load, which costs single digit percent throughput on many workloads, and colored pointers require a 64 bit address space. ZGC gives up throughput and a little pointer arithmetic simplicity to make the latency corner of the triangle nearly free.

Go, the contrarian: no generations, no moving.

Go's collector is the tour's best proof that the "obvious" parts of the catalog are choices, not laws. Go runs a non generational, non compacting, concurrent tricolor mark sweep collector. In a world where "serious GC" had meant "generational" for two decades, Go declined, deliberately.

Why it can get away with it:
Escape analysis means a lot of would be nursery objects never reach the heap at all; the compiler proves they don't escape and stack allocates them. The heap's demographics are different from Java's from day one.
Value types are real. A is one allocation, not a spine plus N object headers. Go programs simply allocate fewer, chunkier objects.
The design goal was latency, stated openly. Generational copying buys throughput but complicates concurrency and adds promotion pauses; compaction requires moving objects, which (pre ZGC style tricks) means stopping mutators. Go chose the simplest machine that makes pauses tiny.

The machine itself, in rung 6/7 vocabulary:
Concurrent tricolor marking with a hybrid write barrier (since Go 1.8) that combines a Yuasa style deletion barrier with a Dijkstra style insertion barrier, the combination lets Go avoid re scanning goroutine stacks at the end of the cycle, which was previously the big pause.
Two short stop the world phases per cycle: one to start marking (turn barriers on, scan roots) and one at mark termination. Both are typically well under a millisecond.
Sweeping is concurrent and amortized onto allocation.
The pacer decides when to start the next cycle so marking finishes just before the heap hits its goal size. The knob is GOGC (default 100: let the live heap double before finishing the next cycle), joined in Go 1.19 by GOMEMLIMIT, a soft ceiling that makes the pacer respect container memory limits.
If allocation outruns marking, mutator assists kick in: the allocating goroutine is drafted to do marking work proportional to its allocation. This is the rung 7 pacing problem solved by taxation, latency is protected by making the offender pay, which shows up as throughput loss under allocation heavy load.

Costs, honestly: no compaction means Go lives with fragmentation (its size class allocator, in the tcmalloc tradition, keeps it manageable); no generations means every cycle marks the whole live heap, so programs with huge stable heaps and high allocation rates spend more CPU on GC than a generational collector would. Go bet that its workloads, servers with modest live heaps and high concurrency, sit exactly where that trade wins.

CPython, refcounting first, tracing as the cleanup crew.

CPython is rung 3 in production, with rung 3's known hole patched by a small dose of tracing.
Primary mechanism: reference counting. Every object carries a count; Py INCREF/Py DECREF adjust it; hitting zero frees the object immediately and recursively decrements whatever it referenced. This gives CPython the refcounting virtues: deterministic, immediate reclamation (a file's buffer is freed the moment the last name goes away), no tracing pauses, memory usage that tracks liveness closely.
The cycle problem, patched: two lists that contain each other never hit zero. CPython therefore also runs a generational cycle detector (the gc module): container objects are tracked in three generations; the youngest is examined most often (thresholds are configurable via gc.set threshold). The detector finds groups of objects reachable only from each other and frees them. Note the vocabulary collision: Python's "generations" exist to amortize cycle detection cost, borrowing the generational hypothesis's insight, not to enable copying collection, nothing in CPython moves.
Why refcounting survives here: the C API exposes refcounting directly, so thousands of C extensions are load bearing walls against changing it; and historically the GIL made non atomic count updates safe. The free threaded (no GIL) build introduced in Python 3.13 has to make refcounting thread safe, which is one of that project's central costs, evidence of how expensive rung 3's bookkeeping becomes under real concurrency. Python 3.12 also added immortal objects (PEP 683): truly permanent objects like None and small ints get a sentinel refcount that's never updated, removing pointless contention on the hottest objects.

The bet: predictability and ecosystem stability over raw speed. Refcounting's per operation tax is real and constant, but there is never a surprise 50 ms pause, and destructors run at a knowable moment.

Swift ARC, refcounting moved into the compiler.

Swift (and Objective C before it) uses Automatic Reference Counting: the compiler inserts retain/release operations at compile time, then optimizes redundant pairs away. There is no tracing collector, no collector thread, no pauses, and no cycle detector at all.
Deterministic deallocation: an object's deinit runs the instant its count hits zero. On a phone, this is the point: memory is reclaimed promptly and predictably, with no background machinery competing for battery or causing frame hitches.
Cycles are the programmer's problem. Two objects strongly referencing each other leak, full stop. Swift gives you two tools, and the distinction is a favorite interview question:
weak, a non owning reference that is optional and zeroing: when the target deallocates, the reference becomes nil. Use when the target can legitimately outlive or die independently (the classic delegate pattern).
unowned, a non owning reference that is non optional: it assumes the target outlives the referrer, and accessing it after the target deallocates traps (crashes). Use when the lifetime relationship is guaranteed, and you'd rather crash loudly than limp.
The classic leak in practice is a closure capturing self strongly while self stores the closure, a two node cycle. Swift's capture list idiom exists precisely for this.

The bet: perfect latency and tight footprint, paid for with per operation refcount traffic and a class of leak the runtime will never save you from.

Same catalog, five machines: which parts a runtime buys, and which it pointedly refuses, is the design.

The tour at a glance.

The table is the lesson: every "No" and every tax in it is a purchase, not an oversight.
Common misconception: "Go's GC is more advanced than Java's because it's newer and pauseless ish." Backwards on both counts. Go's collector is deliberately less machinery than G1 or ZGC, no generations, no compaction, because Go's designers judged that simplicity plus concurrency hit their latency goal. Meanwhile ZGC is doing something genuinely harder than Go attempts (concurrent relocation). Neither is "more advanced"; they optimized different corners. Ranking collectors without naming a workload is a category error, the whole point of this rung.

The workflow (copy this).

When you meet any runtime's collector, these five, or one you've never seen, interrogate it with the same six questions. This is the transferable skill; the runtimes above are just worked answers.
Root strategy: counting or tracing (or both)? If counting: how are cycles handled, a backup tracer (CPython) or programmer discipline (Swift)? If tracing: proceed.
What's the unit of collection? Whole heap? Semispaces? Regions? Generations? This tells you what a "small" collection can be, and what remembered set machinery must exist to support it (rung 5's rule: partial collection requires tracking pointers into the part).
Does it move objects, and when is moving allowed? Never (Go, CPython)? Only during a pause (V8 scavenge, G1 evacuation)? Concurrently (ZGC)? Concurrent moving is the tell that some read side barrier exists.
What barrier does the mutator pay? Write barrier (which flavor, insertion, deletion, hybrid, SATB)? Load barrier? Refcount ops? The barrier is the tax every program pays whether or not GC is running, find it and you've found the throughput cost.
Where do the pauses hide? Every collector stops the world somewhere, even the "pauseless" ones. Find the safepoints: cycle start, mark termination, root scanning, relocation start. Ask what each pause's duration scales with (heap size? root set size? constant?), that's the difference between G1 and ZGC in one question.
What paces it, and what are the knobs? What triggers a cycle (allocation volume, heap ratio, pause budget, timer)? What happens when allocation outruns collection (assists, longer pauses, OOM)? Which knobs does the vendor actually expect you to touch?

Answer those six and you understand a collector well enough to predict its production behavior, which is exactly what rung 9 needs.

Produce the artifact.

Build a runtime collector card file: one markdown file, six cards (V8, G1, ZGC, Go, CPython, Swift), each card answering the six workflow questions in your own words, plus one line for "what it fears" and one for "what it paid." Rules:
Write from memory first, then check each card against a primary source (the V8 blog's Orinoco/Trash Talk posts, the Oracle GC tuning guide's G1 and ZGC chapters, the Go GC guide at go.dev, the CPython devguide's GC internals page, Swift's ARC documentation) and mark every correction you had to make, the corrections are the study signal.
Each card must fit on half a screen. If it doesn't, you're describing, not distilling.
Finish with a seventh card for a runtime not covered here (good candidates.NET's collector, Ruby's, or JavaScriptCore's) filled in entirely from that runtime's own documentation, using the six questions cold. That seventh card is the proof the workflow transferred.

Pitfalls.
Assuming "GC'd language" tells you anything specific. "Java has GC" and "Python has GC" name almost disjoint mechanisms. Tuning advice, leak behavior, and pause characteristics do not transfer between runtimes, only the vocabulary does.
Transplanting tuning folklore across collectors. Survivor ratio tricks from the old parallel JVM collector are irrelevant to harmful on G1, which wants a pause target and heap size. GOGC intuitions don't map to MaxGCPauseMillis. Tune the collector you have.
Believing "concurrent" means "free." Every concurrent design on this tour pays a mutator tax: V8 and Go pay write barriers, ZGC pays load barriers, Go additionally drafts allocating goroutines as assistants. Concurrency relocates cost from pauses into throughput; it never deletes it.
Forgetting Python has two collectors. turns off the cycle detector only, refcounting continues untouched. Teams "disable GC" for latency and are then baffled that (a) memory is mostly fine and (b) cyclic structures slowly leak. Both follow directly from the two mechanism design.
Treating weak vs unowned (or Swift cycles generally) as trivia. A retained closure cycle in a view controller is the canonical real world iOS leak; this is rung 3 theory with a crash reporter attached.
Reading vendor pause claims as workload guarantees. "Sub millisecond pauses" describes the collector's stop the world phases under the vendor's assumptions, not your p99, mutator taxes, assists, and allocation stalls all live outside the "pause" statistic.

Terms used.
Orinoco, V8's project name for its mostly parallel and concurrent GC architecture (parallel scavenger, incremental/concurrent marking, concurrent sweeping).
Scavenger, V8's semispace copying collector for the young generation.
Region, fixed size heap chunk in G1/ZGC; the unit of evacuation and liveness accounting.
Mixed collection, a G1 pause that evacuates young regions plus the most garbage dense old regions.
Pause time target, G1's contract knob (MaxGCPauseMillis); a goal the collector sizes its work to meet, not a guarantee.
Humongous object, G1's term for an object spanning half a region or more, allocated in dedicated contiguous regions.
Colored pointer, ZGC technique: metadata bits stored in the 64 bit pointer itself recording its GC phase state.
Load barrier, a check on every reference load (vs write barriers on stores); ZGC's slow path heals stale pointers, enabling concurrent relocation.
Hybrid write barrier, Go's combined deletion + insertion barrier (Go 1.8+) that eliminates end of cycle stack re scanning.
Pacer, Go's controller that schedules GC cycles against the allocation rate and GOGC/GOMEMLIMIT goals.
Mutator assist, Go mechanism drafting an allocating goroutine to perform marking work when allocation outpaces the collector.
Escape analysis, compiler proof that an object doesn't outlive its function, allowing stack allocation; shrinks Go's heap demographics.
Cycle detector (CPython), the tracing pass in the gc module that finds groups of container objects reachable only from each other.
Immortal object, CPython object (PEP 683) whose refcount is a never updated sentinel (e.g., None).
ARC, Automatic Reference Counting; compiler inserted retain/release in Swift/Objective C.
weak / unowned, Swift non owning references: weak is optional and zeroes on target dealloc; unowned is non optional and traps if used after target dealloc.

Going deeper.
The Garbage Collection Handbook (Jones, Hosking, Moss), the chapters on real world collectors and on concurrent copying map directly onto G1 and ZGC; read them with this lesson's six questions in hand.
V8 blog: the "Orinoco: young generation garbage collection" and "Trash talk: the Orinoco garbage collector" posts, the primary sources for the V8 section.
Oracle's HotSpot Virtual Machine Garbage Collection Tuning Guide, the G1 and ZGC chapters are the authoritative descriptions of both collectors' phases and knobs.
A Guide to the Go Garbage Collector (go.dev/doc/gc guide), the official mental model for the pacer, GOGC, GOMEMLIMIT, and assists.
CPython Developer's Guide, "Garbage collector design", the actual algorithm of the cycle detector, including how it partitions cyclic garbage.
Swift documentation, "Automatic Reference Counting", the canonical treatment of strong/weak/unowned and closure capture lists.

Check yourself.
ZGC uses load barriers where V8, G1, and Go use write barriers. What capability do load barriers buy that write barriers cannot, and what ongoing cost do they impose?
Go's collector is non generational and non compacting. Name two properties of Go (language or compiler) that make this less costly than it would be for the JVM, and name the price Go still pays on large stable heaps.
CPython "generations" and JVM "generations" share a name. What job does each do, and why does CPython's version never move an object?
A junior engineer proposes copying their JVM tuning flags  into a Go service's environment. Walk through which of the six workflow questions expose why this is a category error, and name the Go knobs that actually exist.
In Swift, when do you reach for weak vs unowned, and what happens in each case if the referenced object deallocates first?

Answers
Load barriers intercept every reference load, so the mutator can never observe a stale pointer, the barrier heals relocated references on the spot. That's what allows ZGC to move objects concurrently with running mutators, the one operation write barrier collectors must stop the world for. The cost: a check on every heap reference load, a permanent single digit percent class throughput tax paid whether or not a GC cycle is active (plus the requirement of 64 bit pointers for the color bits).
(a) Escape analysis stack allocates many short lived objects, so the "dies young" population often never reaches the heap; (b) real value types (structs, arrays of structs) mean far fewer, chunkier heap allocations than Java's everything is an object reference model. The remaining price: every GC cycle must mark the entire live heap, so a program with a large stable heap and a high allocation rate burns more CPU on repeated full marking than a generational collector would, plus fragmentation, since nothing compacts.
JVM generations exist to collect the nursery cheaply, copying collection over a small space where most objects are dead, with remembered sets tracking old to young pointers. CPython's generations exist only to amortize the cost of cycle detection, young container objects are scanned for cycles more often than old ones. CPython's pass never moves objects because refcounting is the primary mechanism and the C API hands out raw object pointers; moving an object would invalidate every pointer C extensions hold.
Question 1 (Go traces, but so does the JVM, no error yet), question 2 (no generations, so no young/old sizing to influence), question 5 (Go's pauses are already two tiny fixed phases; there is no pause length dial because pause length isn't the variable Go exposes), and question 6 (Go's pacer is driven by heap growth ratio, not a time budget). The knobs that exist: GOGC (heap growth between cycles) and GOMEMLIMIT (soft memory ceiling).
Use weak when the target can die independently of the referrer: the reference is optional and automatically becomes nil when the target deallocates (delegate pattern). Use unowned when the target is guaranteed to outlive the referrer: it's non optional, and if that guarantee is violated, accessing it after deallocation traps, a deliberate crash rather than a silent nil.

TL;DR.
One parts catalog (rungs 3 7), five different machines, each runtime's collector is engineered against one feared pause.
V8 Orinoco: generational; parallel semispace scavenger for the nursery, incremental/concurrent mark + concurrent sweep for the old gen, the mission is getting GC off the browser's main thread.
JVM G1: heap chopped into regions with logical generations; concurrent marking plus garbage first mixed evacuations sized to a user declared pause time target (default goal 200 ms).
JVM ZGC: colored pointers + load barriers let it mark and relocate concurrently; pauses are tiny and don't scale with heap size; the bill is a per load throughput tax.
Go: deliberately non generational, non moving, concurrent tricolor with a hybrid write barrier, two sub millisecond STW phases, and a pacer (GOGC/GOMEMLIMIT) that drafts allocators as assists under pressure.
CPython: refcounting does the daily work (immediate, deterministic); a generational cycle detector mops up what refcounting structurally cannot; only turns off the mop.
Swift ARC: compile time retain/release, zero tracing, zero pauses, deterministic deinit, and cycles leak unless you break them with weak (optional, zeroing) or unowned (non optional, traps).
Concurrency never deletes GC cost; it converts pause time into mutator taxes (write barriers, load barriers, assists).
To understand any collector: root strategy, unit of collection, does it move, which barrier, where the pauses hide, what paces it.
Tuning advice does not transfer between collectors, only the questions do.


Part 13. Leak Diagnosis And Tuning.

Leaks, Snapshots, and Tuning.
How to find the finger that's still pointing at "leaked" memory, read what your collector is telling you, and pull tuning levers without making things worse.

Tier: 9/10 Production Practice Lesson handle:

Intuition.

Everything below this rung was mechanism. This rung is diagnosis.

Here is the single most important reframe of the lesson: in a GC'd language, memory is never lost, it's held. In C, a leak is memory nobody points at anymore and nobody freed. That failure mode is impossible under tracing GC: if nothing points at it, the collector reclaims it. So when a Node service or a JVM app "leaks," the truth is the opposite of the C case, something is still pointing at that memory, and the collector is doing its job perfectly by keeping it alive. Rung 2 already told you why: garbage is defined by reachability, not usefulness. A reachable but useless object is not garbage to the collector. It is garbage to you.

So leak hunting in a GC'd language is not "find the memory nobody freed." It is "find the reference chain from a root to the objects that shouldn't be alive, and break it." The handle for this rung: a leak in a GC'd language is never lost memory, it's memory someone is still accidentally pointing at. The snapshot's job is to find the finger.

The second half of this rung is the other production complaint: not "memory keeps growing" but "the app keeps freezing." GC pauses in production have exactly three root causes, you're allocating too fast, you're keeping too much alive, or you've configured the collector against your workload, and the treatment for each is different. Tuning without diagnosing which one you have is how people make things worse.

What's actually happening.

Anatomy of a GC language leak.

Every leak in a GC'd language has the same skeleton:

Some root (a global, a module level singleton, a static field, a long lived closure environment) reaches a holder (a cache, a map, a listener registry, an array), and that holder accumulates entries that should have been removed. The individual entries are usually small and innocent; the holder is the crime scene. This is why leak diagnosis is about finding the holder, not the leaked objects themselves, a heap snapshot showing "500,000 strings" tells you nothing until you know what's holding them.

The recurring leak patterns are so consistent across runtimes they're worth memorizing:
Unbounded caches / maps. A memoization map, a session map, a request dedup map keyed by something that never repeats. Grows forever because nothing evicts. The fix is an eviction policy (LRU, TTL, size cap) or weak keyed maps where the runtime offers them (Java's WeakHashMap, JS's WeakMap, Python's weakref containers), recall from Rung 3 that weak references are exactly "pointers that don't count as reachability."
Event listeners and observers. Object A subscribes to long lived emitter B and never unsubscribes. B's listener list now holds A, and everything A holds, for B's entire lifetime. The listener list is the reference; "I stopped using A" is irrelevant. Classic in browsers (DOM/emitter listeners), Node (EventEmitter), and every GUI framework ever shipped.
Closures capturing more than intended. A callback closes over a variable in an enclosing scope; the enclosing scope also contained a giant buffer; runtimes that share one environment record per scope may keep the buffer alive because some closure from that scope survives. The visible symptom: a tiny timer callback somehow retains megabytes.
Globals and module level state. Anything assigned to a global, a module top level binding, or a static field is reachable for the process lifetime by construction. Appending to a global array for "temporary debugging" is a leak with a paper trail.
Forgotten timers / recurring tasks. A setInterval or scheduled job whose callback holds context. The scheduler is a root reachable registry; until the timer is cancelled, everything the callback closes over lives.
Detached UI/DOM subtrees. A node is removed from the document but a JS reference (often via a listener or a cached query result) still holds it, the whole detached subtree stays.

Notice what all of these share: the holder is long lived and root reachable; the leak is entries that should have been removed and weren't. None of these is a GC bug. All of them are reachability doing exactly what Rung 2 promised.

Shallow size, retained size, and the dominator tree.

Heap snapshot tools report two sizes per object, and confusing them wastes hours.
Shallow size, the bytes of the object itself: its header plus its own fields. A map object's shallow size is tiny; it's mostly pointers.
Retained size, the bytes that would become unreachable if this object were deleted. This is the number you care about. A 64 byte cache object with a retained size of 800 MB is your leak.

Retained size is computed from the dominator tree. In graph terms: object D dominates object O if every path from the roots to O passes through D. If D dies, O has no remaining path, so O is part of D's retained set. The dominator tree rearranges the messy object graph (where anything can point at anything) into a clean tree where each object hangs under its dominator, and retained size is just the subtree weight. This is the pivotal idea of snapshot analysis: sort by retained size, and the dominator tree hands you the shortest list of "objects whose death frees the most memory." Tools like Chrome DevTools and Eclipse MAT compute this for you; MAT's "dominator tree" view is literally named for it.

One subtlety: an object referenced from two independent places is dominated only by whatever common ancestor both paths share, often a root. That's why shared data doesn't show up as any single object's retained size, and why a leak split across two holders can hide from a naive "biggest retainer" scan.

The three snapshot technique.

One snapshot tells you what's alive; it can't tell you what's accumulating, because a healthy heap is also full of live objects. Growth is a property of comparison. The classic discipline:
Snapshot 1, after the app reaches steady state (warmed up, caches primed).
Perform the suspected leaking operation N times (open/close the screen, run the request, process the job). Then, crucially, do whatever should release it (navigate away, complete the request).
Snapshot 2, after those operations.
Repeat the operation batch again.
Snapshot 3, after the second batch.

Then ask the tool for objects that were allocated between snapshots 1 and 2 and are still alive at snapshot 3. That filter is the whole trick: objects allocated during batch one had two full opportunities (plus intervening GCs) to die. Anything from that window still alive at snapshot 3 either legitimately belongs to long lived state, or is your leak. Chrome DevTools exposes exactly this filter ("objects allocated between snapshot 1 and 2") when you have three snapshots loaded; on the JVM you diff histograms or use MAT's comparison view for the same logic.

Two hygiene rules that save embarrassment: force a full GC before each snapshot if the tool doesn't do it for you (most snapshotters do, Chrome's does), so you're comparing live sets and not "stuff that hasn't been collected yet"; and run the operation more than once before the first snapshot too, so one time lazy initialization (first use caches, JIT artifacts, interned strings) doesn't masquerade as growth.

From the surviving objects, walk the retainer path: the chain of references from a GC root down to the leaked object. The tools display it directly ("path to GC root"). Read it from the root end: the first frame you recognize as your code's long lived state is almost always the holder to fix.

The three snapshot filter isolates objects that had two chances to die and didn't, everything else in the heap is noise.

GC pauses in production: the three diagnoses.

The other pager: "the service stalls." Before touching a flag, decide which of three diseases you have, because their treatments conflict.
Allocation pressure. The heap isn't growing over time, but GC runs constantly because you allocate at a furious rate. Symptoms: high GC frequency, high total GC CPU %, but heap after GC is stable and reasonable. Minor/young collections dominate. The fix is not GC tuning first, it's reducing allocation rate (reuse buffers, avoid per request garbage in hot paths, batch) or giving the young generation room so short lived objects die in the nursery (Rung 5: scavenge cost scales with survivors, not corpses).
A leak (or just genuinely too much live data). Heap after full GC climbs steadily across hours. Each full collection reclaims less. Pauses lengthen because mark time scales with the live set (Rung 4). Endgame: out of memory or the death spiral, back to back full GCs each reclaiming slivers. No tuning flag fixes this; you need the snapshot workflow above. Enlarging the heap only postpones the funeral and makes the final pauses bigger.
Mis tuning / wrong collector. Live set is stable, allocation is sane, but pauses still violate your latency target: heap sized so small the collector runs hot, or so large that rare full collections are enormous; a throughput oriented collector serving a latency sensitive workload; pause target knobs set to fantasy values the collector responds to by thrashing. This is the only case where flags are the primary fix.

The trend line of heap occupancy after full/major collections is the single most diagnostic chart in GC observability: flat = pressure or tuning problem; climbing = leak. That one distinction routes you to entirely different playbooks.

One question, is post GC heap climbing?, splits the problem into leak vs. everything else, and the playbooks don't overlap.

Reading GC logs and traces.

Every major runtime will narrate its collections if asked; the narration is cheap and you should have it on in production before the incident, not after.
JVM: unified logging via (modern JDKs) emits per collection lines: collection type (young/mixed/full for G1), cause, heap before becomes after, pause duration. Tools and dashboards aggregate these into the trend lines above. ZGC logs similarly with its concurrent phase timings.
Node/V8: prints per GC lines (scavenge vs mark sweep/mark compact, heap sizes, pause). For programmatic observation, PerformanceObserver exposes GC entries; heap snapshots come from the inspector protocol or.
Go: prints one line per cycle, heap goal, live heap, pause components, CPU share. and pprof's heap profile give the programmatic view; note Go's heap profile is sampled and organized by allocation site, a different (often complementary) lens than object graph snapshots.
Python: gc module callbacks/gc.set debug for the cycle collector, and tracemalloc for allocation site tracking, since CPython is refcount first (Rung 8), most "leaks" are still reference leaks, plus the special case of uncollectable cycles.

What you're reading for, regardless of syntax: pause durations and their distribution (p99, not average), collection frequency, heap before/after each collection, which generation/phase dominates, and the cause field (allocation failure vs. explicit trigger vs. occupancy threshold). Percentiles matter because GC pain is tail pain, an average pause of 5 ms with a p99.9 of 2 seconds is a broken service with a healthy looking mean.

The tuning levers and what each trades away.

Rung 10 will formalize the latency/throughput/footprint triangle; here it appears in practice. Every lever below buys one corner by selling another.

Every flag is a trade inside the latency/throughput/footprint triangle, the only free lever is allocating less.

Two production specific hazards round this out. Death spiral: as the heap approaches full, collections run back to back, each reclaiming little; CPU goes to GC; throughput collapses before the OOM error appears, so alert on GC CPU share and post GC occupancy, not just on out of memory. Container mismatch: the runtime's idea of available memory must agree with the container limit; a heap sized near or above the cgroup limit gets the process killed by the OOM killer with no GC log drama at all, the collector never even saw it coming. Modern runtimes read container limits increasingly well, but explicit sizing beats trusting defaults when a limit exists.
Common misconception: "Memory usage went up, so we have a leak, add more memory or tune the GC." Three errors in one sentence. First, resident memory rising isn't a leak: most collectors hold reclaimed space rather than returning it to the OS eagerly, so RSS is a high water mark, not a live set measurement, the number that diagnoses a leak is heap occupancy after full collection, trended over time. Second, if it is a leak, more memory just delays the crash and makes the eventual full heap pauses longer. Third, no tuning flag can fix reachability, the collector is correctly keeping what your code still points at. Snapshot first, flags later.

The workflow (copy this).

When production memory or pause alerts fire, run this sequence, diagnosis strictly before treatment:
Classify the complaint. Growing memory, long pauses, or high GC CPU? Pull the GC log/trace (enable it if it wasn't, that's your first postmortem action item).
Plot heap after full GC over hours. Climbing becomes leak track (steps 3 7). Flat becomes pressure/tuning track (steps 8 10).
Leak track, reproduce locally or on a canary with snapshot access. Identify the suspect operation (correlate the growth slope with traffic: which endpoint/job/screen?).
Three snapshots: steady state becomes operate + release becomes snapshot becomes operate again becomes snapshot. Force GC before each.
Filter to survivors allocated in window 1 becomes 2 and alive at 3. Sort by retained size, not shallow size, not count.
Walk the retainer path from the root end. The first long lived structure belonging to your code is the holder. Confirm with the dominator view: does deleting that holder account for the growth?
Break the reference, add eviction/TTL to the cache, unsubscribe the listener in the teardown path, cancel the timer, scope the variable so the closure can't capture it, swap to a weak keyed map if lifetime should track the key. Re run the three snapshot check to prove the survivors are gone. A leak fix without a before/after snapshot diff is a guess.
Pressure/tuning track, measure GC CPU share and pause percentiles (p50/p99/p99.9), and which collection type dominates.
If frequency/CPU is the problem: profile allocation sites (Go pprof heap, JVM allocation profiling, V8 allocation timeline/sampling), kill the top per request allocations, and/or grow the nursery so the young die young.
If pause length is the problem at sane allocation rates: revisit collector choice against your latency SLO before micro tuning flags; then set realistic pause goals and right size the heap to the container limit minus headroom. Change one lever at a time, hold a load test constant, and compare pause percentiles, never averages.

Produce the artifact.

Build a leak lab, then diagnose it cold, the skill is the workflow, and it only sticks by execution.
Write a small Node HTTP server (or a JVM/Go equivalent if that's your daily runtime) with one endpoint that leaks by design via one of the classic patterns, e.g., a module level Map keyed by a per request UUID storing the request body, never evicted; and a second endpoint that allocates heavily but leaks nothing (build and discard a large array per request).
Load both endpoints (any load tool, a few hundred requests). Watch (or / ) while it runs. Write down, from the log alone, which of the three diagnoses each endpoint produces, before snapshotting.
Run the full three snapshot workflow against the leaking endpoint in Chrome DevTools (Node ). Filter to window 1 becomes 2 survivors, sort by retained size, and screenshot/record the retainer path that names your Map.
Fix it (LRU cap or TTL), re run the three snapshots, and confirm zero suspect survivors.
Write a half page incident report in your own words: symptom, the log evidence, the snapshot evidence, the retainer path, the fix, the verification. That report format is the reusable artifact, it's exactly what you'd attach to a real production postmortem.

Done means: you can name the diagnosis from the GC log before opening a snapshot, and your report's retainer path points at the holder, not at the leaked strings.

Pitfalls.
Sorting by shallow size or object count. A million tiny strings with huge counts are the cargo, not the holder. Retained size on the dominator view finds the holder in one sort.
Diagnosing from RSS. Process memory includes collector held free space, fragmentation, buffers, and arenas that aren't returned to the OS. Only post full GC heap occupancy trends diagnose a leak.
Snapshotting without forcing GC / before steady state. You'll chase dead but uncollected objects or one time lazy initialization. Warm up, operate once, then start the three snapshot dance.
Fixing symptoms with heap size. Doubling the heap on a leak doubles the time to the incident and the size of the final pauses. It's a scheduling decision, not a fix.
Tuning two flags at once. You cannot attribute the change. One lever, one load test, compare percentiles.
Treating pause averages as health. GC pain lives in the tail. p99/p99.9 or it didn't happen.
Forgetting the release step in reproduction. If you never navigate away / complete the request before snapshot 2, everything is legitimately alive and the filter is meaningless.
Weak references as a reflex. Weak maps fix "lifetime should track the key" cases; they do not fix unbounded caches whose keys are themselves root reachable, and they add non determinism. Reach for eviction policy first.
Ignoring the container. Heap limit ≥ cgroup limit means the kernel kills you before the collector ever struggles. Size heap to limit minus real headroom for stacks, buffers, and native memory.

Terms used.
Retained size, bytes freed if this object (and thus everything only reachable through it) died. The leak hunting sort key.
Shallow size, the object's own bytes, excluding everything it references.
Dominator, object D dominates O if every root to O path passes through D; O is then in D's retained set.
Dominator tree, the object graph reorganized so each object hangs under its immediate dominator; subtree weight = retained size.
Retainer path, a chain of references from a GC root to a given object; the "who's holding this" answer.
Three snapshot technique, filter for objects allocated between snapshots 1 and 2 that survive to snapshot 3; isolates accumulation from steady state liveness.
Heap snapshot, a serialized capture of the live object graph with sizes and references, taken after a forced collection.
Allocation pressure, a high allocation rate forcing frequent collections even with a stable live set.
Death spiral, near full heap causing back to back collections that each reclaim little; throughput collapses before OOM.
GC log / trace, the runtime's per collection narration: type, cause, heap before/after, pause duration.
Pause time target, a latency goal some collectors (e.g., G1) self tune toward; a goal, not a guarantee.
GOGC / memory limit, Go's pacing levers: heap growth ratio between cycles, plus a soft cap backstop.
Weak reference, a pointer that doesn't confer reachability (Rung 3); useful when an entry's lifetime should track its key's.
RSS (resident set size), OS visible process memory; a high water mark polluted by collector held space, not a live set measure.

Going deeper.
Jones, Hosking, Moss, The Garbage Collection Handbook: the chapters on heap analysis adjacent machinery (reference material for retained sets and dominators appears throughout the tracing chapters), plus the runtime interface chapters that explain what logs are actually reporting.
Chrome DevTools memory documentation, the canonical write ups of heap snapshots, allocation timelines, retained size, and the multi snapshot comparison workflow for V8/Node.
Eclipse Memory Analyzer (MAT) documentation, the dominator tree view and "path to GC roots" on JVM heap dumps; the tool that popularized dominator based leak hunting.
JDK documentation on unified GC logging  and the G1/ZGC tuning guides, read the tuning guide after this lesson and notice how every recommendation maps to one of the three diagnoses.
Go blog and runtime docs on the GC pacer, GOGC, and the soft memory limit, the clearest published statement of the "few levers, strong opinions" tuning philosophy.
Rung 10 next: this lesson's levers become the latency/throughput/footprint triangle, and the leak fixes become allocation friendly design.

Check yourself.
Why is a "leak" in a tracing GC language always a reachability problem rather than lost memory, and what does that imply about where the fix must go?
Define retained size in terms of the dominator tree. Why is sorting a snapshot by retained size more useful than sorting by shallow size or object count?
Walk through the three snapshot technique: what exactly do you do between each snapshot, and what precise filter isolates the leak candidates? Why does that filter work?
Production alert: pauses are long and frequent. What single chart distinguishes a leak from allocation pressure, and what does each shape of that chart tell you to do next?
Name four classic leak patterns and, for each, the reference you must break (or policy you must add) to fix it.

Answers
A tracing collector reclaims everything unreachable, so unreachable but unfreed memory can't exist; anything still occupying the heap is still referenced from some root. The collector is behaving correctly, so no GC fix is possible, the fix is in application code: find the reference chain (retainer path) from a root to the unwanted objects and break it (evict, unsubscribe, cancel, unscope, or weaken the reference).
Retained size of O = total bytes of O's subtree in the dominator tree, everything reachable only through O, i.e., everything that becomes garbage if O dies. Shallow size and count describe the leaked cargo (millions of tiny objects with tiny holders); retained size surfaces the holder whose removal frees the memory, which is the thing you can actually fix.
Snapshot 1 at warmed up steady state; run the suspect operation N times and perform its release step, snapshot 2; run the operation batch again, snapshot 3. Filter: objects allocated between snapshots 1 and 2 that are still alive at snapshot 3. It works because window 1 becomes 2 objects have survived a repeat of the operation and intervening collections, legitimate transients died, one time initialization predates the window, so survivors are either known long lived state or the leak.
Heap occupancy after full/major collections, trended over time. Climbing becomes live set growing becomes leak track (snapshots, retainer paths, break the reference). Flat but GC frequency/CPU high becomes allocation pressure (cut allocation rate, grow the nursery). Flat with sane allocation but pauses still too long becomes mis tuning/wrong collector (collector selection, realistic pause goals, heap sized to container minus headroom).
Unbounded cache/map becomes add eviction (LRU/TTL/size cap) or weak keyed map when lifetime should track the key. Event listener never removed becomes unsubscribe in the teardown path (the emitter's listener list is the retaining reference). Forgotten timer/interval becomes cancel it (the scheduler retains the callback and its closure). Closure over capture becomes narrow the captured scope so the big object isn't in the surviving environment. (Also acceptable: globals/static accumulation becomes stop appending or bound it; detached DOM subtree becomes drop the JS reference/listener holding it.)

TL;DR.
GC'd languages can't lose memory, they hold it. Every leak is a live reference chain; the fix is always breaking a reference, never a GC flag.
The usual suspects: unbounded caches, un removed listeners, forgotten timers, over capturing closures, globals, detached UI trees. The holder is long lived; the entries just pile up.
Sort snapshots by retained size (dominator tree subtree weight), then walk the retainer path from the root end to the first long lived structure in your code.
Three snapshots: steady state becomes operate + release becomes snapshot becomes operate becomes snapshot; leak candidates = allocated in window 1 becomes 2, still alive at 3.
Diagnose pauses before tuning: post full GC heap climbing = leak; flat + high GC CPU = allocation pressure; flat + sane allocation + long pauses = mis tuning.
Read GC logs for pause percentiles (p99+), frequency, heap before/after, and dominant collection type, averages hide the pain.
Every tuning lever trades within latency/throughput/footprint; bigger heap on a leak just schedules a bigger funeral. The only free lever is allocating less.
Watch for the death spiral (back to back GCs reclaiming slivers) and container mismatch (heap ≥ cgroup limit becomes OOM killed with clean GC logs).
Prove every leak fix with a before/after three snapshot diff, no diff, no fix.


Part 14. Architect Judgment.

Choosing and Fighting Your Collector.
There is no best collector, only a triangle of latency, throughput, and footprint, and the judgment to know which corner your business can afford to give up.

Tier: 10/10 Architect Judgment Lesson handle:

Intuition.

Every rung below this one taught you a mechanism: reachability, refcounts, tracing, generations, barriers, concurrency, the real runtimes, the production toolkit. This rung teaches you the thing mechanisms can't: deciding.

Here's the situation you'll actually be in. You're designing a service with a p99 latency SLO. Or you're picking a runtime for a new system. Or someone on your team says "the GC is killing us, we should pool everything" and someone else says "that's premature optimization," and both of them are looking at you. None of the previous nine lessons answers those questions directly, because those questions aren't about how collectors work, they're about which costs you're willing to pay.

The organizing idea of this lesson is a triangle. Every garbage collector, every one, from CPython's refcounts to ZGC's colored pointers, is a point inside a triangle whose corners are:
Latency, how long, and how often, the collector makes your application wait.
Throughput, what fraction of total CPU goes to your program versus to memory management.
Footprint, how much memory the collector needs beyond what your live data strictly requires.

You cannot max out all three. This isn't an engineering failure waiting for a smarter algorithm; it's structural. A collector that never pauses must do its work concurrently, which costs mutator throughput (barriers, extra threads) and footprint (floating garbage, headroom to allocate into while collecting). A collector that wastes zero memory must compact aggressively and collect eagerly, which costs pauses or throughput. A collector that spends almost no CPU must be lazy, which means holding garbage longer, footprint, or doing its work in big efficient batches, latency. Pick two, degrade the third. The architect's job is knowing which third.

The second organizing idea: you fight your collector from both sides. From above, by choosing the right runtime and tuning it against your SLO (Lesson 9 gave you the levers). From below, by writing code that gives the collector an easy job, and, critically, by knowing when not to, because allocation averse code has real costs in clarity, safety, and maintenance.

The third: collectors keep being invented. G1, ZGC, Shenandoah, Orinoco, Go's pacer, each arrived with a blog post full of impressive claims. You now know enough to evaluate a novel collector from first principles instead of from its marketing: find its invariant, find its barriers, find where its pauses hide, find what it pays. That skill outlives any particular collector.

What's actually happening.

The triangle, precisely.

Let's make the three corners concrete, because "latency/throughput/footprint" gets recited more often than it gets understood.

Latency here means GC induced latency: the distribution of pauses (not the average, the tail), plus the subtler forms. A concurrent collector can hold max pause under a millisecond and still hurt your tail latency by stealing CPU from your request threads during concurrent marking, or by slowing every pointer access through its barriers. Latency cost is "how much does the collector interfere with my program's responsiveness, in the worst cases that my SLO actually measures."

Throughput means the fraction of machine resources doing your work. A stop the world parallel collector is often the throughput champion: no barriers taxing the mutator, marking done in tight cache friendly bursts, all cores briefly focused on GC then all cores back to work. Concurrent collectors pay a permanent tax, write barriers (and in ZGC's case, load barriers) execute on the mutator's dime on every relevant memory operation, whether or not a collection is running.

Footprint means headroom. Tracing collectors need slack: a heap that's nearly full collects constantly (throughput collapses), so tracing runtimes want the heap comfortably larger than the live set, the Handbook's classic space time tradeoff. Concurrent collectors need extra slack, because the mutator keeps allocating during the collection cycle and the cycle's floating garbage isn't reclaimed until next time. Refcounting, by contrast, sits near the footprint corner: memory is freed the instant the last reference drops, and there's no need for heap headroom, which is exactly why refcounting dominates memory constrained, no warning allowed environments like iOS.

Now place the runtimes you met in Lesson 8:

The tradeoff table is the map: each production collector is a deliberate position in the triangle, not a smarter algorithm than its neighbors.
Common misconception: "Newer collectors are better collectors, ZGC beats G1 beats the old parallel collector, so always pick the newest." No. ZGC trades throughput and footprint for latency. For a batch analytics job with no latency SLO, a stop the world parallel collector can finish the job sooner using less memory. G1 isn't obsolete because ZGC exists; it occupies a different point in the triangle. "Newer" usually means "pushes further into the latency corner because that's what the market wanted", if you don't need that corner, you're paying for something you don't use.

From SLO to collector: the reasoning chain.

The decision isn't "which collector do I like", it's a chain from business requirement to mechanism:
What does the business actually measure? A p99 of 50 ms on user facing requests is a latency constraint. "Process the nightly batch inside the window" is throughput. "Fit in the container's memory limit without OOM kills" is footprint. Often two of these coexist; almost never do all three bind equally.
What's the heap shape? Live set size, allocation rate, object lifetime distribution. A 500 MB live set with furious short lived allocation is nursery heaven, generational scavenging eats it. A 100 GB live set with slow churn is where concurrent marking earns its keep and where a stop the world full collection is catastrophic.
Which mechanisms fit that shape under that constraint? Now, and only now, the machinery from rungs 4, 8 applies.

The takeaway: collector choice starts from which corner of the triangle your SLO makes non negotiable, and if none binds, the correct engineering answer is the default.

That last box deserves emphasis. Most services are not latency critical trading systems or 100 GB heap databases. For most services, the platform default (Orinoco in Node, G1 on the JVM, Go's collector in Go) is a well engineered middle of the triangle, and the highest leverage "GC work" is: don't leak (Lesson 9), don't allocate absurdly, and move on.

Fighting from below: allocation friendly code.

The collector's costs scale with what your code does. Three properties of your code dominate:

Allocation rate. Every tracing design collects when allocation fills something, nursery, heap budget, pacer target. Halve the allocation rate and you roughly halve GC frequency, across every runtime. This is the single most portable lever you own. High allocation rate is also the most common misdiagnosed problem: teams see GC time and hunt for a leak, when the heap is healthy and the collector is simply being run ragged by churn (Lesson 9's distinction).

Lifetime shape. Generational collectors are cheap when objects are either very short lived (die in the nursery, cost nothing, remember, a scavenger's work is proportional to survivors, not corpses) or effectively immortal (tenure once, then sit in the old generation undisturbed). The expensive citizens are the middle aged: objects that survive long enough to be copied and promoted, then die shortly after. Caches with mid length TTLs, per session state, request scoped objects that outlive one scavenge, these are the collector's worst customers. Shaping lifetimes means pushing objects toward one end: make temporaries die faster (don't stash them in longer lived structures "for convenience") and make long lived structures stable (allocate them at startup, mutate in place, stop churning them).

Pointer density. Marking traverses pointers. A heap of flat arrays of primitives marks almost instantly; a heap of a hundred million tiny linked objects is a pointer chasing nightmare regardless of collector. Dense, flat data structures are kinder to every tracer, and to your CPU cache, which is why this optimization tends to pay twice.

From these follow the classic techniques, each with a price tag:
Object pooling, reuse instead of reallocate. Price: you've reintroduced manual memory management, with its classic bugs wearing new clothes. Returning an object to the pool while something still references it is a use after free in GC'd disguise. Forgetting to return objects is a leak. Pools also hurt generational collectors when misused: pooled objects are long lived by construction, so pooling objects that would have died in the nursery converts free collections into old generation pressure. Pool only what's expensive and demonstrably hot.
Off heap / unmanaged memory, buy memory the collector can't see (byte buffers, native allocations, memory mapped regions). Price: full manual management of that region, serialization at the boundary, and invisibility to your heap tooling. Justified in caches and storage engines holding gigabytes of stable data; rarely justified elsewhere.
Value types / flattening, represent data as contiguous values instead of graphs of heap objects (structs, primitive arrays, columnar layouts). The gentlest of the three: less allocation and less pointer density, usually without safety costs. When the language offers it, prefer this first.

Escape analysis is the runtime's own version of this fight, and you should know it exists mostly so you don't fight battles the compiler already won. JIT and AOT compilers analyze whether an object can outlive its allocation site ("escape"); provably non escaping objects can live on the stack or in registers, never touching the heap, costing the GC nothing. Go's compiler does this as a core strategy (and will tell you its verdicts if you ask it to print its optimization decisions); JVMs apply it too, more opportunistically. Two architect level consequences: micro benchmarks of "allocation cost" are often measuring allocations the optimizer deleted, and hand pooling tiny short lived objects may be slower than letting them be stack allocated. Measure before pooling, which brings us to:

When is allocation averse code premature? Apply Lesson 9's discipline: the profile decides. If GC time is a few percent of CPU and pauses sit inside your SLO, allocation tuning is premature, its costs (uglier code, pooling bugs, lost safety) buy nothing you needed. If the profile shows GC eating meaningful CPU or pauses breaching the SLO, and the trace shows allocation pressure rather than a leak, then target the top allocation sites the profiler names, not the ones intuition names. The failure mode on both sides is real: teams that pool everything from day one carry manual memory bugs in a GC'd language and often make generational GC worse; teams that refuse to think about allocation ever ship churn bound services and blame the runtime.

Finalizers: the trap at the boundary.

Every runtime offers some way to run code when an object is collected, finalizers, del, cleaners, FinalizationRegistry, deinit. An architect needs one firm rule: never put correctness on a finalizer in a tracing runtime.

The reasons stack up:
No timeliness. Tracing GC runs when memory pressure says so, not when the object dies. An object can be unreachable for minutes, or forever, if the heap never fills enough to trigger the relevant collection, before its finalizer runs. If the finalizer releases a scarce non memory resource (file descriptor, socket, database connection, lock), you've coupled a scarce resource's lifetime to an unrelated signal. The classic production failure: file descriptor exhaustion while the heap is 20% full and the GC sees no reason to run.
Resurrection. A finalizer receives a reference to its object, so it can store that reference somewhere reachable, the object was dead and is now alive again. Runtimes have to define semantics for this (does the finalizer run again on the second death?), and those semantics are uniformly ugly. The mere possibility complicates the collector: finalizable objects can't be reclaimed in the cycle that discovers them; they must be kept, queued, finalized, and re proven dead, meaning finalizable garbage survives at least one extra collection cycle.
Ordering and threading. Finalizers run in unspecified order on runtime chosen threads. Two objects that reference each other may be finalized in either order; a finalizer that touches another finalizable object may find it already torn down.

Swift/ARC deserves the nuance: deinit under refcounting is deterministic, it runs at the exact moment the last reference drops (Lesson 3's immediacy). That's why RAII style resource handling is idiomatic in refcounted worlds and a bug factory in traced ones. The portable rule: resources are released by explicit scope constructs, defer, using, context managers, and finalizers exist only as a last ditch safety net that logs an error when it fires, because firing means someone forgot the explicit release.

Evaluating a novel collector from first principles.

New collectors will keep arriving after this guide is stale. Here's the interrogation protocol, every question maps to a rung you've already climbed:

Seven questions turn any GC announcement from marketing into mechanism, and question 7 always has an answer, because the triangle always collects its fee.

Walking through them:
The invariant. Every correct concurrent/incremental tracer maintains some form of the tricolor invariant (Rung 6): either no black becomes white pointers (strong), or every white object reachable from black retains a gray protected path (weak, upheld by snapshot at the beginning). Ask which one, because it predicts the barrier style and the floating garbage behavior. If the paper can't state its invariant crisply, be suspicious.
The barriers. Write barriers? Read/load barriers (à la ZGC)? What's the fast path, a mask check, a card mark, a conditional call? Barriers are the mutator side tax that never shows up in "pause time" charts. A collector advertising sub millisecond pauses with heavyweight load barriers has moved cost from the pause column to the throughput column, not deleted it.
The hidden pauses. "Pauseless" collectors still stop the world, briefly, at phase transitions: root scanning, marking termination, remap kickoff (Rung 7's safepoints). Ask: what work is inside those stops, and does it scale with anything? Stops that scale with thread count, stack depth, or root set size are fine at ten threads and interesting at ten thousand. Also ask about per thread delays: safepoint latency depends on the slowest thread reaching a safepoint, so one thread in a long JIT compiled loop without safepoint polls delays everyone.
Movement. Compaction fights fragmentation (Rung 4), but moving an object while the mutator can see it requires machinery: forwarding pointers, load barriers that heal stale references, or copy on access protocols. Non moving concurrent collectors (Go's) dodge this whole category and accept fragmentation risk instead. Whichever choice, there's a cost, find it.
Generations. If generational: how do remembered sets work and what do they cost (Rung 5)? If not: the collector has bet that its concurrent machinery is cheap enough to trace short lived garbage at full price, or that escape analysis and allocation discipline will keep churn down, Go's bet. That bet has a known failure mode: allocation heavy workloads spend real CPU on GC that a nursery would have absorbed.
Pacing. A concurrent collector races the mutator (Rung 7). What happens when it loses, when allocation outruns collection? Every design has a backstop: allocation throttling, mutator assists (allocating threads forced to do GC work, which turns "no pauses" into "diffuse slowdowns on the allocating threads"), or a stop the world fallback. The backstop is the collector's true worst case; find it before production does.
The surrendered corner. Sum the answers. Barriers and GC threads becomes throughput paid. Headroom and floating garbage becomes footprint paid. Batching and stops becomes latency paid. The announcement will emphasize the corner it wins; your job is naming the corner it quietly gave up, and checking whether that's a corner your workload can spare.

This protocol is also how to read The Garbage Collection Handbook critically, the guide's canon. The Handbook is encyclopedic on mechanism and honest about tradeoffs, but it's an algorithms book: it catalogs designs, and it can't know your SLO, your heap shape, or your team. Read it with the triangle in one hand and your workload in the other. When it presents an elegant algorithm, ask the seven questions; when two designs seem equivalent on paper, remember that constant factors, cache behavior, and engineering maturity decide real deployments, which is why production runtimes (Rung 8) converge on a small set of thoroughly engineered designs rather than the full zoo the literature offers.
Common misconception: "We can eliminate GC cost by pooling all our objects / going off heap / minimizing allocation everywhere." You can't eliminate memory management cost; you can only choose who pays it. Pool everything and you are now the collector, you've traded GC CPU for engineer hours, use after release bugs, and leak by forgotten return, in a language whose tooling assumes the runtime manages memory. Sometimes that trade is right (hot paths in latency critical systems, giant stable caches). As a default posture it's the most expensive way to run a garbage collected language.

The workflow (copy this).

When you're the architect making a memory management call, new system, new SLO, or a "the GC is the problem" escalation, run this sequence:
Write down the binding constraint. One sentence, with a number: "p99 ≤ X ms," "batch completes in Y hours," "fits in Z GB." If you can't produce the number, you don't have a GC decision yet, you have a default collector situation. becomes Verify: the constraint names one triangle corner (maybe two), and stakeholders agree it's the real one.
Characterize the workload. Live set size, allocation rate, lifetime shape (churny? middle aged heavy? stable?), heap size ceiling. Get these from measurement (Lesson 9's tooling) if the system exists, from honest estimation if it doesn't. becomes Verify: you can sketch the heap: how big, how fast it churns, what survives.
Pick the triangle position, then the collector. Use the decision flowchart above. Choose the runtime/collector whose defended corner matches your binding constraint; explicitly write down which corner you're surrendering and confirm the business can afford it. becomes Verify: your design doc contains the sentence "we are trading for " and nobody objects.
Tune before you rewrite. Apply the platform's levers (heap size, pause target, collector flags, Lesson 9) against your constraint. Measure under production shaped load, watching the tail, not the mean. becomes Verify: constraint met or a measured gap quantified.
Only then, shape the code, surgically. If tuning leaves a gap and the profile blames allocation pressure: take the top allocation sites from the profiler, apply the cheapest adequate fix in order, flatten data structures, shorten lifetimes, then pooling/off heap only for proven hot, proven expensive objects. Re measure after each change. becomes Verify: each change moves the constraint metric; revert any that don't.
Audit the boundaries. No correctness on finalizers, every scarce resource has an explicit release path; finalizers at most log. Any pooled or off heap region has an owner, an audit story, and a leak check. becomes Verify: grep for finalizer/ del /cleaner usage; each instance is a safety net, not a mechanism.
Leave the reasoning behind. Document the constraint, the workload sketch, the trade, and the tuning baseline. The next engineer who sees a GC alert should find why this collector, not just which. becomes Verify: a newcomer can answer "why this runtime/collector/flags" from the doc alone.

Produce the artifact.

Write a one page Collector Decision Memo for a system you know well (a service at work, a side project, even a hypothetical you fully specify). It must contain:
The binding constraint, one sentence, one number, one triangle corner.
The workload sketch, live set, allocation rate (qualitative is fine: "heavy per request churn, 200 MB stable state"), lifetime shape.
The choice, runtime + collector, and the explicit sentence: "We trade to get, because."
The rejected alternative, the nearest other sensible choice and the one workload fact that killed it.
The tripwire, the metric and threshold that would reopen this decision ("if GC CPU exceeds N% under load test" / "if p99 pause exceeds the SLO budget's GC share").

Then stress test it: run the seven question protocol against your chosen collector as if it were a novel design you distrust. If you can't answer where its pauses hide or who pays its barrier tax, go back to Lesson 7/8 material for that runtime until you can. The memo is done when both halves, the business chain and the mechanism chain, hold up to an adversarial reader.

Pitfalls.
Chasing the newest collector by default. Latest ≠ best for you; the newest designs push into the latency corner and bill throughput and footprint for it. A batch job on an ultra low latency collector is paying for a product feature it never uses.
Optimizing GC with no binding constraint. If no SLO number binds, the default collector plus leak hygiene is the correct architecture. Tuning flags and pooling objects without a constraint is motion without progress.
Pooling short lived objects in a generational runtime. You convert nursery free deaths into long lived heap pressure and reintroduce use after release. Pooling is for proven expensive, proven hot objects, a shortlist, not a lifestyle.
Trusting pause time charts alone. Concurrent collectors move cost into barriers, GC threads, and allocation assists, visible in throughput and CPU, invisible in pause histograms. Compare total cost, not one column.
Correctness on finalizers. Unreachable ≠ finalized soon. Scarce resources need explicit release; a fired finalizer that mattered is a bug that got lucky.
Benchmarking allocations the compiler deleted. Escape analysis stack allocates provably non escaping objects; your micro benchmark may be measuring nothing. Profile the real system.
Ignoring the concurrent collector's backstop. Every concurrent design has a lose the race behavior, assists, throttling, or STW fallback. If you haven't load tested into it, you haven't seen your worst case.
Reading the Handbook as a menu instead of a map. The literature catalogs dozens of designs; production converges on few, because engineering maturity and constant factors dominate asymptotic elegance. Use the book to understand mechanisms, not to shop for exotica.

Terms used.
Latency/throughput/footprint triangle, the three way tradeoff every collector positions itself within; improving one corner costs at least one other.
SLO (service level objective), the measured target (e.g., p99 latency) that turns "fast" into a number a collector choice can be tested against.
Allocation rate, bytes allocated per unit time; the primary driver of GC frequency in every tracing design.
Lifetime shaping, writing code so objects are either very short lived (nursery free) or effectively immortal, avoiding expensive middle aged survivors.
Object pooling, reusing objects instead of reallocating; manual memory management smuggled back into a GC'd language.
Off heap memory, memory outside the collector's view (native buffers, mapped files); zero GC cost, full manual responsibility.
Escape analysis, compiler analysis proving an object can't outlive its allocation site, allowing stack/register allocation that bypasses the heap entirely.
Finalizer, runtime hook run when an object is collected; non deterministic in tracing runtimes, deterministic (deinit) under refcounting.
Resurrection, a finalizer storing a reference to its dying object, making a dead object reachable again.
Mutator assist, a pacing backstop where allocating threads are forced to perform GC work when allocation outruns concurrent collection.
Floating garbage, objects that died during a concurrent cycle but survive it, reclaimed next cycle; a footprint cost of concurrency.
Load barrier, a check executed on pointer reads (ZGC style), enabling concurrent relocation at a per access throughput cost.

Going deeper.
Jones, Hosking, Moss, The Garbage Collection Handbook: the comparative chapters and each algorithm chapter's cost analysis are the canonical deep treatment of the tradeoffs this lesson organizes; read them with the seven question protocol in hand.
The V8 blog's Orinoco and "Trash Talk" posts, a case study in an engineering team narrating which triangle corners they bought and paid for, phase by phase.
The design documents / release notes for ZGC, Shenandoah, and Go's GC pacer, three teams solving "concurrent collection" with different invariants, barriers, and backstops; excellent protocol practice.
Your own runtime's GC tuning guide, the authoritative list of levers from step 4 of the workflow, and usually candid about what each lever trades away.

Check yourself.
Name the three corners of the collector tradeoff triangle and, for each corner, one concrete mechanism cost a collector pays when it sacrifices that corner.
A colleague proposes migrating a nightly batch analytics job to an ultra low pause concurrent collector "because it's the modern one." Argue the counter position using the triangle.
Why can pooling short lived objects make performance worse in a generational runtime, and what two classes of bugs does pooling reintroduce?
Why must correctness never depend on a finalizer in a tracing runtime, and why is the rule different for Swift's deinit?
You're handed a paper on a brand new concurrent collector. List at least five of the seven questions you'd interrogate it with.

Answers
Latency, sacrificing it means batching work into stop the world pauses (cheap, cache friendly, but the mutator waits). Throughput, sacrificing it means barriers on mutator memory operations (write or load barriers) and CPU spent on concurrent GC threads/assists. Footprint, sacrificing it means heap headroom above the live set, floating garbage carried across concurrent cycles, and auxiliary structures (remembered sets, forwarding metadata).
A batch job's binding constraint is throughput (finish inside the window), not latency, nobody is waiting on individual requests, so pauses are free. The concurrent collector charges a permanent throughput tax (barriers, GC threads) and needs extra heap headroom to buy pause reductions the job doesn't benefit from. A stop the world parallel collector with a generous heap will likely finish the batch sooner in less memory. Newer = further into the latency corner, not universally better.
Pooled objects are long lived by construction. Short lived objects would have died in the nursery at near zero cost (scavenge cost is proportional to survivors); pooling promotes them into long lived heap, adding old generation pressure and remembered set/barrier traffic. The reintroduced bug classes: use after release (returning an object to the pool while a reference still exists, a dressed up dangling pointer) and leaks (objects never returned to the pool).
Tracing GC gives no timeliness guarantee: an object can be unreachable indefinitely before collection, so a scarce resource (fd, socket, connection) released in a finalizer may be held long after death, resource exhaustion while the heap looks healthy. Plus resurrection, unspecified ordering, and the extra collection cycle finalizable objects survive. Swift's deinit runs deterministically at the moment the last reference drops (refcounting's immediacy), so RAII style release is safe there. Portable rule: explicit scope based release everywhere; finalizers only as logging safety nets.
(Any five:) What invariant does it maintain (strong vs weak tricolor)? Where are its barriers and who pays (write vs load, fast path cost)? Where do its pauses hide (phase transition stops, what they scale with, safepoint latency)? Does it move objects, and how, concurrently (forwarding, healing barriers)? Is it generational, and if not, what absorbs allocation churn? How does it pace against allocation, and what's the backstop when it loses the race (assists, throttling, STW fallback)? Which triangle corner did it surrender?

TL;DR.
Every collector is a point in the latency/throughput/footprint triangle; you cannot win all three corners, pick which one the business can surrender.
Decide from the SLO: hard tail latency becomes concurrent (ZGC class or generational+concurrent); throughput bound batch becomes stop the world parallel; footprint/determinism becomes refcounting or a small tuned heap; nothing binding becomes platform default, spend effort elsewhere.
"Newest collector" usually means "deepest into the latency corner", it bills throughput and footprint for a benefit you may not need.
Your three code side levers, in order of gentleness: flatten data (fewer pointers), shape lifetimes (die young or live forever, middle aged objects are the expensive ones), and only then pool/off heap for proven hot objects.
Pooling is manual memory management reintroduced: use after release and forgotten return bugs, plus it can make generational GC worse by promoting would be nursery deaths.
Escape analysis already stack allocates provably non escaping objects, measure before hand optimizing allocations the compiler may have deleted.
Never put correctness on a finalizer in a tracing runtime (no timeliness, resurrection, no ordering); explicit scope based release always; deinit under refcounting is the deterministic exception.
Evaluate any new collector with seven questions: invariant, barriers, hidden pauses, movement, generations, pacing/backstop, and the corner it quietly gave up.
Concurrent collectors always have a lose the race backstop (assists/throttle/STW), that backstop is your true worst case; load test into it.
Leave a decision memo behind: constraint, workload sketch, the explicit trade, the rejected alternative, and the tripwire metric that reopens the decision.


Part 15. Debug.

Garbage Collection: Debugging at Staff Level.
How memory and pause problems actually present in production, the ordered moves that route you to the right playbook in the first fifteen minutes, and the judgment to stabilize before you've finished root causing.

Debugging a collector is unlike debugging your own code in one decisive way: the collector is almost never the bug. When a GC'd service leaks, the collector is behaving perfectly, it is faithfully keeping alive exactly the memory your code still points at. When a service stalls, the collector is doing precisely the work its configuration and your allocation rate demand. So GC debugging is rarely "fix the collector." It's "read the collector's behavior as a symptom, and trace it back to the application decision, a reference not broken, an allocation rate too high, a knob set against the workload, that made it behave that way." The whole discipline is refusing to blame the housekeeper for the mess the guests left.

This page assumes the mechanism from./concepts.md and the diagnostic spine from Rung 9; it turns that spine into a first responder's sequence.

How this layer fails.

GC problems present as a small, specific taxonomy, not the infinite variety of application bugs. Learn the shapes and you can name most incidents from the log alone.
The slow leak (live set growth). Post full GC heap occupancy climbs steadily across hours or days; each full collection reclaims a little less; pauses lengthen because mark time scales with the live set. Endgame is OOM or the death spiral. The collector is innocent: something root reachable, a cache, a listener list, a global, a timer's closure, is accumulating entries that should have been removed. This is Rung 2 reachability doing exactly what it promised: reachable but useless is not garbage to the collector, only to you.
Allocation pressure (churn). Heap is flat, the live set is stable and reasonable, but the collector runs constantly and eats real CPU, because you allocate garbage at a furious rate. Minor/scavenge collections dominate. This is not a leak and no snapshot will find it; the fix lives at the allocation sites, not in the object graph.
Mis tuning / wrong collector. Live set stable, allocation sane, yet pauses still blow the latency SLO, a heap so small the collector runs hot, so large that rare full collections are enormous, a throughput collector serving a latency sensitive workload, or pause target knobs set to values the collector can only answer by thrashing. The only failure mode where flags are the primary fix.
The promotion/tenuring surprise. A subtler cousin of pressure: objects that should die young in the nursery are living just long enough to get promoted to the old generation (Rung 5), converting cheap scavenge garbage into expensive major collection work. Symptom: minor pauses look fine, but old gen occupancy and major collection frequency creep up under load even without a true leak.
The barrier/finalizer tail. Finalizers and cleanup hooks that resurrect objects or run arbitrary work during collection, stretching pauses unpredictably and sometimes keeping objects alive one extra cycle. Rare, but nightmarish because the retained memory has no clean retainer path, it's held by the finalization queue itself.
The container OOM kill. Not a collector event at all: the process is killed by the kernel because the heap was sized at or above the cgroup limit, and the GC logs look perfectly calm right up to the SIGKILL. The scariest because your primary instrument shows nothing wrong.
Floating garbage under concurrency. A concurrent collector (Rung 7) legitimately keeps some already dead objects alive for a cycle because they died after the marking wavefront passed them. Usually benign; occasionally mistaken for a leak by someone reading a single snapshot.

The triage sequence.

The first fifteen minutes are about routing, not fixing. You are trying to land in the correct playbook, and the moves are ordered because each one cheaply rules out an entire branch.
Pull the GC log first, before any snapshot, before any code reading. (If it wasn't enabled, that is your first postmortem action item, and you're already one incident behind, turn it on now.) The log is the collector narrating itself, and it answers the routing question faster than anything else. You open a snapshot only after the log has told you a leak is even plausible; snapshotting a churn problem looks healthy and burns an hour.
Ask the one question that halves the world: is post full GC heap occupancy climbing over hours, or flat? Climbing becomes live set growth becomes the leak track. Flat becomes pressure or mis tuning. This single distinction routes you to two playbooks that do not overlap, so getting it right first is worth more than any later cleverness. Trend the log; don't eyeball single lines.
If flat, split pressure from mis tuning by GC CPU share and frequency. High GC CPU / high collection frequency with a flat heap becomes allocation pressure becomes go to the allocation profiler. Sane frequency and CPU but pauses still violating the SLO becomes mis tuning / wrong collector becomes the tuning track. You look at CPU share third because it's only meaningful once step 2 has established the heap is flat, a climbing heap makes CPU share a red herring.

Why this order and not "just take a snapshot"? Because the snapshot is the most expensive and most specific instrument, it forces a full collection, it can page a hot node, and it only answers the leak question. Spending it before the log has confirmed a leak is the single most common way people waste the first hour. Cheap and general (the log) before expensive and specific (the snapshot), every time.

Localizing the fault.

Once routed, the game is bisection, cutting the search space in half with each move rather than reading the whole heap.

Bisect the leak in time, then in the graph. In time: the log's occupancy slope is a clock. Correlate the growth's start with a deploy, a traffic change, or a specific job kicking off, a leak that began exactly at a release cuts your suspect code to one diff. In the graph: the three snapshot filter (steady state becomes operate + release becomes snapshot becomes operate becomes snapshot; keep objects allocated in window 1 becomes 2 that survive to 3) discards the entire healthy live set in one move, leaving only accumulation. Then sort survivors by retained size, the dominator tree subtree weight, which hands you the shortest possible list of "objects whose death frees the most memory." Then walk the retainer path from the root end and stop at the first structure you recognize as your own long lived state. Each of those three cuts (time, three snapshot filter, retained size sort) halves or better the space; naive object list scrolling halves nothing.

Bisect pressure by allocation site, then by path. The allocation profiler organizes garbage by the stack that created it. Sort by bytes, and the top handful of sites usually accounts for most of the churn. To confirm which is harmful rather than merely large, bisect by disabling or short circuiting one hot endpoint under load and watching whether GC CPU drops, a large allocation site whose bytes all die young in the nursery is nearly free and is a false lead; a moderate one whose objects keep getting promoted is the expensive one.

Bisect mis tuning one lever at a time. The cardinal rule: change one knob, hold a load test constant, compare pause percentiles (never averages, GC pain is tail pain). Two knobs at once and you can attribute nothing. The knob's response is itself the bisection: halve GOGC and if pause frequency doubles exactly as theory predicts, you've confirmed pacing works and the real problem is allocation volume, not the flag.

The hard bugs.

The leak with no clean retainer, finalizers and cleanup queues. An object shows up in the growing set but its "path to GC root" runs through the runtime's finalization machinery, not your code. It's held because it has a finalizer and is waiting its turn to run one, or because a finalizer resurrected it. A staff engineer corners this by looking for finalizer/cleaner registration on the leaking type and, per Rung 10's warning about finalizer hazards, replacing finalization with explicit, deterministic cleanup (try with resources / defer / disposal patterns) so lifetime stops depending on when the collector feels like running.

The intermittent tail pause, the p99.9 heisenbug. Average pauses look healthy; a 5 ms mean hides a 2 second p99.9, and it only bites under a load pattern you can't reproduce at your desk. Cornering it means refusing to debug from averages: you capture the pause distribution and the GC log lines around the worst pauses, correlate the tail with a specific collection type or cause (a rare full collection? a promotion spike? a concurrent cycle losing the race against allocation and falling back to a stop the world?), and reproduce with a load test shaped like the real tail, not the real mean.

The heap that's flat in the log but grows in RSS. Someone swears there's a leak; the post full GC occupancy is dead flat. The trap is that RSS includes collector held free space the runtime hasn't returned to the OS, fragmentation, native/off heap buffers, and thread stacks, none of it a heap leak. A staff engineer corners this by never diagnosing a leak from RSS: only trended post full GC heap occupancy diagnoses one. If that's flat, the growth is off heap (native library, direct buffers, mmap) and the GC tools are the wrong tools entirely, you've just saved a day of snapshotting the wrong space.

The container OOM kill with calm logs. The process dies by SIGKILL, the GC log shows nothing alarming, and there's no OutOfMemory stack trace to read. Cornered by structure, not by live debugging: confirm the runtime actually sees the cgroup limit, and size the heap to limit minus real headroom for stacks, native memory, and buffers. The absence of GC drama is the tell, the kernel killed the process before the collector ever got to struggle.

The promotion cliff under load. Everything is fine until throughput crosses a threshold, then old gen occupancy and major collections climb even though there's no true leak, objects are surviving the nursery just long enough to get tenured because the young generation is too small for the live at any instant working set, or because request latency lengthened object lifetimes past the promotion threshold. Cornered by reading promotion rate from the log alongside the allocation profile: the fix is usually a larger nursery (so the young die young, Rung 5) or shortening object lifetimes, not a bigger old generation.

False trails.
"RSS went up, so we're leaking." The single most reliable wrong turn. Resident memory is a high water mark polluted by collector held free space and native memory; it is not a live set measurement. Only post full GC heap occupancy, trended, diagnoses a leak. Chasing RSS sends you snapshotting a heap that's actually flat.
"Memory grew, add more heap / tune the GC." If it's a real leak, a bigger heap only delays the crash and lengthens the eventual full heap pauses, it schedules a bigger funeral. And no flag can fix reachability; the collector is correctly keeping what your code points at. Snapshot first, flags later.
"The biggest object list is huge, those strings are the leak." The million tiny strings are the cargo, not the holder. Sorting by count or shallow size points at the innocent entries; only retained size on the dominator view finds the map/listener/cache actually holding them.
"Average pause is 5 ms, we're fine." GC pain lives entirely in the tail. An average hides the p99.9 that's timing out real users. Percentiles or it didn't happen.
"The snapshot shows dead objects, the collector is broken." Under a concurrent collector, floating garbage, objects that died after the marking wavefront passed, legitimately survives one cycle. It's not a collector bug and it's not your leak; it's the documented cost of collecting without stopping the world (Rung 7).
"GC CPU is high, we have a leak." Flat heap plus high GC CPU is pressure, not a leak, you're allocating fast, not accumulating. Sending this to the snapshot workflow finds nothing and wastes the incident. The heap slope question (climbing vs. flat) must come first.
"The weak reference will fix the cache." Weak maps fix "lifetime should track the key" cases only; they do nothing for an unbounded cache whose keys are themselves root reachable, and they add non determinism. Reaching for weakness as a reflex hides the real need for an eviction policy.

When to stop debugging.

Root cause is a luxury of a stable system. The moment the service is user visibly degrading, pauses timing out requests, the death spiral collapsing throughput, minutes from OOM, a staff engineer's job flips from diagnose to stabilize, and the discipline is doing that without destroying the evidence you'll need to actually fix it later.

Stabilize when: post full GC occupancy is climbing toward the ceiling and you're minutes from OOM; the death spiral has started (back to back collections reclaiming slivers, GC CPU dominating, throughput falling before any OOM error); or pauses are actively breaching the SLO and users are feeling it. In all three, mitigation buys the hours that calm root causing requires. A leak that takes six hours to manifest cannot be diagnosed faster by staring harder while the current instance dies.

Preserve evidence while you stabilize. This is the part juniors skip and regret. Before you restart the affected instance:
Capture a heap dump from the dying node if you can afford the pause, or confirm your automatic heap dump on OOM path is armed so the kernel/runtime grabs one at death. A restart that reclaims the memory also erases the only crime scene where the leak was fully grown.
Snapshot the GC log window around the incident, the occupancy slope, the pause percentiles, the dominant collection type, so the trend survives the restart even if the process doesn't.
Record the exact time, deploy version, and traffic shape at onset, so you can correlate the growth's start with a diff later.

Then mitigate, cheapest reversible lever first: roll back the suspect deploy if the leak's onset correlates with a release (the fastest real fix, a leak that started at 14:03 alongside a deploy is that deploy until proven otherwise); or roll the affected instances on a schedule to stay ahead of the growth curve while you diagnose the captured dump offline; or, if it's pressure rather than a leak, shed or throttle load to drop the allocation rate below the collector's pace. Enlarging the heap is a scheduling decision to buy time, explicitly not a fix, and never the move on a confirmed leak, where it only makes the eventual pauses bigger.

The staff move is holding both truths at once: the incident is not the time to find root cause, and the restart that ends the incident must not be the thing that makes root cause impossible. Stabilize the service, preserve the dump, root cause on the canary. Then prove the fix the only way a GC fix can be proven, a before/after three snapshot diff showing the survivors are gone. A leak fix without that diff is a guess wearing a commit message.

See also./tools.md, the instrument panel: the log, snapshot, dominator tree, allocation profiler, and tuning knobs this playbook drives./concepts.md, the ten rung mechanism ladder every symptom here traces back to./lessons/L09 leak diagnosis and tuning.md, the full production practice rung: three snapshot technique, retainer paths, the three pause diagnoses, and the tuning lever trade table./debugging/ index.md, the general systematic debugging discipline this specializes./profiling benchmarking/ index.md, allocation profiling and percentile driven measurement in depth./memory hierarchy cpu caches/ index.md, why allocation rate and object layout matter below the collector, at the hardware line.


Part 16. Tools.

Garbage Collection: Tools.
The staff engineer's instrument panel for a running collector, what each gauge measures, how to read it under pressure, and what none of them will ever tell you.

You do not debug a collector by staring at code. The collector runs in another thread, on another clock, against a heap that changes shape thousands of times a second. Everything you learn about it, you learn through instruments. This page is the panel: the log that narrates every collection, the snapshot that freezes the object graph, the profiler that names the allocation sites, the metrics feed that trends occupancy over hours, and the pacing knobs that are as much a diagnostic probe as they are a fix. Master the panel and the collector stops being a black box that occasionally freezes your service, it becomes a machine you can read.

Everything here builds on the diagnostic spine from Rung 9: heap occupancy after full collection, trended over time, is the single most diagnostic chart in GC. The tools exist to produce and interrogate that chart and its neighbors.

The toolbox at a glance.

Core tools, deeply.

The GC log / trace, the collector's confession.

What it is. Every major runtime will narrate its collections if asked: one line per collection giving the type (young/minor vs. mixed/major vs. full), the cause, heap size before becomes after, and the pause duration. On the JVM it's unified logging; on Node/V8 it's; on Go it's, which prints heap goal, live heap, pause components, and the collector's CPU share per cycle. CPython narrates its cycle detector through the gc module's debug flags.

How a staff engineer actually uses it. The tutorial reads one line. You read the shape of the stream. You are never asking "how big was this pause", you are asking three trend questions the individual lines can only answer in aggregate: (1) Is climbing over hours, or flat? That one line splits your whole world into leak vs. everything else. (2) Which collection type dominates the CPU, a flood of minor/scavenge lines means allocation pressure; ballooning full/major pauses mean live set growth. (3) What's in the cause field, allocation failure vs. an occupancy threshold vs. an explicit trigger tells you whether the collector is reacting or being provoked. You pipe the log to a file and trend it; you do not eyeball it line by line.

One power move. Turn the log on in production permanently, before anything is wrong, and ship its post GC occupancy and pause percentile series to your dashboards. The narration is cheap, near zero overhead, and it is the one artifact you cannot reconstruct after the incident. A leak that's been climbing for three days is obvious in a three day trend and invisible in a snapshot taken once it's already on fire.

Its blind spot. The log tells you the collector is keeping a lot of memory alive. It will never tell you what that memory is or who is holding it. It sees bytes and durations, not object identity. The moment the trend says "leak," the log has done its whole job and hands you to the snapshot.

The heap snapshot + the dominator tree, freezing the crime scene.

What it is. A snapshot is a serialized capture of the entire live object graph, every object, its size, and its outgoing references, taken after a forced collection so you're looking at survivors, not corpses awaiting pickup. Chrome DevTools takes them for V8/Node (also programmatically); on the JVM you capture a heap dump and open it in Eclipse MAT. Every object carries two sizes: shallow (its own bytes) and retained (everything that becomes unreachable if it dies), and the retained number is computed from the dominator tree, the object graph reorganized so each object hangs under the dominator through which all root paths must pass.

How a staff engineer actually uses it. You never scroll the object list. You do exactly two things: sort by retained size, and walk the retainer path from the root end. Sorting by count or shallow size shows you the cargo, a million innocent little strings, and wastes the afternoon. Retained size on the dominator view surfaces the holder: the 64 byte map whose retained size is 800 MB. Then you read the retainer path (the tools call it "path to GC root") from the root downward, and the first frame you recognize as your own long lived state is almost always the finger to cut. As L09 puts it: the snapshot's job is to find the finger.

One power move. The three snapshot technique. One snapshot can't distinguish a leak from a healthy but large heap, because growth is a property of comparison, not of any single frame. So: snapshot at steady state becomes run the suspect operation N times and its release step becomes snapshot becomes run the batch again becomes snapshot. Then ask the tool for objects allocated between snapshots 1 and 2 that are still alive at snapshot 3. Those had two full opportunities plus intervening collections to die and didn't, they're either genuine long lived state or your leak, and nothing else survives the filter.

Its blind spot. A snapshot is a single instant. It cannot show you rate, how fast garbage is being created and destroyed, because everything ephemeral is already gone by the time the forced collection completes. If your problem is churn rather than accumulation (flat heap, screaming GC CPU), the snapshot looks perfectly healthy and lies to you by omission. That's the allocation profiler's job.

The allocation profiler, catching garbage at birth.

What it is. Where the snapshot shows what survived, the allocation profiler shows what was born and where. Go's pprof heap profile samples allocations and organizes them by allocation site (the call stack that created the object); V8 offers allocation sampling and an allocation timeline; the JVM has allocation profiling through tools like async profiler and Java Flight Recorder; Python has tracemalloc for allocation site tracking. The organizing axis is the stack that allocated, which is a fundamentally different lens from the object graph snapshot.

How a staff engineer actually uses it. You reach for it when the log says "flat heap, high GC CPU", allocation pressure, not a leak. The question is no longer "who's holding this" but "which hot path is minting per request garbage." You profile under representative load, sort allocation sites by bytes, and attack the top few: the JSON reserialized on every call, the intermediate slice rebuilt in a loop, the boxing in a tight numeric path. Recall from Rung 5 that scavenge cost scales with survivors, not corpses, so cheap short lived garbage in the nursery is nearly free, and the profiler's real value is finding the allocation that's needlessly promoted or the volume so high it forces collections regardless.

One power move. Correlate the allocation profile with the promotion rate from the GC log. A high allocation site whose objects all die young is often fine, leave it alone (premature pooling is its own bug, per Rung 10). A moderate allocation site whose objects keep getting tenured into the old generation is the expensive one, because it's converting cheap nursery garbage into expensive old gen work. The profiler alone can't see that distinction; the profiler plus the log can.

Its blind spot. Sampling profilers see volume and location, not lifetime or reachability. They'll happily point at a huge, totally healthy allocation site (a buffer you allocate once and reuse) and stay silent about a tiny allocation that leaks one object per request forever. Volume is not the same as harm, a profiler ranks by bytes born, and harm is about which of those bytes refuse to die.

The runtime metrics feed, the always on trend.

What it is. The programmatic, structured view the log gives you as prose: Go's and runtime.MemStats, the JVM's garbage collector MXBeans over JMX, and V8's GC entries surfaced through PerformanceObserver. This is what feeds dashboards and alerts rather than a human's eyes.

How a staff engineer actually uses it. You build exactly three panels and one alert. Panels: post full GC heap occupancy (the leak detector), GC CPU share (the pressure detector), and pause duration percentiles, p50, p99, p99.9 (the latency detector). The alert fires on GC CPU share and post GC occupancy climbing, not on out of memory, because the death spiral (back to back collections each reclaiming slivers) collapses throughput well before the OOM error ever prints. GC pain is tail pain: a 5 ms mean pause hiding a 2 second p99.9 is a broken service with a healthy looking average.

One power move. Alert on the derivative, not the level. Absolute heap size is noisy and workload dependent; the slope of post full GC occupancy over hours is the clean leak signal. A gently rising floor that never comes back down is a leak with a paper trail, long before it trips any absolute threshold.

Its blind spot. Metrics tell you that and how bad, never why or where. They're the smoke detector, indispensable for knowing there's a fire and roughly how big, useless for finding which wire shorted. They route you to the snapshot or the profiler; they never replace them.

The pacing and tuning knobs, instruments, not just fixes.

What it is. The collector's goal setting surface: Go's GOGC and soft memory limit, the JVM's heap sizing and pause time targets (e.g., G1's goal), collector selection itself. Most people treat these purely as fixes. A staff engineer also treats them as probes.

How a staff engineer actually uses it. Every knob is a trade inside the latency/throughput/footprint triangle (Rung 10), and the response to a knob is diagnostic. Halve GOGC and watch: if pause frequency doubles and occupancy behavior is otherwise unchanged, you've confirmed the collector is pacing exactly as theory says and your problem is genuine allocation volume, not mis tuning. Set a pause time target and watch throughput drop by the predicted amount, if it doesn't respond, your target is a fantasy value the collector is quietly ignoring. You change one lever at a time, hold a load test constant, and compare pause percentiles, because a change you can't attribute taught you nothing.

One power move. Size the heap to the container limit minus real headroom for stacks, native memory, and buffers, and verify the runtime actually sees the cgroup limit. The nastiest production death has no GC log drama at all: a heap sized at or above the container limit gets the process OOM killed by the kernel while the collector's logs look perfectly calm, because the collector never even got the chance to struggle.

Its blind spot. No knob can fix reachability. If the heap is climbing because your code still points at memory it shouldn't, every lever, bigger heap most of all, just schedules a bigger, later funeral and lengthens the final pauses. The tuning surface is powerful precisely and only when the live set is stable; against a leak it is pure delay dressed as a fix.

Choosing under pressure.

"The service is stalling / freezing." GC log first, every time. Read whether post full GC heap is climbing ( becomes leak, go to snapshot) or flat ( becomes pressure or mis tuning). Do not open a snapshot yet, a snapshot of a churn problem looks healthy and burns an hour. The log routes you in under a minute.

"Memory keeps growing until we OOM/restart." Confirm it's heap and not RSS, resident memory includes collector held free space the runtime hasn't returned to the OS, so RSS is a high water mark, not a live set measurement. Trend post full GC occupancy. If it climbs, it's a leak: go straight to the three snapshot workflow and the dominator tree. If it's flat and only RSS is high, you may just be looking at retained but idle arena space, not a bug at all.

"GC is eating our CPU but memory looks fine." Allocation pressure. Skip the snapshot entirely, go to the allocation profiler, find the top per request allocation sites, and either cut them or give the nursery room so the young die young. Reach for tuning only after you've seen the profile.

"Pauses violate our latency SLO but allocation and live set are both sane." This is the only first move is tuning case. Revisit collector choice against the SLO before micro tuning any flag, the collector selection decision dwarfs flag fiddling (Rung 8). Then set realistic pause goals and right size the heap, one lever at a time against a fixed load test.

Setup that pays rent.

The incident is not the time to add instrumentation. Everything below is configured before you need it, because the data you most want is the data that must already have been recording when the trouble started.
GC logging on in production, permanently, shipped to dashboards. It's near free and it's the one artifact you cannot backfill. A three day leak trend is obvious in three days of history and invisible in a snapshot taken after it's already burning. Your first postmortem action item, if it wasn't on, is turning it on, which means you're already one incident behind.
The three canonical panels and the right alert. Post full GC occupancy (leak), GC CPU share (pressure), pause percentiles p50/p99/p99.9 (latency). Alert on GC CPU share and rising post GC occupancy, not on OOM, because the death spiral beats the OOM error to the punch. Alert on the slope, not the level.
Snapshot access on a canary or a reproducible staging path. You rarely want to snapshot a hot production node, the forced full collection and the dump itself cause a real pause. Have a canary or a load replayable environment where you can run the three snapshot dance without paging anyone. Decide this before you need it, not while the pager is buzzing.
A heap dump on OOM capture path. Configure the runtime to capture a heap dump automatically when it hits an out of memory condition (the major JVMs and Node both support this). A leak that only manifests after six hours in production is one you may never reproduce interactively, the automatic dump at death is sometimes the only crime scene photo you'll ever get.
Allocation profiling wired but idle. Keep the profiler one flag or one endpoint away, verified to work, so that when the log says "pressure" you're profiling in seconds rather than shipping a new build to add it.
Heap sized to the container, with the runtime confirmed to see the limit. Do this at deploy time. The silent OOM kill with clean GC logs is entirely preventable and entirely brutal when you haven't.

See the debugging playbook./debug.md, for how to use this panel move by move when the pager actually fires, and./concepts.md for the mechanism each instrument is measuring.


Part 17. Dictionary.

Garbage Collection, Dictionary.

Every technical term the ladder leans on, defined plainly. Alphabetized.

allocation rate, How fast a program creates new objects, usually measured in bytes per second. High allocation rates force the collector to run more often, so it is a primary tuning and design concern.

ARC (Automatic Reference Counting), Swift and Objective C's memory management scheme where the compiler inserts retain/release (count increment/decrement) calls at compile time. It is deterministic and pause free but cannot reclaim reference cycles on its own.

bump pointer allocation, Allocating by simply advancing a pointer through a contiguous free region, like dealing cards off a deck. Extremely fast, but it requires contiguous free space, which is why copying and compacting collectors enable it.

card table, A coarse grained remembered set: the heap is divided into fixed size "cards," and a write barrier marks a card dirty when a pointer inside it is updated. During minor GC the collector scans only dirty cards for old to young pointers.

Cheney's algorithm, The classic iterative algorithm for copying collection: copy the roots into to space, then walk the copied objects with a single scan pointer, copying anything they reference. It needs no explicit stack or recursion.

colored pointers, ZGC's technique of storing GC metadata (marking and relocation state) in unused bits of the 64 bit pointer itself, checked by load barriers. This lets ZGC relocate objects concurrently with sub millisecond pauses.

compaction, Moving live objects together to eliminate fragmentation, leaving free memory as one contiguous region. The price is that every pointer to a moved object must be updated.

concurrent collection, GC work that runs at the same time as the application, on other threads, rather than during a pause. Concurrent collectors still need brief stop the world moments (e.g., for root scanning), but the heavy work overlaps with the mutator.

conservative collection, A GC style that cannot always tell pointers from integers, so it treats anything that looks like a pointer as one. It never frees a live object but may retain garbage; contrast with precise collection.

copying collection (semispace), Dividing the heap into two halves, allocating in one, and collecting by copying all live objects to the other half, then swapping roles. Cost is proportional to live data, not heap size, and the result is perfectly compacted, but half the space is always idle.

dangling pointer, A pointer to memory that has already been freed. Using it is undefined behavior in manual memory management; automatic memory management exists largely to make this class of bug impossible.

dominator tree, A structure derived from the object graph where object A dominates B if every path from the roots to B goes through A. In heap analysis, freeing a dominator frees everything it dominates, which is what makes retained size computable.

double free, Freeing the same memory twice in a manually managed language, corrupting the allocator's bookkeeping. One of the classic manual memory failure modes GC eliminates.

escape analysis, A compiler analysis that determines whether an object can outlive the function that created it. If it cannot escape, the runtime can allocate it on the stack (or in registers), avoiding heap allocation and GC work entirely.

finalizer, A hook that runs before (or when) an object is collected. Finalizers are hazardous: they run at unpredictable times, can resurrect objects, and delay reclamation, so modern advice is to avoid them for resource cleanup.

floating garbage, Objects that die during a concurrent or incremental collection cycle but are retained until the next cycle because the collector had already decided they were live. It is the accepted cost of collecting while the mutator runs.

fragmentation, Free memory chopped into scattered small holes that can't satisfy a large allocation even though total free space would suffice. The chronic disease of non moving collectors like plain mark sweep.

free list, A linked list of free memory blocks that a non moving allocator searches when allocating. Slower than bump pointer allocation and prone to fragmentation, but it lets objects stay put.

G1 (Garbage First), The JVM's region based generational collector. It divides the heap into many small regions, tracks how much garbage each contains, and collects the garbage richest regions first ("mixed collections") to hit a user set pause time target.

GC roots, The starting points for reachability: stack slots, CPU registers, global variables, and other references the runtime holds directly. Anything reachable by following pointers from a root is live.

generational hypothesis, The empirical observation that most objects die young. It justifies splitting the heap into generations and collecting the young generation frequently and cheaply.

heap, The region of memory for objects whose lifetimes are not tied to any function call, allocated and freed in arbitrary order. The heap is what garbage collectors manage; contrast with the stack.

heap snapshot, A captured picture of every object in the heap, its size, and what references it, taken at a moment in time. The primary tool for diagnosing leaks in GC'd languages.

incremental collection, Slicing GC work (especially marking) into many small steps interleaved with the application on the same thread, so one long pause becomes many short ones. Requires barriers to stay correct while the mutator mutates between slices.

incremental update barrier, A write barrier style that reacts to new pointers being installed: when the mutator stores a pointer into a black object, the barrier re grays something so the target gets scanned. Contrast with snapshot at the beginning.

load barrier, A check executed when the program reads a pointer, rather than when it writes one. ZGC uses load barriers with colored pointers to fix up references to objects that have been concurrently relocated.

major GC, A collection that covers the old generation (often the whole heap). Rarer and much more expensive than a minor GC.

mark compact, A tracing collector that marks live objects, then slides them together toward one end of the heap, updating pointers. Eliminates fragmentation without wasting half the heap, at the cost of extra passes.

mark sweep, The oldest tracing collector: trace from the roots and mark every reachable object, then sweep the heap and put every unmarked object on the free list. Objects never move, so fragmentation accumulates.

minor GC, A collection of just the young generation (nursery). Because most nursery objects are dead, minor GCs are frequent, fast, and cheap.

mutator, GC jargon for the application itself, the code that allocates objects and mutates the object graph while the collector tries to clean up after it.

nursery (young generation), The heap region where new objects are born. It is collected frequently by a fast copying collector on the bet that most of its contents are already dead.

object graph, All heap objects viewed as nodes, with pointers as edges. Reachability, marking, and heap analysis are all graph traversals over this structure.

Orinoco, V8's garbage collector project/architecture: a parallel scavenger for the young generation, concurrent marking, concurrent sweeping, and other work moved off the main thread to keep JavaScript pauses short.

pacer, The mechanism (named as such in Go) that decides when to start a concurrent GC cycle and how much GC work to do per unit of allocation, so the collector finishes before the heap outgrows its target.

parallel collection, Using multiple threads to do GC work faster while the application is stopped. Distinct from concurrent (application keeps running) and incremental (work is sliced, not multiplied).

promotion (tenuring), Moving an object that has survived enough young generation collections into the old generation, where it will be examined far less often.

reachability, The definition of "live" in tracing GC: an object is reachable if some chain of pointers from a GC root leads to it. Unreachable objects are garbage by definition; reachable but useless objects are not, which is why leaks exist in GC'd languages.

reference counting, Each object carries a count of incoming references, updated on every pointer write; when the count hits zero the object is freed immediately. Simple and prompt, but it cannot free cycles and adds cost to every pointer operation.

reference cycle, Two or more objects that reference each other so their counts never reach zero even when nothing else can reach them. The structural blind spot of pure reference counting; broken by weak references or a backup cycle detector.

region based heap, Dividing the heap into many equal size regions that can be collected independently, as G1 does. Lets the collector pick which regions to collect and bound pause times by limiting how many it takes at once.

remembered set, A collector maintained record of pointers that cross a boundary the collector cares about, classically, old generation objects pointing into the young generation, so a minor GC can find those roots without scanning the whole old generation.

retained size, The total memory that would be freed if a given object became unreachable: its own size plus everything it exclusively keeps alive (its dominated subgraph). The number that matters when hunting leaks; contrast with shallow size.

safepoint, A program location where the runtime knows the exact state of every thread (which registers/slots hold pointers) so GC can safely run. Threads must reach safepoints before a stop the world phase can begin, which is why one slow thread can stall a pause.

scavenger, The copying collector that runs over the nursery, evacuating the few survivors and discarding the rest wholesale. V8's young generation collector is literally named the Scavenger.

semantic leak, A leak in a GC'd language: memory that is still reachable, a cache, a listener list, a closure, a global, but will never be used again. The collector cannot free it because reachability, not usefulness, defines garbage.

shallow size, The memory an object occupies by itself, not counting anything it references. Contrast with retained size.

snapshot at the beginning (SATB), A barrier style that preserves the object graph as it existed when marking started: when the mutator overwrites a pointer, the barrier records the old value so nothing reachable at the snapshot moment is missed. Deleted but snapshot live objects become floating garbage.

stack, The per thread memory region for function locals and call frames, freed automatically and in order when functions return. Fast and self managing; GC exists for objects whose lifetimes don't fit this discipline.

stop the world (STW), Pausing every application thread so the collector can work on a frozen heap. The classic collectors are fully STW; modern collectors shrink STW phases to brief moments like root scanning.

three snapshot technique, A leak hunting method: take a heap snapshot, perform the suspected leaking action, snapshot again, repeat the action, snapshot a third time, then examine objects allocated between snapshots 1 and 2 that still survive in snapshot 3.

TLAB (thread local allocation buffer), A chunk of the nursery handed to a single thread so it can bump pointer allocate without synchronizing with other threads. Only when a TLAB fills does the thread take a lock to get a new one.

tracing collection, The family of collectors (mark sweep, mark compact, copying) that determine liveness by traversing the object graph from the roots. One of the two root strategies, alongside reference counting.

tricolor abstraction, Modeling marking as painting objects white (not yet seen, presumed dead), gray (seen, children not yet scanned), and black (fully scanned). Marking is done when no gray objects remain; everything still white is garbage.

tricolor invariant, The correctness condition for interleaved marking: no black object may point to a white object unless some gray object still protects a path to it. If the mutator violates this unnoticed, a live object gets collected; write barriers exist to prevent that.

weak reference, A reference that does not keep its target alive: the collector ignores it when determining reachability (and refcounting doesn't count it). Used to break cycles and build caches that don't cause leaks. Swift additionally offers unowned, a weak like reference that assumes the target outlives it and traps if it doesn't.

write barrier, A small piece of code the compiler or runtime inserts on pointer stores, letting the collector observe mutations, recording old to young pointers for remembered sets, or re graying objects to protect the tricolor invariant.

ZGC, The JVM's low latency collector, built on colored pointers and load barriers, that marks, relocates, and remaps references almost entirely concurrently. It targets sub millisecond pauses regardless of heap size, trading some throughput for latency.
