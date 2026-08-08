Frontend Fundamentals. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-fundamentals/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-fundamentals/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-fundamentals/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-fundamentals/high-level-lesson.md)
5. [Document And Dom](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-fundamentals/lessons/L01-document-and-dom.md)
6. [The Render Pipeline](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-fundamentals/lessons/L02-the-render-pipeline.md)
7. [The Client Event Loop](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-fundamentals/lessons/L03-the-client-event-loop.md)
8. [State As Single Source Of Truth](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-fundamentals/lessons/L04-state-as-single-source-of-truth.md)
9. [Declarative Ui And Reconciliation](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-fundamentals/lessons/L05-declarative-ui-and-reconciliation.md)
10. [Data Flow And Server State](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-fundamentals/lessons/L06-data-flow-and-server-state.md)
11. [Component Design And Composition](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-fundamentals/lessons/L07-component-design-and-composition.md)
12. [Perceived Vs Actual Performance](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-fundamentals/lessons/L08-perceived-vs-actual-performance.md)
13. [Accessibility And The Platform Contract](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-fundamentals/lessons/L09-accessibility-and-the-platform-contract.md)
14. [Scaling A Ui Codebase](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-fundamentals/lessons/L10-scaling-a-ui-codebase.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-fundamentals/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-fundamentals/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-fundamentals/dictionary.md)


Part 1. Index.

Frontend Fundamentals.
The mental models beneath any UI framework: the browser as a platform, the render loop, where state lives, and how data flows, the ideas that survive every framework migration.

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: the document and the DOM
L02: the render pipeline
L03: the client event loop
L04: state as the single source of truth
L05: declarative UI and reconciliation
L06: data flow and server state
L07: component design and composition
L08: perceived vs actual performance
L09: accessibility and the platform contract
L10: scaling a UI codebase


Part 2. Rubric.

Frontend Fundamentals, The Mental Models Beneath the Framework.

Self Assessment Rubric (1, 10).

Rate yourself by what you can do on demand, in any framework or none, not by what you've read. These are the platform and framework agnostic models beneath React/Vue/Svelte/Angular; an engineer fluent in one framework's API but weak here writes code that breaks in surprising ways and doesn't transfer. Be honest, inflating your score just means you study the wrong things next.


Part 3. Concepts.

Frontend Fundamentals, The Mental Models Beneath the Framework.

A guided ladder from the browser's raw machinery to architecting a UI at scale. Each rung names a concept cluster, orients you, and gives a concrete handle, a small deliverable that forces the thinking. Work them in order. The throughline: a frontend is a projection of state onto a screen that a human can change, and everything here is about controlling that projection. Nothing is tied to React, Vue, or any framework, these are the ideas the frameworks are built on top of, the ones that stay true when you switch.

Rung 1, Beginner The Document and the DOM.

Cluster: What the browser actually builds and mutates

Before frameworks, there is the document. The browser parses HTML into the DOM, a live tree of nodes that is the page. Everything visual is a consequence of that tree plus its styles. "Updating the UI" always means, underneath every abstraction, mutating that tree. The DOM is also the slow part: it's a large, stateful, browser owned structure, and touching it has costs that frameworks spend enormous effort minimizing. Understanding that the DOM is the real, mutable thing, and that your framework's job is to keep it in sync with your data, demystifies everything above it.

Handle: With no framework, write a tiny page that renders a list from a JavaScript array and adds an item on button click, first by setting innerHTML (blowing away and rebuilding the tree), then by creating and appending a single node. Write two sentences on the difference in what the browser had to do.

Rung 2, Beginner The Render Pipeline.

Cluster: How pixels actually get on screen

The browser turns the DOM and CSS into pixels through a pipeline: parse becomes build the DOM and CSSOM becomes layout (compute every box's geometry) becomes paint (fill in pixels) becomes composite (assemble layers onto the screen). Changing different things re triggers different amounts of this pipeline: changing geometry forces layout (reflow, expensive); changing color forces paint; changing transform/opacity can be handled by the compositor alone (cheap). Why some UIs feel buttery and others janky is almost always a story about which stage you're forcing the browser to redo, and how often.

Geometry changes force the whole pipeline; transform and opacity changes skip straight to the compositor.

Handle: Take a simple animation done by animating top/left (which forces layout every frame) and rewrite it to animate (compositor only). Describe which pipeline stages each version triggers per frame and why one can hold 60fps while the other drops frames.

Rung 3, Novice The Client Event Loop.

Cluster: Why the UI freezes, and how async really works

The browser runs your JavaScript on a single main thread that also does layout, paint, and event handling. That thread runs an event loop: pull a task, run it to completion, drain the microtask queue, maybe render, repeat. Two consequences dominate frontend life: (1) any long running synchronous JS blocks rendering and input, the page freezes, because the thread can't paint while it's busy; and (2) async (promises, await, timers, fetch) doesn't mean parallel, it means "resume later on the same thread." Mastering the order of tasks, microtasks, and render frames is what lets you keep an interface responsive.

Every microtask, including ones queued by other microtasks, drains before the browser gets a chance to render a frame.

Handle: Predict the exact output order of a snippet mixing console.log, and an await. Run it, reconcile any surprises, and write the rule you derived for task vs microtask ordering. Then identify one place in real code where a long synchronous loop would jank the UI, and how you'd break it up.

Rung 4, Novice State as the Single Source of Truth.

Cluster: Where the truth lives, and deriving the rest

The central idea of modern UI: keep one authoritative copy of state, and treat what's on screen as a derivation of it, not a second copy you hand sync. Bugs explode when the same fact lives in two places (the variable says logged in, the DOM still shows "Sign in") and they drift. The discipline is to identify the minimal source state, derive everything else (don't store what you can compute), and make the UI a pure function of that state. This rung is the conceptual heart of why declarative frameworks exist, they automate the "keep the screen in sync with the truth" job you'd otherwise do by hand.

Handle: Take a small feature (e.g., a filtered, sorted list with a "select all" checkbox). Identify the minimal source state and list everything that should be derived rather than stored. Point out one piece of state that, if duplicated, would be a classic source of drift bugs.

Rung 5, Intermediate Declarative UI and Reconciliation.

Cluster: Describing UI as a function of state

Imperative UI says how to mutate the DOM step by step ("find this node, change its text, toggle that class"). Declarative UI says what the UI should look like for the current state ("given state S, the screen is this"), and a runtime figures out the minimal DOM mutations to get there. That runtime job, diffing the desired output against the current DOM and applying only the differences, is reconciliation (the virtual DOM diff, or a compiler's dependency tracking). Understanding reconciliation explains keys, why identity matters, why "derive don't mutate," and where re render performance problems come from, across every framework that uses the idea.

The runtime matches nodes by key, not by identity, so with index keys the focus state jumps to whichever row now sits at index 0.

Handle: Explain, for a list that reorders, why a stable key/identity per item lets the runtime move nodes instead of destroying and recreating them, and construct a concrete case where using the array index as the key produces a visible bug (e.g., a focused input or checkbox state attaching to the wrong row).

Rung 6, Intermediate Data Flow and Server State.

Cluster: The async truth that lives somewhere else

Most real UIs are windows onto state that lives on a server. That changes the problem: the truth is remote, asynchronous, and can be stale. "Server state" behaves differently from local UI state, it needs fetching, loading and error representations, caching, invalidation, and reconciliation with optimistic local changes. Conflating the two (storing server data in the same place and way as a toggle's on/off) is a major source of frontend complexity. The mature model separates server cache (fetched, cached, revalidated) from client state (ephemeral UI like "is this menu open"), and treats every fetch as a small distributed systems problem with a happy path and loading/error/stale paths.

A screen backed by server state has to represent all of these, not just "has data."

Handle: For one screen that loads remote data, enumerate every state it can be in beyond "has data": loading, empty, error, refetching, and stale while revalidating. Sketch what the UI shows in each. Then identify which of its state is genuinely server cache vs genuinely client state, and why mixing them would hurt.

Rung 7, Advanced Component Design and Composition.

Cluster: Drawing boundaries in a UI

Components are the frontend's modules, so coupling and cohesion (SE fundamentals Rung 3) apply directly. The recurring skills: separating components that hold state and orchestrate from components that just render what they're given (container/presentational, or "smart/dumb"); designing a component's props as its interface/contract (SE fundamentals Rung 5); composing behavior by nesting and passing children rather than building god components with thirty props; and lifting state to the lowest common owner rather than scattering or globalizing it. Good component design is what keeps a UI codebase changeable as it grows; bad component design is why one is terrifying to touch.

Handle: Take a bloated component (many responsibilities, many props, fetching + state + rendering tangled). Redraw its boundaries: which part should own state, which should be a pure presentational child, what the prop contract of each becomes. Note one prop that was really a "control flag" (SE Rung 3 control coupling) and how composition removes it.

Rung 8, Advanced Perceived vs Actual Performance.

Cluster: Fast, and feeling fast, two different problems

Frontend performance has two faces. Actual performance is measurable work: bytes shipped, JS parsed and executed, the cost of renders, layout thrashing (Rung 2), main thread blocking (Rung 3). Perceived performance is how fast it feels: time to first meaningful paint, responsiveness to input, the absence of jank, skeletons instead of spinners, optimistic updates that respond instantly. They're related but distinct, a technically fast app can feel slow (blank screen then everything at once) and a technically heavier app can feel instant (progressive reveal, immediate feedback). The toolkit: measure with the right instruments (Core Web Vitals, flame charts), reduce the JS that blocks the main thread, split and defer what isn't needed now, and design the waiting experience deliberately.

Handle: For a slow interaction, separate the actual performance levers (bundle size, render cost, blocking work, layout thrashing) from the perceived performance levers (optimistic update, skeleton, prioritizing the visible, deferring offscreen work). Propose one fix from each column and predict its effect on a specific metric (e.g., INP, LCP).

Rung 9, Expert Accessibility and the Platform Contract.

Cluster: The UI as something everyone can operate

The web platform comes with a contract: native elements carry built in semantics (a is focusable, announces itself to a screen reader, fires on Enter/Space, works without a mouse) that assistive technology and the browser rely on. Accessibility is mostly the discipline of honoring that contract rather than re inventing it, using the right element, preserving keyboard operability and focus management, conveying state through proper semantics/ARIA, and respecting user preferences (reduced motion, contrast). It's an expert rung not because the APIs are hard but because doing it well requires understanding the platform's machinery deeply enough to know when you're breaking a contract the rest of the stack depends on, and it makes you a better engineer because it forces precise thinking about what a component is, not just how it looks.

Handle: Take a custom control built from s (e.g., a fake dropdown or toggle). List every part of the platform contract it broke (focusability, keyboard operation, role/state announcement, the association). Rebuild it on the right native elements / ARIA so it works by keyboard and screen reader, and note what you got "for free" by honoring the platform.

Rung 10, Master Scaling a UI Codebase.

Cluster: Frontend architecture as a system of decisions

The capstone composes everything below into choices that hold up across many engineers and years. Rendering strategy (client vs server vs static vs streaming) is an architecture decision with real tradeoffs (frontend architecture tradeoffs covers this terrain). A design system / component library turns ad hoc components into a governed, consistent, accessible vocabulary, raising cohesion and reuse across teams. State architecture decides what's local, what's shared, what's server cache, and what's URL state, so the app doesn't collapse into global state spaghetti. Module and ownership boundaries (and sometimes micro frontends) decide how teams work without colliding (Conway's Law). Mastery is making these cohere, a rendering choice, a state model, and a component architecture that reinforce rather than fight each other, and defending the whole to skeptical peers.

Handle: For a non trivial app, write a one page frontend architecture sketch: the rendering strategy and why; the state model (local / shared / server cache / URL) and where each kind lives; the component/design system boundary; and the team ownership seams. Call out one place where two choices could conflict and how you reconciled them.


Part 4. High Level Lesson.

Frontend Fundamentals, The Mental Models Beneath the Framework.

A frontend is a projection of state onto a screen that a human can change. Every idea in this lesson is about controlling that projection, none of it is tied to React, Vue, Svelte, or Angular. These are the ideas the frameworks are built on top of, the ones that stay true when you switch frameworks or when a framework doesn't exist yet. By the end of Level 10 you'll be able to reason from the raw browser (the DOM, the render pipeline, the single threaded event loop) up through state design, declarative rendering, server data, component architecture, performance, accessibility, and finally full frontend architecture at team scale, and you'll be able to explain why, mechanically, not just what.

The ten levels build on each other in a strict chain: Level 1 gives you the tree the browser owns; Level 2 explains why touching it costs what it costs; Level 3 explains the single thread everything competes for; Level 4 gives you the discipline (single source of truth) that everything above is built to serve; Level 5 shows how a runtime automates that discipline against the costly tree from Level 1; Level 6 extends state to data that lives on a server; Level 7 organizes components around all of it; Level 8 splits performance into what's actually happening vs. what it feels like; Level 9 is the platform's contract with everyone who isn't using a mouse; Level 10 composes everything into architecture that survives many engineers and years.

How to use this lesson.

Read it top to bottom once for the throughline, then use it as a sparring partner: ask to be quizzed on any level, ask "why" on any claim, or ask for another concrete example of any pitfall. Everything you need, no other file, no external doc, is here.

The 10 Level Map.

Level 1, The Document and the DOM.

Capability: See the DOM as the real, mutable tree underneath every framework, and reason about the cost of touching it.

Concept cluster: the DOM as a live tree of nodes; the DOM API (createElement, appendChild, textContent, querySelector); the split between "your JS data" and "the DOM", two things that do not sync automatically; the cost asymmetry between (rebuild) and surgical node creation (touch only the delta); DocumentFragment and batching; node state (focus, scroll, listeners, in flight animation) that gets destroyed with the node.

Teaching.

When a browser receives HTML, it parses that text into a tree of node objects, the DOM. From that instant, the HTML text is irrelevant; the DOM tree is the page. Whatever you see is a rendering of that tree, and every visible change, yours, or a framework's, is, underneath, a mutation of that tree. React, Vue, Svelte: all of them are machines for deciding how to mutate this tree on your behalf. They differ in how they decide; the thing being decided is always the same set of primitives: create, change, move, remove a node.

The defining tension of frontend work is that your data (a JS array, a count variable) and the DOM (what's on screen) are two separate representations of the same intended truth, and nothing keeps them in sync by default. in JS changes nothing on screen until you also find the relevant text node and update it. Every UI framework's core job is bridging exactly this gap.

Not all DOM touches cost the same. Setting innerHTML on a container tells the browser: destroy this entire subtree, re parse a string, build a fresh subtree, even if 99% of the result is unchanged. This destroys not just visible content but node state: focus position, scroll offset, attached listeners, in flight CSS animations. Creating one node and appending it leaves everything else untouched, the work scales with what changed, not with the whole list. This exact contrast, "rebuild everything" vs. "touch only the delta", is the single idea the rest of the frontend stack exists to automate (see Level 5's reconciliation, which gets you the convenience of "just describe the whole UI" with the efficiency of "only touch the delta").

You'll rarely write raw DOM code once you're using a framework, but the framework's behavior only makes sense in terms of the tree: why you need a stable key on list items (Level 5) is because the runtime is trying to match your data to existing nodes and reuse them; why an input loses focus on some re render is because a node got destroyed and recreated; why a page is janky (Level 2) is because you're forcing expensive tree and layout work too often.

Pitfalls: treating "View Source" HTML as current truth (inspect the live Elements panel instead); assuming a JS variable change updates the screen by itself; reaching for innerHTML for dynamic/untrusted content (rebuilds subtrees and opens XSS injection, use textContent + the node API instead); appending nodes one by one in a tight loop (batch into a DocumentFragment); treating DOM updates as free.

Prove it: With no framework, render a list from a JS array and add an item on click, first via (rebuild), then via creating+appending a single node. Write two sentences on what the browser had to do differently in each case.

Level 2, The Render Pipeline.

Capability: Explain how DOM + CSS become pixels, and why different changes cost wildly different amounts.

Concept cluster: the pipeline stages, style recalculation becomes layout (reflow) becomes paint becomes composite; which CSS changes enter the pipeline at which stage; the 60fps / 16.7ms frame budget; why transform/opacity are compositor only and therefore cheap; layout thrashing (forced synchronous layout) from interleaving DOM reads and writes; / layer promotion and "layer explosion."

Teaching.

Level 1 established that touching the DOM costs something. This level explains why, mechanically. Between "the tree changed" and "pixels changed" sits a pipeline: style (compute which CSS rules apply to each node), layout/reflow (compute the size and position of every box, expensive, because boxes affect each other; one element's geometry change can force recomputing large swaths of the tree), paint (fill in the actual pixels, text, colors, shadows), composite (assemble painted layers into the final image, often on the GPU, sometimes on a separate compositor thread).

The critical mechanical fact: a change enters the pipeline at the earliest stage it affects, and everything after that stage must re run. Change a width becomes you start at layout becomes layout, paint, and composite all redo. Change a becomes you start at paint becomes paint and composite redo, layout is skipped. Change transform or opacity becomes you can often start (and end) at composite alone, no layout, no repaint, just the GPU sliding a pre painted bitmap. That's the entire secret behind "use transform, not top/left, to animate", it's not folklore, it's "transform is compositor only, so it skips two expensive stages."

Screens typically refresh 60 times a second, so a frame budget is roughly 16.7ms, and that budget must cover your JavaScript (Level 3) plus whichever pipeline stages your change triggered. Animate left: each frame forces layout (does this displacement move siblings/parents?), then paint, then composite, the whole pipeline, on the main thread, every frame. On a complex page, layout alone can eat the budget, frames get dropped, and you see stutter (jank). Animate instead: the layout system still thinks the element is where it started; the browser promotes the element to its own compositor layer (painted once) and just repositions that layer each frame, trivially within budget, and it survives even a briefly busy main thread, because compositing can run off the main thread entirely.

A particularly nasty self inflicted pattern is layout thrashing: writing a style change, then immediately reading a layout dependent value (offsetHeight, getBoundingClientRect) in a loop. The read forces the browser to compute layout synchronously right now because it can't return a stale answer, so write read write read in a loop forces a fresh synchronous layout on every iteration. The fix is to batch: do all reads first, then all writes.

Pitfalls: animating layout triggering properties (top/left/width/height/margin) instead of transform/opacity; interleaving DOM writes and layout reads in loops; assuming visual simplicity implies cheapness (a tiny dot animated via left still forces full layout); slapping on everything (layer explosion, memory cost, sometimes net negative); guessing instead of profiling in the Performance panel.

Prove it: Take an animation done via top/left and rewrite it using. Describe which pipeline stages each version triggers per frame and why one holds 60fps while the other drops frames.

Level 3, The Client Event Loop.

Capability: Predict exact execution ordering of sync code, microtasks, and tasks; explain why long sync work freezes the page; explain why async isn't parallel.

Concept cluster: the single main thread running JS + layout + paint + event handling; run to completion; the event loop cycle (task becomes drain microtasks becomes maybe render becomes repeat); tasks/macrotasks (timers, DOM events) vs. microtasks (promise reactions, await continuations, queueMicrotask); why is slower than a resolved promise; await as microtask scheduling in disguise; concurrency vs. parallelism; Web Workers for true parallelism; chunking/yielding to keep the UI responsive.

Teaching.

The single most consequential fact about the browser as a runtime: there is one main thread, and it does almost everything, your JavaScript, layout, paint (Level 2), and event dispatch, all one thing at a time. This explains an enormous amount of otherwise mysterious behavior. Why does the page freeze during a big for loop? Because that loop occupies the only thread that could handle a click, a scroll, or the next paint, and it's busy. Why doesn't run fn immediately? Because the thread must finish current work first; fn waits its turn.

The mechanism governing "whose turn is it" is the event loop: (1) take the next task (a timer callback, a DOM event, a script) and run it to completion, nothing interrupts it, not even to paint a frame; (2) drain the microtask queue completely, every promise reaction, every await continuation, including new ones enqueued while draining; (3) optionally render; (4) repeat. The ordering rule that falls out: after current synchronous code finishes, ALL queued microtasks run before ANY task (like a timer) and before the next paint. Microtasks always jump ahead of timers queued in the same turn, which is why fires before a scheduled at the same moment, a classic "gotcha" that stops being surprising once you see the two queue model.

await is microtask scheduling in disguise: an async function runs synchronously up to its first await; there it suspends and returns control to the caller (releasing the thread), and the continuation after the await is scheduled as a microtask for when the awaited promise settles. This is why two async functions can interleave, and why code after an await always runs after the calling code finishes, even if the promise was already resolved.

The deepest point: fetch, timers, promises, and await give you concurrency (multiple things in flight, interleaving), never parallelism (literally simultaneous execution). The network request happens off thread, but your JS that processes the response, the, always runs on the one main thread, one piece at a time. For true parallelism (CPU bound work running alongside your main thread) you need Web Workers, separate threads.

Every "don't freeze the UI" technique reduces to "give the thread back regularly": chunk a long loop into batches that yield between them (setTimeout, requestIdleCallback, an await yield), or offload CPU bound work entirely to a Web Worker.

Pitfalls: thinking async means parallel (leads to "why does my CPU loop still freeze the UI" confusion, fix: async is concurrency on one thread, only workers give parallelism); long synchronous work on the main thread (chunk and yield, or offload); expecting to run immediately (it's a task behind all microtasks, and clamped to a few ms minimum); a microtask that endlessly enqueues more microtasks (starves tasks and rendering forever, never recurse unboundedly in microtasks); heavy per frame work in requestAnimationFrame/scroll handlers without a budget (throttle/debounce, keep it minimal).

Prove it: Predict the exact output order of a snippet mixing console.log, and an await. Run it, reconcile surprises, write the rule you derived for task vs microtask ordering. Then find one place a long synchronous loop would jank the UI, and how you'd break it up.

Level 4, State as the Single Source of Truth.

Capability: Design around one authoritative copy of every fact, deriving everything else; spot duplicated state as a drift bug waiting to happen.

Concept cluster: source state vs. derived state; state drift (the bug class from duplicated facts); minimal state (the smallest set of independent facts that everything else derives from), the screen as a pure function of state; memoization as the principled exception (caching a derived value, recomputed on input change, not a second source of truth).

Teaching.

Level 1 exposed the tension: your data and your DOM are two things, unsynced by default. This level is the discipline that tames it, and it's the single most important habit in modern UI work: designate one authoritative copy of each fact, the source of truth, and make everything else on screen a derivation of it. The number shown isn't a separately tracked fact; it's derived from count. The "3 selected" label isn't tracked; it's computed from which items are selected.

Why this matters so much: the alternative, the same fact stored in two places, produces state drift, the single most common and maddening class of UI bug. The cart badge says 2, the list shows 3; you logged out but the avatar still shows; a checkbox is checked but its row isn't highlighted. Every one of these is two copies of one truth that fell out of sync somewhere a code path forgot to update the second copy. Single source of truth makes drift structurally impossible: if there's only one copy, there's nothing to drift from.

The operative distinction: source state is an independent input you can't compute from anything else you have ("the list of todos," "which filter is picked"). Derived state is anything computable from source state ("the filtered todos," "whether select all should show checked"). The rule: store source state; compute derived state on demand; never store what you can derive. Each stored derivable value is a copy you must remember to keep in lockstep, and the one code path you forget is your next bug. The canonical trap: storing a "select all" checkbox as its own boolean, updated when you click the header checkbox. Click select all (true), then deselect one row, you update the selections but forget to recompute the boolean, and now the header shows checked while a row is unchecked. Derive it from the selection set instead (compare against the visible list: all selected becomes checked, none becomes unchecked, some becomes the indeterminate state a lone boolean can't even represent) and the contradiction becomes impossible.

Finding minimal state is a search: for each candidate value, ask "can I compute this from other state I already have?" If yes, it's derived, don't store it. Less stored state means fewer things to keep in sync and a smaller surface for bugs. The ideal the whole stack pushes toward is: the screen is a pure function of source state, same state in, same UI out. You never "update the UI" directly; you update state, and the UI re derives. This is exactly why declarative frameworks exist (Level 5): to automate re deriving the DOM from state efficiently, a job you could also do by hand, painfully.

One principled exception: performance. If deriving something is expensive and frequent, you may cache it, but a cache is explicitly "a copy that must be invalidated when its inputs change," understood as an optimization with a real cost (the invalidation problem). Memoization (recompute only when inputs change) gives you the speed of storing without the drift risk, because the cache is still derived and kept fresh automatically. The bug isn't caching, it's storing a derived value as if it were itself a source of truth, updated independently.

Pitfalls: storing counts/filtered lists/labels/flags as independent state instead of deriving them; two pieces of state encoding one fact (isOpen+label, items+count, selectedIds+allSelected); copying a prop into local state and updating them independently (derive from the prop, or lift state so there's one owner, Level 7); caching without invalidation (real memoization recomputes on input change; a manually maintained copy doesn't); over minimizing into unreadable derivation chains (name intermediate derivations clearly).

Prove it: Take a filtered, sorted list with a "select all" checkbox. Identify the minimal source state and list everything that should be derived. Point out one piece of state that, if duplicated, would be a classic drift bug.

Level 5, Declarative UI and Reconciliation.

Capability: Explain what a declarative runtime actually does, why keys/identity matter, and construct a concrete index as key bug.

Concept cluster: imperative vs. declarative UI; reconciliation (diffing the desired output against current DOM, applying minimal changes); virtual DOM as one reconciliation strategy among several (compiled reactivity, fine grained signals); key/identity for matching list items across renders; why index as key breaks (position ≠ item identity); immutable updates as the mechanism that lets reference based change detection see a change; re render vs. re paint as distinct, separately costed things.

Teaching.

Level 4 set the goal, describe the whole UI as a function of state, never touch the DOM by hand. But that goal seems to demand the wasteful option from Level 1: if you re run f and get a whole new description, don't you have to rebuild the whole DOM? The resolution, the central trick of every modern framework, is reconciliation. You write the convenient thing (describe the entire UI for the current state); the runtime does the efficient thing (compute the minimal set of real DOM mutations that turn the current tree into the described one). You get the rebuild's convenience with the surgical version's efficiency.

Imperative code issues commands: find this node, change its text, toggle that class, you specify the sequence of mutations, and you must correctly handle every transition between every pair of states (the count of transitions explodes, and missing one drifts the UI). Declarative code describes the destination: "for this state, the screen is this", the runtime is responsible for getting the DOM there. One function of state instead of N² transition handlers.

When state changes, the runtime re runs your description, producing a new desired tree, then reconciles: for each node, is this the same element (update its changed attributes), a new one (create+insert), or gone (remove)? Different frameworks compute the delta differently, React diffs a virtual DOM at render time; Svelte compiles your description into targeted update code ahead of time; Solid/signals track exactly which DOM bits depend on which state, but the contract is identical everywhere: declare, and the runtime finds and applies the minimal change.

The crux of reconciliation is matching: which old node corresponds to which new description? For fixed structure this is easy (match by position). For lists that reorder, insert, or remove, position is ambiguous, becomes could mean "A's content changed to B, C removed" or "A removed, B and C kept," and these produce wildly different DOM work and treat node state differently. Keys solve this: a stable identifier per item tells the runtime "this node corresponds to this data item, wherever it moves." With keys, the runtime sees B and C are the same items, shifted, and moves their existing nodes, preserving focus, input values, scroll, animation state, everything Level 1 called node state.

Index as key is a bug factory precisely because it describes position, not identity. Reorder the list or remove an item at the front, and the indices stay the same but now point at different data. The runtime, trusting the key, reuses the node at position 0 and just rewrites its content, so any node state attached to that position (a checked checkbox, focused input) stays put while the data slides through it. Concretely: check the box on "Walk dog" (position 1). Delete "Buy milk" (position 0). By index, position 0's node (unchecked) gets rewritten to "Walk dog"; position 1's node (checked!) gets rewritten to "Pay rent." The check mark just jumped to the wrong item. The fix is, a stable, data intrinsic key that follows the item, not the slot.

"Derive, don't mutate" from Level 4 turns out to be a reconciliation requirement, not just hygiene: many runtimes detect "did this change?" by comparing object/array references. Mutating in place (array.push, ) keeps the same reference, so the runtime may conclude nothing changed and skip re rendering, the screen goes stale. Immutable updates (produce a new array/object) give a new reference, which is the signal the runtime needs to notice the change.

Finally: a re render is not a re paint. "Re render" means re running your description function and reconciling, if the new description matches the old, reconciliation produces zero DOM mutations. Cheap ish function call + diff ≠ "the browser repainted" (Level 2). Performance work (Level 8) depends on telling these apart: a wasteful re render (running the function too often) and an actual DOM/layout cost are different problems with different fixes.

Pitfalls: index as key on dynamic lists (wrong row focus/checkbox/input bugs); mutating state in place (reference based detection skips the update, UI goes stale); reaching directly into the DOM while also driving it declaratively (fights the reconciler, reserve raw DOM access/refs for things outside the framework's model, like focus or measurement); assuming every re render is expensive DOM work (profile before optimizing); unstable keys (an array position, an edited value, all break matching the same way index does, keys must be stable across renders for the same logical item).

Prove it: For a list that reorders, explain why stable identity lets the runtime move nodes instead of destroying/recreating them, and construct a concrete case where using the array index as key produces a visible bug (a focused input or checkbox attaching to the wrong row).

Level 6, Data Flow and Server State.

Capability: Enumerate the full state space of an async data screen and correctly separate server cache from client state.

Concept cluster: server state/server cache vs. client state; the full async state space (idle, loading, success with data, success but empty, error, refetching, stale while revalidate, mutating/optimistic); caching problems (invalidation, consistency across views, coordinating mutations); optimistic updates and rollback; the frontend as small distributed system framing.

Teaching.

So far state has been local and synchronous, you set it, it's there. But most real apps are windows onto data that lives somewhere else, and that changes the problem in three ways local state never faces: it's asynchronous (you request it, it arrives later or fails); it can be stale (your copy can silently diverge from the server's evolving truth); and it's shared and authoritative elsewhere (you don't own it, you borrow a cache of it).

The epidemic mistake is treating server data like a local toggle: fetch once, dump it in a variable, move on. That ignores all three realities and produces apps with no loading states (blank then pop in), no error handling (eternal spinners), stale data that never refreshes, and code that conflates "is this dropdown open" (genuinely local) with "the user's profile from the server" (a remote cache). The mature model: client state is owned by the client, ephemeral, synchronous, disappears on refresh, you own it. Server state/server cache is owned by the server, merely cached locally, asynchronous to obtain, staleable, shared with other clients, you borrow it. These need different machinery, and trying to manage server state with plain client state tools (fetch into a variable) means badly reimplementing a cache by hand, which is exactly why dedicated server cache libraries (React Query/TanStack Query, SWR, RTK Query, Apollo) exist and dominate: they are the caching machinery.

The single biggest practical upgrade is to stop thinking "loading or loaded" and enumerate the full state space of any fetch: idle (not yet requested); loading (first load, nothing to show, skeleton, not a bare spinner); success with data (happy path); success but empty (the request worked and legitimately returned nothing, an empty state, not an error, not loading, the most forgotten case); error (with, ideally, a retry); refetching (you already have data and are getting fresh data, keep showing the old data, don't blank the screen back to a spinner); stale while revalidate (show cached data instantly, revalidate quietly in the background, swap in fresh data when it arrives); and mutating/optimistic (the user is changing data; you may show the change immediately, ahead of confirmation). Designing the UI for each of these, not just the happy path, is most of what separates a polished data driven UI from a frustrating one.

Caching brings caching's hard problems: invalidation (when is a cached copy out of date, and what triggers a refetch, after a mutation? a TTL? window refocus? reconnect?); consistency across views (the same server entity shown in two places must read one shared, keyed cache entry, not two independent copies that can drift, Level 4's drift, at the cache level); coordinating mutations (after a write, either refetch, simple, a round trip slower, or update the cache locally, faster, more complex). Good server cache libraries handle these with cache keys, automatic invalidation, request deduplication, and shared cache entries.

Optimistic updates trade certainty for perceived speed: instead of waiting for server confirmation (pessimistic, correct but laggy feeling), you update the UI immediately as if the mutation succeeded, and reconcile when the server responds. The cost is you must handle the server rejecting the change and roll back, so the judgment call is which actions are safe to be optimistic about (low stakes, rarely failing, easily reversible) versus which must wait (a payment).

Zoom out: a frontend talking to a server is two computers, separated by an unreliable network, each holding state that must stay consistent, a distributed systems problem in miniature. Framing it this way, rather than "just fetch the data", is what makes the loading/error/stale/optimistic complexity feel necessary rather than incidental.

Pitfalls: handling only "loading" and "loaded" (skips empty/error/refetching, design the full state space); treating server data as local state (fetch into useState/hand managed store reimplements a cache badly); blanking the screen on every refetch (keep existing data visible, indicate updating subtly instead); duplicating the same server entity across components (one keyed, shared cache entry read everywhere); optimistic updates with no rollback path (pair every one with a rollback, and reserve optimism for safe/reversible actions); never invalidating (fetch once cache forever shows stale data indefinitely, a deliberate freshness policy is required).

Prove it: For one screen that loads remote data, enumerate every state it can be in beyond "has data." Sketch what the UI shows in each. Identify which of its state is genuinely server cache vs. client, and why mixing them would hurt.

Level 7, Component Design and Composition.

Capability: Redraw a bloated component's boundaries into clean, cohesive pieces with a real prop contract.

Concept cluster: components as the frontend's modules (coupling/cohesion applied directly); container/presentational (smart/dumb) split; props as interface/contract; composition over configuration; control flag props as control coupling; lifting state to the lowest common owner; the prop drilling / context / global store coupling spectrum.

Teaching.

Components are the frontend's modules, a component has an inside (state, markup, logic) and an outside (its props, its interface), so the same forces that make any module good or bad (coupling and cohesion) make components good or bad. "This component is terrifying to change" is almost always "this module has high coupling and low cohesion," wearing a UI costume.

The durable container/presentational split separates components that think (own state, fetch, orchestrate, Level 6's server state often lives here) from components that show (take everything via props and render, no business state, no fetching, no idea where the data came from). Presentational components are trivially reusable and testable (props in, markup out); containers concentrate the volatile, hard to test parts. This isn't dogma, modern patterns let one component do both, but the instinct to separate "what data and logic" from "how it looks" keeps components cohesive.

Props are a component's contract, deserving the same design care as any interface: designed from the caller's perspective, common case easy, misuse hard, small surface. Warning signs the contract is degrading: too many props (especially many booleans, a cohesion smell, the component is probably doing several jobs); control flag props, booleans/enums that switch internal behavior or rendering mode, this is control coupling in UI form: the caller must know the component's internal modes, and the component becomes a tangle of conditionals serving every variant; props that are never used together (a sign two components are crammed into one).

Composition over configuration is the frontend's version of composition over inheritance: instead of one component with flags to cover every variation, build small pieces and compose them via children/slots. A configuration heavy dialog (title, showCancel, cancelText, showConfirm, confirmColor, icon.) grows a new prop for every new need forever. A composed dialog exposes structural slots (Dialog.Title, Dialog.Body, Dialog.Footer) and callers compose arbitrary content into them, new needs require new children, not new props, and each piece stays cohesive.

Lifting state to the right owner: when two components need the same state, it must live in their lowest common ancestor. Too low, and siblings can't share it. Too high (or global) needlessly, and you've created coupling, a distant component is now entangled with this state, and everything in between may have to pass it through (prop drilling). This is a spectrum: prop drilling keeps data flow explicit but couples uninterested intermediaries to data they don't use; context/DI lets deep consumers skip the threading but can hide data flow and cause broad re renders if overused; a global store is loosest, powerful and dangerous, the frontend's version of shared mutable global coupling. The skill is matching the mechanism to how truly shared the state is, not defaulting to whatever's most convenient.

Worked example: a 400 line that fetches the user, fetches posts, holds edit state, a draft, an active tab, and renders everything, one prop (userId), internally a knot, untestable without mocking the whole data layer. Redrawn: a container owns the server cache reads and genuinely shared client state and orchestrates; a pure arranges slots it knows nothing about, are pure presentational leaves, each with a minimal, testable contract. The original had a control flag switching the whole component's rendering, pure control coupling. Composition removes it entirely: there's no mode flag anywhere; the container simply composes a different child into the same slot (the header normally, the edit form when editing). The conditional moved from hidden inside a god component to an explicit, visible composition choice, and every piece stays independently testable.

Pitfalls: god components doing everything (low cohesion, untestable, split think from show); prop explosion / boolean flags (control coupling, split the component and/or replace flags with composition); configuration instead of composition (new prop per variation, endless internal conditionals, expose slots instead); reflexive global state (thrown in to avoid prop passing tedium, creates broad coupling and surprise re renders; place state at the lowest common owner); prop drilling everything (couples uninterested intermediaries, lift or use context deliberately); presentational components that reach into the API/global store (loses reusability and testability, keep leaves pure).

Prove it: Take a bloated component (many responsibilities, many props, fetching+state+rendering tangled). Redraw its boundaries: who owns state, who's a pure presentational child, what each one's prop contract becomes. Note one prop that was really a control flag and how composition removes it.

Level 8, Perceived vs Actual Performance.

Capability: Separate what's measurably slow from what feels slow, and pick the right fix, and metric, for each.

Concept cluster: actual performance (bytes, parse/execute time, render/reconciliation cost, layout thrashing, main thread blocking) vs. perceived performance (feedback, continuity, progressive reveal, optimistic response); the felt metrics, LCP, INP, CLS, and Core Web Vitals; the RAIL model (Response/Animation/Idle/Load); skeleton screens and progressive rendering/streaming; optimistic UI as a perceived perf lever; lab data vs. field data.

Teaching.

Frontend performance has two faces that share tools but are otherwise distinct disciplines. Actual performance is measurable work: bytes shipped, JS parsed and executed, render/reconciliation cost, layout thrashing (Level 2), main thread blocking (Level 3). Perceived performance is how fast it feels: time to something visible, responsiveness to input, absence of jank, skeletons instead of spinners, optimistic updates that respond instantly. Users don't experience milliseconds; they experience transitions, a blank screen that resolves at 800ms feels worse than a skeleton populating at 1200ms, even though the second page took longer. Conflating the two disciplines wastes effort (shaving 200ms nobody notices) or ships band aids that hide real problems (a spinner slapped over a 2 second main thread block).

The metrics that capture perception: First Contentful Paint (FCP), the blank screen period ended; Largest Contentful Paint (LCP), the main content rendered, the moment perception shifts from "loading" to "here"; Interaction to Next Paint (INP), from tap/click to the screen visibly responding, the felt responsiveness of a whole session (INP replaced the older First Input Delay because FID only measured the first interaction, a page fast on click 1 and sluggish after data loads scores well on FID but poorly on INP, which better captures sustained responsiveness); Cumulative Layout Shift (CLS), unexpected layout movement. All three are perception metrics: they don't care what your server did, only when a human sees something meaningful. The render pipeline (Level 2) is what produces these moments; main thread blocking (Level 3) directly delays them all, a 500ms JS task during load delays LCP by 500ms, a 300ms handler delays INP by 300ms.

RAIL reframes performance around perceptible windows, not raw computer speed: Response (input should get visible feedback within 100ms), Animation (each frame within 16ms for fluidity), Idle (use spare time for deferred work in small chunks), Load (deliver usable content within a few seconds, prioritizing the critical path). It prevents both over optimizing a rarely visited path and ignoring a genuinely bad INP because LCP looks fine.

The highest leverage perceived performance lever at load time is controlling what the user sees while content arrives. Skeleton screens replace blank white with a structural placeholder shaped like the coming content, they convey progress and structure rather than an indefinite spinner's "just wait," and feel faster even at identical total load time. Progressive rendering delivers content in priority order (above fold first); streaming on the server sends the shell before slow queries finish, so the browser paints and parses early. None of this reduces actual bytes or work, it redistributes when the user sees results, and that redistribution is often worth more than shaving total load time.

Optimistic UI (introduced properly at Level 6) is the most powerful perceived performance lever for interactions: apply the action to local state immediately as if confirmed, sync with the server in the background, roll back on failure. The user feels instant response even though the network round trip still happened, perception moved ahead of truth, deliberately, with a fallback. Smaller tricks exploit the same psychology: instant visual feedback on input (a button that depresses on mousedown before any real work starts); prioritizing the viewport (defer anything the user can't currently see); transition continuity (a 150ms ease feels smoother than an instant snap, even though it's technically slower); progress over completion (a moving progress bar, even estimated, beats an indefinite spinner).

But perceived tricks have real limits: large JS bundles block the main thread parsing/compiling before any user code runs, no skeleton hides that; the fix is code splitting and tree shaking. Long tasks (any sync JS over 50ms) directly delay INP; fix by chunking/yielding or offloading to a Web Worker (Level 3). Layout thrashing (Level 2) tanks frame rate regardless of any UI polish. When the root problem is too much actual work, reach for actual fixes; when the root problem is feedback timing, reach for perceived performance design. Applying a skeleton to a page that blocks the main thread for 2 seconds treats the symptom.

Measure with both lab data (Lighthouse, DevTools Performance panel, synthetic, controlled, great for diagnosing why) and field data (Core Web Vitals via real user monitoring, the ground truth for whether a problem exists for real users on real networks/devices). Field data sets priority; lab tools diagnose cause and verify the fix. A worked scenario: a feed page has poor LCP (900ms), layout jumps from image loading, and a laggy Like button ( 300ms to respond). Actual fixes: split the 1.1MB bundle (improves LCP/FCP directly); stop re rendering the entire list on a single like (a targeted reconciliation level mutation drops the long task from 280ms to 15ms, INP 300ms becomes 20ms); add explicit image width/height (CLS 0.18 becomes 0.01). Perceived fixes: a skeleton for the initial blank period (FCP improves, "feels slow to load" complaints drop, even though total bytes/LCP time is unchanged); optimistic like toggling (the interaction feels instant even with a 200ms round trip still happening underneath). The key insight worth internalizing: the Like button had both problems simultaneously, and fixing only one would have left the other, optimistic UI alone hides but doesn't remove a 280ms main thread block; fixing the long task alone leaves the interaction technically fast but still feeling laggy without instant visual feedback.

Pitfalls: skeletons over structural problems (they hide the first 100ms of a 1.5s block, not the block itself, profile for long tasks/render blocking resources before reaching for skeleton design); optimizing the lab while ignoring the field (a fast laptop's Lighthouse score isn't your low end Android, throttled network user); optimistic UI without rollback (leaves users in a false state when the server rejects); animating layout triggering properties for "continuity" (creates real jank, animate only transform/opacity); deferring too aggressively (lazy loading content one viewport height away causes visible pop in on fast scroll, use Intersection Observer with generous margins).

Prove it: For a slow interaction, separate the actual performance levers (bundle size, render cost, blocking work, layout thrashing) from the perceived performance levers (optimistic update, skeleton, prioritizing the visible, deferring offscreen work). Propose one fix from each column and predict its effect on a named metric (INP, LCP, or CLS).

Level 9, Accessibility and the Platform Contract.

Capability: Audit a custom control against the platform's built in semantics and rebuild it correctly.

Concept cluster: the accessibility tree (role, name, state, properties) as parallel to the DOM; semantic HTML as the contract's foundation ("native element first"); the keyboard as a first class input, not a fallback; focus management on UI state changes; ARIA as a last resort and a promise you must keep; accessible name computation; how framework abstractions silently break the contract; automated tooling's real coverage limits.

Teaching.

The browser is not a blank canvas. Every native element ships with built in behavior: a is focusable by default, fires on Enter/Space, announces itself as a button to assistive technology, and works with no mouse present. A associated with an gives it an accessible name and widens the click target, for free. You didn't write any of that; it's a contract between the markup, the browser, and assistive technology. Accessibility is mostly the discipline of not breaking that contract, reach for a where a belongs, and you forfeit focus management, keyboard events, and semantic role in one stroke, buying them back manually, expensively, and usually incompletely.

The browser builds two parallel trees from your HTML: the DOM (Level 1) and the accessibility tree, a filtered, semantic view that screen readers, switch controls, and voice control software read from. It strips presentational structure and surfaces: role (what the element is, button, link, checkbox, dialog, from the tag itself or an explicit role attribute); name (what it's called, computed from content, a, or ); state (checked, expanded, disabled, selected, must stay in sync with visual state, or sighted and AT users see different things); properties (relationships like, ). WCAG operates on this tree, when it requires an "accessible name," it means "present correctly in this tree."

Semantic HTML gives you the accessibility tree correctly for free: implies plus focusability plus Enter/Space activation; implies a navigation landmark; implies checkbox role and native checked state. Div soup, / for everything, produces a flat, role less accessibility tree: to a screen reader it's a blank page punctuated by raw text fragments. The hierarchy of preference is native element first; custom ARIA constructs are the last resort.

The keyboard is a first class input, not a mouse fallback, it's primary for users with motor disabilities, for power users, and for voice control software that moves focus to trigger actions. Native interactive elements are keyboard operable by default (Tab cycles focus, Enter activates links/submits forms, Space activates buttons/checkboxes, arrow keys move within groups). Replace them with custom s, and you must buy back this behavior yourself, keydown listeners matching the correct widget's expected pattern.

Focus management is what you do when the interactive surface changes: a modal opens, a route navigates, a panel expands. Without it, a "Delete" button opens a dialog visually while focus stays on the now covered button underneath, Tab takes a keyboard user to whatever's behind the modal, and for screen reader users the dialog can be entirely unreachable. With it: move focus into the dialog when it opens, trap Tab/Shift+Tab within it while open, return focus to the trigger on close. The recurring question at every state change: "where is a keyboard user's focus right now, and is that still the right place?"

ARIA annotates the accessibility tree explicitly when native HTML has no vocabulary for something (comboboxes, tree views, data grids). The first rule: don't use ARIA if a native element already provides the semantics, beats unconditionally, because every attribute is a promise you must keep manually: declare, you must implement checkbox keyboard behavior yourself; write, you must flip it to when it expands. Native elements fulfill their own promises automatically; ARIA ones don't, and stale ARIA is worse than none, it's an active lie in the accessibility tree.

Every interactive element and image needs an accessible name, computed in priority order: becomes becomes an associated becomes the element's own text content becomes title (unreliable) becomes alt. An icon button with none of these announces as "button", indistinguishable from every other nameless button on the page.

How abstractions break the contract, often invisibly: a UI library's rendering gets role and focusability right but misses form association and OS level shortcuts; a synthetic onClick on a fires from mouse but not keyboard activation; / remove content from the accessibility tree, but / do not, a "hidden" tooltip made invisible via opacity is still announced; virtualized lists that remove off screen DOM nodes can strand a screen reader's navigation cursor; React portals rendering modals outside the main tree don't automatically trap focus. Every abstraction layer is a place the contract can be silently dropped, checking what a library component actually renders and exposes to the accessibility tree, not just how it looks, is the ongoing discipline.

Worked rebuild: a div soup toggle  violates every part of the contract, not in the tab order, onclick doesn't fire on Enter/Space, no role, no state announcement, no accessible name. Rebuilt as: focusability, Space to toggle, role+state (the browser keeps in sync with automatically), and accessible name all come for free, CSS can still fully restyle the checkbox  with the semantic contract intact underneath. here is ARIA genuinely warranted: layered onto a native checkbox to add semantic nuance ("this is a toggle"), while the underlying checkbox still supplies the actual keyboard behavior and state machinery.

Pitfalls: div soup interactive elements (use the right native element first, ARIA only when nothing fits); stale ARIA state (treat state as data you keep in sync exactly like visual state, it's part of the rendered output, not a comment); unmanaged focus on state changes (route focus explicitly at every significant transition); accessible name gaps (icon buttons, image links with no name, audit the accessibility tree, not just the visual design); confusing opacity/transform hiding with (the former stays in the accessibility tree and gets announced); trusting a component library's defaults blindly (inspect what it actually renders, ownership of the contract stays with you); treating an automated axe/Lighthouse scan as sufficient (it catches roughly 30, 40% of real issues, keyboard only navigation and a screen reader pass find the rest).

Prove it: Take a custom control built from s (a fake dropdown or toggle). List every part of the platform contract it broke (focusability, keyboard operation, role/state announcement, label association). Rebuild it on the right native elements/ARIA so it works by keyboard and screen reader, and note what you got for free by honoring the platform.

Level 10, Scaling a UI Codebase.

Capability: Compose rendering strategy, state architecture, component boundaries, and team ownership into one coherent, defensible frontend architecture.

Concept cluster: rendering strategy as an architecture tradeoff (client/server/static/streaming); the four state quadrants (local, shared client, server cache, URL); component/module boundaries as team contracts; feature based directory structure and ownership seams; the design system as a performance+accessibility+consistency multiplier; premature over abstraction vs. prop drilling as opposite failure modes; performance budgets as an enforced team contract; accessibility as a system level default rather than a per feature checklist; Conway's Law and (sparingly) micro frontends.

Teaching.

A frontend that works for one engineer over two weeks and one that works for ten engineers over two years are not the same problem, even though the underlying rules (DOM, event loop, reconciliation) are identical. What changes is architecture, decisions about where things live, who owns what, how pieces connect, and it starts to matter enormously as more people touch more of the codebase. The enemy at scale is accidental coupling: state living somewhere that forces unrelated components to re render; data fetching scattered so the same request fires six times; a component so tangled with its siblings you can't change one without breaking the other; a visual vocabulary so inconsistent that every new screen needs a hundred bespoke decisions. Every one of these already has a name from an earlier level, this level's whole point is that scaling is not new ideas, it's the compounding cost of not applying the earlier ideas consistently.

Component and module boundaries become team contracts. A component's surface (props, emitted events, public API) is the interface two teams agree across; well drawn boundaries let one team change internals without the other noticing. Add ownership as an explicit dimension: every component/module/feature slice needs a clear owner, or it becomes everyone's problem and no one's responsibility. Feature based directory structure (grouping by domain, owns its own components, hooks, state, queries, rather than by type, scattered at the root) makes ownership implicit in the file tree; the seams between feature directories become the seams between teams.

The four quadrant state model extends Levels 4 and 6 to scale: (1) local component state, a draft, a tooltip's open/closed, lives at its component, never leaks; putting it in a global store is the most common scale time mistake (artificial coupling, distant re renders, global namespace pollution from transient UI noise); (2) shared client state, genuinely cross cutting (current user identity, active theme), warrants context/a store, but only after the sharing need is real, never anticipated; (3) server cache, remote data held locally (Level 6), managed by a query library pattern, never mixed into a general purpose store, which collapses loading/error/stale/refetch semantics into a flat object that can't express them; (4) URL state, route, filters, pagination, must survive a refresh and be linkable, so it belongs in the URL, not a store (a store copy of it is a second source of truth that constantly drifts from the address bar). Architectural discipline is assigning every piece of state to exactly one quadrant and not drifting across them.

Data flow discipline at scale fights the same gravitational pull Level 7 named: when prop drilling through four levels gets annoying, the reflex is a global store, which compounds into a dumping ground where distant components depend on state they shouldn't know about and the data flow graph becomes invisible (no tool tells you reads global cart state because someone avoided a prop). The counter discipline: colocate data fetching close to where it's used, make dependencies visible through props/typed context, keep the global store small and intentional. A useful audit: if you deleted the global store tomorrow, which components would break that shouldn't have needed it? Those are the coupling violations to fix.

The design system is architectural leverage, not just a style guide. It's a multiplier on three fronts: accessibility by default (Level 9's contract baked into the system's once, so every consuming engineer gets it for free); performance by default (Level 8's discipline baked into tokens and shared patterns rather than left to each author); consistency as a constraint (narrows the decision space for new screens, high cohesion within each primitive, low coupling between the system and the features consuming it, since features get an interface, not an implementation). The critical decision is where the boundary sits: system components should be framework agnostic in spirit and product opinion free so they're reusable across features (and eventually products); feature components consuming the system are free to be domain opinionated.

Two failure modes sit at opposite ends of one spectrum: prop drilling (threading state through uninterested intermediaries, coupling them to data they don't use, fixed by lifting state, using context for genuinely shared values, or restructuring the tree) and premature over abstraction (building a generic, twelve prop configurable system before two concrete use cases exist, locks you into a shape optimized for variations that didn't turn out to be real). The rule, frontend YAGNI: duplicate once, extract on the third case, once the right boundary is actually visible, this applies to the design system itself as much as any feature code.

Performance budgets (Level 8, at team scale) turn "we should care about this" into an enforced build time gate: agreed limits on bundle size, LCP, INP, total blocking time, checked in CI, so individually locally optimal decisions can't accumulate into globally catastrophic bloat with nothing stopping them. Because budgets constrain product decisions (a feature needing a large library has a real cost), they must be agreed, not unilaterally imposed, making that tradeoff visible and negotiated is a leadership skill as much as a technical one.

Accessibility (Level 9) becomes a system property, not a per feature checklist, because left to individual engineers under deadline pressure the contract breaks constantly, not from malice but from pressure and invisibility. Three enforcement layers: the design system (accessible by construction primitives mean engineers can't accidentally break the contract using them correctly); automated linting (axe core in CI, eslint plugin jsx a11y, catches the common violations); manual keyboard + screen reader testing (catches what automation misses).

A worked capstone sketch, for a non trivial e commerce app: rendering strategy, product listing/detail statically generated (high SEO value, stable data, cheapest to serve); cart/checkout/account client rendered (session specific, need instant interactivity); the tension, real time inventory on a static product page needs a revalidation strategy (an ISR window plus a client side "low stock" badge fetched on hydration), a static rendering choice creating an explicit freshness tradeoff that had to be resolved, not ignored. State model, local: form drafts, tooltip state, a quantity spinner; shared client: user identity, cart badge count (a UI projection); server cache: catalog data, order history, the authoritative cart, via a query library with explicit stale times and invalidation triggers; URL: search filters, pagination, active category. Design system boundary, a shared UI package owns accessible by construction, framework agnostic primitives; feature components consume them and compose domain logic on top; the system has zero imports from feature code. Ownership seams, three teams map to three feature directories, with inter team dependencies flowing only through documented interfaces (cart can use catalog's exported but cannot reach into catalog's internals). The conflict and its reconciliation, the cart's shared client state (the badge's count) and its server cache (the authoritative item list) are related but distinct; storing the full cart in context to avoid a redundant fetch for the badge would silently merge server cache into client state, the exact quadrant violation the state model warns against. The resolution: the nav badge subscribes directly to the server cache query (a lightweight subscription, not a new fetch), so the count is always server truth and no context is needed, one decision, made explicitly, that prevents a common and otherwise silent drift.

Pitfalls: everything in the global store (couples distant components, collapses the four quadrants into one, assign each piece of state correctly); server cache treated as application state (loses loading/error/stale/refetch semantics, use a server state library); type based directory structure at team scale (scatters feature code, makes ownership invisible, go feature based with explicit public APIs); a design system that's visual only (forces every engineer to re implement, and often break, accessibility/performance per screen); premature abstraction in the system itself (duplicate once, extract on the third real case); performance budgets that are aspirational rather than CI enforced (regressions accumulate silently); accessibility as a late audit (breakage found in every custom control at ship time, bake the contract into the system from the start, where the fix cost is near zero).

Prove it: For a non trivial app, write a one page frontend architecture sketch: the rendering strategy and why; the state model (local/shared/server cache/URL) and where each kind lives; the component/design system boundary; and the team ownership seams. Call out one place where two choices could conflict and how you reconciled them.

Glossary.

Level 1, the document:
DOM (Document Object Model), the browser's live tree of node objects representing the page; the real, mutable UI.
Node / element, one item in the tree (an element or text run); the unit you create, move, or remove.
Parsing, the browser converting HTML text into the DOM tree.
innerHTML vs. node API, replacing a subtree by re parsing an HTML string (destroys node state) vs. surgically creating/appending individual nodes (preserves it).
DocumentFragment, a lightweight off DOM container to assemble nodes and insert them in one operation.
Node state, invisible per node state (focus, scroll, listeners, in flight animation) lost when a node is destroyed.

Level 2, the render pipeline:
CSSOM, the parsed model of CSS rules combined with the DOM to compute styles.
Layout (reflow), computing every box's geometry; expensive, can cascade across the tree.
Paint, filling in pixels for laid out boxes.
Composite, assembling painted layers onto the screen, often GPU/off main thread; handles transform/opacity.
Compositor only property, transform/opacity: changeable without layout or paint.
Frame budget ( 16.7ms), the per frame time at 60fps; exceeding it drops frames (jank).
Layout thrashing (forced synchronous layout), interleaved DOM writes and layout reads forcing repeated synchronous layout.
/ layer promotion, hinting the browser to give an element its own compositor layer; memory costly if overused.

Level 3, the event loop:
Main thread, the single thread running JS, layout, paint, and event handling.
Event loop, run a task to completion becomes drain microtasks becomes maybe render becomes repeat.
Task (macrotask), a timer callback, event, or script; one per loop turn.
Microtask, a promise reaction or await continuation; the whole queue drains after each task, before rendering.
Run to completion, a task runs fully before anything else can happen.
Concurrency vs. parallelism, interleaving on one thread vs. literally simultaneous execution (only Web Workers give the latter).
Web Worker, a separate thread for CPU bound work, communicating via messages.
Chunking/yielding, splitting long work into short tasks that return control to the loop between batches.

Level 4, state:
Source of truth, the single authoritative copy of a fact.
Derived state, a value computable from source state; computed, never stored.
State drift, bugs from one fact stored in multiple places falling out of sync.
Minimal state, the smallest set of source facts from which everything visible can be derived., the screen as a pure function of source state.
Memoization, caching a derived value, recomputed when its inputs change; single source of truth safe performance.
Indeterminate state, a third checkbox state (some but not all) a lone boolean can't represent, a tell that a value should be derived.

Level 5, declarative UI:
Imperative UI, code issuing step by step DOM mutation commands.
Declarative UI, code describing the UI for the current state; the runtime computes the mutations.
Reconciliation, diffing desired UI against current DOM/tree and applying only the differences.
Virtual DOM, an in memory description of desired UI, diffed to find the delta (one reconciliation strategy among several).
Key/identity, a stable per item id letting the runtime match items across renders and move (not recreate) nodes.
Immutable update, producing a new value rather than mutating, so reference comparison detects the change.
Re render vs. re paint, re running the render/diff (cheap ish) vs. the browser actually repainting.

Level 6, data flow:
Server state/server cache, data owned by a server, fetched into the client; can be stale, needs caching/revalidation.
Client state, ephemeral, client owned UI state (a menu's open/closed, a draft value).
Loading/empty/error states, the non happy states of an async read; empty ≠ error ≠ loading.
Refetching / stale while revalidate, showing existing data while fetching fresh data, without blanking the screen.
Invalidation, marking cached data out of date to trigger a refetch.
Cache key, a stable identifier for a server resource so the same entity is shared, not duplicated, across views.
Optimistic update, reflecting a mutation immediately, with a rollback path if the server rejects it.
TTL (time to live), how long cached data stays fresh before it's stale.

Level 7, components:
Component, the frontend's module: a UI unit with an inside (state/markup/logic) and an outside (props).
Container vs. presentational, components that own state/orchestrate vs. those that purely render from props.
Props, a component's inputs/interface, its contract with parents.
Composition, building UI by nesting components and passing children/slots, instead of configuring one component with flags.
Control flag prop, a boolean/enum switching internal mode; UI form control coupling.
Lifting state, moving shared state to the lowest common ancestor of its consumers.
Prop drilling, passing data through intermediate components that don't use it, a coupling smell.

Level 8, performance:
Actual performance, measurable work: bytes, parse/execute time, render cost, blocking, layout thrashing.
Perceived performance, how fast it feels: responsiveness, progressive reveal, immediate feedback.
LCP / INP / CLS, Core Web Vitals: largest contentful paint, interaction to next paint, cumulative layout shift.
RAIL, a user centered performance model: Response ( 100ms), Animation ( 16ms/frame), Idle, Load.
Skeleton screen, a structural placeholder shown before content arrives; reduces perceived blank screen time.
Code splitting, breaking a JS bundle so only what's needed now loads; defers the rest.
Long task, any synchronous JS task exceeding 50ms on the main thread; blocks input handling.
Lab vs. field data, synthetic controlled measurement (diagnosis) vs. real user measurement (ground truth).
Hydration, attaching client JS/behavior to server rendered HTML so it becomes interactive.

Level 9, accessibility:
Accessibility tree, the browser's semantic representation of the page, consumed by assistive technology; parallel to but distinct from the DOM.
Role / accessible name / state, what an element is; what it's called (to AT); its dynamic condition (checked, expanded, disabled), must stay in sync with visuals.
ARIA, attributes supplementing native semantics where none exist; every attribute is a promise the author must keep updated.
Focus management / focus trap, explicitly routing keyboard focus on UI state changes; confining Tab within a bounded region like an open modal.
Keyboard operability, every interactive control usable without a mouse.
Live region, announces dynamic text changes to screen readers without moving focus.
Div soup, non semantic markup (/) used for interactive controls, producing a role less accessibility tree.

Level 10, architecture:
Rendering strategy, where/when HTML is produced: client side, server side, static, or streamed.
State quadrants, local component, shared client, server cache, URL, the four homes for state at scale.
Feature based structure, organizing files by product domain rather than construct type, making ownership explicit.
Design system, a governed library of reusable, accessible, performant components and tokens shared across teams.
Performance budget, agreed, CI enforced limits on bundle size/LCP/INP/TBT.
Ownership seam, the boundary between feature directories/teams; crossed only via intentional, documented interfaces.
Over abstraction, an extracted primitive built before real use cases are known; usually the wrong shape.
Conway's Law, systems tend to mirror the communication structure of the teams that build them.
Micro frontends, splitting a frontend into independently deployable pieces owned by different teams.


Part 5. Document And Dom.

The Document and the DOM.
The core mental move: the page you see is a live tree of nodes (the DOM) that the browser owns. Every UI update, yours or a framework's, is, underneath everything, a mutation of that tree. Learn to see the tree and the cost of touching it.

Tier: Beginner Lesson handle: With no framework, render a list from a JS array and add an item on click, first by setting innerHTML (rebuild the subtree), then by creating and appending a single node. Write two sentences on the difference in what the browser had to do.

Intuition.

When you load a web page, the browser receives a stream of HTML text, just characters. It can't draw text. So the first thing it does is parse that text into a structure it can work with: a tree of objects, one per tag, nested the way the tags were nested. That tree is the DOM (Document Object Model), and here's the crucial thing to internalize: from that moment on, the HTML text is irrelevant. The DOM tree is the page. What you see on screen is a rendering of that tree. When the page changes, a menu opens, a number updates, an item appears in a list, it is because the tree changed.

This sounds almost too basic to state, but it's the foundation that everything else rests on, and most confusion about frontend frameworks dissolves once it's solid. React, Vue, Svelte, Angular, every one of them is, at bottom, a machine for deciding how to mutate this tree on your behalf. They differ in how they decide, but the thing being decided is always the same: which nodes to create, change, move, or remove. If you can see the tree clearly, you can see what your framework is actually doing, and why it's fast or slow.

Once parsed, the HTML text stops mattering, only tree mutations affect what's on screen.

The second thing to internalize is that the DOM is expensive. It's a large, stateful structure the browser owns, wired into layout, styling, and rendering. Touching it, especially in ways that ask the browser to recompute geometry, costs real time. A huge fraction of frontend performance work, and the entire reason virtual DOMs and fine grained reactivity exist, is about minimizing how much you disturb this tree. You can't reason about that if you think of "updating the UI" as free.

What's Actually Happening.

The DOM is a live tree of nodes.

Every element, a text run, is a node, with a parent, children, and siblings. The browser exposes this tree to JavaScript through the DOM API: document.querySelector to find a node, document.createElement to make one, node.appendChild / node.remove to attach or detach, node.textContent / setAttribute to change one. When you call these, you're editing the live tree, and the browser reflects the edit on screen. There is no separate "render" step you call; the browser re renders the changed parts on its own schedule (Rung 2 and 3 explain that schedule).

"The page" and "your data" are two different things.

Here's the tension that defines frontend work. You have data in JavaScript, an array of to do items, a count variable, a logged in user object. And you have the DOM, the tree the user sees. These are two separate representations of (ideally) the same truth, and nothing keeps them in sync automatically. If you in JS, the number on screen does not change, the DOM text node still holds the old value. You have to also find that text node and update it. The entire job of a UI layer is bridging this gap: when the data changes, make the corresponding tree changes. Doing it by hand is tedious and error prone (you forget a spot, the screen drifts from the data, Rung 4's drift bug). Automating it correctly and efficiently is what frameworks sell.

Incrementing count in JS never touches the DOM by itself, the sync is a step you have to do yourself.

Touching the DOM has a cost, and not all touches cost the same.

Reading or writing a single property is cheap ish. But some operations cascade. Setting innerHTML on a container tells the browser: throw away this entire subtree, re parse this HTML string, and build a fresh subtree. Even if 99% of the result is identical to what was there, the browser did the full demolition and rebuild, destroying nodes (and their state, like focus, scroll position, and event listeners) and creating new ones. By contrast, creating one node and appending it leaves the existing tree, and all its state, untouched, and asks the browser to integrate just one new node. The visible result can look identical; the work the browser did is wildly different. This difference, scaled up, is the entire motivation for reconciliation (Rung 5).

Same visible result, wildly different work, one path rebuilds the whole subtree, the other touches only the delta.

Why this matters even though you'll rarely write raw DOM code.

You might reasonably ask: if frameworks handle all this, why learn it? Because the framework's behavior only makes sense in terms of the tree. Why do you need a key on a list (Rung 5)? Because the framework is trying to match your data to existing nodes and reuse them rather than rebuild. Why did your input lose focus when the list re rendered? Because something caused a node to be destroyed and recreated. Why is your page janky (Rung 2)? Because you're triggering expensive tree and layout work too often. Every one of these is invisible until you can see the DOM as the real, mutable, costly thing underneath the abstraction.

The Workflow (copy this).

To build the mental model (and to reason about any UI update):

Step 1: Locate the tree. For any piece of UI, ask: which DOM nodes represent this? Open devtools' Elements panel, that's the live DOM, and you can watch it change as you interact.

Step 2: Separate data from DOM. Identify the JavaScript data behind the UI and the DOM that displays it. They are two things. Note that changing one does not change the other.

Step 3: Name the sync. For a given data change, state exactly which nodes must change to match. This is the work a framework does for you; doing it explicitly builds the intuition.

Step 4: Choose the cheapest mutation. Prefer surgical changes (update one node, append one node) over wholesale rebuilds. Ask what the browser must throw away with each approach, including invisible state like focus and listeners.

Step 5: Watch the cost. When a UI feels slow, watch the Elements panel (it highlights changing nodes) to see whether you're disturbing far more of the tree than the change conceptually requires.

Produce the Artifact.

The artifact is a two implementation comparison. Worked example: a list that grows on click.

The two sentences (the actual deliverable):
Version A  makes the browser destroy every existing and parse and build a brand new set on each add, so any state attached to those nodes (a focused input, a CSS animation in progress, an attached listener) is lost, and the work scales with the whole list, not the change. Version B creates and appends exactly one node, leaving the existing s and their state untouched, so the work scales with what actually changed, which is the entire principle that reconciliation (Rung 5) automates.

Why this is the foundational artifact: the difference you just felt, "rebuild everything" vs "touch only the delta", is the single idea that the rest of the frontend stack is organized around. Everything from virtual DOM diffing to fine grained signals is a strategy for getting Version B's efficiency with Version A's convenience (just describe the whole list and let the runtime find the delta).

Pitfalls.

Pitfall 1: Thinking the HTML is the page.

The HTML is the initial recipe; the DOM is the live thing, and JS edits the DOM, not the HTML source. The fix: inspect the Elements panel (the live DOM), not "View Source" (the original HTML), when reasoning about current state.

Pitfall 2: Assuming data and DOM stay in sync.

Changing a JS variable does nothing to the screen on its own. The fix: always remember the sync is a separate, explicit step, the step frameworks exist to automate.

Pitfall 3: Reaching for innerHTML for dynamic content.

It rebuilds subtrees (losing node state) and, with untrusted data, opens XSS injection. The fix: build nodes with the node API and set text via textContent; reserve innerHTML for static, trusted markup.

Pitfall 4: DOM updates in a tight loop.

Appending nodes one by one inside a big loop can trigger repeated layout (Rung 2). The fix: build into a DocumentFragment and append once, or batch the work.

Pitfall 5: Treating the DOM as free.

Reasoning as if UI updates cost nothing leads to designs that disturb huge subtrees needlessly. The fix: ask "how much of the tree am I forcing the browser to redo?" for every update.

Terms Used.
DOM (Document Object Model), the browser's live tree of node objects representing the page; the real, mutable UI.
Node / element, one item in the tree (an element or text run); the unit you create, move, or remove.
Parsing, the browser converting HTML text into the DOM tree.
DOM API, the JS interface to the tree (createElement, appendChild, textContent, querySelector.).
innerHTML, setting it re parses an HTML string and rebuilds a whole subtree, destroying existing nodes and their state.
textContent, sets a node's text safely, without parsing HTML (no injection).
DocumentFragment, a lightweight off DOM container to assemble nodes and insert them in one operation.
Node state, invisible per node state (focus, scroll, listeners, in flight animation) lost when a node is destroyed.

Going Deeper.

What to read next:
MDN's "Introduction to the DOM" and "Document Object Model", the canonical, accurate reference; skim the tree navigation and node creation APIs.
MDN's "Manipulating documents" tutorial, hands on with the exact APIs from the artifact.
Open any site, open devtools becomes Elements, and interact, watch nodes highlight as they change. Ten minutes of this builds the "see the tree" instinct better than any article.

Practice:

Build one small interactive widget (a counter, a toggle list) with zero framework, only the DOM API. The friction you feel, manually finding and updating every node, is exactly the pain frameworks remove, and feeling it makes everything they do legible.

Bridge to Rung 2:

You now know UI updates mutate a costly tree, but why are some mutations cheap and others janky? That depends on what the browser must recompute to turn the changed tree back into pixels. The next rung opens up that machine: the render pipeline, and why animating one property holds 60fps while animating another drops frames.


Part 6. The Render Pipeline.

The Render Pipeline.
The core mental move: getting pixels on screen is a multi stage pipeline, style, layout, paint, composite. Which stage your change re triggers, and how often, is the difference between a smooth UI and a janky one.

Tier: Beginner Lesson handle: Take an animation done by animating top/left (forces layout every frame) and rewrite it to animate (compositor only). Describe which pipeline stages each version triggers per frame and why one holds 60fps while the other drops frames.

Intuition.

In Rung 1 you learned that the DOM is a tree the browser owns, and that touching it costs something. This rung answers the natural next question: why does touching it cost something, and why do some touches cost far more than others?

The answer is that the DOM tree is not the screen. Between "the tree changed" and "the pixels changed" sits a pipeline of work the browser must do: figure out what styles apply, calculate where every box goes, fill in the colors, and assemble the result. Each stage takes time. And here's the lever: different changes restart the pipeline at different points. Change something geometric, a width, a position, and the browser must recompute the layout of potentially the whole page, then repaint, then recomposite: the full pipeline. Change just a color and it can skip layout. Change just a transform or opacity and it can often skip layout and paint, handing the work to the compositor, which is so cheap it can run on the GPU at 60fps without bothering the main thread.

This is the secret behind why "the same" animation is silky in one implementation and stuttery in another. They look identical but ask the browser for completely different amounts of work per frame. Once you can see the pipeline, performance stops being mysterious folklore ("use transforms, they're faster") and becomes mechanical reasoning ("transform skips layout and paint, so it's compositor only, so it's cheap").

What's Actually Happening.

The pipeline, stage by stage.

To turn the DOM + CSS into pixels, the browser runs roughly these stages:
Style (recalculate styles), for each node, determine which CSS rules apply and compute the final value of every property (the "computed style"). Triggered when styles or the tree change.
Layout (a.k.a. reflow), compute the geometry: the size and position of every box, given the computed styles and the viewport. This is global ish: because boxes affect each other (a wider element pushes its siblings, a taller one extends its parent), changing one element's geometry can force recalculating large parts of the tree. Layout is the expensive stage.
Paint, produce the actual pixels for each element: text, colors, borders, shadows, images. The output is essentially bitmaps ("paint records") for layers of the page.
Composite, assemble the painted layers into the final image in the right order, applying layer level transforms and opacity. This can happen on the GPU, on a separate thread (the compositor thread), independent of the main thread.

The key fact: these stages run in order, and a change enters the pipeline at the earliest stage it affects, then everything after it must re run. Affect geometry becomes you start at layout becomes layout, paint, composite all redo. Affect only paint becomes you start at paint becomes paint and composite redo, layout skipped. Affect only compositing becomes you start at composite becomes only composite runs.

Where a change enters the pipeline determines how much of it must re run.

The 60fps budget.

Most screens refresh 60 times per second, so to feel smooth the browser must produce a new frame every 16.7ms. That budget covers everything for that frame: running your JS (Rung 3), then whichever pipeline stages your changes triggered. Blow the budget, because layout had to recompute the whole page, or your JS ran long, and the frame is late: the browser drops it, and the user sees jank (stutter). So the performance question for any per frame work is: does this fit in 16.7ms? Compositor only changes almost always do (and can even run when the main thread is busy). Full pipeline changes on a large page often don't.

Why transform beats top/left.

Animating left from 0 to 300px: each frame changes the element's position, which is geometry, which means layout must recompute (this element moved, do siblings/parents shift?), then paint, then composite, the full pipeline, every frame, on the main thread. On a complex page, layout alone can eat the whole budget.

Animating from 0 to 300px: a transform doesn't change the element's box in the layout, the layout thinks it's still where it was. The browser can promote the element to its own compositor layer (painted once) and then just move that layer each frame during composite. No layout, no repaint, just the GPU sliding a pre painted bitmap. That's why it holds 60fps even on heavy pages and even if the main thread is briefly busy. opacity works the same way (compositor can fade a layer without repainting it). These two, transform and opacity, are the "cheap to animate" properties precisely because they're compositor only.

Layout thrashing: the self inflicted wound.

A particularly nasty pattern: in a loop, you write to the DOM (change a style) and then read a layout value (offsetHeight, getBoundingClientRect). The read forces the browser to do layout right now to give you an accurate answer (it can't return a stale value). So write read write read in a loop forces a fresh, synchronous layout on every iteration, "layout thrashing" or "forced synchronous layout." The fix is to batch: do all your reads first (one layout), then all your writes. Frameworks and libraries take pains to batch DOM writes for exactly this reason.

Interleaving writes and reads forces a fresh layout on every single iteration.

The main thread does this, alongside your JS.

Critically, style, layout, and paint normally happen on the same main thread that runs your JavaScript (Rung 3). So they compete for the same 16.7ms. Long JS delays rendering; expensive layout delays your JS's next chance to run. Compositing is the exception that can run off thread, which is the deeper reason compositor only animations stay smooth even when the main thread is janky, they've escaped the contention.

The Workflow (copy this).

When something animates or updates and feels janky:

Step 1: Identify what's changing per frame. Which CSS properties or DOM attributes change on each update? List them.

Step 2: Classify each change by pipeline entry point. Geometry (width, height, top, left, margin, font size, adding/removing nodes) becomes enters at layout (most expensive). Visual only (color, background, box shadow, visibility) becomes enters at paint. transform/opacity becomes compositor only (cheapest). (CSS Triggers style references list these per property.)

Step 3: Push the change later in the pipeline. Can you achieve the same visual with a compositor only property? Position via instead of top/left; show/hide via opacity instead of layout affecting properties; scale via instead of width/height.

Step 4: Kill layout thrashing. Scan loops for interleaved DOM writes and layout reads. Batch: read all measurements first, then apply all writes.

Step 5: Measure, don't guess. Use the Performance panel: record the interaction and look for long "Layout"/"Recalculate Style"/"Paint" bars and dropped frames. Confirm your hypothesis about which stage is the cost.

Step 6: Mind layer count. Promoting elements to compositor layers  helps animation but each layer uses memory; don't promote everything ("layer explosion").

Produce the Artifact.

The artifact is a per frame pipeline comparison of the two animations.

Version A, animating left:
Per frame, left changes becomes the element's box position changes becomes Layout must run (did this displacement move or resize anything else?). Then Paint (the moved region must be repainted). Then Composite.
Pipeline per frame: Style becomes Layout becomes Paint becomes Composite, the whole thing, on the main thread.
On a simple page this might fit in 16.7ms; on a complex page with many boxes, layout alone can blow the budget, dropping frames becomes visible stutter. And if any JS is also running this frame, they contend.

Version B, animating transform:
The transform doesn't alter the layout box, the browser still thinks the element is at 's position for layout purposes. It paints the element once onto its own layer, then each frame just repositions that layer.
Pipeline per frame: Composite only, no style recalc of geometry, no layout, no repaint. The compositor (often GPU, often off main thread) slides the pre painted layer.
Result: trivially within budget, holds 60fps even on heavy pages, and survives a briefly busy main thread.

Same visible motion, wildly different amounts of work per frame.

The conclusion (the deliverable): the two animations are visually identical, a box slides 300px, but Version A asks for the full pipeline 60 no /second on the main thread while Version B asks only the compositor. That single difference, which pipeline stage the change enters at, is why one is smooth and one janks. The rule generalizes: to animate cheaply, animate transform and opacity; to update cheaply in general, avoid forcing layout when paint or composite would do.

Pitfalls.

Pitfall 1: Animating layout properties.

Animating top/left/width/height/margin forces per frame layout and janks on complex pages. The fix: animate transform/opacity; express movement and scaling as transforms.

Pitfall 2: Layout thrashing in loops.

Interleaving DOM writes with layout reads (offsetTop, getBoundingClientRect) forces a synchronous layout each iteration. The fix: batch, read all, then write all.

Pitfall 3: Assuming "it looks simple, so it's cheap".

Visual simplicity says nothing about pipeline cost; a tiny moving dot animated via left still triggers full layout. The fix: classify by property, not by appearance.

Pitfall 4: Layer explosion.

Slapping on everything creates many compositor layers, ballooning memory and sometimes hurting performance. The fix: promote only the few elements you're actually animating, and remove the hint when done.

Pitfall 5: Guessing instead of profiling.

Optimizing the wrong stage wastes effort. The fix: record in the Performance panel and read which stage (Style/Layout/Paint) the time is actually in.

Terms Used.
Render pipeline, the ordered stages (style becomes layout becomes paint becomes composite) that turn DOM + CSS into pixels.
Style recalculation, computing which rules apply and the final property values per node.
Layout (reflow), computing box geometry (size/position); expensive and can cascade across the tree.
Paint, producing the pixels (colors, text, borders) for laid out boxes.
Composite, assembling painted layers into the final image; can run on the GPU/off main thread; handles layer transforms and opacity.
Compositor only property, transform and opacity: changeable without layout or paint, hence cheap to animate.
Frame budget ( 16.7ms), the time per frame at 60fps for JS plus pipeline work; exceeding it drops frames (jank).
Layout thrashing (forced synchronous layout), forcing repeated layout by interleaving DOM writes and layout reads.
/ layer promotion, hinting the browser to give an element its own compositor layer; powerful but memory costly.

Going Deeper.

What to read next:
web.dev "Rendering performance" and "Stick to compositor only properties and manage layer count", the canonical, accurate explanation with the property classifications.
The old "CSS Triggers" reference (csstriggers.com) for which properties hit layout vs paint vs composite, a handy lookup, even if not every entry is current.
MDN "Critical rendering path", ties the pipeline to first load performance (relevant again at Rung 8).

Practice:

Build the two box demo from the artifact, open the Performance panel, record each animation, and read the frames: you'll see the Layout/Paint bars in Version A and their absence in Version B. Watching it in the profiler converts the rule into intuition.

Bridge to Rung 3:

Layout, paint, and your JavaScript all share one main thread, which means the pipeline and your code are in constant competition for the same 16.7ms. The next rung opens up that thread: the event loop, why long JS freezes the page, and what "async" really means when there's only one thread to run on.


Part 7. The Client Event Loop.

The Client Event Loop.
The core mental move: your JavaScript, the page's rendering, and event handling all share one thread. Long synchronous work freezes everything, and "async" doesn't mean parallel, it means "resume later on that same single thread."

Tier: Novice Lesson handle: Predict the exact output order of a snippet mixing console.log, and an await. Run it, reconcile surprises, and write the rule you derived for task vs microtask ordering. Then find one place where a long synchronous loop would jank the UI and how you'd break it up.

Intuition.

Here is the single most consequential fact about the browser as a runtime: there is one main thread, and it does almost everything. It runs your JavaScript. It runs layout and paint (Rung 2). It dispatches click and keypress events. It runs your animation callbacks. All of it, one thing at a time, on one thread.

This one fact explains an enormous amount of frontend behavior that otherwise seems random. Why does the page freeze, unclickable, unscrollable, animations stopped, while a big for loop runs? Because that loop is occupying the only thread that could handle the click, run the scroll, or paint the next frame. The thread can't do two things at once, and it's busy doing your loop. Why does not run fn immediately? Because the thread is still finishing the current work; fn has to wait its turn. Why can await make code that looks sequential actually interleave with other work? Because await releases the thread so it can do other things, and resumes your function later.

The mechanism that governs "whose turn is it to use the thread" is the event loop. Understanding it is what separates people who guess at async behavior (and get surprised by ordering bugs and frozen UIs) from people who can reason about exactly what runs when. It's also the foundation for keeping interfaces responsive: every technique for not freezing the UI is really a technique for not hogging the thread.

What's Actually Happening.

One thread, run to completion.

The main thread processes work in discrete chunks called tasks (sometimes "macrotasks"). Crucially, each task runs to completion, once a task starts (say, your click handler), the thread runs it all the way through before doing anything else. It will not pause your handler halfway to paint a frame or handle another click. This is "run to completion," and it's why a single long synchronous function freezes the page: it's one task, and nothing else, rendering, input, can happen until it returns.

The event loop: tasks, then microtasks, then maybe render.

The loop, simplified, is:
Take the next task from the task queue (a timer callback, an event, a fetched script execution) and run it to completion.
Drain the microtask queue completely, run every microtask, including any that get added while draining.
Optionally render (run the pipeline from Rung 2), roughly up to once per frame ( 16.7ms).
Go back to step 1.

The two queues have different priorities, and that's the heart of async ordering:
Tasks (macrotasks): setTimeout/setInterval callbacks, DOM events, message events. One per loop turn.
Microtasks: promise reactions (// callbacks), await continuations, queueMicrotask. The entire microtask queue is drained after each task, before the next task and before rendering.

The whole microtask queue always empties before the browser even considers painting or moving to the next task.

So the rule is: after the current synchronous code finishes, all queued microtasks run before any task (like a setTimeout) and before the next paint. Microtasks jump the queue ahead of timers.

Why isn't immediate, and is slower than a promise.

schedules fn as a task. It can't run until (a) the current task finishes and (b) the microtask queue is drained. A schedules fn2 as a microtask, which runs at the end of the current task, before any timer. So a promise callback fires before a zero delay timeout queued at the same time, a classic interview surprise that's obvious once you see the two queues. (Also, is clamped to a few milliseconds minimum, and nested timeouts are clamped to 4ms, so "0" is never really 0.)

await is microtask scheduling in disguise.

An async function runs synchronously up to the first await. At the await, it suspends and returns control to the caller (releasing the thread), and the code after the await is scheduled as a microtask to resume once the awaited promise settles. So await doesn't block the thread, it lets other work run and continues later. This is why two async functions can interleave, and why code after an await runs after the current synchronous code finishes, even if the awaited promise is already resolved.

Async is concurrency, not parallelism.

The deepest point: fetch, timers, promises, and await give you concurrency (multiple operations in flight, making progress by interleaving) but not parallelism (multiple operations running at literally the same instant). The actual network request happens off thread (the browser's networking does it), but your JavaScript, including the that processes the response, always runs on the one main thread, one piece at a time. Async lets the thread start a slow operation and do other things while waiting, but it never lets two pieces of your JS run simultaneously. For true parallelism (CPU bound work off the main thread) you need Web Workers, which are separate threads.

Keeping the UI responsive = not hogging the thread.

Every "don't freeze the UI" technique is really "give the thread back regularly so it can render and handle input":
Chunk long work: split a big loop into batches, yielding between them (via setTimeout, requestIdleCallback, or await ing a microtask/), so the loop becomes many short tasks and the browser can paint/handle input between them.
Offload CPU bound work to a Web Worker: heavy computation (parsing, image processing, crypto) on a worker thread keeps the main thread free entirely.
Defer non urgent work: do only what's needed for the next frame now; schedule the rest.

The Workflow (copy this).

To reason about async ordering:

Step 1: Run all synchronous code first. Everything not inside a callback//post await runs top to bottom, now, in this task.

Step 2: Drain microtasks. Then run all queued microtasks (promise, await continuations, queueMicrotask), including ones they enqueue, until the microtask queue is empty.

Step 3: Render (maybe). The browser may paint here.

Step 4: Next task. Then the next macrotask (e.g., a setTimeout callback) runs, and after it, microtasks drain again. Repeat.

To keep the UI responsive:

Step 5: Find the long synchronous work. Anything that runs 50ms in one go (a big loop, a huge sort, synchronous parsing) is a freeze risk, it's one task hogging the thread.

Step 6: Chunk or offload. Break it into batches that yield to the event loop between them, or move CPU bound work to a Web Worker. Measure with the Performance panel's "long tasks."

Produce the Artifact.

The artifact is an ordering prediction with the derived rule.

Predicted order.

Walk through (the deliverable reasoning):
logs, synchronous.
setTimeout schedules as a task (waits for later).
Promise.then schedules as a microtask.
The async IIFE runs synchronously to its await: logs. At, it suspends; is scheduled as a microtask.
logs, still synchronous, the IIFE having yielded.
Synchronous code (this task) is now done becomes drain microtasks in FIFO order: (queued first), then.
Microtask queue empty becomes browser may render becomes next task.

The rule I derived: All synchronous code in the current task runs first; then the entire microtask queue (promise callbacks, await continuations) drains; then, after a possible render, the next macrotask (timer) runs. Microtasks always beat timers queued in the same turn.

The order 1, 4, 6, 3, 5, 2 falls out of when each log gets queued, not the order it appears in the source.

The jank example + fix: A for loop summing/transforming a 5 million item array runs as one task, during which the page can't scroll, click, or paint, because the single thread is busy: the UI freezes for the loop's whole duration. Fix: chunk it, process, say, 50k items, then await a yield ( or ) so the event loop can render and handle input, then continue. The total work is the same, but now it's many short tasks with breathing room between them, so the UI stays responsive. (For genuinely heavy CPU work, move the whole computation to a Web Worker and keep the main thread idle.)

Same total work, but chunking turns one blocking task into many short tasks with room for the browser to breathe.

Pitfalls.

Pitfall 1: Thinking async means parallel.

Assuming await/promises run code on another thread leads to wrong mental models and "why is my CPU loop still freezing the UI?" confusion. The fix: async = concurrency on one thread; only Web Workers give parallelism.

Pitfall 2: Long synchronous work on the main thread.

A big loop, sort, or synchronous parse is one run to completion task that freezes rendering and input. The fix: chunk and yield, or offload to a worker.

Pitfall 3: Expecting to run immediately.

It's a task behind all microtasks and clamped to a few ms; promise callbacks beat it. The fix: use queueMicrotask/a resolved promise when you want "after current code, before paint"; understand timers are deferred and clamped.

Pitfall 4: Starving the event loop with microtasks.

A microtask that endlessly enqueues more microtasks blocks tasks and rendering forever (the queue never drains). The fix: don't recurse unboundedly in microtasks; use a task (setTimeout) to yield when you need a render.

Pitfall 5: Doing layout reads in animation callbacks without budgeting.

Heavy work inside requestAnimationFrame or scroll handlers runs every frame and can blow the budget (Rung 2). The fix: keep per frame work minimal; throttle/debounce; move heavy computation off the frame.

Terms Used.
Main thread, the single thread running JS, layout, paint, and event handling; busy = frozen page.
Event loop, the cycle: run a task to completion becomes drain microtasks becomes maybe render becomes repeat.
Task (macrotask), a unit of work (timer callback, event, script) run one per loop turn to completion.
Microtask, a higher priority callback (promise reaction, await continuation, queueMicrotask); the whole queue drains after each task, before rendering.
Run to completion, a task runs fully before anything else; the reason long sync work freezes the UI.
Blocking, occupying the main thread so rendering/input can't happen.
Concurrency vs parallelism, interleaving in flight operations on one thread vs literally simultaneous execution.
Web Worker, a separate thread for CPU bound work, communicating via messages; the way to get real parallelism on the client.
Chunking / yielding, splitting long work into short tasks that return control to the loop between batches.

Going Deeper.

What to read next:
Jake Archibald, "In The Loop" (JSConf talk) and his "Tasks, microtasks, queues and schedules" article, the definitive, vivid explanation of exactly this; watch/read both.
MDN "The event loop" and "Using Web Workers", the reference for the model and for offloading.
web.dev "Optimize long tasks" and the / isInputPending docs, the modern toolkit for keeping the main thread responsive.

Practice:

Take the artifact snippet, change the mix (add a setTimeout inside a, an await of a real fetch), predict the order, then verify. Do this until predictions are reliably correct, it's the fastest way to make the two queue model automatic.

Bridge to Rung 4:

You can now keep the thread responsive while updating the UI, but what are you updating it to reflect? The next rung is about the data behind the screen: keeping one authoritative source of truth and treating the UI as a derivation of it, which is the idea that the rest of the modern frontend (declarative rendering, reconciliation) is built to serve.


Part 8. State As Single Source Of Truth.

State as the Single Source of Truth.
The core mental move: keep one authoritative copy of each fact, and treat everything on screen as a derivation of it. The same fact stored in two places is a bug waiting to happen.

Tier: Novice Lesson handle: Take a small feature (a filtered, sorted list with a "select all" checkbox). Identify the minimal source state and list everything that should be derived rather than stored. Point out one piece of state that, if duplicated, would be a classic source of drift bugs.

Intuition.

In Rung 1 we saw the central tension of frontend work: your data (JavaScript values) and your DOM (what's on screen) are two separate things, and nothing keeps them in sync by default. This rung is about the discipline that tames that tension, and it's the single most important conceptual habit in modern UI development.

The discipline is: designate one authoritative copy of each piece of state, the "source of truth", and make everything else a derivation of it. The number shown on screen isn't a separate fact you update; it's derived from the count variable. The "3 items selected" label isn't tracked independently; it's computed from which items are selected. The filtered list isn't a stored array you maintain alongside the full array; it's derived by filtering the full array whenever you need it.

Why does this matter so much? Because the alternative, storing the same fact in multiple places, creates the most common and most maddening category of UI bug: drift. You update the data but forget one of the places that displays it, and now the screen contradicts itself: the cart says "2 items" in the header but shows 3 in the list; you logged out but the avatar still shows; the checkbox is checked but the row isn't highlighted. Every one of these is two copies of one truth that fell out of sync. The single source of truth discipline makes drift structurally impossible: if there's only one copy, there's nothing to drift from.

This is also exactly why declarative frameworks exist (Rung 5). They're machines built to automate "keep the screen derived from the state." But the discipline is yours to get right, a framework can't save you if you store the same fact in three pieces of state.

What's Actually Happening.

Source state vs derived state.

Draw a hard line between two kinds of values:
Source state is a fact that can't be computed from anything else you have, it's an input, an authoritative truth. "The list of todos." "Which filter the user picked." "Whether the menu is open."
Derived state is anything you can compute from source state. "The filtered todos" (= todos + filter). "The count of incomplete todos." "Whether the 'select all' box should appear checked" (= are all items selected?).

The rule: store source state; compute derived state on demand; never store what you can derive. Each stored copy of a derivable value is a copy you now have to remember to update in lockstep, and the one you forget is your next bug.

Why derived but stored is the trap.

Suppose you store both todos and a separate incompleteCount. Now every code path that changes a todo's completed status must also update incompleteCount. Add a new path (a bulk "mark all done" button) and forget to update the count, and the count is wrong, silently, until a user notices the header says "5 left" over an empty list. The bug isn't in the new feature; it's in the duplication that made the new feature responsible for maintaining a second copy. Had incompleteCount been derived (, computed where displayed), it would be correct automatically, by construction, no matter how the todos changed.

A second code path that changes todos but never learned to update incompleteCount, the duplication, not the new feature, is the bug.

Minimal state: find the smallest set of facts.

Good UI state design is largely the search for the minimal source state, the smallest set of independent facts from which everything visible can be derived. For each candidate piece of state, ask: "can I compute this from other state I already have?" If yes, it's derived, don't store it. This minimization is powerful: less stored state means fewer things to keep in sync, fewer invalid combinations, and a smaller surface for bugs. The classic example: don't store both and, the label is derived from isOpen. Storing both lets them contradict.

The UI as a pure function of state.

The ideal the whole stack pushes toward. The screen is a pure function of the source state, give it the same state, you get the same UI. Under this model you never "update the UI" directly; you update the state, and the UI is re derived. This eliminates a whole class of bugs because there's no longer any imperative "now also change this DOM node" step to forget (Rung 1's manual sync). It also makes the UI predictable and testable: to test what the user sees, you just supply state and check the output, no DOM choreography required. Declarative frameworks (Rung 5) implement exactly this: you write f, you mutate state, they handle re deriving the DOM efficiently.

Where state lives is a separate question (preview).

Identifying the source of truth is step one. Where that source lives, in a component, lifted to a shared parent (Rung 7), in a global store, in the URL, or as a server cache (Rung 6), is a further decision this guide returns to. For now the point is upstream of all of those: whatever its home, each fact should have exactly one authoritative home, and the rest should derive from it.

A note on caching/memoization.

"Never store derived state" has one principled exception: performance. If deriving something is expensive and happens often, you may cache the derived result, but caching is explicitly "a copy that must be invalidated when its inputs change," and it's understood as an optimization with a cost (the invalidation problem, SE fundamentals Rung 2's leaky abstraction, and Rung 6's server cache). Memoization tools (compute if inputs changed) give you the speed of storing without the drift risk, because the cache is derived from the source and recomputed when the source changes, it's still single source of truth, just with a computed value cache in front. The bug is storing a derived value as if it were itself a source of truth, updated independently.

The Workflow (copy this).

When designing the state for any feature:

Step 1: List every fact the UI displays or depends on. Everything visible or behavioral: the items, the filter, the counts, the labels, the highlights, the open/closed bits.

Step 2: For each, ask "can I compute this from other state?" If yes, mark it derived. If no, it's an independent input, mark it source.

Step 2's test, run on every fact: computable means derive it, irreducible means store it.

Step 3: Keep only the source state. That's your minimal state. Everything marked derived is computed where it's used (or via a memoized selector if expensive), never stored as an independent value.

Step 4: Check for hidden duplication. Look for any two pieces of source state that encode the same fact in different forms (isOpen + label, items + count, selectedIds + allSelected). Collapse each pair to one source + a derivation.

Step 5: Express the UI as. Confirm that, given your source state, every visible thing can be produced by a function of it, no "and also separately we set this DOM bit."

Step 6: Decide where each source fact lives (component / lifted / global / URL / server cache), the subject of later rungs, keeping each fact to one home.

Produce the Artifact.

The artifact is a source vs derived breakdown of a feature. Worked example: a filtered, sorted task list with a "select all" checkbox.

Everything the UI shows/depends on:
the full list of tasks
the current text filter
the current sort order
the visible (filtered + sorted) list
which tasks are selected
the "select all" checkbox state (checked / unchecked / indeterminate)
the "N selected" label
whether the "delete selected" button is enabled

Classified:

Minimal source state: just tasks, filterText, sortOrder, selectedIds. Everything else is computed.

The classic drift trap (the deliverable's key point): the tempting mistake is to store the "select all" checkbox state as its own boolean, updated when you click the header checkbox. This duplicates a fact that's really derived from selectedIds + the visible list. The drift bug writes itself: click "select all", then deselect one row, you update selectedIds but forget to recompute allSelected, so the header checkbox stays checked while a row is unchecked. The UI now contradicts itself. Derive the checkbox state from selectedIds instead and the contradiction is impossible, it's always a true reflection of the selections, including the "indeterminate" middle state that a lone boolean can't even represent.

allSelected was written once and never updated again, deriving it from selectedIds instead makes the contradiction impossible.

Bonus trap: storing the visible list as a second state array alongside tasks. Then editing a task updates tasks but the stale visible array still shows the old text. Derive it.

Pitfalls.

Pitfall 1: Storing what you can compute.

Keeping counts, filtered lists, labels, or flags as independent state creates copies you must hand sync. The fix: derive them; store only irreducible source facts.

Pitfall 2: Two pieces of state encoding one fact.

isOpen + label, items + count, selectedIds + allSelected, each pair can contradict. The fix: one source + a derivation.

Pitfall 3: Copying props into state.

Initializing local state from a prop and then updating them independently duplicates the truth (the prop and the copy drift). The fix: derive from the prop, or lift the state so there's one owner (Rung 7).

Pitfall 4: Caching without invalidation.

Storing a derived value "for performance" without recomputing it when inputs change reintroduces drift. The fix: use real memoization (recompute when inputs change) rather than a manually maintained copy.

Pitfall 5: Over minimizing into unreadable derivations.

Deriving everything through five layers of computation can hurt clarity. The fix: derive, but name intermediate derivations clearly (Rung 1) so the computation reads well.

Terms Used.
Source of truth, the single authoritative copy of a fact; everything else derives from it.
Source state, an independent input fact that can't be computed from other state.
Derived state, a value computable from source state; should be computed, not stored.
State drift, bugs from one fact stored in multiple places falling out of sync.
Minimal state, the smallest set of source facts from which all visible state can be derived., the model of the screen as a pure function of source state.
Memoization, caching a derived value and recomputing it when its inputs change; single source of truth safe performance.
Indeterminate state, a third checkbox state (some but not all) that a lone boolean can't represent; a tell that the value should be derived.

Going Deeper.

What to read next:
The React docs' "Choosing the State Structure" / "Thinking in React", the clearest practical guide to finding minimal state and avoiding duplication (the principles are framework agnostic).
Redux's "Deriving Data with Selectors" and the Reselect docs, the canonical treatment of computing (and memoizing) derived state without storing it.
Search "derived state is a code smell" (Kent C. Dodds) for the anti pattern stated sharply.

Practice:

Open a component you've written and label every piece of its state source or derived. Every "derived" one that's actually stored is a latent drift bug, convert it to a computed value and watch a class of "why is this out of sync?" bugs become impossible.

Bridge to Rung 5:

If the UI is, something has to run f and update the DOM whenever state changes, efficiently, without the wholesale rebuilds of Rung 1. That "something" is the declarative runtime, and how it figures out the minimal DOM changes (reconciliation) is the next rung, the idea that ties the single source of truth to the costly tree from where we started.


Part 9. Declarative Ui And Reconciliation.

Declarative UI and Reconciliation.
The core mental move: instead of telling the DOM how to change step by step, describe what the UI should be for the current state and let a runtime compute the minimal changes. That diff and apply step is reconciliation, and it explains keys, identity, and most re render bugs.

Tier: Intermediate Lesson handle: Explain, for a list that reorders, why stable per item identity lets the runtime move nodes instead of destroying and recreating them, and construct a concrete case where using the array index as the key produces a visible bug (a focused input or checkbox attaching to the wrong row).

Intuition.

Rung 1 left us with a problem: updating the DOM by hand means finding each node and mutating it (tedious, error prone), while rebuilding everything with innerHTML is convenient but destroys node state and does far too much work. Rung 4 gave us the goal, describe the whole UI as a function of state, mutate state, never touch the DOM directly. But that goal seems to demand the wasteful option: if you re run f and get a whole new description of the UI, don't you have to rebuild the whole DOM?

The resolution, the central trick of every modern frontend framework, is reconciliation. You write the convenient thing (describe the entire UI for the current state), and the runtime does the efficient thing (figure out the minimal set of DOM mutations that turn the current tree into the described one). You get Version A's convenience with Version B's efficiency (Rung 1). The runtime diffs "what the DOM is now" against "what you said it should be" and applies only the differences.

This single idea, declare the target, let the runtime find the delta, is worth more than any specific framework's API, because every framework implements some version of it (virtual DOM diffing in React, compiled reactivity in Svelte, fine grained signals in Solid). Once you understand reconciliation, a pile of otherwise arbitrary rules suddenly make sense: why lists need keys, why identity matters, why "derive don't mutate," why your input mysteriously lost focus, why a component re rendered when you didn't expect. They're all consequences of how the runtime matches your description to existing nodes.

What's Actually Happening.

Imperative vs declarative.

Imperative UI code issues commands: "find the counter span, set its text to 5; find the button, disable it; add a class to row 3." You specify the sequence of mutations. The problem: you must correctly handle every transition between every pair of states, and the number of transitions explodes. Miss one and the UI drifts (Rung 4).

Declarative UI code describes the destination: "for this state, the counter shows 5, the button is disabled, row 3 is active." You specify what the UI is, not how to get there. The runtime is responsible for getting the DOM from wherever it is to that description. You write one function of state instead of N² transition handlers. This is strictly easier to reason about and is why the industry moved to it.

Reconciliation: diffing the description against reality.

When state changes, the runtime re runs your description function, producing a new desired tree (in React, a tree of virtual DOM elements, plain objects describing what should be). It then reconciles: walks the new desired tree against the previous one (or the real DOM), and for each node decides, is this the same element as before (just update its changed attributes/text), a new element (create and insert), or a gone element (remove)? The output is a minimal list of real DOM operations. The expensive real DOM work (Rung 1) is thus limited to what actually changed, even though you described the whole UI.

Different frameworks compute the delta differently, React diffs a virtual DOM at render time; Svelte compiles your description into targeted update code ahead of time; Solid/signals track exactly which DOM bits depend on which state and update only those. The strategy differs, but the contract is identical: you declare, it finds and applies the minimal change.

You describe the whole tree; reconciliation finds the delta and applies only that.

Matching is the crux, and it needs identity.

The heart of reconciliation is matching: for each node in the new description, which node in the old one is "the same node, changed"? For a fixed structure this is easy, match by position. But for lists that can reorder, insert, or remove items, position is ambiguous. If the old list was and the new one is, did the first item (A) get its content changed to B and the last removed? Or was A removed and B, C kept? Both produce the right final text, but they do wildly different DOM work and, critically, treat node state differently.

This is what keys solve. A key is a stable identifier you attach to each list item that tells the runtime "this DOM node corresponds to this data item, wherever it moves." With keys, the runtime can see that B and C are the same items as before (just shifted) and move their existing nodes rather than destroy and recreate, preserving the nodes and all their invisible state (focus, input values, scroll, animation, component instance state).

Why index as key is a bug factory.

Using the array index as the key  defeats the entire purpose, because the index describes a position, not an item. When the list reorders or an item is inserted/removed at the front, the indices stay but now point at different data. The runtime, trusting the key, thinks "item with key 0 is still here" and reuses the node, but the data behind position 0 is now a different item. So the node's preserved state (a half typed input, a checked checkbox, focus) stays put while the content shifts underneath it. Result: you delete the first row and the second row's checkbox is now checked; you reorder and the text you typed jumps to the wrong row. The node state attached to position 0 and the data that should live there have diverged. A stable, data derived key  fixes it: the key follows the item, so node and data move together.

"Derive, don't mutate" is a reconciliation requirement.

Many frameworks detect "did this change?" by comparing references (did this object/array identity change?). If you mutate state in place  the reference is the same, so the runtime may conclude "nothing changed" and skip re rendering, the screen goes stale. This is why immutable updates (create a new array/object) are the norm: a new reference signals "this changed," letting reconciliation notice and re derive. It ties straight back to Rung 4: state is the source of truth, and you update it by producing new values, not mutating old ones, so the runtime can see the change.

Re render ≠ re paint.

A subtle but important point: when a framework "re renders," it re runs your description function and reconciles, it does not necessarily touch the real DOM. If the new description matches the old, reconciliation produces zero DOM mutations. So "this component re rendered" is cheap ish (running a function + a diff) and is not the same as "the browser repainted" (Rung 2). Performance work (Rung 8) distinguishes wasteful re renders (running the function too often) from actual DOM/layout cost. Understanding reconciliation is what lets you tell them apart.

The Workflow (copy this).

To reason declaratively and avoid reconciliation bugs:

Step 1: Describe, don't command. Write the UI as a function of state, "for this state, here's the whole tree", rather than a sequence of DOM mutations. Let state changes drive it.

Step 2: Give list items stable identity. Key every dynamic list by something intrinsic and stable to the data (a database id, a uuid), never the array index for lists that can reorder, insert, or filter.

Step 3: Update state immutably. Produce new arrays/objects rather than mutating in place, so reference based change detection sees the change and reconciliation runs.

Step 4: When node state misbehaves, suspect identity. Lost focus, a checkbox on the wrong row, animation restarting, component state bleeding across items, these are reconciliation matching things up wrong. Check your keys first.

Step 5: Distinguish re render from re paint. Before optimizing, determine whether the cost is re running render functions (reconciliation) or actual DOM/layout (Rung 2), they have different fixes.

Produce the Artifact.

The artifact is an identity explanation + a concrete index key bug.

Why stable identity enables "move" not "recreate": Consider a reorderable list rendering an per row. Old order; user drags Cy to the top becomes new order.
With: the runtime matches by id. It sees keys are the same three items as before, just reordered, so it moves the existing DOM nodes (and their inputs, with whatever text was typed, and focus) into the new order. Three node moves, zero destroy/create. Every row's input keeps its value and focus, because the node followed its data.
Without keys / with: the runtime matches by position. Position 0 was "Ada's row," now it's "Cy's row", same key (0), so it reuses Ada's node and just rewrites its content to Cy. It does this down the list: it never moves anything, it rewrites three nodes in place. The DOM nodes stayed put while the data slid through them.

Same reorder, opposite outcome: identity produces moves, position produces rewrites.

The concrete visible bug: Render a todo list with a checkbox per row, keyed by index:

The checkbox's checked state is DOM node state, not in your data. Steps:
List is (keys 0,1,2).
User checks the box on "Walk dog" (the node at position 1 is now checked).
User deletes the first item, "Buy milk." Data is now, re keyed.
Reconciliation by index: key 0's node (previously "Buy milk," unchecked) is reused, its text rewritten to "Walk dog." Key 1's node (previously "Walk dog," checked) is reused, its text rewritten to "Pay rent."
Result: the check mark that the user put on "Walk dog" is now sitting on "Pay rent." The node state stayed at position 1 while the data moved up. A user just had the wrong item checked by deleting an unrelated row.

The checked state never moved with the data, because index keys never told it to.

The fix is one character of intent. Now key follows item: when "Buy milk" is deleted, the runtime removes its node, and "Walk dog"'s node (still checked, correctly) moves up with its data. The deliverable's whole point: the bug isn't random, it's the exact, predictable consequence of telling reconciliation that position is identity when it isn't.

Pitfalls.

Pitfall 1: Index as key on dynamic lists.

Using the array index for lists that reorder/insert/remove attaches node state to positions, not items, producing wrong row focus/checkbox/input bugs. The fix: key by a stable, data intrinsic id.

Pitfall 2: Mutating state in place.

push/splice/field assignment keeps the same reference, so reference based change detection skips the update and the UI goes stale. The fix: update immutably (new array/object).

Pitfall 3: Thinking declaratively but reaching into the DOM.

Manually mutating DOM that the framework also controls fights reconciliation, the runtime overwrites or conflicts with your change. The fix: drive everything through state; use escape hatches (refs) only for things outside the framework's model (focus, measurement, third party libs).

Pitfall 4: Confusing re render with re paint.

Assuming every re render is expensive DOM work leads to premature optimization. The fix: a re render that reconciles to no changes does no DOM work; profile before optimizing (Rung 8).

Pitfall 5: Unstable keys from data.

Keying by something that changes (an array position, a value that's edited, ) breaks matching just like index keys. The fix: keys must be stable across renders for the same logical item.

Terms Used.
Imperative UI, code that issues step by step DOM mutation commands.
Declarative UI, code that describes the UI for the current state; the runtime computes the mutations.
Reconciliation, diffing the new desired UI against the previous/real DOM and applying the minimal changes.
Virtual DOM, an in memory object tree describing the desired UI, diffed to find the delta (one reconciliation strategy).
Key / identity, a stable per item id letting the runtime match items across renders and move (not recreate) nodes.
Node state, invisible per node state (focus, input value, checked, scroll, animation, component instance state) preserved when a node is reused, lost when recreated.
Immutable update, producing a new value rather than mutating, so reference comparison detects the change.
Re render vs re paint, re running the render/diff (cheap ish) vs the browser actually repainting (Rung 2).

Going Deeper.

What to read next:
The React docs: "Preserving and Resetting State" and "Rendering Lists" (the keys section), the clearest explanation of identity driven matching, with the exact bug above.
Rich Harris, "Virtual DOM is pure overhead", a provocative counterpoint arguing for compiled reactivity (Svelte); reading it clarifies that reconciliation is a problem, and the virtual DOM is just one solution.
Search "fine grained reactivity" / SolidJS docs, a third strategy (signals) for the same declare and update contract; seeing three approaches cements that the idea is bigger than any framework.

Practice:

Build a reorderable list of rows each containing a text input, once with and once with. Type into a few inputs, then reorder. Watch the typed text follow the wrong rows in the index version and the right rows in the id version. The bug becomes unforgettable once you've seen it move.

Bridge to Rung 6:

So far the state driving has been local and synchronous. But most real UIs derive from data that lives on a server, asynchronous, cacheable, and able to be stale. The next rung is about that fundamentally different kind of state and the loading/error/stale realities of fetching it.


Part 10. Data Flow And Server State.

Data Flow and Server State.
The core mental move: data that lives on a server is a different kind of state, asynchronous, cacheable, and able to be stale. Treating it like a local toggle is the source of much frontend complexity; separate the server cache from genuine client state.

Tier: Intermediate Lesson handle: For one screen that loads remote data, enumerate every state beyond "has data": loading, empty, error, refetching, stale while revalidate. Sketch what the UI shows in each. Then identify which state is genuinely server cache vs client state, and why mixing them would hurt.

Intuition.

Up to now, the state behind (Rung 4) has been local and instantly available: a counter, a filter, which menu is open. You set it, it's there. But most real applications are windows onto data that lives somewhere else, a database behind an API, across a network. That changes the nature of the problem in three ways that local state never has to deal with:
It's asynchronous. You don't have the data; you request it, and it arrives later (or fails to). So at any moment the UI might be waiting, not just "has it" or "doesn't."
It can be stale. The data you fetched is a copy. The real thing, on the server, can change, another user edits it, a background job updates it, and your copy silently becomes wrong. (This is single source of truth from Rung 4, except now the source is remote and you hold a cache of it.)
It's shared and authoritative elsewhere. You don't own it. You read it, you request changes to it, but the server is the source of truth, and your job is to keep a useful local cache in sync.

The big mistake, and it's epidemic, is treating server data exactly like local state: fetch it once, dump it in a variable (or a global store) as if it were a toggle, and move on. That ignores all three realities. You get apps with no loading states (blank then pop in), no error handling (eternal spinners), stale data that never refreshes, and tangled code that conflates "is this dropdown open" (pure client state) with "the user's profile from the server" (a remote cache). The mature model names server data for what it is, a cache of remote state, and handles it with the discipline that implies.

What's Actually Happening.

Server state vs client state are different beasts.

Draw the line clearly:
Client state is owned by the client and ephemeral: is the menu open, the current tab, a form's draft text, the selected rows (Rung 4). It's synchronous, authoritative locally, and disappears on refresh (unless you persist it deliberately). You own it.
Server state is owned by the server and merely cached on the client: the user's profile, the list of orders, search results. It's asynchronous to obtain, can be stale, is shared with other clients, and the server is its source of truth. You borrow it.

These need different machinery. Client state needs the source of truth discipline of Rung 4. Server state needs caching machinery: fetching, loading/error tracking, cache storage, staleness/invalidation, refetching, and reconciliation with local edits. Trying to manage server state with plain client state tools (a useState + a useEffect that fetches, or a global store you manually populate) is the classic source of buggy, boilerplate heavy data code, you end up reimplementing a cache badly. This realization is why dedicated server cache libraries (React Query/TanStack Query, SWR, RTK Query, Apollo) exist and dominate: they are the caching machinery, so you stop hand rolling it.

Every async read has many states, not two.

The single biggest practical upgrade is to stop thinking "loading or loaded" and enumerate the full state space of a fetch:
Idle / not yet requested, before anything starts.
Loading (first load), requested, nothing to show yet becomes skeleton/spinner.
Success with data, the happy path.
Success but empty, the request worked, the result is legitimately empty (zero orders) becomes an empty state, which is not an error and not a loading state, and is the most forgotten case.
Error, the request failed (network, 500, 404) becomes an error state with (ideally) a retry.
Refetching / background update, you already have data and are fetching fresh data becomes show the old data, maybe with a subtle "updating" hint, not a full screen spinner that throws away what you have.
Stale while revalidate, a specific, powerful refetch pattern: show cached (possibly stale) data instantly while quietly revalidating in the background, then swap in fresh data. The user gets instant content and eventual freshness.
Mutating / optimistic, the user is changing the data; you may show the change immediately (optimistically) before the server confirms.

Designing the UI for each of these, instead of just "spinner then data", is most of what separates a polished data driven UI from a frustrating one. Each maps to something the user sees.

A fetch is never just "loading or loaded", it's a state machine with empty, error, refetching, and mutating branches.

Caching brings the hard problems with it.

The moment you cache server data, you inherit caching's famous hard problems (SE fundamentals Rung 2's leaky abstraction, in UI form):
Invalidation: when is the cached copy out of date, and what triggers a refetch? After a mutation? After a time to live (TTL)? On window refocus? On reconnect?
Consistency across views: if the same server entity (the user's profile) is shown in two places, both should reflect the same cached value and update together, which means the cache must be keyed and shared, not duplicated per component (Rung 4 drift, at the cache level).
Coordinating mutations: when the user edits data, you change it on the server and must update the cache so the UI reflects it, either by refetching (simple, a round trip slower) or by updating the cache locally (faster, more complex).

Good server cache libraries handle these with cache keys, automatic invalidation, deduplication of identical in flight requests, and shared cache entries. Knowing the problems is what lets you use those tools well (and recognize when a hand rolled fetch is quietly getting them wrong).

Optimistic updates: trading certainty for perceived speed.

When the user takes an action (likes a post, renames a file), you can either wait for the server to confirm before updating the UI (pessimistic, correct but feels laggy) or update the UI immediately as if it succeeded and reconcile when the server responds (optimistic, feels instant). Optimistic updates are a perceived performance lever (Rung 8): the like turns red the instant you tap it. The cost is complexity: you must handle the case where the server rejects the change and roll the UI back, and you must avoid showing data you don't actually have confirmed. The judgment is which actions are safe to be optimistic about (low stakes, rarely failing, easily reversible) versus which must wait (a payment).

The UI commits to the change before the server has spoken, and must know how to take it back.

This is a small distributed systems problem.

Stepping back: a frontend talking to a server is two computers, separated by an unreliable network, each holding state that must be kept consistent. That's a distributed systems problem in miniature (the full stack guide's territory). The frontend half is: hold a cache, keep it fresh enough, handle the network failing, and reconcile local intentions with remote truth. Framing it this way, rather than "just fetch the data", is what makes the loading/error/stale/optimistic complexity feel necessary rather than incidental.

The Workflow (copy this).

When building any screen backed by remote data:

Step 1: Classify each piece of state. Server cache (borrowed from a server, can be stale) or client state (owned locally, ephemeral)? Manage each with its proper tooling; don't put server data in plain local/global state by hand.

The first question for any piece of state is who owns it, that answer picks its tooling.

Step 2: Enumerate the full async state space. For each fetch: idle, loading first time, success with data, success empty, error, refetching, stale while revalidate. Decide what the UI shows in each. Don't skip empty and error.

Step 3: Choose the freshness policy. When does cached data become stale and refetch? On mount, on window focus, on reconnect, after a TTL, after a related mutation? Make it deliberate, not accidental.

Step 4: Key the cache, share it. Give each server resource a stable cache key so the same entity shown in multiple places reads one shared cached value and updates everywhere at once (avoid per component duplication, Rung 4 drift).

Step 5: Decide mutation strategy per action. After a write: refetch (simple) or update the cache (optimistic, instant). For optimistic updates, design the rollback for server rejection.

Step 6: Reach for a server cache library. Unless the app is trivial, use a dedicated tool (TanStack Query/SWR/etc.) rather than hand rolling fetch in effect; it provides the caching, dedup, invalidation, and state tracking machinery correctly.

Produce the Artifact.

The artifact is a full state enumeration + cache/client classification for one screen. Worked example: an "Orders" page listing the logged in user's orders, with a refresh and a "mark as received" button.

Every state the orders data can be in (with UI):

Server cache vs client state classification:
Server cache: the orders list itself, each order's details, the user's profile. Borrowed from the server, can be stale, shared across screens (the orders count in the navbar should read the same cache), needs fetching/invalidation/refetch. Lives in the server cache layer (e.g., a query keyed ).
Client state: which order row is expanded, the sort dropdown's current value, whether the "confirm received?" modal is open, the search box text. Owned locally, ephemeral, synchronous, gone on refresh. Lives in component/local state (Rung 4).

Why mixing them hurts (the deliverable's key point): Suppose you stuff the fetched orders into the same global store as the UI's "expanded row" and "modal open" flags, hand managed. Now: (1) you've lost the cache's automatic staleness/refetch, the orders never refresh unless you wire it by hand, so a second tab's new order never appears; (2) the same orders shown in the navbar count and the list can drift, because nothing keys them to one shared cache entry; (3) your "mark received" must manually find and mutate the array in the store and you have no built in rollback for failure; (4) loading/error/refetching states aren't tracked, so you reinvent them per screen, inconsistently. By contrast, putting orders in a proper server cache layer gives staleness, dedup, shared keys, and state tracking for free, and leaves the client store holding only the genuinely local UI flags it's good at. The two kinds of state want two kinds of homes.

Pitfalls.

Pitfall 1: Only "loading" and "loaded".

Ignoring empty, error, and refetching states yields eternal spinners, pop in, and no recovery. The fix: enumerate and design the full async state space, especially empty and error.

Pitfall 2: Treating server data as local state.

Fetch into useState/global store by hand reimplements a cache badly, no staleness, dedup, or sharing. The fix: use a server cache layer; reserve local/global state for genuinely client state.

Pitfall 3: Blanking the screen on every refetch.

Throwing data away and showing a full spinner on background refetch is jarring. The fix: keep showing existing data while revalidating; indicate updating subtly (stale while revalidate).

Pitfall 4: Duplicating the same server entity.

Fetching the user's profile independently in five components creates five copies that drift and five redundant requests. The fix: one keyed, shared cache entry read everywhere.

Pitfall 5: Optimistic updates without rollback.

Showing a change as done before the server confirms, with no handling for rejection, leaves the UI lying when the write fails. The fix: pair every optimistic update with a rollback path; reserve optimism for safe, reversible actions.

Pitfall 6: Never invalidating.

Fetching once and caching forever shows users stale data indefinitely. The fix: a deliberate freshness policy (on focus, on mutation, TTL).

Terms Used.
Server state / server cache, data owned by a server, cached on the client; asynchronous, stale able, shared.
Client state, client owned ephemeral UI state (open/closed, drafts, selections); synchronous, locally authoritative.
Loading / empty / error states, the non happy UI states of an async read; empty ≠ error ≠ loading.
Refetching / background update, fetching fresh data while showing existing data, without blanking the screen.
Stale while revalidate, show cached data instantly, revalidate in the background, then update.
Invalidation, marking cached data out of date to trigger a refetch (after a mutation, TTL, focus, reconnect).
Cache key, a stable identifier for a server resource so the same entity is shared (not duplicated) across views.
Optimistic update, reflecting a mutation in the UI immediately, with a rollback if the server rejects it.
TTL (time to live), how long cached data is considered fresh before it's stale.

Going Deeper.

What to read next:
TanStack Query docs, "Overview" and "Important Defaults", the best articulation anywhere of why server state is its own problem and what caching machinery solves it (concepts transfer to SWR/RTK Query/Apollo).
The original HTTP (RFC 5861) and Vercel's SWR explanation, the pattern at the protocol and library level.
Search "server state vs client state" (Tanner Linsley / TkDodo's React Query blog), TkDodo's series is the deepest practical writing on this rung.

Practice:

Take a screen you've built that fetches data and audit it against the seven states in the artifact. Count how many it actually handles. Most hand rolled fetches handle two or three; adding empty, error with retry, and non blanking refetch is usually the highest leverage polish you can ship.

Bridge to Rung 7:

You now know what kinds of state exist and how they flow; the next question is how to structure the components that hold and display them, which parts own state and orchestrate, which just render, and how to compose them so the codebase stays changeable. That's component design, where coupling and cohesion (SE fundamentals Rung 3) come to the frontend.


Part 11. Component Design And Composition.

Component Design and Composition.
The core mental move: components are the frontend's modules, so coupling and cohesion govern them. Separate the parts that own state and orchestrate from the parts that just render, design props as a contract, and build behavior by composing small pieces, not by configuring god components with thirty props.

Tier: Advanced Lesson handle: Take a bloated component (many responsibilities, many props, fetching + state + rendering tangled). Redraw its boundaries: which part owns state, which is a pure presentational child, what each one's prop contract becomes. Note one prop that was really a control flag and how composition removes it.

Intuition.

Everything in SE fundamentals Rung 3 (coupling and cohesion) applies to components, because components are just the frontend's modules. A component has an inside (its state, its markup, its logic) and an outside (its props, its interface). The same forces that make any module good or bad make components good or bad: a component with high cohesion does one clear job; a component with low coupling depends on little and is easy to move and reuse. "This component is a nightmare to change" is, almost always, the same complaint as "this module has low cohesion and high coupling", just wearing a UI costume.

What makes component design feel like its own skill is the specific shapes that recur in UIs and the specific tools (props, children, state lifting) you compose with. A handful of patterns come up constantly: the split between components that think (hold state, fetch, orchestrate, Rung 6's server state often lives here) and components that show (take data via props and render it); designing props as a clean contract (SE fundamentals Rung 5) rather than an ever growing pile of flags; composing via children and slots so a component is open to content it didn't anticipate; and lifting state to exactly the right owner so it's neither scattered nor needlessly global.

Get these right and a UI codebase stays changeable as it grows to hundreds of components and many engineers. Get them wrong, god components doing everything, props multiplying to configure every variation, state flung into a global store because passing it was annoying, and the codebase becomes the thing everyone's afraid to touch. This rung is coupling/cohesion, made concrete for the frontend.

What's Actually Happening.

Container vs presentational: separating "think" from "show".

A durable distinction (variously called container/presentational, smart/dumb, or stateful/pure):
Presentational components take everything they need as props and just render, they hold no business state, do no fetching, have no idea where their data came from. A that displays a user and calls a callback. They're trivially reusable, trivially testable (props in, markup out, SE Rung 7's pure functions), and don't care about your data layer.
Container/stateful components own state, fetch data (Rung 6), wire things together, and pass data down to presentational children. They're the "thinking" layer.

The value of the split is that it concentrates the volatile, hard to test parts (state, effects, data fetching) in a few orchestrating components and keeps the bulk of your UI as pure, reusable, testable rendering. It's literally SE fundamentals Rung 7 (push I/O to the edges, keep a pure core) applied to the component tree. The split needn't be dogmatic, modern hooks let a component do both, but the instinct to separate "what data and logic" from "how it looks" is what keeps components cohesive.

Props are the component's contract.

A component's props are its interface (SE fundamentals Rung 5), and they deserve the same care: design them from the caller's perspective, make the common case easy and misuse hard, and keep the surface small. Signs the contract is degrading:
Too many props (a dozen+), especially many booleans, a cohesion smell. The component is probably doing several jobs that want to be separate components.
Control flag props, booleans/enums that switch the component's internal behavior or rendering mode. These are SE fundamentals Rung 3's control coupling in UI form: the caller must know the component's internal modes, and the component becomes a tangle of conditionals serving every variant.
Props that are never used together, a sign two different components are crammed into one (interface segregation, SE Rung 9).

Composition over configuration.

The frontend's version of "composition over inheritance" (SE fundamentals Rung 9) is composition over configuration: instead of one component with many flags to cover every variation, build small pieces and compose them, passing content via children/slots. Compare:
Configuration (flag soup), every new need adds a prop; the component grows conditionals forever.
Composition: exposes structural slots and you compose what goes in them. The dialog owns layout/behavior (focus trap, backdrop); the caller composes arbitrary content. New needs require no new props, you just put different children in. This is dramatically more flexible and keeps each piece cohesive.

Passing components/elements as children (or render props, or slots) is the key move that converts a rigid configurable box into a flexible container.

Lifting state to the right owner.

When two components need the same state, it must live in their lowest common ancestor, "lift state up" to the nearest component that contains both, and pass it down. Put it too low and siblings can't share it; put it too high (or in a global store) needlessly and you've created coupling, now a far away component is entangled with this state, and everything in between may have to pass it through (prop drilling). The discipline: state lives at the lowest point that can serve all its consumers. Reach for context/global stores not by default but when prop drilling depth or genuinely cross cutting state (theme, current user, server cache, Rung 6) justifies it. Reflexively globalizing state is the frontend's version of shared mutable global coupling (SE fundamentals Rung 3).

Prop drilling vs context vs global, a coupling spectrum.

These are points on a coupling/locality tradeoff:
Prop drilling keeps data flow explicit and traceable but couples intermediate components to data they don't use (passing it through).
Context / dependency injection lets deep consumers read shared state without threading it through every level, good for genuinely cross cutting concerns, but overuse hides data flow and can cause broad re renders.
Global store is the loosest, anything can read/write, which is powerful and dangerous (the global state coupling trap).
The skill is matching the mechanism to how truly shared the state is, rather than defaulting to the most global option because it's convenient.

Locality is tightest on the left; coupling gets looser moving right.

The Workflow (copy this).

To design or fix component structure:

Step 1: Name each component's one job. If you can't state a component's responsibility in one phrase, it's likely low cohesion and wants splitting (SE Rung 3).

Step 2: Separate think from show. Identify which components should own state/fetch/orchestrate and which should be pure presentational (props in, markup out). Push state and effects toward a few containers; keep the leaves pure.

Step 3: Audit the props as a contract. Too many props? Many booleans? Control flags switching internal modes? Props never used together? Each is a smell, split the component or replace flags with composition.

Step 4: Replace configuration with composition. Where a component has flags to cover variations, expose slots/children and let callers compose content instead. New variations should need new children, not new props.

Step 5: Place state at the lowest common owner. For each piece of state, find the lowest component containing all its consumers and put it there. Don't globalize for convenience; reach for context/store only when sharing breadth or drilling depth justifies it.

Step 6: Check coupling of the result. Each component should depend on little and be understandable/reusable on its own. A presentational component shouldn't know about your API; a container shouldn't hard code presentation it could delegate.

Produce the Artifact.

The artifact is a boundary redraw of a bloated component. Worked example: a that does everything.

Before (the god component): internally: fetches the user, fetches their posts, holds isEditing, holds the edit form draft, holds which tab is active, renders the header, the tabs, the post list, the edit form, and an empty/loading/error state, 400 lines, fetching + state + presentation tangled. Its only prop is userId, but inside it's a knot, and it can't be tested without mocking the whole data layer (SE Rung 7), reused anywhere, or changed without fear.

Redrawn boundaries, container/think. Owns the server cache reads (Rung 6: user and posts queries, with their loading/empty/error states) and the genuinely shared client state (active tab). Orchestrates; renders little itself. Passes plain data down., presentational. Pure structural composition via slots; knows nothing about users or fetching. Arranges whatever it's given., presentational. Props in, markup out; trivially testable and reusable., presentational. Renders posts (including its own empty state for "no posts"); doesn't fetch., presentational + local state. Owns only its own draft state (genuinely local, lives at the lowest owner, the form). Calls onSave with the result; doesn't know how saving works.

The container owns state and fetching; every component below it just renders what it's given.

The prop contracts now: each leaf takes the minimal data it renders plus callbacks for actions. 's contract is "give me a user and an onEdit; I show the header." That's a clean interface (SE Rung 5), testable with a fake user object and no mocks.

The control flag prop that composition removed (the deliverable's key point): the original had (or an internal isEditing flag) that switched the whole component between rendering the profile and rendering the edit form, a control flag (SE Rung 3 control coupling): callers/internals had to know the "edit mode" exists and the component branched on it. With composition, there's no mode flag at all: the container simply composes a different child, it renders normally and, when editing, renders into the same content slot. The "mode" became which component you compose, not a flag a mega component interprets. The conditional moved from inside a god component (hidden, coupled) to an explicit composition choice in the container (visible, decoupled), and each rendered piece stays cohesive and independently testable.

The conditional moves from a hidden internal flag to a visible composition choice in the container.

Result: 400 tangled lines become one thin container plus four pure, reusable, individually testable presentational components, lower coupling, higher cohesion, changeable without fear. Pure SE fundamentals Rung 3, realized in components.

Pitfalls.

Pitfall 1: God components.

One component that fetches, holds all state, and renders everything is low cohesion and untestable. The fix: split think from show; one job per component.

Pitfall 2: Prop explosion / boolean flags.

A dozen props, especially many booleans switching internal modes, is control coupling and a cohesion smell. The fix: split the component and/or replace flags with composition (slots/children).

Pitfall 3: Configuration instead of composition.

Adding a prop for every variation grows endless internal conditionals. The fix: expose structural slots and let callers compose content; new needs = new children, not new props.

Pitfall 4: Reflexive global state.

Throwing state into a global store/context because passing props is tedious creates broad coupling and surprise re renders. The fix: place state at the lowest common owner; globalize only genuinely cross cutting state.

Pitfall 5: Prop drilling everything.

Threading data through many uninterested intermediaries couples them to data they don't use. The fix: lift to the right level; use context for genuinely shared, cross cutting values, a middle of the spectrum, chosen deliberately.

Pitfall 6: Presentational components that know too much.

A "dumb" component that reaches into the API or global store loses its reusability and testability. The fix: keep leaves pure, data and callbacks in via props only.

Terms Used.
Component, the frontend's module: a UI unit with an inside (state/markup/logic) and an outside (props).
Presentational (dumb/pure) component, renders from props only; no state/fetching; trivially reusable and testable.
Container (smart/stateful) component, owns state, fetches, orchestrates, and passes data to presentational children.
Props, a component's inputs and interface; its contract with parents (SE Rung 5).
Composition, building UI by nesting and passing children/slots, rather than configuring one component with flags.
Control flag prop, a boolean/enum switching a component's internal mode; UI form of control coupling (SE Rung 3).
Lifting state, moving shared state to the lowest common ancestor of its consumers.
Prop drilling, passing data through intermediate components that don't use it; a coupling smell.
Context / global store, mechanisms for sharing state without drilling; powerful but loosen coupling, so used deliberately.

Going Deeper.

What to read next:
The React docs: "Thinking in React," "Sharing State Between Components" (lifting state), and "Passing Props to a Component", framework specific but the structural lessons are universal.
Dan Abramov, "Presentational and Container Components" (and his later note softening it), the origin and the nuance; read both.
Kent C. Dodds, "Prop Drilling" and "Application State Management", the clearest treatment of the drilling/context/global spectrum.

Practice:

Find your largest component. Write its responsibilities as a list (SE Rung 3). If it's more than one, draw the container/presentational split and the new prop contracts on paper before coding. Then find one boolean prop that switches a rendering mode and try to eliminate it with composition, it's the fastest way to feel the difference.

Bridge to Rung 8:

Well structured components keep a codebase changeable, but do they keep it fast, and does "fast" even mean what you think? The next rung separates the two faces of frontend performance: the measurable work (bytes, renders, layout) and the felt experience (responsiveness, progressive reveal), related, but solved with different levers.


Part 12. Perceived Vs Actual Performance.

Perceived vs Actual Performance.
The core mental move: frontend performance has two faces, the measurable work the browser does (bytes, parses, renders, layout) and how fast the interface feels to a human. A technically heavy page can feel instant; a technically light one can feel glacial. Understanding which face you're fighting, and reaching for the right lever, is what separates optimization that ships from optimization that doesn't matter.

Tier: Advanced Lesson handle: For a slow interaction, separate the actual performance levers (bundle size, render cost, blocking work, layout thrashing) from the perceived performance levers (optimistic update, skeleton, prioritizing visible content, deferring offscreen work). Propose one fix from each column and predict its effect on a specific metric, INP, LCP, or FID.

Intuition.

You optimize a page until Lighthouse is green. A user tries it on a café Wi Fi connection and says "it still feels slow." You check the waterfall, everything downloaded in under a second. What's happening?

The problem is that users don't experience milliseconds; they experience transitions. A blank white screen that resolves after 800 ms feels worse than a skeleton that populates after 1200 ms, even though the second page took longer. A button that doesn't visually react for 200 ms feels broken, even though 200 ms is imperceptibly short for audio. Perception is shaped by feedback, continuity, and causality, not raw duration.

This is why perceived performance and actual performance are two separate disciplines that happen to share some tools. Actual performance is about reducing real work: smaller bundles, fewer renders, tasks that don't block the main thread (Rung 3), layout that doesn't thrash the pipeline (Rung 2). Perceived performance is about designing the waiting experience: skeletons, progressive reveal, optimistic updates, prioritizing the pixels the user is looking at right now.

They interact, you can't skeleton your way past a 10 MB bundle forever, but they're solved with different levers, measured with different instruments, and felt in different ways. Conflating them leads to either wasted optimization work ("I shaved 200 ms off parsing but nobody noticed") or band aids that hide real problems ("we added a spinner and called it done").

What's Actually Happening.

The render/paint timeline from the user's eyes.

When a user loads a page or triggers a transition, they aren't watching a performance trace. They're watching for signals: is anything happening? Is it the thing I asked for? Can I use it yet? These moments map roughly to the metrics that field data captures:
First Contentful Paint (FCP), something appeared. The blank screen period ended.
Largest Contentful Paint (LCP), the main content (a hero image, the article body, the list heading) is rendered. The page represents itself. This is the first moment perception shifts from "loading" to "here."
Interaction to Next Paint (INP), when the user taps or clicks, how long until the screen visibly responds? This is the felt responsiveness of the whole session, not just load.

All three are perception metrics. They don't care how much work your server did; they care about when a human sees something meaningful. The render pipeline from Rung 2 is what produces these moments, FCP happens when the first paint completes, LCP when the largest element is painted, INP when a user driven frame finally commits. Main thread blocking (Rung 3) directly delays all of them: a 500 ms JavaScript task during load delays LCP by 500 ms; a 300 ms event handler delays INP by 300 ms.

The RAIL model: thinking in user centered windows.

RAIL (Response, Animation, Idle, Load) is a mental model for framing performance budgets around what users can perceive, not around what's fast for a computer:
Response, user input (tap, click, keypress) should produce visible feedback within 100 ms before the interaction feels disconnected. This is the INP window.
Animation, each frame of a scroll or transition should complete within 16 ms (60 fps) to feel fluid. Going over means jank, which feels like the UI is fighting back.
Idle, when nothing is happening, the browser has idle time; use it for deferred work (prefetching, lazy initialization) in small chunks, not in one blocking burst.
Load, deliver enough content that the page is usable within the first few seconds; prioritize the critical path over everything else.

RAIL reframes "how fast is it?" as "fast enough for which human moment?", which prevents both over optimization (polishing a rarely visited path) and under optimization (ignoring a 2 second INP because the LCP is fine).

Loading strategy: skeletons, progressive rendering, streaming.

The single highest leverage perceived performance move at load time is controlling what the user sees while content is arriving, not just after it arrives.
Skeleton screens replace the blank white period with a structural placeholder that matches the shape of the final content. The user sees the page's skeleton immediately; content fills in. Crucially, they convey progress and structure, "something is loading here", rather than an indefinite spinner that conveys only "wait." Skeletons feel faster even when total load time is identical.
Progressive rendering delivers content in priority order, above the fold content first, below the fold and secondary content deferred. On the server side, this is streaming HTML: the server sends the shell (navigation, above fold layout) before expensive data queries complete, so the browser can paint and parse early. On the client side, it means avoiding a "render nothing until everything is ready" model in favor of showing partial data as it arrives.
Streaming (server side) pairs directly with Rung 6's server state model: instead of one round trip that blocks on the slowest query, you stream partial results. The user sees critical content in 200 ms and secondary content in 800 ms, rather than everything in 800 ms.

None of these reduce actual bytes or actual work. They redistribute when the user sees results, and that redistribution is often worth more to perceived speed than shaving 100 ms off total load time.

Optimistic UI: making causality feel instant.

Optimistic UI (introduced in Rung 6's server state model) is the most powerful perceived performance lever for interactions, not just loads. The pattern: apply the user's action to local state immediately, as if the server already confirmed it, and sync with the server in the background. If the server succeeds (the common case), the user never waited. If it fails, roll back and surface an error.

From the user's perspective, the interface responded instantly to their input. The actual network round trip happened, but they didn't feel it, because the UI committed its response on the near side of the network boundary. This is why some apps feel snappy despite slower network conditions, they've moved perception ahead of truth, deliberately and with a fallback.

The mental model: for any mutation, ask "what would the confirmed state look like?" and apply it speculatively. The cost is rollback complexity; the benefit is that every user on every network feels a near zero INP for that interaction.

The user's felt response happens before the network round trip resolves; rollback only shows up on the failure path.

Perceived latency tricks: feedback, continuity, and causality.

Beyond skeletons and optimistic updates, several lower effort moves exploit how human perception works:
Instant visual feedback on input: a button that visually depresses on mousedown, before any work starts, closes the "did it register?" loop. A 50 ms visual ack feels faster than a 50 ms processing delay with no feedback.
Prioritizing the viewport: defer loading, rendering, and hydrating anything the user can't see right now. Images below the fold, tabs that aren't active, panels that are collapsed, all of these can wait. The user's attention is above the fold; serve it first.
Transition continuity: animated transitions between states (adding an item to a list, expanding an accordion) give the eye something to follow, reducing the jarring snap of instant state changes. A 150 ms ease feels smoother than an instant repaint even though it takes longer.
Progress over completion: a progress bar that moves, even if the rate is estimated, feels faster than an indefinite spinner. Showing partial results as they arrive feels faster than blocking on the complete set.

When actual performance is the real culprit.

Perceived performance tricks have limits. When the actual work is large enough, no amount of skeleton design covers it:
Large JavaScript bundles: parsing and compiling JS happens on the main thread (Rung 3). A 2 MB uncompressed bundle can block the thread for hundreds of milliseconds before any user code runs, no skeleton or streaming can hide that. The fix is real: code splitting (load only the JS needed for the current view), tree shaking (remove unused code), and deferring non critical scripts.
Long tasks: any synchronous JS task over 50 ms that runs on the main thread directly delays INP. A click handler that synchronously processes a large array, or a render pass that recomputes a massive tree, blocks input from being acknowledged. The fix: break work into smaller chunks (yielding back to the event loop between them), offload to a Web Worker, or defer with requestIdleCallback.
Layout thrashing: repeatedly reading layout properties (offsetWidth, getBoundingClientRect) and writing style in alternating synchronous calls forces the browser to flush and recalculate layout between each read, Rung 2's pipeline re triggered in a tight loop. This tanks frame rate, causing real jank that no skeleton can address.
Bundle and resource sequencing: if your critical CSS is blocked by a slow font, or your LCP image is discovered late in the waterfall because it's in a CSS background image rather than an, these are actual loading order problems that only structural fixes resolve.

The discipline is to reach for actual performance fixes when the root problem is too much work, and perceived performance design when the root problem is feedback timing. Applying skeletons to a page that blocks the main thread for 2 seconds treats the symptom; reducing the long task treats the cause.

Measuring both: lab vs field, and the felt metrics.

Lab tools (Lighthouse, Chrome DevTools Performance panel, WebPageTest) run in controlled conditions and give you flame charts, waterfall diagrams, and scripted metric scores. They're invaluable for diagnosing what is happening, finding the long task, identifying the render blocking resource, profiling the slow component tree. They're synthetic: real users on real networks in real contexts will differ.

Field data (Core Web Vitals via Chrome User Experience Report, Real User Monitoring) captures what your actual users experienced. LCP, INP, and CLS in the field reflect real network conditions, real devices, and real interaction patterns. Field data tells you whether a problem exists; lab tools tell you why.

The discipline is to use both:
Field data sets the priority: if INP is poor in the 75th percentile of your user base, that's the thing to fix, regardless of what your laptop's Lighthouse run says.
Lab tools diagnose the cause and verify fixes: profile the interaction that's causing the poor INP, find the long task or forced layout, fix it, confirm it's gone.

The "felt metrics", LCP, INP, CLS, are useful precisely because they're defined around human perception thresholds. LCP above 2.5 s crosses into "feels slow to load." INP above 200 ms crosses into "feels unresponsive." CLS above 0.1 crosses into "layout is jumping around on me." These aren't arbitrary numbers; they're where field research showed user satisfaction dropping. They are the right success criteria for this rung.

The Workflow (copy this).

To diagnose and improve performance on a screen or interaction:

Step 1: Separate perceived from actual. Name the symptom ("it feels slow to load," "clicking feels laggy," "the layout jumps"). Decide which face of performance this is before reaching for a tool.

Step 2: Measure field data first. Check CWV field data (CrUX, RUM) to confirm there's a real problem and identify which metric is poor, LCP, INP, or CLS. This prevents optimizing the wrong thing.

Step 3: Profile in the lab. Use DevTools Performance panel (or Lighthouse) to find the cause. For poor LCP: find the waterfall, identify the render blocking resources, find when the LCP element is fetched and painted. For poor INP: record the interaction, find the long task in the flame chart. For CLS: find which element shifts and when.

Step 4: Apply the right lever. Actual performance problems (long tasks, large bundles, layout thrash) need structural fixes, code split, yield, batch DOM reads/writes. Perceived performance problems (blank screen, slow feedback, jarring transitions) need design fixes, skeleton, optimistic update, instant visual ack, prioritize viewport.

Step 5: Verify the fix in both lab and field. Confirm the specific metric improved in a lab run. Then wait for field data (or a staged rollout) to confirm real user improvement. A lab improvement that doesn't appear in field data means the actual user condition differs from your test.

The branch at "root cause" is the whole discipline, same poor metric, two different families of fix.

Produce the Artifact.

The artifact is a performance diagnosis split, separating actual performance from perceived performance levers for a concrete interaction.

Scenario: A social app's feed page. Users report it "feels slow and janky." Initial investigation surfaces a 900 ms LCP, occasional layout jumps as images load, and a noticeably laggy Like button (tapping it takes 300 ms to visually respond).

Actual performance column (measurable work):
The feed's JavaScript bundle is 1.1 MB uncompressed, it's the same bundle as the entire app, loaded unconditionally. Splitting the bundle so the feed loads only its own code reduces parse/compile time and improves FCP and LCP directly.
The Like button's tap handler synchronously re renders the entire feed list to update one item's like count, a long task ( 280 ms) that blocks INP. Fixing: update only the affected item (targeted mutation, Rung 5 reconciliation), reducing the task to 15 ms. INP drops from 300 ms to 20 ms.
Feed images have no width/height attributes, so the browser doesn't know their dimensions before they load, they shift layout as they arrive, causing CLS. Fix: add explicit dimensions so space is reserved.

Perceived performance column (felt experience):
The feed renders nothing until all posts are fetched ( 700 ms). Replace with a skeleton that shows placeholder post shapes immediately. LCP time (actual) hasn't changed, but FCP drops to 100 ms and the "blank screen" period disappears. Users stop reporting "it feels slow to load."
The Like button waits for server confirmation before updating the count. Apply optimistic UI (Rung 6): immediately increment the count and toggle the heart on tap; revert on failure. The interaction now feels instantaneous even though the network round trip still takes 200 ms.
Images pop in fully formed, causing a visual jar. Add a CSS fade in on image load: the content arrives at the same time, but the transition gives the eye continuity.

Predicted metric outcomes:
Bundle split + targeted re render: INP 300 ms becomes 20 ms (actual fix, field INP improves).
Image dimensions: CLS 0.18 becomes 0.01 (actual fix).
Skeleton: FCP improves; user reported "feels slow to load" drops (perceived fix, total LCP bytes unchanged).
Optimistic Like: user reported "laggy button" disappears (perceived fix, INP for this interaction was already fixed; this is feedback timing).

The key insight: The Like button had both an actual performance problem (280 ms long task) and a perceived performance problem (no instant feedback). Fixing only the optimistic UI would have removed the perception of lag while hiding the remaining 280 ms main thread block, fine for this button but a budget leak that would compound. Fixing only the long task would have made the interaction technically fast but still feel slow without immediate visual feedback. Both fixes were necessary, from different columns.

Removing the 280ms full re render (actual fix) and adding the optimistic toggle (perceived fix) both had to happen, the button was slow for two unrelated reasons.

Pitfalls.

Pitfall 1: Skeletons over structural problems.

Adding skeleton screens to a page that blocks the main thread for 1.5 seconds before rendering doesn't fix the block, it just hides the blank screen for the first 100 ms before the block begins. Skeletons are a perceived performance tool; they don't reduce actual work. When LCP or INP is poor in field data, profile for long tasks and render blocking resources before reaching for skeleton design.

Pitfall 2: Optimizing the lab, ignoring the field.

A Lighthouse score is a snapshot on a fast machine with a throttled network simulation. Real users are on low end Android devices, cellular networks, and browser versions you don't test. Field data (CWV, RUM) is the ground truth. Optimizing Lighthouse without checking whether field metrics improve is optimizing for the wrong audience.

Pitfall 3: Optimistic UI without rollback.

Applying optimistic updates (Rung 6) without handling server errors leaves users in a false state. The count shows 42 likes; the server rejected the request; the actual count is 41. The UI never corrected. Optimistic UI requires an explicit rollback path and, for mutations with meaningful failure modes, error surfacing. The perceived performance win is real only when the common path works and the failure path recovers.

Pitfall 4: Animating the wrong properties.

Adding CSS transitions to improve continuity is a perceived performance move, but animating layout triggering properties (width, height, margin, padding) forces the pipeline through layout and paint on every frame (Rung 2), the animation creates actual jank. Animate only transform and opacity; these run on the compositor thread and don't trigger layout or paint.

Pitfall 5: Deferring too aggressively.

Lazy loading and deferring offscreen content is correct, but over application defers content the user scrolls to immediately, causing a visible pop in on fast scroll. The discipline: defer what is genuinely out of viewport at load time, but pre fetch or eager load content that's one viewport height away. Intersection Observer with a generous rootMargin is the standard tool.

Pitfall 6: Treating INP and FID as the same metric.

First Input Delay (FID) measured only the delay before the first interaction on a page was processed. INP (Interaction to Next Paint) measures the worst case interaction latency across the entire page session. A page with a fast first click but a sluggish click after heavy data loads will score well on FID and poorly on INP. INP replaced FID in Core Web Vitals because it better captures the sustained responsiveness users actually feel.

Terms Used.
Perceived performance, how fast an interface feels to a user; shaped by feedback, continuity, and progressive reveal, not just raw duration.
Actual performance, measurable browser work: bytes downloaded, JS parsed and executed, render pipeline stages triggered, main thread time used.
LCP (Largest Contentful Paint), when the main content element is rendered; the primary measure of load time perception.
INP (Interaction to Next Paint), time from user input to the next visual frame; the primary measure of interaction responsiveness across a session.
CLS (Cumulative Layout Shift), unexpected layout movement during load or interaction; measured as a score from 0 (stable) to higher values (unstable).
RAIL, a user centered performance model: Response ( 100 ms), Animation ( 16 ms/frame), Idle (deferred work), Load (usable quickly).
Core Web Vitals (CWV), Google's field data metrics (LCP, INP, CLS) that define "good" user experience thresholds for the web.
Skeleton screen, a structural placeholder rendered before content arrives, matching the shape of the eventual content; reduces perceived blank screen time.
Progressive rendering, delivering content in priority order (above fold first, secondary content deferred) rather than blocking on all content.
Optimistic UI, applying a mutation's expected result to local state immediately, before server confirmation; rolling back on failure (see Rung 6).
Long task, any synchronous JS task exceeding 50 ms on the main thread; blocks input handling and delays INP.
Layout thrashing, repeatedly alternating between reading layout properties and writing style, forcing the browser to flush layout on each read (see Rung 2).
Lab data, synthetic performance measurements (Lighthouse, DevTools) in controlled conditions; good for diagnosis.
Field data, real user measurements (CrUX, RUM); the ground truth for whether users experience a problem.
Code splitting, breaking a bundle into smaller chunks loaded on demand, so the critical path doesn't pay for all code upfront.

Going Deeper.

What to read next:
web.dev/performance, Google's canonical reference for Core Web Vitals; the LCP, INP, and CLS explainers are each precise and concise.
Philip Walton, "Defining the Core Web Vitals thresholds", explains why the 2.5 s / 200 ms / 0.1 numbers exist; grounds them in field research.
Jake Archibald, "In The Loop" (JSConf Asia 2018, available on YouTube), the clearest visual explanation of the event loop, task scheduling, and why main thread blocking kills INP; connects directly to Rung 3.
"The Illusion of Speed" (various UX research), surveys the perception studies behind skeleton screens, progress indicators, and optimistic UI; explains why the tricks work.

Practice:

Open Chrome DevTools on a page you own or use daily. Open the Performance panel and record a page load. Find the LCP event marker, what element is it, and when is it painted? Find the longest task in the flame chart, what is it, and does it overlap with user interaction? Now, separately, enable Network throttling (Slow 3G) and reload, watch FCP and note the blank screen period. Sketch one actual fix (reduce that long task or split its bundle) and one perceived fix (what would you show in that blank screen period?). This is the core diagnostic loop; practice it until it's fluent.

Bridge to Rung 9:

Performance is largely about what the browser renders and when, but there's a contract that governs how what gets rendered should behave for everyone, including users who navigate by keyboard or screen reader. The next rung is accessibility: honoring the platform's built in semantics so that a fast, well structured UI is also one everyone can operate.


Part 13. Accessibility And The Platform Contract.

Accessibility and the Platform Contract.
The core mental move: the browser hands you accessibility for free when you honor the platform's contract, use the right element, preserve keyboard operability, convey state through semantics. You don't build accessibility into a UI; you stop breaking what the platform already provides.

Tier: Expert Lesson handle: Take a custom control built from s (e.g., a fake dropdown or toggle). List every part of the platform contract it broke (focusability, keyboard operation, role/state announcement, label association). Rebuild it on the right native elements or ARIA so it works by keyboard and screen reader, and note what you got "for free" by honoring the platform.

Intuition.

The browser is not a blank canvas. Every native HTML element comes pre loaded with behavior: a is focusable by default, fires a click event on Enter and Space, announces itself as a button to assistive technology, and works with no mouse present. A associated with an gives the input an accessible name and widens the click target, for free. An with an href is keyboard reachable and signals "this goes somewhere" to a screen reader. You didn't write any of that. The platform provides it because those elements carry semantic meaning, a contract between the markup, the browser, and any assistive technology that interacts with the page.

Accessibility is mostly the discipline of not breaking that contract. When you reach for a where a belongs, you forfeit focus management, keyboard events, and semantic role in one stroke, and you have to buy them back manually, expensively, and incompletely. When you hide meaningful text behind a CSS class and forget to give an icon button a label, you've severed the connection between what sighted users see and what the accessibility tree exposes. When you open a modal and forget to move focus into it, keyboard and screen reader users are still "standing outside the door."

This rung is expert level not because the APIs are arcane but because doing it well requires understanding the platform's machinery deeply enough to recognize when an abstraction is quietly breaking a contract. A framework component that renders a instead of a real, a CSS in JS library that purges a visually hidden class it didn't recognize, a virtualized list that removes off screen nodes from the DOM and strands a screen reader mid navigation, none of these surface as obvious visual bugs. Catching them requires knowing what the platform was supposed to provide and noticing it's gone.

Accessibility is also, practically, what forces you to think precisely about what a component is. "It looks like a button" is not a specification. "It is a button, focusable, activatable by keyboard, labeled, announcing its pressed state" is.

What's Actually Happening.

The accessibility tree.

When the browser parses HTML, it builds two parallel trees: the DOM (the rendering tree) and the accessibility tree, a filtered, semantic representation of the page that assistive technology (screen readers, switch controls, voice control software) reads from. The accessibility tree is not the DOM. It strips presentational nodes and surfaces roles, names, states, and properties for each meaningful element.
Role, what the element is: button, link, checkbox, dialog, navigation landmark. Comes from the HTML tag itself (implicit ARIA role) or from an explicit role attribute.
Name, what the element is called: the text a screen reader announces. Computed from the element's content, a, or.
State, what condition it's currently in: checked, expanded, disabled, selected, pressed. Must be kept in sync with visual state or users of assistive technology and sighted users see different things.
Properties, relationships and metadata: (extended description), (which element this controls), (logical ownership beyond DOM order).

The accessibility tree is what WCAG (Web Content Accessibility Guidelines) operates on. When WCAG 2.x says elements must have an accessible name or that state changes must be programmatically determinable, it means they must appear correctly in this tree. Browsers expose the accessibility tree through platform accessibility APIs (on macOS, Windows, Linux) which screen readers then consume. You don't address screen readers directly, you address the tree, and the reader consumes the tree.

Semantic HTML: the contract's foundation.

Native HTML elements carry implicit ARIA roles that are built into the browser. implies, focusability, and keyboard activation on Enter/Space. implies. implies. implies with a native checked state. These are not conventions, they're part of the HTML specification and browsers implement them.

Using semantic HTML means the browser fills in the accessibility tree correctly without any extra work. Using and for everything (div soup) produces a flat, role less accessibility tree. The elements exist in the DOM; they're invisible in the accessibility tree. From a screen reader's perspective, div soup is a blank page punctuated by raw text fragments.

The hierarchy of preference: native HTML element first. If the native element does the job, use it, it costs nothing and the platform maintains it. Custom controls via ARIA are the last resort, not the first move.

The keyboard as a first class input.

The keyboard is not a fallback for users who "can't use a mouse." It is the primary input for users with motor disabilities, for power users, for voice control software that moves focus to trigger actions, and for automated testing tools. WCAG's Success Criterion 2.1.1 (Keyboard) requires that all functionality be operable by keyboard without requiring specific timings.

Native interactive elements are keyboard operable by default: Tab cycles focus through them, Enter activates links and submits forms, Space activates buttons and checkboxes, arrow keys move within groups (radio buttons, select menus, tab lists). When you replace native elements with custom ones, you buy back this behavior yourself, to make the element focusable, keydown listeners for Enter/Space/arrow handling, and you must match the ARIA authoring practices pattern for that widget type (the WAI ARIA Authoring Practices Guide specifies expected keyboard behavior for every widget pattern).

The rule: if a user can activate it with a mouse, they must be able to activate it with a keyboard. If they can navigate to it visually, they must be able to navigate to it with Tab or arrow keys.

Focus management.

Focus management is what you do when the page's interactive surface changes, a modal opens, a route navigates, a panel expands, and you must guide keyboard and screen reader users to the right place.

Without focus management: a user activates a "Delete" button, a confirmation dialog appears visually, but focus is still on the (now stale) button underneath the overlay. The user has no way to reach the dialog by keyboard. Tab takes them to the next thing behind the modal. For sighted keyboard users this is confusing; for screen reader users it can make the dialog entirely inaccessible.

With focus management: when a modal opens, move focus to the first interactive element inside it (or to the dialog container itself). Trap Tab and Shift+Tab within the modal while it's open. When it closes, return focus to the trigger element that opened it.

The same pattern applies to: route changes (move focus to the new page's heading or a skip nav target), inline expansions (move focus to the newly visible content), toast notifications (either announce via a live region or focus the message). The question to ask at every UI state change: "where is a keyboard user's focus right now, and is that still the right place?"

Without the explicit "move focus" step, focus stays on the now hidden trigger and Tab carries the user past the dialog entirely.

ARIA as a last resort, and a promise.

ARIA (Accessible Rich Internet Applications) is a specification that lets you annotate the accessibility tree explicitly: role, attributes for state and properties. It exists to cover cases the native HTML vocabulary doesn't handle, complex widgets like date pickers, comboboxes, tree views, and data grids that have no native HTML equivalent.

The first rule of ARIA is: do not use ARIA if a native HTML element or attribute already provides the semantics you need. beats unconditionally. Not because ARIA is wrong but because every attribute you write is a promise you must keep: if you declare you must implement checkbox keyboard behavior; if you write you must toggle it to when the element expands; if you write you own the accessible name and must keep it accurate. Native elements fulfill their own promises automatically; ARIA ones don't. Stale ARIA is actively misleading, it is worse than no ARIA, because the accessibility tree now contains a lie.

When ARIA is warranted, it is powerful. regions let you announce dynamic content (status messages, validation errors, loading completions) to screen readers without moving focus. links a control to its extended description. and express relationships the DOM structure can't capture. But they remain tools of last resort for semantic gaps, not a substitute for reaching for the right element first.

Accessible names.

Every interactive element and every image must have an accessible name, the string the accessibility tree exposes as the element's label. Without it the screen reader announces "button" with no context, or reads the raw URL of an image, or announces nothing at all.

How a name is computed (in priority order, per the ARIA spec's accessible name computation algorithm), points to other element(s) whose text content becomes the name., an explicit string override.
A element associated via for/id or wrapping the control.
The element's own text content (for buttons, links, headings).
A title attribute (unreliable; screen readers handle it inconsistently).
alt text on.

An icon button with no text, no, and no has no accessible name. From the accessibility tree it is "button", indistinguishable from every other nameless button on the page. Naming every control is not optional; it is the minimum bar for accessibility.

The browser stops at the first source it finds, so a higher priority empty attribute silently shadows a lower priority one that would have worked.

How framework abstractions break the contract.

Frameworks and component libraries introduce a layer between the mental model and the DOM, and that layer can quietly sever the platform contract in ways that don't produce visual regressions.

Common patterns that break it:
Rendering a or instead of the right element. A UI library's that renders a gets focusability and role right but misses native form association, default submit behavior inside, and OS level accessibility shortcuts for buttons. A that renders a instead of loses keyboard reachability by default and "open in new tab" affordances.
Synthetic click handlers on non interactive elements. onClick on a fires from mouse click but not from keyboard activation. Sighted mouse users never notice; keyboard users are stranded.
CSS only visibility toggles that leave content in the accessibility tree. and remove elements from the accessibility tree; or do not. A "hidden" tooltip made invisible via opacity is still announced by screen readers.
Virtualized lists that remove off screen DOM nodes. When the nodes a screen reader is navigating are removed from the DOM to save memory, the cursor strands. Accessible virtualization requires careful use of, and to preserve context.
Missing focus traps in modals. React portals render the modal outside the main DOM tree, which doesn't automatically trap focus. The component must implement the trap or use a library that does.

The mental model: every abstraction layer is a place the contract can be silently dropped. Own the contract at each boundary. When you reach for a library component, check what it actually renders and what it exposes to the accessibility tree, not just how it looks.

The Workflow (copy this).

To audit or build a component for platform contract compliance:

Step 1: Name the element's role. What is this, semantically? A button? A link? A checkbox? A region? If the answer is "a div that looks like a button," replace it with the right element before doing anything else.

Step 2: Check focusability and keyboard operation. Can you reach it with Tab? Can you activate it with Enter or Space (or the correct keys for its role)? Can you navigate within it (arrow keys for grouped controls) per the WAI ARIA Authoring Practices pattern for this widget?

Step 3: Verify the accessible name. Inspect the accessibility tree in browser DevTools (Chrome: Accessibility panel; Firefox: Accessibility tab). Does every interactive element and image have a non empty, accurate accessible name? Is it computed from content, label, or aria label, not missing?

Step 4: Audit ARIA for promises kept. For every attribute: is it accurate right now, and is it updated in every state change? A stale or an that doesn't match the visual state is a lie to the accessibility tree.

Step 5: Trace focus through every state change. Walk through the interaction mentally: modal opens becomes where does focus go? Dialog closes becomes where does it return? Route navigates becomes is there a skip nav target or heading to focus? Inline content expands becomes is the new content reachable?

Step 6: Test with the keyboard and with a screen reader. Automated tooling (axe, Lighthouse) catches roughly 30, 40% of accessibility issues; the rest require keyboard only navigation and a screen reader pass (NVDA + Firefox, or VoiceOver + Safari are the most common pairings). What you find by using the interface without a mouse will tell you more than any static analysis.

Each step assumes the ones before it passed, so a div masquerading as a button (Step 1) invalidates everything checked afterward.

Produce the Artifact.

The artifact is a platform contract audit of a div soup custom control, followed by a rebuild.

Before, the div soup toggle:

Contract violations:
No focus: a is not in the tab order. Keyboard users cannot reach it.
No keyboard activation: onclick fires from mouse click; pressing Enter or Space does nothing.
No role: the accessibility tree sees a generic group, not a switch or checkbox.
No state: nothing announces whether the toggle is on or off.
No accessible name: no label, no, no associated. Screen reader announces nothing useful.

After, rebuilt on the platform:

What you got for free:
Focusability, is in the tab order natively.
Keyboard activation, Space toggles a checkbox; Enter submits the enclosing form if present.
Role and state, with tells the accessibility tree this is a toggle switch; the browser maintains in sync with automatically.
Accessible name, the wrapping provides it; clicking the label text also activates the control.
Visual customization still possible, CSS can style the with and build any visual design on top; the semantic contract is preserved underneath.

Where ARIA was genuinely warranted: is an ARIA role layered onto a native checkbox to signal "this is a toggle, not a simple true/false checkbox." The keyboard behavior and state management of the underlying checkbox (checked/indeterminate) still powers it, ARIA adds the semantic nuance, not the behavior.

Pitfalls.

Pitfall 1: Div soup interactive elements.

Using or for interactive controls silently removes them from the tab order, strips their keyboard behavior, and leaves the accessibility tree role less. The fix: use the right native element first. Reach for ARIA only when no native element fits.

Pitfall 2: Stale ARIA state.

An, or that doesn't update when the visual state changes is a lie to the accessibility tree. The fix: treat ARIA state attributes as data, keep them in sync exactly as you keep visual state in sync. They are not annotations; they are part of the rendered output.

Pitfall 3: Unmanaged focus on UI state changes.

Opening a modal, navigating a route, or expanding a panel without moving focus leaves keyboard users stranded in the wrong place. The fix: at every significant UI state change, explicitly route focus to the appropriate target, first interactive element in a dialog, heading of a new page, trigger element when a dialog closes.

Pitfall 4: Accessible name gaps.

Icon buttons, image links, and decorative looking controls with no visible text often have no accessible name. The fix: every interactive element must have a non empty accessible name, via content, or. Audit the accessibility tree in DevTools, not just the visual design.

Pitfall 5: Opacity/transform hiding vs display:none.

Hiding content visually with or while leaving it in the DOM keeps it in the accessibility tree and announced by screen readers. The fix: use or to remove content from both visual rendering and the accessibility tree together; use opacity/transform only for transition animations where the element is also removed from the tab order  and flow.

Pitfall 6: Trusting a component library's defaults.

A library's, or may render the right element or may not, and defaults change between versions. The fix: inspect what the library actually renders to the DOM and the accessibility tree for each component you adopt. Ownership of the contract doesn't transfer to the library; it stays with you.

Pitfall 7: Treating accessibility as a checklist, not a model.

Running an automated axe scan and calling it done misses the majority of real issues. The fix: use automation to catch the obvious violations, then test with keyboard only navigation and a screen reader. The question is not "does the linter pass" but "can a keyboard only user operate this, and does the screen reader tell an accurate story?"

Terms Used.
Accessibility tree, the browser's semantic representation of the page, consumed by assistive technology; parallel to the DOM but filtered to roles, names, states, and properties.
ARIA (Accessible Rich Internet Applications), a W3C specification for annotating the accessibility tree with roles, states, and properties when native HTML semantics are insufficient.
WAI ARIA Authoring Practices Guide (APG), W3C reference that specifies expected keyboard behavior and ARIA patterns for custom widgets (combobox, disclosure, dialog, etc.).
WCAG (Web Content Accessibility Guidelines), the W3C standard that defines accessibility requirements; organized by principle (Perceivable, Operable, Understandable, Robust) and success criteria with A / AA / AAA conformance levels.
Role, what an element is in the accessibility tree (button, checkbox, dialog); comes from the HTML tag or an explicit role attribute.
Accessible name, the string that labels an element in the accessibility tree; computed from content, or.
State, a dynamic property of an element in the accessibility tree (checked, expanded, disabled); must stay in sync with visual state.
Focus management, explicitly routing keyboard focus when the page's interactive surface changes (modal opens/closes, route navigates, panel expands).
Focus trap, confining Tab/Shift+Tab to a bounded region (e.g., an open modal) while it is active, so keyboard users cannot wander behind it.
Live region, an area of the page whose text changes are announced by screen readers without requiring focus to move to it; used for status messages, errors, notifications.
Skip navigation, a visually hidden link at the top of the page that lets keyboard users jump past repeated navigation to the main content.
Div soup, markup that uses non semantic block/inline elements  for interactive controls, producing a role less accessibility tree.

Going Deeper.

What to read next:
MDN, "Accessibility", the reference for individual element semantics, ARIA roles and properties, and keyboard behavior expectations; use it as a lookup table.
W3C WAI ARIA Authoring Practices Guide, the canonical reference for widget keyboard patterns (combobox, dialog, disclosure, tabs, tree, etc.); read the pattern for any custom widget before building it.
WCAG 2.1 Quick Reference, filter to Level AA; the success criteria are more concrete than the full spec and map directly to testable behaviors.
Marcy Sutton, "The Accessibility of Styled System Props" and her testing methodology posts, practical, framework level thinking about where the contract breaks in component systems.

Practice:

Pick any custom component in a codebase you work in, a dropdown, a modal trigger, a tab list. Open Chrome DevTools, navigate to the Accessibility panel, and inspect the accessibility tree for it. Does every interactive element have a role? An accessible name? Does state update when you interact? Then navigate it using only the keyboard. Whatever you can't do by keyboard is a contract violation. Fixing one real component teaches more than reading ten guides.

Bridge to Rung 10:

One component with correct semantics is a start. Rung 10 asks how you make these guarantees hold across a large codebase and many engineers, which is partly a design system problem (encoding the contract once into governed components), partly an architecture problem (choosing rendering strategies that don't strip semantics), and partly a governance problem (shared standards, automated gates, and code review that owns the contract at scale).


Part 14. Scaling A Ui Codebase.

Scaling a UI Codebase.
The core mental move: every lesson below this one gave you a mental model for one layer of the frontend. This rung is about composing them into an architecture, a set of mutually reinforcing decisions about boundaries, state, data flow, design systems, and performance that holds up when the codebase grows from one engineer to many and from one quarter to several years.

Tier: Master Lesson handle: For a non trivial app, write a one page frontend architecture sketch: the rendering strategy and why; the state model (local / shared / server cache / URL) and where each kind lives; the component/design system boundary; and the team ownership seams. Call out one place where two choices could conflict and how you reconciled them.

Intuition.

A frontend that works for one engineer over two weeks and a frontend that works for ten engineers over two years are not the same thing. The code itself, the DOM, the event loop, the render pipeline, obeys the same rules (Rungs 1, 3). Declarative UI, state as truth, reconciliation, all still apply (Rungs 4, 5). But the architecture, the layer of decisions about where things live, who owns what, and how the pieces connect, starts to matter enormously once more people are touching more of it.

The enemy at scale is accidental coupling: state living somewhere that forces unrelated components to re render; data fetching scattered rather than centralized so the same request fires six times; a component so tangled with its siblings that you can't change one without breaking the other; a visual vocabulary so inconsistent that a new screen needs a hundred bespoke decisions instead of snapping to an existing system. Every one of these has a name from earlier rungs, they are coupling and cohesion problems (Rung 7), state placement problems (Rung 4), server state confusion (Rung 6), and performance budget violations (Rung 8). Scaling is not a new set of ideas; it is the cost of not applying the earlier ideas consistently, surfacing gradually as the codebase grows.

The capstone skill is making the earlier models compose: choosing a state architecture that complements your component boundaries, a design system that keeps accessibility (Rung 9) a default rather than an afterthought, a module structure that lets teams work without colliding, and being able to sketch and defend those choices to engineers who disagree.

What's Actually Happening.

Component and module boundaries as team contracts.

At scale, a component boundary is not just a code organization choice, it is a team contract. The surface of a component (its props, its emitted events, its public API) is the interface two people, or two teams, agree across. Well drawn boundaries let one team change the internals of a component without the other team noticing; poorly drawn ones mean no one can change anything without a coordination tax.

The discipline from Rung 7 scales up directly: one clear job per component, props as a stable contract, composition over configuration. At team scale, add one more dimension, ownership. Every component, every module, every feature slice should have a clear owner. Ownerless code becomes everyone's problem and no one's responsibility. Feature based directory structure (grouping files by feature/domain rather than by type, all the, for checkout live under ) enforces ownership implicitly: the seams between feature directories are the seams between teams.

Where state should live, the four quadrant model.

Rung 4 introduced state as the single source of truth, and Rung 6 separated client state from server cache. At scale, the full model has four distinct kinds of state, each with the right home:
Local component state, a form's draft value, whether a tooltip is open, an animation toggle. It lives in the component that owns it, never leaks out (Rung 4's colocate at the lowest owner, Rung 7). Putting local state in a global store is the most common scale time mistake: it creates artificial coupling, causes distant re renders, and pollutes the global namespace with transient UI noise.
Shared client state, genuinely cross cutting UI state: the current user's identity, the active theme, whether a sidebar is collapsed across the whole app. This warrants context or a store, but only this, and only after the sharing need is real, not anticipated.
Server cache, remote data that was fetched and is being held locally (Rung 6). This is not application state; it is a local copy of a remote truth that can go stale and must be invalidated. The library level abstractions (React Query, SWR, RTK Query, or equivalent patterns) manage this correctly. Mixing server cache into a general purpose global store treats remote data like local data and collapses all the loading/error/stale/refetch states into a flat object that can't express them.
URL state, current route, search filters, pagination cursor, active tab. This is state that should survive a page refresh and be shareable as a link. It belongs in the URL, not in a component or a store. Putting URL state in a store creates a second source of truth that constantly drifts from the address bar.

Architectural discipline is assigning each piece of state to exactly one of these quadrants and not drifting across them.

Each piece of state gets assigned to exactly one quadrant, not scattered across them.

Data flow discipline at scale.

Rung 6's lesson was that the async truth living on the server is different from local UI truth. At scale, data flow discipline extends to how that truth moves through the component tree.

The risk is gravity toward the global store: when passing props gets annoying (drilling through four levels), engineers reach for a global store. This is the same reflex that Rung 7 warned against, and at scale it compounds, the store becomes a dumping ground, components start depending on distant state they shouldn't know about, and the data flow graph becomes invisible. No tool tells you that is reading the global cart state because someone wanted to avoid a prop.

The counter discipline: colocate data fetching close to where it's used (server cache queries at the feature level, not hoisted to the root), make data dependencies visible through props or typed context boundaries, and treat the global store as a small, intentional namespace, not a catch all. A useful audit: if you deleted the global store tomorrow, which components would break that shouldn't have needed it? Those are coupling violations to fix.

The design system as architectural leverage.

A design system is not just a visual style guide. At scale it is a performance, accessibility, and consistency multiplier. A well built design system encodes:
Accessibility by default (Rung 9): the in the system already handles focus, keyboard operation, ARIA roles, and contrast. Engineers composing new screens get these for free without thinking about them. Without a system, every new screen re invents (and often breaks) the platform contract.
Performance by default (Rung 8): tokens, shared styles, and composition patterns that avoid layout thrashing and heavy DOM trees are baked in rather than left to each author.
Consistency as a constraint: the design system narrows the decision space. New screens are built from an existing vocabulary, so the combinatorial explosion of one off decisions shrinks. This is the design system's coupling/cohesion benefit: high cohesion within each primitive; low coupling between the system and the features using it (features receive a component's interface, not its implementation).

The critical architectural decision is where the design system boundary sits. System components should be framework agnostic in spirit, independent of any particular feature's data, themeable but not tightly bound to one product's opinion, so they can be reused across features and, eventually, across products. Feature components that use the system are free to be opinionated about their domain; system components cannot be.

Avoiding prop drilling and premature over abstraction.

These are the two failure modes at opposite ends of the same spectrum.

Prop drilling, threading a piece of state through five layers of intermediaries that don't use it, couples those intermediaries to data they shouldn't know about, making every refactor cost more (Rung 7). The fix is lifting state to the right owner, using context for genuinely shared values, or restructuring the component tree so the consumer and the producer are closer.

Premature over abstraction, building a generic, configurable, twelve prop system before you have two concrete use cases, produces the wrong abstraction. Abstractions extracted too early optimized for a set of variations that didn't turn out to be the real ones, and now you're locked into the wrong shape. The rule: duplicate once, extract on the third case, once the right boundary is visible. This is the frontend application of YAGNI, and it is especially important for component primitives in the design system: add to the system what has proven common, not what might someday be needed.

Two failure modes at opposite ends of the same spectrum, with different fixes.

Feature based structure.

At scale, directory structure is architecture. The type based structure that feels natural in small projects (, ) breaks down when ten engineers are adding files: everything related to checkout is scattered across four top level directories, making it hard to see what the feature owns, hard to delete it cleanly, and impossible to assign to a team.

Feature based structure (, etc.) groups by what a file does for the user, not what type of construct it is. Each feature owns its components, its hooks, its local state, and its API queries. Cross feature shared code lives in or the design system. The public API of each feature is intentional, features should not reach into other features' internals. This is the module system version of Rung 7's component boundaries, scaled to the directory level.

Performance budgets as a team contract.

Rung 8 distinguished actual performance (measurable work: bytes, renders, main thread blocking) from perceived performance (how fast it feels). At team scale, performance must become a contract, not an individual effort.

A performance budget, agreed limits on bundle size, LCP, INP, total blocking time, turns performance from "we should care about this " into a build time gate that stops regressions before they ship. This is the team scale consequence of Rung 8's measurement discipline: individual engineers making locally optimal decisions can still accumulate globally catastrophic bundle bloat or render costs if there is no system level enforcement. A budget enforced in CI means a large dependency import fails the build; a render performance regression surfaces in review before it reaches production.

The team contract dimension: performance budgets must be agreed, not unilaterally imposed, because they create constraints on product decisions (a feature that requires a large library costs something real). Making that cost visible and negotiated is an engineering leadership skill, not just a technical one.

Accessibility as a non negotiable default.

Rung 9 established that accessibility is about honoring the platform contract: using the right elements, preserving keyboard operability and focus management, conveying state through semantics. At scale, this is enforced architecturally, not individually.

If accessibility is left to each engineer on each screen, the contract gets broken constantly, not from malice but from pressure and invisibility. The design system is the first enforcement layer: system components that are already accessible mean engineers can't accidentally break the contract when they use them correctly. Automated linting (axe core in CI, eslint plugin jsx a11y) is the second layer: it catches the most common violations before review. Manual testing with a keyboard and a screen reader is the third: it catches the violations automation misses. At team scale, accessibility is a system property, not a per feature checklist, and it is the capstone of Rung 9's lesson that doing it well makes you a more precise engineer, because it demands that you articulate what a component is and what it does, not just how it looks.

The Workflow (copy this).

To architect or audit a UI codebase at scale:

Step 1: Map the state. For every meaningful piece of state in the app, assign it to one quadrant: local component, shared client, server cache, or URL. Anything assigned to the wrong quadrant is a candidate fix.

Step 2: Draw the ownership seams. For each feature domain, name its owner (team or individual). Confirm that the feature's files are co located and that its public API is intentional, other features should depend on its interface, not its internals.

Step 3: Audit the design system boundary. List what's in the system vs. what's feature specific. System components should have no feature dependencies. Feature components should reach for system primitives, not re implement them.

Step 4: Identify data flow violations. Find any global store reads that could be local state or server cache. Find prop drilling chains longer than two hops that could be resolved with context or tree restructuring. Name the coupling each creates.

Step 5: Check the performance budget. Is there an enforced budget? If not, run a Lighthouse/Web Vitals audit and name the largest regressions against target numbers. Assign owners and CI gates.

Step 6: Confirm accessibility defaults. Are system components accessible by construction? Is axe core or equivalent running in CI? Pick one custom control and verify it satisfies the platform contract (keyboard, ARIA, screen reader) from Rung 9.

Produce the Artifact.

The artifact is a one page frontend architecture sketch for a non trivial app. Worked example: an e commerce app with product listing, cart, checkout, and user account.

Rendering strategy: Product listing and product detail pages are statically generated at build time (high SEO value, stable data, cheapest to serve). The cart, checkout, and account pages are client rendered (session specific, not SEO targets, need instant interactivity). A CDN serves the static pages; the client bundles hydrate where needed. The conflict: product detail pages that show real time inventory need a revalidation strategy (ISR or a client side stale while revalidate fetch), the static rendering choice creates a freshness tradeoff, and the reconciliation is an explicit 60 second ISR window plus a client side "low stock " badge that fetches on hydration.

State model:
Local: form drafts in checkout, tooltip open/closed, quantity spinner in cart, each lives at its component, never leaves.
Shared client: current user identity, cart item count badge (UI projection of the cart), context, because it's read by the nav, the cart page, and checkout without a common direct ancestor.
Server cache: product catalog data, user order history, current cart (the authoritative server cart), all managed via a query library (React Query / SWR pattern), with explicit stale times and invalidation triggers (adding an item invalidates the cart query).
URL: search filters, pagination cursor, active category, all in query params so a filtered search is linkable and bookmark able.

Component/design system boundary: A shared package owns Button, Input, Dialog, Badge, Skeleton, all accessible by construction, all framework agnostic in their prop API. Feature components (, ) consume the system and compose domain logic on top. The design system has no imports from feature code; feature code imports freely from the system.

Team ownership seams: Three product teams map to three feature directories: (search + PDP). Shared infrastructure lives in and. Inter team dependencies go through documented interfaces, catalog exports a that cart can use, but cart cannot import from catalog's internals.

The conflict and reconciliation: The cart's shared client state (item count for the badge) and the server cache cart (the authoritative list of items) are related but distinct. Storing the full cart in context (to avoid a fetch in the nav for the badge) would merge server cache into shared client state, the quadrant violation from the state model. The reconciliation: the nav badge reads from the server cache query directly (React Query makes this a lightweight subscriber, not a new fetch), so the count is always the server truth, and no context is needed. One decision, made explicitly, preventing a common drift.

Rejected option: mirror the cart into context for the badge, that would duplicate the server cache as shared client state.

Pitfalls.

Pitfall 1: Everything in the global store.

Reaching for global state by default (to avoid prop drilling) couples distant components, causes unnecessary re renders, and collapses the four state quadrants into one. Fix: assign each piece of state to its correct quadrant; globalize only genuinely cross cutting client state.

Pitfall 2: Server cache treated as application state.

Storing fetched data in a general purpose store loses loading, error, stale, and refetch semantics. The data becomes a flat object that can't express its own freshness. Fix: use a server state library or pattern (React Query, SWR) for all remote data; keep it out of the general store.

Pitfall 3: Type based directory structure at team scale., at the root scatters feature code and makes ownership invisible. Fix: feature based structure with explicit public APIs between features.

Pitfall 4: Design system as a visual only concern.

A system that doesn't encode accessibility and performance defaults forces every engineer to re implement (and often break) those concerns on every screen. Fix: accessibility and performance are first class citizens of system components, not optional audits.

Pitfall 5: Premature abstraction in the design system.

Adding a system component before two real use cases exist usually produces the wrong abstraction. Fix: duplicate once, extract on the third case when the shape is clear (Rung 7's composition over configuration discipline applies to the system itself).

Pitfall 6: Performance budgets as aspirational, not enforced.

A documented budget that doesn't fail CI is a suggestion. Regressions accumulate silently. Fix: enforce budgets as build gates; make the cost of a large dependency import visible at PR time.

Pitfall 7: Accessibility as a late audit.

A screen reader audit done at ship time finds breakage in every custom control. Fix: system components encode the platform contract (Rung 9) by default; automated linting catches common violations in CI; the cost of fixing is near zero when the right element was used from the start.

Terms Used.
Feature based structure, organizing files by product domain rather than construct type; makes ownership explicit.
State quadrants, the four distinct homes for state: local component, shared client, server cache, URL. Each has a different lifecycle and the right mechanism.
Server cache, a local, potentially stale copy of remote truth; distinct from client state and managed with explicit loading/error/stale/invalidation semantics (Rung 6).
Design system, a governed library of primitives encoding the application's visual, accessibility, and performance contracts.
Performance budget, agreed, CI enforced limits on measurable performance metrics (bundle size, LCP, INP, TBT) (Rung 8).
Prop drilling, threading state through intermediate components that don't use it; a coupling smell resolved by restructuring, not by globalizing (Rung 7).
Ownership seam, the boundary between feature directories (and teams); dependencies should cross seams only via intentional, documented interfaces.
Platform contract, the built in accessibility semantics of native elements; the thing a design system honors by construction (Rung 9).
Over abstraction, an extracted primitive built before the real use cases are known; usually the wrong shape, and costly to change.

Going Deeper.

What to read next:
Dan Abramov and the Redux team, "You Might Not Need Redux ", the clearest statement of why reaching for global state prematurely is harmful; still definitive a decade on.
Tanner Linsley's React Query docs, "Practical React Query " series by Dominik Dorfmeister, the canonical treatment of server state as a distinct category with its own semantics.
Addy Osmani, Learning Patterns (patterns.dev), framework agnostic coverage of component patterns, state management patterns, and rendering strategies with tradeoff analysis.
Brad Frost, Atomic Design, the conceptual grounding for design system hierarchy; pairs with the "component/design system boundary " section above.
WCAG 2.2 and the ARIA Authoring Practices Guide, the authoritative reference for what the platform contract actually requires (Rung 9 at scale).

Practice:

Pick a real codebase you work in. Run the six step workflow: map every piece of state to a quadrant, name the owner of each feature directory, find one global store read that could be local or server cache, check whether the design system components are accessible by default, and look up the last Lighthouse score. You will find at least one violation in each category in most production codebases. That is normal, the point is to name them and prioritize the fix, not to achieve a perfect architecture before shipping.

Bridge: this is the top rung

The ladder ends here, but the learning doesn't. Rungs 1, 9 gave you the machinery (DOM, pipeline, event loop), the mental model (state as truth, declarative UI, server state, component design), and the platform contract (performance, accessibility). This rung taught you to compose those models into a defensible architecture. What comes next is judgment, the accumulated feel for which tradeoff matters in this codebase, for this team, at this scale. That judgment is built by doing: sketching architectures, making the wrong call, noticing why it hurt, and correcting. The models are your vocabulary; production is the practice.


Part 15. Debug.

Frontend Fundamentals: Debugging at Staff Level.
Frontend bugs are almost always a story about truth and pixels drifting apart on a single main thread, across an async boundary, with a stale copy hiding somewhere. This is how a staff engineer corners them fast, and, more importantly, how they decide when to stop cornering and start stabilizing.

The concepts ladder taught you the machinery; the tools taught you the instruments. This is the judgment that sits on top: how you move when the UI is doing something it shouldn't and someone is waiting. The throughline from concepts holds here too, a frontend is a projection of state onto a screen (L04), so nearly every bug is one of a few characteristic ways that projection breaks. Learn the taxonomy and half your debugging becomes pattern matching.

How this layer fails.

Frontend has its own failure physiology. These are the modes that recur, specific to this layer, the browser, the main thread, the DOM, the state to pixels projection:

State drift, the master failure. The same fact lives in two places and they disagree (L04): the variable says logged in, the header still shows "Sign in." The UI is a copy of the truth instead of a derivation of it, and the copy went stale. This is the single most common frontend bug, and most others are special cases of it.

Stale closure / captured value bugs. A handler or effect closed over a value from an earlier render and keeps using that frozen snapshot while the world moved on (L03, L05). The count logs forever; the "latest" value is anything but. It's state drift born from JavaScript's closure semantics meeting a re rendering runtime.

Identity and key bugs. The reconciler (L05) reused a DOM node it should have recreated, or recreated one it should have reused, because item identity was wrong, usually array index as key. Symptom: input focus, checkbox state, or animation attaches to the wrong row after a reorder. The data is perfect; the node identity is the bug.

Main thread starvation. Long synchronous JS (L03) blocks rendering and input, the page freezes, clicks queue up and then all fire, the spinner stops spinning because the thread that animates it is busy. Nothing is "broken"; the single thread is simply monopolized.

Pipeline cost jank. A change enters the render pipeline at an expensive stage (L02), animating geometry instead of transform, or layout thrashing in a loop, and blows the 16.7ms frame budget. Visually identical to a cheap version, mechanically far heavier.

Server cache / async truth bugs. The remote truth is stale, arrived out of order, or was conflated with client state (L06): a slow request resolves after a fast one and clobbers newer data; a loading state never clears; optimistic UI and server response fight. Distributed systems problems wearing a UI costume.

Persistent state ghosts. localStorage, a cookie, an IndexedDB row, or a service worker cache holds state that outlives the code's assumptions, stale token, cached old bundle, offline data that never invalidated. The code is correct for the state it expects; the browser handed it state from last week.

Platform contract breaks. A control built from s (L09) looks right and works with a mouse but is invisible to keyboard and screen reader. It "works" for everyone who tests the way it broke.

Environment shear bugs. It works on your machine and fails on theirs because something differs, device pixel ratio, viewport, a slow network exposing a race that a fast one hid, a browser engine's quirk, an ad blocker eating a request. The code is identical; the substrate isn't.

The triage sequence.

The first fifteen minutes decide whether you spend an hour or a day. Move in this order, and the order is not arbitrary, each step either localizes the fault or rules out a whole class, cheapest and highest yield first.

First: reproduce it deterministically, and read the console. You cannot fix what you can't trigger on command. Nail down the exact steps, state, and environment that make it happen, and the ones that don't, because the difference is a clue. While you're there, read the Console top to bottom: the first error often is the whole diagnosis, and a framework warning (L05) may hand you the answer for free. Why first: an intermittent bug you can't reproduce is a research project, not a debugging session, and everything downstream assumes you can re trigger at will.

Second: classify the symptom into the taxonomy. Is this wrong pixels (layout/style), wrong data (state or server), wrong timing (jank/freeze/race), or wrong for some users (environment/persistent state)? This single classification decides which instrument you open (tools, Choosing under pressure) and prevents the junior mistake of opening whichever panel is already visible. Why second: it costs thirty seconds and saves you from debugging the network when the bug is in the cache.

Third: locate the boundary, is truth wrong, or is its projection wrong? This is the frontend master question. Check the source state directly (framework devtools, or log the authoritative value): is the underlying data correct? If the state is right but the screen is wrong, the bug is in the projection, reconciliation, rendering, CSS (L02, L05). If the state itself is wrong, the bug is upstream, in your logic, a stale closure, or the server (L04, L06), and no amount of staring at the DOM will help. Why third, and why it matters most: half of all frontend debugging time is wasted on the wrong side of this line, people fix the render when the state was rotten, or rewrite the logic when the data was fine and only the display drifted.

Only after these three do you dive. The dive is cheap once you know which side of the projection and which class of failure you're in; expensive and aimless before.

Localizing the fault.

The core skill is bisection, cutting the search space in half with each probe. Frontend gives you specific cuts most engineers never learn to make:

Cut on the state/projection boundary. The highest value bisection in the whole domain (triage step three). One probe, read the source state, tells you whether the entire bug lives upstream (logic/data) or downstream (render/DOM/CSS). It halves the codebase in one look.

Cut on the network boundary. For any data bug, one look at the raw response (tools, Network) partitions the world: correct bytes on the wire means the client is the culprit; wrong or missing bytes means the bug is server side or in the request. You never debug both sides at once.

Cut in time with the Performance recording. For jank, the flame chart (L02) is a bisection in the time domain: the longest bar is the cost, and its stack tells you what enqueued it. You don't search the code for slowness; the recording points at the line.

Cut by disabling, the binary search on cause. Comment out half the component tree, or half the effects, or toggle off a feature flag, and see if the bug survives. It survives becomes it's in the half you kept. Git bisect does the same across time: the commit that introduced it is found in log n builds, not by reading every diff.

Cut on the environment. Reproduce in a clean profile / incognito. Survives becomes it's in the code. Vanishes becomes it's persistent state or an extension (tools, Application/Storage). Throttle the network: a bug that only appears slow is a race the fast path was hiding.

Cut the tree with binary elimination of nodes. For a mysterious layout or a leak, delete DOM subtrees (or components) by halves in the live Inspector until the symptom flips. The remaining minimal subtree is your repro, often three nodes instead of three hundred.

The discipline underneath all of them: change one thing, observe, keep the half that still fails. Never change two variables between observations, you'll learn nothing from the result.

The hard bugs.

The nightmares, the ones that eat afternoons. Each has a signature and a cornering technique.

The race that only loses sometimes (out of order async). Two requests in flight (L06); the slower one resolves last and overwrites fresher data, or a component unmounts before its fetch returns and writes into the void. Reproduces one time in ten because it depends on network timing. How you corner it: stop trying to catch it live, induce it. Throttle the network hard and add artificial delay to one path so the losing order becomes the reliable order; now the heisenbug is deterministic. The fix is almost always to make responses ignorable, tie each response to the request that asked for it and drop any that's been superseded, so late arrivals can't clobber. Reasoning: you can't fix a race by staring; you fix it by making the bad ordering happen every time, then closing the window.

The stale closure (the value that's frozen in the past). A callback logs or uses a value that's forever the initial one, no matter what the user does (L03, L05). Maddening because the code looks like it reads the current value. How you corner it: log the value together with a render marker and watch it, if the value never updates while renders do, the closure captured an old snapshot. The tell is a handler or effect created once but expected to see fresh state. Reasoning: the bug isn't in your logic, it's in when the function was created and what it captured; make the capture visible and it collapses.

The prod only / hydration bug. Perfect in development, broken in production, or the server rendered markup and the client's first render disagree and the UI flickers or mis wires (L05). Why prod only: minification, different build flags, real latency, or server/client environment differences that dev hides. How you corner it: first make prod legible, source maps (tools, Setup) so the stack trace names real code. Then narrow to what differs between the environments: a value that's different on server vs client (a date, a random id, a browser only API touched during render) is the usual hydration culprit. Reasoning: a bug that only exists in one environment is the diff between environments, find the diff, find the bug.

The leak that grows all day. The tab is fine for an hour, then sluggish, then unusable. A listener, closure, or subscription outlived the element it captured (tools, Memory), so detached DOM nodes pile up. How you corner it: comparative heap snapshots around a should be neutral cycle (open/close, navigate away/back); the objects that survive a cycle they shouldn't, especially detached DOM nodes, are the leak, and their retaining path names the culprit. Reasoning: leaks are invisible in any single moment; only the diff across a cycle reveals what fails to be released.

The layout thrash / jank that isn't your slow code. An interaction stutters even though your logic is trivial (L02). The cost is interleaved DOM writes and layout reads forcing synchronous layout every iteration, or animating a geometry property. How you corner it: record it and read the Performance flame chart, a picket fence of purple Layout bars is thrashing; a full pipeline stack per frame during an animation is a geometry property that should be a transform. Reasoning: the cost is in the browser's work, not your call stack, so reading the code tells you nothing and reading the pipeline tells you everything.

False trails.

Symptoms that reliably point people at the wrong cause. Knowing them saves the hour you'd have spent digging in the empty direction.

"The number/state is wrong, so my calculation is wrong." Usually the calculation is right and the render is stale, a missed re render, a stale closure, or a value derived from an old snapshot (L04). Check whether the source state is correct before you touch the logic; the drift is downstream more often than not.

"It's slow, so the code is heavy." Frequently the code is fine and the browser is doing hidden work, layout thrashing or a geometry animation (L02), or the app is fine and one late starting request stalls first paint (L06). Record before you refactor; the cost is rarely where the code looks heaviest.

"It re renders, so re rendering is the problem." Re renders are usually cheap and correct; the reconciler's whole point is that describing UI often costs little (L05). Chasing render counts can waste a day optimizing work that never mattered. Profile whether the render is actually on the interaction's critical path before you memoize everything.

"It works in incognito, so it's a caching bug in my code." More often it's persistent state or an extension differing between profiles (tools, Application/Storage), a stale service worker, an old token, an ad blocker eating a request. The difference is the environment, not your cache logic.

"It's broken on their machine, so it's their machine." Environment shear is a real cause, but "works on mine" usually means your machine is hiding the bug (fast network masking a race, high end device masking jank), not that theirs is defective. Reproduce under their conditions, throttle, resize, clean profile, before you blame the client.

"The console is clean, so the JavaScript is fine." Silent failures leave no trace (tools, Console blind spot): an unhandled rejection, a correctly computed value that never rendered, a swallowed error. Absence of red is not presence of correctness.

When to stop debugging.

The staff level judgment isn't how to root cause, it's when to stop root causing and stabilize instead. Users hurting now outrank your curiosity about why.

Stop and stabilize when the bleeding outweighs the understanding. If the bug is actively harming users, a broken checkout, a data losing form, a white screen, your job flips from diagnose to mitigate. The order is: stop the harm first, understand later. A staff engineer feels the pull to find the root cause and overrides it when users are down, because a correct root cause an hour from now is worth less than a stopped bleed now.

Reach for the fastest safe mitigation. Roll back the deploy that introduced it (git bisect already told you which one). Toggle off the feature flag. Ship the narrow, ugly guard that stops the crash even though it doesn't explain it. Clear or version the poisoned cache. These are not defeats; choosing the boring reversible fix over the elegant understood one, under fire, is the senior move. The elegant fix comes after, when no one is hurting.

But preserve the evidence while you stabilize, this is the part juniors skip and regret. Before you roll back or clear that stale storage, capture the state: save the failing session's console output and error reports, export the Performance recording or heap snapshot, screenshot the broken DOM, note the exact repro and environment, grab the offending cached payload. A rollback that erases the only reproduction turns a solved tomorrow bug into an unsolvable ghost that returns next month with no trace. The discipline: mitigation and forensics are two hands of the same move, stop the harm and bottle a sample of it, in that order but without dropping either.

Know the difference between mitigated and fixed, and say so. After you roll back, the bug is contained, not resolved, the root cause still lives in the branch. Staff engineers are explicit about this so the team doesn't mistake a quiet dashboard for a solved problem, and so the real fix gets scheduled with the evidence you preserved rather than forgotten because the pain stopped.

The whole judgment compresses to: when users are hurting, the incident is not the time to satisfy your curiosity, stabilize first, preserve a sample, understand after. That inversion of instinct is most of what separates staff level incident work from heroic but costly debugging.

See also.
Tools, the instrument panel this playbook wields.
Concepts ladder, the failure modes here are just the machinery from concepts breaking./debugging/ index.md, the general systematic debugging discipline these frontend techniques specialize./web performance/ index.md, deeper on the jank, budgets, and metrics behind the timing bugs./accessibility/ index.md, the full treatment of the platform contract failures (L09).


Part 16. Tools.

Frontend Fundamentals: Tools.
The staff engineer's instrument panel for the browser: the handful of tools that turn "the UI feels wrong" into "this stage of the pipeline, on this thread, at this millisecond, for this reason." You already understand the machinery from the concepts ladder, this is what you point at it.

A frontend is a projection of state onto a screen (concepts, throughout), and every tool here answers one question: where in that projection did truth and pixels come apart? The DOM tree (L01), the render pipeline (L02), the single main thread (L03), the server cache boundary (L06), the platform contract (L09), each has an instrument that makes its invisible state visible. The junior reaches for whichever panel is already open. The staff engineer reaches for the panel that answers the specific question the symptom is asking, and has the instrumentation already wired in before the symptom appears.

The toolbox at a glance.

Core tools, deeply.

Elements / Inspector.

What it is. A live, editable view of the DOM tree the browser actually built (L01), plus, for the selected node, the cascade of CSS rules and the final computed value of every property.

How a staff engineer actually uses it. Not to "look at the HTML", to settle arguments between your mental model and reality. The DOM in the Inspector is the rendered tree, not your source markup: it reflects what the framework produced, what the browser normalized, and what other scripts mutated. When a style "isn't working," you don't re read your stylesheet; you select the node, read the Computed view to see the value that actually won, and trace which rule set it (and which rules were struck through, i.e. overridden). That collapses a class of bugs, specificity fights, inherited values, a parent's overflow clipping a child, into a ten second read. You also live edit here: toggle a class, nudge a value, force a / state that's impossible to hold by hand, and watch the page respond before you touch source.

One power move. Use the element state forcing (pin, ) to inspect transient UI, dropdowns, tooltips, focus rings, that vanishes the instant you move the mouse to the panel. Now the "disappearing" state holds still while you dissect its computed styles and DOM.

Blind spot. It shows you state, not history. It cannot tell you why the tree looks like this, which script mutated it, in what order, or whether the framework or your code did it. It shows the DOM as of this instant; the sequence that produced it is invisible here.

Console.

What it is. A REPL bound to the page's JavaScript context, plus the sink for everything the app logs, warns, and throws.

How a staff engineer actually uses it. As a probe, not a printf. The tutorial usage is. The staff usage is to treat the Console as live access to the running program: select a node in the Inspector and it's available as a variable in the Console, so you can read its properties, call methods on real objects, and reproduce a suspected bug by poking live state instead of editing and reloading. You read warnings as signal, not noise, a framework's "you did X, expected Y" warning (L05 key warnings, hydration mismatches) is often the whole diagnosis handed to you for free. And you distinguish the first error from its cascade: the console shows errors in order, and the third red line is usually a consequence of the first, so you read top down and fix the root.

One power move. When a value is right sometimes, log the object together with a timestamp and a label rather than the bare value, so the ordering across async boundaries (L03) becomes visible, you're reconstructing the sequence the Inspector can't show you. Grouping and counting utilities turn "it fires too often" from a hunch into a number.

Blind spot. It only knows what you or the framework chose to surface. Silent failures, a promise that rejected with no handler, a state update that was correctly computed but never rendered, leave no console trace. Absence of errors is not evidence of correctness.

Network panel.

What it is. A ledger of every request the page made: URL, method, status, timing waterfall, size, initiator, and the actual response body and headers.

How a staff engineer actually uses it. This is the boundary instrument for the server state problem (L06). When data is wrong or missing, the first question is which side of the network is lying, the server sent bad data, or the client mishandled good data, and the Network panel answers it definitively by showing the raw response. You read the waterfall to see ordering and blocking: a request that didn't start until another finished reveals an accidental dependency (a fetch waiting on a fetch) that's costing you seconds of first paint. You watch the status and the / markers to tell a fresh fetch from a served from cache response, the difference between "stale data" and "wrong endpoint." Throttling to a slow connection here is how you experience the loading and error states (L06) your happy path testing never hits.

One power move. Sort or filter the waterfall to find the request on the critical path to first meaningful content, then ask why it starts as late as it does. Most "slow app" complaints are one late starting, render blocking request, found in thirty seconds here, not a general heaviness.

Blind spot. It shows the transport, not the consumption. It can prove the server returned correct JSON, but it cannot tell you the component then stored it in the wrong place, derived the wrong value from it, or never re rendered. Once the bytes arrive, the Network panel goes dark and the framework devtools take over.

Performance panel.

What it is. A time domain recording of the main thread: a flame chart of what ran when, your JS call stacks, style recalculation, layout, paint, aligned against frames and the 16.7ms budget (L02, L03).

How a staff engineer actually uses it. This is the one tool that makes the single main thread reality (L03) legible. You don't guess which pipeline stage is expensive, you record the janky interaction and read which bars dominate. Long yellow JS bars mean your code is the cost (break it up, defer it). Long purple Layout bars mean geometry churn or layout thrashing (L02). A solid wall of main thread work with no gaps means you're starving rendering and input, the page is frozen because the thread never yields. The staff move is to record the specific slow moment (not "the page in general"), then find the longest bar and ask what enqueued it. Every "it feels slow" becomes "this 340ms task, triggered by this handler, blocked the frame."

One power move. Look for long tasks, uninterrupted main thread blocks over 50ms, and the gaps between input and response. That gap is what the user actually feels (L08, INP). Optimizing a bar the user never waits on is wasted work; the panel shows you which bar is on the interaction's critical path.

Blind spot. It tells you where the time went, not whether the work was necessary. A perfectly profiled render that shouldn't have happened at all (a re render triggered by an unstable prop, L05) looks "fast" per frame while being pure waste. For "should this have run?" you need the framework devtools, not the profiler.

Memory panel.

What it is. Tools for capturing heap snapshots and recording allocation over time, so you can see what objects exist and what's keeping them alive.

How a staff engineer actually uses it. Sparingly and deliberately, for the specific class of bug where a tab degrades the longer it lives, the classic leak. The technique is comparative, not absolute: snapshot, perform a repeatable action that should net allocate nothing (open and close a modal, navigate away and back), snapshot again, and diff. Objects that survive a cycle they shouldn't, detached DOM nodes still referenced by a closure, listeners never removed, an ever growing cache with no eviction, are your leak. You're not reading raw numbers; you're looking for the thing that grows and never shrinks.

One power move. Hunt specifically for detached DOM nodes, nodes removed from the tree but still held in memory by a JS reference. They're the signature of the most common frontend leak (an event handler or closure outliving the element it captured) and the snapshot can filter to them directly.

Blind spot. It's a poor tool for slow, diffuse growth and for anything below the JS heap. Native memory, GPU layer memory from over aggressive layer promotion (L02), and gradual fragmentation don't show up cleanly. It answers "what JS is retained" well and little else.

Application / Storage.

What it is. An inspector for all the persistent client side state the page can touch: cookies, localStorage and sessionStorage, IndexedDB, the Cache Storage, and registered service workers.

How a staff engineer actually uses it. This is where "impossible" bugs get their alibi. When something works in incognito but not in a normal window, or persists across reloads when it shouldn't, or shows a version of the app you deployed over an hour ago, the cause is almost always persistent state this panel exposes: a stale token in localStorage, a cookie scoped wrong, a service worker serving a cached old bundle. You inspect and clear these surgically to bisect: does the bug survive a storage wipe? Does unregistering the service worker fix the "old code" problem? That confirms the layer without guessing.

One power move. When users report "I'm seeing an old version," check for a registered service worker first, a stale service worker cache is the single most common cause of "my deploy didn't reach users," and it's invisible everywhere except here.

Blind spot. It shows the persisted values but not the logic that reads and trusts them. It'll show you the stale token; it won't tell you which code path decided that token was still valid.

Lighthouse / Core Web Vitals.

What it is. An automated audit that loads the page and scores it on user centric metrics, largest contentful paint, interaction latency, layout stability, plus accessibility and best practice checks.

How a staff engineer actually uses it. As a perceived performance compass (L08), not a grade to maximize. The score is a starting coordinate; the value is in the specific metrics and the opportunities list, which point at which felt slowness to fix, a late largest contentful paint means the user stares at near blank pixels (a rendering/critical path problem), a poor cumulative layout shift means content jumps under their thumb (reserve space for it). The staff move is to treat lab scores as directional and confirm against field data (real users, real devices) before declaring victory, because a lab run on a fast machine hides exactly the low end pain the metric exists to catch.

One power move. Run it against a throttled, mid tier mobile profile, not your workstation. The gap between your machine's score and the throttled score is the experience of half your users, and it's the number worth defending in a review.

Blind spot. It measures a load, in a lab, of the paths it happens to exercise. It says almost nothing about the responsiveness of deep interactive flows, and its accessibility audit catches only machine detectable violations, a fraction of the real platform contract surface (L09).

Framework devtools (React, Vue, and kin).

What it is. A component tree inspector for your declarative runtime: it shows the tree of components (not raw DOM), each one's current props and state, and, critically, what re rendered and often why.

How a staff engineer actually uses it. To reason about reconciliation (L05) directly instead of inferring it. When the UI is correct but slow, the question is usually "what re rendered that didn't need to?", and the render highlighting / profiler here answers it by flagging components that re ran and attributing the cause (a changed prop, an unstable reference, a parent re render cascading down). You use it to confirm the identity story: that a list is reusing nodes by stable key rather than recreating them, that a memoized boundary is actually holding. It's the tool that connects the abstract "derive, don't duplicate" discipline (L04) to a concrete, measured re render count.

One power move. Turn on re render highlighting and just use the app. Components that flash on every unrelated interaction are your wasted work map, usually an unstable object/function prop or state living too high in the tree (L07).

Blind spot. It sees your framework's abstraction, so its accuracy stops where the framework's does. Native DOM events, direct DOM mutations by non framework code, and anything below the component model are invisible here, for those you drop back to the Inspector and Performance panel.

The accessibility tree, axe, and a real screen reader.

What it is. Three complementary instruments for the platform contract (L09): the browser's accessibility tree view (what semantics the page exposes to assistive tech), an automated auditor like axe (machine detectable violations), and an actual screen reader (what a non visual user genuinely experiences).

How a staff engineer actually uses it. As a ladder from cheap and partial to expensive and truthful. Axe runs in seconds and catches the unambiguous failures, missing labels, contrast, broken ARIA relationships, so you fix those first and never ship them. The accessibility tree tells you what role, name, and state each control actually exposes, which is how you catch a built control (L09) that looks fine but announces nothing. And then, the move most engineers skip, you close your eyes and drive the real feature by keyboard and screen reader, because only that reveals the experiential failures no auditor can score: a focus order that jumps around, a modal that doesn't trap focus, state changes announced as gibberish or not at all.

One power move. Tab through the entire feature with the mouse untouched. If you can't reach a control, can't tell where focus is, or can't operate it with Enter/Space/arrows, you've broken the contract, and you found it in the one minute it takes to press Tab, long before a user files a complaint.

Blind spot. Automated tools catch perhaps a third of real accessibility problems; a green axe run is a floor, never a ceiling. And the accessibility tree shows exposure, not comprehension, it can't tell you whether the announced experience actually makes sense to someone relying on it. That judgment only comes from using it yourself and from real users.

Choosing under pressure.

The four situations that dominate frontend firefighting, and which instrument to open first, because opening the wrong panel first is how an hour disappears.

"The layout / styling is wrong." Elements/Inspector first, Computed view. Ninety percent of the time the answer is a rule you didn't expect winning the cascade, a parent constraint clipping the child, or a node that isn't the one you think. Confirm the actual computed value before you touch source. Only if the DOM itself is wrong (missing or extra nodes) do you move up to the framework devtools to ask who produced it.

"It's slow / janky." Performance panel first, but record the specific slow moment, not the page at rest. Read the longest bar. If it's JS, your code is the cost (L03); if it's Layout, it's geometry churn or thrashing (L02); if it's a re render that shouldn't exist, jump to framework devtools to find the trigger (L05). Resist the urge to optimize before you've seen the flame chart, you will optimize the wrong thing.

"The data is wrong or missing." Network panel first, to settle which side is lying. Read the raw response. If the server sent correct data, close Network and open framework devtools, the bug is in how the client stored, derived, or rendered it (L04, L06). If the server sent wrong data, or the request never fired, or it came, you're done in the Network panel and the bug is upstream. This split, transport versus consumption, is the single most time saving triage in frontend work.

"It works for me but not for them" / "works in incognito." Application/Storage first. The difference between your session and theirs is almost always persistent client state: a stale service worker serving old code, a leftover token, cached data that survived a deploy. Check for a service worker, inspect storage, and reproduce in a clean profile to bisect.

Setup that pays rent.

The staff move is that the incident is not the time to add instrumentation. When production is on fire, the tools above are read only forensics on whatever evidence already exists, so the real leverage is what you wired in beforehand. Configure these while it's calm:
Source maps in production. Without them, a production stack trace points at minified gibberish and every error is a mystery. With them, the Console and error reports name your real files and lines. This is the highest leverage single setting; do it before you need it, because you cannot retroactively map an error that already happened.
Real user monitoring / field Core Web Vitals. Lighthouse in your browser measures your fast machine. Collecting the same metrics from real users, on real devices and networks, is the only way to know what the product actually feels like and to catch a regression the day it ships instead of the week the complaints arrive (L08).
Client side error tracking with breadcrumbs. An error report that includes the sequence of actions and state changes leading up to the throw turns an unreproducible bug into a readable story. Capturing unhandled promise rejections here closes the Console's biggest blind spot, the silent async failure (L03).
An accessibility auditor in CI. Wire axe (or equivalent) into the test pipeline so the machine detectable platform contract violations (L09) fail the build instead of reaching users. It catches only a fraction, but it catches that fraction every time, for free, forever.
Performance budgets as a build check. A bundle size or metric budget that fails CI when a change crosses it turns "the app got slow over six months", a thousand invisible small regressions, into a visible, blockable event at the moment each one lands.
A framework's strict/development warnings left on in development. The keys warning, the state mutation warning, the hydration mismatch warning (L05) are free diagnoses. Silencing them to quiet the console throws away the cheapest debugging you'll ever get.

The pattern across all six: each one converts a future mystery into a present signal, at a moment when you have the calm to set it up carefully. That is the difference between debugging with instruments and debugging by candlelight.

See also.
Debugging at staff level, the playbook that puts these instruments to work under fire.
Concepts ladder, the machinery every tool here points at./web performance/ index.md, deeper on measuring and budgeting the metrics Lighthouse surfaces./browser rendering pipeline/ index.md, the pipeline the Performance panel makes visible, in full detail./debugging/ index.md, the general debugging discipline these domain tools specialize.


Part 17. Dictionary.

Frontend Fundamentals, Dictionary.
Every term used across the ladder, in plain English. Grouped loosely by where it first appears.

The document (Rung 1).
DOM (Document Object Model), the browser's live, in memory tree of nodes representing the page; mutating it changes what's shown.
Node / element, a single item in the DOM tree (an element like, or text); the unit you create, move, or remove.
Parsing, the browser turning HTML text into the DOM tree (and CSS text into the CSSOM).
innerHTML vs node API, replacing a subtree by re parsing an HTML string vs surgically creating/appending individual nodes (cheaper, preserves untouched nodes).

The render pipeline (Rung 2).
CSSOM, the parsed model of CSS rules the browser combines with the DOM to compute styles.
Layout (reflow), computing the geometry (size/position) of every box; expensive, and re triggered by geometric changes.
Paint, filling in pixels (colors, text, shadows) for the laid out boxes.
Composite, assembling painted layers onto the screen, often on the GPU; transform/opacity changes can be done here alone.
Layout thrashing, forcing repeated layout by interleaving DOM reads and writes in a loop; a common jank cause.
Critical rendering path, the sequence of steps from receiving HTML/CSS/JS to first pixels; optimizing it speeds first paint.

The event loop (Rung 3).
Main thread, the single thread that runs your JS and layout/paint/event handling; if it's busy, the page can't respond or render.
Event loop, the cycle of running a task to completion, draining microtasks, optionally rendering, and repeating.
Task (macrotask), a unit of work like a timer callback or an event handler; one runs fully before the next.
Microtask, a higher priority callback (promise, await continuation) drained completely after each task, before rendering.
Blocking, long synchronous JS that prevents rendering and input until it finishes (the page "freezes").
Async ≠ parallel, async work resumes later on the same thread; it doesn't run simultaneously (that's Web Workers).

State (Rung 4).
Source of truth, the single authoritative copy of a piece of state; everything else derives from it.
Derived state, values computed from source state (a filtered list); should be computed, not stored, to avoid drift.
State drift, bugs from the same fact stored in two places that fall out of sync.
Minimal state, the smallest set of facts from which everything else on screen can be derived.

Declarative UI (Rung 5).
Imperative UI, code that says how to mutate the DOM step by step.
Declarative UI, code that describes what the UI should be for the current state; the runtime computes the mutations.
Reconciliation, the runtime diffing the desired UI against the current DOM and applying only the differences.
Virtual DOM, an in memory description of the desired UI that some frameworks diff to compute minimal real DOM changes.
Key / identity, a stable per item identifier that lets the runtime match items across renders and move (not recreate) nodes.
Re render, recomputing a component's desired output when its state/inputs change.

Data flow (Rung 6).
Server state / server cache, data owned by a server, fetched into the client, that can be stale and needs caching/revalidation.
Client state, ephemeral UI state owned by the client (is a menu open, a form's draft value).
Loading / error / empty states, the non happy UI states every async read can be in.
Optimistic update, updating the UI immediately as if a mutation succeeded, then reconciling with the server result.
Stale while revalidate, showing cached data instantly while refetching fresh data in the background.
Invalidation, marking cached data as out of date so it's refetched.

Components (Rung 7).
Component, the frontend's module: a reusable unit of UI with its own contract (props) and possibly state.
Props, the inputs/interface of a component; its contract with parents.
Container vs presentational, components that own state/orchestrate vs components that purely render what they're given.
Composition, building UI by nesting components and passing children/slots, rather than configuring one component with many flags.
Lifting state, moving shared state up to the lowest common owner of the components that need it.
Prop drilling, passing data through many intermediate components that don't use it; a coupling smell.

Performance (Rung 8).
Actual performance, measurable work: bytes, parse/execute time, render cost, blocking, layout thrashing.
Perceived performance, how fast it feels: responsiveness, progressive reveal, immediate feedback.
Core Web Vitals, Google's user centric metrics: LCP (largest contentful paint), INP (interaction to next paint), CLS (cumulative layout shift).
Code splitting, breaking the JS bundle so only what's needed now is loaded; defers the rest.
Skeleton, a placeholder shaped like the coming content, perceived as faster than a spinner.
Hydration, attaching client JS/behavior to server rendered HTML so it becomes interactive.

Accessibility (Rung 9).
Semantics, the meaning a native element carries (a is a button) that browsers and assistive tech rely on.
Assistive technology (AT), tools like screen readers that consume the page's semantics to convey it non visually.
ARIA, attributes that add roles/states/properties where native semantics are missing; a supplement, not a replacement, for the right element.
Focus management, deliberately controlling which element is focused (e.g., moving focus into an opened dialog).
Keyboard operability, every interactive control usable without a mouse., a user preference that UIs should honor by reducing animation.

Architecture (Rung 10).
Rendering strategy, where/when HTML is produced: client side (CSR), server side (SSR), static (SSG), or streamed.
Design system, a governed library of reusable, consistent, accessible components and tokens shared across teams.
State architecture, the deliberate placement of each kind of state (local, shared, server cache, URL).
URL as state, storing shareable/bookmarkable state (filters, page) in the URL rather than only in memory.
Micro frontends, splitting a frontend into independently deployable pieces owned by different teams.
Conway's Law, systems tend to mirror the communication structure of the teams that build them.
