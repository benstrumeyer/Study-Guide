# Vue

## The ladder

1. [Reactive form (Vue)](./lessons/L01-reactive-form.md) — ref as state and computed as derived value, with proxy track/trigger driving a form's validity, error message, submit binding and live preview.
2. [Watch vs watchEffect](./lessons/L02-watch-effect.md) — watch is lazy with an explicit source and old/new values; watchEffect is eager and auto-tracks its reads; lifecycle hooks share the same batching scheduler.
3. [Composables & scoped slots](./lessons/L03-composables-slots.md) — Extract reactive logic into composables called inside setup, invert rendering control with scoped slots, and share a ref down the tree via provide/inject.
4. [Reactivity depth](./lessons/L04-shallow-ref-perf.md) — ref, reactive, shallowRef, shallowReactive and toRefs decide how deep the proxy walks, which is the main performance lever on large objects.
5. [Teleport, KeepAlive & custom directives](./lessons/L05-teleport-keep-alive.md) — Escape hatches: Teleport moves DOM out of the tree, KeepAlive caches instances instead of destroying them, custom directives give imperative element access.
6. [Pinia + Vue Router auth SPA](./lessons/L06-pinia-auth-spa.md) — A Pinia store as one shared reactive session instance, with router beforeEach guards reading route meta flags to allow, redirect or cancel navigation.
7. [Nuxt hydration model](./lessons/L07-nuxt-hydration.md) — Server HTML plus payload, then node-by-node hydration; mismatches from time-dependent values or environment branches, and deferring browser-only content to fix them.
8. [Reactivity internals](./lessons/L08-reactivity-internals.md) — Proxy get calls track and set calls trigger against a global active-effect pointer; microtask scheduling batches writes, and synchronous flush causes watcher cascades.
9. [Component library & plugin system](./lessons/L09-component-library.md) — The install(app, options) plugin contract, global component registration, config via globalProperties and provide, prop validators, and SSR-safe library authoring.
10. [Cross-framework islands](./lessons/L10-cross-framework-islands.md) — Each island is a mount-plus-cleanup contract; createApp gives Vue an isolated app instance per slot so runtimes can be swapped one island at a time.

## Reference

- [Rubric](./rubric.md) — rate yourself
- [Concepts](./concepts.md) — the route up
- [Dictionary](./dictionary.md) — every term
