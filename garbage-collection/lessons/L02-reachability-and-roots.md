# Reachability and Roots
> Garbage is not "memory you're done with" — it's memory the program can no longer name, and the GC discovers this by walking the object graph outward from a fixed set of roots.

**Tier:** 2/10 - Reachability | **Lesson handle:** `reachability-and-roots`

## Intuition

Imagine a city at night where every building's lights are controlled by one rule: a building stays lit only if you can walk to it from a police station by following lit streets. The police stations are always lit — they're powered directly, no questions asked. Every other building is lit only because some lit building has a street running to it.

Now cut one street. Maybe nothing happens — the building on the other end had three other streets feeding it. But cut the *last* street into a neighborhood, and the whole neighborhood goes dark at once: not just the building at the end of the cut street, but everything that was only reachable *through* it. Nobody visits each dark building to decide it's abandoned. Darkness is simply the absence of a path from a station.

This is exactly how a tracing garbage collector defines garbage. The police stations are **GC roots** — a small, fixed set of locations the runtime always treats as live. The streets are **references** (pointers). The lit buildings are **live objects**. And garbage is never detected directly: the collector finds everything reachable from the roots, and whatever it *didn't* find is garbage by definition. Dead objects are never visited, never inspected, never asked. They're just the darkness left over.

One more feature of the analogy matters, and it's the one that trips people up for years afterward: a building stays lit even if nobody has entered it since 2019. Reachability is about whether a path *exists*, not whether anyone will ever *use* it. A single forgotten street from city hall to an abandoned warehouse district keeps the whole district lit forever. That forgotten street is what a "memory leak" looks like in a garbage-collected language — and it's why GC languages leak memory all the time, just in a different way than C does.

## What's actually happening

Lesson 1 established the problem: heap objects have lifetimes that don't follow the call stack, and asking programmers to free them manually produces use-after-free, double-free, and leaks. The runtime's promise is: *you allocate, we free*. But to free anything safely, the runtime needs a decision procedure — a way to look at an arbitrary object and answer "can this ever be used again?"

### The ideal is undecidable, so we approximate

The property we actually want is **liveness**: will the program touch this object at any point in its future execution? That's the true criterion — an object the program will never touch again is wasted memory, full stop.

But future behavior of a program is exactly the kind of thing computation can't decide in general (it's Rice's theorem / halting-problem territory: "will this pointer ever be dereferenced again?" depends on all future control flow, including branches on input the program hasn't read yet). No runtime can compute true liveness.

So every garbage collector substitutes a *computable, conservative approximation*: **reachability**.

> An object is **reachable** if there exists a path of references to it starting from a GC root. An object is **garbage** if and only if it is unreachable.

The key logical relationship:

- **Unreachable ⟹ dead.** If no chain of pointers leads to an object, the program physically cannot get its address back. (In a memory-safe language you can't conjure a pointer from an integer, so an address you can't reach is an address you can never present to the hardware again.) Reclaiming unreachable objects is therefore always safe. This direction is airtight.
- **Reachable ⟹ live? No.** Plenty of reachable objects will never be touched again — a cache entry nobody will ever look up, a listener registered on an object whose UI was torn down. The collector must keep them anyway, because it can't prove they won't be used.

So reachability over-approximates liveness. It errs exclusively on the side of keeping too much, never on the side of freeing too early. That asymmetry is the whole safety contract of GC: **no false frees, but possible false keeps**. The false frees were the catastrophic bugs of manual memory management (use-after-free → corruption, exploits); the false keeps are merely bloat — and when the false keeps grow without bound, we call that a leak. Same word as in C, completely different mechanism: a C leak is memory with *no* pointer to it that was never freed; a GC-language leak is memory with a *surviving unwanted* pointer to it that therefore *can't* be freed.

> **Common misconception:** "The garbage collector frees objects when I'm done with them." It does not, and cannot — "done with" lives in your head, not in the heap. The collector frees objects when nothing can *reference* them anymore. If any reachable structure still holds a pointer to an object — a global cache, a static list, an event-listener registry, a closed-over variable — that object is immortal until the pointer goes away, no matter how finished with it you are. Every real-world leak you'll debug in lesson 9 is a gap between "done with" and "unreachable."

### The object graph

Formalize the city: the heap is a **directed graph**. Each object is a node. Each reference field inside an object is a directed edge to the object it points at. An array of references contributes one edge per non-null slot. A closure contributes edges to every variable it captured. This graph is not a tree — it has sharing (two objects pointing at the same third object), it has cycles (a doubly-linked list, a parent↔child pair, an object whose field points back at itself through three hops).

Reachability is then plain graph theory: the live set is the set of nodes reachable from the root set, i.e., the union of everything you can hit with a graph traversal (depth-first or breadth-first — correctness doesn't care) starting from the roots. Compute the **transitive closure** of the root set under the points-to relation; that's the live set. Complement it against the set of all allocated objects; that's the garbage.

Two properties of this definition are worth staring at:

1. **Reachability is a property of the whole graph, not of an object.** You can't look at an object in isolation and know if it's garbage. The same object is live or dead depending on edges that may be arbitrarily far away. This is precisely why reference counting (lesson 3) — which *does* try to make the decision locally, per-object — has a blind spot, and why tracing collectors must walk the graph globally.
2. **Cycles are handled for free.** A cluster of objects that all point at each other but that nothing on the outside points at is simply an unreachable island. The traversal never enters it, so it's garbage. No special cycle-detection machinery needed. Hold that thought for lesson 3, where reference counting will need exactly such machinery.

```mermaid
graph TD
    subgraph ROOTS["GC Roots"]
        R1["stack: local var 'req'"]
        R2["global: AppConfig"]
        R3["static: Logger.instance"]
    end
    subgraph LIVE["Live (reachable)"]
        A["Request"]
        B["Headers"]
        C["Session"]
        D["User"]
        E["Config map"]
        F["Logger"]
    end
    subgraph DEAD["Garbage (unreachable island)"]
        G["old Response"]
        H["BodyBuffer"]
        I["cycle node X"]
        J["cycle node Y"]
    end
    R1 --> A
    A --> B
    A --> C
    C --> D
    R2 --> E
    R3 --> F
    D --> F
    G --> H
    I --> J
    J --> I
    H --> I
```

**The traversal from the three roots lights up the left island; the right island — including its internal cycle — is garbage purely because no root-originating path enters it.**

Notice in the diagram that `Logger` is reachable two ways (via the static root and via `User`). Sharing is fine; the traversal just doesn't revisit nodes it has seen. And notice that `X ⇄ Y` cycle: internally well-connected, globally orphaned, dead.

### What the roots actually are

Everything hinges on the root set, so what's in it? Roots are the locations the running program can use *directly* — without dereferencing any heap pointer first — to get its hands on an object address. Concretely, across mainstream runtimes the root set is drawn from:

- **The stacks of every thread**: local variables and temporaries in every activation frame, plus values currently sitting in CPU **registers** (a hot local may live only in a register — the collector must see it there or it will free a live object). One stack per thread, every frame of each.
- **Globals and statics**: global variables, static fields of loaded classes/modules, module-level bindings. In the JVM this includes static fields of every loaded class; in V8-embedding terms it includes the global object graph's anchor points; in Go, package-level variables.
- **Runtime-internal references**: interned strings and other VM-held tables, references held by the runtime on behalf of native code — JNI global references in the JVM, `v8::Global`/persistent handles in V8 embedders like Node.js addons — and objects the runtime is temporarily obligated to keep (e.g., objects mid-synchronization, pending finalizer queues).

What all of these share: they are *not heap objects*. They're the program's fingers — the fixed, enumerable set of places where computation touches the heap from outside it. Everything else in the live set is reachable *through* them.

Two engineering wrinkles about roots that matter later in the ladder:

**Precise vs. conservative stack scanning.** To enumerate stack roots, the collector must know which stack slots and registers hold pointers versus which hold integers that merely *look* like addresses. A **precise (exact)** collector knows, because the compiler emits stack maps describing pointer locations at designated points; the JVM, V8, and Go all do precise scanning. A **conservative** collector doesn't know, so it treats anything that could be a pointer as if it were one — safe (it only over-retains), but it can pin garbage alive because some integer happened to equal a heap address, and it can never move an object that an ambiguous "pointer" refers to. The classic Boehm–Demers–Weiser collector for C/C++ works this way, of necessity: C gives the collector no type information. File this away — precision is what buys runtimes the right to *move* objects, which lessons 4 and 5 depend on.

**Safepoints.** The stack's contents change every instruction, so "enumerate the stack" only makes sense if the mutator (the running program — GC literature's name for your code, the thing that *mutates* the graph while the collector tries to read it) is paused at a point where the runtime has an accurate map. Runtimes pause threads at **safepoints** — designated program points with known stack layouts — before scanning roots. That's a big part of why even "concurrent" collectors (lesson 7) still have brief stop-the-world moments: root scanning wants a frozen, well-described stack.

### Liveness is what you can still name

Here's the framing that makes the semantics stick: **an object is live exactly as long as the program can still *name* it** — through any chain of names. A local variable is a name. `config.cache.entries[3].user` is a name, four edges long. If every naming path from every root to an object is severed, the object is anonymous, and anonymous memory is by definition unusable: in a memory-safe language, there is no operation that recovers a reference you no longer hold.

This reframing dissolves several confusions at once:

- Setting `x = null` doesn't "delete" the object `x` pointed to. It severs *one* naming path. The object dies only if that was the last one.
- A variable that's syntactically in scope may or may not keep its object alive. Scope is a *source-language* notion; roots are a *runtime* notion. Modern compilers and JITs may drop a reference from the stack map the moment it's provably never read again — so an object can be collected while its variable is technically still in scope. (This has real observable consequences: it's why Java has `Reference.reachabilityFence` and why finalizer-timing bugs happen. The reverse also occurs: closures or debuggers can pin things longer than scope suggests.) Don't reason "it's in scope, so it's alive" — reason "is there a path?"
- Deleting the *middle* of a chain kills everything downstream that had no other path. Drop the head of a million-node linked list and one severed edge makes a million objects unreachable simultaneously. Death is bulk and instantaneous in the graph, even if the *reclamation* happens later, whenever the collector next runs. (Unreachability is when an object *dies*; collection is when the body is *removed*. Tracing GCs never promise promptness, only eventual safety.)

```mermaid
flowchart TD
    Q1["Is the object directly referenced\nfrom a root? (stack slot, register,\nglobal, static, runtime handle)"] -->|yes| LIVE["LIVE — retained this cycle"]
    Q1 -->|no| Q2["Does ANY already-live object\nhold a reference to it?"]
    Q2 -->|yes| LIVE
    Q2 -->|no| Q3["Do other unreachable objects\npoint to it? (even a cycle)"]
    Q3 -->|yes| DEAD["GARBAGE — pointers from the dead\ndon't confer life"]
    Q3 -->|no| DEAD
    LIVE --> NOTE1["…even if the program\nnever uses it again"]
    DEAD --> NOTE2["…reclaimed whenever the\ncollector next runs"]
```

**The only question that matters is whether a root-anchored path exists; references from other dead objects count for nothing.**

### The root of all leaks (literally)

Since garbage = unreachable, every leak in a GC'd language has the same anatomy: **an unintended path from a root**. The classic offenders, which you'll hunt with heap snapshots in lesson 9, are all just long-lived edges:

- A **global or static cache/map** that only ever grows — every value it holds is rooted through the static field, forever.
- An **event-listener or observer registry**: the emitter (long-lived) holds references to listeners (meant to be short-lived); each listener closure captures its whole surrounding context. The path `root → emitter → listeners[i] → closure → captured page/component/request` keeps entire subgraphs alive after the thing they served is gone.
- A **closure capturing more than intended** — one small callback pinning a large parsed document because it referenced one field of it.
- **Collections you add to but never remove from** — an "active sessions" list nobody prunes.

The fix, always, is to cut the edge: remove the listener, evict the cache entry, null the field, or make the edge non-rooting with a **weak reference** — a reference the collector deliberately ignores during the reachability traversal. Weak refs let you point at an object without voting for its survival (caches, canonical maps); if only weak paths remain, the object is collected and the weak refs are cleared. They get proper treatment in lesson 3, but they're *defined* by this lesson's traversal: strong edges are followed, weak edges are not.

### Where this rung sits in the ladder

Reachability-via-roots is the semantic contract; everything above this rung is implementation strategy for *computing or approximating* it cheaply:

| Later rung | Its relationship to reachability |
|---|---|
| Reference counting (L3) | Local approximation of reachability; exact except for cycles, which are unreachable islands it can't see |
| Mark-sweep / compact / copying (L4) | Direct implementations: traverse from roots, then dispose of the complement three different ways |
| Generational (L5) | Same traversal, scoped to the young region — with remembered sets standing in as *extra roots* for old→young edges |
| Tricolor + barriers (L6–7) | The same traversal made interruptible/concurrent without ever freeing a reachable object |

One definition, seven lessons of engineering to evaluate it fast.

## The workflow (copy this)

When you need to answer "why is this object still in memory?" or "is it safe for this to be collected?" — in a code review, a leak hunt, or an interview — run this procedure:

1. **Fix the moment.** Reachability is evaluated at an instant. Pick the program point you're asking about ("after the handler returns", "after `close()` is called").
2. **Enumerate the roots that could plausibly reach it.** Don't boil the ocean — shortlist: (a) locals/params on any live stack frame in any thread, (b) globals, statics, and module-level singletons, (c) runtime/native handles (JNI globals, Node addon persistents, interned data). Ask: which of these *categories* could hold a path to my object?
3. **Trace paths, root → object, edge by edge.** For each candidate root, follow fields/elements/captures toward the object. Write paths down explicitly: `static Registry.listeners → ArrayList → OnCloseHandler (closure) → capturedEditorBuffer`. If you can write one complete path, the object is live. Period.
4. **Classify each path found: intended or accidental?** Intended → object is *supposed* to be alive; not a leak, move on. Accidental → you've found the leak, and the path *is* the diagnosis.
5. **Cut or weaken.** For accidental paths, choose per edge: remove it (deregister, evict, pop, null the field) or demote it to weak (cache/registry cases where you want the pointer without the vote).
6. **Re-verify by re-tracing.** After the fix, attempt step 3 again. If you can no longer construct any root-anchored path, the object is garbage at that program point — the collector *will* reclaim it (on its own schedule). If you can still write a path, you're not done, however "deleted" the object feels.

This is exactly the manual version of what a heap-snapshot tool's "retainers" / "path to GC root" view automates (lesson 9). Learning to run it by hand is what makes those tools legible.

## Produce the artifact

**Build a reachability tracer that finds garbage without ever looking at garbage.** ~60–100 lines in any language; JavaScript/Python sketch below. You'll model a heap, implement the traversal, and produce a before/after liveness report demonstrating the three phenomena that matter: shared survival, downstream bulk death, and dead cycles.

1. **Model the heap.** Objects are nodes with an id and a list of outgoing references: `{id: "user1", refs: ["profile1", "logger"]}`. Store all objects in one map (`allObjects`) — this represents "everything ever allocated." Keep a separate array `roots` of ids (pretend these are two stack slots and one static field).
2. **Build a graph of at least 12 objects** containing, deliberately: (a) one object reachable via **two different paths** from different roots, (b) a **chain** of 4+ objects hanging off a single root reference, (c) a **cycle** of 2–3 objects reachable from a root, and (d) a second cycle reachable from nothing.
3. **Implement `reachable(roots, allObjects)`** as an explicit worklist traversal — no recursion, because real collectors don't recurse into million-node heaps:
   - `worklist = [...roots]`, `live = new Set()`
   - pop an id; if already in `live`, skip (this is what makes cycles terminate!); else add it and push all its refs
   - return `live` when the worklist empties
4. **Implement `garbage = allObjects − live`** and print a report: each object's id, LIVE/GARBAGE, and for live objects one root-anchored path (track a `parent` pointer during traversal to reconstruct it — congratulations, you've built a primitive retaining-path view).
5. **Run three experiments**, printing the report after each:
   - **Baseline:** confirm the rootless cycle is garbage on the first run even though its members point at each other.
   - **Bulk death:** remove the single root edge to the head of the chain. Confirm the entire chain flips to GARBAGE in one edit — one severed edge, N deaths.
   - **Shared survival:** remove one of the two paths to the doubly-reachable object. Confirm it stays LIVE; remove the second, confirm it dies.
6. **Acceptance criteria:** the traversal terminates on cyclic graphs; garbage is computed only by set-complement (your code never "inspects" a dead object to decide it's dead); the printed retaining paths all start at a root; the three experiments show the expected flips.

Keep this program. In lesson 4 you'll extend the same traversal into mark-sweep by adding mark bits and a sweep phase; in lesson 6 the same worklist becomes the gray set of tricolor marking. You are literally building your collector one rung at a time.

## Pitfalls

- **Reasoning "it's dead because I'm done with it."** The collector doesn't model your intent. Until every strong path from a root is gone, the object is live. This single confusion underlies nearly every "why is my GC'd app leaking" ticket.
- **Reasoning "it's alive because it's in scope" (or dead because it isn't).** Scope is source-level; roots are runtime-level. JITs can drop references before scope ends; closures and captured frames can extend them long after. Trace paths, not braces.
- **Forgetting that edges from dead objects don't count.** Newcomers see a garbage object pointed at by five other objects and assume it's retained. If the five pointers are themselves unreachable, they're votes from the dead. Only root-anchored paths confer life.
- **Assuming cycles need special handling in tracing GC.** They don't — an unreachable cycle is just an island the traversal never enters. Cycles are a *reference counting* problem (lesson 3). Mixing up which strategy has the cycle blind spot is a classic interview stumble.
- **Conflating unreachability with reclamation.** An object becomes garbage the instant its last path is cut; memory comes back whenever the collector next runs and gets to it. Watching process RSS to confirm "the object was freed" right after nulling a field will mislead you.
- **Forgetting root categories when leak-hunting.** People check globals and forget: other threads' stacks, static fields of classes they didn't write, native/JNI handles, and runtime-held tables. A leak retained via a native addon's persistent handle is invisible if you only think about your own code's variables.
- **Treating weak references as a leak cure-all.** Weak refs fix a specific shape (you want the pointer without the retention vote — caches, registries). Slapping weakness on genuinely needed references trades a leak for objects vanishing under you.

## Terms used

- **Liveness (true liveness)** — whether the program will actually use an object in the future; undecidable in general.
- **Reachability** — existence of a path of strong references from some GC root to the object; the computable over-approximation of liveness that defines garbage.
- **GC root** — a location outside the heap the runtime always treats as live: thread stacks and registers, globals/statics, runtime and native handles.
- **Root set** — the complete collection of GC roots at a given moment; the starting frontier of the traversal.
- **Object graph** — the directed graph whose nodes are heap objects and whose edges are references between them.
- **Transitive closure** — everything reachable from a starting set by following edges any number of hops; the live set is the transitive closure of the roots.
- **Mutator** — GC-literature name for the running program itself, which mutates the object graph while the collector works.
- **Safepoint** — a program point where threads can be paused with exactly-known stack layouts, enabling accurate root enumeration.
- **Precise (exact) collection** — the runtime knows exactly which slots/registers are pointers (via compiler-emitted stack maps).
- **Conservative collection** — the collector treats anything pointer-shaped as a pointer; safe but over-retains and can't move ambiguously-referenced objects (e.g., Boehm GC for C/C++).
- **Strong reference** — a normal reference; followed by the traversal, confers liveness.
- **Weak reference** — a reference the traversal deliberately does not follow; points without retaining (detailed in lesson 3).
- **Retaining path** — a concrete root-to-object chain of references; what heap-snapshot tools show you and what step 3 of the workflow constructs by hand.
- **Worklist** — the explicit to-visit set driving a non-recursive graph traversal; ancestor of the tricolor gray set.

## Going deeper

- **Jones, Hosking & Moss, *The Garbage Collection Handbook: The Art of Automatic Memory Management*** — Chapter 1 gives the liveness-vs-reachability framing and the mutator/collector vocabulary; the roots discussion and the treatment of conservative vs. precise collection run throughout. This is the field's canonical reference and the spine of this whole guide.
- **Wilson, "Uniprocessor Garbage Collection Techniques" (1992 survey, IWMM)** — the classic freely-available survey; its opening sections on the reachability abstraction and root sets are still one of the clearest treatments ever written.
- **V8 blog, "Trash talk: the Orinoco garbage collector"** — see the opening sections where V8 defines its live set via reachability from roots before diving into the collector machinery; good for connecting this lesson's abstraction to a production engine you'll revisit in lesson 8.
- **Boehm–Demers–Weiser collector documentation** (Hans Boehm's pages) — the primary source on conservative collection and what happens when a collector *can't* precisely identify roots and pointers.
- **Chrome DevTools documentation on memory / heap snapshots** — the "Retainers" pane is this lesson's workflow productized; skimming it now plants the seed for lesson 9.

## Check yourself

1. True liveness is the property we actually want. Why do collectors settle for reachability instead, and in which direction does the approximation err?
2. Name at least four distinct categories of GC roots, and state the property that qualifies something as a root at all.
3. A cluster of ten objects all hold references to each other, and nothing else references any of them. Live or garbage under tracing collection — and why does the traversal handle this with no special logic?
4. Your app "deletes" a document by calling `doc.close()` and dropping its variable, yet heap usage never falls. Using this lesson's vocabulary, what are the two or three most likely explanations, and what's the general fix shape?
5. Why can a precise collector move objects around the heap while a conservative one generally cannot?

<details><summary>Answers</summary>

1. True liveness ("will this object be used again?") depends on the program's future behavior and is undecidable in general. Reachability is a computable stand-in that errs only toward *keeping too much*: every unreachable object is provably unusable (no path = no way to recover the address), so freeing it is always safe, while some reachable objects will never actually be used and are retained anyway. No false frees; possible false keeps — the false keeps are what we call leaks in GC'd languages.
2. Categories: (a) local variables and temporaries on every thread's stack, including values in CPU registers; (b) global variables; (c) static fields of loaded classes/modules; (d) runtime-internal and native handles — JNI global references, V8 persistent/`Global` handles, interned string tables, and similar VM-held references. The qualifying property: a root is a location *outside the heap* through which the program can touch an object directly, without first dereferencing any heap pointer.
3. Garbage. Reachability requires a path *from a root*; references among the ten objects are edges inside an island no root-anchored path enters. The traversal starts at roots and simply never visits the cluster — dead objects are identified by omission, so no cycle-specific logic is needed. (Cycles are only a problem for reference counting, which decides liveness locally per-object.)
4. Something still holds a strong root-anchored path to the document: typical suspects are a global/static cache or registry entry, an event-listener whose closure captured the document (path: root → emitter → listener → captured doc), or a collection it was added to and never removed from. Also possible: it *is* unreachable and the collector just hasn't run yet — unreachability isn't reclamation. Fix shape: find the retaining path (heap snapshot / manual trace), then cut the accidental edge (deregister, evict, remove) or demote it to a weak reference.
5. Moving an object requires updating *every* reference to it to the new address. A precise collector knows exactly which slots and registers are pointers (via stack maps), so it can rewrite them all safely. A conservative collector only knows which values *look like* pointers; if it "updated" an integer that coincidentally resembled an address, it would corrupt program data — so ambiguously-referenced objects must stay pinned where they are.

</details>

## TL;DR

- True liveness ("will it be used?") is undecidable; every GC substitutes **reachability**: garbage = not reachable from the roots.
- The approximation is one-sided: unreachable ⟹ safely freeable, always; reachable ⟹ kept, even if never used again. No false frees, possible false keeps.
- **Roots** are the non-heap places the program touches objects from: thread stacks + registers, globals, statics, and runtime/native handles (JNI globals, V8 persistents, interned tables).
- The heap is a directed **object graph**; the live set is the transitive closure of the roots; garbage is found by *complement*, never by inspecting dead objects.
- Reachability is a **global graph property** — you can't judge one object in isolation. Cycles need no special handling in tracing GC: an unreachable cycle is just an unvisited island.
- Liveness = what you can still **name**. `x = null` cuts one path, not the object; scope ≠ rootedness; one severed edge can kill a million downstream objects at once.
- Unreachability is when an object dies; **reclamation** happens later, whenever the collector runs.
- Every GC-language **leak** is an unintended root-anchored path — caches, listener registries, over-capturing closures. Diagnosis = the retaining path; fix = cut the edge or make it **weak**.
- **Precise** collectors know which words are pointers (can move objects); **conservative** ones guess (safe, but over-retain and can't move).
- Everything above this rung — refcounting, mark-sweep, generational, tricolor — is just engineering to compute this one definition faster.
