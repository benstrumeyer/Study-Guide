# Frontend Fundamentals — The Mental Models Beneath the Framework

A frontend is a *projection of state onto a screen that a human can change*. Every idea in this lesson is about controlling that projection — none of it is tied to React, Vue, Svelte, or Angular. These are the ideas the frameworks are built on top of, the ones that stay true when you switch frameworks or when a framework doesn't exist yet. By the end of Level 10 you'll be able to reason from the raw browser (the DOM, the render pipeline, the single-threaded event loop) up through state design, declarative rendering, server data, component architecture, performance, accessibility, and finally full frontend architecture at team scale — and you'll be able to explain *why*, mechanically, not just *what*.

The ten levels build on each other in a strict chain: Level 1 gives you the tree the browser owns; Level 2 explains why touching it costs what it costs; Level 3 explains the single thread everything competes for; Level 4 gives you the discipline (single source of truth) that everything above is built to serve; Level 5 shows how a runtime automates that discipline against the costly tree from Level 1; Level 6 extends state to data that lives on a server; Level 7 organizes components around all of it; Level 8 splits performance into what's actually happening vs. what it feels like; Level 9 is the platform's contract with everyone who isn't using a mouse; Level 10 composes everything into architecture that survives many engineers and years.

## How to use this lesson

Read it top to bottom once for the throughline, then use it as a sparring partner: ask to be quizzed on any level, ask "why" on any claim, or ask for another concrete example of any pitfall. Everything you need — no other file, no external doc — is here.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | See the DOM as the real, mutable, costly tree underneath every UI update |
| 2 | Beginner | Explain the render pipeline (style→layout→paint→composite) and why some changes are cheap and others janky |
| 3 | Novice | Reason exactly about the event loop — why sync JS freezes the UI and async ≠ parallel |
| 4 | Novice | Design state around one source of truth, deriving everything else |
| 5 | Intermediate | Explain declarative UI and reconciliation — keys, identity, why index-as-key breaks |
| 6 | Intermediate | Treat server data as its own kind of state: async, cacheable, stale-able |
| 7 | Advanced | Draw component boundaries — container/presentational, props as contract, composition over configuration |
| 8 | Advanced | Separate actual performance from perceived performance and apply the right lever to each |
| 9 | Expert | Audit and rebuild UI against the platform's built-in accessibility contract |
| 10 | Master | Compose rendering strategy, state architecture, component boundaries, and team ownership into one coherent frontend architecture |

---

## Level 1 — The Document and the DOM

**Capability:** See the DOM as the real, mutable tree underneath every framework, and reason about the cost of touching it.

**Concept cluster:** the DOM as a live tree of nodes; the DOM API (`createElement`, `appendChild`, `textContent`, `querySelector`); the split between "your JS data" and "the DOM" — two things that do *not* sync automatically; the cost asymmetry between `innerHTML =` (rebuild) and surgical node creation (touch only the delta); `DocumentFragment` and batching; node state (focus, scroll, listeners, in-flight animation) that gets destroyed with the node.

### Teaching

When a browser receives HTML, it parses that text into a tree of node objects — the **DOM**. From that instant, the HTML text is irrelevant; the DOM tree *is* the page. Whatever you see is a rendering of that tree, and every visible change — yours, or a framework's — is, underneath, a mutation of that tree. React, Vue, Svelte: all of them are machines for deciding how to mutate this tree on your behalf. They differ in *how they decide*; the thing being decided is always the same set of primitives: create, change, move, remove a node.

The defining tension of frontend work is that your **data** (a JS array, a `count` variable) and the **DOM** (what's on screen) are two separate representations of the same intended truth, and nothing keeps them in sync by default. `count++` in JS changes nothing on screen until you *also* find the relevant text node and update it. Every UI framework's core job is bridging exactly this gap.

Not all DOM touches cost the same. Setting `innerHTML` on a container tells the browser: destroy this entire subtree, re-parse a string, build a fresh subtree — even if 99% of the result is unchanged. This destroys not just visible content but **node state**: focus position, scroll offset, attached listeners, in-flight CSS animations. Creating one node and appending it leaves everything else untouched — the work scales with what changed, not with the whole list. This exact contrast — "rebuild everything" vs. "touch only the delta" — is the single idea the rest of the frontend stack exists to automate (see Level 5's reconciliation, which gets you the convenience of "just describe the whole UI" with the efficiency of "only touch the delta").

You'll rarely write raw DOM code once you're using a framework, but the framework's behavior only makes sense in terms of the tree: why you need a stable `key` on list items (Level 5) is because the runtime is trying to match your data to *existing nodes* and reuse them; why an input loses focus on some re-render is because a node got destroyed and recreated; why a page is janky (Level 2) is because you're forcing expensive tree-and-layout work too often.

**Pitfalls:** treating "View Source" HTML as current truth (inspect the live Elements panel instead); assuming a JS variable change updates the screen by itself; reaching for `innerHTML` for dynamic/untrusted content (rebuilds subtrees *and* opens XSS injection — use `textContent` + the node API instead); appending nodes one-by-one in a tight loop (batch into a `DocumentFragment`); treating DOM updates as free.

**Prove it:** With no framework, render a list from a JS array and add an item on click — first via `innerHTML =` (rebuild), then via creating+appending a single node. Write two sentences on what the browser had to do differently in each case.

---

## Level 2 — The Render Pipeline

**Capability:** Explain how DOM + CSS become pixels, and why different changes cost wildly different amounts.

**Concept cluster:** the pipeline stages — style recalculation → layout (reflow) → paint → composite; which CSS changes enter the pipeline at which stage; the 60fps / ~16.7ms frame budget; why `transform`/`opacity` are compositor-only and therefore cheap; layout thrashing (forced synchronous layout) from interleaving DOM reads and writes; `will-change` / layer promotion and "layer explosion."

### Teaching

Level 1 established that touching the DOM costs something. This level explains *why*, mechanically. Between "the tree changed" and "pixels changed" sits a pipeline: **style** (compute which CSS rules apply to each node), **layout/reflow** (compute the size and position of every box — expensive, because boxes affect each other; one element's geometry change can force recomputing large swaths of the tree), **paint** (fill in the actual pixels — text, colors, shadows), **composite** (assemble painted layers into the final image, often on the GPU, sometimes on a separate compositor thread).

The critical mechanical fact: **a change enters the pipeline at the earliest stage it affects, and everything after that stage must re-run.** Change a `width` → you start at layout → layout, paint, and composite all redo. Change a `background-color` → you start at paint → paint and composite redo, layout is skipped. Change `transform` or `opacity` → you can often start (and end) at composite alone — no layout, no repaint, just the GPU sliding a pre-painted bitmap. That's the entire secret behind "use transform, not top/left, to animate" — it's not folklore, it's "transform is compositor-only, so it skips two expensive stages."

Screens typically refresh 60 times a second, so a frame budget is roughly 16.7ms — and that budget must cover *your JavaScript* (Level 3) *plus* whichever pipeline stages your change triggered. Animate `left`: each frame forces layout (does this displacement move siblings/parents?), then paint, then composite — the whole pipeline, on the main thread, every frame. On a complex page, layout alone can eat the budget, frames get dropped, and you see stutter (jank). Animate `transform: translateX()` instead: the layout system still thinks the element is where it started; the browser promotes the element to its own compositor layer (painted once) and just repositions that layer each frame — trivially within budget, and it survives even a briefly busy main thread, because compositing can run off the main thread entirely.

A particularly nasty self-inflicted pattern is **layout thrashing**: writing a style change, then immediately reading a layout-dependent value (`offsetHeight`, `getBoundingClientRect`) in a loop. The read forces the browser to compute layout synchronously *right now* because it can't return a stale answer — so write-read-write-read in a loop forces a fresh synchronous layout on every iteration. The fix is to batch: do all reads first, then all writes.

**Pitfalls:** animating layout-triggering properties (`top`/`left`/`width`/`height`/`margin`) instead of `transform`/`opacity`; interleaving DOM writes and layout reads in loops; assuming visual simplicity implies cheapness (a tiny dot animated via `left` still forces full layout); slapping `will-change: transform` on everything (layer explosion — memory cost, sometimes net-negative); guessing instead of profiling in the Performance panel.

**Prove it:** Take an animation done via `top`/`left` and rewrite it using `transform: translate`. Describe which pipeline stages each version triggers per frame and why one holds 60fps while the other drops frames.

---

## Level 3 — The Client Event Loop

**Capability:** Predict exact execution ordering of sync code, microtasks, and tasks; explain why long sync work freezes the page; explain why async isn't parallel.

**Concept cluster:** the single main thread running JS + layout + paint + event handling; run-to-completion; the event loop cycle (task → drain microtasks → maybe render → repeat); tasks/macrotasks (timers, DOM events) vs. microtasks (promise reactions, `await` continuations, `queueMicrotask`); why `setTimeout(fn,0)` is slower than a resolved promise; `await` as microtask-scheduling in disguise; concurrency vs. parallelism; Web Workers for true parallelism; chunking/yielding to keep the UI responsive.

### Teaching

The single most consequential fact about the browser as a runtime: **there is one main thread, and it does almost everything** — your JavaScript, layout, paint (Level 2), and event dispatch, all one thing at a time. This explains an enormous amount of otherwise-mysterious behavior. Why does the page freeze during a big `for` loop? Because that loop occupies the only thread that could handle a click, a scroll, or the next paint — and it's busy. Why doesn't `setTimeout(fn, 0)` run `fn` immediately? Because the thread must finish current work first; `fn` waits its turn.

The mechanism governing "whose turn is it" is the **event loop**: (1) take the next **task** (a timer callback, a DOM event, a script) and run it **to completion** — nothing interrupts it, not even to paint a frame; (2) drain the **microtask queue completely** — every promise reaction, every `await` continuation, including new ones enqueued while draining; (3) optionally render; (4) repeat. The ordering rule that falls out: *after current synchronous code finishes, ALL queued microtasks run before ANY task (like a timer) and before the next paint.* Microtasks always jump ahead of timers queued in the same turn — which is why `Promise.resolve().then(fn)` fires before a `setTimeout(fn2, 0)` scheduled at the same moment, a classic "gotcha" that stops being surprising once you see the two-queue model.

`await` is microtask-scheduling in disguise: an `async` function runs synchronously up to its first `await`; there it **suspends and returns control to the caller** (releasing the thread), and the continuation after the `await` is scheduled as a microtask for when the awaited promise settles. This is why two async functions can interleave, and why code after an `await` always runs after the calling code finishes, even if the promise was already resolved.

The deepest point: `fetch`, timers, promises, and `await` give you **concurrency** (multiple things in flight, interleaving) — never **parallelism** (literally simultaneous execution). The network request happens off-thread, but your JS that processes the response — the `.then` — always runs on the *one* main thread, one piece at a time. For true parallelism (CPU-bound work running alongside your main thread) you need **Web Workers**, separate threads.

Every "don't freeze the UI" technique reduces to "give the thread back regularly": chunk a long loop into batches that yield between them (`setTimeout`, `requestIdleCallback`, an `await` yield), or offload CPU-bound work entirely to a Web Worker.

**Pitfalls:** thinking async means parallel (leads to "why does my CPU loop still freeze the UI" confusion — fix: async is concurrency on one thread, only workers give parallelism); long synchronous work on the main thread (chunk-and-yield, or offload); expecting `setTimeout(fn,0)` to run immediately (it's a task behind all microtasks, and clamped to a few ms minimum); a microtask that endlessly enqueues more microtasks (starves tasks and rendering forever — never recurse unboundedly in microtasks); heavy per-frame work in `requestAnimationFrame`/scroll handlers without a budget (throttle/debounce, keep it minimal).

**Prove it:** Predict the exact output order of a snippet mixing `console.log`, `setTimeout(…,0)`, `Promise.resolve().then()`, and an `await`. Run it, reconcile surprises, write the rule you derived for task-vs-microtask ordering. Then find one place a long synchronous loop would jank the UI, and how you'd break it up.

---

## Level 4 — State as the Single Source of Truth

**Capability:** Design around one authoritative copy of every fact, deriving everything else; spot duplicated state as a drift bug waiting to happen.

**Concept cluster:** source state vs. derived state; state drift (the bug class from duplicated facts); minimal state (the smallest set of independent facts that everything else derives from); `UI = f(state)` — the screen as a pure function of state; memoization as the principled exception (caching a derived value, recomputed on input change — not a second source of truth).

### Teaching

Level 1 exposed the tension: your data and your DOM are two things, unsynced by default. This level is the discipline that tames it, and it's the single most important habit in modern UI work: **designate one authoritative copy of each fact — the source of truth — and make everything else on screen a derivation of it.** The number shown isn't a separately-tracked fact; it's derived from `count`. The "3 selected" label isn't tracked; it's computed from which items are selected.

Why this matters so much: the alternative — the same fact stored in two places — produces **state drift**, the single most common and maddening class of UI bug. The cart badge says 2, the list shows 3; you logged out but the avatar still shows; a checkbox is checked but its row isn't highlighted. Every one of these is two copies of one truth that fell out of sync somewhere a code path forgot to update the second copy. Single-source-of-truth makes drift *structurally impossible*: if there's only one copy, there's nothing to drift from.

The operative distinction: **source state** is an independent input you can't compute from anything else you have ("the list of todos," "which filter is picked"). **Derived state** is anything computable from source state ("the filtered todos," "whether select-all should show checked"). The rule: store source state; compute derived state on demand; never store what you can derive. Each stored derivable value is a copy you must remember to keep in lockstep — and the one code path you forget is your next bug. The canonical trap: storing a "select all" checkbox as its own boolean, updated when you click the header checkbox. Click select-all (true), then deselect one row — you update the selections but forget to recompute the boolean, and now the header shows checked while a row is unchecked. Derive it from the selection set instead (compare against the visible list: all selected → checked, none → unchecked, some → the *indeterminate* state a lone boolean can't even represent) and the contradiction becomes impossible.

Finding **minimal state** is a search: for each candidate value, ask "can I compute this from other state I already have?" If yes, it's derived, don't store it. Less stored state means fewer things to keep in sync and a smaller surface for bugs. The ideal the whole stack pushes toward is `UI = f(state)`: the screen is a pure function of source state — same state in, same UI out. You never "update the UI" directly; you update state, and the UI re-derives. This is *exactly why* declarative frameworks exist (Level 5): to automate re-deriving the DOM from state efficiently, a job you could also do by hand, painfully.

One principled exception: performance. If deriving something is expensive and frequent, you may *cache* it — but a cache is explicitly "a copy that must be invalidated when its inputs change," understood as an optimization with a real cost (the invalidation problem). Memoization (recompute only when inputs change) gives you the speed of storing without the drift risk, because the cache is still derived and kept fresh automatically. The bug isn't caching — it's storing a derived value *as if it were itself* a source of truth, updated independently.

**Pitfalls:** storing counts/filtered-lists/labels/flags as independent state instead of deriving them; two pieces of state encoding one fact (`isOpen`+`label`, `items`+`count`, `selectedIds`+`allSelected`); copying a prop into local state and updating them independently (derive from the prop, or lift state so there's one owner — Level 7); caching without invalidation (real memoization recomputes on input change; a manually-maintained copy doesn't); over-minimizing into unreadable derivation chains (name intermediate derivations clearly).

**Prove it:** Take a filtered, sorted list with a "select all" checkbox. Identify the minimal source state and list everything that should be derived. Point out one piece of state that, if duplicated, would be a classic drift bug.

---

## Level 5 — Declarative UI and Reconciliation

**Capability:** Explain what a declarative runtime actually does, why keys/identity matter, and construct a concrete index-as-key bug.

**Concept cluster:** imperative vs. declarative UI; reconciliation (diffing the desired output against current DOM, applying minimal changes); virtual DOM as one reconciliation strategy among several (compiled reactivity, fine-grained signals); key/identity for matching list items across renders; why index-as-key breaks (position ≠ item identity); immutable updates as the mechanism that lets reference-based change detection see a change; re-render vs. re-paint as distinct, separately-costed things.

### Teaching

Level 4 set the goal: `UI = f(state)` — describe the whole UI as a function of state, never touch the DOM by hand. But that goal seems to demand the wasteful option from Level 1: if you re-run `f` and get a whole new description, don't you have to rebuild the whole DOM? The resolution — the central trick of every modern framework — is **reconciliation**. You write the convenient thing (describe the entire UI for the current state); the runtime does the efficient thing (compute the *minimal* set of real DOM mutations that turn the current tree into the described one). You get the rebuild's convenience with the surgical version's efficiency.

**Imperative** code issues commands: find this node, change its text, toggle that class — you specify the *sequence of mutations*, and you must correctly handle every transition between every pair of states (the count of transitions explodes, and missing one drifts the UI). **Declarative** code describes the destination: "for this state, the screen is this" — the runtime is responsible for getting the DOM there. One function of state instead of N² transition handlers.

When state changes, the runtime re-runs your description, producing a new desired tree, then **reconciles**: for each node, is this the same element (update its changed attributes), a new one (create+insert), or gone (remove)? Different frameworks compute the delta differently — React diffs a virtual DOM at render time; Svelte compiles your description into targeted update code ahead of time; Solid/signals track exactly which DOM bits depend on which state — but the *contract* is identical everywhere: declare, and the runtime finds and applies the minimal change.

The crux of reconciliation is **matching**: which old node corresponds to which new description? For fixed structure this is easy (match by position). For **lists** that reorder, insert, or remove, position is ambiguous — `[A,B,C]` → `[B,C]` could mean "A's content changed to B, C removed" or "A removed, B and C kept," and these produce wildly different DOM work *and* treat node state differently. **Keys** solve this: a stable identifier per item tells the runtime "this node corresponds to *this* data item, wherever it moves." With keys, the runtime sees B and C are the same items, shifted, and **moves** their existing nodes — preserving focus, input values, scroll, animation state, everything Level 1 called node state.

**Index-as-key is a bug factory** precisely because it describes position, not identity. Reorder the list or remove an item at the front, and the indices `0,1,2…` stay the same but now point at *different data*. The runtime, trusting the key, reuses the node at position 0 and just rewrites its content — so any node state attached to that position (a checked checkbox, focused input) stays put while the *data* slides through it. Concretely: check the box on "Walk dog" (position 1). Delete "Buy milk" (position 0). By index, position 0's node (unchecked) gets rewritten to "Walk dog"; position 1's node (checked!) gets rewritten to "Pay rent." The check mark just jumped to the wrong item. The fix is `key={item.id}` — a stable, data-intrinsic key that follows the item, not the slot.

"**Derive, don't mutate**" from Level 4 turns out to be a reconciliation requirement, not just hygiene: many runtimes detect "did this change?" by comparing object/array *references*. Mutating in place (`array.push`, `obj.field = y`) keeps the same reference, so the runtime may conclude nothing changed and skip re-rendering — the screen goes stale. Immutable updates (produce a new array/object) give a new reference, which is the signal the runtime needs to notice the change.

Finally: a **re-render is not a re-paint**. "Re-render" means re-running your description function and reconciling — if the new description matches the old, reconciliation produces *zero* DOM mutations. Cheap-ish function call + diff ≠ "the browser repainted" (Level 2). Performance work (Level 8) depends on telling these apart: a wasteful re-render (running the function too often) and an actual DOM/layout cost are different problems with different fixes.

**Pitfalls:** index-as-key on dynamic lists (wrong-row focus/checkbox/input bugs); mutating state in place (reference-based detection skips the update, UI goes stale); reaching directly into the DOM while also driving it declaratively (fights the reconciler — reserve raw DOM access/refs for things outside the framework's model, like focus or measurement); assuming every re-render is expensive DOM work (profile before optimizing); unstable keys (an array position, an edited value, `Math.random()` all break matching the same way index does — keys must be stable across renders for the same logical item).

**Prove it:** For a list that reorders, explain why stable identity lets the runtime move nodes instead of destroying/recreating them, and construct a concrete case where using the array index as key produces a visible bug (a focused input or checkbox attaching to the wrong row).

---

## Level 6 — Data Flow and Server State

**Capability:** Enumerate the full state-space of an async data screen and correctly separate server cache from client state.

**Concept cluster:** server state/server cache vs. client state; the full async state space (idle, loading, success-with-data, success-but-empty, error, refetching, stale-while-revalidate, mutating/optimistic); caching problems (invalidation, consistency across views, coordinating mutations); optimistic updates and rollback; the frontend-as-small-distributed-system framing.

### Teaching

So far state has been local and synchronous — you set it, it's there. But most real apps are *windows onto data that lives somewhere else*, and that changes the problem in three ways local state never faces: it's **asynchronous** (you request it, it arrives later or fails); it can be **stale** (your copy can silently diverge from the server's evolving truth); and it's **shared and authoritative elsewhere** (you don't own it — you borrow a cache of it).

The epidemic mistake is treating server data like a local toggle: fetch once, dump it in a variable, move on. That ignores all three realities and produces apps with no loading states (blank then pop-in), no error handling (eternal spinners), stale data that never refreshes, and code that conflates "is this dropdown open" (genuinely local) with "the user's profile from the server" (a remote cache). The mature model: **client state** is owned by the client, ephemeral, synchronous, disappears on refresh — you own it. **Server state/server cache** is owned by the server, merely *cached* locally — asynchronous to obtain, staleable, shared with other clients — you borrow it. These need different machinery, and trying to manage server state with plain client-state tools (fetch-into-a-variable) means badly reimplementing a cache by hand — which is exactly why dedicated server-cache libraries (React Query/TanStack Query, SWR, RTK Query, Apollo) exist and dominate: they *are* the caching machinery.

The single biggest practical upgrade is to stop thinking "loading or loaded" and enumerate the *full* state space of any fetch: **idle** (not yet requested); **loading** (first load, nothing to show — skeleton, not a bare spinner); **success with data** (happy path); **success but empty** (the request worked and legitimately returned nothing — an empty state, *not* an error, *not* loading — the most-forgotten case); **error** (with, ideally, a retry); **refetching** (you already have data and are getting fresh data — keep showing the old data, don't blank the screen back to a spinner); **stale-while-revalidate** (show cached data instantly, revalidate quietly in the background, swap in fresh data when it arrives); and **mutating/optimistic** (the user is changing data; you may show the change immediately, ahead of confirmation). Designing the UI for *each* of these, not just the happy path, is most of what separates a polished data-driven UI from a frustrating one.

Caching brings caching's hard problems: **invalidation** (when is a cached copy out of date, and what triggers a refetch — after a mutation? a TTL? window refocus? reconnect?); **consistency across views** (the same server entity shown in two places must read one shared, keyed cache entry, not two independent copies that can drift — Level 4's drift, at the cache level); **coordinating mutations** (after a write, either refetch — simple, a round-trip slower — or update the cache locally — faster, more complex). Good server-cache libraries handle these with cache keys, automatic invalidation, request deduplication, and shared cache entries.

**Optimistic updates** trade certainty for perceived speed: instead of waiting for server confirmation (pessimistic — correct but laggy-feeling), you update the UI immediately as if the mutation succeeded, and reconcile when the server responds. The cost is you must handle the server *rejecting* the change and roll back — so the judgment call is which actions are safe to be optimistic about (low-stakes, rarely-failing, easily reversible) versus which must wait (a payment).

Zoom out: a frontend talking to a server is two computers, separated by an unreliable network, each holding state that must stay consistent — a distributed-systems problem in miniature. Framing it this way — rather than "just fetch the data" — is what makes the loading/error/stale/optimistic complexity feel necessary rather than incidental.

**Pitfalls:** handling only "loading" and "loaded" (skips empty/error/refetching — design the full state space); treating server data as local state (fetch-into-`useState`/hand-managed store reimplements a cache badly); blanking the screen on every refetch (keep existing data visible, indicate updating subtly instead); duplicating the same server entity across components (one keyed, shared cache entry read everywhere); optimistic updates with no rollback path (pair every one with a rollback, and reserve optimism for safe/reversible actions); never invalidating (fetch-once-cache-forever shows stale data indefinitely — a deliberate freshness policy is required).

**Prove it:** For one screen that loads remote data, enumerate every state it can be in beyond "has data." Sketch what the UI shows in each. Identify which of its state is genuinely server cache vs. client, and why mixing them would hurt.

---

## Level 7 — Component Design and Composition

**Capability:** Redraw a bloated component's boundaries into clean, cohesive pieces with a real prop contract.

**Concept cluster:** components as the frontend's modules (coupling/cohesion applied directly); container/presentational (smart/dumb) split; props as interface/contract; composition over configuration; control-flag props as control coupling; lifting state to the lowest common owner; the prop-drilling / context / global-store coupling spectrum.

### Teaching

Components are the frontend's modules — a component has an inside (state, markup, logic) and an outside (its props, its interface) — so the same forces that make any module good or bad (coupling and cohesion) make components good or bad. "This component is terrifying to change" is almost always "this module has high coupling and low cohesion," wearing a UI costume.

The durable **container/presentational** split separates components that *think* (own state, fetch, orchestrate — Level 6's server state often lives here) from components that *show* (take everything via props and render — no business state, no fetching, no idea where the data came from). Presentational components are trivially reusable and testable (props in, markup out); containers concentrate the volatile, hard-to-test parts. This isn't dogma — modern patterns let one component do both — but the *instinct* to separate "what data and logic" from "how it looks" keeps components cohesive.

**Props are a component's contract**, deserving the same design care as any interface: designed from the caller's perspective, common case easy, misuse hard, small surface. Warning signs the contract is degrading: too many props (especially many booleans — a cohesion smell, the component is probably doing several jobs); **control-flag props** — booleans/enums that switch internal behavior or rendering mode (`isPrimary isLarge withIcon iconLeft loading outlined`) — this is control coupling in UI form: the caller must know the component's internal modes, and the component becomes a tangle of conditionals serving every variant; props that are never used together (a sign two components are crammed into one).

**Composition over configuration** is the frontend's version of composition over inheritance: instead of one component with flags to cover every variation, build small pieces and compose them via children/slots. A configuration-heavy dialog (`title`, `showCancel`, `cancelText`, `showConfirm`, `confirmColor`, `icon`…) grows a new prop for every new need forever. A composed dialog exposes structural slots (`Dialog.Title`, `Dialog.Body`, `Dialog.Footer`) and callers compose arbitrary content into them — new needs require new *children*, not new props, and each piece stays cohesive.

**Lifting state** to the right owner: when two components need the same state, it must live in their lowest common ancestor. Too low, and siblings can't share it. Too high (or global) needlessly, and you've created coupling — a distant component is now entangled with this state, and everything in between may have to pass it through (**prop drilling**). This is a spectrum: prop drilling keeps data flow explicit but couples uninterested intermediaries to data they don't use; context/DI lets deep consumers skip the threading but can hide data flow and cause broad re-renders if overused; a global store is loosest — powerful and dangerous, the frontend's version of shared-mutable-global coupling. The skill is matching the mechanism to how truly shared the state is, not defaulting to whatever's most convenient.

Worked example: a 400-line `<UserDashboard>` that fetches the user, fetches posts, holds edit state, a draft, an active tab, and renders everything — one prop (`userId`), internally a knot, untestable without mocking the whole data layer. Redrawn: a container owns the server-cache reads and genuinely-shared client state and orchestrates; a pure `<DashboardLayout>` arranges slots it knows nothing about; `<UserHeader>`, `<PostList>`, `<EditProfileForm>` are pure presentational leaves, each with a minimal, testable contract. The original had a `mode="edit"|"view"` control flag switching the whole component's rendering — pure control coupling. Composition removes it entirely: there's no `mode` flag anywhere; the container simply *composes a different child* into the same slot (the header normally, the edit form when editing). The conditional moved from hidden-inside-a-god-component to an explicit, visible composition choice, and every piece stays independently testable.

**Pitfalls:** god-components doing everything (low cohesion, untestable — split think from show); prop explosion / boolean flags (control coupling — split the component and/or replace flags with composition); configuration instead of composition (new prop per variation, endless internal conditionals — expose slots instead); reflexive global state (thrown in to avoid prop-passing tedium — creates broad coupling and surprise re-renders; place state at the lowest common owner); prop-drilling everything (couples uninterested intermediaries — lift or use context deliberately); presentational components that reach into the API/global store (loses reusability and testability — keep leaves pure).

**Prove it:** Take a bloated component (many responsibilities, many props, fetching+state+rendering tangled). Redraw its boundaries: who owns state, who's a pure presentational child, what each one's prop contract becomes. Note one prop that was really a control flag and how composition removes it.

---

## Level 8 — Perceived vs Actual Performance

**Capability:** Separate what's measurably slow from what feels slow, and pick the right fix — and metric — for each.

**Concept cluster:** actual performance (bytes, parse/execute time, render/reconciliation cost, layout thrashing, main-thread blocking) vs. perceived performance (feedback, continuity, progressive reveal, optimistic response); the felt metrics — LCP, INP, CLS — and Core Web Vitals; the RAIL model (Response/Animation/Idle/Load); skeleton screens and progressive rendering/streaming; optimistic UI as a perceived-perf lever; lab data vs. field data.

### Teaching

Frontend performance has two faces that share tools but are otherwise distinct disciplines. **Actual performance** is measurable work: bytes shipped, JS parsed and executed, render/reconciliation cost, layout thrashing (Level 2), main-thread blocking (Level 3). **Perceived performance** is how fast it *feels*: time to something visible, responsiveness to input, absence of jank, skeletons instead of spinners, optimistic updates that respond instantly. Users don't experience milliseconds; they experience transitions — a blank screen that resolves at 800ms feels worse than a skeleton populating at 1200ms, even though the second page took longer. Conflating the two disciplines wastes effort (shaving 200ms nobody notices) or ships band-aids that hide real problems (a spinner slapped over a 2-second main-thread block).

The metrics that capture perception: **First Contentful Paint (FCP)** — the blank-screen period ended; **Largest Contentful Paint (LCP)** — the main content rendered, the moment perception shifts from "loading" to "here"; **Interaction to Next Paint (INP)** — from tap/click to the screen visibly responding, the felt responsiveness of a whole session (INP replaced the older First Input Delay because FID only measured the *first* interaction — a page fast on click 1 and sluggish after data loads scores well on FID but poorly on INP, which better captures sustained responsiveness); **Cumulative Layout Shift (CLS)** — unexpected layout movement. All three are perception metrics: they don't care what your server did, only when a human sees something meaningful. The render pipeline (Level 2) is what produces these moments; main-thread blocking (Level 3) directly delays them all — a 500ms JS task during load delays LCP by 500ms, a 300ms handler delays INP by 300ms.

**RAIL** reframes performance around perceptible windows, not raw computer-speed: Response (input should get visible feedback within ~100ms), Animation (each frame within ~16ms for fluidity), Idle (use spare time for deferred work in small chunks), Load (deliver usable content within a few seconds, prioritizing the critical path). It prevents both over-optimizing a rarely-visited path and ignoring a genuinely bad INP because LCP looks fine.

The highest-leverage perceived-performance lever at load time is controlling *what the user sees while content arrives*. **Skeleton screens** replace blank white with a structural placeholder shaped like the coming content — they convey progress and structure rather than an indefinite spinner's "just wait," and feel faster even at identical total load time. **Progressive rendering** delivers content in priority order (above-fold first); **streaming** on the server sends the shell before slow queries finish, so the browser paints and parses early. None of this reduces actual bytes or work — it redistributes *when* the user sees results, and that redistribution is often worth more than shaving total load time.

**Optimistic UI** (introduced properly at Level 6) is the most powerful perceived-performance lever for interactions: apply the action to local state immediately as if confirmed, sync with the server in the background, roll back on failure. The user feels instant response even though the network round-trip still happened — perception moved ahead of truth, deliberately, with a fallback. Smaller tricks exploit the same psychology: instant visual feedback on input (a button that depresses on mousedown before any real work starts); prioritizing the viewport (defer anything the user can't currently see); transition continuity (a 150ms ease feels smoother than an instant snap, even though it's technically slower); progress over completion (a moving progress bar, even estimated, beats an indefinite spinner).

But perceived tricks have real limits: **large JS bundles** block the main thread parsing/compiling before any user code runs — no skeleton hides that; the fix is code splitting and tree shaking. **Long tasks** (any sync JS over ~50ms) directly delay INP; fix by chunking/yielding or offloading to a Web Worker (Level 3). **Layout thrashing** (Level 2) tanks frame rate regardless of any UI polish. When the root problem is too much actual work, reach for actual fixes; when the root problem is feedback timing, reach for perceived-performance design. Applying a skeleton to a page that blocks the main thread for 2 seconds treats the symptom.

Measure with both **lab data** (Lighthouse, DevTools Performance panel — synthetic, controlled, great for diagnosing *why*) and **field data** (Core Web Vitals via real-user monitoring — the ground truth for *whether* a problem exists for real users on real networks/devices). Field data sets priority; lab tools diagnose cause and verify the fix. A worked scenario: a feed page has poor LCP (900ms), layout jumps from image loading, and a laggy Like button (~300ms to respond). Actual fixes: split the 1.1MB bundle (improves LCP/FCP directly); stop re-rendering the entire list on a single like (a targeted reconciliation-level mutation drops the long task from ~280ms to ~15ms, INP 300ms→20ms); add explicit image `width`/`height` (CLS 0.18→~0.01). Perceived fixes: a skeleton for the initial blank period (FCP improves, "feels slow to load" complaints drop, even though total bytes/LCP time is unchanged); optimistic like toggling (the interaction feels instant even with a 200ms round-trip still happening underneath). The key insight worth internalizing: the Like button had *both* problems simultaneously, and fixing only one would have left the other — optimistic UI alone hides but doesn't remove a 280ms main-thread block; fixing the long task alone leaves the interaction technically fast but still feeling laggy without instant visual feedback.

**Pitfalls:** skeletons over structural problems (they hide the first 100ms of a 1.5s block, not the block itself — profile for long tasks/render-blocking resources before reaching for skeleton design); optimizing the lab while ignoring the field (a fast laptop's Lighthouse score isn't your low-end-Android, throttled-network user); optimistic UI without rollback (leaves users in a false state when the server rejects); animating layout-triggering properties for "continuity" (creates real jank — animate only transform/opacity); deferring too aggressively (lazy-loading content one viewport-height away causes visible pop-in on fast scroll — use Intersection Observer with generous margins).

**Prove it:** For a slow interaction, separate the actual-performance levers (bundle size, render cost, blocking work, layout thrashing) from the perceived-performance levers (optimistic update, skeleton, prioritizing the visible, deferring offscreen work). Propose one fix from each column and predict its effect on a named metric (INP, LCP, or CLS).

---

## Level 9 — Accessibility and the Platform Contract

**Capability:** Audit a custom control against the platform's built-in semantics and rebuild it correctly.

**Concept cluster:** the accessibility tree (role, name, state, properties) as parallel to the DOM; semantic HTML as the contract's foundation ("native element first"); the keyboard as a first-class input, not a fallback; focus management on UI state changes; ARIA as a last resort and a *promise you must keep*; accessible name computation; how framework abstractions silently break the contract; automated tooling's real coverage limits.

### Teaching

The browser is not a blank canvas. Every native element ships with built-in behavior: a `<button>` is focusable by default, fires on Enter/Space, announces itself as a button to assistive technology, and works with no mouse present. A `<label>` associated with an `<input>` gives it an accessible name and widens the click target — for free. You didn't write any of that; it's a **contract** between the markup, the browser, and assistive technology. Accessibility is mostly the discipline of *not breaking that contract* — reach for a `<div>` where a `<button>` belongs, and you forfeit focus management, keyboard events, and semantic role in one stroke, buying them back manually, expensively, and usually incompletely.

The browser builds two parallel trees from your HTML: the **DOM** (Level 1) and the **accessibility tree** — a filtered, semantic view that screen readers, switch controls, and voice-control software read from. It strips presentational structure and surfaces: **role** (what the element *is* — button, link, checkbox, dialog — from the tag itself or an explicit `role` attribute); **name** (what it's *called* — computed from content, a `<label>`, `aria-label`, or `aria-labelledby`); **state** (checked, expanded, disabled, selected — must stay in sync with visual state, or sighted and AT users see different things); **properties** (relationships like `aria-describedby`, `aria-controls`). WCAG operates on this tree — when it requires an "accessible name," it means "present correctly in this tree."

**Semantic HTML** gives you the accessibility tree correctly for free: `<button>` implies `role="button"` plus focusability plus Enter/Space activation; `<nav>` implies a navigation landmark; `<input type="checkbox">` implies checkbox role and native checked state. Div-soup — `<div>`/`<span>` for everything — produces a flat, role-less accessibility tree: to a screen reader it's a blank page punctuated by raw text fragments. The hierarchy of preference is **native element first**; custom ARIA constructs are the last resort.

**The keyboard is a first-class input**, not a mouse fallback — it's primary for users with motor disabilities, for power users, and for voice-control software that moves focus to trigger actions. Native interactive elements are keyboard-operable by default (Tab cycles focus, Enter activates links/submits forms, Space activates buttons/checkboxes, arrow keys move within groups). Replace them with custom `<div>`s, and you must buy back this behavior yourself — `tabIndex="0"`, `keydown` listeners matching the correct widget's expected pattern.

**Focus management** is what you do when the interactive surface *changes*: a modal opens, a route navigates, a panel expands. Without it, a "Delete" button opens a dialog visually while focus stays on the now-covered button underneath — Tab takes a keyboard user to whatever's *behind* the modal, and for screen-reader users the dialog can be entirely unreachable. With it: move focus into the dialog when it opens, trap Tab/Shift+Tab within it while open, return focus to the trigger on close. The recurring question at every state change: "where is a keyboard user's focus right now, and is that still the right place?"

**ARIA** annotates the accessibility tree explicitly when native HTML has no vocabulary for something (comboboxes, tree views, data grids). The first rule: don't use ARIA if a native element already provides the semantics — `<button>` beats `<div role="button">` unconditionally, because every `aria-*` attribute is a **promise you must keep manually**: declare `role="checkbox"`, you must implement checkbox keyboard behavior yourself; write `aria-expanded="false"`, you must flip it to `"true"` when it expands. Native elements fulfill their own promises automatically; ARIA ones don't, and stale ARIA is worse than none — it's an active lie in the accessibility tree.

Every interactive element and image needs an **accessible name**, computed in priority order: `aria-labelledby` → `aria-label` → an associated `<label>` → the element's own text content → `title` (unreliable) → `alt`. An icon button with none of these announces as "button" — indistinguishable from every other nameless button on the page.

**How abstractions break the contract**, often invisibly: a UI library's `<Button>` rendering `<div role="button" tabIndex="0">` gets role and focusability right but misses form association and OS-level shortcuts; a synthetic `onClick` on a `<div>` fires from mouse but not keyboard activation; `visibility:hidden`/`display:none` remove content from the accessibility tree, but `opacity:0`/`transform:scale(0)` do not — a "hidden" tooltip made invisible via opacity is still announced; virtualized lists that remove off-screen DOM nodes can strand a screen reader's navigation cursor; React portals rendering modals outside the main tree don't automatically trap focus. Every abstraction layer is a place the contract can be silently dropped — checking what a library component actually renders and exposes to the accessibility tree, not just how it looks, is the ongoing discipline.

Worked rebuild: a div-soup toggle (`<div class="toggle" onclick="...">`) violates every part of the contract — not in the tab order, `onclick` doesn't fire on Enter/Space, no role, no state announcement, no accessible name. Rebuilt as `<label><input type="checkbox" role="switch" /> Enable notifications</label>`: focusability, Space-to-toggle, role+state (the browser keeps `aria-checked` in sync with `.checked` automatically), and accessible name all come *for free* — CSS can still fully restyle the checkbox (`appearance: none`) with the semantic contract intact underneath. `role="switch"` here is ARIA genuinely warranted: layered onto a native checkbox to add semantic nuance ("this is a toggle"), while the underlying checkbox still supplies the actual keyboard behavior and state machinery.

**Pitfalls:** div-soup interactive elements (use the right native element first, ARIA only when nothing fits); stale ARIA state (treat `aria-*` state as data you keep in sync exactly like visual state — it's part of the rendered output, not a comment); unmanaged focus on state changes (route focus explicitly at every significant transition); accessible-name gaps (icon buttons, image links with no name — audit the accessibility tree, not just the visual design); confusing `opacity`/`transform` hiding with `display:none` (the former stays in the accessibility tree and gets announced); trusting a component library's defaults blindly (inspect what it actually renders — ownership of the contract stays with you); treating an automated axe/Lighthouse scan as sufficient (it catches roughly 30–40% of real issues — keyboard-only navigation and a screen reader pass find the rest).

**Prove it:** Take a custom control built from `<div>`s (a fake dropdown or toggle). List every part of the platform contract it broke (focusability, keyboard operation, role/state announcement, label association). Rebuild it on the right native elements/ARIA so it works by keyboard and screen reader, and note what you got for free by honoring the platform.

---

## Level 10 — Scaling a UI Codebase

**Capability:** Compose rendering strategy, state architecture, component boundaries, and team ownership into one coherent, defensible frontend architecture.

**Concept cluster:** rendering strategy as an architecture tradeoff (client/server/static/streaming); the four state quadrants (local, shared client, server cache, URL); component/module boundaries as team contracts; feature-based directory structure and ownership seams; the design system as a performance+accessibility+consistency multiplier; premature over-abstraction vs. prop drilling as opposite failure modes; performance budgets as an enforced team contract; accessibility as a system-level default rather than a per-feature checklist; Conway's Law and (sparingly) micro-frontends.

### Teaching

A frontend that works for one engineer over two weeks and one that works for ten engineers over two years are not the same problem, even though the underlying rules (DOM, event loop, reconciliation) are identical. What changes is **architecture** — decisions about where things live, who owns what, how pieces connect — and it starts to matter enormously as more people touch more of the codebase. The enemy at scale is **accidental coupling**: state living somewhere that forces unrelated components to re-render; data fetching scattered so the same request fires six times; a component so tangled with its siblings you can't change one without breaking the other; a visual vocabulary so inconsistent that every new screen needs a hundred bespoke decisions. Every one of these already has a name from an earlier level — this level's whole point is that scaling is not new ideas, it's the compounding cost of *not applying* the earlier ideas consistently.

**Component and module boundaries become team contracts.** A component's surface (props, emitted events, public API) is the interface two teams agree across; well-drawn boundaries let one team change internals without the other noticing. Add ownership as an explicit dimension: every component/module/feature slice needs a clear owner, or it becomes everyone's problem and no one's responsibility. **Feature-based directory structure** (grouping by domain — `features/checkout/` owns its own components, hooks, state, queries — rather than by type — `/components`, `/hooks`, `/utils` scattered at the root) makes ownership implicit in the file tree; the seams between feature directories become the seams between teams.

**The four-quadrant state model** extends Levels 4 and 6 to scale: (1) **local component state** — a draft, a tooltip's open/closed — lives at its component, never leaks; putting it in a global store is the most common scale-time mistake (artificial coupling, distant re-renders, global-namespace pollution from transient UI noise); (2) **shared client state** — genuinely cross-cutting (current user identity, active theme) — warrants context/a store, but only after the sharing need is real, never anticipated; (3) **server cache** — remote data held locally (Level 6) — managed by a query-library pattern, never mixed into a general-purpose store, which collapses loading/error/stale/refetch semantics into a flat object that can't express them; (4) **URL state** — route, filters, pagination — must survive a refresh and be linkable, so it belongs in the URL, not a store (a store copy of it is a second source of truth that constantly drifts from the address bar). Architectural discipline is assigning every piece of state to exactly one quadrant and not drifting across them.

**Data-flow discipline at scale** fights the same gravitational pull Level 7 named: when prop-drilling through four levels gets annoying, the reflex is a global store — which compounds into a dumping ground where distant components depend on state they shouldn't know about and the data-flow graph becomes invisible (no tool tells you `<ProductImage>` reads global cart state because someone avoided a prop). The counter-discipline: colocate data fetching close to where it's used, make dependencies visible through props/typed context, keep the global store small and intentional. A useful audit: if you deleted the global store tomorrow, which components would break that *shouldn't* have needed it? Those are the coupling violations to fix.

**The design system is architectural leverage**, not just a style guide. It's a multiplier on three fronts: accessibility by default (Level 9's contract baked into the system's `<Button>` once, so every consuming engineer gets it for free); performance by default (Level 8's discipline baked into tokens and shared patterns rather than left to each author); consistency as a constraint (narrows the decision space for new screens — high cohesion within each primitive, low coupling between the system and the features consuming it, since features get an interface, not an implementation). The critical decision is where the boundary sits: system components should be framework-agnostic in spirit and product-opinion-free so they're reusable across features (and eventually products); feature components consuming the system are free to be domain-opinionated.

Two failure modes sit at opposite ends of one spectrum: **prop drilling** (threading state through uninterested intermediaries, coupling them to data they don't use — fixed by lifting state, using context for genuinely shared values, or restructuring the tree) and **premature over-abstraction** (building a generic, twelve-prop configurable system before two concrete use cases exist — locks you into a shape optimized for variations that didn't turn out to be real). The rule, frontend YAGNI: duplicate once, extract on the third case, once the right boundary is actually visible — this applies to the design system itself as much as any feature code.

**Performance budgets** (Level 8, at team scale) turn "we should care about this" into an enforced build-time gate: agreed limits on bundle size, LCP, INP, total blocking time, checked in CI, so individually-locally-optimal decisions can't accumulate into globally-catastrophic bloat with nothing stopping them. Because budgets constrain product decisions (a feature needing a large library has a real cost), they must be *agreed*, not unilaterally imposed — making that tradeoff visible and negotiated is a leadership skill as much as a technical one.

**Accessibility (Level 9) becomes a system property**, not a per-feature checklist, because left to individual engineers under deadline pressure the contract breaks constantly — not from malice but from pressure and invisibility. Three enforcement layers: the design system (accessible-by-construction primitives mean engineers can't accidentally break the contract using them correctly); automated linting (axe-core in CI, eslint-plugin-jsx-a11y — catches the common violations); manual keyboard + screen-reader testing (catches what automation misses).

A worked capstone sketch, for a non-trivial e-commerce app: **rendering strategy** — product listing/detail statically generated (high SEO value, stable data, cheapest to serve); cart/checkout/account client-rendered (session-specific, need instant interactivity); the tension — real-time inventory on a static product page needs a revalidation strategy (an ISR window plus a client-side "low stock" badge fetched on hydration) — a static-rendering choice creating an explicit freshness tradeoff that had to be resolved, not ignored. **State model** — local: form drafts, tooltip state, a quantity spinner; shared client: user identity, cart-badge count (a UI projection); server cache: catalog data, order history, the authoritative cart, via a query library with explicit stale times and invalidation triggers; URL: search filters, pagination, active category. **Design-system boundary** — a shared UI package owns accessible-by-construction, framework-agnostic primitives; feature components consume them and compose domain logic on top; the system has zero imports from feature code. **Ownership seams** — three teams map to three feature directories, with inter-team dependencies flowing only through documented interfaces (`cart` can use `catalog`'s exported `<ProductCard>` but cannot reach into `catalog`'s internals). **The conflict and its reconciliation** — the cart's shared client state (the badge's count) and its server cache (the authoritative item list) are related but distinct; storing the full cart in context to avoid a redundant fetch for the badge would silently merge server cache into client state, the exact quadrant violation the state model warns against. The resolution: the nav badge subscribes directly to the server-cache query (a lightweight subscription, not a new fetch), so the count is always server truth and no context is needed — one decision, made explicitly, that prevents a common and otherwise-silent drift.

**Pitfalls:** everything in the global store (couples distant components, collapses the four quadrants into one — assign each piece of state correctly); server cache treated as application state (loses loading/error/stale/refetch semantics — use a server-state library); type-based directory structure at team scale (scatters feature code, makes ownership invisible — go feature-based with explicit public APIs); a design system that's visual-only (forces every engineer to re-implement, and often break, accessibility/performance per screen); premature abstraction in the system itself (duplicate once, extract on the third real case); performance budgets that are aspirational rather than CI-enforced (regressions accumulate silently); accessibility as a late audit (breakage found in every custom control at ship time — bake the contract into the system from the start, where the fix cost is near zero).

**Prove it:** For a non-trivial app, write a one-page frontend architecture sketch: the rendering strategy and why; the state model (local/shared/server-cache/URL) and where each kind lives; the component/design-system boundary; and the team-ownership seams. Call out one place where two choices could conflict and how you reconciled them.

---

## Glossary

**Level 1 — the document:**
- **DOM (Document Object Model)** — the browser's live tree of node objects representing the page; the real, mutable UI.
- **Node / element** — one item in the tree (an element or text run); the unit you create, move, or remove.
- **Parsing** — the browser converting HTML text into the DOM tree.
- **`innerHTML` vs. node API** — replacing a subtree by re-parsing an HTML string (destroys node state) vs. surgically creating/appending individual nodes (preserves it).
- **DocumentFragment** — a lightweight off-DOM container to assemble nodes and insert them in one operation.
- **Node state** — invisible per-node state (focus, scroll, listeners, in-flight animation) lost when a node is destroyed.

**Level 2 — the render pipeline:**
- **CSSOM** — the parsed model of CSS rules combined with the DOM to compute styles.
- **Layout (reflow)** — computing every box's geometry; expensive, can cascade across the tree.
- **Paint** — filling in pixels for laid-out boxes.
- **Composite** — assembling painted layers onto the screen, often GPU/off-main-thread; handles transform/opacity.
- **Compositor-only property** — `transform`/`opacity`: changeable without layout or paint.
- **Frame budget (~16.7ms)** — the per-frame time at 60fps; exceeding it drops frames (jank).
- **Layout thrashing (forced synchronous layout)** — interleaved DOM writes and layout reads forcing repeated synchronous layout.
- **`will-change` / layer promotion** — hinting the browser to give an element its own compositor layer; memory-costly if overused.

**Level 3 — the event loop:**
- **Main thread** — the single thread running JS, layout, paint, and event handling.
- **Event loop** — run a task to completion → drain microtasks → maybe render → repeat.
- **Task (macrotask)** — a timer callback, event, or script; one per loop turn.
- **Microtask** — a promise reaction or `await` continuation; the whole queue drains after each task, before rendering.
- **Run-to-completion** — a task runs fully before anything else can happen.
- **Concurrency vs. parallelism** — interleaving on one thread vs. literally simultaneous execution (only Web Workers give the latter).
- **Web Worker** — a separate thread for CPU-bound work, communicating via messages.
- **Chunking/yielding** — splitting long work into short tasks that return control to the loop between batches.

**Level 4 — state:**
- **Source of truth** — the single authoritative copy of a fact.
- **Derived state** — a value computable from source state; computed, never stored.
- **State drift** — bugs from one fact stored in multiple places falling out of sync.
- **Minimal state** — the smallest set of source facts from which everything visible can be derived.
- **`UI = f(state)`** — the screen as a pure function of source state.
- **Memoization** — caching a derived value, recomputed when its inputs change; single-source-of-truth-safe performance.
- **Indeterminate state** — a third checkbox state (some-but-not-all) a lone boolean can't represent — a tell that a value should be derived.

**Level 5 — declarative UI:**
- **Imperative UI** — code issuing step-by-step DOM mutation commands.
- **Declarative UI** — code describing the UI for the current state; the runtime computes the mutations.
- **Reconciliation** — diffing desired UI against current DOM/tree and applying only the differences.
- **Virtual DOM** — an in-memory description of desired UI, diffed to find the delta (one reconciliation strategy among several).
- **Key/identity** — a stable per-item id letting the runtime match items across renders and move (not recreate) nodes.
- **Immutable update** — producing a new value rather than mutating, so reference comparison detects the change.
- **Re-render vs. re-paint** — re-running the render/diff (cheap-ish) vs. the browser actually repainting.

**Level 6 — data flow:**
- **Server state/server cache** — data owned by a server, fetched into the client; can be stale, needs caching/revalidation.
- **Client state** — ephemeral, client-owned UI state (a menu's open/closed, a draft value).
- **Loading/empty/error states** — the non-happy states of an async read; empty ≠ error ≠ loading.
- **Refetching / stale-while-revalidate** — showing existing data while fetching fresh data, without blanking the screen.
- **Invalidation** — marking cached data out of date to trigger a refetch.
- **Cache key** — a stable identifier for a server resource so the same entity is shared, not duplicated, across views.
- **Optimistic update** — reflecting a mutation immediately, with a rollback path if the server rejects it.
- **TTL (time to live)** — how long cached data stays fresh before it's stale.

**Level 7 — components:**
- **Component** — the frontend's module: a UI unit with an inside (state/markup/logic) and an outside (props).
- **Container vs. presentational** — components that own state/orchestrate vs. those that purely render from props.
- **Props** — a component's inputs/interface — its contract with parents.
- **Composition** — building UI by nesting components and passing children/slots, instead of configuring one component with flags.
- **Control-flag prop** — a boolean/enum switching internal mode; UI-form control coupling.
- **Lifting state** — moving shared state to the lowest common ancestor of its consumers.
- **Prop drilling** — passing data through intermediate components that don't use it — a coupling smell.

**Level 8 — performance:**
- **Actual performance** — measurable work: bytes, parse/execute time, render cost, blocking, layout thrashing.
- **Perceived performance** — how fast it *feels*: responsiveness, progressive reveal, immediate feedback.
- **LCP / INP / CLS** — Core Web Vitals: largest contentful paint, interaction to next paint, cumulative layout shift.
- **RAIL** — a user-centered performance model: Response (~100ms), Animation (~16ms/frame), Idle, Load.
- **Skeleton screen** — a structural placeholder shown before content arrives; reduces perceived blank-screen time.
- **Code splitting** — breaking a JS bundle so only what's needed now loads; defers the rest.
- **Long task** — any synchronous JS task exceeding ~50ms on the main thread; blocks input handling.
- **Lab vs. field data** — synthetic controlled measurement (diagnosis) vs. real-user measurement (ground truth).
- **Hydration** — attaching client JS/behavior to server-rendered HTML so it becomes interactive.

**Level 9 — accessibility:**
- **Accessibility tree** — the browser's semantic representation of the page, consumed by assistive technology; parallel to but distinct from the DOM.
- **Role / accessible name / state** — what an element is; what it's called (to AT); its dynamic condition (checked, expanded, disabled) — must stay in sync with visuals.
- **ARIA** — attributes supplementing native semantics where none exist; every `aria-*` attribute is a promise the author must keep updated.
- **Focus management / focus trap** — explicitly routing keyboard focus on UI state changes; confining Tab within a bounded region like an open modal.
- **Keyboard operability** — every interactive control usable without a mouse.
- **Live region (`aria-live`)** — announces dynamic text changes to screen readers without moving focus.
- **Div-soup** — non-semantic markup (`<div>`/`<span>`) used for interactive controls, producing a role-less accessibility tree.

**Level 10 — architecture:**
- **Rendering strategy** — where/when HTML is produced: client-side, server-side, static, or streamed.
- **State quadrants** — local component, shared client, server cache, URL — the four homes for state at scale.
- **Feature-based structure** — organizing files by product domain rather than construct type, making ownership explicit.
- **Design system** — a governed library of reusable, accessible, performant components and tokens shared across teams.
- **Performance budget** — agreed, CI-enforced limits on bundle size/LCP/INP/TBT.
- **Ownership seam** — the boundary between feature directories/teams; crossed only via intentional, documented interfaces.
- **Over-abstraction** — an extracted primitive built before real use cases are known; usually the wrong shape.
- **Conway's Law** — systems tend to mirror the communication structure of the teams that build them.
- **Micro-frontends** — splitting a frontend into independently deployable pieces owned by different teams.
