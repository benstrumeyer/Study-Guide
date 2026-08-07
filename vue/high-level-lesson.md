# Vue: From Reactive Forms to Cross-Framework Islands

Vue is a UI framework built around one core idea: **fine-grained reactivity**. You declare state, declare derived values and views on top of it, and Vue keeps everything in sync automatically — like a spreadsheet where changing one cell recalculates every formula that depends on it. This lesson takes you from that first spreadsheet intuition all the way to advanced patterns: composables, performance tuning, SSR/hydration, authenticated SPAs, the internals of the reactivity engine itself, building a component library, and finally architecting a page where Vue coexists with other frameworks as independent "islands."

By the end of Level 10 you will be able to: reason about *why* a Vue app updates when it does (not just that it does), choose the right reactive primitive for a given performance profile, build reusable composables and flexible component APIs (slots, provide/inject, plugins), debug hydration mismatches in SSR apps, wire up authenticated routing with a central store, and understand the actual track/trigger engine well enough to explain Vue's behavior from first principles rather than by memorized rules.

The ten levels build in a deliberate arc: Levels 1-3 establish the core reactivity model and the composition patterns built on it. Levels 4-5 add performance control and Vue's built-in escape hatches. Levels 6-7 scale up to real application concerns — auth/routing and server rendering. Level 8 drops below the API surface into the actual mechanism. Levels 9-10 zoom out to architecture — building software *for* other developers (a component library) and software that spans *multiple* frameworks (islands).

## How to use this lesson

Read it top to bottom once, in order — each level assumes the previous one. Then use it as a reference: ask to go deeper on any single concept, request more examples, or have any "Prove it" exercise walked through verbally. Nothing outside this file is required to follow along.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Foundation | Build reactive state with `ref`/`computed` and understand track/trigger at a conceptual level |
| 2 | Foundation | Choose correctly between `watch`, `watchEffect`, and lifecycle hooks |
| 3 | Core Patterns | Extract reusable logic into composables; compose components with scoped slots and provide/inject |
| 4 | Performance | Control reactivity depth (`ref` vs `reactive` vs `shallowRef` vs `shallowReactive`) for large state |
| 5 | Built-in Escape Hatches | Use Teleport, KeepAlive, and custom directives for DOM/lifecycle needs outside normal bindings |
| 6 | Application Architecture | Build an authenticated SPA with Pinia (state) and Vue Router (navigation guards) |
| 7 | Full-Stack | Understand Nuxt's SSR + hydration model and diagnose hydration mismatches |
| 8 | Internals | Explain Vue's Proxy-based track/trigger engine, effect scheduling, and Vapor mode from first principles |
| 9 | Library Engineering | Author a Vue plugin and component library with a clean public API |
| 10 | Systems Architecture | Design multi-framework "island" architectures with isolated runtimes and explicit seams |

---

## Level 1 — Reactive Forms: `ref`, `computed`, Track/Trigger

**Capability:** Build reactive state with `ref`/`computed` and understand track/trigger at a conceptual level.

**Concepts in this level's cluster:** `ref`, `computed`, proxies, track, trigger, fine-grained reactivity, `.value` unwrapping, render functions (`h`), the `mount(el)` framework-agnostic hook.

**Teaching**

The governing metaphor for all of Vue is the spreadsheet. You write `=A1+B1` once; change `A1`, the total updates itself. You never write "when A1 changes, update the total" — that wiring is implicit. Vue's state cells are `ref`s, its formulas are `computed`s, and the visible sheet is the DOM.

Under the hood, Vue wraps reactive state in **ES Proxies** — objects that intercept property reads and writes. When a `computed` (or a render function) *reads* a `ref`, Vue's proxy `get` trap fires and Vue records "this computation depends on this value." That's **track**. When you later *write* the `ref`, the proxy's `set` trap fires **trigger**: Vue looks up everyone who read that value and re-runs them. This pairing — track on read, trigger on write — is the single mechanism underneath every reactive feature in Vue, from a simple `computed` to a whole component tree.

A `ref`'s value lives behind `.value` specifically so plain JavaScript reads and writes can be intercepted by a proxy — you'll see the deeper reason for this asymmetry (why `ref` needs `.value` and `reactive` doesn't) in Level 8, but for now: it is not a stylistic choice, it's structurally required. In templates, Vue auto-unwraps `.value` for you, so you write `{{ name }}` rather than `{{ name.value }}`.

A `computed` is a *derived* value — it caches its result and only recomputes when one of its tracked dependencies actually changes. Crucially, well-written Vue code never stores a value that could instead be derived. If `emailValid` can be computed from `email`, you don't create a separate `isValid` ref that you remember to update by hand — you write `computed(() => regex.test(email.value))` and let it recompute itself. This eliminates an entire category of bugs: state going stale because someone forgot to update a dependent value.

Because Vue's dependency graph — not a diff of the whole tree — decides what updates, this is called **fine-grained reactivity**: the render only patches the DOM nodes whose actual inputs changed, a targeted update rather than a full re-render pass.

A reactive form makes this concrete: two `ref`s (`name`, `email`) drive two `computed`s (`emailValid`, `canSubmit`). Typing into a field writes `.value`, which triggers every computed and render function that read it. The email error message's visibility, the submit button's `disabled` state, and a live preview panel are all just views over the same two source refs — one source of truth, many synchronized presentations, with zero manual "update the UI" code anywhere.

Vue components can be authored with `<template>` SFCs or with **render functions** (`h(tag, props, children)`) — the two are semantically identical, render functions are just JavaScript all the way down, useful when you want a single dependency-light file with no build step. Vue apps mounted inside a non-Vue shell (e.g., a lab environment built in React) use a `mount(el)` convention: a function that mounts the app into a DOM element and returns a cleanup function that calls `app.unmount()`, so the host environment can tear the Vue instance down cleanly.

**Prove it:** Build a small reactive form — two `ref`s for `name`/`email`, two `computed`s deriving validity and submittability — and wire a live preview panel that mirrors the refs keystroke-by-keystroke, proving one source of truth can drive multiple simultaneous views with zero manual synchronization code.

---

## Level 2 — `watch` vs `watchEffect` vs Lifecycle Hooks

**Capability:** Choose correctly between `watch`, `watchEffect`, and lifecycle hooks.

**Concepts in this level's cluster:** `watch` (explicit, lazy, old/new values, `immediate`, `deep`), `watchEffect` (eager, auto-tracking, no old value, `stop()`), `reactive` vs `ref`, lifecycle hooks (`onMounted`, `onUpdated`, `onUnmounted`), Vue's reactive scheduler / microtask batching.

**Teaching**

Three different tools react to change, and picking the wrong one produces code that technically works but reads confusingly. The metaphor: `watch` is a thermostat you program explicitly ("when temperature changes, run the heat") — you name the sensor, you see old and new readings, and it does nothing until something actually changes. `watchEffect` is a smart assistant who reads over your shoulder — you give it a job, it figures out for itself which sensors it needs by watching what it reads, and it runs the job immediately, then again whenever any of those sensors change. Lifecycle hooks are a building's shift schedule — they fire at fixed moments regardless of data.

**`watch(source, callback, options?)`** is *lazy by default*: on setup it does nothing; it only runs when `source` — a `ref`, a getter, a `reactive` object, or an array of these — actually changes. Vue records an explicit dependency edge from that source to your callback. Its defining feature is that the callback receives `(newVal, oldVal)` — the right tool whenever you need to compare before-and-after, e.g. diffing, triggering an animation, or firing an API call only on a real change. `{ immediate: true }` overrides the laziness and fires once on setup with `oldVal = undefined`. This is also the most common footgun in real Vue code: developers expect `watch` to run on mount and forget `{ immediate: true }}`, and their "initialize from source" logic silently never runs on load. `{ deep: true }` recursively tracks nested properties of an object — useful but expensive, since Vue must walk the whole structure; prefer watching a specific getter into the object when you can.

**`watchEffect(fn)`** is *eager*: it runs immediately on setup, and that very first run is how Vue discovers dependencies — it intercepts every reactive proxy read that happens while `fn` executes and tracks all of them automatically. Add a new reactive read inside the function later, and it's automatically tracked with no additional wiring. The tradeoff is that your callback receives no arguments — no old value — so if you need "compare before and after," reach for `watch` instead. `watchEffect` returns a `stop()` function for manual cancellation.

**`reactive` vs `ref`:** `ref(value)` wraps a single value (of any type), accessed via `.value`. `reactive(object)` wraps a plain object recursively; properties are accessed directly with no `.value`, but it *cannot* wrap primitives, and — critically — you must never destructure a `reactive` object, because destructuring copies the current primitive value out of the proxy, breaking reactivity entirely (you get a plain number instead of a tracked reference). Both participate in the same track/trigger system underneath. Pick `ref` for scalars and values you pass around; pick `reactive` for a component-local bag of related fields you'll address by property name.

**Lifecycle hooks** — `onMounted`, `onUpdated`, `onUnmounted` — run through the same scheduler as watchers, but at pre-determined moments: `onMounted` after the first real DOM commit, `onUpdated` after every subsequent DOM patch, `onUnmounted` just before teardown. The pairing that matters in practice: cancel subscriptions, timers, and manual event listeners in `onUnmounted`, or you leak them every time the component is destroyed and recreated (which happens constantly during development with hot-module reload).

All three mechanisms are scheduled through Vue's **reactive scheduler**, a microtask queue that batches updates so a burst of synchronous writes still produces just one re-render/one watcher run rather than one per write — this batching behavior becomes important again at Level 8 when you learn how to break it (`flush: 'sync'`) and why that's usually a mistake.

A demonstration worth internalizing: a `watchEffect` that reads `count.value` and `text.value` fires when *either* changes, because it tracked both during its first run — but if it reads `box.x` from a `reactive({x, y})` object and you mutate `box.y` (a property it never read), nothing fires. Tracking is based on what was *actually read*, not on the shape of the object.

**Prove it:** Build a demo with a `ref<number>` counter, a `ref<string>` text input, and a `reactive({x, y})` object. Wire one `watch(count, ...)`, one `watchEffect` that reads both `count` and `text`, and lifecycle hooks that log to an event feed. Add an "immediate" toggle to observe `watch`'s laziness firsthand, and confirm that mutating an *unread* `reactive` property produces no `watchEffect` firing.

---

## Level 3 — Composables & Scoped Slots

**Capability:** Extract reusable logic into composables; compose components with scoped slots and provide/inject.

**Concepts in this level's cluster:** composables, the Composition API's "currently-active component instance" binding, scoped slots, named slots, `provide`/`inject`, `InjectionKey<T>`, Composition API vs Options API.

**Teaching**

**Composables** are reusable-logic power strips: instead of copy-pasting "track the mouse" or "fetch some data" wiring into every component that needs it, you plug in a composable and get back a bag of live reactive refs. The mechanism is almost embarrassingly simple: a composable is *just a plain function* called inside `setup()`. It can call `ref`, `computed`, `watch`, `onMounted`, `onUnmounted` — any Composition API primitive — because those hooks register against whichever component instance is *currently active* (the one whose `setup()` is running at that moment). Calling the composable function inside `setup` is what correctly ties its lifecycle and reactivity to the host component; there's no other magic. The composable returns `ref`s, not plain values, so what it returns stays live in the caller.

Two canonical examples make this concrete. `useMouse()` registers a `mousemove` listener in `onMounted` and removes it in `onUnmounted`, returning `{x, y}` as refs — a UI element that reads `mouseX.value`/`mouseY.value` tracks the cursor with zero code in the consuming component. `useFetch(url)` runs a fetch in `onMounted`, manages a `loading` flag, and resolves to `data` or `error` — the consuming component has no idea how the fetch happens; you can swap the fetch strategy inside the composable and the component never changes. This is the core value proposition of composables: **extractability**. This is also precisely why the Options API (where `data`/`mounted`/`methods` are instance options, not callable functions) cannot express this pattern — `useMouse` simply cannot exist as an Options API primitive, because there is no function boundary to attach lifecycle hooks to independently of a component definition. Composition API expresses behavior as composable functions; Options API expresses it as a fixed bag of named slots on one component.

**Scoped slots** solve a different problem: how does a reusable child component (say, a generic `DataTable`) let its parent customize *what gets rendered* without the child needing to know every possible use case in advance? The metaphor is a customizable vending machine: the machine (child) handles the mechanics — shelf layout, row iteration, striping, hover state — but it hands a *token* of scope data back through the slot so the person filling it (parent) decides what each item looks like. Mechanically: a slot is a render-function callback the parent passes down. A *scoped* slot receives scope data from the child (e.g. `{row, col, value}`) and returns VNodes; the child calls `slots.cell({row, col, value})` to obtain the parent's rendering for that cell. Named slots (`slots.header()`) work identically — the parent fills a `<template #header>`, the child calls `slots.header()` wherever it wants that content placed. The division of responsibility is clean: the child decides *where*, the parent decides *what*.

**Provide/inject** solves a third problem: passing data to a deeply nested descendant without threading it as a prop through every intermediate layer ("prop drilling"). It's a sticky note on the office fridge — one ancestor calls `provide(KEY, value)` once, using a typed `InjectionKey<T>` for safety, and any descendant at any depth calls `inject(KEY)` to read it. The detail that matters: if the provided value is a `ref`, every descendant sees the *same ref object* — changes propagate through ordinary Vue reactivity, not an event bus, not a re-fetch, not manual synchronization. A theming example demonstrates this well: a root component provides `{accent}` as a ref; a deeply nested table injects it to derive its border color. Clicking a theme button anywhere just writes `accent.value` once, and every consumer updates — no props were threaded anywhere.

**Prove it:** Build a demo with two composables (`useMouse`, `useFetch`) proving they work identically regardless of which component calls them, and a `DataTable` component using scoped slots (`slots.cell({row, col, value})`) plus named slots (`header`/`footer`) so the parent can fully customize rendering per column. Add a `provide`/`inject` theme accent that both the parent controls and the table consumes, without a single prop being threaded for it.

---

## Level 4 — Reactivity Depth: `ref`, `reactive`, `shallowRef`, `shallowReactive`

**Capability:** Control reactivity depth for large state to manage performance.

**Concepts in this level's cluster:** `ref` (deep), `reactive` (deep), `shallowRef`, `shallowReactive`, `toRefs`, the performance cost of deep proxying, `triggerRef` (introduced properly in Level 8).

**Teaching**

Vue gives you four reactive wrappers, and the one you choose determines *how deep* the proxy goes — which turns out to be the single biggest lever on reactivity performance for large state. The warehouse metaphor: `ref` is a thorough security guard who checks every room, shelf, box, and item — any change anywhere is noticed instantly. `shallowRef` is a guard who only checks whether the *warehouse itself* has been swapped for a different building; if you rearrange boxes inside, she doesn't notice, but she also doesn't slow you down with constant interior inspections. Small warehouses: use the thorough guard. A 2,000-item warehouse you replace wholesale: use the lazy one.

Mechanically, all four wrap objects in ES Proxies that intercept `get` (track) and `set` (trigger) — the difference is *how many keys get proxied*:

- **`ref(value)`** — if `value` is an object, Vue recursively converts every nested property into a reactive proxy (via `reactive()` internally). Mutating `obj.someKey` anywhere in the structure triggers watchers automatically.
- **`reactive(obj)`** — the same deep proxying, minus the `.value` wrapper; designed for objects, not primitives.
- **`shallowRef(value)`** — only `.value` itself is watched. The contents are never proxied. Mutating `shallowData.value.key = 'x'` is invisible to Vue — you must reassign `.value` entirely to signal a change.
- **`shallowReactive(obj)`** — like `reactive`, but only top-level keys are tracked; nested objects remain plain, unproxied values.
- **`toRefs(reactiveObj)`** — converts each property of a `reactive` object into its own standalone `Ref`, specifically so you can destructure without losing reactivity. This solves the destructuring trap from Level 2: `const {x} = reactive({x: 1})` gives you a disconnected plain number, but `const {x} = toRefs(reactive({x: 1}))` gives you a live `Ref<number>` that still tracks. This matters most at the boundary between a composable and the component consuming it, where destructuring the composable's return value is natural and common.

The governing rule: **use the shallowest wrapper that still gives you the reactivity you actually need.** Deep-proxying a 2,000-key object on every mutation carries real, measurable overhead — walking the whole structure to wrap every nested property. `shallowRef` pays only the cost of a single `.value` assignment, no matter how large the object behind it is.

The tradeoffs are visible under direct measurement: mutating one key on a deep `ref` triggers Vue's proxy to walk the dependency graph on that single write — even though only one value changed. Mutating one key on a `shallowRef` requires you to spread the object into a new copy first (a cost of its own) and reassign `.value`; Vue never walks the interior, it only sees ".value changed" and triggers once — for genuinely huge objects this wins, but for small ones the spread overhead can dominate and make it *slower*, not faster. Replacing an entire deep `ref` forces Vue to recursively re-proxy every property of the new object immediately — visible as a real cost spike. Replacing an entire `shallowRef` is the fastest path available: one `.value` write, one trigger, zero interior proxying.

The practical decision rules: use `ref` for primitives and small-to-medium objects where automatic inner tracking is worth its cost. Use `shallowRef` for large datasets, externally-owned objects (a parsed JSON blob you don't mutate piecemeal), or anything you replace wholesale rather than mutate in place. Use `reactive` for a component-local state bag of related fields. Use `toRefs` any time you need to destructure a `reactive` object without silently discarding its reactivity.

**Prove it:** Build a 2,000-key object large enough to make the deep-vs-shallow cost difference visible under `performance.now()` timing. Wire up parallel "mutate one key" and "replace all" operations for both a `ref` and a `shallowRef` version of the object, with trigger counters and timing bars, so the cost difference is directly observable rather than theoretical. Add a `toRefs` panel demonstrating safe destructuring of a `reactive({x, y})` point feeding a `computed(distance)`.

---

## Level 5 — Teleport, KeepAlive & Custom Directives

**Capability:** Use Teleport, KeepAlive, and custom directives for DOM/lifecycle needs that fall outside normal data bindings.

**Concepts in this level's cluster:** `<Teleport>`, `<KeepAlive>`, `onActivated`/`onDeactivated`, custom directives, directive lifecycle hooks, `withDirectives`.

**Teaching**

Three built-in escape hatches solve three problems that plain reactive bindings can't: DOM placement, instance lifecycle preservation, and imperative DOM access.

**Teleport** is a wormhole. You write a component in one logical place in your code — right next to the button that opens it, say — but Vue physically moves its rendered DOM output to a different location on the page. The canonical case is modals: you want the dialog authored next to its trigger for code clarity, but the DOM node must sit at the top of `<body>` so no ancestor's `overflow: hidden` or stacking context can clip it or bury it under other z-indexed content. `<Teleport to="selector">` takes everything inside it and, after mount, moves those nodes to the first element matching `selector`. From Vue's perspective — props, events, reactivity, component tree — nothing changes; only DOM placement differs. The target selector must already exist in the document when Teleport mounts (the convention is a dedicated `<div id="portal-root">` near the bottom of `<body>`). In render functions, this is `h(Teleport, {to: '#id'}, () => [...children])`.

**KeepAlive** is tabbed browsing for components. Normally, when a `v-if` or router navigation removes a component from the tree, Vue *destroys* it — state wiped, timers cleared, DOM torn down. `<KeepAlive>` intercepts that: instead of destroying the instance, Vue detaches it from the live DOM and holds it in an internal cache (keyed by component name or the `key` prop). When the component reappears in the tree, Vue re-attaches the *same cached instance* rather than creating a fresh one — scroll position, typed text, any local state, all preserved exactly as left. Two new lifecycle hooks exist only for kept-alive components: **`onActivated`** fires when a cached instance is re-attached (the cache-hit equivalent of `onMounted`), and **`onDeactivated`** fires when an instance moves into the cache (the equivalent of `onUnmounted` for that path). You can bound memory use with the `max` prop (LRU eviction) and control which components are eligible with `include`/`exclude`.

**Custom directives** are for reaching past Vue's declarative reactivity model to touch a raw DOM element imperatively — the case where something can't be expressed as a data binding at all. The textbook example is autofocus: "focus this input when it mounts" isn't a value you can bind, it's an imperative action that must happen once, at a specific DOM lifecycle moment. A directive is an object whose hooks mirror the component lifecycle — `beforeMount`, `mounted`, `beforeUpdate`, `updated`, `beforeUnmount`, `unmounted` — and each hook receives the raw DOM element directly. `mounted` is the workhorse: it fires after the element exists in the DOM, so any imperative DOM API call is safe there. Directives are registered globally (`app.directive('name', def)`) or locally on a component's `directives` option; in templates you invoke them with `v-name`; in render functions you wrap the vnode with `withDirectives(h(...), [[directive, value]])`. Beyond autofocus, directives are the right tool for attaching a third-party library to a `<canvas>`, or measuring an element's size before first paint — anything with no natural prop/binding shape.

**Prove it:** Build a demo with three sections. A Teleport-based modal whose DOM you can verify (via the Elements panel) lives as a sibling of the app root rather than nested inside it. A tabbed KeepAlive demo (Counter/Notes/Colors tabs) with a toggle to turn KeepAlive off and on, showing state survives tab switches only when it's on, with `onActivated` fire counts displayed. A custom-directive-equivalent autofocus behavior on an input, with the directive definition code shown alongside.

---

## Level 6 — Pinia + Vue Router: Authenticated SPA

**Capability:** Build an authenticated SPA with Pinia as the state source of truth and Vue Router's guards as gatekeepers.

**Concepts in this level's cluster:** Pinia (`defineStore`, `useStore`), Vue Router (`createRouter`, `createWebHashHistory`, `router.beforeEach`), navigation guards, route `meta` flags, `defineAsyncComponent` / lazy loading, `useRouter()`/`useRoute()`.

**Teaching**

The keycard-building metaphor: the doors (routes) don't check permissions themselves. A central security desk (the navigation guard) intercepts every entry attempt and consults an employee database (the Pinia store) before unlocking anything. This separation of concerns is the entire point of the pattern — components never ask "am I allowed to be here?"; that logic lives in exactly one place.

**Pinia** is Vue's official state-management library, the successor to Vuex. A store is defined with `defineStore('id', {state, getters, actions})`. Once installed via `app.use(pinia)`, *any* component or guard can call `useSessionStore()` and get a reactive reference to the *same shared instance* — it's a Proxy underneath, exactly like `reactive`, so reads are tracked and writes trigger reactive updates across every consumer simultaneously, with no manual broadcasting.

**Vue Router** manages a URL-driven component tree: routes are declared as `path → component` mappings with an arbitrary `meta` object carrying flags like `requiresAuth` or `requiresAdmin`. `createWebHashHistory()` keeps navigation inside the URL hash (`#/home`), which needs no server configuration — convenient for embedded demos, though production SPAs often use full history-mode routing instead.

**Navigation guards** — registered via `router.beforeEach` — run before every route transition. A guard receives the target route and returns `true` to allow it, a path string to redirect elsewhere, or `false` to cancel the navigation outright. The guard reads `to.meta` flags and calls `useSessionStore(pinia)` — note it must pass the Pinia instance explicitly, because a guard executes outside any Vue component's setup context, so the usual implicit instance lookup isn't available. The full flow for a role-gated route: `router.push('/admin')` fires the guard, which reads `session.isAdmin` from Pinia; if false, it returns `'/dashboard'` and the admin component never even loads; if true, it resolves the (possibly async) component and the route renders with Pinia-backed data.

**Lazy loading** via `defineAsyncComponent` defers a component module's load until its route is first visited, rendering a loading state in the interim. In production this pairs with dynamic `import()` for genuine code-splitting — smaller initial bundles, work deferred until actually needed.

The design lesson underneath all of this: keep authorization logic centralized. Credential checks live inside a Pinia *action* (`session.login()`), not scattered across components. The guard is the single checkpoint every protected route passes through. Any component that needs to know "am I logged in" or "what's my role" reads it reactively from the same store everyone else reads from — a login/logout event log rendered from `session.loginLog` (a plain Pinia state array) is a second, independent consumer of the exact same source of truth, requiring zero props and zero events to stay current.

**Prove it:** Build a hash-routed SPA with a login form backed by a Pinia `session` store (`login()`/`logout()` actions, `isLoggedIn`/`isAdmin` getters), a `router.beforeEach` guard enforcing `requiresAuth` and `requiresAdmin` meta flags with redirects, an admin-only route lazy-loaded via `defineAsyncComponent`, and an activity log view that reads the same Pinia state array as a second consumer with no props threaded to it.

---

## Level 7 — Nuxt Hydration Model

**Capability:** Understand Nuxt's SSR + hydration model well enough to diagnose and fix hydration mismatches.

**Concepts in this level's cluster:** server-side rendering (SSR), hydration, `__NUXT_DATA__` payload, hydration mismatches (time-dependent values, environment branches), `<ClientOnly>`, `useFetch` vs `$fetch`, `useNuxtApp().isHydrating`.

**Teaching**

The film-prop metaphor: a stage crew builds a fake cardboard door (server-rendered HTML — looks real, ships fast) before the actor arrives. When the actor (the Vue runtime) shows up, they swap in a real, working hinge-by-hinge door without the audience noticing the substitution. That swap is **hydration** — and it only works flawlessly if the real door's blueprint matches the cardboard one exactly. If the blueprints differ, the crew tears down the cardboard and rebuilds from scratch: a hydration mismatch, and a full client-side re-render that throws away the entire performance benefit SSR was supposed to provide.

**Server-side rendering:** Nuxt runs your Vue component in a Node.js environment, calls `useFetch` to hit your server routes, and serializes the result into both raw HTML and a JSON payload embedded in the page (`__NUXT_DATA__`). This HTML arrives in the browser and is visible *before any JavaScript executes at all* — the page's first paint requires zero client-side work.

**Hydration:** once Vue's runtime loads client-side, it reads `__NUXT_DATA__` — so it does *not* re-fetch anything — and calls `hydrate()` instead of `mount()`. The hydrator walks the existing server-rendered DOM node-by-node, comparing each node against what Vue's own virtual-DOM tree would produce. For every matching node, it simply *attaches* event listeners and reactive bindings to the existing element — no new DOM is created, the existing DOM is adopted in place.

**Mismatches** happen when a node in the server HTML doesn't match what Vue would render client-side, producing a `[Vue warn] Hydration ... mismatch` and forcing Vue to patch or fully replace that subtree. There are two canonical causes worth memorizing because they recur constantly in real Nuxt apps:

1. **Time-dependent values** — `Date.now()`, `Math.random()`, `new Date()` — evaluate to one value on the server and a different value milliseconds later on the client. Even a 40ms gap is enough to produce a mismatch on every single page load.
2. **Environment branches** — code checking `process.client` or `typeof window !== 'undefined'` that renders *extra* DOM nodes on the client the server never emitted at all. This is a structural mismatch (node count differs), not just a content mismatch, and it forces Vue to discard and rebuild the entire affected subtree rather than patch a single text node.

**The fix for environment branches** is Nuxt's built-in `<ClientOnly>` component (or an equivalent `isMounted` guard pattern). The server renders *nothing at all* inside `<ClientOnly>`; the client defers inserting that content until *after* hydration has fully completed (internally, roughly a `nextTick` after hydration), so the client-only content never participates in the node-by-node comparison in the first place. Server HTML has, say, 3 `<li>` nodes; Vue hydrates against exactly 3 nodes — a clean match; only afterward does the extra content get inserted as an ordinary reactive update, with no warning and no wasted subtree rebuild.

**`useFetch` vs `$fetch`:** `useFetch('/api/posts')` is Nuxt's isomorphic data-fetching composable — it runs during SSR on the server and serializes its result into the page payload; on the client, it reads from that payload instead of re-fetching, so there's no duplicate network request. `$fetch` (or a raw `fetch` call) always performs a genuine HTTP call, meaning it *always* client-fetches and cannot participate in SSR data delivery. The rule of thumb: use `useFetch` for any data a page needs at first render; reserve `$fetch` for mutations or data only needed after user interaction.

**Prove it:** Build a scenario selector showing four side-by-side comparisons of server-emitted HTML vs. client-rendered output: (1) correct SSR with `useFetch` — no mismatch; (2) a `Date.now()`-in-template mismatch, with the actual `[Vue warn]` message text shown including server vs. client values; (3) a client-only environment-branch mismatch showing the extra node and the full-subtree-rebuild consequence; (4) the same client-only content correctly deferred via `<ClientOnly>`, hydrating cleanly with zero warnings.

---

## Level 8 — Reactivity Internals: Track/Trigger, Scheduling, Vapor Mode

**Capability:** Explain Vue's Proxy-based reactivity engine, effect scheduling, and Vapor mode from first principles rather than by memorized API rules.

**Concepts in this level's cluster:** ES Proxy `get`/`set` traps, `track`/`trigger` functions, "effect" as the unit Vue manages, `activeEffect` global pointer, why `.value` is structurally required, deep vs. shallow proxying at the mechanism level, microtask-batched effect scheduling, `flush: 'sync'` and watcher cascades, `effectScope()`, `getCurrentInstance()`, `triggerRef`, Vapor mode.

**Teaching**

Everything you've used through Level 7 — `ref`, `computed`, `watch`, component re-renders — is built on exactly one mechanism: a dependency graph that constructs *itself* at runtime by watching what your code reads. The spreadsheet metaphor returns here in its most literal form: a formula `=A1*B1` doesn't get told which cells it depends on — the sheet watches while the formula evaluates, notices it reads A1 and B1, and records those as dependencies. Change A1, and only formulas that read A1 recompute. Vue does exactly this, at runtime, for arbitrary JavaScript.

**Track and trigger**, precisely:

1. Vue wraps reactive objects in an ES Proxy. The proxy's `get` trap calls `track(target, key)`, which adds the *currently-running effect* to a `Set` stored under `target[key]`. The proxy's `set` trap calls `trigger(target, key)`, which re-runs every effect in that set.
2. An **effect** is any function Vue manages internally: a component's render function, a `computed` getter, a `watchEffect` callback, a `watch` source evaluation. Before running such a function, Vue sets a global `activeEffect` pointer to it. Every reactive `get` that fires *while `activeEffect` is set* records that effect as a dependency of whatever was read. After the function returns, Vue clears the pointer. This is the entire trick: dependency tracking isn't declared, it's *observed* during execution.
3. **Why `.value`, precisely:** a JavaScript primitive like `42` is passed by value — you structurally cannot put a Proxy on a bare `42`. Wrapping it in `{value: 42}` gives you an object, and *now* the Proxy's `get`/`set` traps have something to intercept when you read or write `.value`. `reactive()` skips this wrapper because its argument is already an object with real property keys to proxy. This asymmetry is not an API design preference — it is a direct consequence of JavaScript's value semantics for primitives.
4. **Deep vs. shallow, mechanically:** `ref({nested: {count: 0}})` recursively wraps every nested object in a Proxy *at access time*, so a read at any depth is tracked. `shallowRef` proxies only the top-level `{value}` box — it tracks when `.value` is replaced wholesale, but not when a property inside the current value is mutated, because that inner object was never wrapped in a proxy at all. This is the mechanism behind the Level 4 performance rule: use `shallowRef` for large external data structures you control mutation of directly and don't want Vue's recursive wrapping overhead on.
5. **Effect scheduling:** by default, Vue queues triggered effects into a microtask and flushes them once per tick (a `Promise.then` callback after all synchronous mutations in that tick complete). This is why ten synchronous writes to the same ref in a row produce exactly one re-render, not ten — Vue batches. `{flush: 'sync'}` bypasses this queue entirely and runs the watcher *inline*, inside the triggering `set` call itself. Chaining sync watchers creates a **watcher cascade**: A writes B, B's sync watcher fires immediately (still inside A's write) and writes C, C's sync watcher fires immediately, and so on — multiple fully synchronous render/update passes within a single call frame, where Vue's default batching would have collapsed all of it into one. The fix in real code is almost always: remove `flush: 'sync'` unless you specifically need the updated value synchronously before the next paint, or restructure so watchers don't chain-write reactive state into each other.
6. **Vapor mode** is Vue's upcoming compiler mode that generates code updating the DOM *directly* from reactive reads, with no virtual-DOM diff step at all. Where the standard vDOM approach compares two trees and patches the differences, Vapor sets up fine-grained effect functions that target one specific DOM node or attribute each. The same track/trigger engine described above powers both approaches — the difference is entirely in what the effect *does* when it fires: standard Vue patches a subtree via vDOM diffing; Vapor patches a single attribute or text node directly, skipping the diff entirely.

A minimal ~55-line hand-rolled version of this engine (`makeRef`/`makeReactive`/`track`/`trigger`/`makeEffect`) demonstrates the whole model is really this small: `makeEffect` sets `activeEffect`, runs the function (which reads reactive values and records itself as a dependent on each), then clears `activeEffect`. Every subsequent write to a tracked value finds the recorded effect and re-runs it. Everything else Vue does — `computed` caching, `watch` old/new values, component instances, scheduling — is ergonomics and optimization layered on top of exactly this.

Tooling for debugging internals: `triggerRef(ref)` manually fires watchers on a `shallowRef` after an imperative inner mutation, the escape hatch for when you need shallow tracking but still must notify Vue that something changed. `effectScope()` groups multiple effects/watchers so they can all be stopped together in one call — important inside composables that set up several watchers and need one clean teardown path. `getCurrentInstance()` retrieves the currently-active component instance from inside a composable, useful when debugging which component owns a given watcher.

**Prove it:** Build a mini reactivity engine (`makeRef`, `track`, `trigger`, `makeEffect`) from scratch in under ~60 lines and prove it reactively recomputes a derived product when either of two source values changes. Separately, build a watcher cascade using two `watch(..., {flush: 'sync'})` calls chained together, and log each synchronous re-entry to show all three updates land within a single call frame. Add a deep-vs-shallow-ref demo where mutating a `shallowRef`'s inner property visibly does *not* fire a watcher, but replacing `.value` wholesale does.

---

## Level 9 — Component Library & Plugin System

**Capability:** Author a Vue plugin and component library with a clean, SSR-safe public API.

**Concepts in this level's cluster:** the plugin contract (`install(app, options)`), `app.component`, `app.config.globalProperties`, `app.provide`, `defineComponent` with prop validators and `emits`, SSR-safety, `app.use()` deduplication.

**Teaching**

The contractor-briefing metaphor: before a team starts work, you brief them once — house rules, shared tools, how to reach the office — and after that briefing every worker on the team knows the rules without you repeating yourself to each one. A Vue plugin *is* that briefing: call `app.use(MyPlugin)` once at app boot, and from that moment every component anywhere in the app can use `<UiButton>`, call `inject('$ui')`, or read `this.$ui`, with no per-file import required.

**The plugin contract** is deliberately minimal: an object (or function) with an `install(app, options?)` method. `app.use(plugin, options)` simply calls `plugin.install(app, options)` — that's the complete API surface. Inside `install`, you have full access to the `app` instance to do three things:

- **`app.component(name, comp)`** — globally registers a component so every template in the app can use `<UiButton>` as if it were a native HTML element, with zero import statements anywhere it's used.
- **`app.config.globalProperties.$ui = config`** — attaches a property to every component instance, so Options API components access it as `this.$ui` and templates can reference `$ui` directly.
- **`app.provide(key, value)`** — makes a value available to any component or composable calling `inject(key)`; this is the Composition-API-native channel for distributing plugin configuration, and it plays cleanly with TypeScript generics via a typed `InjectionKey<T>`.

**Component authoring for a library** differs subtly from authoring app-internal components: a well-built library component uses `defineComponent` with explicit `props` and `emits` declarations. Prop `validator` functions give runtime warnings in development ("invalid variant: purple") with zero TypeScript overhead required in production — this is exactly the pattern real component libraries like Vuetify and Naive UI use, because a library's callers are not in your codebase and can't be trusted to only pass valid values, so runtime validation carries its weight. Declaring `emits` explicitly lets Vue optimize event handling internally and documents the component's full public surface area in one place — a consumer reading the component definition can see every event it can fire without reading the implementation.

**SSR considerations** matter specifically because plugins are meant to be dropped into arbitrary apps, some of which render on the server. A plugin that only touches `app.component`, `app.config.globalProperties`, and `app.provide` is inherently SSR-safe — none of those touch `window` or the DOM at all. The moment a component needs a genuine browser API (positioning a tooltip, measuring an element, initializing an animation library), that code must be explicitly guarded — by `onMounted` (which never runs during SSR) or a client-only wrapper (recall `<ClientOnly>` from Level 7). Publishing a plugin that correctly separates SSR-safe registration from browser-only behavior is what actually separates "a component library" from "a folder of components that happen to work in one app."

A concrete plugin implementation ties all of this together: `UiLibPlugin.install(app, options)` merges `options` over `DEFAULT_CONFIG`, loops over a `COMPONENTS` registry calling `app.component(name, comp)` for each one, then sets both `app.config.globalProperties.$ui = config` (for Options API consumers) *and* `app.provide('$ui', config)` (for Composition API consumers) — covering both consumption styles from one install call. The consumer side collapses to a single line: `app.use(UiLibPlugin, {prefix: 'Ui', theme: 'dark'})`. Vue deduplicates `app.use()` automatically — calling `use` twice with the same plugin is a safe no-op — which matters because shared setup code (e.g. a test harness, or multiple entry points) can call it defensively without risk.

Edge cases worth noting from real library components: a `disabled` prop should combine both the native HTML `disabled` attribute *and* a `pointer-events-none` class, because CSS alone doesn't reliably block every event path a determined user interaction can trigger. Optional slots should degrade gracefully — a component should render correctly with just a `title` prop and no slot content at all, not assume the slot is always filled.

**Prove it:** Build three library components (`UiButton` with `variant`/`size`/`disabled` props and validators; `UiAlert` with an ARIA `role="alert"` landmark and a `type`-driven color/icon lookup table; `UiBadge` with a validated `color` prop) and a `UiLibPlugin` whose `install` registers all three globally, sets `app.config.globalProperties.$ui`, and calls `app.provide('$ui', config)`. Demonstrate the one-line consumer install (`app.use(UiLibPlugin, {...})`) and a sandbox toggling every prop live.

---

## Level 10 — Cross-Framework Islands

**Capability:** Design multi-framework "island" architectures with isolated runtimes and explicit, minimal seams.

**Concepts in this level's cluster:** the mount/cleanup contract (`mount(el) → cleanup fn`), island isolation, `createApp` as an isolation boundary, why islands beat a monolithic SPA for incremental migration, Nuxt's selective hydration (`<NuxtIsland>`), coordinating independent runtimes through a neutral shell.

**Teaching**

The shopping-mall metaphor: each store owns its own interior — one uses IKEA shelving, another custom millwork, a third is just open space — and the mall doesn't care, because it only provides the slot (the storefront) and the power (electricity, structure). The stores don't know about each other; they fill their space and leave when asked, without the mall or neighboring stores needing to understand their internals. Island architecture applies this to a web page: a **shell** carves the page into named slots, each **island** mounts into its own slot running whatever framework it wants (or no framework at all), and exposes exactly one function: `cleanup`. When the user navigates away, the shell calls every cleanup handle in order. No framework ever reaches into another island's DOM.

**The mounting contract** every island reduces to is deliberately tiny:

```
mount(el: HTMLElement) → () => void   // cleanup
```

Vue provides this natively: `createApp(Component).mount(el)` to start, `app.unmount()` to stop — that unmount call *is* the cleanup function. A vanilla-JS island is just a plain function that appends DOM nodes and returns a function that removes them and detaches any listeners. A React island would be `createRoot(el).render(...)` paired with `root.unmount()`. The shell holds an array of these opaque cleanup handles and calls them all on teardown — it never needs to know *what* framework produced each one, only that calling the handle tears it down.

**Why islands over one big SPA:** in a traditional single-page app, every component lives inside one shared framework tree. Migrating that app from Vue to React (or the reverse) means a big-bang rewrite, because there is no natural seam anywhere in the tree — everything is entangled through shared reactivity, shared component context, shared build pipeline. Islands make the seam *explicit and load-bearing*: each island is an independently deployable boundary. You can rewrite Island 1 in React today while Island 2 stays on Vue, ship both simultaneously, and end users never perceive a discontinuity between them. This is precisely the architectural judgment call an engineer makes when joining a large, already-shipped product: a greenfield project can commit to one framework cleanly, but an existing product frequently cannot afford a full rewrite — islands let the stack evolve incrementally, team by team, feature by feature, without ever freezing feature work for a rewrite.

**Nuxt / SSR fit:** in a real Nuxt application, island architecture means server-rendering the page shell as static HTML and then **selectively hydrating** only the genuinely interactive islands — the rest of the page ships as pure zero-JS HTML that never needs a framework runtime at all. Nuxt's `<NuxtIsland>` component (and the broader edge-platform direction Nuxt is heading) formalizes exactly this pattern: each island hydrates independently of the others, which directly reduces both time-to-interactive and total shipped JS bundle size, since islands that are never interacted with never need their JS to execute.

**`createApp` as the isolation boundary:** each call to Vue's `createApp` creates a fully isolated application instance — its own component tree, its own reactivity scope, its own plugin registry, its own `provide`/`inject` context. Mounting two separate `createApp` instances on the same page produces two genuinely independent Vue worlds: they cannot `inject` values from each other, and they do not share Pinia stores unless you deliberately build a bridge between them (e.g., a shared event bus or a manually passed reference). This isolation is not a limitation to work around — it *is* the island property that makes the architecture safe: nothing about Island 1's internals can accidentally leak into or corrupt Island 2.

A concrete two-island system demonstrates the full pattern: a Vue-based "sentiment analyzer" island where `text` is a `ref`, `words` and `score` are `computed`s derived from it, and a progress bar width is itself a further `computed` mapping score to a percentage — everything derived, nothing manually pushed, exactly the Level 1 model scaled into an isolated widget. Alongside it, a zero-framework vanilla-JS "easing visualizer" island that builds DOM imperatively, tracks its own event listeners in an array so its returned cleanup function can remove every one of them, and uses `requestAnimationFrame` to force a style recalculation before applying a CSS transition (ensuring the animation's start position is actually painted before the transition begins, rather than the browser collapsing the initial and final states into one jump). The shell coordinating both uses Vue's `ref`-callback trick to detect when each slot element appears in the DOM, mounts the corresponding island exactly once, stores its cleanup handle, and calls every stored cleanup inside its own `onUnmounted` — proving the shell needs zero framework-specific knowledge of what it's tearing down.

**Prove it:** Build an `IslandShell` that owns two DOM slots and a shared reactive event log both islands write into. Mount a Vue `createApp` sentiment-analysis widget (text → computed word/score/label/color chain) into one slot and a vanilla-JS easing-curve visualizer (imperative DOM, tracked listeners, `requestAnimationFrame`-driven CSS transition) into the other. Prove isolation by showing neither island can read the other's internal state directly, and prove clean teardown by navigating away mid-animation and confirming the vanilla island's listeners are actually removed.

---

## Glossary

- **`ref`** — reactive wrapper for a single value of any type; accessed via `.value`; deeply proxies nested objects.
- **`reactive`** — deep reactive wrapper for a plain object; properties accessed directly, no `.value`; cannot wrap primitives; never destructure it directly.
- **`computed`** — a derived, cached reactive value that only recomputes when one of its tracked dependencies changes.
- **track** — the operation where a proxy's `get` trap records the currently-running effect as a dependent of the property being read.
- **trigger** — the operation where a proxy's `set` trap re-runs every effect recorded as depending on the property being written.
- **effect** — any function Vue manages for reactivity purposes: a render function, a `computed` getter, a `watchEffect` callback, a `watch` evaluation.
- **fine-grained reactivity** — Vue's model of updating only the specific DOM nodes/computations whose tracked dependencies actually changed, rather than diffing the whole tree.
- **`watch`** — explicit, lazy-by-default reactive callback that receives `(newVal, oldVal)`; supports `{immediate, deep, flush}`.
- **`watchEffect`** — eager, auto-tracking reactive callback with no old value; tracks whatever it reads on each run.
- **`shallowRef`** — reactive wrapper that only tracks whole-`.value` replacement, never interior mutation.
- **`shallowReactive`** — reactive wrapper that only tracks top-level keys of an object; nested objects are plain.
- **`toRefs`** — converts each property of a `reactive` object into a standalone `Ref`, preserving reactivity through destructuring.
- **composable** — a plain function, called inside `setup()`, that encapsulates reusable reactive logic (state + lifecycle) and returns live refs.
- **scoped slot** — a slot that receives scope data from the child component and returns the parent's chosen rendering for it.
- **provide/inject** — a mechanism for passing a value (often a `ref`) from an ancestor to any descendant without prop drilling.
- **`<Teleport>`** — moves a component's rendered DOM to a different location in the document while preserving its logical position in the component tree.
- **`<KeepAlive>`** — caches a component instance instead of destroying it when removed from the tree, preserving its state across remounts.
- **`onActivated` / `onDeactivated`** — lifecycle hooks unique to `KeepAlive`'d components, firing on cache re-attach / cache-store respectively.
- **custom directive** — an object with DOM-lifecycle hooks (`mounted`, `updated`, etc.) for imperative element access outside data bindings.
- **Pinia** — Vue's official state-management library; `defineStore` + `useStore()` gives every consumer a reactive reference to one shared instance.
- **navigation guard** — a `router.beforeEach` callback that runs before each route transition and can allow, redirect, or cancel it.
- **hydration** — the process by which Vue attaches reactivity/listeners to existing server-rendered DOM rather than creating new DOM.
- **hydration mismatch** — a discrepancy between server-rendered HTML and the client's first render, forcing a patch or full subtree rebuild.
- **`<ClientOnly>`** — Nuxt component that renders nothing on the server and inserts its content only after hydration completes.
- **`activeEffect`** — Vue's internal global pointer to the currently-running effect, used during track to know what to record a dependency against.
- **watcher cascade** — a chain of `flush: 'sync'` watchers triggering each other synchronously within a single call frame, bypassing Vue's normal batching.
- **Vapor mode** — Vue's upcoming compiler mode that updates the DOM directly from reactive effects, skipping virtual-DOM diffing entirely.
- **plugin (`install(app, options)`)** — the contract for packaging global component registration and shared config into one `app.use()` call.
- **island architecture** — a pattern where independent framework runtimes each own a DOM slot and expose only a `mount`/`cleanup` contract to a neutral shell.
- **`createApp`** — creates a fully isolated Vue application instance with its own component tree, reactivity scope, and provide/inject context.
