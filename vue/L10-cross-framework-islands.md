# Cross-framework islands

> Island architecture is the art of letting each piece of your page pick its own runtime — then coordinating them through a neutral shell that speaks only DOM and cleanup handles.

## Intuition

Picture a shopping mall. Each store owns its own interior: one uses IKEA shelving, another uses custom millwork, a third is just open space. The mall doesn't care — it provides the slot (the storefront) and the power (the DOM node). The stores don't know about each other; they just fill their space and leave when asked.

Islands on the web work the same way. The **shell** carves the page into named slots. Each **island** mounts into its slot, runs its own framework (or no framework), and exposes a single `cleanup` function. When the user navigates away, the shell calls every cleanup in order. No framework reaches into another island's DOM.

## What's actually happening

### The mounting contract

Every island reduces to two operations:

```
mount(el: HTMLElement) → () => void   // cleanup
```

Vue gives you this via `createApp(Component).mount(el)` / `app.unmount()`. A vanilla island is just a function that appends DOM and returns a function that removes it. A React island would be `createRoot(el).render(…)` / `root.unmount()`. The shell holds an array of these cleanup handles and calls them on teardown.

### Why islands over one big SPA

In a traditional SPA every component lives in the same framework tree. Migrating from Vue to React (or vice versa) means a big-bang rewrite, because there is no seam. Islands make the seam explicit: each island is an independently deployable boundary. You can rewrite Island 1 in React today while Island 2 stays Vue, ship both, and users never notice a discontinuity.

This is also the architectural call an engineer makes when joining a large org: a greenfield project gets one framework; an existing product often can't afford a rewrite. Islands let you evolve the stack incrementally, team by team, feature by feature.

### Nuxt / SSR fit

In a Nuxt app, island architecture means server-rendering the shell as static HTML, then **selectively hydrating** only the interactive islands. The rest of the page ships as zero-JS HTML. Nuxt's `<NuxtIsland>` component and the upcoming Nuxt Hub edge platform formalize exactly this pattern: each island hydrates independently, reducing TTI and JS bundle size. This PoC shows the client-side equivalent so the concept is visible without a Node server.

### Vue's `createApp` as an island boundary

Each call to `createApp` creates an isolated Vue application instance with its own component tree, reactivity scope, plugin registry, and `provide`/`inject` context. Mounting two `createApp` instances on the same page means two fully independent Vue worlds — they cannot `inject` from each other, they don't share Pinia stores unless you explicitly bridge them. This isolation is the island property.

## Walkthrough

The PoC has three moving parts: the **shell** (`IslandShell`), **Island 1** (Vue 3 sentiment analyzer), and **Island 2** (vanilla JS easing visualizer).

**Shell (`IslandShell`)** — A Vue component that owns two DOM slots and a reactive event log. It uses Vue's `ref` callback trick to detect when a slot element appears in the DOM, then calls the appropriate mount function once. It stores the vanilla cleanup handle and calls it in `onUnmounted`. The event log is a `ref<Array>` that both island mounts write to via a shared `emit` closure.

**Island 1 — Vue sentiment analyzer.** A second `createApp(VueSentimentIsland)` is mounted into the shell's first slot. Inside, `text` is a `ref<string>`, `words` is a `computed` that splits on whitespace, and `score` counts positive/negative keywords. `label` and `labelColor` are further computeds derived from `score`. The progress bar width is a `computed` mapping score to a 0–100% range. Everything is derived — no manual update calls anywhere. Typing triggers `text.value = …`, which cascades through all computeds and re-renders the affected DOM nodes.

**Island 2 — Vanilla easing visualizer.** Zero framework. `mountVanillaEasingIsland(el)` builds DOM imperatively: easing-selector buttons, an animation track with a dot, a play button. Clicking an easing button re-renders the whole island (calls `render()` again, which sets `el.innerHTML = ''` and rebuilds). Clicking play uses `requestAnimationFrame` to force a style recalculation before applying a CSS transition, animates the dot across the track and back, then re-renders with `running = false`. Event listeners are tracked in a `listeners` array so the returned cleanup can remove them all.

**Interactions and edge cases:**
- The shell's event log shows "Vue sentiment island mounted" and "Vanilla easing island mounted" in chronological order — live proof of which island came up when.
- The vanilla island's `running` flag prevents double-clicks from stacking animations.
- Vue's `onUnmounted` hook in the shell calls `vanillaCleanup?.()` — if you navigate away mid-animation, the vanilla island tears down cleanly.
- The sentiment bar transitions via Tailwind's `transition-all duration-300` — Vue patches just the `width` style, leaving the rest of the DOM untouched.
- The easing dot transitions via inline CSS `transition` with the selected `cubic-bezier` — demonstrating the native CSS transition model independent of any framework.

## Tools

- **Vue 3 `createApp`** — creates a fully isolated Vue application instance; the boundary that makes island architecture possible; use one per independently-managed widget.
- **Vue 3 `ref` / `computed`** — reactive state and derived values; the entire reactivity model; `computed` caches and only recomputes when dependencies change.
- **Vue 3 `onUnmounted`** — lifecycle hook that fires when the component is torn down; the right place to call external cleanup (vanilla island, subscriptions, timers).
- **Vanilla JS DOM API (`createElement`, `innerHTML`, `style`, `addEventListener`)** — no framework; useful for zero-dependency widgets, animations, or bridging third-party libraries; always return a cleanup function that removes listeners and empties the container.
- **CSS `transition` + `requestAnimationFrame`** — the browser's native animation model; `rAF` forces a style flush so the initial position is painted before the transition starts.
- **Vue DevTools (browser extension)** — inspect each `createApp` instance independently; watch computed dependency graphs; see which re-renders were triggered and why; the primary tool for debugging Vue reactivity.
- **Browser DevTools → Performance panel** — record a timeline to verify island mount/unmount timing, check for layout thrash in the vanilla island, and confirm Vue patches only the changed DOM nodes.
- **Browser DevTools → Elements panel** — inspect the DOM tree live to verify island slot isolation: each island owns a clean subtree with no cross-contamination.
- **Nuxt DevTools** — in a real Nuxt project, shows which islands hydrated, when, and how much JS each island shipped; the production equivalent of this PoC's event log.
