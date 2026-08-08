# The Three Architectures, Compared Honestly

> Same component, three mental models. The differences that survive are the ones about *how you're forced to think*, not about how fast the output runs.

**Tier:** Novice
**Lesson:** L03 / 10 — frontend-framework-selection

## Intuition

Picture three kitchens, each staffed to produce the exact same dish.

Kitchen A hands every cook a fresh copy of the recipe card each time an ingredient changes, and trusts a very good expediter (hired since the 2025 remodel) to notice which stations actually need to re-cook versus which can reuse what's already plated. The expediter used to be a junior hire the head chef had to train personally — now it's a seasoned professional who just knows. Nobody at the stations manages that themselves anymore. This is **React**: immutable inputs flow down, and a compiler now does the "don't redo unchanged work" job a human used to do by hand.

Kitchen B wires every station directly to the pantry with sensors — when an ingredient's proxy detects it changed, only the stations that actually touch that ingredient get notified, automatically, no expediter required. This has always been true of this kitchen. What's new is that some dishes can now skip the "plate it, then serve the plate" step and go straight from pan to table. This is **Vue**: proxy-based fine-grained reactivity that predates 2026, with an opt-in mode (Vapor) that removes the virtual-DOM "plate" for the components that ask for it.

Kitchen C is a corporate commissary. Every station has an assigned role handed down by a central office (dependency injection), there's exactly one blessed way to plate, route an order, and validate an ingredient (router, forms, HTTP — all first-party), and when corporate issues a new equipment standard, an official checklist walks every station through the upgrade (`ng update`). Improvisation is possible but discouraged. This is **Angular**.

None of these kitchens is slower at serving the dish than the others in any way a customer would notice in 2026. What differs is what it's like to *work* in each one — and that's the axis this lesson actually measures.

## What's actually happening

Let's be precise about the model each framework asks you to hold in your head, because the model — not the syntax — is what you're actually choosing when you pick a framework.

**React: library-plus-ecosystem, immutable props, compiler-assisted rendering.**
React ships a rendering library, not a framework. There's no first-party router, no first-party HTTP client, no first-party form library — you assemble those from the ecosystem (commonly a meta-framework like Next.js 16.3.0, or React Router 8.3.0 for the Remix lineage). The core mental model has not changed since React's early days: state changes flow down as immutable props, a component re-renders from the top of its subtree when its inputs change, and historically *you* were responsible for telling React not to bother — `useMemo`, `useCallback`, `React.memo`. That manual layer is what changed. **React Compiler 1.0**, stable since October 2025, is a build-time tool that inserts that memoization for you, without you rewriting source. It works on both React and React Native. This is worth sitting with because it's the single most misunderstood fact in the 2026 framework conversation: **React did not adopt signals.** It kept the immutable-props, top-down re-render model and used a compiler to make that model behave, at the point of update, like a much smarter one. Different mechanism, same promise as the other two: you mostly stop hand-tuning re-renders.

**Vue: SFCs, proxy reactivity, script setup by default, Options API still fully supported.**
A Vue component is a Single File Component — template, script, and style colocated in one `.vue` file. Under the hood, Vue's reactivity has *always* been proxy-based and fine-grained: when you mutate a reactive object, Vue's proxy layer knows exactly which dependents to notify, without diffing a whole subtree to find out. This is why Vue never needed a "signals migration" the way Angular did — the fine-grained tracking was already the design from Vue 3's inception. `<script setup>` is the standard authoring form for new code today, but the Options API (the older `data() / methods: / computed:` shape) is not deprecated — Vue deliberately supports both, permanently, as a stable dual-API stance. On top of the reactivity core sit two official-but-optional libraries: `vue-router` (5.2.0) for routing and Pinia (4.0.2) for state — official in the sense that the Vue team maintains them and steers people toward them, optional in the sense that nothing stops you from using something else. (Vuex, Pinia's predecessor, is dead in practice — its last publish was `vuex@4.1.0` in October 2022.) The one thing genuinely new in 2026 is **Vapor Mode**: feature-complete in the Vue 3.6 release candidate, **not yet stable, not the default**, and 100% opt-in even where available. It compiles templates straight to fine-grained DOM operations, dropping the virtual DOM for the components that opt in. It doesn't change Vue's reactivity model at all — reactivity was never the bottleneck — it changes what happens *after* reactivity decides something needs to update.

**Angular: DI, first-party everything, standalone by default, block control flow, `ng update` migrations.**
Angular's defining trait has never been its reactivity system — it's that Angular hands you *one* blessed answer to almost every question a frontend team eventually has to answer for itself. Dependency injection is the backbone: services are provided through a hierarchical injector tree, and `inject()` is now the preferred functional form over constructor injection, though constructor injection still works. Router, forms, and HTTP client are first-party and expected — you're not assembling them from three different npm authors. **Standalone components are the default** for new apps as of recent versions; `NgModule` still works and is fully supported for existing code, with schematics to migrate if you want to, but nothing forces the migration. Template syntax got a real facelift: `@if` / `@for` / `@switch` / `@defer` block control flow replaces the old `*ngIf` / `*ngFor` / `ngSwitch` structural-directive syntax as the current idiom (`@for` requires a `track` expression, which forces you to think about list identity up front rather than debugging it later). And underneath all of this, Angular's reactivity story genuinely did change: **signals are stable** (`signal`, `computed`, `effect`, `linkedSignal`, signal-based inputs and queries — the roadmap marks this complete since Q2 2025), and **zoneless change detection is stable and now the default for new apps**, meaning Angular no longer needs to monkey-patch the browser's async APIs (Zone.js) to know when to check for changes. RxJS is still there and still the right tool for streams and async composition — it didn't get replaced, it got a signal-shaped neighbor for component state. The unifying thread through all of it is `ng update`: Angular treats framework upgrades as a first-party, semi-automated migration path, not something each team reinvents.

Three different answers to the same underlying question: *who decides when to re-render, and who decides how you're allowed to structure the app?* React: the compiler decides the first, the ecosystem decides the second. Vue: the proxy decides the first, you mostly decide the second (with strong defaults). Angular: signals decide the first, the framework decides the second.

## The workflow (copy this)

When you're evaluating (not yet choosing — that's later lessons) a framework's architecture, read it in this order:

1. **Identify the reactivity primitive.** What triggers a re-render/re-compute — a compiler-inserted memo boundary, a proxy set-trap, or an explicit signal read? This tells you where the "magic" lives and, more practically, where debugging a stale-UI bug will send you.
2. **Identify what's first-party vs. ecosystem.** Router, state, forms, HTTP — bundled and blessed, or assembled? This is a proxy for how many independent decisions your team will make (and have to keep consistent) over the app's lifetime.
3. **Identify the authoring surface.** One canonical component shape, or more than one supported shape? Angular and React each really have one. Vue deliberately has two (Options + Composition), which is a feature for some teams and a governance risk for others — see L05.
4. **Identify the upgrade path.** Is there an official, automated migration story (`ng update`), a convention-driven but manual one (React, mostly via codemods per library), or something in between (Vue, via its own migration guides)? This becomes decisive in L08.
5. **Write down what surprised you.** If your prior model of a framework doesn't match what you just read, that gap is exactly the kind of stale assumption that produces bad architecture decisions — chase it down before moving on.

## Produce the artifact

Below is the same tiny component — a counter with a doubled derived value — written three ways. Don't skim it as syntax trivia. Read each version for what it *reveals* about the model: what triggers the update, what's implicit versus explicit, and what you'd have to know to debug it at 2am.

**React 19.2, with React Compiler doing the memoization for you:**

```jsx
// Counter.jsx — no useMemo, no useCallback, no React.memo.
// The compiler inserts equivalent memoization at build time.
function Counter() {
  const [count, setCount] = useState(0);
  const doubled = count * 2; // compiler memoizes this automatically

  return (
    <div>
      <p>{count} doubled is {doubled}</p>
      <button onClick={() => setCount(c => c + 1)}>Increment</button>
    </div>
  );
}
```

Notice what's missing: no dependency array, no manual "should this recompute" annotation. Before the compiler, an experienced React dev would have reached for `useMemo(() => count * 2, [count])` out of habit even though this line is cheap — because the *model* trained you to think about memoization boundaries constantly. The compiler's job is to make that reflex unnecessary. State is still explicit (`useState`), and the component still conceptually re-renders top-to-bottom when `count` changes — the compiler just makes sure *unrelated* work doesn't redo.

**Vue 3.5, `<script setup>` (Composition API, the default for new code):**

```vue
<script setup>
import { ref, computed } from 'vue'

const count = ref(0)
const doubled = computed(() => count.value * 2)

function increment() {
  count.value++
}
</script>

<template>
  <p>{{ count }} doubled is {{ doubled }}</p>
  <button @click="increment">Increment</button>
</template>
```

Here the derived-value story is explicit and native to the reactivity system: `computed()` isn't a performance escape hatch you reach for reluctantly, it's the idiomatic way to declare "this value depends on that value" — and Vue's proxy tracking means it only recalculates when `count` actually changes, with no compiler intervention needed to make that efficient. Template and script live in one file. `count.value` (the `.value` unwrap) is the one piece of Vue-specific ceremony a newcomer has to learn — outside `<script setup>`, in the template, you don't write `.value` at all, Vue unwraps it for you.

The same component in Options API, for comparison — still fully supported, not legacy in the deprecated sense:

```vue
<script>
export default {
  data() {
    return { count: 0 }
  },
  computed: {
    doubled() {
      return this.count * 2
    }
  },
  methods: {
    increment() {
      this.count++
    }
  }
}
</script>
```

Two authoring surfaces for the same primitive underneath. That's a deliberate, permanent design choice, not a transition state.

**Angular 22, standalone component with signals and the new control-flow syntax:**

```typescript
import { Component, signal, computed } from '@angular/core';

@Component({
  selector: 'app-counter',
  standalone: true,
  template: `
    <p>{{ count() }} doubled is {{ doubled() }}</p>
    <button (click)="increment()">Increment</button>
  `
})
export class Counter {
  count = signal(0);
  doubled = computed(() => this.count() * 2);

  increment() {
    this.count.update(c => c + 1);
  }
}
```

Notice the parentheses: `count()` and `doubled()` are function calls, not property reads — that's the signal read syntax, and it's what lets Angular's zoneless change detection know precisely which template bindings depend on which signal without patching any browser API to find out. `standalone: true` means no enclosing `NgModule` was needed to make this component usable elsewhere. There's no `@for`/`@if` in this particular example since there's no list or conditional, but if there were, it would be `@if (count() > 0) { ... }` in the template, not a structural directive.

Read side by side, the tell is this: React's version has the *least* visible reactivity machinery (the compiler hid it), Vue's has reactivity as an explicit but lightweight primitive woven into normal-looking JS, and Angular's has reactivity as an explicit primitive with its own call syntax baked into the template language itself. None is "more reactive" than the others by 2026 — they're three different places to put the seam between "just a value" and "a value the framework watches."

```mermaid
flowchart TD
    A["State changes"] --> B{"Which model?"}
    B -->|React| C["Compiler-inserted memo<br/>boundaries skip unaffected<br/>subtrees at build time"]
    B -->|Vue| D["Proxy set-trap notifies<br/>only the effects that<br/>read that property"]
    B -->|Angular| E["Signal write notifies only<br/>the consumers that called<br/>the signal, zoneless"]
    C --> F["Same outcome:<br/>only changed work re-runs"]
    D --> F
    E --> F
```

## Pitfalls

- **Mistaking "no useMemo" for "React got simpler as a language."** The compiler removed a chore, not a concept. You still need to understand that props are immutable and that state changes flow down — the compiler just stopped requiring you to hand-annotate the optimization boundary.
- **Calling Vue's Options API "legacy" or "deprecated."** It isn't. Treating it as such in a design doc or interview answer is a factual error that will get corrected by anyone who's actually current on Vue. It's a live, supported, permanent second API surface.
- **Saying "Vue 3.6 shipped" or "Vapor Mode is the default now."** As of this writing, latest stable Vue is 3.5.41; 3.6 is a release candidate. Vapor is feature-complete in that RC and fully opt-in. Confusing "feature-complete in an RC" with "stable and default" is the single most common way this topic gets misreported.
- **Assuming Angular's DI is "more architecture" than the other two and therefore automatically better for large teams.** DI is a governance *tool* — it constrains how services get provided and consumed. Whether that constraint is a gift or a straitjacket depends entirely on team size, turnover, and how much freedom the team actually wants. That trade gets its own treatment in L05.
- **Treating "signals" as a single concept shared identically by Angular and Vue.** Angular's signals are an explicit, newly-added primitive with call syntax (`count()`) that replaced an older model (Zone.js dirty-checking). Vue's underlying reactivity was never Zone-based and never needed the same migration — its proxies have functioned this way since Vue 3's original release. Don't describe Vue as having "added signals" in 2026; it didn't need to.
- **Benchmarking these three snippets and concluding one framework "won."** That's the exact reasoning this whole guide exists to correct — see L01. All three converge on "only recompute what changed"; the remaining performance differences in a toy counter are noise next to bundle size, hydration, and network waterfalls in a real app.

## Terms used

- **Immutable props (React):** a child component receives data it cannot mutate directly; changes flow from a single source down through re-renders.
- **Compiler-assisted rendering (React):** React Compiler 1.0 auto-inserts memoization at build time so components/hooks skip recomputation when their inputs haven't changed, without the developer writing `useMemo`/`useCallback`/`React.memo` by hand.
- **SFC — Single File Component (Vue):** a `.vue` file combining template, script, and scoped style in one unit.
- **Proxy reactivity (Vue):** Vue wraps reactive state in JavaScript `Proxy` objects so it can intercept property reads/writes and notify exactly the dependents that used that property — fine-grained by design since Vue 3.
- **Vapor Mode (Vue):** an opt-in compilation strategy (feature-complete in the Vue 3.6 RC, not yet stable/default) that compiles templates directly to DOM operations, skipping the virtual DOM for components that opt in.
- **Options API vs. Composition API (Vue):** two supported ways to author a component's logic — `data()/methods:/computed:` object shape vs. `<script setup>` with composable functions. Both fully supported, permanently.
- **Dependency Injection / DI (Angular):** a pattern where a component or service declares what it needs and a hierarchical injector supplies the concrete instance, rather than the component constructing its own dependencies.
- **Standalone components (Angular):** components that don't require an enclosing `NgModule` to be declared and used; the default scaffold for new Angular apps, with `NgModule` still supported for existing code.
- **Signals (Angular):** a reactive primitive (`signal`, `computed`, `effect`, plus signal-based inputs/queries) that Angular uses for fine-grained, explicit reactive state, stable since Q2 2025.
- **Zoneless change detection (Angular):** change detection driven by signal reads/writes instead of Zone.js's monkey-patching of async browser APIs; stable and the default for new Angular apps.
- **Block control flow (Angular):** the `@if`/`@for`/`@switch`/`@defer` template syntax that replaced `*ngIf`/`*ngFor`/`ngSwitch` structural directives as the current idiom.
- **`ng update` (Angular):** Angular CLI's official, semi-automated command for migrating a project across major versions, including codemods for many breaking changes.

## Going deeper

This lesson deliberately stayed at the level of "what is the model, and what does it look like." For the full depth of each framework — hooks, RSC, meta-frameworks in React; the complete Composition API and Pinia patterns in Vue; the full DI hierarchy, forms, and HTTP client in Angular — go to the dedicated ladders:

- [React, from the ground up](../../react/_index.md)
- [Vue, from the ground up](../../vue/_index.md)
- [Angular, from the ground up](../../angular/_index.md)

For how to weigh these architectural differences against your team's actual constraints rather than in the abstract, see [Frontend Architecture Tradeoffs](../../frontend-architecture-tradeoffs/_index.md). If any of the base vocabulary here (props, reactivity, virtual DOM, hydration) felt unfamiliar, back up to [Frontend Fundamentals](../../frontend-fundamentals/_index.md) first.

Within this guide, continue to [L04 — Hiring Pool as an Architecture Decision](./L04-hiring-pool-as-architecture.md), where the mental models from this lesson turn into a question about who you can actually staff.

## TL;DR

React is a rendering library plus an ecosystem you assemble yourself; it kept immutable props and top-down re-renders but now uses a stable build-time compiler (React Compiler 1.0) to auto-memoize instead of asking you to. Vue is Single File Components over proxy-based fine-grained reactivity that was never Zone-like to begin with; `<script setup>`/Composition API is the default for new code, Options API remains fully supported forever, and `vue-router`/Pinia are official-but-optional. Vapor Mode (opt-in, dropping the virtual DOM) is feature-complete only in the Vue 3.6 release candidate — not stable, not default. Angular is DI plus first-party router/forms/HTTP with one blessed way to do most things; standalone components are the default, `@if`/`@for`/`@switch`/`@defer` block syntax is current, signals are stable since Q2 2025, zoneless change detection is now the default, and `ng update` gives Angular an official migration path the other two don't have in the same form. All three now avoid recomputing unchanged work automatically — they just built that guarantee through three different mechanisms, which is the real thing to evaluate.

<details>
<summary>Check yourself</summary>

- Without looking back: what triggers a re-render/recompute in each of the three frameworks, in one phrase per framework?
- True or false, and why: "React added signals in 2026." 
- Is Vue's Options API deprecated? What's the actual stable-support status?
- What does `standalone: true` mean on an Angular component, and what was required before it was the default?
- What is Vapor Mode's actual release status as of this writing — stable and default, or something else? Name the two things that are true about it.
- Why didn't Vue need a "signals migration" the way Angular did?
- Name one first-party Angular capability that React deliberately leaves to the ecosystem instead.

</details>
