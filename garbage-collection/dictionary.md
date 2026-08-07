# Garbage Collection — Dictionary

Every technical term the ladder leans on, defined plainly. Alphabetized.

**allocation rate** — How fast a program creates new objects, usually measured in bytes per second. High allocation rates force the collector to run more often, so it is a primary tuning and design concern.

**ARC (Automatic Reference Counting)** — Swift and Objective-C's memory management scheme where the compiler inserts retain/release (count increment/decrement) calls at compile time. It is deterministic and pause-free but cannot reclaim reference cycles on its own.

**bump-pointer allocation** — Allocating by simply advancing a pointer through a contiguous free region, like dealing cards off a deck. Extremely fast, but it requires contiguous free space, which is why copying and compacting collectors enable it.

**card table** — A coarse-grained remembered set: the heap is divided into fixed-size "cards," and a write barrier marks a card dirty when a pointer inside it is updated. During minor GC the collector scans only dirty cards for old-to-young pointers.

**Cheney's algorithm** — The classic iterative algorithm for copying collection: copy the roots into to-space, then walk the copied objects with a single scan pointer, copying anything they reference. It needs no explicit stack or recursion.

**colored pointers** — ZGC's technique of storing GC metadata (marking and relocation state) in unused bits of the 64-bit pointer itself, checked by load barriers. This lets ZGC relocate objects concurrently with sub-millisecond pauses.

**compaction** — Moving live objects together to eliminate fragmentation, leaving free memory as one contiguous region. The price is that every pointer to a moved object must be updated.

**concurrent collection** — GC work that runs at the same time as the application, on other threads, rather than during a pause. Concurrent collectors still need brief stop-the-world moments (e.g., for root scanning), but the heavy work overlaps with the mutator.

**conservative collection** — A GC style that cannot always tell pointers from integers, so it treats anything that looks like a pointer as one. It never frees a live object but may retain garbage; contrast with precise collection.

**copying collection (semispace)** — Dividing the heap into two halves, allocating in one, and collecting by copying all live objects to the other half, then swapping roles. Cost is proportional to live data, not heap size, and the result is perfectly compacted — but half the space is always idle.

**dangling pointer** — A pointer to memory that has already been freed. Using it is undefined behavior in manual memory management; automatic memory management exists largely to make this class of bug impossible.

**dominator tree** — A structure derived from the object graph where object A dominates B if every path from the roots to B goes through A. In heap analysis, freeing a dominator frees everything it dominates, which is what makes retained size computable.

**double free** — Freeing the same memory twice in a manually managed language, corrupting the allocator's bookkeeping. One of the classic manual-memory failure modes GC eliminates.

**escape analysis** — A compiler analysis that determines whether an object can outlive the function that created it. If it cannot escape, the runtime can allocate it on the stack (or in registers), avoiding heap allocation and GC work entirely.

**finalizer** — A hook that runs before (or when) an object is collected. Finalizers are hazardous: they run at unpredictable times, can resurrect objects, and delay reclamation, so modern advice is to avoid them for resource cleanup.

**floating garbage** — Objects that die during a concurrent or incremental collection cycle but are retained until the next cycle because the collector had already decided they were live. It is the accepted cost of collecting while the mutator runs.

**fragmentation** — Free memory chopped into scattered small holes that can't satisfy a large allocation even though total free space would suffice. The chronic disease of non-moving collectors like plain mark-sweep.

**free list** — A linked list of free memory blocks that a non-moving allocator searches when allocating. Slower than bump-pointer allocation and prone to fragmentation, but it lets objects stay put.

**G1 (Garbage-First)** — The JVM's region-based generational collector. It divides the heap into many small regions, tracks how much garbage each contains, and collects the garbage-richest regions first ("mixed collections") to hit a user-set pause-time target.

**GC roots** — The starting points for reachability: stack slots, CPU registers, global variables, and other references the runtime holds directly. Anything reachable by following pointers from a root is live.

**generational hypothesis** — The empirical observation that most objects die young. It justifies splitting the heap into generations and collecting the young generation frequently and cheaply.

**heap** — The region of memory for objects whose lifetimes are not tied to any function call, allocated and freed in arbitrary order. The heap is what garbage collectors manage; contrast with the stack.

**heap snapshot** — A captured picture of every object in the heap, its size, and what references it, taken at a moment in time. The primary tool for diagnosing leaks in GC'd languages.

**incremental collection** — Slicing GC work (especially marking) into many small steps interleaved with the application on the same thread, so one long pause becomes many short ones. Requires barriers to stay correct while the mutator mutates between slices.

**incremental-update barrier** — A write-barrier style that reacts to new pointers being installed: when the mutator stores a pointer into a black object, the barrier re-grays something so the target gets scanned. Contrast with snapshot-at-the-beginning.

**load barrier** — A check executed when the program reads a pointer, rather than when it writes one. ZGC uses load barriers with colored pointers to fix up references to objects that have been concurrently relocated.

**major GC** — A collection that covers the old generation (often the whole heap). Rarer and much more expensive than a minor GC.

**mark-compact** — A tracing collector that marks live objects, then slides them together toward one end of the heap, updating pointers. Eliminates fragmentation without wasting half the heap, at the cost of extra passes.

**mark-sweep** — The oldest tracing collector: trace from the roots and mark every reachable object, then sweep the heap and put every unmarked object on the free list. Objects never move, so fragmentation accumulates.

**minor GC** — A collection of just the young generation (nursery). Because most nursery objects are dead, minor GCs are frequent, fast, and cheap.

**mutator** — GC jargon for the application itself — the code that allocates objects and mutates the object graph while the collector tries to clean up after it.

**nursery (young generation)** — The heap region where new objects are born. It is collected frequently by a fast copying collector on the bet that most of its contents are already dead.

**object graph** — All heap objects viewed as nodes, with pointers as edges. Reachability, marking, and heap analysis are all graph traversals over this structure.

**Orinoco** — V8's garbage collector project/architecture: a parallel scavenger for the young generation, concurrent marking, concurrent sweeping, and other work moved off the main thread to keep JavaScript pauses short.

**pacer** — The mechanism (named as such in Go) that decides when to start a concurrent GC cycle and how much GC work to do per unit of allocation, so the collector finishes before the heap outgrows its target.

**parallel collection** — Using multiple threads to do GC work faster while the application is stopped. Distinct from concurrent (application keeps running) and incremental (work is sliced, not multiplied).

**promotion (tenuring)** — Moving an object that has survived enough young-generation collections into the old generation, where it will be examined far less often.

**reachability** — The definition of "live" in tracing GC: an object is reachable if some chain of pointers from a GC root leads to it. Unreachable objects are garbage by definition; reachable-but-useless objects are not, which is why leaks exist in GC'd languages.

**reference counting** — Each object carries a count of incoming references, updated on every pointer write; when the count hits zero the object is freed immediately. Simple and prompt, but it cannot free cycles and adds cost to every pointer operation.

**reference cycle** — Two or more objects that reference each other so their counts never reach zero even when nothing else can reach them. The structural blind spot of pure reference counting; broken by weak references or a backup cycle detector.

**region-based heap** — Dividing the heap into many equal-size regions that can be collected independently, as G1 does. Lets the collector pick which regions to collect and bound pause times by limiting how many it takes at once.

**remembered set** — A collector-maintained record of pointers that cross a boundary the collector cares about — classically, old-generation objects pointing into the young generation — so a minor GC can find those roots without scanning the whole old generation.

**retained size** — The total memory that would be freed if a given object became unreachable: its own size plus everything it exclusively keeps alive (its dominated subgraph). The number that matters when hunting leaks; contrast with shallow size.

**safepoint** — A program location where the runtime knows the exact state of every thread (which registers/slots hold pointers) so GC can safely run. Threads must reach safepoints before a stop-the-world phase can begin, which is why one slow thread can stall a pause.

**scavenger** — The copying collector that runs over the nursery, evacuating the few survivors and discarding the rest wholesale. V8's young-generation collector is literally named the Scavenger.

**semantic leak** — A leak in a GC'd language: memory that is still reachable — a cache, a listener list, a closure, a global — but will never be used again. The collector cannot free it because reachability, not usefulness, defines garbage.

**shallow size** — The memory an object occupies by itself, not counting anything it references. Contrast with retained size.

**snapshot-at-the-beginning (SATB)** — A barrier style that preserves the object graph as it existed when marking started: when the mutator overwrites a pointer, the barrier records the old value so nothing reachable at the snapshot moment is missed. Deleted-but-snapshot-live objects become floating garbage.

**stack** — The per-thread memory region for function locals and call frames, freed automatically and in order when functions return. Fast and self-managing; GC exists for objects whose lifetimes don't fit this discipline.

**stop-the-world (STW)** — Pausing every application thread so the collector can work on a frozen heap. The classic collectors are fully STW; modern collectors shrink STW phases to brief moments like root scanning.

**three-snapshot technique** — A leak-hunting method: take a heap snapshot, perform the suspected leaking action, snapshot again, repeat the action, snapshot a third time, then examine objects allocated between snapshots 1 and 2 that still survive in snapshot 3.

**TLAB (thread-local allocation buffer)** — A chunk of the nursery handed to a single thread so it can bump-pointer allocate without synchronizing with other threads. Only when a TLAB fills does the thread take a lock to get a new one.

**tracing collection** — The family of collectors (mark-sweep, mark-compact, copying) that determine liveness by traversing the object graph from the roots. One of the two root strategies, alongside reference counting.

**tricolor abstraction** — Modeling marking as painting objects white (not yet seen, presumed dead), gray (seen, children not yet scanned), and black (fully scanned). Marking is done when no gray objects remain; everything still white is garbage.

**tricolor invariant** — The correctness condition for interleaved marking: no black object may point to a white object unless some gray object still protects a path to it. If the mutator violates this unnoticed, a live object gets collected; write barriers exist to prevent that.

**weak reference** — A reference that does not keep its target alive: the collector ignores it when determining reachability (and refcounting doesn't count it). Used to break cycles and build caches that don't cause leaks. Swift additionally offers `unowned`, a weak-like reference that assumes the target outlives it and traps if it doesn't.

**write barrier** — A small piece of code the compiler or runtime inserts on pointer stores, letting the collector observe mutations — recording old-to-young pointers for remembered sets, or re-graying objects to protect the tricolor invariant.

**ZGC** — The JVM's low-latency collector, built on colored pointers and load barriers, that marks, relocates, and remaps references almost entirely concurrently. It targets sub-millisecond pauses regardless of heap size, trading some throughput for latency.
