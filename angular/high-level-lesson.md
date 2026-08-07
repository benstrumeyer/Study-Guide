# Angular, End to End: From Standalone Components to Zoneless Rendering

> A single-sitting tour of modern Angular (v22, stable as of 2026-06-03) — components, signals, DI, HTTP, routing, forms, change detection, and the architectural judgment to pull it together.

**Tier:** Foundational-to-Advanced Mini-Course
**Lesson handle:** angular/high-level-lesson

## Intuition

Picture Angular as a small city that has been rebuilt three times on the same street grid. The streets — components, services, templates — are still where they were a decade ago. But the buildings on those streets have been torn down and rebuilt with completely different construction methods. The building that used to require a permit application, an inspector, and a module registration form (an `NgModule`) now just... exists, standalone, the moment you declare it. The traffic-control system that used to watch every intersection in the city all the time, all day, whether or not anything was happening (zone.js-driven change detection) has been replaced by a system that only turns the lights on when a car (a signal) actually approaches (zoneless, signal-driven change detection). The forms department used to have exactly two ways to fill out paperwork — one with plain paper you filled out and dropped in a box (template-driven), one with a pre-printed carbon-copy form the office kept a live copy of (reactive) — and now there's a third way that is aware, at every keystroke, of exactly what changed and who's watching (signal forms).

If you learned Angular before roughly 2023-2024, most of what you knew is still recognizable in outline but different in default. The mental model you need isn't "forget everything," it's "the defaults moved." Standalone is now the default. `OnPush`-style efficient rendering is now the default. Zoneless is now the default. Fetch-based HTTP is now the default. Vitest is now the default test runner. Reading modern Angular code, or writing it, mostly means knowing which knob used to be off and is now on — and which knob (like NgModules, like `zone.js` availability, like reactive forms) is still there as a deliberate, supported choice rather than a relic.

This guide walks the whole ladder once, end to end, so you can hold the shape of the whole framework in your head, then go deep on any one rung.

## What's actually happening

### Rung 1 — Standalone components and the template language

A component in modern Angular is just a class with a `@Component` decorator, a template, and — since standalone became the default in v19.0.0 — no `NgModule` wrapping required. You don't write `standalone: true` anymore; that's implicit. If you *do* need a component to live inside a legacy `NgModule` (maintaining an older codebase, say), you write `standalone: false` explicitly to opt out of the new default. `@NgModule` itself is not deprecated in the API reference — it's a fully supported, documented pattern, just not the recommended one for new code. Treat it as "legacy but real," not "banned."

The other big shift on this rung is the template control-flow syntax. The old structural directives — `*ngIf`, `*ngFor` (aka `NgForOf`), `*ngSwitch` — are officially marked deprecated in the API docs, each with a notice pointing at the block-based replacement, and each carrying "intent to remove in a future major release" (no version number attached — don't let anyone tell you it's "gone in v25" or similar, because that hasn't been announced). The replacements are the built-in control-flow blocks: `@if`, `@for`, `@switch`, and `@defer`, which landed in v17 and are now the idiomatic way to write conditional and repeated markup directly in the template, no directive import needed. `@for` requires you to supply a `track` expression — Angular needs to know what identity to use for diffing the list across renders, the same conceptual job a `key` prop does in other component frameworks, and leaving it out isn't a style ding, it's a compile error waiting to become a runtime performance and identity bug.

v22 pushed the template language further: comments are now legal inside element tag definitions, you can use spread/rest syntax inside array and object literals and function calls in templates, arrow functions with implicit returns are usable, `instanceof` checks work, `@switch` supports multiple `@case` values falling through to one block, and there's an exhaustiveness-checking mechanism (`@default never` / a `never(...)` wrapper) so a `@switch` over a closed set of values can tell you at compile time if you forgot a case. Also worth knowing: optional-chaining (`?.`) in templates now follows standard JavaScript semantics (short-circuits the whole chain on null/undefined) rather than Angular's older, slightly different behavior — there's a `$null()` wrapper available if you specifically need the old semantics for some legacy expression.

### Rung 2 — Component API: signal inputs, outputs, and projection

The API surface a component exposes to its parent is now signal-shaped: `input()` for data flowing in, `output()` for events flowing out, `model()` for two-way bindable state, and `viewChild()` for reaching into the DOM/child component tree, all as functions that return signals (or signal-like handles) rather than decorator-annotated class fields. Content projection (`<ng-content>`) still works the way it always did structurally, but querying what got projected is done through the signal-based query functions rather than the older `@ContentChild`/`@ViewChild` decorator pattern that Angular carried for years.

### Rung 3 — Signals: the reactivity shift

This is the conceptual center of gravity for the whole framework redesign. A signal is a container that (a) holds a value, and (b) knows who's reading it, so that when the value changes, exactly the things that depend on it — and nothing else — get notified. `signal()` creates a writable one. `computed(fn, options?)` derives a new signal from others, recalculating lazily only when read after a dependency changed. `effect()` runs a side effect whenever its signal dependencies change. `linkedSignal({source, computation, equal?, debugName?})` is a writable signal whose default value tracks another signal until you explicitly overwrite it. v22 also added `debounced()` for debouncing a signal or a resource's updates.

Async data fetching has its own signal-shaped primitive now too: `resource` (and its RxJS-flavored sibling `rxResource`, and the HTTP-flavored `httpResource`) went from experimental/developer-preview status to fully **stable in v22**. These give you a signal that represents "the current state of an async operation" — loading, value, error — without you hand-rolling that state machine with subscriptions and manual flags.

For interop with the RxJS-based code that still runs most Angular apps' data layers, `@angular/core/rxjs-interop` exports `toSignal(observable, {initialValue})` to turn a stream into a signal (it subscribes immediately and cleans up automatically when its context is destroyed — you don't manage that subscription by hand), and `toObservable` for the reverse direction.

### Rung 4 — Dependency injection and the injector tree

Angular's DI system is a tree of injectors mirroring (roughly) the component tree, and a request for a dependency walks up that tree looking for a provider. The modern way to *ask* for a dependency inside any injection context is the `inject()` function, called at the top of a constructor, a field initializer, or inside a functional guard/interceptor (which is precisely what makes those functional — no class, no constructor injection ceremony required, just call `inject()` where you need something).

v22 adds two DX conveniences worth knowing by name: a `@Service()` decorator that's an ergonomic shorthand for the common `@Injectable({providedIn: 'root'})` pattern, and `injectAsync()` for lazily injecting a service that hasn't been loaded yet (code-split services) — that one requires the service actually be auto-provided at the root (via `providedIn: 'root'` or the new `@Service()` decorator) for the lazy resolution to have somewhere to land.

### Rung 5 — RxJS as the ambient idiom, and signal interop

Even in a signals-forward Angular app, RxJS hasn't gone away — it's still the substrate for the router's navigation events, `HttpClient`'s observable-returning methods, and any event stream that's naturally push-based over time rather than a single current value. The practical skill here is knowing which tool fits which shape of problem: a signal is "the current value of something, and reactively derived values from it"; an Observable is "a stream of events over time, with operators for combining, filtering, and sequencing them." `toSignal`/`toObservable` are the bridge, and `resource`/`rxResource` are Angular's attempt to give you the ergonomics of a signal on top of async work that's naturally Observable-shaped underneath.

### Rung 6 — HttpClient, functional interceptors, and the JWT story

`HttpClient` in v22 uses the Fetch API under the hood by default (`FetchBackend` is the default backend) — the old `XMLHttpRequest`-based path and the `withFetch()` flag you used to add to opt into fetch are both no longer something you reach for; `withFetch()` is itself deprecated now because it's redundant with the new default.

The idiomatic place to attach an auth token, log requests, or handle errors uniformly is a functional interceptor: a plain function matching roughly `(req: HttpRequest<unknown>, next: HttpHandlerFn) => Observable<HttpEvent<unknown>>`, registered via `provideHttpClient(withInterceptors([...]))`. Inside it you can call `inject()` to reach a token service, and because `HttpRequest` objects are immutable, you attach a header by cloning: `req.clone({headers: req.headers.append(...)})`, then pass the clone to `next()`. One more small-but-real v22 change: the old single `reportProgress` flag is deprecated, split into `reportDownloadProgress` and `reportUploadProgress` so you can opt into just the direction you actually need.

### Rung 7 — Routing, guards, and lazy boundaries

Routing config is now assembled with `provideRouter([...])`, and route guards are plain functions rather than injectable classes: a `CanActivateFn` has the shape `(route: ActivatedRouteSnapshot, state: RouterStateSnapshot) => MaybeAsync<GuardResult>`, and it returns `true` to allow navigation, `false` to block it, or a `UrlTree` (built with something like `router.parseUrl('/login')`) to redirect. Lazy-loading a route's children is a one-liner pointing at a dynamic import — `loadChildren: () => import('./x.routes')` — and if that module's default export is the routes array, you don't even need the `.then()` unwrapping step that older lazy-loading examples show.

v22 added router refinements: `isActive()` now returns a signal instead of a plain boolean, so "is this link currently active" can drive reactive UI directly; wildcard routes can match a trailing segment pattern like `'foo/**/bar'`; and there are a couple of experimental flags (`withExperimentalPlatformNavigation()` for integrating with the browser's newer Navigation API, `withExperimentalAutoCleanupInjectors`) that are real but explicitly experimental — treat them as "worth knowing exist," not "reach for by default."

### Rung 8 — Forms: three systems, one decision

Angular now genuinely has three form systems, and — this is the important framing — **none of the older two is deprecated**. Template-driven forms (`ngModel`-based, paper-form style) and reactive forms (`FormGroup`/`FormControl`-based, explicit and testable) both remain fully supported; the docs describe reactive forms as "a solid choice," especially for apps that already use them.

The new arrival is **Signal Forms**, which went from experimental in v21 to **stable in v22**. They live at the `@angular/forms/signals` entry point (still inside the `@angular/forms` package, just a deeper import path). The core shape: `form(modelSignal, schema?)` returns a `FieldTree`, and you bind an individual field in the template with the `FormField` directive via `[formField]`. That directive name has a genuine, load-bearing history of churn worth knowing if you're reading anything written during the v21 development cycle: it was called `Control` at one point, got renamed to `Field`/`[field]` in a v21 pre-release, and was renamed again to `FormField`/`[formField]` before stabilizing — the old `Field` directive was removed entirely, so any tutorial showing `[control]` or `[field]` is describing a version that no longer exists. A parallel rename happened on the validation side: what used to be exposed as `field` on error/validation contexts is now `fieldTree`.

Each field's live state comes through as signals on a `FieldState`-shaped object: `value`, `valid()`, `invalid()`, `pending()`, `dirty()`, `touched()`, `disabled()`, `readonly()`, `hidden()`, `submitting()`, plus `name` and `disabledReasons()`. One subtlety worth internalizing rather than assuming: `valid()` is only true when there are *no* errors **and** no validators still pending — but `invalid()` is true the moment there's an error, regardless of what else is still pending. They are not simple opposites of each other during an in-flight async validation.

v22 rounded Signal Forms out with a `FormRoot` directive, a `submit()` helper, `validateStandardSchema()` for dynamic schema-driven validation, a `when` property to make `disabled`/`readonly`/`hidden` conditional, CSS-class wiring via `provideSignalFormsConfig()`/`NG_STATUS_CLASSES`, and — notably — `compatForm`, a bridge that lets Signal Forms and Reactive Forms interoperate, which matters a lot for anyone migrating an existing reactive-forms codebase incrementally rather than all at once.

### Rung 9 — Change detection, zoneless, and rendering performance

This is where "the defaults moved" is most dramatic. Historically Angular used `zone.js` to monkey-patch essentially every async browser API (timers, DOM events, fetch, promises) so it would know, globally, "something happened, go check the whole component tree for changes." That's a blunt instrument: it works, but it means Angular is potentially re-checking components that couldn't possibly have changed, on every tick of async activity anywhere in the app.

**Zoneless change detection has been stable since v20.2 and is the default since v21** — as of v21, `zone.js` is no longer included in a new project by default at all. On v20 specifically you'd opt in with `provideZonelessChangeDetection()`; on v21+ you don't need to opt in, and the escape hatch if you need the old zone-based behavior back is `provideZoneChangeDetection()`. If you're migrating an older app, the practical steps are: remove `zone.js` from the polyfills entry in the build config, uninstall the package, and replace any code that relied on `NgZone.onStable` firing (a common pattern for "run this after Angular settles") with `afterNextRender()` or `afterEveryRender()`, which are the render-lifecycle-aware replacements. There's also an `onpush_zoneless_migration` schematic Angular ships specifically to analyze an existing codebase and produce a migration plan for this transition.

The companion default-flip: **`ChangeDetectionStrategy.OnPush` is now the default** for every component — you used to write it explicitly to opt into the efficient mode; now you'd write something else to opt *out*. And the strategy that used to be called `ChangeDetectionStrategy.Default` was **renamed to `ChangeDetectionStrategy.Eager`** in v22, with `Default` deprecated as a name (not as a concept — the "check everything" strategy still exists, it just isn't called `Default` anymore, which matters if you're reading or writing code that references the enum by name).

On the rendering side, `provideClientHydration()` now enables **incremental hydration by default** in v22, and route-level render-mode configuration (deciding per-route whether you're doing server rendering, client rendering, prerendering, etc.) is considered production-ready.

### Rung 10 — Architecture, testing strategy, and migration judgment

Two closing pieces of the picture. First, testing: **Vitest is now the default test runner** — `ng test` defaults to it via the `@angular/build:unit-test` builder, with Karma still selectable if you need it, but no longer the default choice for new projects. `TestBed` remains the core testing API regardless of which runner executes the tests underneath it; v22 added the ability to pass signal-based bindings directly at component-creation time in tests (`TestBed.createComponent(Cmp, {bindings: [inputBinding('value', sig), outputBinding('valueChange', fn)]})`), which matters once your components are built around signal inputs/outputs rather than plain `@Input()`/`@Output()` decorators.

Second, the build pipeline itself moved: **webpack-based tooling (`@angular-devkit/build-angular`, `@ngtools/webpack`) is deprecated in v22**, in favor of the newer esbuild/Vite-based application builder (`@angular/build`). If you inherit a project still on the webpack builder, that's a real, named migration to plan for, not a hypothetical.

And a genuinely new package worth knowing exists for accessibility work: **`@angular/aria`**, stable as of v22, ships headless, unstyled directives implementing WAI-ARIA interaction patterns (accordion, combobox, listbox, menu, tabs, toolbar, and others). The framework team's own positioning for the accessibility/component layer is a three-way split: **Material** gives you fully styled, opinionated components; **CDK** gives you low-level primitives you compose yourself; **Aria** gives you the behavioral/keyboard/ARIA-attribute pattern without any visual opinion at all, for teams building a fully custom design system that still needs correct accessible interaction behavior.

### A second pass through the same ten rungs, with the analogies pushed further

It helps to have one extended analogy running underneath all ten rungs rather than ten disconnected ones, so here's the city again, walked a second time, slower.

Think of the whole app as a city where every building (component) used to need two separate documents before it could open: a building permit (the `@Component` decorator with its template and styles) and a zoning registration filed with the city planning office (an `NgModule` declaring which buildings belong to which district, and which other districts' buildings it's allowed to import and use). Standalone components eliminated the zoning registration step. A building still needs its permit — decorator, template, everything the component actually is — but it no longer needs to be filed into a district before it can exist and be used. It imports what it needs directly, the way a shop might just put a sign on its own door pointing to the supplier it uses rather than being formally registered as "part of the hardware district." Old buildings that are still zoned the old way keep working; nobody is bulldozing the zoning office. New buildings just don't bother filing.

Inside each building, the way work gets described to whoever's watching has also changed. The old way of saying "loop over this list and put up a sign for each item" was a special stamp you put on a doorway (`*ngFor`), and it worked, but it read a little sideways — the instruction was attached to the element it applied to via an odd asterisk-prefixed attribute rather than being its own clearly-scoped block. The new way (`@for (item of items; track item.id) { ... }`) is its own explicit block with its own braces, and it demands you say, up front, how to tell one item from another across updates — the `track` clause — the same way a shipping manifest demands a tracking number for every parcel, not just a description of what's inside, precisely so that if parcel #4821 moves from shelf A to shelf C, the warehouse system updates one record instead of assuming a new parcel arrived and the old one vanished.

The signal system is best pictured as a building's utility meters rather than its full electrical grid. Under the old model (zone.js patching the platform), the whole city's power grid had a master dispatcher who, whenever *any* meter anywhere ticked, would send an inspector to walk through *every* building in the city and check whether anything had changed, just in case. That works, and for a small city it's not even that wasteful, but it doesn't scale, and it means "check everything, everywhere" is your baseline cost even for a change that only actually affects one room. A signal is a meter with its own dedicated wire to exactly the panel that reads it. When the meter ticks, only that panel gets a notification. Nothing else in the city is touched. `computed()` is a second meter downstream of the first, automatically recalculating only when actually read after its upstream meter changed. `effect()` is a standing instruction — "whenever this meter's reading changes, run this specific action" — the equivalent of an automatic sprinkler tied to a specific smoke detector rather than a citywide alarm.

Dependency injection is the water and power utility hookup for each building: rather than every building drilling its own well and building its own generator, it asks the shared grid for what it needs, and the request travels up through however many intermediate substations (parent injectors) exist until something can supply it. `inject()` is simply how a building phrases that request in the modern idiom — no separate utility-hookup form (constructor-parameter injection) required, just a direct ask made from wherever in the building's construction it's needed, including from a guard or interceptor, which is why those can be plain functions now instead of their own class of building.

HTTP and interceptors are the city's mail system. Every outgoing letter (`HttpRequest`) passes through a sorting facility before it leaves town, and that facility can stamp something on it — a customs form, a return-address correction — without the sender needing to know that happens. Because letters, once sealed, can't be edited (`HttpRequest` is immutable), the sorting facility doesn't deface the original; it makes a corrected copy (`req.clone(...)`) and sends the copy onward. The `FetchBackend` default is simply which delivery carrier the mail system uses under the hood — a modern one now, by default, versus the older carrier a `withFetch()` flag used to summon manually.

Routing and guards are the city's checkpoints between districts: a functional guard is a checkpoint attendant who looks at your papers (`ActivatedRouteSnapshot`, `RouterStateSnapshot`) and either waves you through (`true`), turns you away (`false`), or redirects you to a different gate entirely (a `UrlTree`). Lazy-loaded route children are districts that don't get built and staffed until the first time someone actually tries to enter them — the map shows the district exists, but the buildings inside aren't constructed until that first visit triggers it.

Forms are the city's paperwork-processing departments, and this is genuinely a three-department city, not a one-department city that replaced its old departments. The plain-paper department (template-driven forms) is fine for simple intake — a comment card, a single request — and nobody's shutting it down. The carbon-copy department (reactive forms) keeps a live, structured, queryable copy of every field as you fill it out, which is why it's the department of choice for anything complex enough that you need to programmatically inspect or manipulate the form's own structure. The newest department (Signal Forms) is built entirely out of the city's signal-meter infrastructure from rung 3 — every field *is* a meter, wired directly into the same reactive network the rest of the modern city runs on — which is why it's the natural fit for a city that's already gone signals-first everywhere else, and why `compatForm` exists as a translator window between the carbon-copy department and the new meter-based one, for a city migrating one department at a time rather than closing and reopening overnight.

And change detection, tying it back to rung 9, is really just "how often does the master dispatcher walk the city, and on what trigger." Zoneless plus `OnPush`-by-default means the dispatcher no longer patrols on a timer or on every conceivable async event; it only responds to an actual meter tick (a signal write) or an actual new delivery at a building's front desk (a new object reference on an `@Input()`-style binding). If someone inside a building quietly rearranges furniture without ever pulling the meter lever — mutating a plain object's property in place instead of writing a new signal value — the dispatcher genuinely never finds out, and the building's public-facing display window (the rendered view) goes stale. That's not a framework bug; that's the entire point of the design, and it's also exactly the sharp edge that catches people carrying over old zone-based habits.

### How the rungs depend on each other

None of these ten rungs is really independent — signals (rung 3) are the substrate that rungs 2, 8, and 9 are all built on top of in different ways, and it's worth seeing that dependency explicitly rather than just as ten separate topics.

```mermaid
flowchart LR
    R1["Standalone components<br/>and template syntax"] --> R2["Component API<br/>input/output/model"]
    R3["Signals: signal/computed/effect"] --> R2
    R3 --> R8["Signal Forms"]
    R3 --> R9["Zoneless change detection,<br/>OnPush default"]
    R3 --> R5["resource/rxResource/httpResource"]
    R5 --> R6["HttpClient +<br/>functional interceptors"]
    R4["inject() and the injector tree"] --> R6
    R4 --> R7["Functional route guards"]
    R6 --> R7
    R2 --> R9
    R8 --> R10["Testing with TestBed + Vitest,<br/>architecture judgment"]
    R9 --> R10
    R7 --> R10
```

## The workflow (copy this)

This is the practical decision sequence for starting or extending a modern Angular feature, rung by rung, in the order you'd actually hit these decisions building something real.

```
1. New component?              → standalone by default, no NgModule needed.
                                   Only add `standalone: false` if it must live in
                                   a legacy NgModule you're not ready to migrate.

2. Conditional/repeated markup? → use @if / @for (with track) / @switch / @defer.
                                   Don't reach for *ngIf/*ngFor in new code — they're
                                   deprecated with intent to remove.

3. Component's public API?      → input() / output() / model() / viewChild(),
                                   not @Input()/@Output() decorators.

4. Local reactive state?        → signal() / computed() / effect() / linkedSignal().
                                   Async data → resource() / rxResource() / httpResource().

5. Need something from DI?      → inject() inside the injection context
                                   (constructor, field init, guard, interceptor).

6. Talking to a stream over     → RxJS + toSignal()/toObservable() at the boundary
   time (router events, sockets, where a signal needs to consume or produce a stream.
   multi-emission APIs)?

7. Outbound HTTP request?       → HttpClient (Fetch-backed by default).
                                   Cross-cutting concern (auth header, logging,
                                   error handling)? → functional interceptor via
                                   provideHttpClient(withInterceptors([...])).

8. New route / route group?     → provideRouter([...]), CanActivateFn guards
                                   returning true/false/UrlTree, loadChildren for
                                   lazy boundaries.

9. Building a form?             → new app, signals-first codebase → Signal Forms
                                   (@angular/forms/signals, [formField]).
                                   Existing reactive-forms codebase, incremental
                                   migration → compatForm bridge, or just keep
                                   reactive forms — it's not deprecated.

10. Change detection surprising  → remember OnPush is the default now; check
    you (view not updating)?      whether the value you changed is actually a
                                   signal, or a plain mutated object/array that
                                   won't trigger a check under OnPush semantics.

11. Writing/updating tests?      → Vitest is the default runner; TestBed API is
                                   unchanged in shape. Use bindings: [...] for
                                   signal input/output test setup.

12. Build tooling inherited      → flag it: application builder (esbuild/Vite) is
    from an older webpack setup?  the forward path; webpack tooling is deprecated.
```

## Produce the artifact

The concrete "shape of a finished feature" this ladder should let you assemble, start to finish, roughly looks like this for a typical CRUD-ish screen — a settings form backed by an API, guarded by auth, rendered zoneless with `OnPush` semantics everywhere by default:

- A **standalone component** (`SettingsPage`) with no `NgModule`, using `@if`/`@for` in its template for conditional sections and a list of prior entries, `input()` for anything passed from a parent route, and a `viewChild()` if it needs to reach into a child component.
- A **signal-based data layer**: an `httpResource` (or `rxResource` wrapping an existing RxJS-based service) representing the "current settings, loading, or errored" state, consumed directly in the template as a signal — no manual subscribe/unsubscribe bookkeeping.
- A **Signal Form** (`form(settingsSignal, schema)`) bound to the template via `[formField]` on each control, reading `valid()`/`dirty()`/`submitting()` off the field state to drive the submit button and validation messages.
- A **functional interceptor** already registered app-wide via `provideHttpClient(withInterceptors([authInterceptor]))` that attaches the auth header to the outbound save request without the component or service needing to know about tokens at all.
- A **functional route guard** (`CanActivateFn`) protecting the route, returning a `UrlTree` redirect to a login route when unauthenticated, wired in through `provideRouter([...])`.
- The whole page **lazy-loaded** via `loadChildren: () => import('./settings.routes')` from the app's top-level route config, so it isn't in the initial bundle.
- **Zoneless, `OnPush`-by-default** rendering the whole way through — meaning the mental discipline is "did I change a signal, or did I mutate a plain object in place and expect the view to notice" — because under this model, only the former reliably triggers a re-render.
- A **Vitest-run test** for the component using `TestBed.createComponent` with `bindings: [inputBinding(...)]` to set up signal inputs directly, rather than the older pattern of setting `fixture.componentInstance.someInput = value` and manually triggering change detection.

That's the artifact: one small, real feature, but touching every rung of the ladder in the way it would actually get touched on a real team building something today.

```mermaid
flowchart TD
    A["New feature request"] --> B{"Needs a component?"}
    B -->|Yes| C["Standalone component<br/>@if/@for/@switch in template"]
    B -->|No, just logic| D["Service via inject(), providedIn root"]
    C --> E{"Has local reactive state?"}
    E -->|Yes| F["signal() / computed() / effect()"]
    E -->|Async data| G["resource() / rxResource() / httpResource()"]
    F --> H{"Talks to backend?"}
    G --> H
    H -->|Yes| I["HttpClient + functional interceptor<br/>(auth, logging, errors)"]
    H -->|No| J{"Needs a form?"}
    I --> J
    J -->|New/signals-first| K["Signal Forms<br/>form() + [formField]"]
    J -->|Existing reactive form| L["Keep Reactive Forms,<br/>or bridge via compatForm"]
    K --> M{"Needs routing?"}
    L --> M
    M -->|Yes| N["provideRouter + CanActivateFn guard<br/>+ lazy loadChildren"]
    M -->|No| O["Render, zoneless + OnPush default"]
    N --> O
    O --> P["Test with Vitest + TestBed<br/>(bindings for signal I/O)"]
```

## Pitfalls

**Assuming NgModules are dead.** They are not deprecated in the API reference and carry no removal date. The correct statement is "standalone is the default and recommended path for new code; NgModules remain supported for legacy code." Telling a teammate NgModules are "deprecated" or "banned" is asserting something the docs don't say — and it can lead you to burn time on an unnecessary, unrequested migration of code that works fine.

**Writing `standalone: true` out of habit.** It's the default now; writing it is harmless but a tell that you're working from stale muscle memory. The thing you actually need to remember to write, when it applies, is `standalone: false` — the opt-out, not the opt-in.

**Forgetting `track` in `@for`.** It's not optional stylistically the way a `trackBy` function was easy to skip in `*ngFor`; `@for` requires a track expression to compile. If you're translating old `*ngFor` code and don't supply one, you'll get a compile error, which is at least honest — but under time pressure it's easy to reach for a track expression that isn't actually a stable identity (like array index) and quietly reintroduce the exact class of list-diffing bugs `track` exists to prevent.

**Expecting `ChangeDetectionStrategy.Default` to still be the readable name.** It's `Eager` now, with `Default` deprecated as an identifier. If you're reading a codebase or a training resource that references `.Default`, treat that as either older code or content that predates the rename — not as the current canonical name.

**Mutating instead of replacing under `OnPush`.** Because `OnPush` is now the default everywhere, the old escape hatch of "well this component doesn't opt into `OnPush` so mutating an object in place and letting Angular's blanket zone-triggered check catch it eventually" is gone by default. If a view isn't updating after what looks like a state change, the first thing to check is whether you mutated an object/array property in place versus writing a new signal value or a new object reference — under `OnPush` and signals, identity/notification is what triggers the check, not "the memory changed."

**Assuming `zone.js` doesn't work at all anymore.** Confirmed fact is narrower than that: it's simply no longer *included by default* since v21, and `provideZoneChangeDetection()` exists as a way to opt back into zone-based detection. Don't assert that zone.js has been removed from the framework or is nonfunctional — that specific claim isn't backed.

**Using `[control]` or `[field]` from a Signal Forms tutorial.** Both names existed briefly during the v21 development cycle before the API stabilized on `FormField`/`[formField]` in v22. If you're following a walkthrough written during that window, the binding syntax it shows will not compile against the stable v22 API.

**Confusing `valid()` and `!invalid()` on a `FieldState`.** They can disagree during in-flight async validation: `invalid()` flips true immediately on an error; `valid()` stays false not just while there's an error but also while any validator is still pending, even one that hasn't reported an error yet. Code that gates a submit button on `!invalid()` instead of `valid()` can let a submission through while an async validator (uniqueness checks, say) hasn't finished.

**Adding `withFetch()` because an older guide says to.** It's deprecated in v22 precisely because `FetchBackend` is now the default — the flag is redundant, and a guide instructing you to add it is describing an earlier default.

**Naming a specific RxJS version Angular requires.** This guide's grounding explicitly could not confirm a specific RxJS major version bundled or required by Angular 22 — don't repeat a specific version number you've seen elsewhere without checking it against current release notes, since this is exactly the kind of pinned-dependency detail that goes stale fast and is easy to state with false confidence.

**Treating experimental router/DI flags as production defaults.** `withExperimentalPlatformNavigation()`, `withExperimentalAutoCleanupInjectors`, and similar experimentally-named APIs are real but explicitly marked experimental — reach for them deliberately, not as if they were the stable, unremarkable path.

## Terms used

- **Standalone component** — a component that doesn't require an `NgModule` to be declared and used; the default since Angular v19.0.0.
- **`NgModule`** — the older grouping/registration mechanism for components, directives, and pipes. Still supported, not deprecated, but no longer the default or recommended path for new code.
- **Control-flow blocks (`@if`, `@for`, `@switch`, `@defer`)** — the current template syntax for conditionals, loops, branching, and deferred/lazy rendering of template chunks, replacing the deprecated `*ngIf`/`*ngFor`/`*ngSwitch` structural directives.
- **`track`** — the required expression in `@for` telling Angular how to identify each item across re-renders, for efficient diffing.
- **Signal** — a reactive value container (`signal()`) that notifies exactly its dependents when it changes, underlying Angular's newer reactivity model.
- **`computed()` / `effect()` / `linkedSignal()`** — derived-value, side-effect, and source-tracking-writable signal primitives built on top of `signal()`.
- **`resource` / `rxResource` / `httpResource`** — signal-shaped wrappers around asynchronous operations (general async, RxJS-sourced, and HTTP-sourced respectively), stable as of v22.
- **`toSignal` / `toObservable`** — the interop functions (from `@angular/core/rxjs-interop`) converting between Observables and signals.
- **`inject()`** — the function used inside an injection context (constructor, field initializer, functional guard/interceptor) to retrieve a dependency from the injector tree.
- **`@Service()`** — a v22 decorator shorthand roughly equivalent to `@Injectable({providedIn: 'root'})`.
- **`injectAsync()`** — a v22 function for lazily injecting a service that may not yet be loaded, requiring the service be root-provided.
- **Functional interceptor** — an `HttpClient` request/response middleware function (not a class) registered via `provideHttpClient(withInterceptors([...]))`.
- **`FetchBackend`** — the Fetch-API-based backend `HttpClient` uses by default in v22, replacing the older `XMLHttpRequest`-based path.
- **`CanActivateFn`** — the functional route-guard signature, returning a boolean or a `UrlTree` redirect.
- **`provideRouter()`** — the function used to configure the router (routes, guards, lazy children) in a standalone bootstrap setup.
- **Signal Forms** — the newest of Angular's three form systems, stable as of v22, built around `form()`, `FieldTree`, and the `[formField]` directive.
- **`FormField` / `[formField]`** — the current (v22, stable) directive/binding name for wiring a template control into a Signal Forms field; previously named `Control`, then `Field`/`[field]` during v21 pre-releases.
- **`compatForm`** — a v22 bridge letting Signal Forms and Reactive Forms interoperate.
- **`FieldState`** — the object exposing a Signal Forms field's live signals: `value`, `valid()`, `invalid()`, `pending()`, `dirty()`, `touched()`, `disabled()`, `readonly()`, `hidden()`, `submitting()`, and more.
- **Zoneless change detection** — Angular's rendering model that doesn't rely on `zone.js` monkey-patching async APIs to know when to re-check the view; stable since v20.2, default since v21.
- **`zone.js`** — the library Angular historically used to globally detect "something async happened, re-check the tree"; no longer included by default since v21, but not confirmed removed or nonfunctional if manually reintroduced via `provideZoneChangeDetection()`.
- **`OnPush`** — the change-detection strategy that only re-checks a component when its inputs change by reference, an event fires inside it, or a signal it reads changes; now the default strategy for all components.
- **`ChangeDetectionStrategy.Eager`** — the v22 name for the "check everything, every time" strategy formerly named `Default` (now deprecated as a name).
- **`afterNextRender()` / `afterEveryRender()`** — render-lifecycle hooks used as the zoneless-era replacement for logic that used to depend on `NgZone.onStable`.
- **Incremental hydration** — a server-rendering feature, on by default via `provideClientHydration()` in v22, that hydrates parts of a page as needed rather than the whole tree at once.
- **`@angular/aria`** — a stable (v22) package of headless, unstyled directives implementing accessible WAI-ARIA interaction patterns, distinct from styled Material components and low-level CDK primitives.
- **Application builder** — the esbuild/Vite-based build tooling (`@angular/build`) that is now the forward path, as webpack-based tooling is deprecated in v22.
- **Vitest** — the test runner that is now the default for `ng test` (via the `@angular/build:unit-test` builder), with Karma still selectable but no longer default.
- **`TestBed`** — the core Angular testing utility for constructing components and services under test, unchanged in its central role across the runner change.

## Going deeper

```mermaid
sequenceDiagram
    participant U as User click, submit button
    participant C as SettingsPage component
    participant SF as Signal Form field state
    participant I as Auth interceptor
    participant H as HttpClient, fetch backend
    participant S as Backend API

    U->>C: click submit
    C->>SF: read valid() and submitting()
    SF-->>C: valid true, not submitting
    C->>H: POST settings payload
    H->>I: outgoing HttpRequest
    I->>I: inject() token service, clone request with auth header
    I->>S: forward request with Authorization header
    S-->>I: 200 response
    I-->>H: pass response through
    H-->>C: response as signal-backed resource update
    C->>SF: mark field state submitting false
```

Two rungs deserve a slightly longer look because they're where most real migration pain concentrates: change detection, and forms.

**On change detection**, the practical mental shift from "zone-based, always-on watching" to "signal-based, notify-on-write" is really a shift in where the burden of correctness lives. In the old model, correctness was mostly free — zone.js patched enough of the platform that almost any change you made eventually got noticed, at some performance cost. In the zoneless, `OnPush`-by-default model, correctness is not free: it depends on you actually writing new values into signals (or supplying a new object reference to an `@Input()`-style binding) rather than mutating things in place. This is a real behavior change, not just a performance optimization — code that "worked" under the old defaults purely because zone.js was watching everything can silently stop updating the view under the new defaults if it relied on in-place mutation. The `onpush_zoneless_migration` schematic exists specifically because this class of bug is common enough in an existing codebase to be worth automated analysis before a team flips the switch.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> SignalWritten: signal.set(newValue)
    SignalWritten --> DependentsNotified: consumers of this signal marked dirty
    DependentsNotified --> ViewChecked: OnPush component re-rendered
    ViewChecked --> Idle

    Idle --> ObjectMutatedInPlace: obj.prop = newValue (no new reference)
    ObjectMutatedInPlace --> NothingNotified: no signal write, no new @Input reference
    NothingNotified --> StaleView: OnPush component NOT re-checked
    StaleView --> Idle: bug — view silently out of date
```

**On forms**, the three-system reality is worth sitting with rather than resolving too fast into "just use the newest one." Signal Forms are stable, and they're a genuinely better fit for an app that's already signals-first end to end — the field state composes naturally with everything else being a signal. But an existing, working reactive-forms codebase is not something the docs tell you to rip out; `compatForm` existing at all is the framework team's own acknowledgment that most real codebases will run reactive forms and Signal Forms side by side for a long transitional period, not flip overnight. Template-driven forms, similarly, remain a legitimate choice for genuinely simple forms where the ceremony of either of the other two systems isn't worth it. The decision isn't "which system is current," it's "which system fits this specific form, in this specific codebase's existing shape, today" — and for a codebase already committed to reactive forms, migrating a working, tested form to Signal Forms purely because it's newer is exactly the kind of change this guide's own house judgment would push back on: state the tradeoff, don't default to the newest tool as though newness alone were the deciding factor.

```mermaid
classDiagram
    class FieldTree {
      +FieldState state
      +form(modelSignal, schema)
    }
    class FieldState {
      +Signal~T~ value
      +valid() boolean
      +invalid() boolean
      +pending() boolean
      +dirty() boolean
      +touched() boolean
      +disabled() boolean
      +readonly() boolean
      +hidden() boolean
      +submitting() boolean
      +name
      +disabledReasons()
    }
    class FormField {
      +formField binding
    }
    class ReactiveFormControl {
      +FormControl
      +FormGroup
      +valueChanges Observable
    }
    class CompatForm {
      +bridges FieldTree and ReactiveFormControl
    }

    FieldTree --> FieldState
    FormField --> FieldTree : binds template control to
    CompatForm --> FieldTree
    CompatForm --> ReactiveFormControl
```

Finally, on **support timelines** and how to reason about them without over-claiming: Angular's own stated policy (per angular.dev, treat this as the source of truth over third-party summaries) is 12 months of active support followed by 12 months of long-term support per major version — 24 months total. With v22 released 2026-06-03, that puts it in active support until roughly mid-2027 and in LTS until roughly mid-2028; v21 (released 2025-11-19) and v20 (2025-05-28) are both currently in their LTS windows; anything v19 or earlier is past end-of-life. Majors ship on a roughly six-month cadence, which is why the next major (v23) is expected around June 2027 — "expected," not confirmed, since Angular hasn't shipped it yet as of this writing. If you see a competing claim about a "6 months active + 12 LTS" policy or an "18-month" total, that's describing an older policy Angular has since extended — angular.dev's current stated numbers are the ones to trust.
