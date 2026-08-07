---
title: "Vue — Concepts"
tags: [vue, study-guide, concepts, frontend]
---

# Vue — Concepts

Vue is one idea repeated at increasing scale: *state is read, reads are recorded, writes re-run exactly what read*. Every rung on this ladder is that idea applied to a bigger unit — first a field, then a component, then a page, then a server round-trip, then an application, then a page made of several applications.

The order below is deliberate, and the deliberate part is where the engine sits. The internals rung is not first. You climb by *using* the reactivity system until its behavior is familiar, and only then open it up — so that when you read "track on get, trigger on set" it retroactively explains nine things you have already felt, instead of being a tenth rule to memorize.

Self-assessment companion: [./rubric.md](./rubric.md).

```mermaid
flowchart TD
    subgraph USE["Use the model"]
        L1["L01 · Reactive form<br/>ref and computed"]
        L2["L02 · Watch vs watchEffect<br/>reacting on purpose"]
        L3["L03 · Composables and slots<br/>extract and invert"]
        L4["L04 · Reactivity depth<br/>shallow as a lever"]
        L5["L05 · Teleport, KeepAlive, directives<br/>escape hatches"]
    end
    subgraph SCALE["Scale past one component"]
        L6["L06 · Pinia and router guards<br/>app-shaped state"]
        L7["L07 · Nuxt hydration<br/>the server round-trip"]
    end
    subgraph OWN["Own the model"]
        L8["L08 · Reactivity internals<br/>track and trigger"]
        L9["L09 · Plugins and libraries<br/>code for other people"]
        L10["L10 · Cross-framework islands<br/>runtime per slot"]
    end
    L1 --> L2 --> L3 --> L4 --> L5 --> L6 --> L7 --> L8 --> L9 --> L10
```

---

## Rung 1 — Reactive form

**Lesson:** [./lessons/L01-reactive-form.md](./lessons/L01-reactive-form.md)

**Cluster:** `ref` as a state cell, `computed` as a derived formula, proxy interception on read and write, why `.value` exists, and the difference between *storing* a value and *deriving* it. The spreadsheet model: change one cell, everything downstream recomputes, only the affected part of the DOM repaints.

**Why here:** because this rung is the axiom the other nine are built on. A form is the smallest honest test of it — validity, an error message, a disabled button and a live preview are four different consumers of two pieces of state, and if you can express all four as derived values you have internalized the model. Every later rung is this same track-and-trigger loop with a bigger blast radius. Starting anywhere else means learning the consequences before the cause.

**Handle:** build a form where *no* variable holds validity. If you can point at the code and say "there is nothing to keep in sync here, it is all derived", you own the rung.

---

## Rung 2 — Watch vs watchEffect

**Lesson:** [./lessons/L02-watch-effect.md](./lessons/L02-watch-effect.md)

**Cluster:** `watch` — lazy, explicit source, gives old and new. `watchEffect` — eager, auto-tracking, no old value, returns a stop handle. Lifecycle hooks as fixed moments rather than data-driven ones. `ref` versus `reactive` and why you must not destructure the latter. The scheduler that batches all three.

**Why after rung 1:** rung 1 covered everything that can be expressed as a derivation. This rung covers what is left — the things that are *not* derivations: firing a request, comparing before and after, releasing a subscription. Learning watchers first is how people end up writing watchers for work a `computed` already does. Learning them second makes the boundary obvious: derive if you can, watch only when you genuinely need the event.

The two also differ in *how they learn what they depend on*, which is the seed of rung 8:

```mermaid
sequenceDiagram
    participant Dev as Your code
    participant W as watch
    participant WE as watchEffect
    participant S as Scheduler
    Dev->>W: watch(source, cb)
    Note over W: source is declared,<br/>callback stays idle
    Dev->>WE: watchEffect(fn)
    WE->>WE: run fn immediately
    Note over WE: reads during that first run<br/>become the dependencies
    Dev->>Dev: write to state
    W->>S: queue callback (old, new)
    WE->>S: queue effect (no old value)
    S->>S: batch the burst, flush once
```

**Handle:** make a change fire one watcher and not the other, and explain the difference before you run it.

---

## Rung 3 — Composables and scoped slots

**Lesson:** [./lessons/L03-composables-slots.md](./lessons/L03-composables-slots.md)

**Cluster:** A composable as a plain function called inside setup that owns state, lifecycle and cleanup and returns live refs. Scoped slots as a callback the child invokes with scope data so the parent decides rendering. `provide`/`inject` with a typed key so a shared ref reaches any descendant without prop threading.

**Why after rung 2:** a composable is only useful once you have something worth extracting, and the interesting things to extract are exactly rung 1 and rung 2 material — refs, computeds, a listener registered on mount and removed on unmount. This rung is where reactivity stops being per-component. It is also the first inversion of control in the guide: the child owns mechanics, the parent owns appearance, and neither has to grow into the other.

**Handle:** move a behavior *out* of a component with its lifecycle intact, and let a parent restyle a child's cells without the child gaining a prop for it.

---

## Rung 4 — Reactivity depth

**Lesson:** [./lessons/L04-shallow-ref-perf.md](./lessons/L04-shallow-ref-perf.md)

**Cluster:** `ref`, `reactive`, `shallowRef`, `shallowReactive`, and `toRefs`. How far the proxy walks, what deep proxying a large object actually costs, why mutating inside a shallow wrapper is invisible, and why destructuring a `reactive` object silently kills tracking unless you convert its properties to refs first.

**Why after rung 3:** it needs rung 3's boundary to be worth teaching. `toRefs` exists for the seam between a composable and its consumer — the exact seam you just built. And depth only becomes a *decision* once your state is bigger than one form field. The rule to carry forward: use the shallowest wrapper that still gives the reactivity you need.

```mermaid
flowchart TD
    Q1{"What are you wrapping?"}
    Q1 -->|"a primitive"| R["ref<br/>access via .value"]
    Q1 -->|"an object"| Q2{"Do you mutate<br/>inside it?"}
    Q2 -->|"yes, and you want<br/>inner changes tracked"| Q3{"How large<br/>is it?"}
    Q2 -->|"no, you replace<br/>it wholesale"| SR["shallowRef<br/>reassign .value to signal"]
    Q3 -->|"small to medium"| DEEP["ref or reactive<br/>deep proxy, automatic"]
    Q3 -->|"large, or an<br/>external payload"| SR
    DEEP --> Q4{"Destructuring it<br/>at a boundary?"}
    Q4 -->|"yes"| TR["toRefs first,<br/>or tracking is lost"]
    Q4 -->|"no"| DONE["done"]
```

**Handle:** measure it. Pick a large object, do the same operation deep and shallow, and be able to say what work the shallow path skipped rather than just that it was faster.

---

## Rung 5 — Teleport, KeepAlive and custom directives

**Lesson:** [./lessons/L05-teleport-keep-alive.md](./lessons/L05-teleport-keep-alive.md)

**Cluster:** `Teleport` for when a node's logical parent and its required DOM parent disagree. `KeepAlive` for when unmounting would destroy state a user expects to survive, plus the activate and deactivate hooks and a bounded cache. Custom directives for the genuinely imperative — focus, measurement, attaching an external library to an element.

**Why after rung 4:** these are escape hatches, and an escape hatch is only safe once you know what you are escaping *from*. Teleport breaks the DOM-follows-tree assumption. KeepAlive breaks the unmount-means-destroyed assumption. A directive breaks the everything-is-a-binding assumption. Taught earlier they read as extra features; taught here they read as three named exceptions to rules you now hold firmly, each triggered by a specific symptom — a clipped modal, a tab that forgot itself, an element you need to touch directly.

**Handle:** name the symptom before the tool. Given "my dialog is being clipped by a parent", the answer should arrive as a diagnosis, not a search.

---

## Rung 6 — Pinia and router guards

**Lesson:** [./lessons/L06-pinia-auth-spa.md](./lessons/L06-pinia-auth-spa.md)

**Cluster:** A store as one shared reactive instance readable from components, composables and guards alike. URL-to-component routing with route-level `meta` flags. `beforeEach` as the single gatekeeper that allows, redirects or cancels. Deferring a route's module until first visit.

**Why after rung 5:** everything so far lived inside one component tree. This is the first rung whose unit is the *application*. It only makes sense once shared reactive state is second nature, because the whole point is that the store is not special — it is the same track-and-trigger you have used since rung 1, just instantiated once and read from many places, including a guard that runs outside component context and therefore has to be handed the instance explicitly.

The separation of concerns is the lesson, and it is structural:

```mermaid
flowchart LR
    NAV["navigation attempt"] --> G["beforeEach guard"]
    G -->|"reads"| ST["store: identity and role"]
    G -->|"reads"| META["route meta flags"]
    G -->|"allow"| RES["resolve component<br/>deferred module loads here"]
    G -->|"redirect"| OTHER["a different route"]
    G -->|"cancel"| STOP["navigation stops"]
    RES --> VIEW["view renders"]
    ST -->|"same reactive instance"| VIEW
    ST -->|"same reactive instance"| OTHERVIEW["any other consumer"]
```

Note what the diagram does *not* contain: a permission check inside a view. That is the whole design.

**Handle:** put an authorization rule in exactly one place and prove it by trying to route around it manually.

---

## Rung 7 — Nuxt hydration

**Lesson:** [./lessons/L07-nuxt-hydration.md](./lessons/L07-nuxt-hydration.md)

**Cluster:** Server render to HTML plus a serialized payload, then hydration — Vue adopting existing DOM node by node, attaching listeners instead of creating nodes. Mismatch as the failure mode, with two canonical causes: time-dependent values and environment branches. Deferring browser-only content until after hydration so it never enters the comparison. Isomorphic fetch that reads the payload versus a plain fetch that always makes a real call.

**Why after rung 6:** you need a whole application before the server has anything to render, and you need rung 1's model firmly held before "the same component rendered twice must agree" means anything. This is also the first rung where the *cost of being wrong* is invisible rather than loud: a mismatch does not crash, it silently re-renders the subtree and quietly refunds the performance you paid for.

**Handle:** make a mismatch on purpose, read the warning, then fix it by changing *when* the content is inserted rather than by suppressing the warning.

---

## Rung 8 — Reactivity internals

**Lesson:** [./lessons/L08-reactivity-internals.md](./lessons/L08-reactivity-internals.md)

**Cluster:** The proxy `get` trap calling track — adding the currently-running effect to a set keyed by target and key. The `set` trap calling trigger — re-running that set. An effect as any function Vue manages: a render function, a computed getter, a watch source. The global active-effect pointer that makes dependency discovery automatic. Effect scheduling into a microtask so a burst of writes yields one render, and what a synchronous flush costs when watchers chain into each other. Manually notifying a shallow wrapper after a deliberate inner mutation, and grouping a composable's effects so they stop together.

**Why here and not at the start:** this rung is placed eighth on purpose. It contains no new capability — it contains the *reason* for seven rungs of behavior you have already lived with. `.value` exists because you cannot put a proxy on a primitive. `reactive` skips it because its argument is already an object. Shallow differs from deep because the proxy stops walking. Ten writes cause one render because effects queue. Read early, these are arbitrary; read now, they collapse into one mechanism, and the collapse is the point of the rung.

```mermaid
flowchart TD
    subgraph RUN["while an effect runs"]
        A["Vue points activeEffect at the function"]
        A --> B["function reads reactive state"]
        B --> C["proxy get trap fires"]
        C --> D["track: add activeEffect to<br/>the dep set for target and key"]
        D --> E["function returns,<br/>activeEffect cleared"]
    end
    subgraph WRITE["later, on a write"]
        F["proxy set trap fires"]
        F --> G["trigger: look up the dep set"]
        G --> H{"flush timing?"}
        H -->|"queued, the default"| I["microtask queue<br/>burst of writes, one render"]
        H -->|"synchronous"| J["run inline inside the write<br/>chained watchers re-enter"]
    end
    E -.->|"dependency graph now exists"| G
```

**Handle:** write the engine small — a track function, a trigger function, an effect runner — and watch a value update with no Vue import in sight. Then re-read rungs 1 through 7 and notice how few of them are still surprising.

---

## Rung 9 — Plugins and component libraries

**Lesson:** [./lessons/L09-component-library.md](./lessons/L09-component-library.md)

**Cluster:** The plugin contract — one install method receiving the app and options. Registering components globally, attaching config for Options API consumers, and providing the same config for injection. Authoring with explicit props and emits, and prop validators that warn in development at no production cost. Semantic markup and ARIA as part of the component rather than the consumer's homework. Keeping the plugin free of browser APIs so it survives server rendering, and shipping declaration files so props and events are typed for callers.

**Why after rung 8:** because this is the first rung whose audience is not you. Every earlier decision could be revised by editing the file; here the caller is in another codebase and can only be reached through the API surface, a runtime warning, or a type error. That changes what "correct" means. It follows rung 8 because a library author has to know what the engine does under someone else's usage patterns, and it follows rung 7 because "SSR-safe" is not a checkbox — it is the specific discipline of not touching browser APIs during install or first render.

**Handle:** install your own plugin into an app you did not write the components for, using only the public install call, and see what you forgot.

---

## Rung 10 — Cross-framework islands

**Lesson:** [./lessons/L10-cross-framework-islands.md](./lessons/L10-cross-framework-islands.md)

**Cluster:** The two-operation island contract: mount into an element, return a cleanup. Vue supplying it directly, since each created app is an isolated application with its own component tree, reactivity scope, plugin registry and injection context. Isolation as a feature — two apps on a page cannot inject across, cannot share a store unless bridged. The shell holding every cleanup handle and calling them on teardown. The server-side form of the same idea: ship the shell as static HTML, hydrate only the interactive slots.

**Why last:** it is the only rung where the framework itself is a variable. Making that call responsibly requires everything below it — you need rung 6 to know what a store's scope actually is before you can say two islands don't share one, rung 7 to know what selective hydration buys, rung 8 to know that each app carries its own effect graph, and rung 9 to know what an installed plugin's boundary is. The architectural payoff is the seam: when a rewrite cannot be afforded, an explicit boundary lets one slot change runtime while its neighbor doesn't, and users see no discontinuity.

**Handle:** tear it down. Navigate away mid-animation and confirm every listener is gone and every subtree is clean. An island boundary is only real if it holds under unmount.

---

## The shape of the climb

```mermaid
flowchart LR
    A["one value<br/>L01"] --> B["one component<br/>L02, L03"]
    B --> C["one component,<br/>under load or off-tree<br/>L04, L05"]
    C --> D["one application<br/>L06"]
    D --> E["one application,<br/>rendered twice<br/>L07"]
    E --> F["the engine itself<br/>L08"]
    F --> G["code for strangers<br/>L09"]
    G --> H["several runtimes,<br/>one page<br/>L10"]
```

The unit of work grows every rung; the mechanism never changes. That is why rung 8 lands where it does — by then the mechanism has been the same thing nine times, and naming it is a consolidation rather than an introduction.
