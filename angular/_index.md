# Angular

> Angular (v17+ standalone components, signals, the modern control flow syntax).

## The ladder

1. [Standalone Components and the Template Language](./lessons/L01-standalone-components-and-templates.md) — Read and write any modern Angular component file: standalone by default, the @Component decorator's load-bearing parts, and the v17 control flow blocks.
2. [Component API: Signal Inputs, Outputs, and Projection](./lessons/L02-component-api-inputs-outputs-projection.md) — Design a component's public surface with input(), input.required(), output(), model(), viewChild() and content projection — and read the older decorator dialect too.
3. [Signals: The Reactivity Shift](./lessons/L03-signals-reactivity-shift.md) — Relocate React/Vue reactivity instincts onto Angular's signal graph: signal, computed, effect, linkedSignal — and the rule 'derive with computed, don't sync with effect'.
4. [Dependency Injection and the Injector Tree](./lessons/L04-di-and-the-injector-tree.md) — Own DI as the substrate that makes functional guards, interceptors and toSignal cleanup possible — inject(), the hierarchical injector, scoping, and injection tokens.
5. [RxJS as the Ambient Idiom, and Signal Interop](./lessons/L05-rxjs-idiom-and-signal-interop.md) — Be fluent enough in observables to work in real Angular code, and use rxjs-interop plus the now-stable resource APIs to keep state in signals and streams in RxJS.
6. [HttpClient, Functional Interceptors, and the JWT Story](./lessons/L06-http-interceptors-and-jwt.md) — Configure HttpClient the v22 way and build a production JWT interceptor with single-flight refresh, on immutable requests.
7. [Routing, Guards, and Lazy Boundaries](./lessons/L07-routing-guards-lazy-boundaries.md) — Treat a route as both a URL boundary and an injector boundary: provideRouter, lazy loading, functional guards returning UrlTree, resolvers, route-scoped providers.
8. [Forms: Three Systems, One Decision](./lessons/L08-forms-three-systems.md) — Work in reactive, template-driven and the now-stable Signal Forms, know the FormField rename hazard cold, and choose deliberately with compatForm as the bridge.
9. [Change Detection, Zoneless, and Rendering Performance](./lessons/L09-change-detection-zoneless-performance.md) — Answer 'what notified Angular that this component needs re-rendering?' in one sentence — zoneless by default, OnPush by default, Default renamed to Eager.
10. [Architecture, Testing Strategy, and Migration Judgment](./lessons/L10-architecture-testing-migration-judgment.md) — The decisions with no documented right answer: feature boundaries, the honest NgModule position, state strategy, the Vitest-era test pyramid, and sequencing a real upgrade.

## Reference

- [Rubric](./rubric.md) — rate yourself 1-10
- [Concepts](./concepts.md) — the route up
- [Dictionary](./dictionary.md) — every term
- [Tools](./tools.md) — the instrument panel
- [Debug](./debug.md) — the debugging playbook
- [High-level lesson](./high-level-lesson.md) — the whole guide as one standalone file
