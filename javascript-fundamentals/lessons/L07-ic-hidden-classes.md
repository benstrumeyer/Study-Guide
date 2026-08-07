# Engine model: inline caches & hidden classes

> V8 secretly classifies every object you create, and whether your code is blindingly fast or silently slow comes down to whether that classification is stable.

## Intuition

Imagine a librarian who hands out books. On day one she sees only one type of request — "the book on shelf 4, position 2" — so she memorizes that exact route and gets there instantly. That's the **monomorphic** case.

Then patrons start asking for books from 3 different shelving systems. She adapts — she keeps a small cheat-sheet for each system and is still fast. That's **polymorphic**.

Then 20 different systems start coming in. She gives up keeping a cheat-sheet and has to stop and look up the layout every single time. That's **megamorphic**, and it costs real time.

The librarian is V8's **inline cache (IC)**. The shelving system is the object's **hidden class** (also called a *shape* or *map*).

## What's actually happening

### Hidden classes (shapes / maps)

When you write `{ x: 1, y: 2 }`, V8 doesn't store those properties in a hash table. Instead it assigns the object a **hidden class** — an internal descriptor that says "`x` is at byte-offset 8, `y` is at byte-offset 16." Reads become direct memory loads, not hash lookups.

Two objects are the same hidden class if and only if they have the same properties **added in the same order**. `{ x: 1, y: 2 }` and `{ x: 9, y: 0 }` share a hidden class; `{ x: 1, y: 2 }` and `{ y: 2, x: 1 }` do not.

Adding a property after construction creates a **shape transition**: V8 creates a new hidden class `C1` and transitions the object from `C0 → C1`. Any compiled code that assumed `C0` is now wrong.

### The inline cache (IC)

Every property-access site (`obj.x`) in your code has an IC attached. The IC records the hidden class(es) it has seen and the matching byte offset. The first access "misses" (slow path); afterward V8 patches in a fast lookup:

- **Monomorphic** — 1 shape seen. A direct memory-offset load. TurboFan can compile this to a single machine instruction.
- **Polymorphic** — 2–4 shapes. V8 keeps a small dispatch table. Still compiled, but adds a branch per shape.
- **Megamorphic** — 5+ shapes. The IC is evicted. Every access falls back to the generic runtime hash-table lookup. TurboFan *bails out* (deoptimizes) any compiled function that hits this site.

### Ignition and TurboFan

V8 has two execution tiers:

- **Ignition** — the bytecode interpreter. All code starts here.
- **TurboFan** — the optimizing JIT. For hot loops, V8 compiles to machine code using the IC feedback it has gathered: "this call site has always seen shape `C0`, so assume that and skip the check."

When an assumption breaks (new shape shows up), TurboFan triggers a **deoptimization**: the frame is thrown back to Ignition and the IC is reset. Enough deopts and performance craters.

## Walkthrough

The PoC runs three microbenchmarks — each doing 500,000 property reads — and charts the results live in your browser.

**Monomorphic:** 1,000 objects are all created as `{ x: i }`. Every read at the hot call site sees the same hidden class → IC hits every time. TurboFan compiles a direct offset load.

**Polymorphic:** Objects cycle through 4 shapes (`{x}`, `{x,a}`, `{x,a,b}`, `{x,a,b,c}`). The IC keeps a dispatch table for all 4. Slower than mono, but still compiled.

**Megamorphic:** Objects have 20 distinct shapes (each gets a unique extra key `z0`…`z19`). The IC is overwhelmed and evicted. Every read pays a runtime hash lookup. TurboFan bails out.

The **bar chart** makes the cost differential visible at a glance — monomorphic is typically 2–5× faster than megamorphic on V8.

The **shape-mutation demo** below the chart shows a subtler trap: building `{ x }` and then adding `y` after construction. Even though the final shape is the same as `{ x, y }`, V8 generates a shape transition for every object, leading to a different hidden class and polluting the IC at every call site that reads these objects. The "stable shape" version (both props at construction) wins cleanly.

**The three concept cards** summarize when each IC mode occurs and the practical fix:
- Monomorphic → build all properties upfront, keep object shapes consistent.
- Polymorphic → acceptable for union-typed data (e.g. API responses with optional fields), but keep to <4 shapes per call site.
- Megamorphic → avoid mixing 5+ shapes at one hot read site; prefer homogeneous arrays over heterogeneous ones in tight loops.

## Tools

- **React (useState / useCallback)** — drives the benchmark UI; each `runMono/Poly/Mega` call is a plain synchronous function that captures a wall-clock duration via `performance.now()`.
- **`performance.now()`** — sub-millisecond wall-clock timer. The right tool for microbenchmarks in both browser and Node; avoids the 1ms floor of `Date.now()`.
- **Chrome DevTools → Performance panel** — record while clicking "Run benchmarks" and look at the flame chart; megamorphic code shows up as wider "IC Miss" slices and more time in runtime stubs.
- **`%HaveSameMap(a, b)` (V8 natives syntax)** — run Node with `--allow-natives-syntax` and call this to assert two objects share a hidden class in unit tests or micro-experiments.
- **`%OptimizeFunctionOnNextCall(fn)` / `%GetOptimizationStatus(fn)`** — V8 natives to force TurboFan and inspect whether a function is optimized, deoptimized, or never optimized; indispensable for writing IC experiments.
- **`node --trace-ic`** — prints every IC state change to stdout; use it to verify that your hot function stays monomorphic after a warmup run.
- **`node --trace-deopt`** — logs every deoptimization with a reason ("wrong map", "insufficient type feedback", etc.); first step when a function that should be fast isn't.
- **Chrome DevTools → Memory panel → Heap snapshot** — shows object counts by constructor/shape; use it to detect shape explosion (hundreds of hidden classes where you expect one).
- **`--prof` + `node --prof-process`** — V8 CPU profiler output; look for `*` (optimized) vs `~` (not optimized) annotations next to hot functions in the tick profile.
