Javascript. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/javascript/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/javascript/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/javascript/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/javascript/high-level-lesson.md)
5. [Values Types And The Typeof Map](https://github.com/benstrumeyer/Study-Guide/blob/main/javascript/lessons/L01-values-types-and-the-typeof-map.md)
6. [Coercion Truthiness And Equality](https://github.com/benstrumeyer/Study-Guide/blob/main/javascript/lessons/L02-coercion-truthiness-and-equality.md)
7. [Scope Hoisting And The Tdz](https://github.com/benstrumeyer/Study-Guide/blob/main/javascript/lessons/L03-scope-hoisting-and-the-tdz.md)
8. [Closures And Captured State](https://github.com/benstrumeyer/Study-Guide/blob/main/javascript/lessons/L04-closures-and-captured-state.md)
9. [Objects Prototypes And This](https://github.com/benstrumeyer/Study-Guide/blob/main/javascript/lessons/L05-objects-prototypes-and-this.md)
10. [Core Collections And Iteration](https://github.com/benstrumeyer/Study-Guide/blob/main/javascript/lessons/L06-core-collections-and-iteration.md)
11. [The Event Loop And Async Control](https://github.com/benstrumeyer/Study-Guide/blob/main/javascript/lessons/L07-the-event-loop-and-async-control.md)
12. [Generators Iterators And Modules](https://github.com/benstrumeyer/Study-Guide/blob/main/javascript/lessons/L08-generators-iterators-and-modules.md)
13. [Errors Immutability And Robustness](https://github.com/benstrumeyer/Study-Guide/blob/main/javascript/lessons/L09-errors-immutability-and-robustness.md)
14. [Memory Gc And The Runtime Model](https://github.com/benstrumeyer/Study-Guide/blob/main/javascript/lessons/L10-memory-gc-and-the-runtime-model.md)
15. [Cheatsheet](https://github.com/benstrumeyer/Study-Guide/blob/main/javascript/cheatsheet.md)
16. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/javascript/debug.md)
17. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/javascript/tools.md)
18. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/javascript/dictionary.md)
19. [Documentation](https://github.com/benstrumeyer/Study-Guide/blob/main/javascript/documentation.md)


Part 1. Index.

JavaScript, The Language Deeply.
A ten rung climb from writing functions to understanding the runtime, types, scope, prototypes, the event loop, and the rough edges, so you write JavaScript that is idiomatic, robust, and predictable.

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)
High level lesson (the whole surface in one pass)

Lessons.
L01: values types and the typeof map
L02: coercion truthiness and equality
L03: scope hoisting and the tdz
L04: closures and captured state
L05: objects prototypes and this
L06: core collections and iteration
L07: the event loop and async control
L08: generators iterators and modules
L09: errors immutability and robustness
L10: memory gc and the runtime model


Part 2. Rubric.

JavaScript, The Language Deeply: Self Assessment Rubric (1, 10).

This rubric is for honest self placement, not credentialing. The levels map to real conceptual thresholds, not hours spent or lines written. Pick the highest rung where you can say "yes, I understand why this works, not just that it does." One level of uncertainty is normal; if two or more rows feel shaky, place yourself at the last row that felt solid.

Accuracy note: this rubric describes language semantics and runtime concepts from established JS knowledge. Engine specific behavior (GC strategies, numeric edge cases, module resolution quirks) can shift between runtimes and versions, verify specifics in current engine or spec docs before relying on them in production.


Part 3. Concepts.

JavaScript, The Language Deeply: CONCEPTS Ladder.

JavaScript rewards those who understand what the engine is actually doing. Most bugs and "weird behavior" trace back to a handful of foundational ideas that are easy to skip when you learn by copying patterns. This ladder climbs from the atom of a value to the runtime's memory model, work the rungs in order, since later ones assume earlier ones are solid.

The ladder runs values becomes scope becomes objects becomes async becomes runtime; each rung's mental model is a prerequisite for the next.

Rung 1 Beginner Values, Types, and the typeof Map.

Cluster: The seven primitive types (string, number, boolean, null, undefined, symbol, bigint) versus objects; value vs reference semantics; what typeof actually returns (including the historical wart and ); literals, wrapper objects, and autoboxing.

JavaScript's type system is small but full of historical decisions kept for backward compatibility. Primitives are copied on assignment; objects are shared via reference, that single distinction explains a surprising fraction of bugs. typeof predates the spec's own tidying up, so it returns for null and for callable objects, making it only a partial type detector. Wrapper objects (String, Number, Boolean) are rarely constructed directly, but the engine temporarily "boxes" a primitive whenever you access a property on it, autoboxing is invisible yet worth knowing exists.

Handle: Build a helper that returns an accurate category string for any input, correctly distinguishing null, arrays, and functions from plain objects, and a one page cheat sheet of every typeof result with its gotchas annotated.

Rung 2 Beginner Coercion, Truthiness, and Equality.

Cluster: Implicit and explicit type conversion (ToNumber, ToString, ToPrimitive, ToBoolean); the falsy set and truthiness; versus and the abstract equality algorithm; Object.is and how it differs on NaN and signed zero; the operator's string or number ambiguity; nullish  versus logical  defaults.

JavaScript silently converts values across types wherever an operator or context demands a specific type, following internal abstract operations (ToPrimitive, ToNumber, etc.) that are fully specified but rarely taught, which is why evaluates to true. The falsy set is small and fixed, false, null, undefined, NaN, and, everything else is truthy, including empty arrays and objects. Object.is is the "no surprises" equality: it agrees with everywhere except NaN (equal to itself) and / (distinguished).

Handle: Produce an annotated equality table for a dozen famously confusing comparisons (, etc.), explaining each via the spec's coercion steps, plus a rule for when is genuinely safe to use.

Rung 3 Novice Scope, Hoisting, and the Temporal Dead Zone.

Cluster: Lexical scoping; function vs block scope; var versus let versus const and their hoisting differences; the temporal dead zone; function declarations vs function expressions; the global object and accidental globals; shadowing and the scope chain lookup.

Scope is determined at write time, not run time, that is what "lexical" means, and it underpins closures, modules, and every import/export system. var is hoisted to the top of its enclosing function and initialized to undefined immediately; let and const are also hoisted to the top of their block but sit in the temporal dead zone until their declaration line executes, so any earlier access throws a ReferenceError. Function declarations hoist completely (name and body); function expressions are only as accessible as the variable holding them. The scope chain, the engine's ordered search up through enclosing scopes to the global object, explains both shadowing and accidental global leaks.

Handle: Write a quiz of snippets that each log a value, predict the output (value, undefined, or ReferenceError) for every one before running, then explain each result in terms of hoisting phase and TDZ, and convert a var riddled loop bug into a let correct version.

Rung 4 Novice Closures and Captured State.

Cluster: What a closure is (a function plus its retained lexical environment); capturing variables by reference, not value; the module/IIFE pattern for privacy; factory functions and partial application; closures over loop variables; the memory implications of long lived closures.

A closure is not special syntax, it is what every function is: executable code plus a reference to the scope chain active when the function was created. Variables are captured by reference, so a closure shares the live binding rather than a snapshot, which is why the classic loop with var bug produces the same final value for every callback. IIFEs and module patterns use closures deliberately to create private state with a controlled public surface. Because a closure keeps its enclosing scope alive as long as the function is reachable, long lived closures (stored in a cache, attached as event listeners) can unintentionally prevent garbage collection of large objects.

Handle: Implement three small utilities purely with closures, a counter factory, a once wrapper that runs a function at most one time, and a memoize for a pure unary function, then explain exactly what each retained environment holds and why it stays alive.

Rung 5 Intermediate Objects, the Prototype Chain, and this Binding.

Cluster: Property descriptors (value, writable, enumerable, configurable); getters and setters; the prototype chain and delegation; proto vs Object.getPrototypeOf vs; Object.create; the four this binding rules (default, implicit, explicit via call/apply/bind, new) and how arrow functions opt out by capturing lexical this; class syntax as sugar over prototypes.

Every object has an internal link, a chain the engine walks when a property lookup fails on the object itself. class does not introduce a new object model; it is syntactic sugar that wires up the same prototype chain more legibly. Property descriptors give fine grained control over whether a property can be changed, deleted, or enumerated, most code never sets them explicitly, but they explain why built in array methods don't show up in for.in. The value of this is determined not by where a function is defined but by how it is called, following four ranked rules; arrow functions are the exception and always use the this of the enclosing lexical scope.

Handle: Recreate a small class hierarchy two ways, once with the class keyword and once with raw prototypes and Object.create, making them behaviorally identical, then write a function whose this resolves differently under all four binding rules and explain each call.

Rung 6 Intermediate Core Collections and Iteration Protocols.

Cluster: Array as a specialized object and its mutating vs non mutating methods; Object as a string/symbol keyed map and its enumeration pitfalls; Map and Set with arbitrary keys and insertion order; WeakMap/WeakSet and why they exist; the iterable and iterator protocols (Symbol.iterator); for.of vs for.in vs forEach; spread and destructuring as consumers of iterables.

Arrays are objects with numeric string keys and a managed length, convenient, but easy to misuse when you need a true ordered map with non string keys. Object as a makeshift map leaks prototype properties in for.in and only accepts string or symbol keys; Map fixes both and preserves insertion order. WeakMap and WeakSet hold keys by weak reference, so a held object can still be garbage collected once no other strong reference exists, exactly the memory retention problem a plain Map causes for DOM node keyed caches. The iterable protocol (Symbol.iterator returning an iterator whose next returns ) unifies arrays, strings, Map, Set, generators, and custom data structures under for.of and spread.

Handle: Make a plain object iterable by implementing Symbol.iterator so it works with for.of and spread, then write a decision guide that picks Object vs Map vs Set vs WeakMap for five concrete scenarios (cache keyed by DOM node, ordered lookup, dedupe, config bag, etc.) with the reasoning.

Rung 7 Advanced The Event Loop and Async Control Flow.

Cluster: The single threaded call stack; the event loop with its macrotask queue (timers, I/O) and microtask queue (promise reactions, queueMicrotask); why microtasks drain fully before the next macrotask; callbacks and callback hell; promises as state machines (pending/fulfilled/rejected) and chaining; async/await as syntactic sugar over promises; concurrent composition with Promise.all / allSettled / race / any; common pitfalls (floating promises, await in a loop, swallowed rejections).

JavaScript is single threaded but non blocking: long operations (timers, network, disk) are handled outside the main thread and their completion callbacks are queued. The event loop's rule is precise, drain the entire microtask queue (including microtasks added during draining) before picking the next macrotask, which is why a chain of resolved callbacks all run before a. Promises transition exactly once, from pending to fulfilled or rejected, and that state is permanent. async/await desugars to promise chains, so every await is a potential yield point; await ing independent calls serially inside a loop is a common, measurable performance mistake.

Handle: Order the output of a snippet mixing synchronous logs, and resolved promise callbacks BEFORE running it and justify the sequence via the queues, then refactor a serial chain of awaited independent calls into a correct parallel Promise.all version.

Rung 8 Advanced Generators, Lazy Iteration, and the Module Systems.

Cluster: Generator functions and yield; lazy and infinite sequences; two way communication via yield's return value and; async generators and; ESM (import/export, static structure, live bindings, top level await) versus CommonJS (require/module.exports, dynamic, value copies); named vs default exports; dynamic import; module resolution, the dual package hazard, and bundler implications, verify exact tooling behavior in current docs.

Generators pause mid execution and resume, producing values on demand, the basis for lazy sequences, cooperative scheduling, and over async data streams. ESM and CommonJS are not interchangeable: ESM exports are live bindings (the importer sees updates) and have a static structure bundlers can analyze for tree shaking; CJS require is dynamic, evaluated on first call, and captures a value copy. The dual package hazard arises when a library ships both formats and consumers end up with two separate instances; the field in package.json exists to address this, check current Node.js docs for the precise resolution behavior.

Handle: Write a generator that produces an infinite lazy sequence with a consumer, plus an async generator that paginates an async data source consumed by; then author the same tiny utility as both an ESM module and a CJS module and list the concrete behavioral differences.

Rung 9 Expert Errors, Immutability, and Defensive Robustness.

Cluster: The Error object and custom error subclasses with cause; throw/try/catch/finally and synchronous vs asynchronous error propagation; rejection handling and unhandled rejection signals; error boundaries and fail fast vs recover; shallow immutability via Object.freeze and const, the difference between a const binding and a frozen value, and structural sharing for cheap immutable updates (spread/structuredClone); designing functions that fail loudly and predictably.

const prevents rebinding a variable, not mutation of the object it points to, a const array can still be pushed to. Object.freeze prevents property mutation but is shallow: nested objects inside a frozen object are not themselves frozen, so deep immutability requires recursive freezing or a library. The cause option on Error enables chaining, so a high level error can carry the lower level original without losing its stack, the pattern for typed error hierarchies that stay diagnosable across layers. Unhandled promise rejections behave differently across environments (browser vs Node.js) and can silently swallow failures; always ensure rejection paths are either caught or propagated.

Handle: Design a small typed error hierarchy (e.g. ValidationError, NetworkError) using cause to chain origins, write a wrapper that converts both thrown and rejected failures into a consistent result, and produce a freeze vs const demo proving why Object.freeze is shallow and how to do a safe immutable nested update.

Rung 10 Master Memory, Garbage Collection, and the Runtime Model.

Cluster: How values live in memory; reachability based garbage collection and generational/mark and sweep collectors at a conceptual level; the classic leak sources (lingering closures, forgotten timers and listeners, detached DOM nodes, growing global caches) and how WeakMap/WeakSet/WeakRef and FinalizationRegistry mitigate them; floating point reality (IEEE 754, safe integer limits, BigInt); and synthesizing every prior rung into deliberate decisions about value semantics, async scheduling, and lifetime, verify engine specific GC and numeric limits in current docs.

The engine reclaims memory by tracing reachability from a set of roots (the global object, the call stack, active event listeners, etc.); anything reachable stays alive, and closures are among the most common unintentional roots because they keep entire enclosing scopes alive. WeakRef and FinalizationRegistry give access to objects without preventing collection, but their semantics are intentionally non deterministic, the engine decides when to collect, not the developer. JavaScript numbers are IEEE 754 double precision floats (roughly 15, 17 significant decimal digits, which is why never exactly equals ); Number.MAX SAFE INTEGER marks the largest integer representable without precision loss, and BigInt provides arbitrary precision integers beyond it. This rung is synthesis: closures, async scheduling, object lifetimes, and type semantics come together into a mental model for JavaScript that is predictable under production load.

Handle: Diagnose a leaking module: identify the retaining reference (a closure, timer, or listener holding objects alive), fix it with proper teardown or a weak reference, and explain the reachability that caused it; alongside, write a money/precision helper that avoids floating point error and justifies BigInt vs Number for given ranges.


Part 4. High Level Lesson.

JavaScript, The Language Deeply.

JavaScript rewards people who understand what the engine is actually doing. Most "weird behavior" and most misused abstractions trace back to a handful of foundational ideas that are easy to skip when you learn by copying patterns. This is a ten level climb: from the atom of a value, up through comparison, scope, closures, objects and prototypes, collections, async control flow, generators and modules, error handling and immutability, and finally the memory model that underlies all of it. Each level builds on the one before, by Level 10 you'll be able to reason about why JavaScript code behaves the way it does, not just pattern match "this is how you do X."

How to use this lesson: Read it top to bottom, in order, the levels are cumulative. Talk through the "Prove it" prompt at the end of each level out loud before moving on; it's designed for voice back and forth, so ask questions, predict outputs before checking them, and have me quiz you.

The 10 Level Map.

Level 1, Values, Types, and the typeof Map.

Capability: Name all seven primitives, explain why they aren't objects, and predict typeof for anything, including its historical bugs.

Cluster: the seven primitives vs. objects; value vs. reference semantics; what typeof really returns; literals, wrapper objects, autoboxing.

Teaching.

Every JavaScript value sits on one of two shelves. The primitives shelf holds data that sits still: string, number, boolean, null, undefined, symbol, bigint, exactly seven, no more, ever. Primitives are copied on assignment: two variables holding are completely independent. The objects shelf holds containers that live at a heap address: plain objects, arrays, functions, dates, Maps, Sets, everything else. Assigning an object copies the reference (the address), not the contents, so also changes what a.x reports, because both point at the same thing. This single distinction, value semantics vs. reference semantics, explains a huge fraction of "why did my object change unexpectedly" bugs, and it explains why is false (two different addresses) while is true (same address).

typeof predates the spec's later cleanups, so it carries two permanent warts. First. In the original engine implementation, values were tagged pointers, and the tag for objects was, which is also what a null pointer looks like, so null got misclassified. It was caught almost immediately but can never be fixed without breaking the web. Work around it with, never with typeof. Second, functions are objects, but typeof gives them a special cased tag as a convenience, since "callable" is such a common thing to check. Everything else non primitive, arrays, dates, regexes, Maps, Sets, plain objects, all report from typeof; you cannot distinguish them that way. For that you need (reliable across contexts, unlike instanceof), (the nuclear option, returns strings like, unambiguous for anything built in), or instanceof (tests whether a constructor's sits in the value's chain, works for custom classes, breaks across iframes/realms).

NaN is a genuine number, it's just a number value that means "this arithmetic had no valid result." NaN is the only value in JavaScript not equal to itself, so detect it with, never, and never the legacy global isNaN (which coerces its argument to a number first, so is true, usually not what you want).

Autoboxing explains how works even though string primitives aren't objects: the engine temporarily wraps the primitive in its corresponding wrapper object (String, Number, Boolean), runs the method, then discards the wrapper immediately. You never see this happen. But creating wrapper objects explicitly with is almost always a mistake, is, not, and is false. Worse, is a truthy object, since all objects are truthy regardless of what they wrap, runs the branch. Use String, Number, Boolean without new for explicit primitive coercion.

Prove it: Build, check first (before typeof, since lies), then branch on typeof, then for results drill down with Array.isArray, falling back to. Pair it with a one page typeof cheat sheet annotating every gotcha (null, NaN, arrays, functions, wrapper objects, undeclared names).

Level 2, Coercion, Truthiness, and Equality.

Capability: Predict every falsy/truthy value without trial and error; trace through the spec's actual coercion algorithm; know exactly how Object.is diverges from.

Cluster: implicit/explicit coercion (ToNumber, ToString, ToPrimitive, ToBoolean); the falsy set; vs and the abstract equality algorithm; Object.is; 's dual personality; vs.

Teaching.

JavaScript's operator is not "loose" in some vague sense, it runs a short, deterministic, fully specified algorithm. Internalize the small set of conversions and you can derive any surprising comparison instead of memorizing it.

ToBoolean is a whitelist, not a computation: exactly eight falsy values, false, null, undefined, NaN, and everything else, including, and, is truthy. It never routes through ToNumber, is true even though is; it's an independent lookup.
Common misconception: "Empty things are falsy." No, and are truthy (all objects are). Only the eight whitelisted values are falsy.

ToNumber: true becomes, false becomes, null becomes, undefined becomes NaN, strings are parsed after trimming whitespace ( becomes, becomes NaN), objects go through ToPrimitive first.

ToPrimitive: converts an object to a primitive by checking Symbol.toPrimitive first, then falling back to valueOf then toString (or the reverse for a hint). Plain objects produce; arrays join their elements with commas ( becomes, becomes ).

The Abstract Equality Comparison, simplified: if the types match, defer to. If one side is null/undefined and the other is the other of the pair, they're true, this is the only thing null equals besides itself. If number vs. string, convert the string to a number and retry. If a boolean is involved, convert it to a number and retry. If an object meets a primitive, run ToPrimitive on the object and retry. Otherwise, false. Each retry converts something closer to a primitive, so it always terminates.

Every comparison is just this loop: convert one side closer to a primitive number and retry until types match.

Trace: first, isn't falsy, so is false. Now. Boolean converts. Object converts via ToPrimitive. String converts: becomes true. Every "wtf" comparison unfolds exactly this mechanically.

Strict equality  never coerces: different types are always unequal, with two spec mandated quirks, is false (matching IEEE 754), and is true (strict equality can't tell signed zeros apart). patches exactly those two cases: is true, is false. Reach for it when you need to distinguish NaN identity or zero sign; Map/Set internally use a close cousin called SameValueZero (like Object.is but treating and as equal).

The operator has a split personality that, do not: it calls ToPrimitive on both sides, and if either result is a string, it concatenates; otherwise it adds numerically. That's why is but is, subtraction has no string mode, so both operands get forced through ToNumber.

vs: returns b whenever a is falsy, which silently swallows, and false as "missing." returns b only when a is null or undefined, preserving legitimate falsy values. with incorrectly resets volume to 50; correctly keeps it at 0. Default to whenever a default might collide with a legitimate falsy value.

Prove it: Build an annotated equality table for a dozen classics (, etc.), writing out the coercion chain for each. Then state the one rule for when is safe: comparing against null/undefined deliberately ( catches both at once), or when both sides are already the same type (so degrades to immediately).

Level 3, Scope, Hoisting, and the Temporal Dead Zone.

Capability: Draw the scope chain for any nested function; know precisely what var vs. let/const do differently during hoisting.

Cluster: lexical scoping; function vs. block scope; var/let/const hoisting differences; the TDZ; function declarations vs. expressions; the global object and accidental globals; shadowing and scope chain lookup.

Teaching.

Before a single statement executes, the engine makes a creation phase pass over every scope, registering every name it will need. Function declarations are hoisted completely, name and body both, so you can call one before its source line. var is hoisted and initialized to undefined immediately; the name exists from the top of the enclosing function, but its assigned value isn't filled in until the assignment line runs. let and const are also hoisted, but placed in the Temporal Dead Zone (TDZ): the binding exists in memory, yet any read or write before its declaration line throws a ReferenceError. Only after execution reaches the declaration does the TDZ lift.
Common misconception: "let/const aren't hoisted." They are, the binding is registered during the creation phase like everything else. The difference is initialization: var starts as undefined; let/const start uninitialized (TDZ) and throw on access until their declaration line runs.

This matters concretely for shadowing: if an inner scope redeclares a name with const that also exists in an outer scope, accessing that name anywhere in the inner scope, even before the inner declaration line, throws, because the inner TDZ covers the entire inner scope, not just the lines after the declaration. The inner binding shadows the outer one for the whole block, TDZ and all.

Scope is lexical: a name's visibility is fixed by where it's written in source, not by how or when the code is called. When the engine can't find a name in the current scope, it walks the scope chain outward, current scope, then enclosing, then its enclosing, up to global, and throws ReferenceError (strict mode) if nothing matches anywhere.

var is function scoped (or global scoped): it ignores block boundaries entirely, so a var declared inside an if or for leaks out to the whole enclosing function. let/const are block scoped: they exist only inside the that directly contains them. This difference produces the single most famous JavaScript bug: logs, there is exactly one i binding shared by all three callbacks, and by the time any of them runs the loop has already finished. Swap var for let and it logs, because let creates a fresh binding per loop iteration, each callback closes over a genuinely distinct i.

Function declarations  are fully hoisted; function expressions ( or arrows) follow the hoisting rules of whatever keyword holds them, calling one before its assignment gives undefined (for var, producing a confusing ) or a TDZ ReferenceError (for let/const). Note also: class declarations are not fully hoisted like function declarations, they behave like let/const, sitting in the TDZ, which surprises people who expect classes to act like functions.

Assigning to an undeclared name in non strict ("sloppy") mode silently creates a property on the global object (window in browsers, global in Node), an accidental global, a classic source of state leaking across a codebase. Strict mode (automatic in ES modules and classes) turns this into a thrown error instead.

Prove it: Write a quiz of snippets that each log a value, predicting for each whether the output is a concrete value, undefined, or ReferenceError, reasoning from the creation phase and TDZ before running anything. Then take a var riddled loop bug and convert it to a correct let version.

Level 4, Closures and Captured State.

Capability: Explain a closure as a function bundled with its retained lexical environment; use closures deliberately for private, mutable state.

Cluster: what a closure is; capturing variables by reference, not value; the module/IIFE pattern for privacy; factory functions and partial application; closures over loop variables; memory implications of long lived closures.

Teaching.

Picture a backpack. When a function is created (not called, created), the engine attaches an internal slot pointing at the lexical environment active at that moment, every variable it can see, all the way up the scope chain. When that function later travels elsewhere (gets returned, stored, passed as a callback), it carries that backpack with it. This is a closure, and every function in JavaScript has one; it's not an opt in feature.
Common misconception: Closures capture values frozen at creation time. They don't, the backpack holds live references to storage slots, not copies. If the slot's value changes after the closure was created, the closure sees the new value the next time it reads it; it's reading the actual slot, not a photograph.

Both methods were created inside the same call to makeMutable, so they share one. This is exactly how closures create private, mutable state, and it's why each separate call to a factory function produces an independent closure: and makeCounter don't share state because each invocation creates its own fresh lexical environment.

When the outer function's call stack frame exits, you might expect its local variables to be garbage collected, they aren't, because the returned closure's slot still points at that environment, so the GC sees it as reachable. This is the mechanism, not a bug, but it's also the primary source of unintentional memory retention: a closure stored in a long lived cache, an event listener registry, or a module level array keeps its entire enclosing environment alive for as long as it's reachable, even variables it never actually uses, if they're in the same scope. The fix is deliberate: extract only what you need into a local variable before creating the closure, so the closure captures the small thing, not the large enclosing object.

The IIFE (Immediately Invoked Function Expression) and module pattern use closures on purpose for encapsulation: wrap private state in, expose only a returned object of methods, and everything else becomes unreachable from outside, because only the returned closures can reach into that hidden environment. ES modules achieve the same isolation at the file level without the boilerplate, but the underlying mechanism is identical.

Factory functions are functions whose purpose is to produce other functions/objects carrying closure captured configuration, makeCounter is one. Partial application is the closely related pattern of pre filling some arguments via a closure and deferring the rest: returns a function that closes over fn and the preset, giving you double.

The classic closures over loop variables bug is the var loop problem from Level 3 restated as a closure phenomenon: with var, there's one shared slot, so every closure created in the loop reads the same final value. With let, each iteration gets its own binding, so each closure reads its own value. The pre ES6 fix was an IIFE that captured the current value as a parameter, freezing it per iteration, same effect, different mechanism.

Prove it: Implement three utilities purely with closures, a factory returning independent counter objects, a wrapper that calls fn at most once and caches the result (and can null out fn afterward to release the reference), and a using a Map cache (preferred over a plain object because it accepts any key type and has no inherited property collision risk). For each, explain exactly what variables the retained environment holds and why it stays alive.

Level 5, Objects, the Prototype Chain, and this Binding.

Capability: Read/write property descriptors; trace prototype delegation manually; predict this for any call site using the four binding rules.

Cluster: property descriptors (value, writable, enumerable, configurable); getters/setters; the prototype chain and delegation; proto vs. Object.getPrototypeOf vs.; Object.create; the four this binding rules; arrow functions opting out via lexical this; class as sugar over prototypes.

Teaching.

Every property you write is really a property descriptor: a record with value and writable (data properties), or get/set (accessor properties), plus enumerable (does it show in for.in/Object.keys?) and configurable (can the descriptor be changed or deleted?) shared by both. Assigning literally  defaults all four flags to permissive; Object.defineProperty lets you lock any of them down explicitly, and defaults to non enumerable when used this way, which is exactly why built in array methods don't clutter for.in. Getters/setters look like plain property access to callers but run code on every read/write, the mechanism behind reactive frameworks.

Every object carries an internal slot, a hidden link the engine follows whenever a property lookup fails on the object itself. Read it with (spec correct); obj. proto still works but is legacy. builds this chain directly: it creates a new object whose is proto, so property lookups that miss on the new object delegate upward. Property lookup is precisely: check own properties, if missing follow and repeat, terminate at null returning undefined.

Before class existed, the pattern was a constructor function plus its object, and the naming is genuinely confusing: Dog.prototype is not "the prototype of Dog" (that's Function.prototype, since Dog itself is a function object), it is the object that becomes of every instance made with. The new keyword does four things: creates a fresh empty object, sets its to Constructor.prototype, calls the constructor with this bound to that new object, and returns it (unless the constructor explicitly returns a different object). class syntax desugars into exactly this pattern, no new runtime mechanism, just nicer syntax plus guardrails (always strict, cannot be called without new, super wiring handled for you). extends wires up two parallel chains: Dog.prototype's becomes Animal.prototype (for instance methods), and Dog's own becomes Animal (so static methods are inherited too).

this inside a regular function is resolved fresh at call time, by exactly one of four rules, in priority order:
new binding (highest), calling with new makes this the freshly created object.
Explicit binding, or (which returns a new permanently bound function) override everything below.
Implicit binding, calling as a method  makes this the object left of the dot. This is lost the instant you detach the function (, this is undefined/global, not obj).
Default binding (lowest), no other rule applies: globalThis in sloppy mode, undefined in strict mode (which includes all class bodies, always).

To resolve this, check arrow ness first, then walk the four rules in priority order at the call site.

Arrow functions opt out entirely. They have no this of their own; a this reference inside an arrow looks up the enclosing lexical scope at the time the arrow was defined, exactly like closures capture variables. This is why arrows are the right tool for callbacks inside a method (they inherit the instance's this) and the wrong tool for methods placed directly on a prototype (there, "enclosing lexical scope at definition time" is not the instance, it's whatever scope surrounded the class body itself). Arrow functions cannot be constructors (new on one throws) and ignore call/apply/bind attempts to override their this.

Prove it: Recreate a small class hierarchy two ways, with class, and with raw prototypes plus Object.create and a factory function, proving behavioral identity. Then write a describe function and call it four ways (bare call, as a method, via, via new), predicting this before each call.

Level 6, Core Collections and Iteration Protocols.

Capability: Choose Array/Object/Map/Set/WeakMap/WeakSet deliberately based on their real tradeoffs; implement the iterable/iterator protocol by hand.

Cluster: Array as specialized object, mutating vs. non mutating methods; Object as string/symbol keyed map and its enumeration pitfalls; Map/Set with arbitrary keys and insertion order; WeakMap/WeakSet; the iterable/iterator protocols (Symbol.iterator); for.of vs for.in vs forEach; spread/destructuring as iterable consumers.

Teaching.

An array is not a contiguous memory block the way a C array is, it's an object whose keys happen to be non negative integers (.) with a length property the engine keeps in sync automatically. and gives, proof of the underlying model, even though engines optimize dense arrays aggressively. Array methods split into two families you must keep straight: mutating (push/pop/shift/unshift/splice/sort/reverse/fill, changes the array in place) and non mutating (map/filter/reduce/slice/find/some/every/flat/concat, returns a new value, leaves the original untouched). Default to non mutating forms, especially on shared state. A perennial trap: sort with no comparator sorts lexicographically, so gives, always pass for numeric sorts.

A plain is fine when keys are known strings/symbols ahead of time and you don't need guaranteed iteration order semantics, a reliable, or non string keys. Its enumeration pitfall: for.in walks the entire prototype chain, not just own properties, which is why you should almost never use for.in on arrays (it'll pick up any custom properties you attached, plus indices as strings) and should prefer for objects generally.

Map fixes what Object can't: any value can be a key (objects, functions, numbers), insertion order is guaranteed for iteration, is O(1), and there's no prototype pollution risk (toString, constructor aren't pre existing "keys" the way they implicitly are on ). Map is natively iterable, for.of over a Map yields pairs in insertion order.

Set stores unique values in insertion order, using the SameValueZero equality algorithm (like except NaN equals itself for Set purposes, so has size 1). It has no indexed access; convert to an array if you need positional access. Deduplicating an array is the classic one liner.

WeakMap/WeakSet hold their keys (WeakMap) or members (WeakSet) weakly: if nothing else references the key object, the garbage collector can reclaim it, and the entry silently vanishes, no manual cleanup required. This is exactly the mechanism you want for a cache keyed by DOM nodes: a regular Map would keep every node alive forever (a real memory leak) even after it's removed from the page; a WeakMap lets the node (and its cache entry) get collected the moment nothing else needs it. The tradeoff: WeakMap/WeakSet are not iterable and have no, because enumerating them would expose non deterministic GC timing to your code. Keys must be objects (or non registered symbols), throws.

The iterable protocol: an object is iterable if it has a method returning an iterator, an object with a method returning. When done is true, iteration ends. for.of, spread, destructuring, and all consume this same protocol, meaning anything you make iterable by implementing automatically works with all of them. Contrast the three loop forms: for.of consumes any iterable and yields values; for.in enumerates enumerable string keys walking the whole prototype chain (rarely what you want, and dangerous on arrays); forEach is a callback style array/array like iteration with no early exit (break doesn't work, you'd need to throw).

A subtlety worth internalizing: the object returned by should generally be a fresh iterator each time, separate from the iterable itself. If an iterable returns this as its own iterator (a combined iterable iterator, which generators actually do), it becomes single use, exhausted after one full traversal, with no way to restart without creating a new instance.

Prove it: Implement on a plain object (e.g., a paginated result set that flattens pages) so it works correctly with for.of, spread, and destructuring, verify each consumer independently. Then write a five scenario decision guide: WeakMap for a DOM node keyed cache, Map for an insertion ordered lookup table, Set for deduplication, plain Object for a fixed key config bag, WeakSet for tracking visited objects during a deep clone without leaking memory.

Level 7, The Event Loop and Async Control Flow.

Capability: Narrate exactly what happens when async code completes; correctly order interleaved sync/microtask/macrotask output; compose promises correctly.

Cluster: single threaded call stack; the event loop's macrotask and microtask queues; why microtasks drain fully before the next macrotask; callbacks/callback hell; promises as state machines; async/await as sugar; Promise.all/allSettled/race/any; floating promises, await in a loop, swallowed rejections.

Teaching.

JavaScript has one call stack: one function executes at a time, run to completion, no other JS code interrupts it mid execution. Async operations (timers, network, disk) are handled outside that single thread, and their completion callbacks get queued rather than run immediately. There are two queues with different priority. The microtask queue holds Promise reaction callbacks (//), async/await resumptions, and queueMicrotask callbacks. The macrotask queue holds setTimeout/setInterval callbacks, I/O callbacks, and UI events.

One iteration of the event loop: pick exactly one macrotask, run it to completion (stack empties), then drain the entire microtask queue, including any new microtasks spawned while draining others, before picking the next macrotask. This asymmetry is the whole model: microtasks always fully exhaust before the next macrotask is even considered, no matter how many new ones get scheduled mid drain. That's why a chain of resolved callbacks always runs before a callback scheduled at the same moment.

One macrotask per loop turn, then the microtask queue drains completely, including microtasks spawned mid drain, before the next macrotask runs.
Common misconception: means "run immediately." It actually means "run after the current task and every pending microtask, at the very next opportunity."

A Promise is a state machine with exactly three states: pending, fulfilled, rejected. Transitions are one way and permanent, once settled, a promise's outcome never changes, which is precisely what makes chaining predictable. Even calling on an already resolved promise still defers the callback to the microtask queue rather than running it inline, synchronous code registered after always logs before the callback fires.

async/await is syntactic sugar over exactly this promise machinery: an always returns a Promise (even if it never awaits anything internally, calling it and forgetting to await/handle the result is a classic bug, since you get a Promise object, not the resolved value). suspends the function, and the resumption after await is scheduled as a microtask once expr settles, meaning every await is a potential yield point where other microtasks (and, once the microtask queue drains, macrotasks) can run.

Concurrent composition, four static methods, each with a distinct contract: resolves with all results once every input fulfills, but rejects immediately the moment any one rejects (fail fast, the other in flight promises keep running in the background, their results discarded); waits for every input to settle regardless of outcome and returns an array of objects, the right choice when partial failure is acceptable; settles as soon as the first input settles, whichever way; fulfills as soon as any input fulfills, rejecting only if all reject (with an AggregateError).

Serial await inside a loop over independent operations is a real, measurable performance bug: waits for each fetch before starting the next, when they could all run at once. The fix is, launch everything simultaneously, then await the aggregate.

Prove it: Given a snippet mixing synchronous console.log, a, and a resolved promise chain, write down the predicted output before running it, justifying every line by which queue it came from and when that queue gets drained. Then take a serial chain of independent awaits and refactor it into a correct Promise.all version, with a second variant using Promise.allSettled for partial failure tolerance.

Level 8, Generators, Lazy Iteration, and the Module Systems.

Capability: Write generators and async generators for lazy/infinite sequences; articulate the structural differences between ESM and CommonJS.

Cluster: generator functions and yield; lazy/infinite sequences; two way communication via; async generators and; ESM (static, live bindings, top level await) vs. CommonJS (require, dynamic, value copies); named vs. default exports; dynamic import; module resolution and the dual package hazard.

Teaching.

A generator function  does not run its body when called, it returns a generator object implementing both the iterator protocol  and the iterable protocol. The body only starts executing on the first call, and each yield pauses execution there, preserving all local state, until the next call resumes it. This is lazy evaluation made concrete: an infinite never actually computes ahead of demand, walk away after taking 5 values and the rest are simply never generated.

Two way communication is the less obvious half of the mechanism: the value you pass to becomes the result of the yield expression currently paused inside the body. The off by one to remember: the value passed to the very first call is always discarded, because the body hasn't reached any yield expression yet to receive it, it only starts running from the top on that first call. Only the second and later calls actually deliver a value inward. delegates to another iterable, forwarding each of its values individually, equivalent to a for.of loop that yields each element, and it works for delegating to another generator too.

Async generators  combine both: every yield effectively produces a Promise, and unwraps each one in turn, calling, awaiting the resulting promise, checking done, and looping. This is the natural shape for paginating an async data source: the caller sees one batch of items at a time, without knowing there's a fetch happening underneath. If the consuming loop breaks early, the generator's is called automatically, letting a inside the generator body clean up, the same cleanup guarantee as synchronous generators.

ESM vs. CommonJS is a structural, not stylistic, difference. ESM's import/export declarations must appear at the top level (never inside an if or function), so the engine can read the entire dependency graph before executing any code, enabling tree shaking and correct handling of circular dependencies. ESM exports are live bindings: if the exporting module later mutates its exported variable, every importer sees the new value immediately, because they're not holding a copy, they're holding a read only reference to the same storage slot. ESM also supports top level await: an await outside any function at a module's top level, which makes any module importing it wait for it to resolve before running, powerful, but dangerous if you await something slow at load time, since it stalls the entire dependent import graph.

CommonJS's require is an ordinary, synchronous function call, you can call it inside an if, a loop, or with a dynamically computed path, none of which static ESM import permits. Critically, require returns a value snapshot taken at call time, not a live binding: if a CJS module later increments its exported count, an importer that already destructured still holds the old value, you'd need to re read the property from the module object, or export a getter function, to observe the change. exports is initially just an alias for module.exports; reassigning breaks that alias (so module.exports stays whatever it originally was), while correctly replaces the whole export, prefer the latter for clarity.

Dynamic import, the function form, is the one way to load a module conditionally or lazily at runtime, in either ESM or CJS files; it returns a Promise resolving to the module namespace object.

The dual package hazard: if a library ships both an ESM entry and a CJS entry, a consumer app can end up loading both, one via import, one via require, which cache separately, producing two independent instances of any singleton, event emitter, or registry the library exports, with no relationship between them and no warning emitted. The mitigations are shipping ESM only where possible, or a thin CJS wrapper that re exports the ESM build via import so only one instance ever exists. The precise resolution rules live in a package's package.json field, verify current Node.js/bundler docs, since these details evolve.

Prove it: Write an infinite lazy generator plus a consumer, and an async generator that paginates a source consumed by. Then author the same small utility once as ESM, once as CJS, and list the concrete behavioral differences you observe (static vs. dynamic resolution, live bindings vs. value copies, top level await legality, circular dependency behavior, extension/ field rules).

Level 9, Errors, Immutability, and Defensive Robustness.

Capability: Design typed, chainable error hierarchies; draw a firm line between const (binding immutability) and Object.freeze (shallow value immutability); write functions that fail loudly.

Cluster: Error and custom subclasses with cause; throw/try/catch/finally; sync vs. async error propagation; unhandled rejection signals; fail fast vs. recover; Object.freeze and const; structural sharing for cheap immutable updates.

Teaching.

captures a stack trace onto and stores your message. Always throw Error instances (or subclasses), never bare strings or objects, only Error instances carry a stack trace, and throwing a string loses that diagnostic information permanently. Subclassing Error is how you build a typed error taxonomy. Two details are easy to skip and both matter: you must explicitly assign this.name, the inherited Error.prototype.name is, so without the override, instanceof checks work but lies about what kind of error this is. And the second argument to Error's constructor, (ES2022), is the mechanism for causal chaining: wrap a low level failure in a domain level error without losing the original, the caller catches the high level ValidationError and can still inspect to find the original SyntaxError with its own stack trace intact.

behaves as expected with one sharp edge: finally always runs, even if try or catch returned a value, and if finally itself returns a value, that value silently replaces whatever try/catch was about to return. This is almost never what you want; use finally exclusively for side effecting cleanup (closing handles, releasing locks), never to produce a return value. A catch block that can't meaningfully handle what it caught should re throw, that's not an anti pattern, it's correct behavior when a handler doesn't own that error type.

The sync/async boundary changes how errors travel. Synchronous throws unwind the call stack looking for a catch. Inside an, a thrown error instead becomes a rejected promise, errors in async code travel as rejected promises, not as raised exceptions, and await is what reverses this, re throwing the rejection reason back into synchronous looking control flow. An unhandled rejection, a promise that rejects with no and no enclosing await/try, is a distinct, environment specific signal: in Node (which, in current Node versions, terminates the process by default), in browsers. Treat a missing rejection handler as seriously as a missing catch block.

The result pattern, returning or instead of throwing, normalizes both synchronous throws and async rejections (and even non Error throws, like a bare string) into one consistent shape a caller can pattern match on, rather than wrapping every call site in.

Fail fast vs. recover is a deliberate design choice, not an accident: a function that receives invalid input should throw immediately, rather than propagating null/garbage several calls deeper where it produces a confusing failure far from its root cause. Recovery, catching a known failure and substituting a fallback, is legitimate, but the discipline is deciding where: recover at the boundary of a feature or user action, and let deep utility functions fail fast, so the feature boundary is the one place deciding whether to retry, fall back, or surface the error to the user.
Common misconception: const makes a value immutable. const locks a binding, not a value, is completely legal. You cannot reassign user to a different object, but you can freely mutate the one it points to.

is the actual value level lock: it makes an object non extensible and marks its own properties non writable/non configurable, assignments silently fail (sloppy mode) or throw TypeError (strict mode). But Object.freeze is shallow: freezing locks timeout but leaves server, a separate, unfrozen object, fully mutable; succeeds even on a "frozen" config. True deep immutability requires recursively freezing every nested object, or better, adopting structural sharing: produce a brand new frozen object on every update by spreading the unchanged parts and overriding only what changed, leaving the original completely untouched and letting unmodified sub trees be shared by reference rather than copied. structuredClone is a built in deep clone for most serializable values (not functions, not prototype chains), useful for handing off a mutable working copy that you re freeze once you get it back.

Prove it: Design a small typed error hierarchy (AppError becomes ValidationError/NetworkError) chaining origins with cause; write a safeCall wrapper that converts both thrown and rejected failures into a consistent result, normalizing non Error throws too; and produce a freeze vs const demo proving Object.freeze's shallowness plus a safe immutable nested update function.

Level 10, Memory, Garbage Collection, and the Runtime Model.

Capability: Reason about object lifetime through reachability; identify classic leak patterns; understand IEEE 754 floating point reality and when to reach for BigInt.

Cluster: how values live in memory; reachability based GC and mark and sweep/generational collection at a conceptual level; classic leak sources and how WeakMap/WeakSet/WeakRef/FinalizationRegistry mitigate them; IEEE 754 floating point reality (, safe integer limits, BigInt); synthesizing every prior level.

Teaching.

The engine manages two memory regions. The call stack holds one frame per active function call, fast, bounded, automatically reclaimed the instant a function returns (runaway recursion exhausting it is a stack overflow). The heap holds everything that can outlive a single call: objects, arrays, closures, function objects, larger, slower to allocate from, and actively managed by the garbage collector. Primitives are value types living directly in a frame; objects are reference types, a variable on the stack holds a pointer into the heap, and two variables pointing at the same object are, concretely, two pointers to the same heap address (which is the real substrate under Level 1's "reference semantics").

Modern engines collect memory via mark and sweep: starting from a set of GC roots (the global object, the current call stack, active closures, running workers), the collector traverses every reference it can follow and marks each reachable object; anything unmarked afterward gets swept. An object is alive if and only if some chain of references connects a GC root to it, nothing else matters. Break every chain and it becomes eligible for collection, regardless of how large, expensive, or recently used it was. Generational GC is the practical optimization layered on top: most objects die young (the "generational hypothesis"), so the heap splits into a frequently collected young generation (nursery) and a less frequently collected old generation for survivors, V8 implements this as Scavenger (young) plus incremental Mark Compact (old); exact algorithm details shift across engine versions, so verify current engine docs rather than trusting fixed numbers.

The classic leak sources are all the same idea wearing different clothes, an unintended reference chain kept a road open to the city center: (1) a closure that captures a large object it doesn't actually need (capture only the derived summary, not the whole dataset); (2) a setInterval/recurring timer never cleared, which keeps its callback, and everything that callback closes over, alive indefinitely (store the timer ID, expose a destroy that calls clearInterval); (3) an event listener registered on a long lived target (window, a global bus) and never removed when its subscriber goes away (store the bound handler, removeEventListener on teardown); (4) a detached DOM node, removed from the document but still referenced by a JS variable, keeping the whole subtree reachable and visible as such in heap snapshot diffs; (5) an unbounded cache, a Map or array that grows forever with no eviction policy, each entry a live reference holding its value in memory.

WeakMap/WeakSet/WeakRef/FinalizationRegistry exist specifically to hold references that do not count toward reachability. WeakMap holds keys weakly, object only keys, non iterable by design (enumerating would expose non deterministic GC timing), ideal for attaching data to objects you don't own, or caches keyed by lifetime matching objects (DOM nodes). WeakSet is the same idea for membership only tracking. WeakRef lets you hold a reference that doesn't prevent collection; returns the object if still alive, or undefined if collected, always guard against the undefined case, never assume a WeakRef target survives. FinalizationRegistry lets you register a cleanup callback that fires after an object is collected, but the spec explicitly warns this timing is non deterministic and may never fire in short programs; use it only as an opportunistic safety net for external resource cleanup, never as your primary lifecycle mechanism (keep explicit destroy/close methods as the real mechanism).

JavaScript's Number is a 64 bit IEEE 754 double: 1 sign bit, 11 exponent bits, 52 explicit fraction bits (53 bits of precision counting the implicit leading bit). Any integer up to Number.MAX SAFE INTEGER (2 53 − 1) is exactly representable; beyond that, consecutive integers can become literally indistinguishable ( is true). Most decimal fractions have no exact binary representation, in binary is a repeating fraction, the same way repeats in decimal, so; this is not a JavaScript bug, it's the fundamental cost of binary floating point, present in every language that uses IEEE 754. The practical fix for money: never do arithmetic in decimal dollars, work in the smallest currency unit (integer cents) and only format back to a decimal string for display; round any rate multiplication (tax, etc.) at the very last step. BigInt  provides arbitrary precision integers with no upper bound, for values genuinely beyond MAX SAFE INTEGER (64 bit database IDs, crypto/blockchain values), but it cannot represent fractions, and cannot be mixed with Number in arithmetic without an explicit conversion, which is by design: it forces you to make the precision tradeoff consciously at the boundary rather than getting silently coerced.

This level is explicitly synthesis: a variable in scope (Level 3) is a reachable reference; a closure (Level 4) keeps its whole captured environment alive as long as it's reachable; class instances (Level 5) hold references to a shared prototype plus per instance own properties; Map/Set hold strong references to their contents while WeakMap/WeakSet (Level 6) don't; a pending promise or scheduled task (Level 7) is itself a GC root, so an unresolved promise closing over a large object keeps it alive until settlement; a suspended generator (Level 8) holds its entire paused frame alive until exhausted or collected; a frozen object or a chained error (Level 9) is still governed by the exact same reachability rules, freezing doesn't affect GC eligibility, and long chains keep every linked error (and whatever it closed over) alive. Every earlier concept about value semantics, async scheduling, and object lifetime converges here into one deliberate, engine aware mental model.

Prove it: Diagnose a simulated leaking module, a widget with an uncleared timer, an unremoved listener, and an unbounded module level cache, naming the exact retaining reference for each leak and fixing it with proper teardown (or a WeakMap/eviction policy). Alongside, write parseMoney/formatMoney/addMoney/multiplyMoney helpers that do all arithmetic in integer cents, proving (in cents) exactly equals (in cents), something the naive float version cannot guarantee.

Glossary.

Abstract equality, Coercing equality operator; converts types via a specified algorithm before comparing.

Abstract operation, A named internal spec algorithm (e.g., ToPrimitive) not directly callable but invoked implicitly by operators.

Array exotic object, An ordinary object that keeps length in sync with its highest numeric index.

Array.from, Builds a new array from any iterable or array like, with an optional mapping function.

async/await, Syntactic sugar over promises for synchronous looking async code; async functions always return a Promise.

async generator; yields values over time (as Promises), consumed via.

Autoboxing, Implicit, transient wrapping of a primitive in its wrapper object when a property/method is accessed on it.

BigInt, Arbitrary precision integer type; cannot mix with Number without explicit conversion.

Binding, An identifier to value association within a scope, created by declarations, parameters, or imports.

Block scope, Scope created by; let/const respect it, var does not.

Call stack, LIFO structure tracking active function invocations.

call / apply / bind, Methods that explicitly set this: immediately with a list (call) or array (apply), or permanently via a new function (bind).

Class, Syntactic sugar over the prototype/constructor pattern; still prototypal delegation underneath.

Closure, A function plus its retained lexical environment, kept alive as long as the function is reachable.

Coercion, Automatic or explicit type conversion.

CommonJS (CJS), Node's original module system; synchronous require, module.exports, value copy exports.

Computed property name, A property key computed at runtime via in an object literal.

Concurrency, Overlapping work via the event loop on one thread; not the same as parallelism.

Dead zone, See Temporal Dead Zone.

Delegation, JavaScript's inheritance mechanism: property lookups walk the prototype chain.

Destructuring, Extracting array elements or object properties into named variables in one expression.

Dynamic import; loads an ESM module asynchronously at runtime, returning a Promise.

ECMAScript (ES), The specification standardizing JavaScript.

Engine, The runtime that parses/compiles/executes JS (V8, SpiderMonkey, JavaScriptCore).

Enumerable, Descriptor flag controlling visibility in for.in/Object.keys.

Error.cause, Second argument option on Error for chaining an original error without losing its stack.

ESM (ECMAScript Modules), Static import/export module system; live bindings; supports top level await.

Event loop, Mechanism that repeatedly picks a macrotask, runs it, drains microtasks, repeats.

Execution context, Internal record holding a scope's variable environment, outer reference, and this binding.

Falsy, Coerces to false.

FinalizationRegistry, Registers a callback fired (non deterministically) after an object is collected.

Floating promise, A created promise that's never awaited or ed; rejections may go unhandled.

for.of, Consumes any iterable via the iterable protocol.

Function declaration, at statement position; fully hoisted.

Function expression, A function assigned to a variable; hoisting follows the variable's keyword.

Garbage collection (GC), Automatic reclamation of memory for unreachable objects.

Generator; pauses at yield, resumes on, producing a lazy sequence.

Getter / setter, Accessor descriptors invoked on property read/write.

Global object, Top level globally accessible object (window/global/globalThis).

Hoisting, Registering declarations during the creation phase, before any statement executes.

IEEE 754, The floating point standard behind JS's Number type.

IIFE, A function defined and invoked immediately, historically used to fake block scope.

Iterable protocol, Contract requiring returning an iterator.

Iterator protocol, Contract requiring returning.

Lexical environment, Runtime record mapping names to storage slots plus a link to the outer environment.

Lexical scope, Scope determined by source position, not call site.

Live bindings, ESM exports reflect the exporter's current value, not a snapshot.

Macrotask (task), setTimeout/setInterval/I/O/UI event callback; one processed per event loop iteration.

Map, Keyed collection accepting any key type, insertion order iteration.

Mark and sweep, GC algorithm: mark all reachable objects from roots, sweep the rest.

Memory leak, Memory kept reachable (and thus uncollectable) longer than intended.

Memoization, Caching a pure function's results keyed by its arguments.

Microtask, Promise reactions/queueMicrotask/MutationObserver; drained fully after every task.

Module, Self contained code unit with its own scope; ESM modules are singletons.

NaN, Invalid numeric result value; the only value not equal to itself; test with.

Nullish coalescing, Returns the right side only when the left is null/undefined.

Number, 64 bit IEEE 754 double; covers integers and fractions plus Infinity/NaN.

Number.MAX SAFE INTEGER, Largest exactly representable integer (2 53 − 1).

Object, Any non primitive; a keyed collection with a prototype link.

Object.create, Creates an object with a specified.

Object.freeze, Shallow immutability: locks an object's own properties; nested objects unaffected.

Object.is, with NaN equals NaN and not equals patches.

Optional chaining, Short circuits to undefined instead of throwing on null/undefined access.

Primitive, One of seven immutable basic types, compared/copied by value.

Promise, Object representing eventual async completion/failure; pending/fulfilled/rejected.

Promise.all / allSettled / race / any, Static composition methods with distinct fail fast/settle all/first wins/first success semantics.

Property descriptor, Internal record of a property's value/accessor plus writable/enumerable/configurable flags.

Prototype chain, Linked objects walked during property lookup.

queueMicrotask, Schedules a callback in the microtask queue directly.

Reachability, An object is alive iff reachable via some reference chain from a GC root.

Reference type, Non primitives; compared/assigned by address.

Rest parameter, Collects remaining arguments into a real array.

Scope, Region where a binding is accessible.

Scope chain, Nested lexical environments walked during name lookup, from innermost outward.

Set, Unique value collection, insertion order, SameValueZero equality.

Shadowing, An inner scope declaration hiding an outer one of the same name.

Signed zero, /; equal under, distinguished by Object.is.

Spread, Expands an iterable or object's own enumerable properties.

Strict equality, No coercion; is the only reflexivity exception.

Strict mode, Restricted JS subset eliminating silent errors; automatic in modules/classes.

structuredClone, Deep clones most built in types without libraries.

Structural sharing, Immutable update technique reusing unchanged sub structures.

Symbol, Guaranteed unique primitive usable as a collision free property key.

Symbol.iterator, Well known symbol identifying the method that makes an object iterable.

Symbol.toPrimitive, Well known symbol customizing an object's ToPrimitive conversion.

Temporal dead zone (TDZ), Period between a let/const/class binding's creation and its declaration line, where access throws.

this binding, this's call time determined value; arrow functions inherit it lexically instead.

Top level await, await at an ESM module's top level, outside any function.

ToPrimitive, Converts an object to a primitive via Symbol.toPrimitive, then valueOf/toString.

try/catch/finally, Exception handling; finally always runs and should never return.

truthiness, Coerces to true; everything except the eight falsy values.

typeof, Returns a type tag string; notably wrong for null, special cased for functions.

undefined, Value of an uninitialized/absent slot; distinct from the intentional emptiness null.

Unhandled rejection, A rejected promise with no catch/await handling it.

Value vs reference, Primitives copy by value; objects copy by reference (the pointer).

var, Pre ES2015 declaration; function scoped, hoisted to undefined.

WeakMap / WeakSet, Object keyed collections holding weakly; non iterable; entries vanish when keys become unreachable.

WeakRef, A reference that doesn't prevent collection; may return undefined.

Wrapper object; almost always a mistake to create explicitly.

yield / yield, Pauses a generator sending a value out (and receiving one back via ); delegates to another iterable.

TL;DR.
Values (L1): Seven primitives copied by value; everything else is a heap object copied by reference. is a permanent bug, check.
Equality (L2): Eight falsy values, whitelist not computation. is a small deterministic coercion loop; never coerces; Object.is patches only NaN and. Prefer over for defaults.
Scope (L3): Everything is hoisted; var initializes to undefined, let/const sit in the TDZ and throw early. var is function scoped; let gets a fresh binding per loop iteration.
Closures (L4): Every function carries its lexical environment, live slots, not value snapshots. That's how private state works, and how memory leaks start.
Objects & this (L5): Property lookup walks the prototype chain; class is sugar over it. this resolves at call time: new explicit (call/bind) implicit  default. Arrows inherit this lexically.
Collections (L6): Map for arbitrary keys/order/size, Set for uniqueness, WeakMap/WeakSet for lifetime matched data. Anything with works with for.of, spread, and destructuring.
Async (L7): One macrotask per loop turn, then the microtask queue drains fully. Promises settle once, permanently. Use Promise.all for parallel independent work, allSettled for partial failure tolerance.
Generators & modules (L8): Generators are pausable, lazy iterators; async generators pair with. ESM is static with live bindings; CJS is dynamic with value snapshots.
Errors & immutability (L9): Throw Error subclasses with cause chaining; async errors travel as rejections until await re throws them. const locks the binding; Object.freeze locks the value, shallowly.
Memory (L10): An object lives iff a reference chain from a GC root reaches it. Leaks are unintended chains: timers, listeners, detached DOM, unbounded caches. Numbers are IEEE 754 doubles, use integer cents for money, BigInt beyond 2 53 − 1.


Part 5. Values Types And The Typeof Map.

L01, Values, Types, and the typeof Map.
The vocabulary layer: Before you can reason about JavaScript behavior, you need an accurate map of what kinds of things exist in the language and what the engine actually knows about them.

Tier: Beginner Lesson handle: Build a helper that returns an accurate category string for any input, correctly distinguishing null, arrays, and functions from plain objects, and a one page cheat sheet of every typeof result with its gotchas annotated.

Intuition.

Imagine you are a postal worker sorting packages. Every package gets a handling label: "fragile," "liquid," "documents." Drop a box labeled "documents" and nothing breaks. Drop one labeled "fragile" and you have a problem.

JavaScript values are the packages. Types are the labels. The catch: the built in labeling machine, typeof, was designed in the first ten days of the language and shipped with a few misprints that can never be corrected, because the web depends on them. Trust it blindly and you will occasionally route a package wrong.

The core mental model has two shelves:
Primitives shelf: values that are data. They sit still. When you copy one, you get a true copy. There are seven kinds.
Objects shelf: values that are containers. They live at an address. When you copy one, you copy the address, not the contents.

Everything in JavaScript is one or the other. The confusion comes from two facts: primitives can temporarily pretend to be objects (autoboxing), and typeof does not always tell you which shelf something is on.

What's Actually Happening.

The Seven Primitives.

JavaScript defines exactly seven primitive types. Memorize this list; it does not change.

string, A sequence of UTF 16 code units. Every string literal, template literal, and String call produces a primitive string. Strings are immutable: silently does nothing in non strict mode and throws in strict mode.

number, A 64 bit IEEE 754 double precision float. This single type covers integers, decimals, Infinity, and NaN. There are no separate integer and float types; everything is a double. Consequences of this will matter deeply in L10 (memory and the runtime model), but note it now.

boolean, Either true or false. That is the entire type.

undefined, A variable that has been declared but never assigned holds undefined. A function with no return statement returns undefined. Accessing a missing object property yields undefined. It is the language's way of saying "this slot exists but has nothing in it."

null, The deliberate absence of a value. Where undefined means "not yet set," null means "intentionally empty." The distinction is semantic convention, not enforced by the engine.

This is the most famous bug in JavaScript. In the original implementation, values were stored as tagged pointers, and the type tag for objects was. null was represented as a null pointer, all zeros, so typeof read its tag as and reported. The mistake was recognized almost immediately but could not be fixed without breaking existing pages. The wart is permanent. You must work around it.

symbol, A guaranteed unique value used as a property key that cannot collide with any other key, including string keys. Created by calling Symbol (not ). Symbols are the mechanism behind well known behaviors like making objects iterable (L06 covers this in depth).

bigint, An integer of arbitrary precision. Created with an n suffix on a literal or by calling BigInt. Exists because number cannot represent integers beyond Number.MAX SAFE INTEGER (2 53 − 1, i.e. ) exactly. You cannot mix bigint and number in arithmetic without explicit conversion.
Common misconception: gives you that exact integer. It does not, the number literal is rounded to before BigInt ever sees it. Use an n literal or a string for values above Number.MAX SAFE INTEGER.

Objects.

Everything that is not a primitive is an object. This includes plain objects, arrays, functions, dates, regular expressions, Maps, Sets, Promises, and class instances. All of them live at a heap address. Assigning one to a variable gives you a reference, a pointer, to that address, not a copy of the contents.

Contrast with primitives:

Copying a primitive duplicates the value; copying an object duplicates only the pointer, so both variables see the same heap data.

This is the entire difference between value semantics and reference semantics. It determines how function arguments behave, how equality works between complex values, and where "why did my object change" bugs come from.

What typeof Actually Returns.

typeof always returns one of eight strings. Here is the complete map:

The standout entries:
null returns, the only primitive that does.
Functions return, they are objects, but typeof gives them their own tag.
Arrays, dates, regex, Maps, Sets, all return. typeof alone cannot distinguish them from a plain.
Common misconception: means x is a plain object. It actually matches null, arrays, dates, regexes, Maps, Sets, and every other non function object. Two extra checks are always required: rule out null, then use Array.isArray / instanceof for specific kinds.

Distinguishing Objects from Each Other.

Once typeof says or, you need other tools to go further., The reliable way to detect arrays. Works correctly across iframe boundaries where instanceof breaks., The nuclear option. Every built in type has an internal tag that this method exposes as a string like. Verbose but unambiguous.

instanceof, Tests whether a constructor's prototype appears in the value's prototype chain. Works for custom classes. Unreliable across iframes (different realms have different Array constructors) and useless on primitives., The only reliable null check. Use it.

Wrapper Objects and Autoboxing.

You can write even though string primitives are not objects. How?

The engine temporarily wraps the primitive in its corresponding wrapper object (String, Number, Boolean) for the duration of the property access, then discards the wrapper. This is called autoboxing. You never see the wrapper; it evaporates immediately.

Creating wrapper objects with new is almost always a mistake: they break typeof and comparisons. without new is fine, it returns a primitive.

Value Semantics vs. Reference Semantics in Practice.

A function that modifies an object argument mutates the caller's object:

The same pattern with a primitive:

The function received a copy of the value; reassigning the local n has no effect on count. This distinction is fundamental to designing functions that either mutate in place or return new values.
Common misconception: "JavaScript passes objects by reference." Not quite, it passes references by value. Mutating obj.x inside a function changes the caller's object, but reassigning the parameter  does not change the caller's variable. If it were true pass by reference, it would.

Equality is also affected. Two objects are equal only if they refer to the same address:

The Workflow (Copy This).

When you encounter an unknown value and need to know what it is, follow this decision tree in order:
Check for null first., if true, stop. Do not use typeof for this.
Call. If the result is anything other than or, you have your answer, the result is directly meaningful for all primitives except null.
If typeof returned, it is callable. It may also be a class; for most purposes, knowing it is callable is enough.
If typeof returned, drill down:
a., if true, it is an array.
b. Check other specific types with instanceof or.
c. Otherwise, treat it as a plain object.

Null check first, then trust typeof for primitives and functions, then drill into with Array.isArray and instanceof.

Write this tree once as classifyValue and call it everywhere instead of scattering ad hoc typeof checks.

Produce the Artifact.

Part 1.

Fill in the function below. The goal: given any value, return a plain English category string. Handle every edge case discussed above.

Test it against every tricky case:

Confirm every line matches the expected output comment before moving on.

Part 2: The typeof Cheat Sheet.

Keep this somewhere you will see it. The annotations matter as much as the values.

Pitfalls.

Pitfall 1: Trusting.

Mistake:

Fix: Always check null before or alongside the typeof check:

Pitfall 2: Treating NaN as a non number.

Mistake:

Fix: Check for NaN explicitly using, not the global isNaN (which coerces its argument first):
Common misconception: the global isNaN tells you whether a value is NaN. It coerces first, is true because is NaN. returns true only if x is actually the NaN value; it is the one to use.

Pitfall 3: Using typeof to detect arrays.

Mistake:

Fix:

Pitfall 4: Creating wrapper objects with new.

Mistake:

Fix: Never use new with String, Number, or Boolean. Use them as plain functions for explicit coercion if needed:

Pitfall 5: Comparing objects by value.

Mistake:

Fix: There is no built in deep equality operator in JavaScript. Your options:
Compare specific properties:
Use (fragile, key order, functions, undefined values all cause issues)
Use a proper deep equal library for complex cases
For arrays with primitive elements, compare length then individual elements

Pitfall 6: Accessing a property on null or undefined.

Mistake:

Fix (modern): Use optional chaining, introduced specifically for this problem:

Understanding that null and undefined are distinct non values, and that neither is an object, is what makes this error predictable rather than mysterious.

Terms Used.

Primitive, A value that is not an object. Primitives are immutable, compared by value, and copied by value. The seven primitives are: string, number, boolean, null, undefined, symbol, bigint.

Object, Any value that is not a primitive. Objects are mutable, compared by reference, and "copied" by reference (the address is copied, not the contents). Arrays, functions, dates, Maps, Sets, and plain objects are all objects.

Value semantics, The behavior where assigning or passing a variable gives the recipient a true copy of the data. All primitives have value semantics.

Reference semantics, The behavior where assigning or passing a variable gives the recipient a pointer to the same underlying data. All objects have reference semantics.

typeof, A unary operator that returns a string describing the rough type of a value. Returns one of. Notably returns for null and for callable objects.

The bug, A historical implementation artifact where returns instead of. It is permanent. Work around it with.

NaN, A value of type number that represents the result of an arithmetic operation that cannot produce a meaningful number (e.g., )., it is the only value in JavaScript not equal to itself. Use to detect it.

Autoboxing, The engine's temporary wrapping of a primitive in its corresponding wrapper object (String, Number, Boolean) when a property or method is accessed on the primitive. The wrapper is discarded immediately after the access.

Wrapper object, An object created by calling, or. Rarely intentional. Has and behaves unexpectedly in comparisons. Avoid., The correct way to test whether a value is an array. More reliable than across execution contexts., Produces a string like or that reveals the internal type tag of any value. Verbose but unambiguous.

instanceof, Tests whether a constructor's prototype is in the value's prototype chain. Works for custom classes; unreliable across iframes.

Optional chaining, Syntax that short circuits property access to undefined if the left hand side is null or undefined, instead of throwing a TypeError.

Going Deeper.

The natural next question after "what are these values" is "how does JavaScript compare and convert between them?" The operator and truthiness checks are built on a coercion algorithm that processes the exact types you learned here. Every surprising comparison, has a mechanical explanation rooted in the type system this lesson established.

L02, Coercion, Truthiness, and Equality picks up here: it takes the seven primitives and two value categories you now know, runs them through the Abstract Equality Comparison algorithm, and turns every mocked JavaScript comparison into a predictable result you can derive rather than memorize.

Before moving on, confirm you can do all of the following without looking at notes:
List all seven primitive types from memory
State what returns and why it is wrong
State what returns and how to actually detect NaN
Explain why is not useful for detecting arrays
Explain why is false
Write classifyValue from scratch and have it pass all the test cases above

Check yourself.
Name the seven primitive types. Which one does typeof misreport, what does it report, and why?
What is the difference between and, and which should you use?
A function receives an object and reassigns its parameter. Does the caller's object change? What if the function had instead done?
Why does typeof alone fail to distinguish an array from a plain object, and what is the correct array check?
What does evaluate to, and why is new with primitive constructors a trap?

Answers
string, number, boolean, undefined, null, symbol, bigint. reports, a permanent bug from the original tagged pointer implementation, where null's all zero representation matched the object type tag. Check null with.
isNaN coerces first, so is true (because is NaN). Number.isNaN returns true only for the actual NaN value, so is false. Use Number.isNaN.
Reassigning the parameter does nothing to the caller, the reference itself was passed by value, so obj just points somewhere new locally. would mutate the caller's object, because both references point to the same heap address.
Arrays are objects, so, the same as, etc. Use, which also works across iframe/realm boundaries where fails.
false. creates a wrapper object; between an object and a primitive is false. Wrapper objects also break typeof (it reports ) and truthiness ( is truthy). Never use new with String/Number/Boolean.

TL;DR.
Every JavaScript value is either a primitive (copied by value: string, number, boolean, undefined, null, symbol, bigint) or an object (copied by reference).
typeof returns one of eight strings and is reliable for every primitive except null, which returns, a permanent historical bug. Check null with, always first.; detect NaN with, never the coercing global isNaN.
All non function objects, arrays, dates, regexes, Maps, Sets, report. Use for arrays; instanceof or for the rest.
Functions (including arrows and classes) report.
Autoboxing lets primitives borrow methods; never create wrappers yourself with.
Objects compare by address: is false; there is no built in deep equality.
References are passed by value: mutating a parameter's properties affects the caller; reassigning the parameter does not.
Classification order: null check becomes typeof becomes Array.isArray becomes instanceof becomes fall back to, that is classifyValue.


Part 6. Coercion Truthiness And Equality.

L02, Coercion, Truthiness, and Equality.
Predict, don't memorize: every surprising JavaScript comparison follows a deterministic algorithm you can trace step by step.

Tier: Beginner Lesson handle: Produce an annotated equality table for a dozen famously confusing comparisons, explaining each via the spec's coercion steps, plus a rule for when is genuinely safe to use.

Intuition.

Imagine an eager translator at a meeting. When one person says "three" and the other writes the numeral, the translator quietly converts one before the comparison happens, following a rigid rulebook, not common sense. Sometimes the translation is sensible; sometimes it's absurd.

JavaScript's operator is that translator. It does not refuse to compare mismatched types, it converts one or both values using a specific, published algorithm in the ECMAScript specification, then compares the results. is a strict referee instead: it rules "not equal" the moment the two values have different types, with no translation at all.

The most important insight of this rung: the spec's coercion steps are short, deterministic, and learnable. Internalize four or five conversion rules and one comparison algorithm, and the trivia falls out automatically.

What's actually happening.

The primitive types and their conversions.

JavaScript has seven primitive types: string, number, bigint, boolean, symbol, undefined, and null (the last two each have exactly one value). When the engine needs to convert between them it uses a small set of internal operations. The spec names them with capital letters; we will use those names throughout.

ToBoolean converts any value to a boolean. The rule is a whitelist of exactly eight falsy values, everything else is truthy:

Every value not on that list is truthy, including, and. The list is the entire specification of ToBoolean; there are no other edge cases.
Common misconception: " is true, so must be falsy." No, is truthy ( runs its branch). never uses ToBoolean; it coerces through numbers and strings, which is a completely separate path from truthiness.

ToNumber converts a value to a number:
true becomes, false becomes
null becomes
undefined becomes NaN
A string is parsed as a numeric literal after stripping leading/trailing whitespace. becomes. becomes. becomes NaN. becomes (hex). becomes NaN (numeric separators are not parsed here).
An object triggers ToPrimitive first (see below).

ToString converts a value to a string:
null becomes, undefined becomes
true becomes, false becomes
Numbers convert to their decimal representation with a few special forms: becomes, becomes (note: loses its sign), Infinity becomes, NaN becomes.
An object triggers ToPrimitive first.

ToPrimitive converts an object to a primitive. It calls the object's method if present; otherwise it tries valueOf then toString (numeric hint) or toString then valueOf (string hint). Plain objects return themselves from valueOf and from toString, so ToPrimitive on a plain object produces. Arrays return their contents joined by commas: becomes, becomes.

The Abstract Equality Comparison.

The full algorithm from the spec is roughly this (simplified slightly for readability):

"Retry" means feed the result back through step 1 from the top. The algorithm loops, but never forever, every retry converts at least one side closer to a matching primitive.

Takeaway: is a loop, convert one side, re enter at the top, and repeat until the types match or a terminal rule fires.

Strict Equality.

Strict equality does not coerce. The rules:
Different types becomes false, always.
becomes false (the one "weird" rule, NaN is not equal to itself, matching IEEE 754).
becomes true (strict equality cannot distinguish signed zeros).
Otherwise: same type, same value becomes true.

Object.is.

is strict equality with two patches:
becomes true
becomes false

It is the correct tool when you need to know "are these the exact same value, including sign and NaN identity." A close cousin, SameValueZero, handles NaN like Object.is but treats and as equal; it is what Array.prototype.includes and Map/Set key lookup use internally.

The operator's dual personality.

is overloaded: numeric addition and string concatenation. The rule:
Call ToPrimitive on both operands (with no hint, so valueOf is tried first).
If either result is a string, convert the other to a string and concatenate.
Otherwise, convert both to numbers and add.

This is why becomes (string wins) but becomes (subtraction has no string mode, so ToNumber runs on both sides).

Nullish  vs. logical OR  defaults.

Both supply fallback values, but they test different things:
returns b when a is falsy. This swallows, and false as well as null/undefined.
returns b only when a is null or undefined. It preserves, and false.

Prefer whenever the value might legitimately be, or false.

Takeaway: is the default, Object.is, and each earn their place only for one specific job.

The workflow (copy this).

Use this process any time you encounter a comparison you cannot immediately evaluate in your head:
Write down both sides with their types. becomes left is object, right is. what? Evaluate the right side first., is on the falsy list? No. So becomes becomes false. Now you have.
Apply the algorithm step by step.
Types differ (object vs. boolean). Go to step 4: convert the boolean to a number. becomes. Now you have.
Types differ (object vs. number). Go to step 5: convert the object with ToPrimitive. becomes becomes. Now you have.
Types differ (string vs. number). Go to step 3: convert the string to a number. becomes. Now you have.
Types match (number vs. number). Strict comparison: becomes true.
Verify against your intuition. If the result surprises you, write it in your table with the chain of steps. Seeing the chain kills the surprise permanently.
Decide whether to use instead. In almost all production code, the answer is yes. See the pitfalls section for the narrow exceptions.

Produce the artifact.

Work through each row in the table below. The "steps" column is partially filled in as a model; complete any that are blank and verify the result in a browser console or Node REPL.

Your extension task: add four more rows using values you encounter in your own code. For each, write the full chain before confirming in the REPL.

After the table, write the following function from memory and annotate each line:

This captures the narrow cases where is genuinely safe:
Comparing against null or undefined intentionally (the idiomatic null check catches both in one expression).
Comparing values of the same type (type match means falls through to immediately).

Pitfalls.

Pitfall 1: Assuming and are close enough most of the time.

The mistake:

When userAge is null, is false (correctly), but is also false even though is. The unpredictability compounds as the codebase grows.

The fix: Use by default. Reserve for the one idiomatic case: to check for both null and undefined simultaneously.

Pitfall 2: Using for default values on numeric or boolean data.

The mistake:

is falsy. cannot distinguish "not provided" from "provided as zero."

The fix: Use when the default should only apply to null/undefined:

Pitfall 3: Using or similar.

The mistake:

is a historical bug in JavaScript that cannot be fixed without breaking the web. It has been in every version of the language.

The fix:

Pitfall 4: Testing for NaN with.

The mistake:

The fix: Use (not the older isNaN, which coerces its argument first):

Or use.

Pitfall 5: Assuming ToBoolean follows ToNumber.

The mistake:

Wrong. ToBoolean is a direct lookup against the falsy list, it does not convert to a number first. is directly on the falsy list. is not on the list, so it is truthy even though is, which is falsy. These are independent operations.

Pitfall 6: Forgetting that prefers strings, does not.

The mistake:

The fix: When you want numeric addition and one operand might be a string, convert explicitly:

Terms used.

Abstract Equality Comparison, The algorithm the spec uses for. Allows type coercion before comparing. Defined as a recursive procedure that retries after conversion.

Strict Equality, The algorithm for. No type coercion; different types are always unequal. Has two quirks: and.

Object.is, A function that performs "Same Value" comparison: like but NaN equals NaN and does not equal.

SameValueZero, The comparison used by Array.prototype.includes and Map/Set keys: like Object.is for NaN, but and are equal.

ToBoolean, Internal spec operation that converts any value to a boolean via the falsy whitelist. and produce the same result; ToBoolean is the spec's name for the operation.

ToNumber, Internal spec operation that converts any value to a number. Key conversions: null becomes, undefined becomes NaN, becomes, non numeric strings becomes NaN.

ToString, Internal spec operation that converts any value to a string. Note: converts to, losing sign.

ToPrimitive, Internal spec operation that converts an object to a primitive by calling, then valueOf, then toString, depending on the hint.

Falsy, A value for which ToBoolean returns false. The complete list: false, null, undefined, NaN.

Truthy, Any value not in the falsy list.

Nullish, A value that is either null or undefined. The operator (nullish coalescing) tests for nullishness, not falsiness.

Nullish coalescing, Returns the right operand only when the left operand is null or undefined. Preserves, and false as legitimate values.

Logical OR, Returns the right operand when the left operand is falsy. Often misused as a default value operator when the left value could legitimately be or.

Coercion, Automatic type conversion performed by the engine without an explicit cast from the programmer. Can be implicit (triggered by an operator) or explicit (triggered by calling Number, String, Boolean).

IEEE 754, The floating point standard that JavaScript's number type implements. The source of behaviors like and.

Going deeper.

To solidify this rung: read the ECMAScript specification section on Abstract Equality Comparison directly. It is shorter than you expect, a single page of numbered steps. Tracing a few examples against the actual spec text transforms your understanding from "I read about this" to "I can derive it."

What to study next: Now that you know where names live (values) and how they interact (coercion), rung 3 asks where identifiers live and when they become accessible. Scope, hoisting, and the Temporal Dead Zone explain why a var declaration in the middle of a function can be read at the top (as undefined) but a let in the same position throws a ReferenceError, and why that distinction matters every time you write a loop.

Check yourself.
List all eight falsy values from memory. Is on the list? Is?
Trace step by step through the abstract equality algorithm. What is the result?
Why is false even though is?
Your function receives a volume level that may be or may be missing. Which operator do you use to default it to, and why not the other one?
What does Object.is change relative to, and which built ins use SameValueZero instead?

Answers
false, null, undefined, NaN. and are NOT on the list, both are truthy.
true. Step 4: false becomes, giving. Step 5: becomes, giving. Step 3: becomes, giving becomes true.
The algorithm never applies ToNumber to null. null matches only step 2; against anything else it falls to step 6 and returns false.
Use. treats as falsy and would replace a legitimate volume of with.
Object.is makes NaN equal itself and distinguishes from. Array.prototype.includes and Map/Set key lookup use SameValueZero: NaN equals NaN, but equals.

TL;DR.
Truthiness is a whitelist: exactly eight falsy values (false, null, undefined, NaN); everything else, including, is truthy.
is deterministic, not random: same types becomes; null/undefined pair becomes true; string vs number becomes ToNumber the string; boolean anywhere becomes ToNumber it; object vs primitive becomes ToPrimitive; then loop.
never coerces; its only quirks are and.
Object.is patches both quirks; includes and Map/Set use SameValueZero (NaN matches, zeros equal).
prefers strings (either side a string becomes concatenation), always go numeric.
swallows all falsy values; only null/undefined, use for defaults on data that can be, or false.
is, a permanent historical bug; check with or.
Check NaN with, never, and avoid global isNaN (it coerces first).
Rule for: use everywhere except the one idiom (catches null and undefined together).


Part 7. Scope Hoisting And The Tdz.

Scope, Hoisting, and the Temporal Dead Zone.
Names have addresses, and those addresses are assigned before a single line runs: understanding the two phase binding process turns every mysterious undefined or ReferenceError into an expected result.

Tier: Novice Lesson handle: Write a quiz of snippets that each log a value, predict the output (value, undefined, or ReferenceError) for every one before running, then explain each result in terms of hoisting phase and TDZ, and convert a var riddled loop bug into a let correct version.

Intuition.

Imagine moving into a new apartment. Before any furniture arrives, the building manager tapes a label to the wall wherever each piece will go: "COUCH, not here yet," "BED, not here yet." On moving day, the movers place each piece where its label says.

JavaScript does exactly this with names. Before executing the first statement of a function (or a file), the engine scans the code and registers every name it will need, every var, let, const, and function declaration. This is the binding phase, and it happens before runtime. Then execution starts, and values get filled in as statements are reached.

The critical insight: the label goes up before the furniture arrives. What you see if you look early depends on the kind of label:
A var label says "not here yet, but feel free to look; you'll see undefined."
A let or const label says "not here yet, and you are forbidden to look until the movers set it down." Trying anyway throws a ReferenceError.
A function declaration label says "already fully assembled and waiting for you."

That forbidden zone between "label goes up" and "furniture arrives" is the Temporal Dead Zone.

What's Actually Happening.

The Two Phases.

When the engine enters a new execution context, a function call, a module, or the global scope, it makes two distinct passes:

Phase 1, Creation (the binding phase). The engine allocates memory for every binding it finds:
Function declarations are hoisted completely: name registered, function object attached. You can call one before its source text appears.
var declarations are hoisted with an initial value of undefined. The name exists from the top of its enclosing function (or global scope); the assigned value is filled in only when the assignment statement runs.
let and const declarations are hoisted too, the name is registered, but placed in the Temporal Dead Zone. The binding exists in memory, but any access before the declaration line throws a ReferenceError.

Phase 2, Execution. Statements run top to bottom. At, the is assigned. At or, the TDZ is lifted and the value is stored, and a const binding cannot be reassigned from that point (though the array itself can still be mutated).

The declaration keyword alone determines what an early access produces.
Common misconception: "let and const are not hoisted." They are hoisted, the names are registered in the creation phase, but they start in the TDZ instead of undefined. The distinction matters (see Snippet 7).

A let/const/class binding exists from the top of its scope but is untouchable until its declaration line runs.

Lexical Scope and the Scope Chain.

JavaScript uses lexical scope: where a name is visible is determined by where it appears in the source text, not by how the code is called at runtime. Names declared inside a scope creating (a function body, an if block, a for loop) are invisible outside it.

To look up a name, the engine walks the scope chain: current scope first, then each enclosing scope, up to the global scope. Reading a name found nowhere throws a ReferenceError; assigning to an undeclared name in sloppy mode silently creates a global (a footgun, see Pitfall 6).

var Lives in the Function, let/const Live in the Block.

var ignores block boundaries. It is scoped to the nearest enclosing function (or the global scope), so a var declared inside an if or for block leaks out:

let and const are block scoped: they live only inside the that contains them.

Function Declarations vs Function Expressions.

A function declaration starts with the function keyword at statement level:

It is fully hoisted: you can call greet anywhere in the same scope, even above where it appears.

A function expression assigns a function to a variable:

The variable follows var/let/const hoisting rules, calling it before the assignment gives undefined (for var, hence a TypeError on the call) or a ReferenceError (for let/const).

The Classic var in a Loop Bug.

The most common real world consequence of var's function scope:

There is only one i binding, in the enclosing function scope. All three callbacks close over the same variable; by the time the event loop runs them, the loop has finished and i is.

let creates a new binding per iteration. Each callback closes over a distinct copy of i.

The Global Object and Accidental Globals.

In a browser, the global object is window; in Node.js, global. Top level var declarations become properties of it; top level let/const do not.

Assigning to an undeclared name in sloppy (non strict) mode creates a property on the global object, an accidental global, a source of hard to find bugs. Use or write ES modules (strict by default) to turn this into an error.

Shadowing.

A declaration in an inner scope can shadow a name from an outer scope:

The outer binding is not modified, it is simply unreachable from inside paint, because the inner declaration wins in scope chain lookup.

The Workflow (copy this).

Follow these steps to predict the output of any snippet involving hoisting, TDZ, or scope:
Identify every scope boundary. Mark each function body and each block. Draw a tree if it helps.
Run the creation phase mentally. For each scope in that tree:
Hoist function declarations fully (name + value).
Hoist var names with value undefined.
Register let/const names as TDZ (no value, access forbidden).
Walk execution top to bottom. At each statement:
At a line: assign value to x.
At a or line: lift TDZ, assign value.
At a name access: walk the scope chain. Is the name found? Is it still in TDZ? Has var been assigned yet?
State the expected output. Each console.log yields one of: a concrete value, undefined (var before assignment, or missing function parameter), or ReferenceError (TDZ access, or name not on the scope chain at all).
Run the code. Compare to your prediction. Investigate every mismatch.
For loop bugs specifically: ask whether each callback closes over a shared var binding or a per iteration let binding.

Produce the Artifact.

Work through each snippet below. Before running any of them, write down your prediction: the exact value logged, undefined, or ReferenceError. Then run them in the browser console or Node.js REPL. After each one, write one or two sentences explaining the result in terms of the creation phase and TDZ.

Snippet 1, var before assignment.

Your prediction (first log):
Your prediction (second log):
Explanation:

Answer

First log: undefined. Second log.

is hoisted in the creation phase and initialized to undefined. The first console.log runs before the assignment, so it sees undefined; after runs, the second log sees.

Snippet 2, let before declaration.

Your prediction:
Explanation:

Answer.

is registered in the creation phase but placed in the TDZ. Any read or write before the line throws; the TDZ lifts only when execution reaches that line.

Snippet 3, Function declaration hoisting.

Your prediction:
Explanation:

Answer.

Function declarations are fully hoisted, name and body, during the creation phase, so greet already holds the complete function object before any code executes.

Snippet 4, Function expression is not a declaration.

Your prediction:
Explanation:

Answer.

is hoisted with the value undefined. At the call site, greet is undefined, and calling undefined throws a TypeError, not a ReferenceError, because the name exists; it just does not hold a callable value.

Snippet 5, var leaks out of a block.

Your prediction:
Explanation:

Answer.

var is function scoped. The if block creates no new scope for var, so x lives in run's scope and is accessible anywhere within it.

Snippet 6, let does not leak.

Your prediction:
Explanation:

Answer.

let is block scoped. y exists only inside the if block's; outside it, the name is on no scope in the chain, so lookup throws.

Snippet 7, Shadowing.

Your prediction (first log inside check):
Your prediction (second log inside check):
Explanation:

Answer

First log: ReferenceError. Second log (never reached).

This is a trap. You might expect the first to reach the outer, but the inner is registered in the creation phase for check's entire scope, placing it in the TDZ for the whole function body. The first log accesses val while it is still in the TDZ, even though an outer val exists, because the inner declaration shadows the outer one throughout the inner scope, including lines above the declaration. This is one of the most surprising TDZ behaviors.

Snippet 8, The classic var loop bug.

Your prediction:
Explanation:

Answer.

is a single binding shared by all three arrow functions. By the time forEach runs the callbacks, the loop has completed and i is; all three closures see that final value.

Snippet 9, Fix the loop with let.

Now rewrite Snippet 8 using let instead of var. Predict the new output, run it, and confirm.

Your prediction:
Explanation:

Answer.

let in a for loop creates a fresh binding for each iteration. Each arrow function closes over its own copy of i, so when the callbacks run later, each sees, or respectively.

Snippet 10, Scope chain lookup.

Your prediction:
Explanation:

Answer.

inner looks up x starting in its own scope (not found), then outer's scope (found: ). It never reaches the global scope. Lexical scoping: the lookup follows the nesting of the source text, not the call stack.

Bonus, const TDZ with a class.

Your prediction:
Explanation:

Answer.

Unlike function declarations, class declarations are not fully hoisted. They are registered like let/const and placed in the TDZ, so using the class before its declaration line throws, surprising developers who expect classes to behave like function declarations.

Pitfalls.

Pitfall 1: Mistaking undefined for "does not exist".

hoisted to undefined and a name that truly does not exist are different outcomes: the former logs undefined, the latter throws a ReferenceError. Treating undefined as proof a variable is undeclared is false.

Fix: Use typeof to safely probe: does not throw even if x was never declared. Otherwise, declare variables where you use them.

Pitfall 2: Assuming let and const are "not hoisted".

The popular shorthand is false. They are registered in the creation phase, they just start in the TDZ instead of undefined. This matters when shadowing (Snippet 7): the inner binding's TDZ covers lines before the inner declaration.

Fix: Say "let and const are hoisted into the TDZ" rather than "not hoisted."

Pitfall 3: Relying on function declaration hoisting across large files.

Full hoisting is a feature, but leaning on it across hundreds of lines forces the reader to jump around to find definitions.

Fix: Define functions before you use them. Reserve hoisting reliance for small, tightly scoped helpers.

Pitfall 4: Using var in loops with callbacks or async code.

Any deferred execution (setTimeout, Promises, event listeners) inside a var loop shares one binding, and the bug only manifests at runtime after values have changed.

Fix: Default to let in all loops. const works as the iteration variable in for.of and for.in (though not in the standard form where would reassign).

Pitfall 5: Treating const as deep immutability.

const prevents reassignment of the binding, you cannot point at a different array, but works fine.
Common misconception: const freezes the value. It only locks the binding. For immutability of the value itself, use Object.freeze (shallow) or an immutability library, a runtime concern, not a scope concern.

Pitfall 6: Accidental globals in sloppy mode.

In sloppy mode, assigning to an undeclared name silently creates a global property, spreading state in hard to track ways.

Fix: Always use in scripts, or write ES modules (strict by default). Strict mode turns silent global creation into a ReferenceError.

Terms Used.

Lexical scope, A scoping model where a name's visibility is determined by its position in the source text. JavaScript uses lexical scope for variable lookups (as opposed to dynamic scope, which would use the call stack).

Scope chain, The linked sequence of scopes the engine walks when looking up a name: current scope first, then each enclosing scope, up to the global scope.

Execution context, The runtime environment created when a function is called or a module is evaluated. Contains the bindings, the outer scope reference, and the this binding.

Creation phase (hoisting phase), The first pass the engine makes over a function or module body, registering all bindings before any statement executes.

Hoisting, The informal name for what happens during the creation phase: names are "lifted" to the top of their scope. More precisely, bindings are created before execution, not physically moved in the source.

Temporal Dead Zone (TDZ), The period between when a let, const, or class binding is created in memory (creation phase) and when its declaration line is reached during execution. Any read or write in this period throws a ReferenceError.

Block scope, Visibility limited to the block containing the declaration. let and const are block scoped.

Function scope, Visibility limited to the enclosing function. var is function scoped.

Shadowing, Declaring a name in an inner scope that matches an outer name, making the outer binding unreachable from the inner scope, for the entire inner scope, including lines before the inner declaration (due to TDZ).

Function declaration, A statement starting with the function keyword at statement position. Fully hoisted: name and body available from the top of the scope.

Function expression, A function assigned to a variable or passed as a value. The binding follows var/let/const hoisting rules, not full hoist rules.

Accidental global, A variable created by assigning to an undeclared name in sloppy mode, which silently becomes a property on the global object.

var in a loop bug, The classic bug where closures created inside a for loop all share the same var scoped counter, capturing the final value rather than the per iteration value.

Going Deeper.

What to study next.
The specification's concept. The ECMAScript spec defines "variable environment" and "lexical environment" as distinct record types. Even a summary reveals why var and let/const differ at the language design level, rather than by arbitrary rule.
Strict mode in depth. MDN's strict mode article enumerates everything it changes (accidental globals, duplicate parameters, with, and more). Strict mode eliminates whole categories of the bugs this lesson covered.
IIFE pattern (Immediately Invoked Function Expressions). Before block scope existed, developers wrapped code in to create a scope boundary and prevent var leakage. IIFEs show why let/const were so significant when introduced.
The with statement and eval. Both can dynamically alter the scope chain at runtime, breaking the lexical scoping guarantee, and both are forbidden in strict mode. Understanding why deepens your intuition for lexical scope as a feature.

Bridge to the next rung.

Rung 4, Closures and Captured State, builds directly on everything here. A closure is a function that retains a reference to the scope in which it was created, keeping those bindings alive after the outer function returns. Now that you know exactly what a binding is, when it is created, and where it lives on the scope chain, you have the foundation to understand which environment a closure captures and why it stays in memory. The var loop bug you fixed here is, at its core, a closure phenomenon, the next rung makes that explicit.

Check yourself.
During the creation phase, what happens to a var declaration, a let declaration, and a function declaration, respectively?
Why does calling a function expression assigned with var before its assignment throw a TypeError rather than a ReferenceError?
In Snippet 7, an outer exists, so why does reading val at the top of the inner function throw?
Why does a var loop counter log from deferred callbacks while let logs?
What does const actually make constant, and what does it not protect?

Answers
var: name registered and initialized to undefined. let: name registered but placed in the TDZ (any access throws). Function declaration: name registered and the full function object attached, so it is callable immediately.
The name greet exists (hoisted var, value undefined), so lookup succeeds, but calling undefined is a TypeError. ReferenceError is for names that are missing or still in the TDZ.
The inner is registered for check's entire scope during the creation phase, shadowing the outer binding everywhere in that scope, including lines above the declaration, where it is still in the TDZ.
var creates one function scoped binding shared by all closures, which read its final value. let creates a fresh binding per iteration, so each closure captures its own copy.
const prevents reassignment of the binding. It does not make the value immutable, object and array contents can still be mutated.

TL;DR.
The engine runs in two phases: creation (register every binding) then execution (fill in values top to bottom).
Access before the declaration line: function declaration becomes works; var becomes undefined; let/const/class becomes ReferenceError (TDZ); never declared becomes ReferenceError.
let and const are hoisted, into the TDZ, not to undefined.
var is function scoped and leaks out of blocks; let/const are block scoped.
Function expressions follow the hoisting rules of the variable they're assigned to, not function declaration rules.
var in a loop = one shared binding (callbacks see the final value); let = fresh binding per iteration.
Shadowing applies to the inner scope's entire body, a shadowed outer name is unreachable even above the inner declaration.
const locks the binding, not the value; mutation still works.
Sloppy mode assignment to an undeclared name creates an accidental global, use strict mode or ES modules.
Prediction workflow: map scopes becomes run creation phase mentally becomes walk execution becomes predict each log becomes run and compare.


Part 8. Closures And Captured State.

Closures and Captured State.
Retained environments: A closure is a function bundled with the lexical environment it was born in, the single most powerful idiom in JavaScript.

Tier: Novice Lesson handle: Implement three small utilities purely with closures, a counter factory, a once wrapper that runs a function at most one time, and a memoize for a pure unary function, then explain exactly what each retained environment holds and why it stays alive.

Intuition.

Picture a backpack.

When a function is defined, JavaScript lets it pack a backpack with every variable it can see at that moment, its own parameters, the local variables of any enclosing function, anything reachable from that scope. When the function later travels somewhere else, gets returned, stored in an array, passed as a callback, it carries that backpack with it. That backpack is the closure.

Here is the critical point: the backpack does not contain copies of those variables. It contains live references to the storage slots themselves. If the value inside a slot changes, the function sees the new value the next time it reads it. The backpack holds keys to the drawers, not photographs of their contents.
Common misconception: Closures capture the value a variable had when the function was defined. They don't, they capture the variable's storage slot. Mutations after capture are fully visible to the closure.

This single idea, inner functions hold live references to the variables of their surrounding scope, explains nearly every "surprising" closure behavior you will encounter.

What's Actually Happening.

The lexical environment.

Every time a block of code runs, the engine creates a lexical environment: a record mapping every name declared in that scope to its current value, plus a reference to the outer lexical environment (the scope chain from L03).

When a function object is created, not called, created, the engine attaches an internal slot to it, pointing at the lexical environment active at that moment. This retained reference is what makes the function a closure. Every function in JavaScript has one; it is not optional.

Every function holds a live pointer up the whole environment chain, that pointer, not the call stack, is what keeps variables alive.

When the inner function is returned and the outer call frame exits, you might expect those variables to be garbage collected. They are not, the inner function's slot still points at that environment, the garbage collector sees a live reference, and the record survives. The outer function's call stack frame is gone; the variable storage remains.

Captured by reference.

add5 carries an that has. When you call, the engine resolves x by walking the scope chain into that retained environment. The makeAdder frame is long gone; x is still there.

Now watch what happens when the slot is mutated after capture:

Both increment and read were created inside the same call, so they share the same, the same value slot. When increment changes it, read sees the new value. This is how closures create private, mutable state.

The scope chain at work.

A closure retains the entire chain, not just the immediately enclosing scope.

inner reads id from outer's environment and tag from the global environment because the chain is live all the way up.

Memory lifetime.

A closure keeps its retained environment alive as long as the function is reachable. Store closures in long lived structures (module level arrays, event listener registries, caches without eviction) and every variable in scope at creation time stays in memory. This is not a bug, it is the mechanism, but it is the main reason closures are the most common source of JavaScript memory leaks.

The Workflow (copy this).

Use this procedure any time you need stateful behavior without a class or a global:
Identify the private state. What data persists across calls, and who may see it?
Write an outer function that owns that state. Declare the variables locally; they will not be accessible from outside.
Write inner function(s) that read or mutate the state. These automatically capture the outer environment.
Return the inner function(s). One function for one operation; an object of functions when several operations share state.
Call the outer function to instantiate. Each call produces an independent closure with its own private environment.
Explain what survives in the backpack. For every closure: "This function retains environment X, containing A, B, C. It stays alive because this function is referenced by Y."

Produce the Artifact.

Three utilities to implement. Each skeleton runs as is; replace every with real code, then answer the "What does the closure retain?" question in a comment.

Utility 1: Counter factory.

Returns an object of methods sharing private state. Each call to makeCounter must produce an independent counter.

Reference implementation (study after attempting):

Each call to makeCounter creates a fresh lexical environment with its own current, start, and step slots, and all four returned methods point at that call's environment. a and b are independent because each invocation produced a separate environment, distinct backpacks.

Utility 2: once.

once is a higher order function: given any function fn, it returns a wrapper that calls fn on first invocation, caches the return value, and returns that cached value on every later call without calling fn again.

Reference implementation:

The wrapper retains three slots: called, result, and fn itself, parameters live in the same lexical environment as the body's local declarations. As long as the wrapper is reachable, all three stay in memory.

A subtle point: after the first call, fn has done its job but remains in memory because the closure still references it. If fn closes over a large data structure, this matters. A production grade once nulls it out:

This is a real world example of deliberately managing what a closure keeps alive.

Utility 3: memoize.

Memoize wraps a pure unary function (one argument, no side effects, same input becomes same output) and caches its results. First call with a given argument runs fn; repeats return the cached value instantly.

Reference implementation:

The wrapper retains two slots: fn and cache. Every unique argument adds one Map entry, and the Map is never garbage collected while the wrapper is reachable, the closure's environment references it.

This is the memoization tradeoff: speed for memory. For a long lived application with many distinct inputs, an unbounded cache grows without limit. Real memoization libraries add LRU eviction, but that is a caching layer concern, not part of the closure mechanism.

Why Map instead of a plain object?

A plain object works for string and integer keys, but Map handles any key type correctly (objects, arrays, null, undefined) and has no inherited properties that could collide with input values like or. Prefer Map as the default cache structure.

Closures Over Loop Variables.

The single most famous closure pitfall. The correct fix requires understanding the mechanism, not just the symptom.

The broken version.

Why? var is function scoped, not block scoped (L03). There is exactly one i for the entire loop, all three functions close over that one slot, and by the time any of them runs the loop has finished and the slot holds.

var gives all closures one shared slot; let gives each iteration its own slot, that difference is the whole bug and the whole fix.

Fix 1: let (the modern way).

let in a for loop creates a new binding for i per iteration. Each iteration's block gets its own lexical environment with its own i slot, so each function closes over a different environment.

Fix 2: IIFE (the pre ES6 way, still appears in legacy code).

The IIFE (Immediately Invoked Function Expression) creates a new function scope each iteration. The current value of i is passed in and frozen as the parameter captured; the inner function closes over captured, not i.

Both fixes work the same way, each iteration gets a distinct slot, which is the clearest possible demonstration that closures capture variable slots, not values.

The Module and IIFE Pattern for Privacy.

Before ES modules were available everywhere, the standard way to hide implementation details was to wrap a library in an IIFE and return only the public API:

The IIFE runs once, creates an environment containing count, step, and validate, and returns an object of closures. That environment is unreachable from outside, the returned methods are the only code that can touch it, so the private variables are effectively encapsulated.

ES modules achieve the same isolation at the file level without the IIFE boilerplate; the mechanism is identical, a lexical environment only the exported functions can reach.

Factory Functions and Partial Application.

A factory function is any function whose job is to produce other functions or objects with closure captured configuration. makeCounter is one. Another pattern you will see constantly: partial application.

Each call to partial produces a closure over fn and presetArgs. double and triple each carry a different presetArgs array in their backpacks. Nothing mutates this environment, but it is still a live retained environment, not a value snapshot.

Pitfalls.
Expecting capture by value.

Mistake: Assuming a closure captures a variable's value at the moment the function is defined.

Fix: The backpack contains the slot, not a copy. If you need a snapshot, copy explicitly:
The var in a loop bug.

Mistake: Using var inside a loop and closing over the loop variable.

Fix: Use let. One new slot per iteration.
Unintentionally keeping large objects alive.

Mistake: A closure that only needs one property of a large object retains the entire object.

Fix: Extract only what you need into a local variable before creating the closure.
Shared state when you wanted independence.

Mistake: Defining an object of functions outside a factory, all sharing one environment.

Fix: Wrap in a factory function so each call creates a fresh environment.
Forgetting that closures survive async callbacks.

Mistake: Assuming a closure's state reflects the value at the time the async callback was registered.

This is not a bug, it is the mechanism working correctly. The closure sees whichever value the slot holds at the moment the function is called, so the returned function reports "pending" before the fetch resolves and "done" after.

Terms Used.

Closure
A function combined with its retained lexical environment, the internal slot that keeps the surrounding scope alive as long as the function is reachable. Every function in JavaScript has one.

Lexical environment
The runtime record that maps each name in a scope to its storage slot, plus a reference to the outer lexical environment. Created fresh every time a block or function executes.

Retained environment
A lexical environment that has outlived the call that created it, kept alive by a closure's reference.

Capture by reference
The behavior whereby a closure holds a live reference to a variable's storage slot, not a snapshot of its value at capture time. Mutating the variable after the closure is created is visible to the closure.

Factory function
A function whose purpose is to create and return other functions or objects, with the returned functions closing over configuration state local to the factory call.

Partial application
Creating a new function by pre filling some of an existing function's arguments via a closure, deferring the remaining arguments to later calls.

IIFE (Immediately Invoked Function Expression)
A function defined and called in the same expression, used to create a private scope. Historically used for module encapsulation before ES modules.

Higher order function
A function that accepts a function as an argument, returns a function, or both. once, memoize, and partial are all higher order functions.

The internal (non accessible from user code) slot on every function object that points to the lexical environment active when the function was created. It is the mechanical definition of "what a closure retains."

Unbounded cache
A memoization cache with no eviction policy, entries accumulate indefinitely. A memory risk for long lived applications with large or diverse input spaces.

Check yourself.
A closure "captures" a variable. What exactly does it capture, and what does it not capture?
makeCounter is called twice, producing a and b. Why don't they share state, mechanically?
Why does the var in a loop version print the final value from every callback, and why does switching to let fix it?
Your memoize wrapper has been running in a server for a month. What is growing, and what keeps the garbage collector from reclaiming it?
In the production grade once, why set after the first call?

Answers
It captures a live reference to the variable's storage slot (via the function's pointer to the enclosing lexical environment). It does not capture a copy of the value, later mutations of the slot are visible to the closure.
Each call to makeCounter creates a fresh lexical environment with its own current/start/step slots. a's methods point at one environment, b's at another, two separate backpacks.
var is function scoped, so the whole loop shares one i slot; every callback closes over that same slot, which holds the final value when the callbacks run. let creates a new binding per iteration, so each callback closes over its own slot.
The Map cache grows by one entry per unique argument. The wrapper function's references the environment holding cache, so as long as the wrapper is reachable, the entire Map (and every cached result) is reachable too.
After the first call, fn is never needed again, but the closure would otherwise keep it, and everything it closes over, alive forever. Nulling the slot releases that reference so the GC can reclaim it.

TL;DR.
A closure = a function + its pointer to the lexical environment where it was created. Every JS function has one.
Closures capture slots, not values, mutations after capture are visible.
Functions created in the same call share one environment becomes shared private mutable state (the factory pattern: makeCounter).
Each call to a factory creates a fresh environment becomes independent instances.
The retained environment stays alive as long as the closure is reachable, the number 1 source of JS memory leaks (unbounded caches, listener registries, accidentally captured big objects).
var in a loop = one shared slot (all callbacks see the final value); let = one slot per iteration. IIFE is the legacy fix.
IIFE modules and ES modules both get privacy the same way: an environment only the exported closures can reach.
once, memoize, partial are higher order functions built entirely on captured state; know exactly which slots each retains.

Going Deeper.

What to study next.
Prototype chain and this (L05 of this series). Closures give you one pattern for encapsulation; prototypes give you another. Class syntax is prototypal delegation with syntactic sugar, and this is resolved by four binding rules at call time, not at definition time, which trips up everyone who has just mastered closures.
WeakRef and FinalizationRegistry. If you want precise control over what a closure keeps alive, modern JavaScript exposes weak references. These are advanced; study them after you have a solid grip on how normal references work.
Functional programming patterns. Closures are the foundation of currying, composition, and transducers. Once you can predict exactly what environment a function retains, you can chain and compose them confidently.
Memory profiling. Open Chrome DevTools becomes Memory becomes take a Heap Snapshot before and after creating a batch of closures. You will see the retained environments as entries in the snapshot. This makes the abstract mechanism concrete.

Bridge to the next rung.

L05 covers objects, the prototype chain, and this binding. Closures provide privacy and state by hiding variables in retained environments. The prototype system provides a different kind of sharing: objects that delegate property lookups to a shared prototype rather than copying methods onto every instance. When to use which is one of the most practically important design decisions in JavaScript. You are ready for it.


Part 9. Objects Prototypes And This.

Objects, the Prototype Chain, and this Binding.
Delegation, not inheritance: JavaScript's object model is a chain of live links between objects, and this is a decision made at call time, not at definition time.

Tier: Intermediate Lesson handle: Recreate a small class hierarchy two ways, once with the class keyword and once with raw prototypes and Object.create, making them behaviorally identical, then write a function whose this resolves differently under all four binding rules and explain each call.

Intuition.

Imagine a company with one canonical employee handbook in the break room. Desks don't hold their own copies, when someone needs the vacation policy, they walk down the hall and read it there. The desk is not the owner of the policy; it is a delegator to the place where the policy lives.

That is the JavaScript prototype chain. When you write and obj has no property called greet, the engine follows a hidden link  to the next object up the chain and looks there, repeating until it finds the property or reaches null. Every object you have ever created participates in this system.

Second twist: when greet is found and called, which object is this inside it? Not the object where the function was defined, the answer depends on how it was invoked. JavaScript decides this fresh at every call site by applying four rules in priority order. Miss this mental model and this is an endless source of bugs; own it and the language snaps into focus.

Class syntax changes none of this. class is a convenience layer that writes the prototype wiring for you. Being able to write the wiring by hand is the proof that you understand what the syntax hides.

What's Actually Happening.

Property Descriptors: What a Property Really Is.

When you write, you create a property descriptor, a small record with up to four slots:

Inspect any property's descriptor with; define one explicitly with Object.defineProperty:

There is a second descriptor shape for accessor properties, properties backed by functions rather than a stored value:

Accessor descriptors have get/set slots instead of value/writable. They look like plain property accesses to callers but run code on every read or write, this is how Vue 2's reactivity system was built, and how many frameworks intercept mutations.

The Prototype Chain.

Every object has an internal slot called. Three ways to interact with it, the correct, spec blessed read, works, but mutating the chain at runtime is slow; avoid in hot code
obj. proto, a legacy accessor kept in the spec only for web compatibility; use getPrototypeOf in production code

When you access obj.prop:
Does obj have an own property named prop? If yes, return it.
Follow to the next object. Repeat step 1.
If is null, return undefined.

You can build the chain manually with, which creates a new object whose is proto:

Property lookup walks this exact chain of links, top to bottom, and stops at the first match or at null.

Constructor Functions and the Property.

Before class existed, the pattern for creating multiple objects of the same "shape" was a constructor function plus its object. The naming trips up newcomers:
Dog.prototype is not the prototype of Dog (the function).
Dog.prototype is the object that becomes of any object created with.

The new keyword does four things:
Creates a fresh empty object.
Sets its to Constructor.prototype.
Calls the constructor with this bound to that new object.
Returns the new object (unless the constructor explicitly returns a different object).

class Is Sugar.

Every class declaration desugars into the constructor function + prototype pattern above. There is no new runtime mechanism, only nicer syntax and a few guardrails (classes are always strict, you cannot call them without new, super wiring is handled for you).
Common misconception: class gave JavaScript "real" class based inheritance like Java or C. It did not, instances still delegate to shared prototype objects through the same chain, and everything class does can be written by hand with constructor functions and Object.create.

Under the hood, extends sets up a two level prototype chain:
= Animal.prototype
Each Dog instance's = Dog.prototype

So walks: instance becomes Dog.prototype (not found) becomes Animal.prototype (found).

The Four this Binding Rules.

this inside a regular function is not captured at definition time. It is resolved at call time by exactly one of four rules, applied in priority order:
Common misconception: this refers to the object a function "belongs to" or the scope where it was written. For regular functions, this is determined entirely by the call site, the same function can get a different this on every invocation.

To resolve this, ask these questions about the call site in this exact order, the first "yes" wins. (Arrow functions skip all of it; see below.)

Rule 1, new binding (highest priority).

When a function is called with new, this is the freshly created object.

Rule 2, Explicit binding via call / apply / bind.

When you explicitly supply a this value using, or, that value wins.

bind returns a new function permanently wired to that this, later call/apply cannot change it. The one exception is new: calling a bound function as a constructor lets the new binding win, and this becomes the fresh object (the bound arguments still apply). This edge case is rare in practice.

Rule 3, Implicit binding.

When a function is called as a method of an object, this is obj.

The crucial trap: the implicit binding is lost the moment you detach the function from the object.

Rule 4, Default binding (lowest priority).

If no other rule applies, this is globalThis in sloppy mode and undefined in strict mode. In a browser globalThis is window; in Node.js it is the global object. This is the rule behind accidental global mutations.

Arrow Functions: Opting Out.

Arrow functions have no this binding of their own. When an arrow function references this, it uses the this of the enclosing lexical scope where the arrow was defined, the same way a closure captures variables.

If start used a regular function instead of an arrow, this inside setInterval's callback would be undefined (strict), because setInterval invokes the callback without an object context, rule 4 applies.

Arrow functions cannot be used as constructors. throws. And call/apply/bind cannot override their this, those calls work but silently ignore the supplied this.

The Workflow (Copy This).

Work through this procedure in a fresh file.

Step 1, Build the class version first.

Write a small two level hierarchy using class: an Animal base class with a name and a speak method, a Dog subclass that overrides speak and adds fetch.

Step 2, Reproduce it with raw prototypes.

Create AnimalProto and DogProto plain objects, wiring DogProto's to AnimalProto via Object.create. Write a factory (or constructor function) for each that initializes own properties. Verify chains correctly.

Step 3, Prove behavioral identity.

Run the same method calls against both the class based and prototype based instances. Output should be identical.

Step 4, Write a four binding test harness.

Write a single function describe that logs this.label. Call it four ways:
Standalone call (default binding)
As a method on an object (implicit binding)
With (explicit binding)
With new after adding to the function body (new binding)

Write a comment predicting each result before you run it.

Step 5, Add an arrow function trap.

Add a method that stores an arrow function in a variable and calls it later (via setTimeout or a plain delayed call). Confirm this inside the arrow still refers to the instance. Then try the same with a regular function and observe the difference.

Step 6, Inspect a descriptor.

Use Object.getOwnPropertyDescriptor on a property you defined. Then use Object.defineProperty to make a property non writable and confirm that re assigning it fails silently (sloppy) or throws (strict).

Produce the Artifact.

Fill in every comment. Do not read ahead, predict first, then run.

Pitfalls.
Losing implicit binding by detaching a method.

Fix: Bind at the point of extraction, or use an arrow wrapper.
Using arrow functions as prototype methods.

Never place arrow functions on prototypes or as object method values if they need the instance. Use regular functions for methods; use arrows for callbacks inside methods.
Confusing Dog.prototype with "the prototype of Dog".

Dog.prototype is the object that instances inherit from. The prototype of Dog itself (as a function object) is Function.prototype, that is what returns. The naming is genuinely confusing; accept it as a historical quirk.
Mutating a shared prototype property.
Common misconception: "assignment and mutation behave the same through the prototype chain." Assigning would create an own property on alice and leave the prototype alone, but mutating (push) walks the chain, finds the shared array, and changes it for every instance.

Fix: Initialize mutable own properties inside the constructor, not on the prototype.
Forgetting that class bodies are always strict.

Even if the surrounding file is sloppy, code inside a class body runs in strict mode. So default binding inside class methods gives, not globalThis. Usually correct behavior, but it surprises developers debugging detached method calls.
Chaining Object.create(null) and then calling methods.

creates an object with no prototype at all, not even Object.prototype. Built ins like, and are unavailable. Useful for true hash maps, but you cannot call standard methods on such objects.
Assuming instanceof checks the prototype chain correctly after reassignment.

instanceof checks whether Constructor.prototype appears anywhere in the object's prototype chain. If you replace Constructor.prototype with a new object after instances exist, those older instances fail instanceof checks.

Terms Used.

Property descriptor, the internal record that stores a property's value (or accessor), along with writable, enumerable, and configurable flags. Inspect with Object.getOwnPropertyDescriptor.

Data property, a property whose descriptor has value and writable slots.

Accessor property, a property backed by get and/or set functions rather than a stored value., the internal slot on every object that points to the next object in the delegation chain. Read via Object.getPrototypeOf.

Prototype chain, the sequence of objects linked by slots, terminated by null. Property lookup walks this chain., creates a new object whose is proto. The canonical way to set up a prototype relationship without constructors.

Constructor.prototype, the object that becomes the of every instance produced by calling Constructor with new.

new binding, the highest priority this rule: when a function is invoked with new, this is the freshly created object.

Explicit binding, supplying this directly via, or.

Implicit binding, this is the object to the left of the dot when a method is called: becomes.

Default binding, the fallback when no other rule applies: globalThis in sloppy mode, undefined in strict mode.

Lexical this, the mechanism by which arrow functions inherit this from the enclosing scope at definition time, bypassing all four binding rules.

writable, descriptor flag controlling whether the value slot of a data property can be changed.

enumerable, descriptor flag controlling whether the property appears in for.in loops and Object.keys.

configurable, descriptor flag controlling whether the descriptor itself can be modified and whether the property can be deleted.

Going Deeper.

Extend the hierarchy. Add a third level, a ServiceDog that extends Dog, first with class, then with raw prototypes. The raw version requires chaining, which makes the chain structure viscerally clear.

Inspect the class generated chain. After defining, run:

The second line surprises most people: extends also wires up the constructor functions themselves so that static methods are inherited. The class machinery sets up two parallel chains, one for instances, one for the constructors.

Study Reflect and Proxy. With descriptors and the prototype chain understood, Proxy becomes approachable: it intercepts fundamental object operations, property get, set, delete, has, defineProperty, getPrototypeOf, and more, via trap functions. It is the mechanism behind Vue 3's reactivity system.

Next rung, L06: Core Collections and Iteration Protocols. The next lesson maps JavaScript's purpose built collection types (Map, Set, WeakMap, WeakSet) to the jobs they suit, then exposes the iteration protocol, the Symbol.iterator contract, that unifies them. You will make a custom object iterable by hand, the same mechanism behind for.of and spread on generators, strings, and DOM NodeLists.

Check yourself.
When you access obj.prop and obj has no own property named prop, what does the engine do, step by step, and when does it stop?
List the four this binding rules in priority order and give a one line call site example of each.
Dog.prototype and are different objects. What is each one, and what role does each play?
Why does storing an arrow function on Counter.prototype break, while an arrow inside a method's setInterval callback works correctly?, why does leak into bob.hobbies, but would not?

Answers
It follows the object's link and checks for an own property there, repeating up the chain. It stops when it finds the property (returns it) or reaches null (returns undefined).
(1) new: becomes this is the fresh object. (2) Explicit: / / becomes this is ctx. (3) Implicit: becomes this is obj. (4) Default: fn becomes undefined in strict mode, globalThis in sloppy.
Dog.prototype is the object that becomes the of every instance made with. is the prototype of the Dog function object itself, Function.prototype normally, or the parent class if.
An arrow has no own this; it captures the this of the scope where it is defined. A prototype level arrow is defined in module/global scope, so this is never the instance. An arrow defined inside a method captures that method's this, which is the instance at call time.
push is a mutation: property lookup walks the chain, finds the single shared array on the prototype, and mutates it for everyone. Assignment  creates a new own property on alice, shadowing the prototype's array without touching it.

TL;DR.
A property is a descriptor: value/writable/enumerable/configurable, or get/set for accessor properties. Inspect with Object.getOwnPropertyDescriptor, define with Object.defineProperty.
Property lookup walks the chain, own property first, then each linked object, until found or null.
makes an object whose is proto; Object.getPrototypeOf reads the link.
Ctor.prototype is what instances of delegate to, it is not the prototype of the constructor function itself.
new does: create object becomes link to Ctor.prototype becomes call with this = new object becomes return it (unless the constructor returns another object).
class is sugar over constructors + prototypes: same mechanism, plus strict mode, mandatory new, and super wiring. extends links both prototype objects and the constructors (for statics).
this in regular functions is resolved at the call site, priority order: new explicit (call/apply/bind) implicit  default (undefined strict / globalThis sloppy).
Detaching a method  loses implicit binding, fix with bind or an arrow wrapper.
Arrow functions have no own this: they capture the enclosing scope's this at definition, ignore call/apply/bind, and cannot be new ed. Use them for callbacks, never as prototype/object methods.
Put mutable state (arrays, objects) on instances in the constructor, never on the prototype, prototype state is shared by every instance.


Part 10. Core Collections And Iteration.

Core Collections and Iteration Protocols.
Right tool, right job: Each collection type exists because a plain object or array was the wrong fit for something real.

Tier: Intermediate Lesson handle: Make a plain object iterable by implementing Symbol.iterator so it works with for.of and spread, then write a decision guide that picks Object vs Map vs Set vs WeakMap for five concrete scenarios.

Intuition.

Picture a busy kitchen with four types of storage:
A drawer (plain Object): named slots, "spatula goes in the utensil drawer." The names are strings and you know them ahead of time.
A whiteboard (Map): you write any label you want, a sticky note, a number, even another object, and look things up by that exact label. Order is preserved.
A basket of unique items (Set): duplicates simply don't stick. You care about membership, not position.
A ghost shelf (WeakMap/WeakSet): items disappear automatically when nothing else in the kitchen cares about them. You never clean it yourself.

Most JavaScript code reaches for the drawer by reflex, even when a whiteboard or basket would serve better. This lesson makes the choice deliberate.

The thread connecting all four is the iteration protocol: a standard contract any value can implement so that for.of, spread, destructuring, and Array.from all work on it without knowing what the value actually is. Arrays, Maps, and Sets speak this protocol natively. A plain object does not, but you can teach it to.

The whole lesson in one decision tree: pick by key type, iteration needs, and whether entries should outlive their objects.

What's actually happening.

Arrays are specialized objects.

An array is an object whose keys happen to be non negative integers, with a length property kept in sync automatically and methods inherited from Array.prototype. Under the hood is not a contiguous block of memory the way C arrays are, it is an object with properties, and. Engines optimize dense integer keyed arrays aggressively, but the model is still objects.

Array methods split into two families you must keep straight:

Mutating (changes the array in place):

Non mutating (returns a new value, original untouched):

The safe habit: prefer non mutating forms in shared state. If you must mutate, be deliberate about it.

Objects as string/symbol keyed maps.

A plain object is fine as a bag of named properties when:
All keys are known strings (or symbols) at write time.
You don't need reliable insertion order (objects do preserve insertion order for string keys in modern engines, but integer like keys get sorted numerically first).
You don't need the key count, because is an O(n) scan.
You don't need a key that is not a string or symbol.

Enumeration pitfalls with plain objects:

Rule of thumb: never use for.in on arrays. Rarely use it on objects; prefer with for.of.

Map: when object falls short.

Map is a key value store where:
Any value can be a key, objects, functions, numbers, DOM nodes.
Insertion order is guaranteed for iteration.
Size is O(1) via.
No prototype pollution, a plain object inherits from Object.prototype, so toString, constructor, etc. are "pre existing keys." A Map has none of that.
Common misconception: should find the entry set with a different object. It won't, Map compares object keys by reference (SameValueZero), never by shape or contents. Two structurally identical objects are two different keys.

Map is iterable out of the box. is the same function as m.entries.

Converting between Map and Object:

Set: membership and deduplication.

Set stores unique values in insertion order. Equality is determined by the SameValueZero algorithm, same as except that NaN equals NaN for Set purposes.

Set has no indexed access ( is undefined). If you need "the third element," convert to an array first. Set is optimized for fast has checks, faster than Array.prototype.includes on large collections because engines can use a hash table internally.

WeakMap and WeakSet: memory safe associations.

The "Weak" prefix means the collection holds its keys weakly, the garbage collector can reclaim the key object if no other strong reference exists, and the entry silently disappears.

WeakMap rules:
Keys must be objects (since ES2023, non registered symbols are also allowed).
Not iterable. No. No.
Use it to associate private data with an object without preventing that object from being collected.

WeakSet rules:
Values must be objects.
Not iterable. No.
Use it to tag objects (e.g., "has this DOM node been initialized?") without leaking memory.

If you used a regular Map here, the Map would keep the DOM node alive forever, a classic memory leak.

The iteration protocol.

JavaScript defines two related protocols:

Iterable protocol: an object is iterable if it has a method at Symbol.iterator that returns an iterator.

Iterator protocol: an iterator is an object with a next method that returns. When done is true, iteration ends. The value at that point is typically undefined or an optional "return value" (generators use this).

Every iteration consumer is just this handshake: get an iterator once, then call next until done is true.

Built in collections (Array, Map, Set) are iterables: their returns a separate iterator object (an "Array Iterator," "Map Iterator," etc.) that tracks position. Those iterator objects are themselves also iterable, they return themselves, which is why for.of works on directly.

What consumes iterables:

for.of vs for.in vs forEach:
Common misconception: for.of and for.in are interchangeable. They are opposites in practice: for.of consumes the iteration protocol and yields values; for.in enumerates string keys, including inherited ones, and is almost never what you want on an array.

Implementing Symbol.iterator.

The contract spelled out in full, then applied:

The iterator returned by is separate from the iterable here. That separation matters: multiple independent for.of loops over range each get their own iterator with their own current. If the iterable returned this as the iterator (a combined iterable iterator), it would be single use, a common gotcha with generators.

The workflow (copy this).

Follow these steps in order when learning this rung:
Audit your reflex. Look at code you've written recently. Every time you used a plain object, ask: did it need non string keys?? Guaranteed iteration order without prototype concern? If yes to any, that should have been a Map.
Build the Array method instinct. Before writing any array operation, ask: "does this need to mutate, or can I return a new value?" Default to non mutating. Reach for map/filter/reduce before push/splice.
Implement Symbol.iterator from scratch. Do not reach for a generator yet (that is rung 8). Write the long form: an object literal with returning another object literal with next. This is the mechanical foundation generators abstract over.
Verify the protocol with all four consumers. After implementing Symbol.iterator, confirm it works with:
for.of
spread into an array
destructuring
Write the decision guide. For each scenario below, name the right collection and write two sentences of reasoning before looking at the answers.
Run the WeakMap example with DevTools. Open the browser memory profiler. Create a WeakMap, attach a large object as both a key and in the value. Remove the external reference to the key. Force a GC run. Observe that the entry is gone. This cannot be done with a regular Map, verify that too.

Produce the artifact.

Part 1: Make a plain object iterable.

Fill in the skeleton. The object represents a paginated result set. When iterated, it should yield each item in pages in order, flattening across pages.

Reference implementation (attempt before reading):

Part 2: The collection decision guide.

Five concrete scenarios. For each one: name the right collection, explain why in one or two sentences, and write a minimal code example.

Scenario A, Cache keyed by DOM node

You want to memoize the result of a layout calculation for DOM nodes. Multiple nodes may be active at once, but when a node is removed from the page you don't want the cache to keep it alive.

Why not Map? A Map would hold a strong reference to the node, preventing GC even after the node is removed from the DOM.

Scenario B, Ordered lookup table (insertion order matters)

You are building a wizard with steps. Each step has a string key and metadata. You need to iterate the steps in the order they were registered, and also look up a step by its key in O(1).

Why not plain object? Technically works for string keys, but you get prototype keys in the mix (constructor, toString, etc.) unless you use, and the intent is less clear.

Scenario C, Deduplication

You receive an array of user IDs from an API that may contain duplicates (paging artifacts). You need a unique list to pass to a downstream service.

Why not filter + indexOf? Array.prototype.includes is O(n) per call, so deduplication becomes O(n²). Set is O(n) total.

Scenario D, Configuration bag with known string keys

You have a module that accepts configuration options: timeout, retries, baseUrl. All keys are known at write time, all are strings, and you will access them by name, not iterate them in any particular order.

Why not Map? Map adds ceremony (, everywhere) with no benefit when all keys are known strings. Plain object is the right abstraction here.

Scenario E, Tracking "visited" objects without leaking memory

You are writing a deep clone utility. To handle circular references, you need to track which objects you have already visited during the traversal. When the clone is done, those tracked references should not be kept alive.

Why not a regular Set? A regular Set would keep every source object alive for the duration of the program (or until the Set itself is collected). WeakSet lets GC reclaim them as soon as they go out of scope naturally.

Part 3: for.of over a Map, Set, and custom iterable.

Confirm you can use for.of uniformly across all three:

Pitfalls.

Pitfall 1: Sorting numbers without a comparator

Array.prototype.sort converts elements to strings by default. Always pass a comparator when sorting numbers.

Pitfall 2: Using a DOM node as a plain object key

Pitfall 3: Making the iterable return this as the iterator

Return a fresh iterator object from so each iteration is independent.

Pitfall 4: for.in on an array

Pitfall 5: WeakMap key must be an object (or non registered symbol)

Pitfall 6: Expecting Set to deduplicate objects by value

Pitfall 7: Forgetting that spread creates a shallow copy
Common misconception: "copies the array," so the copy is fully independent. Spread (and Array.from, and slice) gives you a new array, but the elements are the same references. For deep independence, you need a deep clone.

Pitfall 8: Mutating an array while iterating it

Modifying array length during for.of produces surprising results because the iterator captures a reference to the array, not a snapshot. Collect items to remove, then process after the loop.

Terms used.

Array, An object whose keys are non negative integer indices, with a maintained length property and a rich set of methods on Array.prototype.

Mutating method, An array method that modifies the array in place and typically returns the modified array or a count (e.g., push, sort, splice).

Non mutating method, An array method that returns a new value and leaves the original array unchanged (e.g., map, filter, slice).

Map, A key value collection that accepts any value as a key, preserves insertion order, and exposes.

Set, A collection of unique values that preserves insertion order, deduplicates using SameValueZero equality, and exposes.

WeakMap, A key value collection with object only keys held weakly; entries are automatically removed when the key object has no other strong references. Not iterable.

WeakSet, A collection of objects held weakly; used for membership tagging without preventing GC. Not iterable.

Iterable protocol, The contract requiring an object to expose a method that returns an iterator.

Iterator protocol, The contract requiring an object to expose a next method returning pairs.

Symbol.iterator, The well known Symbol that identifies the method JavaScript calls to begin iteration.

SameValueZero, The equality algorithm used by Map keys and Set values: same as except NaN equals NaN.

for.of, A loop that consumes any iterable by calling and advancing through next calls.

for.in, A loop that enumerates the own and inherited enumerable string keys of an object; generally avoided on arrays.

Spread operator, When applied to an iterable (e.g., ), pulls all values out by invoking the iterator protocol.

Destructuring, Syntax that pulls values from an iterable (or properties from an object) into named variables; array destructuring consumes the iterable protocol.

Array.from, Converts any iterable or array like to an array, with an optional mapping function as a second argument.

Going deeper.

The iteration protocol is not just a consumer feature, you can also produce values lazily through it. The next rung (L07) covers the event loop and async; the rung after that (L08) extends the iterator protocol with generator functions, which let you pause execution mid function and resume it, and async generators, which combine lazy production with awaitable values. A generator is nothing more than a function that automatically manages the state machine you wrote by hand in the paginated example above, the raw contract is exactly the prerequisite for generators to make sense.

Check yourself.
Why does a regular Map cause a memory leak when keyed by DOM nodes, but a WeakMap does not?
What does need to return, and what method must that return value have?
Name two consumers of the iterable protocol other than for.of.
When should you reach for a plain object over a Map?
Why does return the second time when the iterable returns this as its iterator?

Answers
A Map holds strong references to its keys, so even after the DOM node is removed from the page, the Map keeps it (and its entry) alive. A WeakMap holds keys weakly: once no other strong reference to the node exists, the GC can reclaim it and the entry disappears automatically.
It must return an iterator: an object with a next method that returns objects, with signaling the end.
Any two of: spread, array destructuring, /, /.
When all keys are known strings (or symbols) at write time, you access them by name rather than iterating, and you don't need or non string keys, e.g., a fixed configuration shape.
Because the iterable and the iterator are the same object, iteration state (count) lives on it and is never reset. The first spread exhausts it; the second spread gets immediately. Returning a fresh iterator object from fixes this.

TL;DR.
Arrays are objects with integer string keys and a synced length; know which methods mutate (push, sort, splice) vs return new values (map, filter, slice), default to non mutating.
Plain Object: fixed, known string keys accessed by name. Map: any key type, guaranteed insertion order, O(1), no prototype baggage.
Set: unique values via SameValueZero (reference identity for objects, NaN equals NaN); dedupe with.
WeakMap/WeakSet: object keys held weakly, entries vanish with GC; not iterable, no. Use for caches and tags keyed by objects (e.g., DOM nodes).
Iterable protocol: returns an iterator; iterator protocol: next returns.
Consumers of iterables: for.of, spread, destructuring, Array.from, Promise.all.
Return a fresh iterator from, returning this makes the iterable single use.
Never for.in on arrays; sort without a comparator sorts lexicographically; spread copies are shallow; don't mutate an array mid for.of.


Part 11. The Event Loop And Async Control.

L07, The Event Loop and Async Control Flow.
One stack, two queues: JavaScript's concurrency model explained from the ground up so you can predict and control async behavior.

Tier: Advanced Lesson handle: Order the output of a snippet mixing synchronous logs, and resolved promise callbacks BEFORE running it and justify the sequence via the queues, then refactor a serial chain of awaited independent calls into a correct parallel Promise.all version.

Intuition.

Picture a short order cook working alone at a diner counter. One cook, one set of hands, one griddle, work cannot happen in parallel. The cook finishes each ticket completely before picking up the next. That is the call stack: one thing at a time, run to completion.

Beside the griddle sit two trays of waiting work:
The left tray holds high priority follow ups the cook left themselves mid task ("when you flip that pancake, immediately add butter"). The cook clears every item on it before glancing at anything else.
The right tray holds new customer orders that arrived while the cook was busy. These only get picked up when the left tray is empty and the griddle is clear.

In JavaScript:
The call stack is the cook's hands, one frame executes at a time.
The microtask queue is the left tray, Promise callbacks, queueMicrotask, MutationObserver. The engine drains this queue completely after every task.
The macrotask queue (also called the task queue or callback queue) is the right tray, setTimeout, setInterval, I/O callbacks, UI events. Each event loop iteration picks exactly one macrotask, runs it to completion, then drains microtasks again.
The event loop is the cook's rhythm: check the griddle becomes clear left tray becomes pick one right tray item becomes repeat.

What's actually happening.

The call stack.

JavaScript engines maintain a stack of execution contexts. Calling a function pushes a frame; returning pops it. The global script itself is the bottom frame. "Run to completion" means: once the engine picks up a task, it runs until the stack is empty, no other JavaScript can interrupt it mid execution.

The event loop tick.

One iteration of the event loop (simplified):
Pick one macrotask from the macrotask queue and push it onto the stack.
Run it to completion (stack empties).
Drain the entire microtask queue, if a microtask enqueues another microtask, that new one also runs before any macrotask is picked.
Optionally: perform a render step (browser only, between tasks, if the display needs updating).
Go back to step 1.

One macrotask per loop; the microtask queue is drained exhaustively, including newly spawned microtasks, before the next macrotask is picked.

The crucial asymmetry: microtasks are drained exhaustively after every task, even if they keep spawning new microtasks. A macrotask must wait until the microtask queue is empty.

Macrotasks vs microtasks, the complete list.

Promises as state machines.

A Promise is an object in one of three states:
Pending, the initial state; the outcome is not yet known.
Fulfilled, the operation succeeded; the promise holds a value.
Rejected, the operation failed; the promise holds a reason.

Settlement is one way and permanent, a fulfilled or rejected promise can never change state again.

That permanence is what makes chaining predictable, once a promise settles, every or registered on it is enqueued as a microtask. Even on an already resolved promise, the callback is enqueued asynchronously, never called inline:
Common misconception: " on an already resolved promise runs its callback immediately." It never does, Promise callbacks are always deferred to the microtask queue, so registration order in sync code never changes the guarantee that the current task finishes first.

async/await is syntactic sugar.

returns a Promise. suspends the function, enqueues the resumption as a microtask once expr settles, and yields control back to the event loop. Everything after an await is effectively a callback.

A is synchronous (inside greet before the await). At the await, control returns to the caller, which logs B. Then the microtask fires and logs C.
Common misconception: "await pauses the whole program." It only suspends the enclosing async function; the caller and the rest of the event loop keep running. Also, async does not move work to another thread, everything still runs on the single main thread.

Predicting interleaved output, the mental model in practice.

Walk through it:
Sync phase (the current task): prints; schedules as a macrotask; enqueues as a microtask (the promise is already resolved); prints. Stack empties.
Drain microtasks: runs.
Pick next macrotask: runs.

Output:

The key insight: (Promise) always beats (setTimeout) even though both were scheduled in the same synchronous run, because microtasks drain before the next macrotask is picked.

Concurrent composition.

When you have multiple independent async operations, running them serially with await wastes time:

Promise.all waits on all promises at once and resolves when all settle:
Common misconception: "Promise.all starts the promises." The work starts the moment you call fetchA / fetchB, a promise represents work already in flight. Promise.all just aggregates the results. The serial version is slow because the await delays calling fetchB, not because Promise.all has special launching powers.

The four static composition methods and when to reach for each:

The workflow (copy this).

Step 1, Read the snippet, label each line's destination before running it.

For every line, classify it as: sync (runs now), microtask (Promise/await), or macrotask (setTimeout/I/O). Write the labels as comments.

Step 2, Simulate the event loop on paper.

Step 3, Verify by running the snippet.

If your prediction was wrong, identify which queue you mis classified and re read the rules.

Step 4, Audit your async functions for serial awaits.

Search for patterns like:

Step 5, Refactor independent awaits to Promise.all.

Step 6, Handle errors explicitly.

With Promise.all, a single rejection rejects the whole array. Decide: use around the, or switch to Promise.allSettled if partial failure is acceptable.

Produce the artifact.

Part A, Predict the output (do this before running).

Before running this, write out the expected output line by line and explain which queue each log comes from and in what order the queues are drained. There are six log statements, predict all six.

Hint: 's handler returns a promise, so needs extra microtask hops, but hops within the same drain still all finish before any macrotask. And is a microtask enqueued during a macrotask, it drains before is picked up.

Expected output:

Work through why each line appears where it does. If you got it right without peeking, you own this mental model.

Part B, Refactor serial to parallel.

Here is a function that fetches a user's profile, their list of posts, and their follower count from three independent API endpoints:

Your task:
Identify that all three fetches are independent (none depends on the result of another).
Rewrite loadDashboard using Promise.all so all three start simultaneously.
Add a so a rejection from any one call is surfaced cleanly rather than becoming an unhandled rejection.
Write a second version using Promise.allSettled that returns partial results when one call fails, so the dashboard renders with whatever it has.

Skeleton to fill in:

Part C, Microtask starvation demonstration.

Write a function that enqueues microtasks in a loop and observe that it can starve the macrotask queue:

Predict the output. Then ask: what happens if you call? (The macrotask still cannot run until all microtasks finish, the browser tab may freeze while the microtask queue drains.)

Pitfalls.
Floating promises (fire and forget without handling rejection).

A promise that is not awaited and has no becomes a floating promise. In Node, unhandled rejections emit an unhandledRejection event and by default crash the process. In browsers, you get an uncaught promise error in the console.

Fix: Always await, chain, or deliberately store the promise if you want to handle it later.

If fire and forget is intentional, be explicit:
await inside a loop (serial when you wanted parallel).

Fix: Use Promise.all with to launch all requests simultaneously:

If you need results processed as each one arrives (not after all settle), attach a to each promise as you launch it, or consume an async iterable with. If you need to limit concurrency (e.g., max 3 at a time), use a concurrency limiting utility rather than serial awaits.
Assuming setTimeout(fn, 0) runs immediately.

does not mean "run right now." It means "put this in the macrotask queue after the current task and all pending microtasks complete." At minimum, the callback runs one full event loop iteration later, and if the microtask queue is busy, potentially much later.

Fix: Use or when you need to defer to the end of the current microtask drain, not to a future macrotask. Use setTimeout when you genuinely want to yield to rendering or other macrotasks.
Promise.all short circuits on first rejection.

This can cause resource leaks if the still running promises do cleanup work.

Fix: Use Promise.allSettled when you want all outcomes regardless of individual failures. If you use Promise.all and some promises have cleanup logic, ensure the cleanup fires whether or not the aggregate promise is awaited.
Async functions that look synchronous.

An async function always returns a Promise, even if it never uses await internally. The caller must await it.

Fix: Be consistent, if a function is async, always await its return value. If a function has no async work, don't mark it async.
Swallowed rejections in chains.

Fix: Always terminate a chain with:

Or use with, which reads more naturally for multi step flows.
try/catch does not catch rejected promises without await.

only catches synchronous throws and rejections from awaited expressions. A non awaited promise rejection flies right past the catch.

Fix: Either await inside the try, or attach to the returned promise.

Terms used.

Call stack, The runtime data structure tracking which function is currently executing and which function called it. JavaScript has a single call stack; execution is single threaded.

Run to completion, The guarantee that once a task starts executing on the call stack, no other JavaScript code can interrupt it until the stack is empty.

Event loop, The scheduling mechanism that repeatedly picks one macrotask, runs it to completion, drains the microtask queue, and repeats.

Macrotask (also: task), A unit of work sourced from the macrotask queue: timer callbacks (setTimeout, setInterval), I/O callbacks, UI events. The event loop processes one macrotask per iteration.

Microtask, A unit of work sourced from the microtask queue: Promise reaction callbacks (, ), queueMicrotask, MutationObserver. The entire microtask queue is drained after every task, even if new microtasks are enqueued during draining.

Microtask queue, The queue holding microtasks, drained exhaustively after every task before the next macrotask is picked.

Macrotask queue, The queue (sometimes called the callback queue or task queue) holding macrotasks. The event loop picks exactly one per iteration.

Promise, An object representing the eventual completion or failure of an async operation, in one of three states: pending, fulfilled, or rejected.

Pending, The initial state of a Promise before it has settled.

Fulfilled, The state of a Promise that has resolved with a value.

Rejected, The state of a Promise that has failed with a reason (error).

Settled, A Promise that is either fulfilled or rejected (not pending). Settlement is permanent.

Promise chaining, Connecting multiple / calls so each step receives the resolved value (or thrown error) from the previous step, creating a sequential async pipeline.

async function, A function declared with the async keyword. Always returns a Promise. Enables await inside its body.

await, An operator used inside async functions. Suspends the function until the awaited expression (Promise) settles, then resumes with the resolved value (or throws the rejection reason). The resumption is scheduled as a microtask.

Floating promise, A Promise that is not awaited and has no handler, meaning rejections will be silently lost (or trigger unhandledRejection).

Promise.all, Static method that takes an array of promises and returns a new Promise that fulfills with an array of all values when every input fulfills, or rejects immediately when any input rejects.

Promise.allSettled, Static method that waits for all input promises to settle (regardless of outcome) and returns an array of result objects with status, value, and reason fields.

Promise.race, Static method that returns a Promise that settles with the outcome of whichever input promise settles first (fulfill or reject).

Promise.any, Static method that returns a Promise that fulfills with the first input to fulfill, or rejects with an AggregateError if all inputs reject.

queueMicrotask, Browser and Node API that directly enqueues a function as a microtask without going through the Promise machinery.

Callback hell, The deeply nested callback structure that emerges when sequential async operations are written with raw callbacks, making code hard to read and error handle. Promises and async/await were designed to escape it.

Concurrency, Multiple operations in progress at the same time. JavaScript achieves concurrency through the event loop (interleaving tasks), not through threads.

Parallelism, True simultaneous execution on multiple CPU cores. JavaScript's main thread is not parallel (though Web Workers and worker threads provide true parallelism for compute work).

Going deeper.

Microtask starvation in the wild, In production, recursive queueMicrotask loops (or Promise chains that never yield) can pin the event loop, freezing UI or blocking I/O callbacks. Profiling tools in DevTools (Performance tab, flame charts) show event loop utilization. Learn to read these before you build high frequency async code.

Node.js phases, Node's event loop has distinct phases (timers, poll, check, close callbacks) with their own queues. setImmediate vs behavior differs depending on whether code runs inside or outside an I/O callback. The process.nextTick queue is drained even before the Promise microtask queue in Node. If you work in Node, read the official libuv event loop documentation.

AbortController, When you launch parallel work with Promise.all, you often want to cancel in flight requests if one fails or if the user navigates away. AbortController and AbortSignal give you cancellation semantics for fetch and other cancelable async APIs.

Concurrency limiting, Promise.all over a large array launches all operations simultaneously, which can overwhelm a server or hit rate limits. Libraries like let you set a maximum number of concurrent operations. Understand the pattern even if you implement it from scratch: a semaphore that tracks active slots and queues excess work.

Generators and async generators, Rung 8 reveals that generators are the mechanical substrate beneath async/await: desugars to a state machine implemented with generator like behavior. Understanding generators lets you build custom async iteration (reading a paginated API as an async iterable, streaming results one at a time rather than waiting for all pages).
Bridge to L08: You now understand how the event loop schedules async work. Rung 8 pulls back one more layer to show you how JavaScript represents suspended execution, generators, and how that mechanism powers both lazy sequences and async iteration, giving you tools to process infinite or slow data streams without blocking the event loop.

Check yourself.
A snippet contains a sync console.log, a, and a. In what order do they run, and why?
What is the one asymmetry between how the event loop treats macrotasks and microtasks?
Why does on an already resolved promise still run after the surrounding synchronous code?
Two awaited calls are independent. Why is slower than, mechanically?
Why doesn't a around (no await) catch the fetch rejection?

Answers
Sync log first (current task), then the callback (microtask drain), then the timeout (next macrotask). Microtasks always drain before the next macrotask is picked.
One macrotask is processed per loop iteration, but the microtask queue is drained exhaustively after every task, including microtasks enqueued during the drain.
Promise reactions are always enqueued as microtasks, never invoked inline, even when the promise is already settled, so the current task runs to completion first.
In the serial version, y isn't even called until x's promise settles, so the durations add. With Promise.all, both calls fire immediately and the promises settle concurrently, so total time ≈ the max duration.
only catches synchronous throws and rejections surfaced by await. An un awaited promise's rejection happens later, on a future microtask tick, after the try block has already exited.

TL;DR.
JavaScript is single threaded: one call stack, run to completion, a task can't be interrupted by other JS.
Two queues: microtasks (Promise reactions, queueMicrotask, MutationObserver) and macrotasks (setTimeout, I/O, UI events).
Each loop tick: run one macrotask becomes drain the entire microtask queue (including newly spawned ones) becomes maybe render becomes repeat.
Therefore Promise callbacks always beat scheduled in the same task; recursive microtasks can starve macrotasks and freeze the UI.
callbacks are never invoked inline, even on already settled promises they defer to the microtask queue.
is Promise sugar: code after await resumes as a microtask; await suspends only the enclosing function, not the program.
Promises are one way state machines: pending becomes fulfilled or rejected; settlement is permanent.
Independent awaits in sequence waste time, refactor to Promise.all (all or nothing), allSettled (partial OK), race (first settle), any (first success).
Un awaited promises float: rejections escape and become unhandled, always await, or explicitly fire and forget with a.


Part 12. Generators Iterators And Modules.

L08, Generators, Lazy Iteration, and the Module Systems.
Pull, don't push: generators let you describe infinite sequences and consume them only as fast as you need them; modules let you describe dependencies so the runtime can load them in the right order.

Tier: Advanced Lesson handle: Write a generator that produces an infinite lazy sequence with a consumer, plus an async generator that paginates an async data source consumed by; then author the same tiny utility as both an ESM module and a CJS module and list the concrete behavioral differences.

Intuition.

Imagine a vending machine that manufactures the snack only after you press the button. It makes one, hands it over, then waits for the next press. If you walk away after three bags, the rest are never made. That is lazy evaluation in a sentence.

A JavaScript generator is that vending machine. You call it once to get the machine (the generator object), then press the button repeatedly by calling. The function body runs up to the next yield, hands you the yielded value, and freezes, preserving its entire local state, until the next press. The body never runs ahead of your demand.

The machine also has an inbox slot: you can push a coin in with the button press, and the machine reads it to decide what to make next. That is two way communication, yield sends a value out and can receive a value back via.

The module system operates on a different axis but shares the same structural insight: describe the shape of a dependency at authoring time, let the runtime figure out the wiring. ESM (ECMAScript Modules) does this statically, the engine reads every import before executing any code, builds a graph, and resolves live bindings. CommonJS does it dynamically, require is a function call that runs at execution time and returns a snapshot of the exported object at that moment.

What's actually happening.

Generator mechanics.

A generator function is written with (the asterisk is mandatory; is the conventional placement). Calling it does not execute the body. It returns a generator object that implements both the iterator protocol (next) and the iterable protocol. The body only starts running on the first call.
Common misconception: Calling a generator function runs its body. It doesn't, it only builds the generator object. Not a single line of the body executes until the first.

Each call returns. While there are more yields to reach, done is false. When the function returns (explicitly or by falling off the end), the final call returns.

Because a generator object is also iterable (its returns this), you can pass it directly into for.of, spread syntax, or destructuring, all of which call in a loop and stop at.

Two way communication is the less used superpower. The value passed to becomes the result of the yield expression inside the body:

Every resumes the frozen body by handing value to the pending yield, and the body runs until the next yield sends a value back out.

The first starts execution and runs to the first yield; any value passed to that first call is discarded, no yield expression is waiting to receive it yet. This off by one is the single most common source of confusion.
Common misconception: delivers x to the yield you're about to reach. Wrong direction, it delivers x to the yield the body is currently paused on. That's why the first 's argument goes nowhere.

delegates to another iterable. is equivalent to a for.of loop that yields each element individually. It works with any iterable, including other generators.

return and throw complete the generator protocol. terminates the generator immediately with. injects an exception at the current yield point, catchable with inside the body.

Async generators.

Async generators use. Each returns a Promise of, and unwraps them one at a time:

The caller never sees the individual fetches, just one batch at a time, delivered lazily:

If the loop exits early (break or an exception), the async generator's return method is called automatically, giving the body a chance to clean up resources in a block, the same cleanup mechanism as sync generators.

ESM, ECMAScript Modules.

ESM is the static module system baked into the language specification. The key properties:

Static structure. import declarations must appear at the top level of a file (not inside an if or a function). The engine reads all imports before executing any code and builds a complete dependency graph. This enables tree shaking, principled circular dependency handling, and top level await.

Live bindings. An ESM import is not a copy. It is a live read only binding to the exported variable in the originating module. If module A exports and later increments it, module B's imported count sees the new value automatically. This is fundamentally different from CJS.
Common misconception: copies the current value of count. It doesn't, it creates a read only window onto A's variable. When A mutates it, every importer sees the change.

Top level await. An ESM module can await at the top level. The module becomes an async task in the dependency graph, and anything that imports it waits for it to resolve before executing. Impossible in CJS.

Named exports and default exports.

A module can have both. Named exports are idiomatic for utilities because they are statically analyzable (bundlers can tree shake them). Default exports are common where a framework expects one thing per file (React components, etc.).

Dynamic import. To load a module lazily at runtime, based on a condition, a route, or user action, use the function form import:

This returns a Promise resolving to the module namespace object. It is the only way to load ESM conditionally, and it works in both ESM and CJS files.

CommonJS (CJS).

CJS is the module system Node.js shipped with, and the ecosystem's default for roughly a decade before ESM landed.

Dynamic require.

require is an ordinary function call. It executes synchronously, running the target file top to bottom if it has not been loaded before, then returning module.exports. Because it is just a function call, you can call it inside an if, inside a loop, or with a computed path, none of which ESM's static syntax allows.

Value snapshot, not live binding.

You imported the value, not a live reference. To observe changes you must re read the property from the module object  or export a getter function.

module.exports vs exports.

exports starts as a reference to module.exports. Assigning adds to the same object; assigning severs the reference, and the file exports the original empty object. Prefer when replacing the whole export.

Which system runs a file in Node.js today:

Extension wins outright; files defer to the nearest package.json's field, defaulting to CJS.

The dual package hazard.

If you ship a package with both an ESM entry and a CJS entry (a "dual package"), consumers can end up loading both at runtime, one via import, one via require. The two module systems cache separately, so you now have two copies of your module's state: two instances of any singleton, event emitter, or registry you export. Mitigations: (a) ship ESM only if your minimum Node version allows it; (b) if you must dual package, write a thin CJS wrapper that re exports the ESM via import so there is only one instance.

Verify the current Node.js and bundler documentation for the exports field in package.json, conditional exports is the right tool for dual package wiring and the details evolve.

The workflow (copy this).

Part 1, Sync lazy generator
Write that yields 0, 1, 2. infinitely.
Write that collects the first n values into an array and returns it. Use for.of internally, do not call manually.
Verify: returns.
Write and as generator adapters (they accept an iterable and yield a transformed iterable). Compose them to get the first 5 even squares from naturals.

Part 2, Two way communication
Write. On each call it should yield the running total so far. Test it manually with three calls.

Part 3, Async generator
Write a helper using setTimeout wrapped in a Promise.
Write that yields the current timestamp every intervalMs milliseconds, indefinitely.
Write a consumer that uses to collect 4 ticks, then breaks. Verify cleanup by putting a in ticker and logging when it exits.

Part 4, The module systems
Create a tiny utility that exports one named export  and one default export (a description string). Write it twice:
clamp.mjs (ESM, using export / )
clamp.cjs (CJS, using )
In a separate ESM file, import both with import and with. Note any differences.
Write down, in comments or a README, the five behavioral differences you observe (see Produce the artifact below).

Produce the artifact.

Below is a skeleton. Fill in every comment. Do not skip the finally block or the module comparison section.

When you run the sync portion you should see:

When the async portion resolves (roughly 400ms later):

Pitfalls.

Calling the generator function repeatedly creates a new generator each time.
is safe. But, the second take resumes from where the first left off (value 5), not from 0. If you need two independent sequences, call naturals twice.

The first value is always discarded.
In, the value passed to the first is thrown away, the body starts from the top and pauses at the first yield before it can read anything. Only the second and later calls deliver values to yield expressions. Comment your startup call  to communicate intent.

for.of on a generator consumes it.
Generators are one shot. Once exhausted, every subsequent returns. To make a re startable sequence, wrap the factory call.

Forgetting await in.
Writing instead of throws a TypeError, an async generator implements Symbol.asyncIterator, not Symbol.iterator, so it is not sync iterable. The error message ("is not iterable") can be confusing when the object plainly looks like a generator; the missing await after for is the tell.

in an async generator does not await a plain Promise.
in an async generator works with sync iterables (yields each element in sequence) and with other async generators. But applied to a bare Promise does not await it, use or restructure.

Default export vs named export misnaming in CJS interop.
When a CJS module is imported into ESM via, the CJS module.exports object becomes the ESM default import. To get named values, destructure the default. Named import syntax  may work in some bundlers and newer Node versions but is not guaranteed everywhere, verify your toolchain's behavior.

Confusing exports and module.exports in CJS.
exports is a convenience reference that initially points at module.exports. Reassigning breaks the reference; module.exports remains an empty object. Always use when replacing the whole export.

Top level await stalls the entire import graph.
Any module that imports a module with a pending top level await will not begin executing until that await resolves. A slow database connection or a fetch at module load time blocks everything downstream. Reserve top level await for truly essential initialization and document it.

The dual package hazard is silent.
If your package ships both ESM and CJS, Node can load both entry points, and your singleton (a cache, a registry, a global event bus) exists twice with no relationship between the copies. No warning is emitted; the symptom is mysterious state inconsistency. Audit your package.json exports field and check bundler behavior in your specific toolchain.

Terms used.

Generator function
A function that, when called, returns a generator object rather than executing its body immediately.

Generator object
The value returned by calling a generator function. Implements both the iterator protocol (, ) and the iterable protocol.

Iterator protocol
An object that has a method returning pairs.

Iterable protocol
An object that has a method returning an iterator. for.of, spread, and destructuring consume iterables.

yield
The keyword inside a generator that pauses execution and sends a value out. Also receives a value back when is called with an argument.

Delegates to another iterable, yielding each of its values in turn.

Lazy evaluation
Computing values only when they are demanded, not in advance. Generators are the primary lazy evaluation mechanism in JavaScript.

Async generator
A generator that can await inside its body. Its returns Promises, consumed by.

A loop that unwraps the Promises produced by an async iterator, one at a time, awaiting each before continuing.

ESM (ECMAScript Modules)
The language standard module system. Uses import/export at the top level, builds a static dependency graph before execution, and provides live bindings.

CJS (CommonJS)
Node.js's original module system. Uses require (a synchronous function call) and module.exports, returning a snapshot of exported values at call time.

Live binding (ESM)
An ESM import is a read only reference to the exported variable, not a copy. It reflects mutations made in the originating module after import time.

Value snapshot (CJS)
require returns the value of module.exports at the time of the call. Subsequent mutations to the exporting module's variables are not visible through the snapshot.

Named export
An export identified by a specific name. Importers use syntax.

Default export
One per module anonymous export. Importers choose any local name.

Dynamic import
The function form of import that returns a Promise resolving to the module namespace object. The only way to conditionally or lazily load an ESM module at runtime.

Dual package hazard
The risk that a package shipping both ESM and CJS entries gets loaded twice in the same runtime, creating two independent module instances.

Top level await
An await expression at the top level of an ESM module (outside any function). The module pauses until the awaited value resolves; dependent modules wait as well.

package.json field
Controls whether files in a package are treated as ESM  or CJS (default). and extensions always override this field.

Going deeper.

Generators:
Read the ECMAScript specification section on GeneratorObject to understand the state machine (suspended, running, completed, closed) formally.
Study the iterator helpers proposal (, finished/Stage 4 and shipping in modern engines) which adds, and others directly to the iterator prototype, replacing many hand rolled generator adapters.
Explore how Redux Saga and RxJS use generators and observables for managing complex async side effect flows.
Understand the relationship between generators and coroutines, JavaScript generators are single threaded coroutines, sharing conceptual DNA with Python generators and Lua coroutines.

Modules:
Read the Node.js documentation on ESM interoperability, the exports conditional field in package.json, and the flag. These details evolve with each Node release.
Study how Rollup's tree shaking relies on ESM's static structure, it cannot tree shake CJS because arbitrary code might depend on any export at runtime.
Learn about import.meta, the ESM equivalent of dirname/ filename in CJS, and import.meta.url for path resolution in ESM files.
Investigate the bundler specific behavior of named imports from CJS modules (Webpack, Rollup, esbuild each handle this slightly differently).

Bridge to Rung 9, Errors, Immutability, and Defensive Robustness:
You have now built generators that can throw into their bodies and modules that export frozen interfaces. The next rung deepens both ideas: how to design error taxonomies that compose cleanly (using cause chaining), and how to use Object.freeze, Object.seal, and structural cloning to make state that cannot be mutated out from under you. The same defensive thinking that makes a generator's finally block trustworthy applies to every public boundary in a production codebase.

Check yourself.
What does calling a generator function do, and when does the body actually start executing?
In two way communication, why is the value passed to the first always discarded?
Module A (ESM) exports and later increments it. Module B (CJS) does the equivalent with. What does an importer of each see after the increment, and why?
What happens if you write instead of?
What is the dual package hazard, and what is the symptom when it bites?

Answers
It returns a generator object without running any of the body. The body starts executing on the first call and runs until the first yield.
Because delivers its argument to the yield the body is currently paused on. Before the first, the body hasn't started, so no yield is waiting to receive anything, the argument goes nowhere.
The ESM importer sees, imports are live read only bindings to the exporting module's variable. The CJS importer still sees, require returned a snapshot of the value at call time; only re reading the property off the module object (or a getter) shows the change.
A TypeError is thrown: async generators implement Symbol.asyncIterator but not Symbol.iterator, so plain for.of finds nothing iterable.
A dual package (shipping both ESM and CJS entries) can be loaded through both systems in one process; the two module caches are separate, so any exported singleton exists twice. The symptom is silent, mysterious state inconsistency, no warning is emitted.

TL;DR.


Part 13. Errors Immutability And Robustness.

L09, Errors, Immutability, and Defensive Robustness.
Fragile vs. production grade: Code that breaks loudly and predictably, with state that cannot be mutated out from under you, is the difference between software that survives contact with the real world and software that fails mysteriously at 3 a.m.

Tier: Expert Lesson handle: Design a small typed error hierarchy (ValidationError, NetworkError) using cause to chain origins, write a wrapper that converts both thrown and rejected failures into a consistent result, and produce a freeze vs const demo proving why Object.freeze is shallow and how to do a safe immutable nested update.

Intuition.

Picture a hospital operating room. Two things are non negotiable:
When something goes wrong, everyone hears about it immediately and precisely. Not a vague "problem occurred" but "patient O2 saturation dropped below 90, check the ventilator." The signal is typed, specific, and carries context about what caused it.
The surgical tray is set once and stays set. Nobody swaps out instruments mid surgery, so every hand reaching in gets exactly what it expects.

JavaScript's error system and immutability tools are your versions of these two guarantees. Without them: errors are strings caught by some try/catch three levels up with no idea what actually failed, and objects are quietly mutated by a function you thought was a pure reader. With them: typed, chainable errors that carry full causal history, and values that are structurally locked so change always produces a new copy you can inspect.

This is not defensive programming as bureaucracy. It is defensive programming as precision engineering, the minimum mechanism that makes failures loud and state trustworthy.

What's actually happening.

The Error object and its subclass protocol.

Every JavaScript runtime provides Error as a constructor. When you, the engine captures a stack trace on and stores your message in. The property defaults to.

Subclassing Error is the standard way to introduce typed errors:

Two details matter here.

You must set this.name explicitly. The prototype chain gives you unless you override it. Without the assignment, instanceof works but lies.

The options object (specifically options.cause) is the ES2022 error cause mechanism. When you pass to super, the original error is stored on this.cause. This is the key to causal chaining, you can wrap a low level failure in a domain level error without discarding the original stack trace.

Now the caller catches a ValidationError and can inspect to find the original SyntaxError with its own stack. No information is lost.

throw / try / catch / finally, the actual control flow.

throw is a statement. You can throw anything, a string, a number, an object literal, but you should always throw an Error instance because only Error instances carry stack traces.

behaves like most languages with one critical wrinkle: finally always runs, even when the try block returns. A return inside finally replaces any value being returned from try or catch:

This is almost never what you want. Use finally for cleanup side effects (closing handles, releasing locks), never for producing return values.

catch receives whatever was thrown. If it cannot handle the error, re throw it:

Re throwing is not an antipattern, it is the correct behavior when a catch block encounters an error type it does not own.

Synchronous vs asynchronous error propagation.

Synchronous throws bubble up the call stack frame by frame until caught. If nothing catches them, they terminate the current execution and (in browsers) surface as an uncaught exception.

async functions transform their internal throws into rejected promises. This is the key model shift: in async land, errors travel as rejected promises, not as thrown exceptions. await reverses this: it re throws the rejection reason back into synchronous looking control flow inside the async function.

Caption: the same error travels two different roads, sync throws unwind the stack, async throws become rejections, and await is the bridge that turns a rejection back into a throw.

If the caller uses without a try/catch, the rejection propagates up to the next async boundary or becomes an unhandled rejection.
Common misconception: around a call that returns a promise does not catch the rejection unless you await it inside the try. catches nothing, the promise rejects later, outside the block.

Unhandled promise rejections are a distinct runtime signal. Browsers fire an unhandledrejection event on window; Node.js fires. In current versions of Node.js, an unhandled rejection terminates the process by default. Treat missing rejection handlers as bugs in the same category as missing catch blocks.

The result pattern, converting failures to values.

A powerful technique from functional programming is to make functions return a discriminated union, either a success value or an error, rather than throwing. Callers then pattern match on the shape instead of wrapping every call in try/catch.

This wrapper normalizes both synchronous throws and async rejections into the same shape. The caller never has to reason about which kind of failure happened, it just checks result.ok.

const bindings vs frozen values.

This is one of the most reliably misunderstood things in JavaScript.

const creates a binding that cannot be reassigned. It says nothing about the value itself:
Common misconception: const makes a value immutable. It only locks the variable name to the object; the object's properties remain fully mutable unless you freeze them.

makes an object non extensible and marks all own properties as non writable and non configurable. Assignments to frozen properties silently fail in sloppy mode and throw a TypeError in strict mode.

But Object.freeze is shallow. It only freezes the immediate properties of the object. Nested objects are not frozen:

This is the trap. Shallow freeze gives a false sense of security for nested data. To achieve deep immutability you must either recursively freeze (risky with shared references) or adopt a structural sharing approach where every update produces a new frozen object rather than mutating in place.

Structural sharing for immutable updates.

The idiomatic JavaScript approach is spread + freeze:

The original object is never touched. For large nested objects, unmodified sub trees are genuinely shared by reference, only the path you changed is copied:

Caption: an immutable update copies only the changed path, everything else is shared by reference, so updates are cheap and the old version stays intact.

structuredClone is available in modern runtimes and produces a deep copy of most serializable values. It is useful when you need to hand a mutable working copy to code that expects to own its input, then freeze the result when you get it back.

Fail fast vs. recover.

Fail fast means detecting an invariant violation as early as possible and throwing rather than continuing with corrupt state. A function that receives null when it expects an object should throw immediately rather than propagate null until it causes a confusing TypeError five calls later.

Recovery is the deliberate decision to catch a known failure mode and continue with a fallback. Not all errors should crash the program, a failed network request for a user avatar should produce a default icon, not terminate a session.

The discipline is in deciding which errors are recoverable at which call site. Rule of thumb: recover at the boundary of a feature or user action, not deep inside utilities. Utilities should fail fast and let the feature boundary decide whether to retry, fallback, or propagate to the user.

Error boundaries in async code.

In long running servers and browser applications, you need a top level handler that catches everything the lower layers failed to handle:

These are not the primary error handling mechanism. They are the fire extinguisher on the wall, you hope never to use them, but their presence means a missed catch somewhere produces a clear crash log instead of silent data corruption.

The workflow (copy this).

Step 1, Design your error taxonomy before writing handlers.

List the distinct failure categories your feature can produce. Give each a class name. Ask: does the caller need to distinguish these types at runtime? If yes, each needs its own class. If a caller will treat them all the same way, a single class with a field may suffice.

Step 2, Create base and leaf classes.

Step 3, Always chain causes.

When catching a low level error and re wrapping it, pass the original as cause:

Step 4, Write a safeCall wrapper for consistency.

Use it at feature boundaries. Deep inside utilities, keep throwing.

Step 5, Apply Object.freeze at the right layer.

Freeze configuration and constants when they are created. For domain objects that change, use update functions that return new frozen copies:

Step 6, Add top level unhandled rejection handlers in entry points.

In every Node.js entry point, add. In browsers, add.

Step 7, Verify your error hierarchy with instanceof.

Produce the artifact.

Below is the full skeleton. Fill in the sections, run it in Node.js or a browser console, and verify each assertion passes.

What you have built:
A three level error class hierarchy  with explicit and chaining.
A safeCall async wrapper that normalizes every failure mode, sync throw, async rejection, and non Error throw, into one consistent shape.
A demonstration that const locks a binding while Object.freeze locks properties shallowly, and that nested objects require explicit freeze.
An updateServerPort utility that produces new frozen objects rather than mutating, proving structural sharing.

Pitfalls.

Pitfall 1, Forgetting to set this.name in subclasses.

Symptom: err.name returns even for ValidationError instances.

Cause: Error.prototype.name is. Subclass prototypes inherit this unless you set it.

Fix: Always set (or the appropriate class name) in the constructor body after super.

Pitfall 2, Catching everything and hiding errors.

Symptom: Code silently continues in a corrupt state. Bugs are invisible.

Fix: Only catch errors you can meaningfully handle at that call site. Re throw anything else. A console.error without a re throw is usually a bug.

Pitfall 3, Using finally to return a value.

Symptom: Callers always receive the finally return value regardless of outcome.

Fix: Use finally only for side effects (closing resources, decrementing counters). Never return from a finally block.

Pitfall 4, Assuming const means immutable.

Fix: If you need the value to be immutable, at creation time. const alone is insufficient.

Pitfall 5, Trusting Object.freeze for nested objects.

Symptom: "Immutable" config gets silently modified.

Fix: Deep freeze all nested objects, or use an update function pattern that produces new frozen copies at every level.

Pitfall 6, Missing unhandled rejection handlers in Node.js.

Symptom: A rejected promise with no produces no visible error in development, but silently corrupts data or hangs a request in production. In current Node.js, it will terminate the process, which is better than silent corruption, but still a surprise.

Fix: Wire up in every entry point. Treat an unhandled rejection as a bug on the same level as an uncaught exception.

Pitfall 7, Throwing non Error values.

Fix: Always. The safeCall wrapper in this lesson normalizes non Error throws into Error instances, but the stack information is already lost by the time normalization happens.

Pitfall 8, Swallowing cause when re wrapping errors.

Symptom: The outer error has no, so you cannot find the original failure.

Fix: Always pass when wrapping:

Pitfall 9, Deep freezing objects with shared references.

If two parts of your state share a reference to the same nested object, deep freezing from one side freezes it for both. Freezing a shared object is usually fine, immutability is the goal, but deep freezing objects you do not own (e.g., objects returned by third party libraries) can cause unexpected TypeErrors elsewhere.

Fix: Deep freeze only objects you own and control. For shared data, use structural sharing (spread into new frozen objects) rather than freezing in place.

Terms used.

Error subclass, A class that extends Error to produce a typed, named error object. Requires explicit this.name assignment and calling.

cause, A property on Error instances (ES2022) that holds the original error that caused this one. Set via. Enables causal chaining without losing stack traces.

throw, The statement that interrupts normal execution and begins unwinding the call stack looking for a catch block. Should always throw an Error instance., The synchronous exception handling construct. catch receives the thrown value. finally runs unconditionally and should never produce a return value.

unhandled rejection, A rejected promise that has no or around its await. Fires unhandledRejection on process in Node.js and unhandledrejection on window in browsers.

result pattern, A convention of returning or instead of throwing, so callers use pattern matching instead of try/catch. Normalizes sync and async failure into one shape.

fail fast, The practice of throwing immediately upon detecting an invariant violation rather than continuing with invalid state. Produces errors that are close in time and space to the root cause.

const binding, A variable declaration that prevents reassignment of the identifier. Does not make the referenced value immutable., A runtime operation that makes an object's own properties non writable and non configurable, and prevents new property addition. Freeze is shallow, nested objects are unaffected.

shallow immutability, Immutability that applies only to the top level properties of an object, not to nested values.

deep immutability, Immutability that applies recursively to all nested objects. Achieved by recursively calling Object.freeze, or by using an update function that produces new frozen copies at every level.

structural sharing, Producing a new immutable object by spreading unchanged parts and overriding only what changed. The unchanged sub trees are shared by reference rather than copied, making updates efficient.

structuredClone, A built in runtime function that produces a deep copy of most serializable values (not functions, not DOM nodes). Useful for producing a mutable working copy before re freezing.

error boundary, A top level handler that catches any error not handled by lower layers. In Node.js: and. In browsers: window.onerror and.

Check yourself.
You catch a SyntaxError from JSON.parse and want to throw a ValidationError instead, without losing the original stack. What exactly do you pass, and where does the original error end up?
Why does err.name return for a subclass that forgot one line in its constructor, and what is that line?, which of these succeed? Why?, the fetch rejects but the catch never runs. Why, and what is the fix?
Where should you recover from errors, and where should you fail fast?

Answers
Pass as the second argument to the error constructor. The original error is stored on the new error's property, with its own stack intact.
Error.prototype.name is and subclass prototypes inherit it. The missing line is in the constructor after super.
throws (const binding cannot be reassigned). fails, silently in sloppy mode, TypeError in strict mode, because the top level is frozen. succeeds because Object.freeze is shallow; cfg.db is a separate unfrozen object.
fetchUser returns a promise; without await, the rejection happens after the try block has already exited, so it becomes an unhandled rejection. Fix: inside the try (in an async function), or attach.
Recover at feature/user action boundaries (retry, fallback, message to user). Fail fast deep inside utilities, throw immediately on invariant violations and let the boundary decide.

TL;DR.
Subclass Error for typed errors; always set this.name explicitly and call.
Chain origins with ES2022, wrap low level failures in domain errors without losing the original stack.
Only throw Error instances; strings and object literals carry no stack trace.
finally always runs and its return overrides try/catch returns, use it for cleanup only.
Async functions convert throws into rejected promises; await converts rejections back into throws. only catches a rejection if you await inside the block.
Unhandled rejections kill the Node.js process by default, wire / window unhandledrejection in every entry point as a last resort, not primary handling.
The result pattern  via a safeCall wrapper normalizes all failure modes at feature boundaries; utilities should keep throwing (fail fast).
const locks the binding, not the value; Object.freeze locks properties but is shallow, nested objects stay mutable.
Immutable updates: spread + freeze at every changed level; unchanged sub trees are shared by reference (structural sharing). structuredClone gives a deep mutable copy when needed.
Deep freeze only objects you own; recover at boundaries, fail fast in utilities.


Part 14. Memory Gc And The Runtime Model.

Memory, Garbage Collection, and the Runtime Model.
Reason about the runtime: Understand how values live and die in memory, where numeric precision silently fails, and how every prior rung of this ladder connects to the engine beneath the code.

Tier: Master Lesson handle: Diagnose a leaking module, identify the retaining reference (closure, timer, or listener holding objects alive), fix it with proper teardown or a weak reference, and explain the reachability that caused it; alongside, write a money/precision helper that avoids floating point error and justifies BigInt vs Number for given ranges.

Intuition.

Imagine a city where every building is a JavaScript value. The maintenance crew, the garbage collector, demolishes any building with no road from the city center (your running code, global scope, the call stack). Unreachable means gone, no matter how expensive the building was to construct or how long it has stood.

Most of the time this works invisibly: you create an object, stop referencing it, and the space is reclaimed. Memory leaks happen when a road exists that you forgot about. A closure for a one time event still holds a large data structure. A setInterval never gets cleared, pinning its callback, and everything the callback closes over, forever. A DOM node is removed from the page but a JavaScript variable still points at it, keeping the whole subtree alive.

The numbers problem is quieter but just as real. JavaScript uses 64 bit IEEE 754 double precision floating point for all ordinary numbers. With 53 bits of significand, it cannot represent every large integer, and it cannot represent most decimal fractions exactly. is not. That is not a JavaScript bug, it is the fundamental trade off of binary floating point. You just need to know when it matters and what to do about it.

This lesson makes both invisible layers visible.

What's actually happening.

The heap, the stack, and the call stack.

The engine manages two primary memory regions:

The call stack holds one frame per active function call: local variables (primitives stored directly in the frame), arguments, and the return address. It is fast, bounded, and automatic, when a function returns, its frame is popped and reclaimed immediately. Stack overflow happens when you push frames faster than you pop them, typically runaway recursion.

The heap holds everything that outlives a single call: objects, arrays, closures, strings (in most engines), and function objects. It is larger, slower to allocate from, and requires active management. This is where garbage collection lives.

Primitives, number, boolean, null, undefined, symbol, bigint, strings as values, copy by value. Objects (including arrays, functions, closures) are reference types: the variable holds a pointer to a heap location. The L1 distinction now has a concrete substrate: two variables pointing to the same object are two pointers to the same heap address.

Reachability and mark and sweep.

Modern engines use a family of algorithms collectively called mark and sweep. The collector starts from the GC roots, the global object, the current call stack, active closures, running workers, and traverses every reference it can follow, marking each object it reaches. Anything unmarked is swept (freed).

The key insight: an object is alive if and only if a chain of references connects a GC root to it. Break every chain and it becomes eligible for collection. The collector does not care what the object contains, only whether it is reachable.

Anything with a reference path from a GC root survives collection, a leak is just a path you forgot exists.
Common misconception: "The GC frees objects I'm no longer using." It frees objects that are no longer reachable. A reference you forgot about, in a timer, a listener, a module level map, counts as use, forever.

Generational collection is an optimization on top of this. New objects are allocated in a young generation (nursery), which is collected frequently and cheaply; survivors of several collections are promoted to an old generation, collected less often. This matches the "generational hypothesis": most allocations die young.

V8 (Node.js and Chrome) implements this as Scavenger for the young generation and Mark Compact (with concurrent and incremental phases to reduce pauses) for the old generation. Exact algorithms and pause characteristics change with engine versions, consult current V8 or SpiderMonkey release notes rather than fixed numbers.

The classic leak sources.

1. Lingering closures

A closure captures its surrounding lexical environment (L4). If a callback captures a large object and is stored somewhere long lived, the large object cannot be collected.

Fix: derive what you need, and make the closure capture only that:

2. Forgotten timers

setInterval (and recurring setTimeout re registration) keeps its callback, and everything the callback closes over, alive until cleared.

Fix: store the timer ID and expose a teardown method.

3. Forgotten event listeners

Adding a listener to a long lived target (window, a global event bus, a DOM node that outlives a component) without removing it is a classic leak in both browser and Node.js code.

Fix: remove the listener on teardown, or use for one shot listeners.

4. Detached DOM nodes

When a DOM subtree is removed from the document but a JavaScript variable still references a node in it, the entire subtree stays alive, detached from the live document but reachable through your variable.
Common misconception: Removing a node from the document frees it. Removal only cuts the document's reference; any surviving JavaScript reference keeps the node, and its whole subtree, in the heap. Browser DevTools heap snapshots show "detached" DOM trees explicitly, making this one of the most actionable things to look for.

5. Unbounded caches (growing global maps)

A cache that grows without bound is a slow leak, every entry is a reference keeping its value alive.

Strategies: bounded LRU cache, time based expiration, or, if cache keys are objects whose lifetimes already track what you want, WeakMap.

WeakMap, WeakSet, WeakRef, and FinalizationRegistry.

These four APIs exist precisely to hold references that do not count for reachability.

WeakMap holds key value pairs where the key must be an object. If the key object becomes unreachable through all other references, the entry (key and value) can be collected, the WeakMap itself does not prevent it. WeakMap is non iterable by design: enumeration could observe GC behavior, which is non deterministic.

This pattern is ideal for attaching private data to objects you do not own, it was the standard way to emulate private state before class private fields existed.

WeakSet is the same idea without values: membership does not prevent collection. Useful for "have I seen this object before" checks.

WeakRef holds a weak reference you dereference with, which returns the object if still alive or undefined if collected.

WeakRef is an escape hatch for caches and registries: "use this if it's still around, but don't keep it alive for me." It is not a substitute for lifecycle management, collection timing is engine specific and unguaranteed.

FinalizationRegistry registers a callback to run after an object is collected, with a cleanup token you supply.

The spec explicitly warns that finalization callbacks may fire late, or never in short lived programs, and must not be relied on for correctness. Use them as an opportunistic safety net for external resources (file handles, WebGL textures, native memory), not as a primary lifecycle mechanism.

IEEE 754 and floating point reality.

JavaScript's Number is a 64 bit IEEE 754 double precision float. Every number you write, is stored in this format: 1 sign bit, 11 exponent bits, and 52 fraction bits (plus one implicit leading bit = 53 bits of precision). This means:
Any integer up to 2 53 1 (Number.MAX SAFE INTEGER) is representable exactly.
Beyond that threshold, successive representable values may be more than 1 apart.
Most decimal fractions cannot be represented exactly in binary. in binary is a repeating fraction, just as is a repeating decimal. The closest double to plus the closest double to does not equal the closest double to.
Common misconception: is a JavaScript quirk. It is IEEE 754 behavior shared by Python, Java, C, and every language using binary doubles. The engine is doing exactly what the spec says.

Number.EPSILON is the smallest difference between 1 and the next representable double. It anchors approximate equality comparisons, used carefully:

For money and financial calculations, the standard approach is to work in the smallest currency unit as an integer (cents, pence, satoshis).

BigInt  is an arbitrary precision integer type (ES2020). It represents integers of any size (bounded only by memory) but cannot represent fractions.

Decision rule: never do fractional float math where exactness matters, scale to integers, and step up to BigInt only past 2 53 1.

BigInt and Number cannot be mixed in arithmetic without explicit conversion, by design, forcing a conscious choice at the boundary.

Synthesizing the prior rungs.

Every lesson in this ladder feeds into how you reason about memory and correctness at the master level:
L1 (values and types): "By reference" means "two pointers to the same heap address." Mutation through one is visible through the other because they share memory.
L2 (coercion): Implicit coercions create temporary allocations, short lived strings, wrapper objects, cheap because they die in the nursery, but not free.
L3 (scope/hoisting): A variable in scope is reachable. Module level const declarations never go out of scope, so anything they point to never becomes collectible.
L4 (closures): A closure keeps its enclosing environment alive. If the closure is long lived (listener, timer, module level map), everything it captures is long lived.
L5 (prototypes and this): Instances share one prototype, so it does not multiply cost, but own properties hold their references per instance.
L6 (collections and iteration): Map/Set hold strong references; WeakMap/WeakSet hold weak key references. Choosing the right collection determines whether objects can be collected.
L7 (event loop): Pending promises and scheduled tasks are GC roots. An unresolved promise that closes over a large object keeps it alive until the promise settles.
L8 (generators and modules): A suspended generator holds its entire frame, all locals, until exhausted or collected. Module level state is effectively permanent.
L9 (errors and immutability): Freezing an object does not affect its GC eligibility. Error chains retain every chained error, keep chains short in long lived logging systems.

The workflow (copy this).

Goal: Diagnose a simulated leaking module, fix the leak, then write and validate a precision safe money helper.

Phase 1, Find the leak.
Read the module and list every place a callback, timer, or listener is registered. Ask for each: "What does this callback close over? Where is this registration stored? Is there a corresponding teardown?"
Trace reachability manually. Starting from the module's exports or the global object, draw (on paper or in comments) the reference chain to each long lived allocation. If a large object is reachable only through a closure that is reachable through a timer that is never cleared, you found the leak.
Identify the retaining reference. Name it precisely: "The setInterval callback on line 14 closes over this, which holds this.cache, which grows without bound."
Choose the fix:
Timer/listener: add explicit teardown (clear the interval, remove the listener).
Closure capturing too much: derive and capture only what you need.
Growing map as a cache: replace strong Map entries with WeakMap keys (if the keys are objects), add an eviction policy, or cap the size.
Detached DOM nodes: null out the reference after removal.
Verify the fix by confirming that after teardown, no reference chain from any GC root reaches the previously leaked objects.

Phase 2, Write the money helper.
Decide on representation. For most currencies, work in the smallest denomination (integer cents). For values that might exceed Number.MAX SAFE INTEGER, use BigInt.
Write converting a decimal string (e.g., ) to integer cents without floating point arithmetic. The trick: split on the decimal point and assemble the integer directly from the string parts.
Write converting integer cents back to a formatted string.
Write arithmetic helpers (addMoney, multiplyMoney) on the integer representation. For multiplication by a floating point rate (e.g., tax), round at the very end.
Write tests covering: in cents, large values near MAX SAFE INTEGER, rounding of fractional cents.

Produce the artifact.

Below is the skeleton. Fill in every before considering the lesson done.

Reference solution (read only after attempting).

Pitfalls.

Pitfall 1: Assuming GC is immediate.

Mistake: Setting a reference to null and expecting the object to disappear right away, then being surprised by heap snapshots that still show it.

Fix: GC is non deterministic. Nulling a reference makes the object eligible for collection; when it is actually collected depends on engine scheduling. You cannot assert on GC timing in tests. In production, observe heap trends over time, not point in time snapshots immediately after nulling.

Pitfall 2: WeakMap does not help if keys are primitives.

Mistake: Trying to use a WeakMap with string or number keys.

Fix: WeakMap keys must be objects (or non registered symbols). If your keys are strings (like user IDs), a regular Map with an explicit eviction strategy is the right tool.

Pitfall 3: WeakRef.deref returning undefined at unpredictable times.

Mistake: Using WeakRef without checking for undefined.

Fix: Always guard with. Never assume a WeakRef is still alive.

Pitfall 4: Comparing floats with ===.

Mistake: Writing after floating point arithmetic.

Fix: Either work in integers (for money) or use an epsilon comparison (for geometry, physics). The naive fails for large numbers; the relative comparison in the lesson is more robust.

Pitfall 5: Mixing BigInt and Number silently.

Mistake: Expecting implicit coercion between BigInt and Number.

Fix: Convert explicitly at the boundary: to promote a Number, or to demote a BigInt (aware that demoting a large BigInt loses precision).

Pitfall 6: FinalizationRegistry for correctness.

Mistake: Using FinalizationRegistry as the primary mechanism to release a resource, assuming it fires promptly.

Fix: Use explicit destroy / close / dispose methods as the primary lifecycle mechanism. FinalizationRegistry is a backup for the caller who forgot, never relied on for timely or guaranteed cleanup.

Pitfall 7: Module level constants as accidental long lived caches.

Mistake: Writing a module level Map or array as a "convenience cache" without thinking about its lifetime.

Fix: Bound the data structure, expose a clear mechanism, use a WeakRef based cache, or reconsider whether module level state is the right scope at all.

Pitfall 8: parseInt("0.30" 100) for money parsing.

Mistake: Multiplying a parsed float by 100 to get cents.

The float error has already been introduced by parseFloat. Fix: parse the string directly without going through float, as shown in parseMoney above.

Terms used.

Heap, The memory region where objects, arrays, closures, and other dynamically sized values live. Managed by the garbage collector.

Call stack, The LIFO stack of active function frames. Local primitive values live here; object references on the stack point into the heap.

GC root, A reference the garbage collector always treats as live: the global object, the current call stack, active closures, running threads. Anything reachable from a GC root is alive.

Mark and sweep, The family of GC algorithms that mark all reachable objects and then sweep (free) everything unmarked.

Generational GC, An optimization dividing the heap into a young generation (nursery), collected frequently because most allocations die young, and an old generation, collected less often.

Reachability, An object is reachable if a chain of references connects a GC root to it. Reachability is the sole criterion for liveness.

Memory leak, Objects remaining reachable (and therefore uncollectable) longer than intended, causing heap growth over time.

Detached DOM node, A DOM element removed from the live document but still referenced by a JavaScript variable, keeping it and its subtree alive in the heap.

WeakMap, A Map variant where keys are weakly held: if the key object has no other references, the entry can be collected. Non iterable.

WeakSet, A Set variant where members are weakly held. Non iterable.

WeakRef, A reference that does not prevent collection. Access the object with, which returns undefined if it has been collected.

FinalizationRegistry, A mechanism to register a cleanup callback that fires (non deterministically) after a registered object is collected.

IEEE 754, The international standard for floating point arithmetic. JavaScript's Number type is a 64 bit (double precision) IEEE 754 value.

Significand, The precision bits of a floating point number. IEEE 754 double has 53 bits of significand, limiting exact integer representation to 2 53 1.

Number.MAX SAFE INTEGER, The largest integer (2 53 1) representable exactly as a Number. Beyond this, consecutive integers may be indistinguishable.

Number.EPSILON, The smallest difference between 1.0 and the next representable double. Baseline for relative floating point comparisons.

BigInt, An arbitrary precision integer type. Exact for any integer size; cannot represent fractions; cannot mix with Number in arithmetic without explicit conversion.

Nursery / young generation, The heap region where new objects are first allocated in a generational GC. Collected frequently; most objects die here.

Finalization, Running cleanup callbacks after an object's memory has been reclaimed. Timing is non deterministic and not guaranteed for short lived programs.

Going deeper.

Heap profiling in practice. Open Chrome DevTools (or use with Node.js and attach the DevTools profiler). Take a heap snapshot, interact with your application, take another, and use the "comparison" view to see what was created and not collected. Detached DOM trees, growing arrays, and accumulating closures all show up clearly. This is the hands on skill that makes this lesson's theory actionable.

The V8 blog and SpiderMonkey docs. Engine internals change with every major release, concurrent marking, pointer compression, Orinoco, Maglev, Turbofan. The official engine blogs give the real picture of what optimizations exist and when they apply, rather than rules of thumb that may be outdated.

structuredClone for deep copies. L9 covered shallow immutability with Object.freeze. The platform provides structuredClone for deep cloning objects (including Map, Set, Date, ArrayBuffer, and more) without libraries. structuredClone creates independent heap allocations, no shared references, which connects directly to the reachability model here.

Decimal proposals. The TC39 Decimal proposal (check its current stage) aims to bring a decimal numeric type to the language, eliminating manual cent scaling in financial code. Following its progress is the natural next step for the precision work in this lesson.

This is the top of the ladder. You have traversed the full arc: what a value is (L1), how values are compared and coerced (L2), how names are bound (L3), how environments are captured (L4), how objects delegate (L5), how collections are structured (L6), how the event loop schedules work (L7), how code is packaged and lazily evaluated (L8), how errors are structured and state is protected (L9), and how the engine manages the memory and numbers underneath all of it (L10). The next horizon: engine internals, reading the ECMA 262 spec (surprisingly readable with this foundation), and following or contributing to TC39 proposals, where the language itself is shaped.

Check yourself.
What is the single criterion the garbage collector uses to decide whether an object can be freed, and what are the GC roots it starts from?
Name the three classic leak sources in a UI component class and the fix for each.
Why can't a WeakMap be iterated, and what must its keys be?
Why does, and what is the standard fix for money math?
When is BigInt required instead of Number, and what happens if you add a BigInt and a Number directly?

Answers
Reachability: an object is freed only when no chain of references connects any GC root to it. Roots include the global object, the current call stack, active closures, and running workers/threads.
(a) Uncleared timers (setInterval), store the ID and clearInterval in a destroy method; (b) unremoved event listeners on long lived targets, store the handler and removeEventListener on teardown (or ); (c) unbounded caches/arrays, bound them (LRU, TTL, size cap) or use WeakMap when keys are objects.
Iterating a WeakMap would let you observe which entries the GC has collected, exposing non deterministic GC behavior. Keys must be objects (or non registered symbols), primitives like strings throw.
Number is a binary IEEE 754 double; and are repeating fractions in binary, so their nearest representable doubles sum to something other than the nearest double to. Fix: represent money as integers in the smallest unit (cents) and round only at display/final multiplication boundaries.
Use BigInt for integers that can exceed 2 53 1 (Number.MAX SAFE INTEGER), 64 bit database IDs, crypto values, blockchain amounts. Adding a BigInt and a Number directly throws a TypeError; you must convert explicitly at the boundary.

TL;DR.
The GC frees only unreachable objects: no reference chain from a GC root (globals, call stack, active closures) means collected, nothing else matters.
The call stack holds function frames and primitives; the heap holds objects, closures, and everything that outlives a call.
The classic leaks: uncleared timers, unremoved listeners, over capturing closures, detached DOM nodes still referenced, and unbounded caches. Fix: explicit destroy teardown, capture less, bound or weaken caches.
WeakMap/WeakSet hold keys/members weakly (object keys only), entries vanish when the key dies. WeakRef gives opt in weak access via. FinalizationRegistry is a cleanup safety net, never a primary lifecycle mechanism.
GC timing is non deterministic, nulling a reference makes an object eligible, not gone.
Number is an IEEE 754 double: exact integers only up to 2 53 1 (Number.MAX SAFE INTEGER); most decimal fractions are inexact  in every language using binary doubles.
Money: work in integer smallest units (cents); parse strings directly to integers (never via ); round once, at the end.
BigInt for integers beyond 2 53 1; it cannot hold fractions and cannot mix with Number without explicit conversion.
Never compare floats with, use integers or a relative epsilon comparison scaled by Number.EPSILON.


Part 15. Cheatsheet.

JavaScript Cheatsheet.

The one screen.

Three answers that separate senior from junior: a closure is a function plus its captured scope, and it keeps that scope alive (a leak source); this is decided by the call site, not where the function was written; and microtasks drain completely between macrotasks, which is why a promise chain can starve a timer.

Full reference below.

Types & values.

Primitives are copied by value. Everything else is a reference.

Coercion rules worth memorising.

Scope, hoisting, TDZ.

Function declarations hoist entirely; function expressions do not.

Closures, the practical cases.

this, the five rules, in priority order.
becomes the new object
/ / becomes x
becomes obj
plain fn becomes undefined in strict mode, globalThis otherwise
arrow becomes lexical; ignores all of the above

Losing this is almost always case 3 collapsing to case 4.

Objects & prototypes.

class is prototype sugar. Methods live on; fields declared in the class body are per instance.

Arrays & iteration.

for.of iterates values; for.in iterates enumerable keys including inherited ones, rarely what you want.

The event loop, in full.
Macrotasks: script evaluation, setTimeout/setInterval, I/O, UI events, setImmediate (Node)
Microtasks, await continuations, queueMicrotask, MutationObserver
Node phases: timers becomes pending becomes poll becomes check (setImmediate) becomes close; process.nextTick drains before promise microtasks in every phase
A microtask that queues another microtask blocks rendering forever, that's the starvation bug

Promises & async.

async functions always return a promise. A throw inside becomes a rejection. An unawaited promise that rejects is an unhandled rejection, in Node that terminates the process by default.

Modules.

ESM is static, hoisted, always strict, and live bound (the importer sees updated values). CJS require is dynamic and copies at import time.

Errors & robustness.

Gotchas that show up in interviews.
sort without a comparator sorts as strings: becomes.
is not "immediately", it's after the current task and all microtasks., and.
Array holes: is 2, and map skips holes.
arguments doesn't exist in arrow functions; use rest params.
Object keys are strings or symbols, and are the same key.


Part 16. Debug.

JavaScript, Debugging at Staff Level.
The language's failures cluster around a handful of engine truths, coercion, capture by reference, this binding, and the event loop, and a staff engineer debugs by knowing which truth a symptom implicates before touching a line.

Debugging JavaScript badly means poking at symptoms until they move. Debugging it well means recognizing that the surprising behavior is almost never random, it is one of a small, knowable set of engine truths from the concepts ladder asserting itself. A value came back undefined, an order was wrong, a comparison lied, memory grew: each of those has a characteristic cause in this language, and the staff engineer's edge is a fast, disciplined mapping from symptom to the rung that explains it. This playbook is that mapping, plus the judgment about when to stop explaining and start stabilizing.

How this layer fails.

JavaScript has its own failure vocabulary. These are the shapes that recur, and naming them is half the fix:
Coercion surprises. A comparison or branch does the "wrong" thing because the engine silently converted types (Rung 2). is true, is true, a numeric input arrives as a string and concatenates instead of adds, an empty array is truthy so a guard never fires. The bug is real logic executing on values that were quietly transformed underfoot.
undefined and null propagation. The single most common runtime crash is. A value was missing, wasn't guarded, flowed three layers deep, and threw far from where it went wrong. The throw site is a symptom; the origin is upstream.
Capture by reference bugs. A closure shares a live binding, not a snapshot (Rung 4). The classic var in a loop that logs the final index everywhere, the stale closure that reads an old value long after it changed, the handler that all point at the same mutated object.
this came untethered. A method passed as a callback loses its receiver (Rung 5), so this is undefined or the global object and everything downstream is wrong. Arrow vs regular function confusion is the usual trigger.
Async ordering and timing. Code runs in an order you didn't expect because microtasks drain before macrotasks (Rung 7). State is read before an await resolves, two async flows interleave, a fires after a chain of s you assumed came later.
Swallowed failures. An error is thrown into a promise no one awaits, or caught by a that logs nothing, or a rejection with no handler (Rung 9). The program limps on in a corrupt state and the real failure is invisible.
Shared mutable state corruption. Objects are passed by reference, so a function you thought was reading mutated a caller's data, or a const object was frozen shallowly and a nested field changed anyway.
Floating point and numeric drift., an integer past Number.MAX SAFE INTEGER silently loses precision, money math accumulates rounding error (Rung 10).
Slow, silent memory growth. Not a crash but a creep: retained closures, uncleared timers, unbounded caches, detached DOM nodes. The tab or process degrades over hours.

The triage sequence, the first fifteen minutes.

Order matters because each step either localizes the fault or rules out an entire failure family, cheapest first:
Read the actual error and the full stack, top frame first, and don't stop at frame one. The top frame is where it threw, which for undefined propagation is rarely where it went wrong. Note the error type: a TypeError about reading a property screams missing value upstream; a ReferenceError screams TDZ or a typo/scope miss (Rung 3); a rejection with no stack screams swallowed async. The class of error is a signpost to which rung to suspect.
Establish reliable reproduction. Can you make it happen on demand? A bug you can trigger is nearly solved; a bug you can't is a research project. Pin down the exact input and environment (browser? Node? which version? a specific user's data?), because "prod only" is itself a diagnostic clue (see below).
Ask "value or timing?" before anything else. This one fork saves the most time. If the value is wrong but the program flows correctly, suspect coercion, a bad input, or shared state mutation, and reach for the console and debugger. If the order or presence is wrong, something is undefined that shouldn't be, or logs interleave strangely, suspect the event loop and async, and reach for pause on exception with async stack traces. Chasing a timing bug with value tools (and vice versa) is the classic wasted afternoon.
Inspect state at the symptom, then walk upstream. Set a breakpoint (conditional, on the wrong value) at the throw or the bad branch. Confirm the value is wrong here. Then move up the call stack, frame by frame, asking "was it already wrong when it arrived?" This is a binary search through the call chain, not a linear crawl from the top.
Check what changed. If it worked yesterday, the fastest root cause is often the diff, a dependency bump, a data shape change, a config flag. Don't reason from scratch about code that was fine until a known moment.

The why of this order: you rule out the free stuff first (reading the error), you make the bug repeatable before you invest in it, and you classify it (value vs timing) before choosing tools, because the wrong toolset makes the right bug invisible.

Localizing the fault, cutting the search space in half.

JavaScript gives you several natural bisection planes; the skill is picking the one that halves your uncertainty:
Bisect the call chain, not the source file. The stack is your search space. Confirm the value is wrong at the symptom, correct at the entry point, and then binary search the frames between: check the middle frame, and depending on whether the value is already corrupt there, discard the upper or lower half. Three or four probes localizes a fault buried ten frames deep.
Bisect the data pipeline. For a transform chain, log or breakpoint the value between each stage and find the first stage whose output is wrong. The bug is in that stage or its input. This turns a whole pipeline into a single suspect box.
Bisect across the await boundaries. For async bugs, the yield points are the natural cut lines. Inspect state immediately before and immediately after each await. State that's correct before and wrong after means something else ran in the gap (an interleaving) or the awaited result itself is wrong.
Bisect history with. When "it worked before," let the version control history do the search, bisect commits against a reproduction script until you find the one that introduced it. This is often faster than reading any code, because it answers "which change" directly.
Bisect the input. Shrink the failing input until it's minimal. If a 10,000 row dataset triggers a bug, does the first half? The first row? A minimal reproduction frequently makes the cause self evident and always makes the fix verifiable.
Toggle to isolate. Comment out or feature flag halves of the behavior. If disabling the retry logic makes the leak vanish, the retry logic owns it. Coarse but decisive.

The hard bugs.

The nightmares of this domain, and how a staff engineer corners each:
The race condition / interleaving. Two async flows touch shared state and the outcome depends on which resolves first, so it's right 95% of the time and wrong under load or on a slow network. Cornering it: stop trying to catch it live (a breakpoint changes the timing and hides it). Instead reason about it, find every piece of state read on one side of an await and written on the other, because that read across a yield is where interleaving corrupts. Reproduce deterministically by artificially delaying one side (a controlled timer) to force the losing order every time, then fix by removing the shared mutable state or serializing access (an async lock, a single flight guard, or an AbortController to cancel the stale flow).
The stale closure. A function captured an old binding and keeps reading it long after the world moved on, endemic in event handlers, setInterval callbacks, and React hooks with missing dependencies. Cornering it: use the debugger's scope pane to see the captured environment, the closure section shows you exactly which stale value it's holding. The fix is to capture the fresh value (recreate the closure, pass current state explicitly, or use a ref/latest value pattern) rather than the binding.
The prod only bug. Works locally, fails in production. The cause is almost always an environmental difference the code implicitly depends on: minification renaming something the code inspected by name, a different Node/browser version, real network latency exposing a race, timezone or locale differences, a data shape that only occurs at scale, or dead code elimination removing something with a side effect. Cornering it: stop trying to reproduce locally by luck and instead enumerate the differences between environments, then reproduce each one deliberately (throttle the network, switch locale, run the production build locally, feed production shaped data). Production error telemetry with source maps is what points you at the frame.
The Heisenbug that a log fixes. Adding console.log makes it disappear. This is a timing bug in disguise, the log's cost shifted the schedule enough to change which task won a race, or you were logging a mutable object and the console's async serialization read it at a different moment than your code did. Cornering it: don't trust that the log "fixed" it; treat the sensitivity to logging as proof it's a timing/mutation bug and switch to reasoning about the async ordering, or snapshot the value synchronously (a structured clone or a primitive copy) at the exact instant instead of logging a live reference.
The slow leak. Memory creeps and the app degrades over hours with no crash and no stack. Cornering it: never guess, use the three snapshot heap technique (snapshot, run a full user cycle, snapshot, repeat, compare) to find what survives a cycle that should have died, then follow the retainer path back to the GC root. The culprit is almost always one of the known roots: a closure held by a long lived listener, an uncleared timer, an unbounded cache, or a detached DOM node (Rung 10). The fix is teardown (remove the listener, clear the timer, bound the cache) or a weak reference so the object stays collectable.
The floating point drift. A total is off by a cent, a comparison that should be equal isn't. Cornering it: recognize the smell instantly, any on computed decimals, any money in Number, any integer beyond the safe range. Compare with an epsilon, work in integer minor units (cents), or use BigInt past the safe integer boundary. The bug isn't in your logic; it's in the assumption that number is a real number.

False trails.

Symptoms that reliably point people at the wrong cause, recognize them and don't take the bait:
The throw site is not the bug site. fingers the line that read the property, but the value went missing somewhere upstream. Debugging the throw line in isolation is the single most common wasted effort in JavaScript. Always walk up.
"Adding a log fixed it." It didn't fix it; it hid it by perturbing timing. You now have a lurking race, not a solved bug. Treat the log sensitivity as evidence, not victory.
Blaming the framework or the runtime. React, the bundler, Node, the engine, all are vastly more tested than your code. When you're sure the bug is in the library, it is almost always in your interaction with it: a missed dependency, a mutated prop, a misused lifecycle. Suspect your own frames first (this is why blackboxing the vendor frames pays off).
The / red herring in reverse. People "fix" a coercion bug by switching operators until it passes, without understanding which coercion happened, so the fix is a coincidence that breaks on the next input. Understand the abstract equality steps that produced the result; don't shotgun operators.
this is undefined "for no reason." There is always a reason, and it's the call site, not the definition. The trail that says "the method is broken" is false; the method is fine, it was called detached from its receiver.
"It's a memory leak" when it's just cache growth. Not all growth is a leak, an intentional but unbounded cache looks identical in a snapshot. The retainer path distinguishes "leaked" from "legitimately retained but never evicted"; the fix for the latter is a bound, not a bug hunt.
The intermittent bug blamed on "flakiness." Intermittent almost always means timing dependent, which means a race or an ordering assumption, a real, findable bug, not cosmic noise. Labeling it "flaky" and retrying is how a corruptible race survives to production.

When to stop debugging.

Root causing is a cost, and a staff engineer knows when the cost exceeds the value of the answer right now. The trigger to stop and stabilize:
When users are actively harmed and you have a mitigation, mitigate first. If a bad deploy is throwing for everyone, the correct first move is to roll back, not to understand. A known good previous state restored in two minutes beats a perfect root cause found in two hours while the incident burns. Root cause after the bleeding stops, from the safety of a reverted system.
When the fix is riskier than the symptom, contain instead. For a slow leak that only bites after many hours, a scheduled restart or a raised memory ceiling buys you the daylight to fix it properly without shipping a rushed change into a hot system.
When you've spent your time budget without converging, change altitude. If forty five minutes of stepping hasn't localized it, stop poking and go coarse: bisect history, minimize the input, or add structured telemetry and wait for the next occurrence. Grinding the same approach past the point of progress is a sunk cost.

The staff discipline is that stabilizing must not destroy the evidence. Before you roll back or restart, preserve the crime scene: capture a heap snapshot or CPU profile of the sick process, save the failing input and the request id, screenshot or export the error telemetry, note the exact deploy/version and timestamps. A rollback that discards the only reproduction turns "fixed for now, root caused tomorrow" into "it'll be back and we still won't know why." Mitigate the user's pain immediately; keep enough of the wreckage to explain it later. That two track move, stop the harm, save the evidence, is the difference between an incident you survive and one you actually learn from.

See also.
Tools: the instrument panel, the debugger, profiler, and heap tools this playbook drives.
Concepts ladder, the engine truths each failure mode traces back to.
Debugging, the general, language agnostic discipline of systematic debugging.
Event loop and schedulers, the queue model behind every async ordering and race bug.
Garbage collection, the reachability model behind leak hunts and retainer paths.


Part 17. Tools.

JavaScript, Tools: The Staff Engineer's Instrument Panel.
The instruments that let you see what the engine is actually doing, the stack, the queues, the retained heap, the shape of your objects, instead of guessing from the outside.

JavaScript hides its machinery well. The call stack, the microtask queue, the prototype chain, and the garbage collector all run invisibly, and for years you can ship code without ever looking at any of them directly. The gap between a mid level and a staff level JavaScript engineer is largely a gap in instrumentation: the staff engineer has a reflex for which instrument turns a vague symptom ("it's slow", "it leaks", "the order is wrong") into a concrete, observable fact. This page is that instrument panel, not the tutorial tour of console.log, but how these tools earn their keep when something real is on fire.

Everything here connects back to the concepts ladder: tools are how you watch the ideas in the ladder behave. When a tool surprises you, the surprise is almost always a rung you thought was solid and wasn't.

The toolbox at a glance.

Core tools, deeply.

The console family, reconnaissance, not decoration.

Everyone starts with console.log. The staff engineer has quietly promoted the rest of the family, because raw log throws away structure that the other methods preserve. console.table renders an array of objects as an actual table with sortable columns, the difference between squinting at forty log lines and seeing the one row whose status is wrong. console.dir gives you the object as an inspectable tree rather than a coerced string, which matters the moment you're looking at a DOM node or a class instance whose default stringification lies to you. console.trace prints the call stack at that point without throwing, which answers "who called this?", often the real question hiding behind "why is this value wrong?". console.assert logs only when its condition is false, so you can leave invariants in a hot path without drowning in noise. console.count and console.group turn a chaotic loop into a readable, collapsible ledger.
How a staff engineer actually uses it: not as a scatter of calls, but as hypothesis tests. You state the belief ("by here, user.role is already normalized") and print exactly the thing that would falsify it, labeled, ideally with console.table or an object literal so the label travels with the value. Then you delete every one before you commit, logs are scaffolding, not product.
Power move: object shorthand labeling, so each logged value is printed with its own name. Combined with console.table over an array of these snapshots, you get a time series of state across a loop or a retry sequence in one glance, with zero debugger setup.
Blind spot: the console serializes, and serialization is a snapshot of a moment that may already be a lie. Logging an object that is later mutated can show you the mutated value in some consoles (live references), or a stale one in others, you cannot trust to tell you the object's state at log time for a mutable object. It also cannot show you timing between microtasks and macrotasks with any precision, and it silently changes performance in hot loops. When ordering or state over time is the question, escalate to the debugger or the profiler.

The debugger, pausing the world.

A breakpoint is categorically more powerful than a log because it stops time: every variable in every enclosing scope is inspectable, you can evaluate expressions against live state, and you can step through the exact path control takes. In the browser this is the Sources panel; in Node it's (or to break before the first line) attached from Chrome DevTools or your editor. The under used features are the ones that pay off: conditional breakpoints ("break only when ") let you skip the 9,999 boring iterations and stop on the one that matters; logpoints print a labeled expression without editing source, so you instrument production shaped code without a redeploy; watch expressions track a derived value as you step; the scope pane makes closures visible, you can literally see the retained lexical environment from Rung 4 sitting in the "Closure" section.
How a staff engineer actually uses it: they rarely single step from the top. They set a conditional breakpoint at the point of the symptom, inspect the world at that instant, and read the call stack pane top to bottom to reconstruct how they arrived. The question "is this state wrong here, or was it already wrong upstream?" is answered by moving up the stack frames and re inspecting, a binary search through the call chain rather than a linear crawl.
Power move: blackboxing / "ignore list" for framework and node modules frames. Once the debugger stops stepping into React, your bundler runtime, or a polyfill, the call stack collapses to your code and stepping becomes tolerable. Pair it with async stack traces (below) and a five frame vendor sandwich becomes one meaningful frame.
Blind spot: the debugger changes timing. Pausing on one line lets timers fire, promises settle, and other tasks queue while you're stopped, so a race condition (the classic async nightmare) can vanish or mutate the instant you set a breakpoint. It also can't tell you about memory retention or aggregate cost; it answers "what is true at this instant", not "what is expensive over ten thousand instants".

Pause on exception and async stack traces, finding the true origin.

async/await shattered the old assumption that a stack trace shows you the whole story. When a promise rejects three awaits deep, the naïve trace stops at the microtask boundary and points at the event loop, not at your code. Modern DevTools and Node reassemble the async call chain so the trace crosses await points and reads like the logical flow you wrote. Combined with "pause on exceptions" (and specifically pause on uncaught exceptions), you can have the debugger stop at the throw site with full scope intact, instead of discovering the error only after it has unwound past everything useful.
How a staff engineer actually uses it: the first move on any "it throws but I can't tell where" bug is to enable pause on uncaught exceptions and reproduce, so the world freezes at the origin with every local still alive, no re instrumentation, no guessing. For swallowed rejections they add pause on caught exceptions too, temporarily, to catch the throw that some is quietly eating.
Power move: turn on async stack traces before you need them, then the ordinary call stack pane silently spans your entire promise chain. A rejection in a paginated fetch loop shows the whole logical path from the handler down, not a decapitated one frame trace.
Blind spot: it can only show origins the runtime still has context for. A rejection with no handler that gets garbage collected, an error thrown from inside a native callback, or a stack trimmed by Error.stackTraceLimit will still show gaps. And it tells you where the throw happened, never why the input that caused it was wrong, that's back to the debugger and the data.

The CPU profiler and flame chart, where the time goes.

Human intuition about JavaScript performance is famously bad, because the expensive thing is rarely the thing that looks expensive, it's a JSON.parse in a loop, an accidental O(n²) Array.includes, or a layout thrash you didn't write. The CPU profiler samples the call stack at high frequency and renders a flame chart: width is time, stacking is call depth. The widest bar at the bottom is where you live. Node can emit a profile via its built in CPU profiling flag (writing a you open in DevTools), and the browser's Performance panel records one interactively.
How a staff engineer actually uses it: they measure before touching anything, because the flame chart routinely indicts a function nobody suspected and exonerates the one everybody wanted to rewrite. They read the chart in two views, the flame/call tree for "what calls what" and the bottom up / self time view for "which single function burns the most time on its own", and they optimize the widest self time bar first, because that's where the ceiling actually is.
Power move: the User Timing API, and, to plant named milestones in your own code. Those measures appear as labeled regions right in the flame chart's timeline, so you correlate "the slow bar" with "the phase of my logic" instead of decoding minified function names.
Blind spot: a sampling profiler can miss work that is frequent but individually brief (death by a thousand cuts between samples), and it flattens why a function is slow, it shows you the hot function, never whether it's hot because of a bad algorithm, a megamorphic call site, or GC pressure. It also says nothing about memory. For allocation driven slowness you need the heap tools.

Heap snapshots and allocation profiling, who is holding the memory.

A leak in JavaScript is never "memory the engine forgot", the GC is correct. A leak is reachability you didn't intend: something still points at objects you're done with, so they can't be collected (Rung 10). The Memory panel's heap snapshot is a full census of the live heap; its killer feature is the retainers / "retained by" path, which walks you from a leaked object back to the GC root that keeps it alive, the lingering closure, the growing global Map, the detached DOM node, the timer that was never cleared.
How a staff engineer actually uses it: the three snapshot technique. Take a snapshot, perform the suspect action (open and close a modal, run a request cycle), force it settle, take a second snapshot, repeat, take a third. Then use the snapshot comparison / "objects allocated between snapshots" view to see exactly what survived the cycle that should have died. Growth that repeats every cycle is your leak; the retainer path names the culprit. This converts "the app gets slow after an hour" from a ghost story into a specific line of code.
Power move: the allocation instrumentation timeline, which paints allocations on a timescale and colors survivors differently from collected objects, so a leak shows up as a band of allocations that never turn grey. It answers "when did the retained thing get created", which usually implicates the exact user action.
Blind spot: snapshots are heavy, they perturb timing, and reading a retainer graph in a large app is genuinely hard, everything is reachable from something, and distinguishing "legitimately cached" from "leaked" requires domain judgment the tool can't supply. It also can't see native/C++ memory outside the JS heap, so a leak in a native addon or the DOM's own structures may be invisible here.

Static analysis, the errors you never let run.

The cheapest bug is the one the toolchain rejects before execution. ESLint encodes hard won rules, no floating promises, no where you meant, no reassigned const, exhaustive switch, and catches whole categories from Rung 2 and Rung 7 at author time. TypeScript goes further, catching the shape and nullability mistakes ("user might be undefined here") that account for a huge share of runtime TypeErrors.
How a staff engineer actually uses it: as a ratchet. Every time a class of bug escapes to production, they ask "what lint rule or type would have caught this?" and add it, so the same mistake can never recur silently. The unhandled rejection and no misused promises rules alone prevent a category of async bugs that are miserable to debug after the fact.
Power move: turning a genuinely dangerous pattern from a warning into an error that fails CI. A warning is a suggestion everyone scrolls past; an error is a wall. Reserve it for the patterns that actually cause incidents.
Blind spot: static analysis reasons about code, never data or timing. It cannot see a race, a wrong value that is correctly typed, a logic error, or a leak. A fully green lint and type pass proves the code is well formed, not that it is correct.

Error and telemetry capture, the bugs you can't reproduce.

Local tools are useless against a bug that only happens for one user in one timezone on one browser. Production error capture (a Sentry class service, plus the runtime's own unhandledRejection / uncaughtException hooks in Node and the unhandledrejection / error events in the browser) records the throw with its stack, the release, the environment, and breadcrumbs of what led up to it.
How a staff engineer actually uses it: they treat the unhandled rejection signal as a first class alarm, not noise, a swallowed rejection (Rung 9) is a silent failure, and wiring the global handler to report rather than ignore is often what surfaces the bug at all. They also attach context (user id, feature flags, request id) so a report is actionable instead of a bare stack.
Power move: source maps uploaded with each release, so a minified production stack de minifies back to your real file and line. Without it, production traces are unreadable hex; with it, they point at source.
Blind spot: telemetry tells you a throw happened and where, but the surrounding state is only whatever you thought to capture, you can't inspect arbitrary variables after the fact. It's a smoke detector, not a debugger; it tells you where to start reproducing.

Choosing under pressure.
"The output is wrong but nothing throws." Start with the console as hypothesis tests, label the value at the point you believe it's already correct, and walk backward until the label lies. The instant you can't guess the point, set a conditional breakpoint on the wrong value and read up the call stack. Don't profile; this is a correctness bug, not a speed one.
"It throws and I can't tell where." Enable pause on uncaught exceptions and reproduce. The world freezes at the throw site with full scope. Turn on async stack traces first so the trace survives await boundaries. Only reach for logs if you genuinely can't pause the environment.
"It's slow / it janks." Do not read code and guess. Record a CPU profile, read the bottom up self time view, fix the widest bar, re measure. Plant performance.mark/measure milestones if the flame chart's function names are opaque.
"Memory grows over time." Reach straight for the three snapshot heap technique, isolate what survives a cycle that shouldn't, and follow the retainer path to the root. This is the one symptom where console and debugger will actively mislead you, they show a moment, and a leak is about accumulation across moments.

Setup that pays rent.

The staff move is that the incident is not the time to add instrumentation, by then the state that would have explained it is gone. You configure the following before you need them, so that when something breaks you are reading instruments instead of installing them:
Wire the global rejection and exception handlers on day one. In Node, subscribe to unhandledRejection and uncaughtException; in the browser, listen for unhandledrejection and error. Route them to your telemetry. A swallowed async failure that no one ever sees is the most expensive kind of bug, and this is the cheapest possible insurance against it.
Ship source maps with every build. Decide this once, in the pipeline. The first production stack trace you get at 2 a.m. is not the moment to discover your traces are unreadable minified soup.
Turn async stack traces on and blackbox your dependencies by default. These are DevTools settings, but treat them as team defaults, a call stack that spans awaits and shows only your frames is worth more than any amount of after the fact logging.
Make the linter and type checker block CI, and ratchet them. Floating promise, no misused promises, and strict equality rules prevent entire classes of the async and coercion bugs the ladder warns about. Every escaped bug earns a new rule so it can't escape twice.
Plant durable performance.mark/measure milestones around the phases that matter (boot, first data, the expensive transform). They cost nothing when unused and turn an opaque flame chart into an annotated timeline the moment you record one.
Keep a scratch reproduction harness handy, a tiny script or page where you can attach and force GC / take snapshots without the noise of the full app. Reproducing a leak in isolation is ten times easier than fishing it out of production traffic.

See also.
Debugging at staff level, the playbook that drives these instruments.
Concepts ladder, the ideas each instrument lets you observe.
Event loop and schedulers, the queue model behind async ordering and profiler timelines.
Garbage collection, the reachability model behind heap snapshots and leak hunts.
Profiling and benchmarking, measuring performance rigorously, beyond a single flame chart.
Node.js, the server side runtime, its inspector, and its diagnostic flags.


Part 18. Dictionary.

JavaScript, The Language Deeply: Dictionary.
Exhaustive alphabetically sorted glossary of JavaScript terms of art. Each entry is 1, 3 sentences with a brief example where it clarifies.

A.

Abstract equality, Equality operator that performs type coercion before comparing; is true because the string is converted to a number. The full algorithm is defined by the Abstract Equality Comparison spec steps and has many surprising edge cases. Prefer strict equality  unless you deliberately want coercion.

Abstract operation, A named algorithm described in the ECMAScript specification that is not directly callable in JS but is invoked internally (e.g., ToPrimitive, ToNumber, ToString). Understanding abstract operations explains why coercion behaves the way it does.

Array exotic object, An ordinary object that additionally keeps its length property in sync with the highest numeric index, making it behave like a list. Arrays are objects, not a separate type.

Array.from, Static method that creates a new array from any iterable or array like object (has length and indexed properties). Accepts an optional mapping function: yields.

async/await, Syntactic sugar over promises that lets you write asynchronous code in a synchronous style. An async function always returns a promise; await pauses execution of that function until the awaited promise settles, without blocking the event loop.

async generator, A function declared that combines generator and async semantics; it produces values over time by yielding promises, consumed with. Useful for streaming data sources such as paginated APIs or file reads.

Autoboxing, The implicit, temporary wrapping of a primitive value in its corresponding wrapper object when you access a property or method on it. works because the engine momentarily boxes into a String object, calls the method, then discards the wrapper.

B.

BigInt, A built in numeric type that can represent integers of arbitrary size, written with an n suffix. BigInt and Number cannot be mixed in arithmetic without explicit conversion; throws a TypeError.

Binding, An association between an identifier (name) and a value within a scope; created by var, let, const, function declarations, parameters, and import statements. In ESM, exported bindings are live (see: live bindings).

Block scope, The scope created by a pair of curly braces (e.g., if, for, bare blocks); let and const are block scoped, while var is not. Variables declared with let/const inside a block are inaccessible outside it.

C.

Call stack, A LIFO (last in, first out) data structure the JavaScript engine uses to track active function invocations; each call pushes a frame, each return pops one. A stack overflow occurs when recursion runs deep enough to exhaust the stack's capacity.

call / apply / bind, Three Function.prototype methods that explicitly set this. invokes immediately with individual arguments; invokes immediately with an array; returns a new, permanently bound function without calling it.

Class, Syntactic sugar introduced in ES2015 for the prototype based inheritance pattern; creates a constructor function Foo whose prototype inherits from Bar.prototype. Under the hood it is still prototypal delegation, classes do not introduce a new object model.

Closure, A function that retains a reference to its lexical environment even when invoked outside that environment. The closed over variables stay alive as long as the closure itself is reachable, which is a common source of both power and memory leaks.

Coercion, The automatic or explicit conversion of a value from one type to another. Implicit coercion is triggered by operators (, template literals); explicit coercion uses Number, String, Boolean, etc.

CommonJS (CJS), The module system popularised by Node.js, using require to load modules synchronously and module.exports / exports to expose values. CJS modules are evaluated at load time and exports are copied values, not live bindings (contrast: ESM).

Computed property name, A property key determined at runtime by an expression in square brackets. Useful for dynamically generating keys, e.g.

Concurrency, JavaScript's execution model is single threaded but concurrent in the sense that asynchronous work can overlap in perceived time via the event loop. True parallelism requires Web Workers or Worker Threads.

D.

Dead zone, See: temporal dead zone.

Delegation, JavaScript's inheritance mechanism: when you read a property not found on an object, the engine walks up the prototype chain to find it on a linked object. This is prototype based delegation rather than class based copying.

Destructuring, Syntax that extracts values from arrays or properties from objects into distinct variables in one expression. is object destructuring and is array destructuring; defaults and renaming are supported.

Dynamic import, The expression that loads an ESM module asynchronously at runtime and returns a promise resolving to the module namespace object. Enables code splitting and conditional loading that static import declarations cannot.

E.

ECMAScript (ES), The specification that standardises JavaScript, published by ECMA International (TC39 committee). Version suffixes (ES5, ES2015/ES6, ES2020, etc.) indicate the year or version in which features were standardised.

Engine, The runtime that parses, compiles, and executes JavaScript source code (e.g., V8 in Chrome/Node, SpiderMonkey in Firefox, JavaScriptCore in Safari). Modern engines use JIT compilation, not pure interpretation.

Enumerable, A property descriptor attribute; when the property shows up in for.in loops and. Properties added normally are enumerable by default; those added via Object.defineProperty default to non enumerable.

Error.cause, An optional second argument to the Error constructor  that chains errors together for better diagnostic trails. Accessible as err.cause; standardised in ES2022.

ESM (ECMAScript Modules), The official JavaScript module system using static import/export declarations. ESM modules are parsed before execution (enabling static analysis and tree shaking), exports are live bindings, and top level await is supported.

Event loop, The mechanism that continuously checks whether the call stack is empty and, if so, picks the next task from a queue to execute. It coordinates macrotasks, microtasks, I/O callbacks, and rendering in a single thread.

Execution context, The internal record the engine creates each time code runs; it holds the variable environment, lexical environment, and this binding for that invocation. The global execution context exists for the lifetime of the program.

F.

Falsy, A value that coerces to false in a boolean context. The complete falsy set is: false, (empty string), null, undefined, and NaN. Everything else is truthy.

FinalizationRegistry, An object that lets you register a callback to be called after a target object has been garbage collected. Useful for cleanup of external resources; the callback timing is non deterministic and engine dependent (do not rely on it for critical logic).

Floating promise, A promise that is created and not awaited or ed; if it rejects, the rejection may go unhandled. This is a common async bug, the returned promise is floating.

for.of, An iteration statement that consumes any iterable (arrays, strings, Maps, Sets, generators, etc.) by calling the iterable protocol. Contrast with for.in, which iterates over enumerable property keys (usually not what you want on arrays).

Function declaration, A statement that is fully hoisted: the name and the function body are available throughout the enclosing scope before the declaration line. Contrast with function expression, which is not hoisted.

Function expression, A function assigned to a variable. The variable binding is hoisted (to undefined for var, or to the TDZ for let/const) but the function value is not assigned until that line executes.

G.

Garbage collection (GC), Automatic memory management that reclaims memory occupied by objects no longer reachable from any root. JavaScript engines use various strategies (primarily mark and sweep) so you never call free explicitly.

Generator, A function declared with that can pause its execution at each yield expression and resume later, producing a lazy sequence of values. Calling a generator function returns a generator object conforming to both the iterable and iterator protocols.

Getter / setter, Accessor property descriptors that define get and/or set functions to be called when a property is read or written. Defined inline with or via Object.defineProperty.

Global object, The top level object whose properties are globally accessible; window in browsers, global in Node.js, globalThis in any modern environment. Variables declared with var at the top level become properties of the global object.

H.

Hoisting, The engine's behaviour of processing declarations before executing code in a scope. var declarations are hoisted and initialised to undefined; function declarations are hoisted and fully initialised; let/const are hoisted but not initialised (temporal dead zone).

I.

IEEE 754, The binary floating point standard that JavaScript's Number type follows (double precision 64 bit). This is why and why there is a maximum safe integer.

IIFE (Immediately Invoked Function Expression), A function expression that is called immediately after definition. Historically used to create a local scope before block scoping existed; still occasionally useful for self contained setup.

Iterable protocol, A contract an object fulfils by implementing which returns an iterator object. Arrays, strings, Maps, Sets, generators, and NodeLists are built in iterables; anything iterable can be used with for.of, spread, and destructuring.

Iterator protocol, A contract an object fulfils by implementing a next method that returns objects. When done is true, iteration is complete. A generator object satisfies both the iterable and iterator protocols.

L.

Lexical environment, The internal data structure the engine uses to map identifiers to values within a given scope; each call to a function or entry into a block creates a new lexical environment linked to its outer (enclosing) one, forming the scope chain.

Lexical scope (static scope), A scoping rule where the scope of a variable is determined by where it is written in the source code, not where functions are called. JavaScript is lexically scoped; closures capture their lexical environment.

Live bindings, In ESM, an exported name is a live binding: if the exporting module updates the variable, the importing module sees the new value immediately. This is the key difference from CommonJS, where require copies the value at import time.

M.

Macrotask (task), A unit of work picked from the task queue by the event loop (e.g., setTimeout callback, setInterval callback, I/O event, script evaluation). After each macrotask the engine drains the microtask queue before picking the next macrotask.

Map, A keyed collection that allows any value (including objects) as keys and preserves insertion order. Unlike plain objects, Maps do not conflate data keys with prototype properties, making them safer for arbitrary key value storage.

Mark and sweep, The dominant garbage collection algorithm: the engine starts from root references, marks every reachable object, then sweeps away unmarked ones. Modern engines use generational and incremental variants to reduce pause times.

Memory leak, A situation where memory that is no longer needed remains reachable (and thus not collected) because a reference to it is unintentionally kept alive, common causes include global variables, forgotten event listeners, and closures holding stale references.

Memoization, A caching technique where the result of a pure function call is stored keyed by its arguments so repeated calls with the same inputs return the cached value without recomputation.

Microtask, A high priority callback scheduled by promises (//), queueMicrotask, and MutationObserver; the microtask queue is fully drained after every task (and after each macrotask) before the event loop moves on. This is why promise callbacks always run before the next setTimeout.

Module, A self contained unit of code with its own scope; top level variables are not global. ESM modules are singletons: the same instance is shared across all importers.

N.

NaN (Not a Number), A special Number value representing an invalid or indeterminate numeric result (e.g., ). Crucially, it is the only value in JS not equal to itself; use to test for it reliably.

Nullish coalescing, An operator that returns the right hand side only when the left hand side is null or undefined (not merely falsy). returns; returns. Contrast with, which triggers on any falsy value.

Number, The primary numeric type in JavaScript, a 64 bit IEEE 754 double precision float that represents both integers and fractions. It has special values: Infinity, and NaN.

Number.MAX SAFE INTEGER, The largest integer that can be exactly represented without loss of precision in a 64 bit float: (2 53 − 1). Integers beyond this value may not round trip correctly; use BigInt for larger integers.

O.

Object, Any non primitive value in JavaScript; a collection of key value pairs (properties) with a prototype link. Functions, arrays, dates, maps, sets, and regular expressions are all objects.

Object.create, Creates a new object whose prototype is the provided argument. Passing null creates a truly prototype free dictionary object, useful to avoid prototype pollution.

Object.freeze, Makes an object shallowly immutable: existing properties cannot be added, removed, or reconfigured, and data properties cannot be written. Deeply nested objects are not frozen; use recursive freezing or structuredClone + freeze for deep immutability.

Object.is, A comparison function that behaves like but handles two edge cases: is true and is false. Use it when you need to distinguish these special numeric values.

Optional chaining, An operator that short circuits to undefined if the left hand side is null or undefined rather than throwing. safely navigates a chain of potentially absent properties.

P.

Primitive, One of the seven basic, immutable value types in JavaScript: string, number, bigint, boolean, undefined, null, and symbol. Primitives are passed and compared by value, not by reference.

Promise, An object representing the eventual completion (or failure) of an asynchronous operation; it can be in one of three states: pending, fulfilled, or rejected. Promises chain via and, and are consumed with.

Promise.all, Takes an iterable of promises and returns a promise that fulfils with an array of results when all input promises fulfil, or rejects immediately when any one rejects (fail fast). Use Promise.allSettled when you want all outcomes regardless of failures.

Promise.allSettled, Returns a promise that fulfils with an array of outcome objects ( or ) after all input promises settle, whether fulfilled or rejected.

Promise.any, Returns a promise that fulfils as soon as any of the input promises fulfils; rejects with an AggregateError only if all inputs reject.

Promise.race, Returns a promise that settles (fulfils or rejects) as soon as the first input promise settles, discarding the rest.

Property descriptor, An internal record describing a property's attributes. Data descriptors have value and writable; accessor descriptors have get and set. Both share enumerable and configurable. Inspected with Object.getOwnPropertyDescriptor.

Prototype chain, The linked list of objects connected via their internal slot (accessible as proto or via Object.getPrototypeOf). Property lookup walks this chain until the property is found or the chain ends at null.

Q.

queueMicrotask, A global function that schedules a callback in the microtask queue, identical in timing to a resolved promise callback but without creating a promise object. Useful for deferring work to after the current synchronous code but before the next macrotask.

R.

Reachability, An object is reachable if it can be accessed via any chain of references starting from a root (global variables, the call stack, registers). Unreachable objects are eligible for garbage collection.

Reference type, Any non primitive; objects are compared and assigned by reference (the memory address), not by value. Two objects with identical contents are not equal unless they are literally the same object.

Rest parameter, A function parameter prefixed with that collects all remaining arguments into a real array. Unlike the legacy arguments object, rest parameters work with arrow functions and can be destructured.

S.

Scope, The region of code where a binding is accessible. JavaScript has global scope, function scope (for var), and block scope (for let/const).

Scope chain, The nested series of lexical environments from the innermost scope outward to the global scope; identifier lookup walks this chain. Established at function definition time (not call time), making JavaScript lexically scoped.

Set, A collection of unique values in insertion order; adding a duplicate is a no op. Provides O(1) has, add, and delete (hash based). Unlike arrays, Sets do not support index access.

Shadowing, When a variable declared in an inner scope has the same name as one in an outer scope; the inner binding "shadows" the outer one within its scope. The outer binding still exists and is accessible outside the inner scope.

Signed zero, IEEE 754 has two zeros: and. They compare as equal with, but is false. Division by signed zero produces Infinity or respectively, which can silently affect calculations.

Spread, Syntax that expands an iterable (in call expressions or array literals) or an object's own enumerable properties (in object literals). concatenates iterables; shallow merges objects.

strict equality, Equality operator that compares both value and type without coercion; is false. The only exception to reflexivity is, which is false.

strict mode, An opt in restricted subset of JavaScript enabled by or automatically inside ES modules and classes. It eliminates silent errors (e.g., assigning to undeclared variables throws), disables legacy features, and improves optimisability.

structuredClone, A global function that deep clones a value using the Structured Clone Algorithm, handling many built in types (Date, Map, Set, ArrayBuffer, etc.) that cannot. It throws on functions and does not preserve prototype chains.

Structural sharing, An immutability optimisation where new data structures share unchanged portions of the old structure rather than copying everything. Not a built in JS language feature, but used by immutable data libraries (e.g., Immer, Immutable.js) to keep cloning cheap.

Symbol, A primitive type where every Symbol call produces a guaranteed unique value, usable as an object property key that cannot collide with string keys. Well known symbols (e.g., Symbol.iterator, Symbol.toPrimitive) customise built in language behaviours.

Symbol.iterator, The well known symbol used as the key for the method that makes an object iterable. must return an iterator. Built in iterables (Array, String, Map, Set) implement this method.

Symbol.toPrimitive, A well known symbol; a method on an object keyed by this symbol is called by the engine during coercion (via ToPrimitive), receiving a hint argument (, or ) so the object can control how it converts itself.

T.

Temporal dead zone (TDZ), The period between entering a block scope and the let/const declaration being evaluated; accessing the binding during this period throws a ReferenceError. The name refers to the fact that the binding is technically registered (hoisted) but not yet initialised.

this binding, The value of the this keyword inside a function; determined differently depending on how the function is called. Regular functions get their this from the call site; arrow functions inherit this from their enclosing lexical scope. call, apply, and bind override it.

Top level await, The ability to use await at the top level of an ES module (outside any async function). The module is treated as implicitly async; importing modules wait for the dependency's top level awaits to settle before proceeding.

ToPrimitive, An abstract operation the engine invokes to convert an object to a primitive. It first checks for Symbol.toPrimitive; otherwise tries valueOf then toString (or the reverse order depending on the hint: checks toString first).

try/catch/finally, JavaScript's exception handling construct. Code in try runs normally; if it throws, control jumps to catch (which receives the error). finally always runs regardless of whether an exception was thrown or caught, and even if try or catch returns.

truthiness, A value is truthy if it coerces to true in a boolean context. Every value is truthy except the eight falsy values. Used implicitly by if, and the ternary.

typeof, A unary operator that returns a string identifying a value's type, or. Notable quirk: (a historical bug, not intended semantics).

U.

undefined, The primitive value automatically assigned to declared but uninitialised variables, missing function parameters, and absent object properties. Also the explicit return value of functions that return nothing. Not the same as null, which is an explicit empty object reference.

Unhandled rejection, A promise that rejects and has no handler or await in a. Browsers emit a console warning; Node.js (v15+) terminates the process by default on an unhandled rejection unless an unhandledRejection handler is registered.

V.

Value vs reference, Primitive values are stored and copied by value; two variables holding are completely independent. Object values (objects, arrays, functions) are stored by reference; assigning an object to another variable copies the reference (pointer), so both variables see mutations.

var, The pre ES2015 variable declaration keyword; function scoped (or global scoped), hoisted and initialised to undefined, and not block scoped. Re declaration in the same scope is silently allowed. Avoid in modern code; use let or const instead.

W.

WeakMap, A Map variant where keys must be objects and key value pairs are held weakly: if the key object has no other references, the pair can be garbage collected. Not iterable and has no size; useful for private data or caches keyed by object identity.

WeakRef, Holds a weak reference to an object: calling returns the object if it is still alive, or undefined if it has been collected. Useful for optional caches; the object must be kept alive by other strong references if needed.

WeakSet, A Set variant where values must be objects and are held weakly. Not iterable; useful for tagging objects (e.g., "has this DOM node been processed?") without preventing garbage collection.

Wrapper object, The object form of a primitive type, created explicitly with, or. Nearly always a mistake to use explicitly; the engine creates transient wrapper objects automatically during autoboxing.

Y.

yield, The keyword used inside a generator to pause execution and emit a value to the consumer. pauses and sends expr; the generator resumes when is called, and resumeValue becomes the result of the yield expression inside the generator.

yield, Delegates iteration to another iterable or generator, forwarding all its values to the outer generator's consumer. is equivalent to yielding each element individually.

Last updated: 2026 07 13. Verify engine specific behaviour and spec precise limits against MDN and the current ECMAScript specification.


Part 19. Documentation.

JavaScript, Reference.
Original reference written to mirror the scope of this skill's lesson ladder. Authoritative source: MDN JavaScript Guide (https://developer.mozilla.org/en US/docs/Web/JavaScript) and the ECMAScript spec (https://tc39.es/ecma262/).

Values, types, and typeof.

JavaScript has seven primitive types, string, number, bigint, boolean, undefined, symbol, null, plus object (which includes arrays, functions, dates, etc.). Primitives are immutable and compared by value; objects are compared by reference.

typeof is the runtime type probe, but it has two famous quirks: (a 1995 bug now frozen by the spec) and (functions are callable objects). For everything else typeof returns the expected tag. To distinguish object subtypes, reach for, instanceof, or which yields strings like.

number is an IEEE 754 double, so integers are exact only up to Number.MAX SAFE INTEGER (2 53 − 1). Beyond that, use bigint. is the canonical floating point gotcha, compare with an epsilon or use integer cents for money.

Coercion, truthiness, and equality.

There are two equality operators. (strict) compares type and value with no conversion. (loose) applies the abstract equality coercion algorithm, which produces surprises (, ). Rule of thumb: always use except the one idiomatic case, which is true for both null and undefined.

Falsy values are exactly: false, null, undefined, NaN. Everything else is truthy, including, and. The (nullish coalescing) operator only falls through on null/undefined, unlike which falls through on any falsy value; use when or are valid inputs. Optional chaining short circuits to undefined on a nullish reference.

Scope, hoisting, and the TDZ.

var is function scoped and hoisted with an initial value of undefined. let/const are block scoped and hoisted too, but live in the Temporal Dead Zone from the top of the block until their declaration, accessing them early throws ReferenceError. Function declarations are fully hoisted (callable before their line); function expressions are not.

Prefer const by default, let when reassignment is needed, and avoid var. const prevents rebinding the identifier, not mutation of the referenced object.

Closures and captured state.

A closure is a function plus the lexical environment it was created in. The function keeps a live reference to outer variables, not a snapshot, which is why the classic logs the final value of i repeatedly, while let creates a fresh binding per iteration. Closures power module privacy, memoization, currying, and React hooks' stale closure pitfalls.

Objects, prototypes, and this.

Every object has an internal link (exposed via Object.getPrototypeOf / proto ). Property lookups walk the prototype chain until found or null. class syntax is sugar over prototype based inheritance.

this is determined by call site, not definition site: a bare call becomes undefined (strict) or global object; a method call becomes obj; becomes the new instance; becomes the explicit value. Arrow functions have no own this, they capture it lexically, which is exactly why they're used for callbacks that must keep the surrounding this.

Collections and iteration.

Beyond arrays and plain objects, use Map (any key type, ordered, sized) and Set (unique values) for real collection work; WeakMap/WeakSet hold keys weakly so entries are GC eligible when the key is otherwise unreachable. Iteration protocols: an object is iterable if it has, spread, and destructuring consume iterables. walks enumerable string keys (including inherited ones) and is a frequent bug source for arrays, prefer or array methods.

Know the array toolkit cold, at (negative indexing), and the immutable by default (ES2023).

The event loop and async control.

JS is single threaded with an event loop. The call stack runs to completion, then the runtime drains the microtask queue (Promise callbacks, queueMicrotask) fully, then takes one macrotask (timers, I/O, DOM events) and repeats. This is why a resolved Promise's runs before a.

Microtasks drain completely between every macrotask, so Promise callbacks always beat.

Promises model a single future value with states pending becomes fulfilled/rejected. is syntactic sugar over promises; await suspends the async function and schedules resumption as a microtask. Concurrency primitives: Promise.all (fail fast, all results), allSettled (never rejects), race (first settle), any (first fulfillment). A common performance bug is awaiting in a loop sequentially when the calls are independent, collect promises and.

Generators, iterators, and modules.

Generator functions  produce iterators via yield, enabling lazy sequences and cooperative pausing; they underpin many state machine and streaming patterns. ES modules (import/export) are static, statically analyzable (enabling tree shaking), strict mode by default, and have live bindings, importers see later mutations of exported lets. They differ from CommonJS (require/module.exports), which is dynamic and value copied.

Errors, immutability, and robustness.

Throw Error subclasses, not strings, so stack traces survive. Use; remember awaited rejections are caught by surrounding. Object.freeze gives shallow immutability; structural sharing or libraries (Immer) handle deep cases. Defensive habits: validate at boundaries, fail loudly in dev, narrow types before use.

Memory, GC, and the runtime model.

V8 uses a generational, mark and sweep garbage collector: short lived objects in a young generation collected cheaply, survivors promoted to an old generation. Leaks come from unintended retention, lingering closures, detached DOM nodes held by JS, growing global caches, and forgotten timers/listeners. Hidden classes and inline caches mean monomorphic property access (consistent object shapes) is far faster than polymorphic; initialize all fields in a constructor and avoid deleting properties on hot objects.
