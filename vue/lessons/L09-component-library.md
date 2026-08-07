# Component library & plugin system

> A Vue plugin is the handshake between a component library and any app that uses it — one `app.use()` call installs every component, injects shared config, and makes the library feel native to Vue.

## Intuition

Imagine hiring a contractor team. Before they start work you brief them once: here are the house rules, here are the shared tools, here is how to reach the office. After that briefing, every worker on the team knows the rules without you repeating them. A Vue plugin is that briefing. You call `app.use(MyPlugin)` once when the app boots, and from that moment every component in the app can use `<UiButton>`, call `inject('$ui')`, or read `this.$ui` — no per-file import required.

## What's actually happening

### The plugin contract

Vue's plugin contract is simple: an object (or function) with an `install(app, options?)` method. When you call `app.use(plugin, options)`, Vue calls `plugin.install(app, options)`. That's the entire API.

Inside `install` you can do anything to the `app` instance:

- **`app.component(name, comp)`** — globally registers a component. Every template in the app can then use `<UiButton>` as if it were a built-in HTML element, with no import statement in the consuming file.
- **`app.config.globalProperties.$ui = config`** — attaches a property to every component instance. Options API components can access it as `this.$ui`; templates can use `$ui` directly.
- **`app.provide(key, value)`** — makes a value available to any component (or composable) that calls `inject(key)`. This is the Composition API–friendly way to distribute plugin config; it respects Vue's dependency injection tree and plays well with TypeScript generics.

### Component authoring: `defineComponent` + prop validators

A well-authored library component uses `defineComponent` with explicit `props` and `emits`. Prop `validator` functions give runtime warnings in development ("invalid variant: purple") without any TypeScript overhead in production — exactly what Vuetify and Naive UI do. The `emits` declaration lets Vue optimize event handling and documents the component's surface area.

### SSR considerations

A plugin that only touches `app.component` / `app.config.globalProperties` / `app.provide` is inherently SSR-safe: nothing touches `window` or the DOM. If a component needs browser APIs (an animation, a tooltip positioning library), that code must be guarded by `onMounted` or a client-only wrapper. Publishing an SSR-safe plugin is what separates a library from a collection of components.

## Walkthrough

This PoC builds three components (`UiButton`, `UiAlert`, `UiBadge`) and wraps them in `UiLibPlugin`. Here is every moving part:

**UiButton** accepts `variant` (`primary / secondary / danger`), `size` (`sm / md / lg`), and `disabled`. Each prop has a `validator` that lists allowed values. Styles are derived from lookup tables — `variantClass[props.variant]` — so adding a new variant is one-line. The component emits a `click` event rather than binding a raw `onClick`, giving consumers clean `@click` ergonomics.

**UiAlert** wraps a `role="alert"` landmark (screen-reader accessible), an icon glyph, an optional `title` prop, and a default slot for body content. The alert `type` drives both color and icon from a single lookup table. This is the "batteries included" design a library should provide: semantic HTML, ARIA, and consistent styling in one import.

**UiBadge** is a minimal pill label. Its `color` prop is validated against five values. Slots carry the text so consumers can put anything inside — a count, a string, even nested elements.

**UiLibPlugin** is the glue:

```ts
const UiLibPlugin = {
  install(app: App, options: Partial<UiConfig> = {}) {
    const config = { ...DEFAULT_CONFIG, ...options };

    for (const [name, comp] of Object.entries(COMPONENTS)) {
      app.component(name, comp);     // <UiButton> works everywhere
    }

    app.config.globalProperties.$ui = config;  // Options API
    app.provide('$ui', config);                 // Composition API
  },
};
```

The consumer side is one line: `app.use(UiLibPlugin, { prefix: 'Ui', theme: 'dark' })`.

**The sandbox** lets you toggle every prop on every component live. The right panel shows the plugin registry — the exact names registered — plus the two config channels (`globalProperties` and `provide`). The install code block shows consumers exactly what they would write.

**Edge cases demonstrated:**
- `disabled` on UiButton uses both the HTML `disabled` attribute and a `pointer-events-none` class, because CSS alone won't stop all event paths.
- UiAlert's slot is optional — the component renders fine with title only.
- UiBadge renders multiple instances side-by-side to show the pattern of mixing controlled and fixed colors.

## Tools

- **`defineComponent`** — Vue's typed component factory; use it for any component that needs prop validation, emits declarations, or TypeScript inference. Skip it only for trivial render functions.
- **`app.component(name, comp)`** — global component registration; the core of any plugin's `install`. Use it in plugins; prefer local imports in application code.
- **`app.config.globalProperties`** — attaches values to every component instance for Options API access (`this.$ui`). Augment `ComponentCustomProperties` in a `.d.ts` file for TypeScript support.
- **`app.provide` / `inject`** — the Composition API–native way to distribute plugin config down the component tree. Works in `setup()` and composables; type-safe with `InjectionKey<T>`.
- **Prop `validator` functions** — runtime validation in dev builds; zero cost in production. Essential for library components where callers are not in your codebase.
- **Vue DevTools (browser extension)** — inspect the global component registry (Components tab), view provided/injected values, and watch prop/state changes live. The fastest way to verify your plugin registered correctly.
- **`app.use(plugin, options)`** — the consumer-side call; Vue deduplicates plugins automatically (calling `use` with the same plugin twice is a no-op), so it's safe to call in shared setup code.
- **Vite + `@vitejs/plugin-vue`** — the standard build pipeline for Vue libraries; use `lib` mode in `vite.config.ts` to produce ESM + CJS outputs with preserved named exports for tree-shaking.
- **`rollup-plugin-dts` / `vue-tsc`** — generate `.d.ts` declaration files for a publishable library; consumers get full type-checking on every prop and event.
