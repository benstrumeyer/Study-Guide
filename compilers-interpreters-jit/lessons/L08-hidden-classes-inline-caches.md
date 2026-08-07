# Hidden Classes and Inline Caches
> Engines secretly rebuild C-struct-style layouts under your dynamic objects, and inline caches let property access ride those layouts at near-native speed — until you feed one site too many shapes.

**Tier:** 8/10 - Shape Whisperer | **Lesson handle:** `hidden-classes-inline-caches`

## Intuition

Imagine a mailroom clerk sorting envelopes for a giant office building. Every envelope says something like "deliver to the `x` desk in whatever department this is." The naive clerk handles each envelope by walking to the department, reading the full directory posted on the wall, finding the `x` desk, and delivering. Every envelope. Every time. Even when ten thousand envelopes in a row go to identically laid-out departments.

A smart clerk notices the pattern: "the last 500 envelopes all went to departments with the *same floor plan*, and in that floor plan, the `x` desk is always the third desk from the door." So the clerk stops reading directories. For each new envelope, they do one quick check — "same floor plan as before?" — and if yes, walk straight to desk three. That's an **inline cache**: a per-call-site memo of "last time, the answer was *here*."

But the memo only works because departments *have* floor plans at all. In a dynamic language, objects are nominally free-form — any property, added anytime, in any order. The engine's first trick, before any caching, is to impose floor plans anyway: it watches how objects get built and assigns every object a **hidden class** (V8 calls them *maps*, SpiderMonkey and JavaScriptCore call them *shapes* or *structures*) describing exactly which properties it has and at what fixed offsets. Objects constructed the same way share the same hidden class, so "same floor plan?" becomes a single pointer comparison.

The whole edifice rests on one empirical bet, sometimes called the *dynamic languages are mostly static* observation: real programs create thousands of objects from a handful of construction patterns, and a given property access almost always sees objects of one shape. When that bet pays, property access costs a compare and a load. When it fails — one access site sees many different shapes — the clerk's memo pad overflows, and you're back to reading directories. That's the slide from **monomorphic** bliss to **megamorphic** despair.

## What's actually happening

### The problem: dictionaries are slow, structs are fast

In C, `point.x` compiles to "load 4 bytes at offset 8 from the base pointer" — the compiler knows the struct layout at compile time. In JavaScript (or our tiny language, once we give it objects), the spec says an object is essentially a dictionary: property access is a hash lookup by string key. A hash lookup means hashing the key, probing buckets, comparing strings. That's dozens of instructions and unpredictable memory traffic, versus one load instruction. Naive dictionary semantics is a huge part of why "dynamic language" historically meant "slow."

Hidden classes exist to recover the struct. The engine cannot know layouts ahead of time, so it *discovers* them at runtime and attaches a layout descriptor to every object.

### Hidden classes: layouts discovered by watching construction

Every object carries a pointer to its hidden class. The hidden class records, for each property name, where that property lives (e.g., "inline slot 0," "inline slot 1," "element 3 of the out-of-line properties array") plus attributes (writable, enumerable, etc.). Crucially, the object itself stores only *values* in slots; all the naming and offset metadata lives in the shared hidden class.

Hidden classes form a **transition tree**. Walk through what V8 does for:

```js
function makePoint(x, y) {
  const p = {};   // p gets hidden class C0 (empty object)
  p.x = x;        // transition: C0 --"add x"--> C1; x stored in slot 0
  p.y = y;        // transition: C1 --"add y"--> C2; y stored in slot 1
  return p;
}
```

The first time this runs, the engine *creates* C1 and C2 and records the transitions. The second time, adding `x` to a C0 object finds the existing `C0 → C1` transition edge and reuses C1. Every point built by this function ends up with the *same* hidden class C2. A million points, one shared layout descriptor — this is also a large memory win, because per-object property tables would otherwise dominate the heap.

```mermaid
graph TD
    C0["C0: {} (empty)"] -->|"add 'x'"| C1["C1: {x @ slot0}"]
    C1 -->|"add 'y'"| C2["C2: {x @ slot0, y @ slot1}"]
    C1 -->|"add 'z'"| C3["C3: {x @ slot0, z @ slot1}"]
    C0 -->|"add 'y'"| C4["C4: {y @ slot0}"]
    C4 -->|"add 'x'"| C5["C5: {y @ slot0, x @ slot1}"]
```

**Caption: hidden classes form a transition tree keyed by property-addition order — `{x, y}` and `{y, x}` end up as different leaves (C2 vs C5) even though they "have the same properties."**

That last point is the classic gotcha: **insertion order defines shape**. Two objects with identical property sets but built in different orders sit on different branches of the tree and never share a hidden class.

A few more real-world mechanics, stated qualitatively:

- **Inline slots vs overflow.** Engines reserve a few in-object slots (V8 estimates how many from constructor feedback); properties beyond that spill into a separate backing store. Same idea, one extra indirection.
- **Dictionary mode.** If you abuse an object — `delete` properties, add huge numbers of properties, use it as a random-keyed map — engines give up on shapes for that object and switch it to genuine hash-table ("dictionary" / "slow") mode. It still works; it just loses every optimization in this lesson. This is why `Map` exists: use it when you *mean* dictionary.
- **Types can ride along.** V8's maps also track field representations (e.g., "this slot has only ever held small integers"), which is extra fuel for the optimizing tiers you met in lessons 6-7. Storing a float or object into a field that was believed integer-only triggers a map/field generalization — a shape-adjacent change that can invalidate optimized code (lesson 9's territory).

### Inline caches: memoizing the lookup per call site

Hidden classes make layouts *comparable*; inline caches (ICs) make them *exploitable*. The technique long predates JavaScript — inline caches come from a 1984 Smalltalk paper by L. Peter Deutsch and Allan Schiffman, and *polymorphic* inline caches from Urs Hölzle, Craig Chambers, and David Ungar's 1991 work on the Self language. V8's founders came out of that lineage, and shapes + ICs are exactly the Self playbook applied to JavaScript.

The unit of caching is the **access site** — one specific spot in the code, like the `obj.x` inside a particular function. Each such site in the bytecode gets a feedback slot (V8 keeps these in a per-function *feedback vector*). The IC protocol on every execution:

1. Load the object's hidden class pointer.
2. Compare it against the hidden class(es) the site has seen before.
3. **Hit:** use the cached offset — one compare + one load, no name lookup at all.
4. **Miss:** fall back to the slow generic lookup, then *record* (hidden class → offset) in the feedback slot for next time.

The site's state machine:

```mermaid
stateDiagram-v2
    [*] --> Uninitialized: site never executed
    Uninitialized --> Monomorphic: 1st shape seen and cached
    Monomorphic --> Monomorphic: same shape (fast hit)
    Monomorphic --> Polymorphic: 2nd..Nth distinct shape
    Polymorphic --> Polymorphic: shape in cached list (linear scan hit)
    Polymorphic --> Megamorphic: too many distinct shapes
    Megamorphic --> Megamorphic: generic lookup forever (per site)
```

**Caption: each access site independently degrades from monomorphic (one shape, fastest) through polymorphic (a few shapes, small scan) to megamorphic (too many shapes, gives up caching) — and once megamorphic, a site does not recover.**

- **Monomorphic** — one shape cached. This is the state you design for: one compare, one load, and the optimizing compiler can go further (below).
- **Polymorphic** — a small list of (shape, offset) pairs, checked in order. Still fast, mildly slower, and it dilutes what the optimizer can assume. Engines cap the list at a small fixed number (in V8 it has historically been four) before giving up.
- **Megamorphic** — past the cap, the site stops tracking individual shapes and routes through a generic lookup path (V8 uses a shared global stub cache keyed by shape+name, which helps, but it's far from a monomorphic hit and it pollutes a resource shared by the whole program). Practically: a megamorphic site is a permanent toll booth.

Two framings that keep people out of trouble:

- The state belongs to the **site**, not the object or the function-as-a-whole. One hot `obj.x` inside a utility called with twenty object layouts goes megamorphic even if every caller is individually consistent.
- IC states are per-site **history**, so megamorphism is sticky: the engine has no cheap way to know your shape zoo has closed.

### Why the optimizer cares: feedback becomes speculation

ICs started life as a pure interpreter accelerator, but in a tiered engine (lesson 6) their bigger job is **type feedback collection**. When Maglev or TurboFan compiles a hot function, it reads the feedback vector. A monomorphic `p.x` site lets it emit roughly:

```
check p.map == C2   ; else deoptimize
load  [p + offset_of_slot0]
```

— a guarded raw memory load. Better: if several accesses in a row are guarded by the same map, the compiler proves the later checks redundant and eliminates them, so `p.x + p.y` may cost *one* map check and two loads. Better still, known shapes let values flow unboxed through registers. This is the compounding payoff of shape discipline: monomorphic feedback doesn't just speed the interpreter, it licenses the aggressive machine code that makes JS competitive.

A polymorphic site becomes a small dispatch tree in optimized code — acceptable. A megamorphic site becomes a call into the generic runtime lookup — an optimization black hole that also blocks surrounding optimizations. And a site whose feedback turns out to be a *lie* (the shape zoo grew after compilation) triggers deoptimization, which is the entire subject of lesson 9.

> **Common misconception:** "Hidden classes are like the object's *type* or its ES6 `class`, so as long as all my objects come from the same `class Point`, I'm safe." Not quite, in two directions. First, hidden classes track *layout history*, not declared type: two `Point` instances diverge into different hidden classes the moment you tack an extra property onto one of them, or even (via field-representation tracking) when you store a float into a field that had only ever held integers. Second, objects from *different* constructors can be equally fine at a given site — the site doesn't care what class name produced the object, only that the map pointer matches. `class` syntax *encourages* shape stability (all construction in one place, same order), but it neither guarantees it nor is required for it.

### What this means for our tiny language

Everything above is portable. If our tiny interpreter grows objects, the naive implementation is `std::unordered_map<std::string, Value>` (or a JS `Map`) per object — exactly the slow dictionary. The upgrade path mirrors V8 in miniature:

1. Give each object a `shape` pointer and a flat `slots` array.
2. A `Shape` holds `{propertyName → slotIndex}` plus a `transitions: {name → Shape}` table; adding a new property walks/extends the transition tree.
3. In the VM from lesson 5, give each `GET_PROP` instruction one extra operand: an index into a feedback array storing `(cachedShape, cachedSlot)`. On execution, compare shapes; hit → `slots[cachedSlot]`, miss → dictionary lookup through the shape, then cache.

That's a real monomorphic IC in maybe sixty lines, and it's the artifact below.

## The workflow (copy this)

The applied skill of this rung is twofold: *write shape-friendly code by default*, and *verify shapes empirically instead of guessing*.

**Writing for shapes:**

1. **Initialize every property in the constructor (or object literal), always in the same order.** No conditional property addition; if a field is sometimes absent, initialize it to `null` explicitly so the shape is identical either way.
2. **Never `delete`.** Set to `null`/`undefined` instead; `delete` is a fast route to dictionary mode.
3. **Don't add properties after construction** — no tacking `obj._cached = ...` onto objects mid-flight in hot code.
4. **Keep fields type-stable.** A field that holds integers should not sometimes hold strings or floats; use separate fields or normalize at the boundary.
5. **Use `Map` for map-shaped data.** If keys are dynamic/unbounded, you *want* a dictionary — reach for `Map` and leave objects to be structs.
6. **At hot polymorphic sites, consider monomorphizing:** split the call site (separate loops per type), or normalize inputs to one shape at the boundary. Only do this where profiling says it matters.

**Verifying shapes (Node or d8, with natives syntax enabled):**

1. Run `node --allow-natives-syntax script.js` (or build/download `d8`).
2. Use `%HaveSameMap(a, b)` to test whether two objects share a hidden class — this is the ground-truth oracle for every "do these share a shape?" question. (`%` functions are V8-internal, unstable across versions, and for experiments only — never ship code that depends on them.)
3. Use `%DebugPrint(obj)` in d8 (debug builds print full map/transition details) to inspect an object's map, its instance layout, and the transition chain.
4. To see IC state changes, run d8 with `--trace-ic` and inspect the log: entries show each IC's transitions between states (uninitialized, monomorphic, polymorphic, megamorphic). Flag spellings and tooling change between V8 versions, so treat the exact output format as unstable.
5. For "is my function's feedback sane" at a higher level, `%DebugPrint` on the function or `--trace-deopt` (lesson 9) close the loop from shapes to optimization outcomes.

## Produce the artifact

**Artifact: shapes + monomorphic inline caches in your tiny VM, plus an empirical V8 shape report.** Two parts; part A is the core.

**Part A — retrofit your lesson-5 VM.** Add object support if you haven't, then optimize it:

1. **Baseline:** implement `OBJ_NEW`, `SET_PROP name`, `GET_PROP name` where each object is a plain hash map. Write a benchmark script in your tiny language: build ~100k two-field objects in a loop, then loop ~1M times summing `p.a + p.b`. Record wall time.
2. **Shapes:** add a `Shape` class — `fields: {name: slotIndex}`, `transitions: {name: Shape}`, and a single shared `EMPTY_SHAPE` root. Objects become `{shape, slots: []}`. `SET_PROP` of a new name follows or creates a transition edge; `GET_PROP` consults `shape.fields`. Verify with an assertion in the host: two objects built with the same property order share the *same* shape object (pointer equality), and reversed order yields a different shape.
3. **ICs:** allocate a feedback array with one entry per `GET_PROP`/`SET_PROP` instruction (assign feedback indices at compile time). Each entry caches `(shape, slotIndex)`; on execution compare the object's shape pointer, hit → direct slot access, miss → shape-table lookup + re-cache. Add hit/miss counters.
4. **Prove the states:** write three tiny-language programs — (a) all objects one shape (expect hit rate near 100% after warmup), (b) two shapes alternating through one access site (your single-entry IC will thrash: near-0% hits — extend the entry to a 4-way polymorphic list and watch it recover), (c) ten shapes through one site (even the polymorphic list fails: this *is* megamorphism, at your own dinner table). Print a table: variant, IC hits, IC misses, wall time vs the step-1 baseline.

Done = the table shows the monomorphic case beating the dictionary baseline and the ten-shape case collapsing back toward it, with hit rates explaining why.

**Part B — interrogate V8.** A short JS script run under `node --allow-natives-syntax`:

- Prove order matters: `{x:1, y:2}` vs `{y:2, x:1}` → `%HaveSameMap` false; two literals in the same order → true.
- Prove post-construction addition forks shapes: two same-constructor objects, add `p.z = 3` to one → false.
- Prove `delete` is destructive: create, delete a property, compare against a fresh same-shape object → false (the deleted one has typically gone to dictionary mode).
- Write one sentence per result explaining it in transition-tree terms.

Keep both parts in your guide repo; the shape/IC diff to the VM is the proof of the rung.

## Pitfalls

- **Optimizing shapes nobody profiles.** Shape discipline is nearly free to adopt as a *style* (consistent constructors cost nothing), but contorting an architecture to monomorphize a lukewarm call site is wasted complexity. Fix megamorphic sites that profiling shows are hot; shrug at the rest.
- **Conditional construction.** `if (opts.debug) this.debug = true` quietly forks every downstream site into polymorphism. Always-assign with a default instead.
- **Believing "same properties" means "same shape."** Order, deletions, field-representation history, and post-construction additions all fork shapes. `%HaveSameMap` is the oracle; intuition is not.
- **Blaming the object when the *site* is the problem.** A generic helper like `getId(entity)` fed every entity type in your app is megamorphic no matter how disciplined each entity's construction is. The fix is at the call-site/architecture level (split the site, or normalize to one shape), not in any single constructor.
- **Using objects as dictionaries.** Unbounded dynamic keys on a plain object guarantees dictionary mode plus megamorphic access sites. That workload *is* a hash table — use `Map` and stop fighting the engine.
- **Treating engine internals as API.** IC list caps, when dictionary-mode kicks in, `--trace-ic` output formats, `%`-function behavior — all unstable across versions and engines. Encode the *principles* (stable shapes, monomorphic hot sites) in your code, verify with tools when it matters, and don't hard-code folklore numbers into your mental model as guarantees.
- **Forgetting other engines differ in detail.** JavaScriptCore's structures and SpiderMonkey's shapes follow the same playbook with different tuning. Shape-friendly code is portable; version-specific tricks are not.

## Terms used

- **Hidden class (map / shape / structure)** — engine-internal descriptor of an object's exact property layout (names → slots + attributes); objects built identically share one.
- **Transition (tree)** — the edge from one hidden class to its successor when a property is added; all shapes in a program form a tree rooted at the empty shape.
- **Inline cache (IC)** — per-access-site memo of the shape(s) seen there and the corresponding slot offsets, letting repeat accesses skip name lookup.
- **Feedback vector / feedback slot** — per-function array (V8) holding each site's IC state; doubles as the type-feedback source for optimizing compilers.
- **Monomorphic / polymorphic / megamorphic** — a site having seen one / a few / too-many distinct shapes; fastest / fast / gives-up-caching respectively.
- **Dictionary (slow) mode** — per-object fallback where the engine abandons shapes and stores properties in an actual hash table (triggered by `delete`, huge property counts, etc.).
- **Stub cache** — V8's shared global cache backing megamorphic sites; better than nothing, far worse than a monomorphic hit.
- **Map check / shape guard** — the compare emitted by optimized code before a raw offset load; failing it triggers deoptimization.
- **Field representation** — per-slot value-kind tracking (e.g., small-integer vs double vs tagged) piggybacking on V8 maps; changing it generalizes the field and can invalidate code.

## Going deeper

- **Deutsch & Schiffman, "Efficient Implementation of the Smalltalk-80 System" (POPL 1984)** — the original inline cache.
- **Hölzle, Chambers & Ungar, "Optimizing Dynamically-Typed Object-Oriented Languages With Polymorphic Inline Caches" (ECOOP 1991)** — PICs, from the Self project that V8 descends from intellectually.
- **V8 blog & docs** — "Fast properties in V8" (Camillo Bruni) for maps, transitions, inline vs dictionary properties; "What's up with monomorphism?" (Vyacheslav Egorov, mrale.ph) — the classic deep-dive on IC states with `--trace-ic`; Egorov's mrale.ph generally is the richest source on this topic.
- **Mathias Bynens & Benedikt Meurer, "JavaScript engine fundamentals: Shapes and Inline Caches"** — cross-engine treatment (V8 vs JSC vs SpiderMonkey terminology and mechanics).
- **Nystrom, *Crafting Interpreters*, ch. 20 (Hash Tables)** — the baseline you're beating; the book stops at dictionaries, which is exactly why this lesson's artifact extends clox-style objects with shapes.

## Check yourself

1. Why does the order of property assignment affect whether two objects share a hidden class, even when the final property sets are identical?
2. Walk through what happens, step by step, the first three times a single `obj.x` bytecode instruction executes against objects of the same shape. What is stored where, and what work is skipped on execution three?
3. A colleague says "this function is megamorphic." What's imprecise about that sentence, and why does the correction matter for fixing the problem?
4. How does a monomorphic IC state end up making *optimized machine code* faster, beyond speeding up the interpreter? Name two distinct mechanisms.
5. You suspect two code paths produce differently-shaped objects that should be identical. What exact tool/incantation gives you ground truth, and what are two construction differences (besides property *set*) that could explain a "different shapes" answer?

<details><summary>Answers</summary>

1. Hidden classes live in a transition *tree* keyed by successive property additions from the empty shape. `add x, add y` and `add y, add x` walk different branches and land on different leaf shapes; the engine identifies shapes by construction path, not by final property set, because that's what makes shape reuse a cheap pointer-following operation during construction.
2. Execution 1: the site's feedback slot is uninitialized; the VM does the full generic lookup (through the shape's field table or dictionary), finds the slot offset, and records `(shape, offset)` in the feedback slot — the site is now monomorphic. Execution 2: compare incoming object's shape pointer to the cached shape — equal — load directly from the cached slot offset; the entire by-name lookup is skipped. Execution 3: identical to 2. All state lives in the per-site feedback slot, not on the object.
3. IC state attaches to individual *access sites* (specific property loads/stores/calls in the bytecode), not to whole functions or to objects. A function contains many sites in different states. The correction matters because the fix is site-local: find *which* access sees many shapes, then either split that call site per type or normalize its inputs to one shape — constructor discipline elsewhere won't help a site that legitimately receives twenty layouts.
4. (a) The optimizing compiler reads monomorphic feedback and compiles the access as a shape guard plus a raw fixed-offset load, replacing any runtime lookup; (b) redundant-guard elimination — consecutive accesses dominated by the same map check need only one check total (and known shapes further enable unboxing/register allocation of field values). Polymorphic feedback instead forces dispatch trees, and megamorphic feedback forces generic runtime calls that also block surrounding optimizations.
5. Run under `node --allow-natives-syntax` (or d8) and compare with `%HaveSameMap(a, b)`; `%DebugPrint` in d8 shows the maps and transitions themselves. Beyond differing property sets: different property *insertion order*; a `delete` (dictionary mode); a post-construction property addition on one path; or differing field-representation history (e.g., one path stored a double where the other only ever stored small integers).

</details>

## TL;DR

- Naive dynamic objects are hash tables; hash lookups per property access are why dynamic languages were slow. Engines fix this by *discovering* struct layouts at runtime.
- A hidden class (map/shape/structure) records property names → fixed slot offsets; identically-constructed objects share one, via a transition tree rooted at the empty shape.
- Insertion order, `delete`, post-construction additions, and field-type history all fork shapes; "same properties" ≠ "same shape."
- An inline cache memoizes, per access *site*, the shape(s) seen and their offsets: hit = one pointer compare + one load.
- Sites degrade monomorphic → polymorphic (small cached list) → megamorphic (cap exceeded; permanent generic lookup). Megamorphism is sticky and belongs to the site, not the object.
- IC feedback is also the optimizer's fuel: monomorphic sites compile to shape-guard + raw load with redundant guards eliminated; megamorphic sites are optimization black holes; wrong feedback later means deopt (lesson 9).
- Style that's free and always right: initialize all fields in the constructor in one order, never `delete`, keep fields type-stable, use `Map` for dictionary workloads.
- Verify, don't guess: `node --allow-natives-syntax` + `%HaveSameMap`, d8's `%DebugPrint` and `--trace-ic`.
- The playbook is 1980s Smalltalk/Self (Deutsch-Schiffman ICs, Hölzle et al. PICs) applied to JS — and small enough that you just built shapes + ICs into your own VM.
