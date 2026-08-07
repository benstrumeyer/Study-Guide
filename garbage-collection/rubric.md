# Garbage Collection — Rate Yourself 1-10

Read each level top to bottom. Your level is the highest one where *every* descriptor is true without looking anything up. Be honest — the ladder only works if you start on the right rung.

## Level 1 — The Memory Problem
- You know programs use memory and that "out of memory" errors exist, but you couldn't explain where objects live or why they'd ever need to be freed.
- You've heard the phrase "garbage collection" but couldn't say what counts as garbage.

## Level 2 — Reachability
- You can explain the difference between the stack and the heap and why heap objects outlive the function that created them.
- You can define garbage as "an object no longer reachable from the roots" and name at least two kinds of roots (e.g. stack variables, globals).
- You understand that GC is about *liveness*, not about whether you'll ever use the object again.

## Level 3 — Reference Counting
- You can explain how reference counting works and trace refcount increments/decrements through a short code snippet.
- You can draw a reference cycle and explain why plain refcounting never frees it.
- You know what a weak reference is for and when you'd reach for one.

## Level 4 — Tracing Classics
- You can describe mark-sweep from a cold start: what gets marked, what gets swept, and why it's a stop-the-world operation in its naive form.
- You can explain fragmentation and how mark-compact and copying (semispace) collectors solve it, including the cost each pays.
- You can say why bump-pointer allocation is faster than free-list allocation.

## Level 5 — Generational Collection
- You can state the generational hypothesis and explain why it makes a nursery + scavenger design fast.
- You can explain promotion/tenuring and what a minor vs major GC is.
- You can explain why old-to-young pointers are a problem and what remembered sets / card tables do about it.

## Level 6 — Incremental Marking and Barriers
- You can explain the tricolor abstraction (white/gray/black) and walk marking through a small object graph.
- You can state the tricolor invariant and describe the exact mutator interleaving that would hide a live object from an incremental marker.
- You can explain what a write barrier is and how it restores safety when marking is interleaved with the mutator.

## Level 7 — Concurrent Collection
- You can distinguish parallel, incremental, and concurrent GC and say which pause each one shrinks.
- You can compare snapshot-at-the-beginning vs incremental-update barriers and explain floating garbage.
- You know what safepoints are and why "concurrent" collectors still have short stop-the-world phases.

## Level 8 — Runtime Tour
- You can sketch V8's Orinoco design: parallel scavenger for the young generation, concurrent marking for the old, and roughly what moved off the main thread.
- You can contrast JVM G1 (region-based, pause-target-driven) with ZGC (colored pointers, load barriers, sub-millisecond pauses) at the design level.
- You can explain Go's non-generational tricolor concurrent collector and its pacer, and why Go chose latency over throughput.
- You can explain CPython's refcount + cycle detector combination and Swift ARC's compile-time approach, including the weak/unowned distinction.

## Level 9 — Production Practice
- You have diagnosed a real memory leak using heap snapshots and can explain retained size vs shallow size and how to read a dominator tree.
- You can read GC logs/traces for at least one runtime and tell allocation-pressure problems from leak problems from tuning problems.
- You can name the main tuning levers for a runtime you use (heap sizing, pause targets, GC selection) and predict what each trades away.

## Level 10 — Architect Judgment
- Given latency, throughput, and footprint requirements, you can choose a runtime/collector configuration and defend the tradeoff triangle you accepted.
- You can identify when code should be restructured to be GC-friendly (allocation rates, object lifetimes, off-heap or pooling) and — just as important — when that's premature.
- You can reason about a GC design you've never seen from first principles: what invariant it must maintain, where its barriers must sit, and where its pauses hide.
- You've read (or could critically read) the Jones/Hosking/Moss Handbook treatment of an algorithm and spot what a blog-post summary of it glosses over.
