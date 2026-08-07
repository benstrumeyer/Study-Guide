# Teleport, KeepAlive & custom directives

> Vue's built-in escape hatches: Teleport moves DOM nodes out of your component tree into any target on the page; KeepAlive prevents a component from being destroyed when it leaves the screen; custom directives give you a clean hook for imperative DOM access.

## Intuition

**Teleport** is like a wormhole. You write a component in one place in your code, but Vue physically teleports its DOM output to a completely different location on the page. The canonical use case is modals: you want the dialog to live logically next to the button that opens it, but the DOM node must sit at the top of `<body>` so no parent's `overflow: hidden` or `z-index` stacking context can clip or bury it.

**KeepAlive** is like tabbed browsing. When you close a browser tab you lose your place; your scrollPosition, your typed text, your video timestamp — gone. KeepAlive is Vue's "keep the tab alive in the background" switch. When a component is wrapped in `<KeepAlive>`, unmounting it doesn't destroy the instance — it's just parked. Re-mounting it restores the exact instance, state included.

**Custom directives** are for when you need to reach past Vue's reactivity model and touch a DOM element imperatively. The most common example is autofocus: you can't express "focus this input when it mounts" as a data binding, but you can express it as a directive hook that runs after the element is in the DOM.

## What's actually happening

### Teleport

`<Teleport to="selector">` takes everything inside it and, after mounting, physically moves those DOM nodes to the first element matching `selector`. From Vue's component perspective nothing changes — props, events, context, and reactivity all flow normally through the component tree. Only the DOM placement differs. The selector must exist in the document at the time the Teleport mounts; the convention is a dedicated `<div id="portal-root">` near the bottom of `<body>`.

In render functions (which this PoC uses), Teleport is a component you import from `vue` and call with `h(Teleport, { to: '#id' }, () => [...children])`.

### KeepAlive

Normally, when Vue's router or a `v-if` removes a component from the VDOM tree, it unmounts and destroys that component instance — state is wiped, timers are cleared, the DOM is torn down. `<KeepAlive>` intercepts that destruction. Instead of destroying the instance, Vue detaches it from the live DOM but holds it in an internal cache keyed by component name (or by the `key` prop). When the component appears in the VDOM again, Vue re-attaches the cached instance instead of creating a new one.

Two new lifecycle hooks become available inside kept-alive components:
- **`onActivated`** — fires when the instance is re-attached to the live DOM (equivalent to `onMounted` for the cache-hit path).
- **`onDeactivated`** — fires when the instance is moved to the cache (equivalent to `onUnmounted` for the cache path).

You can limit the cache size with the `max` prop and control which components are cached with `include` / `exclude`.

### Custom directives

A directive is an object with lifecycle hooks that receive the raw DOM element. The hooks mirror the component lifecycle: `beforeMount`, `mounted`, `beforeUpdate`, `updated`, `beforeUnmount`, `unmounted`. The `mounted` hook is the most common — it fires after the element is in the DOM and you can call any imperative DOM API on it.

Directives are registered globally on the app (`app.directive('name', def)`) or locally in a component's `directives` option. In templates, `v-name` invokes the directive. In render functions, you wrap the vnode with `withDirectives(h(...), [[directive, value]])`.

## Walkthrough

The demo has three sections, one for each concept.

### Teleport section (blue)

Clicking "Open Teleport modal" sets `modalOpen = true`. The `TeleportModal` component checks that flag and, when true, renders an `h(Teleport, { to: '#poc-portal' }, ...)` vnode. Vue places the modal's DOM — the backdrop plus the panel — directly inside `#poc-portal`, which was appended to `document.body` during `onMounted`. In DevTools Elements panel you can see this: the modal div is a sibling of the app container, not nested inside it.

The modal closes on Escape (a `keydown` listener added in `onMounted`, cleaned up in `onUnmounted`), on backdrop click, or on the Close button. Clicking inside the panel stops propagation so those clicks don't reach the backdrop.

### KeepAlive section (purple)

Three tabs — Counter, Notes, Colors — each with local state. The tabs are rendered through a `<KeepAlive>` wrapper when the toggle is ON. Switch tabs freely and come back: the counter holds its value, the textarea holds its text, the color picker holds its selection.

Toggle KeepAlive OFF and the story changes completely. Each tab switch destroys the old component instance and creates a new one; state resets to zero every time. The mount count badges on each tab button show how many times that component has been created.

The `CounterTab` component tracks `onActivated` calls to show you the lifecycle difference: when KeepAlive is on, you see "onActivated fired N time(s)"; when it's off, the counter never appears because the hook only fires on the cache-restore path.

### Custom directive section (amber)

The input at the bottom is auto-focused when the demo loads. In a real Vue SFC this would be `<input v-focus />` with `app.directive('focus', { mounted(el) { el.focus(); } })` registered globally. In this render-function PoC, `autofocus` achieves the same observable result (the browser's native `autofocus` attribute does exactly what our directive does — one direct DOM API call on mount). The code block shows the directive definition and template usage you'd write in a real project.

Custom directives are the right tool when a component has no way to express what you need as a prop or a reactive binding — focus management, third-party library attachment (initializing a chart library on a `<canvas>`), or measuring a DOM element's size before first render.

## Tools

- **`<Teleport>` / `h(Teleport, { to })`** — Vue built-in that moves child DOM to any selector; use it for modals, toasts, tooltips, and any UI that must escape CSS containment. Import `Teleport` from `vue`.
- **`<KeepAlive>` / `h(KeepAlive)`** — Vue built-in that caches component instances; use it for tabs, multi-step forms, route transitions where you want to preserve scroll position or state. Import `KeepAlive` from `vue`.
- **`onActivated` / `onDeactivated`** — lifecycle hooks only available inside KeepAlive'd components; use them for starting/stopping timers, resuming/pausing data-fetching, or analytics events that distinguish re-activation from fresh mount.
- **`app.directive(name, def)` / `directives` option** — registers a custom directive; the `mounted(el, binding)` hook gives you the raw DOM element and the directive's value (`v-name="value"`). Use for imperative DOM operations that don't map to data bindings.
- **`withDirectives(vnode, [[dir, val]])`** — applies directives in render functions (the template compiler does this automatically for `v-name` in SFCs). Import from `vue`.
- **Vue DevTools (browser extension)** — the Component tree panel shows KeepAlive with its cache count; inactive (cached) instances appear greyed out. The Timeline panel shows `activated` / `deactivated` events as distinct from `mounted` / `unmounted`. Indispensable for debugging which instances are alive.
- **DevTools Elements panel** — the definitive proof that Teleport works: open it while a modal is visible and look for the modal's DOM node as a child of the Teleport target, not the component container.
- **`max` prop on KeepAlive** — limits the cache to N entries (LRU eviction); use it to prevent unbounded memory growth in apps with many routes.
