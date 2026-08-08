Javascript Fundamentals. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/javascript-fundamentals/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/javascript-fundamentals/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/javascript-fundamentals/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/javascript-fundamentals/high-level-lesson.md)
5. [Data Transform Playground](https://github.com/benstrumeyer/Study-Guide/blob/main/javascript-fundamentals/lessons/L01-data-transform-playground.md)
6. [Functions Closures](https://github.com/benstrumeyer/Study-Guide/blob/main/javascript-fundamentals/lessons/L02-functions-closures.md)
7. [Objects Prototypes](https://github.com/benstrumeyer/Study-Guide/blob/main/javascript-fundamentals/lessons/L03-objects-prototypes.md)
8. [Event Loop Simulator](https://github.com/benstrumeyer/Study-Guide/blob/main/javascript-fundamentals/lessons/L04-event-loop-simulator.md)
9. [Iterators Generators](https://github.com/benstrumeyer/Study-Guide/blob/main/javascript-fundamentals/lessons/L05-iterators-generators.md)
10. [Proxy Reactive State](https://github.com/benstrumeyer/Study-Guide/blob/main/javascript-fundamentals/lessons/L06-proxy-reactive-state.md)
11. [Ic Hidden Classes](https://github.com/benstrumeyer/Study-Guide/blob/main/javascript-fundamentals/lessons/L07-ic-hidden-classes.md)
12. [Memory Leak Ast](https://github.com/benstrumeyer/Study-Guide/blob/main/javascript-fundamentals/lessons/L08-memory-leak-ast.md)
13. [Runtime Agnostic Lib](https://github.com/benstrumeyer/Study-Guide/blob/main/javascript-fundamentals/lessons/L09-runtime-agnostic-lib.md)
14. [Tc39 Proposal Pipeline](https://github.com/benstrumeyer/Study-Guide/blob/main/javascript-fundamentals/lessons/L10-tc39-proposal-pipeline.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/javascript-fundamentals/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/javascript-fundamentals/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/javascript-fundamentals/dictionary.md)


Part 1. Index.

JavaScript Fundamentals.

The ladder.
Data transform playground, Primitives copied vs objects shared by reference, truthiness/coercion, and the pure map/filter/reduce pipeline with shallow spread copies.
Functions & closures, Closures as a live link to the defining scope, built from scratch as memoize, once, and debounce, plus how this differs from capture.
Objects & prototypes, Property lookup delegating up the Prototype chain via Object.create, own vs inherited properties, and call/apply/bind with a hand rolled myBind.
Event loop simulator, One thread and one call stack with two queues: drain all microtasks, then take exactly one macrotask, explaining surprising output orders.
Iteration & laziness, The iterable/iterator protocol, generators as resumable frames, lazy filter/map/take pipelines over infinite sources, and async generators.
Hoisting, TDZ & Proxy Reactive State, Parse then execute hoisting and the Temporal Dead Zone, a reactive store built on Proxy set traps with Reflect, and === vs Object.is.
Engine model: inline caches & hidden classes, V8 hidden classes and shape transitions, monomorphic/polymorphic/megamorphic inline caches, and the Ignition/TurboFan deoptimization cycle.
Memory & AST explorer, Reachability and GC with Map vs WeakMap, WeakRef and FinalizationRegistry, plus codemods that parse, traverse, mutate, and print an AST.
Runtime agnostic micro lib, Authoring a portable library: iteration protocol APIs, TypeScript overloads, compile time Expect type tests, retry with back off, and honest median benchmarks.
TC39 Proposal Pipeline, TC39 stages 0 4 and the per stage org policy, using a runtime shim for proposed built ins and a parse/generate transform for proposed syntax.

Reference.
Rubric, rate yourself
Concepts, the route up
Dictionary, every term


Part 2. Rubric.

JavaScript Fundamentals, Rubric.

Ten levels, one per lesson, in the order the guide teaches them. Each level says what you can
actually do at that level, and gives the honest signal that you are stuck between this level
and the next.

Related: Concepts, the route up Debugging Tools High level lesson

Level 1, Data transforms and the value/reference split.

Lesson: L01, Data transform playground

You can:
Say which of two variables share an object and which hold independent copies, and predict
whether mutating one is visible through the other.
Reach for filter / map / reduce instead of a for loop + push, and state that each
returns a new value rather than mutating the source.
Recite the falsy set (false, null, undefined, NaN) and explain why
and and are truthy.
Use inside a map to override one field, and name that the copy is shallow, nested objects are still shared.
Pass reduce an explicit initial value and explain what breaks when you don't on an empty array.

Stuck between 1 and 2 when: you can write the pipeline, but a bug where "changing the copy
changed the original" still surprises you, or you use a truthy predicate like
without noticing it silently drops the zero rows.

Level 2, Closures as private, persistent state.

Lesson: L02, Functions & closures

You can:
Explain that a created function captures a live link to its defining scope, not a snapshot of
the values.
Build memoize, once, and debounce from scratch, and name what each one keeps in its
closure (a Map cache, a done flag plus saved value, a timer handle).
Distinguish this (set by the call site for regular functions, lexically inherited by arrows)
from closure capture, which is a separate mechanism.
Forward an arbitrary signature through a wrapper with rest/spread.
Recognize closures in the wild: caching expensive work, guarding one time setup, taming
onChange / scroll / resize floods.

Stuck between 2 and 3 when: you can use debounce from a library but can't say where the
timer lives between calls, or you conflate "what this is" with "what the closure captured."

Level 3, Prototype chains and explicit this.

Lesson: L03, Objects & prototypes

You can:
Trace a property lookup: own properties first, then follow link by link until
found or until the chain hits null.
Build a two level hierarchy with Object.create alone, and explain that class desugars to
this same machinery.
Tell own from inherited with Object.keys / hasOwnProperty, and explain why methods living
on the prototype don't show up there.
Pick correctly between call (known arg list), apply (args as an array), and bind
(returns a new function with this and leading args locked in).
Implement bind yourself and articulate that the returned function is itself a closure over
the original function and the locked context.

Stuck between 3 and 4 when: you can call by habit but can't say what object the
engine would otherwise have used, or you think an instance "has" the methods you can call on it.

Level 4, The event loop and execution order.

Lesson: L04, Event loop simulator

You can:
State the loop's rule from memory: run sync code, empty the stack, drain all microtasks,
take one macrotask, drain microtasks again.
Sort a callback into the right queue, queueMicrotask, and
await continuations are microtasks; setTimeout/setInterval, I/O, UI events, and
MessageChannel are macrotasks.
Predict the output of a mixed sync / / promise program and explain why
source order does not decide it.
Explain why never jumps ahead of a pending microtask.
Name the failure mode where a flood of microtasks starves rendering and input.

Stuck between 4 and 5 when: you get the canonical ordering right by memorization but can't
reason about a novel program, or you still describe async work as "running in the background"
rather than as callbacks queued for a single thread.

Level 5, Iteration protocol and laziness.

Lesson: L05, Iteration & laziness

You can:
State the two contracts: an iterable has; an iterator has
returning. Name what consumes them, spread, destructuring,
Array.from.
Write a, explain that each yield is a suspension point where the engine preserves
the whole frame, and use that preserved frame as state instead of a class.
Chain lazy combinators (filter becomes map becomes take) over an infinite source and explain the
pull direction: demand travels backward from the last consumer.
Write an and drive it with, including letting the consumer
cancel mid stream.
Say why on an infinite generator hangs, and use to inject data back
into a generator on resume.

Stuck between 5 and 6 when: you can write a generator but still materialize the whole
sequence into an array before filtering, restructuring the code without actually deferring work.

Level 6, Hoisting, TDZ, Proxy reactivity, and equality.

Lesson: L06, Hoisting, TDZ & Proxy Reactive State

You can:
Describe the parse then execute passes and what each binding form gives you before its line
runs: a function declaration is fully callable, var reads as undefined, let/const are
hoisted but in the Temporal Dead Zone and throw on access.
Explain why the TDZ error says "before initialization" rather than "not defined", the binding
exists, it is deliberately unreadable.
Build a reactive store from with a set trap that calls
Reflect.set for the real write and then notifies subscribers, no framework required.
Name the two places and Object.is diverge: NaN and, and pick Number.isNaN
over the coercing global isNaN.
Use structuredClone to snapshot mutable state into an immutable copy.

Stuck between 6 and 7 when: you can wire the set trap but skip Reflect, replacing default
semantics instead of augmenting them; or you treat "hoisted" and "usable" as the same thing.

Level 7, The engine's object model: hidden classes and inline caches.

Lesson: L07, Engine model: inline caches & hidden classes

You can:
Explain a hidden class as a shape descriptor mapping property names to byte offsets, and state
the identity rule: same properties added in the same order.
Classify a property access site as monomorphic (1 shape), polymorphic (2, 4 shapes), or
megamorphic (5+ shapes, IC evicted, generic hash lookup) and say what each costs.
Describe the two tiers, Ignition interprets bytecode, TurboFan compiles hot code from IC
feedback, and what a deoptimization is when an assumption breaks.
Spot the shape transition trap: building and adding y later produces a different
hidden class than built at once, polluting every call site that reads those objects.
Time a microbenchmark honestly with rather than.

Stuck between 7 and 8 when: you can recite mono/poly/megamorphic but reach for these fixes on
cold code that never mattered, or you assert a function is optimized without checking with the
V8 tracing flags.

Level 8, Memory lifecycle and source as data.

Lesson: L08, Memory & AST explorer

You can:
Reason about reachability: the GC frees what no root (global, stack frame, closure) can reach.
Choose between Map (strong keys, enumerable, sized, for data you own) and WeakMap (weak
keys, non enumerable, auto cleaning, for metadata on objects you don't own), and name the
classic listener/cache leak that follows from the wrong choice.
Use WeakRef + for a cache where a miss is acceptable, and FinalizationRegistry
for post collection cleanup, while stating that its timing is not guaranteed.
Describe a codemod's four steps, parse, traverse with a visitor, mutate matching nodes,
print, and say why that beats a regex rewrite.
Read an ESTree/Babel node and name the fields you'd target (e.g. a VariableDeclaration's
kind, a declarator's id.name and init).
Confirm a leak the UI cannot show you, via heap snapshots or a growing collection size.

Stuck between 8 and 9 when: you reach for WeakMap as a general "safer Map" without being
able to say which reference was strong before, or you write transforms against text because you
haven't yet inspected the real node shapes.

Level 9, Authoring a library other people depend on.

Lesson: L09, Runtime agnostic micro lib

You can:
Write against language primitives and the iteration protocol rather than runtime specific
globals, so a function accepts any, arrays, Sets, Maps, generators, not just
arrays.
Thread types through a composition function with per arity TypeScript overloads instead of
casting, and state that overloads are compile time only.
Write compile time API regression tests with the pattern, kept in the
library file and checked with, no test runner, zero output bytes.
Implement async retry with exponential back off  and per attempt timeouts,
choosing primitives that survive environments lacking newer APIs.
Build an honest micro benchmark: warm up so the JIT settles, then report the median so a
stray GC pause doesn't skew the number, and include a hand rolled baseline to prove the
abstraction is free.
Validate what you actually publish before releasing it.

Stuck between 9 and 10 when: your library works on your machine but is written against
Array rather than the protocol, or you report benchmark means and treat a single run as a
result.

Level 10, Living ahead of the language.

Lesson: L10, TC39 Proposal Pipeline

You can:
Describe stages 0, 4 and what each one actually guarantees, up to stage 4 meaning two
independent implementations passed the conformance suite and the feature is frozen.
Tell apart the two ways to use a not yet shipped feature: a runtime shim (ordinary JS
implementing a proposed built in) versus a transform (a build time visitor rewriting new
syntax the parser can't even lex).
Write a parse becomes tree becomes generate pipeline that desugars a syntax proposal into calls the engine
already understands, which is structurally what a Babel plugin does with.
Implement a lazy operator chain with a real subscription lifecycle, nothing runs until
subscribe, and teardown actually tears down.
State an org policy per stage: 0, 1 experimental only, 2, 3 behind a flag with shim + transform
and active tracking of committee changes, 4 delete the shim and rely on the engine, with a
browser targets driven polyfill set for the transition window.
Prefer a maintained community polyfill over hand rolling when one tracks the spec.

At this level you are no longer stuck between levels, you are making judgment calls about
risk, and the honest signal of a gap is shipping stage 1 syntax to production, or keeping a shim
alive long after the engine caught up.


Part 3. Concepts.

JavaScript Fundamentals, Concepts.

This is the route up. One section per lesson, each with a Cluster (the family of ideas it
belongs to) and a Handle (the one sentence you carry forward), plus why that lesson sits
where it does in the order.

Related: Rubric, what each level can do Debugging Tools High level lesson

The shape of the ladder.

The ten lessons are not ten topics. They are four clusters stacked so that each one is only
answerable once the one below it is settled.

Cluster 1 answers what a value is and where it lives. Cluster 2 answers when code runs.
Cluster 3 answers what the engine is doing while it runs. Cluster 4 answers how to hand any
of this to someone else without breaking them.

L01, Data transform playground.

Cluster: Values and functions
Handle: Some values you copy, some values you point at, and every transform that respects
that distinction returns something new instead of changing what everyone else is holding.

Why first. Every later lesson depends on knowing whether two names refer to the same object.
Closures capture references. Prototypes are shared objects. Hidden classes are properties of an
object identity. Memory leaks are references you forgot you held. If "assignment copied it" and
"assignment aliased it" still feel the same, none of that is learnable.

The lesson pairs the primitive/reference split with filter / map / reduce deliberately:
those three methods are the everyday place the distinction bites, because a shallow
spread inside a map looks like a copy and only is one at the top level. Coercion and the falsy
set come along here too, since a filter predicate that returns a raw value is a coercion in
disguise.

L02, Functions & closures.

Cluster: Values and functions
Handle: A function is a value that carries a live link to the scope it was born in, and that
link is where private state that survives between calls actually lives.

Why here. L01 established that a reference keeps an object reachable. A closure is exactly
that fact applied to a variable environment: the captured link is why the garbage collector
cannot reclaim those variables, and why the state persists. Building memoize, once, and
debounce by hand makes the invisible backpack observable, the cache, the flag, the timer
handle are all just captured variables.

This lesson also draws the line that trips people later: this is set by the call site, not by
capture. Naming that separation now is what makes L03 tractable.

L03, Objects & prototypes.

Cluster: Values and functions
Handle: Objects do not copy behavior, they delegate lookup up a chain of other objects, and
this is whatever the call site says it is unless you lock it in.

Why after closures. bind is the bridge. Its returned function is itself a closure over the
original function and the locked context, so L02 has to land before bind reads as anything but
magic. And the delegation model only makes sense once you accept that the methods on the chain
are the same shared objects, not per instance copies, the L01 reference lesson again, one
level deeper.

This closes Cluster 1: after L03 you can say, for any expression, which object is being read,
which object the read resolves against, and which object is this.

L04, Event loop simulator.

Cluster: Time and sequence
Handle: One thread, one stack, two queues with fixed priority, drain every microtask before
touching the next macrotask, and surprising output orders stop being surprising.

Why the cluster turns here. Cluster 1 was entirely about values at rest. Nothing in it
explains when a callback runs. And the callbacks in question are the ones you just learned to
build: a debounced handler is a timer callback, a memoized async result is a promise
continuation. L04 is the first lesson where the answer is a schedule rather than a structure.

It also has to precede laziness. A generator suspends and resumes; an async generator suspends
across an await. Both are unreadable if "the stack empties, then the loop acts" isn't already
in place.

L05, Iteration & laziness.

Cluster: Time and sequence
Handle: A generator is a function that pauses mid body and keeps its frame, which turns a
sequence from something you build into something you pull one value at a time.

Why here. This is the synthesis of both clusters so far. The suspended frame is a closure
over its own locals (L02). The pull chain is delegating backward through wrappers, a
demand relationship rather than a data structure (L01). And with
is the event loop (L04) wearing sequential syntax.

The protocol itself, iterable has, iterator has returning, is load bearing much later: L09's library accepts any precisely
because it was written against this contract instead of against Array.

L06, Hoisting, TDZ & Proxy Reactive State.

Cluster: The engine underneath
Handle: Before a line runs, the engine already knows every name in the scope, and once you
can intercept a property write, reactivity stops being framework magic.

Why the pivot to the engine happens here. Hoisting and the TDZ are the first place where the
right mental model is "what did the engine do in a pass you never see." The key correction, let and const are hoisted, they are just deliberately unreadable until their line, which is
why the error says "before initialization", is only meaningful if you accept there is a phase
before execution. That acceptance is what L07 needs.

Proxy is in the same lesson because it is the other half of the same idea from the other side:
instead of the engine doing something invisible to your code, your code inserts itself into
something the engine does. The set trap plus Reflect.set plus a subscriber set is a
reactive store, and it needs L01 (mutation through a shared reference) and L03 (property access
as an interceptable operation) underneath it. versus Object.is rides along because a
reactive system has to decide when a value truly changed.

L07, Engine model: inline caches & hidden classes.

Cluster: The engine underneath
Handle: V8 secretly classifies every object by its property layout, and whether a read is one
machine instruction or a hash lookup depends on whether that classification stays stable.

Why after L06. L06 taught that the engine prepares things before and around your code. L07 is
the strongest version of that claim: is not a hash table, it is an object with a
shape descriptor, and the property read site in your source carries its own cache of the shapes
it has seen. The monomorphic / polymorphic / megamorphic ladder and the Ignition becomes TurboFan becomes
deopt cycle are unreachable without the "there is a layer below your syntax" move L06 makes.

It also depends on L01 in a way that only becomes visible here: the shape transition trap, adding a property after construction produces a different hidden class than declaring it upfront, is a statement about object identity, not about values.

L08, Memory & AST explorer.

Cluster: The engine underneath
Handle: Objects live exactly as long as something strong can reach them, and your source code
is itself a tree of typed nodes you can walk and rewrite.

Why these two halves share a lesson. Both are "the thing you thought was opaque is actually a
data structure you can inspect." Memory: reachability from roots, with Map holding keys
strongly and WeakMap holding them weakly, the difference between a cache that leaks silently
and one that cleans itself up. Source: an ESTree shaped tree where a codemod visits
VariableDeclaration nodes and flips a kind field, which is how real transforms and
auto fixers work.

Why now. The leak half needs L02's closures and L01's references to even be statable, a leak
is a reference you forgot. The AST half is the direct prerequisite for L10, where the same
parse becomes traverse becomes mutate becomes print pipeline is what lets you use syntax the engine doesn't have
yet. This lesson is the hinge between understanding the runtime and building tools that act on
code.

L09, Runtime agnostic micro lib.

Cluster: Authoring for others
Handle: A library is three promises, it runs wherever it lands, its types are a contract
that fails loudly when broken, and its speed is a number you can defend.

Why this is the payoff lesson. Almost everything below it becomes a design constraint here.
Writing chunk against the iteration protocol instead of Array is L05 cashed in. Retry's
closure over attempt state is L02. Benchmarking honestly, warm up so the JIT settles, report a
median so a GC pause doesn't skew it, keep a hand rolled baseline, only makes sense if you
believe L07 and L08 about what the engine is doing to your loop.

The genuinely new material is contract thinking: overloads so a return type threads through
composition without a cast, compile time assertions that catch an API
regression with no test runner and no runtime bytes, and checking what you actually publish
before you publish it.

L10, TC39 Proposal Pipeline.

Cluster: Authoring for others
Handle: New language features arrive through a public staged process, and you can use them
early via exactly two mechanisms, a shim for new built ins, a transform for new syntax, as long
as you also know when to delete them.

Why last. It is the only lesson whose subject is a decision rather than a mechanism, and it
composes the two halves of L08's tooling insight with L09's authoring stance. A shim is ordinary
JavaScript implementing a proposed built in, so it needs the whole runtime model to write, lazy operator chains, subscription lifecycles, teardown that actually tears down. A transform is
a parse becomes tree becomes generate visitor, which is L08's codemod pointed at syntax the parser cannot
lex yet.

The stage to policy mapping is the real content: what a stage guarantees decides whether you may
ship it, whether you hand roll or take a maintained polyfill, and when the shim becomes dead code
because the engine caught up. That last move, removing your own work once the platform arrives, is the habit the whole ladder was building toward.

Reading the ladder backward.

If you are diagnosing a gap rather than learning forward, the dependencies run like this:

A confusion at any node is usually a missing node beneath it. Chase the arrows down before
re reading the lesson you got stuck in.


Part 4. High Level Lesson.

JavaScript Fundamentals, The Full Ladder.

JavaScript looks like a scripting language for shuffling data around a page, but underneath it is a single threaded runtime with its own scheduling model, its own memory model, an engine that secretly compiles your objects into fixed shape records, and a public standards process that keeps adding syntax on a multi year cadence. This lesson takes you from "I can transform an array" all the way to "I understand why V8 is fast, why memory leaks happen, and how tomorrow's JS syntax gets into your build today."

By the end of Level 10 you'll be able to: reason correctly about value vs. reference semantics and coercion; build and debug closures; explain and use the prototype chain and this binding tools; predict the exact output order of any mix of sync code, promises, and timers; write lazy, infinite safe iteration with generators; use Proxy/Reflect to build reactivity and understand hoisting/TDZ precisely; reason about V8's hidden classes and inline caches well enough to keep hot code fast; manage memory lifecycles with WeakMap/WeakRef/FinalizationRegistry and read/transform an AST like a codemod does; author a runtime agnostic library with a real type safety and benchmarking discipline; and track a TC39 proposal from idea to shipped syntax, shimming and transforming it safely in the meantime.

The ten levels build directly on each other: 1, 3 are the data/function/object foundations everything else assumes; 4, 5 add time and laziness; 6 adds the engine's pre execution behavior and a first look at metaprogramming; 7, 8 go under the hood of the engine itself (performance, memory); 9, 10 are architect level concerns, authoring code other people depend on and tracking the language's own evolution.

How to use this lesson.

Read it top to bottom once, then use it as a voice mode reference: ask "explain the microtask/macrotask ordering again" or "quiz me on hidden classes" and dig into any level out loud. Each level ends with a Prove it, a concrete hands on task; do it (mentally or on a scratch file) before moving on.

The 10 Level Map.

Level 1, Data Transform Playground.

Capability. Transform data safely with map/filter/reduce, understanding value vs. reference and truthiness underneath them.

Concept cluster: primitives vs. references (value vs. reference assignment), coercion and truthiness (the falsy set), Array.prototype.filter, Array.prototype.map, Array.prototype.reduce, spread syntax as shallow copy, pure transforms.

Teaching

JavaScript has exactly two value categories, and confusing them is the single most common source of "why did my object change when I didn't touch it" bugs. Primitives, number, string, boolean, null, undefined, symbol, bigint, are assigned by value: gives b an independent copy, and mutating b never touches a. Objects (including arrays and functions) are assigned by reference: makes b point at the same object in memory, so also changes what a.x reads, because there is only one object and two names for it. Picture handing a co worker the actual order slip (reference) versus a photocopy (value), mutating the slip mutates what both of you are holding; mutating your own photocopy doesn't touch theirs.

This is exactly why map, filter, and reduce are designed the way they are: they are pure transforms, none of them mutate the source array, and each returns a new value. filter keeps the original tickets that pass a boolean test but never touches them; map runs every surviving item through a stamp that produces a copy with changes; reduce walks the mapped items and folds them into one final accumulated value. Because objects are references, the standard way to "change one field" on a copy is the shallow copy spread: creates a brand new object that inherits every field of the old one except the one you override, the original is untouched. The key word is shallow: if a field is itself an object, the copy still points at that same nested object, so a spread copy is not a deep copy.

Underneath every if, or filter predicate that returns a bare value (not an explicit boolean), JavaScript performs coercion to boolean. The falsy set is small, fixed, and worth memorizing exactly. Everything else is truthy, including, the string, and. So silently drops every row whose score is exactly, even if some other field (like an active flag) says the row should stay, because the filter only ever looks at the truthiness of what the predicate returns. This convenience is worth naming explicitly whenever you rely on it, because a reviewer skimming may assume it means "score exists" rather than "score is truthy."

takes a reducer and an initial value. Skip the initial value and reduce uses the array's first element as the starting accumulator instead, fine when you know the array is non empty, a runtime error  if it might not be.

Prove it. Build a five row data table with an editable numeric score and a boolean flag per row; wire up a live pipeline, filter becomes map becomes reduce, where changing any row's score immediately re derives every downstream stage, and add a toggle so you can watch filtering behave differently from a bare item.score truthy filter on a row where score is.

Level 2, Functions & Closures.

Capability. Build and debug closures; explain why memoize, once, and debounce retain private state between calls.

Concept cluster: closures and lexical scope, first class functions, this binding vs. closures, arrow function lexical this, rest/spread parameters, Map as a cache, garbage collection and closure retention.

Teaching

A function in JavaScript is a value, first class, meaning it can be stored in a variable, passed as an argument, and returned from another function. The interesting behavior happens at the moment a function is created: it captures a live reference to the lexical scope it was defined inside, not a snapshot of the values at that instant, but an ongoing link to the actual variable environment. That captured environment is the closure. Think of it as a backpack the inner function packs the moment it's born, carrying every variable it can currently see, and no one outside that function can reach inside the backpack. Because the closure keeps a live reference to that environment, the garbage collector cannot reclaim those variables as long as the closure itself is reachable, which is precisely the mechanism that lets state "survive" after the outer function has already returned and vanished from the call stack.

Three classic utilities are just three different backpacks:
closes over a Map used as a cache. On each call, build a key from the arguments (commonly ), return the cached value on a hit, or compute once, store, and return on a miss. Calling twice logs "computing" only on the first call, proof the cache survived between calls in the closure, not in some external file level variable. The caveat: the cache key is structural, so subtly different argument shapes (e.g. object key order) can produce different cache entries even for "the same" logical input.
closes over a boolean flag and a stored result. The first call runs fn, stores its return value, and flips the flag; every subsequent call short circuits and returns the stored value without re running fn. This is the mechanism behind one time initialization code that's safe to call redundantly.
closes over a single timer handle. Every call clears whatever timer is currently pending and schedules a fresh one ms milliseconds out, so only the last call in a rapid burst actually fires, like an elevator door that resets its close timer every time someone steps back in, only actually closing once the flow of people stops. Wiring debounce to an input's onChange means typing quickly produces exactly one delayed "search fired" event, ms after the last keystroke.

this is a separate concept from closures and is the thing most likely to trip you up next to them: a regular function's this is determined by how it is called (the call site), not by where it's defined. An arrow function has no own this at all, it lexically inherits whatever this is in the enclosing scope, exactly the way it inherits any other closed over variable. Rest/spread parameters  let a wrapper function (like memoize's wrapper) accept and forward any signature transparently, without hard coding a specific parameter list.

Prove it. Implement memoize, once, and debounce from scratch (no library), wire each to a visible call log, and demonstrate: a memoized square that logs "computing" exactly once for repeated identical calls; a once wrapped init that logs its "ran" line exactly once no matter how many times it's invoked; and a debounced search handler wired to a text input that fires exactly once, 500ms after you stop typing a burst of keystrokes.

Level 3, Objects & Prototypes.

Capability. Explain and use the prototype chain, Object.create, and call/apply/bind to control both property lookup and the this context of function calls.

Concept cluster: the internal slot and prototype chain, delegation (vs. copying) as the inheritance model, Object.create, own vs. inherited properties (Object.keys, hasOwnProperty), fn.call, fn.apply, fn.bind (and bind's returned function as a closure).

Teaching

Every JavaScript object carries a hidden internal slot, pointing at another object (or at null). Property access, obj.method, triggers a lookup algorithm specified by the language itself, not a runtime quirk: check obj's own properties first; if not found, follow to the next object and repeat, recursively, until the property is found or the chain terminates at null. Objects never copy methods down from a parent, they delegate the lookup upward at call time. Picture an org chart for looking things up: ask Rex the dog "can you speak?"; Rex checks his own pockets first (own properties), finds nothing, so he asks his manager DogProto, who has a speak method, found. If DogProto didn't have it, the search keeps climbing to AnimalProto, then to Object.prototype, then hits null and stops.

is the primitive operation underneath this model: it creates a brand new object whose is set directly to proto, with no constructor ceremony at all, and it's exactly what class syntax desugars to under the hood. Building a two level hierarchy by hand looks like: AnimalProto is a plain object holding a speak method; then gets its own speak (which overrides Animal's, because the engine finds DogProto's version first while walking the chain) plus a fetch method; createDog does and stamps only instance specific own properties (name, breed) onto the result. The resulting instance has zero methods of its own, every method call walks the chain at runtime. That's exactly why lists only name and breed: inherited methods are not own properties, so hasOwnProperty won't find them either, and is how you read the slot directly to confirm a chain matches what you expect.

this inside a regular function is determined by the call site, and three built ins exist specifically to control it, invokes fn immediately with this set to ctx, args passed individually., identical, but args arrive as an array (handy when you're forwarding an arguments object or a spread you already have as an array)., returns a new function with this and any leading arguments permanently locked in. This returned function is itself a closure: it closes over the original function reference and the locked this/partial args, so every later call automatically picks those up without re specifying them. Implementing myBind by hand makes this concrete: it closes over original and partial, returns a bound function that, when later invoked with more args, prepends the partial args and calls.

Prove it. Build a two level hierarchy purely with Object.create (no class), render its prototype chain as a visual left to right sequence terminating at null, then hand roll myBind/myCall/myApply and demonstrate a bound function whose locked this.user and pre filled first argument both show up correctly when called later with additional arguments.

Level 4, Event Loop Simulator.

Capability. Predict the exact execution order across the call stack, the microtask queue, and the macrotask queue for any mix of synchronous code, promises, and timers.

Concept cluster: the single threaded call stack, the microtask queue, the macrotask (task) queue, the event loop drain algorithm, setTimeout semantics, Promise.then scheduling.

Teaching

JavaScript runs on exactly one thread with exactly one call stack, the one place code is ever actually executing. Synchronous code runs to completion on that stack; nothing else can interleave mid execution. Asynchronous work is handed off to the runtime (timers, network, DOM events) and its callback is queued, not executed immediately, this is the crucial fact that makes async code non blocking without JavaScript ever running two things at once.

There are two queues with different priority, and the difference between them is the entire subject:
Microtask queue, queueMicrotask, await continuations. Once the call stack empties, the loop drains this queue completely, including any new microtasks that draining schedules along the way.
Macrotask (task) queue, setTimeout/setInterval, I/O, UI events, MessageChannel. The loop takes exactly one macrotask per iteration of the loop.

The full cycle: run sync code to completion becomes stack empties becomes drain all microtasks (fully, recursively) becomes take one macrotask becomes drain all microtasks again becomes repeat. Picture a chef alone at a pass (the call stack) with two trays: a microtask tray of quick follow ups from the dish just finished, and a macrotask tray of whole new tickets. The chef's one rule: never take a new ticket while any follow up remains on the microtask tray. Finish every follow up, then take exactly one new ticket, then drain follow ups again.

This produces the fact that surprises almost everyone: does not mean "run now", it means "queue fn as a macrotask," which always sits behind every currently pending microtask, regardless of source code order. Walk the canonical example:

A logs synchronously. The setTimeout callback is queued as a macrotask (even at 0ms, it cannot jump the line). The callback is queued as a microtask. B logs synchronously. The synchronous function returns and the stack empties, only now can the event loop act. Microtasks drain first and fully: C logs. Only then does the loop take one macrotask: D logs. Final order: A B C D, not the most people guess, because they reason from source order rather than from queue priority. The same priority rule governs real frameworks: a UI state update flushed as a microtask lands before a setTimeout callback does, and code that floods queueMicrotask can starve rendering and input entirely, since the loop never reaches the macrotask queue (where UI events live) until microtasks are exhausted.

Prove it. Given any short program mixing console.log, and, write out the call stack/microtask queue/macrotask queue state after every line executes, then predict the final console output order before running it, and be able to explain in one sentence why never preempts a pending promise callback.

Level 5, Iterators & Generators.

Capability. Write lazy, protocol correct iteration with iterators, generators, and async generators, sequences that do only the work that's actually demanded.

Concept cluster: the iterator protocol (Symbol.iterator, returning ), generator functions (, yield as a suspension point), laziness and lazy pipelines, async generators, two way communication via.

Teaching

JavaScript's iterator protocol is two small contracts working together: an iterable has a method that returns an iterator; an iterator has a method returning., spread, destructuring, and Array.from all invoke this protocol automatically, implement on any custom data structure and it instantly works with all of them.

A (generator function) is syntactic sugar that implements both contracts at once: calling it returns a Generator object that is itself both iterable and an iterator, and every yield statement inside it becomes a suspension point, the engine saves the entire stack frame and hands back to whoever called. Because each suspension preserves the generator's own local variables, you get persistent state for free between calls, with no class and no external variable needed, the generator closes over its own frame the same way a closure does. Picture a vending machine with an infinite supply: you press a button  and exactly one item comes out; the machine does nothing until you press again. It never pre fills a shelf, unlike, which tries to materialize everything at once and hangs or crashes.

Laziness means doing only what's asked, and lazy pipelines are the concrete payoff: chain several generator wrappers, and the pull travels backward through the chain: take asks map for one value, map asks filter, filter asks the source generator, and only then does the source actually produce one number. A filter step sitting in front of an infinite source rejects however many values it needs to along the way, but only when a downstream actually demands exactly 5 passing values, never more, no matter how large the source conceptually is.

extends the same idea across time: instead of, the body does then, so a slow stream (network, file, event source) can be modeled with the identical flavored syntax, specifically, which drives the generator and unwraps the that now returns. A consumer loop can also break out early, which is how you cancel an in flight async stream cleanly, the loop stops calling and the pace/cancellation is entirely in the consumer's hands.

Generators also support two way communication: lets the caller inject a value back into the generator on the next call, the mechanism underneath coroutine based frameworks like Redux Saga.

Prove it. Implement an infinite generator and step it manually via repeated calls to confirm it's genuinely suspended (not pre computing); then chain lazyFilter (even numbers) becomes lazyMap (square) becomes over that same infinite source and show that raising k from 1 to 10 computes exactly that many even squares and no more, however large the underlying source is.

Level 6, Hoisting, TDZ & Proxy Reactive State.

Capability. Reason precisely about hoisting and the temporal dead zone, and build reactive state from first principles using Proxy and Reflect.

Concept cluster: hoisting as a parse then execute two pass process, var vs. let/const hoisting, the Temporal Dead Zone (TDZ), Proxy and handler traps, pairing traps with Reflect, vs. Object.is vs. Number.isNaN and the NaN/ edge cases.

Teaching

When the engine enters a scope, it makes two passes: parse (which registers every name it will need) then execute (which runs your code line by line). Picture a librarian who reads every book title in the room before letting anyone open a book, she already has the full index by the time you ask, but some books are locked in a glass case until officially checked out. The four binding kinds behave differently under this model:
function declarations, the entire binding, name and body, is available from the very first line of the scope. You can call fnDecl above the line where it's textually written.
var, the name is hoisted and initialized to undefined immediately. Reading it above its line returns undefined, not an error.
let / const, the name is hoisted (the binding exists in the scope's record from the start), but it sits in the Temporal Dead Zone until execution reaches its declaration line. Any read or write during the TDZ throws, note the message says "before initialization," not "not defined," because the crucial insight is that TDZ is not "un hoisted": the binding exists, it is just intentionally unreadable until initialized. The TDZ ends the instant execution reaches the let/const line; const additionally accepts exactly one assignment ever, a second throws.

Proxy and Reflect let you intercept and augment the fundamental operations on an object. wraps target; handler is a plain object whose methods (called traps) intercept operations like property reads and writes. Every trap has a matching Reflect method that performs the default behavior, so the idiomatic pattern augments rather than replaces:

This is, minus scheduler batching, exactly how Vue 3's reactivity system works: every fires the set trap, which performs the real write via Reflect.set and then notifies every subscribed listener, with no framework magic beyond a Proxy and a Set of callback functions. Picture a hotel concierge in front of every guest room: any attempt to enter or leave calls the concierge first, who can log it, deny it, forward it, or all three, that's what a Proxy is for any JavaScript object. The has trap works the same way for the in operator, useful for building sandboxes that report "property not found" instead of throwing.

Finally, three equality tools diverge in exactly two edge cases, both worth memorizing: (strict equality) says (an IEEE 754 rule) and (they collapse to equal). uses the SameValue algorithm instead: is true, and is false, reach for it when you genuinely need to distinguish from (rare, mostly signal processing code) or detect NaN without a separate check. is the safe way to test for NaN specifically, unlike the global isNaN, it does not coerce its argument first, so correctly returns false where global would (surprisingly) return true.

Prove it. Step through the parse/init/assign lifecycle of one function, one var, one let, and one const binding declared in the same scope, narrating what each looks like at each phase (including the TDZ state for let/const); then build a 30 line reactive store on Proxy whose set trap calls Reflect.set and notifies subscribers, and confirm a UI re renders on every state mutation with zero framework state hooks inside the store itself.

Level 7, Inline Caches & Hidden Classes.

Capability. Explain V8's hidden class and inline cache model well enough to write code that stays fast, specifically, to keep hot property access sites monomorphic.

Concept cluster: hidden classes (shapes/maps), shape transitions, inline caches and their three states (monomorphic, polymorphic, megamorphic), the Ignition interpreter and TurboFan JIT, deoptimization.

Teaching

When you write, V8 does not store those properties in a hash table. Instead it assigns the object a hidden class (also called a shape or map), an internal descriptor recording exactly where each property lives, e.g. "x is at byte offset 8, y is at byte offset 16." Property reads then become direct memory loads instead of hash lookups. Two objects share a hidden class if and only if they have the same properties added in the same order: and share one; and do not, because the properties were added in a different order. Adding a property after construction triggers a shape transition, V8 creates a new hidden class and transitions the object from the old shape to the new one, and any compiled code that had assumed the old shape is now invalid for that object.

Every property access site in your code (obj.x) carries an attached inline cache (IC) that records which hidden class(es) it has seen there and the matching byte offset, so subsequent hits skip the lookup entirely. There are three states:
Monomorphic, the site has seen exactly 1 shape. A direct memory offset load; the optimizing compiler can reduce this to essentially one machine instruction.
Polymorphic, 2, 4 shapes seen. V8 keeps a small dispatch table; still compiled, but with a branch per shape, acceptable for genuinely union typed data (e.g. API responses with optional fields), as long as you stay under about 4 shapes at one call site.
Megamorphic, 5+ shapes. The IC gives up and is evicted; every access at that site falls back to a generic runtime hash table lookup, and the optimizing compiler bails out (deoptimizes) any function that hits this site.

Picture a librarian handing out books: seeing only one shelving system, she memorizes the exact route and is instant (monomorphic); seeing three or four systems, she keeps a small cheat sheet per system and stays fast (polymorphic); seeing twenty systems, she gives up memorizing and looks up the layout from scratch every time (megamorphic), real time lost on every single request.

Under this sits V8's two execution tiers: Ignition, the bytecode interpreter every function starts in, and TurboFan, the optimizing JIT that compiles hot loops to machine code using the IC feedback gathered so far, "this call site has always seen shape C0, so assume that and skip the check." When that assumption breaks (a new, unexpected shape shows up at a site TurboFan had optimized), a deoptimization occurs: the frame is thrown back down to Ignition and the IC resets. Enough deopts in a hot path and performance craters, invisibly, from the outside.

Two practical takeaways follow directly: build all of an object's properties up front, in a consistent order, rather than adding fields piecemeal after construction, even if the final shape looks identical to a stable version, constructing it incrementally still generates a shape transition for every instance, polluting the IC at every call site that reads them. And avoid mixing 5+ shapes at one hot read site, prefer homogeneous arrays of same shaped objects over heterogeneous ones inside tight loops.

Prove it. Run three microbenchmarks of 500,000 property reads each, one over 1,000 objects all created as (monomorphic), one cycling through 4 progressively larger shapes (polymorphic), one with 20 distinct per object shapes (megamorphic), using to time each, and confirm the monomorphic case measurably beats the megamorphic case (commonly 2, 5 no ) on the same engine.

Level 8, Memory & AST Explorer.

Capability. Manage object lifecycles correctly with WeakMap/WeakRef/FinalizationRegistry, and read/traverse/mutate an AST the way a codemod or linter auto fixer does.

Concept cluster: reachability and garbage collection, Map as a strong reference (and its leak risk), WeakMap, WeakRef, FinalizationRegistry, the Abstract Syntax Tree (ESTree shape), the codemod pipeline (parse becomes traverse becomes mutate becomes generate), the visitor pattern.

Teaching

JavaScript is garbage collected: the engine periodically identifies objects no longer reachable from any root (globals, stack frames, closures) and frees them. "Reachable" means some strong reference somewhere still points at the object. Picture a cloakroom: you hand in your coat (an object) and get a ticket (a reference). A is a second attendant who also writes down your coat number independently, even after you throw away your own ticket, that attendant's copy means the coat can never be discarded, because the Map holds a strong reference to every key it stores. This is the classic listener/cache leak: store DOM nodes or object instances as Map keys and forget when you're done with them, and those objects can never be reclaimed even though every other part of the program has forgotten about them, and the bug is invisible in the UI, only visible via a heap snapshot or by watching the Map's grow past the number of items you can actually see.

A holds only a weak reference to each key, like an attendant who writes your coat number in pencil: the moment you discard your own ticket (nothing else strongly references that key object), the GC is free to collect the key, and its associated value simply disappears with it, automatically. The trade off for this automatic cleanup: you cannot iterate a WeakMap or ask its size, because its contents can vanish at any moment outside your control. generalizes the idea to hold a weak reference to any single object, dereferenced on demand via (which returns undefined once the target's been collected), useful for caches where a stale miss is an acceptable cost. FinalizationRegistry registers a callback that fires after a target object is actually collected; the spec does not guarantee it fires promptly or even at all, but in practice engines like V8 and SpiderMonkey do fire it, which makes it genuinely useful for debugging leak fixes and for releasing external (non GC tracked) resources tied to a JS object.

Separately: parsing JavaScript source turns text into an Abstract Syntax Tree (AST), an object graph where every language construct is a typed node, following the community standard ESTree shape (Babel extends it slightly). A codemod is a script that (1) parses source into this tree, (2) traverses it, typically via a visitor pattern, "call this handler whenever you see a node of type VariableDeclaration", (3) mutates matching nodes (e.g., flip node.kind from to ), and (4) prints the modified tree back to source with a generator that preserves formatting where it can. This is exactly how Babel plugins, ESLint's, and jscodeshift's bulk file migrations all work, the visitor pattern means only the nodes you care about are ever touched; everything else in the tree passes through unchanged. A minimal real Babel plugin looks like:

Prove it. Build a small demo with a "leaky" mode using a plain Map as a cache keyed by object, removing an item from the visible list but never calling map.delete, so the Map's visibly diverges from the list length, next to a "safe" mode using a WeakMap for the same cache plus a FinalizationRegistry that logs when a removed key is actually reclaimed; separately, hand parse three var declarations into a tiny AST, run a visitor that flips every to, and re print the transformed source.

Level 9, Runtime Agnostic Micro Lib.

Capability. Author a small library that behaves identically across Node, Bun, Deno, and the browser, backed by a real type safety contract and honest performance benchmarks.

Concept cluster: portability (avoiding runtime specific globals), the iteration protocol as a target interface (not "Array only"), TypeScript function overloads for type preserving composition, type level tests, as a cross runtime benchmarking primitive, retry with backoff as an async design pattern.

Teaching

A runtime agnostic library is a power strip: it doesn't care whether the plugged in appliance is a lamp or a toaster, only that the plug fits the socket, and the "socket" here is a precisely defined public API and its types, built only from language primitives and well known web platform APIs (performance.now, setTimeout, ) rather than runtime specific globals like process, Deno.env, or Bun.file. Three concerns define a well authored library:
Portability, stick to primitives available everywhere, so the same code runs unmodified in Node, Bun, Deno, or a browser.
Type safety, your published types are a contract with every caller. If a return type accidentally widens (say, from string to ), callers break silently at runtime unless something catches the change at compile time.
Performance guarantees, a benchmark run in the same runtime the library will actually be used in is the only honest way to set a perf budget; exists as a high resolution timer in every one of these runtimes, which is exactly why it's the right primitive to standardize benchmarks on instead of (which floors at 1ms).

Concretely: does left to right function composition; at runtime it's a plain reduce, but the interesting part is purely in the types, one TypeScript overload per arity (1 through 4 steps) lets the compiler infer each step's return type from the previous step's output, with no as casts anywhere. Overloads are compile time only declarations; they generate no runtime code. splits any into arrays of at most size elements using only, critically, it never calls, or, which are Array only members, so it works unmodified over Sets, Maps, and generator sequences. This is runtime agnostic by design: writing against the iteration protocol rather than against Array specifically is what keeps a function maximally composable. implements async retry with exponential back off, each attempt doubles the wait, and per attempt timeouts are implemented as a race between the real promise and a setTimeout backed rejection, deliberately avoiding AbortController so the code stays compatible with environments that lack it.

Type level tests are the mechanism that catches API regressions the moment they happen, not the moment a test suite runs: resolves to a compile error unless A and B are the exact same type (using a distributive conditional trick to distinguish any from a concrete type). These assertions live directly in the library source file so they can never drift out of sync, are checked purely by in CI with no test runner involved, and are erased entirely by the compiler, zero bytes shipped in the output. Finally, a benchmark harness built on warms the engine up first (letting the JIT optimize the hot path, the same monomorphic vs megamorphic concern from Level 7), then measures a tight loop and reports the median rather than the mean, median resists being skewed by a stray GC pause the way a mean would be.

Prove it. Write pipe with per arity TypeScript overloads and confirm (by hovering in an editor) that the inferred return type changes correctly at each step; write chunk and run it unmodified over an array, a Set, and a hand written generator to prove it never assumes Array; add one type test per exported function and confirm fails the build the moment you deliberately widen a return type.

Level 10, TC39 Proposal Pipeline.

Capability. Track a TC39 proposal through its stages and safely use pre stage 4 language features today via a hand written runtime shim and a syntax transform.

Concept cluster: TC39 stages 0, 4, runtime shims for proposed built ins, transforms/transpiler plugins for proposed syntax, an org level polyfill strategy keyed to stage.

Teaching

New JavaScript features don't simply appear, they move through a public committee process with five numbered checkpoints, and understanding those checkpoints is what lets an architect safely use tomorrow's feature today. Stage 0 is just an idea. Stage 1 means the committee has accepted it as worth exploring and a named champion owns it. Stage 2 means the actual spec text is being written. Stage 3 means browser vendors are implementing it and filing bugs against the spec text itself. Stage 4 means two independent implementations have passed the full conformance test suite, the feature is frozen and will ship in the next ECMAScript edition. Picture TC39 as a food safety board for new syntax: a champion proposes a new ingredient, the board runs it through the five checkpoints, and only at "finished" (stage 4) does it ship everywhere, before that, you can still taste it in your own kitchen, but you have to write the recipe yourself.

Two different kinds of "writing the recipe yourself" correspond to two different kinds of proposals:
Runtime shim, used when a proposal defines a new built in (an Observable class, Temporal, Record). You install a class or function matching the spec's interface; it runs in every engine today because it's just ordinary JavaScript. The risk: you're implementing a spec that isn't final, so the shim may need updates as the spec text itself changes underneath you.
Transform (transpiler plugin), used when a proposal introduces new syntax (the pipe operator, decorators, optional chaining before it reached stage 4). The engine's own parser won't even lex a file using unrecognized syntax without crashing, so a Babel/SWC/esbuild plugin acts as a visitor over the AST that matches specific node shapes and rewrites them into equivalent nodes the engine already understands. A pipe operator transform, concretely, parses into a left nested tree, then a generator folds that tree by turning every into recursively, collapsing the whole chain into ordinary nested calls.

An org polyfill strategy turns these two mechanisms into a concrete stage keyed policy: stage 0, 1 proposals are experimental only, never shipped to production, because the spec itself will still change; stage 2, 3 proposals are allowed behind a feature flag paired with a hand rolled shim plus a build transform, with every TC39 meeting's notes reviewed for breaking changes to the spec; stage 4 proposals mean the shim becomes dead code, delete it and rely on the native engine, using a browserslist + combination only for the transition window while some target browsers haven't caught up yet. One notable exception worth calling out: for a proposal like Temporal that has an actively maintained reference implementation polyfill, the right move is using that community polyfill rather than hand rolling your own shim, since it tracks the evolving spec text for you.

Prove it. Implement a stage 1 style Observable class from scratch with map/filter/take operators that are all lazy (nothing runs until is called), demonstrate a synchronous chain where provably stops upstream emission early, and separately build a tiny parse becomes AST becomes generate pipeline that desugars into, confirming the AST always nests left to right.

Glossary.
Primitive, a value type (number, string, boolean, null, undefined, symbol, bigint) copied by value on assignment.
Reference (object), arrays, functions, and plain objects; assignment copies a pointer to shared memory, not the data itself.
Truthy / falsy, JavaScript's implicit boolean coercion; the falsy set is exactly.
Pure transform, a function (like map/filter/reduce) that returns a new value without mutating its input.
Shallow copy, a copy (e.g. via spread ) where top level fields are duplicated but nested objects remain shared references.
Closure, a function bundled with a live reference to the lexical scope it was created in, letting it read/write those variables after the outer function has returned.
Lexical scope, the scope structure determined by where code is physically written, which closures capture.
this (call site binding), for regular functions, determined by how the function is invoked, not where it's defined; arrow functions instead inherit this lexically.
call / apply / bind, built ins for controlling a function's this: call (individual args), apply (args as array), bind (returns a new function with this and leading args locked in)., the internal slot every object carries, pointing to another object or null, walked on every property lookup.
Prototype chain, the sequence of objects visited via during property lookup, ending at null.
Delegation, the inheritance model where lookups are forwarded up the chain rather than properties being copied down., creates an object whose is set directly to proto.
Call stack, the single execution context stack JavaScript's one thread runs on.
Microtask queue, holds Promise continuations and queueMicrotask callbacks; drained completely before the next macrotask.
Macrotask (task) queue, holds setTimeout/setInterval/I/O/UI event callbacks; exactly one is taken per event loop iteration.
Event loop, the algorithm: run sync code, drain all microtasks, take one macrotask, repeat.
Iterator protocol, an iterable exposes; an iterator exposes returning.
Generator ( / yield), a function whose execution can pause at yield and resume later, preserving its stack frame as private state.
Laziness, computing only what's actually demanded by a downstream consumer, never more.
Async generator ( / ), a generator whose returns a Promise, modeling asynchronous streams.
Hoisting, the engine's pre execution pass that registers every binding name in a scope before running any code.
Temporal Dead Zone (TDZ), the window between a let/const binding's hoisting and its initialization, during which access throws.
Proxy / trap, an object wrapper whose handler methods (traps) intercept fundamental operations like property get/set.
Reflect, the companion API providing the default behavior for each Proxy trap, letting a trap augment rather than replace it.
Object.is (SameValue), an equality algorithm where NaN equals itself and does not equal (opposite of on both counts).
Hidden class (shape / map), V8's internal descriptor recording an object's property layout, shared by all objects with identically ordered properties.
Shape transition, the new hidden class created when a property is added to an object after construction.
Inline cache (IC), per call site cache of hidden classes seen, in one of three states: monomorphic (1 shape), polymorphic (2, 4), megamorphic (5+, evicted).
Ignition / TurboFan, V8's bytecode interpreter and its optimizing JIT compiler, respectively.
Deoptimization, TurboFan discarding an optimized compilation and falling back to Ignition when an assumed hidden class turns out wrong.
Reachability, an object is alive to the garbage collector only if some strong reference chain reaches it from a root.
WeakMap / WeakRef / FinalizationRegistry, collections/primitives that hold non preventing (weak) references to objects, enabling automatic cleanup, with FinalizationRegistry firing a callback after collection.
AST (Abstract Syntax Tree), a typed tree representation of parsed source code, following the ESTree node shape.
Codemod / visitor pattern, a script that parses source to an AST, traverses it with type keyed handler functions, mutates matching nodes, and regenerates source.
Runtime agnostic, code built only from language primitives and universal web platform APIs, portable across Node/Bun/Deno/browser.
Type level test, a compile time only assertion that two types are identical, erased at compile with zero runtime cost., a sub millisecond, cross runtime high resolution timer, the standard basis for benchmarks.
TC39 stages (0, 4), the standards committee's proposal pipeline from idea (0) to shipped, conformance tested feature (4).
Shim, a hand written runtime implementation of a proposed built in, used before the engine ships it natively.
Transform (transpiler plugin), an AST level rewrite that desugars proposed syntax into syntax the current engine already understands.


Part 5. Data Transform Playground.

Data transform playground.
JavaScript has two kinds of values, primitives you copy and objects you point at, and three array methods that together cover almost every data transformation problem you'll ever write.

Intuition.

Think of your data as a queue of order tickets on a restaurant counter.
filter is the expediter who tosses tickets that don't meet the evening's criteria (dietary restrictions, out of stock items). The remaining tickets are still exactly the same tickets.
map is the printer that runs every surviving ticket through and stamps extra info on a copy, the original is untouched.
reduce is the accountant at the end of the night who reads every stamped ticket and adds up a single final total.

Now, where it gets interesting: when you hand a ticket to a co worker, do you hand them the actual slip (a reference) or a photocopy (a value copy)? Numbers and strings are photocopies, your copy is independent. Objects are the actual slip, two people holding the same object see each other's changes.

What's actually happening.

Primitives vs references.

JavaScript has two value categories:
Primitives, number, string, boolean, null, undefined, symbol, bigint. Assigned by value: gives b its own copy. Changing b never affects a.
Objects (including arrays, functions), assigned by reference: makes b point at the same object in memory. Mutating b.x also changes a.x because they share one object.

This is why the array methods return new arrays instead of mutating, they respect the principle that a transform should not quietly change the data everyone else is pointing at.

Coercion and truthiness.

JavaScript implicitly converts values to boolean in conditional contexts (if, a filter predicate that returns a value directly). The falsy set is small and fixed:

Everything else, including, is truthy. So keeps every row whose score is non zero, without an explicit check. This is convenient but worth naming explicitly when you use it.

map, filter, reduce.

All three are pure transforms: they do not mutate the source array and they each return a new value.

The spread inside map is the standard way to create a new object that inherits all fields of the old one while overriding specific fields, the original object is untouched.

reduce takes two arguments: a reducer function and an initial value. Without the initial value, it uses the first element, fine for arrays you know are non empty, dangerous otherwise.

Walkthrough.

The playground has three interactive sections that teach the concepts in the order you'd encounter them in real code.

Primitives vs References. Two buttons show the contrast side by side. "b = a (reference)" does a plain object assignment: both a and b point at the same object, so incrementing b.x also increments a.x, both boxes show the new number. "b =.a (copy)" spreads a into a fresh object: only b.x changes. Watch the displayed values diverge or converge.

Raw data table. Five rows, each with an editable score (a number primitive) and a checkbox (a boolean). Changing a score immediately ripples through all three pipeline stages, this shows how the pipeline is a derivation, not a stored copy. The "Truthy?" column evaluates JavaScript's own boolean coercion on the score in real time, so you can see flip to "falsy" the moment you type it.

filter controls. Three modes:
All rows, no filtering, baseline.
item.active === true, explicit boolean equality, unambiguous.
item.score (truthy check), passes the raw number as the predicate return value; rows with are dropped because is falsy. Notice rows with active checked but score still disappear, the filter cares only about score.

map controls. Three modes:
identity, returns all the same values; count unchanged.
score no 2, demonstrates that map returns new objects; the raw table above stays unchanged.
name + status label, transforms a string field, showing string concatenation as a transform.

reduce output. Always sums the scores of whatever map produced. Switch map to "score no 2" and watch the total double. Set filter to "truthy score" and remove all zero score rows; the total drops by the amount those rows contributed.

The animated columns show items entering and leaving as you change modes, making the "subset of the original" mental model concrete.

Tools.
React useState, holds the raw data array and pipeline control selections; every user interaction calls a setter and the pipeline recomputes as a pure derivation in render. Use whenever UI state that drives derived views lives in a single component.
Array.prototype.filter, returns a new array containing only elements for which the predicate returns truthy. Use it instead of a manual for loop + push whenever you want a declarative subset.
Array.prototype.map, returns a new array of the same length where each element is the result of the transform function. Use it to project one shape of data into another without mutating.
Array.prototype.reduce, collapses an array into a single value by repeatedly applying an accumulator function. Use it for sums, groupings, or any fold that doesn't fit map/filter alone.
Spread syntax, creates a shallow copy of an object, letting you override specific fields while keeping the rest. The key word is shallow: nested objects are still references. Use it inside map to produce new objects safely.
Chrome DevTools becomes Console, typeof, Boolean, and vs experiments live here; type, to see coercion in action without leaving the browser.
DevTools becomes Sources becomes Scope panel, set a breakpoint inside a map callback and expand the Scope pane to watch acc, item, and intermediate values evolve step by step; the clearest way to understand reduce's accumulation., prints an array of objects as a formatted table in the console; indispensable when verifying that filter/map produce the shape you expect without logging each item separately.


Part 6. Functions Closures.

Functions & closures.
A closure is a function bundled with the variables it was born next to, it keeps reading and writing them long after the outer function returned. That persistent private memory is the machine behind once, memoize, and debounce.

Intuition.

A closure is a backpack. When you create an inner function, it packs every variable it can currently see into a backpack and carries it everywhere, even after the function that made it has finished and disappeared from the call stack. Nobody else can reach inside that backpack; it's private state that survives between calls.
memoize packs a notebook (a cache). Asked the same question, it reads the answer off the page instead of recomputing.
once packs a used/unused flag plus the saved result. After the first run it flips the flag and just hands back what it already has.
debounce packs a timer handle. Each new call cancels the previous timer and starts a fresh one, like an elevator door that resets every time someone steps in, only closing once the rush stops.

What's actually happening.

A function in JS is a value (first class): it can be stored, passed, and returned. When a function is created, it captures a reference to the variable environment (lexical scope) in which it was defined, not a copy of the values, a live link. That captured environment is the closure. Because the reference keeps the environment reachable, the garbage collector cannot reclaim those variables while the closure lives, which is exactly why the state persists.

this is separate from closures and trips people up: a regular function's this is set by how it's called (the call site); an arrow function has no own this and lexically inherits it. Rest/spread  let these wrappers accept and forward any signature transparently.

Walkthrough.

The PoC implements all three from scratch and shows the source beside a live call log, so each closure's private state is observable., closes over. On each call it builds a key from the arguments, returns the cached value on a hit, or computes once, stores, and returns on a miss. In the demo, square logs "computing" only on a miss: click twice and the second click produces no compute line, proof the cache (the closure's backpack) survived between calls. Caveat made visible: the key is structural, so argument shape matters., closes over and. First call runs fn, stores the result, flips done; every later call short circuits and returns the stored value. The demo's init logs its "ran" line exactly once no matter how many times you click, the flag lives in the closure, not in a re initialized local., closes over. Each call clears the pending timer and schedules a new one ms in the future, so only the final call in a burst actually fires. The demo wires it to an input's onChange: type quickly and the "search fired" line appears once, 500ms after you stop, the timer handle persisting across keystrokes is the whole trick.

The right hand CodeViewer shows the real utils.ts so the abstraction and its implementation sit side by side.

Tools.
TypeScript (generics), keeps each wrapper signature preserving, so is callable exactly like fn; use generics whenever you wrap a function and want its types to pass through.
Map, the memoize cache; reach for it (over a plain object) when keys are dynamic and you want clean // semantics.
lodash (once/memoize/debounce), the production equivalents you'd actually import; this PoC builds them by hand so you know what they do, then in real code you use lodash's battle tested versions.
Chrome DevTools becomes Sources, "Scope" pane, pause inside a closure on a breakpoint and the Closure scope literally lists the captured variables; use it to confirm what a function actually retained (and to spot leaks).
DevTools becomes Memory becomes heap snapshot, closures that capture large objects keep them alive; take a snapshot and look for unexpected retainers when memory grows.
console.log of the cache, the simplest debug: log cache to watch hits vs misses accumulate.

Recognizing these three in real code, caching expensive work, guarding one time setup, taming onChange/scroll/resize floods, is recognizing closures at work.


Part 7. Objects Prototypes.

Objects & prototypes.
Every JavaScript object has a secret pointer to another object, its prototype, and property lookup follows that chain until the property is found or the chain ends at null.

Intuition.

Think of prototype inheritance like a company org chart, but for looking up information. When you ask Rex the dog "can you speak?", Rex first checks his own pockets (own properties). Nothing there. So he asks his manager, DogProto, who has a speak method. Found it.

If DogProto didn't have it either, the search would keep climbing: AnimalProto, then Object.prototype, then dead end (null). This chain of managers is the prototype chain. Objects don't copy methods, they delegate the lookup upward. That's the whole model.

call, apply, and bind are tools for controlling who plays the role of this when a function runs. The function doesn't change; only the context it sees as this is swapped in.

What's actually happening.

Every object stores an internal slot, which points to another object (or null). Property access (obj.method) triggers a lookup: check obj's own properties first, then follow to the next object and repeat, recursively, until found or null is reached. This is specified behavior, not a runtime quirk.

creates a new object whose is set to proto directly, giving you the prototype chain without any constructor ceremony. This is the primitive operation that class desugars to.

this is determined at call time, not definition time (for regular functions). Three built ins let you override the default, calls fn immediately with., same, but accepts args as an array., returns a new function with this and leading args permanently locked in (a closure wrapping the original).

bind is the most interesting: the returned function is itself a closure, it closes over the original function reference and the locked this, so every later call picks up those captured values without re specifying them.

Walkthrough.

The PoC builds a two level inheritance hierarchy  entirely with Object.create, implements myBind from scratch, and provides an interactive chain visualizer.

Chain visualizer, click "dog (Rex)", "animal (Leo)", or to see that object's prototype chain rendered as a left to right node sequence. Green is the instance itself; violet nodes are the prototype links the engine follows on every property access. The chain always terminates at null.

createAnimal / createDog (proto utils.ts), AnimalProto is a plain object with a speak method. DogProto is created via, then given its own speak (overriding Animal's) and a fetch method. createDog calls and stamps own properties (name, breed) onto the result. The instance has zero methods of its own; every method call walks the chain at runtime.

Method lookup, click "animal.speak" to see AnimalProto's generic version run. Click "dog.speak" to see DogProto's override win (the engine finds it on DogProto before reaching AnimalProto). Click "own vs inherited" to see list only name and breed, the methods are not own properties, they're inherited, which is why hasOwnProperty doesn't find them., the implementation closes over original (the function) and partial (pre filled args), returns a bound function. When called later with, bound prepends the partial args and calls. Click the bind button to see the locked and pre filled in action. myCall and myApply are thin wrappers demonstrating the immediate invocation variants.

The right hand CodeViewer shows the complete so you can read the mechanics and the running demo at the same time.

Tools., the lowest level way to set up a prototype chain; use it when you need explicit prototype control without a class declaration., reads the slot at runtime; use it in debugging to confirm an object's chain is what you think.
/ hasOwnProperty, enumerate only own properties (not inherited ones); reach for these whenever you need to tell own from inherited.
Function.prototype.bind, the production version of myBind; use it to lock this for callbacks, event handlers, and partial application.
Function.prototype.call / apply, use call for a known arg list, apply when args arrive as an array (e.g., forwarding a arguments object or a spread).
Chrome DevTools becomes Sources, "Scope" pane, pause inside any method; the Closure and Local sections show the exact this and captured variables the engine sees.
DevTools becomes Console, proto / Object.getPrototypeOf, inspect a live object's chain interactively; obj. proto is non standard but universally supported for quick console inspection.
DevTools becomes Memory becomes heap snapshot, prototype chains are cheap (shared objects), but if you accidentally stamp methods directly onto instances (breaking the shared prototype model) the snapshot reveals the bloat.


Part 8. Event Loop Simulator.

Event loop simulator.
How JavaScript, a single threaded language, runs timers, promises, and your code without ever doing two things at once, and why that produces output orders that surprise almost everyone.

Intuition.

Picture a chef working alone at a pass (the call stack, the one thing actually executing). Orders pile up on two trays. The microtask tray holds little follow ups from the dish just finished, "plate the garnish", the kind of thing born from a Promise resolving. The macrotask tray holds whole new order tickets dropped off by the kitchen's timers and the outside world, setTimeout, a click, network data.

The chef follows one unbreakable rule: never pick up a new order ticket while any follow up remains on the microtask tray. Finish every follow up first, then take exactly one new ticket, then drain follow ups again. That single rule is the entire event loop.

What's actually happening.

JavaScript runs on one thread with one call stack. Synchronous code runs to completion on that stack, nothing else can interleave. Asynchronous work is handed off (to Web APIs / the runtime) and its callbacks are queued, not run immediately.

There are two queues with different priority:
Microtask queue, queueMicrotask, await continuations. After the stack empties, the loop drains the microtask queue completely, including any microtasks those microtasks schedule.
Macrotask (task) queue, setTimeout/setInterval, I/O, UI events, MessageChannel. The loop takes one macrotask per iteration.

The cycle: run sync code becomes stack empties becomes drain all microtasks becomes take one macrotask becomes drain all microtasks again becomes. does not mean "run now"; it means "queue fn as a macrotask," which always sits behind every pending microtask.

Walkthrough.

The PoC steps through one canonical program as a sequence of exact snapshots, call stack, microtask queue, macrotask queue, and console output, so you watch each transition rather than guess it.

Snapshot by snapshot:
main pushed onto the stack and begins.
runs synchronously becomes output: A. The stack is the only place execution happens, so this is immediate.
hands its callback to the timer subsystem. Even at the callback is queued as a macrotask, it cannot jump the line.
queues its callback as a microtask.
runs synchronously becomes output: B.
main returns, the stack is now empty. Only now may the event loop act.
Microtasks drain first, and fully becomes the then callback runs becomes output: C.
Now one macrotask is taken becomes the setTimeout callback runs becomes output: D.
Stack empty, both queues empty. Final output: A B C D.

The surprise this kills: people expect because the setTimeout was written before the promise. The PoC makes the real reason visible, the promise callback is a microtask and microtasks always beat the next macrotask, regardless of source order.

The "Step" button advances one snapshot so you can predict the next state; "Play" auto advances; the queue columns animate items in and out so you see the stack drain trigger the microtask drain, which only then yields to a macrotask.

Tools.
React (state), drives the snapshot stepper; modeling the loop explicitly (vs running real timers) is what lets you freeze and inspect each transition.
queueMicrotask / Promise / setTimeout, the actual scheduling primitives the lesson models; reach for them when you need to defer work to "after the current stack" (microtask) vs "a future task" (macrotask).
Chrome DevTools becomes Performance panel, record a profile to see real tasks vs microtasks on the main thread; use it when something feels janky and you suspect the loop is blocked.
DevTools becomes Performance Monitor, live "JS heap / DOM nodes / layouts per sec"; use it to catch a microtask flood starving rendering.
/ breakpoints in Sources, step a real async program and watch the call stack unwind into queued callbacks; use when output order surprises you.
Node / perf hooks, same loop, server side: measure timer/microtask timing when diagnosing event loop lag.

The same priority governs real frameworks: a state update flushed in a microtask lands before a setTimeout, and a loop that floods queueMicrotask can starve rendering and input, both predictable once you can see the two queues.


Part 9. Iterators Generators.

Iteration & laziness.
A generator is a function that can pause in the middle and hand you a value, then resume exactly where it left off, giving you an infinite or expensive sequence one element at a time, with zero wasted work.

Intuition.

Think of a generator like a vending machine with an infinite supply of items. You walk up, press a button, and exactly one item comes out. The machine does nothing until you press again, it doesn't pre fill a shelf. Compare that to, which would try to fill every slot at once and crash.

A lazy pipeline chains these machines together: a filter machine takes from the source machine, a map machine takes from the filter, and a take machine is the last consumer. The pull travels backward through the chain: take asks map, map asks filter, filter asks range, and only then does range produce one number. Nothing moves without demand.

Async generators are the same idea over time: instead of you then, letting you model a slow stream (network, file, events) with the exact same syntax.

What's actually happening.

JavaScript's iterator protocol is two contracts:
An iterable has a method that returns an iterator.
An iterator has a method that returns., spread, destructuring, and Array.from all call this protocol automatically. A (generator function) is syntactic sugar that implements both contracts: calling it returns a Generator object (which is both iterable and iterator), and each yield statement becomes a suspension point, the engine saves the entire stack frame and returns to whoever called.

Because each suspension preserves the local variables (the generator closes over its own frame), you get persistent state for free, no class, no external variable.

adds await inside the body; now returns a, and handles the promise chain.

Key insight: laziness means doing only what's asked. A filter that rejects the first million values of an infinite sequence does so only when a downstream demands exactly 5 passing values, never more.

Walkthrough.

Panel 1, manual step through

Click "Create generator" and a generator is stored in a React ref. Each click of ".next becomes " calls the generator's method once and logs the returned value. You can click forever because the generator body is an infinite loop with a yield, it only advances when you call. This makes the pause and resume execution tangible: the generator is genuinely suspended between clicks, not pre computing a big array.

Panel 2, lazy pipeline

Clicking "Run" executes three chained generator wrappers over the same infinite rangeGen, skips odd numbers., squares each passing value., pulls exactly k items and returns the array.

The slider controls k. Raise it to 10 and only 10 even squares are ever computed, even though the source is infinite. Lower it to 1 and only one number is ever produced. All three wrappers are generator functions using internally, the pull chain is automatic.

Panel 3, async generator

"Start stream" calls, an that does before each yield. A loop in the handler drives it; each iteration resumes when the await resolves. The log shows values arriving one every 300 ms. "Stop" sets an abort flag that breaks the loop, demonstrating that the consumer controls the pace and can cancel at any point.

Tools.
/ yield, declare a generator; every yield is a suspension point; use for lazy or infinite sequences, stateful iteration, or cooperative multitasking., the hook that makes any object work with, spread, and destructuring; implement it to make custom data structures iterable.
/, the async version; models any push or pull stream (WebSocket messages, paginated API, file chunks) with readable sequential code., generators can receive values back: lets the caller inject data on each resume; used in Redux Saga and similar coroutine based frameworks.
Chrome DevTools becomes Sources, "Scope" pane, pause inside a generator on a breakpoint and "Local" shows the generator's own frame; you can see the loop variable frozen mid loop.
Chrome DevTools becomes Performance panel, if a generator or async loop is blocking the main thread, a long task appears; use it to confirm laziness is actually deferring work, not just restructuring it.
/ spread, the quickest way to materialize a finite iterable into an array; never use on an infinite generator (hangs).
itertools pattern (Python inspired), combining range, map, filter, zip, take as separate lazy combinators is a well known functional style; in production JS/TS the npm package or native Iterator.prototype (TC39 proposal, Stage 3+) provide these.


Part 10. Proxy Reactive State.

Hoisting, TDZ & Proxy Reactive State.
Before your code runs, the engine already knows every name in the scope, and Proxy lets you intercept every property write to build reactivity from first principles.

Intuition.

Hoisting: Imagine a librarian who reads every book title in the room before letting anyone open a book. By the time you ask for a title, the librarian already has the index, but some books are locked in a glass case (TDZ) until they're officially checked out.

Proxy: Think of a hotel concierge standing in front of every guest room. Any time a guest tries to enter or leave, the concierge is called first. You can log it, deny it, forward it, or do all three. A Proxy is that concierge for any JavaScript object.

What's actually happening.

Hoisting.

When the engine enters a scope it does two passes: parse then execute.
function declarations, the entire binding (name + body) is available from the very first line. You can call fnDecl above where it's written.
var, the name is hoisted and set to undefined. Reads above the line return undefined, not a ReferenceError.
let / const, the name is hoisted (it's in the scope's binding record), but it sits in the Temporal Dead Zone (TDZ). Any read or write before the declaration line throws. The TDZ ends the moment execution reaches the let/const line.

The key insight: TDZ is not "not hoisted." The binding exists; it is just intentionally unreadable. That's why the error message says "before initialization," not "not defined."

Proxy & Reflect.

wraps an object. The handler is a plain object whose methods (called traps) intercept operations. Every trap has a corresponding Reflect method that does the default behavior, letting you augment rather than replace.

This is exactly how Vue 3's reactivity system works (minus scheduler batching). Every fires the set trap, which notifies every subscribed component.

vs Object.is vs NaN.
(strict equality, "SameValueZero for switch/Set/Map internal use") has two surprising edge cases: (IEEE 754 rule) and (they collapse).
uses the SameValue algorithm: is true, and is false. Use it when you genuinely need to distinguish (rare, signal processing) or detect NaN without Number.isNaN.
is the safe NaN check, unlike the global isNaN, it does not coerce its argument.

Walkthrough.

The demo has three panels.

Hoisting & TDZ panel, steps through three phases for four bindings (function, var, let, const):
Parse / hoist, function and var immediately have values ( and undefined). let and const show in red, this is the window where access would throw.
Init, execution reaches the declaration line; the TDZ lifts and both let and const now hold undefined.
Assign, the expression runs; all four bindings show their final runtime value. Notice const accepts exactly one assignment, a second would throw.

Use "Step" to advance one phase at a time and predict the next state yourself. "Play" auto advances.

Proxy Reactive Store panel, a real 30 line reactive store built on Proxy:
Typing an item name and clicking "Add" mutates store.state.items directly. The Proxy set trap fires, calls Reflect.set to do the real write, then notifies all subscribers synchronously.
Every React component that subscribed via subscribe re renders with the new snapshot.
The Proxy set trap log on the right records every trap invocation in real time, key name and the serialized value, so you can watch property writes propagate as you interact.
"Apply Discount" writes store.state.discount, triggering another trap and re render.
Notice there is no framework magic: no useState in the store, no, just a Proxy and a Set of callbacks.

=== vs Object.is panel, click any row on mobile to expand the explanation. The table highlights the two cases where the algorithms diverge: NaN and. These matter in practice when writing equality utilities, implementing Array.prototype.includes (which uses SameValueZero), or building a reactive system that needs to skip re renders when the value hasn't truly changed.

Tools.
React useState / useEffect, used only for the UI snapshot; the store itself is plain JS, proving Proxy reactivity is framework agnostic.
Proxy / Reflect, the mechanism taught here. Reach for Proxy when you need to intercept property access/mutation transparently (reactive state, validation, logging, access control). Always pair with Reflect to preserve default semantics.
Object.is, use instead of inside equality utilities or memoization checks where NaN identity or 0 distinction matters.
Number.isNaN, safe NaN guard; unlike isNaN, it does not coerce strings.
structuredClone, used here to snapshot the Proxy target so React holds an immutable copy; use whenever you need a deep clone without a library.
Chrome DevTools becomes Sources panel, "Pause on exceptions", trigger TDZ by accessing let before its declaration; the debugger stops at the throw with the binding in scope so you can inspect the TDZ state.
Chrome DevTools becomes Console, evaluate and directly to see the SameValue vs SameValueZero difference live.
DevTools becomes Performance panel, if a Proxy subscriber list grows large (e.g., hundreds of fine grained subscriptions), profile the set trap cost; coarse subscriptions + diffing is usually faster at scale.
Proxy + has trap, in operator also trappable; useful for building safe sandboxes that report "property not found" instead of throwing.


Part 11. Ic Hidden Classes.

Engine model: inline caches & hidden classes.
V8 secretly classifies every object you create, and whether your code is blindingly fast or silently slow comes down to whether that classification is stable.

Intuition.

Imagine a librarian who hands out books. On day one she sees only one type of request, "the book on shelf 4, position 2", so she memorizes that exact route and gets there instantly. That's the monomorphic case.

Then patrons start asking for books from 3 different shelving systems. She adapts, she keeps a small cheat sheet for each system and is still fast. That's polymorphic.

Then 20 different systems start coming in. She gives up keeping a cheat sheet and has to stop and look up the layout every single time. That's megamorphic, and it costs real time.

The librarian is V8's inline cache (IC). The shelving system is the object's hidden class (also called a shape or map).

What's actually happening.

Hidden classes (shapes / maps).

When you write, V8 doesn't store those properties in a hash table. Instead it assigns the object a hidden class, an internal descriptor that says "x is at byte offset 8, y is at byte offset 16." Reads become direct memory loads, not hash lookups.

Two objects are the same hidden class if and only if they have the same properties added in the same order. and share a hidden class; and do not.

Adding a property after construction creates a shape transition: V8 creates a new hidden class C1 and transitions the object from. Any compiled code that assumed C0 is now wrong.

The inline cache (IC).

Every property access site (obj.x) in your code has an IC attached. The IC records the hidden class(es) it has seen and the matching byte offset. The first access "misses" (slow path); afterward V8 patches in a fast lookup:
Monomorphic, 1 shape seen. A direct memory offset load. TurboFan can compile this to a single machine instruction.
Polymorphic, 2, 4 shapes. V8 keeps a small dispatch table. Still compiled, but adds a branch per shape.
Megamorphic, 5+ shapes. The IC is evicted. Every access falls back to the generic runtime hash table lookup. TurboFan bails out (deoptimizes) any compiled function that hits this site.

Ignition and TurboFan.

V8 has two execution tiers:
Ignition, the bytecode interpreter. All code starts here.
TurboFan, the optimizing JIT. For hot loops, V8 compiles to machine code using the IC feedback it has gathered: "this call site has always seen shape C0, so assume that and skip the check."

When an assumption breaks (new shape shows up), TurboFan triggers a deoptimization: the frame is thrown back to Ignition and the IC is reset. Enough deopts and performance craters.

Walkthrough.

The PoC runs three microbenchmarks, each doing 500,000 property reads, and charts the results live in your browser.

Monomorphic: 1,000 objects are all created as. Every read at the hot call site sees the same hidden class becomes IC hits every time. TurboFan compiles a direct offset load.

Polymorphic: Objects cycle through 4 shapes (, ). The IC keeps a dispatch table for all 4. Slower than mono, but still compiled.

Megamorphic: Objects have 20 distinct shapes (each gets a unique extra key z0.z19). The IC is overwhelmed and evicted. Every read pays a runtime hash lookup. TurboFan bails out.

The bar chart makes the cost differential visible at a glance, monomorphic is typically 2, 5 no faster than megamorphic on V8.

The shape mutation demo below the chart shows a subtler trap: building and then adding y after construction. Even though the final shape is the same as, V8 generates a shape transition for every object, leading to a different hidden class and polluting the IC at every call site that reads these objects. The "stable shape" version (both props at construction) wins cleanly.

The three concept cards summarize when each IC mode occurs and the practical fix:
Monomorphic becomes build all properties upfront, keep object shapes consistent.
Polymorphic becomes acceptable for union typed data (e.g. API responses with optional fields), but keep to 4 shapes per call site.
Megamorphic becomes avoid mixing 5+ shapes at one hot read site; prefer homogeneous arrays over heterogeneous ones in tight loops.

Tools.
React (useState / useCallback), drives the benchmark UI; each call is a plain synchronous function that captures a wall clock duration via., sub millisecond wall clock timer. The right tool for microbenchmarks in both browser and Node; avoids the 1ms floor of.
Chrome DevTools becomes Performance panel, record while clicking "Run benchmarks" and look at the flame chart; megamorphic code shows up as wider "IC Miss" slices and more time in runtime stubs.
(V8 natives syntax), run Node with and call this to assert two objects share a hidden class in unit tests or micro experiments.
/, V8 natives to force TurboFan and inspect whether a function is optimized, deoptimized, or never optimized; indispensable for writing IC experiments., prints every IC state change to stdout; use it to verify that your hot function stays monomorphic after a warmup run., logs every deoptimization with a reason ("wrong map", "insufficient type feedback", etc.); first step when a function that should be fast isn't.
Chrome DevTools becomes Memory panel becomes Heap snapshot, shows object counts by constructor/shape; use it to detect shape explosion (hundreds of hidden classes where you expect one).
+, V8 CPU profiler output; look for (optimized) vs (not optimized) annotations next to hot functions in the tick profile.


Part 12. Memory Leak Ast.

Memory & AST explorer.
How JavaScript objects live and die in memory, and how a codemod walks the parse tree to transform source code the same way your editor's "rename symbol" does.

Intuition.

Memory half. Imagine a cloakroom where you hand in your coat (an object) and get a ticket (a reference). A Map is like a second attendant who also keeps a copy of your coat number. Even after you throw away your ticket, that attendant's copy means the coat can never be retrieved or discarded. A WeakMap is an attendant who writes your number in pencil: the moment you discard your ticket, they erase their note too, the coat can finally be collected.

AST half. Every JavaScript file is really just a tree of labeled boxes: "this is a VariableDeclaration with containing a VariableDeclarator named x whose initializer is ". A codemod is a program that opens every VariableDeclaration box, checks whether the kind label reads, and if so relabels it. It never searches text, it navigates the tree. That's why it handles edge cases that a regex rewrite misses.

What's actually happening.

Memory lifecycle and GC.

JavaScript is garbage collected: the engine periodically finds objects that are no longer reachable from any root (global, stack frame, closure) and frees them. "Reachable" means there is some strong reference keeping them alive., the Map holds a strong reference to every key. If you store DOM nodes or user object instances as keys and forget to call when you're done, those objects can never be reclaimed even if every other part of the program has forgotten about them. This is the classic listener/cache leak., holds only a weak reference to the key. The GC is free to collect the key (and its associated value disappears automatically) the moment no strong reference to that key exists anywhere else. You cannot iterate a WeakMap or ask its size, that's the trade off for automatic cleanup., lets you hold a weak reference to any object and dereference it with (returns undefined if already collected). Useful for caches where a stale miss is acceptable.
FinalizationRegistry, registers a callback that fires after a target object is collected. It is not guaranteed to fire immediately or at all (the spec allows it), but in practice V8 and SpiderMonkey do fire it, useful for debugging and for releasing external (non GC) resources.

The AST and codemods.

Parsing turns text into an Abstract Syntax Tree (AST): a JavaScript object graph where every construct in the language is a typed node. The standard shape is the ESTree spec; Babel extends it slightly.

A codemod is a script that:
Parses the source into an AST (Babel's, acorn, etc.).
Traverses the tree, typically with a visitor pattern: "call this function whenever you see a VariableDeclaration node".
Mutates matching nodes (change node.kind from to ).
Prints the modified AST back to source using a code generator  that preserves formatting where possible.

This is exactly how Babel plugins work, how ESLint applies, and how jscodeshift bulk migrates thousands of files. The visitor pattern means you only touch the nodes you care about, the rest of the tree passes through unchanged.

Walkthrough.

The demo has two tabs.

Tab 1, Memory Leak & WeakMap.

Map (leaks) mode. Every "Add item" creates a plain object as a cache key, calls, and adds the item to the UI list. When you hit the trash icon, the item is removed from the UI array, but the Map entry is deliberately not deleted (simulating a real bug: you forgot to clean up). The red counter shows the Map size growing past the visible item count. Every removed item is a leaked object: the Map holds a reference the GC cannot break.

WeakMap (safe) mode. Same flow, but the cache is a WeakMap. When you remove an item, the keyRefs map (which held the last strong reference) drops it. Now nothing strong references the key object, so the GC is free to collect it. A FinalizationRegistry callback fires asynchronously and logs the reclamation event in the green log panel. Note: GC is non deterministic, the log may appear seconds later, or you may need to trigger GC manually in DevTools.

Key insight: the bug in Map mode is invisible in the UI. The list looks fine. The leak is only visible through a heap snapshot or by watching the Map's, exactly the situation that bites production apps.

Tab 2, AST / Codemod.

Before view. Shows three var declarations. Below the code, every parsed VariableDeclaration node is shown as a collapsible tree entry. Click one to expand it and see its kind, id.name, and init fields, the exact shape would produce.

After (transformed) view. The codemod has walked the node list and set on every node where. The re printed code shows const highlighted in green. The AST panel updates to match: every kind now reads. This is the before/after diff you'd see running jscodeshift on a real file.

What a real Babel plugin looks like:

The PoC's hand rolled parser produces the same logical tree, just without Babel's full grammar.

Tools.
WeakMap, a built in JS collection with weak keys; use it whenever you need to associate data with an object but must not prevent GC (event listener metadata, per instance caches, private class fields polyfill).
WeakRef, hold a weak pointer to an object and dereference it on demand; use for optional caches where a miss is acceptable rather than a leak.
FinalizationRegistry, register a cleanup callback that fires after an object is reclaimed; use for releasing external (C++/WASM/native) resources tied to a JS object, or for debugging leak fixes.
Map vs WeakMap, Map is enumerable and sized, suitable for data you own; WeakMap is non enumerable and auto cleaning, suitable for metadata keyed on objects you don't own.
Chrome DevTools becomes Memory panel, take heap snapshots before and after a suspected leak; sort by "Retained size" to find objects keeping large subgraphs alive; compare two snapshots to see what was allocated but not freed.
DevTools becomes Memory becomes Allocation timeline, records every allocation over time; spikes that never come down are leaks., parses JavaScript/TypeScript source into an ESTree compatible AST; use it as the first step of any codemod or static analysis tool., visitor pattern tree walker; call it with a map of node type becomes handler function; the canonical way to navigate and mutate a Babel AST., prints a (possibly modified) Babel AST back to source code; preserves comments and formatting where possible.
jscodeshift, Facebook's codemod runner that wraps +; run it over thousands of files with first to preview changes without writing.
AST Explorer (astexplorer.net), paste any JS/TS/CSS source and see the live AST; indispensable when writing a codemod, use it to find the exact node type and field names to target.
ESLint rules with, each auto fixable ESLint rule is a lightweight codemod; study their source to learn visitor patterns for common transforms.


Part 13. Runtime Agnostic Lib.

Runtime agnostic micro lib.
Authoring a shared library means writing code that survives in every runtime it lands in, ships a type surface that makes regressions impossible, and comes with benchmarks that prove it stays fast, all without leaking implementation details into the public API.

Intuition.

Imagine a power strip. You don't care whether the appliance plugged into it is a lamp, a phone charger, or a toaster, as long as the plug fits the socket, it works. A runtime agnostic library is the same: it defines a precise socket shape (the public API and its types), then runs in any runtime that speaks that shape, Node, Bun, Deno, or a browser.

The three problems every well authored library solves:
Portability, avoid runtime specific globals (process, Deno.env, Bun.file). Stick to language primitives and well known web platform APIs (performance.now, setTimeout, ).
Type safety, your types are a contract. If a function's return type accidentally widens from string to, callers break silently. Type level tests catch this at compile time, not at runtime.
Performance guarantees, a benchmark that runs in the same runtime the library will be used in is the only honest way to set a perf budget. exists in all of them.

What's actually happening., left to right function composition using TypeScript overloads. The trick is writing one overload per arity (1 through 4 steps shown here) so TypeScript can infer the return type of each step from the previous one without a cast. The runtime implementation is a plain reduce. Overloads don't exist at runtime, they're compile time declarations only., splits any into arrays of at most size elements using only. Because it never calls, or, Array only methods, it accepts Sets, Maps, generator sequences, and anything else that implements the iteration protocol. Runtime agnostic by design, not by accident., async retry with exponential back off. Each attempt doubles the wait. Per attempt timeouts use a race between the real promise and a setTimeout backed rejection, no AbortController needed, which keeps it compatible with environments that don't have it., the canonical type level test pattern. resolves to true only when A and B are the exact same type (it uses a distributive conditional trick to distinguish any from concrete types). is satisfied; is a compile error. The assertions live in lib.ts and are erased entirely by the TypeScript compiler, zero bytes in the output.

bench.ts, a micro benchmark harness built on, which every modern runtime exposes as a global. It warms up the engine (lets the JIT optimize), then measures a tight loop and reports the median in microseconds. Median is better than mean for benchmark results because a few GC pauses won't skew it.

Walkthrough.

The demo has five tabs, each exercising a different facet of the library.

pipe tab, enter any string, then click "Run pipe." Each of the four steps is logged with its input and output, so you can see exactly how the value transforms at each stage. The important part is the TypeScript in lib.ts: hover over any pipe call in an editor and you'll see the inferred return type change at each step. That's the overloads doing work.

chunk tab, enter a comma separated list of numbers and a chunk size. Errors surface immediately (non numeric input, size 1). The output shows each chunk as a bracketed group. Try changing the size from 3 to 1 or to a number larger than the list, you'll see a single element chunk and a single group respectively. These are the edge cases the implementation handles.

retry tab, set "Fail first N attempts" and "Max attempts," then click Run. A simulated async task fails the first N attempts and succeeds on the next. Each attempt appears in a timeline with its wall clock timestamp, so you can see the exponential back off gaps grow: 200ms, 400ms, 800ms. If, every attempt fails and the promise rejects, shown as an all red timeline.

Benchmarks tab, click "Run benchmarks" to measure pipe (number pipeline vs string pipeline) and chunk (array input vs Set input vs a hand rolled baseline). The baseline confirms that chunk's abstraction cost is negligible, it's essentially the same loop. Results show both ops/sec and µs/op, with a bar chart for at a glance comparison. Results vary by machine and browser JIT state; refresh and re run to see variance.

Type tests tab, shows the assertions embedded in lib.ts, with a simulated failure case commented out. The key insight: these don't run at runtime. If you rename a return type in lib.ts, tsc catches it immediately without any test runner.

Tools.
TypeScript overloads, write one overload signature per call shape (no implementation type exposed), then a single implementation. Overloads let pipe's return type thread through each step without. Use when a function's output type depends on its input type(s).
type tests, catch API regressions at compile time. Add them to the library file itself so they're always in sync. Run with in CI, no test runner needed., the cross runtime high resolution timer. Available in browsers, Node (≥ 16 as a global), Bun, and Deno. Use it instead of when sub millisecond precision matters or when measuring short loops.
Iteration protocol, anything that implements works: arrays, strings, Sets, Maps, generator functions. Write your library against the protocol, not against Array, to keep it maximally composable., compile check without producing output files. Ideal for CI type check and type test runs. Add to your package.json as a typecheck script.
Chrome DevTools becomes Performance panel, record a benchmark run to see where time actually goes (JS evaluation, GC pauses, JIT deoptimizations). Look for red "Long task" bars that shouldn't exist.
Chrome DevTools becomes Sources becomes Scope pane, set a breakpoint inside retry's closure and inspect attempts, baseDelayMs, and lastError live. Confirms the closure state you designed.
Node.js +, force a GC cycle before each benchmark iteration to get stable timings in Node. Not needed in the browser where DevTools controls GC.
/ mitata, production benchmark libraries; they handle warm up, outlier trimming, and statistical confidence intervals for you. The hand rolled harness in bench.ts is educational; reach for a library in production.
publint, a CLI tool that validates your package.json exports map, ensuring the published surface matches what bundlers and runtimes can actually resolve. Run it before every release.


Part 14. Tc39 Proposal Pipeline.

TC39 Proposal Pipeline.
JavaScript's future features don't appear from nowhere, they move through a public committee process, and architects who understand that process can safely use tomorrow's syntax today via a transform + a runtime shim.

Intuition.

Think of TC39 like a food safety board for new JavaScript syntax. A chef (a language champion) proposes a new ingredient (a feature). The board runs it through five numbered checkpoints, is it useful? Is the design solid? Do browser vendors agree? Only at checkpoint 4 ("finished") does the ingredient ship everywhere. Before that, you can still taste it in your own kitchen, but you need your own prep work: you write the recipe yourself (a runtime shim) and you teach your oven to understand the new notation (a transform).

That's all this PoC is:
Shim: A hand rolled Observable class that gives the browser the runtime behaviour of a stage 1 proposal.
Transform: A tiny parse becomes AST becomes generate pipeline that desugars the pipe operator (stage 2 proposal) into normal nested function calls, exactly what Babel does with.
Strategy table: A per stage policy for when your org ships a shim, when it relies on a community polyfill, and when it safely deletes all of that because the native engine caught up.

What's actually happening.

TC39 stages (0, 4). A proposal at stage 0 is just an idea. Stage 1 means the committee accepted it as worth exploring and a champion owns it. Stage 2 means the spec text is being written. Stage 3 means browser vendors are implementing it and filing bugs against the spec. Stage 4 means two independent implementations passed the conformance suite, the feature is frozen and will appear in the next ECMAScript edition.

Runtime shim. When a proposal defines a new built in (like Observable, Temporal, or Record), the shim is a class or function you install globally (or import explicitly) that matches the spec's interface. It runs in every engine today because it's just ordinary JavaScript. The risk: you're implementing a spec that isn't final, so you may need to update the shim as the spec evolves.

Transform (transpiler plugin). When a proposal introduces new syntax (like, optional chaining before it was stage 4, decorators), the engine's parser won't even lex the file without crashing. A Babel plugin (or a SWC/esbuild plugin) is a visitor over the AST: it matches certain node shapes and rewrites them into equivalent nodes the engine already understands. The pipeline here is deliberately simplified but structurally identical.

Org polyfill strategy. The policy an org writes determines when each of these is safe to use:
Stage 0, 1: experimental only, never in production (spec will change).
Stage 2, 3: allowed behind a feature flag with a hand rolled shim + a build transform; review every TC39 meeting's notes for breaking changes.
Stage 4: the shim becomes dead code, delete it and rely on the engine. Use a browserslist + core js for the transition window.

Walkthrough.

Observable tab, The Observable class in pipeline.ts implements the stage 1 TC39 Observable spec precisely: a subscriber function, a guarded Observer (drops calls after complete/error/unsubscribe), and three operators (map, filter, take) that each return a new Observable without running anything yet (lazy). Two live demos:
Sync (filter + map + take): emits synchronously; chains lazily; pulls the values. Watch the log, only three next lines appear and then complete, proving take stopped the chain early.
Async (interval): wraps setInterval, nothing ticks until. The "unsubscribe" button calls clearInterval via the teardown function returned from the subscriber, proving the subscription lifecycle contract. The complete event fires automatically after 5 values because closes the chain.

Transform tab, Type or click an example with syntax. Three panels update live:
Source, your raw input string.
AST (JSON), the recursive tree the parse function built. The tree always nests left to right: parses as.
Generated, generate folds the tree: becomes recursively, so the pipe chain collapses into. That's exactly the output a Babel plugin emits; the only difference is Babel operates on a real Babel AST with.

Edge cases: changing the input in the textarea re runs the pipeline on every keystroke. If you type malformed syntax (no identifiers), the catch block surfaces "parse error" in the Generated panel instead of crashing.

Polyfill strategy tab, A reference table mapping five real proposals to their current TC39 stage and the org action each stage implies. The colour coded stage badges (orange = early, green = finished) give the policy at a glance. The note row for Temporal calls out using the community polyfill  rather than hand rolling, because that proposal has a reference implementation that tracks the spec.

Source tab, The full pipeline.ts side by side, so the shim and the transform sit next to each other. Notice that both fit in one file: the Observable runtime prototype is 80 lines; the parse/generate pipeline is 30. Real Babel plugins are more elaborate but structurally the same, a visitor over a tree, emitting new nodes.

Tools.
TC39 proposals repo (github.com/tc39/proposals), the canonical list of every proposal at every stage, with champion names and links to spec text; use it to audit what your org is relying on and whether the spec has moved.
Babel plugin handbook, documents path, types, scope, state, the four objects you touch inside every Babel visitor; use when writing or debugging a custom transform.
+, parse real JS/TS to a full Babel AST and print it back; use + together to inspect the exact node shapes your plugin must match.
AST Explorer (astexplorer.net), paste any JS snippet, select your parser (babel, acorn, swc), and see the live AST; the fastest way to figure out what node type to target in a visitor.
core js + browserslist, the production polyfill pipeline; browserslist declares your browser targets, maps that to the exact set of polyfills needed; use or to wire them together automatically.
Chrome DevTools becomes Sources panel, load a page that uses a shim and set a breakpoint inside your Observable's subscribe; the call stack reveals each lazy operator's closure chain and teardown path.
Chrome DevTools becomes Performance panel, record a sequence of interval subscriptions and unsubscriptions; a missing clearInterval teardown appears as a setInterval fire after you expected silence, catch subscription leaks before they reach production.
console.log of the AST, the simplest way to debug a transform: from inside parse or a Babel visitor's enter hook; confirms you matched the right node before you start rewriting it.


Part 15. Debug.

JavaScript Fundamentals: Debugging at Staff Level.
The playbook for when the single threaded runtime lies to you, bugs that live in queue ordering, captured scope, hidden class churn, and retained heap, where the source reads correct and the behavior is wrong anyway.

The defining feature of JavaScript bugs at this layer is that the source code is usually innocent. The reordering happened in the event loop, the wrong value was captured by a closure, the slowdown came from a shape transition the engine made behind your back, the leak is a reference you can no longer see. Staff level debugging here is less about reading code line by line and more about knowing which invisible mechanism is misbehaving and which instrument makes it visible. This playbook is the ordered, opinionated version of that judgment.

How this layer fails.

The characteristic failure modes of JavaScript fundamentals cluster into six families. Naming them is half the battle, because each points at a different instrument.
Value/reference confusion. "My object changed when I didn't touch it." A shared reference was mutated through a second name, or a spread copy was assumed to be deep when it's shallow, the nested object is still shared. The symptom appears far from the cause, in whatever code holds the other reference.
Coercion and truthiness surprises. A silently drops rows whose score is exactly; a comparison coerces two unlike types into a spurious match; Number.isNaN vs. global isNaN disagree. The code runs without error and produces subtly wrong data.
Closure capture bugs. A handler created in a loop all sees the same final value; a memoize returns a stale entry because its structural key collided; state that should be private leaked or state that should persist got recreated. The captured environment isn't what the author pictured.
Event loop ordering bugs. Output arrives in an order the author didn't expect because they reasoned from source order instead of queue priority; a "runs late" (it can't jump a pending microtask); a flood of microtasks starves rendering and input entirely.
this binding and prototype bugs. this is undefined or the wrong object because the call site changed; a method "disappeared" because it's inherited (not own) and something walked own properties only; an override didn't take because the shadowing property is in the wrong link of the chain.
Engine level pathologies. Code that's correct but slow: a hot read site gone megamorphic, a function that deoptimizes every call, an object built incrementally so every instance triggers a shape transition. And its sibling, the memory leak: a strong reference (a Map key, an un removed listener, a detached DOM node) keeps objects alive with nothing on screen.

The triage sequence, the first 15 minutes.

Order matters because each step either eliminates a whole family or hands you the instrument for the next. Do them in this sequence and resist skipping ahead.
Reproduce deterministically, and pin down whether it's ordering dependent. First question: does it fail the same way every run, or does the failure move? A stable failure is a logic/reference/binding bug, attack it with a breakpoint. A failure whose timing shifts run to run points immediately at the event loop or a race, and changes every downstream tool choice. You establish this before anything else because it splits the entire problem space in two.
Read the exact error and its stack, including async frames. JavaScript's error messages are precise and worth taking literally. is a TDZ hit, not an undefined variable, the binding exists, you read it too early. names the missing initial value exactly. Turn on async stack traces so a stack that crosses an await still shows the originating frame. The message often collapses the whole investigation to one line.
Localize to the smallest failing surface. Before reaching for heavy instruments, cut the reproduction down. Can you trigger it in a scratch file with three objects instead of the whole app? This is cheap, and it's the precondition for every localization strategy below, a minimal repro is what makes bisection fast.
Choose the instrument the symptom names. Now, and only now, pick from the tools panel: ordering surprise becomes hand traced queues; wrong captured value becomes Scope pane; climbing memory becomes heap snapshot; correct but slow becomes profiler then V8 tracing. Reaching for a tool before steps 1, 3 is how engineers spend an hour profiling a bug that a one line stack read would have solved.

The why of this order: steps 1 and 2 are nearly free and each can end the investigation outright; step 3 makes every later tool an order of magnitude faster; step 4 spends the expensive instrument only after the problem is already cornered.

Localizing the fault.

The universal move is bisection, halve the search space, but what you bisect is domain specific here.
Bisect the pipeline stage (data bugs). For a wrong data bug through a chain (Level 1), log or breakpoint at each stage boundary and find the first stage where the data is already wrong. A row that's missing after filter is a predicate/truthiness bug; a row that's present but mangled after map is a transform bug; a wrong total after reduce is an accumulator or missing initial value bug. You never debug the whole pipeline at once.
Bisect the timeline (ordering bugs). For an event loop bug, insert labeled logs and reconstruct the three queue state at each label (Level 4). The first point where the actual order diverges from your predicted order is where a callback landed on the queue you didn't expect. Ask at that point: is this a microtask (, await) or a macrotask (setTimeout, I/O)? The answer localizes it.
Bisect the scope chain (closure/this bugs). Breakpoint inside the misbehaving function and read the Scope pane's Closure section. Compare what it actually captured against what you expected, the divergence is the bug. For a this bug, check the call site, not the definition: this is bound by how the function was invoked.
Bisect the prototype chain (lookup bugs). When a property is wrong or missing, walk the chain explicitly with Object.getPrototypeOf and hasOwnProperty at each link. The property is either shadowed in a nearer link than you thought or lives in a farther link than a hasOwnProperty based check will reach.
Bisect the object graph (leaks). Three snapshot comparison, then read the retainer path backwards from the leaked object to the GC root. That chain is the bisection, each hop toward the root narrows the culprit until you reach the one reference you forgot to release.
Bisect the shape population (perf bugs). For a suspected megamorphic site, reduce the variety of object shapes feeding it and re measure. If constraining to one shape restores speed, you've localized to an IC state problem (Level 7), and the fix is to homogenize the shapes or build them up front.

The hard bugs.

The classic nightmares of this domain, and how a staff engineer corners each.
Microtask starvation. A recursive queueMicrotask or an unbounded promise chain keeps the microtask queue perpetually non empty, so the loop never reaches the macrotask queue, rendering and input freeze, but no error fires and no single stack looks pathological. Corner it in the Performance panel: the tell is a solid stretch of main thread work with no paint or input events wedged behind it. The fix is to yield to a macrotask (schedule the continuation as a task, not a microtask) so the loop can drain UI work between batches.
The loop closure classic and its modern cousins. Historically, in a loop captured one shared binding so every deferred callback saw the final i. let fixed the textbook case by giving each iteration its own binding, but the shape of the bug survives anywhere a closure captures a mutable variable that changes after capture. Corner it by reading the Closure scope at the moment the callback fires and confirming whether it sees a per iteration binding or a shared one.
The invisible leak. Objects accumulate with nothing on screen to explain it, a Map keyed by object with a forgotten delete, an event listener never removed, a detached DOM subtree still referenced by a closure. It's a heisenbug of scale: fine in a quick manual test, fatal after hours of real use. Corner it by watching a metric that outlives the UI, a Map's, or the heap snapshot diff, never by staring at the source, where the leak is genuinely not visible. Confirm the fix the same way: after switching to WeakMap, the three snapshot diff must show the objects gone, and a FinalizationRegistry log is your proof they were reclaimed.
The silent deopt / megamorphic hot path. Correct code, suddenly slow, with nothing in the algorithm to blame. A read site started seeing a fifth object shape and the IC evicted; or objects built field by field trigger a shape transition per instance, and TurboFan keeps deoptimizing. Corner it by profiling to confirm the hot function, then to catch the repeating bail out, then reduce shape variety and re measure. The bug is real but lives one layer below the source.
The equality edge case. breaks a "did this value change?" guard so an update fires forever or never; collapses two values you needed to distinguish; global returns true because it coerces first. These produce logic that's wrong only on specific values, so they hide until that value appears. Corner it by testing the guard against exactly NaN, and a coercible string, and reach for Object.is / Number.isNaN where the edge case is the point.

False trails.

Symptoms in this domain that reliably send people at the wrong cause:
" runs late, the timer is broken." It isn't. Zero delay means "queue as a macrotask," which always sits behind every pending microtask. The false trail is blaming the timer or the delay value; the real cause is queue priority. Reasoning from source order instead of queue priority is the single most common misdiagnosis at Level 4.
"The object changed, so the code that changed it is buggy." Often the mutating code is correct, the bug is that two names point at one shared object (a reference aliased, or a shallow spread that left a nested object shared). Chasing the mutation site wastes time; the fix is upstream where the sharing was introduced.
"filter dropped a valid row, so my filter logic is wrong." Frequently the logic is fine and truthiness is the culprit: a bare predicate drops rows where score is exactly. The false trail is rewriting the condition; the real fix is testing existence explicitly rather than truthiness.
"The method is undefined, so it wasn't defined." On a prototype based object, inherited methods are not own properties, a check that only inspects own properties (or an accidental own property shadow) makes a perfectly present method look missing. Chasing the definition is the wrong trail; walk the chain.
"The microbenchmark says X is faster, ship it." A function that wins in isolation, where the JIT makes optimistic monomorphic assumptions, can lose in production under polymorphic real data. Trusting the microbenchmark as a verdict rather than a lower bound is a false trail that ships a regression.
"Memory went up, so the last feature leaks." Heap can grow legitimately (caches filling, the GC simply not having run yet). The false trail is attribution by recency; the real answer is a three snapshot diff showing what's retained across the suspect cycle, not merely what allocated.

When to stop debugging.

Root causing is a cost, and a staff engineer knows when to stop paying it and stabilize instead.

Stop root causing and mitigate first when: the bug is actively degrading users (a leak crashing tabs, a starvation freezing input) and you have a cheaper lever than the full fix, cap the cache, bound the promise chain, feature flag the offending path off. Stop and roll back when the failure arrived with a recent deploy and the blast radius is growing faster than your understanding; a clean revert buys you the calm to root cause in a branch instead of in production. The judgment is simple: if the time to understand exceeds the time to stabilize, stabilize.

But stabilizing without preserving evidence just guarantees the bug returns unexplained. Before you mitigate:
Capture a heap snapshot of the leaking state, it's the only record of the retainer chain, and it's gone the moment you restart the process.
Save a Performance recording of the jank or starvation; the flame chart can't be reconstructed after you've deployed the fix.
Record the exact reproduction and the failing input values, especially for equality/coercion edge cases, where the bug only appears for specific values (NaN, a particular object shape) you may not stumble on again.
Note the engine and version. V8 optimization behavior is version bound; a deopt reproduced today may not reproduce after an engine upgrade, so the version is part of the evidence.

Then mitigate. Root cause from the captured evidence, land the real fix, and only then remove the mitigation, in that order, so users are never the ones absorbing your investigation.

See also.
Tools, the instrument panel these triage moves reach for.
Full ladder overview, the ten level concept map this playbook debugs (this guide has no separate concepts.md; the ladder lesson is the conceptual index). Jump to the level a bug lives in: Level 4 event loop, Level 7 inline caches & hidden classes, Level 8 memory & AST./event loop and schedulers/ index.md, the scheduling model behind every ordering and starvation bug here./garbage collection/ index.md, reachability and collection, the substrate of the leak playbook./profiling benchmarking/ index.md, the measurement discipline for the correct but slow class of bug.


Part 16. Tools.

JavaScript Fundamentals: Tools.
The staff engineer's instrument panel for the single threaded runtime, the tools that let you see the call stack, the two queues, the hidden classes, and the retained heap that the language itself keeps invisible.

Most JavaScript bugs are invisible in the source. The event loop reorders your code, the engine silently recompiles your objects into fixed shape records, and a forgotten Map key holds a megabyte of DOM alive with nothing on screen to show for it. The tools below exist to make those hidden layers observable. A junior reaches for console.log; a staff engineer reaches for the instrument that turns an invisible mechanism, queue priority, shape transitions, retainer chains, into something on a screen you can point at.

The toolbox at a glance.

Core tools, deeply.

The inspector: Console, breakpoints, and the Scope pane.

What it is. The debugger built into Chrome/Edge DevTools and reachable in Node via (or to pause on the first line). It halts execution on a breakpoint and shows you the live call stack plus, crucially, the Scope pane, which lists the actual closed over variables for the paused frame.

How a staff engineer actually uses it. The tutorial usage is "set a breakpoint, read a variable." The real usage for this domain is reading the Scope pane's Closure section to answer the question the source can't: what did this function's backpack actually capture (Level 2)? When a memoize returns stale results or a loop created handler all sees the same value, you don't reason about it, you pause inside the inner function and read the Closure scope directly. The engine tells you exactly which environment record it captured. The same pane resolves every this binding argument from Level 3: pause inside the function and read this in the Local scope rather than debating what the call site did.

One power move. Set a conditional breakpoint (or logpoint) instead of editing source with a console.log. Right click the gutter, add a condition like, and the debugger only stops on the pathological call, you skip the 9,999 healthy iterations and land on the one that's wrong, without recompiling or shipping a stray log to production.

Its blind spot. The inspector shows you a single frozen instant on one thread. It cannot show you ordering across the event loop, by the time a promise continuation runs, the synchronous frame that scheduled it is long gone from the stack, so a breakpoint in a tells you nothing about why it ran after the setTimeout. For that you need queue level tools, not stack level ones.

Queue order reasoning: console output + the Performance flame chart.

What it is. Two complementary instruments for Level 4. The cheap one is deliberate console.log labeling combined with hand tracing the call stack / microtask queue / macrotask queue. The heavy one is the DevTools Performance panel, which records the main thread as a flame chart with task boundaries marked.

How a staff engineer actually uses it. For a pure ordering puzzle, a mix of sync code, Promise.then, and, you do not run it and guess; you write out the three queue state after each line the way the guide's Level 4 "Prove it" describes, then confirm with labeled logs. The Performance panel earns its keep on the scale version of the same bug: a page that floods queueMicrotask (or chains promises unboundedly) and starves rendering. In the flame chart you see one giant task with no paint or input events wedged in behind it, visual proof the loop never reached the macrotask queue where UI events live.

One power move. When you suspect microtask starvation, look for the gap: record an interaction, then find the stretch where the main thread is solid but no "Frame" / paint markers appear. That silence is the macrotask queue being starved, the exact failure the guide warns about, made visible as a hole in the timeline.

Its blind spot. Neither tool explains causality for a callback whose scheduler lives in native code. The flame chart shows that a task ran, not which line of your code enqueued it. Async stack traces help, but a callback handed to a third party library that re schedules it can still show up "from nowhere."

The Memory panel: heap snapshots and the allocation timeline.

What it is. The DevTools Memory tab. It takes heap snapshots (a full graph of every reachable object and, critically, its retainers, the reference chain keeping it alive), and it can record an allocation instrumentation timeline that marks when objects were allocated and which survived.

How a staff engineer actually uses it. This is the only honest way to confirm a Level 8 leak, because the leak is invisible in the UI, the symptom is a Map whose outgrows what's on screen. The disciplined technique is the three snapshot comparison: snapshot, perform the suspect action (open and close a view, add and remove a row), snapshot, repeat, then diff. Objects that should have been reclaimed but appear in every snapshot are your leak. You then click one and read the Retainers path backwards to the root, that chain names the exact strong reference (the forgotten Map key, the un removed listener) holding it. This is also how you prove a fix: after switching the cache to a WeakMap, the same three snapshot diff should show the objects gone.

One power move. Filter a heap snapshot for Detached DOM nodes. A detached node is one removed from the document but still referenced by JS, the single most common real world leak. The filter takes you straight to them and their retainers, skipping the entire graph.

Its blind spot. A snapshot is a still photograph, it tells you what's retained now, not the allocation rate or churn over time, and taking one forces a garbage collection that can mask a leak that only manifests under sustained load. It also can't tell you whether a FinalizationRegistry callback will fire (the spec doesn't guarantee timing); for that you instrument the callback itself and watch its log.

V8 optimization tracing.

What it is. A set of engine level switches that expose the machinery from Level 7. Node forwards V8 flags: and log when TurboFan optimizes and when it bails back to Ignition. Running with unlocks intrinsics you can call directly in a scratch script, and, to interrogate a specific function or object.

How a staff engineer actually uses it. You don't sprinkle these in production; you reach for them when a hot path is slow for no visible reason and you suspect the IC has gone megamorphic or a function keeps deoptimizing. The move is to isolate the hot function in a small harness, warm it up, then watch: a function that re deoptimizes on every call (because a read site keeps seeing new shapes) prints a repeating deopt reason. That confirms the Level 7 diagnosis, shape instability, that no amount of staring at the source reveals.

One power move. Reproduce the guide's monomorphic vs megamorphic benchmark as a controlled experiment: build 1,000 objects the stable way (all properties up front, same order) versus building them incrementally, run the same read loop over each, and let plus timing show the incremental version polluting the IC. Seeing your own code trigger the deopt is what makes the "construct properties up front" rule stick.

Its blind spot. These flags describe one engine (V8). They tell you nothing about how JavaScriptCore (Safari) or SpiderMonkey (Firefox) will treat the same code, and the exact heuristics shift between V8 versions, so treat the shape of the lesson (fewer shapes, built consistently) as durable and the specific thresholds as engine and version bound. Never fabricate a flag you're unsure of; lists what your build actually supports.

AST Explorer + Babel.

What it is. astexplorer.net is a live web tool: paste source, see its parsed AST (ESTree shape) update in real time, and prototype a transform in the same window. Babel is the production version, parser, a visitor based traverse, and a code generator.

How a staff engineer actually uses it. Before writing a single line of a Level 8 codemod or a Level 10 syntax transform, you paste a representative sample into AST Explorer and click the exact node you want to change. It shows you the node type and every field, so you learn that flipping var becomes const means matching VariableDeclaration and setting node.kind, rather than guessing. This is how you avoid the classic codemod failure: a visitor that's too broad and rewrites nodes you didn't mean to touch.

One power move. Prototype the visitor in AST Explorer's transform pane against a handful of tricky inputs (a var inside a for header, a destructuring declaration) before promoting it to a real Babel plugin. You catch the edge cases while iteration costs a keystroke, not a full parse run diff cycle across a repo.

Its blind spot. The AST is structure, not formatting. A naive generate step can reflow whitespace and comments across your whole file, drowning the real one line change in noise. Tools that preserve original formatting exist for exactly this reason, the visitor pattern touches only your nodes, but the printer is where formatting fidelity is won or lost.

The benchmark harness on.

What it is. Not a product, a discipline you build from one primitive. is a sub millisecond, monotonic, cross runtime timer (Level 9), which is why it, not (which floors near 1ms), is the right basis for a benchmark.

How a staff engineer actually uses it. The honest harness does three things the naive one skips: it warms up (runs the hot path enough times to let TurboFan optimize it, the same Level 7 concern), it measures a tight loop rather than a single call, and it reports the median, which resists a stray GC pause the way a mean cannot. Any "X is faster than Y" claim made without warmup and median is noise, and a staff engineer says so in review.

One power move. Run the same harness in each runtime you actually target (Node, Bun, Deno, the browser) rather than extrapolating from one. exists in all of them, which is precisely why the guide standardizes on it, a perf budget is only honest measured in the runtime the code will really run in.

Its blind spot. A microbenchmark measures a function in isolation, where the JIT can make optimistic assumptions that collapse in a real polymorphic call site. A function that wins a microbenchmark can lose in production when fed heterogeneous shapes, so treat microbenchmarks as a lower bound on the mystery, not a verdict.

Choosing under pressure.
"The output order is wrong / a promise seems to run too late." Reach for hand traced queues first (Level 4's three column method), then a labeled console.log run to confirm. Only escalate to the Performance panel if the symptom is starvation at scale (jank, dropped input), not a simple ordering question.
"Memory keeps climbing / the tab gets slow over time." Go straight to the Memory panel, three snapshot comparison, and read the retainer chain. Do not start in the profiler, a leak is a reachability problem, and only the heap graph names the retainer. Filter for detached DOM nodes first; it's the most common culprit.
"This function is slow and I don't know why." Profile first (Performance panel / ) to confirm where the time goes, never optimize on a hunch. If the hot function looks algorithmically fine, escalate to V8 optimization tracing to check for deopts and megamorphic read sites before touching the code.
"A closure / this / prototype value is wrong." Breakpoint inside the function and read the Scope pane. This class of bug is a single instant fact, the inspector answers it directly, and reasoning in your head is slower and less reliable than reading the environment record the engine already has.

Setup that pays rent.

The staff move is that the incident is not the time to add instrumentation. Configure the observability before you need it:
Wire a benchmark harness into the repo, not into your memory. A committed harness with warmup + median baked in means that six months from now, "is this faster?" is a command, not an afternoon of rebuilding measurement scaffolding you'll get subtly wrong under deadline.
Keep type level tests  beside the code they guard, checked by in CI (Level 9). They cost zero runtime bytes and catch a silently widened return type the moment it happens, long before a caller hits the undefined at runtime in production. Adding them after the regression ships is too late by definition.
Instrument leak prone lifecycles proactively. If you're keying a cache by object, decide Map plus explicit delete versus WeakMap at design time, and where a leak would be expensive, register a FinalizationRegistry callback that logs reclamation, so you have a live signal your cleanup works, rather than discovering months later via a heap snapshot that it never did.
Standardize source maps in every build. Minified production stacks are unreadable exactly when you need them most. Source maps are the difference between a stack trace that names your function and one that names t at column 40318, configure them once, benefit on every future incident.
Learn before the fire, not during it. Know which tracing flags your engine build actually exposes so that under pressure you're switching on a known instrument, never guessing at a flag that may not exist.

See the companion debugging playbook for how these instruments combine into a triage sequence when something is already on fire.


Part 17. Dictionary.

JavaScript Fundamentals, Dictionary.

Every term this guide uses, defined plainly, alphabetical within each letter group. Each entry
links back to the lesson where the term is actually taught.

Related: Concepts, the ladder Rubric Debugging Tools

A.

Accumulator, the running value a reduce callback carries from one call to the next, starting from the initial value you pass and ending as the final return. See L01, Data transform playground.

AST (Abstract Syntax Tree), the tree of typed nodes a parser produces from source text, where every language construct (a VariableDeclaration, an Identifier, an init expression) becomes a labeled node instead of raw text. See L08, Memory & AST explorer.

Async generator, an; adds await inside a generator body, so each call returns a instead of the value directly. See L05, Iteration & laziness.

C.

Call / apply / bind, three ways to control what this is when a function runs: call invokes immediately with a given this and listed args, apply does the same with args as an array, and bind returns a new function with this (and optionally leading args) permanently locked in. See L03, Objects & prototypes.

Call stack, the single place JavaScript actually executes code; synchronous calls push frames onto it and it must be empty before the event loop will run any queued callback. See L04, Event loop simulator.

Closure, a function bundled with a live reference to the scope it was created in, so it keeps reading and writing those variables after the outer function has returned. See L02, Functions & closures.

Codemod, a script that parses source into an AST, walks it with a visitor, mutates matching nodes, and prints the result back to source, the mechanism behind ESLint, Babel plugins, and jscodeshift. See L08, Memory & AST explorer.

D.

Debounce, a wrapper that closes over a timer handle; each call clears the pending timer and schedules a new one, so only the last call in a burst of calls actually fires. See L02, Functions & closures.

Deoptimization, what happens when a TurboFan compiled function's assumptions about an object's hidden class break; the frame is thrown back to the Ignition interpreter and the inline cache is reset. See L07, Engine model: inline caches & hidden classes.

E.

ESTree, the standard shape for a JavaScript AST that most parsers (Babel, acorn) target, defining node types like VariableDeclaration and their fields. See L08, Memory & AST explorer.

Event loop, the cycle that lets a single threaded runtime handle async work: run sync code until the stack empties, drain the microtask queue completely, take exactly one macrotask, then drain microtasks again. See L04, Event loop simulator.

Exponential back off, a retry strategy where each failed attempt doubles the wait before the next attempt, used so repeated failures don't hammer a resource at a fixed rate. See L09, Runtime agnostic micro lib.

F.

FinalizationRegistry, a registry that runs a callback after an object it was watching has been garbage collected; not guaranteed to fire immediately (or at all, per spec), but useful for debugging and releasing external resources. See L08, Memory & AST explorer.

First class function, the property that functions in JS are ordinary values: they can be stored in variables, passed as arguments, and returned from other functions, which is what makes memoize, once, and debounce possible as wrappers. See L02, Functions & closures.

For await.of, the loop form that drives an async iterable, resuming each iteration when the underlying promise from resolves. See L05, Iteration & laziness.

G.

Garbage collection (GC), the engine's periodic process of finding objects no longer reachable from any root (global, stack frame, closure) and freeing their memory. See L08, Memory & AST explorer.

Generator, a function  that can pause mid body at a yield and resume later exactly where it left off, implementing both the iterable and iterator contracts automatically. See L05, Iteration & laziness.

H.

Hidden class (shape / map), V8's internal descriptor for an object's property layout, which properties exist, in what order, at what offset, used so property reads can become direct memory loads instead of hash lookups. See L07, Engine model: inline caches & hidden classes.

Hoisting, the engine's pre execution pass that registers every declared name in a scope before any code runs; function declarations are fully usable immediately, var is set to undefined, and let/const exist but sit in the Temporal Dead Zone until their line. See L06, Hoisting, TDZ & Proxy Reactive State.

I.

Ignition, V8's bytecode interpreter; every function starts executing here before any optimizing compiler gets involved. See L07, Engine model: inline caches & hidden classes.

Inline cache (IC), the per call site record V8 keeps of which hidden class(es) a property access has seen, letting repeat accesses skip straight to a known offset instead of a generic lookup. See L07, Engine model: inline caches & hidden classes.

Iterable, an object with a method that returns an iterator; what, spread, destructuring, and Array.from all call under the hood. See L05, Iteration & laziness.

Iterator protocol, the two part contract behind iteration: an iterable exposes, and the iterator it returns exposes, which returns. See L05, Iteration & laziness.

L.

Lazy evaluation, doing only the work that's actually demanded; a lazy pipeline (filter becomes map becomes take) pulls values backward through its stages so an infinite source only ever produces exactly as many values as a downstream consumer asks for. See L05, Iteration & laziness.

Lexical scope, the rule that a function's captured environment is determined by where it was written in the source, not by how or where it's later called; this is the environment a closure carries with it. See L02, Functions & closures.

M.

Macrotask queue, the queue holding whole new callbacks from timers, I/O, and UI events (setTimeout, setInterval, clicks); the event loop takes exactly one macrotask per loop iteration. See L04, Event loop simulator.

Median vs mean, for benchmark results, the median (middle value) is preferred over the mean (average) because a few outlier GC pauses skew the mean but barely move the median. See L09, Runtime agnostic micro lib.

Megamorphic, the state of a property access call site that has seen five or more distinct hidden classes; the inline cache is evicted and every access falls back to a generic runtime lookup, and TurboFan bails out of any compiled code that hits it. See L07, Engine model: inline caches & hidden classes.

Memoize, a wrapper that closes over a cache (typically a Map); on each call it builds a key from the arguments, returns a cached value on a hit, or computes, stores, and returns on a miss. See L02, Functions & closures.

Microtask queue, the queue holding Promise continuations (//), queueMicrotask callbacks, and await resumptions; the event loop drains this queue completely, including microtasks it schedules along the way, before taking the next macrotask. See L04, Event loop simulator.

Micro benchmark, a short, warmed up timing loop (typically built on ) used to measure the cost of a small operation honestly, in the runtime the code will actually ship in. See L09, Runtime agnostic micro lib.

Monomorphic, the state of a property access call site that has seen exactly one hidden class; the fastest case, since the inline cache can compile a single direct memory offset load. See L07, Engine model: inline caches & hidden classes.

O.

Object.create(proto), creates a new object whose is set directly to proto, the primitive operation that class syntax desugars to. See L03, Objects & prototypes.

Object.is, an equality check using the SameValue algorithm: unlike, is true and is false. See L06, Hoisting, TDZ & Proxy Reactive State.

Once, a wrapper that closes over a done flag and a stored result; the first call runs the wrapped function and remembers its output, every later call just returns the stored value without re running anything. See L02, Functions & closures.

Own vs inherited property, an own property lives directly on the object itself (found by Object.keys or hasOwnProperty); an inherited property is found only by walking the prototype chain, which is why methods defined on a shared prototype don't show up in. See L03, Objects & prototypes.

P.

Polymorphic, the state of a property access call site that has seen two to four distinct hidden classes; still compiled, but the inline cache now keeps a small dispatch table with a branch per shape. See L07, Engine model: inline caches & hidden classes.

Polyfill strategy, an org's policy for when a not yet native language feature is safe to ship: experimental only at early TC39 stages, behind a feature flag with a hand rolled shim at mid stages, and deleted in favor of the native engine once the feature reaches stage 4. See L10, TC39 Proposal Pipeline.

Primitive vs reference, primitives (number, string, boolean, null, undefined, symbol, bigint) are assigned by value, so a copy is independent; objects (including arrays and functions) are assigned by reference, so two names pointing at the same object see each other's mutations. See L01, Data transform playground.

Prototype chain, the sequence of objects the engine walks when looking up a property: check the object's own properties, then follow its link to the next object, repeating until the property is found or the chain ends at null. See L03, Objects & prototypes.

Proxy, an object that wraps a target and intercepts operations on it (property reads, writes, deletion, and more) through handler methods called traps. See L06, Hoisting, TDZ & Proxy Reactive State.

R.

Reachability, the property of an object being accessible from some root (a global, a stack frame, a closure) via a chain of strong references; garbage collection only reclaims objects that are no longer reachable. See L08, Memory & AST explorer.

Reducer, the callback passed to reduce, shaped, applied once per array element to fold the array down to a single value. See L01, Data transform playground.

Reflect, a built in object whose methods mirror the default behavior of each Proxy trap (Reflect.set, Reflect.get, and so on), used inside a trap to perform the normal operation before or after adding custom behavior. See L06, Hoisting, TDZ & Proxy Reactive State.

Runtime agnostic, code that avoids runtime specific globals (process, Deno.env, Bun.file) and sticks to language primitives and widely available web platform APIs, so it runs unmodified in Node, Bun, Deno, and the browser. See L09, Runtime agnostic micro lib.

Runtime shim, a hand written implementation (a class or function) that gives a proposed built in (like a stage 1 Observable) real runtime behavior in engines today, ahead of the feature landing natively. See L10, TC39 Proposal Pipeline.

S.

SameValue vs SameValueZero, two related equality algorithms: Object.is uses SameValue, where NaN equals NaN and does not equal; behaves like SameValueZero for most practical purposes, where but. See L06, Hoisting, TDZ & Proxy Reactive State.

Shallow copy (spread), creates a new object that copies the source's top level fields; nested objects inside it are still shared references, which is why the copy is shallow, not deep. See L01, Data transform playground.

Shape transition, what happens when a property is added to an object after construction: V8 creates a new hidden class and moves the object onto it, which can pollute an inline cache even if the object's final shape matches other objects built differently. See L07, Engine model: inline caches & hidden classes.

Strong vs weak reference, a strong reference (a plain variable, a Map key) keeps the object it points to reachable and un collectable; a weak reference (a WeakMap key, a WeakRef) does not, so the object can still be garbage collected while the weak reference exists. See L08, Memory & AST explorer.

Subscription teardown, the cleanup logic a subscription's setup function returns (or otherwise exposes) to release resources, like calling clearInterval, when a consumer unsubscribes or a sequence completes. See L10, TC39 Proposal Pipeline.

T.

TC39 stages 0, 4, the staged process a JavaScript language proposal moves through: stage 0 is an idea, stage 1 means the committee accepted it with a champion, stage 2 means spec text is being written, stage 3 means browser vendors are implementing it, and stage 4 means two independent implementations passed conformance and the feature is frozen for the next edition. See L10, TC39 Proposal Pipeline.

Temporal Dead Zone (TDZ), the window between a scope being entered and a let/const binding's declaration line, during which the binding exists but any read or write throws a ReferenceError. See L06, Hoisting, TDZ & Proxy Reactive State.

This binding, for a regular function, this is determined by the call site (how the function is invoked), not by where it was defined; an arrow function has no own this and inherits it lexically from its enclosing scope instead. See L02, Functions & closures and L03, Objects & prototypes.

Transform / transpiler plugin, a visitor over an AST that matches certain node shapes and rewrites them into equivalent nodes the engine already understands, used when a proposal introduces new syntax the parser can't lex yet (like the pipe operator). See L10, TC39 Proposal Pipeline.

Trap, a handler method on a Proxy's handler object (like set or has) that intercepts a specific operation performed on the proxy's target. See L06, Hoisting, TDZ & Proxy Reactive State.

TurboFan, V8's optimizing JIT compiler; it compiles hot functions to machine code using inline cache feedback, assuming the shapes it has seen so far will keep showing up, and deoptimizes back to Ignition when that assumption breaks. See L07, Engine model: inline caches & hidden classes.

Truthy / falsy, JavaScript's implicit boolean coercion in conditional contexts; the falsy set is fixed and small (false, null, undefined, NaN), and everything else, including, and, is truthy. See L01, Data transform playground.

Type level test, a compile time only assertion (the pattern) that a type equals exactly what's expected; it's erased entirely by the TypeScript compiler and catches an API type regression with no test runner needed. See L09, Runtime agnostic micro lib.

TypeScript overload, writing one function signature declaration per call shape (with a single shared implementation underneath), so a function's return type can be inferred precisely from its specific input type rather than widened to a union. See L09, Runtime agnostic micro lib.

V.

Visitor pattern, the traversal style used to walk an AST: register a handler per node type, and the walker calls your handler only when it encounters a matching node, leaving everything else untouched. See L08, Memory & AST explorer.

W.

WeakMap, a Map like collection that holds only a weak reference to each key; once nothing else strongly references a key object, the entry (and its value) can be garbage collected automatically, and the collection can't be iterated or sized. See L08, Memory & AST explorer.

WeakRef, a wrapper that holds a weak reference to any single object; call to get the object back, or undefined if it has already been collected, useful for caches where a stale miss is acceptable. See L08, Memory & AST explorer.

Y.

Yield / suspension point, a yield statement inside a generator function is where execution pauses; the engine saves the entire stack frame at that point and hands back to whoever called, resuming exactly there on the next call. See L05, Iteration & laziness.

Prototype, the internal slot every object carries, pointing to another object (or null), that the prototype chain lookup follows on every property access. See L03, Objects & prototypes.
