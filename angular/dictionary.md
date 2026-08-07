# Dictionary

> Every term you'll meet in this guide, defined plainly. Alphabetical within groups.

**Tier:** Reference
**Lesson handle:** dictionary

This is not a lesson — it's the glossary you flip back to when a term goes by too fast in a lesson. Terms are grouped by the area of the framework they belong to, and alphabetical inside each group. If a term is uncertain or unshipped, that's called out explicitly rather than guessed at.

---

## Components and templates

**@Component decorator** — The decorator that turns a plain TypeScript class into an Angular component. It carries the template (inline or by file), the styles, and the selector the component is invoked by in other templates.

**@defer** — A template control-flow block that lazy-loads and lazy-renders a chunk of template, splitting it into a separate JavaScript chunk that only downloads and renders when its trigger condition fires (e.g., the block scrolls into view, the browser goes idle, or a timer elapses). Used to keep initial bundles small by deferring rarely-needed UI.

**@empty** — A sub-block usable inside `@for` that renders when the iterated collection has zero items, replacing the old `*ngFor` + separate empty-state `*ngIf` pairing with one block.

**content projection (`ng-content`)** — The mechanism by which a component declares a slot in its own template where content supplied by whatever *uses* the component gets inserted. `<ng-content>` marks the slot; the parent puts real markup between the component's opening and closing tags, and that markup lands where `<ng-content>` sits.

**control flow blocks (`@if` / `@for` / `@switch`)** — Built-in template syntax (landed in Angular v17) for conditionals and loops, written directly in the template as `@if (...) { }`, `@for (...) { }`, `@switch (...) { }`. They replace the older structural directives (`*ngIf`, `*ngFor`, `*ngSwitch`), which are now deprecated in favor of these blocks.

**host binding** — A way for a component or directive to bind properties, attributes, classes, or event listeners onto its own host element (the element the component/directive sits on in the DOM), rather than onto something inside its template.

**NgModule** — The older Angular organizational unit: a class decorated with `@NgModule` that declares a group of components/directives/pipes and the other modules they depend on. Not deprecated in the API reference as of Angular 22 and still officially supported, but standalone components are the default and recommended path for new code — NgModules are best understood as legacy, not forbidden.

**standalone component** — A component that declares its own dependencies (other components, directives, pipes) directly, without belonging to an `@NgModule`. This has been the default since Angular v19 — you no longer write `standalone: true`; instead you write `standalone: false` if you specifically want the old NgModule-based style.

**track expression** — The required expression on an `@for` block that tells Angular how to identify each item across re-renders (analogous to a list "key" in other frameworks), e.g. tracking by an item's id. Without a correct track expression, Angular can't efficiently diff the list when it changes.

---

## Component API: inputs, outputs, queries

**input()** — A function used inside a component class to declare a signal-based input property: a piece of data the component receives from whatever template instantiates it, exposed to the component's own code as a signal.

**input.required()** — A variant of `input()` that makes the input mandatory — Angular enforces at compile time that any usage of the component supplies a value for it, with no default fallback.

**model()** — A function that declares a two-way-bindable signal property: the component can both read the value passed in and write back out to update the parent, mirroring the pattern previously done manually with a paired `@Input`/`@Output`.

**output()** — A function used inside a component class to declare an event a component can emit outward to whatever template is using it, replacing the older `@Output`/`EventEmitter` pairing.

**viewChild()** — A function that gives a component signal-based access to an element or child component reference from within its own template, replacing the older `@ViewChild` decorator pattern.

---

## Signals and reactivity

**computed()** — Creates a read-only signal whose value is derived from other signals via a function; it automatically recalculates (and only recalculates) when a signal it reads from actually changes.

**debounced()** — An Angular v22 addition for debouncing a signal or a `resource()` — delaying how quickly downstream consumers see a rapidly-changing value settle.

**effect()** — Registers a function that re-runs automatically whenever any signal it reads inside its body changes. Used for side effects that need to react to state changes (e.g. logging, syncing to a non-Angular API), not for computing values to display in a template.

**linkedSignal()** — Creates a writable signal whose value is derived from a `source` signal via a `computation`, but which can also be manually overwritten afterward — useful for state that normally tracks another value but sometimes needs to be user-overridden.

**signal()** — Creates a mutable, observable container for a single value. Reading it inside a reactive context (a template, `computed()`, or `effect()`) automatically registers that context as a dependent, so it updates when the signal's value changes.

**signal graph** — The informal name for the network of dependency relationships Angular tracks between signals, `computed()` values, and `effect()`s — the structure that lets Angular know exactly what needs to re-run when a given signal changes.

---

## Dependency injection

**@Service() decorator** — An Angular v22 decorator that's an ergonomic shorthand equivalent to `@Injectable({providedIn: 'root'})` — it marks a class as injectable and automatically provided at the application root.

**element injector** — The injector associated with a specific component or directive instance in the DOM tree, as opposed to an application-wide injector. Providers registered on a component apply to that component's element injector and its descendants.

**environment injector** — The injector tier associated with an application (or a lazily-loaded part of one) rather than with a specific DOM element — this is where `providedIn: 'root'` services live.

**hierarchical injector** — The general concept that Angular's dependency injection isn't a single flat container: injectors are arranged in a tree (environment injectors and element injectors nested inside each other), and a lookup for a dependency walks up that tree until it finds a provider.

**inject()** — A function used inside an injection context to retrieve a dependency, replacing constructor-parameter injection in many modern patterns. It's what makes functional guards and functional interceptors possible, since those are plain functions with no constructor to inject through.

**injectAsync()** — An Angular v22 function for injecting a service lazily/asynchronously, intended for services that are part of a code-split chunk. Requires the target service to be auto-provided (via `providedIn: 'root'` or `@Service()`).

**injection context** — The runtime condition under which `inject()` is legal to call — broadly, code running during construction of an injectable (a component, directive, service, guard, or interceptor) while Angular has an active injector in scope. Calling `inject()` outside one throws.

**InjectionToken** — An object used as a unique, type-safe key for registering and injecting a dependency that isn't a class — for example, a plain configuration value or interface, which can't be used as an injection key directly the way a class can.

**providedIn: 'root'** — An option on `@Injectable` that registers a service with the application's root environment injector automatically, so nothing else needs to explicitly list it as a provider — the standard way to create an app-wide singleton service.

---

## RxJS and signal interop

**concatMap** — An RxJS flattening operator that maps each source value to an inner observable and subscribes to each inner observable strictly in order, only starting the next one after the previous one completes.

**exhaustMap** — An RxJS flattening operator that maps each source value to an inner observable but ignores new source values while a previous inner observable is still active — useful for cases like "ignore repeat submit clicks while the first request is in flight."

**httpResource** — A signal-based helper (stable as of Angular v22) that wraps an HTTP request as a `resource()`, exposing loading/value/error state as signals and reacting automatically when its input parameters (also signals) change. Integrates with Transfer State in v22.

**mergeMap** — An RxJS flattening operator that maps each source value to an inner observable and subscribes to all of them concurrently, merging their emissions as they arrive in whatever order they complete.

**observable (cold vs hot)** — An observable is a stream of values delivered over time. "Cold" means the underlying work (e.g. an HTTP call) only starts when something subscribes, and each subscriber gets its own independent execution. "Hot" means the work is already happening independent of subscribers, and subscribers just tap into a shared, ongoing stream.

**resource()** — A signal-based primitive (stable as of Angular v22) for representing the result of an asynchronous operation (like a fetch) as a set of signals — value, loading state, error state — that update reactively as the underlying request's reactive inputs change.

**rxResource** — A variant of `resource()` (stable as of Angular v22) whose asynchronous work is expressed as an RxJS observable rather than a plain Promise-returning function.

**shareReplay** — An RxJS operator that turns a cold observable into a shared one: multiple subscribers share a single underlying execution, and late subscribers can replay a configured number of previously-emitted values instead of missing them.

**switchMap** — An RxJS flattening operator that maps each source value to an inner observable, and — critically — cancels/unsubscribes from the previous inner observable whenever a new source value arrives, so only the latest inner observable's emissions get through. Common for "cancel the in-flight request when the user types again" scenarios.

**takeUntilDestroyed()** — An RxJS interop helper that automatically unsubscribes from an observable when the enclosing Angular context (e.g. a component) is destroyed, removing the need to manually manage a `Subject` and `takeUntil` for teardown.

**toObservable()** — A function (from `@angular/core/rxjs-interop`) that converts a signal into an RxJS observable, letting signal-based state feed into RxJS pipelines.

**toSignal()** — A function (from `@angular/core/rxjs-interop`) that converts an RxJS observable into a signal. It subscribes immediately and unsubscribes automatically when its context is destroyed; typically given an `initialValue` option to define what the signal reads before the observable's first emission.

**Transfer State** — The mechanism by which data fetched during server-side rendering is serialized and handed to the client-side app on hydration, so the browser doesn't have to re-fetch the same data the server already retrieved.

---

## HTTP

**FetchBackend** — The HTTP backend implementation that uses the browser's Fetch API under the hood, rather than `XMLHttpRequest`. This is the default backend as of Angular v22.

**functional HTTP interceptor** — The current idiom for HTTP interceptors: a plain function (not a class implementing an interface) that receives the outgoing request and a "call the next thing in the chain" function, and returns an observable of the eventual response. Registered via `provideHttpClient(withInterceptors([...]))`. This is the natural place to attach things like an auth token to outgoing requests.

**HttpHandlerFn** — The type of the "next" function passed into a functional HTTP interceptor — calling it forwards the (possibly modified) request further down the interceptor chain toward the actual network call.

**provideHttpClient()** — The function used in application configuration to set up Angular's `HttpClient` and its supporting providers, replacing the older module-based `HttpClientModule` import.

**reportDownloadProgress / reportUploadProgress** — Two separate options that request progress-event reporting for downloads and uploads respectively. They are an Angular v22 split of a single older `reportProgress` option, which is now deprecated.

**req.clone() / request immutability** — HTTP request objects in Angular are immutable — you cannot mutate one in place. To change something (like adding a header) inside an interceptor, you call `.clone()` on the request with the overrides you want, producing a new request object to pass along the chain.

**single-flight token refresh** — A pattern (not a specific Angular API) for handling an expired auth token inside an interceptor: when a request fails due to an expired token, only one refresh request should be issued even if multiple requests fail around the same time, with the other failed requests waiting on and reusing that single in-flight refresh rather than each triggering their own.

**withFetch() (deprecated)** — A previous way to opt HttpClient into using the Fetch API instead of `XMLHttpRequest`. Deprecated in Angular v22 because `FetchBackend` is now the default, making it redundant — new code should not add it.

**withInterceptors()** — The function passed to `provideHttpClient()` that registers a list of functional interceptors to run on outgoing HTTP requests.

---

## Routing

**CanActivateFn** — The type signature for a functional route guard: a function taking the route being activated and the router state, and returning (synchronously, as a Promise, or as an observable) either `true`/`false` or a `UrlTree` to redirect to instead.

**GuardResult** — The set of values a route guard is allowed to return: a boolean (allow/deny) or a `UrlTree` (redirect elsewhere).

**isActive() signal** — A router API (Angular v22) that returns a Signal reflecting whether a given route/link is currently active, so templates can react to active-route state reactively rather than through a separate directive/class binding mechanism alone.

**loadChildren** — A route configuration property that lazy-loads a set of child routes via a dynamic `import()`, splitting that part of the app into its own chunk that only downloads when a user navigates there.

**loadComponent** — A route configuration property that lazy-loads a single standalone component via a dynamic `import()` for a given route, rather than eagerly bundling it into the main chunk.

**provideRouter()** — The function used in application configuration to set up Angular's router with a given list of routes and router features, replacing the older module-based `RouterModule.forRoot()` pattern.

**resolver** — A function tied to a route that pre-fetches data before the route is activated, so the component for that route can render with data already available instead of showing a loading state after activation.

**route-level providers** — Dependency-injection providers scoped to a specific route (and its children), rather than to the whole application or to a single component — useful for services that should only exist while a particular section of the app is active.

**UrlTree** — Angular's internal representation of a parsed URL/route, used as the return value from a guard (or from a redirect) to tell the router "navigate here instead," and produced via the router's URL-parsing API.

---

## Forms

**@angular/forms/signals** — The entry point (within the `@angular/forms` package) that exposes Signal Forms — the newer, signal-based forms API, stable as of Angular v22.

**compatForm** — An Angular v22 addition that bridges Signal Forms and Reactive Forms, allowing the two systems to interoperate.

**FieldState** — The object describing a single field's current state within a Signal Forms `FieldTree`, exposing signals such as `value`, `valid()`, `invalid()`, `pending()`, `dirty()`, `touched()`, `disabled()`, `readonly()`, `hidden()`, `submitting()`, plus `name` and `disabledReasons()`. Note that `valid()` is only true when there are no errors *and* no validators still pending, while `invalid()` is true on any error regardless of pending state.

**FieldTree** — The structure returned by Signal Forms' `form()` function, representing the whole form (and its nested fields) as a tree of field state.

**form()** — The Signal Forms function that takes a data signal (and optionally a schema) and returns a `FieldTree` representing the form built around that data.

**FormField directive / [formField]** — The directive/binding used in a template to connect a form control element to a field in a Signal Forms `FieldTree`. Note: this API went through renames during development — it was called `Control`, then briefly `Field`/`[field]`, before settling on `FormField`/`[formField]` — so older tutorials showing `[control]` or `[field]` are describing a pre-release API that no longer exists.

**FormRoot** — A Signal Forms directive (Angular v22) representing the root of a form in the template.

**provideSignalFormsConfig() / NG_STATUS_CLASSES** — Angular v22 additions for configuring Signal Forms' behavior, including support for applying CSS classes based on field status.

**reactive forms** — The pre-existing forms system built around explicit `FormControl`/`FormGroup` objects constructed in component code, with the template binding to them. Not deprecated — angular.dev describes reactive forms as remaining a solid choice, particularly for existing applications.

**Signal Forms** — The newer forms system built on signals rather than RxJS-backed control objects, stable as of Angular v22 (it was experimental in v21). Positioned as fitting best in new applications already built around signals.

**template-driven forms** — The forms system where form structure and validation are declared mostly in the template itself (via directives like `ngModel`), with less explicit form-object construction in component code. Not deprecated.

**validateStandardSchema()** — A Signal Forms v22 addition for validating a field or form against a schema, including support for dynamic schemas.

---

## Change detection and rendering

**afterNextRender() / afterEveryRender()** — Lifecycle hooks that run code after Angular has finished rendering — once (`afterNextRender`) or on every render (`afterEveryRender`). Part of the replacement for patterns that used to rely on zone.js's "stability" notifications.

**ChangeDetectionStrategy.Eager (formerly Default)** — The change-detection mode where a component is checked on every change-detection pass regardless of whether its inputs changed, as opposed to `OnPush`. In Angular v22 this mode was renamed from `Default` to `Eager`; `Default` is now deprecated. It is opt-in — `OnPush` is the default in v22.

**ChangeDetectionStrategy.OnPush** — The change-detection mode where a component is only re-checked when one of its inputs changes by reference, a signal it reads changes, or an event originates from within it — rather than being checked on every pass. This is the default in Angular v22 (previously something you opted into explicitly with `changeDetection: ChangeDetectionStrategy.OnPush`).

**incremental hydration** — A server-side-rendering feature where, instead of hydrating the entire rendered page's interactivity all at once, parts of the page are hydrated incrementally (e.g. as they're needed), reducing the upfront work on the client. Enabled by default via `provideClientHydration()` in Angular v22.

**markForCheck()** — A method used to manually tell Angular that a component (typically one using `OnPush`) needs to be checked on the next change-detection pass, for cases where a change happened outside the patterns Angular tracks automatically.

**onpush_zoneless_migration schematic** — An Angular-provided schematic that analyzes existing code and produces a migration plan for moving toward `OnPush` change detection and a zoneless setup.

**provideClientHydration()** — The function used in application configuration to enable client-side hydration of server-rendered content, restoring interactivity on top of server-rendered HTML instead of re-rendering it from scratch.

**provideZonelessChangeDetection()** — A function used in application configuration to explicitly enable zoneless change detection. Only needed on Angular v20 (or to explicitly override a default) — zoneless has been the default since v21.

**provideZoneChangeDetection()** — The escape-hatch function used to explicitly opt an application *back into* zone.js-based change detection, now that zoneless is the default.

**zone.js** — The library Angular historically depended on to automatically detect when application state might have changed (by patching async browser APIs) and trigger change detection accordingly. It is no longer included by default as of Angular v21. Whether it still functions at all if manually reintroduced is not confirmed here — only that it is no longer the default.

**zoneless change detection** — A mode of change detection that does not rely on zone.js patching async APis to know when to check for changes; instead it relies on more explicit signals (like signal changes) to know what to re-check. Stable since v20.2 and the default since v21.

---

## Testing and tooling

**@angular/aria** — A stable (as of Angular v22) package of headless, unstyled directives implementing accessible WAI-ARIA interaction patterns (accordion, combobox, listbox, menu, tabs, toolbar, and others). Official positioning distinguishes it from Material (styled, opinionated components) and the CDK (low-level primitives): Aria sits in between as headless accessible patterns with no imposed visual style.

**@angular/build:unit-test builder** — The builder that runs unit tests using the newer application-builder toolchain, supporting Vitest as the default runner (with Karma still selectable).

**Angular CDK** — The Component Dev Kit — a library of low-level building blocks (overlays, drag-and-drop, accessibility helpers, and more) for constructing UI components, without imposing a particular visual style, as distinct from the styled Angular Material components built on top of it.

**Angular MCP server** — A server (introduced in Angular v21) that exposes information about an Angular project's structure to AI coding assistants over the Model Context Protocol.

**application builder (esbuild/Vite)** — Angular's modern build tooling, using esbuild and Vite rather than Webpack, exposed as `@angular/build`. This is the forward path now that Webpack-based tooling (`@angular-devkit/build-angular`, `@ngtools/webpack`) is deprecated as of v22.

**inputBinding / outputBinding** — Angular v22 test-authoring helpers that let `TestBed.createComponent()` accept signal-based input and output bindings directly at component-creation time in tests.

**LTS support window (12 + 12 months)** — Angular's support policy as documented on angular.dev: each major version gets 12 months of active support followed by 12 months of long-term support (bug fixes only), for 24 months of support total per major.

**TestBed** — Angular's core testing utility for configuring a testing module, creating component instances, and driving change detection within tests. Remains the core testing API regardless of which test runner (Vitest or Karma) executes the tests.

**Vitest runner** — A test runner that is the default choice for `ng test` as of Angular v22 (Karma remains selectable), run through the `@angular/build:unit-test` builder.

---

## Going deeper

This dictionary only defines terms — it doesn't explain when to reach for one thing over another, or how these pieces fit together end to end. For that, work through the lessons in order starting with [L01](./lessons/L01-standalone-components-and-templates.md), or jump to the lesson that covers the specific area you came here confused about. See [../angular/_index.md](./_index.md) for the full ladder and [./concepts.md](./concepts.md) for the higher-level mental model these terms slot into.
