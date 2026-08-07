---
title: "Angular — Concepts"
tags: [angular, study-guide, concepts, frontend]
---

# Angular — Concepts

You already know how to build UI. You know components, props, derived state, effects, routing, forms, and why a re-render happened. None of that is what makes Angular hard to enter.

What makes it hard is that Angular is a *framework* in the strong sense — it owns dependency injection, HTTP, routing, forms, and the render scheduler, and it has opinions about all of them — and that the framework changed shape dramatically between v17 and v22. The idioms that a React or Vue engineer would naturally reach for (a hook-shaped composable, a fetch wrapper, a context provider) all have Angular counterparts, but they live in framework machinery rather than in userland patterns. And the version you are reading about matters more than in almost any other ecosystem: **half the Angular content on the internet describes a framework that no longer behaves that way.**

This ladder is ordered to get a senior engineer productive fast, then honest, then dangerous. Rungs 1–2 buy you the ability to read any file. Rung 3 relocates your reactivity instincts. Rung 4 is the rung people skip and regret, because DI is not "how I get my service" — it is the substrate that makes guards, interceptors, and half the modern API surface possible. Rungs 5–8 are the framework's owned domains, in the order you will actually hit them in a codebase. Rung 9 is the mental model that turns "the UI didn't update" from voodoo into a one-sentence diagnosis. Rung 10 is judgment.

Verified against **Angular 22** (stable, released 2026-06-03). Support is 12 months active + 12 months LTS per major, so v21 and v20 are LTS and v19 and earlier are EOL. Angular 22 requires TypeScript 6 and supports Node.js 26. Check [angular.dev](https://angular.dev) for exact API shapes.

Companion: [rubric.md](./rubric.md) — where you actually are.

---

```mermaid
flowchart TD
    R1["1. Standalone components<br/>+ template control flow"] --> R2["2. Component API<br/>(signal inputs, outputs, projection)"]
    R2 --> R3["3. Signals<br/>(the reactivity shift)"]
    R3 --> R4["4. DI and the injector tree"]
    R4 --> R5["5. RxJS idiom<br/>+ signal interop"]
    R4 --> R6["6. HttpClient<br/>+ functional interceptors"]
    R5 --> R6
    R4 --> R7["7. Routing, guards,<br/>lazy boundaries"]
    R6 --> R8["8. Forms<br/>(three systems, one decision)"]
    R7 --> R8
    R3 --> R9["9. Change detection,<br/>zoneless, performance"]
    R8 --> R9
    R9 --> R10["10. Architecture, testing,<br/>migration judgment"]

    subgraph FOUND["Foundations - read any file"]
        R1
        R2
    end
    subgraph SUB["Substrate - everything modern depends on these"]
        R3
        R4
    end
    subgraph OWNED["Framework-owned domains"]
        R5
        R6
        R7
        R8
    end
```

---

## Rung 1 — [Beginner] Standalone Components and the Template Language

**Cluster:** The `@Component` decorator and its `selector` / `imports` / `template` / `styles`; standalone as the default since v19 and what `standalone: false` signals; interpolation `{{ }}`, property binding `[x]`, event binding `(x)`; the built-in control flow blocks `@if` / `@else` / `@for` / `@empty` / `@switch` / `@defer` introduced in v17; `track` as a requirement, not a nicety; the deprecated `NgIf` / `NgFor` / `NgSwitch` directives and how to recognize them.

Start here because you cannot read *anything* — a service, a guard, a form — until templates stop being noise. Angular templates are a compiled language, not JSX: the compiler parses the template, resolves which directives and components apply from the `imports` array, and emits update instructions. That is why `imports` is load-bearing and why a component silently rendering nothing usually means you forgot to import the thing you used.

The v17 control flow blocks are the current idiom, and this is not merely stylistic: `NgIf`, `NgFor`/`NgForOf`, and `NgSwitch` are **officially deprecated in the API reference** with the verbatim notice *"Use the `@if` block instead. Intent to remove in a future major release."* (No removal version has been announced — do not let anyone tell you one.) `@for` **requires** a `track` expression, which is Angular forcing the lesson React teaches with key warnings: identity across renders is your responsibility, and getting it wrong corrupts DOM state rather than merely slowing things down.

Standalone became the default in **v19.0.0**. You do not write `standalone: true`; if you see `standalone: false`, that component belongs to an `NgModule` and you are reading older code.

**Handle:** Scaffold a fresh app with the CLI and build a three-component page with no `NgModule` anywhere — a list rendered with `@for ... track`, an `@empty` block, and a detail panel behind `@if` / `@else`. Then open a v16-era tutorial and mark every line that is now stale.

---

## Rung 2 — [Beginner] Component API: Signal Inputs, Outputs, and Projection

**Cluster:** `input()` and `input.required()`, `output()`, `model()` for two-way binding, `viewChild()` for template queries; content projection with `<ng-content>` and named slots; host bindings; which lifecycle hooks still matter once state is signal-shaped.

This is rung 2 rather than rung 5 because a component's public surface is the first thing you must design, and because the modern surface is already signal-based — meeting signals here, in their most concrete form, softens rung 3. `input()` returns a signal you *call*: `this.title()`. That parenthesis is the whole reactivity model leaking through, in the friendliest possible place. `model()` is the two-way case (Vue's `defineModel`, roughly), and `output()` replaces the `EventEmitter` you'll see in older files.

Content projection is Angular's `children`. Named slots via selector are how you build a component whose header, body, and footer are all caller-supplied without inventing configuration props.

**Handle:** Build a `DataPanel` with one required input, one optional input with a default, a `model()` for expanded state that a parent two-way binds, an `output()`, and a projected header slot. Then rewrite it using the old `@Input()`/`@Output()` decorators so you can read both dialects fluently.

---

## Rung 3 — [Novice] Signals: The Reactivity Shift

**Cluster:** `signal()`, `computed(fn, options?)`, `effect()`, `linkedSignal({ source, computation, equal?, debugName? })`; the dependency graph as lazy, memoized, and pull-based; why `computed` is the default tool and `effect` is the exception; `debounced()` (v22).

Signals are the rung where your React instincts need relocating rather than translating. A signal is not `useState` — there is no render pass that produces a fresh snapshot. A signal is a node in a graph that holds a value and knows who reads it. `computed()` is lazy and memoized: it recomputes only when something reads it *after* a dependency changed, and it discovers its dependencies by observing which signals you actually read while evaluating. That means a `computed` whose branch never reads a signal does not depend on it.

The discipline is the same one React eventually taught with "you might not need an effect," but with sharper consequences here: **derive with `computed`, don't sync with `effect`.** An `effect` that writes to another signal creates a graph edge Angular cannot see, so ordering becomes emergent and your UI lands a beat late. `effect` is for pushing *out* of the graph — logging, imperative DOM, third-party widgets. `linkedSignal` covers the genuinely awkward case: a value that should reset when a source changes but remain locally writable in between (the selected row that resets when the filter changes).

```mermaid
flowchart LR
    subgraph W["Writable roots"]
        S1["signal: filter"]
        S2["signal: page"]
    end
    subgraph D["Derived - lazy, memoized"]
        C1["computed: visibleRows"]
        C2["computed: pageCount"]
    end
    subgraph L["Locally writable, source-tracking"]
        LS["linkedSignal: selectedRow<br/>(resets when filter changes)"]
    end
    subgraph OUT["Leaving the graph"]
        T["template render"]
        E["effect: analytics, imperative DOM"]
    end

    S1 --> C1
    S2 --> C1
    C1 --> C2
    S1 --> LS
    C1 --> T
    C2 --> T
    LS --> T
    C1 --> E

    E -. "writing back here<br/>is the anti-pattern" .-> S2
```

**Handle:** Find (or write) a component that keeps three interdependent values in sync inside `effect()` calls, and rewrite it so exactly one signal is writable, everything derived is `computed`, and the only surviving effect genuinely talks to something outside Angular.

---

## Rung 4 — [Novice] Dependency Injection and the Injector Tree

**Cluster:** `inject()` as the modern idiom; `providedIn: 'root'` and v22's `@Service()` decorator; the hierarchical injector — element injectors, component providers, route-level providers, the environment injector chain; `InjectionToken` for non-class dependencies; injection context and why it has boundaries; `injectAsync()` (v22) for lazily code-split services.

This is the rung most React engineers skip, because "DI" sounds like a ceremonious way to import a module. It is not. In Angular, DI is the substrate: **functional guards, functional interceptors, `toSignal`'s auto-cleanup, and `takeUntilDestroyed()` all work because `inject()` can reach an ambient injector.** If you don't own this rung, every one of those APIs feels like magic and you will misuse all of them.

The tree is the actual content. A dependency resolves by walking up from the point of request: element/component injectors first, then the environment chain (route injectors, then the root environment injector). That is what "provided at the route level" means — a new environment injector created for a lazily-loaded route, so its services live and die with the feature. `providedIn: 'root'` is a tree-shakable app-wide singleton; v22's `@Service()` decorator is an ergonomic equivalent for exactly that root case. (Whether `@Service()` supports non-root scopes with full `@Injectable` option parity is not something to assert — check the docs.)

```mermaid
flowchart TD
    REQ["Component calls inject(TokenX)"] --> EI{"Provided on this<br/>component or an<br/>ancestor element?"}
    EI -->|yes| HITE["Return that instance<br/>(one per component instance)"]
    EI -->|no| RI{"Provided in a route-level<br/>environment injector<br/>on the active route chain?"}
    RI -->|yes| HITR["Return that instance<br/>(one per routed feature)"]
    RI -->|no| ROOT{"providedIn: 'root'<br/>or @Service(), or in the<br/>root providers array?"}
    ROOT -->|yes| HITROOT["Return the app-wide singleton"]
    ROOT -->|no| ERR["NullInjectorError:<br/>no provider for TokenX"]

    HITE --> LIFE1["Lifetime: the component"]
    HITR --> LIFE2["Lifetime: the lazy route"]
    HITROOT --> LIFE3["Lifetime: the application"]
```

**Handle:** Place three services correctly — one app-wide singleton, one per-routed-feature, one per-component — and prove the scoping by logging instance identity as you navigate and as components mount. Then explain, without hand-waving, why a functional guard can call `inject()` at all.

---

## Rung 5 — [Intermediate] RxJS as the Ambient Idiom, and Signal Interop

**Cluster:** Observables as the language Angular's own APIs speak (HTTP, router events, form value changes); the operators that carry real semantics — `switchMap` / `mergeMap` / `concatMap` / `exhaustMap`, `catchError`, `shareReplay`; cold vs hot; `@angular/core/rxjs-interop` with `toSignal(obs, { initialValue })` and `toObservable(sig)`; `resource`, `rxResource`, and `httpResource`, **stable in v22**.

You cannot opt out of RxJS in Angular, because the framework's own surfaces return observables. But you also should not treat it as the app's state model anymore. The honest 2026 position: **RxJS is the right tool for event streams with time semantics — cancellation, retry, debounce, backpressure — and signals are the right tool for state.** The operators worth real fluency are the flattening four, because they differ exactly in what happens to an in-flight inner subscription when a new outer value arrives: `switchMap` cancels (type-ahead), `concatMap` queues (ordered writes), `mergeMap` runs concurrently (independent fire-and-forget), `exhaustMap` ignores while busy (double-submit protection).

`toSignal` is the bridge, and its two behaviors matter: it subscribes immediately, and it unsubscribes when its injection context is destroyed — which is rung 4 paying for itself. `httpResource` and `rxResource` go further, expressing "async data that lives in the signal graph" directly, with status and reload built in; `httpResource` integrates with Transfer State in v22.

Do **not** assert a specific RxJS major or peer-dependency range for Angular 22 — that is not something to state from memory.

**Handle:** Build a type-ahead search twice: once as a hand-written RxJS pipeline with `switchMap`, once with `rxResource`/`httpResource` in the signal graph. Then write the two-sentence rule your team would use to pick between them.

---

## Rung 6 — [Intermediate] HttpClient, Functional Interceptors, and the JWT Story

**Cluster:** `provideHttpClient(withInterceptors([...]))`; the functional interceptor signature `(req: HttpRequest<unknown>, next: HttpHandlerFn) => Observable<HttpEvent<unknown>>`; request immutability and `req.clone({ headers: req.headers.append(...) })`; `FetchBackend` as the v22 default and `withFetch()` being deprecated; `reportDownloadProgress` / `reportUploadProgress` replacing the deprecated `reportProgress`; error handling and retry.

Interceptors come right after DI and RxJS because they *are* DI plus RxJS: a plain function that calls `inject()` for whatever it needs and returns an observable pipeline. That's the whole design, and it's why the class-based `HttpInterceptor` you'll see in older code now looks like ceremony.

This is the natural home for auth. Attaching a JWT is four lines; the interesting engineering is the 401 path. A naive interceptor fires a refresh per failed request, so a page that loads six endpoints concurrently issues six refreshes, five of which race and some of which invalidate the token the others just got. The standard shape is single-flight: one shared refresh observable, other 401s wait on it, everyone replays with the new token, one failure path to login.

Two version tells: **v22 uses `FetchBackend` by default**, so anyone telling you to add `withFetch()` is reading pre-v22 docs (it's deprecated as redundant), and requests are immutable, so mutating `req.headers` silently does nothing.

```mermaid
sequenceDiagram
    participant C as Component
    participant I as authInterceptor
    participant T as TokenService
    participant S as API
    C->>I: GET /orders
    I->>T: read access token
    T-->>I: token
    I->>S: GET /orders (Authorization attached via req.clone)
    S-->>I: 401 Unauthorized
    I->>T: refresh in flight?
    alt no refresh running
        T->>S: POST /refresh
        S-->>T: new token pair
        T-->>I: shared refresh completes
    else refresh already running
        T-->>I: wait on the shared refresh, no second call
    end
    I->>S: retry GET /orders with new token
    S-->>I: 200 OK
    I-->>C: response
    Note over I,T: One refresh serves every queued 401,<br/>a failed refresh redirects to login exactly once
```

**Handle:** Ship a JWT interceptor with single-flight refresh and prove it: fire five concurrent requests against an expired token and assert exactly one refresh call left the app.

---

## Rung 7 — [Intermediate] Routing, Guards, and Lazy Boundaries

**Cluster:** `provideRouter([...])`; `loadComponent` and `loadChildren: () => import('./x.routes')` (no `.then()` for a default export); functional guards — `CanActivateFn = (route: ActivatedRouteSnapshot, state: RouterStateSnapshot) => MaybeAsync<GuardResult>` returning `true`, `false`, or a `UrlTree`; resolvers; route-level providers as injector boundaries; `isActive()` returning a **Signal** in v22.

Routing lands here because a route is two things at once: a URL boundary and an **injector boundary**. That second half is what rung 4 unlocked — `providers` on a lazily-loaded route creates an environment injector scoped to that feature, which is how you get per-feature service lifetimes without a global registry.

Guards are the cleanest illustration of the functional turn. A `CanActivateFn` is a function that `inject()`s what it needs and returns a decision. Returning a `UrlTree` (from `router.parseUrl('/login')`) rather than injecting `Router` and calling `navigate()` matters: the redirect becomes part of the navigation the router is already processing instead of a side effect racing it. Guards authorize; resolvers pre-load; conflating them produces a codebase where nobody can say why a page is blank.

Angular 22 also added router options worth knowing exist — `withExperimentalPlatformNavigation()` for the browser Navigation API, `withExperimentalAutoCleanupInjectors`, `destroyDetachedRouteHandle`, and wildcard routes with trailing segments like `'foo/**/bar'`. Treat the experimental ones as things to read about, not adopt on sight; the exact semantics of the auto-cleanup option are not well documented yet.

**Handle:** Build a lazily-loaded admin area behind a functional guard that redirects via `UrlTree`, preserves the attempted URL, and scopes an admin-only service to the route injector — then verify in DevTools that the admin chunk really is a separate bundle.

---

## Rung 8 — [Advanced] Forms: Three Systems, One Decision

**Cluster:** Reactive forms (`FormGroup`/`FormControl`, typed forms, sync/async validators, dynamic arrays); template-driven forms; **Signal Forms, stable as of v22**, from the `@angular/forms/signals` entry point — `form(modelSignal, schema?)` returning a `FieldTree`, bound with the `FormField` directive via `[formField]`; `FieldState` signals; `compatForm` as the bridge; the rename hazard.

Forms are rung 8 because doing them well requires everything before: signals (3), DI (4), async validation (5–6), and route-scoped state (7). Angular now has three form systems and — this is the part people get wrong — **none of them is deprecated.** angular.dev explicitly says reactive forms "remain a solid choice," especially for existing apps, while Signal Forms "work best in new applications built with signals." v22 added `compatForm` precisely so a codebase can hold both during migration.

The rename hazard is load-bearing and worth memorizing because it dates any tutorial instantly: the binding directive was `Control`, then `Field` / `[field]` in v21 pre-releases, and is now **`FormField` / `[formField]`** — the old `Field` directive was *removed*. Likewise `field` became `fieldTree` on validation-error interfaces and field contexts. Anything showing `[control]` or `[field]` is stale.

`FieldState` exposes `value`, `valid()`, `invalid()`, `pending()`, `dirty()`, `touched()`, `disabled()`, `readonly()`, `hidden()`, `submitting()`, `name`, and `disabledReasons()`. Note the deliberate asymmetry: `valid()` is true only when there are no errors **and** no pending validators, while `invalid()` is true on errors regardless of pending — so `!valid()` is not `invalid()`, and a submit button wired to the wrong one will misbehave during async validation. v22 also added `FormRoot`, a `submit()` helper, `validateStandardSchema()` with dynamic schemas, a `when` property for `disabled`/`readonly`/`hidden`, and CSS class support via `provideSignalFormsConfig()` / `NG_STATUS_CLASSES`. Beyond `required` and `email`, don't write validator or `schema()` signatures from memory — read the docs.

```mermaid
flowchart TD
    START{"New form in<br/>which codebase?"} -->|"Greenfield app,<br/>already signal-based"| SF["Signal Forms<br/>(@angular/forms/signals, stable v22)"]
    START -->|"Existing app with<br/>reactive forms everywhere"| EX{"Does this form need<br/>signal-native state?"}
    START -->|"Trivial - a couple of<br/>fields, no cross-validation"| TD["Template-driven<br/>(still supported)"]
    EX -->|no| RF["Reactive forms<br/>(not deprecated, still a solid choice)"]
    EX -->|yes| BRIDGE["Signal Forms for the new form<br/>+ compatForm to bridge (v22)"]
    SF --> CHECK["Bind with FormField via [formField]<br/>NOT [control] and NOT [field]"]
    BRIDGE --> CHECK
```

**Handle:** Implement one hard form twice — cross-field validation, an async uniqueness check, a dynamic repeating section — in reactive forms and in Signal Forms. Then write the one-page memo telling a specific team which to adopt and what they'd migrate first.

---

## Rung 9 — [Advanced] Change Detection, Zoneless, and Rendering Performance

**Cluster:** What actually schedules a render; zoneless as **stable since v20.2 and the default since v21**, with `zone.js` no longer included by default; `provideZonelessChangeDetection()` (only needed on v20 or to override) vs `provideZoneChangeDetection()` as the opt-*back*-in escape hatch; **`OnPush` as the v22 default**; **`ChangeDetectionStrategy.Default` renamed to `Eager`**; `markForCheck`; `afterNextRender()` / `afterEveryRender()` replacing `NgZone.onStable`; `@defer` triggers; incremental hydration on by default via `provideClientHydration()` in v22.

This is the rung that converts Angular's most infamous class of bug from voodoo into a sentence. Historically, zone.js monkey-patched every async browser API so Angular could re-check the whole component tree after literally anything. That is gone by default: **zoneless is the default since v21**, and **`OnPush` is the default in v22** — you no longer write `changeDetection: ChangeDetectionStrategy.OnPush`, and `ng generate component` produces it. Note carefully that `Default` was **renamed to `Eager`** in v22 (with `Default` deprecated), so anyone describing "Default strategy" as current is describing a framework two names behind.

The practical consequence is one question: **what notified Angular that this component needs re-rendering?** In a zoneless, OnPush world the answers are a small, enumerable set — a signal read in the template changed, an `async` pipe emitted, a bound host/template event fired, or something called `markForCheck()`. If you mutate an object in place and its identity never changes and no signal was touched, nothing notified anything, and the screen is stale. The correct fix is at the source (signals, immutable updates), not a sprinkled `detectChanges()`.

Migration mechanics: remove `zone.js` from `polyfills` in `angular.json`, uninstall the package, and replace `NgZone.onStable` reliance with `afterNextRender()` / `afterEveryRender()`. Angular ships an **`onpush_zoneless_migration`** schematic that analyzes code and produces a migration plan — that is the one schematic name worth quoting; don't invent others.

```mermaid
stateDiagram-v2
    [*] --> Clean
    Clean --> Dirty: signal read in template changed
    Clean --> Dirty: async pipe emitted
    Clean --> Dirty: bound event / host listener fired
    Clean --> Dirty: markForCheck() called
    Clean --> Stale: object mutated in place,<br/>no signal touched, no event
    Dirty --> Rendering: scheduler runs change detection
    Rendering --> Clean: template updated, DOM committed
    Rendering --> AfterRender: afterNextRender / afterEveryRender
    AfterRender --> Clean
    Stale --> Stale: screen never updates<br/>(fix the source, not with detectChanges)
    Stale --> Dirty: convert to a signal or<br/>an immutable replacement
```

**Handle:** Take a component that stops updating after a zoneless migration, name the missing notification in one sentence, fix it at the source, and explain the difference to whoever wrote it. Then add a `@defer` block with a real trigger and measure what left the initial bundle.

---

## Rung 10 — [Master] Architecture, Testing Strategy, and Migration Judgment

**Cluster:** Feature boundaries and route-scoped injectors at scale; the honest NgModule position; state strategy across component signals, service-held signals, `httpResource`, and third-party stores; testing with **Vitest as the default runner** via the `@angular/build:unit-test` builder, `TestBed` as the core API, and signal bindings at creation; the deprecation of webpack support in v22; sequencing an upgrade.

The last rung is judgment, and judgment in Angular is mostly about **what you deliberately do not do.**

*Structure.* Standalone removed the ceremony of NgModules but not the need for boundaries. The boundary that carries real weight now is the lazily-loaded route with its own `providers`: it bounds the bundle, it bounds service lifetime, and it gives you a place to say "this feature owns this state." A perfectly standalone app with one shared folder that everything imports is still a mud ball.

*NgModules.* Hold the honest line. `@NgModule` is **not marked deprecated** in the v22 API reference and remains supported with an official guide. Many blog posts claim it was "officially deprecated" or "hard-deprecated in v21"; that is not in the docs. The correct framing is *legacy, not recommended for new code, still supported* — which means migration is an economic decision, not a compliance one. There is no announced removal version, and inventing one to win an argument is how teams end up rewriting code that was fine.

*State.* The default should be boring: component signals for local state, a `providedIn`-scoped service holding signals for shared state, `httpResource`/`rxResource` for server data. A third-party store must justify itself against that baseline, not against a strawman of prop drilling.

*Testing.* **Vitest is the default runner** (`ng test --runner` defaults to `vitest`; Karma is still selectable), `TestBed` remains the core API, and v22 lets you pass signal bindings at creation — `TestBed.createComponent(Cmp, { bindings: [inputBinding('value', sig), outputBinding('valueChange', fn)] })` — which makes component tests read like usage instead of setup. Do not quote performance numbers for the runner switch; the widely-repeated speedup figures are single-source marketing claims.

*Sequencing.* The pattern that works: land the mechanical migrations first (control flow blocks, standalone, functional guards and interceptors), because they are schematic-assisted and low-risk; then the ones that change runtime behavior (zoneless, OnPush) behind the `onpush_zoneless_migration` schematic's analysis and a real risk assessment; then the build (webpack support is **deprecated in v22** — `@angular-devkit/build-angular` and `@ngtools/webpack` — with the esbuild/Vite-based application builder as the path forward); and leave forms migration for last, per-form, using `compatForm`, because it touches product behavior most and buys the least.

*And know what you don't know.* Several much-discussed items are not settled: selectorless components (sources directly contradict each other on whether it shipped or was deprioritized), the `@boundary` error-boundary syntax (targeted for developer preview Q3 2026 per the official blog — possibly not shipped), TSGo (roadmap says prototyping). Angular does ship an **MCP server** (introduced v21) so AI assistants can read project structure, and **`@angular/aria`** is real and stable in v22 — headless, unstyled accessible WAI-ARIA pattern directives, positioned alongside Material (styled components) and the CDK (primitives). Being the person who states confidently which of these exist, and hedges on the rest, is most of what senior looks like in a fast-moving framework.

**Handle:** Write the migration plan for a 200k-line app three majors behind: order of operations, mechanical vs. judgment changes, what you deliberately never migrate, how the team keeps shipping throughout, and the evidence that would make you abandon the plan.

---

*Verify all API details against [angular.dev](https://angular.dev) — this document is a map of the terrain and the decisions, not a syntax reference.*
