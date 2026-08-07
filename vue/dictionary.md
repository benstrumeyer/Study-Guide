---
title: "Vue — Dictionary"
tags: [vue, study-guide, dictionary, frontend]
---

# Vue — Dictionary

Every term this guide's ten lessons actually use, defined the way they use it. Alphabetical, grouped by first letter.

Companion route up: [./concepts.md](./concepts.md) · self-assessment: [./rubric.md](./rubric.md)

---

## A

**`activeEffect`**
Vue's internal, currently-running-effect pointer. Before running an effect (a render function, a `computed` getter, a `watchEffect` callback), Vue sets this global pointer to that effect; every reactive `get` that fires while it's set records the effect as a dependency. After the function returns, the pointer is cleared. This is the whole mechanism behind "Vue automatically knows what a `watchEffect` depends on."

**`app.component(name, comp)`**
Globally registers a component on an app instance so every template in that app can use it (e.g. `<UiButton>`) with no per-file import. The core call inside a plugin's `install` method — see *plugin install contract*.

**`app.unmount()`**
Tears down a Vue application instance created by `createApp` — stops all reactivity, removes the DOM, and runs `onUnmounted` on every component in the tree. The return value of the lab's `mount(el)` hook is a cleanup function that calls this, so navigating away from a PoC tears the Vue app down cleanly.

---

## C

**`ClientOnly`**
A Nuxt built-in component that renders nothing on the server and inserts its content on the client only after hydration completes, so that content never participates in the server/client node-by-node comparison. The standard fix for a *hydration mismatch* caused by a client-only environment branch (e.g. code that checks `process.client`).

**`computed`**
A derived, cached reactive value: `computed(() => …)` re-runs its getter only when one of the reactive values it read has changed, and returns the cached result otherwise. The rule of thumb this guide repeats: derive with `computed` whenever a value can be calculated from other state — never store a second variable (like `isValid`) that you have to remember to keep in sync.

**Composable**
A plain function, called inside `setup()`, that encapsulates reactive logic — state, `computed`s, watchers, lifecycle hooks — and returns whatever reactive state its caller needs (typically a bag of `ref`s). Hooks like `onMounted`/`onUnmounted` called inside a composable register against the currently-active component instance, which is the only "magic" involved: calling the composable inside `setup` ties its lifecycle to the host component. `useMouse` and `useFetch` are the guide's examples.

**Composition API**
Vue's function-based API style — `setup()`, `ref`, `computed`, `provide`, `inject`, and the rest — used throughout this guide instead of the Options API. Its defining advantage is *extractability*: logic expressed as plain function calls (composables) can be pulled out and reused, which options like `data()`/`mounted()` (Options API instance hooks) cannot.

**`createApp`**
Creates a fully isolated Vue application instance — its own component tree, reactivity scope, plugin registry, and `provide`/`inject` context — and returns an object with `.mount(el)`. Calling `createApp` more than once on a page produces genuinely separate Vue worlds that cannot `inject` from each other or share a store unless explicitly bridged; this isolation is what makes island architecture possible.

**Custom directive**
An object with DOM-lifecycle hooks (`beforeMount`, `mounted`, `beforeUpdate`, `updated`, `beforeUnmount`, `unmounted`) that receive the raw DOM element, for imperative work that has no clean reactive-binding expression — autofocus, attaching a third-party library to a `<canvas>`, measuring an element's size. Registered globally with `app.directive(name, def)` or locally via a component's `directives` option; invoked in templates as `v-name`.

---

## D

**Deep option**
The `{ deep: true }` option on `watch`, which recursively tracks nested properties of an object source so the callback fires on any change inside it, not just a top-level reassignment. Expensive on large objects — this guide's advice is to prefer targeting a specific getter over reaching for `deep`.

**`defineAsyncComponent`**
Wraps a lazy import so Vue renders a loading slot until the module resolves, without needing a full `Suspense` boundary. Used for route-level code-splitting — e.g. deferring an admin panel's module load until a user with the right role first navigates to it.

**`defineComponent`**
Vue's typed component factory, used for any component that needs explicit `props`, `emits`, or full TypeScript inference. Not required when using render functions for a small PoC, but standard for library-quality components — see *prop validator* and *emits*.

**`defineStore`**
Pinia's function for declaring a store: `defineStore('id', { state, getters, actions })`. Once the returned `useXStore()` composable is called, every caller — components, composables, navigation guards — shares the *same* reactive instance; reads are tracked and writes trigger updates across every consumer at once.

---

## E

**Effect**
Any function Vue manages by pointing `activeEffect` at it while it runs: a component's render function, a `computed` getter, a `watchEffect` callback, or a `watch` source/callback pair. Every reactive read inside an effect while it's active gets recorded as a dependency of that effect.

**`effectScope`**
Groups multiple effects and watchers so they can all be stopped together with one call, instead of tracking and calling each `stop()` individually. Useful inside composables that set up several watchers at once.

**`emits`**
A component option declaring the events a component can emit. Paired with `props` on `defineComponent`, it documents the component's full public surface area and lets Vue optimize event handling — the library-authoring counterpart to *prop validator*.

---

## F

**Flush option**
The `{ flush }` option on `watch`, controlling *when* a triggered watcher actually runs relative to the render: `'pre'` (default, before the component re-renders), `'post'` (after the DOM patch, the default for `watchEffect`), and `'sync'` (inline, immediately inside the triggering write). `flush: 'sync'` is the mechanism behind a *watcher cascade* and should be reserved for cases that genuinely need the new value before the next paint.

---

## G

**`globalProperties`**
`app.config.globalProperties` — an object whose keys become available on every component instance for Options API access (e.g. `this.$ui`). The Options-API-facing half of a plugin's config distribution; `app.provide` is the Composition-API-facing half.

---

## H

**`h`**
Vue's hyperscript function for building a virtual DOM node imperatively — `h(Component, props, children)` — the underlying call that a `<template>` compiles to. Used directly (a *render function*) when a PoC needs to be one self-contained file with no SFC build step; semantics are identical to writing a template.

**Hydration**
The process by which Vue's runtime, given server-rendered HTML already in the browser, walks that existing DOM node-by-node instead of creating new nodes, and attaches event listeners and reactive bindings to each matching node. No DOM is created — it's adopted. Powered by calling `hydrate()` instead of `mount()`.

**Hydration mismatch**
What happens when a node in the server-rendered HTML doesn't match what Vue would render on the client during hydration — commonly caused by time-dependent values (`Date.now()`, `Math.random()`) that differ between the server render and the slightly-later client render, or by environment branches (`process.client` checks) that emit extra nodes the server never produced. Vue emits a `[Vue warn] Hydration … mismatch`, then patches or fully re-renders the affected subtree — silently refunding the performance SSR was supposed to buy.

---

## I

**Immediate option**
The `{ immediate: true }` option on `watch`, which overrides its default laziness and fires the callback once on setup with `oldVal = undefined` — making `watch` behave like `watchEffect` at initialization. Forgetting to pass it, and then being surprised `watch` didn't run on mount, is called out as the most common `watch` footgun.

**`inject`**
Reads a value made available higher in the component tree by a matching `provide` call. If the provided value is a `ref`, every injecting descendant sees the *same* ref — changes propagate through normal reactivity, with no event bus or prop drilling involved.

**`InjectionKey`**
A typed key (`InjectionKey<T>`) used with `provide`/`inject` instead of a bare string, so TypeScript can infer and check the injected value's type at every call site.

**Island architecture**
A page-composition pattern where the DOM is carved into named slots (a "shell"), and each slot ("island") mounts its own independent runtime — Vue, another framework, or none — exposing only a `mount(el) → cleanup` contract. Islands don't reach into each other's DOM; the shell just holds every cleanup handle and calls them on teardown. Lets one slot's framework be swapped without touching its neighbors.

---

## K

**KeepAlive**
A built-in wrapper component (`<KeepAlive>` / `h(KeepAlive)`) that, instead of destroying a component instance when it leaves the VDOM tree, detaches it from the live DOM and holds it in an internal cache. When the component reappears, Vue re-attaches the cached instance with its state intact rather than creating a fresh one. Supports a `max` prop (LRU cache size) and `include`/`exclude` filters.

---

## M

**Mount cleanup handle**
The function an island's mount call returns — for Vue, `createApp(...).mount(el)` paired with `app.unmount`; for a vanilla-JS island, a hand-written function that removes listeners and empties the container. Every island reduces to exactly this contract: `mount(el) → cleanup`. A shell collects these handles and calls them in order on teardown.

---

## N

**Named slot**
A slot identified by name — `slots.header()` in the child, filled by `<template #header>` in the parent — used for structural regions of a component (a caption, a footer) as opposed to per-row content. Contrast with *scoped slot*.

**Navigation guard**
A function registered via `router.beforeEach` that runs before every route transition, receives the target route, and returns `true` (allow), a path string (redirect), or `false` (cancel). Because a guard runs outside component context, it calls `useSessionStore(pinia)` with the Pinia instance passed explicitly rather than relying on injection.

---

## O

**`onActivated` / `onDeactivated`**
Lifecycle hooks available only inside components wrapped by `KeepAlive`. `onActivated` fires when a cached instance is re-attached to the live DOM (the cache-hit counterpart to `onMounted`); `onDeactivated` fires when the instance is moved into the cache instead of being destroyed (the cache counterpart to `onUnmounted`).

**`onMounted` / `onUpdated` / `onUnmounted`**
The three core lifecycle hooks, tied to fixed moments rather than to data changes: `onMounted` fires once after the component's first real DOM commit; `onUpdated` fires after every subsequent DOM patch; `onUnmounted` fires just before teardown. All three run through the same scheduler as `watch`/`watchEffect`, and `onUnmounted` is the conventional place to cancel watchers, remove listeners, and release other resources.

**Options API**
Vue's older, object-based component API — state in a `data()` function, methods in `methods`, lifecycle as named options like `mounted()`. Contrasted in this guide with the *Composition API*: Options API instance hooks cannot be extracted into standalone reusable functions the way Composition API calls can, which is the reason composables require the Composition API.

---

## P

**Pinia**
Vue's official state-management library. A store defined with `defineStore` becomes, once installed via `app.use(pinia)`, a single shared reactive instance reachable from any component, composable, or navigation guard by calling its `use...Store()` function — the same track/trigger system as any other reactive state, just instantiated once and read from many places.

**Plugin install contract**
Vue's entire plugin API: an object (or function) with an `install(app, options?)` method. Calling `app.use(plugin, options)` calls `plugin.install(app, options)`. Inside `install`, a plugin typically calls `app.component` (global registration), sets `app.config.globalProperties` (Options API access), and calls `app.provide` (Composition API access) — the three standard ways a plugin distributes itself through an app.

**Prop validator**
A `validator` function attached to a component prop definition that gives a runtime warning in development builds (e.g. "invalid variant: purple") if a caller passes a disallowed value — with zero cost in production and no TypeScript required. The standard way a component library documents and enforces its own API surface for callers outside the codebase.

**Provide**
`provide(key, value)` makes a value available to any descendant component that calls `inject(key)` with the same key, without threading it through props at every intermediate level. Typically called once near the root with a typed `InjectionKey`.

**Proxy**
The ES `Proxy` object Vue wraps around reactive state to intercept property reads (`get`) and writes (`set`). A `get` on a proxied property calls *track*; a `set` calls *trigger*. This proxy-based interception is the entire mechanism reactivity is built on — it's also why a primitive like `42` can't be made reactive directly and has to be boxed inside a `ref`'s `{ value }`.

---

## R

**Reactive**
`reactive(obj)` wraps a plain object in a deep reactive proxy — nested properties are recursively proxied, and you access them directly with no `.value`. It cannot wrap primitives, and destructuring a `reactive` object breaks tracking (the destructured value is a plain copy) unless you convert it with `toRefs` first.

**Reactive scheduler**
The microtask queue Vue uses to batch triggered effects — a `Promise.then` callback that flushes once per tick after all synchronous mutations in that tick have run. This is why ten synchronous writes to the same `ref` in one function produce a single re-render instead of ten. `watch`, `watchEffect`, and lifecycle hooks (`onUpdated`) are all scheduled through it.

**Ref**
`ref(value)` wraps a single value — primitive or object — in a reactive box accessed via `.value`. The `.value` indirection exists because a JavaScript primitive can't itself carry a Proxy; wrapping it in an object gives the proxy's `get`/`set` traps something to intercept. If the wrapped value is an object, Vue recursively converts its nested properties into reactive proxies too (via `reactive` under the hood).

**Render function**
A component body expressed as calls to `h(...)` instead of a compiled `<template>`. Semantically identical to a template — the compiler turns templates into render functions anyway — used in this guide's PoCs to keep a demo to one self-contained file with no SFC build step.

**Route meta**
An arbitrary `meta` object attached to a route definition (e.g. `{ requiresAuth: true, requiresAdmin: true }`), read by a *navigation guard* to decide whether to allow, redirect, or cancel a transition. Keeps permission logic declarative on the route rather than duplicated inside every view.

---

## S

**Scoped slot**
A slot the child invokes with data — `slots.cell({ row, col, value })` — so the parent's slot content can render differently per invocation while the child still owns the surrounding structure (the `<table>` boilerplate, row iteration). The parent decides *what* each cell looks like; the child decides *where* and *how often* to call the slot.

**Selective hydration**
Server-rendering a page's shell as static, zero-JS HTML and hydrating only the interactive islands within it, rather than hydrating the whole page as one tree. Reduces time-to-interactive and shipped JS by scoping hydration to exactly the slots that need it.

**`setup`**
The Composition API entry-point function where `ref`, `computed`, `watch`, lifecycle hooks, and composables are called; whatever it returns becomes available to the component's template (or render function). Hooks called inside a composable work correctly only because the composable itself is invoked from inside `setup` — that's what ties the composable's lifecycle to the host component's instance.

**Shallow option**
See *shallowReactive*, *shallowRef* — this guide doesn't use a `{ shallow: true }` flag; shallow tracking is chosen by using the shallow *wrapper functions* directly.

**`shallowReactive`**
Like `reactive`, but only the top-level keys of the object are proxied; nested objects inside it stay plain, unproxied values with no tracking.

**`shallowRef`**
A `ref` variant where only `.value` itself is watched — the contents of the wrapped object are never proxied, so mutating a property inside it (e.g. `shallowData.value.key = 'x'`) is invisible to Vue. You must reassign `.value` entirely to signal a change. Chosen for large datasets or external payloads you replace wholesale rather than mutate in place, since it skips the cost of deep proxying.

**Slot**
A render-function callback the parent passes to the child so the child can invoke it to get parent-supplied content at a specific point in its own output. See *named slot* and *scoped slot* for the two flavors used in this guide.

**SSR**
Server-side rendering — running a Vue component on the server (in this guide's case, Nuxt) to produce HTML before any client JavaScript runs, so the page is visible immediately. Paired with *hydration*, which is how the client-side Vue runtime later attaches reactivity to that pre-rendered HTML.

---

## T

**Teleport**
A built-in component (`<Teleport to="selector">` / `h(Teleport, { to })`) that, after mounting, physically moves its children's DOM output to a different element in the document — most commonly used for modals, so the dialog's DOM sits outside any ancestor whose `overflow: hidden` or stacking context would clip it. Props, events, and reactivity still flow normally through the component tree; only DOM placement changes.

**`toRefs`**
Converts each property of a `reactive` object into its own standalone `Ref`, so the object can be destructured without losing reactivity. Without it, `const { x } = reactive({ x: 1 })` gives a plain, disconnected number. Used at the boundary between a composable and the component consuming it.

**Track**
The half of Vue's reactivity mechanism that runs on a proxy `get`: it adds the currently-running effect (`activeEffect`) to the set of dependents recorded for that specific target-and-key. Tracking is how Vue learns, at runtime and with no manual declaration, exactly what a `computed` or `watchEffect` reads.

**Trigger**
The half of Vue's reactivity mechanism that runs on a proxy `set`: it looks up every effect previously tracked against that target-and-key and re-runs it (subject to the *reactive scheduler*'s batching). A write you make is invisible to Vue until trigger fires — which is why mutating inside a `shallowRef`'s value does nothing.

**`triggerRef`**
Manually forces the watchers on a `shallowRef` to re-run after you've deliberately mutated something inside its value imperatively. The escape hatch for when you want shallow tracking's performance but still need to notify Vue of an inner change yourself.

---

## U

**`useFetch`**
Nuxt's isomorphic data-fetching composable: it runs on the server during SSR, serializes the result into the page payload, and on the client reads from that payload instead of firing a second network request. Contrast with `$fetch` below.

**`$fetch`**
A thin wrapper around a real HTTP call (`ofetch`) that always performs an actual network request, on both server and client — meaning it never benefits from SSR's payload serialization the way `useFetch` does. Appropriate for mutations or data only needed after user interaction, not for a page's initial SSR data.

---

## V

**Vite**
The dev server and build tool powering this guide's shell; provides HMR (hot-module replacement) so edits show up without a full reload. Vue Single-File Components (`.vue` files) compile through the `@vitejs/plugin-vue` plugin — PoCs written as render functions with `h(...)` skip this compilation step entirely and work without it.

**Vue DevTools**
The browser extension used throughout this guide to inspect a live Vue app: the Components panel shows the component tree and current `ref`/`reactive`/`computed` values updating in real time; the Timeline tab shows exactly which effects (renders, watchers, computeds) fired and in what order; a Pinia tab time-travels store state; a Router tab shows the matched route and its `meta`; a Provide/Inject panel shows the full injection chain for a selected component.

**Vue Router**
Vue's official router: maps URL paths to components via route definitions that can carry a `meta` object, exposes `router.beforeEach` for navigation guards, and provides `useRouter()`/`useRoute()` as Composition API hooks for imperative navigation and reading the current route inside `setup()`.

---

## W

**Watch**
`watch(source, callback, options?)` — lazy by default (doesn't run until `source` changes), takes an explicit source (a `ref`, a getter, a `reactive` object, or an array of those), and calls its callback with `(newVal, oldVal)`. The right tool when you need to compare before-and-after or explicitly delay firing until after setup; see *immediate option*, *deep option*, *flush option*.

**Watcher cascade**
What happens when multiple `watch` calls use `flush: 'sync'` and each one's callback writes state that another synchronously-flushed watcher is watching: watcher A's write triggers watcher B immediately, inside A's own call frame, which may trigger watcher C, and so on — several synchronous update passes within one JS call stack, instead of the single batched pass Vue's default async scheduler would produce. The fix is usually to remove `flush: 'sync'` or restructure so watchers don't chain-write reactive state.

**`watchEffect`**
`watchEffect(fn)` — eager (runs immediately on setup) and auto-tracking: its first run is how Vue discovers which reactive values `fn` reads, by intercepting proxy reads during that execution, so there's no source list to maintain by hand. Gives the callback no old value; returns a `stop()` function for manual cancellation.

**`withDirectives`**
Applies a custom directive to a vnode inside a render function — `withDirectives(h(...), [[directive, value]])` — the manual equivalent of what the template compiler does automatically whenever it sees `v-name` in an SFC.
